# Plan u3-correcciones-r4 — poner `feature/u3-primer-uso` al día con `develop` y cerrar la PR #193

Repo `Hefesto-spa/hefesto-scaffold` (Hefesto), worktree `/home/cesar/ai-worktrees/hefesto-u3-primer-uso`, rama
`feature/u3-primer-uso`, PR #193 (-> `develop`). Arquitecto: Claude Opus (carril c05, 10-dic). Constructor:
subagente `implementador-tdd` (Sonnet). Revisión: `ARQUITECTO_CADENA=claude`.

## Datos de cliente: no

## Base declarada
Se sella con el worktree en `git checkout --detach 8b0321ca655caa2be13d2ec341715f1e7d660e09` (= `origin/develop`
medido el 10-dic) y luego `git switch feature/u3-primer-uso`. Así el diff que revisa `revisar` es
`8b0321ca..HEAD`: la feature U3 completa (con las correcciones de u3-correcciones T1–T4) contra el `develop` de hoy,
más la resolución del conflicto. Es a propósito: la última revisión de modelo de U3 (`u3-primer-uso`, revisión 6,
Claude) quedó en CAMBIOS y r2/r3 nunca se revisaron, así que hace falta una revisión completa del estado final.

## Diagnóstico (medido el 2026-12-10)

1. **CI de la PR #193 en rojo** sobre `bfe6ace5` (run 46830220819, workflow CI):
   - `Pint + Pest` falla en el paso «Auditoría de dependencias (composer audit)»: 18 avisos en 7 paquetes
     (`filament/actions`, `filament/filament`, … GHSA-qvqf-qc49-v7f8, GHSA-55rq-957v-cqc2, etc.). La rama tiene
     `composer.lock` con `filament/filament v5.11.0`; `origin/develop` (8b0321ca) trae `v5.12.4`. La rama **no toca**
     `composer.lock` (`git diff --name-only a62d497a HEAD` no lo lista), así que al fusionar `develop` entra el lock
     corregido sin conflicto.
   - `Secretos (gitleaks)` falla con «leaks found: 3». Son las tres huellas del fixture falso de obsidian-sync que
     `origin/develop:.gitleaksignore:11-13` ya silencia con justificación (la rama no tiene `.gitleaksignore`).
     Entra con la fusión.
   - El resto de checks (Proyecto generado mariadb/postgres, Playwright E2E, Trivy, SBOM, Política de workflows,
     Preview) está en SUCCESS o SKIPPED.
   - `origin/develop` tiene CI verde (runs del 6-dic sobre 8b0321ca, 3fb00346, 0b4644e4: success).
2. **Rama 653 commits atrás de `develop`** (`git rev-list --left-right --count origin/develop...HEAD` → `653 27`),
   `mergeStateStatus: DIRTY`. Merge-base `a62d497a`. `git merge-tree --write-tree origin/develop HEAD` da **un único
   conflicto**: `app/Providers/AppServiceProvider.php`, un solo bloque en las líneas de `use` (5-15 del árbol
   fusionado):
   - lado `develop` (8b0321ca:app/Providers/AppServiceProvider.php:5-10) agrega
     `use App\Asistente\CatalogoDeHerramientas;`, `use App\Asistente\Contratos\ProveedorDeLenguaje;`,
     `use App\Asistente\Contratos\ResuelveInquilino;`, `use App\Asistente\Excepciones\AsistenteNoDisponible;`,
     `use App\Asistente\InquilinoDeConfiguracion;`, `use App\Asistente\Proveedores\ProveedorAnthropic;`;
   - lado rama (HEAD:app/Providers/AppServiceProvider.php:5) agrega `use App\Avisos\ConfiguraTuSistema;`.
   - Los dos se usan en el cuerpo fusionado sin conflicto: `ConfiguraTuSistema` en la línea ~72
     (`afterResolving(RegistroDeFuentes::class, …->registrar(ConfiguraTuSistema::class))`) y los de `App\Asistente`
     en ~93-116. Resolución correcta = unión de ambos lados, orden alfabético.
   - Auto-fusionados sin conflicto: `app/Http/Controllers/OnboardingController.php`,
     `tests/Feature/PoliciesCubrenTodoTest.php`.
3. **Árbol de trabajo:** los dos anexos sucios (`u3-correcciones-r2/` y `-r3/anexo-reglas-20261202.md`, regla del
   coordinador del 2-dic) se commitearon como docs en `360f66b2`. `git status --porcelain` vacío.
4. **Rondas anteriores:**
   - `u3-primer-uso` revisión 6 (Claude) CAMBIOS, ítem 1: «la tarea 2 de u3-correcciones está en verde pero sin
     commit». Resuelto: `tests/Feature/PrimerUso/FormularioDatosDelNegocioTest.php` y la página están commiteados
     (aparecen en `git diff --name-only a62d497a HEAD`). Ítem 2: «sobre el árbol actual no hay corrida de PHPStan
     nivel 8, de la suite completa ni de Pint». Se resuelve en la Tarea final con la evidencia remota de GitHub
     (`ci-github.sh`), cuyo workflow corre `pint --test`, `phpstan analyse` nivel 8 sin baseline, Pest completo,
     el generador y Playwright.
   - `u3-correcciones-r3`: su última final (`gh pr checks 193 -R buguenocesar92/hefesto-scaffold …`) salió `exit=1`
     por los dos checks rojos de arriba. Además el repo ya vive en `Hefesto-spa/hefesto-scaffold`; r4 usa ese nombre.
     El `verificacion.txt` de r3 no se edita.

5. **Crítica de opus, ronda 1 (10-dic), 10 objeciones, todas atendidas:** (1) excepciones explícitas al anexo en
   «Reglas»; (2) Pint por carga-segura en A5; (3) A7 nuevo + chequeo de la línea siguiente en A3 (A7 comprobado
   vacío sobre la resolución simulada); (4) paso 0 de rama en la Tarea 1; (5) guarda de entidad en la Tarea final;
   (6) decisión sobre `.superpowers/` escrita en «Fuera de alcance»; (7) índice de la fusión y ruta del mensaje;
   (8) A2 con `test $? -eq 1` y `^=======$`; (9) motivo de la cadena solo Claude en el paso 3 del arquitecto;
   (10) la guarda sin base corre local antes del push, el resto en `ci-github.sh`.

6. **Crítica de opus, ronda 2 (10-dic), 7 objeciones, todas atendidas:** (1) commit de fusión por carga-segura y
   salida definida si el hook falla o reformatea; (2) paso 4b `composer install --no-scripts` + A9; (3) la guarda de
   entidad, si falla, siempre `bloqueo.md` y PARAR; (4) A8 simétrico; (5) `test -f` del anexo de r3 en el paso 0;
   (6) criterio de cierre de la PR en el paso 4 del arquitecto; (7) qué hacer si falla el pre-push.

7. **Crítica de opus, ronda 3 (10-dic), 7 objeciones, todas atendidas:** (1) los 8 comandos en un solo bloque;
   (2) A9 cuenta solo líneas «- Installing…»; (3) paso 5 con casos (a)/(b) y A6 como detector de reformateo;
   (4) restaurar `vendor/` tras un aborto; (5) excepción (d) del hook; (6) A7 compara también líneas vacías;
   (7) rutas completas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una fusión de `develop` con un conflicto de imports y la
  recolección de evidencia; no hay diseño nuevo ni tres casos que lo justifiquen.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación se registra con
  `bash $S/verificar.sh u3-correcciones-r4 <N|final> [--rojo] '<comando>'`, ejecutado con
  `env -C /home/cesar/ai-worktrees/hefesto-u3-primer-uso`. Nunca escribir `verificacion.txt` a mano.
- TDD: primero el `--rojo` indicado en cada tarea (debe fallar hoy), después el cambio, después el verde.
- Lee y respeta `.superpowers/minimax/u3-correcciones-r3/anexo-reglas-20261202.md`: sin docker, sin `pest.sh`, sin
  tests con base de datos, sin suite completa ni PHPStan completo en local (van a GitHub); todo comando puntual
  (pint, pest de un archivo, escáneres) va con `~/bin/carga-segura <nombre> -- <comando>`. Nunca subir
  `CARGA_MAX_*`, nunca `pcre.*`. Si `verificar.sh` espera cupo en carga-segura, esperar; no cortar ni lanzar otro en
  paralelo. Si `verificacion.txt` tiene un `inicio` sin `fin`, escribir `bloqueo.md` y PARAR.
- **Excepciones explícitas a ese anexo, solo para este plan (las decide el arquitecto):** (a) el constructor SÍ
  ejecuta los comandos de la «Tarea final» del constructor (no el push ni la PR, que siguen siendo del arquitecto);
  (b) la fusión de la Tarea 1 modifica `composer.json`/`composer.lock` y otros archivos protegidos porque vienen de
  `develop`: está permitido que entren por la fusión, prohibido editarlos a mano; (c) el paso 4b corre
  `composer install --no-interaction --no-scripts` por carga-segura para alinear `vendor/` con el lock fusionado
  (solo escribe `vendor/`, no toca `composer.*`); (d) el hook pre-commit del commit de fusión corre Pint y PHPStan
  sobre los `.php` que trae develop: permitido solo por `~/bin/carga-segura u3r4-commit` (paso 5).
- Prohibido: `git reset --hard`, `git stash`, `git rebase`, force-push, `--no-verify`, `*_OMITIR`, borrar ramas o
  worktrees, `composer update`/`require`, editar tests de aceptación, leer `.env`, push/PR/merge (los hace el
  arquitecto). Docker no permitido.
- Commits en español, sin atribución a IA. La Tarea 1 es un commit de fusión (no admite `--only`): el único
  `git add` permitido es `git add app/Providers/AppServiceProvider.php`; no ejecutar `git add`, `git rm`,
  `git restore --staged` ni `git reset` sobre ninguna otra ruta. El resto del índice lo deja la fusión (los
  cambios de develop) y no se toca. El mensaje se escribe en `/tmp/u3r4-merge-msg.txt` (fuera del repo) y se
  commitea con `git -c core.fsmonitor=false commit -F /tmp/u3r4-merge-msg.txt`.
- Si un test o un comando del plan resulta contradictorio con el código, o la fusión trae un conflicto distinto del
  descrito (otro archivo u otro bloque), **no lo resuelvas por tu cuenta**: `git merge --abort`, escribe `bloqueo.md`
  con la salida literal y PARA.

## Tarea 1 — Fusionar `origin/develop` (8b0321ca) y resolver el conflicto de imports

**Pasos**
0. Comprobar la rama antes de nada:
   `test "$(git -C /home/cesar/ai-worktrees/hefesto-u3-primer-uso branch --show-current)" = feature/u3-primer-uso && git -C /home/cesar/ai-worktrees/hefesto-u3-primer-uso merge-base --is-ancestor 360f66b2 HEAD && test -f /home/cesar/ai-worktrees/hefesto-u3-primer-uso/.superpowers/minimax/u3-correcciones-r3/anexo-reglas-20261202.md`.
   (El anexo de r3 existe en la rama, commit `360f66b2`; no existe en develop, por eso el crítico no lo ve con el
   worktree detached en la base durante el sellado.)
   Si falla (por ejemplo, el worktree quedó detached en develop tras el sellado), escribir `bloqueo.md` con la
   salida y PARAR: no hacer `switch` por cuenta propia.
1. `git -C /home/cesar/ai-worktrees/hefesto-u3-primer-uso fetch origin` y comprobar
   `git rev-parse origin/develop` = `8b0321ca655caa2be13d2ec341715f1e7d660e09`. Si `develop` avanzó, fusionar igual
   el SHA fijo `8b0321ca655caa2be13d2ec341715f1e7d660e09` (no `origin/develop`): el arquitecto pone al día lo que
   haya entrado después.
2. Rojo: `bash $S/verificar.sh u3-correcciones-r4 1 --rojo 'git merge-base --is-ancestor 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD'`
   (hoy falla porque develop no es ancestro → `--rojo` sale 0).
3. `git -C /home/cesar/ai-worktrees/hefesto-u3-primer-uso merge --no-ff --no-commit 8b0321ca655caa2be13d2ec341715f1e7d660e09`. Esperado: un solo
   `CONFLICTO (contenido)` en `app/Providers/AppServiceProvider.php`. Comprobar con
   `git diff --name-only --diff-filter=U` → exactamente esa ruta. Si hay otra, abortar (ver Reglas).
4. En `app/Providers/AppServiceProvider.php`, reemplazar el bloque de conflicto (desde la línea `<<<<<<< HEAD` hasta la línea
   `>>>>>>> 8b0321ca655caa2be13d2ec341715f1e7d660e09`, ambas inclusive; texto ilustrativo, no es un comando) por estas 7 líneas, en este orden, y nada más:
   ```php
   use App\Asistente\CatalogoDeHerramientas;
   use App\Asistente\Contratos\ProveedorDeLenguaje;
   use App\Asistente\Contratos\ResuelveInquilino;
   use App\Asistente\Excepciones\AsistenteNoDisponible;
   use App\Asistente\InquilinoDeConfiguracion;
   use App\Asistente\Proveedores\ProveedorAnthropic;
   use App\Avisos\ConfiguraTuSistema;
   ```
   La línea siguiente debe seguir siendo `use App\Avisos\RegistroDeFuentes;`. No tocar el resto del archivo.
4b. Alinear `vendor/` con el `composer.lock` que trajo la fusión (filament 5.11.0 -> 5.12.4 y lo demás de develop),
   porque el hook pre-commit (Pint y PHPStan) y la guarda de entidad arrancan con `vendor/`:
   `~/bin/carga-segura u3r4-composer -- composer install --no-interaction --no-scripts`. Si falla: `git merge --abort`,
   luego `~/bin/carga-segura u3r4-composer-back -- composer install --no-interaction --no-scripts` (devuelve `vendor/`
   al lock de la rama), `bloqueo.md` con la salida (anotando que se restauró `vendor/`) y PARAR.
5. `git add app/Providers/AppServiceProvider.php`, escribir el mensaje de abajo en `/tmp/u3r4-merge-msg.txt` y
   commitear por carga-segura, porque el hook pre-commit (`.githooks/pre-commit:35`) toma todos los `.php` del índice
   de la fusión (los de develop incluidos) y corre Pint y PHPStan sobre ellos:
   `~/bin/carga-segura u3r4-commit -- git -c core.fsmonitor=false commit -F /tmp/u3r4-merge-msg.txt`.
   Develop ya pasa `pint --test` y PHPStan nivel 8 en su CI, así que el hook no debería reformatear nada. Dos casos:
   (a) el commit falla (hook rojo): la fusión sigue abierta → `git merge --abort`, luego
   `~/bin/carga-segura u3r4-composer-back -- composer install --no-interaction --no-scripts`, `bloqueo.md` con la
   salida literal y PARAR; (b) el commit se hizo: el hook re-agrega al índice lo que Pint haya tocado, así que el
   detector de reformateo es A6 (abajo). Si A6 sale distinto de 0, `bloqueo.md` y PARAR, sin abortar ni resetear.
   Si carga-segura tarda en dar cupo: esperar, no cortar, no reintentar en paralelo. Nunca `--no-verify` ni
   `core.hooksPath`.

**Tests de aceptación** (todos regresión salvo el primero, que es el rojo de hoy)
- A1 (rojo hoy → verde): `git merge-base --is-ancestor 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD` sale 0.
- A2: no quedan marcas de conflicto: `git grep -nE '^(<<<<<<<|>>>>>>>|\|\|\|\|\|\|\|)( |$)|^=======$' -- app bootstrap config database resources routes tests; test $? -eq 1`
  (git grep sale 1 = sin coincidencias; 0 = hay marcas; 2 = error: ambos casos fallan).
- A3: los 7 imports existen exactamente una vez cada uno: para cada línea del paso 4,
  `test "$(grep -cxF '<línea>' app/Providers/AppServiceProvider.php)" = 1`; y la línea que sigue a
  `use App\Avisos\ConfiguraTuSistema;` es `use App\Avisos\RegistroDeFuentes;`.
- A4: sintaxis: `php -l app/Providers/AppServiceProvider.php` → `No syntax errors detected`.
- A5: formato del archivo tocado (por carga-segura):
  `~/bin/carga-segura u3r4-pint -- ./vendor/bin/pint --test app/Providers/AppServiceProvider.php` sale 0.
- A7: el resto de `AppServiceProvider.php` no cambió: todas las líneas (vacías incluidas, sin las cabeceras `+++`/`---`) que la rama agregó/quitó sobre ese archivo
  (respecto de la merge-base `a62d497a`) son exactamente las que la fusión agrega/quita respecto de develop. Así se
  detecta si se perdió el `afterResolving(... ConfiguraTuSistema::class)` o cualquier otra línea. El arquitecto
  comprobó el 10-dic que esta expresión da vacío sobre la resolución correcta simulada con `git merge-tree`.
- A8 (simétrico de A6): no se perdió trabajo de la rama: todo lo que la fusión cambió respecto de la rama viene de
  develop: `test -z "$(git diff --name-only HEAD^1 HEAD -- . ':(exclude)app/Providers/AppServiceProvider.php' | grep -vxF -f <(git diff --name-only a62d497aa966e27734c01b855bd912628aacaee0 HEAD^2))"`.
- A9: `vendor/` alineado con el lock: `composer install --dry-run --no-interaction 2>&1 | grep -c -E '^[[:space:]]*- (Installing|Upgrading|Downgrading|Removing) '` imprime `0` (solo cuenta líneas de operación; la cabecera «Installing dependencies from lock file» no empieza por «- »).
- A6: la fusión no cambió nada fuera de lo que trae cada lado, salvo el archivo del conflicto:
  `test -z "$(git diff --name-only HEAD^2 HEAD -- . ':(exclude)app/Providers/AppServiceProvider.php' | grep -vxF -f <(git diff --name-only a62d497aa966e27734c01b855bd912628aacaee0 HEAD^1))"`
  (todo lo que difiere de develop es trabajo de la rama). Es también el detector de que el hook pre-commit
  reformateó archivos de develop en el commit de fusión (caso (b) del paso 5): si falla, `bloqueo.md` y PARAR.

**Verificación** (cada una por separado, en este orden)
```bash
bash $S/verificar.sh u3-correcciones-r4 1 'git merge-base --is-ancestor 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD'
bash $S/verificar.sh u3-correcciones-r4 1 "git grep -nE '^(<<<<<<<|>>>>>>>|\|\|\|\|\|\|\|)( |\$)|^=======\$' -- app bootstrap config database resources routes tests; test \$? -eq 1"
bash $S/verificar.sh u3-correcciones-r4 1 'for l in "use App\\Asistente\\CatalogoDeHerramientas;" "use App\\Asistente\\Contratos\\ProveedorDeLenguaje;" "use App\\Asistente\\Contratos\\ResuelveInquilino;" "use App\\Asistente\\Excepciones\\AsistenteNoDisponible;" "use App\\Asistente\\InquilinoDeConfiguracion;" "use App\\Asistente\\Proveedores\\ProveedorAnthropic;" "use App\\Avisos\\ConfiguraTuSistema;"; do test "$(grep -cxF "$l" app/Providers/AppServiceProvider.php)" = 1 || { echo "falta o repetida: $l"; exit 1; }; done && grep -A1 -xF "use App\\Avisos\\ConfiguraTuSistema;" app/Providers/AppServiceProvider.php | tail -1 | grep -qxF "use App\\Avisos\\RegistroDeFuentes;"'
bash $S/verificar.sh u3-correcciones-r4 1 'php -l app/Providers/AppServiceProvider.php && ~/bin/carga-segura u3r4-pint -- ./vendor/bin/pint --test app/Providers/AppServiceProvider.php'
bash $S/verificar.sh u3-correcciones-r4 1 'test -z "$(git diff --name-only HEAD^2 HEAD -- . ":(exclude)app/Providers/AppServiceProvider.php" | grep -vxF -f <(git diff --name-only a62d497aa966e27734c01b855bd912628aacaee0 HEAD^1))"'
bash $S/verificar.sh u3-correcciones-r4 1 'diff <(git diff -U0 a62d497aa966e27734c01b855bd912628aacaee0 HEAD^1 -- app/Providers/AppServiceProvider.php | grep -E "^[+-]" | grep -vE "^(\+\+\+|---) ") <(git diff -U0 HEAD^2 HEAD -- app/Providers/AppServiceProvider.php | grep -E "^[+-]" | grep -vE "^(\+\+\+|---) ")'
bash $S/verificar.sh u3-correcciones-r4 1 'test -z "$(git diff --name-only HEAD^1 HEAD -- . ":(exclude)app/Providers/AppServiceProvider.php" | grep -vxF -f <(git diff --name-only a62d497aa966e27734c01b855bd912628aacaee0 HEAD^2))"'
bash $S/verificar.sh u3-correcciones-r4 1 'test "$(~/bin/carga-segura u3r4-dry -- composer install --dry-run --no-interaction 2>&1 | grep -c -E "^[[:space:]]*- (Installing|Upgrading|Downgrading|Removing) ")" = 0'
```
Salida esperada: `exit=0` en las ocho (el primer comando de la lista, después del merge, también).

**Commit** (mensaje literal):
```
merge(u3): trae develop (8b0321ca) para cerrar la PR #193

La rama estaba 653 commits atrás y la CI de la PR caía por composer audit (filament
5.11.0) y por las tres huellas del fixture de obsidian que develop ya ignora. El único
conflicto son los imports de AppServiceProvider: se quedan los del asistente y
ConfiguraTuSistema.
```

## Tarea final

Las corre el constructor, en serie, después de la Tarea 1 (los escáneres por carga-segura, de a uno, sin cortar):
```bash
bash $S/verificar.sh u3-correcciones-r4 final 'git -c core.fsmonitor=false diff --exit-code HEAD -- .superpowers/minimax/u3-correcciones/aceptacion .superpowers/minimax/u3-primer-uso/aceptacion && test -z "$(git -c core.fsmonitor=false status --porcelain -- app bootstrap config database resources routes tests)"'
bash $S/verificar.sh u3-correcciones-r4 final 'for f in ClasesCompiladasDelPanelTest FormularioDatosDelNegocioTest AreasTactilesDelLogoTest; do diff .superpowers/minimax/u3-correcciones/aceptacion/$f.php tests/Feature/PrimerUso/$f.php || exit 1; done && diff .superpowers/minimax/u3-correcciones/aceptacion/CacheDeLaPortadaTest.php tests/Feature/Sitio/CacheDeLaPortadaTest.php && diff -r .superpowers/minimax/u3-primer-uso/aceptacion tests/Feature/Negocio'
bash $S/verificar.sh u3-correcciones-r4 final '~/bin/carga-segura u3r4-fuzzer -- red-team-fuzzer .'
bash $S/verificar.sh u3-correcciones-r4 final '~/bin/carga-segura u3r4-upd -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh u3-correcciones-r4 final "! grep -v '^### VERIFICAR' .superpowers/minimax/u3-correcciones-r4/verificacion.txt | grep -n CARGA_MAX"
bash $S/verificar.sh u3-correcciones-r4 final '~/bin/carga-segura u3r4-entidad -- ./vendor/bin/pest tests/Generador/SinNombresDeOtraEntidadTest.php'
```
Esperado: `exit=0` en todas. Salida 1 de un escáner = hallazgo alto: escribir `bloqueo.md` con el hallazgo y PARAR.
El último comando es la guarda de entidad que trae develop (`tests/Generador/SinNombresDeOtraEntidadTest.php`,
recorre `git ls-files` y no usa base de datos). El arquitecto ya buscó la palabra vetada en los archivos que
cambia la rama (`git grep -il` sobre `git diff --name-only a62d497a HEAD` en HEAD, 10-dic): 0 coincidencias. Si
el test falla, por un hallazgo o por entorno, escribir `bloqueo.md` con la salida y PARAR (la compuerta exige el
último verde de cada comando final); no agregar excepciones al test. Las guardas
que necesitan base (`PoliciesCubrenTodoTest`, `NingunPermisoHuerfanoTest`) quedan para `ci-github.sh`.

Pasos del ARQUITECTO (no del constructor), después de que termine el constructor:
1. `git -C /home/cesar/ai-worktrees/hefesto-u3-primer-uso push origin feature/u3-primer-uso` (sin `--force`, sin
   `--no-verify`; en segundo plano con timeout largo si el pre-push es lento). Si el pre-push sale distinto de 0:
   `bloqueo.md` con la salida y abrir `u3-correcciones-r5`; nunca `--no-verify` ni `SKIP_PREPUSH`. Esperar a que
   `gh pr view 193 -R Hefesto-spa/hefesto-scaffold --json headRefOid -q .headRefOid` = `git rev-parse HEAD`.
2. Evidencia remota de las suites completas (Pint, PHPStan nivel 8 sin baseline, composer audit, Pest completo,
   generador mariadb/postgres, Playwright E2E, gitleaks, Trivy):
   `bash $S/verificar.sh u3-correcciones-r4 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`
   → `exit=0`. Si sale 1, leer el log del check rojo y abrir `u3-correcciones-r5` (nunca editar este plan).
3. `ARQUITECTO_CADENA=claude bash $S/claude-arquitecto.sh revisar u3-correcciones-r4`.
   Por qué solo Claude y no la cadena global `copilot,codex,…`: orden de César del 10-dic para esta tanda de cierre
   («solo Claude Opus + modelos baratos»); la cuota de Copilot está agotada hasta el 1-ene (402) y Codex queda
   fuera de esta tanda. Es la regla del carril, escrita en su brief.
4. **Criterio de cierre de la PR #193:** `ci-github.sh` registrado con `exit=0`, `revisar` con salida 0 y
   `gh pr view 193 -R Hefesto-spa/hefesto-scaffold --json mergeStateStatus -q .mergeStateStatus` distinto de
   `DIRTY`/`BEHIND` (behind_by=0 respecto de develop; si develop avanzó, abrir r5 con otra fusión). Cumplido eso, el
   arquitecto decide la fusión según la zona: la rama toca `app/Notifications/Auth/*`
   (incluida `MfaCodeNotification.php`), una migración y `app/Policies/DatosDelNegocioPolicy.php`, que son zona
   sensible del brief del carril (auth/MFA); en ese caso la PR queda abierta con CI verde, sin merge, «pendiente
   confirmación de otra casa». Si no, `gh pr merge 193 --merge -R Hefesto-spa/hefesto-scaffold` (sin borrar la rama).

## Fuera de alcance
- Cambiar código de U3 más allá de la resolución del conflicto (las correcciones T1–T4 ya están construidas y
  verificadas en u3-correcciones-r2/r3).
- Actualizar dependencias (`composer update`) o tocar `composer.lock` a mano: el lock llega de `develop`.
- Editar `.gitleaksignore`: llega de `develop`.
- Release a `main`, tags, borrar la rama.
- Editar `verificacion.txt` de slugs anteriores.
- Sacar del índice los `.superpowers/` que versiona la rama (18 archivos: planes, aceptación, anexos), aunque
  `develop:.gitignore:53-54` declare `.superpowers/` fuera del producto. Decisión del arquitecto: se aceptan en
  develop en esta PR porque (1) develop ya versiona 2 archivos bajo `.superpowers/`, así que no es una regla nueva
  que se rompa; (2) la Tarea final y `revisar` comparan los tests contra las copias de aceptación con
  `git diff --exit-code HEAD -- .superpowers/.../aceptacion`, que deja de tener sentido si salen del índice; (3) no
  contienen datos ni credenciales (sin la palabra vetada, revisado). Su limpieza, si César la quiere, va en una PR
  propia contra develop después de esta.

PLAN_LISTO
