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

Cambios exactos:

- `README.md:10` queda así: `- **cifrado en reposo** que falla cerrado por omisión (\`EncryptedSeguro\` admite un opt-out explícito, temporal e inseguro, por columna con \`EncryptedSeguro::TOLERANTE\`; \`CifradoCast\` no tiene opt-out);`
- En `docs/privacidad/modulo.md:71`, cambiar «con tolerancia a las filas viejas» por «que falla cerrado: un valor que no es un payload cifrado lanza `TextoPlanoEnColumnaCifrada`».
- `docs/privacidad/modulo.md:88-101`: el segundo bullet («Las filas escritas antes de cifrar…» hasta «…con la clave del sistema.») se reescribe para que diga, en este orden:
  1. Desde 0.4.0 el cast **falla cerrado**: una fila en claro lanza `TextoPlanoEnColumnaCifrada`, y un payload que no valida su MAC lanza `DecryptException`.
  2. Por eso hay que cifrar lo ya escrito **antes de subir a 0.4.0**, con el mismo bloque `bash` de hoy (la simulación y `--ejecutar`).
  3. El comando es idempotente y no está agendado, a propósito.
  4. El detalle de la subida está en `UPGRADING.md`.

No se toca ningún otro párrafo ni ningún otro archivo.

Criterios de aceptación:

1. Ninguno de estos textos aparece en `README.md` ni bajo `docs/`: «tolera filas heredadas en claro», «con tolerancia a las filas viejas», «se siguen leyendo en claro» ni «Correrlo una vez después de».
2. `README.md` contiene «falla cerrado por omisión».
3. La sección «## Texto libre cifrado en reposo» de `docs/privacidad/modulo.md` (desde su encabezado hasta el siguiente `## `) contiene `TextoPlanoEnColumnaCifrada`, `DecryptException`, «antes de subir a 0.4.0», `privacidad:cifrar-texto-libre --ejecutar`, «idempotente» y `UPGRADING.md`.
4. El diff de la tarea solo toca `README.md` y `docs/privacidad/modulo.md`.

Verificación. Se ejecuta desde la raíz del worktree, con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. El orden es fijo: rojo → editar → commit → verde → Tarea 2.

- Rojo, antes de editar: `bash $S/verificar.sh shared-cifrado-mayor-r2 1 --rojo 'sec="$(awk "/^## Texto libre cifrado en reposo/{f=1;next} /^## /{f=0} f" docs/privacidad/modulo.md)" && ! grep -rnF -e "tolera filas heredadas en claro" -e "con tolerancia a las filas viejas" -e "se siguen leyendo en claro" -e "Correrlo una vez después de" README.md docs/ && grep -qF "falla cerrado por omisión" README.md && for s in TextoPlanoEnColumnaCifrada DecryptException "antes de subir a 0.4.0" "privacidad:cifrar-texto-libre --ejecutar" idempotente UPGRADING.md; do printf %s "$sec" | grep -qF -- "$s" || exit 1; done'`
- Verde, **después del commit**: el mismo comando sin `--rojo`, más `&& test "$(git diff --name-only c81c193 HEAD | sort | tr "\n" " ")" = "README.md docs/privacidad/modulo.md " && test -z "$(git status --porcelain --untracked-files=no)"`.

Commit: `git -c core.fsmonitor=false commit -m "docs(cifrado): README y modulo.md dicen que 0.4.0 falla cerrado y que se cifra antes de subir" --only -- README.md docs/privacidad/modulo.md`

## Tarea 2: verificación local después de la fusión con develop

No cambia archivos. Cada comando se registra con `verificar.sh` y debe salir 0. Lo pesado pasa por `~/bin/carga-segura`, de a un trabajo por vez, sin tocar `CARGA_MAX`. Los comandos replican los de la CI (`ci.yml:26-34`).

0. Siempre, aunque `vendor/` exista (la fusión cambió las restricciones: activitylog ^5 y permission ^8): `bash $S/verificar.sh shared-cifrado-mayor-r2 2 '~/bin/carga-segura cifrado-r2-composer -- composer install --no-progress --prefer-dist'`. Si da 401 o 404 en un paquete, se escriben en `bloqueo.md` el paquete y el error, y el constructor PARA.
1. Suite completa en SQLite, menos los archivos que solo corren en MariaDB o PostgreSQL: `bash $S/verificar.sh shared-cifrado-mayor-r2 2 '~/bin/carga-segura cifrado-r2-pest -- vendor/bin/pest --fail-on-incomplete --fail-on-skipped $(find tests -name "*Test.php" | grep -vE "EnMariaDb|EnPostgres|InmutabilidadEnBaseDeDatos" | sort)'`. Criterio: sale 0, el resumen dice `passed` y no dice `failed`.
2. `bash $S/verificar.sh shared-cifrado-mayor-r2 2 '~/bin/carga-segura cifrado-r2-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`, sin rutas (usa las de `phpstan.neon`, igual que la CI).
3. `bash $S/verificar.sh shared-cifrado-mayor-r2 2 'vendor/bin/pint --test'`
4. `bash $S/verificar.sh shared-cifrado-mayor-r2 2 'composer audit --no-dev --format=plain'`
5. `bash $S/verificar.sh shared-cifrado-mayor-r2 final '~/bin/carga-segura cifrado-r2-rtf -- red-team-fuzzer .'`
6. `bash $S/verificar.sh shared-cifrado-mayor-r2 final '~/bin/carga-segura cifrado-r2-upd -- universal-pattern-detector --with-semgrep .'`

Si alguno sale distinto de 0, **no se corrige código** en este plan. Se escribe `bloqueo.md` con el comando, el código de salida y las últimas 30 líneas, y el constructor PARA. Para los pasos 5 y 6, `bloqueo.md` lista además cada hallazgo con archivo:línea, indicando si ese archivo aparece en `git diff --name-only origin/develop...HEAD`. Decide el arquitecto; el constructor no reinterpreta. Cualquier cambio de código de cifrado necesita un plan nuevo.

## Verificación final (la corre el ARQUITECTO, no el constructor)

1. El arquitecto empuja la rama al PR #21. El constructor no empuja.
2. `bash $S/verificar.sh shared-cifrado-mayor-r2 final 'bash /home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/evidencia-estricta.sh Hefesto-spa/hefesto-laravel-shared 21 "Pint + PHPStan + Pest" "Pest sobre MariaDB" "Pest sobre PostgreSQL"'` debe dar exit 0, con `headRefOid` igual a HEAD.
3. Revisión de otra casa que no sea la del constructor.

## Fuera de alcance

- Cualquier cambio en `src/`, `tests/`, `CHANGELOG.md`, `UPGRADING.md` o en los workflows.
- Corregir fallas de la Tarea 2 (van a `bloqueo.md`).
- Push, PR, merge y tags.
- Docker: no hace falta y no se permite.

PLAN_LISTO
