# hefesto-scaffold: req-mejoras (27-nov-2026)

Opus revisó la rama `feature/req-mejoras` y salió APROBADO en la primera ronda (`revisar` con salida 0). Todo quedó en local: no hay push, PR ni CI. Construyó Fable 5.2.

| Commit | Cambio |
|---|---|
| 62fff01 | Plan y tests de aceptación, escritos antes de sellar |
| 0edcb06 | Los errores de `schema:*` y `architect` se ven tal cual en la terminal (`OutputFormatter::escape` en lugar de `htmlspecialchars`) |
| ee0d623 | Sin `--json`, `schema:*` muestra el error de `modulos.mjs` y sale 1, en vez de decir «No hay contratos» |
| 603d898 | `tablasDe()` en `MigracionesPortablesTest` lista solo la base de su conexión |

## Verificación

- Los tests nuevos fallaron antes del cambio y pasan después.
- El test fantasma de portabilidad fallaba en MariaDB y PostgreSQL y ahora pasa en los dos. El rojo de PostgreSQL se comprobó antes de sellar.
- La suite `tests/Generador` corre sin fallos.
- PHPStan (`generador/Consola`), Pint y `red-team-fuzzer` no dan errores. `universal-pattern-detector` solo da avisos bajos que ya existían.
- No quedaron contenedores de prueba.

## Pendientes

- **Warnings de Pest:** aparecen 574 porque el worktree no tiene `.env`. El CI lo copia desde el archivo de ejemplo, así que allá no salen. Una regla de permisos impide crearlo en local. Para resolverlo de raíz hay dos opciones, y la elección es de César:
  - activar `restrictWarnings` en `phpunit.xml`, que también silencia warnings legítimos;
  - reescribir `TestCase::createApplication()`.
- **Test «risky»:** hay 1 sin identificar en `tests/Generador`.
- **Otras salidas de `ComandoArquitecto`:** escriben texto sin `OUTPUT_RAW` (líneas 67, 104-127, 163 y 175). Un `<etiqueta>` dentro de un motivo o de un JSON se interpretaría como formato.
- **PostgreSQL en el host:** el PHP del Xeon no trae `pdo_pgsql`. `portabilidad.sh` lo resuelve corriendo esa parte con la imagen `hefesto-scaffold-app:release-20261122`.
- **PR:** depende de `feature/req-contrato`, que a su vez espera que `sm-contrato` llegue a develop.

## Cierre req-mejoras-raw (27-nov)

APROBADO por Opus en la primera ronda. Construyó haiku; no hubo fallos de cuota, así que no se usó la regla de respaldo.

| Commit | Cambio |
|---|---|
| 3e090f2 | Plan y test de aceptación, escritos antes de sellar |
| 10166b5 | `architect` escribe con `OUTPUT_RAW` el JSON (`--json`, `--esquema-preguntas`, `--generar --json`) y las líneas con datos |
| 1fb5a16 | `CiDelNucleoTest`: el test del conmutador hace al menos una aserción aunque `JOBS_SOLO_EN_GITHUB` esté vacía |

- **Defecto corregido:** el nombre `<comment>demo</comment> & co` salía como `demo & co` en el JSON que reciben los agentes.
- **Test risky:** era `CiDelNucleoTest.php:83`, que no ejecutaba ninguna aserción. `sin-risky.sh` revisa el JUnit y ahora informa 0 tests sin aserciones en toda la suite `tests/Generador`.
- **Warnings por `.env` en el worktree:** no se tocó código, por decisión del arquitecto. `README.md:134-137` ya explica que hay que copiar `.env.example` en worktrees y checkouts nuevos, así que no hizo falta agregar otra línea.
- **Motivos, alertas y pendientes:** son textos fijos de `MotorDeRecomendacion`, por lo que no se puede inyectarles etiquetas desde la CLI. En su lugar, el test compara cada línea legible con su texto en el JSON.
