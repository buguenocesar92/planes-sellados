Ya tengo lo necesario: el reflog muestra que la rama nació de origin/develop en 6425e25 y nunca lo volvió a integrar, mientras origin/develop avanzó hasta 303dc29. Paso a redactar el plan.

# Plan: integrar origin/develop en `bugfix/claude-correo-en-log-2026-10-29` y dejar la rama lista para PR

## Diagnóstico

**Estado de la rama (evidencia en los reflogs, no en suposiciones).**

- `.git/HEAD:1` apunta a `refs/heads/bugfix/claude-correo-en-log-2026-10-29`; la rama está en `4bd54a8` (`.git/refs/heads/bugfix/claude-correo-en-log-2026-10-29:1`).
- La rama se creó desde `origin/develop` cuando este valía `6425e25` (`.git/logs/refs/heads/bugfix/claude-correo-en-log-2026-10-29:1`, «branch: Created from origin/develop»). Las 28 entradas siguientes de ese reflog son todas `commit:`; no hay ningún `merge` ni `rebase`. La base de fusión es, por tanto, `6425e25`.
- `origin/develop` avanzó después de esa creación en cuatro fetches: `6425e25 → f5e92ad → a892fea → b50a8c3 → 303dc29` (`.git/logs/refs/remotes/origin/develop:56-59`). El último fetch (`.git/FETCH_HEAD:1`) ya trae `303dc29` para `develop`. **Hay commits que integrar**: `HEAD..origin/develop` no está vacío.
- Las ramas remotas que llegaron en esa ventana (`.git/FETCH_HEAD:7,19,20,31,33`) sugieren qué puede traer develop: `bugfix/strix-pin-20261030`, `fix/strix-gate-rango-20261031`, `bugfix/strix-gate-rango-test-20261031`, `bugfix/claude-symfony-mime-cve`, `hotfix/dockerfile-install-php-extensions-develop`. Es decir: muy probablemente `.githooks/pre-push`, `.githooks/strix-guard.sha256`, `composer.lock`, `Dockerfile` y quizá `CHANGELOG.md`. No se puede confirmar sin `git` (los objetos están comprimidos); la Tarea 1 lo mide.
- `develop` local está en `9f53482` (`.git/refs/heads/develop:1`), atrasado respecto a origin. No se toca: es troncal y está prohibido (`CLAUDE.md:17`).

**Trabajo ajeno sin commitear.** `git status` muestra `M .githooks/strix-guard.sha256`. Su contenido actual es exactamente el hash vigente del escáner más un salto de línea (`.githooks/strix-guard.sha256:1` = `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c`). Como aparece como `M`, el valor en `HEAD` es otro (más viejo). El hook `pre-push` lee ese pin y bloquea el push si no coincide con `sha256sum` del binario (`.githooks/pre-push:85-90`), así que el pin tiene que quedar commiteado con el valor vigente. Esta modificación es la que el objetivo llama «el pin».

**Riesgo de que esa modificación impida el merge.** Si develop también cambió ese archivo respecto a la base, `git merge` se niega («Your local changes … would be overwritten by merge») aunque el contenido coincida. La salida sin stash/reset/checkout es commitear el pin ANTES del merge, que además es el commit que el objetivo exige. Solo es válido si develop trae el mismo valor o no toca el archivo; si develop trae un valor distinto, se escribe `bloqueo.md` y se para (regla 3 del objetivo).

**Lo que la rama aporta y debe sobrevivir al merge** (es el «tope de recuperación y sus tests»):

- `app/Filament/Pages/Auth/SolicitarRecuperacion.php` (tope por cuenta, candado, Timebox, fallo neutro; líneas 70-302).
- `tests/Feature/TopePorCuentaEnRecuperacionTest.php` completo (600 líneas, 20 `it(...)`).
- `config/auth.php` **parcial a propósito**: solo declara `'timebox_duration' => 800_000` (`config/auth.php:31`) y hereda el resto del framework; el test `tests/Feature/TopePorCuentaEnRecuperacionTest.php:338-351` comprueba que la fusión con los valores de fábrica funciona. El slug `tope-endurecer-2026-11-01` dejó un `bloqueo.md` sobre este archivo parcial: **no se corrige aquí**.
- `CHANGELOG.md:79-119`, sección `### Seguridad` con dos viñetas (tope por cuenta; reloj común/huella canónica/fallos saneados).
- `app/Notifications/Channels/CorreoDeRecuperacion.php`, `app/Exceptions/Recuperacion/TransporteDeCorreoFallido.php`, `app/Support/Seguridad/HuellaDeCuenta.php`, `app/Listeners/RegistrarAcceso.php`, la migración `2026_10_29_120000_seudonimizar_correos_del_registro_de_accesos.php`.

**Hooks que condicionan los commits.** `core.hooksPath = .githooks` (`.git/config:6`). `pre-commit` bloquea commits en `main|master|develop` y archivos sensibles (`.githooks/pre-commit:8-12,25-30`); `commit-msg` rechaza `Co-Authored-By: Claude` y `noreply@anthropic.com` (`.githooks/commit-msg:16`); `post-commit` lanza un escaneo no bloqueante en segundo plano (`.githooks/post-commit:50-63`). Nunca `--no-verify`.

**Verificación real de este repo.** La suite corre dentro del contenedor: `make test` ejecuta `docker compose exec $(DC_EXEC_FLAGS) -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest` (`Makefile:66-67`); sin TTY hay que pasar `DC_EXEC_FLAGS=-T` (`Makefile:9-12`). PHPStan es nivel 8 sobre `app` y `tools` (`phpstan.neon:5,19-21`); CI lo corre como `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` (`.github/workflows/ci.yml:135-136`) y Pint como `./vendor/bin/pint --test` (`ci.yml:132-133`). Para medir la línea base de `origin/develop` sin tocar el checkout existe `tools/dev/test-aislado.sh <nombre>`, que corre la suite de un worktree con base de datos propia (`tools/dev/test-aislado.sh:2-31`).

**Dónde van los registros del slug.** `bloqueo.md`, `reporte.md` y los logs van en `/home/cesar/.local/state/minimax-arquitecto/dispositivos-graneros-e2f7a7e8d787/integrar-final-2026-11-01/` (donde ya están `archivos.txt` y `error.tmp`). Nunca dentro del repo.

## Patrones de diseño (Refactoring Guru)

**No**. La tarea es una integración de ramas y un pin de hash: no introduce ni reorganiza código, así que no hay estructura que un patrón pueda mejorar.

## Tarea 1: Verificación previa y medición de la divergencia (sin cambios)

**Archivos**: ninguno se modifica. Se escribe solo `…/integrar-final-2026-11-01/divergencia.log`.

**Qué hacer**, desde `/home/cesar/Dev/muni/dispositivos-graneros`, en este orden (protocolo `CLAUDE.md:3-12`):

```bash
cd /home/cesar/Dev/muni/dispositivos-graneros
SLUG=/home/cesar/.local/state/minimax-arquitecto/dispositivos-graneros-e2f7a7e8d787/integrar-final-2026-11-01
sesion estado . || echo "sesion no instalado"
git status --porcelain=v1 --branch
git branch --show-current
git worktree list
git fetch origin
{
  echo "origin/develop=$(git rev-parse origin/develop)"
  echo "HEAD=$(git rev-parse HEAD)"
  echo "base=$(git merge-base HEAD origin/develop)"
  git merge-base --is-ancestor origin/develop HEAD && echo "develop_ya_integrado=si" || echo "develop_ya_integrado=no"
  echo "--- commits que trae develop ---"; git log --oneline --no-decorate HEAD..origin/develop
  echo "--- archivos que trae develop ---"; git diff --stat HEAD...origin/develop
  echo "--- conflictos previstos ---"; git merge-tree --write-tree --name-only HEAD origin/develop; echo "merge_tree_rc=$?"
  echo "--- pin ---"
  echo "pin_trabajo=$(tr -d '[:space:]' < .githooks/strix-guard.sha256)"
  echo "pin_HEAD=$(git show HEAD:.githooks/strix-guard.sha256 | tr -d '[:space:]')"
  echo "pin_develop=$(git show origin/develop:.githooks/strix-guard.sha256 2>/dev/null | tr -d '[:space:]')"
  echo "pin_binario=$(sha256sum "${STRIX_GUARD_BIN:-$HOME/Dev/scripts/strix-guard/strix-guard}" 2>/dev/null | cut -d' ' -f1)"
} | tee "$SLUG/divergencia.log"
```

**Reglas de parada**:

- `git branch --show-current` debe imprimir exactamente `bugfix/claude-correo-en-log-2026-10-29`. Si no, detente y escribe `bloqueo.md` (no hagas checkout).
- `git status --porcelain=v1` debe listar únicamente ` M .githooks/strix-guard.sha256`. Cualquier otra línea es trabajo ajeno: no lo toques; si alguno de esos archivos aparece también en «archivos que trae develop», escribe `bloqueo.md` con la lista y detente.
- `merge_tree_rc` 0 = sin conflictos; 1 = con conflictos (la lista impresa son los archivos en conflicto). Otro valor: `git` viejo; en ese caso usa `git merge-tree $(git merge-base HEAD origin/develop) HEAD origin/develop | grep -E '^(changed in both|added in both)' -A3` y anótalo.

**Criterios de aceptación**: `divergencia.log` existe, contiene las cuatro claves `pin_*`, y `develop_ya_integrado=no` (si dijera `si`, salta la Tarea 3 y documenta en `reporte.md` por qué no hay merge; el pin de la Tarea 2 sigue siendo el commit real).

## Tarea 2: Commit del pin del escáner (antes del merge)

**Archivo a modificar/commitear**: `.githooks/strix-guard.sha256` (ya modificado en el árbol; no se edita su contenido).

**Decisión, con los valores de `divergencia.log`** (H = `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c`):

| Caso | Condición | Acción |
|---|---|---|
| A | `pin_trabajo == H` y (`pin_develop == H` o `pin_develop == pin_HEAD` o `pin_develop` vacío) | Commitear el pin tal cual (abajo). |
| B | `pin_trabajo == H` y `pin_develop` distinto de H y de `pin_HEAD` | Escribir `bloqueo.md` y detenerse (develop trae otro pin; no se pisa ni se decide aquí). |
| C | `pin_trabajo != H` | Escribir `bloqueo.md` y detenerse (la modificación ajena no es el hash vigente; no se pisa). |

Si `pin_binario` no está vacío y es distinto de H, no bloquea pero se anota en `reporte.md` («el escáner instalado no coincide con el hash vigente declarado; el push lo bloqueará hasta actualizar el binario»).

**Contenido de `bloqueo.md`** (casos B o C), exactamente estas secciones: `# Bloqueo integrar-final-2026-11-01`, `## Motivo` (una frase con el caso), `## Evidencia` (las cuatro líneas `pin_*` copiadas), `## Qué NO se hizo` («ningún stash, reset, checkout ni commit»).

**Commit (caso A)**:

```bash
cd /home/cesar/Dev/muni/dispositivos-graneros
git add -- .githooks/strix-guard.sha256
git diff --cached --name-only            # debe imprimir SOLO .githooks/strix-guard.sha256
git commit --only -- .githooks/strix-guard.sha256 -m "chore(hooks): fija el pin de strix-guard al hash vigente del escáner"
```

**Test (shell, TDD: debe fallar antes del commit y pasar después)**:

```bash
cd /home/cesar/Dev/muni/dispositivos-graneros
H=da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c
test "$(git show HEAD:.githooks/strix-guard.sha256 | tr -d '[:space:]')" = "$H" \
  && test "$(git show HEAD:.githooks/strix-guard.sha256 | wc -l)" -eq 1 \
  && test -z "$(git status --porcelain=v1 -- .githooks/strix-guard.sha256)" \
  && echo PIN_OK || echo PIN_FALLA
```

**Salida esperada**: `PIN_FALLA` antes del commit; `PIN_OK` después. `git log -1 --format=%B` no contiene `Co-Authored-By` ni `anthropic`.

**Criterios de aceptación**: un commit nuevo cuyo único archivo es `.githooks/strix-guard.sha256`; el árbol queda limpio (`git status --porcelain=v1` vacío); `git log -1 --stat` muestra `1 file changed`.

## Tarea 3: Merge de origin/develop con commit de fusión

**Archivos**: los que `git` marque en conflicto. No se crea ninguno nuevo.

**Comandos**:

```bash
cd /home/cesar/Dev/muni/dispositivos-graneros
test -z "$(git status --porcelain=v1)" || { echo "árbol sucio: no mergear"; exit 1; }
git merge --no-ff --no-commit origin/develop; echo "merge_rc=$?"
git status --porcelain=v1 | tee "$SLUG/merge-estado.log"
```

`merge_rc=0` significa sin conflictos: pasa directo al bloque «Revisión del índice». Si hay conflictos (`UU`, `AA`, `DU`, `UD` en `merge-estado.log`), resolver cada archivo con estas reglas; abrir el archivo, buscar `<<<<<<<`, y dejar el resultado sin marcadores:

1. **`tests/Feature/TopePorCuentaEnRecuperacionTest.php`**: conservar la versión de la rama (`HEAD`) íntegra, los 20 `it(...)`. Si develop trae algún `it('…')` cuyo título no existe en la rama, añadirlo al final del archivo sin alterar los existentes. Ningún `->skip`, ningún `expect` debilitado.
2. **`app/Filament/Pages/Auth/SolicitarRecuperacion.php`, `app/Notifications/Channels/CorreoDeRecuperacion.php`, `app/Exceptions/Recuperacion/TransporteDeCorreoFallido.php`, `app/Support/Seguridad/HuellaDeCuenta.php`, `app/Listeners/RegistrarAcceso.php`, `app/Filament/Pages/Auth/Ingresar.php`**: prevalece `HEAD`; se incorporan de develop solo líneas que no toquen el tope, el candado, el Timebox ni `registrarFalloNeutro` (por ejemplo un `use` nuevo o un método ajeno). Si develop reescribe esos métodos, prevalece `HEAD` y se anota en `reporte.md` qué se descartó.
3. **`config/auth.php`**: prevalece `HEAD` (archivo parcial con solo `timebox_duration`). No se vuelve a un `auth.php` completo. Si develop añade una clave que NO existe en el `config/auth.php` de fábrica del framework (`vendor/laravel/framework/config/auth.php`), se añade esa clave con el valor de develop debajo de `'timebox_duration' => 800_000,`; en caso contrario, se descarta y se anota.
4. **`CHANGELOG.md`**: conservar las dos viñetas de `### Seguridad` de la rama (`CHANGELOG.md:81-119`) y además todas las viñetas que trae develop, cada una en su sección. Si develop también tiene `### Seguridad` bajo `## Sin publicar`, una sola sección con las viñetas de develop primero y las de la rama después. Sin duplicar encabezados.
5. **`.githooks/strix-guard.sha256`**: contenido = H más salto de línea (ya resuelto por la Tarea 2; si aun así conflictúa, `git checkout --ours -- .githooks/strix-guard.sha256` es aceptable porque es un archivo en conflicto dentro del merge, no trabajo ajeno sin commitear).
6. **`.githooks/pre-push`, `Dockerfile`, `composer.lock`, `composer.json`, `.github/workflows/*.yml`**: la rama no los cambió; si aparecen en conflicto es porque el merge-base difiere de lo previsto: prevalece develop (`git checkout --theirs -- <archivo>`), y se anota.
7. **Cualquier otro archivo**: conservar ambas intenciones línea a línea; si no es posible decidir con el código, escribir `bloqueo.md` con el fragmento en conflicto y `git merge --abort` (abortar un merge propio no es tocar trabajo ajeno: el árbol estaba limpio al empezar).

Tras resolver cada archivo: `grep -n '^\(<<<<<<<\|=======\|>>>>>>>\)' <archivo>` debe no imprimir nada, y luego `git add -- <archivo>`.

**Revisión del índice completo (obligatoria antes de commitear)**:

```bash
git status --porcelain=v1                 # ninguna línea con U, ninguna '??' nueva
git diff --cached --stat | tee "$SLUG/merge-indice.log"
git diff --cached -- config/auth.php tests/Feature/TopePorCuentaEnRecuperacionTest.php app/Filament/Pages/Auth/SolicitarRecuperacion.php
```

El último diff debe estar vacío o contener solo adiciones provenientes de develop (nunca líneas `-` sobre el tope, el candado, el Timebox o los `it(...)`).

**Commit** (sin `--only`: git lo rechaza durante una fusión):

```bash
git commit -m "chore(integracion): integra origin/develop en la rama del tope de recuperación de contraseña"
```

**Test de la tarea**:

```bash
cd /home/cesar/Dev/muni/dispositivos-graneros
git merge-base --is-ancestor origin/develop HEAD && echo DEVELOP_INTEGRADO || echo DEVELOP_NO_INTEGRADO
test "$(git rev-list --parents -n1 HEAD | wc -w)" -eq 3 && echo ES_MERGE || echo NO_ES_MERGE
test -z "$(git status --porcelain=v1)" && echo ARBOL_LIMPIO || echo ARBOL_SUCIO
grep -c "it('" tests/Feature/TopePorCuentaEnRecuperacionTest.php
grep -n "'timebox_duration' => 800_000" config/auth.php
```

**Salida esperada**: `DEVELOP_INTEGRADO`, `ES_MERGE`, `ARBOL_LIMPIO`; el conteo de `it('` es mayor o igual que el que tenía el archivo antes del merge (medirlo antes con el mismo `grep -c` y anotarlo); la última línea imprime `31:    'timebox_duration' => 800_000,`.

**Criterios de aceptación**: HEAD es un commit con dos padres, el segundo igual a `git rev-parse origin/develop`; mensaje en español con tipo `chore(integracion):`; ningún marcador de conflicto en el árbol (`git grep -n '^<<<<<<< ' -- . ':!vendor'` vacío); no se hizo `--no-verify`, `stash`, `reset` ni `checkout` de rama.

## Tarea 4: Suite completa, PHPStan 8 y Pint, con resultado registrado

**Archivos**: se escribe `…/integrar-final-2026-11-01/reporte.md` y los logs del slug. Solo se modifica código del repo si un fallo lo causó la integración (regla abajo).

**Preparación** (solo si el merge cambió dependencias):

```bash
cd /home/cesar/Dev/muni/dispositivos-graneros
docker compose ps --format '{{.Name}} {{.Status}}' | grep dispositivos-graneros-app-frankenphp || { echo "stack abajo: make up"; exit 1; }
git diff --name-only HEAD~1 HEAD -- composer.lock | grep -q composer.lock \
  && docker compose exec -T app composer install --no-interaction --prefer-dist --no-progress
```

**Comandos de verificación** (cada uno envuelto con `verificar.sh`, la herramienta del orquestador que registra el resultado real; si `verificar.sh` no está en el PATH, ejecutar el comando con `2>&1 | tee "$SLUG/<nombre>.log"` y decirlo en `reporte.md`):

```bash
make test DC_EXEC_FLAGS=-T                                   2>&1 | tee "$SLUG/pest.log"
docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress 2>&1 | tee "$SLUG/phpstan.log"
docker compose exec -T app ./vendor/bin/pint --test          2>&1 | tee "$SLUG/pint.log"
```

**Salida esperada**:

- Pest: la línea final `Tests:` contiene solo `passed` (y eventualmente `skipped`), ninguna palabra `failed`; código de salida 0 (`echo ${PIPESTATUS[0]}`).
- PHPStan: `[OK] No errors`.
- Pint: `PASS` y código 0.

**Si algo falla**, clasificar cada test rojo:

1. Medir la línea base en `origin/develop` sin tocar el checkout:
   ```bash
   WT=/tmp/ai-worktrees/dispositivos-graneros-base-develop-$$
   git worktree add --detach "$WT" origin/develop
   ( cd "$WT" && tools/dev/test-aislado.sh base_develop --filter='<NombreDelTestRojo>' ) 2>&1 | tee "$SLUG/base-develop.log"
   git worktree remove "$WT"
   ```
2. Si también falla en la línea base: es preexistente; se documenta en `reporte.md` con el nombre del test, el extracto del error y la ruta de `base-develop.log`. No se toca el test.
3. Si solo falla tras el merge: lo causó la integración. Se corrige en el código de producción o en la resolución del conflicto (nunca aflojando el `expect`), y se commitea aparte con `git commit --only -- <archivos> -m "fix(<ambito>): <qué se corrigió tras integrar develop>"`. Luego se repiten los tres comandos.

**Contenido de `reporte.md`**: `# Reporte integrar-final-2026-11-01`; `## Commits producidos` (salida de `git log --oneline --no-decorate origin/develop..HEAD | head -5`); `## Verificación` (tabla comando / código de salida / archivo de log); `## Fallos preexistentes en origin/develop` (o «ninguno»); `## Notas` (pin del binario, claves descartadas en conflictos, si `verificar.sh` no estaba disponible).

**Criterios de aceptación**: los tres comandos terminaron con código 0, o cada fallo restante está probado como preexistente en `base-develop.log`; `reporte.md` existe; `git status --porcelain=v1` vacío; no se añadió `->skip`, `markTestSkipped` ni se borró ningún `it(` en la suite.

## Fuera de alcance

- Rehacer o cambiar el comportamiento del tope de recuperación, el candado, el Timebox o la huella.
- Corregir el `config/auth.php` parcial (bloqueo del slug `tope-endurecer-2026-11-01`): se conserva tal cual.
- Editar `bloqueo.md` o archivos de plan de otros slugs; solo se escribe dentro de `integrar-final-2026-11-01/`.
- `git push`, abrir el PR, merge a `main` o a `develop`, tocar la rama local `develop`.
- Tocar `.env`, `docker/redis/*.acl`, `auth.json` o cualquier archivo de credenciales; leerlos tampoco.
- Actualizar el binario del escáner (`~/Dev/scripts/strix-guard/strix-guard`) o los hooks.
- Cualquier `stash`, `reset`, `checkout` de rama, `--no-verify`, `--force`, o borrado de worktrees ajenos (`git worktree remove` solo sobre el que crea la Tarea 4).
- Playwright, generación de manuales y `test-all.sh`: la verificación pedida es Pest + PHPStan + Pint.

PLAN_LISTO
