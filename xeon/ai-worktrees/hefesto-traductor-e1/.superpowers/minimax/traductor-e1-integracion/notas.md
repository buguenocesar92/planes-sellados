# Notas del arquitecto (10-dic, tras revision-1)

1. PHPStan `e1i-1-stanpre` / `e1i-f-phpstan`: el constructor SÍ paró y escribió `bloqueo.md` (hoy archivado como
   `bloqueo-resuelto-20261210.md`, con la salida literal y el diagnóstico). El cambio a
   `-c .superpowers/minimax/traductor-e1-integracion/phpstan-carril.neon` (líneas `e1i-1-stanpre-c` y `e1i-f-phpstan-c`)
   lo decidió y autorizó el arquitecto, no el constructor: ver `compuerta-apagada-20261210.md`. El archivo es copia
   literal de `traductor-acciones-r2/phpstan-carril.neon` (`includes: ../../../phpstan.neon` +
   `reportUnmatchedIgnoredErrors: false`); no cambia nivel ni reglas. Las líneas literales `e1i-1-stanpre` (rojo) y
   `e1i-f-phpstan` (sin correr) quedan reemplazadas por esas dos; PHPStan completo nivel 8 corrió verde en el CI de
   `0c663611` (19/19).
2. Commit `0c663611` (PuertosTest): no es un arreglo dentro de este slug, sino el rN `traductor-e1-integracion-r2`
   (plan sellado propio, revision-1 APROBADO por Opus). Por qué el CI de `2c524de6` falló y en local no: el job «Pint +
   Pest» (run 48640244041) falló solo en `tests/Generador/NingunCandadoUsaToContainConMensajeTest.php:185`, que reporta
   `Generador/Traductor/Acciones/PuertosTest.php:117-119`. Ese candado no está en `tests/Generador/Traductor`, así que
   `e1i-1-tr` (que sí pasó) no lo corre. PuertosTest no fallaba: no probaba nada (el `$ruta` era una segunda aguja). Es
   un defecto previo de la rama que el candado (presente desde `ab4bacfa`) solo ve en la suite completa del CI.
3. Las verificaciones posteriores al arreglo que pide `plan.md:76-88` se registran en este slug en la ronda de
   corrección (ver `verificacion.txt` tras esta nota).
4. `fusion-ok` sobre HEAD (1 padre tras el rN) se reemplaza por `fusion-ok-head1` sobre HEAD~1, mismo criterio que `arbol-intacto` (plan.md:86-87).
5. Plan v2 (re-plan automático del revisor): pide escribir el registro en `bloqueo.md`, pero `claude-arquitecto.sh:1132` se niega a revisar mientras exista ese archivo. Por orden del arquitecto, el mismo contenido va a `registro-bloqueos.md` (misma carpeta); es la única desviación del plan v2.
6. 18:19 (10-dic): alguien ajeno a esta sesión (botón «Update branch» u otra sesión) empujó `40032f99`, un merge de develop
   (`b912da6f`, PR #268 y #271) encima de `bb15f355`. Eso canceló el CI de `bb15f355`. El arquitecto adelantó la rama
   local con `--ff-only`. El CI de `40032f99` sale 16/19, con dos fallos nuevos que trae ese merge, no este carril:
   - `tests/Generador/GeneradoEnPullRequestTest.php:294`: espera `diff -r --exclude=importer "$GITHUB_WORKSPACE/data-py" data-py` en el job generado.
   - `data-py tests/traductor/test_observar_cli.py::test_un_dorado_hostil_no_rompe_ni_se_ejecuta`: `PipelineError: el IR refinado no cumple el contrato`.
   Hace falta un rN nuevo (integración de develop posterior a 8b0321ca) con diagnóstico propio. Este slug queda sin
   `revisar` final.
