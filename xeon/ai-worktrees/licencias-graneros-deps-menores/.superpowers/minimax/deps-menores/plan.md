# Plan: licencias-graneros, grupo de Dependabot sin filament-shield con el tema de muni-ui republicado

Repo `licencias-graneros`, worktree `/home/cesar/ai-worktrees/licencias-graneros-deps-menores`, rama `chore/claude-deps-menores-20261206` creada sobre la rama de Dependabot del PR
#192 en **`ec06e15`** (BASE fija de todas las comparaciones). Reemplaza al PR #192. Zona no sensible.

## Diagnóstico

PR #192 de Dependabot (grupo «menores», ya sin filament-shield): `composer.json` pasa `laravel-muni-ui` a `^0.24` y el
lock a v0.24.0 (ref `1ec74f80`), más filament 5.12.4 y framework 13.45.0. El CI (run 47677330501) falla en 2 casos de
`tests/Feature/TemaMuniUiAlDiaTest.php`: `:27-31` exige `^0.22` en `composer.json`, y `:33-39` exige que la copia publicada
del tema sea idéntica a la del paquete (Dependabot no corre scripts, así que no se republicó). Las 4 marcas de `:41-48`
están en `muni-ui-filament.css@v0.24.0` (comprobado por el arquitecto, incluida
`.fi-sidebar .fi-sidebar-group-collapse-button:focus-visible`). `CHANGELOG.md:3` tiene `## Sin publicar`.

## Patrones de diseño (Refactoring Guru)

No: no amerita patrón. Es una subida de dependencias de Dependabot, republicación de assets y ajuste de candados de versión, sin código de aplicación nuevo.

## Datos de cliente: no

## Paso 0: Preparación (antes de la Tarea 1; sin evidencia)

En este orden; si algo sale distinto de 0, `$D/bloqueo.md` con la salida y terminar:
`~/bin/carga-segura composer-licencias -- bash $K install --no-interaction --no-scripts`
`~/bin/carga-segura publicar-licencias -- env APP_ENV=testing php artisan package:discover`

Todo «`bloqueo.md`» de este plan es `$D/bloqueo.md` (`.superpowers/` está en `.gitignore`). Las variables `S`, `D`, `V` y
`K` se definen como en «Cómo se corre cada verificación», más abajo; leer esa sección antes de empezar.

**Reglas de toda la Tarea 1.**
- Cada línea `bash $S/verificar.sh …` (pasos y verificación final) se lanza con la plantilla `setsid nohup … &` + espera
  de «Cómo se corre cada verificación», una por vez, y la siguiente no se lanza hasta ver su `### VERIFICAR fin`.
- Si cualquier verificación sin `--rojo` sale distinta de 0, o si el commit lo rechaza un hook (`.githooks/pre-commit`
  corre gitleaks, Pint y PHPStan), `$D/bloqueo.md` con la salida literal y terminar. Nunca rodear un hook ni editar el lock a mano.
- Antes de cualquier `git add`, `git -c core.fsmonitor= status --porcelain --untracked-files=all` solo puede listar rutas bajo
  `public/vendor/muni-ui/`, `public/js/filament/`, `public/css/filament/`, `public/fonts/filament/` y los archivos que este plan
  edita. Cualquier otra ruta (por ejemplo `public/js/<otro-plugin>/`) o un archivo nuevo en `public/vendor/muni-ui/` distinto de
  `filament.css`, `filepond-video.js` y `nombre-accesible-select.js`: `bloqueo.md` con esa salida y terminar. Archivos viejos de
  Filament que la 5.12.x ya no publica no se borran en este carril.
- `git add -- <ruta>` solo de las cuatro carpetas que existan (las tres de Filament existen hoy en el índice: comprobado por el
  arquitecto con `git ls-files`).
- Los escáneres aceptan `--base` (comprobado por el arquitecto con `--help`: «--base BASE ref git contra la que se calcula el diff»).
- La aprobación queda condicionada al CI del PR (Pest con los Feature, Pint, PHPStan, Playwright), que el arquitecto agrega
  como evidencia con `ci-github.sh` antes de `revisar`.

## Tarea 1: tema republicado y candado del constraint al día

1. Rojo (la copia publicada difiere del paquete):
   `bash $S/verificar.sh deps-menores 1 --rojo 'test -f vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui-filament.css || exit 0; for f in "resources/css/muni-ui-filament.css public/vendor/muni-ui/filament.css" "resources/js/filepond-video.js public/vendor/muni-ui/filepond-video.js" "resources/js/nombre-accesible-select.js public/vendor/muni-ui/nombre-accesible-select.js"; do set -- $f; cmp -s vendor/muni-graneros/laravel-muni-ui/$1 $2 || exit 1; done'`
2. Tema: `~/bin/carga-segura publicar-licencias -- env APP_ENV=testing php artisan vendor:publish --tag=muni-ui-filament --force`
   (si dice «No publishable resources» o no arranca: `bloqueo.md` y terminar; nunca copiar desde `vendor/` a mano).
   Assets de Filament (5.12.4): `~/bin/carga-segura publicar-licencias -- env APP_ENV=testing php artisan filament:assets`
   (si no arranca: `bloqueo.md` y terminar). Luego `git add -- public/vendor/muni-ui public/js/filament public/css/filament public/fonts/filament`.
3. Tests, solo esta edición en `tests/Feature/TemaMuniUiAlDiaTest.php`: el texto `it('el composer.json pide ^0.22'` pasa a
   `it('el composer.json pide ^0.24'`, y `->toBe('^0.22');` pasa a `->toBe('^0.24');`. Formatear: `~/bin/carga-segura pint-licencias -- php vendor/bin/pint tests/Feature/TemaMuniUiAlDiaTest.php`.
   `CLAUDE.md`: en la tabla «Versiones de ESTE repo», cada fila cuyo paquete está en el lock pasa a la versión del lock
   (hoy difieren `laravel/framework`, `livewire/livewire` y `filament/filament`). Solo esas celdas.
4. `CHANGELOG.md`: bajo `## Sin publicar` las entradas son viñetas planas. Insertar como primera viñeta (antes de
   `- **Seguridad (2026-12-01)…`) esta línea exacta:

   ```markdown
   - Dependencias menores (2026-12-06): `laravel-muni-ui` 0.22.2 → 0.24.0 (constraint `^0.24`), Filament 5.12.3 → 5.12.4, Livewire 4.4.10 → 4.4.11 y Laravel 13.44.1 → 13.45.0; tema del panel y assets de Filament republicados en `public/`. `filament-shield` sigue en 4.2.
   ```
5. Verde (uno por uno; el test es Feature, lo corre el CI):
   `bash $S/verificar.sh deps-menores 1 'bash /home/cesar/ai-worktrees/dev26/tabla-versiones-ok.sh'`
   `bash $S/verificar.sh deps-menores 1 'for f in "resources/css/muni-ui-filament.css public/vendor/muni-ui/filament.css" "resources/js/filepond-video.js public/vendor/muni-ui/filepond-video.js" "resources/js/nombre-accesible-select.js public/vendor/muni-ui/nombre-accesible-select.js"; do set -- $f; cmp -s vendor/muni-graneros/laravel-muni-ui/$1 $2 || exit 1; done'`
   `bash $S/verificar.sh deps-menores 1 'grep -qF -e "->toBe('"'"'^0.24'"'"')" tests/Feature/TemaMuniUiAlDiaTest.php && ! grep -qF -e "^0.22" tests/Feature/TemaMuniUiAlDiaTest.php'`
   `bash $S/verificar.sh deps-menores 1 '~/bin/carga-segura pint-licencias -- php vendor/bin/pint --test tests/Feature/TemaMuniUiAlDiaTest.php'`
   `bash $S/verificar.sh deps-menores 1 'diff <(git -c core.fsmonitor= show ec06e15:composer.lock | jq -r "[.packages[],.\"packages-dev\"[]]|.[]|\"\\(.name) \\(.version) \\(.source.reference)\"") <(jq -r "[.packages[],.\"packages-dev\"[]]|.[]|\"\\(.name) \\(.version) \\(.source.reference)\"" composer.lock)'`
   (ninguna versión ni referencia cambia respecto de la rama de Dependabot; si falla, `bloqueo.md` y terminar).
6. Commit: `git commit --only -- public/js/filament public/css/filament public/fonts/filament public/vendor/muni-ui CHANGELOG.md CLAUDE.md tests/Feature/TemaMuniUiAlDiaTest.php -m "chore(deps): menores sin shield y tema de muni-ui 0.24 republicado"`.

## Verificación final

```bash
bash $S/verificar.sh deps-menores final 'test "$(git -c core.fsmonitor= diff --name-only ec06e15 HEAD -- . ":!public/vendor/muni-ui" ":!public/js/filament" ":!public/css/filament" ":!public/fonts/filament" | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md CLAUDE.md tests/Feature/TemaMuniUiAlDiaTest.php "'
bash $S/verificar.sh deps-menores final 'test -z "$(git -c core.fsmonitor= status --porcelain)"'
bash $S/verificar.sh deps-menores final 'test -z "$(git -c core.fsmonitor= diff --name-only ec06e15 HEAD -- public/vendor/muni-ui | grep -vxE "public/vendor/muni-ui/(filament.css|filepond-video.js|nombre-accesible-select.js)")"'
bash $S/verificar.sh deps-menores final 'red-team-fuzzer --base ec06e15 .'
bash $S/verificar.sh deps-menores final 'universal-pattern-detector --with-semgrep --base ec06e15 .'
```

## Cómo se corre cada verificación

Una verificación a la vez, desacoplada del shell y esperada hasta su `fin`, en el mismo shell donde se definen `S`, `D`,
`V` y `K`:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/deps-menores
V=$D/verificacion.txt
K=/home/cesar/ai-worktrees/dev26/composer-muni.sh
antes=$(grep -c '^### VERIFICAR fin ' "$V" 2>/dev/null); antes=${antes:-0}
setsid nohup bash $S/verificar.sh deps-menores <N|final> [--rojo] '<comando literal>' >> $D/lanzamientos.log 2>&1 < /dev/null &
timeout 540 bash -c "until [ \$(grep -c '^### VERIFICAR fin ' $V) -gt $antes ]; do sleep 20; done"   # repetir hasta ver el fin
```

`verificacion.txt` solo se anexa. Sin Docker, suites completas, E2E ni builds locales; todo PHP y Composer por
`~/bin/carga-segura`. Nunca `pkill -f` ni `CARGA_*`.

**Composer:** siempre `bash $K …` (Composer 2.11.3 con sha256 comprobado y `COMPOSER_AUTH` de muni-graneros; no imprime el
token). Nunca el `composer` del host (2.8.9) ni `-w`/`-W`. Si `K` sale 90/91 o Composer da 401/403/404: `bloqueo.md` y terminar.


## Fuera de alcance

- `bezhansalleh/filament-shield` (queda en `~4.2.0`; su subida a 4.3 rompe permisos y la evalúa Codex), cualquier otra
  versión del lock, `.env*`, `.githooks`, `~/.claude`, el arnés, `CARGA_*`.
- Sin push, PR, merge ni tag (los hace el arquitecto). Sin `--no-verify`, `git add -A`/`git add .`, Docker ni scripts de Composer.
- La suite completa (Pint + Pest con Feature, Playwright) la corre el CI del PR en GitHub: el arquitecto agrega antes de
  `revisar` `bash $S/verificar.sh deps-menores final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/licencias-graneros --sha "$(git -c core.fsmonitor= rev-parse HEAD)" --intervalo 120'` tras el push.

## Cierre de la crítica

Sellado tras 2 rondas de crítica por orden del coordinador muni (dev-9e, 6-dic, por César: «corta y sella si no quedan
objeciones altas»). Se corrigieron las objeciones de las dos rondas con reglas generales (bloqueo ante cualquier
verificación o hook fallido, control de rutas antes del `git add`, rojo protegido contra `vendor/` ausente, versiones
comprobadas en el lock, `--base` comprobado). Quedan aceptadas, sin ser altas: el candado de serie con mínimo reemplaza al de
la referencia exacta del commit (los paquetes son del propio ecosistema y el lock fija la referencia), los cambios de URL en
el lock no se comparan (el `update --lock` solo regenera el hash) y los Feature/Pint/PHPStan los cubre el CI antes de `revisar`.

PLAN_LISTO
