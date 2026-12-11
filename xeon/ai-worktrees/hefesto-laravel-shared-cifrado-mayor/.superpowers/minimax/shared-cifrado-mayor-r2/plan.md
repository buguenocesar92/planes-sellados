# Plan r2 de shared-cifrado-mayor: documentación coherente con 0.4.0 y verificación después de la fusión

Repo: hefesto-laravel-shared. Worktree: `/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor`. Rama: `feature/cifrado-mayor-falla-cerrado`, cuyo PR es el #21, que va a develop. HEAD actual: `c81c193`.

Este plan continúa el plan sellado `shared-cifrado-mayor`, que no se toca. Lo pidieron dos revisiones:
- La revisión 3 de Opus (`.superpowers/minimax/shared-cifrado-mayor/revision-3.md`, ítem 1) exige verificar después de la fusión con develop.
- La confirmación de tercera casa de agy cuenta 1 (`confirmacion-agy.md` en el estado del slug, comentario en el PR #21) dio APROBADO, pero señaló dos documentos que contradicen el código. dev-8e los exige corregidos antes de fusionar: una doc de seguridad que contradice el código es engañosa.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Zona sensible: sí (cifrado)

El código del PR es de cifrado. Este plan **no cambia código**: solo dos documentos y verificaciones. Lo construye sonnet o Codex, no MiniMax, y lo revisa otra casa.

## Datos de cliente: no

## Diagnóstico

Desde 0.4.0, `CifradoCast` falla cerrado. Ante texto plano lanza `TextoPlanoEnColumnaCifrada`: lo hace `src/Privacidad/CifradoCast.php:45-105`, lo documenta su docblock en `:17-23`, y `UPGRADING.md:11` exige correr `privacidad:cifrar-texto-libre` **antes** de subir. Dos documentos siguen diciendo lo contrario:

1. `README.md:10`: «- **cifrado en reposo** que tolera filas heredadas en claro;».
2. `docs/privacidad/modulo.md`, sección «Texto libre cifrado en reposo»:
   - la línea 71 dice «(`CifradoCast`, el `encrypted` de Laravel con tolerancia a las filas viejas)»;
   - las líneas 88-101 dicen que «Las filas escritas antes de cifrar se siguen leyendo en claro, sin fallar», que el cast «lo que no la tiene lo devuelve tal cual», y piden «Correrlo una vez después de migrar».

Quien siga `modulo.md` al subir a 0.4.0 se encuentra con `TextoPlanoEnColumnaCifrada` en producción.

Aparte de eso, la rama fusionó develop (`901dea1`) y la última corrida local de tests es anterior a esa fusión: `verificacion.txt` termina en «425 passed, tarea=4», antes de `901dea1`. Los escáneres analizaron el diff de antes de la fusión.

## Patrones de diseño (Refactoring Guru)

No aplica: son documentación y verificaciones, sin código.

## Tarea 1: README y modulo.md coherentes con el fallo cerrado

Cambios exactos. Cada cadena exigida va **en una sola línea física**, sin partirla al ajustar el ancho:

- `README.md:10` se reemplaza **byte a byte** por la única línea de `.superpowers/minimax/shared-cifrado-mayor-r2/readme-linea-10.md`, que es del arquitecto: se copia tal cual, sin partirla.
- En `docs/privacidad/modulo.md:71`, cambiar «con tolerancia a las filas viejas» por «que falla cerrado: un valor sin forma de payload cifrado lanza `TextoPlanoEnColumnaCifrada` y uno con esa forma que no valida su MAC lanza `DecryptException`».
- En `docs/privacidad/modulo.md:88-101`, el segundo bullet («Las filas escritas antes de cifrar…» hasta «…con la clave del sistema.») se reemplaza **byte a byte** por el contenido de `.superpowers/minimax/shared-cifrado-mayor-r2/bullet-desde-040.md`, que es del arquitecto: se copia tal cual, sin editarlo ni reajustar líneas. La razón de que el comando cifre las cadenas vacías está en `src/Privacidad/Console/CifrarTextoLibreCommand.php:62-69`.
- En `docs/privacidad/modulo.md:107-113`, el bullet «**Los `update()` masivos no pasan por los casts.**»: la frase «sin que nada avise» está partida entre las líneas 108 y 109. En la línea 109, justo después de «nada avise» y antes del punto, agregar en esa misma línea física: «, y desde 0.4.0 la siguiente lectura de esa fila por el modelo lanza `TextoPlanoEnColumnaCifrada`».

No se toca ningún otro párrafo ni ningún otro archivo. El docblock de `EncryptedSeguro` («transitorio e inseguro») queda fuera de alcance.

Criterios de aceptación. Los comprueba `.superpowers/minimax/shared-cifrado-mayor-r2/check-t1.sh`, que es del arquitecto: no se edita ni se commitea.

1. Ninguna de estas frases aparece en `README.md` ni en `modulo.md`, tampoco partida entre dos líneas: «tolera filas heredadas en claro», «tolerancia a las filas», «se siguen leyendo en claro» y «después de migrar».
1b. `docs/privacidad/modulo.md` tiene, completa y en una sola línea física, la línea que resulta del cambio de la línea 39 de este plan (el texto exacto está en `check-t1.sh`, criterio 1b) **en la línea 71** (`sed -n 71p`), con la línea 70 intacta. Además, la sección «Texto libre cifrado en reposo», aplanada, no contiene «tal cual», «sin fallar», «se leen en claro» ni «devuelve en claro».
2. La línea 10 de `README.md` (`sed -n 10p`) es idéntica a la de `readme-linea-10.md`, y esa línea aparece una sola vez en el archivo.
3. El bullet que va desde `- **Desde 0.4.0` hasta el bullet siguiente es idéntico a `bullet-desde-040.md`, y ese bullet siguiente es «**La migración cambia…**».
4. El bullet de los `update()` masivos contiene, en una sola línea física, el texto exacto `, y desde 0.4.0 la siguiente lectura de esa fila por el modelo lanza \`TextoPlanoEnColumnaCifrada\``.
5. La tarea es un solo commit cuyo padre es `c81c193` (`HEAD^` = `c81c193`); ese commit (`git diff --name-only HEAD^ HEAD`) toca exactamente `README.md` y `docs/privacidad/modulo.md`, y no quedan cambios sin commitear en archivos seguidos.

Verificación. Se ejecuta desde la raíz del worktree, con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. El orden es fijo: rojo → editar → commit → verde → Tarea 2.

- Rojo, antes de editar:
  `bash $S/verificar.sh shared-cifrado-mayor-r2 1 --rojo 'bash .superpowers/minimax/shared-cifrado-mayor-r2/check-t1.sh'`
  Debe mostrar `FALLA 1`.
- Commit:
  `git -c core.fsmonitor=false commit -m "docs(cifrado): README y modulo.md dicen que 0.4.0 falla cerrado y que se cifra antes de subir" --only -- README.md docs/privacidad/modulo.md`
- Verde, **después del commit**, con todo dentro de las mismas comillas simples:
  `bash $S/verificar.sh shared-cifrado-mayor-r2 1 'bash .superpowers/minimax/shared-cifrado-mayor-r2/check-t1.sh && test "$(git rev-parse HEAD^)" = "$(git rev-parse c81c193)" && test "$(git diff --name-only HEAD^ HEAD | sort | tr "\n" " ")" = "README.md docs/privacidad/modulo.md " && test -z "$(git status --porcelain --untracked-files=no)"'`

## Tarea 2: verificación local después de la fusión con develop

No cambia archivos seguidos. Cada comando se registra con `verificar.sh` y debe salir 0. Lo pesado pasa por `~/bin/carga-segura`, de a un trabajo por vez, sin tocar `CARGA_MAX`. Esta corrida es **más estricta que la CI**: la CI corre `./vendor/bin/pest` a secas (`ci.yml:28`), y acá se agrega `--fail-on-skipped`.

0. `composer update`, siempre. `composer.lock` está en `.gitignore` y la CI resuelve sin lock (`tests/LockSincronizadoTest.php:12-16`). Un lock local viejo, de antes de la fusión, instalaría activitylog ^4 y permission ^7, así que no alcanza con `install`.
   - `bash $S/verificar.sh shared-cifrado-mayor-r2 2 '~/bin/carga-segura cifrado-r2-composer -- composer update --no-progress --prefer-dist'`
   - Si da 401 o 404 en un paquete, se escriben en `bloqueo.md` el paquete y el error, y el constructor PARA.
   - Después: `bash $S/verificar.sh shared-cifrado-mayor-r2 2 'test -f composer.lock'`.
1. Suite en SQLite, salvo los archivos que solo corren en MariaDB o PostgreSQL:
   - `bash $S/verificar.sh shared-cifrado-mayor-r2 2 'set -o pipefail; L=.superpowers/minimax/shared-cifrado-mayor-r2/pest.log; ~/bin/carga-segura cifrado-r2-pest -- vendor/bin/pest --fail-on-incomplete --fail-on-skipped $(find tests -name "*Test.php" | grep -vE "EnMariaDb|EnPostgres" | sort) 2>&1 | tee "$L" && grep -Eq "Tests: +[0-9]+ passed" "$L" && ! grep -Eqi "[0-9]+ (failed|skipped|incomplete|risky)" "$L"'`
   - Criterio: el comando completo sale 0. Eso exige que Pest salga 0 (`pipefail`), que el resumen diga `Tests: N passed` y que no diga failed, skipped, incomplete ni risky. `pest.log` queda en `.superpowers/`, que está en `.gitignore`; no se commitea.
   - **Skips esperados: ninguno.** Los únicos `markTestSkipped` de esos archivos son condicionales y no se cumplen en este host:
     - `tests/LockSincronizadoTest.php:25`, si no hay `composer.lock`. El paso 0 lo crea.
     - `tests/Privacidad/BitacoraRutasDeEvidenciaTest.php:98`, `SupresionRutasDeEvidenciaTest.php:125` y `RutaDeEvidenciaTest.php:126` y `:165`, si no hay `symlink()`. Linux lo tiene.
     - `tests/Privacidad/BitacoraDesvincularTest.php:194`, si corre como root. El constructor no corre como root.
     - `tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php:286` y `:362`, solo si `TestCase::hayMariaDb()`. Esta corrida es en SQLite, así que el archivo se incluye y sus 25 tests corren (cubre el guardia de inmutabilidad en SQLite).
   - Un skip que aparezca de todas formas va a `bloqueo.md` como hallazgo, con su archivo y motivo. No es un error del constructor.
2. `bash $S/verificar.sh shared-cifrado-mayor-r2 2 '~/bin/carga-segura cifrado-r2-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`. Sin rutas: usa las de `phpstan.neon`, igual que la CI (`ci.yml:26`).
3. `bash $S/verificar.sh shared-cifrado-mayor-r2 2 'vendor/bin/pint --test'`
4. `bash $S/verificar.sh shared-cifrado-mayor-r2 2 'composer audit --no-dev --format=plain'` (`ci.yml:34`).
5. `bash $S/verificar.sh shared-cifrado-mayor-r2 final '~/bin/carga-segura cifrado-r2-rtf -- red-team-fuzzer .'`
6. `bash $S/verificar.sh shared-cifrado-mayor-r2 final '~/bin/carga-segura cifrado-r2-upd -- universal-pattern-detector --with-semgrep .'`

Si alguno sale distinto de 0, **no se corrige código** en este plan. Se escribe `bloqueo.md` con el comando, el código de salida y las últimas 30 líneas, y el constructor PARA. Para los pasos 5 y 6, `bloqueo.md` lista además cada hallazgo con archivo:línea, e indica si ese archivo aparece en `git diff --name-only 1b7157c...HEAD`. `1b7157c` es la develop fusionada, una base fija que no depende de un fetch. Decide el arquitecto; el constructor no reinterpreta. Cualquier cambio de código de cifrado necesita un plan nuevo.

## Verificación final (la corre el ARQUITECTO, no el constructor)

1. El arquitecto empuja la rama al PR #21. El constructor no empuja.
2. `bash $S/verificar.sh shared-cifrado-mayor-r2 final 'bash /home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/evidencia-estricta.sh Hefesto-spa/hefesto-laravel-shared 21 "Pint + PHPStan + Pest" "Pest sobre MariaDB" "Pest sobre PostgreSQL"'` debe dar exit 0, con `headRefOid` igual a HEAD.
3. Revisión de otra casa que no sea la del constructor.

## Fuera de alcance

- Cualquier cambio en `src/`, `tests/`, `CHANGELOG.md`, `UPGRADING.md` o en los workflows.
- Corregir fallas de la Tarea 2 (van a `bloqueo.md`).
- Push, PR, merge y tags.
- Docker: no hace falta y no se permite.

## Sellado

Sellado con crítica externa: `/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor/.superpowers/minimax/shared-cifrado-mayor-r2/critica-otra-casa.md`. La crítica la hizo Copilot cuenta 2 sobre esta versión del plan. César autorizó esta mecánica de forma temporal (por medio de dev-8e, el 6-dic): `ARQ_CRITICA_PLAN=0` solo se usa si esa crítica no tiene objeciones de fondo.

PLAN_LISTO
