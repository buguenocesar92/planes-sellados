# Plan: job agregador «CI listo» en hefesto-laravel-shared

Repo: hefesto-laravel-shared. Worktree: `/home/cesar/ai-worktrees/hefesto-laravel-shared-ci-listo`. Rama: `feature/claude-ci-listo`, que sale de `origin/develop`.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Datos de cliente: no

## Diagnóstico

El ruleset de la org 28886390 («CI listo obligatorio (org)») exige el check «CI listo» en verde para entrar a `main` o `develop` en los repos que lo tienen. `hefesto-laravel-shared` todavía **no** está en ese ruleset: figura en la lista de repos sin «CI listo» de `~/Dev/reports/personal/rulesets/ci-listo-repos.md:98`. Este cambio lo prepara para que dev-b6 y Brain lo sumen al ruleset. Hoy su `.github/workflows/ci.yml` tiene tres jobs y ninguno se llama «CI listo»:

- `test`, en `ci.yml:13` («Pint + PHPStan + Pest»);
- `test-mariadb`, en `ci.yml:43` («Pest sobre MariaDB»);
- `test-pgsql`, en `ci.yml:104` («Pest sobre PostgreSQL»).

Contexto exacto que exige el ruleset: no se puede leer con la cuenta de esta sesión, porque `gh api orgs/Hefesto-spa/rulesets/28886390` da 404 por falta de `admin:org`. Hay evidencia indirecta: en `hefesto-laravel-ui`, que está en el ruleset, el PR #19 se fusionó con un check de nombre `CI listo`, workflow `CI` y conclusión `SUCCESS` (`gh pr view 19 --json statusCheckRollup`). El `name` del job es entonces el contexto que se exige. `hefesto-laravel-ui` ya resolvió esto con el job `ci-listo` de `ci.yml` en su `origin/develop`. El constructor no necesita abrirlo: el bloque completo está abajo: `if: always()`, `needs` con todos los jobs y una falla si alguno terminó en algo distinto de `success` o `skipped`.

## Decisión

Todos los comandos se ejecutan desde la raíz del worktree (`/home/cesar/ai-worktrees/hefesto-laravel-shared-ci-listo`). El bloque se inserta después de la última línea de `ci.yml` (hoy la 151, dentro del `run: |` de `test-pgsql`): primero una línea en blanco y luego el bloque, con sangría de 2 espacios al nivel de `test-pgsql:`. Si después de insertarlo `check.py` da FALLA 1 o FALLA 4, revisar que `ci-listo:` quede exactamente en la columna 3, al mismo nivel que `test-pgsql:` (`ci.yml:104`). Es el job siguiente, copiado del de ui con `needs` ajustado a los tres jobs de shared. Es el único cambio de código:

```yaml
  # Check único que exige el ruleset de la org: agrega el resultado de todos los
  # jobs de CI. Si se agrega un job nuevo, hay que sumarlo a needs.
  ci-listo:
    name: CI listo
    if: always()
    needs: [test, test-mariadb, test-pgsql]
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    permissions: {}
    steps:
      - name: Todos los jobs de CI terminaron en success o skipped
        env:
          RESULTADOS: ${{ join(needs.*.result, ' ') }}
        run: |
          for r in $RESULTADOS; do
            case "$r" in
              success|skipped) ;;
              *) echo "::error::un job de CI terminó en $r"; exit 1 ;;
            esac
          done
```

`failure` y `cancelled` caen en `*)`, así que el job falla. Además se agrega en `CHANGELOG.md`, bajo `## [Sin publicar]`, una sección `### Cambiado` con esta línea:

`- CI: job agregador «CI listo», que exige el ruleset de la organización; falla si algún job de CI termina en failure o cancelled.`

## Patrones de diseño (Refactoring Guru)

No aplica: es configuración de CI, sin código de dominio. Ningún patrón documentado mejora un job agregador de YAML.

## Tarea 1: job «CI listo»

Criterios de aceptación:

1. `ci.yml` es YAML válido y tiene el job `ci-listo` con `name: CI listo`, `if: always()` y `permissions: {}`.
2. El `needs` de `ci-listo` es exactamente el conjunto de los otros jobs del archivo. Si sobra o falta alguno, el criterio falla.
3. El paso deja pasar solo `success` y `skipped`, y falla con cualquier otro valor.
4. Los otros tres jobs quedan idénticos byte a byte. El diff de `ci.yml` contra `origin/develop` solo agrega líneas.
5. `CHANGELOG.md` trae la línea de la Decisión bajo `## [Sin publicar]`.

Verificación (rojo antes del cambio, verde después). Con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`:

- Rojo: `bash $S/verificar.sh shared-ci-listo 1 --rojo 'o=$(python3 .superpowers/minimax/shared-ci-listo/check.py 2>&1); echo "$o"; test "$o" != "FALLA 1: no hay job ci-listo"'`. Este comando sale 1 solo si el rojo se debe a la razón correcta. Si sale 0, porque `check.py` falló por otra cosa (PyYAML ausente, falta `origin/develop`), el constructor escribe `bloqueo.md` con esa salida y PARA.
- Verde: `bash $S/verificar.sh shared-ci-listo 1 'git rev-parse --verify -q origin/develop >/dev/null && python3 .superpowers/minimax/shared-ci-listo/check.py'`

`check.py` ya existe en la misma carpeta y no se edita: es del arquitecto y no se commitea. Resuelve sus rutas desde su propia ubicación y sale 0, o con un mensaje `FALLA N` del criterio que no se cumple.
- **Criterios 1 a 3:** usa PyYAML. Compara el `env` exacto y **ejecuta** con bash el script del paso en 8 combinaciones. `success skipped`, la vacía y `success success success` deben salir 0. `failure`, `cancelled`, `success cancelled`, `skipped failure` y `success success cancelled` deben salir distinto de 0.
- **Criterio 4:** exige que `git diff --numstat` contra la base dé 0 líneas borradas y más de 0 agregadas, de modo que no se toca ningún comentario ni ninguna comilla. Además compara semánticamente cada job previo y las claves de nivel superior contra `ci.yml` en `git merge-base HEAD origin/develop`. Esa base queda fija aunque develop avance. Si un job previo gana o pierde un paso, falla.
- **Criterio 5:** exige que la línea del CHANGELOG esté bajo `### Cambiado`, dentro de `## [Sin publicar]`.

Commit: `git -c core.fsmonitor=false commit -m "ci: job agregador «CI listo» que exige el ruleset de la org" --only -- .github/workflows/ci.yml CHANGELOG.md`

## Verificación final

- `bash $S/verificar.sh shared-ci-listo final 'timeout 120 taskset -c 0-3 "$HOME/.local/bin/actionlint" -no-color .github/workflows/ci.yml'` debe salir 0. El arquitecto lo comprobó: el `ci.yml` de la base con el bloque de este plan agregado pasa actionlint con salida 0, así que no hay errores previos. Un error de actionlint, entonces, está en el bloque nuevo y se corrige solo ahí.
- La CI remota del PR la verifica el arquitecto con `ci-github.sh`, y además que `gh pr checks` muestre «CI listo» en verde.
- Pasos del arquitecto, no del constructor:
  - Cuando Brain sume el repo al ruleset 28886390, el arquitecto comprueba en el primer PR posterior que «CI listo» figura como *required* en `gh pr checks`.
  - Riesgo declarado: si el ruleset usa merge queue, `ci.yml` necesitaría el disparador `merge_group`, que hoy no tiene (`ci.yml:2-6`). Este plan no lo agrega; se haría en un carril aparte, solo si Brain confirma que hay merge queue. El constructor no empuja ni abre el PR.

## Fuera de alcance

- Cambiar los jobs existentes, las versiones de las acciones o los runners.
- Tocar el ruleset (lo hace Brain) o cualquier otro workflow.
- Push, PR y merge: los hace el arquitecto o dev-8e.

PLAN_LISTO
