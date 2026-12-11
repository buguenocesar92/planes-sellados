# Plan `rescate-contrato` (carril 1 de «Rescatar mi sitio», parte A de 2)

Repo: `hefesto-scaffold`, worktree `/home/cesar/ai-worktrees/hefesto-rescate-contrato`, rama `feature/rescate-contrato`,
avanzada por fast-forward a `a8fc3f4` (`feature/rescate-spec`, con el anexo freemium). Entidad: **solo Hefesto**.

Spec: `docs/superpowers/specs/2026-11-29-rescatar-mi-sitio-motor-design.md` (en adelante «la spec»). Se usan la §7
completa, la §8, la §12, la fila 1 de la §13 con sus ajustes de dependencias y el **Anexo 29-nov: freemium (§16)**. Los
nombres son los de la **tabla §16.1, tal cual**. Las decisiones de la spec no se reabren.

**El carril 1 se parte en dos planes.** La fila 1 completa (schemas, máquina con el camino gratis, outbox, endpoints con
HMAC y nonce, prueba Ed25519, custodia, colas estrictas y panel) no cabe en 6 tareas revisables.

- **Este plan (`rescate-contrato`)** incluye:
  - las precisiones de contrato que faltan en la §7 de la spec;
  - los JSON Schema de `schemas/rescate/` con sus fixtures;
  - el paquete `packages/hefesto-rescate`: esqueleto, migraciones, modelo e interfaces `ReservaDeIa` y
    `AlmacenDeAprendizaje`;
  - la máquina de §7.1 + §16.2, con sus transiciones permitidas y denegadas;
  - el outbox de eventos y `GET /rescate/v1/eventos`;
  - el middleware bearer + HMAC + nonce;
  - `POST /rescate/v1/comandos` con los comandos que solo dependen de la máquina y del contrato;
  - `GET /rescate/v1/rescates/{id}`.
- **Plan siguiente (`rescate-contrato-b`)**: se escribe y se sella cuando este quede aprobado, y se construye sobre esta
  misma rama. Su alcance está en «Fuera de alcance».

Ajustes del coordinador (acordados con el portal, dev-75) y cómo quedan en este plan:
1. **Reverificación por hash.** La spec ya lo dice en §7.7: `sha256(valor) == desafio_sha256` con `hash_equals`, el
   dominio registrable por la PSL y el verificador en `hefesto-red-segura`. Aquí va la comparación pura
   `Desafio::coincide` con su test (Tarea 3). El carril 2 la mueve o la reutiliza desde `hefesto-red-segura`.
2. **Cotización complementaria.** Se toma de §16.8:
   - estado `esperando_cotizacion_complementaria`;
   - evento `cotizacion_complementaria_requerida {excedentes}`;
   - `cotizacion_emitida {cubre}`;
   - `cotizacion_complementaria_aceptada {cubre}` → `plan_listo`;
   - `cotizacion_complementaria_rechazada` → `plan_listo`, con el excedente en `no_se_migra` (eso lo aplica el
     carril 4).
   Esto reemplaza el borrador anterior de este plan (`plan_listo` con `excedentes` y la variante rechazada →
   `bloqueado`).
3. **Reembolsos.** Son solo eventos (`resultado_no_migrable`, `vista_previa_rechazada_tras_rondas`). Ningún
   comando, ruta ni clase de reembolso, y un test lo prueba. César aprueba cada reembolso en el portal (§7.6 de la
   spec).
4. `ClienteHttpSeguro` vive en `packages/hefesto-red-segura` (carril 2). Aquí solo existe la interfaz `PuertaDeRed`,
   en el plan B.
5. **Freemium (§16), con los nombres de §16.1 tal cual.**
   - Estados nuevos: `preparando_vista_previa_gratis`, `vista_previa_gratis_sin_saldo`, `vista_previa_gratis_lista`,
     `vista_previa_gratis_despublicada`, `vista_previa_gratis_borrada` y `esperando_cotizacion_complementaria`.
   - **Se elimina `vencido`.** `esperando_anticipo` vence a los 30 días y vuelve a `diagnostico_listo`, que es su
     único `estado_previo` posible, con el evento `cotizacion_vencida`.
   - Comandos nuevos: los 10 de §16.1.
   - Eventos nuevos: los 9 de §16.1.
   - Errores: los de §16.1.
   - **CostGuard es del carril 5.** Aquí van solo el contrato de `autorizar_presupuesto_ia`, `consumo_ia` y
     `tope_ia_alcanzado`, y la reserva previa como interfaz (`ReservaDeIa`, §16.4), sin implementación.
   - El reloj de 60 días es del portal (§16.6). El borrado real con constancia y la vitrina son del carril 6. La
     reutilización con lista blanca y k-anonimato es del carril 5. Aquí van solo el indicador y la interfaz de
     revocación.
   - Las colas estrictas `rescate-pago` y `rescate-gratis` y `GET /cola` (§16.5) van en el plan B.
   - **Discrepancia avisada:** §13, fila 1, y §16.9 asignan el `CostGuard` al carril 1. El coordinador lo dejó en el
     carril 5. La Tarea 1 corrige el texto de la spec para que diga lo mismo que el coordinador.

---

## Diagnóstico

Lo que existe hoy y se reutiliza (verificado en el worktree):

- **Máquina declarativa** (`packages/hefesto-php/src/StateMachine/`):
  - `Machine.php:46` `fromFile()` y `Machine.php:94` `transition(string $name)`. Cada transición tiene **un solo
    `to`** (`Transition.php`). `Machine.php:28` admite las claves `name, from, to, guard, allowedRoles,
    requiresStepUpMfa, auditReasonRequired, emitEvent`, y los nombres deben cumplir `^[a-z][a-z0-9_]*$`.
  - `TransitionValidator.php:18` `validate()` es una función pura. Rechaza con `invalid_from` (`:27`) y con
    `guard_failed` más el campo de la condición (`:44`). Los operadores de guarda son `eq, ne, gt, gte, lt, lte, in,
    present` (`GuardOp.php`), y las condiciones de una guarda se combinan solo con AND.
  - `HasDeclarativeStateMachine.php:23` exige `stateMachinePath()` y `:25` cachea la máquina por clase. `:48`
    `transition()` hace un UPDATE condicionado al estado de origen (`:65`), y si otra petición ya lo cambió lanza
    `TransitionDenied` con `invalid_from`. `:84` despacha `StateTransitioned` después del commit. `:95`
    `stateMachinePayload()` es `protected` y se puede sobrescribir.
  - Consecuencia para §7.1: los destinos dinámicos («vuelve a la etapa que la creó», «vuelve a `estado_previo`») no
    caben en una sola transición. Se expresan como **variantes con nombre `<accion>__<destino>`**, cada una con una
    guarda `eq` sobre la columna que guarda el origen. Un resolvedor elige la primera variante que valida. La tabla
    queda declarativa y el validador existente la evalúa sin cambios.
- **Patrón de paquete** (`packages/hefesto-php`):
  - `composer.json` sin repositorio path.
  - `phpstan.neon:2` nivel 8, sin larastan.
  - `phpunit.xml`.
  - `tests/Pest.php:12` registra el PSR-4 a mano porque el paquete no está instalado por Composer en la raíz, y `:38`
    usa `pest()->extend(...)->in(...)`.
  - Testbench + Pest + PHPStan corren con el `vendor/` del propio paquete.
  - `.gitignore` con `vendor/` y `composer.lock`.
  - En CI: `.github/workflows/ci.yml:191-208` corre `composer install`, Pest y PHPStan dentro de
    `packages/hefesto-php`. Ningún paso cubre aún otro paquete.
- **HMAC existente**: `app/Services/HeadlessApi/CmsWebhookSignature.php:63` compara con `hash_equals` y usa una
  ventana de reloj de 300 s. Se reutiliza la misma idea, no la clase: es de la app y no firma método, ruta ni nonce.
- **Outbox existente**: `app/Models/HeadlessRebuildOutbox.php` es un outbox de *push* con estados. El de aquí es
  distinto (*pull* con cursor, append-only, §7.5), así que solo se copia la convención de modelo y casts.
- **Schemas**: `schemas/test/esquema.test.mjs:6` y `:10` usan `Ajv2020` con `{ allErrors: true, strict: true }`, y
  `schemas/package.json` fija `ajv 8.20.0`. `.github/workflows/esquemas-ui.yml:42` y `:45` ya corren
  `npm ci --prefix schemas` y `node --test schemas/test/*.test.mjs`: un `schemas/test/rescate.test.mjs` nuevo entra solo
  al CI. La convención de `$id` es `https://hefesto.cl/schemas/...` (`schemas/core/hefesto-ui-v1.schema.json:3`).
- **Spec**: el anexo §16 (freemium) llegó por fast-forward a `a8fc3f4`. §16.1 fija los nombres, §16.2 la máquina
  gratis, §16.3 las precondiciones de `crear_vista_previa_gratis`, §16.4 el presupuesto de IA, §16.6 el borrado y
  §16.8 los excedentes. §7.1 ya no tiene `vencido` y `esperando_anticipo` vuelve a `estado_previo` con
  `cotizacion_vencida`.
- **No existe**: `schemas/rescate/`, `packages/hefesto-rescate`, ni ninguna clase `Rescate*`.
- **Entorno local** (comprobado el 29-nov):
  - PHP 8.4.28 con `sodium`, `pdo_sqlite`, `redis` e `intl`; Composer 2.8.9; Node 22.23.4.
  - Las funciones `sodium_crypto_box_seal(_open)`, `sodium_crypto_aead_xchacha20poly1305_ietf_*`,
    `sodium_crypto_sign_*` y `sodium_memzero` existen (las usa el plan B).
  - `gitleaks` 8.30.1 (`gitleaks dir`), `red-team-fuzzer` y `universal-pattern-detector` están instalados.
  - En `packages/hefesto-php` resuelven Laravel 13.44.1, Testbench 11.3.0, Pest 4.7.8 y PHPStan 2.3.7. Sus 87 tests de
    StateMachine están en verde.
  - `Illuminate\Support\Sleep` (con `fake()`) e `Illuminate\Database\UniqueConstraintViolationException` existen, y
    la regla `boolean:strict` también (`ValidatesAttributes.php:540`).

Trampas que el plan ya resuelve:
- `HasUlids` de Laravel genera ULID **en minúsculas** (`strtolower`), y el contrato usa mayúsculas Crockford. El
  `rescate_id` lo genera el portal (va dentro de la prueba). El modelo **no** usa `HasUlids`. Los `evento_id` se
  generan con `(string) Str::ulid()`, que sale en mayúsculas.
- `json_decode(..., true)` no distingue `{}` de `[]`. `Sobre` decodifica primero a objetos para exigir que `datos` sea
  un objeto. Al responder, un `datos` vacío se emite como `{}` y no como `[]`.
- Con `BIGSERIAL` en Postgres, dos transacciones concurrentes pueden confirmarse en un orden distinto al de su id. El
  portal, con su cursor, se saltaría un evento. El cursor sale de una fila contador `rescate_secuencia` tomada con
  `lockForUpdate` dentro de la misma transacción. El candado dura hasta el commit, así que el orden del cursor es el
  orden de commit. El volumen es bajo y serializar las escrituras no cuesta.
- Ajv con `strict: true`:
  - Exige `type` donde se usa una palabra clave de tipo (`properties`, `maxLength`, `uniqueItems`, `maxProperties`),
    también dentro de `if`, `then` y `oneOf`.
  - Prohíbe `type: [a, b]`: para unir tipos se usa `anyOf`.
  - Exige que todo `required` tenga su propiedad declarada en el mismo objeto (se declara con `true` si hace falta).
  - No admite `format`: los instantes van con `pattern`.

## Patrones de diseño (Refactoring Guru)

**¿Amerita patrón?** Sí: State, en su variante declarativa (tabla de transiciones + contexto). El rescate tiene 32
estados con espera y salidas distintas y 113 transiciones. Cada comando del portal se permite o se rechaza según
el estado actual.

- Patrón: State.
- Regla de conveniencia: conveniente cuando el objeto cambia de estado con 3 o más transiciones (switch/match de 3+
  ramas). Con 2 ramas no conviene: un if basta. Aquí hay 113 transiciones.
- Enlace oficial: https://refactoring.guru/es/design-patterns/state (ejemplo PHP:
  https://refactoring.guru/es/design-patterns/state/php/example).
- Cómo se aplica sin duplicar el motor existente: los «objetos estado» son las filas de la tabla
  (`DefinicionDeLaMaquina`, publicada como `resources/maquina/rescate.machine.json`). `Hefesto\StateMachine` las
  evalúa y `MaquinaRescate` hace de contexto: resuelve la variante, aplica los efectos laterales de entrada y salida y
  escribe los eventos. **No** se crea una clase por estado: con 32 estados eso duplicaría lo que el validador
  declarativo ya resuelve, y la spec manda usar `Hefesto\StateMachine\Machine` (§7.1, «Reglas de la máquina»).
- Despachador de comandos: no se agrega Command ni Strategy por comando. Un `match` sobre el enum cerrado `Comando`,
  con ramas de 1 a 3 líneas que delegan en `MaquinaRescate`, es más corto y se lee de un vistazo. Si un comando crece
  (custodia, en el plan B) se extrae a su propia clase.

---

## Tarea 1: Precisiones de contrato en la spec (§7.8) y reparto del CostGuard

Archivo: `docs/superpowers/specs/2026-11-29-rescatar-mi-sitio-motor-design.md`, solo texto. La rama ya trae el anexo
§16 (`a8fc3f4`): **no** se toca §16.1 a §16.8.

Cambios exactos:
1. Antes de la línea `## 8. Reanudación` se inserta esta subsección, tal cual:

```markdown
### 7.8 Precisiones del contrato (carril 1, 29-nov)

- **Firma (§7.6).** `ruta` es el *request-target* exacto: camino + `?` + query string, tal como se envía. `nonce`
  cumple `^[A-Za-z0-9_-]{16,128}$`. Se admiten varios tokens y varias claves de firma a la vez, para rotar. Errores:
  401 `no_autorizado`, `firma_invalida`, `firma_vencida` y `nonce_repetido`; 413 `cuerpo_demasiado_grande`; 503
  `motor_no_configurado`. Un comando del contrato que el motor aún no implementa responde 501 `comando_no_disponible`.
- **Identificadores.**
  - `rescate_id` lo genera el portal (ULID en mayúsculas Crockford).
  - En `crear_rescate` y `renovar_verificacion`, la prueba compacta va en `datos.prueba` y su `kid` en `datos.kid`.
  - `aceptaciones_registradas` lleva `alcance: migracion_completa` y los documentos `contrato_encargo` y `titularidad`.
  - `aceptaciones_gratis_registradas` lleva los cuatro de §16.3 (`terminos_gratis`, `titularidad`, `uso_ia`,
    `privacidad`).
  - El `firmante` de `aprobacion_cliente_registrada` es un id opaco del portal, nunca un nombre ni un RUT.
- **Variantes de una acción.** Una acción con varios destinos posibles (volver a `estado_previo`, volver a la etapa
  de la pregunta) se publica en la máquina como `<accion>__<destino>`, con una guarda sobre la columna que guarda el
  origen. El portal siempre manda el nombre base.
- **Comandos asíncronos del camino gratis.**
  - `crear_vista_previa_gratis` genera el `trabajo_ia_id`, que se publica en `GET …/rescates/{id}` y en
    `tope_ia_alcanzado`. `autorizar_presupuesto_ia` debe traer ese mismo `trabajo_id`.
  - `borrar_vista_previa_gratis` responde 202 y deja la solicitud registrada. El estado pasa a
    `vista_previa_gratis_borrada` recién cuando el carril 6 verificó el borrado (§16.6), con el evento y su constancia.
- **Casilla de reutilización.** `actualizar_reutilizacion` vale en cualquier estado, también en uno final. Pasar de
  `true` a `false` emite `reutilizacion_revocada {borrados}` en la misma transacción.
```

2. En la fila 1 de la tabla de §13, el texto
   `` `CostGuard` con reserva máxima y saldo autorizado por el portal, colas `rescate-pago` y `rescate-gratis` estrictas ``
   pasa a
   `` contrato de `autorizar_presupuesto_ia`, `consumo_ia` y `tope_ia_alcanzado` con la interfaz de reserva previa `ReservaDeIa` (el `CostGuard` es del carril 5), colas `rescate-pago` y `rescate-gratis` estrictas ``.
3. En §16.9, el texto `el carril 1 suma los estados, los comandos y el \`CostGuard\` con reserva máxima y la cola`
   (que sigue en la línea siguiente con `estricta;`) se reemplaza por `el carril 1 suma los estados, los comandos, el
   contrato del presupuesto de IA con la interfaz de reserva previa y la cola estricta (el \`CostGuard\` con reserva
   máxima es del carril 5);`. El constructor ajusta el corte de línea sin cambiar nada más del párrafo.
4. En la fila 5 de §13 no se cambia nada: ya nombra el `CostGuard`.

Verificación:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato 1 'f=docs/superpowers/specs/2026-11-29-rescatar-mi-sitio-motor-design.md; grep -q "^### 7.8 Precisiones del contrato" "$f" && awk "/^### 7.8/{a=NR} /^## 8. Reanudación/{b=NR} END{exit !(a && b && a<b)}" "$f" && grep -q "interfaz de reserva previa \`ReservaDeIa\` (el \`CostGuard\` es del carril 5)" "$f" && grep -q "(el \`CostGuard\` con reserva" "$f" && ! grep -q "suma los estados, los comandos y el \`CostGuard\`" "$f" && git diff --stat -- "$f"'
```
Salida esperada: una línea de `--stat` con un solo archivo y código 0.

Criterios de aceptación:
- Solo cambian §7.8 (nueva), la fila 1 de §13 y la frase de §16.9.
- Commit: `git commit --only -- docs/superpowers/specs/2026-11-29-rescatar-mi-sitio-motor-design.md -m "docs(rescate): precisiones del contrato en §7.8 y CostGuard en el carril 5"`.

---

## Tarea 2: JSON Schema de `schemas/rescate/` y sus fixtures

Archivos nuevos:
- `schemas/rescate/rescate-comun-v1.schema.json`
- `schemas/rescate/rescate-comando-v1.schema.json`
- `schemas/rescate/rescate-evento-v1.schema.json`
- `schemas/rescate/rescate-pregunta-v1.schema.json`
- `schemas/rescate/rescate-diagnostico-v1.schema.json`
- `schemas/rescate/rescate-plan-v1.schema.json`
- `schemas/rescate/rescate-prueba-verificacion-v1.schema.json`
- `schemas/rescate/fixtures/validos/<nombre>/*.json` y `schemas/rescate/fixtures/invalidos/rescate-comando-v1/*.json`
  (lista exacta abajo)
- `schemas/test/rescate.test.mjs`

Reglas comunes a todos los schemas:
- `"$schema": "https://json-schema.org/draft/2020-12/schema"`.
- `"$id": "https://hefesto.cl/schemas/rescate/<archivo>"`. El `$id` es el nombre del archivo, por ejemplo
  `https://hefesto.cl/schemas/rescate/rescate-comando-v1.schema.json`.
- `title` y `description` con la sección de la spec.
- Todo objeto lleva `"type": "object"` y `"additionalProperties": false`, salvo los que se marcan como libres.
- Las referencias cruzadas son relativas: `"$ref": "rescate-comun-v1.schema.json#/$defs/ulid"`.

### 2.1 `rescate-comun-v1.schema.json` (solo `$defs`)

| def | Schema exacto |
|---|---|
| `ulid` | `{"type":"string","pattern":"^[0-7][0-9A-HJKMNP-TV-Z]{25}$"}` |
| `sha256` | `{"type":"string","pattern":"^[0-9a-f]{64}$"}` |
| `instante` | `{"type":"string","pattern":"^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}(\\.[0-9]{1,6})?Z$"}` |
| `dominio` | `{"type":"string","maxLength":253,"pattern":"^(?:[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\\.)+[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?$"}` |
| `id_opaco` | `{"type":"string","pattern":"^[A-Za-z0-9_-]{1,64}$"}` |
| `codigo` | `{"type":"string","pattern":"^[a-z][a-z0-9_]{1,63}$"}` |
| `kid` | `{"type":"string","pattern":"^[a-z0-9][a-z0-9-]{0,63}$"}` |
| `usd` | `{"type":"number","minimum":0,"maximum":1000}` |
| `espera` | `{"enum":["cliente","cesar","motor","final"]}` |
| `camino` | `{"enum":["gratis","pagado"]}` |
| `clasificacion` | `{"enum":["automatico","con_pregunta","necesita_persona","no_se_migra"]}` |
| `volumen` (lo cotizado en `cubre` y lo que sobra en `excedentes`, §16.8) | objeto con `required` en las 6 claves `productos, paginas, medios_bytes, clientes, pedidos, horas_persona`, cada una `{"type":"integer","minimum":0}` |
| `estado` | `{"enum":[...]}` con estos 32, **en este orden**: `creado, diagnosticando, diagnostico_fallido, diagnostico_listo, preparando_vista_previa_gratis, vista_previa_gratis_sin_saldo, vista_previa_gratis_lista, vista_previa_gratis_despublicada, vista_previa_gratis_borrada, esperando_revision_cesar, esperando_anticipo, esperando_credencial, extrayendo, mapeando, esperando_cotizacion_complementaria, esperando_respuesta, bloqueado, plan_listo, transcribiendo, construyendo_vista_previa, vista_previa_lista, ajustando, intervencion_fuera_de_rondas, esperando_saldo, preparando_corte, esperando_dns, verificando_corte, en_produccion, revertido, suspendido, cancelado, estable`. **No existe `vencido`** (§16.1). |
| `codigo_gap` | `{"enum":[...]}` con estos 18, en orden: `plugin_propio, modulo_odoo_propio, campos_propios, api_no_responde, datos_inconsistentes, sitio_renderizado_en_cliente, medios_en_host_externo, redireccion_externa, destino_de_url_huerfana, limite_alcanzado, correo_o_integraciones, ajuste_fuera_de_rondas, verificacion_perdida, verificacion_vencida, origen_sin_https, solicitud_legal, no_se_pudo_leer, borrado_incompleto` (el último viene de §16.6) |
| `parametros` | `{"type":"object","maxProperties":10,"propertyNames":{"type":"string","pattern":"^[a-z][a-z0-9_]{0,31}$"},"additionalProperties":{"anyOf":[{"type":"string","maxLength":2048},{"type":"integer"},{"type":"boolean"}]}}` |
| `respuesta_error` | objeto con `required ["contrato","error"]`. `contrato` es `{"const":"rescate-v1"}`. `error` es un objeto con `required ["codigo"]` y las propiedades `codigo` (`#/$defs/codigo`), `estado_actual` (`#/$defs/estado`) y `campos` (`{"type":"array","maxItems":50,"items":{"type":"string","maxLength":128}}`). |
| `respuesta_aceptada` | objeto con `required ["contrato","aceptado","rescate_id","estado"]`: `contrato` const, `aceptado` `{"const":true}`, `rescate_id` ulid y `estado` estado. |
| `resumen_rescate` | objeto con `required ["contrato","rescate_id","dominio","estado","espera","estado_previo","camino","trabajo_ia_id","reutilizacion_permitida","actualizado_en"]`. `estado_previo` es `{"anyOf":[{"$ref":"#/$defs/estado"},{"type":"null"}]}`, `camino` es `{"anyOf":[{"$ref":"#/$defs/camino"},{"type":"null"}]}`, `trabajo_ia_id` es `{"anyOf":[{"$ref":"#/$defs/ulid"},{"type":"null"}]}`, `reutilizacion_permitida` es `{"type":"boolean"}` y `actualizado_en` es instante. |
| `pagina_eventos` | objeto con `required ["contrato","eventos","siguiente_cursor"]`. `eventos` es `{"type":"array","maxItems":100,"items":{"$ref":"rescate-evento-v1.schema.json"}}` y `siguiente_cursor` es `{"type":"integer","minimum":0}`. |

### 2.2 `rescate-comando-v1.schema.json` (§7.6 + §16)

Raíz:
- objeto con `additionalProperties` false y `required ["contrato","comando","rescate_id","idempotencia","datos"]`;
- `contrato` es `{"const":"rescate-v1"}`, `rescate_id` e `idempotencia` son ulid y `datos` es `{"type":"object"}`;
- `comando` es un `enum` con estos 28, en orden: `crear_rescate, cotizacion_emitida,
  cotizacion_complementaria_aceptada, cotizacion_complementaria_rechazada, aceptaciones_gratis_registradas,
  crear_vista_previa_gratis, autorizar_presupuesto_ia, despublicar_vista_previa_gratis, republicar_vista_previa_gratis,
  borrar_vista_previa_gratis, solicitar_migracion_completa, actualizar_reutilizacion, aceptaciones_registradas,
  pago_registrado, credencial_entregada, csv_entregado, responder_pregunta, aprobar_plan, observar_plan,
  aprobar_vista_previa, pedir_ajustes, intervencion_aprobada, intervencion_rechazada, reanudar, revertir_corte,
  cancelar_rescate, renovar_verificacion, aprobacion_cliente_registrada`;
- `allOf`: una entrada por comando, todas con esta forma exacta (`X` es el comando):
  `{"if":{"type":"object","required":["comando"],"properties":{"comando":{"const":"X"}}},"then":{"type":"object","properties":{"datos":{"$ref":"#/$defs/datos_X"}}}}`.

`$defs` (todos los `datos_*` son objetos con `additionalProperties: false` y con la propiedad opcional `actor`,
`{"$ref":"rescate-comun-v1.schema.json#/$defs/id_opaco"}`). `documento(ID)` abrevia
`{"type":"object","additionalProperties":false,"required":["id","version","sha256"],"properties":{"id":<ID>,"version":{"type":"string","pattern":"^[0-9A-Za-z._-]{1,32}$"},"sha256":{"$ref":"rescate-comun-v1.schema.json#/$defs/sha256"}}}`:

| def | required | propiedades |
|---|---|---|
| `datos_crear_rescate` y `datos_renovar_verificacion` | `prueba, kid` | `prueba` `{"type":"string","maxLength":8192,"pattern":"^[A-Za-z0-9_-]+\\.[A-Za-z0-9_-]+$"}`, `kid` comun/kid |
| `datos_cotizacion_emitida` | `referencia_cotizacion, cubre` | `referencia_cotizacion` `{"type":"string","pattern":"^[A-Za-z0-9._:-]{1,64}$"}`, `cubre` comun/volumen |
| `datos_cotizacion_complementaria_aceptada` | `referencia_cotizacion, cubre` | igual que el anterior |
| `datos_cotizacion_complementaria_rechazada`, `datos_republicar_vista_previa_gratis`, `datos_solicitar_migracion_completa`, `datos_aprobar_plan`, `datos_aprobar_vista_previa` y `datos_reanudar` | — | solo `actor` |
| `datos_aceptaciones_gratis_registradas` | `documentos, aceptado_en` | `documentos` `{"type":"array","minItems":1,"maxItems":4,"items":documento({"enum":["terminos_gratis","titularidad","uso_ia","privacidad"]})}`, `aceptado_en` instante. Que estén **las cuatro** lo comprueba PHP (`aceptaciones_gratis_faltantes`). |
| `datos_crear_vista_previa_gratis` | `cuenta_id, presupuesto_ia_usd` | `cuenta_id` id_opaco, `presupuesto_ia_usd` comun/usd, `paginas_elegidas` `{"type":"array","minItems":1,"maxItems":5,"uniqueItems":true,"items":{"$ref":"rescate-comun-v1.schema.json#/$defs/id_opaco"}}`, `publicar_parcial` `{"type":"boolean"}` |
| `datos_autorizar_presupuesto_ia` | `trabajo_id, presupuesto_ia_usd` | `trabajo_id` ulid, `presupuesto_ia_usd` comun/usd |
| `datos_despublicar_vista_previa_gratis` | `motivo` | `motivo` `{"enum":["denuncia"]}` |
| `datos_borrar_vista_previa_gratis` | `motivo` | `motivo` `{"enum":["inactividad","denuncia","solicitud_cliente","reemplazada"]}` |
| `datos_actualizar_reutilizacion` | `permitida` | `permitida` `{"type":"boolean"}` |
| `datos_aceptaciones_registradas` | `alcance, documentos, aceptado_en` | `alcance` `{"const":"migracion_completa"}`, `documentos` `{"type":"array","minItems":1,"maxItems":10,"items":documento({"type":"string","pattern":"^[a-z][a-z0-9_]{1,63}$"})}`, `aceptado_en` instante |
| `datos_pago_registrado` | `tipo, referencia_pago, pagado_en` | `tipo` `{"enum":["anticipo","saldo"]}`, `referencia_pago` `{"type":"string","pattern":"^[A-Za-z0-9._:-]{1,128}$"}`, `pagado_en` instante |
| `datos_credencial_entregada` | `sobre_sellado, kid, tipo, usuario_origen` | `sobre_sellado` `{"type":"string","maxLength":16384,"pattern":"^[A-Za-z0-9+/]+={0,2}$"}`, `kid`, `tipo` `{"enum":["woo_rest","wp_app_password","odoo_api_key"]}`, `usuario_origen` `{"type":"string","minLength":1,"maxLength":128,"pattern":"^[^\\u0000-\\u001f\\u007f]+$"}` |
| `datos_csv_entregado` | `sobre_sellado, kid, tipo, sha256` | `sobre_sellado` como el anterior pero con `"maxLength":70000000`, `kid`, `tipo` `{"enum":["odoo_product_template","odoo_product_category","odoo_res_partner","odoo_sale_order","odoo_sale_order_line","odoo_stock_quant","hashes_wp"]}`, `sha256` |
| `datos_responder_pregunta` | `valor, respondido_por` | `pregunta_id` ulid, `pregunta_ids` `{"type":"array","minItems":1,"maxItems":500,"uniqueItems":true,"items":{"$ref":"rescate-comun-v1.schema.json#/$defs/ulid"}}`, `valor` `{"anyOf":[{"type":"string","maxLength":200},{"type":"array","maxItems":50,"items":{"type":"string","maxLength":200}}]}`, `respondido_por` id_opaco; además `"oneOf":[{"type":"object","required":["pregunta_id"],"properties":{"pregunta_id":true}},{"type":"object","required":["pregunta_ids"],"properties":{"pregunta_ids":true}}]` |
| `datos_observar_plan` | `observaciones` | `observaciones` `{"type":"array","minItems":1,"maxItems":100,"items":{"type":"object","additionalProperties":false,"required":["texto"],"properties":{"recurso_id":{"$ref":"rescate-comun-v1.schema.json#/$defs/id_opaco"},"texto":{"type":"string","minLength":1,"maxLength":500}}}}` |
| `datos_pedir_ajustes` | `observaciones` | como el anterior, pero cada ítem lleva `required ["ruta","texto"]` y `ruta` `{"type":"string","maxLength":2048,"pattern":"^/[^\\u0000-\\u001f\\u007f]*$"}` en lugar de `recurso_id` |
| `datos_intervencion_aprobada` | `codigo, horas` | `codigo` comun/codigo_gap, `horas` `{"type":"integer","minimum":0,"maximum":200}` |
| `datos_intervencion_rechazada` | `codigo` | `codigo` comun/codigo_gap |
| `datos_revertir_corte` y `datos_cancelar_rescate` | — | `motivo` `{"type":"string","maxLength":500}` |
| `datos_aprobacion_cliente_registrada` | `firmante, aprobado_en, finalidad, sha256_documento` | `firmante` id_opaco, `aprobado_en` instante, `finalidad` comun/codigo, `sha256_documento` sha256 |

### 2.3 `rescate-evento-v1.schema.json` (§7.5 + §16)

- Raíz: objeto con `required ["evento_id","cursor","tipo","rescate_id","ocurrido_en","datos"]`.
  - `evento_id` y `rescate_id` son ulid; `cursor` es `{"type":"integer","minimum":1}`; `ocurrido_en` es instante.
  - `estado_nuevo` es comun/estado y es opcional: los hechos sin transición, como `consumo_ia`, no lo llevan.
  - `datos` es `{"type":"object"}`, libre salvo en los tipos de abajo.
- `tipo` es un `enum` con estos 27, en orden: `estado_cambiado, diagnostico_listo, revision_cesar_lista,
  pregunta_creada, pregunta_resuelta, plan_listo, vista_previa_lista, intervencion_requerida, credencial_validada,
  credencial_rechazada, credencial_borrada, dns_requerido, corte_completado, corte_revertido, rescate_suspendido,
  resultado_no_migrable, vista_previa_rechazada_tras_rondas, datos_personales_purgados, vista_previa_gratis_lista,
  consumo_ia, tope_ia_alcanzado, vista_previa_gratis_despublicada, vista_previa_gratis_borrada,
  reutilizacion_registrada, reutilizacion_revocada, cotizacion_complementaria_requerida, cotizacion_vencida`.
- `allOf` con una entrada por cada tipo con datos fijos, con la forma
  `{"if":{"type":"object","required":["tipo"],"properties":{"tipo":{"const":"T"}}},"then":{"type":"object","properties":{"datos":{"$ref":"#/$defs/datos_T"}}}}`.
  Para `estado_cambiado`, el `then` lleva además `"required":["estado_nuevo"]` y `"estado_nuevo":true` en sus
  `properties`. Los tipos con datos fijos y sus `$defs` (todos objetos con `additionalProperties: false`) son estos:

| `datos_T` | required y propiedades |
|---|---|
| `datos_estado_cambiado` | `required ["estado_anterior","accion","espera"]`: `estado_anterior` estado, `accion` codigo, `espera` comun/espera; opcional `codigo_bloqueo` codigo_gap |
| `datos_cotizacion_complementaria_requerida` | `required ["excedentes"]`: `excedentes` comun/volumen |
| `datos_vista_previa_gratis_lista` | `required ["paginas_incluidas","con_marca","parcial"]`: `paginas_incluidas` `{"type":"integer","minimum":1,"maximum":5}`, `con_marca` `{"const":true}`, `parcial` `{"type":"boolean"}` |
| `datos_consumo_ia` | `required ["trabajo_id","rescate_id","cuenta_id","usd","acumulado_usd","autorizado_usd","modelo","llamadas"]`: `trabajo_id` y `rescate_id` ulid, `cuenta_id` `{"anyOf":[{"$ref":"rescate-comun-v1.schema.json#/$defs/id_opaco"},{"type":"null"}]}`, `usd`, `acumulado_usd` y `autorizado_usd` comun/usd, `modelo` `{"type":"string","pattern":"^[a-z0-9][a-z0-9._-]{0,63}$"}`, `llamadas` `{"type":"integer","minimum":0}` |
| `datos_tope_ia_alcanzado` | `required ["trabajo_id","autorizado_usd","consumido_usd","paginas_hechas","paginas_pendientes"]`: `trabajo_id` ulid, los `_usd` comun/usd, `paginas_*` `{"type":"integer","minimum":0,"maximum":5}` |
| `datos_vista_previa_gratis_borrada` | `required ["constancia","borrada_en","motivo"]`: `constancia` objeto con `required ["sitio_sha256","paquete_sha256","archivos_borrados","bytes"]` (dos sha256 y dos enteros ≥ 0), `borrada_en` instante, `motivo` `{"enum":["inactividad","denuncia","solicitud_cliente","reemplazada"]}` |
| `datos_vista_previa_gratis_despublicada` | `required ["motivo"]`: `motivo` `{"enum":["denuncia"]}` |
| `datos_reutilizacion_revocada` | `required ["borrados"]`: `borrados` `{"type":"integer","minimum":0}` |
| `datos_reutilizacion_registrada` | `required ["cantidad"]`: `cantidad` `{"type":"integer","minimum":0}` |
| `datos_cotizacion_vencida` | `required ["estado_previo"]`: `estado_previo` estado |

### 2.4 `rescate-pregunta-v1.schema.json` (§7.3)

Objeto con `required` en todas estas propiedades:
- `pregunta_id` y `rescate_id`: ulid.
- `audiencia`: `{"enum":["cliente","cesar"]}`.
- `codigo`: codigo.
- `parametros`: comun/parametros.
- `tipo`: `{"enum":["opcion_unica","opcion_multiple","confirmacion","texto_corto"]}`.
- `opciones`: `{"type":"array","maxItems":20,"items":{"type":"object","additionalProperties":false,"required":["valor"],"properties":{"valor":{"$ref":"rescate-comun-v1.schema.json#/$defs/codigo"}}}}`.
- `bloquea`: `{"type":"array","maxItems":5,"items":{"$ref":"rescate-comun-v1.schema.json#/$defs/estado"}}`.
- `agrupable`: `{"type":"boolean"}`.
- `creada_en` y `suspende_en`: instante.

### 2.5 `rescate-prueba-verificacion-v1.schema.json` (§7.7 + §7.8)

Objeto con `required` en todas estas propiedades:
- `v`: `{"const":1}`.
- `rescate_id`: ulid.
- `dominio`: dominio.
- `subdominios`: `{"type":"array","maxItems":10,"uniqueItems":true,"items":{"$ref":"rescate-comun-v1.schema.json#/$defs/dominio"}}`.
- `metodo`: `{"enum":["dns_txt","archivo"]}`.
- `desafio_sha256`: sha256.
- `verificado_en` y `vence`: instante.
- `nonce`: `{"type":"string","pattern":"^[A-Za-z0-9_-]{16,128}$"}`.

Las reglas que cruzan campos (sufijo `.<dominio>`, vigencia ≤ 7 días, firma) son del plan B, en PHP.

### 2.6 `rescate-diagnostico-v1.schema.json` (§7.2)

- Raíz, `required`: `contrato, version, rescate_id, dominio, generado_en, plataforma, conteos, idiomas, componentes,
  items_persona, gaps, tramo_sugerido, contrasenas, limites_alcanzados, sha256`. Opcional: `diagnosticos_previos`.
  - `contrato`: const `rescate-v1`.
  - `version`: `{"const":1}`.
- `plataforma`: objeto con `required` en `tipo, version, confianza, evidencias`.
  - `tipo`: `{"enum":["wordpress","woocommerce","odoo_api","odoo_standard","estatico","otro"]}`.
  - `version`: `{"anyOf":[{"type":"string","maxLength":32},{"type":"null"}]}`.
  - `confianza`: `{"enum":["alta","media","baja"]}`.
  - `evidencias`: `{"type":"array","maxItems":20,"items":{"type":"string","maxLength":200}}`.
- `conteos`: objeto con `required` y `properties` en exactamente estas 12 claves, todas `#/$defs/conteo`: `paginas,
  entradas, productos, variantes, categorias, medios, medios_bytes_estimados, formularios, clientes, pedidos,
  urls_sitemap, urls_con_mapeo_automatico`.
- `$defs/conteo`: objeto con `required ["valor","fuente"]`.
  - `valor`: `{"anyOf":[{"type":"integer","minimum":0},{"type":"null"}]}`.
  - `fuente`: `{"enum":["rest_publico","store_api_publica","muestreo_head","rastreo","sitemap","plan_preliminar","requiere_clave","no_aplica"]}`.
- `idiomas`: `{"type":"array","maxItems":20,"items":{"type":"string","pattern":"^[a-z]{2,3}(-[A-Z]{2})?$"}}`.
- `componentes`: array con `maxItems` 500 de objetos `{tipo, nombre, clasificacion}`, todos `required`.
  - `tipo`: `{"enum":["plugin","tema","modulo_odoo","integracion"]}`.
  - `nombre`: `{"type":"string","minLength":1,"maxLength":128}`.
  - `clasificacion`: comun/clasificacion.
- `items_persona`: array con `maxItems` 100 de objetos.
  - `required`: `codigo` (codigo_gap), `parametros` (comun/parametros), `horas_estimadas` y `cobrable` (boolean).
  - `horas_estimadas`: objeto con `required ["min","max"]`, enteros ≥ 0.
  - Opcional: `horas_confirmadas` `{"type":"integer","minimum":0}`.
- `gaps`: array con `maxItems` 500 de objetos `{codigo (codigo_gap), parametros}`, ambos `required`.
- `tramo_sugerido`: objeto con `required ["servicio","excedentes"]`.
  - `servicio`: `{"enum":["rescate_sitio","rescate_tienda","rescate_gestion"]}`.
  - `excedentes`: `{"type":"object","additionalProperties":{"type":"integer","minimum":0}}`.
- `contrasenas`: objeto con `required ["migrables","motivo"]`.
  - `migrables`: `{"enum":["si","no","probable"]}`.
  - `motivo`: codigo.
- `limites_alcanzados`: `{"type":"array","maxItems":20,"items":{"$ref":"rescate-comun-v1.schema.json#/$defs/codigo"}}`.
- `sha256`: sha256.
- `diagnosticos_previos`: objeto con `required ["cantidad","ultimo_en"]`.
  - `cantidad`: entero ≥ 0.
  - `ultimo_en`: `{"anyOf":[{"$ref":"rescate-comun-v1.schema.json#/$defs/instante"},{"type":"null"}]}`.

### 2.7 `rescate-plan-v1.schema.json` (§10.3 + §16.8, página de `GET …/plan`)

- Raíz, `required`: `contrato, version, rescate_id, generado_en, pagina, filas, resumen, excedentes`.
- `pagina`: objeto con `required ["numero","por_pagina","total_filas"]`. `numero` y `por_pagina` son enteros ≥ 1;
  `total_filas` es entero ≥ 0.
- `filas`: `{"type":"array","maxItems":500,"items":{"$ref":"#/$defs/fila"}}`.
- `excedentes`: comun/volumen (§16.8: lo que el plan encontró por encima de lo que cubre la cotización aceptada).
- `$defs/fila`: objeto con `required ["recurso_id","tipo","origen","destino","estado","codigo_motivo"]`.
  - `recurso_id`: id_opaco.
  - `tipo`: `{"enum":["pagina","entrada","producto","categoria","medio","formulario","cliente","pedido","url","componente"]}`.
  - `origen`: `{"type":"object","additionalProperties":false,"minProperties":1,"properties":{"url":{"type":"string","maxLength":2048,"pattern":"^https?://"},"api_ref":{"type":"string","maxLength":256}}}`.
  - `destino`: `{"anyOf":[{"type":"null"},{"type":"object","additionalProperties":false,"required":["modulo","ruta_nueva","entidad"],"properties":{"modulo":{"$ref":"rescate-comun-v1.schema.json#/$defs/codigo"},"ruta_nueva":{"anyOf":[{"type":"string","maxLength":2048,"pattern":"^/"},{"type":"null"}]},"entidad":{"anyOf":[{"type":"string","maxLength":64},{"type":"null"}]}}}]}`.
  - `estado`: clasificacion.
  - `codigo_motivo`: codigo.
  - `pregunta_id`: ulid.
  - `seo`: `{"anyOf":[{"type":"null"},{"type":"object","additionalProperties":false,"required":["titulo","descripcion","canonical_nuevo"],"properties":{"titulo":{"type":"string","maxLength":300},"descripcion":{"type":"string","maxLength":1000},"canonical_nuevo":{"anyOf":[{"type":"string","maxLength":2048},{"type":"null"}]}}}]}`.
- `resumen`: objeto con `required ["totales","cobertura"]`.
  - `totales`: objeto con `required` en las 4 clasificaciones (`automatico, con_pregunta, necesita_persona,
    no_se_migra`), enteros ≥ 0.
  - `cobertura`: objeto con `required` en `urls_indexables_origen, con_301, con_410_decidido, sin_decidir`, enteros ≥ 0.

### 2.8 Fixtures

ULID de ejemplo, que se usan en todas: `R=01JF5Z8Q9W3X7Y2K4M6N8P0R1S`, `I=01JF5Z8Q9W3X7Y2K4M6N8P0R2T` y
`T=01JF5Z8Q9W3X7Y2K4M6N8P0R4W` (trabajo de IA). `<64 x>` es la letra `x` repetida 64 veces. `V6` abrevia
`{"productos":412,"paginas":14,"medios_bytes":1840000000,"clientes":0,"pedidos":0,"horas_persona":6}`.

`schemas/rescate/fixtures/validos/rescate-comando-v1/` lleva un archivo **por comando** (28), llamado
`<comando>.json`, con `{"contrato":"rescate-v1","comando":"<comando>","rescate_id":"R","idempotencia":"I","datos":{…}}`.
El contenido de `datos` es este:

| comando | datos |
|---|---|
| crear_rescate y renovar_verificacion | `{"prueba":"eyJ2IjoxfQ.c2lnbmF0dXJh","kid":"portal-2026-11"}` |
| cotizacion_emitida y cotizacion_complementaria_aceptada | `{"referencia_cotizacion":"COT-2026-0042","cubre":V6,"actor":"usr_7f3a"}` |
| cotizacion_complementaria_rechazada, republicar_vista_previa_gratis, solicitar_migracion_completa, aprobar_plan, aprobar_vista_previa y reanudar | `{"actor":"usr_7f3a"}` |
| aceptaciones_gratis_registradas | `{"documentos":[{"id":"terminos_gratis","version":"2026.11","sha256":"<64 a>"},{"id":"titularidad","version":"2026.11","sha256":"<64 b>"},{"id":"uso_ia","version":"2026.11","sha256":"<64 c>"},{"id":"privacidad","version":"2026.11","sha256":"<64 d>"}],"aceptado_en":"2026-11-29T13:55:00Z"}` |
| crear_vista_previa_gratis | `{"cuenta_id":"cta_91b2","presupuesto_ia_usd":0.25,"paginas_elegidas":["pag_1","pag_2"],"publicar_parcial":false}` |
| autorizar_presupuesto_ia | `{"trabajo_id":"T","presupuesto_ia_usd":0.1}` |
| despublicar_vista_previa_gratis | `{"motivo":"denuncia"}` |
| borrar_vista_previa_gratis | `{"motivo":"inactividad"}` |
| actualizar_reutilizacion | `{"permitida":true,"actor":"usr_7f3a"}` |
| aceptaciones_registradas | `{"alcance":"migracion_completa","documentos":[{"id":"contrato_encargo","version":"2026.11","sha256":"<64 a>"},{"id":"titularidad","version":"2026.11","sha256":"<64 b>"}],"aceptado_en":"2026-11-29T14:00:00Z"}` |
| pago_registrado | `{"tipo":"anticipo","referencia_pago":"webpay:8841","pagado_en":"2026-11-29T14:05:00Z"}` |
| credencial_entregada | `{"sobre_sellado":"c2VsbGFkbw==","kid":"x25519-2026-11","tipo":"woo_rest","usuario_origen":"hefesto-lectura"}` |
| csv_entregado | `{"sobre_sellado":"c2VsbGFkbw==","kid":"x25519-2026-11","tipo":"odoo_res_partner","sha256":"<64 a>"}` |
| responder_pregunta | `{"pregunta_ids":["01JF5Z8Q9W3X7Y2K4M6N8P0R3V"],"valor":"redirigir_a_inicio","respondido_por":"usr_7f3a"}` |
| observar_plan | `{"observaciones":[{"recurso_id":"pag_12","texto":"Falta la página de despacho"}]}` |
| pedir_ajustes | `{"observaciones":[{"ruta":"/contacto","texto":"El mapa no aparece"}]}` |
| intervencion_aprobada | `{"codigo":"plugin_propio","horas":4}` |
| intervencion_rechazada | `{"codigo":"plugin_propio"}` |
| revertir_corte | `{"motivo":"El correo dejó de llegar"}` |
| cancelar_rescate | `{}` |
| aprobacion_cliente_registrada | `{"firmante":"usr_7f3a","aprobado_en":"2026-12-01T10:00:00Z","finalidad":"graduacion_datos_reales","sha256_documento":"<64 a>"}` |

`schemas/rescate/fixtures/invalidos/rescate-comando-v1/` lleva 11 archivos. Cada uno es el válido indicado con
**una** mutación:

| archivo | base | mutación |
|---|---|---|
| `contrato-equivocado.json` | aprobar_plan | `"contrato":"rescate-v2"` |
| `clave-extra.json` | aprobar_plan | agrega `"extra":1` en la raíz |
| `comando-desconocido.json` | aprobar_plan | `"comando":"borrar_todo"` |
| `rescate-id-no-ulid.json` | aprobar_plan | `"rescate_id":"123"` |
| `datos-lista.json` | aprobar_plan | `"datos":[]` |
| `pago-tipo-invalido.json` | pago_registrado | `"tipo":"regalo"` |
| `aceptaciones-sin-alcance.json` | aceptaciones_registradas | sin `alcance` |
| `ajuste-ruta-relativa.json` | pedir_ajustes | `"ruta":"contacto"` |
| `datos-clave-desconocida.json` | aprobar_plan | `"datos":{"monto":1}` |
| `gratis-documento-desconocido.json` | aceptaciones_gratis_registradas | el primer documento con `"id":"contrato_encargo"` |
| `gratis-seis-paginas.json` | crear_vista_previa_gratis | `"paginas_elegidas":["p1","p2","p3","p4","p5","p6"]` |

Otros válidos:
- `validos/rescate-evento-v1/estado-cambiado.json`:
  `{"evento_id":"I","cursor":7,"tipo":"estado_cambiado","rescate_id":"R","ocurrido_en":"2026-11-29T14:03:00Z","estado_nuevo":"plan_listo","datos":{"estado_anterior":"mapeando","accion":"mapeo_completo","espera":"cliente"}}`
- `validos/rescate-evento-v1/cotizacion-complementaria-requerida.json`: cursor 8, estado_nuevo
  `esperando_cotizacion_complementaria`, datos
  `{"excedentes":{"productos":118,"paginas":0,"medios_bytes":0,"clientes":5210,"pedidos":12000,"horas_persona":0}}`.
- `validos/rescate-evento-v1/credencial-borrada.json`: cursor 9, estado_nuevo `en_produccion`, datos
  `{"sha256_del_cifrado":"<64 a>","borrada_en":"2026-12-10T09:00:00Z","motivo":"corte"}`.
- `validos/rescate-evento-v1/vista-previa-gratis-lista.json`: cursor 10, estado_nuevo `vista_previa_gratis_lista`,
  datos `{"paginas_incluidas":5,"con_marca":true,"parcial":false}`.
- `validos/rescate-evento-v1/tope-ia.json`: cursor 11, estado_nuevo `vista_previa_gratis_sin_saldo`, datos
  `{"trabajo_id":"T","autorizado_usd":0.1,"consumido_usd":0.08,"paginas_hechas":2,"paginas_pendientes":3}`.
- `validos/rescate-evento-v1/consumo-ia.json`: cursor 12, **sin** `estado_nuevo`, datos
  `{"trabajo_id":"T","rescate_id":"R","cuenta_id":"cta_91b2","usd":0.04,"acumulado_usd":0.08,"autorizado_usd":0.1,"modelo":"modelo-de-prueba","llamadas":2}`.
- `validos/rescate-evento-v1/vista-previa-gratis-borrada.json`: cursor 13, estado_nuevo `vista_previa_gratis_borrada`,
  datos
  `{"constancia":{"sitio_sha256":"<64 a>","paquete_sha256":"<64 b>","archivos_borrados":31,"bytes":8123456},"borrada_en":"2027-01-28T14:00:00Z","motivo":"inactividad"}`.
- `validos/rescate-evento-v1/reutilizacion-revocada.json`: cursor 14, sin `estado_nuevo`, datos `{"borrados":3}`.
- `validos/rescate-evento-v1/cotizacion-vencida.json`: cursor 15, estado_nuevo `diagnostico_listo`, datos
  `{"estado_previo":"diagnostico_listo"}`.
- `validos/rescate-pregunta-v1/url-huerfana.json`: el ejemplo de §7.3 con `pregunta_id` `01JF5Z8Q9W3X7Y2K4M6N8P0R3V`,
  `rescate_id` R, `creada_en` `2026-11-29T15:00:00Z` y `suspende_en` `2026-12-06T15:00:00Z`.
- `validos/rescate-diagnostico-v1/woocommerce.json`: el ejemplo de §7.2 con `rescate_id` R y `sha256` `<64 c>`.
- `validos/rescate-plan-v1/pagina-1.json`: pagina `{1,100,2}`, dos filas y `excedentes` V6 con `horas_persona: 0`.
  - Una fila `pagina` `automatico` con destino `{"modulo":"paginas","ruta_nueva":"/contacto","entidad":"pagina"}` y
    seo completo.
  - Una fila `url` `con_pregunta` con destino `null`, `pregunta_id` y seo `null`.
  - `resumen`: totales `{1,1,0,0}` y cobertura `{2,1,0,1}`.
- `validos/rescate-prueba-verificacion-v1/dns-txt.json`: el ejemplo de §7.7 con `rescate_id` R, `desafio_sha256`
  `<64 a>` y `nonce` `"n0nce-de-prueba-123456"`.
- `validos/respuestas/` (contra los `$defs` de comun):
  - `error.json`: `{"contrato":"rescate-v1","error":{"codigo":"transicion_no_permitida","estado_actual":"plan_listo"}}`
  - `aceptada.json`: `{"contrato":"rescate-v1","aceptado":true,"rescate_id":"R","estado":"esperando_anticipo"}`
  - `resumen.json`: `{"contrato":"rescate-v1","rescate_id":"R","dominio":"ejemplo.cl","estado":"vista_previa_gratis_sin_saldo","espera":"cliente","estado_previo":null,"camino":"gratis","trabajo_ia_id":"T","reutilizacion_permitida":false,"actualizado_en":"2026-11-29T14:03:00Z"}`
  - `pagina-eventos.json`: `{"contrato":"rescate-v1","eventos":[<el contenido de estado-cambiado.json>],"siguiente_cursor":7}`

### 2.9 Test `schemas/test/rescate.test.mjs` (pegar tal cual)

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { existsSync, readdirSync, readFileSync } from "node:fs";
import { dirname, join } from "node:path";
import { fileURLToPath } from "node:url";
import Ajv2020 from "ajv/dist/2020.js";

const raiz = join(dirname(fileURLToPath(import.meta.url)), "..", "..");
const dir = join(raiz, "schemas", "rescate");
const BASE = "https://hefesto.cl/schemas/rescate/";
const leer = (ruta) => JSON.parse(readFileSync(ruta, "utf8"));
const NOMBRES = [
  "rescate-comando-v1",
  "rescate-evento-v1",
  "rescate-pregunta-v1",
  "rescate-diagnostico-v1",
  "rescate-plan-v1",
  "rescate-prueba-verificacion-v1",
];

const ajv = new Ajv2020({ allErrors: true, strict: true });
for (const n of ["rescate-comun-v1", ...NOMBRES]) {
  ajv.addSchema(leer(join(dir, `${n}.schema.json`)));
}
const validador = (id) => {
  const v = ajv.getSchema(id);
  assert.ok(v, `no compila o no existe: ${id}`);
  return v;
};
const fixtures = (sub) => {
  const ruta = join(dir, "fixtures", sub);
  return existsSync(ruta) ? readdirSync(ruta).filter((f) => f.endsWith(".json")).sort().map((f) => [f, leer(join(ruta, f))]) : [];
};
const clonar = (o) => JSON.parse(JSON.stringify(o));
const base = (n, archivo) => leer(join(dir, "fixtures", "validos", n, archivo));
const comun = leer(join(dir, "rescate-comun-v1.schema.json")).$defs;

test("los siete schemas compilan en modo estricto y su $id es su archivo", () => {
  for (const n of ["rescate-comun-v1", ...NOMBRES]) {
    assert.equal(leer(join(dir, `${n}.schema.json`)).$id, `${BASE}${n}.schema.json`);
  }
  for (const n of NOMBRES) validador(`${BASE}${n}.schema.json`);
});

// Listas esperadas copiadas de la spec (§7.1, §7.5, §7.6, §12 y §16.1), independientes de los schemas y del PHP.
const ESTADOS = ["creado", "diagnosticando", "diagnostico_fallido", "diagnostico_listo", "preparando_vista_previa_gratis", "vista_previa_gratis_sin_saldo", "vista_previa_gratis_lista", "vista_previa_gratis_despublicada", "vista_previa_gratis_borrada", "esperando_revision_cesar", "esperando_anticipo", "esperando_credencial", "extrayendo", "mapeando", "esperando_cotizacion_complementaria", "esperando_respuesta", "bloqueado", "plan_listo", "transcribiendo", "construyendo_vista_previa", "vista_previa_lista", "ajustando", "intervencion_fuera_de_rondas", "esperando_saldo", "preparando_corte", "esperando_dns", "verificando_corte", "en_produccion", "revertido", "suspendido", "cancelado", "estable"];
const COMANDOS = ["crear_rescate", "cotizacion_emitida", "cotizacion_complementaria_aceptada", "cotizacion_complementaria_rechazada", "aceptaciones_gratis_registradas", "crear_vista_previa_gratis", "autorizar_presupuesto_ia", "despublicar_vista_previa_gratis", "republicar_vista_previa_gratis", "borrar_vista_previa_gratis", "solicitar_migracion_completa", "actualizar_reutilizacion", "aceptaciones_registradas", "pago_registrado", "credencial_entregada", "csv_entregado", "responder_pregunta", "aprobar_plan", "observar_plan", "aprobar_vista_previa", "pedir_ajustes", "intervencion_aprobada", "intervencion_rechazada", "reanudar", "revertir_corte", "cancelar_rescate", "renovar_verificacion", "aprobacion_cliente_registrada"];
const TIPOS = ["estado_cambiado", "diagnostico_listo", "revision_cesar_lista", "pregunta_creada", "pregunta_resuelta", "plan_listo", "vista_previa_lista", "intervencion_requerida", "credencial_validada", "credencial_rechazada", "credencial_borrada", "dns_requerido", "corte_completado", "corte_revertido", "rescate_suspendido", "resultado_no_migrable", "vista_previa_rechazada_tras_rondas", "datos_personales_purgados", "vista_previa_gratis_lista", "consumo_ia", "tope_ia_alcanzado", "vista_previa_gratis_despublicada", "vista_previa_gratis_borrada", "reutilizacion_registrada", "reutilizacion_revocada", "cotizacion_complementaria_requerida", "cotizacion_vencida"];
const GAPS = ["plugin_propio", "modulo_odoo_propio", "campos_propios", "api_no_responde", "datos_inconsistentes", "sitio_renderizado_en_cliente", "medios_en_host_externo", "redireccion_externa", "destino_de_url_huerfana", "limite_alcanzado", "correo_o_integraciones", "ajuste_fuera_de_rondas", "verificacion_perdida", "verificacion_vencida", "origen_sin_https", "solicitud_legal", "no_se_pudo_leer", "borrado_incompleto"];

test("§16.1: cada enum del contrato es exactamente la lista de la spec, en orden y sin vencido", () => {
  assert.deepEqual(comun.estado.enum, ESTADOS);
  assert.deepEqual(comun.codigo_gap.enum, GAPS);
  assert.deepEqual(leer(join(dir, "rescate-comando-v1.schema.json")).properties.comando.enum, COMANDOS);
  assert.deepEqual(leer(join(dir, "rescate-evento-v1.schema.json")).properties.tipo.enum, TIPOS);
  assert.equal(ESTADOS.length, 32);
  assert.equal(ESTADOS.includes("vencido"), false);
});

for (const n of NOMBRES) {
  test(`${n}: todos los fixtures válidos pasan`, () => {
    const lista = fixtures(`validos/${n}`);
    assert.ok(lista.length > 0, `sin fixtures válidos para ${n}`);
    const v = validador(`${BASE}${n}.schema.json`);
    for (const [archivo, dato] of lista) assert.equal(v(dato), true, `${archivo}: ${JSON.stringify(v.errors)}`);
  });
}

test("rescate-comando-v1: hay un fixture válido por cada comando del enum", () => {
  const comandos = leer(join(dir, "rescate-comando-v1.schema.json")).properties.comando.enum;
  const archivos = fixtures("validos/rescate-comando-v1").map(([f]) => f.replace(/\.json$/, ""));
  assert.deepEqual([...archivos].sort(), [...comandos].sort());
});

test("rescate-comando-v1: los once fixtures inválidos se rechazan", () => {
  const lista = fixtures("invalidos/rescate-comando-v1");
  assert.equal(lista.length, 11);
  const v = validador(`${BASE}rescate-comando-v1.schema.json`);
  for (const [archivo, dato] of lista) assert.equal(v(dato), false, `${archivo} debería rechazarse`);
});

const mutaciones = {
  "rescate-diagnostico-v1": ["woocommerce.json", {
    "sin conteos": (d) => { delete d.conteos; },
    "plataforma desconocida": (d) => { d.plataforma.tipo = "wix"; },
    "conteo negativo": (d) => { d.conteos.paginas.valor = -1; },
    "clave extra en la raíz": (d) => { d.extra = 1; },
    "gap fuera del catálogo": (d) => { d.items_persona[0].codigo = "texto_libre"; },
    "sha corto": (d) => { d.sha256 = "abc"; },
    "conteo sin fuente": (d) => { delete d.conteos.pedidos.fuente; },
  }],
  "rescate-plan-v1": ["pagina-1.json", {
    "estado de fila desconocido": (d) => { d.filas[0].estado = "quizas"; },
    "ruta nueva sin barra": (d) => { d.filas[0].destino.ruta_nueva = "contacto"; },
    "sin resumen": (d) => { delete d.resumen; },
    "sin excedentes": (d) => { delete d.excedentes; },
    "excedente negativo": (d) => { d.excedentes.clientes = -1; },
  }],
  "rescate-evento-v1": ["estado-cambiado.json", {
    "tipo desconocido": (d) => { d.tipo = "reembolso_ejecutado"; },
    "cursor cero": (d) => { d.cursor = 0; },
    "estado_cambiado sin estado_nuevo": (d) => { delete d.estado_nuevo; },
    "datos de estado_cambiado con clave extra": (d) => { d.datos.valor = "x"; },
    "estado vencido ya no existe": (d) => { d.estado_nuevo = "vencido"; },
  }],
  "rescate-pregunta-v1": ["url-huerfana.json", {
    "audiencia desconocida": (d) => { d.audiencia = "todos"; },
    "tipo desconocido": (d) => { d.tipo = "libre"; },
  }],
  "rescate-prueba-verificacion-v1": ["dns-txt.json", {
    "once subdominios": (d) => { d.subdominios = Array.from({ length: 11 }, (_, i) => `s${i}.ejemplo.cl`); },
    "método desconocido": (d) => { d.metodo = "email"; },
    "versión 2": (d) => { d.v = 2; },
    "dominio en mayúsculas": (d) => { d.dominio = "Ejemplo.CL"; },
  }],
};

for (const [n, [archivo, casos]] of Object.entries(mutaciones)) {
  for (const [nombre, mutar] of Object.entries(casos)) {
    test(`${n} rechaza: ${nombre}`, () => {
      const d = clonar(base(n, archivo));
      mutar(d);
      assert.equal(validador(`${BASE}${n}.schema.json`)(d), false);
    });
  }
}

const eventoMuta = (archivo, mutar) => {
  const d = clonar(base("rescate-evento-v1", archivo));
  mutar(d);
  return validador(`${BASE}rescate-evento-v1.schema.json`)(d);
};

test("freemium: la vista previa gratis no pasa de 5 páginas y siempre lleva la marca", () => {
  assert.equal(eventoMuta("vista-previa-gratis-lista.json", (d) => { d.datos.paginas_incluidas = 6; }), false);
  assert.equal(eventoMuta("vista-previa-gratis-lista.json", (d) => { d.datos.con_marca = false; }), false);
});

test("§16.4: consumo_ia y tope_ia_alcanzado exigen sus campos; el motor no recibe IPs", () => {
  assert.equal(eventoMuta("consumo-ia.json", (d) => { delete d.datos.autorizado_usd; }), false);
  assert.equal(eventoMuta("consumo-ia.json", (d) => { d.datos.ip = "200.1.2.3"; }), false);
  assert.equal(eventoMuta("tope-ia.json", (d) => { delete d.datos.trabajo_id; }), false);
  assert.equal(eventoMuta("tope-ia.json", (d) => { d.datos.consumido_usd = -0.01; }), false);
  const crear = clonar(base("rescate-comando-v1", "crear_vista_previa_gratis.json"));
  crear.datos.ip_hash = "a".repeat(64);
  assert.equal(validador(`${BASE}rescate-comando-v1.schema.json`)(crear), false);
});

test("§16.6: el borrado de la vista previa gratis exige su constancia", () => {
  assert.equal(eventoMuta("vista-previa-gratis-borrada.json", (d) => { delete d.datos.constancia; }), false);
  assert.equal(eventoMuta("vista-previa-gratis-borrada.json", (d) => { d.datos.motivo = "porque_si"; }), false);
});

test("§16.8: cotizacion_complementaria_requerida exige las seis claves de excedentes", () => {
  assert.equal(eventoMuta("cotizacion-complementaria-requerida.json", (d) => { delete d.datos.excedentes.pedidos; }), false);
  const cot = clonar(base("rescate-comando-v1", "cotizacion_emitida.json"));
  delete cot.datos.cubre;
  assert.equal(validador(`${BASE}rescate-comando-v1.schema.json`)(cot), false);
});

const respuestas = { "error.json": "respuesta_error", "aceptada.json": "respuesta_aceptada", "resumen.json": "resumen_rescate", "pagina-eventos.json": "pagina_eventos" };
for (const [archivo, def] of Object.entries(respuestas)) {
  test(`respuesta ${archivo} cumple comun/${def}`, () => {
    const v = ajv.compile({ $ref: `${BASE}rescate-comun-v1.schema.json#/$defs/${def}` });
    const dato = base("respuestas", archivo);
    assert.equal(v(dato), true, JSON.stringify(v.errors));
  });
}

test("ningún comando ni evento es un reembolso ejecutado por el motor", () => {
  const comandos = leer(join(dir, "rescate-comando-v1.schema.json")).properties.comando.enum;
  const tipos = leer(join(dir, "rescate-evento-v1.schema.json")).properties.tipo.enum;
  assert.equal(comandos.some((c) => c.includes("reembols")), false);
  assert.ok(tipos.includes("resultado_no_migrable") && tipos.includes("vista_previa_rechazada_tras_rondas"));
  assert.equal(tipos.some((t) => t.includes("reembols")), false);
});
```

Verificación (primero en rojo, antes de crear los schemas; después en verde):
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato 2 --rojo 'npm ci --prefix schemas --ignore-scripts --no-audit --no-fund >/dev/null && node --test schemas/test/rescate.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato 2 'npm ci --prefix schemas --ignore-scripts --no-audit --no-fund >/dev/null && node --test schemas/test/rescate.test.mjs && node --test schemas/test/*.test.mjs'
```
Salida esperada: `# fail 0` en las dos corridas de `node --test` y código 0. La línea base de hoy (29-nov) es
`# pass 94` para `schemas/test/*.test.mjs` sin el archivo nuevo. La segunda corrida comprueba que no se rompió ningún
test vecino.

Criterios de aceptación:
- Los 7 schemas compilan con `strict: true` sin desactivar ninguna opción.
- Los fixtures válidos pasan y se rechazan los 11 inválidos más las mutaciones.
- El orden de los enums es exactamente el de las tablas. El test Node y el test PHP de la Tarea 3 los comparan, cada
  uno por su lado, contra listas literales copiadas de la spec, y no entre sí.
- Ningún fixture lleva un secreto real ni una IP.
- Commit: `git commit --only -- schemas/rescate schemas/test/rescate.test.mjs -m "feat(rescate): JSON Schema del contrato rescate-v1 con el camino gratis y fixtures"`.

---

## Tarea 3: Paquete `packages/hefesto-rescate`: esqueleto, migraciones, modelo y enums

Archivos nuevos (todos bajo `packages/hefesto-rescate/`):
- `.gitignore`: dos líneas, `vendor/` y `composer.lock`, igual que `packages/hefesto-php/.gitignore`.
- `composer.json`:
```json
{
    "name": "hefesto/rescate",
    "description": "Motor de «Rescatar mi sitio»: contrato rescate-v1 con el portal, máquina de estados, outbox de eventos y custodia de la clave del cliente.",
    "type": "library",
    "license": "proprietary",
    "require": {
        "php": "^8.4",
        "ext-hash": "*",
        "ext-sodium": "*",
        "hefesto/php": "*@dev",
        "illuminate/cache": "^13.0",
        "illuminate/contracts": "^13.0",
        "illuminate/database": "^13.0",
        "illuminate/http": "^13.0",
        "illuminate/routing": "^13.0",
        "illuminate/support": "^13.0",
        "illuminate/validation": "^13.0"
    },
    "require-dev": {
        "laravel/framework": "^13.0",
        "laravel/pint": "^1.13",
        "orchestra/testbench": "^11.3",
        "pestphp/pest": "^4.7",
        "phpstan/phpstan": "^2.1"
    },
    "repositories": [
        {"type": "path", "url": "../hefesto-php", "options": {"symlink": true}}
    ],
    "autoload": {"psr-4": {"Hefesto\\Rescate\\": "src/"}},
    "autoload-dev": {"psr-4": {"Hefesto\\Rescate\\Tests\\": "tests/"}},
    "extra": {"laravel": {"providers": ["Hefesto\\Rescate\\RescateServiceProvider"]}},
    "minimum-stability": "stable",
    "prefer-stable": true,
    "config": {"sort-packages": true, "allow-plugins": {"pestphp/pest-plugin": true}}
}
```
- `phpunit.xml`: copia de `packages/hefesto-php/phpunit.xml` con el mismo bloque `<php>`. El testsuite es `tests/` y
  `<source>` incluye `src`.
- `phpstan.neon`: `parameters: level: 8, paths: [src, config, routes, database]`. Sin larastan: las propiedades del
  modelo van documentadas con `@property`.
- `config/rescate.php`:
```php
<?php

declare(strict_types=1);

$lista = static fn (string $variable): array => array_values(array_filter(
    array_map('trim', explode(',', (string) env($variable, ''))),
    static fn (string $valor): bool => $valor !== '',
));

return [
    'portal' => [
        // Varios valores separados por coma para rotar sin corte. Cada uno de 32 caracteres o más.
        'tokens' => $lista('HEFESTO_RESCATE_PORTAL_TOKENS'),
        'secretos_firma' => $lista('HEFESTO_RESCATE_PORTAL_FIRMA'),
        'ventana_segundos' => 300,
        'nonce_ttl_segundos' => 600,
        'nonce_store' => env('HEFESTO_RESCATE_NONCE_STORE'),
        'max_cuerpo_bytes' => 1048576,
    ],
];
```
- `database/migrations/2026_11_29_000001_crear_tablas_del_rescate.php`: una migración anónima con cinco tablas.
  - `rescates`:
    - `ulid('id')->primary()` (lo genera el portal).
    - Cadenas: `dominio` 253, `dominio_registrable` 253 con índice, `estado` 40 con índice; nullable `estado_previo`
      40, `etapa_pregunta` 40, `audiencia_pregunta` 10 y `codigo_bloqueo` 64; `revision_cesar` 20 con default
      `no_requerida`.
    - `rondas_ajuste` `unsignedTinyInteger` con default 0; booleanos `insumos_completos` y `datos_purgados`, ambos con
      default false.
    - `json` nullable: `aceptaciones`, `pago_anticipo`, `pago_saldo`, `aprobacion_cliente`, `prueba`, `subdominios` y
      `observaciones`.
    - `timestampTz` nullable: `aceptado_en`, `aceptaciones_gratis_en`, `prueba_vence_en` y `estado_desde`.
    - Freemium (§16):
      - `string('camino', 10)` nullable (`gratis|pagado`) y `string('cuenta_id', 64)` nullable con índice;
      - `json` nullable `aceptaciones_gratis`, `cubre` y `borrado_gratis_solicitado`;
      - `ulid('trabajo_ia_id')` nullable;
      - `decimal('presupuesto_ia_autorizado_usd', 10, 4)` nullable;
      - `boolean('reutilizacion_permitida')` con default false, que es lo que pide §16.7.
      - **No** hay columna de IP: el motor no guarda IPs (§16.4).
    - Custodia (la usa el plan B): `text('credencial_cifrada')`, `string('credencial_tipo', 32)`,
      `string('credencial_kid', 64)` y `json('credencial_borrada')`, todos nullable.
    - `timestampsTz()`.
  - `rescate_eventos`:
    - `unsignedBigInteger('cursor')->primary()`, `ulid('evento_id')->unique()` y
      `ulid('rescate_id')->index()` con FK a `rescates.id` (restrict).
    - `string('tipo', 48)`, `string('estado_nuevo', 40)->nullable()`, `json('datos')` y `timestampTz('ocurrido_en')`.
    - Sin `updated_at`: la tabla es append-only.
  - `rescate_secuencia`: `unsignedTinyInteger('id')->primary()` y `unsignedBigInteger('valor')`. En `up()` se inserta
    la fila `['id' => 1, 'valor' => 0]`.
  - `vistas_previas_gratis` (§16.3.4, la lápida por dominio):
    - `string('dominio_registrable', 253)->primary()`, `ulid('rescate_id')`, `string('cuenta_id', 64)`,
      `timestampTz('creada_en')` y `timestampTz('borrada_en')->nullable()`.
    - **Nunca** se borra una fila: ni al borrar la vista previa ni al cancelar. No lleva FK, para que la lápida
      sobreviva al rescate.
  - `rescate_comandos`:
    - `ulid('idempotencia')->primary()` y `ulid('rescate_id')->index()` con FK.
    - `string('comando', 48)`, `char('sha256', 64)`, `string('actor', 64)->nullable()`,
      `unsignedSmallInteger('codigo_http')`, `json('respuesta')` y `timestampTz('creado_en')`.
  - `down()` borra las cinco tablas en orden inverso.
- `src/RescateServiceProvider.php`: `register()` hace `mergeConfigFrom(__DIR__.'/../config/rescate.php', 'rescate')`.
  `boot()` hace `loadMigrationsFrom(__DIR__.'/../database/migrations')`; las rutas se cargan desde la Tarea 4.
- `src/Estado.php`: `enum Estado: string` con los 32 casos en el orden de la Tarea 2. Sus métodos:
  - `public function espera(?string $audiencia = null): string`, según la columna «Espera» de §7.1 y §16.2:
    - `motor` para `creado, diagnosticando, preparando_vista_previa_gratis, extrayendo, mapeando, transcribiendo,
      construyendo_vista_previa, ajustando, verificando_corte, en_produccion`;
    - `cesar` para `diagnostico_fallido, esperando_revision_cesar, vista_previa_gratis_despublicada, bloqueado,
      preparando_corte, revertido`;
    - `final` para `cancelado, estable`;
    - `$audiencia ?? 'cliente'` para `esperando_respuesta`;
    - `cliente` para el resto.
  - `public function esFinal(): bool`.
  - `public function esGratis(): bool`: true para los 5 estados `*_vista_previa_gratis*`.
- `src/CodigoGap.php`: `enum CodigoGap: string` con los 18 códigos de la Tarea 2, en orden.
- `src/Eventos/TipoEvento.php`: `enum TipoEvento: string` con los 27 tipos, en orden.
- `src/Comandos/Comando.php`: `enum Comando: string` con los 28 comandos, en orden.
- En los cuatro enums, el nombre de cada caso es el valor en PascalCase (`esperando_cotizacion_complementaria` →
  `EsperandoCotizacionComplementaria`, `api_no_responde` → `ApiNoResponde`, `vista_previa_rechazada_tras_rondas` →
  `VistaPreviaRechazadaTrasRondas`). Los tests usan esos nombres.
- `src/Verificacion/Desafio.php` (ajuste 1 del coordinador):
```php
final class Desafio
{
    /** sha256(valor leído sin espacios ASCII en los bordes) comparado en tiempo constante con el desafío de la prueba. */
    public static function coincide(string $valorLeido, string $desafioSha256): bool
    {
        if (preg_match('/^[0-9a-f]{64}$/', $desafioSha256) !== 1) {
            return false;
        }

        return hash_equals($desafioSha256, hash('sha256', trim($valorLeido, " \t\n\r\0\x0B\"")));
    }
}
```
  Se quitan las comillas de los bordes porque un TXT se suele leer entre comillas.
- `src/Ia/ReservaDeIa.php` (§16.4, **solo la interfaz**; la implementación es el `CostGuard` del carril 5):
```php
/**
 * Reserva previa del costo máximo de una llamada al LLM contra el saldo autorizado por el portal para un trabajo.
 * Nunca se llama al LLM sin una reserva concedida. Tras la respuesta se ajusta al costo real y se libera la diferencia.
 */
interface ReservaDeIa
{
    /** Devuelve el id de la reserva, o null si $usdMaximo supera el saldo que queda: entonces no se hace la llamada. */
    public function reservar(string $trabajoId, float $usdMaximo): ?string;

    /** Ajusta la reserva al costo real ($usdReal ≤ lo reservado) y libera la diferencia. */
    public function ajustar(string $reservaId, float $usdReal): void;

    /** Suma saldo autorizado (comando autorizar_presupuesto_ia). */
    public function autorizar(string $trabajoId, float $usd): void;

    public function saldo(string $trabajoId): float;
}
```
  Este plan no enlaza ninguna implementación en el contenedor. Que el carril 5 la enlace se prueba allá.
- `src/Aprendizaje/AlmacenDeAprendizaje.php` (§16.7, interfaz) y `src/Aprendizaje/AprendizajeNulo.php`:
  - `AlmacenDeAprendizaje` expone `public function revocar(string $rescateId): int` (borra los crudos de ese rescate y
    devuelve cuántos).
  - `AprendizajeNulo` es `final` y devuelve 0, porque mientras no exista el carril 5 no se guarda nada.
  - `RescateServiceProvider::register()` hace
    `$this->app->bindIf(AlmacenDeAprendizaje::class, AprendizajeNulo::class)`.
- `src/Modelos/Rescate.php`:
  - `final class Rescate extends Model` con `use HasDeclarativeStateMachine`, `$table = 'rescates'`,
    `$incrementing = false` y `$keyType = 'string'`.
  - `$fillable` con todas las columnas de la tabla, salvo los timestamps.
  - `$hidden = ['credencial_cifrada']`.
  - Casts: `array` para las columnas json; `boolean` para `insumos_completos`, `datos_purgados` y
    `reutilizacion_permitida`; `integer` para `rondas_ajuste`; `decimal:4` para `presupuesto_ia_autorizado_usd`;
    `immutable_datetime` para los `timestampTz`.
  - Un `@property` por columna.
  - `protected static function stateMachinePath(): string` (firma exacta del trait, `HasDeclarativeStateMachine.php:23`:
    estática y `protected`; un método de instancia o con otra visibilidad no cumple el contrato) devuelve
    `dirname(__DIR__, 2).'/resources/maquina/rescate.machine.json'`. El archivo se
    crea en la Tarea 4: en esta tarea **no** se llama a la máquina.
  - `public function cargaDeGuardas(): array` devuelve **exactamente** estas claves, en este orden: `estado_previo,
    etapa_pregunta, audiencia_pregunta, codigo_bloqueo, revision_cesar` (string o null), `rondas_ajuste` (int),
    `tiene_aceptaciones` (`aceptado_en !== null`), `tiene_aprobacion_cliente` (`aprobacion_cliente !== null`),
    `tiene_credencial` (`credencial_cifrada !== null`), `insumos_completos`, `datos_purgados` (bool), `camino`
    (string o null) y `tiene_aceptaciones_gratis` (`aceptaciones_gratis_en !== null`).
  - `protected function stateMachinePayload(): array` devuelve `$this->cargaDeGuardas()`.
  - `public function estadoActual(): Estado` devuelve `Estado::from($this->estado)`.
- `tests/TestCase.php`:
```php
<?php

declare(strict_types=1);

namespace Hefesto\Rescate\Tests;

use Hefesto\Rescate\RescateServiceProvider;
use Orchestra\Testbench\TestCase as Base;

abstract class TestCase extends Base
{
    /** @return list<class-string> */
    protected function getPackageProviders($app): array
    {
        return [RescateServiceProvider::class];
    }

    protected function defineEnvironment($app): void
    {
        $app['config']->set('database.default', 'testing');
        $app['config']->set('database.connections.testing', [
            'driver' => 'sqlite', 'database' => ':memory:', 'prefix' => '', 'foreign_key_constraints' => true,
        ]);
        // Llaves generadas en cada corrida: ningún secreto vive en el repositorio.
        $app['config']->set('rescate.portal.tokens', [bin2hex(random_bytes(24))]);
        $app['config']->set('rescate.portal.secretos_firma', [bin2hex(random_bytes(32)), bin2hex(random_bytes(32))]);
    }
}
```
- `tests/Pest.php`:
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Modelos\Rescate;
use Hefesto\Rescate\Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Str;

pest()->extend(TestCase::class)->use(RefreshDatabase::class)->in('Feature');

function rutaEsquemas(): string
{
    return dirname(__DIR__, 3).'/schemas/rescate';
}

/** @return array<string, mixed> */
function esquema(string $nombre): array
{
    return json_decode((string) file_get_contents(rutaEsquemas().'/'.$nombre.'.schema.json'), true, 512, JSON_THROW_ON_ERROR);
}

/** @param array<string, mixed> $atributos */
function rescate(string $estado = 'creado', array $atributos = []): Rescate
{
    return Rescate::query()->create(array_merge([
        'id' => (string) Str::ulid(),
        'dominio' => 'ejemplo.cl',
        'dominio_registrable' => 'ejemplo.cl',
        'estado' => $estado,
        'estado_desde' => now(),
    ], $atributos));
}
```
- `tests/Feature/EsqueletoTest.php` (pegar tal cual):
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\CodigoGap;
use Hefesto\Rescate\Comandos\Comando;
use Hefesto\Rescate\Estado;
use Hefesto\Rescate\Eventos\TipoEvento;
use Hefesto\Rescate\Verificacion\Desafio;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

it('carga la configuración del paquete', function (): void {
    expect(config('rescate.portal.ventana_segundos'))->toBe(300)
        ->and(config('rescate.portal.nonce_ttl_segundos'))->toBe(600)
        ->and(config('rescate.portal.max_cuerpo_bytes'))->toBe(1048576);
});

it('crea las cinco tablas y siembra la secuencia del cursor en cero', function (): void {
    foreach (['rescates', 'rescate_eventos', 'rescate_secuencia', 'rescate_comandos', 'vistas_previas_gratis'] as $tabla) {
        expect(Schema::hasTable($tabla))->toBeTrue($tabla);
    }
    expect(DB::table('rescate_secuencia')->get()->map(fn ($f) => [(int) $f->id, (int) $f->valor])->all())->toBe([[1, 0]]);
});

it('los enums de PHP son exactamente las listas de la spec, en orden (independientes de los schemas)', function (): void {
    $valores = static fn (string $enum): array => array_map(static fn (\BackedEnum $c) => $c->value, $enum::cases());

    expect($valores(Estado::class))->toBe(['creado', 'diagnosticando', 'diagnostico_fallido', 'diagnostico_listo', 'preparando_vista_previa_gratis', 'vista_previa_gratis_sin_saldo', 'vista_previa_gratis_lista', 'vista_previa_gratis_despublicada', 'vista_previa_gratis_borrada', 'esperando_revision_cesar', 'esperando_anticipo', 'esperando_credencial', 'extrayendo', 'mapeando', 'esperando_cotizacion_complementaria', 'esperando_respuesta', 'bloqueado', 'plan_listo', 'transcribiendo', 'construyendo_vista_previa', 'vista_previa_lista', 'ajustando', 'intervencion_fuera_de_rondas', 'esperando_saldo', 'preparando_corte', 'esperando_dns', 'verificando_corte', 'en_produccion', 'revertido', 'suspendido', 'cancelado', 'estable'])
        ->and($valores(CodigoGap::class))->toBe(['plugin_propio', 'modulo_odoo_propio', 'campos_propios', 'api_no_responde', 'datos_inconsistentes', 'sitio_renderizado_en_cliente', 'medios_en_host_externo', 'redireccion_externa', 'destino_de_url_huerfana', 'limite_alcanzado', 'correo_o_integraciones', 'ajuste_fuera_de_rondas', 'verificacion_perdida', 'verificacion_vencida', 'origen_sin_https', 'solicitud_legal', 'no_se_pudo_leer', 'borrado_incompleto'])
        ->and($valores(TipoEvento::class))->toBe(['estado_cambiado', 'diagnostico_listo', 'revision_cesar_lista', 'pregunta_creada', 'pregunta_resuelta', 'plan_listo', 'vista_previa_lista', 'intervencion_requerida', 'credencial_validada', 'credencial_rechazada', 'credencial_borrada', 'dns_requerido', 'corte_completado', 'corte_revertido', 'rescate_suspendido', 'resultado_no_migrable', 'vista_previa_rechazada_tras_rondas', 'datos_personales_purgados', 'vista_previa_gratis_lista', 'consumo_ia', 'tope_ia_alcanzado', 'vista_previa_gratis_despublicada', 'vista_previa_gratis_borrada', 'reutilizacion_registrada', 'reutilizacion_revocada', 'cotizacion_complementaria_requerida', 'cotizacion_vencida'])
        ->and($valores(Comando::class))->toBe(['crear_rescate', 'cotizacion_emitida', 'cotizacion_complementaria_aceptada', 'cotizacion_complementaria_rechazada', 'aceptaciones_gratis_registradas', 'crear_vista_previa_gratis', 'autorizar_presupuesto_ia', 'despublicar_vista_previa_gratis', 'republicar_vista_previa_gratis', 'borrar_vista_previa_gratis', 'solicitar_migracion_completa', 'actualizar_reutilizacion', 'aceptaciones_registradas', 'pago_registrado', 'credencial_entregada', 'csv_entregado', 'responder_pregunta', 'aprobar_plan', 'observar_plan', 'aprobar_vista_previa', 'pedir_ajustes', 'intervencion_aprobada', 'intervencion_rechazada', 'reanudar', 'revertir_corte', 'cancelar_rescate', 'renovar_verificacion', 'aprobacion_cliente_registrada']);
});

it('la espera de cada estado sigue la columna «Espera» de §7.1', function (): void {
    expect(Estado::Creado->espera())->toBe('motor')
        ->and(Estado::EsperandoCotizacionComplementaria->espera())->toBe('cliente')
        ->and(Estado::Bloqueado->espera())->toBe('cesar')
        ->and(Estado::EsperandoRespuesta->espera('cesar'))->toBe('cesar')
        ->and(Estado::EsperandoRespuesta->espera('cliente'))->toBe('cliente')
        ->and(Estado::Suspendido->espera())->toBe('cliente')
        ->and(Estado::Estable->espera())->toBe('final')
        ->and(Estado::Estable->esFinal())->toBeTrue()
        ->and(Estado::Revertido->esFinal())->toBeFalse();
});

it('la carga de guardas expone solo hechos, nunca la credencial', function (): void {
    $r = rescate('esperando_anticipo', ['credencial_cifrada' => 'cifrado-de-prueba', 'rondas_ajuste' => 1]);

    expect(array_keys($r->cargaDeGuardas()))->toBe([
        'estado_previo', 'etapa_pregunta', 'audiencia_pregunta', 'codigo_bloqueo', 'revision_cesar', 'rondas_ajuste',
        'tiene_aceptaciones', 'tiene_aprobacion_cliente', 'tiene_credencial', 'insumos_completos', 'datos_purgados',
        'camino', 'tiene_aceptaciones_gratis',
    ])
        ->and($r->cargaDeGuardas()['tiene_credencial'])->toBeTrue()
        ->and($r->cargaDeGuardas()['tiene_aceptaciones'])->toBeFalse()
        ->and($r->cargaDeGuardas()['rondas_ajuste'])->toBe(1)
        ->and($r->fresh()->toArray())->not->toHaveKey('credencial_cifrada')
        ->and(json_encode($r->fresh()))->not->toContain('cifrado-de-prueba');
});

it('§16.2: espera de los estados gratis, sin vencido, y la casilla de reutilización nace en false', function (): void {
    expect(Estado::PreparandoVistaPreviaGratis->espera())->toBe('motor')
        ->and(Estado::VistaPreviaGratisSinSaldo->espera())->toBe('cliente')
        ->and(Estado::VistaPreviaGratisLista->espera())->toBe('cliente')
        ->and(Estado::VistaPreviaGratisDespublicada->espera())->toBe('cesar')
        ->and(Estado::VistaPreviaGratisBorrada->espera())->toBe('cliente')
        ->and(Estado::VistaPreviaGratisBorrada->esGratis())->toBeTrue()
        ->and(Estado::DiagnosticoListo->esGratis())->toBeFalse()
        ->and(Estado::tryFrom('vencido'))->toBeNull()
        ->and(rescate()->fresh()->reutilizacion_permitida)->toBeFalse()
        ->and(app(\Hefesto\Rescate\Aprendizaje\AlmacenDeAprendizaje::class)->revocar('X'))->toBe(0);
});

it('la reverificación compara sha256 del valor leído con el desafío, en tiempo constante', function (): void {
    $valor = 'hefesto-verificacion='.bin2hex(random_bytes(16));
    $desafio = hash('sha256', $valor);

    expect(Desafio::coincide($valor, $desafio))->toBeTrue()
        ->and(Desafio::coincide('"'.$valor.'"', $desafio))->toBeTrue()
        ->and(Desafio::coincide("  {$valor}\n", $desafio))->toBeTrue()
        ->and(Desafio::coincide($valor.'x', $desafio))->toBeFalse()
        ->and(Desafio::coincide($valor, strtoupper($desafio)))->toBeFalse()
        ->and(Desafio::coincide($valor, substr($desafio, 0, 63)))->toBeFalse()
        ->and(Desafio::coincide($valor, ''))->toBeFalse()
        ->and(file_get_contents(dirname(__DIR__, 2).'/src/Verificacion/Desafio.php'))->toContain('hash_equals(');
});
```

Verificación:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato 3 'cd packages/hefesto-rescate && composer install --no-interaction --no-progress --prefer-dist && php -d memory_limit=1G vendor/bin/pest --compact tests/Feature/EsqueletoTest.php && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress'
```
Salida esperada: Pest con `7 passed`, PHPStan con `[OK] No errors` y código 0. Antes de implementar, la misma orden
con `--rojo` y solo Pest tiene que fallar.

Criterios de aceptación:
- `composer install` resuelve `hefesto/php` por el repositorio path (`vendor/hefesto/php` es un enlace a
  `../hefesto-php`).
- No se toca `packages/hefesto-php` ni el `composer.json` de la raíz.
- Commit: `git commit --only -- packages/hefesto-rescate -m "feat(rescate): esqueleto del paquete hefesto/rescate con modelo, migraciones y enums del contrato"`.
  `vendor/` y `composer.lock` no entran: están en `.gitignore`.

---

## Tarea 4: Máquina de §7.1 (State declarativo) y outbox de eventos

Archivos nuevos:
- `packages/hefesto-rescate/src/Maquina/DefinicionDeLaMaquina.php`
- `packages/hefesto-rescate/resources/maquina/rescate.machine.json`, generado con la orden de abajo
- `packages/hefesto-rescate/src/Maquina/MaquinaRescate.php`
- `packages/hefesto-rescate/src/Maquina/Detalle.php`
- `packages/hefesto-rescate/src/Maquina/TransicionNoPermitida.php`
- `packages/hefesto-rescate/src/Eventos/RegistroDeEventos.php`
- `packages/hefesto-rescate/src/Modelos/RescateEvento.php`
- `packages/hefesto-rescate/tests/Feature/MaquinaTest.php`
- `packages/hefesto-rescate/tests/Feature/ReferenciaDeLaMaquinaTest.php`
- `packages/hefesto-rescate/tests/Feature/OutboxTest.php`

### 4.1 `DefinicionDeLaMaquina` (fuente de la tabla; el JSON se genera y queda bajo candado de deriva)

```php
final class DefinicionDeLaMaquina
{
    /** T3: etapas que pueden bloquearse; `bloqueado` vuelve a ellas por `estado_previo`. Incluye el camino gratis (§16.2, §16.6). */
    public const array BLOQUEABLES = ['diagnosticando', 'preparando_vista_previa_gratis', 'vista_previa_gratis_sin_saldo', 'vista_previa_gratis_lista', 'vista_previa_gratis_despublicada', 'extrayendo', 'mapeando', 'transcribiendo', 'construyendo_vista_previa', 'verificando_corte', 'preparando_corte', 'esperando_dns'];

    /** T2: estados que esperan al cliente después del anticipo. Los estados gratis no entran (§16.2). */
    public const array SUSPENDIBLES = ['esperando_credencial', 'esperando_cotizacion_complementaria', 'plan_listo', 'vista_previa_lista', 'intervencion_fuera_de_rondas', 'esperando_saldo', 'esperando_dns'];

    /** Etapas que crean preguntas bloqueantes (§7.3), incluida elegir_paginas_gratis (§16.2). */
    public const array ETAPAS_CON_PREGUNTA = ['preparando_vista_previa_gratis', 'extrayendo', 'mapeando', 'transcribiendo'];

    /** Los cinco estados del camino gratis (§16.1). */
    public const array ESTADOS_GRATIS = ['preparando_vista_previa_gratis', 'vista_previa_gratis_sin_saldo', 'vista_previa_gratis_lista', 'vista_previa_gratis_despublicada', 'vista_previa_gratis_borrada'];

    /** @return array<string, mixed> */
    public static function comoArreglo(): array { /* ver tabla */ }

    public static function json(): string
    {
        return json_encode(self::comoArreglo(), JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR)."\n";
    }
}
```

`comoArreglo()` devuelve:
`['format' => Machine::FORMAT, 'machine' => 'Rescate', 'field' => 'estado', 'initial' => 'creado', 'states' => <valores de Estado::cases()>, 'final' => ['cancelado', 'estable'], 'transitions' => [...]]`.

Las transiciones van **en este orden exacto** (113 en total). Cada fila es `{name, from, to}` y solo lleva `guard` y
`emitEvent` si la tabla los pone. En la columna guarda, `eq(c,v)` es `{"field":c,"op":"eq","value":v}`, `ne(c,v)` es
`{"field":c,"op":"ne","value":v}` e `in(c,[...])` es `{"field":c,"op":"in","value":[...]}`.

| # | name | from | to | guard | emitEvent |
|---|---|---|---|---|---|
| 1 | iniciar_diagnostico | creado | diagnosticando |  |  |
| 2 | diagnostico_fallo | diagnosticando | diagnostico_fallido |  |  |
| 3 | diagnostico_completo | diagnosticando | diagnostico_listo |  | diagnostico_listo |
| 4 | reintentar_diagnostico | diagnostico_fallido | diagnosticando |  |  |
| 5 | pedir_revision_cesar | diagnostico_listo | esperando_revision_cesar | eq(revision_cesar,"pendiente") |  |
| 6 | confirmar_revision | esperando_revision_cesar | diagnostico_listo |  | revision_cesar_lista |
| 7 | cotizacion_emitida | diagnostico_listo | esperando_anticipo | in(revision_cesar,["no_requerida","hecha"]) |  |
| 8 | vencer_cotizacion | esperando_anticipo | diagnostico_listo |  | cotizacion_vencida |
| 9 | crear_vista_previa_gratis | diagnostico_listo | preparando_vista_previa_gratis | ne(camino,"pagado"), eq(tiene_aceptaciones_gratis,true) |  |
| 10 | vista_previa_gratis_construida | preparando_vista_previa_gratis | vista_previa_gratis_lista |  | vista_previa_gratis_lista |
| 11 | agotar_saldo_ia | preparando_vista_previa_gratis | vista_previa_gratis_sin_saldo |  | tope_ia_alcanzado |
| 12 | autorizar_presupuesto_ia | vista_previa_gratis_sin_saldo | preparando_vista_previa_gratis |  |  |
| 13 | publicar_parcial_gratis | vista_previa_gratis_sin_saldo | vista_previa_gratis_lista |  | vista_previa_gratis_lista |
| 14 | despublicar_vista_previa_gratis | vista_previa_gratis_lista | vista_previa_gratis_despublicada |  | vista_previa_gratis_despublicada |
| 15 | republicar_vista_previa_gratis | vista_previa_gratis_despublicada | vista_previa_gratis_lista |  |  |
| 16 | borrar_vista_previa_gratis | vista_previa_gratis_lista, vista_previa_gratis_despublicada, vista_previa_gratis_sin_saldo | vista_previa_gratis_borrada |  | vista_previa_gratis_borrada |
| 17 | borrado_incompleto | vista_previa_gratis_lista, vista_previa_gratis_despublicada, vista_previa_gratis_sin_saldo | bloqueado |  |  |
| 18 | solicitar_migracion_completa__revision | diagnostico_listo, preparando_vista_previa_gratis, vista_previa_gratis_sin_saldo, vista_previa_gratis_lista, vista_previa_gratis_despublicada, vista_previa_gratis_borrada | esperando_revision_cesar | eq(revision_cesar,"pendiente") |  |
| 19 | solicitar_migracion_completa | diagnostico_listo, preparando_vista_previa_gratis, vista_previa_gratis_sin_saldo, vista_previa_gratis_lista, vista_previa_gratis_despublicada, vista_previa_gratis_borrada | diagnostico_listo |  |  |
| 20 | pago_anticipo | esperando_anticipo | esperando_credencial | eq(tiene_aceptaciones,true) |  |
| 21 | iniciar_extraccion | esperando_credencial | extrayendo |  |  |
| 22 | extraccion_completa | extrayendo | mapeando |  |  |
| 23 | esperar_respuesta | ETAPAS_CON_PREGUNTA | esperando_respuesta |  | pregunta_creada |
| 24-27 | responder_pregunta__X, con X en ETAPAS_CON_PREGUNTA en orden | esperando_respuesta | X | eq(etapa_pregunta,X) | pregunta_resuelta |
| 28 | mapeo_completo | mapeando | plan_listo |  | plan_listo |
| 29 | mapeo_con_excedentes | mapeando | esperando_cotizacion_complementaria |  | cotizacion_complementaria_requerida |
| 30 | cotizacion_complementaria_aceptada | esperando_cotizacion_complementaria | plan_listo |  | plan_listo |
| 31 | cotizacion_complementaria_rechazada | esperando_cotizacion_complementaria | plan_listo |  | plan_listo |
| 32 | aprobar_plan | plan_listo | transcribiendo |  |  |
| 33 | observar_plan | plan_listo | mapeando |  |  |
| 34 | reabrir_plan | vista_previa_lista | plan_listo |  |  |
| 35 | transcripcion_completa | transcribiendo | construyendo_vista_previa |  |  |
| 36 | vista_previa_construida | construyendo_vista_previa | vista_previa_lista |  | vista_previa_lista |
| 37 | aprobar_vista_previa | vista_previa_lista | esperando_saldo |  |  |
| 38 | pedir_ajustes | vista_previa_lista | ajustando | {"field":"rondas_ajuste","op":"lt","value":2} |  |
| 39 | pedir_ajustes__fuera_de_rondas | vista_previa_lista | intervencion_fuera_de_rondas | {"field":"rondas_ajuste","op":"gte","value":2} | intervencion_requerida |
| 40 | ajuste_listo | ajustando | transcribiendo |  |  |
| 41 | intervencion_aprobada__ajustando | intervencion_fuera_de_rondas | ajustando |  |  |
| 42 | intervencion_rechazada__vista_previa_lista | intervencion_fuera_de_rondas | vista_previa_lista |  |  |
| 43 | pago_saldo | esperando_saldo | preparando_corte |  |  |
| 44 | registrar_corte_listo | preparando_corte | esperando_dns | eq(tiene_aprobacion_cliente,true) |  |
| 45 | dns_detectado | esperando_dns | verificando_corte |  |  |
| 46 | corte_verificado | verificando_corte | en_produccion | eq(tiene_credencial,false) | corte_completado |
| 47 | revertir_corte | verificando_corte, en_produccion | revertido |  | corte_revertido |
| 48 | estabilizar | en_produccion | estable |  |  |
| 49 | reintentar_corte | revertido | esperando_dns |  |  |
| 50 | confirmar_reversion | revertido | cancelado |  |  |
| 51 | bloquear | BLOQUEABLES | bloqueado |  |  |
| 52-63 | resolver_bloqueo__X, con X en BLOQUEABLES en orden | bloqueado | X | eq(estado_previo,X) |  |
| 64-75 | intervencion_aprobada__X, con X en BLOQUEABLES | bloqueado | X | eq(estado_previo,X) |  |
| 76-87 | omitir_y_continuar__X, con X en BLOQUEABLES | bloqueado | X | eq(estado_previo,X) |  |
| 88-99 | renovar_verificacion__X, con X en BLOQUEABLES | bloqueado | X | eq(estado_previo,X), in(codigo_bloqueo,["verificacion_perdida","verificacion_vencida"]) |  |
| 100 | intervencion_rechazada | bloqueado | bloqueado |  |  |
| 101 | suspender | SUSPENDIBLES | suspendido |  | rescate_suspendido |
| 102 | suspender__esperando_respuesta | esperando_respuesta | suspendido | eq(audiencia_pregunta,"cliente"), ne(etapa_pregunta,"preparando_vista_previa_gratis") | rescate_suspendido |
| 103 | reanudar__sin_insumos | suspendido | esperando_credencial | eq(insumos_completos,false) |  |
| 104 | reanudar__extrayendo | suspendido | extrayendo | eq(datos_purgados,true) |  |
| 105-112 | reanudar__X, con X en SUSPENDIBLES + ["esperando_respuesta"] en ese orden | suspendido | X | eq(estado_previo,X) |  |
| 113 | cancelar_rescate | todos los estados no finales, en el orden de Estado | cancelado |  |  |

Notas:
- `vista_previa_gratis_borrada` solo sale por `solicitar_migracion_completa` y por `cancelar_rescate`: «nunca vuelve a
  gratis» (§16.2). La guarda `ne(camino,"pagado")` de `crear_vista_previa_gratis` impide además volver a gratis
  después de pedir la migración completa.
- `cotizacion_complementaria_rechazada` lleva a `plan_listo`. Marcar el excedente como `no_se_migra` con
  `fuera_de_cotizacion` es del carril 4 (§16.8).
- `borrado_incompleto` (§16.6) lo dispara el carril 6 con `CodigoGap::BorradoIncompleto`.
- `bloqueado` vuelve a un estado gratis por `estado_previo`, como a cualquier otra etapa (T3).
- No hay `allowedRoles`: el despachador es el único que traduce comandos a acciones, y cada comando tiene una acción
  fija.

Generar el JSON (en `packages/hefesto-rescate`):
`php -r 'require "vendor/autoload.php"; @mkdir("resources/maquina", 0775, true); file_put_contents("resources/maquina/rescate.machine.json", Hefesto\Rescate\Maquina\DefinicionDeLaMaquina::json());'`

### 4.2 `MaquinaRescate` (el contexto del State)

```php
final readonly class MaquinaRescate
{
    /** Campo de guarda → código del 409 al portal. Cualquier otro campo: transicion_no_permitida. */
    public const array CODIGOS_DE_GUARDA = [
        'revision_cesar' => 'revision_pendiente',
        'tiene_aceptaciones' => 'aceptaciones_pendientes',
        'tiene_aprobacion_cliente' => 'aprobacion_cliente_pendiente',
        'tiene_credencial' => 'borrado_no_verificado',
        'codigo_bloqueo' => 'bloqueo_no_es_de_verificacion',
        'tiene_aceptaciones_gratis' => 'aceptaciones_gratis_faltantes',
    ];

    public function __construct(private RegistroDeEventos $registro) {}

    /**
     * @throws TransicionNoPermitida si ninguna variante de $accion vale en el estado actual
     * @throws \LogicException si $accion no existe en la máquina (error de programación)
     * @throws \InvalidArgumentException si falta el código de bloqueo o la audiencia que la transición exige
     */
    public function aplicar(Rescate $rescate, string $accion, Detalle $detalle = new Detalle): void;
}
```

Algoritmo de `aplicar` (exacto):
1. `candidatas` son las transiciones de `Rescate::stateMachine()->transitions` con `name === $accion` o
   `str_starts_with(name, $accion.'__')`, en el orden del archivo. Si no hay ninguna, se lanza
   `LogicException('accion_desconocida')`.
2. `$desde = $rescate->estado`, `$carga = $rescate->cargaDeGuardas()` y `$ctx = new TransitionContext`. Por cada
   candidata se evalúa `TransitionValidator::validate($machine, $desde, $name, $carga, $ctx)` y la **primera** con
   `ok` es la elegida. Si ninguna vale, el código es el de `CODIGOS_DE_GUARDA[$detail]` del **primer** rechazo
   `GuardFailed` cuyo `detail` esté en ese mapa. Si no hay ninguno así, el código es `transicion_no_permitida`. Se lanza
   `new TransicionNoPermitida($codigo, $desde)` sin escribir nada.
3. Requisitos de `Detalle` según la elegida:
   - Si `to === 'bloqueado'` y `$desde !== 'bloqueado'` y `$detalle->codigoBloqueo === null`, se lanza
     `InvalidArgumentException('falta_codigo_bloqueo')`.
   - Si `to === 'esperando_respuesta'`, `$desde !== 'suspendido'` y `$detalle->audiencia` no está en
     `['cliente', 'cesar']`, se lanza `InvalidArgumentException('falta_audiencia')`.
4. Todo dentro de `DB::connection($rescate->getConnectionName())->transaction(...)`:
   1. `$rescate->transition($name, $ctx)`. Si lanza `TransitionDenied` (otra petición cambió el estado), se hace
      `$rescate->refresh()` y se lanza `new TransicionNoPermitida('transicion_no_permitida', $rescate->estado)`.
   2. Efectos laterales, en este orden:
      - a. Si `to ∈ {bloqueado, suspendido}` y `$desde !== to`: `estado_previo = $desde`.
      - b. Si `to === 'bloqueado'` y `$desde !== 'bloqueado'`: `codigo_bloqueo = $detalle->codigoBloqueo->value`.
      - c. Si `$desde === 'bloqueado'` y `to !== 'bloqueado'`: `estado_previo = null` y `codigo_bloqueo = null`.
      - d. Si `$desde === 'suspendido'`: `estado_previo = null`.
      - e. Si `to === 'esperando_respuesta'` y `$desde !== 'suspendido'`: `etapa_pregunta = $desde` y
        `audiencia_pregunta = $detalle->audiencia`.
      - f. Si `$desde === 'esperando_respuesta'` y `to !== 'suspendido'`: `etapa_pregunta = null` y
        `audiencia_pregunta = null`.
      - g. Si `to === 'ajustando'`: `rondas_ajuste += 1`.
      - g2. Si la transición elegida es `crear_vista_previa_gratis`: `camino = 'gratis'`. Si su nombre empieza por
        `solicitar_migracion_completa`: `camino = 'pagado'`.
      - h. `estado_desde = now()`.
      - Después, `$rescate->save()`.
   3. Eventos, en orden (T9):
      - `estado_cambiado` con `estado_nuevo = to` y `datos = ['estado_anterior' => $desde, 'accion' => $accion, 'espera' => Estado::from(to)->espera($rescate->audiencia_pregunta)]`.
        Si `to === 'bloqueado'` y `$desde !== 'bloqueado'` se agrega `'codigo_bloqueo' => …`.
      - Si la transición tiene `emitEvent`: `TipoEvento::from(emitEvent)` con `datos = $detalle->datosEvento`.
      - Cada `[$tipo, $datos]` de `$detalle->eventosAdicionales`.

`Detalle`:
```php
final readonly class Detalle
{
    /**
     * @param  array<string, mixed>  $datosEvento  datos del evento propio de la transición (emitEvent)
     * @param  list<array{0: TipoEvento, 1: array<string, mixed>}>  $eventosAdicionales
     */
    public function __construct(
        public array $datosEvento = [],
        public ?CodigoGap $codigoBloqueo = null,
        public ?string $audiencia = null,
        public array $eventosAdicionales = [],
    ) {}
}
```

`TransicionNoPermitida extends \RuntimeException` con `public readonly string $codigo` y
`public readonly string $estadoActual`. El mensaje es el código y nada más.

### 4.3 Outbox

- `RescateEvento`: `$table = 'rescate_eventos'`, `$primaryKey = 'cursor'`, `$incrementing = false`,
  `$timestamps = false`, `$fillable` con sus 7 columnas; casts `datos: array`, `cursor: integer` y `ocurrido_en: immutable_datetime`.
  - `public function paraElPortal(): array` devuelve, en este orden: `evento_id, cursor, tipo, rescate_id,
    ocurrido_en` (`->utc()->format('Y-m-d\TH:i:s\Z')`), `estado_nuevo` (solo si no es null) y `datos`. Un `datos`
    vacío se emite como `new \stdClass`.
  - Append-only: el modelo lanza `LogicException('outbox_append_only')` desde los eventos `updating` y `deleting`
    (en `booted()`).
- `RegistroDeEventos::registrar(Rescate $rescate, TipoEvento $tipo, array $datos, ?Estado $estadoNuevo): RescateEvento`.
  `$estadoNuevo` es null en los hechos sin transición (`consumo_ia`, `reutilizacion_revocada`, `reutilizacion_registrada`):
  1. Si `DB::connection(...)->transactionLevel() === 0`, lanza `LogicException('registrar_fuera_de_transaccion')`.
  2. `$fila = DB::table('rescate_secuencia')->where('id', 1)->lockForUpdate()->first()` y `$cursor = (int) $fila->valor + 1`.
  3. Actualiza `valor` a `$cursor`.
  4. Crea la fila con `evento_id = (string) Str::ulid()` y `ocurrido_en = now()`.
  - El candado se mantiene hasta el commit de la transacción externa, así que el orden del cursor es el orden de commit.
- `RegistroDeEventos::registrarHecho(Rescate $rescate, TipoEvento $tipo, array $datos): RescateEvento` abre su propia
  transacción y llama a `registrar(..., null)`. Es la puerta de los carriles 5 y 6 para `consumo_ia` y
  `reutilizacion_registrada`. Rechaza con `InvalidArgumentException('hecho_con_transicion')` los tipos que solo nacen
  de una transición: `estado_cambiado` y todo `emitEvent` de la tabla.

### 4.4 Tests (pegar tal cual)

`tests/Feature/MaquinaTest.php`:
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\CodigoGap;
use Hefesto\Rescate\Estado;
use Hefesto\Rescate\Maquina\DefinicionDeLaMaquina;
use Hefesto\Rescate\Maquina\Detalle;
use Hefesto\Rescate\Maquina\MaquinaRescate;
use Hefesto\Rescate\Maquina\TransicionNoPermitida;
use Hefesto\Rescate\Modelos\Rescate;
use Hefesto\Rescate\Modelos\RescateEvento;

function maquina(): MaquinaRescate
{
    return app(MaquinaRescate::class);
}

const ACEPTADAS_GRATIS = ['aceptaciones_gratis_en' => '2026-11-29T13:55:00Z'];

it('el JSON publicado es el que genera la definición (candado de deriva)', function (): void {
    expect(file_get_contents(dirname(__DIR__, 2).'/resources/maquina/rescate.machine.json'))->toBe(DefinicionDeLaMaquina::json());
});

it('la máquina carga con Hefesto\StateMachine y tiene los 32 estados de §7.1 + §16, sin vencido', function (): void {
    $m = Rescate::stateMachine();

    expect($m->machine)->toBe('Rescate')
        ->and($m->field)->toBe('estado')
        ->and($m->initial)->toBe('creado')
        ->and($m->states)->toBe(array_map(static fn (Estado $e): string => $e->value, Estado::cases()))
        ->and($m->states)->not->toContain('vencido')
        ->and($m->final)->toBe(['cancelado', 'estable'])
        ->and(count($m->transitions))->toBe(113)
        ->and(DefinicionDeLaMaquina::ESTADOS_GRATIS)->toBe(array_values(array_map(
            static fn (Estado $e): string => $e->value,
            array_filter(Estado::cases(), static fn (Estado $e): bool => $e->esGratis()),
        )));
});

dataset('permitidas', [
    'creado → diagnosticando' => ['creado', [], 'iniciar_diagnostico', 'diagnosticando'],
    'diagnóstico falla' => ['diagnosticando', [], 'diagnostico_fallo', 'diagnostico_fallido'],
    'diagnóstico completo' => ['diagnosticando', [], 'diagnostico_completo', 'diagnostico_listo'],
    'César reintenta' => ['diagnostico_fallido', [], 'reintentar_diagnostico', 'diagnosticando'],
    'pide revisión de César' => ['diagnostico_listo', ['revision_cesar' => 'pendiente'], 'pedir_revision_cesar', 'esperando_revision_cesar'],
    'César confirma la revisión' => ['esperando_revision_cesar', ['revision_cesar' => 'hecha'], 'confirmar_revision', 'diagnostico_listo'],
    'cotización sin revisión requerida' => ['diagnostico_listo', ['revision_cesar' => 'no_requerida'], 'cotizacion_emitida', 'esperando_anticipo'],
    'cotización con revisión hecha' => ['diagnostico_listo', ['revision_cesar' => 'hecha'], 'cotizacion_emitida', 'esperando_anticipo'],
    'la cotización vence y vuelve al diagnóstico' => ['esperando_anticipo', [], 'vencer_cotizacion', 'diagnostico_listo'],
    // §16.2: camino gratis
    'crear la vista previa gratis' => ['diagnostico_listo', ACEPTADAS_GRATIS, 'crear_vista_previa_gratis', 'preparando_vista_previa_gratis'],
    'vista previa gratis construida' => ['preparando_vista_previa_gratis', [], 'vista_previa_gratis_construida', 'vista_previa_gratis_lista'],
    'se agota el saldo de IA' => ['preparando_vista_previa_gratis', [], 'agotar_saldo_ia', 'vista_previa_gratis_sin_saldo'],
    'el portal autoriza más saldo' => ['vista_previa_gratis_sin_saldo', [], 'autorizar_presupuesto_ia', 'preparando_vista_previa_gratis'],
    'publicar lo terminado' => ['vista_previa_gratis_sin_saldo', [], 'publicar_parcial_gratis', 'vista_previa_gratis_lista'],
    'despublicar por denuncia' => ['vista_previa_gratis_lista', [], 'despublicar_vista_previa_gratis', 'vista_previa_gratis_despublicada'],
    'César republica' => ['vista_previa_gratis_despublicada', [], 'republicar_vista_previa_gratis', 'vista_previa_gratis_lista'],
    'borrar la lista' => ['vista_previa_gratis_lista', [], 'borrar_vista_previa_gratis', 'vista_previa_gratis_borrada'],
    'borrar la despublicada' => ['vista_previa_gratis_despublicada', [], 'borrar_vista_previa_gratis', 'vista_previa_gratis_borrada'],
    'borrar la sin saldo' => ['vista_previa_gratis_sin_saldo', [], 'borrar_vista_previa_gratis', 'vista_previa_gratis_borrada'],
    'migración completa con ítems para César' => ['vista_previa_gratis_lista', ['revision_cesar' => 'pendiente'], 'solicitar_migracion_completa', 'esperando_revision_cesar'],
    // camino pagado
    'anticipo con aceptaciones' => ['esperando_anticipo', ['aceptado_en' => '2026-11-29T14:00:00Z'], 'pago_anticipo', 'esperando_credencial'],
    'empieza la extracción' => ['esperando_credencial', [], 'iniciar_extraccion', 'extrayendo'],
    'extracción completa' => ['extrayendo', [], 'extraccion_completa', 'mapeando'],
    'responder vuelve a la vista previa gratis' => ['esperando_respuesta', ['etapa_pregunta' => 'preparando_vista_previa_gratis', 'audiencia_pregunta' => 'cliente'], 'responder_pregunta', 'preparando_vista_previa_gratis'],
    'responder vuelve a extrayendo' => ['esperando_respuesta', ['etapa_pregunta' => 'extrayendo', 'audiencia_pregunta' => 'cliente'], 'responder_pregunta', 'extrayendo'],
    'responder vuelve a mapeando' => ['esperando_respuesta', ['etapa_pregunta' => 'mapeando', 'audiencia_pregunta' => 'cesar'], 'responder_pregunta', 'mapeando'],
    'responder vuelve a transcribiendo' => ['esperando_respuesta', ['etapa_pregunta' => 'transcribiendo', 'audiencia_pregunta' => 'cliente'], 'responder_pregunta', 'transcribiendo'],
    'plan sin excedentes' => ['mapeando', [], 'mapeo_completo', 'plan_listo'],
    'plan con excedentes' => ['mapeando', [], 'mapeo_con_excedentes', 'esperando_cotizacion_complementaria'],
    'complementaria aceptada' => ['esperando_cotizacion_complementaria', [], 'cotizacion_complementaria_aceptada', 'plan_listo'],
    'complementaria rechazada sigue sin el excedente' => ['esperando_cotizacion_complementaria', [], 'cotizacion_complementaria_rechazada', 'plan_listo'],
    'aprobar plan' => ['plan_listo', [], 'aprobar_plan', 'transcribiendo'],
    'observar plan' => ['plan_listo', [], 'observar_plan', 'mapeando'],
    'cambio de plan desde la vista previa' => ['vista_previa_lista', [], 'reabrir_plan', 'plan_listo'],
    'transcripción completa' => ['transcribiendo', [], 'transcripcion_completa', 'construyendo_vista_previa'],
    'vista previa construida' => ['construyendo_vista_previa', [], 'vista_previa_construida', 'vista_previa_lista'],
    'aprobar vista previa' => ['vista_previa_lista', [], 'aprobar_vista_previa', 'esperando_saldo'],
    'primera ronda de ajustes' => ['vista_previa_lista', ['rondas_ajuste' => 0], 'pedir_ajustes', 'ajustando'],
    'segunda ronda de ajustes' => ['vista_previa_lista', ['rondas_ajuste' => 1], 'pedir_ajustes', 'ajustando'],
    'tercera ronda: fuera de rondas' => ['vista_previa_lista', ['rondas_ajuste' => 2], 'pedir_ajustes', 'intervencion_fuera_de_rondas'],
    'ajuste listo' => ['ajustando', [], 'ajuste_listo', 'transcribiendo'],
    'intervención aprobada fuera de rondas' => ['intervencion_fuera_de_rondas', ['rondas_ajuste' => 2], 'intervencion_aprobada', 'ajustando'],
    'intervención rechazada fuera de rondas' => ['intervencion_fuera_de_rondas', [], 'intervencion_rechazada', 'vista_previa_lista'],
    'saldo' => ['esperando_saldo', [], 'pago_saldo', 'preparando_corte'],
    'corte listo con aprobación del cliente' => ['preparando_corte', ['aprobacion_cliente' => ['firmante' => 'usr_1']], 'registrar_corte_listo', 'esperando_dns'],
    'DNS detectado' => ['esperando_dns', [], 'dns_detectado', 'verificando_corte'],
    'corte verificado con la clave ya borrada' => ['verificando_corte', [], 'corte_verificado', 'en_produccion'],
    'revertir al verificar' => ['verificando_corte', [], 'revertir_corte', 'revertido'],
    'revertir en producción' => ['en_produccion', [], 'revertir_corte', 'revertido'],
    'día 14' => ['en_produccion', [], 'estabilizar', 'estable'],
    'nuevo intento tras revertir' => ['revertido', [], 'reintentar_corte', 'esperando_dns'],
    'César confirma la reversión' => ['revertido', [], 'confirmar_reversion', 'cancelado'],
    'intervención rechazada deja bloqueado' => ['bloqueado', ['estado_previo' => 'extrayendo', 'codigo_bloqueo' => 'plugin_propio'], 'intervencion_rechazada', 'bloqueado'],
    'reanudar sin insumos pide la clave' => ['suspendido', ['estado_previo' => 'plan_listo', 'insumos_completos' => false], 'reanudar', 'esperando_credencial'],
    'reanudar con datos purgados re-extrae' => ['suspendido', ['estado_previo' => 'plan_listo', 'insumos_completos' => true, 'datos_purgados' => true], 'reanudar', 'extrayendo'],
    'suspende una pregunta del cliente' => ['esperando_respuesta', ['etapa_pregunta' => 'mapeando', 'audiencia_pregunta' => 'cliente'], 'suspender', 'suspendido'],
]);

it('aplica cada transición de §7.1 y §16.2', function (string $desde, array $atributos, string $accion, string $hacia): void {
    $r = rescate($desde, $atributos);
    maquina()->aplicar($r, $accion);

    expect($r->fresh()->estado)->toBe($hacia);
})->with('permitidas');

it('§16.2: la migración completa vale desde diagnostico_listo y desde todo estado gratis, y marca el camino pagado', function (string $desde): void {
    $r = rescate($desde, ['camino' => $desde === 'diagnostico_listo' ? null : 'gratis']);
    maquina()->aplicar($r, 'solicitar_migracion_completa');

    expect($r->fresh()->estado)->toBe('diagnostico_listo')->and($r->fresh()->camino)->toBe('pagado');
})->with(['diagnostico_listo', ...DefinicionDeLaMaquina::ESTADOS_GRATIS]);

it('§16.2: crear la vista previa gratis marca el camino gratis', function (): void {
    $r = rescate('diagnostico_listo', ACEPTADAS_GRATIS);
    maquina()->aplicar($r, 'crear_vista_previa_gratis');

    expect($r->fresh()->camino)->toBe('gratis');
});

dataset('denegadas', [
    'cotización con revisión pendiente' => ['diagnostico_listo', ['revision_cesar' => 'pendiente'], 'cotizacion_emitida', 'revision_pendiente'],
    'anticipo sin aceptaciones (Ley 17.336)' => ['esperando_anticipo', [], 'pago_anticipo', 'aceptaciones_pendientes'],
    'corte listo sin aprobación del cliente' => ['preparando_corte', [], 'registrar_corte_listo', 'aprobacion_cliente_pendiente'],
    'producción sin borrar la clave' => ['verificando_corte', ['credencial_cifrada' => 'cifrado'], 'corte_verificado', 'borrado_no_verificado'],
    'renovar verificación de un bloqueo ajeno' => ['bloqueado', ['estado_previo' => 'extrayendo', 'codigo_bloqueo' => 'plugin_propio'], 'renovar_verificacion', 'bloqueo_no_es_de_verificacion'],
    'suspender una pregunta de César' => ['esperando_respuesta', ['etapa_pregunta' => 'mapeando', 'audiencia_pregunta' => 'cesar'], 'suspender', 'transicion_no_permitida'],
    'suspender una etapa del motor' => ['extrayendo', [], 'suspender', 'transicion_no_permitida'],
    'suspender antes del anticipo' => ['diagnostico_listo', [], 'suspender', 'transicion_no_permitida'],
    'aprobar plan mientras extrae' => ['extrayendo', [], 'aprobar_plan', 'transicion_no_permitida'],
    'saldo antes del anticipo' => ['esperando_anticipo', [], 'pago_saldo', 'transicion_no_permitida'],
    'ajustes mientras ajusta' => ['ajustando', [], 'pedir_ajustes', 'transicion_no_permitida'],
    'diagnóstico dos veces' => ['diagnosticando', [], 'iniciar_diagnostico', 'transicion_no_permitida'],
    'responder sin etapa' => ['esperando_respuesta', [], 'responder_pregunta', 'transicion_no_permitida'],
    'resolver sin estado previo' => ['bloqueado', [], 'resolver_bloqueo', 'transicion_no_permitida'],
    'vencer una cotización que no está esperando' => ['diagnostico_listo', [], 'vencer_cotizacion', 'transicion_no_permitida'],
    'vencer después del anticipo' => ['esperando_credencial', [], 'vencer_cotizacion', 'transicion_no_permitida'],
    'revertir antes del DNS' => ['esperando_dns', [], 'revertir_corte', 'transicion_no_permitida'],
    'confirmar revisión sin pedirla' => ['diagnostico_listo', [], 'confirmar_revision', 'transicion_no_permitida'],
    'cancelar un rescate estable' => ['estable', [], 'cancelar_rescate', 'transicion_no_permitida'],
    'reanudar sin estar suspendido' => ['plan_listo', [], 'reanudar', 'transicion_no_permitida'],
    // §16.8
    'complementaria aceptada sin excedentes' => ['plan_listo', [], 'cotizacion_complementaria_aceptada', 'transicion_no_permitida'],
    'complementaria rechazada sin excedentes' => ['plan_listo', [], 'cotizacion_complementaria_rechazada', 'transicion_no_permitida'],
    'complementaria aceptada durante el mapeo' => ['mapeando', [], 'cotizacion_complementaria_aceptada', 'transicion_no_permitida'],
    'aprobar plan con cotización complementaria pendiente' => ['esperando_cotizacion_complementaria', [], 'aprobar_plan', 'transicion_no_permitida'],
    'mapeo con excedentes fuera de mapeando' => ['plan_listo', [], 'mapeo_con_excedentes', 'transicion_no_permitida'],
    // §16.2 y §16.3: camino gratis
    'gratis sin las cuatro aceptaciones' => ['diagnostico_listo', [], 'crear_vista_previa_gratis', 'aceptaciones_gratis_faltantes'],
    'gratis después de pedir la migración completa' => ['diagnostico_listo', ACEPTADAS_GRATIS + ['camino' => 'pagado'], 'crear_vista_previa_gratis', 'transicion_no_permitida'],
    'gratis desde una vista previa borrada (nunca vuelve)' => ['vista_previa_gratis_borrada', ACEPTADAS_GRATIS, 'crear_vista_previa_gratis', 'transicion_no_permitida'],
    'gratis desde el anticipo' => ['esperando_anticipo', ACEPTADAS_GRATIS, 'crear_vista_previa_gratis', 'transicion_no_permitida'],
    'borrada no republica' => ['vista_previa_gratis_borrada', [], 'republicar_vista_previa_gratis', 'transicion_no_permitida'],
    'borrada no se cotiza sin pedir la migración' => ['vista_previa_gratis_borrada', [], 'cotizacion_emitida', 'transicion_no_permitida'],
    'lista no se cotiza sin pedir la migración' => ['vista_previa_gratis_lista', [], 'cotizacion_emitida', 'transicion_no_permitida'],
    'republicar algo publicado' => ['vista_previa_gratis_lista', [], 'republicar_vista_previa_gratis', 'transicion_no_permitida'],
    'despublicar sin publicar' => ['vista_previa_gratis_sin_saldo', [], 'despublicar_vista_previa_gratis', 'transicion_no_permitida'],
    'autorizar saldo sin estar pausada' => ['vista_previa_gratis_lista', [], 'autorizar_presupuesto_ia', 'transicion_no_permitida'],
    'publicar parcial mientras prepara' => ['preparando_vista_previa_gratis', [], 'publicar_parcial_gratis', 'transicion_no_permitida'],
    'borrar mientras prepara' => ['preparando_vista_previa_gratis', [], 'borrar_vista_previa_gratis', 'transicion_no_permitida'],
    'borrar dos veces' => ['vista_previa_gratis_borrada', [], 'borrar_vista_previa_gratis', 'transicion_no_permitida'],
    'borrar una vista previa pagada' => ['vista_previa_lista', [], 'borrar_vista_previa_gratis', 'transicion_no_permitida'],
    'gratis no salta al anticipo' => ['vista_previa_gratis_lista', [], 'pago_anticipo', 'transicion_no_permitida'],
    'gratis no extrae con clave' => ['vista_previa_gratis_lista', [], 'iniciar_extraccion', 'transicion_no_permitida'],
    'gratis lista no se suspende' => ['vista_previa_gratis_lista', [], 'suspender', 'transicion_no_permitida'],
    'gratis sin saldo no se suspende' => ['vista_previa_gratis_sin_saldo', [], 'suspender', 'transicion_no_permitida'],
    'gratis borrada no se suspende' => ['vista_previa_gratis_borrada', [], 'suspender', 'transicion_no_permitida'],
    'pregunta del gratis no se suspende' => ['esperando_respuesta', ['etapa_pregunta' => 'preparando_vista_previa_gratis', 'audiencia_pregunta' => 'cliente'], 'suspender', 'transicion_no_permitida'],
    'migración completa desde el plan' => ['plan_listo', [], 'solicitar_migracion_completa', 'transicion_no_permitida'],
]);

it('rechaza las transiciones no listadas sin tocar el estado ni el outbox', function (string $desde, array $atributos, string $accion, string $codigo): void {
    $r = rescate($desde, $atributos);

    expect(fn () => maquina()->aplicar($r, $accion))->toThrow(function (TransicionNoPermitida $e) use ($codigo, $desde): void {
        expect($e->codigo)->toBe($codigo)->and($e->estadoActual)->toBe($desde)->and($e->getMessage())->toBe($codigo);
    });
    expect($r->fresh()->estado)->toBe($desde)
        ->and(RescateEvento::query()->count())->toBe(0);
})->with('denegadas');

it('una acción que no existe es un error de programación', function (): void {
    expect(fn () => maquina()->aplicar(rescate(), 'volar'))->toThrow(LogicException::class, 'accion_desconocida')
        ->and(fn () => maquina()->aplicar(rescate('diagnostico_listo'), 'vencer'))->toThrow(LogicException::class, 'accion_desconocida');
});

it('T1: cancelar vale desde todo estado no final', function (Estado $estado): void {
    $r = rescate($estado->value);
    maquina()->aplicar($r, 'cancelar_rescate');

    expect($r->fresh()->estado)->toBe('cancelado');
})->with(array_values(array_filter(Estado::cases(), static fn (Estado $e): bool => ! $e->esFinal())));

it('ningún estado final tiene salida', function (string $final): void {
    foreach (Rescate::stateMachine()->transitions as $nombre => $t) {
        expect(in_array($final, $t->from, true))->toBeFalse("{$nombre} sale de {$final}");
    }
})->with(['cancelado', 'estable']);

it('T3: bloquear guarda la etapa y el código, y cada salida de César vuelve a ella', function (string $etapa, string $salida): void {
    $r = rescate($etapa);
    maquina()->aplicar($r, 'bloquear', new Detalle(codigoBloqueo: CodigoGap::ApiNoResponde));
    $r->refresh();
    expect($r->estado)->toBe('bloqueado')->and($r->estado_previo)->toBe($etapa)->and($r->codigo_bloqueo)->toBe('api_no_responde');

    maquina()->aplicar($r, $salida);
    $r->refresh();
    expect($r->estado)->toBe($etapa)->and($r->estado_previo)->toBeNull()->and($r->codigo_bloqueo)->toBeNull();
})->with(DefinicionDeLaMaquina::BLOQUEABLES)->with(['resolver_bloqueo', 'intervencion_aprobada', 'omitir_y_continuar']);

it('§16.6: un borrado incompleto bloquea y César vuelve al estado gratis', function (string $estado): void {
    $r = rescate($estado);
    maquina()->aplicar($r, 'borrado_incompleto', new Detalle(codigoBloqueo: CodigoGap::BorradoIncompleto));
    expect($r->fresh()->estado)->toBe('bloqueado')->and($r->fresh()->codigo_bloqueo)->toBe('borrado_incompleto');

    maquina()->aplicar($r, 'resolver_bloqueo');
    expect($r->fresh()->estado)->toBe($estado);
})->with(['vista_previa_gratis_lista', 'vista_previa_gratis_despublicada', 'vista_previa_gratis_sin_saldo']);

it('T3: renovar la verificación vuelve a la etapa si el bloqueo es de verificación', function (string $codigo): void {
    $r = rescate('extrayendo');
    maquina()->aplicar($r, 'bloquear', new Detalle(codigoBloqueo: CodigoGap::from($codigo)));
    maquina()->aplicar($r, 'renovar_verificacion');

    expect($r->fresh()->estado)->toBe('extrayendo');
})->with(['verificacion_perdida', 'verificacion_vencida']);

it('bloquear sin código o preguntar sin audiencia es un error del llamador', function (): void {
    expect(fn () => maquina()->aplicar(rescate('extrayendo'), 'bloquear'))->toThrow(InvalidArgumentException::class, 'falta_codigo_bloqueo')
        ->and(fn () => maquina()->aplicar(rescate('mapeando'), 'esperar_respuesta'))->toThrow(InvalidArgumentException::class, 'falta_audiencia')
        ->and(RescateEvento::query()->count())->toBe(0);
});

it('§7.3: una pregunta bloqueante vuelve a la etapa que la creó', function (string $etapa): void {
    $r = rescate($etapa);
    maquina()->aplicar($r, 'esperar_respuesta', new Detalle(audiencia: 'cesar'));
    $r->refresh();
    expect($r->estado)->toBe('esperando_respuesta')->and($r->etapa_pregunta)->toBe($etapa)->and($r->audiencia_pregunta)->toBe('cesar');

    maquina()->aplicar($r, 'responder_pregunta');
    $r->refresh();
    expect($r->estado)->toBe($etapa)->and($r->etapa_pregunta)->toBeNull()->and($r->audiencia_pregunta)->toBeNull();
})->with(DefinicionDeLaMaquina::ETAPAS_CON_PREGUNTA);

it('T2: suspender y reanudar vuelve al punto exacto si los datos siguen ahí', function (string $estado): void {
    $r = rescate($estado, ['insumos_completos' => true]);
    maquina()->aplicar($r, 'suspender');
    $r->refresh();
    expect($r->estado)->toBe('suspendido')->and($r->estado_previo)->toBe($estado);

    maquina()->aplicar($r, 'reanudar');
    $r->refresh();
    expect($r->estado)->toBe($estado)->and($r->estado_previo)->toBeNull();
})->with(DefinicionDeLaMaquina::SUSPENDIBLES);

it('T2: ningún estado gratis es suspendible', function (): void {
    expect(array_intersect(DefinicionDeLaMaquina::SUSPENDIBLES, DefinicionDeLaMaquina::ESTADOS_GRATIS))->toBe([]);
});

it('T2: una pregunta del cliente suspendida conserva su etapa al reanudar', function (): void {
    $r = rescate('mapeando', ['insumos_completos' => true]);
    maquina()->aplicar($r, 'esperar_respuesta', new Detalle(audiencia: 'cliente'));
    maquina()->aplicar($r, 'suspender');
    maquina()->aplicar($r, 'reanudar');
    $r->refresh();
    expect($r->estado)->toBe('esperando_respuesta')->and($r->etapa_pregunta)->toBe('mapeando');

    maquina()->aplicar($r, 'responder_pregunta');
    expect($r->fresh()->estado)->toBe('mapeando');
});

it('T6: las rondas de ajuste se cuentan al entrar a ajustando', function (): void {
    $r = rescate('vista_previa_lista');
    maquina()->aplicar($r, 'pedir_ajustes');
    expect($r->fresh()->rondas_ajuste)->toBe(1);
    maquina()->aplicar($r, 'ajuste_listo');
    maquina()->aplicar($r, 'transcripcion_completa');
    maquina()->aplicar($r, 'vista_previa_construida');
    maquina()->aplicar($r, 'pedir_ajustes');
    expect($r->fresh()->rondas_ajuste)->toBe(2);
    $r->refresh()->forceFill(['estado' => 'vista_previa_lista'])->save();
    maquina()->aplicar($r, 'pedir_ajustes');
    expect($r->fresh()->estado)->toBe('intervencion_fuera_de_rondas')->and($r->fresh()->rondas_ajuste)->toBe(2);
});

it('un modelo desactualizado no pisa una transición concurrente', function (): void {
    $a = rescate('plan_listo');
    $b = Rescate::query()->findOrFail($a->id);
    maquina()->aplicar($a, 'aprobar_plan');

    expect(fn () => maquina()->aplicar($b, 'observar_plan'))->toThrow(function (TransicionNoPermitida $e): void {
        expect($e->codigo)->toBe('transicion_no_permitida')->and($e->estadoActual)->toBe('transcribiendo');
    });
    expect($a->fresh()->estado)->toBe('transcribiendo')
        ->and(RescateEvento::query()->where('tipo', 'estado_cambiado')->count())->toBe(1);
});

it('actualiza estado_desde en cada transición', function (): void {
    $this->travelTo(now()->subDay());
    $r = rescate('creado');
    $this->travelBack();
    maquina()->aplicar($r, 'iniciar_diagnostico');

    expect($r->fresh()->estado_desde->diffInSeconds(now()))->toBeLessThan(5);
});
```

`tests/Feature/ReferenciaDeLaMaquinaTest.php` (pegar tal cual). Es una referencia **independiente**: la tabla
§4.1 escrita entera, con las variantes ya expandidas y sin usar `DefinicionDeLaMaquina` ni sus constantes. Un error en
una sola transición (nombre, origen, destino, guarda o evento) la hace fallar, aunque se conserve el conteo.
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Modelos\Rescate;
use Hefesto\StateMachine\Condition;
use Hefesto\StateMachine\Transition;

const NO_FINALES = ['creado', 'diagnosticando', 'diagnostico_fallido', 'diagnostico_listo', 'preparando_vista_previa_gratis', 'vista_previa_gratis_sin_saldo', 'vista_previa_gratis_lista', 'vista_previa_gratis_despublicada', 'vista_previa_gratis_borrada', 'esperando_revision_cesar', 'esperando_anticipo', 'esperando_credencial', 'extrayendo', 'mapeando', 'esperando_cotizacion_complementaria', 'esperando_respuesta', 'bloqueado', 'plan_listo', 'transcribiendo', 'construyendo_vista_previa', 'vista_previa_lista', 'ajustando', 'intervencion_fuera_de_rondas', 'esperando_saldo', 'preparando_corte', 'esperando_dns', 'verificando_corte', 'en_produccion', 'revertido', 'suspendido'];

/** [nombre, origen, destino, guarda [[campo, op, valor]], evento] en el orden exacto del archivo. */
const REFERENCIA_MAQUINA = [
    ['iniciar_diagnostico', ['creado'], 'diagnosticando', [], null],
    ['diagnostico_fallo', ['diagnosticando'], 'diagnostico_fallido', [], null],
    ['diagnostico_completo', ['diagnosticando'], 'diagnostico_listo', [], 'diagnostico_listo'],
    ['reintentar_diagnostico', ['diagnostico_fallido'], 'diagnosticando', [], null],
    ['pedir_revision_cesar', ['diagnostico_listo'], 'esperando_revision_cesar', [['revision_cesar', 'eq', 'pendiente']], null],
    ['confirmar_revision', ['esperando_revision_cesar'], 'diagnostico_listo', [], 'revision_cesar_lista'],
    ['cotizacion_emitida', ['diagnostico_listo'], 'esperando_anticipo', [['revision_cesar', 'in', ['no_requerida', 'hecha']]], null],
    ['vencer_cotizacion', ['esperando_anticipo'], 'diagnostico_listo', [], 'cotizacion_vencida'],
    ['crear_vista_previa_gratis', ['diagnostico_listo'], 'preparando_vista_previa_gratis', [['camino', 'ne', 'pagado'], ['tiene_aceptaciones_gratis', 'eq', true]], null],
    ['vista_previa_gratis_construida', ['preparando_vista_previa_gratis'], 'vista_previa_gratis_lista', [], 'vista_previa_gratis_lista'],
    ['agotar_saldo_ia', ['preparando_vista_previa_gratis'], 'vista_previa_gratis_sin_saldo', [], 'tope_ia_alcanzado'],
    ['autorizar_presupuesto_ia', ['vista_previa_gratis_sin_saldo'], 'preparando_vista_previa_gratis', [], null],
    ['publicar_parcial_gratis', ['vista_previa_gratis_sin_saldo'], 'vista_previa_gratis_lista', [], 'vista_previa_gratis_lista'],
    ['despublicar_vista_previa_gratis', ['vista_previa_gratis_lista'], 'vista_previa_gratis_despublicada', [], 'vista_previa_gratis_despublicada'],
    ['republicar_vista_previa_gratis', ['vista_previa_gratis_despublicada'], 'vista_previa_gratis_lista', [], null],
    ['borrar_vista_previa_gratis', ['vista_previa_gratis_lista', 'vista_previa_gratis_despublicada', 'vista_previa_gratis_sin_saldo'], 'vista_previa_gratis_borrada', [], 'vista_previa_gratis_borrada'],
    ['borrado_incompleto', ['vista_previa_gratis_lista', 'vista_previa_gratis_despublicada', 'vista_previa_gratis_sin_saldo'], 'bloqueado', [], null],
    ['solicitar_migracion_completa__revision', ['diagnostico_listo', 'preparando_vista_previa_gratis', 'vista_previa_gratis_sin_saldo', 'vista_previa_gratis_lista', 'vista_previa_gratis_despublicada', 'vista_previa_gratis_borrada'], 'esperando_revision_cesar', [['revision_cesar', 'eq', 'pendiente']], null],
    ['solicitar_migracion_completa', ['diagnostico_listo', 'preparando_vista_previa_gratis', 'vista_previa_gratis_sin_saldo', 'vista_previa_gratis_lista', 'vista_previa_gratis_despublicada', 'vista_previa_gratis_borrada'], 'diagnostico_listo', [], null],
    ['pago_anticipo', ['esperando_anticipo'], 'esperando_credencial', [['tiene_aceptaciones', 'eq', true]], null],
    ['iniciar_extraccion', ['esperando_credencial'], 'extrayendo', [], null],
    ['extraccion_completa', ['extrayendo'], 'mapeando', [], null],
    ['esperar_respuesta', ['preparando_vista_previa_gratis', 'extrayendo', 'mapeando', 'transcribiendo'], 'esperando_respuesta', [], 'pregunta_creada'],
    ['responder_pregunta__preparando_vista_previa_gratis', ['esperando_respuesta'], 'preparando_vista_previa_gratis', [['etapa_pregunta', 'eq', 'preparando_vista_previa_gratis']], 'pregunta_resuelta'],
    ['responder_pregunta__extrayendo', ['esperando_respuesta'], 'extrayendo', [['etapa_pregunta', 'eq', 'extrayendo']], 'pregunta_resuelta'],
    ['responder_pregunta__mapeando', ['esperando_respuesta'], 'mapeando', [['etapa_pregunta', 'eq', 'mapeando']], 'pregunta_resuelta'],
    ['responder_pregunta__transcribiendo', ['esperando_respuesta'], 'transcribiendo', [['etapa_pregunta', 'eq', 'transcribiendo']], 'pregunta_resuelta'],
    ['mapeo_completo', ['mapeando'], 'plan_listo', [], 'plan_listo'],
    ['mapeo_con_excedentes', ['mapeando'], 'esperando_cotizacion_complementaria', [], 'cotizacion_complementaria_requerida'],
    ['cotizacion_complementaria_aceptada', ['esperando_cotizacion_complementaria'], 'plan_listo', [], 'plan_listo'],
    ['cotizacion_complementaria_rechazada', ['esperando_cotizacion_complementaria'], 'plan_listo', [], 'plan_listo'],
    ['aprobar_plan', ['plan_listo'], 'transcribiendo', [], null],
    ['observar_plan', ['plan_listo'], 'mapeando', [], null],
    ['reabrir_plan', ['vista_previa_lista'], 'plan_listo', [], null],
    ['transcripcion_completa', ['transcribiendo'], 'construyendo_vista_previa', [], null],
    ['vista_previa_construida', ['construyendo_vista_previa'], 'vista_previa_lista', [], 'vista_previa_lista'],
    ['aprobar_vista_previa', ['vista_previa_lista'], 'esperando_saldo', [], null],
    ['pedir_ajustes', ['vista_previa_lista'], 'ajustando', [['rondas_ajuste', 'lt', 2]], null],
    ['pedir_ajustes__fuera_de_rondas', ['vista_previa_lista'], 'intervencion_fuera_de_rondas', [['rondas_ajuste', 'gte', 2]], 'intervencion_requerida'],
    ['ajuste_listo', ['ajustando'], 'transcribiendo', [], null],
    ['intervencion_aprobada__ajustando', ['intervencion_fuera_de_rondas'], 'ajustando', [], null],
    ['intervencion_rechazada__vista_previa_lista', ['intervencion_fuera_de_rondas'], 'vista_previa_lista', [], null],
    ['pago_saldo', ['esperando_saldo'], 'preparando_corte', [], null],
    ['registrar_corte_listo', ['preparando_corte'], 'esperando_dns', [['tiene_aprobacion_cliente', 'eq', true]], null],
    ['dns_detectado', ['esperando_dns'], 'verificando_corte', [], null],
    ['corte_verificado', ['verificando_corte'], 'en_produccion', [['tiene_credencial', 'eq', false]], 'corte_completado'],
    ['revertir_corte', ['verificando_corte', 'en_produccion'], 'revertido', [], 'corte_revertido'],
    ['estabilizar', ['en_produccion'], 'estable', [], null],
    ['reintentar_corte', ['revertido'], 'esperando_dns', [], null],
    ['confirmar_reversion', ['revertido'], 'cancelado', [], null],
    ['bloquear', ['diagnosticando', 'preparando_vista_previa_gratis', 'vista_previa_gratis_sin_saldo', 'vista_previa_gratis_lista', 'vista_previa_gratis_despublicada', 'extrayendo', 'mapeando', 'transcribiendo', 'construyendo_vista_previa', 'verificando_corte', 'preparando_corte', 'esperando_dns'], 'bloqueado', [], null],
    ['resolver_bloqueo__diagnosticando', ['bloqueado'], 'diagnosticando', [['estado_previo', 'eq', 'diagnosticando']], null],
    ['resolver_bloqueo__preparando_vista_previa_gratis', ['bloqueado'], 'preparando_vista_previa_gratis', [['estado_previo', 'eq', 'preparando_vista_previa_gratis']], null],
    ['resolver_bloqueo__vista_previa_gratis_sin_saldo', ['bloqueado'], 'vista_previa_gratis_sin_saldo', [['estado_previo', 'eq', 'vista_previa_gratis_sin_saldo']], null],
    ['resolver_bloqueo__vista_previa_gratis_lista', ['bloqueado'], 'vista_previa_gratis_lista', [['estado_previo', 'eq', 'vista_previa_gratis_lista']], null],
    ['resolver_bloqueo__vista_previa_gratis_despublicada', ['bloqueado'], 'vista_previa_gratis_despublicada', [['estado_previo', 'eq', 'vista_previa_gratis_despublicada']], null],
    ['resolver_bloqueo__extrayendo', ['bloqueado'], 'extrayendo', [['estado_previo', 'eq', 'extrayendo']], null],
    ['resolver_bloqueo__mapeando', ['bloqueado'], 'mapeando', [['estado_previo', 'eq', 'mapeando']], null],
    ['resolver_bloqueo__transcribiendo', ['bloqueado'], 'transcribiendo', [['estado_previo', 'eq', 'transcribiendo']], null],
    ['resolver_bloqueo__construyendo_vista_previa', ['bloqueado'], 'construyendo_vista_previa', [['estado_previo', 'eq', 'construyendo_vista_previa']], null],
    ['resolver_bloqueo__verificando_corte', ['bloqueado'], 'verificando_corte', [['estado_previo', 'eq', 'verificando_corte']], null],
    ['resolver_bloqueo__preparando_corte', ['bloqueado'], 'preparando_corte', [['estado_previo', 'eq', 'preparando_corte']], null],
    ['resolver_bloqueo__esperando_dns', ['bloqueado'], 'esperando_dns', [['estado_previo', 'eq', 'esperando_dns']], null],
    ['intervencion_aprobada__diagnosticando', ['bloqueado'], 'diagnosticando', [['estado_previo', 'eq', 'diagnosticando']], null],
    ['intervencion_aprobada__preparando_vista_previa_gratis', ['bloqueado'], 'preparando_vista_previa_gratis', [['estado_previo', 'eq', 'preparando_vista_previa_gratis']], null],
    ['intervencion_aprobada__vista_previa_gratis_sin_saldo', ['bloqueado'], 'vista_previa_gratis_sin_saldo', [['estado_previo', 'eq', 'vista_previa_gratis_sin_saldo']], null],
    ['intervencion_aprobada__vista_previa_gratis_lista', ['bloqueado'], 'vista_previa_gratis_lista', [['estado_previo', 'eq', 'vista_previa_gratis_lista']], null],
    ['intervencion_aprobada__vista_previa_gratis_despublicada', ['bloqueado'], 'vista_previa_gratis_despublicada', [['estado_previo', 'eq', 'vista_previa_gratis_despublicada']], null],
    ['intervencion_aprobada__extrayendo', ['bloqueado'], 'extrayendo', [['estado_previo', 'eq', 'extrayendo']], null],
    ['intervencion_aprobada__mapeando', ['bloqueado'], 'mapeando', [['estado_previo', 'eq', 'mapeando']], null],
    ['intervencion_aprobada__transcribiendo', ['bloqueado'], 'transcribiendo', [['estado_previo', 'eq', 'transcribiendo']], null],
    ['intervencion_aprobada__construyendo_vista_previa', ['bloqueado'], 'construyendo_vista_previa', [['estado_previo', 'eq', 'construyendo_vista_previa']], null],
    ['intervencion_aprobada__verificando_corte', ['bloqueado'], 'verificando_corte', [['estado_previo', 'eq', 'verificando_corte']], null],
    ['intervencion_aprobada__preparando_corte', ['bloqueado'], 'preparando_corte', [['estado_previo', 'eq', 'preparando_corte']], null],
    ['intervencion_aprobada__esperando_dns', ['bloqueado'], 'esperando_dns', [['estado_previo', 'eq', 'esperando_dns']], null],
    ['omitir_y_continuar__diagnosticando', ['bloqueado'], 'diagnosticando', [['estado_previo', 'eq', 'diagnosticando']], null],
    ['omitir_y_continuar__preparando_vista_previa_gratis', ['bloqueado'], 'preparando_vista_previa_gratis', [['estado_previo', 'eq', 'preparando_vista_previa_gratis']], null],
    ['omitir_y_continuar__vista_previa_gratis_sin_saldo', ['bloqueado'], 'vista_previa_gratis_sin_saldo', [['estado_previo', 'eq', 'vista_previa_gratis_sin_saldo']], null],
    ['omitir_y_continuar__vista_previa_gratis_lista', ['bloqueado'], 'vista_previa_gratis_lista', [['estado_previo', 'eq', 'vista_previa_gratis_lista']], null],
    ['omitir_y_continuar__vista_previa_gratis_despublicada', ['bloqueado'], 'vista_previa_gratis_despublicada', [['estado_previo', 'eq', 'vista_previa_gratis_despublicada']], null],
    ['omitir_y_continuar__extrayendo', ['bloqueado'], 'extrayendo', [['estado_previo', 'eq', 'extrayendo']], null],
    ['omitir_y_continuar__mapeando', ['bloqueado'], 'mapeando', [['estado_previo', 'eq', 'mapeando']], null],
    ['omitir_y_continuar__transcribiendo', ['bloqueado'], 'transcribiendo', [['estado_previo', 'eq', 'transcribiendo']], null],
    ['omitir_y_continuar__construyendo_vista_previa', ['bloqueado'], 'construyendo_vista_previa', [['estado_previo', 'eq', 'construyendo_vista_previa']], null],
    ['omitir_y_continuar__verificando_corte', ['bloqueado'], 'verificando_corte', [['estado_previo', 'eq', 'verificando_corte']], null],
    ['omitir_y_continuar__preparando_corte', ['bloqueado'], 'preparando_corte', [['estado_previo', 'eq', 'preparando_corte']], null],
    ['omitir_y_continuar__esperando_dns', ['bloqueado'], 'esperando_dns', [['estado_previo', 'eq', 'esperando_dns']], null],
    ['renovar_verificacion__diagnosticando', ['bloqueado'], 'diagnosticando', [['estado_previo', 'eq', 'diagnosticando'], ['codigo_bloqueo', 'in', ['verificacion_perdida', 'verificacion_vencida']]], null],
    ['renovar_verificacion__preparando_vista_previa_gratis', ['bloqueado'], 'preparando_vista_previa_gratis', [['estado_previo', 'eq', 'preparando_vista_previa_gratis'], ['codigo_bloqueo', 'in', ['verificacion_perdida', 'verificacion_vencida']]], null],
    ['renovar_verificacion__vista_previa_gratis_sin_saldo', ['bloqueado'], 'vista_previa_gratis_sin_saldo', [['estado_previo', 'eq', 'vista_previa_gratis_sin_saldo'], ['codigo_bloqueo', 'in', ['verificacion_perdida', 'verificacion_vencida']]], null],
    ['renovar_verificacion__vista_previa_gratis_lista', ['bloqueado'], 'vista_previa_gratis_lista', [['estado_previo', 'eq', 'vista_previa_gratis_lista'], ['codigo_bloqueo', 'in', ['verificacion_perdida', 'verificacion_vencida']]], null],
    ['renovar_verificacion__vista_previa_gratis_despublicada', ['bloqueado'], 'vista_previa_gratis_despublicada', [['estado_previo', 'eq', 'vista_previa_gratis_despublicada'], ['codigo_bloqueo', 'in', ['verificacion_perdida', 'verificacion_vencida']]], null],
    ['renovar_verificacion__extrayendo', ['bloqueado'], 'extrayendo', [['estado_previo', 'eq', 'extrayendo'], ['codigo_bloqueo', 'in', ['verificacion_perdida', 'verificacion_vencida']]], null],
    ['renovar_verificacion__mapeando', ['bloqueado'], 'mapeando', [['estado_previo', 'eq', 'mapeando'], ['codigo_bloqueo', 'in', ['verificacion_perdida', 'verificacion_vencida']]], null],
    ['renovar_verificacion__transcribiendo', ['bloqueado'], 'transcribiendo', [['estado_previo', 'eq', 'transcribiendo'], ['codigo_bloqueo', 'in', ['verificacion_perdida', 'verificacion_vencida']]], null],
    ['renovar_verificacion__construyendo_vista_previa', ['bloqueado'], 'construyendo_vista_previa', [['estado_previo', 'eq', 'construyendo_vista_previa'], ['codigo_bloqueo', 'in', ['verificacion_perdida', 'verificacion_vencida']]], null],
    ['renovar_verificacion__verificando_corte', ['bloqueado'], 'verificando_corte', [['estado_previo', 'eq', 'verificando_corte'], ['codigo_bloqueo', 'in', ['verificacion_perdida', 'verificacion_vencida']]], null],
    ['renovar_verificacion__preparando_corte', ['bloqueado'], 'preparando_corte', [['estado_previo', 'eq', 'preparando_corte'], ['codigo_bloqueo', 'in', ['verificacion_perdida', 'verificacion_vencida']]], null],
    ['renovar_verificacion__esperando_dns', ['bloqueado'], 'esperando_dns', [['estado_previo', 'eq', 'esperando_dns'], ['codigo_bloqueo', 'in', ['verificacion_perdida', 'verificacion_vencida']]], null],
    ['intervencion_rechazada', ['bloqueado'], 'bloqueado', [], null],
    ['suspender', ['esperando_credencial', 'esperando_cotizacion_complementaria', 'plan_listo', 'vista_previa_lista', 'intervencion_fuera_de_rondas', 'esperando_saldo', 'esperando_dns'], 'suspendido', [], 'rescate_suspendido'],
    ['suspender__esperando_respuesta', ['esperando_respuesta'], 'suspendido', [['audiencia_pregunta', 'eq', 'cliente'], ['etapa_pregunta', 'ne', 'preparando_vista_previa_gratis']], 'rescate_suspendido'],
    ['reanudar__sin_insumos', ['suspendido'], 'esperando_credencial', [['insumos_completos', 'eq', false]], null],
    ['reanudar__extrayendo', ['suspendido'], 'extrayendo', [['datos_purgados', 'eq', true]], null],
    ['reanudar__esperando_credencial', ['suspendido'], 'esperando_credencial', [['estado_previo', 'eq', 'esperando_credencial']], null],
    ['reanudar__esperando_cotizacion_complementaria', ['suspendido'], 'esperando_cotizacion_complementaria', [['estado_previo', 'eq', 'esperando_cotizacion_complementaria']], null],
    ['reanudar__plan_listo', ['suspendido'], 'plan_listo', [['estado_previo', 'eq', 'plan_listo']], null],
    ['reanudar__vista_previa_lista', ['suspendido'], 'vista_previa_lista', [['estado_previo', 'eq', 'vista_previa_lista']], null],
    ['reanudar__intervencion_fuera_de_rondas', ['suspendido'], 'intervencion_fuera_de_rondas', [['estado_previo', 'eq', 'intervencion_fuera_de_rondas']], null],
    ['reanudar__esperando_saldo', ['suspendido'], 'esperando_saldo', [['estado_previo', 'eq', 'esperando_saldo']], null],
    ['reanudar__esperando_dns', ['suspendido'], 'esperando_dns', [['estado_previo', 'eq', 'esperando_dns']], null],
    ['reanudar__esperando_respuesta', ['suspendido'], 'esperando_respuesta', [['estado_previo', 'eq', 'esperando_respuesta']], null],
    ['cancelar_rescate', NO_FINALES, 'cancelado', [], null],
];

it('las 113 transiciones son, una por una, las de la tabla de referencia', function (): void {
    $reales = array_values(array_map(static fn (Transition $t): array => [
        $t->name,
        $t->from,
        $t->to,
        array_map(static fn (Condition $c): array => [$c->field, $c->op->value, $c->value], $t->guard),
        $t->emitEvent,
    ], Rescate::stateMachine()->transitions));

    expect(count(REFERENCIA_MAQUINA))->toBe(113)->and(count($reales))->toBe(113);
    foreach (REFERENCIA_MAQUINA as $i => $esperada) {
        expect($reales[$i])->toBe($esperada, 'transición #'.($i + 1).' ('.$esperada[0].')');
    }
});

it('la referencia no tiene nombres repetidos y los estados finales no tienen salida', function (): void {
    expect(array_unique(array_column(REFERENCIA_MAQUINA, 0)))->toHaveCount(113);
    foreach (REFERENCIA_MAQUINA as [$nombre, $desde]) {
        expect(array_intersect($desde, ['cancelado', 'estable']))->toBe([], $nombre);
    }
});
```

`tests/Feature/OutboxTest.php`:
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\CodigoGap;
use Hefesto\Rescate\Estado;
use Hefesto\Rescate\Eventos\RegistroDeEventos;
use Hefesto\Rescate\Eventos\TipoEvento;
use Hefesto\Rescate\Maquina\Detalle;
use Hefesto\Rescate\Maquina\MaquinaRescate;
use Hefesto\Rescate\Modelos\RescateEvento;

it('T9: estado_cambiado primero y después el evento propio, con cursores crecientes', function (): void {
    $r = rescate('mapeando');
    app(MaquinaRescate::class)->aplicar($r, 'mapeo_completo', new Detalle(datosEvento: ['diagnostico_sha256' => str_repeat('a', 64)]));
    $eventos = RescateEvento::query()->orderBy('cursor')->get();

    expect($eventos->pluck('tipo')->all())->toBe(['estado_cambiado', 'plan_listo'])
        ->and($eventos->pluck('cursor')->all())->toBe([1, 2])
        ->and($eventos[0]->estado_nuevo)->toBe('plan_listo')
        ->and($eventos[0]->datos)->toBe(['estado_anterior' => 'mapeando', 'accion' => 'mapeo_completo', 'espera' => 'cliente'])
        ->and($eventos[1]->estado_nuevo)->toBe('plan_listo')
        ->and($eventos[1]->datos)->toBe(['diagnostico_sha256' => str_repeat('a', 64)]);
});

it('§16.8: con excedentes el rescate espera la cotización complementaria y emite su evento', function (): void {
    $r = rescate('mapeando');
    $excedentes = ['productos' => 118, 'paginas' => 0, 'medios_bytes' => 0, 'clientes' => 5210, 'pedidos' => 12000, 'horas_persona' => 0];
    app(MaquinaRescate::class)->aplicar($r, 'mapeo_con_excedentes', new Detalle(datosEvento: ['excedentes' => $excedentes]));

    $evento = RescateEvento::query()->where('tipo', 'cotizacion_complementaria_requerida')->sole();
    expect($r->fresh()->estado)->toBe('esperando_cotizacion_complementaria')
        ->and($evento->estado_nuevo)->toBe('esperando_cotizacion_complementaria')
        ->and($evento->datos)->toBe(['excedentes' => $excedentes]);
});

it('§16.4: consumo_ia es un hecho sin transición; un tipo de transición no entra por esa puerta', function (): void {
    $r = rescate('preparando_vista_previa_gratis');
    $datos = ['trabajo_id' => (string) \Illuminate\Support\Str::ulid(), 'rescate_id' => $r->id, 'cuenta_id' => 'cta_1', 'usd' => 0.04, 'acumulado_usd' => 0.04, 'autorizado_usd' => 0.1, 'modelo' => 'modelo-de-prueba', 'llamadas' => 1];
    $evento = app(RegistroDeEventos::class)->registrarHecho($r, TipoEvento::ConsumoIa, $datos);

    expect($evento->estado_nuevo)->toBeNull()
        ->and($evento->paraElPortal())->not->toHaveKey('estado_nuevo')
        ->and($r->fresh()->estado)->toBe('preparando_vista_previa_gratis')
        ->and(fn () => app(RegistroDeEventos::class)->registrarHecho($r, TipoEvento::TopeIaAlcanzado, []))->toThrow(InvalidArgumentException::class, 'hecho_con_transicion')
        ->and(fn () => app(RegistroDeEventos::class)->registrarHecho($r, TipoEvento::EstadoCambiado, []))->toThrow(InvalidArgumentException::class, 'hecho_con_transicion');
});

it('los eventos adicionales van después del propio y el bloqueo lleva su código', function (): void {
    $r = rescate('extrayendo');
    app(MaquinaRescate::class)->aplicar($r, 'bloquear', new Detalle(
        codigoBloqueo: CodigoGap::PluginPropio,
        eventosAdicionales: [[TipoEvento::IntervencionRequerida, ['codigo' => 'plugin_propio', 'cobrable' => true]]],
    ));
    $eventos = RescateEvento::query()->orderBy('cursor')->get();

    expect($eventos->pluck('tipo')->all())->toBe(['estado_cambiado', 'intervencion_requerida'])
        ->and($eventos[0]->datos)->toBe(['estado_anterior' => 'extrayendo', 'accion' => 'bloquear', 'espera' => 'cesar', 'codigo_bloqueo' => 'plugin_propio']);
});

it('el cursor es global y monotónico entre rescates', function (): void {
    $a = rescate('creado');
    $b = rescate('creado');
    app(MaquinaRescate::class)->aplicar($a, 'iniciar_diagnostico');
    app(MaquinaRescate::class)->aplicar($b, 'iniciar_diagnostico');
    app(MaquinaRescate::class)->aplicar($a, 'diagnostico_fallo');

    expect(RescateEvento::query()->orderBy('cursor')->get()->map(fn (RescateEvento $e) => [$e->cursor, $e->rescate_id])->all())
        ->toBe([[1, $a->id], [2, $b->id], [3, $a->id]]);
});

it('el outbox es append-only y no se escribe fuera de una transacción', function (): void {
    $r = rescate('creado');
    app(MaquinaRescate::class)->aplicar($r, 'iniciar_diagnostico');
    $evento = RescateEvento::query()->firstOrFail();

    expect(fn () => $evento->forceFill(['tipo' => 'corte_completado'])->save())->toThrow(LogicException::class, 'outbox_append_only')
        ->and(fn () => $evento->delete())->toThrow(LogicException::class, 'outbox_append_only');

    // RefreshDatabase abre una transacción por test: se cierra para probar la guarda.
    \Illuminate\Support\Facades\DB::rollBack();
    expect(fn () => app(RegistroDeEventos::class)->registrar($r, TipoEvento::EstadoCambiado, [], Estado::Creado))
        ->toThrow(LogicException::class, 'registrar_fuera_de_transaccion');
    \Illuminate\Support\Facades\DB::beginTransaction();
});

it('la forma para el portal es la de rescate-evento-v1, con datos vacíos como objeto', function (): void {
    $r = rescate('en_produccion');
    app(MaquinaRescate::class)->aplicar($r, 'estabilizar');
    $evento = RescateEvento::query()->sole()->paraElPortal();

    expect(array_keys($evento))->toBe(['evento_id', 'cursor', 'tipo', 'rescate_id', 'ocurrido_en', 'estado_nuevo', 'datos'])
        ->and(array_keys($evento))->toEqualCanonicalizing(array_keys(esquema('rescate-evento-v1')['properties']))
        ->and($evento['evento_id'])->toMatch('/^[0-7][0-9A-HJKMNP-TV-Z]{25}$/')
        ->and($evento['ocurrido_en'])->toMatch('/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}Z$/')
        ->and(json_encode(RescateEvento::query()->make(['datos' => []])->forceFill(['cursor' => 9, 'evento_id' => 'X', 'tipo' => 't', 'rescate_id' => 'R', 'ocurrido_en' => now()])->paraElPortal()))->toContain('"datos":{}');
});
```

Verificación:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato 4 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress'
```
Salida esperada: Pest sin `failed` (la suite del paquete completa, unos 200 casos por los datasets), PHPStan con
`[OK] No errors` y código 0. El rojo previo es la misma orden con `--rojo` antes de crear `src/Maquina/`.

Criterios de aceptación:
- Las 113 transiciones coinciden una por una con `REFERENCIA_MAQUINA`. El candado de deriva (JSON igual a la
  definición) se queda, pero solo prueba que el archivo publicado está al día, no que la tabla sea correcta.
- Todo rechazo deja el estado y el outbox intactos.
- El modelo desactualizado no escribe.
- El outbox no se puede editar ni borrar desde el modelo.
- Commit: `git commit --only -- packages/hefesto-rescate -m "feat(rescate): máquina de estados de §7.1 con variantes por estado previo y outbox con cursor serializado"`.

---

## Tarea 5: Firma del portal (bearer + HMAC + nonce) y `GET /rescate/v1/eventos`

Archivos nuevos:
- `packages/hefesto-rescate/routes/rescate.php`
- `packages/hefesto-rescate/src/Http/Firma.php`
- `packages/hefesto-rescate/src/Http/Middleware/VerificarFirmaPortal.php`
- `packages/hefesto-rescate/src/Http/Respuestas.php`
- `packages/hefesto-rescate/src/Http/Controladores/EventosController.php`
- `packages/hefesto-rescate/tests/Feature/FirmaTest.php`
- `packages/hefesto-rescate/tests/Feature/EventosTest.php`

Cambios en archivos existentes:
- `RescateServiceProvider::boot()` agrega `loadRoutesFrom(__DIR__.'/../routes/rescate.php')`.
- Al final de `tests/Pest.php` se agregan los helpers de 5.2.

### 5.1 Contrato HTTP

Rutas, todas con el middleware `VerificarFirmaPortal::class` y **sin** el grupo `api` ni `web` (ni sesión ni CSRF: el
portal es un servidor):
```php
Route::prefix('rescate/v1')->middleware(VerificarFirmaPortal::class)->group(function (): void {
    Route::get('eventos', EventosController::class);
    // Tarea 6: POST comandos y GET rescates/{id}.
});
```

`Respuestas::error(int $http, string $codigo, ?string $estadoActual = null, array $campos = []): JsonResponse` arma
`{"contrato":"rescate-v1","error":{"codigo":…,"estado_actual"?:…,"campos"?:[…]}}`, con `estado_actual` y `campos`
solo si vienen. `Respuestas::json(int $http, array $cuerpo)` antepone `contrato`. Ambos usan
`JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE`.

`VerificarFirmaPortal::handle` (orden exacto; gana el primer rechazo):
1. Si `tokens` o `secretos_firma` están vacíos, o alguno de sus valores tiene menos de 32 caracteres: **503**
   `motor_no_configurado`. Se cierra en falso: sin configuración no pasa nada.
2. Si `strlen($request->getContent()) > max_cuerpo_bytes`: **413** `cuerpo_demasiado_grande`.
3. `Authorization` debe ser `Bearer <token>`, comparado con `hash_equals` contra **cada** token configurado. Si
   ninguno coincide: **401** `no_autorizado`.
4. `X-Hefesto-Firma` debe cumplir `^t=([0-9]{1,12}),n=([A-Za-z0-9_-]{16,128}),v1=([0-9a-f]{64})$`. Si falta o no
   calza: **401** `firma_invalida`.
5. Si `abs(now()->getTimestamp() - t) > ventana_segundos`: **401** `firma_vencida`. El borde de 300 s se acepta.
6. `Firma::calcular($secreto, $t, $n, $request->getMethod(), $request->getRequestUri(), $request->getContent())`, que
   es `hash_hmac('sha256', t.'.'.n.'.'.MÉTODO.'.'.request-target.'.'.hash('sha256', cuerpo), secreto)`. Se compara
   con `hash_equals` contra **cada** secreto. Si ninguno coincide: **401** `firma_invalida`.
7. El nonce se registra **solo después** de una firma válida, para que nadie llene el almacén con basura:
   `Cache::store(nonce_store)->add('rescate:nonce:'.hash('sha256', $n), 1, nonce_ttl_segundos)`. Si devuelve `false`:
   **401** `nonce_repetido`.

`Firma` es `final` y tiene dos métodos estáticos puros: `calcular(...)` y
`coincide(string $esperada, string $recibida): bool`, que usa `hash_equals`.

`GET /rescate/v1/eventos?desde=<int ≥ 0, por omisión 0>&limite=<1..100, por omisión 100>&espera=<0..25, por omisión 0>`:
- Si un parámetro presente no cumple `^[0-9]{1,18}$` o se sale de su rango: **422** `parametro_invalido` con
  `campos: [<nombres>]`.
- Respuesta 200: `{"contrato":"rescate-v1","eventos":[…paraElPortal()…],"siguiente_cursor":<cursor del último o desde si no hay>}`,
  con los eventos de `cursor > desde` en orden ascendente y como máximo `limite`.
- Espera larga: si no hay eventos y `espera > 0`, se repite hasta `espera` veces `Sleep::for(1)->second()` y se vuelve
  a consultar, y se sale apenas aparezca alguno. Con `espera = 0` (o ausente) no se duerme nunca.
  `Sleep::whenFakingSleep` se confirma en `vendor/laravel/framework/src/Illuminate/Support/Sleep.php`; si no existe,
  se usa el gancho equivalente de esa versión con la misma aserción.

### 5.2 Tests (pegar tal cual)

Helpers que se agregan al final de `tests/Pest.php`:
```php
/** @return array<string, string> variables de servidor con bearer y firma */
function cabecerasFirmadas(string $metodo, string $uri, string $cuerpo = '', ?int $t = null, ?string $nonce = null, ?string $secreto = null, ?string $token = null): array
{
    $t ??= now()->getTimestamp();
    $nonce ??= bin2hex(random_bytes(16));
    $secreto ??= config('rescate.portal.secretos_firma')[0];
    $token ??= config('rescate.portal.tokens')[0];
    $mac = hash_hmac('sha256', $t.'.'.$nonce.'.'.$metodo.'.'.$uri.'.'.hash('sha256', $cuerpo), $secreto);

    return [
        'HTTP_AUTHORIZATION' => 'Bearer '.$token,
        'HTTP_X_HEFESTO_FIRMA' => "t={$t},n={$nonce},v1={$mac}",
        'CONTENT_TYPE' => 'application/json',
        'HTTP_ACCEPT' => 'application/json',
    ];
}

/** @param array<string, string>|null $servidor */
function llamar(string $metodo, string $uri, string $cuerpo = '', ?array $servidor = null): \Illuminate\Testing\TestResponse
{
    return test()->call($metodo, $uri, [], [], [], $servidor ?? cabecerasFirmadas($metodo, $uri, $cuerpo), $cuerpo);
}
```

`tests/Feature/FirmaTest.php`:
```php
<?php

declare(strict_types=1);

$uri = '/rescate/v1/eventos?desde=0';

it('acepta una petición firmada', function () use ($uri): void {
    llamar('GET', $uri)->assertOk()->assertJsonPath('contrato', 'rescate-v1');
});

it('rechaza sin bearer o con un bearer ajeno', function () use ($uri): void {
    $sin = cabecerasFirmadas('GET', $uri);
    unset($sin['HTTP_AUTHORIZATION']);
    llamar('GET', $uri, '', $sin)->assertStatus(401)->assertJsonPath('error.codigo', 'no_autorizado');
    llamar('GET', $uri, '', cabecerasFirmadas('GET', $uri, token: bin2hex(random_bytes(24))))->assertStatus(401)->assertJsonPath('error.codigo', 'no_autorizado');
});

it('rechaza una firma ausente o mal formada', function (string $firma) use ($uri): void {
    $s = cabecerasFirmadas('GET', $uri);
    $s['HTTP_X_HEFESTO_FIRMA'] = $firma;
    llamar('GET', $uri, '', $s)->assertStatus(401)->assertJsonPath('error.codigo', 'firma_invalida');
})->with(['', 't=1,n=corto,v1=00', 't=abc,n=aaaaaaaaaaaaaaaa,v1='.str_repeat('0', 64), 'v1='.str_repeat('0', 64)]);

it('respeta la ventana de ±300 s, con el borde incluido', function (int $desfase, int $estado) use ($uri): void {
    llamar('GET', $uri, '', cabecerasFirmadas('GET', $uri, t: now()->getTimestamp() + $desfase))->assertStatus($estado);
})->with([[300, 200], [-300, 200], [301, 401], [-301, 401]]);

it('la firma cubre secreto, método, ruta con query y cuerpo', function (): void {
    llamar('GET', '/rescate/v1/eventos?desde=0', '', cabecerasFirmadas('GET', '/rescate/v1/eventos?desde=0', secreto: bin2hex(random_bytes(32))))
        ->assertStatus(401)->assertJsonPath('error.codigo', 'firma_invalida');
    llamar('GET', '/rescate/v1/eventos?desde=5', '', cabecerasFirmadas('GET', '/rescate/v1/eventos?desde=0'))
        ->assertStatus(401)->assertJsonPath('error.codigo', 'firma_invalida');
    llamar('GET', '/rescate/v1/eventos?desde=0', '', cabecerasFirmadas('POST', '/rescate/v1/eventos?desde=0'))
        ->assertStatus(401)->assertJsonPath('error.codigo', 'firma_invalida');
    llamar('GET', '/rescate/v1/eventos?desde=0', '{"x":1}', cabecerasFirmadas('GET', '/rescate/v1/eventos?desde=0', '{"x":2}'))
        ->assertStatus(401)->assertJsonPath('error.codigo', 'firma_invalida');
});

it('admite el segundo secreto configurado (rotación)', function () use ($uri): void {
    llamar('GET', $uri, '', cabecerasFirmadas('GET', $uri, secreto: config('rescate.portal.secretos_firma')[1]))->assertOk();
});

it('rechaza la repetición de un nonce, pero solo después de una firma válida', function () use ($uri): void {
    $nonce = bin2hex(random_bytes(16));
    llamar('GET', $uri, '', cabecerasFirmadas('GET', $uri, nonce: $nonce, secreto: bin2hex(random_bytes(32))))->assertStatus(401);
    llamar('GET', $uri, '', cabecerasFirmadas('GET', $uri, nonce: $nonce))->assertOk();
    llamar('GET', $uri, '', cabecerasFirmadas('GET', $uri, nonce: $nonce))->assertStatus(401)->assertJsonPath('error.codigo', 'nonce_repetido');
});

it('sin configuración completa no atiende a nadie', function (array $tokens, array $secretos) use ($uri): void {
    $s = cabecerasFirmadas('GET', $uri);
    config(['rescate.portal.tokens' => $tokens, 'rescate.portal.secretos_firma' => $secretos]);
    llamar('GET', $uri, '', $s)->assertStatus(503)->assertJsonPath('error.codigo', 'motor_no_configurado');
})->with([
    'sin tokens' => [[], [str_repeat('s', 64)]],
    'sin secretos' => [[str_repeat('t', 48)], []],
    'secreto corto' => [[str_repeat('t', 48)], ['corto']],
]);

it('corta un cuerpo mayor al tope antes de calcular nada', function (): void {
    config(['rescate.portal.max_cuerpo_bytes' => 10]);
    $cuerpo = str_repeat('x', 11);
    llamar('GET', '/rescate/v1/eventos?desde=0', $cuerpo)->assertStatus(413)->assertJsonPath('error.codigo', 'cuerpo_demasiado_grande');
});

it('compara secretos y firmas en tiempo constante', function (): void {
    $fuente = file_get_contents(dirname(__DIR__, 2).'/src/Http/Middleware/VerificarFirmaPortal.php').file_get_contents(dirname(__DIR__, 2).'/src/Http/Firma.php');
    expect(substr_count($fuente, 'hash_equals('))->toBeGreaterThanOrEqual(2);
});
```

`tests/Feature/EventosTest.php`:
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Maquina\MaquinaRescate;
use Illuminate\Support\Sleep;

function tresEventos(): string
{
    $r = rescate('creado');
    app(MaquinaRescate::class)->aplicar($r, 'iniciar_diagnostico');
    app(MaquinaRescate::class)->aplicar($r, 'diagnostico_fallo');
    app(MaquinaRescate::class)->aplicar($r, 'reintentar_diagnostico');

    return $r->id;
}

it('devuelve los eventos en orden desde el cursor, con siguiente_cursor', function (): void {
    $id = tresEventos();

    llamar('GET', '/rescate/v1/eventos?desde=0')->assertOk()
        ->assertJsonPath('contrato', 'rescate-v1')
        ->assertJsonPath('eventos.0.cursor', 1)
        ->assertJsonPath('eventos.0.rescate_id', $id)
        ->assertJsonPath('eventos.0.tipo', 'estado_cambiado')
        ->assertJsonPath('eventos.0.estado_nuevo', 'diagnosticando')
        ->assertJsonPath('eventos.2.estado_nuevo', 'diagnosticando')
        ->assertJsonPath('siguiente_cursor', 3)
        ->assertJsonCount(3, 'eventos');

    llamar('GET', '/rescate/v1/eventos?desde=1&limite=1')->assertOk()
        ->assertJsonCount(1, 'eventos')
        ->assertJsonPath('eventos.0.cursor', 2)
        ->assertJsonPath('siguiente_cursor', 2);

    llamar('GET', '/rescate/v1/eventos?desde=3')->assertOk()
        ->assertJsonCount(0, 'eventos')
        ->assertJsonPath('siguiente_cursor', 3);
});

it('rechaza parámetros fuera de rango', function (string $query, string $campo): void {
    llamar('GET', '/rescate/v1/eventos?'.$query)->assertStatus(422)
        ->assertJsonPath('error.codigo', 'parametro_invalido')
        ->assertJsonPath('error.campos.0', $campo);
})->with([
    ['desde=-1', 'desde'], ['desde=abc', 'desde'], ['limite=0', 'limite'],
    ['limite=101', 'limite'], ['espera=26', 'espera'], ['desde=1e3', 'desde'],
]);

it('espera larga: duerme de a 1 s hasta el tope sin eventos', function (): void {
    Sleep::fake();
    llamar('GET', '/rescate/v1/eventos?desde=0&espera=3')->assertOk()->assertJsonCount(0, 'eventos');
    Sleep::assertSleptTimes(3);
});

it('espera=0 sin eventos responde de inmediato, sin dormir', function (): void {
    Sleep::fake();
    llamar('GET', '/rescate/v1/eventos?desde=0&espera=0')->assertOk()->assertJsonCount(0, 'eventos')->assertJsonPath('siguiente_cursor', 0);
    llamar('GET', '/rescate/v1/eventos?desde=0')->assertOk()->assertJsonCount(0, 'eventos');
    Sleep::assertNeverSlept();
});

it('con eventos ya disponibles no duerme aunque pida espera', function (): void {
    Sleep::fake();
    tresEventos();
    llamar('GET', '/rescate/v1/eventos?desde=0&espera=25')->assertOk()->assertJsonCount(3, 'eventos');
    Sleep::assertNeverSlept();
});

it('un evento que aparece durante la espera corta la espera y se entrega', function (): void {
    Sleep::fake();
    $r = rescate('creado');
    $dormidas = 0;
    // Al segundo sueño simulado aparece un evento: la respuesta lo trae y no se duerme más.
    Sleep::whenFakingSleep(function () use (&$dormidas, $r): void {
        if (++$dormidas === 2) {
            app(MaquinaRescate::class)->aplicar($r, 'iniciar_diagnostico');
        }
    });

    llamar('GET', '/rescate/v1/eventos?desde=0&espera=10')->assertOk()
        ->assertJsonCount(1, 'eventos')
        ->assertJsonPath('eventos.0.estado_nuevo', 'diagnosticando')
        ->assertJsonPath('siguiente_cursor', 1);
    Sleep::assertSleptTimes(2);
});
```

Verificación:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato 5 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress'
```
Salida esperada: Pest sin `failed`, PHPStan con `[OK] No errors` y código 0.

Criterios de aceptación:
- Ningún 2xx sin bearer, firma, ventana y nonce válidos.
- El nonce no se gasta con una firma inválida.
- La configuración vacía responde 503.
- Ningún secreto aparece en las respuestas ni en los logs: no se agrega ningún `Log::` en esta tarea.
- Commit: `git commit --only -- packages/hefesto-rescate -m "feat(rescate): firma HMAC con nonce y ventana para el portal y lectura de eventos por cursor"`.

---

## Tarea 6: `POST /rescate/v1/comandos`, `GET /rescate/v1/rescates/{id}` y verificación final

Archivos nuevos:
- `packages/hefesto-rescate/src/Formatos.php` (`instanteValido`, ver 6.1)
- `packages/hefesto-rescate/src/Comandos/Sobre.php`
- `packages/hefesto-rescate/src/Comandos/ErrorDeComando.php`
- `packages/hefesto-rescate/src/Comandos/ReglasDeDatos.php`
- `packages/hefesto-rescate/src/Comandos/Despachador.php`
- `packages/hefesto-rescate/src/Modelos/RescateComando.php`
- `packages/hefesto-rescate/src/Modelos/VistaPreviaGratis.php` (`$fillable` con sus 5 columnas)
- `packages/hefesto-rescate/src/Http/Controladores/ComandosController.php`
- `packages/hefesto-rescate/src/Http/Controladores/RescatesController.php`
- `packages/hefesto-rescate/tests/Feature/ComandosTest.php`
- `packages/hefesto-rescate/tests/Feature/ParidadDeFixturesTest.php`

Cambio en un archivo existente: `routes/rescate.php` agrega `Route::post('comandos', ComandosController::class)` y
`Route::get('rescates/{id}', RescatesController::class)`. `{id}` se acepta como cadena; si no es un ULID, la respuesta
es 404.

### 6.1 Contrato

- `Sobre::desdeJson(string $cuerpo): Sobre` (propiedades readonly `comando: Comando`, `rescateId`, `idempotencia` y
  `datos: array<string,mixed>`) valida en este orden:
  1. El cuerpo se decodifica con `json_decode($cuerpo, false, 64, JSON_THROW_ON_ERROR)` y tiene que dar un
     `\stdClass` con exactamente las claves `contrato, comando, rescate_id, idempotencia, datos`.
  2. `contrato === 'rescate-v1'`.
  3. `comando` tiene que existir en `Comando::tryFrom`. Si no, es **422** `comando_desconocido`.
  4. `rescate_id` e `idempotencia` cumplen el ULID `^[0-7][0-9A-HJKMNP-TV-Z]{25}$`.
  5. `datos` es un `\stdClass`.
  - Todo lo demás es **422** `sobre_invalido`.
  - `datos` se toma de un segundo `json_decode($cuerpo, true, 64, JSON_THROW_ON_ERROR)['datos']`.
- `ErrorDeComando extends \RuntimeException` con `int $http`, `string $codigo`, `?string $estadoActual` y
  `list<string> $campos`.
- `ReglasDeDatos::validar(Comando $c, array $datos): void` usa `Validator::make(['datos' => $datos], $reglas)`. Si
  falla, lanza **422** `datos_invalidos`, con `campos` igual a las claves de `errors()->messages()` y sin valores. Las
  reglas reflejan los `$defs` de la Tarea 2:
  - `datos` siempre lleva `['present', 'array:<claves permitidas, incluida actor>']` y `datos.actor`
    `['sometimes', 'string', 'regex:/^[A-Za-z0-9_-]{1,64}$/']`.
  - Instante: la regla `Formatos::instanteValido(string): bool` de `src/Formatos.php` (closure de validación):
    ```php
    public static function instanteValido(mixed $v): bool
    {
        if (! is_string($v) || preg_match('/^(\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2})(\.\d{1,6})?Z$/', $v, $m) !== 1) {
            return false;
        }
        $d = \DateTimeImmutable::createFromFormat('!Y-m-d\TH:i:s', $m[1], new \DateTimeZone('UTC'));
        $errores = \DateTimeImmutable::getLastErrors();

        // Ida y vuelta: 2026-02-30 se «corrige» a 03-02 y ya no coincide. Así se rechaza cualquier fecha imposible.
        return $d !== false && ($errores === false || ($errores['warning_count'] === 0 && $errores['error_count'] === 0))
            && $d->format('Y-m-d\TH:i:s') === $m[1];
    }
    ```
    Todo instante que llega del portal (`aceptado_en`, `pagado_en`, `aprobado_en` y los que agregue el plan B) pasa por
    esta función. Un instante imposible es **422** `datos_invalidos`.
  - Sha: `regex:/^[0-9a-f]{64}$/`.
  - Listas: `['required', 'array', 'list', 'min:1', 'max:N']`, y cada ítem `array:<claves>`.
  - Booleanos (`permitida`, `publicar_parcial`): `boolean:strict`.
  - Enteros (`horas` y las 6 claves de `cubre`): un closure que exige `is_int($v)` y el rango, porque `integer`
    aceptaría `"4"`.
  - Montos en USD: un closure que exige `is_int($v) || is_float($v)` y `0 <= $v <= 1000`.
  - Ids de documento: `in:` con la lista exacta (`terminos_gratis,titularidad,uso_ia,privacidad` en el gratis).
  - `ruta`: `regex:/^\/[^\x{0000}-\x{001f}\x{007f}]*$/u` y `max:2048`.
  - Textos: `string|min:1|max:500`.
  - Hay reglas para todos los comandos salvo los de `NO_DISPONIBLES`.
- `Despachador::ejecutar(Sobre $s): array{0: int, 1: array<string, mixed>}`:
  1. `credencial_entregada` y `csv_entregado`: si el rescate existe y su estado `esGratis()` (o `camino === 'gratis'`),
     responde **409** `credencial_no_admitida_en_gratis` (§16.3). Si no, responde **501** `comando_no_disponible`.
  2. Los demás de `NO_DISPONIBLES = [crear_rescate, renovar_verificacion, credencial_entregada, csv_entregado,
     responder_pregunta]` responden **501** `comando_no_disponible` (los implementan el plan B y el carril 4).
  3. `ReglasDeDatos::validar`.
  4. `$sha = hash('sha256', json_encode([$comando, $rescateId, $datos], JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR))`.
  5. Si ya hay un `RescateComando` con esa `idempotencia`: con el mismo sha, **200** con su `respuesta` guardada y
     sin efecto; con otro sha, **409** `idempotencia_reutilizada`.
  6. `Rescate::find($rescateId)`. Si no existe, **404** `rescate_no_existe`.
  7. En una transacción:
     - se inserta `RescateComando` (`codigo_http` 202, `respuesta` `[]`, `actor = $datos['actor'] ?? null` y
       `creado_en`);
     - se ejecuta el manejador;
     - se actualiza `respuesta` con `{"aceptado":true,"rescate_id":…,"estado":<estado después>}` y se devuelve
       **202** con ese cuerpo.
     - Si la inserción lanza `Illuminate\Database\UniqueConstraintViolationException` (carrera con la misma
       idempotencia), se vuelve al paso 5 fuera de la transacción.
     - Un `TransicionNoPermitida` se vuelve **409** con su `codigo` y su `estado_actual`, y un `ErrorDeComando` usa su
       propio código. El rollback deshace el registro de idempotencia, así que un 4xx no se memoriza.
- Manejadores (un `match` sobre `Comando`; `aplicar` es `MaquinaRescate::aplicar`):
  - Camino pagado:
    - `cotizacion_emitida` y `cotizacion_complementaria_aceptada`: guardan `cubre` y hacen `aplicar(<mismo nombre>)`.
    - `cotizacion_complementaria_rechazada`: `aplicar('cotizacion_complementaria_rechazada')`.
    - `aceptaciones_registradas`:
      - El estado tiene que ser `esperando_anticipo`; si no, **409** `transicion_no_permitida`.
      - Los ids de `documentos` tienen que incluir `contrato_encargo` y `titularidad`; si no, **422**
        `aceptaciones_incompletas`.
      - Guarda `aceptaciones = documentos` y `aceptado_en`. No hay transición ni evento.
    - `pago_registrado`:
      - con `anticipo`, guarda `pago_anticipo = {referencia_pago, pagado_en}` y hace `aplicar('pago_anticipo')`;
      - con `saldo`, lo mismo en `pago_saldo` y `aplicar('pago_saldo')`.
    - `aprobar_plan`, `aprobar_vista_previa`, `reanudar`, `revertir_corte`, `intervencion_aprobada` e
      `intervencion_rechazada`: `aplicar(<mismo nombre>)`.
    - `observar_plan` y `pedir_ajustes`:
      - agregan `{comando, en, observaciones}` a la lista `observaciones` del rescate y hacen
        `aplicar(<mismo nombre>)`;
      - `pedir_ajustes` pasa además `new Detalle(datosEvento: ['codigo' => 'ajuste_fuera_de_rondas', 'cobrable' => true])`,
        que se usa solo si cae en `__fuera_de_rondas`;
      - el texto del cliente es dato: no se interpreta ni se registra en logs.
    - `cancelar_rescate`: si el estado es `vista_previa_lista` y `rondas_ajuste >= 2`, agrega
      `eventosAdicionales: [[TipoEvento::VistaPreviaRechazadaTrasRondas, ['rondas' => $rondas]]]`. Es solo el hecho: el
      reembolso lo propone el portal y lo aprueba César. Después hace `aplicar('cancelar_rescate', …)`.
    - `aprobacion_cliente_registrada`: el estado tiene que estar en `{esperando_saldo, preparando_corte}`; si no,
      **409**. Guarda `aprobacion_cliente = {firmante, aprobado_en, finalidad, sha256_documento}`.
  - Camino gratis (§16):
    - `aceptaciones_gratis_registradas`:
      - El estado tiene que ser `diagnostico_listo` con `camino !== 'pagado'`; si no, **409** `transicion_no_permitida`.
      - Los ids tienen que ser exactamente los cuatro de §16.3; si falta uno, **422** `aceptaciones_gratis_faltantes`.
      - Guarda `aceptaciones_gratis` y `aceptaciones_gratis_en`.
    - `crear_vista_previa_gratis`:
      - Si `presupuesto_ia_usd <= 0`: **422** `sin_presupuesto_ia`.
      - Si el estado es `vista_previa_gratis_sin_saldo` y `publicar_parcial === true`: `aplicar('publicar_parcial_gratis')`.
      - Si no:
        1. `aplicar('crear_vista_previa_gratis')` (sus guardas dan `aceptaciones_gratis_faltantes` o
           `transicion_no_permitida`);
        2. se inserta la lápida `VistaPreviaGratis {dominio_registrable, rescate_id, cuenta_id, creada_en}`; si la
           inserción lanza `UniqueConstraintViolationException`, **409** `vista_previa_gratis_ya_emitida` y rollback;
        3. se guardan `cuenta_id`, `trabajo_ia_id = (string) Str::ulid()` y `presupuesto_ia_autorizado_usd`.
      - La lápida nunca se borra (§16.3.4).
      - La re-verificación de la prueba (§16.3.2) es del plan B y del carril 2: aquí no hay red.
    - `autorizar_presupuesto_ia`:
      - Si `presupuesto_ia_usd <= 0`: **422** `sin_presupuesto_ia`.
      - Si `trabajo_id !== rescate.trabajo_ia_id`: **422** `datos_invalidos` con `campos: ["datos.trabajo_id"]`.
      - Hace `aplicar('autorizar_presupuesto_ia')` y suma el monto a `presupuesto_ia_autorizado_usd`.
      - **No** llama a `ReservaDeIa`: el saldo vigente lo lleva el carril 5, que lee esta columna o escucha el comando.
    - `despublicar_vista_previa_gratis` y `republicar_vista_previa_gratis`: `aplicar(<mismo nombre>)`. Despublicar
      pasa `datosEvento: ['motivo' => 'denuncia']`.
    - `borrar_vista_previa_gratis`:
      - El estado tiene que estar en `{vista_previa_gratis_lista, vista_previa_gratis_despublicada,
        vista_previa_gratis_sin_saldo}`; si no, **409** `transicion_no_permitida`.
      - Guarda `borrado_gratis_solicitado = {motivo, en}` **sin cambiar de estado**. El carril 6 borra, verifica y
        aplica `borrar_vista_previa_gratis` con la constancia (§16.6).
    - `solicitar_migracion_completa`: `aplicar('solicitar_migracion_completa')`.
    - `actualizar_reutilizacion`:
      - Vale en **cualquier** estado, también en uno final, y no pasa por la máquina.
      - Guarda `reutilizacion_permitida = permitida`.
      - Si pasa de `true` a `false`, en la misma transacción: `$borrados = app(AlmacenDeAprendizaje::class)->revocar($id)`
        y `RegistroDeEventos::registrar($r, TipoEvento::ReutilizacionRevocada, ['borrados' => $borrados], null)`.
- `ComandosController` traduce `ErrorDeComando` con `Respuestas::error` y el éxito con `Respuestas::json`.
- `RescatesController` responde **200** con
  `{"contrato","rescate_id","dominio","estado","espera","estado_previo","camino","trabajo_ia_id","reutilizacion_permitida","actualizado_en"}`
  (`espera` sale de `estadoActual()->espera(audiencia_pregunta)`) o **404** `rescate_no_existe`.
- Nuevo modelo `src/Modelos/VistaPreviaGratis.php`: tabla `vistas_previas_gratis`, `$primaryKey =
  'dominio_registrable'`, `$incrementing = false`, `$keyType = 'string'` y `$timestamps = false`. Su `deleting`
  lanza `LogicException('lapida_permanente')`.

### 6.2 Tests (pegar tal cual)

`tests/Feature/ComandosTest.php`:
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Aprendizaje\AlmacenDeAprendizaje;
use Hefesto\Rescate\Modelos\RescateEvento;
use Hefesto\Rescate\Modelos\VistaPreviaGratis;
use Illuminate\Support\Str;

/** @param array<string, mixed> $datos */
function sobre(string $comando, string $rescateId, array $datos = [], ?string $idempotencia = null): string
{
    return json_encode([
        'contrato' => 'rescate-v1', 'comando' => $comando, 'rescate_id' => $rescateId,
        'idempotencia' => $idempotencia ?? (string) Str::ulid(), 'datos' => (object) $datos,
    ], JSON_THROW_ON_ERROR);
}

function comando(string $cuerpo): \Illuminate\Testing\TestResponse
{
    return llamar('POST', '/rescate/v1/comandos', $cuerpo);
}

const CUBRE = ['productos' => 412, 'paginas' => 14, 'medios_bytes' => 0, 'clientes' => 0, 'pedidos' => 0, 'horas_persona' => 6];

/** @return list<array{id: string, version: string, sha256: string}> */
function documentos(string ...$ids): array
{
    return array_map(static fn (string $id): array => ['id' => $id, 'version' => '2026.11', 'sha256' => str_repeat('a', 64)], $ids);
}

it('acepta un comando válido con 202 y el estado nuevo', function (): void {
    $r = rescate('diagnostico_listo');
    comando(sobre('cotizacion_emitida', $r->id, ['referencia_cotizacion' => 'COT-1', 'cubre' => CUBRE]))->assertStatus(202)
        ->assertExactJson(['contrato' => 'rescate-v1', 'aceptado' => true, 'rescate_id' => $r->id, 'estado' => 'esperando_anticipo']);
    expect($r->fresh()->cubre)->toBe(CUBRE);
});

it('T5: no hay cotización con la revisión de César pendiente', function (): void {
    $r = rescate('diagnostico_listo', ['revision_cesar' => 'pendiente']);
    comando(sobre('cotizacion_emitida', $r->id, ['referencia_cotizacion' => 'COT-1', 'cubre' => CUBRE]))->assertStatus(409)
        ->assertJsonPath('error.codigo', 'revision_pendiente')
        ->assertJsonPath('error.estado_actual', 'diagnostico_listo');
});

it('Ley 17.336: sin aceptaciones no hay anticipo; con encargo y titularidad sí', function (): void {
    $r = rescate('esperando_anticipo');
    $pago = ['tipo' => 'anticipo', 'referencia_pago' => 'webpay:1', 'pagado_en' => '2026-11-29T14:05:00Z'];
    $acept = fn (array $docs): array => ['alcance' => 'migracion_completa', 'documentos' => $docs, 'aceptado_en' => '2026-11-29T14:00:00Z'];

    comando(sobre('pago_registrado', $r->id, $pago))->assertStatus(409)->assertJsonPath('error.codigo', 'aceptaciones_pendientes');
    comando(sobre('aceptaciones_registradas', $r->id, $acept(documentos('contrato_encargo'))))->assertStatus(422)->assertJsonPath('error.codigo', 'aceptaciones_incompletas');
    comando(sobre('aceptaciones_registradas', $r->id, $acept(documentos('contrato_encargo', 'titularidad'))))->assertStatus(202);
    comando(sobre('pago_registrado', $r->id, $pago))->assertStatus(202)->assertJsonPath('estado', 'esperando_credencial');

    expect($r->fresh()->pago_anticipo)->toBe(['referencia_pago' => 'webpay:1', 'pagado_en' => '2026-11-29T14:05:00Z']);
});

it('un comando en un estado que no lo admite responde 409 con el estado actual', function (): void {
    $r = rescate('extrayendo');
    comando(sobre('aprobar_plan', $r->id))->assertStatus(409)
        ->assertExactJson(['contrato' => 'rescate-v1', 'error' => ['codigo' => 'transicion_no_permitida', 'estado_actual' => 'extrayendo']]);
});

it('§16.8: la cotización complementaria se acepta o se rechaza solo cuando hay excedentes', function (): void {
    $a = rescate('esperando_cotizacion_complementaria');
    comando(sobre('cotizacion_complementaria_aceptada', $a->id, ['referencia_cotizacion' => 'COT-2', 'cubre' => CUBRE]))->assertStatus(202)->assertJsonPath('estado', 'plan_listo');

    $b = rescate('esperando_cotizacion_complementaria');
    comando(sobre('cotizacion_complementaria_rechazada', $b->id))->assertStatus(202)->assertJsonPath('estado', 'plan_listo');

    $c = rescate('plan_listo');
    comando(sobre('cotizacion_complementaria_aceptada', $c->id, ['referencia_cotizacion' => 'COT-3', 'cubre' => CUBRE]))->assertStatus(409)->assertJsonPath('error.codigo', 'transicion_no_permitida');
    comando(sobre('cotizacion_complementaria_rechazada', $c->id))->assertStatus(409)->assertJsonPath('error.codigo', 'transicion_no_permitida');
});

it('§16.3: el camino gratis exige las cuatro aceptaciones, un presupuesto y una sola vista previa por dominio', function (): void {
    $r = rescate('diagnostico_listo', ['dominio_registrable' => 'ejemplo.cl']);
    $crear = ['cuenta_id' => 'cta_1', 'presupuesto_ia_usd' => 0.25];

    comando(sobre('crear_vista_previa_gratis', $r->id, $crear))->assertStatus(409)->assertJsonPath('error.codigo', 'aceptaciones_gratis_faltantes');
    comando(sobre('aceptaciones_gratis_registradas', $r->id, ['documentos' => documentos('terminos_gratis', 'titularidad', 'uso_ia'), 'aceptado_en' => '2026-11-29T13:55:00Z']))
        ->assertStatus(422)->assertJsonPath('error.codigo', 'aceptaciones_gratis_faltantes');
    comando(sobre('aceptaciones_gratis_registradas', $r->id, ['documentos' => documentos('terminos_gratis', 'titularidad', 'uso_ia', 'privacidad'), 'aceptado_en' => '2026-11-29T13:55:00Z']))->assertStatus(202);
    comando(sobre('crear_vista_previa_gratis', $r->id, ['cuenta_id' => 'cta_1', 'presupuesto_ia_usd' => 0]))->assertStatus(422)->assertJsonPath('error.codigo', 'sin_presupuesto_ia');
    comando(sobre('crear_vista_previa_gratis', $r->id, $crear))->assertStatus(202)->assertJsonPath('estado', 'preparando_vista_previa_gratis');

    $r->refresh();
    expect($r->camino)->toBe('gratis')->and($r->cuenta_id)->toBe('cta_1')->and($r->trabajo_ia_id)->toMatch('/^[0-7][0-9A-HJKMNP-TV-Z]{25}$/')
        ->and(VistaPreviaGratis::query()->find('ejemplo.cl')?->rescate_id)->toBe($r->id);

    // Otro rescate, otra cuenta, mismo dominio registrable, incluso tras cancelar el primero: la lápida no se libera.
    comando(sobre('cancelar_rescate', $r->id))->assertStatus(202);
    $otro = rescate('diagnostico_listo', ['dominio_registrable' => 'ejemplo.cl', 'aceptaciones_gratis_en' => '2026-11-29T13:55:00Z']);
    comando(sobre('crear_vista_previa_gratis', $otro->id, ['cuenta_id' => 'cta_2', 'presupuesto_ia_usd' => 0.25]))
        ->assertStatus(409)->assertJsonPath('error.codigo', 'vista_previa_gratis_ya_emitida');
    expect($otro->fresh()->estado)->toBe('diagnostico_listo')
        ->and(fn () => VistaPreviaGratis::query()->findOrFail('ejemplo.cl')->delete())->toThrow(LogicException::class, 'lapida_permanente');
});

it('§16.4: autorizar presupuesto reanuda el trabajo pausado; publicar parcial publica lo terminado', function (): void {
    $trabajo = (string) Str::ulid();
    $r = rescate('vista_previa_gratis_sin_saldo', ['camino' => 'gratis', 'trabajo_ia_id' => $trabajo, 'presupuesto_ia_autorizado_usd' => 0.1]);

    comando(sobre('autorizar_presupuesto_ia', $r->id, ['trabajo_id' => (string) Str::ulid(), 'presupuesto_ia_usd' => 0.1]))
        ->assertStatus(422)->assertJsonPath('error.campos.0', 'datos.trabajo_id');
    comando(sobre('autorizar_presupuesto_ia', $r->id, ['trabajo_id' => $trabajo, 'presupuesto_ia_usd' => 0]))->assertStatus(422)->assertJsonPath('error.codigo', 'sin_presupuesto_ia');
    comando(sobre('autorizar_presupuesto_ia', $r->id, ['trabajo_id' => $trabajo, 'presupuesto_ia_usd' => 0.15]))->assertStatus(202)->assertJsonPath('estado', 'preparando_vista_previa_gratis');
    expect((float) $r->fresh()->presupuesto_ia_autorizado_usd)->toEqualWithDelta(0.25, 0.00001);

    $p = rescate('vista_previa_gratis_sin_saldo', ['camino' => 'gratis']);
    comando(sobre('crear_vista_previa_gratis', $p->id, ['cuenta_id' => 'cta_1', 'presupuesto_ia_usd' => 0.01, 'publicar_parcial' => true]))
        ->assertStatus(202)->assertJsonPath('estado', 'vista_previa_gratis_lista');
});

it('§16.3: en el camino gratis no se admiten claves ni CSV', function (string $c): void {
    $r = rescate('vista_previa_gratis_lista', ['camino' => 'gratis']);
    comando(sobre($c, $r->id))->assertStatus(409)->assertJsonPath('error.codigo', 'credencial_no_admitida_en_gratis');
    comando(sobre($c, rescate('esperando_credencial')->id))->assertStatus(501)->assertJsonPath('error.codigo', 'comando_no_disponible');
})->with(['credencial_entregada', 'csv_entregado']);

it('§16.6: despublicar es inmediato; borrar queda solicitado hasta que el carril 6 verifique', function (): void {
    $r = rescate('vista_previa_gratis_lista', ['camino' => 'gratis']);
    comando(sobre('despublicar_vista_previa_gratis', $r->id, ['motivo' => 'denuncia']))->assertStatus(202)->assertJsonPath('estado', 'vista_previa_gratis_despublicada');
    expect(RescateEvento::query()->where('tipo', 'vista_previa_gratis_despublicada')->sole()->datos)->toBe(['motivo' => 'denuncia']);

    comando(sobre('borrar_vista_previa_gratis', $r->id, ['motivo' => 'denuncia']))->assertStatus(202)->assertJsonPath('estado', 'vista_previa_gratis_despublicada');
    expect($r->fresh()->borrado_gratis_solicitado['motivo'])->toBe('denuncia')
        ->and(RescateEvento::query()->where('tipo', 'vista_previa_gratis_borrada')->count())->toBe(0);

    comando(sobre('borrar_vista_previa_gratis', rescate('plan_listo')->id, ['motivo' => 'inactividad']))->assertStatus(409);
});

it('§16.2: pedir la migración completa desde el gratis vuelve al diagnóstico por el camino pagado', function (): void {
    $r = rescate('vista_previa_gratis_borrada', ['camino' => 'gratis']);
    comando(sobre('solicitar_migracion_completa', $r->id))->assertStatus(202)->assertJsonPath('estado', 'diagnostico_listo');
    expect($r->fresh()->camino)->toBe('pagado');
    comando(sobre('aceptaciones_gratis_registradas', $r->id, ['documentos' => documentos('terminos_gratis', 'titularidad', 'uso_ia', 'privacidad'), 'aceptado_en' => '2026-11-29T13:55:00Z']))
        ->assertStatus(409)->assertJsonPath('error.codigo', 'transicion_no_permitida');
});

it('§16.7: la reutilización nace en false, vale en cualquier estado y revocar borra y lo informa', function (): void {
    $almacen = new class implements AlmacenDeAprendizaje {
        /** @var list<string> */
        public array $revocados = [];

        public function revocar(string $rescateId): int
        {
            $this->revocados[] = $rescateId;

            return 3;
        }
    };
    app()->instance(AlmacenDeAprendizaje::class, $almacen);
    $r = rescate('estable');
    expect($r->fresh()->reutilizacion_permitida)->toBeFalse();

    comando(sobre('actualizar_reutilizacion', $r->id, ['permitida' => true]))->assertStatus(202)->assertJsonPath('estado', 'estable');
    llamar('GET', '/rescate/v1/rescates/'.$r->id)->assertJsonPath('reutilizacion_permitida', true);
    expect(RescateEvento::query()->count())->toBe(0);

    comando(sobre('actualizar_reutilizacion', $r->id, ['permitida' => false]))->assertStatus(202);
    $evento = RescateEvento::query()->sole();
    expect($r->fresh()->reutilizacion_permitida)->toBeFalse()
        ->and($almacen->revocados)->toBe([$r->id])
        ->and($evento->tipo)->toBe('reutilizacion_revocada')
        ->and($evento->datos)->toBe(['borrados' => 3])
        ->and($evento->estado_nuevo)->toBeNull();

    comando(sobre('actualizar_reutilizacion', $r->id, ['permitida' => 'si']))->assertStatus(422);
});

it('idempotencia: el mismo sobre no repite el efecto; otro sobre con la misma clave es 409', function (): void {
    $r = rescate('plan_listo');
    $id = (string) Str::ulid();
    $cuerpo = sobre('aprobar_plan', $r->id, ['actor' => 'usr_1'], $id);

    comando($cuerpo)->assertStatus(202);
    comando($cuerpo)->assertStatus(200)->assertJsonPath('estado', 'transcribiendo');
    comando(sobre('aprobar_plan', $r->id, ['actor' => 'usr_2'], $id))->assertStatus(409)->assertJsonPath('error.codigo', 'idempotencia_reutilizada');

    expect(RescateEvento::query()->where('tipo', 'estado_cambiado')->count())->toBe(1);
});

it('un 409 no se memoriza: el mismo sobre vale cuando el estado lo admite', function (): void {
    $r = rescate('transcribiendo');
    $cuerpo = sobre('aprobar_plan', $r->id, [], (string) Str::ulid());
    comando($cuerpo)->assertStatus(409);
    $r->forceFill(['estado' => 'plan_listo'])->save();
    comando($cuerpo)->assertStatus(202);
});

it('T6: cancelar tras la segunda ronda emite el hecho para el reembolso, sin ejecutarlo', function (): void {
    $r = rescate('vista_previa_lista', ['rondas_ajuste' => 2]);
    comando(sobre('cancelar_rescate', $r->id))->assertStatus(202)->assertJsonPath('estado', 'cancelado');

    $tipos = RescateEvento::query()->orderBy('cursor')->pluck('tipo')->all();
    expect($tipos)->toBe(['estado_cambiado', 'vista_previa_rechazada_tras_rondas'])
        ->and(RescateEvento::query()->where('tipo', 'vista_previa_rechazada_tras_rondas')->sole()->datos)->toBe(['rondas' => 2]);
});

it('la tercera ronda de ajustes pasa a intervención fuera de rondas', function (): void {
    $r = rescate('vista_previa_lista', ['rondas_ajuste' => 2]);
    comando(sobre('pedir_ajustes', $r->id, ['observaciones' => [['ruta' => '/contacto', 'texto' => 'Falta el mapa']]]))
        ->assertStatus(202)->assertJsonPath('estado', 'intervencion_fuera_de_rondas');
    expect($r->fresh()->observaciones[0]['observaciones'][0]['ruta'])->toBe('/contacto');
});

it('la aprobación del cliente solo vale en el saldo o al preparar el corte', function (): void {
    $datos = ['firmante' => 'usr_1', 'aprobado_en' => '2026-12-01T10:00:00Z', 'finalidad' => 'graduacion_datos_reales', 'sha256_documento' => str_repeat('a', 64)];
    comando(sobre('aprobacion_cliente_registrada', rescate('plan_listo')->id, $datos))->assertStatus(409);
    $r = rescate('esperando_saldo');
    comando(sobre('aprobacion_cliente_registrada', $r->id, $datos))->assertStatus(202)->assertJsonPath('estado', 'esperando_saldo');
    expect($r->fresh()->aprobacion_cliente)->toBe($datos);
});

it('rechaza sobres y datos mal formados con 422 y sin valores en la respuesta', function (string $cuerpo, string $codigo): void {
    rescate('plan_listo', ['id' => '01JF5Z8Q9W3X7Y2K4M6N8P0R1S']);
    $respuesta = comando($cuerpo)->assertStatus(422)->assertJsonPath('error.codigo', $codigo);
    expect($respuesta->getContent())->not->toContain('monto');
})->with([
    'no es JSON' => ['{', 'sobre_invalido'],
    'lista en la raíz' => ['[]', 'sobre_invalido'],
    'comando desconocido' => [sobre('borrar_todo', '01JF5Z8Q9W3X7Y2K4M6N8P0R1S'), 'comando_desconocido'],
    'datos con clave desconocida' => [sobre('aprobar_plan', '01JF5Z8Q9W3X7Y2K4M6N8P0R1S', ['monto' => 1]), 'datos_invalidos'],
    'horas como texto' => [sobre('intervencion_aprobada', '01JF5Z8Q9W3X7Y2K4M6N8P0R1S', ['codigo' => 'plugin_propio', 'horas' => '4']), 'datos_invalidos'],
    'cotización sin cubre' => [sobre('cotizacion_emitida', '01JF5Z8Q9W3X7Y2K4M6N8P0R1S', ['referencia_cotizacion' => 'COT-1']), 'datos_invalidos'],
    'seis páginas gratis' => [sobre('crear_vista_previa_gratis', '01JF5Z8Q9W3X7Y2K4M6N8P0R1S', ['cuenta_id' => 'c', 'presupuesto_ia_usd' => 1, 'paginas_elegidas' => ['a', 'b', 'c', 'd', 'e', 'f']]), 'datos_invalidos'],
]);

it('un instante con formato correcto pero fecha imposible es 422', function (string $instante): void {
    $r = rescate('esperando_anticipo');
    comando(sobre('pago_registrado', $r->id, ['tipo' => 'anticipo', 'referencia_pago' => 'webpay:1', 'pagado_en' => $instante]))
        ->assertStatus(422)->assertJsonPath('error.codigo', 'datos_invalidos')->assertJsonPath('error.campos.0', 'datos.pagado_en');
    expect($r->fresh()->pago_anticipo)->toBeNull();
})->with(['2026-02-30T10:00:00Z', '2026-13-01T00:00:00Z', '2026-11-31T12:00:00Z', '2026-11-29T24:00:00Z', '2026-11-29T23:60:00Z', '2026-99-99T99:99:99Z', '2025-02-29T00:00:00Z']);

it('Formatos::instanteValido acepta instantes reales, también con fracción y el 29 de febrero bisiesto', function (): void {
    foreach (['2026-11-29T14:05:00Z', '2028-02-29T00:00:00Z', '2026-11-29T14:05:00.123456Z', '2026-12-31T23:59:59Z'] as $ok) {
        expect(\Hefesto\Rescate\Formatos::instanteValido($ok))->toBeTrue($ok);
    }
    foreach (['2026-11-29 14:05:00Z', '2026-11-29T14:05:00', '2026-11-29T14:05:00+00:00', 20261129] as $malo) {
        expect(\Hefesto\Rescate\Formatos::instanteValido($malo))->toBeFalse((string) $malo);
    }
});

it('los comandos de otros carriles responden 501 comando_no_disponible', function (string $c): void {
    comando(sobre($c, rescate()->id))->assertStatus(501)->assertJsonPath('error.codigo', 'comando_no_disponible');
})->with(['crear_rescate', 'renovar_verificacion', 'credencial_entregada', 'csv_entregado', 'responder_pregunta']);

it('un rescate que no existe es 404 sin efecto', function (): void {
    comando(sobre('aprobar_plan', (string) Str::ulid()))->assertStatus(404)->assertJsonPath('error.codigo', 'rescate_no_existe');
});

it('GET rescates/{id} devuelve el resumen del contrato', function (): void {
    $r = rescate('suspendido', ['estado_previo' => 'plan_listo']);
    llamar('GET', '/rescate/v1/rescates/'.$r->id)->assertOk()
        ->assertJsonPath('rescate_id', $r->id)
        ->assertJsonPath('estado', 'suspendido')
        ->assertJsonPath('espera', 'cliente')
        ->assertJsonPath('estado_previo', 'plan_listo')
        ->assertJsonPath('camino', null)
        ->assertJsonPath('trabajo_ia_id', null)
        ->assertJsonPath('reutilizacion_permitida', false);
    expect(array_keys(llamar('GET', '/rescate/v1/rescates/'.$r->id)->json()))
        ->toBe(esquema('rescate-comun-v1')['$defs']['resumen_rescate']['required']);
    llamar('GET', '/rescate/v1/rescates/no-es-ulid')->assertStatus(404)->assertJsonPath('error.codigo', 'rescate_no_existe');
});

it('el motor no expone ninguna ruta ni clase de reembolso', function (): void {
    $rutas = collect(app('router')->getRoutes()->getRoutes())->map(fn ($r) => $r->uri())->implode(' ');
    $fuentes = collect(\Illuminate\Support\Facades\File::allFiles(dirname(__DIR__, 2).'/src'))->map(fn ($f) => $f->getContents())->implode("\n");
    expect($rutas)->not->toContain('reembols')->and(mb_strtolower($fuentes))->not->toContain('reembolsar');
});
```

`tests/Feature/ParidadDeFixturesTest.php`:
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Comandos\Despachador;
use Hefesto\Rescate\Comandos\ErrorDeComando;
use Hefesto\Rescate\Comandos\ReglasDeDatos;
use Hefesto\Rescate\Comandos\Sobre;

function fixturesDeComando(string $sub): array
{
    $archivos = glob(rutaEsquemas()."/fixtures/{$sub}/rescate-comando-v1/*.json") ?: [];

    return array_combine(array_map('basename', $archivos), array_map(static fn (string $f): array => [(string) file_get_contents($f)], $archivos));
}

it('PHP acepta cada fixture válido que el schema acepta', function (string $json): void {
    $s = Sobre::desdeJson($json);
    if (! in_array($s->comando->value, Despachador::NO_DISPONIBLES, true)) {
        ReglasDeDatos::validar($s->comando, $s->datos);
    }
    expect($s->rescateId)->toBe('01JF5Z8Q9W3X7Y2K4M6N8P0R1S');
})->with(fixturesDeComando('validos'));

it('PHP rechaza cada fixture inválido que el schema rechaza', function (string $json): void {
    expect(function () use ($json): void {
        $s = Sobre::desdeJson($json);
        ReglasDeDatos::validar($s->comando, $s->datos);
    })->toThrow(ErrorDeComando::class);
})->with(fixturesDeComando('invalidos'));

it('hay 28 fixtures válidos y 11 inválidos', function (): void {
    expect(fixturesDeComando('validos'))->toHaveCount(28)->and(fixturesDeComando('invalidos'))->toHaveCount(11);
});
```
`Despachador::NO_DISPONIBLES` es `public const array` con los valores string de los cinco comandos.

Verificación de la tarea:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato 6 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress'
```

Verificación final (en este orden; cada una registrada con `final`):
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato final 'cd packages/hefesto-rescate && vendor/bin/pint && vendor/bin/pint --test'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato final 'cd packages/hefesto-rescate && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato final 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato final 'node --test schemas/test/*.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato final 'for d in src tests config routes database resources; do gitleaks dir --redact --no-banner packages/hefesto-rescate/$d || exit 1; done && gitleaks dir --redact --no-banner schemas/rescate'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato final 'universal-pattern-detector --with-semgrep .'
```
Salida esperada:
- Pint sin cambios pendientes.
- PHPStan: `[OK] No errors`.
- Pest: sin `failed`.
- `# fail 0` en Node.
- gitleaks: `no leaks found` en cada directorio.
- Los dos escáneres salen con 0. Una salida 1 de los escáneres es un hallazgo alto: se corrige, no se ignora.

Criterios de aceptación:
- Los 28 comandos del contrato están cubiertos: 23 tienen manejador y 5 responden 501 explícito. De esos 5,
  `credencial_entregada` y `csv_entregado` responden 409 `credencial_no_admitida_en_gratis` si el rescate está en el
  camino gratis.
- La lápida de `vistas_previas_gratis` no se libera nunca.
- La violación de unicidad de la lápida se captura **dentro** del manejador y se convierte en el 409
  `vista_previa_gratis_ya_emitida`. Nunca llega al `catch` de la carrera de idempotencia.
- Un 409 o un 422 no deja rastro en `rescate_comandos` ni en el outbox.
- Los fixtures del schema y el parser PHP coinciden.
- Commit: `git commit --only -- packages/hefesto-rescate -m "feat(rescate): comandos del portal con idempotencia y resumen del rescate"`
  (y, si Pint formateó algo, el mismo `--only` con el mensaje `style(rescate): pint`).

---

## Reglas para el constructor

- **TDD por tarea:** primero se pega el test, después se registra el rojo con
  `verificar.sh rescate-contrato <N> --rojo '<cmd>'`, luego va lo mínimo para el verde y el verde se registra con
  `verificar.sh rescate-contrato <N> '<cmd>'`. Al final, un commit local con `git commit --only -- <rutas>`. Sin push.
  Sin `Co-Authored-By` ni ninguna atribución a una IA.
- Ya corres dentro de `carga-segura`: **no** anides `~/bin/carga-segura` en los comandos.
- Nada en `/tmp`, rutas absolutas en los scripts.
- **No** se edita:
  - `packages/hefesto-php` (la máquina se usa tal cual; si algo no alcanza, se reporta en `bloqueo.md`);
  - el `composer.json` ni el `phpstan.neon` de la raíz;
  - `.github/workflows/*`;
  - la skill del arquitecto.
- Dependencias: **solo** las de `packages/hefesto-rescate/composer.json` de la Tarea 3. Ninguna nueva, ni Composer ni
  npm.
- Los tests no se borran ni se debilitan. Si un test del plan es imposible tal como está escrito (por ejemplo, una API
  de Pest o de Laravel que no existe en la versión instalada), se cambia lo **mínimo** para expresar la **misma**
  aserción, y el porqué queda en el mensaje de commit. Antes de suponer una API, revisa `vendor/` o context7.
- Secretos: ningún literal de token, secreto, llave ni contraseña en código, tests o fixtures. Los tests generan sus
  llaves con `random_bytes`.
- Ningún `Log::`, `logger()`, `dump()` ni `dd()` con el cuerpo de una petición, `datos`, la firma, el bearer o una
  credencial.
- El texto que llega del portal (`observaciones`, `motivo`) es dato: se guarda y nunca se interpreta.
- Comparaciones de secretos y firmas siempre con `hash_equals`; nunca `===`, `==` ni `strcmp` sobre un secreto.
- Las respuestas siguen los `$defs` de comun: `contrato` primero y `datos` vacío como `{}`.
- Octane: ningún estado por petición en propiedades estáticas ni en singletons. `MaquinaRescate`,
  `RegistroDeEventos`, `Despachador` y `Firma` no guardan estado. El caché estático de la máquina, que es inmutable, es
  el del trait.
- `declare(strict_types=1);`, clases `final`, PHPStan nivel 8 sin baseline ni `@phpstan-ignore`.
- En Postgres, una sentencia fallida aborta la transacción. Por eso la violación de unicidad de la lápida se convierte
  en `ErrorDeComando` y se propaga **sin** ejecutar más SQL dentro de esa transacción.
- Nombres: los de §16.1 de la spec, tal cual. Si hace falta un nombre que §16.1 no trae, se detiene y lo deja en
  `bloqueo.md`. Los nombres internos de este plan (`agotar_saldo_ia`, `publicar_parcial_gratis`,
  `borrado_incompleto`, `vencer_cotizacion`) son transiciones, no comandos ni eventos del portal.
- **A no se fusiona solo.** Este plan no toca `.github/workflows/*`, así que ningún CI corre todavía la suite de
  `packages/hefesto-rescate`. La rama se integra a `develop` **junto con el plan B**, que agrega los pasos del paquete
  a `ci.yml` (Tarea 4 de B). Hasta entonces no se abre ninguna PR de esta rama a `develop`.
- Escáneres: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` son obligatorios en el flujo. Son
  estáticos y trabajan sobre el diff de la rama, no sobre el repo entero, así que se corren tal cual. La crítica de
  Copilot sobre su alcance es un falso positivo, según el coordinador del 29-nov.
- Si el constructor llega a una decisión de diseño que el plan no resuelve, se detiene y la deja en `bloqueo.md`.

## Fuera de alcance

- **Plan B `rescate-contrato-b`** (se escribe al aprobar este y se construye sobre esta rama). Sus 6 tareas:
  1. **Prueba de verificación Ed25519 y comandos de alta.**
     - Firma compacta `base64url(cuerpo).base64url(firma)`, con `kid` y vencimiento propio de la llave pública,
       vigencia ≤ 7 días y `rescate_id` y `dominio` iguales a los del sobre.
     - Subdominios ≤ 10, cada uno terminado en `.<dominio>` y sin comodines; nonce de la prueba sin repetición.
     - `dominio` registrable por la PSL de `hefesto-red-segura`. Si ese paquete aún no existe, se usa una interfaz con
       un doble y se avisa.
     - Comandos: `crear_rescate` (409 `diagnostico_ya_emitido` con `diagnosticos_previos`) y `renovar_verificacion`
       (422 si es otro dominio).
     - Las llaves de los tests se generan en cada test.
  2. **Custodia (§7.4).**
     - `GET /rescate/v1/llave-credenciales` (X25519 + `kid`).
     - `credencial_entregada`: `sodium_crypto_box_seal_open` con la llave privada de un archivo configurado.
     - Llave de datos por rescate de 32 bytes, XChaCha20-Poly1305, en `/llaves-rescate/<id>.key` con modo `0600`. La
       ruta es configurable y queda fuera de los respaldos.
     - Interfaz `PuertaDeRed` con un doble para `credencial_validada` y `credencial_rechazada`.
     - Borrado: sobrescribe y hace `unlink`, deja la columna en null y emite `credencial_borrada {sha256_del_cifrado,
       borrada_en, motivo}`.
     - Un test demuestra que el cuerpo no llega al log ni a la excepción.
     - El 409 `credencial_no_admitida_en_gratis` ya queda en este plan.
  3. **Colas estrictas de §16.5** (`rescate-pago` y `rescate-gratis`, con supervisor gratis de 1 proceso que solo
     toma una unidad si la cola de pago está vacía) y `GET /rescate/v1/cola`
     `{pendientes_gratis_delante, minutos_estimados}`, con el test «el de pago empieza antes». Además, las acciones T4
     de César que no son de corte: `reintentar_diagnostico`, `confirmar_revision` (fija `horas_confirmadas` y
     `revision_cesar = hecha`), `resolver_bloqueo`, `omitir_y_continuar`, `aprobar_host_medios`,
     `responder_pregunta` (audiencia `cesar`) y `republicar_vista_previa_gratis` y `borrar_vista_previa_gratis` para
     una denuncia.
  4. **Panel Filament mínimo**: Resource de solo lectura del rescate y su outbox, con las acciones del punto 3.
     - Lo rige la skill `blade-livewire-design`, con los componentes de `~/Dev/personal/hefesto-laravel-ui` si aplican.
     - Shield/Policy según el `CLAUDE.md` del repo, con el test «sin permiso no se ve ni en el menú».
     - **Parada obligatoria con César antes de integrar la UI:** capturas en escritorio y móvil, en claro y oscuro.
  5. **CI y app host.** Integración en CI de `packages/hefesto-rescate` (pasos en `ci.yml` como los de `hefesto-php`,
     con su test de `tests/Generador/CiDelNucleoTest.php`) y manifiesto de la app host mínima de la isla `rescate`.
  6. Verificación final.
- **Carril 2** (`packages/hefesto-red-segura`): `ClienteHttpSeguro`, nftables, PSL, reverificación real del TXT o del
  archivo (puede absorber `Desafio::coincide` de este plan) y el GET de validación de la clave. Aquí no hay red: ningún
  test sale a Internet.
- **Carril 3**: diagnóstico y los datos de `diagnostico_listo`.
- **Carril 4**:
  - `csv_entregado`, `responder_pregunta` (también `elegir_paginas_gratis`) y las unidades (§8);
  - el cálculo de `excedentes` contra `cubre` y la llamada a `mapeo_con_excedentes` o `mapeo_completo`;
  - `no_se_migra` con `fuera_de_cotizacion` al rechazar la cotización complementaria;
  - los trabajos programados: suspender a los 7 días, purgar, borrar la clave a los 30, cancelar a los 90 y
    `vencer_cotizacion` a los 30;
  - el tope de cuerpo para CSV, mayor que 1 MiB.
- **Carril 5**:
  - el `CostGuard` con reserva máxima (implementa `ReservaDeIa`) y el test de 0,10 USD de §16.4;
  - la emisión de `consumo_ia` (por `RegistroDeEventos::registrarHecho`) y la llamada a `agotar_saldo_ia`;
  - la selección de 5 páginas y el validador «sin formularios ni guiones»;
  - la reutilización con lista blanca, k ≥ 10 y sus 7 tests: implementa `AlmacenDeAprendizaje` y emite
    `reutilizacion_registrada`.
- **Carril 6**:
  - la vitrina en un dominio aparte y el retiro inmediato al despublicar;
  - el borrado verificado que aplica `borrar_vista_previa_gratis` con su constancia, o `borrado_incompleto`;
  - el borrado automático con `motivo: reemplazada`;
  - `registrar_corte_listo`, `confirmar_reversion`, `dns_requerido` con la foto, el sondeo de DNS y `estable`.
- Portal: los topes de IA por cuenta, por IP y global, el reloj de inactividad de 60 días, los correos de aviso, la
  denuncia, la propuesta de reembolso y el documento de la casilla de reutilización. El motor **no** recibe IPs.
- `GET …/diagnostico`, `…/plan`, `…/preguntas` y `…/vista-previa` (carriles 3, 4 y 6).
- Bitácora HMAC encadenada (§9.4), `EncryptedSeguro` para los contactos y la neutralización de texto ajeno en los logs.
- Cualquier lógica de reembolso: el motor solo emite hechos.
- **CI del paquete**: lo agrega el plan B (Tarea 4). A no es fusionable por separado. A y B se integran juntos.

PLAN_LISTO
