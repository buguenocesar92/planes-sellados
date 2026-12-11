# Reporte del constructor: import-emisores-datos

Rama `feature/import-emisores-datos`, cinco commits locales (sin push, merge ni stash):

| Tarea | Commit | Contenido |
|---|---|---|
| 1 | `3c4385c` | Contratos (`ArchivoEmitido`, `Emisor`, `Nombres`, `ErrorDeEmision`, idénticos al plan), `Datos\Guardia`, `Datos\{Esquema,Entidad,Campo,Relacion,MaquinaDeEstado,ReglaDeNegocio}`, `ApoyoEmisores.php` y `NombresYEsquemaTest` |
| 2 | `35c9f10` | `Datos\OrdenTopologico`, `MigracionPortableEmitter`, 5 dorados de migraciones y `MigracionPortableEmitterTest` |
| 3 | `ab4288a` | `HashDeBusquedaEmitter`, `AlcanceDeTenantEmitter` (scope + middleware), 4 dorados y `HashYTenantEmitterTest` |
| 4 | `844780a` | `Datos\CompiladorDeRegla`, `ModeloEloquentEmitter`, 4 dorados de modelos, `fixtures/emisores/phpstan.neon` y `ModeloEloquentEmitterTest` |
| 5 | `af8de19` | `EmisoresDeDatos` (Composite) y `EmisoresDeDatosTest` (sqlite real) |
| 6 | — | Escáneres: sin cambios de código |

Los 13 dorados y el neon commiteados son idénticos byte a byte al plan (comprobado con `diff` contra el plan sobre `HEAD`).
El dorado de academia `HashDeBusqueda.php` difiere del de veterinaria solo en la línea del namespace.

## Verificación (todas re-ejecutadas en serie sobre `af8de19`, salida en `verificacion.txt`)

- Rojo registrado con `--rojo` antes del código en las tareas 1 a 5.
- Pest: `tests/Generador/Importador/Emisores` y `tests/Generador/Importador` → verde (0 fallos; solo avisos de dotenv por no haber `.env`).
- `pest --testsuite=Generador` → exit 0 (723 avisos de dotenv y 1 «risky» que no viene de este carril).
- `./vendor/bin/phpstan analyse --memory-limit=2G` → `[OK] No errors`.
- `./vendor/bin/phpstan analyse -c tests/Generador/fixtures/emisores/phpstan.neon` → `[OK] No errors`.
- `./vendor/bin/pint --test generador/Importador tests/Generador/Importador` → `passed`.
- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO, 17 BAJO
  (tamaño de clase o método y `match` con varias ramas; ninguno de seguridad).

## Desvío del comando del plan (Tareas 1 a 4)

`./vendor/bin/phpstan analyse --memory-limit=2G generador/Importador` **sale con 1 aunque el código esté limpio**: con la
ruta acotada no se analiza `presets/inertia-react/archivos/app/*`, y `phpstan.neon` reporta como error el patrón de
`ignoreErrors` de esa ruta, que queda sin usar («Ignored error pattern … was not matched»). Es anterior a este carril:
`phpstan analyse generador/Importador/Ir` (código del carril 1, sin nada mío) da el mismo error.
Registré en su lugar el análisis completo `./vendor/bin/phpstan analyse --memory-limit=2G`, que es superconjunto
(incluye `generador`) y da `[OK]`. No toqué `phpstan.neon` porque está fuera de alcance.

## Decisiones dentro del margen del plan

- `Esquema` expone además `esAislada(Entidad)` (`claveTenant !== null && rlsIsolated`), con la misma condición que
  `tieneTenantAislado()`. La usan la migración (bloque RLS), el modelo (scope y `$fillable`) y `<tabla>_tenant`.
- `OrdenTopologico::ordenar(Esquema $e, ?array $restricciones = null)`: el segundo parámetro, opcional, deja que el
  emisor calcule las restricciones FK una sola vez («se calculan una vez»). `OrdenTopologico::restricciones()` es público.
- Defensas extra que lanzan `ErrorDeEmision` (ningún IR del corpus las activa): entidad, tabla o campo repetidos;
  `decimal` sin precision o scale; `enum` sin values; entidad aislada sin la clave de tenant; FK sobre la primaria o
  sobre una columna cifrada; clave de tenant cifrada o de tipo text/json/lat_lng (no se puede indexar portable);
  pivote cuya primaria es `string`; dos reglas con el mismo método `calcular*`.
- `Guardia::derivado()` se aplica también a `<tabla>_<col>_index|_unique|_foreign` y a
  `<pivote>_<a>_<b>_primary`, como lista la Tarea 1.
- Pivote con primaria distinta de `id`: `constrained('<tabla>', '<pk>')`, la misma regla que las FK de entidad (el
  plan solo muestra `constrained('<tabla>')`; los dorados usan `id` y no cambian).
- Nombre de relación: además de `Model` y los métodos emitidos, también rechaza nombres de `SoftDeletes`, `HasUuids`
  y del trait de hash (`dondeHash`, `hashDeBusqueda`…).
- Transición repetida con `mfa` distinto: gana `true`, la opción más estricta.

## Dudas de spec y deuda (para el arquitecto)

1. **Pivotes entre entidades aisladas sin RLS ni clave de tenant.** La plantilla de pivote del plan no lleva tenant.
   Si las dos entidades de un `belongsToMany` son `rls_isolated`, la tabla pivote no tiene política ni scope. Las filas
   relacionadas se siguen leyendo a través de los modelos con scope, pero el pivote expone pares de ids entre tenants y
   permite `attach` cruzado en MariaDB/sqlite. No lo cambié porque contradice el contrato. Opciones: rechazar el pivote
   entre entidades aisladas o darle clave de tenant con RLS.
2. **`update()` masivo por query builder se salta `AlcanceDeTenant::alActualizar`.** `Paciente::query()->update(['tenant_id' => …])`
   no dispara eventos del modelo. En PostgreSQL lo frena la política, porque sin `WITH CHECK` reutiliza `USING`; en
   MariaDB y sqlite no. El docblock del dorado («nunca deja … mover una fila de tenant») promete más de lo que el código
   garantiza fuera de PostgreSQL. No toqué el dorado.
3. Lo que ya marca el plan como carril 6: registrar `FijarTenantEnPostgres` después de `auth`.

Nada quedó a medias: las 6 tareas están implementadas y verificadas.

## Ronda de corrección 1 (revision-1.md)

1. `Esquema::TOKEN`: el grupo `num` pasa a `(?:0|[1-9]\d*)(?:\.\d+)?`; `a * 010` y `a * 08` ahora se rechazan
   como tokens sobrantes. Tests agregados al dataset de rechazo y `a * 0.5` al canónico. Commit `a57778b`.
2. `CompiladorDeRegla::factor()`: un menos unario sobre un factor que ya empieza con `-` se emite como `-(...)`.
   `--a` → `-(-(float) $this->getAttribute('a'))`; test nuevo comprueba con `php -l` que `--a`, `a - --b` y `---a`
   compilan. Commit `00f7e6d`.

Rojo registrado antes de cada fix; luego se repitieron en serie todas las verificaciones de las tareas 1-6 y
`final` sobre `00f7e6d`, todas con salida 0.
`ValidadorIr::TOKEN` (carril 1) conserva el patrón anterior: no se tocó, está fuera de este plan.
