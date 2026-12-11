# crypto-shredding: borrado criptográfico por tenant sobre EncryptedSeguro

> **BORRADOR, no sellado.** Carril aprobado por César el 6-dic (vía dev-8e). Es zona sensible (cifrado y datos
> personales): **espera a Codex (10-dic 09:37)**, que lo construye en la opción B y lo revisa Opus. Antes de sellar:
> - que la 0.4.0 (#21) esté fusionada; esta rama sale de ella;
> - traer develop por merge;
> - escribir el código completo de los tests a partir de los criterios;
> - sellar con `ARQ_CRITICOS=copilot,deepseek,opus` (dev-8e, 6-dic).
>
> **Decisiones de César (6-dic, vía dev-8e), ya incorporadas:** D1 excepción · D2 respaldos 30 días · D3 sin KMS, solo
> la interfaz. Ver «Decisiones de César» al final.

Repo `hefesto-laravel-shared`, rama `feature/claude-crypto-shredding` desde `feature/cifrado-mayor-falla-cerrado`
(944d153, la 0.4.0). Sale como **0.5.0**.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Datos de cliente: no

## Diagnóstico

- **El cast hoy:**
  - `EncryptedSeguro` (0.4.0, `src/Casts/EncryptedSeguro.php:51-77`) cifra con la facade `Crypt`, es decir con la clave
    de la app (`APP_KEY` más `APP_PREVIOUS_KEYS`);
  - el payload es el del Encrypter de Laravel: base64 de un JSON `{iv, value, mac, tag}`;
  - **no** guarda `key_id` ni versión de algoritmo;
  - falla cerrado con `CifradoIlegibleException`, salvo en la opción `TOLERANTE` (`:27`).
  - `CifradoCast` (`src/Privacidad/CifradoCast.php:86,105`) usa `Model::currentEncrypter()`, la misma clave.
- **No hay tenants en los paquetes.**
  - El único sistema multi-tenant es `hefesto-portal`: una sola base, con `tenant_uuid`, `app/Registry/TenantContext.php:18-43`
    resuelto desde la membresía, el middleware `ResolverTenantContext` y el scope `AcotadoAlTenant`.
  - `hefesto-scaffold` no tiene multitenancy (`config/filament-shield.php:28` tiene `tenant_model => null`).
- **Consumidores:**
  - `hefesto-portal` (OutboundCommand, RegistrationDraft, Prospect) y `recordatorios` (WaitlistSignup) usan **copias
    locales** del cast (`app/Casts/EncryptedSeguro.php`), que devuelven el valor crudo si falla el descifrado. No usan
    el del paquete.
  - Para que el borrado criptográfico sirva, esas apps tienen que migrar al cast del paquete. Es un carril por app,
    fuera de este plan.
- **Una clave única por app** impide borrar los datos de un solo tenant: destruir `APP_KEY` destruye a todos.

**Decisión (propuesta).**
1. **Formato versionado.** Payload nuevo: `hfs2:<key_id>:<payload del Encrypter>`.
   - `hfs2` es la `alg_version`: AES-256-GCM del Encrypter de Laravel con la clave del tenant.
   - Un valor sin prefijo es `alg_version` 1, el formato actual con la clave de la app. Se sigue leyendo, y el
     comando de recifrado lo migra.
2. **Claves por tenant (envelope).**
   - Tabla `cifrado_claves`, con:
     - `key_id` (ULID, PK);
     - `tenant` (string, índice);
     - `material` (la DEK de 32 bytes, cifrada con la KEK = clave de la app);
     - `alg_version`;
     - `estado`: `activa`, `retirada` o `destruida`;
     - `creada_en` y `destruida_en`.
   - Hay una clave activa por tenant. Rotar crea una nueva y deja la anterior como `retirada` (sigue leyendo).
3. **Contratos.**
   - `Cifrado\ResolutorDeTenant`: dado un modelo, devuelve el tenant o null. La app lo implementa; el portal desde
     `tenant_uuid`.
   - `Cifrado\AlmacenDeClaves`: la implementación por omisión es la tabla. Sin tenant (null) se usa la clave de la app,
     así que el comportamiento de hoy no cambia para apps de un solo tenant.
4. **El cast:** `EncryptedSeguro::class.':por_tenant'` activa el modo por tenant en esa columna.
   - **Escritura:** clave activa del tenant del modelo, con el prefijo `hfs2:key_id`.
   - **Lectura:** el `key_id` del prefijo, más la clave.
   - Clave `destruida` → `DatoDestruido` (excepción nueva, distinta de `CifradoIlegible`); en modo `TOLERANTE`, `null`.
     Un dato borrado criptográficamente no es un dato corrupto.
   - Un `key_id` de otro tenant distinto al del modelo → excepción. Evita el IDOR por copiar ciphertext entre tenants.
5. **Destruir.**
   - `hefesto:cifrado:destruir-tenant {tenant} --confirmar`:
     - sobrescribe `material` con bytes aleatorios y después lo pone en NULL;
     - marca `destruida`, sin borrar la fila; el `key_id` queda como rastro;
     - registra el evento en la bitácora de privacidad sin el tenant en claro: el `ref` es un hash.
   - Es irreversible: pide `--confirmar` y en producción repite la confirmación de forma interactiva.
6. **Recifrar.** `hefesto:cifrado:recifrar --modelo=* [--tenant=]`:
   - lleva los valores v1 o los de una clave retirada a la clave activa;
   - va por lotes con `chunkById` y no hidrata modelos, igual que `auditar`;
   - es idempotente.
7. **Auditar.** `hefesto:cifrado:auditar` (0.4.0) reporta por columna: v1, v2 por `key_id` y destruidos.

**Límites declarados** (van a docs y a la EIPD):
- Los **respaldos** conservan el `material` de la clave hasta que vencen: el borrado criptográfico es completo cuando
  vence el último respaldo que la tiene. La política de retención de respaldos tiene que decirlo.
- La KEK es la clave de la app: quien la tiene, junto con un respaldo anterior a la destrucción, recupera la clave.
- Los datos que ya salieron del sistema (exportaciones, correos, logs) no se borran con esto.
- Los índices ciegos o hashes derivados de los datos en claro siguen ahí. No encontramos índice ciego del RUT en el
  paquete, pero si una app lo tiene, debe borrarlo aparte.

## Patrones de diseño (Refactoring Guru)

- **Strategy** (https://refactoring.guru/es/design-patterns/strategy) para `AlmacenDeClaves`.
  - Regla de conveniencia: hay variantes reales del mismo algoritmo, que se eligen en tiempo de ejecución. Las variantes
    son la tabla y un KMS externo futuro (Vault u otro), y en tests un almacén en memoria.
  - Decisión de César (D3): se mantiene la interfaz sin adaptador KMS. Hoy la justifica el almacén en memoria de los
    tests, y deja abierto un KMS futuro sin tener que refactorizar.

## Tareas (borrador)

### Tarea 1: formato v2 y almacén de claves
- **Criterio 1:** un valor escrito con `por_tenant` empieza con `hfs2:` y lleva un `key_id` que existe en
  `cifrado_claves` con el tenant del modelo.
- **Criterio 2:** un valor v1 (escrito con la clave de la app) se sigue leyendo.
- **Criterio 3:** sin tenant (el resolutor devuelve null) el cast se comporta como hoy y no crea claves.
- **Criterio 4:** el `material` guardado no es la DEK en claro. Se descifra con la KEK y no aparece en ningún log ni
  evento.

### Tarea 2: lectura, destrucción y aislamiento
- **Criterio 1:** después de `destruir-tenant A`, leer un dato de A lanza `DatoDestruido`; en `TOLERANTE` devuelve
  `null` y emite el evento. Los datos de B se siguen leyendo.
- **Criterio 2:** si se copia el ciphertext de A a una fila de B, la lectura falla con la excepción de tenant cruzado.
- **Criterio 3:** la fila de la clave destruida conserva `key_id` y `destruida_en`, y `material` queda en NULL.
- **Criterio 4:** el comando sin `--confirmar` no hace nada y sale con un código distinto de 0.
- **Criterio 5:** el evento de bitácora `cifrado.tenant_destruido` no contiene el tenant en claro.

### Tarea 3: recifrar, rotar y auditar
- **Criterio 1:** `recifrar` lleva todos los v1 de un modelo a v2. Una segunda corrida no cambia nada.
- **Criterio 2:** una rotación deja la clave anterior `retirada`. Los datos viejos se siguen leyendo, y `recifrar` los
  lleva a la nueva.
- **Criterio 3:** `auditar --json` cuenta, por columna, los v1, los v2 por `key_id` y los destruidos.

### Tarea 4: documentación
- CHANGELOG `[Sin publicar]` (0.5.0), UPGRADING (migrar las copias locales del cast, la tabla nueva y `recifrar`),
  `docs/privacidad/modulo.md` y la fila de la EIPD con los límites declarados.

## Verificación final

- La suite completa en GitHub, con evidencia estricta en los tres motores.
- PHPStan, fuzzer y UPD.
- Un test de propiedad: 200 valores aleatorios de dos tenants, con destrucción de A en el medio; B queda intacto y no
  queda nada de A legible.

## Decisiones de César (6-dic, vía dev-8e)

- **D1. Lectura de un dato destruido:** lanza `DatoDestruido` siempre por omisión. Con `TOLERANTE`, devuelve `null` y
  emite el evento (Tarea 2, criterio 1).
- **D2. Respaldos:** se retienen 30 días. El borrado criptográfico de un tenant se declara **completo a los 30 días** de
  `destruida_en`.
  - Va escrito en `docs/privacidad/modulo.md`, en la fila de la EIPD y en el CHANGELOG.
  - `auditar --json` informa, por clave destruida, `completo_en` = `destruida_en` + 30 días, leído de
    `config('hefesto.cifrado.retencion_respaldos_dias', 30)`.
  - Criterio nuevo en la Tarea 3: con el reloj congelado (`travelTo`), una clave destruida hace 29 días sale como
    `pendiente_respaldos`, y una destruida hace 31 días sale como `completo`.
- **D3. Almacén de claves:** sin KMS externo, pero **se deja la interfaz**.
  - `AlmacenDeClaves` queda como contrato y tiene una sola implementación, la tabla. El almacén en memoria es solo para
    los tests.
  - No se implementa ningún adaptador de KMS. Si en el futuro hace falta un KMS, será un carril aparte.

## Fuera de alcance

- Migrar el portal y recordatorios del cast local al del paquete: un carril por app, después de la 0.5.0.
- Multitenancy en el scaffold.
- Borrar respaldos.

PLAN_LISTO
