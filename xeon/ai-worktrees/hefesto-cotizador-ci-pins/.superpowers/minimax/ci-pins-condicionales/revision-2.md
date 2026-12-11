**Revisión de la ronda 2 de `ci-pins-condicionales`**

El único ítem de la revisión 1 quedó corregido.

**Ítem 1 de la revisión 1: corregido**
- `tools/security/check-toolchain-pins.sh:131-149` agrega `pin_propio`. Si está `core-rs/` sin `docker/base/`, se valida `rust-toolchain.toml`. Si está `data-py/` sin `docker/base/`, se validan `pyproject.toml` y, cuando también falta la integración, el pin de uv de `data-py.yml`. Si la integración está, la comparación cruzada ya falla ante un valor vacío. Los demás pines propios ya los cubrían las comparaciones existentes: `go.mod` y el `Dockerfile` de `gateway-go`, y `Cargo.toml`, `build.sh` y `core-wasm.yml` de `core-rs`. Así no queda ningún pin propio sin validar en `core-rs`, `gateway-go` ni `data-py`.
- `tools/security/check-toolchain-pins.test.sh:417-454` agrega casos con salida 1 y `FALLO` en stderr:
  - `rust-toolchain.toml` faltante y con el pin ilegible;
  - `pyproject.toml` faltante y con el pin ilegible;
  - `data-py.yml` faltante y con el pin ilegible.
- `verificacion.txt` registra:
  - **Rojo:** el test sale 1 con el script anterior. La salida muestra que se esperaba 1 y fue 0 en el caso de `core-rs/` sin `docker/base/`.
  - **Verde:** test, script y `shellcheck` salen 0, con las 9 líneas `AVISO` y la línea final que pide el plan.

**Criterios de aceptación**
- **Pieza ausente:** sale `AVISO` y salida 0. Cumple.
- **Pin ilegible o archivo faltante:** sale `FALLO` y salida 1, ahora también en la combinación que señaló la revisión 1. Cumple.
- **Pines separados:** sale `FALLO` con los dos valores. Cumple.
- **`ubuntu-latest`:** falla siempre, haya o no núcleo. Cumple.
- **Canales:** el test ahora separa stdout de stderr. Comprueba que `FALLO` vaya solo a stderr y `AVISO` solo a stdout. Esto se aparta del contenido literal del plan, pero hace el test más estricto, no más débil.

**Alcance y seguridad**
- Solo cambian los dos archivos del plan. No se toca ningún workflow.
- La palabra `docker` aparece únicamente como ruta de archivo, tal como justifica el plan. No hay `inspect`, `_PASSWORD`, `environ` ni `CARGA_`.
- No hay secretos ni entradas externas que el script ejecute.

**Evidencia remota**
- La última corrida `final` del PR #20 sale 0: todos los checks en `pass` o `skipping`, incluido «Política de workflows».
- La misma corrida comprueba con `git cherry` que la cabeza del PR es `origin/bugfix/claude-ci-salud` y que cada commit de este carril, también el último (`d9b94da`), tiene su equivalente ahí.

**Observaciones que no bloquean**
1. `verificacion.txt` registra la corrección como `tarea=3`, que no existe en el plan. Es solo la etiqueta; la evidencia es válida.
2. `red-team-fuzzer` y `universal-pattern-detector` no se volvieron a correr después de la última corrección. La pasada anterior, sobre los mismos dos archivos, dio 0 hallazgos.
3. Con solo `data-py/`, la línea final dice «el repositorio no tiene piezas del núcleo V6», porque cuenta comparaciones hechas, no piezas. Ese texto ya venía en el script del plan.
4. Quedan casos simétricos sin validar: `docker/base/` sin `core-rs` ni `data-py`, o `integracion-nucleo.yml` sin las otras piezas. Ahí un pin ilegible no falla. Ningún proyecto generado lleva esas combinaciones, porque `docker/base/` e `integracion-nucleo.yml` nunca viajan solos. Si se quiere cerrar del todo, conviene hacerlo en el arreglo de fondo del scaffold.

VEREDICTO: APROBADO
