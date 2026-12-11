# /home/cesar/Dev/reports/personal/cas-graneros-candados-heredados.md
# cas-graneros candados-heredados

Rama `fix/candados-hook-y-ci`, 6 commits locales desde la base `91f7d11`. **Sin push**: el plan
deja push, PR y merge fuera de alcance.

Plan sellado: `.superpowers/minimax/candados-heredados/plan.md` (v2, 5 tareas).
Veredicto del arquitecto (Codex): **APROBADO** en la ronda 3, sin pendientes.

## Qué entró

- `tests/Feature/CiDelNucleoTest.php` → borrado (170 líneas). Exigía los workflows del núcleo
  políglota del scaffold (`base-images`, `core-rs`, `core-wasm`, `data-py`, `gateway-go`,
  `generador`), que el generador no copia al proyecto: nacía en rojo con 17 fallos y, como el
  hook pre-push exige la suite verde, bloqueaba el push.
- `tests/Feature/NingunTestExigeUnWorkflowInexistenteTest.php` (nuevo): vigila que ningún test
  vuelva a exigir un workflow que el proyecto no tiene.
- `tests/Feature/HookPrePushTest.php`: los dos tests que ejecutan el hook y no se saltaban ahora
  encadenan el mismo `->skip(herramientaQueFaltaParaElHookPrePush() !== null, …)` que sus hermanos
  (sin bash, como dentro del contenedor, se saltan en vez de fallar). Los dos helpers que corrían
  `git` con `exec`/`shell_exec` y `sprintf` ahora usan `Process` con argumentos en arreglo.
- `tests/Feature/LosTestsDelHookPrePushSeSaltanSinBashTest.php` (nuevo): comprueba sobre el propio
  archivo que todo test que ejecute el hook se salte.
- `storage/{framework/{views,cache/data,sessions,testing},logs,app/public}/.gitignore`: se agrega
  `!.gitkeep`. Los `.gitkeep` de esas seis carpetas se versionan (estaban vacíos y sin versionar):
  el checkout limpio —CI, clon nuevo— se quedaba sin las carpetas de caché y el build del primer
  despliegue moría ahí. `tests/Feature/LosGitkeepDeStorageNoSeIgnoranTest.php` (nuevo) lo vigila.
- `tests/Feature/InstaladorDeExtensionesPhpTest.php`: el candado de la etapa `vendor` exige el
  digest (`composer:2@sha256:…`), como el Dockerfile. Venía la versión anterior y nacía en rojo.

## Estado

Suite completa: **0 failed**, 1 risky, 24 skipped, 786 passed (antes: 6 failed, 774 passed).
PHPStan nivel 8 sin errores, Pint en verde, `red-team-fuzzer` y `universal-pattern-detector` sin
hallazgos. Los 12 tests del hook pre-push, con bash, git y make presentes, corren enteros: 12
passed, 76 aserciones.

## La salvedad del entorno

El test de los `.gitkeep` comprueba con `git check-ignore` que el `.gitkeep` no está ignorado, y eso
exige que git pueda operar sobre el checkout que se prueba. En un worktree el `.git` del checkout es
un archivo que apunta al `.git` común del repo principal, ruta que no existe dentro del contenedor
de pruebas: sin arreglo, git responde 128 («no es un repo») y el test no se puede comprobar.

La primera corrida lo arreglaba en el repo (`tools/dev/test-aislado.sh` montaba el `.git` común).
La revisión lo rechazó —no era de ninguna tarea del plan y exponía historia y metadatos del repo a
un contenedor que corre código de pruebas— y pidió resolverlo fuera del diff. Así quedó: el runner
vuelve a su forma original (commit `7825dbb`) y el entorno se resuelve con un envoltorio de `docker`
en `~/.cache/minimax-entorno/candados/docker`, que monta el `.git` común en solo lectura. Se usa
con `PATH="$HOME/.cache/minimax-entorno/candados:$PATH" tools/dev/test-aislado.sh …`.

`make test` de siempre no cambia: en el checkout principal el `.git` es un directorio y git resuelve
el repo solo.

## Commits

`5687fec` (candado del CI del núcleo) · `a572e96` (skip del hook) · `0510aad` (helpers con
`Process`) · `596b4e6` (`.gitkeep` de storage) · `505aa30` (digest de la etapa vendor) ·
`7825dbb` (sacar el montaje del `.git` del runner).
