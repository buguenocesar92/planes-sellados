**Revisión ronda 3 de `pos-mvp`: el ítem de la ronda 2 quedó corregido, pero falta parte de la evidencia que el plan exige para la Tarea 5. Pido cambios por eso.**

**Lo que está bien**
- **Ítem 1 de la revisión 2, corregido** (commit `c285d4e`):
  - `.github/workflows/desplegar.yml:23` usa `if: github.repository == 'Hefesto-spa/hefesto-pos-source'`.
  - `desplegar.yml:67` usa `if: ${{ vars.COOLIFY_DESPLIEGUE == 'true' && github.repository == 'Hefesto-spa/hefesto-pos-source' }}`.
  - Ya no quedan `startsWith`, `needs.construir.result` ni los comentarios de «se hereda».
- **Test sellado intacto.** `tests/despliegue.test.mjs` es igual al bloque del plan (líneas 153-206), línea por línea: no lo reescribieron para que pasara.
- **Criterios de aceptación 1 a 6 de la Tarea 5, cumplidos** según el YAML:
  - el disparo es solo `push` a `main`;
  - los dos jobs llevan la condición del repositorio;
  - hay `permissions: contents: read`;
  - las acciones están fijadas por SHA de 40 caracteres;
  - el job de construcción comprueba `/api/health` y el 503;
  - la publicación queda detrás de la bandera y nombra los tres bloqueos.
- **Alcance.** El commit `c285d4e` solo toca esos dos archivos y no lleva atribución a la IA. Las demás tareas no se tocaron.
- **Seguridad.** El gancho de Coolify se lee de `secrets.COOLIFY_DEPLOY_HOOK` y no hay secretos en el código. Los escáneres no dan hallazgos altos ni medios; solo los dos BAJOS, que el plan deja fuera de alcance.
- **Verificación registrada en esta ronda** (`verificacion.txt:1316-1440`):
  - el test focal da su `PASS`;
  - `pnpm test` termina en `PASS: 15 archivos de prueba.`;
  - `actionlint` sale con `exit=0`.

**CAMBIOS**

1. **Falta el rojo del paso 2 de la Tarea 5.** Archivo: `verificacion.txt` (lo nuevo empieza en `:1316`).
   - **Qué está mal:** después de reescribir el test no aparece ninguna entrada `### VERIFICAR inicio tarea=5 rojo=1`. El plan pide registrar el rojo (`plan.md:208-213`), con la salida `AssertionError [ERR_ASSERTION]: falta la condición del repositorio` y `exit=1`. El único rojo de la Tarea 5 es el de la ronda 1 (`falta .github/workflows/desplegar.yml`), y ese no prueba que el test nuevo detecte `startsWith`.
   - **Corrección exacta:** registrar el rojo con el test nuevo contra el YAML anterior (`a858860`), sin tocar el árbol de trabajo. Por ejemplo:
     ```
     bash $S/verificar.sh pos-mvp 5 --rojo 'git worktree add -f /tmp/pos-rojo a858860 && cp tests/despliegue.test.mjs /tmp/pos-rojo/tests/ && node --experimental-strip-types /tmp/pos-rojo/tests/despliegue.test.mjs; r=$?; git worktree remove --force /tmp/pos-rojo; exit $r'
     ```
     Lo esperado es `falta la condición del repositorio` y `exit=1`. `verificacion.txt` se anexa, no se edita.

2. **Faltan las comprobaciones del paso 4 y el `git diff --stat` del paso 5.** Archivo: `verificacion.txt`.
   - **Qué está mal:** no hay ninguna entrada con los cuatro `grep -c` de `plan.md:310-319`. Tampoco está el `git diff --stat` de `plan.md:332`.
   - **Corrección exacta:** registrarlos con `verificar.sh`, sobre el commit, porque el árbol de trabajo ya está limpio. Por ejemplo:
     ```
     bash $S/verificar.sh pos-mvp 5 'grep -c "github.repository == '"'"'Hefesto-spa/hefesto-pos-source'"'"'" .github/workflows/desplegar.yml; grep -c "^    if: github.repository == '"'"'Hefesto-spa/hefesto-pos-source'"'"'$" .github/workflows/desplegar.yml; grep -c "startsWith\|needs.construir.result\|se hereda\|hereda de" .github/workflows/desplegar.yml; true'
     bash $S/verificar.sh pos-mvp 5 'git diff --stat d176658 c285d4e'
     ```
     Lo esperado es `2`, `1` y `0`, y que el diff liste solo `.github/workflows/desplegar.yml` y `tests/despliegue.test.mjs`.

3. **El YAML no es el contenido exacto del plan.** Archivo: `.github/workflows/desplegar.yml:3`.
   - **Qué está mal:** la línea dice `# Sólo la rama principal y sólo en la organización que aloja el repositorio.`, pero el plan (`plan.md:222`) dice `# Sólo la rama principal y sólo en el repositorio de la organización.`. Es un resto del diseño «por organización» que el plan descartó, y el paso 3 exigía el archivo exacto.
   - **Corrección exacta:** reemplazar esa línea por `# Sólo la rama principal y sólo en el repositorio de la organización.` y commitear con `git commit --only -- .github/workflows/desplegar.yml`. Después, volver a correr el test focal y `actionlint` con `verificar.sh`.

VEREDICTO: CAMBIOS
