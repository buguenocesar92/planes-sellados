# Plan: checker canónico de política de workflows en calify-fit-api

- Entidad: Hefesto
- Repo: Hefesto-spa/calify-fit-api
- Rama: `bugfix/politica-workflows`
- Worktree: `/home/cesar/ai-worktrees/calify-fit-api-politica`
- Base: `e1ee927a0d38bc3c9e73983a289b28a1025dbddb` (origin/develop)
- Rama destino del PR: `develop`

## Datos de cliente: no

## Diagnóstico

Checker canónico (`tools/security/check-workflow-policy.sh` de hefesto-scaffold@develop, blob `ed5936f9`, sha256
`dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003`) sobre la base: **0 FALLO**, salida 0
(`Política de workflows OK…`). Los seis workflows (`ci.yml`, `desplegar.yml`, `imagen.yml`, `migrar.yml`,
`preview.yml`, `supply-chain.yml`) ya cumplen: permisos raíz, SHA fijados, timeouts y concurrency.

Lo único que falta:
- `tools/security/check-workflow-policy.sh` del repo (100755, blob `83ca716fcd1b6dc11682dcc9bd6f0fee47ed108a`) es una
  versión anterior y distinta del canónico: le faltan `on_re` (líneas 13-15 del canónico), el patrón `curl[^|]` sin `\n`
  (línea 43) y todo el bloque de timeouts y concurrency (líneas 47-154 del canónico). Por eso el CI del repo hoy no
  exige timeouts ni concurrency aunque los workflows los tengan.
- La política ya corre en CI: job `policy` (`name: Política de workflows`) en `.github/workflows/supply-chain.yml:18-29`,
  que ejecuta `tools/security/check-workflow-policy.sh` DIRECTO (sin `bash`). Se conserva tal cual, así que el archivo
  nuevo debe seguir en modo 100755.
- Sin Xeon ni self-hosted en jobs de CI (`check-workflow-runners.sh` ya lo cubre); los self-hosted de despliegue se
  conservan y no se tocan.
- No hay `uses:` que cambiar ni `timeout-minutes`/`concurrency` que agregar.
- Framework para el test: Pest necesita `vendor/` (no está en el worktree e instalar está prohibido). El repo ya usa bats
  (`tests/githooks/*.bats`), así que el test nuevo es bats en `tests/politica-workflows.bats`. Pest no lo recoge.

## Patrones de diseño (Refactoring Guru)

No amerita: reemplazo de un script por su versión canónica.

## Restricciones del constructor

- El constructor es sonnet headless.
- Sin Docker, red, push, PR, merge, stash, reset, rebase, checkout ni amend.
- Nunca `pkill`: matar solo por PID propio.
- Sin `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `CARGA_MAX_*`, saltar hooks, `core.hooksPath` ni instalar dependencias.
- Solo los archivos listados en el Alcance.
- Commits en español sin atribución a IA (ni `Co-Authored-By` ni menciones a Claude/IA).
- `verificacion.txt` solo lo anexa `verificar.sh`; no se edita a mano.

## Tarea 1: el checker del repo queda byte a byte igual al canónico

### Test primero (Rojo)

Crear `tests/politica-workflows.bats` con este contenido exacto:

```bash
#!/usr/bin/env bats
# Política de workflows (carril Hefesto-spa, 6-dic-2026): el checker del repo es
# byte a byte el canónico de hefesto-scaffold@develop y los workflows lo cumplen.
# supply-chain.yml lo ejecuta directo (sin bash): debe seguir siendo ejecutable.

setup() {
    RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
    CHECKER="$RAIZ/tools/security/check-workflow-policy.sh"
}

@test "el checker de política es idéntico al canónico de hefesto-scaffold@develop" {
    run sha256sum "$CHECKER"
    [ "$status" -eq 0 ]
    [ "${output%% *}" = "dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003" ]
}

@test "el checker es ejecutable y los workflows del repo cumplen la política (salida 0)" {
    [ -x "$CHECKER" ]
    run "$CHECKER" "$RAIZ"
    echo "$output"
    [ "$status" -eq 0 ]
    [[ "$output" == *"Política de workflows OK"* ]]
}
```

Rojo (desde la raíz del worktree):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica 1 --rojo 'bats tests/politica-workflows.bats'`

Salida esperada: 1. Test 1 `not ok` por la aserción del sha256 (el archivo existe, el hash es otro); test 2 `ok`
(la copia vieja ya da 0).

### Implementación

1. `tools/security/check-workflow-policy.sh`: sobrescribir el contenido con el canónico, conservando el modo 100755.
   `cp /tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/politica/checker-scaffold-develop.sh tools/security/check-workflow-policy.sh`
   (`cp` sobre un archivo existente conserva el modo). Si esa copia no existe:
   `git -C /home/cesar/Dev/personal/hefesto-scaffold show ed5936f9e576331c85d65bb20c555164dcbb2b49 > tools/security/check-workflow-policy.sh`.
   Comprobar: `sha256sum` = `dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003`,
   `git hash-object` = `ed5936f9e576331c85d65bb20c555164dcbb2b49`, `test -x` verdadero.

Ningún workflow cambia: con el checker nuevo el repo sigue en 0 FALLO (comprobado en ensayo).

### Verde

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica 1 'bats tests/politica-workflows.bats && tools/security/check-workflow-policy.sh'`

Salida esperada: 0, `1..2` con los dos `ok`, y `Política de workflows OK…`.

### Commit

Mensaje en `/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/msg-calify-fit-api.txt`:

```
ci: el checker de política de workflows queda igual al canónico de hefesto-scaffold

La copia del repo era una versión anterior (sin timeouts ni concurrency).
Se reemplaza byte a byte por la de hefesto-scaffold@develop y un bats
exige ese sha256 y que los workflows sigan cumpliendo.
```

El bats nuevo debe estar en el índice para que `--only` lo acepte:

```
git add -- tests/politica-workflows.bats
git -c core.fsmonitor=false commit --only -F /tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/msg-calify-fit-api.txt -- tools/security/check-workflow-policy.sh tests/politica-workflows.bats
```

### Alcance

Exactamente 2 archivos: `tools/security/check-workflow-policy.sh` (modificado, sigue 100755) y
`tests/politica-workflows.bats` (nuevo). Diff esperado ≈ 136 inserciones, 8 borrados. Ningún `.github/` cambia.

## Verificación final

La corre el arquitecto, desde la raíz del worktree:

1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'command -v bats actionlint gitleaks red-team-fuzzer universal-pattern-detector sha256sum && test -x /home/cesar/bin/carga-segura'`
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'actionlint .github/workflows/*.yml'`
3. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'tools/security/check-workflow-policy.sh . && test "$(sha256sum tools/security/check-workflow-policy.sh | cut -d" " -f1)" = dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003 && git ls-files -s tools/security/check-workflow-policy.sh | grep -q "^100755 ed5936f9e576331c85d65bb20c555164dcbb2b49 "'`
4. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final '/home/cesar/bin/carga-segura calify-fit-api-politica-test -- bats tests/politica-workflows.bats'`
5. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final '/home/cesar/bin/carga-segura calify-fit-api-politica-rtf -- red-team-fuzzer .'`
6. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final '/home/cesar/bin/carga-segura calify-fit-api-politica-upd -- universal-pattern-detector --with-semgrep .'`
7. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'gitleaks git --redact --log-opts="e1ee927a0d38bc3c9e73983a289b28a1025dbddb..HEAD" .'`
8. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'B=e1ee927a0d38bc3c9e73983a289b28a1025dbddb; ! git diff --name-only "$B"..HEAD | grep -vxE "tools/security/check-workflow-policy\.sh|tests/politica-workflows\.bats" && ! git log --format=%B "$B"..HEAD | grep -iE "co-authored-by|claude|anthropic|generated with" && test -z "$(git status --porcelain)"'`

Remoto (tras publicar la rama, lo corre el arquitecto):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/calify-fit-api --intervalo 120'`

## Fuera de alcance

- Código de la app (`app/`, `config/`, `database/`, `routes/`, `resources/`, `tests/` salvo el bats nuevo), Dockerfile,
  `docker-compose*.yml`, `docker/`, `composer.*`, `package*.json` y cualquier cosa fuera de `.github/` y del checker.
- Todos los workflows de `.github/workflows/` (ya cumplen; el job «Política de workflows» de `supply-chain.yml` se
  conserva sin cambios).
- Los demás scripts de `tools/security/` y sus `.test.sh`.

## Estado del ensayo

Rojo (1 not ok por la aserción del sha256), Verde, actionlint 0, checker 0 + sha + modo 100755, test vía `carga-segura`
0, red-team-fuzzer 0 y commit literal: hechos. Sin ensayar: universal-pattern-detector, gitleaks y alcance (cortados
por la pausa).
## Sellado sin crítica

Sellado con `ARQ_CRITICA_PLAN=0` por orden de César (PAUSA del coordinador, 6-dic-2026): no se esperó a la crítica de
copilot/opus. El ensayo quedó incompleto (ver «Estado del ensayo»); lo omitido debe correr en la verificación final.

PLAN_LISTO
