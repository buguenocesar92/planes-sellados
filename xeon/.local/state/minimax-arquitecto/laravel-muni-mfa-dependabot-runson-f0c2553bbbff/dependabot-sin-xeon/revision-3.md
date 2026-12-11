La implementación cumple el plan sellado. La revisión anterior no dejó ítems pendientes, así que no hay nada marcado como [REPETIDO].

**Tarea 1: guardia y su test**
- `guardia-runs-on.sh`, `guardia-runs-on.test.sh` y `guardia-runner.yml` coinciden línea por línea con el contenido exacto del plan.
- Los dos `.sh` quedaron ejecutables (modo 100755).
- Los ocho casos del test prueban el comportamiento real: una sola línea, `triggering_actor`, escalar de bloque, plantilla en un directorio extra, menciones de Dependabot fuera de `runs-on`, un comentario después de `runs-on` y un repo sin workflows.
- El rojo quedó registrado antes del arreglo: `ci.yml:22` y `secretos.yml:23`, con salida 1.
- El commit tiene el mensaje del plan, solo esos tres archivos y ninguna atribución a IA.

**Tarea 2: Dependabot sigue `vars.RUNNER_CI`**
- `.github/workflows/ci.yml:22` y `.github/workflows/secretos.yml:23`: el reemplazo es exacto. La expresión pasa a `vars.RUNNER_CI == 'xeon' && (fork) && ...` y el resto queda igual, incluida la guardia de forks (`head.repo.full_name == github.repository`).
- Por precedencia, `&&` se evalúa antes que `||`, así que el comportamiento es el pedido: `xeon-ci` solo si `RUNNER_CI` es `xeon` y la PR no viene de un fork; en cualquier otro caso, `ubuntu-latest`.
- No había comentarios que corregir; confirmé que el diagnóstico de "ninguno" era cierto.
- En `CHANGELOG.md` se añadió la línea bajo `## [Sin publicar]`, con el estilo Keep a Changelog del archivo.

**Verificaciones**
- Los seis comandos de la tarea 2 y los dos escáneres están registrados con la salida esperada.
- Las tres primeras líneas de `verificacion.txt` son intentos interrumpidos: tienen inicio pero no fin. El mismo comando se repitió completo después, y el archivo no muestra ediciones fuera de lo que escribe `verificar.sh`.
- `universal-pattern-detector` dice "0 archivos analizados". No es un fallo de la implementación: su heurística no cubre archivos `.sh` ni `.yml`, y `red-team-fuzzer` sí analizó los 6 archivos del diff, sin hallazgos.

**Alcance y seguridad**
- El diff toca solo los seis archivos previstos.
- No cambia `RUNNER_CI`, ni las condiciones `if:`, ni versiones de acciones (el checkout sigue fijado por SHA).
- El workflow nuevo usa `contents: read` y `persist-credentials: false`.
- No hay secretos, inyección de expresiones, SSRF ni IDOR.

VEREDICTO: APROBADO
