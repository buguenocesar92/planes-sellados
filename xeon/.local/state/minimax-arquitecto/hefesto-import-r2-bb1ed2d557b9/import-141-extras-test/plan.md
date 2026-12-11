# Plan `import-141-extras-test` — el candado del importador sigue esperando `--all-extras` (CI rojo de #141)

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-import-r2`, rama `feature/scaffold-import-fixture-r2`. Base del sellado: el último commit de
este plan, descendiente de 44fbf864 (merge de develop aprobado en `import-141-develop-r5`, ya empujado a
`feature/scaffold-import`). Dueño: dev-cf. Fuera de zona sensible
(un test de configuración de CI).

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`).

Constructor: Codex (regla de Brain del 4-dic: la verificación pasa por `carga-segura`, así que no construye MiniMax),
en la opción B: Codex solo edita, y un script determinista corre los `verificar.sh` literales y commitea. Revisa
Gemini; si no hay, Codex con confirmación de otra casa.

## Datos de cliente: no

## Crítica del plan

agy sin sesión, 4-dic: Gemini, Copilot y DeepSeek no disponibles. Crítica de Codex registrada en
`critica-codex.txt` (veredicto literal: `CRITICA: OBJECIONES`). Incorporadas: (1) la base es el commit del plan (descendiente de 44fbf864), no 44fbf864;
(5) se agrega `vendor/bin/pint --dirty --format agent` antes del commit (`AGENTS.md:153`); (6) se declara que PHPStan
no analiza `tests/` (lo excluye `phpstan.neon`): queda como control de no regresión del repo, y el cambio lo prueban
Pest y Pint. Las objeciones 2, 3, 4 y 7 confirman el plan. Se sella con `ARQ_CRITICA_PLAN=0` por esta excepción.

## Diagnóstico

El CI del PR #141 sobre 44fbf864 (run 47281471463, job «Pint + Pest») da 1 fallo:
`Tests\Generador\ImportadorNoViajaAProyectosTest > it el workflow de data-py instala los extras para probar el importador`.

- `tests/Generador/ImportadorNoViajaAProyectosTest.php:55-57` exige que `.github/workflows/data-py.yml` contenga
  `uv sync --locked --all-extras`.
- El merge de develop (plan `import-141-develop-r5`) cambió ese paso a
  `uv sync --locked --extra requerimientos --extra importer` (`.github/workflows/data-py.yml:68`), por decisión del
  plan: los extras quedan declarados de forma explícita.
- El diagnóstico de ese plan solo encontró la aserción de `tests/Generador/CiDelNucleoTest.php:199` y no buscó la
  misma cadena en el resto del repo. `git grep -e '--all-extras'` hoy solo la encuentra en
  `ImportadorNoViajaAProyectosTest.php:56`; `data-py/README.md:441` y `tools/dev/integracion-nucleo.sh:189` no
  prueban el workflow y quedan fuera.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es actualizar una cadena esperada en un test.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. Prohibido leer el entorno, los `.env` o
  credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.githooks/` ni la skill.
- Pest con `--fail-on-incomplete --fail-on-skipped` y `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`.

## Hooks omitidos

Ninguno.

## Tarea 1 — La aserción espera la orden explícita

**Pasos**
1. Rojo (antes de editar):
   `bash "$S/verificar.sh" import-141-extras-test 1 --rojo '~/bin/carga-segura i141-extras -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ImportadorNoViajaAProyectosTest.php'`
   → falla (exit 1 del comando), por el caso del workflow.
2. En `tests/Generador/ImportadorNoViajaAProyectosTest.php:56`, cambiar SOLO la cadena esperada
   `'uv sync --locked --all-extras'` por `'uv sync --locked --extra requerimientos --extra importer'`. Nada más
   cambia en el archivo (el nombre del caso se queda igual). Después, `vendor/bin/pint --dirty --format agent` (no debe
   cambiar nada más que ese archivo).
3. Verdes, cada uno con `1` y después con `final`, en este orden:
   - `~/bin/carga-segura i141-extras -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ImportadorNoViajaAProyectosTest.php tests/Generador/CiDelNucleoTest.php`
   - `test "$(git diff HEAD~1 HEAD --numstat -- tests/Generador/ImportadorNoViajaAProyectosTest.php)" = "$(printf "1\t1\ttests/Generador/ImportadorNoViajaAProyectosTest.php")" && test "$(git diff HEAD~1 HEAD --name-only)" = tests/Generador/ImportadorNoViajaAProyectosTest.php`
   - `! git grep -n -e "--all-extras" -- tests .github`
   - `./vendor/bin/pint --test tests/Generador/ImportadorNoViajaAProyectosTest.php`
   - `~/bin/carga-segura i141-extras-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
     (no regresión del repo: `phpstan.neon` excluye `tests/`, así que no analiza el archivo cambiado)
4. Commit (después del paso 2 y antes de los verdes, porque el segundo verde mira `HEAD~1..HEAD`):
   `git -c core.fsmonitor=false commit -m "test(importador): el candado del workflow espera los extras explícitos que dejó el merge de develop" --only -- tests/Generador/ImportadorNoViajaAProyectosTest.php`

**Criterios de aceptación**
- Un solo commit de código sobre el commit de este plan (hijo de 44fbf864), que cambia una sola línea de `ImportadorNoViajaAProyectosTest.php`.
- `verificacion.txt` lo escribió solo `verificar.sh`: el rojo y los 5 verdes, cada uno con `1` y con `final`, todos con
  `exit=0` salvo el rojo.

## Final remoto (lo corre el arquitecto después del push)

PR #141. Antes:
`test "$(gh pr view 141 -R Hefesto-spa/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)"`.
Después:

```bash
gh pr checks 141 -R Hefesto-spa/hefesto-scaffold && for j in "Pint + Pest" "Tests, tipos y seguridad del motor de datos" "Secretos (gitleaks)" "Proyecto generado (mariadb, stan + test)" "Proyecto generado (postgres, stan + test)" "Proyecto generado con los tres flags, de punta a punta" "Paridad Rust/Wasm, Python y PHP" "Política de workflows" "Trivy (vulnerabilidades)"; do test "$(gh pr checks 141 -R Hefesto-spa/hefesto-scaffold --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done
```

Se aceptan en `skipping` solo «Firma Cosign keyless» y «Provenance y attestation SBOM», que corren únicamente con push a
`main`. Además, en el log de «Pint + Pest», `ModulosPortablesTest` tiene que aparecer ejecutado y en verde (condición de
dev-8e).

## Fuera de alcance

- `data-py/README.md:441` (documentación de requerimientos) y `tools/dev/integracion-nucleo.sh:189`.
- Cualquier otro cambio del importador o del workflow.

PLAN_LISTO
