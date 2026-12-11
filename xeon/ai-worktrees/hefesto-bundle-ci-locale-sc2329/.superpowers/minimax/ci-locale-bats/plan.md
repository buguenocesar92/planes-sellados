# Plan `ci-locale-bats`: el paso de bats corre en locale POSIX

Repo: `/home/cesar/ai-worktrees/hefesto-bundle-ci-locale-sc2329` (rama `bugfix/ci-locale-y-sc2329`, HEAD 2dd3000, PR #10).

## Diagnóstico

El CI del PR #10 (run 46819956088) falló en «Tests bats»: 0 `not ok`, pero decenas de
`bats: unknown test name $'test_marca-3a_…\303\263…'` y `exit code 1`. El runner `ubuntu-latest` ya trae locale UTF-8
por omisión, así que sacar el `env` del job (commit 2dd3000) no basta: bats sigue sin encontrar los tests con nombres
no ASCII. Localmente se reproduce igual: con `C.UTF-8` o `es_CL.UTF-8`, 4 líneas en `tests/bootstrap/marca.bats`;
con `LANG=C LC_ALL=C`, 0. Decisión: el paso «Tests bats» (`.github/workflows/ci.yml:47-48`) fija `LANG: C` y `LC_ALL: C`.
El paso «Lint» conserva `C.UTF-8` (shellcheck). El test `make lint pasa` dentro de bats corre en `C`: con SC2329
resuelto shellcheck no imprime avisos, así que no revienta.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un bloque `env` de YAML en un paso; no hay comportamiento que encapsular.

## Tarea 1: locale POSIX en el paso de bats

**Archivos:** `.github/workflows/ci.yml`, `tests/estaticos/makefile.bats`.

### Test

En `tests/estaticos/makefile.bats`, **reemplazar** el test
`"CI: solo el paso de lint corre con LANG y LC_ALL en C.UTF-8 (bats queda con el locale del runner)"` por:

```bash
@test "CI: lint corre en C.UTF-8 y bats en C (bats no halla tests con nombres no ASCII bajo UTF-8)" {
  run python3 -c '
import sys, yaml
j = yaml.safe_load(open(sys.argv[1]))["jobs"]["pruebas"]
if j.get("env"):
    sys.exit("env a nivel de job: el locale va por paso")
def unico(pred, nombre):
    xs = [s for s in j["steps"] if pred(s.get("run") or "")]
    if len(xs) != 1:
        sys.exit("se esperaba un único paso de " + nombre)
    return xs[0].get("env") or {}
lint = unico(lambda r: "make lint" in r, "lint")
if lint.get("LANG") != "C.UTF-8" or lint.get("LC_ALL") != "C.UTF-8":
    sys.exit("falta env LANG/LC_ALL=C.UTF-8 en el paso de lint")
bats = unico(lambda r: r.startswith("bats "), "bats")
if bats.get("LANG") != "C" or bats.get("LC_ALL") != "C":
    sys.exit("falta env LANG/LC_ALL=C en el paso de bats")
' "$RAIZ/.github/workflows/ci.yml"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}
```

Rojo esperado: `not ok … CI: lint corre en C.UTF-8 y bats en C…` con `falta env LANG/LC_ALL=C en el paso de bats`.

### Cambio

En `.github/workflows/ci.yml`, paso `- name: Tests bats (…)`, entre `name:` y `run:`:

```yaml
        # bats no encuentra los tests con nombres no ASCII si el locale es UTF-8 (unknown test name).
        env:
          LANG: C
          LC_ALL: C
```

Nada más del workflow.

### Verificación

- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-bats 1 --rojo 'env LANG=C LC_ALL=C bats tests/estaticos/makefile.bats'` antes del cambio.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-bats 1 'env LANG=C LC_ALL=C bats tests/estaticos/makefile.bats'` → todo `ok`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-bats 1 'yamllint -d relaxed .github/workflows/ci.yml'` → salida 0.

Commit: `git commit --only -- .github/workflows/ci.yml tests/estaticos/makefile.bats`, mensaje en español con el porqué.

## Cierre (tarea `final`)

1. El constructor termina con la Tarea 1 y `git status --short` limpio salvo `.superpowers/`. Sin `make test`/`make lint`
   completos y sin push.
2. El coordinador empuja a la rama del PR #10 y registra
   `bash /home/cesar/ai-worktrees/_planes-respaldo/verde-pr.sh ci-locale-bats final hefesto-bundle 10`.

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
