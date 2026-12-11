# Plan r7-whatsapp-r5 (corrige r4): traer develop a la rama de R7 (r2 + r3) y dejarla lista para PR

Repo `Hefesto-spa/hefesto-scaffold` (Hefesto) · worktree `/home/cesar/ai-worktrees/hefesto-r7-whatsapp-r3` · rama
`feature/r7-whatsapp-r3`, HEAD `1fd26103`. **Zona sensible** (datos personales: número de teléfono e IP seudonimizados,
consentimientos; Ley 21.719): se construye, se revisa con Opus y la PR queda abierta, SIN merge, pendiente de
confirmación de otra casa. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Datos de cliente: no

Sin datos reales: el plan solo cita nombres de variables, archivos y conteos.

## Diagnóstico

Medido el 10-dic:

- La rama contiene r2 (10 commits locales sobre `origin/feature/r7-whatsapp-spec` `a5f8748f`) y r3 (4 commits:
  `7aab5696`, `a98b935c`, `bbe7d4c3`, `1fd26103`). `git rev-list --count origin/develop..HEAD` = 40;
  `HEAD..origin/develop` = 655 (re-medido el 10-dic tarde, `origin/develop` = `f61ce626`). Nunca se empujó; no hay PR (`gh pr list --head feature/r7-whatsapp-r3` vacío; las
  #199 y #204 de rojo de r2 están cerradas).
- r3 está construido y verificado en local (`r7-whatsapp-r3/verificacion.txt`: tareas 1, 2, 3 y final con `exit=0`;
  `RAMA_ROJO_R3_OK`). El `bloqueo.md` de la Tarea 3 (fuente equivocada `feature/r7-whatsapp-spec`) quedó superado:
  la rama `test/r7-whatsapp-r3-rojo` existe y su verificación salió 0.
- Prerrequisitos del Cierre de r3 (C1): #178 ya está `MERGED`; el CI corre en la org `Hefesto-spa` (la PR #183 tiene
  checks verdes hoy), así que el bloqueo de facturación de la cuenta personal ya no aplica.
- `git merge-tree --write-tree origin/develop HEAD` da 4 conflictos, todos aditivos:
  - `.env.example` (`:279-332` del árbol fusionado): develop agrega el bloque del asistente R8
    (`ASISTENTE_*`, `ANTHROPIC_API_KEY=`, `COMUN_*`); HEAD agrega el bloque de WhatsApp (`WHATSAPP_*` comentadas y
    `PSEUDONIMO_KEY=`).
  - `CHANGELOG.md` (`:8-157`): las dos ramas agregan entradas bajo `## Sin publicar`.
  - `database/seeders/RolesSeeder.php`: en el arreglo `$permissions` (`:68-78`) develop agrega `...Permisos::TODOS,`
    y `'manage_headless_api_token',` (con sus comentarios) y HEAD agrega `...self::PERMISOS_WHATSAPP,`; en el
    `$admin->syncPermissions([...])` (`:87-101`) develop pasa a lista multilínea con `...Permisos::TODOS,` y HEAD agrega
    `...self::PERMISOS_WHATSAPP,`.
  - `tests/Feature/PoliciesCubrenTodoTest.php` (`:106-112`): base 4 policies, develop 5 (+1), HEAD 6 (+2).
- `composer.lock` cambia entre HEAD y develop (597+/523−): tras el merge hay que reinstalar `vendor/`.
- r3 ya tiene APROBADO de Claude (`r7-whatsapp-r3/revision-1.md`, ronda 1, carril c07, 10-dic) tras renombrar su
  `bloqueo.md` (ver `r7-whatsapp-r3/DECISION-destrabe-revisar-20261210.md`).
- El merge deja staged 682 archivos PHP de develop (`git diff --name-only --diff-filter=ACMR HEAD origin/develop -- '*.php'`).
  El hook `.githooks/pre-commit` (activo: `core.hooksPath=.githooks`) corre Pint sobre todos los PHP staged y los
  re-agrega (`:35-53`) y PHPStan `--memory-limit=1G` sobre los que caen en `paths:` de `phpstan.neon` (`:66-143`).
  develop ya pasa Pint y PHPStan en su CI, así que lo esperado es que el hook no cambie nada. **Medido por el
  arquitecto el 10-dic** con la lista exacta del hook (paths de `phpstan.neon` de develop): 411 de los 682 PHP caen
  en `paths:`. La CI de develop corre PHPStan sobre el proyecto **entero** (superconjunto de esos 411) con el mismo
  `--memory-limit=1G` (`.github/workflows/ci.yml:102` y `:299` de develop) y pasa, así que 1G alcanza. El hook
  `.githooks/pre-commit` es **idéntico** en HEAD y en develop (`git diff --quiet HEAD origin/develop --
  .githooks/pre-commit` → 0). **Salida decidida de antemano** si aun así la verificación 5 o el hook dan «Allowed
  memory size»: `git merge --abort`, `bloqueo.md` con la salida y PARAR; no hay rodeo posible (nunca
  `--no-verify`, nunca `PHPSTAN_HOOK_OMITIR`), y un commit de merge no se puede partir. Lo decide César.
- `composer.json:61-65` `post-autoload-dump` corre `package:discover` y `filament:upgrade`, que reescribe
  `public/js/filament/**` (versionado; 24 archivos difieren entre HEAD y develop). Tras el merge deben quedar iguales a
  los de develop.
- `revisar` no sirve para juzgar r2+r3 después del merge: su diff es `base..HEAD` y la base sellada sería anterior al
  merge de develop (655 commits ajenos en el diff). La revisión se hace sobre `origin/develop...HEAD` (ver Cierre).

## Por qué existe r5 (error del plan r4)

El constructor de `r7-whatsapp-r4` resolvió los 4 conflictos como decía el plan, pero la verificación 1 salió
`exit=1` (`r7-whatsapp-r4/verificacion.txt`, `r7-whatsapp-r4/bloqueo.md`) solo por la condición
`git diff --quiet HEAD MERGE_HEAD -- .githooks/`: tras medir el plan, develop sumó dos commits que tocan
`.githooks/pre-push` (`daf21e07` rechaza push de tags salvo `HUMAN_OVERRIDE=1`; `e99d48e8` exige
`STRIX_GUARD_MOTIVO` al sustituir el escáner). Esa comprobación quería asegurar que el hook que corre en el
**commit** del merge es el mismo que se midió; ese hook es `.githooks/pre-commit`, que sigue idéntico
(`git diff --quiet HEAD origin/develop -- .githooks/pre-commit` → 0, medido el 10-dic tarde). El cambio de
`pre-push` es de develop, legítimo, y solo afecta al push de C1 (rama, no tags; sin `STRIX_GUARD_BIN/PIN`).
Única corrección respecto de r4: la verificación 1 compara `.githooks/pre-commit` en lugar de todo `.githooks/`,
y los conteos pasan de 653 a 655. Todo lo demás es idéntico a r4. El merge de r4 se abortó (HEAD sigue en
`1fd26103`, árbol limpio); `vendor/` ya quedó instalado con el `composer.lock` de develop (no versionado).
El constructor hace el `fetch` y el merge en el mismo paso y no vuelve a hacer `fetch` hasta terminar la Tarea final.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un merge con resolución aditiva de conflictos; no cambia diseño.

## Reglas para el constructor

- Solo este worktree y solo la Tarea 1. Toda verificación con
  `env -C /home/cesar/ai-worktrees/hefesto-r7-whatsapp-r3 bash $S/verificar.sh r7-whatsapp-r5 <1|final> '<comando exacto>'`.
- Merge normal (`git merge --no-ff`), **nunca** rebase, `reset`, `checkout --theirs/--ours` sobre archivos enteros,
  `stash` ni force. Resolver SOLO los 4 conflictos como dice la Tarea 1; cualquier otro conflicto o un archivo que
  no fusione limpio fuera de esos 4 → `git merge --abort`, `bloqueo.md` con la lista y PARAR.
- Prohibido: Docker (y `tools/dev/test-aislado.sh`, que lo usa), `pest.sh`, push, `gh`, `claude-arquitecto.sh`,
  editar `verificacion.txt` a mano, `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, subir `CARGA_MAX_*`, `.env`, tocar la
  rama `feature/r7-whatsapp-spec` o el worktree `/home/cesar/ai-worktrees/hefesto-r7-whatsapp`.
- Commit del merge con `git commit --no-edit`-equivalente explícito: `git commit -m '<mensaje literal>'` (es un commit de
  merge: `--only` no aplica). Sin atribución a IA.
- Si `verificacion.txt` tiene un bloque `VERIFICAR inicio` sin su `fin`, NO lo toques: `bloqueo.md` y PARA. Si un test
  es contradictorio, parar y reportar.
- Las verificaciones se pasan a `verificar.sh` con heredoc entre comillas simples, para que las comillas internas no
  rompan el argumento:
  ```bash
  bash $S/verificar.sh r7-whatsapp-r5 1 "$(cat <<'EOF'
  <comando literal del plan>
  EOF
  )"
  ```
- `composer install` sin pedir ni buscar credenciales: si falla por autenticación o red, `bloqueo.md` y PARAR.
- **Antes de cualquier `git merge --abort`** posterior a resolver los conflictos (pasos 8, 10 y 11): guardar la
  resolución con `git diff --cached MERGE_HEAD -- .env.example CHANGELOG.md database/seeders/RolesSeeder.php tests/Feature/PoliciesCubrenTodoTest.php > .superpowers/minimax/r7-whatsapp-r5/resolucion.patch`
  y citarlo en `bloqueo.md` (`.env.example` no lleva valores; gitleaks de la verificación 7 cubre lo staged).

## Tarea 1: merge de `origin/develop` con los 4 conflictos resueltos

**Pasos:**
1. `git -C /home/cesar/ai-worktrees/hefesto-r7-whatsapp-r3 fetch origin` y comprobar que `git status --porcelain
   --untracked-files=no` está vacío.
2. `git -C … -c merge.conflictStyle=merge merge --no-ff --no-commit origin/develop`. Si después
   `git rev-parse -q --verify MERGE_HEAD` falla (el merge abortó antes de entrar en conflicto), `bloqueo.md` y PARAR.
   Deben quedar en conflicto exactamente `.env.example`,
   `CHANGELOG.md`, `database/seeders/RolesSeeder.php` y `tests/Feature/PoliciesCubrenTodoTest.php`
   (`git diff --name-only --diff-filter=U`). Si la lista difiere: `git merge --abort`, `bloqueo.md`, PARAR.
3. `.env.example`: conservar los DOS bloques completos, primero el de develop (asistente R8 y `COMUN_*`) y después el
   de WhatsApp (de `# WhatsApp transaccional (R7)…` hasta `PSEUDONIMO_KEY=`), separados por exactamente una línea
   vacía (como los demás bloques del archivo), y una línea vacía antes del bloque de develop si el prefijo común no la
   trae ya. Sin
   marcadores. Ninguna variable duplicada (`grep -c '^PSEUDONIMO_KEY=' .env.example` = 1, `^ANTHROPIC_API_KEY=` = 1).
4. `CHANGELOG.md`: bajo `## Sin publicar`, conservar TODAS las entradas de las dos ramas: primero las de develop, en su
   orden, y después las de HEAD, en su orden. Sin marcadores ni texto perdido.
5. `database/seeders/RolesSeeder.php`:
   - Arreglo `$permissions`: después de `'access_panel_admin',` quedan, en este orden, el comentario y
     `...Permisos::TODOS,` de develop, el comentario y `'manage_headless_api_token',` de develop, y
     `...self::PERMISOS_WHATSAPP,` de HEAD.
   - `$admin->syncPermissions`: la forma multilínea de develop (con su comentario), agregando
     `...self::PERMISOS_WHATSAPP,` después de `...Permisos::TODOS,` y antes de `...$this->permisosDeAdministrador(),`.
     `manage_headless_api_token` NO va al rol administrator (lo dice el comentario de develop).
   - Conservar los `use` de las dos ramas (incluido el de `Permisos`) sin duplicados.
   - El comentario de HEAD `// Los de WhatsApp los usa el staff en solo lectura desde el panel; el guard del` /
     `// cliente siembra los suyos cuando exista (U7). `user` no recibe ninguno.` (HEAD `RolesSeeder.php:63-64`) queda
     **una sola vez**, en sus dos líneas, justo encima de `$permissions = [` (debajo de `// Crear permisos
     personalizados`), sin cambios de texto. Los comentarios de develop quedan dentro del arreglo, como en develop.
6. `tests/Feature/PoliciesCubrenTodoTest.php`: `toHaveCount(7, 'Cambió la cantidad de policies: revisar esta prueba')`
   (4 de la base + 1 de develop + 2 de R7). Si al terminar el merge el número real de policies que el test cuenta no es
   7 (contarlas con el mismo criterio del test: leerlo), escribir `bloqueo.md` con el conteo y PARAR: no ajustar a ojo.
   Además, en el comentario que viene de develop (`PoliciesCubrenTodoTest.php:155-156` de develop) las dos líneas
   `    // ya no pasan por acá, ver el reject() de arriba); hoy quedan 80 con las cinco` y
   `    // policies locales que siguen.` pasan a ser exactamente (4 espacios de sangría):
   `    // ya no pasan por acá, ver el reject() de arriba); hoy son siete policies` y
   `    // locales.` (sin inventar el número de revisiones). Es la única edición permitida fuera de los
   hunks en conflicto; la verificación 1 la comprueba.
7. `git add` de los 4 archivos resueltos.
8. Antes de instalar: `B=$(git merge-base HEAD MERGE_HEAD); git diff --quiet "$B" HEAD -- composer.json composer.lock || { echo "r2+r3 tocan composer.*"; exit 1; }`
   (medido el 10-dic tarde: r2+r3 no tocan `composer.*`, así que el lock de develop corresponde al `composer.json`
   fusionado). Si sale distinto de 0: guardar el patch (regla de abajo), `git merge --abort`, `bloqueo.md` y PARAR;
   nunca `composer update`. Después, `composer install --no-interaction --no-progress` (el `composer.lock` de develop cambió; no `composer update`).
   Después, `git diff --name-only` (lo NO staged) tiene que estar vacío: si `filament:upgrade` u otro script dejó un
   archivo versionado distinto del árbol fusionado, `bloqueo.md` con la lista y PARAR (no restaurar a mano).
9. Formato de lo resuelto: `vendor/bin/pint database/seeders/RolesSeeder.php tests/Feature/PoliciesCubrenTodoTest.php`
   y `git add` de esos dos.
10. Registrar TODAS las verificaciones de abajo (1 a 9), en ese orden y en serie, antes del commit. Si cualquiera
    sale distinto de 0, `bloqueo.md` con la salida y PARAR sin commitear (con «Allowed memory size» en la 5: la salida
    decidida del diagnóstico, `git merge --abort` y `bloqueo.md`; nunca se rodea el hook).
11. Commitear el merge (el hook corre gitleaks, Pint y PHPStan). Si el hook corta por cualquier motivo (memoria
    incluida): `git merge --abort` (no queda `MERGE_HEAD` colgado), `bloqueo.md` con la salida y PARAR sin reintentar.

**Tests de aceptación:**
- Sin marcadores de conflicto en el árbol (regresión de la resolución).
- `php -l` limpio en los dos PHP resueltos.
- Los tests de WhatsApp de r3 que corren sin base de datos siguen verdes tras el merge (regresión):
  `ClaveDeSeudonimoTest`, `PhoneNumberTest`, `TemplateCatalogTest`, `MetaCloudGatewayTest`,
  `ParametrosNoTextualesTest`, `BajaConInstanteTest`, `EnvExampleCompletoTest` (este último prueba que `.env.example`
  trae todas las claves que lee `config/`: cubre la fusión del paso 3).
- `PoliciesCubrenTodoTest`, `PurgeWhatsAppConsentsTest`, `PurgaDeConsentimientosAgendadaTest` y la suite completa los
  prueba el CI de GitHub (necesitan base de datos; Docker prohibido en local).

**Verificación** (en este orden, en serie, todas antes del commit):
Cada comando va con el heredoc de las Reglas. Comandos literales:
1. `test -z "$(grep -nE '^(<{7}|={7}$|>{7})' .env.example CHANGELOG.md database/seeders/RolesSeeder.php tests/Feature/PoliciesCubrenTodoTest.php)" && test "$(grep -c '^PSEUDONIMO_KEY=' .env.example)" = 1 && test "$(grep -c '^ANTHROPIC_API_KEY=' .env.example)" = 1 && grep -qF 'toHaveCount(7,' tests/Feature/PoliciesCubrenTodoTest.php && test "$(ls app/Policies/*.php | grep -v '/RolePolicy.php$' | wc -l)" = 7 && php -l database/seeders/RolesSeeder.php && php -l tests/Feature/PoliciesCubrenTodoTest.php && git diff --quiet HEAD MERGE_HEAD -- .githooks/pre-commit && grep -qF 'hoy son siete policies' tests/Feature/PoliciesCubrenTodoTest.php && ! grep -qF 'con las cinco' tests/Feature/PoliciesCubrenTodoTest.php && echo RESOLUCIONES_OK` → `RESOLUCIONES_OK`, `exit=0`.
2. `o="$(./vendor/bin/pest --colors=never --fail-on-skipped --fail-on-risky tests/Feature/WhatsApp/ClaveDeSeudonimoTest.php tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/TemplateCatalogTest.php tests/Feature/WhatsApp/MetaCloudGatewayTest.php tests/Feature/WhatsApp/ParametrosNoTextualesTest.php tests/Feature/WhatsApp/BajaConInstanteTest.php tests/Feature/EnvExampleCompletoTest.php 2>&1)"; rc=$?; printf '%s\n' "$o"; r="$(grep -E '^[[:space:]]*Tests:' <<<"$o" | tail -1)"; echo "resumen=$r"; test $rc -eq 0 && grep -qE '[1-9][0-9]* passed' <<<"$r" && ! grep -qiE 'skipped|risky|incomplete|todo|failed' <<<"$r"`
   → `exit=0`: la línea de resumen `Tests:` muestra al menos un test pasado y ningún saltado, riesgoso, incompleto,
   `todo` ni fallido (solo se inspecciona el resumen, no los nombres de test; `warning` no se exige porque en un
   worktree sin `.env` Pest resume avisos de lectura de ese archivo sin que haya fallos) (`--fail-on-skipped` y
   `--fail-on-risky` existen en el Pest del repo: `pest --help`, medido el 10-dic).
3. `test "$(git diff --cached --numstat MERGE_HEAD -- CHANGELOG.md .env.example | awk '{s+=$2} END{print s+0}')" = 0 && grep -q '^PSEUDONIMO_KEY=' .env.example && grep -q '^ASISTENTE_HABILITADO=' .env.example && test "$(grep -n '^ASISTENTE_HABILITADO=' .env.example | cut -d: -f1)" -lt "$(grep -n '^PSEUDONIMO_KEY=' .env.example | cut -d: -f1)" && echo SOLO_GANAN_LINEAS` → respecto de develop (`MERGE_HEAD`) la resolución solo agrega líneas en CHANGELOG y `.env.example` (no se pierde nada de develop) y los dos bloques están, `exit=0`.
4. `git diff --cached --name-only --diff-filter=ACMR -- '*.php' | xargs -r ./vendor/bin/pint --test` → `exit=0` (lo mismo que hará el hook).
5. `mapfile -t P < <(sed -n '/^[[:space:]]*paths:/,/^[[:space:]]*[a-zA-Z_]*:[[:space:]]*$/p' phpstan.neon | sed -n 's/^[[:space:]]*-[[:space:]]*//p' | sed 's#^\./##; s#/$##'); mapfile -t F < <(git diff --cached --name-only --diff-filter=ACMR -- '*.php'); A=(); for f in "${F[@]}"; do for p in "${P[@]}"; do case "$f" in "$p"/*) A+=("$f"); break;; esac; done; done; test ${#A[@]} -eq 0 && exit 0; o="$(./vendor/bin/phpstan analyse --memory-limit=1G --no-progress "${A[@]}" 2>&1)"; rc=$?; printf '%s\n' "$o"; test $rc -eq 0 || grep -q 'No files found to analyse' <<<"$o"` → `exit=0` (la misma lista, el mismo límite y la misma tolerancia que el hook: rc≠0 solo vale si dice «No files found to
   analyse», porque todos los pedidos están en `excludePaths`; `.githooks/pre-commit:66-136`).
6. `S=$(awk '/syncPermissions\(/,/\]\);/' database/seeders/RolesSeeder.php); P=$(awk '/\$permissions = \[/,/\];/' database/seeders/RolesSeeder.php); grep -qF '...self::PERMISOS_WHATSAPP' <<<"$S" && grep -qF '...Permisos::TODOS' <<<"$S" && ! grep -q manage_headless_api_token <<<"$S" && grep -qF '...self::PERMISOS_WHATSAPP' <<<"$P" && grep -qF "'manage_headless_api_token'" <<<"$P" && grep -qF '...Permisos::TODOS' <<<"$P" && test "$(grep -cF 'Los de WhatsApp los usa el staff' database/seeders/RolesSeeder.php)" = 1 && grep -B3 -F '$permissions = [' database/seeders/RolesSeeder.php | grep -qF 'Los de WhatsApp los usa el staff' && test "$(grep -c '^use App\\Asistente\\Permisos;$' database/seeders/RolesSeeder.php)" = 1 && php -r 'require "vendor/autoload.php"; exit(class_exists("App\\Asistente\\Permisos") ? 0 : 1);' && echo SEEDER_OK` → `SEEDER_OK`, `exit=0` (`database/seeders` no está en `paths:` de PHPStan: esto es lo único que lo revisa en local).
7. `B=$(git merge-base HEAD MERGE_HEAD); for f in CHANGELOG.md .env.example; do git diff "$B" HEAD -- "$f" | sed -n 's/^+\([^+].*\)$/\1/p' | grep -v '^$' | while IFS= read -r l; do git show ":$f" | grep -qxF -- "$l" || { echo "FALTA en $f: $l"; exit 1; }; done || exit 1; done; if command -v gitleaks >/dev/null; then gitleaks git --pre-commit --staged --redact --no-banner || exit 1; fi; echo HEAD_CONSERVADO` → `HEAD_CONSERVADO`, `exit=0`: toda línea que r2+r3 agregaron a CHANGELOG y `.env.example` sigue en el índice, y gitleaks (lo primero que corre el hook, `.githooks/pre-commit:18-32`) no halla secretos en lo staged (`--redact`: nunca imprime un valor).
8. `B=$(git merge-base HEAD MERGE_HEAD); for f in CHANGELOG.md .env.example; do h=$(git diff --cached --numstat HEAD -- "$f" | awk '{print $2+0}'); d=$(git diff --numstat "$B" MERGE_HEAD -- "$f" | awk '{print $2+0}'); echo "$f: borradas_vs_HEAD=${h:-0} borradas_por_develop=${d:-0}"; test "${h:-0}" -le "${d:-0}" || { echo "PERDIDAS de HEAD en $f"; exit 1; }; done; echo HEAD_SIN_PERDIDAS`
   → `HEAD_SIN_PERDIDAS`, `exit=0`: respecto de HEAD, la resolución no borra más líneas de las que develop borró por
   su cuenta (comprobación por conteo, simétrica de la 3; cubre las líneas genéricas que la 7 no distingue).
9. `mapfile -t R < <(git diff --cached --name-only --diff-filter=ACMR MERGE_HEAD -- 'app/*.php' 'tools/*.php' 'generador/*.php' 'presets/*.php'); echo "r2+r3 a analizar: ${#R[@]}"; test ${#R[@]} -eq 0 && exit 0; o="$(./vendor/bin/phpstan analyse --memory-limit=1G --no-progress "${R[@]}" 2>&1)"; rc=$?; printf '%s\n' "$o"; test $rc -eq 0 || grep -q 'No files found to analyse' <<<"$o"`
   → `exit=0`: el código de r2+r3 (lo que difiere de develop) pasa PHPStan con el `vendor/` y la configuración de
   develop; el hook solo analiza lo staged (lo de develop), así que sin esto un choque de r2+r3 con develop
   aparecería recién en el CI. Si sale distinto de 0: `bloqueo.md` con la salida y PARAR sin commitear.

**Commit:** `git commit -m 'Merge de origin/develop en R7 WhatsApp (r2 y r3): conflictos aditivos en .env.example, CHANGELOG, RolesSeeder y conteo de policies'`
(después: `git log -1 --format=%P` muestra dos padres, el segundo es `origin/develop`).

## Tarea final (constructor)

Con el heredoc de las Reglas:
1. `o="$(red-team-fuzzer --base origin/develop . 2>&1)"; rc=$?; printf '%s\n' "$o"; test $rc -eq 0 && grep -qE "diff contra $(git rev-parse --short=12 origin/develop) · [1-9][0-9]* archivos analizados" <<<"$o" && grep -qE 'Hallazgos: 0 ALTO' <<<"$o"`
   → `exit=0`. El comando mismo exige que la base sea `origin/develop` (no `1fd26103`), que se analizó al menos un
   archivo y que hay 0 ALTO. Formato medido por el arquitecto el 10-dic: `Alcance:  diff contra bbe7d4c3d838 · 6
   archivos analizados` y `Hallazgos: 0 ALTO, 0 MEDIO`. La opción existe: `red-team-fuzzer --help` →
   `usage: red-team-fuzzer [-h] [--base BASE] …` y `--base BASE  ref git contra la que se calcula el diff`;
   `universal-pattern-detector --help` → `usage: universal-pattern-detector [-h] [--base BASE] …` (los dos en
   `/usr/local/bin`, medidos el 10-dic).
2. `o="$(universal-pattern-detector --with-semgrep --base origin/develop . 2>&1)"; rc=$?; printf '%s\n' "$o"; test $rc -eq 0 && grep -qE "diff contra $(git rev-parse --short=12 origin/develop) · [1-9][0-9]* archivos analizados" <<<"$o" && grep -qE 'Hallazgos: 0 ALTO' <<<"$o"`
   → `exit=0` (mismo formato: `Alcance:  diff contra <sha12> · N archivos analizados · semgrep: …`).
3. `test -z "$(git status --porcelain --untracked-files=no)" && test "$(git rev-list --count HEAD..origin/develop)" = 0 && test "$(git log -1 --format=%P | wc -w)" = 2` → `exit=0`.

PHPStan nivel 8 y la suite completa: en GitHub (Cierre).

## Cierre (coordinador, no el constructor)

- C1. `git -C … push -u origin feature/r7-whatsapp-r3` (pre-push completo; con keepalive SSH si tarda; nunca
  `SKIP_PREPUSH`). PR borrador: `gh pr create -R Hefesto-spa/hefesto-scaffold --draft --base develop --head
  feature/r7-whatsapp-r3 --title "R7: WhatsApp transaccional con consentimiento (r2 + r3)" --body-file <cuerpo sin atribución a IA>`.
- C2. Evidencia remota: `bash $S/verificar.sh r7-whatsapp-r5 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`
  (ruta absoluta: `verificar.sh:175` corre el comando con `bash -c` en un hijo donde `$S` no existe). **Si sale
  distinto de 0:** la PR queda en borrador; se escribe `r7-whatsapp-r5/bloqueo.md` con los jobs y tests fallidos y la
  corrección va en un plan `r7-whatsapp-r6` sellado. Nunca se arregla con commits sueltos sobre la PR ni se relanza
  el CI esperando que pase.
  → `exit=0` (Pint + Pest con base, PHPStan, Playwright, proyectos generados, gitleaks, Trivy).
- C3. Revisión con Opus (cadena solo Claude por instrucción de César del 10-dic para esta tanda: «solo Claude Opus +
  modelos baratos», brief del orquestador `brief-carril.md`) sobre `git diff origin/develop...HEAD` (r2 + r3, ~40
  commits) y los 4 archivos resueltos; no con `revisar`, cuya base sellada (`1fd26103`) metería 655 commits de develop
  en el diff. El diff revisado se adjunta en `r7-whatsapp-r5/reporte.md`. Las líneas 313-314 de `docs/superpowers/specs/2026-11-29-r7-whatsapp-transaccional-design.md` son contexto
  decidido por César (el plan Intermedio incluye WhatsApp; sigue abierto quién paga a Meta el costo por mensaje) y
  no se objetan ni se tocan.
  **Punto obligatorio de C3 (datos personales, Ley 21.719):** `PERMISOS_WHATSAPP` (`RolesSeeder.php:43-50` de HEAD)
  incluye `create_whatsapp_consent` y `revoke_whatsapp_consent`, y r2+r3 se los da a `administrator`
  (`RolesSeeder.php:76`), mientras el comentario de `:63-64` dice «solo lectura». El merge no cambia comportamiento:
  el revisor lo reporta y **César decide** si `administrator` debe poder crear/revocar consentimientos; si no, se
  corrige en `r7-whatsapp-r6`; si sí, r6 corrige el comentario. La PR no sale de borrador hasta esa decisión.
- C4. Zona sensible: la PR queda abierta y en verde, SIN merge, «pendiente confirmación de otra casa». Las ramas
  `test/r7-whatsapp-r*-rojo*` no se empujan (el rojo de r3 quedó probado en local).

## Respuesta a la crítica de opus (ronda 4, 10-dic)

1. C2 con ruta absoluta de `ci-github.sh`.
2. Escáneres envueltos: el comando exige `diff contra <sha12 de origin/develop> · N>0 archivos analizados` y
   `Hallazgos: 0 ALTO` (formato medido).
3. PHPStan medido: 411 archivos; la CI de develop analiza el superconjunto con 1G; salida predecidida si hay OOM.
4. Comentario de WhatsApp del seeder: una vez, sobre `$permissions = [`, comprobado en la verificación 6.
5. Hook idéntico en HEAD y develop (medido); la verificación 1 lo vuelve a exigir con `MERGE_HEAD`.
6. Comentario de `PoliciesCubrenTodoTest` corregido a «siete», comprobado en la verificación 1.

Ronda 5 (10-dic): (1) verificación 9: PHPStan sobre lo que difiere de develop (r2+r3) antes del commit; (2) la
verificación 1 compara `.githooks/pre-commit` (en r4 comparaba todo `.githooks/`; ver «Por qué existe r5»); (3) verificación 8 simétrica por
conteo del lado de HEAD (la propuesta «0 borradas vs HEAD» daría falso rojo si develop movió o editó líneas de la
base, p. ej. al publicar una versión del CHANGELOG; por eso el tope son las que develop borró); (4) C2 en rojo →
`bloqueo.md` y plan `r7-whatsapp-r6`; (5) C3 con la ruta de la spec.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica de Opus sobre esta versión del plan (carril c02: 3; este lote: 2; además c07 criticó 3 veces
otra versión que ya no existe). Las 7 objeciones de la ronda 5 quedaron **resueltas en el plan** antes de sellar; se
sella con `ARQ_CRITICA_PLAN=0` por el tope de rondas. El revisor comprueba:
1. Verificación 2 con `--fail-on-skipped --fail-on-risky` y `Tests: N passed` en la salida.
2. Verificaciones 5 y 9 con la tolerancia del hook («No files found to analyse»).
3. Paso 11: hook que corta → `git merge --abort` + `bloqueo.md`.
4. **Seguridad/datos (no se resuelve en este merge, a propósito):** `administrator` recibe
   `create_/revoke_whatsapp_consent` desde r2+r3; el plan lo vuelve punto obligatorio de C3, decisión de César y
   PR en borrador hasta decidir. Es menor **para este plan** porque el merge no cambia comportamiento y la PR no se
   fusiona (zona sensible); no es menor para el producto.
5. Orden de bloques de `.env.example` comprobado en la verificación 3.
6. Sangría exacta del comentario del test.
7. `--base` de los escáneres medido con `--help`.

## Fuera de alcance

- Merge a develop o main, release y tag.
- El rojo remoto de r3 (C3 del plan de r3) y el C4 de r2: el rojo local quedó registrado y las PR de rojo de r2 ya se
  usaron y cerraron (#199, #204).
- Tocar `feature/r7-whatsapp-spec` o su worktree (otra sesión tiene marcador ahí).
- Cambios de comportamiento: solo merge y resolución de conflictos.
- Los permisos de escritura de consentimientos para `administrator` (ver C3): decisión de César, corrección en r6.

## Respuesta a la crítica de opus (r5, ronda 1, 10-dic)

1. Verificación 2: solo la línea `Tests:` del resumen; suma `todo` y `failed` (sin `warning`, por el aviso de lectura del archivo de entorno ausente).
2. Paso 8: comprobación de que r2+r3 no tocan `composer.*` antes de `composer install` (medido: no los tocan).
3. `resolucion.patch` antes de todo `git merge --abort` posterior a resolver.

PLAN_LISTO
