**Revisión de sin-xeon, ronda 1: no hay cambios que pedir.**

Comparé el diff, el log y `verificacion.txt` contra el plan sellado.

**Tarea 1** (los workflows de CI pasan a ubuntu-24.04 y se agrega «CI listo»)
- El diff de `ci.yml`, `imagen.yml`, `preview.yml` y `supply-chain.yml` tiene exactamente los 10 reemplazos de 6 líneas por las 3 que pide el plan. El job `ci-listo` está al final de `ci.yml`, idéntico al del plan (`needs` con los cuatro jobs, `if: always()`, `permissions: {}`, `timeout-minutes: 5`, sin `continue-on-error`). El valor de `RESULTADOS` llega por `env`, no metido dentro del `run`, así que no hay inyección de expresiones.
- `tests/Feature/CiSinXeonTest.php` es igual al contenido exigido. Los 8 reemplazos en los tests existentes coinciden línea a línea, y la parte de `CiInstalaConTokenAcotadoTest.php` que prueba el token de Composer no se tocó.
- `desplegar.yml` y `migrar.yml` quedan sin cambios: lo fija el hash sha256 del test y lo confirma el `git diff` vacío del Verde.
- **Rojo:** fallan exactamente 25 tests y todos son aserciones (`Failed asserting…`), ninguno es error de entorno. Lo esperado.
- **Verde:** sale 0 y la política de runners responde todavía con el mensaje antiguo, lo que es coherente porque corrió antes de la Tarea 2. La verificación de alcance también sale 0.

**Tarea 2** (la política de runners deja de aceptar el conmutador del Xeon)
- `check-workflow-runners.sh` cambia como pide el plan: sale la variable `canonica`, cambian la condición y los mensajes, y el comentario es el nuevo.
- En el test, el caso `canonica` pasa a `esperar 1`, las 16 cadenas `fuera de vars.RUNNER_CI` cambian, no se borró ningún caso y está el bloque nuevo sobre `actionlint.yaml`.
- En `.github/actionlint.yaml` se quitan las líneas 3-4 y la 8.
- **Rojo:** muestra `canonica: se esperaba salida 1 y fue 0`. **Verde:** sale 0, con `shellcheck` y Pest. La verificación de alcance sale 0.

**Commits y verificación final**
- Hay 2 commits, con los asuntos exactos del plan y sin atribución a IA. Cada uno toca solo los archivos que le corresponden.
- Verificación final, los 7 pasos en 0:
  - precondición;
  - `actionlint`;
  - Pest, los scripts de política y `bats`;
  - `red-team-fuzzer`: 0 hallazgos altos. El único medio está en `tests/Pest.php:376`, que esta rama no tocó;
  - `universal-pattern-detector`;
  - `gitleaks`: sin filtraciones;
  - comprobaciones de git.
- En GitHub (`ci-github.sh`), sobre `bd40a98`: 10 checks, 8 en verde (incluido «CI listo») y 2 omitidos. Los omitidos son Firma Cosign y Provenance, que solo corren en push a main.
- Los avisos (`!`) que muestra Pest en todos los tests salen de un `file_get_contents`; el plan da por esperados esos avisos porque el worktree no tiene `.env`. Ningún test falla.

**Seguridad:** no veo secretos, inyección de expresiones en `run`, IDOR ni SSRF. Los permisos de `ci-listo` quedan vacíos.

**Para revisar a mano, sin bloquear:** `universal-pattern-detector` dice que analizó 0 archivos del diff. Es una limitación de esa herramienta, no un fallo de MiniMax, pero conviene saber que ese escáner no miró nada en esta rama.

VEREDICTO: APROBADO
