# asterisk-endurecido-r3 — informe del constructor

Rama `ci/asterisk-endurecido-r2` (worktree `asterisk-endurecido-r3`), base `90e3a85b`.
Plan: `.superpowers/minimax/asterisk-endurecido-r3/plan.md`.

## Qué se hizo

| Tarea | Commit | Qué cambió |
|---|---|---|
| 1 | `8ce2cc14` | La IP de tailnet del Xeon sale de los 15 archivos versionados de `infra/asterisk/` (forma literal y forma con los puntos escapados). En su lugar queda `100.64.0.10`, que el propio README ya declaraba como IP de ejemplo, y los comentarios dicen dónde va el valor real. Test nuevo `p-ip` en `publicacion.bats`. |
| 2 | `ac3dd228` | Workflow `.github/workflows/asterisk-imagen.yml`: dispara solo con `push` a la rama de CI, permiso único `contents: read`, runner de GitHub, construye la imagen, la revisa (versión, uid/gid, cantidad de módulos, bibliotecas faltantes, módulos CDR/CEL, cabeceras) y corre el humo, sin publicar la imagen, sin credenciales y sin artefactos. Test estático `ci-imagen.bats`. |
| 3 | `3469ee52` | El nombre de host de la tailnet del Xeon sale de los 9 archivos versionados (`laboratorio.tailnet.example` en su lugar) y `humo.sh` ya no fija a mano la ruta del cliente de REGISTER (la toma del entorno). Tests nuevos `p-host` y `p-home` en `publicacion.bats`. |
| — | `a6b2c8d4`, `c097d8c5` | Correcciones de la revisión del arquitecto (ver abajo). |

## Evidencia

Todo en `.superpowers/minimax/asterisk-endurecido-r3/verificacion.txt`, con su código de salida real.

- Tarea 1: rojo de `p-ip` registrado **antes** del reemplazo; después, los 84 bats sin Docker en verde,
  la búsqueda de la IP en todo el repositorio vacía, los cuatro pares de código/test comprobados y
  `shellcheck -S error` sin hallazgos.
- Tarea 2: rojo de `ci-imagen.bats` registrado con el workflow **ausente** (se apartó el archivo y se
  restauró), después los 10 tests en verde y `actionlint` en 0.
- Tarea 3: rojos de `p-host` y `p-home` registrados **antes** de los reemplazos; después los 95 bats
  en verde, la búsqueda del nombre de host vacía y `softphone-configuracion.cjs` en 0.
- Verificación final: la lista completa del plan en verde, más `red-team-fuzzer .` (0 ALTO, 0 MEDIO) y
  `universal-pattern-detector --with-semgrep .` (0 ALTO, 0 MEDIO, 4 BAJO).

## Revisión del arquitecto

`revisar` (Codex) devolvió CAMBIOS cuatro veces y se corrigió lo que objetó, sin tocar el alcance.
En la cuarta ronda el arquitecto **replanificó** (plan v2, con una sección «## Cambios al plan»): los
criterios funcionales no cambian, cambia la forma de probarlos, y el cambio queda limitado a
`infra/asterisk/tests/ci-imagen.bats`.

- **Ronda 1**: la suite comprobaba la presencia de cosas pero no protegía contra regresiones varios
  criterios del plan (permisos, `--build-arg`, acción de publicación de imágenes, tailnet y
  transcripción encendidas, job único, comando de limpieza completo). Se añadieron esas aserciones.
- **Ronda 2**: la lista de ramas podía traer ramas extra; no se comprobaban el nombre del workflow ni
  el grupo de concurrencia; del entorno del humo se miraban los nombres pero no los valores; contar
  apariciones del modo estricto no demuestra que cada comprobación de la imagen esté en su propio paso;
  y la prohibición no detectaba un inicio de sesión en un registro. Se corrigieron las cinco.
- **Ronda 3**: el test buscaba fragmentos, de modo que una comprobación podía faltar o estar en un
  comentario; y las variables del humo se validaban sobre el paso entero. Se exigieron el comando
  completo y el bloque `env:`.
- **Ronda 4 y plan v2**: `setup()` ahora acepta `WF_OVERRIDE` (para probar cada aserción contra una
  copia mutada del workflow), se añadieron `_run_del_paso()`, `_env_del_humo()` y
  `_exige_comando_estricto()`, y `c7` compara el bloque `env:` entero con los once pares esperados.

Cada aserción nueva se comprobó **mutando** el workflow: quince mutaciones en total (rama extra,
nombre distinto, grupo distinto, valor de entorno equivocado, variable de entorno de más, variable
fuera del bloque `env:`, dos comprobaciones en un mismo paso, paso sin modo estricto, acción de
publicación de imágenes, registro con inicio de sesión, predicado de la versión eliminado, comando
convertido en comentario, línea de `env:` comentada, y las dos mutaciones del plan v2) hacen fallar
el test que corresponde; con el workflow restaurado no falla ninguno.

## Cosas que hay que saber

- **El plan dice «las 12 variables de entorno del paso 6» y son 11.** La enumeración del propio plan
  (imagen y proyecto: 3; red: 2; puertos: 3; certificados: 3) da 11, y esas 11 son las que se
  comprueban con su valor. El plan v2 ya lo corrige: «12 variables» era un conteo incorrecto.
- **El comando de verificación `git grep -nE '/home/'` del plan v2 no puede salir vacío sobre todo el
  repositorio**, y no por culpa de esta rama: hay 116 archivos de `origin/develop` que ya traen
  `/home/` (`.gemini/config.json` y los `plan.md` de `.superpowers/` de slug antiguos, que están
  versionados). La rama **no agrega ninguno** y dentro de `infra/asterisk` —el alcance del criterio—
  hay cero. La evidencia registrada es la versión con el pathspec: `! git grep -nE "/home/" --
  ":(top)infra/asterisk"`.
- **Los 4 hallazgos BAJO del detector de patrones son preexistentes** (`main` de `llamada-wss-prueba.py`
  y de `registro-wss-prueba.py`, `digest`, `conectar` del softphone). Son del árbol copiado en
  `90e3a85b`, no de estas tres tareas: el diff de mis commits sobre esos archivos son ocho
  reemplazos literales de un valor. Refactorizarlos introduciría patrones que el plan evaluó y
  descartó explícitamente, y quedaría fuera de alcance.
- **Nada se pushed ni se desplegó**, como manda el plan («Sin push»; el push lo hace el arquitecto).
  La rama remota `ci/asterisk-endurecido-r2` **no existe** todavía: `git ls-remote` sale vacío, así
  que el push del arquitecto no necesita `--force`.
- **La historia de la rama todavía trae la IP y el nombre de host** (68 y 43 líneas, todas en las
  líneas que los commits *borran*). Es lo que el plan anticipa: por eso el arquitecto aplana la rama
  en un solo commit antes de publicar. En el árbol de trabajo ya no queda ninguno de los dos:
  `git grep` da 0 archivos en los dos casos. Las únicas IPs de tailnet que la rama agrega al diff
  son el rango `100.64.0.0/10` del árbol copiado; ninguna IP personal.
- **El build y la prueba de humo reales los hace GitHub Actions**, no el constructor: este plan no tiene
  sección `## Docker permitido`, así que no se ejecutó Docker ni `humo.sh`. El workflow queda sin probar
  de punta a punta hasta que el arquitecto empuje y el run de Actions quede en verde.

## Fuera de alcance (no se tocó)

El dialplan (`templates/extensions*.conf.tpl`), `extensions*.conf`, `local/`, el Dockerfile, `build/`, el
laboratorio vivo y el `docs/CI-RUNNERS-XEON.md`.
