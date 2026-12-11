Revisé la ronda 6 contra el código actual, no solo contra el diff. Los seis pendientes de r5 que pedía el plan están corregidos y probados:

- **r5.1, carga de la librería del semáforo:** `proveedores.sh:27-31` y `criticos.sh:44-47` ahora usan `[[ -r … ]]` y `source … || true`. Está escrito como un `if` en vez del `&&`/`||` literal del plan, pero hace lo mismo y se comporta igual con `set -e`.
- **r5.2, filtro de modelos:** en las ramas `claude)` (`proveedores.sh:809-812`) y `claude-api)` (`:871-874`), la lista de modelos se sobrescribe solo si `declare -F` y `semaforo_filtrar_modelos` salen 0. El test se10d lo comprueba con un filtro que sale 1: se sigue llamando a opus. Con el código anterior la lista habría quedado vacía y el test fallaría.
- **r5.3, test se10 bajo `set -euo pipefail`:** se10b cubre la librería con `return 1` y se10c la librería con chmod 000 (con `skip` y motivo si corre como root). Los dos corren en un `bash -c` aparte (`cadena_con_set_e`). Así el `set -e` sí actúa: dentro de `run` bats lo apaga. Con el `source` sin `|| true` de antes, los dos tests fallarían.
- **r5.4(a):** `_ahora_estable` ahora cubre las dos ventanas pegadas a la medianoche (00:00–00:09 y 23:50–23:59), igual que dice su comentario. El test se15 lo prueba con un `date` falso a las 23:55, a las 00:05 y al mediodía.
- **r5.4(b):** `semaforo-lib.sh:38` usa `|| rc=$?`, con `rc=0` declarado antes en `:29`. El test se14 lo prueba con un python que falla bajo `set -e`.
- **r5.4(c):** ig6 agrega `--nombre=--edit` y `--nombre "--edit"`, los dos con salida 64 y sin escribir nada.

**Verificación (`verificacion.txt`, contrastada con el diff):**
- La suite completa corrió con `ARQ_SEMAFORO=0` (`:7364`) y sin esa variable (`:7908` y `:8472`): 541 tests, todos ok, incluidos los nuevos (se10b–d, se14, se15 y el ig6 ampliado).
- `shellcheck -x` sobre `scripts/contexto/*.sh`, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` salen 0, sin hallazgos.
- El chequeo de alcance (antes ii4) sale 0: los archivos existentes modificados son exactamente los 7 permitidos.

**Alcance y seguridad:** el diff toca solo `SKILL.md`, `semaforo-lib.sh`, `criticos.sh`, `proveedores.sh` y dos archivos de tests, todos dentro de lo permitido. No hay push, merge ni credenciales, no se toca ningún `CLAUDE.md`, `settings.json` ni hook, y no hay vectores nuevos de inyección, IDOR o SSRF.

Como es zona sensible, el plan (r3, punto 20) pide que otra casa confirme antes de fusionar.

VEREDICTO: APROBADO
