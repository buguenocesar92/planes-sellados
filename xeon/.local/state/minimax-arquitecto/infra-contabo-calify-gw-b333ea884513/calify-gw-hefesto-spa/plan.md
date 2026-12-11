# calify-gw-hefesto-spa: calify baja el gateway de ghcr.io/hefesto-spa/hefesto-gw (digest fijado)

Base de la revisión: `bec4ed05e5eff6b393899af3b766e1c2b940afb7` (punta de `main`, merge de #88). HEAD esperado al
empezar: `bec4ed0`. Rama `bugfix/calify-gw-hefesto-spa`, PR nuevo contra `main`. Zona sensible (infra-contabo). Va antes del despliegue de calify
(cola de dev-8e, 6-dic: punto 3 antes del 4).

## Diagnóstico

- `group_vars/contabo/vars.yml:192-193` fija `HEFESTO_GW_IMAGEN` en el namespace PERSONAL:
  `ghcr.io/buguenocesar92/hefesto-gw:8bbed33…@sha256:cfd25a2b…`. dev-8e pide la org Hefesto-spa.
- hefesto-scaffold ya está en Hefesto-spa y su workflow `.github/workflows/gateway-imagen.yml` publica en
  `ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/hefesto-gw`. El run 47674302283 (develop, `e11a19ab9dbd2abd04c941db35430133b41da4c2`,
  job «Publicar por SHA» en success, firmado con Cosign) publicó
  `ghcr.io/hefesto-spa/hefesto-gw:e11a19ab9dbd2abd04c941db35430133b41da4c2@sha256:fea5aea70baeed46925ac15f2e78a6d2ed1454687a2e5223ef42903e3cc2220d`
  (digest literal del log del job).
- Firma v2: `compare/b2b45ce...e11a19a` da `ahead`, behind 0 (contiene b2b45ce). Entre 8bbed33 y e11a19a, en
  `gateway-go/` solo cambió `gateway-go/internal/proxy/firma_vectores_test.go`: el binario es el mismo código.
- Lectura del paquete: el login GHCR de la isla es `buguenocesar92` (dueño de la org) con `read:packages`
  (`GHCR_READ_TOKEN`, ya en sops desde #88). Se comprueba en el despliegue: sin acceso, `isla-desplegar` falla en
  `etapa=pull` y no levanta nada.
- Lo que fija la referencia vieja: `tests/isla-calify.bats:197,198,202` (texto del runbook) y `:266` (valor real), el
  runbook (`docs/runbook-isla-calify.md:23,25,27,56`) y el ejemplo (`docs/islas-calify-ejemplo.yml:38`). Las
  referencias genéricas de `tests/isla-calify.bats:33,206,209`, `islas-contrato-gw.bats`, `islas-gw.bats`,
  `hefesto-gw-compose.bats` y `tests/fixtures/apex/` son formas de validación o fotos previas y no cambian.
- Prueba en seco (6-dic, worktree desechable `_prueba-cotizador` desde `bec4ed0`): solo con los tests cambiados fallan
  «runbook: la imagen del gateway…» (9) y «contabo: calify dada de alta…» (12); con todo, 14/14 `ok`; yamllint en 0.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es cambiar una referencia de imagen y su documentación.

## Tarea 1: la referencia del gateway de calify pasa a hefesto-spa

El script (reemplazos exactos con `assert count`), en dos pasos: `tests` (rojo) y `resto` (verde):

```python
import sys
raiz, modo = sys.argv[1], sys.argv[2]  # modo: tests (rojo) o resto (verde)
assert modo in ("tests", "resto"), modo
VIEJA = ("ghcr.io/buguenocesar92/hefesto-gw:8bbed334435c8555a635282c5b05c42ef820998b"
         "@sha256:cfd25a2bc8f8c826e4757ae0f7a796f8e6628800acd0b3dfb6c4c24b18d8f678")
NUEVA = ("ghcr.io/hefesto-spa/hefesto-gw:e11a19ab9dbd2abd04c941db35430133b41da4c2"
         "@sha256:fea5aea70baeed46925ac15f2e78a6d2ed1454687a2e5223ef42903e3cc2220d")


def cambiar(ruta, pares):
    p = f"{raiz}/{ruta}"
    t = open(p, encoding="utf-8").read()
    for viejo, nuevo, n in pares:
        assert t.count(viejo) == n, (ruta, viejo[:60], t.count(viejo))
        t = t.replace(viejo, nuevo)
    open(p, "w", encoding="utf-8").write(t)


# Calify baja el gateway del namespace de la org (hefesto-scaffold se transfirió a Hefesto-spa y su workflow publica
# en ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/hefesto-gw). e11a19a contiene b2b45ce (firma v2); entre 8bbed33 y e11a19a
# en gateway-go/ solo cambió un test.
if modo == "resto":
    cambiar("group_vars/contabo/vars.yml", [(VIEJA, NUEVA, 1)])
if modo == "tests":
  cambiar("tests/isla-calify.bats", [
    (f'"HEFESTO_GW_IMAGEN": "{VIEJA}"', f'"HEFESTO_GW_IMAGEN": "{NUEVA}"', 1),
    ("ghcr.io/buguenocesar92/hefesto-gw:<sha>@sha256:<digest>", "ghcr.io/hefesto-spa/hefesto-gw:<sha>@sha256:<digest>", 1),
    ("docker buildx imagetools inspect ghcr.io/buguenocesar92/hefesto-gw:<sha>",
     "docker buildx imagetools inspect ghcr.io/hefesto-spa/hefesto-gw:<sha>", 1),
    ("docker manifest inspect ghcr.io/buguenocesar92/hefesto-gw@sha256:<digest>",
     "docker manifest inspect ghcr.io/hefesto-spa/hefesto-gw@sha256:<digest>", 1),
  ])
if modo == "resto":
  cambiar("docs/runbook-isla-calify.md", [
    ("ghcr.io/buguenocesar92/hefesto-gw", "ghcr.io/hefesto-spa/hefesto-gw", 4),
  ])
  cambiar("docs/islas-calify-ejemplo.yml", [
    ("ghcr.io/buguenocesar92/hefesto-gw", "ghcr.io/hefesto-spa/hefesto-gw", 1),
  ])
```

Verificación:
- Rojo (solo `tests`): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-gw-hefesto-spa 1 --rojo '~/bin/carga-segura calify-gw-hefesto-spa-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats'` → falla (`rojo=1 exit=1`).
- Verde (tras `resto`): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-gw-hefesto-spa 1 '~/bin/carga-segura calify-gw-hefesto-spa-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-gw-hefesto-spa 1 'test -z "$(git grep -n buguenocesar92/hefesto-gw -- group_vars docs/runbook-isla-calify.md docs/islas-calify-ejemplo.yml)" && yamllint -s group_vars/contabo/vars.yml docs/islas-calify-ejemplo.yml && test "$(git diff --name-only bec4ed0 | LC_ALL=C sort | tr "\n" " ")" = "docs/islas-calify-ejemplo.yml docs/runbook-isla-calify.md group_vars/contabo/vars.yml tests/isla-calify.bats "'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "islas(calify): el gateway se baja de ghcr.io/hefesto-spa/hefesto-gw (e11a19a, firma v2) y no del namespace personal, porque hefesto-scaffold publica ahora en la org" -- docs/islas-calify-ejemplo.yml docs/runbook-isla-calify.md group_vars/contabo/vars.yml tests/isla-calify.bats`.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-gw-hefesto-spa final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count bec4ed0..HEAD)" = 1 && test "$(git rev-list --count --merges bec4ed0..HEAD)" = 0'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-gw-hefesto-spa final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-gw-hefesto-spa final 'universal-pattern-detector --with-semgrep .'`

`universal-pattern-detector` solo mira `.php`/`.ts`/`.py`: aquí analiza 0 archivos (limitación de la herramienta, como en
#80, #83 y #84). La evidencia sustituta es la suite bats del job «Tests (bats)» y el job Lint.

### Final remoto (solo el arquitecto)

Tras empujar `bugfix/calify-gw-hefesto-spa` y abrir el PR contra `main`, sin bloque guion:

- `bash $S/verificar.sh calify-gw-hefesto-spa final 'P=$(gh pr list -R Hefesto-spa/infra-contabo --head bugfix/calify-gw-hefesto-spa --json number -q ".[0].number") && test -n "$P" && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-calify-gw calify-gw-hefesto-spa`.
Cada bloque shell corre con `bash -euo pipefail`; un fallo escribe `bloqueo.md` y PARA. Sin bloques `codigo`. Matar
procesos solo por PID propio, nunca pkill/killall por patrón.

```guion tarea=0 fase=shell
/home/cesar/Dev/scripts/sesion estado .
git log --oneline -1
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "$(git rev-parse HEAD)" = "$(git rev-parse bec4ed0)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
# no reanudable: si cortó a medias, git checkout -- group_vars docs tests antes de --desde
TMPDIR_GW=$(mktemp -d)
cat > "$TMPDIR_GW/gw-edit.py" <<'PY'
import sys
raiz, modo = sys.argv[1], sys.argv[2]  # modo: tests (rojo) o resto (verde)
assert modo in ("tests", "resto"), modo
VIEJA = ("ghcr.io/buguenocesar92/hefesto-gw:8bbed334435c8555a635282c5b05c42ef820998b"
         "@sha256:cfd25a2bc8f8c826e4757ae0f7a796f8e6628800acd0b3dfb6c4c24b18d8f678")
NUEVA = ("ghcr.io/hefesto-spa/hefesto-gw:e11a19ab9dbd2abd04c941db35430133b41da4c2"
         "@sha256:fea5aea70baeed46925ac15f2e78a6d2ed1454687a2e5223ef42903e3cc2220d")


def cambiar(ruta, pares):
    p = f"{raiz}/{ruta}"
    t = open(p, encoding="utf-8").read()
    for viejo, nuevo, n in pares:
        assert t.count(viejo) == n, (ruta, viejo[:60], t.count(viejo))
        t = t.replace(viejo, nuevo)
    open(p, "w", encoding="utf-8").write(t)


# Calify baja el gateway del namespace de la org (hefesto-scaffold se transfirió a Hefesto-spa y su workflow publica
# en ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/hefesto-gw). e11a19a contiene b2b45ce (firma v2); entre 8bbed33 y e11a19a
# en gateway-go/ solo cambió un test.
if modo == "resto":
    cambiar("group_vars/contabo/vars.yml", [(VIEJA, NUEVA, 1)])
if modo == "tests":
  cambiar("tests/isla-calify.bats", [
    (f'"HEFESTO_GW_IMAGEN": "{VIEJA}"', f'"HEFESTO_GW_IMAGEN": "{NUEVA}"', 1),
    ("ghcr.io/buguenocesar92/hefesto-gw:<sha>@sha256:<digest>", "ghcr.io/hefesto-spa/hefesto-gw:<sha>@sha256:<digest>", 1),
    ("docker buildx imagetools inspect ghcr.io/buguenocesar92/hefesto-gw:<sha>",
     "docker buildx imagetools inspect ghcr.io/hefesto-spa/hefesto-gw:<sha>", 1),
    ("docker manifest inspect ghcr.io/buguenocesar92/hefesto-gw@sha256:<digest>",
     "docker manifest inspect ghcr.io/hefesto-spa/hefesto-gw@sha256:<digest>", 1),
  ])
if modo == "resto":
  cambiar("docs/runbook-isla-calify.md", [
    ("ghcr.io/buguenocesar92/hefesto-gw", "ghcr.io/hefesto-spa/hefesto-gw", 4),
  ])
  cambiar("docs/islas-calify-ejemplo.yml", [
    ("ghcr.io/buguenocesar92/hefesto-gw", "ghcr.io/hefesto-spa/hefesto-gw", 1),
  ])
PY
python3 "$TMPDIR_GW/gw-edit.py" . tests
~/bin/carga-segura calify-gw-hefesto-spa-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-gw-hefesto-spa 1 --rojo '~/bin/carga-segura calify-gw-hefesto-spa-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'rojo=1 exit=1'
python3 "$TMPDIR_GW/gw-edit.py" . resto
~/bin/carga-segura calify-gw-hefesto-spa-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-gw-hefesto-spa 1 '~/bin/carga-segura calify-gw-hefesto-spa-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-gw-hefesto-spa 1 'test -z "$(git grep -n buguenocesar92/hefesto-gw -- group_vars docs/runbook-isla-calify.md docs/islas-calify-ejemplo.yml)" && yamllint -s group_vars/contabo/vars.yml docs/islas-calify-ejemplo.yml && test "$(git diff --name-only bec4ed0 | LC_ALL=C sort | tr "\n" " ")" = "docs/islas-calify-ejemplo.yml docs/runbook-isla-calify.md group_vars/contabo/vars.yml tests/isla-calify.bats "'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
test -z "$(git status --short -- . ':!.superpowers' ':!docs/islas-calify-ejemplo.yml' ':!docs/runbook-isla-calify.md' ':!group_vars/contabo/vars.yml' ':!tests/isla-calify.bats')"
git -c core.fsmonitor=false commit --only -m "islas(calify): el gateway se baja de ghcr.io/hefesto-spa/hefesto-gw (e11a19a, firma v2) y no del namespace personal, porque hefesto-scaffold publica ahora en la org" -- docs/islas-calify-ejemplo.yml docs/runbook-isla-calify.md group_vars/contabo/vars.yml tests/isla-calify.bats
```

```guion tarea=final fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-gw-hefesto-spa final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count bec4ed0..HEAD)" = 1 && test "$(git rev-list --count --merges bec4ed0..HEAD)" = 0'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura calify-gw-hefesto-spa-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-gw-hefesto-spa final 'red-team-fuzzer .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura calify-gw-hefesto-spa-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-gw-hefesto-spa final 'universal-pattern-detector --with-semgrep .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
test -z "$(git status --short -- . ':!.superpowers')"
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Crítica 1 de calify-gw-hefesto-spa: subagente sonnet de la sesión del arquitecto, solo lectura (6-dic; Codex y claude -p sin cuota hasta el 10-dic, Copilot rc=6 en la cadena oficial) en `minimax/calify-gw-hefesto-spa/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica 1 de calify-gw-hefesto-spa: subagente sonnet de la sesión del arquitecto, solo lectura (6-dic; Codex y claude -p sin cuota hasta el 10-dic, Copilot rc=6 en la cadena oficial)
>
> Sin defectos reales. Comprobado con gh (solo lectura): el run 47674302283 de Hefesto-spa/hefesto-scaffold (headSha e11a19ab…, job «Publicar por SHA» success) publicó ghcr.io/hefesto-spa/hefesto-gw:e11a19ab9dbd2abd04c941db35430133b41da4c2@sha256:fea5aea70baeed46925ac15f2e78a6d2ed1454687a2e5223ef42903e3cc2220d, idéntico al del plan, con la firma Cosign sobre ese digest; compare/b2b45ce...e11a19a da ahead, behind 0; entre 8bbed33 y e11a19a el único commit que toca gateway-go/ (4ea81f0) solo cambia gateway-go/internal/proxy/firma_vectores_test.go (y .github/workflows/gateway-go.yml, fuera de gateway-go/). Anclas en bec4ed0 con las ocurrencias que asserta el script (vars.yml 1; isla-calify.bats 1+1+1+1; runbook 4; ejemplo 1). Rojo: con solo `tests` fallan los tests de las líneas 192 y 252 por el motivo pedido; verde con `resto`. Comandos de verificar.sh literales entre guion y cuerpo; git diff da exactamente los 4 archivos; árbol limpio tras el commit; sin docker, red ni secretos; los reemplazos acortan líneas (yamllint). Las referencias personales restantes (login GHCR buguenocesar92, fixtures genéricos) están excluidas explícitamente.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones. Base bec4ed0 (punta de main, merge de #88). Crítica de un subagente sonnet: Codex y claude -p sin cuota hasta el 10-dic y Copilot sin respuesta en la cadena oficial (rc=6); el gateway en hefesto-spa va antes del despliegue de calify (dev-8e, 6-dic).

## Fuera de alcance

- Desplegar calify (punto 4 de la cola, con la confirmación de César) y cualquier apply en Contabo.
- hefesto-scaffold y su workflow; los fixtures y tests genéricos que nombran el namespace personal.
- Push, PR y final remoto (los hace el arquitecto). Docker no. `CARGA_MAX` no se toca.

## Datos de cliente: no

PLAN_LISTO
