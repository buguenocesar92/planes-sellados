# Reporte: una unidad base por familia (kilo, metro, litro)

Slug: `unidad-base-por-familia` · Rama: `bugfix/claude-unidad-base-por-familia` · Base: `c1c47a4`

## Qué se hizo

La restricción que fallaba en el CI era el índice parcial único
`unidades_medida_unica_base` (migración `2026_10_18_000002`), que admitía **una sola**
unidad base por ferretería. El modelo de negocio ya era el contrario: el conversor y
`docs/02` describen **familias** (kilo, metro, litro), cada una con su base, y la
conversión entre familias distintas falla con `unidades_incompatibles`.

Las tres tareas del plan se implementaron tal cual, en orden, con test rojo antes del
código en cada una.

### Tarea 1 — migración que permite una base por familia

- Nueva migración `api/database/migrations/2026_12_06_000001_unidad_base_por_familia.php`:
  `up()` deja caer el índice; `down()` lo vuelve a crear (y falla a propósito si alguna
  ferretería ya tiene más de una base: volver atrás obliga a decidir antes).
  La migración `000002` **no** se tocó, porque ya corrió en las bases existentes.
- `MatrizDeVariantesTest`: import `use Illuminate\Support\Facades\DB;` y nueva prueba
  `test_una_ferreteria_tiene_una_base_por_familia()`, que crea dos bases (kilo y metro)
  en la misma ferretería y comprueba que el índice `unidades_medida_unica_base` ya no
  existe en `pg_indexes`.
- Corrección del bug latente de `test_la_bolsa_de_cemento_se_convierte_en_kilos`: la
  variante se armaba con `conUnidades($producto, $bolsa, $bolsa, '40')`, es decir con la
  **bolsa** como unidad de venta, lo que hacía que
  `presentacionEnUnidadesDeVenta()` devolviera `1` en vez de `40` (la comparación de
  unidades sale antes de mirar el contenido). Ahora es
  `conUnidades($producto, $bolsa, $base, '1')`: el producto se mide en kilos y se vende
  por kilo, que es el caso documentado en el docblock del conversor y en `docs/02`.

### Tarea 2 — la unidad derivada apunta a una base de la misma ferretería

- `StoreUnidadMedidaRequest::rules()`: `unidad_base_id` pasa de la regla de texto
  `exists:unidades_medida,id` a
  `Rule::exists('unidades_medida', 'id')->where('tenant_id', ...)->where('es_base', true)`.
  Así una derivada no puede apuntar a otra derivada (ni a una base de otra ferretería),
  y `familiaDe()` — que resuelve un solo salto — nunca recibe una cadena rota.
- `StoreUnidadMedidaRequest::messages()`: mensaje de `unidad_base_id.exists` actualizado.
- Dos pruebas nuevas en `MatrizDeVariantesTest`:
  `test_una_unidad_derivada_no_puede_apuntar_a_otra_derivada` (422 sobre
  `unidad_base_id`) y `test_una_unidad_base_no_declara_otra_base` (422 con el mensaje
  «es la base de su familia»).

### Tarea 3 — textos al día

- Los tres bloques «DECISION DE NEGOCIO PENDIENTE…» de `MatrizDeVariantesTest` se
  reemplazaron por la línea de decisión del 6-dic-2026.
- Docblock de `familiaDe()` en `ConversorDeUnidades`: ya no dice que el índice garantiza
  una sola base por ferretería.
- Mensaje de validación de `StoreUnidadMedidaRequest`: «es la base de su familia».
- Comentario de `UnidadMedidaFactory::base()`: «Una unidad base (su propia familia): piezas».
- `docs/02-MODELO-DE-DATOS.md`: párrafo nuevo **Una base por familia** después de la tabla
  de ejemplo de unidades.

## Commits

| Commit | Mensaje | Rutas |
|---|---|---|
| `dcda0fc` | `fix(unidades): una unidad base por familia y no una por ferreteria` | migración nueva + `MatrizDeVariantesTest.php` |
| `111503d` | `fix(unidades): una unidad derivada solo apunta a una base de su ferreteria` | `StoreUnidadMedidaRequest.php` + `MatrizDeVariantesTest.php` |
| `fe94e51` | `docs(unidades): textos al dia con una base por familia` | request, conversor, factory, pruebas y `docs/02` |

## Verificaciones

| Tarea | Tipo | Resultado |
|---|---|---|
| 1 | roja (`--rojo`) | el comando falló como se esperaba: `Could not open input file: api/database/migrations/2026_12_06_000001_unidad_base_por_familia.php` (exit distinto de 0) |
| 1 | verde | exit 0 — `php -l` sin errores en los dos archivos y los nueve `grep` del plan en verde |
| 2 | roja (`--rojo`) | el comando falló como se esperaba: la regla `->where('es_base', true)` y los dos nombres de prueba no existían todavía |
| 2 | verde | exit 0 — `php -l` sin errores y los cuatro `grep` del plan en verde |
| 3 | roja (`--rojo`) | el comando falló como se esperaba: quedaban los «DECISION DE NEGOCIO PENDIENTE», «base de la ferreteria» y «garantiza que solo haya» |
| 3 | verde | exit 0 — `php -l` sin errores en los cuatro PHP y los siete `grep` del plan en verde |
| final | `red-team-fuzzer .` | exit 0 — 0 ALTO, 0 MEDIO (11 archivos analizados contra `c1c47a4`) |
| final | `universal-pattern-detector --with-semgrep .` | exit 0 — 0 ALTO, 0 MEDIO, 0 BAJO (3 archivos analizados) |

La salida completa de cada comando, con su código de salida real, queda en
`verificacion.txt` de este mismo directorio.

## Lo que NO se ejecutó localmente

- **Las migraciones no se corrieron localmente.** No hay base de datos PostgreSQL en este
  entorno y el constructor no tiene acceso a Docker. En particular, la migración nueva
  (`DROP INDEX`) y su reversa (`CREATE UNIQUE INDEX`) no se probaron contra una base real.
- **PHPUnit no se corrió localmente.** `api/vendor` no está instalado en este worktree y la
  suite necesita PostgreSQL (la RLS y los gatillos de stock no existen en SQLite, según
  `docs/10-PRUEBAS-Y-ESTADO.md`). Las pruebas nuevas
  (`test_una_ferreteria_tiene_una_base_por_familia`,
  `test_una_unidad_derivada_no_puede_apuntar_a_otra_derivada`,
  `test_una_unidad_base_no_declara_otra_base`) y la corregida
  (`test_la_bolsa_de_cemento_se_convierte_en_kilos`) quedan para el CI del PR.

La comprobación local de la Tarea 2 se hizo por lectura del código de Laravel 13.45
instalado en otro worktree: `Illuminate\Validation\Rules\DatabaseRule::where()` convierte
`true` en `'1'`, que PostgreSQL acepta como literal booleano, y
`TestResponse::assertJsonValidationErrors()` compara con `Str::contains()`, de modo que
el mensaje largo «La unidad base no declara otra unidad base: es la base de su familia.»
contiene el fragmento que la prueba exige.

## Fuera de alcance (no se tocó)

Columna `familia`, cadenas de más de un salto en `familiaDe()`, el frontend, la migración
`000002`, el push y el PR (los hace el arquitecto).
