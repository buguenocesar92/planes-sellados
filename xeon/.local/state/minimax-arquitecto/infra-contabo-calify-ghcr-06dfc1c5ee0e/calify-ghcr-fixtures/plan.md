# calify-ghcr-fixtures: los fixtures de secretos de apex-pages-guarda y isla-portal-tunel incluyen el token GHCR de la isla

Base de la revisión: `38a30d33e1250f6bd187a9f21134ef7952988f4e` (la punta de `main` que entró en el merge `9507df8`).
HEAD esperado al empezar: `9507df8` (rama `bugfix/calify-ghcr`, PR Hefesto-spa/infra-contabo#69 contra `main`).
Constructor: MiniMax. Revisa Codex. No es zona sensible para este carril: solo cambian dos tests.

## Diagnóstico

- `e6b8796` agregó a calify, en `group_vars/contabo/vars.yml:175`, `ghcr: {registro: ghcr.io, usuario: buguenocesar92,
  token: GHCR_READ_TOKEN}`. `roles/islas/tasks/validar.yml` («Validar el contrato GHCR», desde la línea 469) exige
  entonces que `islas_secretos.calify.GHCR_READ_TOKEN` exista y no esté vacío.
- `tests/isla-calify.bats:41` ya agrega ese secreto a su fixture. En cambio, las funciones `secretos()` de
  `tests/apex-pages-guarda.bats:32-47` y `tests/isla-portal-tunel.bats:40-55` arman los secretos de relleno solo con
  `secretos_requeridos` y los `secretos_archivos` de cada isla. No incluyen el token del bloque `ghcr`, y la validación
  falla con «Isla calify: secretos_archivos nombra [GHCR_READ_TOKEN], que no están en islas_secretos.calify».
- Rojo reproducido sobre `9507df8` (CI del PR y en local): `tests/apex-pages-guarda.bats` «vars.yml de Contabo: el
  portal en su subdominio…» y `tests/isla-portal-tunel.bats` «etapas: preparación y corte pasan la validación…».

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es agregar un nombre al conjunto de secretos de relleno en dos funciones de test.

## Tarea 1: `secretos()` suma el token del bloque `ghcr`

En **las dos** funciones `secretos()` (`tests/apex-pages-guarda.bats` y `tests/isla-portal-tunel.bats`), justo después del
bucle `for d in i.get('secretos_archivos', {}).values(): nombres |= set(d['archivos'].values())` y antes de
`propios[i['slug']] = …`, con la misma sangría que ese `for`, agregar exactamente:

```python
    if 'ghcr' in i:
        nombres.add(i['ghcr']['token'])
```

Actualizar también el comentario de cada función («# secretos <conf>: …») para que diga que incluye el token del bloque
`ghcr` cuando la isla lo tiene. Nada más cambia.

Verificación:
- Rojo (antes del cambio): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-ghcr-fixtures 1 --rojo '~/bin/carga-segura calify-ghcr-fixtures-t1 -- env PATH=/usr/bin:$PATH bats -f "vars.yml de Contabo: el portal en su subdominio|etapas: preparación y corte pasan la validación" tests/apex-pages-guarda.bats tests/isla-portal-tunel.bats'` → falla.
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-ghcr-fixtures 1 '~/bin/carga-segura calify-ghcr-fixtures-t1 -- env PATH=/usr/bin:$PATH bats -f "vars.yml de Contabo: el portal en su subdominio|etapas: preparación y corte pasan la validación" tests/apex-pages-guarda.bats tests/isla-portal-tunel.bats'` → 0.
- Regresión: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-ghcr-fixtures 1 '~/bin/carga-segura calify-ghcr-fixtures-t1b -- env PATH=/usr/bin:$PATH bats tests/apex-pages-guarda.bats tests/isla-portal-tunel.bats tests/isla-calify.bats tests/islas-ghcr-validar.bats'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "tests: los fixtures de secretos de apex-pages-guarda e isla-portal-tunel incluyen el token GHCR de la isla (calify lo exige desde e6b8796)" -- tests/apex-pages-guarda.bats tests/isla-portal-tunel.bats`

## Verificación final

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-ghcr-fixtures final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count 9507df8..HEAD)" = 1 && test "$(git diff --name-only 9507df8..HEAD | tr "\n" " ")" = "tests/apex-pages-guarda.bats tests/isla-portal-tunel.bats "'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-ghcr-fixtures final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-ghcr-fixtures final 'universal-pattern-detector --with-semgrep .'`

(`universal-pattern-detector` solo mira .php/.ts/.py: aquí analiza 0 archivos, una limitación conocida de la herramienta.
La suite bats completa la corre el CI del PR.)

### Final remoto (solo el arquitecto, tras el push)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-ghcr-fixtures final 'P=69 && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Codex en solo lectura en `minimax/calify-ghcr-fixtures/critica-codex-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de calify-ghcr-fixtures (2026-12-04 12:20, codex exec read-only; excepción Brain 4-dic: agy sin sesión)
>
> 1. `.superpowers/minimax/calify-ghcr-fixtures/plan.md:23-48`: no existe ningún bloque ` ```guion`; `construir-b.py` extraerá cero bloques y abortará en sus líneas 69-70, sin modificar, verificar ni commitear. Además, el rojo debe ejecutarse antes del bloque de código. Corrección exacta: añadir una sección `## Guion del ejecutor (opción B)` con bloques `guion` en este orden: rojo de líneas 38, bloque `fase=codigo` con `rutas=tests/apex-pages-guarda.bats,tests/isla-portal-tunel.bats`, verde/regresión de líneas 39-40, commit de línea 42 y las tres verificaciones finales de líneas 46-48. El bloque remoto de línea 55 debe permanecer fuera de `guion`.
>
> VEREDICTO: OBJECIONES

Respuesta del arquitecto: Objeción 1 no aplica: el prompt de critica-codex.sh asume siempre construir-b.py (opción B), pero este carril no es sensible y por la directiva de César del 4-dic lo construye MiniMax con minimax-construye.sh, que sigue las tareas del plan y no usa bloques guion. El orden rojo → cambio → verde ya está en la Tarea 1. Base 38a30d3.

## Fuera de alcance

- Roles, `group_vars`, `islas/*.yml`, otros tests, el workflow de CI, docs.
- Push, PR, `gh` y el final remoto: los hace el arquitecto. Docker no. No subir `CARGA_MAX`, no usar `--no-verify` ni
  variables `*_OMITIR`. `verificacion.txt` es de solo anexar.

## Datos de cliente: no

PLAN_LISTO
