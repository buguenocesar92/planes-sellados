# Plan `ci-locale-paso`: el locale UTF-8 solo en el paso de lint, no en todo el job

Repo: `/home/cesar/ai-worktrees/hefesto-bundle-ci-locale-sc2329` (rama `bugfix/ci-locale-y-sc2329`, HEAD 5eefe79,
encima de los dos commits del plan `ci-locale-sc2329`). Rutas relativas a ese worktree.

## Diagnóstico

El commit 5eefe79 puso `LANG`/`LC_ALL: C.UTF-8` a nivel de job en `.github/workflows/ci.yml:15-18`. El cierre local
mostró que eso rompe bats con nombres de test no ASCII (bats 1.13.0 local):

- `LANG=C.UTF-8 LC_ALL=C.UTF-8 bats tests/bootstrap/marca.bats` → 4 líneas `bats: unknown test name $'test_marca-3a_…\303…'`.
- Con `es_CL.UTF-8` → igual (4). Con `LANG=C LC_ALL=C` → 0. Con `en_US.UTF-8` → 0.
- `make test` completo con C.UTF-8: rc=2 y 307 `unknown test name`. `make lint ESTRICTO=1` con C.UTF-8: rc=0.

El runner que dejó verde `main` corría sin locale UTF-8 (por eso shellcheck reventaba al citar «→», y bats andaba).
Lo que necesita UTF-8 es solo shellcheck, y solo cuando imprime un aviso. Con SC2329 ya resuelto (commit 9f7da11)
`make lint` no imprime avisos. Decisión: el `env` pasa del job al paso «Lint» (`ci.yml:53-54`), y el paso de bats
queda con el locale del runner, como cuando estaba verde.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es mover un bloque `env` de YAML; no hay comportamiento que encapsular.

## Tarea 1: `env` de locale en el paso de lint, no en el job

**Archivos:** `.github/workflows/ci.yml`, `tests/estaticos/makefile.bats`.

### Test

En `tests/estaticos/makefile.bats`, **reemplazar** el test `"CI: el job de pruebas corre con LANG y LC_ALL en C.UTF-8"`
por este (el test de shellcheck con «→» no cambia):

```bash
@test "CI: solo el paso de lint corre con LANG y LC_ALL en C.UTF-8 (bats queda con el locale del runner)" {
  run python3 -c '
import sys, yaml
j = yaml.safe_load(open(sys.argv[1]))["jobs"]["pruebas"]
if j.get("env"):
    sys.exit("env a nivel de job: rompe bats con nombres no ASCII")
lint = [s for s in j["steps"] if "make lint" in (s.get("run") or "")]
if len(lint) != 1:
    sys.exit("se esperaba un único paso con make lint")
e = lint[0].get("env") or {}
if e.get("LANG") != "C.UTF-8" or e.get("LC_ALL") != "C.UTF-8":
    sys.exit("falta env LANG/LC_ALL=C.UTF-8 en el paso de lint")
bats = [s for s in j["steps"] if (s.get("run") or "").startswith("bats ")]
if len(bats) != 1 or bats[0].get("env"):
    sys.exit("el paso de bats no debe fijar locale")
' "$RAIZ/.github/workflows/ci.yml"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}
```

Rojo esperado antes del cambio: `not ok … CI: solo el paso de lint…` con `env a nivel de job: rompe bats con nombres no ASCII`.

### Cambio

En `.github/workflows/ci.yml`: borrar las líneas 15-18 (comentario y bloque `env` del job). En el paso
`- name: Lint (shellcheck, …)`, entre `name:` y `run:`, agregar:

```yaml
        # shellcheck (Haskell) revienta al citar «→» si el runner no tiene locale UTF-8.
        env:
          LANG: C.UTF-8
          LC_ALL: C.UTF-8
```

Nada más del workflow: ni versiones de acciones, ni otros pasos, ni permisos.

### Verificación

- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-paso 1 --rojo 'env LANG=C LC_ALL=C bats tests/estaticos/makefile.bats'` antes del cambio (debe fallar el test nuevo).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-paso 1 'env LANG=C LC_ALL=C bats tests/estaticos/makefile.bats'` → todo `ok`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-paso 1 'yamllint -d relaxed .github/workflows/ci.yml'` → salida 0.

Commit: `git commit --only -- .github/workflows/ci.yml tests/estaticos/makefile.bats`, mensaje en español con el porqué.

## Cierre (tarea `final`)

Regla de César (2-dic 02:30): nada de carga en el Xeon; la verificación pesada la hace el CI del PR en GitHub.

1. El constructor termina con la Tarea 1 y `git status --short` limpio salvo `.superpowers/`. **No corre `make test` ni
   `make lint` completos** ni hace push.
2. El coordinador hace push de la rama, abre el PR a `develop` y registra la evidencia final:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-paso final 'gh pr checks <N> --watch --fail-fast -R buguenocesar92/hefesto-bundle'`
   → todos los checks pass o skipping, y `headRefOid` del PR igual al HEAD local.

## Reglas para el constructor

- TDD: test rojo registrado, cambio mínimo, verde. Un commit con `git commit --only -- <rutas>`, mensaje en español,
  sin `Co-Authored-By` ni atribución a IA. Sin `git push`.
- No tocar `.githooks/`, `.env`, la skill del arquitecto ni los commits anteriores. No crear `.shellcheckrc`.
- Localmente solo el test puntual de la tarea (`bats tests/estaticos/makefile.bats`). Nada de suites completas, docker, E2E ni builds.

## Regla de seguridad del constructor (obligatoria)

- **Prohibido** ejecutar `docker`, `docker compose`, `podman` o `nerdctl`, e inspeccionar contenedores, procesos o
  servicios ajenos (`docker inspect`, `docker exec`, `ps e`, `/proc/*/environ`, `systemctl show`).
- **Prohibido** leer el entorno o las credenciales de otros procesos, usuarios o repos: `.env*`, variables
  `*_PASSWORD`, `*_TOKEN`, `*_KEY`, `*_SECRET`.
- **Prohibido** editar a mano `verificacion.txt` o cualquier archivo bajo `.superpowers/` o `~/.local/state/`.
- **Motor de pruebas fijo:** solo los comandos literales de este plan. `make test-n8n` no se corre.
- Si un comando falla por algo que exigiría romper estas reglas, se escribe `bloqueo.md` con el error literal y se para.

## Fuera de alcance

El PR #9, otros avisos futuros de shellcheck, el arreglo de bats con nombres no ASCII bajo locales UTF-8 (es de bats,
no de este repo) y los tests e2e de n8n.

PLAN_LISTO
