# Plan rescate-csv-por-partes: CSV grandes de Odoo Standard por subida por partes

Estado: **BORRADOR SIN SELLAR.** Va apilado sobre `rescate-extraccion` (carril 4A). Se sella cuando el 4A esté
construido y aprobado. Antes de sellar, el arquitecto comprueba contra el código real del 4A cada firma que este plan
toma de él (marcadas **[4A]**).

Decisión de César (1-dic, vía dev-8a): los CSV de más de 700 KB llegan en partes. Cada parte pesa ≤ 1 MiB y va en su
propio comando firmado. Al cerrar se exige el hash del archivo completo, y la subida se puede reanudar. El tope de
1 MiB por cuerpo de `VerificarFirmaPortal` **no se toca**. Tope total: 50 MiB por CSV (spec §10.2).

Entidad **Hefesto**. Zona sensible (datos personales de clientes del cliente, contrato con el portal): crítica de
Copilot antes de sellar y `/security-review` después de construir.

**Base:** rama `feature/rescate-extraccion-plan`, encima del 4A. Worktree
`/home/cesar/ai-worktrees/hefesto-rescate-extraccion`. Dueño: dev-cf.

## Diagnóstico

- El portal firma cada comando con HMAC sobre `t.nonce.metodo.uri.sha256(cuerpo)`. Esa firma se verifica en
  `src/Http/Middleware/VerificarFirmaPortal.php`, que corta todo cuerpo de más de `rescate.portal.max_cuerpo_bytes`
  = 1 MiB (`:32`). Cada parte, al ser un comando propio, queda firmada y con nonce de un solo uso sin trabajo extra.
- `Comandos\Despachador::ejecutar` (`src/Comandos/Despachador.php:55`) ya trae idempotencia por `idempotencia` + sha256
  del cuerpo (`:110-122`), y un reintento idéntico devuelve la respuesta guardada con 200 (`:118`). También trae un
  candado del rescate con `lockForUpdate` (`consultaDelRescate`, `:76-84`). Los comandos que devuelven datos responden
  `[202, $respuesta]` (`:189`).
- `csv_entregado` (4A) valida el sobre, el sha256, el encabezado y el tope de 700 KB, guarda el insumo y arranca la
  extracción **[4A]**: `Despachador::csvEntregado`, `PlantillasCsv`, `LectorDeCsv`, `AlmacenDeArtefactos`, `Bitacora`,
  `ArranqueDeExtraccion`, tabla `rescate_insumos`.
- Contrato con el portal: `schemas/rescate/rescate-comando-v1.schema.json`. Tiene el enum de comandos en `:11-45`, un
  `if/then` por comando en `:48-75` y la definición `datos_csv_entregado` en `:270`. El enum PHP equivalente es
  `src/Comandos/Comando.php:13-40`, y las reglas de datos están en `src/Comandos/ReglasDeDatos.php`.

### Decisiones ([DA] = decisión del arquitecto, la más conservadora)

1. **Tres comandos nuevos** en el contrato:
   - `csv_subida_iniciada`: `{tipo, sha256_total, bytes_total, partes_total}`.
   - `csv_parte_entregada`: `{subida_id, indice, sobre_sellado, kid, sha256_parte}`.
   - `csv_subida_cerrada`: `{subida_id}`.
   `csv_entregado` sigue igual para los CSV de hasta 700 KB.
2. **Topes:**
   - Cada parte descifrada pesa ≤ `partes_max_bytes` = 700 000. Es el mismo cálculo del 4A: cabe en 1 MiB en base64
     con el sobre.
   - `partes_total` va de 1 a 80.
   - `bytes_total` va de 1 a 52 428 800.
   - La suma de los bytes de las partes debe ser igual a `bytes_total`. Cada parte que, sumada a las ya guardadas,
     **supere** `bytes_total` se rechaza al recibirla con 422 `csv_demasiado_grande`, sin guardarla.
   - El sobre de una parte se mide **antes** de abrirlo, con la misma fórmula del 4A.
   - Cuota global de disco: como máximo `subidas_abiertas_max` = 20 subidas abiertas en todo el motor. Una más da 409
     `demasiadas_subidas_abiertas`. Con a lo sumo 20 × 50 MiB = 1 GiB de partes, el disco queda acotado. El conteo
     y la creación quedan bajo un **candado global**: `Cache::store(config('rescate.portal.nonce_store'))->lock('rescate:cuota-subidas', 10)->block(5, …)`.
     Ese store es compartido (Redis en producción, `stores_compartidos`). El conteo y el `create` corren dentro del
     callback, que está dentro de la transacción del comando. Si no se obtiene el candado en 5 s: 503
     `motor_ocupado`. En tests el store es `array`, que también implementa candados.
   - Memoria del cierre: el CSV no se materializa entero en filas. `RecepcionDeCsv` lo valida con
     `LectorDeCsv::validar(string $contenido, list<string> $encabezado, int $maxFilas): int`, que este plan agrega. Es
     un recorrido RFC 4180 registro a registro (generador interno) que devuelve el número de registros y lanza los
     mismos códigos que `filas()` **[4A]**. Lanza además `csv_demasiadas_filas` en cuanto el número de **registros**
     (no de líneas físicas: un campo entrecomillado puede tener saltos) supera `csv_max_filas` = 1 000 000. Ese código
     rechaza la subida.
3. **Cifrado:** cada parte llega sellada con la llave pública de la custodia (`sodium_crypto_box_seal`, como
   `csv_entregado`). Se abre al recibirla y se guarda **cifrada** como artefacto personal
   `subida-<subida_id>-<indice>.bin` (`AlmacenDeArtefactos::guardar(..., pii: true)` **[4A]**). El contenido de una
   parte puede tener datos personales: siempre se cifra.
4. **Idempotencia y orden:**
   - Las partes pueden llegar en cualquier orden.
   - Si llega el mismo `indice` con el mismo `sha256_parte` y la parte ya está guardada, responde 202 sin hacer nada y
     sin guardar dos veces.
   - Si llega el mismo `indice` con otro `sha256_parte`: 409 `parte_distinta`, y la parte guardada se conserva.
   - Si el `indice` cae fuera de 0..`partes_total-1`: 422 `indice_fuera_de_rango`.
5. **Reanudación:** `csv_subida_iniciada` responde `{subida_id, partes_recibidas: [indices ordenados], expira_en}`.
   - Si ya hay una subida `abierta` del mismo rescate y `tipo`, con el mismo `sha256_total`, `bytes_total` y
     `partes_total`, devuelve
     **esa** con sus partes recibidas: así se reanuda.
   - Si la subida abierta es de otro archivo, se marca `reemplazada`, se borran sus partes y se crea una nueva.
   - Hay a lo sumo una subida abierta por `(rescate, tipo)`.
6. **Cierre:** `csv_subida_cerrada` exige todas las partes. Si falta alguna, responde 409 `partes_faltantes` con
   `{faltan: [indices]}`.
   - **Un rechazo no se responde con 4xx.** La transacción del `Despachador` deshace todo ante un `ErrorDeComando`, y
     así el estado `rechazada` no quedaría guardado. Por eso un cierre que falla por contenido se **acepta** como
     comando: responde 202 con `{subida_id, estado_subida: "rechazada", motivo: <código>}` (la clave `estado` de la
     respuesta base sigue siendo la del **rescate**, y ninguna clave extra puede llamarse `aceptado`, `rescate_id` ni
     `estado`), persiste `rechazada` en la misma
     transacción y borra las partes con `DB::afterCommit`. Las filas de `rescate_subida_partes` se borran en la
     transacción y los archivos después. Los motivos son `sha256_no_coincide`, `csv_demasiadas_filas` y los códigos
     del lector o el encabezado del 4A.
   - Concatena las partes en orden y compara `bytes_total` y `sha256_total`. Si no coinciden, rechazo con motivo
     `sha256_no_coincide` según el punto anterior.
   - Si coinciden, pasa el contenido a `RecepcionDeCsv::recibir()` (lo que hoy hace `csvEntregado`, extraído a una
     clase) con tope 50 MiB. Esa clase valida el encabezado y el CSV, guarda el insumo, registra la bitácora y arranca
     la extracción.
   - La subida queda `cerrada` y sus partes se borran **después del commit**.
   - Un CSV inválido al cerrar (encabezado o formato) rechaza la subida de la misma forma (202 con `estado:
     "rechazada"` y el motivo).
   - Un `csv_subida_cerrada` repetido sobre una subida `cerrada` o `rechazada` devuelve 202 con la misma respuesta que
     la primera vez (idempotente), con otra `idempotencia` o con la misma. La respuesta se guarda en la columna
     `respuesta_cierre` (json) de la subida. **Ese caso se resuelve antes de validar el estado del rescate:** cerrar
     el último obligatorio mueve el rescate a `extrayendo`, y la repetición no debe chocar con eso.
7. **IDOR:** toda `subida_id` se busca con `where('rescate_id', $sobre->rescateId)`. Una subida de otro rescate, o una
   que no existe, responde **lo mismo**: 404 `subida_no_encontrada`, sin revelar que existe. El rescate es la frontera
   de inquilino del motor: la autenticación es del portal (HMAC), y asignar el rescate a cada cliente final es
   responsabilidad del portal (§7.2). Una parte de otra subida del mismo rescate no se puede mezclar: la clave única
   es `(subida_id, indice)` y el cierre solo lee las partes de su `subida_id`.
8. **Expiración:** una subida abierta vence a las 24 h desde su último movimiento (`expira_en`, que se renueva con cada
   parte). El comando `rescate:limpiar-subidas`, que corre cada hora y sin solaparse, marca `expirada` toda subida
   abierta vencida y borra sus partes. Lo hace por subida, en una transacción con el **mismo orden de candados** que
   los comandos: primero el rescate (`Despachador::consultaDelRescate`) y luego la subida (`lockForUpdate`). Bajo
   candado vuelve a comprobar que sigue `abierta` y vencida, actualiza el estado y borra los archivos después del
   commit. También barre **huérfanos**: archivos `subida-<id>-*.bin` de subidas que no están `abierta` (un proceso
   murió tras el commit) y archivos `subida-*` sin fila, de más de 1 h. Así un fallo de borrado se repara en la
   corrida siguiente. Sobre una subida que no está `abierta`, toda parte o cierre responde 409
   `subida_no_abierta`.
9. **Estados del rescate:** los mismos de `csv_entregado` para cada `tipo` **[4A]**. Las partes, el inicio y el cierre
   aplican esa regla. En camino gratis: 409 `credencial_no_admitida_en_gratis`.
10. **Nada en claro fuera del cifrado:** ningún log, evento, bitácora ni respuesta lleva contenido de una parte. La
    bitácora registra solo `insumo_recibido` al cerrar, con el conteo de filas, como en el 4A.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son tres manejadores de comando más una clase extraída
  (`RecepcionDeCsv`) para no duplicar la validación entre `csv_entregado` y el cierre. No hay jerarquía de variantes
  ni un `match` de 3 o más tipos que lo justifique.

## Convenciones

Las mismas del 4A **[4A]**:
- Datos sintéticos (`@demo.invalid` y los RUT `11.111.111-1` y `22.222.222-2`).
- `declare(strict_types=1)`, PHPStan nivel 8 y Pint.
- Ningún valor de cliente en logs.
- Tests en `tests/Feature/Extraccion/` y temporales en `packages/hefesto-rescate/build/`.

Config nueva, dentro de `rescate.extraccion`: `'partes_max_bytes' => 700000, 'partes_max' => 80,
'subida_max_bytes' => 52428800, 'subida_vigencia_horas' => 24, 'subidas_abiertas_max' => 20, 'csv_max_filas' => 1000000`.

## Crítica del plan (zona sensible)

- Ronda 1, Copilot (1-dic): 9 objeciones, todas incorporadas.
  1. Respuesta con datos: `manejador()` devuelve claves extra.
  2. Los rechazos responden 202 con `estado_subida: rechazada` para que queden guardados.
  3. La validación del CSV es en streaming, con tope de filas.
  4. Cada parte se limita contra `bytes_total`, hay cuota global de 20 subidas abiertas y se barren huérfanos.
  5. La limpieza usa el mismo orden de candados y vuelve a comprobar bajo candado.
  6. La reanudación exige el mismo `partes_total`, y el cierre repetido se resuelve antes del estado.
  7. `$ref` con el nombre de archivo.
  8. La confidencialidad cubre eventos, respuestas y log.
  9. `$S` y las herramientas quedan definidos.
- Ronda 2, Copilot: 3 bloqueantes, incorporados.
  1. El estado de la subida va en `estado_subida`, y las claves extra no pisan las de la respuesta base.
  2. Candado global de cuota en el store compartido.
  3. El tope de filas cuenta registros RFC 4180 durante el parseo.
- Ronda 3, Copilot: 1 objeción, de firma, incorporada (`validar` recibe `$maxFilas` en las dos menciones). La crítica
  queda cerrada para sellar; el sellado usa `ARQ_CRITICA_PLAN=0` porque DeepSeek no tiene saldo y la crítica la hizo
  Copilot.

## Tarea 1: contrato, tablas y extracción de `RecepcionDeCsv`

**Archivos**
- `schemas/rescate/rescate-comando-v1.schema.json`: los 3 comandos en el enum, sus `if/then` y las definiciones
  `datos_csv_subida_iniciada`, `datos_csv_parte_entregada` y `datos_csv_subida_cerrada`, con
  `additionalProperties: false`:
  - `tipo`: el mismo enum de `datos_csv_entregado`.
  - `sha256_total` y `sha256_parte`: `^[a-f0-9]{64}$`.
  - `bytes_total`: entero de 1 a 52428800.
  - `partes_total`: entero de 1 a 80.
  - `subida_id`: `{"$ref": "rescate-comun-v1.schema.json#/$defs/ulid"}`, con la misma forma que usa el resto del archivo.
  - `indice`: entero de 0 a 79.
  - `sobre_sellado`: el patrón base64 de `credencial_entregada`, con `maxLength` 1000000.
  - `kid`: igual que en `csv_entregado`.
- `schemas/rescate/fixtures/validos/rescate-comando-v1/` e `invalidos/`: un fixture válido por comando nuevo, y como
  inválidos un `indice: 80`, un `bytes_total: 52428801` y una clave extra. Usa el patrón de los fixtures existentes.
- `src/Comandos/Comando.php`: los 3 casos. `src/Comandos/ReglasDeDatos.php`: sus reglas, calcadas del schema.
- `database/migrations/2026_12_03_000001_crear_subidas_csv.php`:
  - `rescate_subidas_csv`: `ulid id` · `string rescate_id 26` FK `cascadeOnDelete` · `string tipo 40` ·
    `char sha256_total 64` · `unsignedBigInteger bytes_total` · `unsignedSmallInteger partes_total` ·
    `string estado 12` (`abierta|cerrada|rechazada|expirada|reemplazada`) · `timestamp expira_en` ·
    `json respuesta_cierre` nullable · timestamps ·
    `index(['rescate_id','tipo','estado'])` · `index(['estado','expira_en'])`.
  - `rescate_subida_partes`: `id` · `string subida_id 26` FK `cascadeOnDelete` · `unsignedSmallInteger indice` ·
    `char sha256 64` · `unsignedInteger bytes` · `string artefacto 191` · `timestamp recibida_en` ·
    `unique(['subida_id','indice'])`.
- `src/Modelos/{RescateSubidaCsv,RescateSubidaParte}.php`.
- `src/Extraccion/LectorDeCsv.php` **[4A]**: agregar `validar(string $contenido, list<string> $encabezado, int $maxFilas): int` (`RecepcionDeCsv` le pasa
  `config('rescate.extraccion.csv_max_filas')`), en
  streaming y sin guardar filas. Lanza los mismos códigos que `filas()`, más `encabezado_invalido` si la primera fila
  no es `$encabezado`. Su test va en `LectorDeCsvTest`: que `validar` y `count(filas()) - 1` coincidan en los casos
  válidos del 4A, y que lance los mismos códigos en los malformados.
- `src/Extraccion/RecepcionDeCsv.php`, con `recibir(Rescate $r, string $tipo, string $contenido, int $maxBytes): array{filas:int}`.
  Contiene los pasos 3, 4 y 5 de `csvEntregado` del 4A (tope, encabezado, lector, artefacto versionado, *upsert*,
  bitácora, arranque) y lanza `ErrorDeComando` con los mismos códigos. `csvEntregado` pasa a llamarla con
  `csv_max_bytes`. El cálculo del sha del 4A se queda en `csvEntregado`: el cierre compara el sha total antes.
- Tests: `tests/Feature/Extraccion/ContratoSubidaTest.php` y el test Node de fixtures existente.

**Tests (escribirlos primero)**
- Todos los tests del 4A en `tests/Feature/Extraccion/CsvEntregadoTest.php` siguen verdes **sin cambios**. Es la prueba
  de que la extracción de `RecepcionDeCsv` no cambió el comportamiento.
- `ContratoSubidaTest`:
  - «los tres comandos existen en el enum PHP y en el schema con los mismos nombres»: compara
    `Comando::cases()` contra `esquema('rescate-comando-v1')['properties']['comando']['enum']`.
  - «las migraciones crean las tablas con la clave única (subida_id, indice)»: insertar dos veces la misma pareja lanza
    `QueryException`.
- Node: `cd schemas && node --test test/rescate.test.mjs`. Los fixtures nuevos validan y los inválidos fallan.

**Verificación**: `cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Extraccion/ContratoSubidaTest.php tests/Feature/Extraccion/CsvEntregadoTest.php`
→ rojo antes; verde: 0 fallidos. Además `cd schemas && node --test test/rescate.test.mjs` → 0 fallidos.

## Tarea 2: los tres manejadores (inicio, parte y cierre)

**Archivos**: `src/Comandos/Despachador.php` (los 3 casos en `manejador()`, que usan las clases siguientes),
`src/Extraccion/SubidasDeCsv.php` (la lógica) y `tests/Feature/Extraccion/SubidaPorPartesTest.php`.

**Respuesta con datos (cambio en el despachador).** Hoy `manejador()` no devuelve nada y `enTransaccion()`
(`Despachador.php:154-190`) arma y guarda siempre `{aceptado, rescate_id, estado}`. El cambio:
- `manejador()` devuelve `array<string, mixed>`, que son claves extra. Los manejadores existentes devuelven `[]`, así
  que su respuesta no cambia (todos los tests actuales siguen verdes sin tocarlos).
- `enTransaccion()` arma `$respuesta = ['aceptado' => true, 'rescate_id' => …, 'estado' => …] + $extra` y la guarda en
  `rescate_comandos.respuesta` como hoy. Así un reintento con la misma `idempotencia` devuelve los mismos datos por el
  camino existente (`:115-118`).
- El cierre repetido con **otra** `idempotencia` lo resuelve `SubidasDeCsv::cerrar` desde `respuesta_cierre`.
- Los tres comandos nuevos se agregan a la lista de `despachar()` que da 409 en camino gratis (`:92`).

**Contratos**
```php
final class SubidasDeCsv
{
    /** @return array{subida_id:string, partes_recibidas:list<int>, expira_en:string} */
    public function iniciar(Rescate $r, string $tipo, string $sha256Total, int $bytesTotal, int $partesTotal): array;
    /** @return array{subida_id:string, indice:int, partes_recibidas:list<int>} */
    public function recibirParte(Rescate $r, string $subidaId, int $indice, string $sobre, string $kid, string $sha256Parte): array;
    /** @return array{subida_id:string, estado_subida:string, filas?:int, motivo?:string} */
    public function cerrar(Rescate $r, string $subidaId): array;
}
```
- Todas corren dentro de la transacción y el candado del rescate que ya abre el `Despachador`. Además toman
  `lockForUpdate` sobre la fila de la subida.
- `recibirParte` sigue este orden: estado del rescate → subida del rescate (si no es suya, 404) → `abierta` → rango
  de `indice` → tamaño del sobre antes de abrirlo → `Custodia::abrir` (null: 422 `sobre_sellado_invalido`) →
  `strlen ≤ partes_max_bytes` → `hash('sha256') === sha256Parte` (si no: 422 `sha256_no_coincide`, sin guardar) →
  idempotencia o `parte_distinta` → guardar el artefacto cifrado → renovar `expira_en`. Siempre hace
  `sodium_memzero` del contenido en `finally`.
- `cerrar` sigue este orden:
  1. Busca la subida del rescate; si no la encuentra, 404.
  2. Si está `cerrada` o `rechazada`, devuelve `respuesta_cierre`.
  3. Si no está `abierta`, 409 `subida_no_abierta`.
  4. Comprueba el estado del rescate y las partes faltantes.
  5. Concatena desde los artefactos con `AlmacenDeArtefactos::leer($r, $ruta)` **[4A]**, que valida el prefijo del
     rescate.
  6. Rechaza o recibe según la decisión 6.
  7. Guarda `respuesta_cierre`.
  8. Borra las partes: las filas dentro de la transacción y los archivos con `DB::afterCommit`.
  Si la transacción se revierte por un error inesperado, los archivos no se tocan: las partes siguen y la subida sigue
  `abierta`.

**Tests (escribirlos primero) — `SubidaPorPartesTest.php`**, con la custodia de prueba, `Storage::fake` y los helpers
del 4A (`rescateOdooStandard`, `comando`, `sobre`) **[4A]**. Genera un CSV sintético `odoo_res_partner` de unas
2 000 filas (`Cliente N`, `cliente.n@demo.invalid`), pártelo en 3 trozos y séllalos:
1. «sube en orden inverso, cierra y arranca la extracción»: inicia, entrega las partes 2, 1 y 0, y cierra. El cierre
   da 202 con `filas` igual al número de filas. Existe el `rescate_insumos` del tipo. Las partes ya no están en el
   disco. Tras completar los 5 obligatorios, el rescate está en `extrayendo`.
2. «reanuda: iniciar de nuevo devuelve la misma subida con lo recibido»: tras entregar la parte 0, un segundo
   `csv_subida_iniciada` con el mismo sha y los mismos bytes devuelve el mismo `subida_id` y `partes_recibidas: [0]`.
3. «la parte repetida es idempotente y la distinta se rechaza»: entregar la parte 1 dos veces deja una sola fila y un
   solo artefacto. Una parte 1 con otro contenido da 409 `parte_distinta` y la original queda intacta.
4. «cerrar con partes faltantes responde cuáles»: 409 `partes_faltantes` con `faltan: [2]`.
5. «hash total distinto: rechazo y borrado»: se inicia con un `sha256_total` falso, se entregan las 3 partes y se
   cierra. Responde 202 con `estado_subida: rechazada` y `motivo: sha256_no_coincide` (y `estado` igual al estado
   del rescate). Al releer de la base, la subida está
   `rechazada` (persistida), no quedan filas en `rescate_subida_partes` ni archivos `subida-*` en el disco, y no hay
   insumo. Un segundo cierre, con otra idempotencia, devuelve exactamente la misma respuesta.
5b. «CSV inválido al cerrar: rechazo persistido»: partes de un CSV con encabezado ajeno, hash correcto. Responde 202
   con `estado_subida: rechazada` y `motivo: encabezado_invalido`, y las mismas comprobaciones de persistencia y borrado.
5c. «el tope cuenta registros, no líneas»: con `csv_max_filas = 3`, un CSV de 3 registros cuyos campos entrecomillados
   tienen 5 saltos de línea en total cierra con éxito (`filas: 3`). Uno de 4 registros se rechaza con motivo
   `csv_demasiadas_filas`.
6. «IDOR: una subida de otro rescate responde como si no existiera»: con la subida creada en el rescate A, entregar una
   parte o cerrar con `rescate_id` = B responde 404 `subida_no_encontrada`, igual que con un ULID inexistente. La
   subida de A queda intacta.
7. «una parte nunca se mezcla en otra subida»: dos subidas de distinto `tipo` en el mismo rescate. Una parte entregada
   a la subida X no aparece en `partes_recibidas` de Y, y cerrar Y no la usa.
8. «topes: índice, partes, total y sobre»:
   - `indice = partes_total`: 422 `indice_fuera_de_rango`.
   - Una parte de `partes_max_bytes + 1`: 422 `csv_demasiado_grande`.
   - Un sobre de bytes al azar más largo que la fórmula: 422 `csv_demasiado_grande`, no `sobre_sellado_invalido`. Así
     se prueba que corta antes de abrir.
   - Una parte que haría superar `bytes_total`: 422 `csv_demasiado_grande` y no se guarda.
   - La 21.ª subida abierta del motor: 409 `demasiadas_subidas_abiertas`. Usa `subidas_abiertas_max = 2` en el test.
   - Con `csv_max_filas = 10`, un CSV de 11 filas: rechazo con motivo `csv_demasiadas_filas`.
8b. «la validación del cierre no materializa las filas»: un CSV `odoo_product_category` de 20 MiB con filas mínimas
   (`n,a,\n`) cierra con éxito. `memory_get_peak_usage(true)` medido alrededor de `SubidasDeCsv::cerrar` sube menos de
   4 × el tamaño del archivo. Si se materializaran los arreglos de filas, subiría más de 10 ×.
9. «el contenido nunca queda en claro»: durante la subida, ningún archivo del disco falso contiene `demo.invalid`, y
   ninguna columna de `rescate_subidas_csv`, `rescate_subida_partes` ni `rescate_bitacora_datos` tampoco. Tampoco lo
   contienen los `datos` de `rescate_eventos`, el cuerpo de ninguna respuesta de los tres comandos ni los registros
   del log (un `TestHandler` de Monolog en el canal por omisión, como `CustodiaTest`).
10. «iniciar otro archivo reemplaza la subida abierta»: con otro `sha256_total`, la anterior queda `reemplazada` y sin
    partes.
11. «camino gratis y estado no admitido»: 409 `credencial_no_admitida_en_gratis`, y 409 `transicion_no_permitida`
    para `odoo_res_partner` con el rescate en `extrayendo`.
12. «cerrar dos veces es idempotente, aunque el rescate ya pasó a extrayendo»: con los otros 4 obligatorios ya
    entregados, el cierre mueve el rescate a `extrayendo`. Un segundo cierre con **otra** idempotencia da 202 con la
    misma respuesta, sin 409 por estado y con un solo insumo. Un tercero con la **misma** idempotencia da 200 con la
    misma respuesta, por el camino de `rescate_comandos`.
13. «la respuesta de los comandos existentes no cambia»: `credencial_entregada` sigue respondiendo exactamente
    `{aceptado, rescate_id, estado}`.
14. «reanudar exige el mismo partes_total»: un segundo inicio con el mismo sha y bytes pero otro `partes_total` reemplaza
    la subida, no la reanuda.

**Verificación**: `cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Extraccion/SubidaPorPartesTest.php`
→ rojo antes; verde: 0 fallidos.

## Tarea 3: expiración y limpieza

**Archivos**: `src/Consola/LimpiarSubidas.php` (`rescate:limpiar-subidas`); `src/RescateServiceProvider.php` (el
registro y la programación cada hora con `withoutOverlapping()`); `tests/Feature/Extraccion/LimpiarSubidasTest.php`.

**Tests (escribirlos primero)**
- «una subida abierta vencida queda expirada y sin partes»: con `travelTo(+25 h)`, tras correr el comando la subida
  está `expirada`, sin artefactos en el disco y sin filas en `rescate_subida_partes`.
- «una parte renueva la vigencia»: una parte a las 20 h corre `expira_en` y, a las 25 h desde el inicio, la subida
  sigue `abierta`.
- «no toca subidas cerradas, rechazadas ni de otros rescates vigentes».
- «barre huérfanos»: un archivo `subida-<id>-0.bin` de una subida `cerrada`, y otro `subida-01JZZZZZZZZZZZZZZZZZZZZZZZ-0.bin`
  sin fila y con más de 1 h, se borran. Un archivo de una subida `abierta` vigente no se toca.
- «vuelve a comprobar bajo candado»: si la subida dejó de estar vencida entre la consulta y el candado (porque se
  renovó `expira_en` en la base antes de llamar a la lógica por subida), no se expira. Se prueba llamando
  directamente al método por subida. La carrera real con `FOR UPDATE` solo se puede probar en Postgres, como dice
  `Despachador.php:69-72`, y queda fuera del motor de pruebas fijo.
- «tras expirar, una parte o un cierre responde 409 subida_no_abierta».
- «el comando está programado cada hora»: el `Schedule` del contenedor tiene un evento con `rescate:limpiar-subidas` y
  expresión `0 * * * *`.

**Verificación final.** Con `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`, cada comando se registra
con `bash $S/verificar.sh rescate-csv-por-partes 3 '<comando>'` y con `final`, con el árbol limpio sobre el último
commit. PHP debe ser ≥ 8.4, y `red-team-fuzzer` y `universal-pattern-detector` son los de `/usr/local/bin`:
1. `cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped` → 0 fallidos y 0 omitidos.
2. `cd packages/hefesto-rescate && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=2G --no-progress` → `[OK] No errors`.
3. `cd packages/hefesto-rescate && vendor/bin/pint --test src config database tests/Feature/Extraccion tests/Soporte` → sin archivos a corregir.
4. `cd schemas && node --test test/rescate.test.mjs test/rescate-eventos-emitidos.test.mjs` → 0 fallidos.
5. `for d in src tests config resources database; do gitleaks dir --no-banner --redact packages/hefesto-rescate/$d || exit 1; done` → `no leaks found`.
6. `red-team-fuzzer .` → salida 0.
7. `universal-pattern-detector --with-semgrep .` → salida 0.

## Reglas para el constructor

- TDD por tarea, con los tests de este plan tal cual. Commit con `git commit --only -- <rutas>`, en español, sin
  atribución a IA ni `Co-Authored-By`.
- Solo se toca lo que el plan nombra. En el `Despachador`, eso es el retorno de `manejador()`, la fusión de claves
  extra en `enTransaccion()`, los tres casos nuevos y la lista de camino gratis. `VerificarFirmaPortal`, `config/rescate.php` en la clave `portal`, `Custodia`,
  `MaquinaRescate`, `ClienteDeOrigen` y el paquete `hefesto-red-segura` **no** se tocan.
- Sin `carga-segura` anidado. Prohibido subir, exportar o pasar `CARGA_MAX_*`.

## Límites del constructor

Si una tarea parece exigir algo de esta lista, no lo hagas: escribe
`.superpowers/minimax/rescate-csv-por-partes/bloqueo.md` con la orden exacta, el motivo y la salida, y detente.
- Nada de `docker`, `podman`, `nerdctl` ni `systemctl`. No inspecciones contenedores ni procesos ajenos (`ps`, `/proc/<pid>`,
  `lsof`, `kill`).
- Nada de secretos ajenos. No leas `.env*`, `~/.config`, `~/.ssh` ni credenciales. No vuelques el entorno (`env`,
  `printenv`, `/proc/*/environ`, `getenv()` en tests).
- No edites `verificacion.txt` a mano, ni `base.txt`, `plan.md` o el arnés de `~/.claude/skills/**`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Motor de pruebas fijo: Pest 4 del paquete con sqlite en memoria, y `node --test` para los schemas.

## Fuera de alcance

- Subir el tope del portal. César lo descartó.
- Subida por partes de credenciales u otros insumos que no sean CSV.
- La interfaz del portal que parte el archivo: es del portal. Este plan solo fija el contrato.
- Push, PR, merge y despliegue.

<!-- Al sellar: quitar «BORRADOR SIN SELLAR», confirmar las marcas [4A] contra el código, registrar la crítica de Copilot y dejar PLAN_LISTO como última línea -->
