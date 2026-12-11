# Plan — kit-arriendos-odoo-r4 (cierre de evidencia; corrige las 2 objeciones de fondo a r3)

> 10-dic-2026. Arquitecto: Claude Opus (carril c05). Repo `Hefesto-spa/hefesto-arriendos-odoo`, rama `feature/ci-kit`,
> worktree `/home/cesar/ai-worktrees/kit-arriendos-odoo`. PR #1 (`feature/ci-kit` -> `develop`) OPEN.
> **MODO EVIDENCIA: no se escribe ni se cambia código.** El diff a revisar ya está commiteado (base de sellado
> `6debbbc` = `git merge-base origin/develop HEAD`; HEAD `fd7d50a`).

## Diagnóstico

Medido hoy (10-dic) en el worktree:

- `git -C <wt> rev-list --left-right --count origin/develop...HEAD` -> `0 12`: la rama está al día con develop
  (behind 0) y lleva 12 commits propios (6debbbc..fd7d50a, 82 archivos, +5502/-140).
- `git -C <wt> status -sb` -> `ahead 11` respecto de `origin/feature/ci-kit`: la PR #1 solo tiene `e3ff313` empujado;
  los 11 commits restantes (addon `odoo/hefesto_arriendos`, vistas, importador XML, compose endurecido, regresión del
  dominio, planes) nunca pasaron por la CI de GitHub.
- Autoría: `git log --format=%B origin/develop..HEAD | grep -iE 'co-authored|generated with|claude|anthropic|minimax|codex|copilot|gemini'`
  -> sin coincidencias (exit 1). Autor de los 12 commits: `buguenocesar92`.
- CI (`.github/workflows/ci.yml`): jobs «Estructura del kit y secretos», «Odoo instala el módulo y pasa sus tests» y
  «Tests sin Odoo (estructura, importador y regresión del ZIP)», todos `ubuntu-24.04`, sin `secrets.*`.
- Rondas anteriores:
  - `kit-arriendos-odoo`: bloque abierto en `verificacion.txt` (línea 135) -> `bloqueo.md` exige slug nuevo.
  - `kit-arriendos-odoo-r2`: Tareas 1-5 con `exit=0`; la Tarea 6 (final) quedó con `inicio` sin `fin` (detenida por
    pausa) -> no se reanuda.
  - `kit-arriendos-odoo-r3`: sellado con `ARQ_CRITICA_PLAN=0`; la crítica externa posterior
    (`kit-arriendos-odoo-r3/critica-otra-casa.md`) dio OBJECIONES de fondo. **No se construyó.** Este r4 lo reemplaza.
- Objeciones de r3 y cómo se resuelven aquí:
  1. «[FONDO] Líneas 46–47: los comandos requieren metadatos Git … el plan debe asegurar que se ejecuten desde el
     worktree Git». -> Todo comando de este plan se lanza con `env -C /home/cesar/ai-worktrees/kit-arriendos-odoo`
     y además `verificar.sh` hace `cd "$(git rev-parse --show-toplevel)"` (`verificar.sh:105-112`) y falla si no hay
     repo git. La Tarea 1 empieza con una comprobación explícita: `git rev-parse --is-inside-work-tree` debe imprimir
     `true` y `git rev-parse --show-toplevel` debe imprimir la ruta del worktree.
  2. «[FONDO] Línea 45: `! grep … archivo` también devuelve éxito si `verificacion.txt` no existe». -> El chequeo de
     opciones prohibidas ahora exige `test -s` del archivo antes del grep, y usa clases de caracteres
     (`CARGA_[M]AX`, `SKIP_[P]REPUSH`, `no-[v]erify`) para que el propio comando, que `verificar.sh` copia en la línea
     `### VERIFICAR inicio … cmd=…` antes de ejecutarlo (`verificar.sh:165`), no se encuentre a sí mismo.
     El de r3 (`! grep -E "CARGA_MAX|…"`) habría fallado siempre por esa autocoincidencia.

### Respuesta a la crítica de Opus (ronda 1 de r4, `critica-plan.md`)

1. [FONDO] «El worktree está desacoplado en 6debbbc». Es deliberado y momentáneo: `sellar` fija como base el HEAD
   (`claude-arquitecto.sh:732`) y, como el diff ya está construido, se sella con el worktree en `--detach 6debbbc` y
   se vuelve a `feature/ci-kit` en el mismo comando. Igual se agrega el **Paso 0** a la Tarea 1 (`switch` + comprobación
   de rama y SHA) para que nada se ejecute sobre el árbol equivocado.
2. [FONDO] SHA no comprobado. Se agrega `HEAD = fd7d50ad…`, rama `feature/ci-kit` y `rev-list --count 6debbbc..HEAD = 12`.
3. [FONDO] `test -s` siempre verdadero. Se reemplaza por «al menos 4 líneas exactas `### VERIFICAR fin tarea=1 rojo=0 exit=0` previas (`grep -cx`)» y el
   chequeo de opciones prohibidas se repite como último comando de la Tarea final.
4. [MEDIA] Paso de `headRefOid` sin comando. Se registra con `verificar.sh` antes de `ci-github.sh`.
5. [MEDIA] Cadena de revisión. **Se mantiene `ARQUITECTO_CADENA=claude`**: orden de César del 10-dic para esta tanda
   («solo Claude Opus + modelos baratos»), que manda sobre la regla general del CLAUDE.md. El autor del plan no es el
   autor del código (lo escribió sonnet en rondas anteriores) y la revisión de `revisar` es de solo lectura.
6. [MEDIA] Merge sin fijar la cabeza. Se usa `--match-head-commit fd7d50ad…` y se vuelve a mirar el estado real de los checks.
7. [BAJA] Se agrega `claude` al grep de atribución (hoy no hay coincidencias: medido, exit 1).
8. [BAJA] Escáneres acotados al diff con `--base 6debbbc` (ambos lo aceptan, `--help`).
9. [BAJA] Rutas fijadas con `git ls-tree --name-only fd7d50a`: `.github .gitignore .superpowers README.md compose docs
   legacy mappings odoo scripts seed tests` (las rutas del chequeo existen todas).

### Respuesta a la crítica de Opus (ronda 2 de r4)

1. [ALTA] `ci-github.sh` cuenta `skipped`/`neutral` como verde y no cuenta jobs (`ci-github.sh:171,222-230`). Se agrega
   `.superpowers/minimax/kit-arriendos-odoo-r4/checks-verdes.sh` (escrito antes de sellar; su contenido va abajo): exige
   los tres nombres exactos de los jobs de `ci.yml` («Estructura del kit y secretos», «Odoo instala el módulo y pasa sus
   tests», «Tests sin Odoo (estructura, importador y regresión del ZIP)») y que **todo** check-run del commit sea `success`.
2. [ALTA] El chequeo previo al merge se registra con `verificar.sh … final` (mismo script) justo antes de `gh pr merge`.
3. [MEDIA] El worktree se vio desacoplado porque la crítica corre **durante** `sellar`, que se ejecuta con el worktree en
   `6debbbc`; el mismo comando hace `git switch feature/ci-kit` al terminar (en las rondas 1 y 2 volvió a `fd7d50a`,
   medido). Orden real: sellar en `6debbbc` -> volver a la rama -> Paso 0. Se agrega la precomprobación `comm -12`.
4. [MEDIA] Autorización del merge: el brief del carril de César (10-dic,
   `/tmp/claude-1000/s/077576683779/scratchpad/brief-carril.md`, sección «Publicar»: «Hefesto-spa … `gh pr merge --merge`
   (nunca squash, nunca borrar la rama). No hacer release a `main` ni tag») y la fila del carril («PR_ABIERTA … Falta
   CI/merge»). Después del merge se registra que el estado sea `MERGED`.
5. [BAJA] El grep de atribución mira también al committer (`%cn%ce`).
6. [BAJA] (reemplazado por el punto 2 de la ronda 3: cualquier salida 1 de un escáner bloquea).
7. [BAJA] `ARQUITECTO_CADENA=claude`: la orden está escrita en el brief citado en el punto 4 («Crítica y revisión SOLO con
   Claude: exporta `ARQ_CRITICOS=opus` para `sellar` y `ARQUITECTO_CADENA=claude` para `revisar`/`confirmar`. Nada de
   MiniMax, Codex, Copilot, Gemini ni DeepSeek»).

### Respuesta a la crítica de Opus (ronda 3 de r4) — corregido, SIN SELLAR (tope de 3 rondas del carril)

1. [ALTA] Sensibilidad: la fila del carril (`/tmp/claude-1000/s/077576683779/scratchpad/carriles/c05.tsv:21`, columna 5
   `sensible`) vale `no`. El diff no toca auth, pagos, cifrado ni credenciales; el CI no usa `secrets.*` (medido). El seed
   usa solo datos ficticios. Por eso el merge queda dentro del alcance.
2. [MEDIA] Escáneres: una sola regla. Salida 1 de un escáner = `bloqueo.md` y parar, sin excepciones (se elimina la
   excepción de `.superpowers/`). El arreglo, si los hallazgos son ajenos al diff, va en `-r5`.
3. [MEDIA] pytest corre con `PYTHONDONTWRITEBYTECODE=1`; además `.gitignore:12` de `fd7d50a` ignora `__pycache__/` (medido).
4. [MEDIA] Nombres de jobs medidos en `fd7d50a` (`.github/workflows/ci.yml:12-13,31-34,59-60`): `kit` «Estructura del kit y
   secretos», `odoo` «Odoo instala el módulo y pasa sus tests» (`needs: kit`), `python` «Tests sin Odoo (estructura,
   importador y regresión del ZIP)»; sin `strategy`/matrix. Se agrega igual el chequeo en la Tarea 1 y el umbral sube a 5.
5. [BAJA] El chequeo de opciones prohibidas mira solo las líneas `### VERIFICAR inicio` e incluye `_[O]MITIR`.
6. [BAJA] Regla única: todo lo posterior a `revisar` (chequeo previo al merge y `MERGED`) va al reporte
   `~/Dev/reports/personal/hefesto-arriendos-odoo-kit-arriendos-odoo-r4.md` con la salida del comando, no a `verificacion.txt`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: este plan solo registra evidencia de un diff ya construido; no
  escribe código, así que no hay estructura que diseñar.

## Reglas para el constructor

- Quien ejecuta este plan es el ARQUITECTO (no hay constructor: no hay código que escribir). Prohibido
  `minimax-construye.sh` y cualquier edición de archivos rastreados.
- Cada verificación se registra con `bash $S/verificar.sh kit-arriendos-odoo-r4 <N|final> '<cmd>'`, de a una, nunca dos
  en paralelo, lanzada con `env -C /home/cesar/ai-worktrees/kit-arriendos-odoo`. Lo pesado va por
  `~/bin/carga-segura`, en segundo plano con timeout de 7 200 000 ms; si se corta, el slug queda inservible y se
  abre `-r5` (nunca se edita `verificacion.txt`).
- No hay `--rojo` en este plan: no hay comportamiento nuevo; todo comando debe salir 0.
- Si un comando sale distinto de 0: escribir `bloqueo.md` con el comando y la salida resumida y **parar**. No se
  corrige código en este slug; el arreglo va en un plan rN nuevo.
- Si un test resulta contradictorio con el plan, parar y reportar.
- Prohibido: `CARGA_MAX*`, `SKIP_PREPUSH*`, `--no-verify`, `*_OMITIR`, Docker, `git reset --hard`, force-push,
  `git add -A`/`.`, `stash`, borrar ramas o worktrees.
- Sin commits en este slug (no hay cambios). Si hiciera falta uno, mensaje en español, `git commit --only -- <rutas>`,
  sin atribución a IA.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`, `WT=/home/cesar/ai-worktrees/kit-arriendos-odoo`.

## Tarea 1 — Evidencia local del diff 6debbbc..fd7d50a

**Pasos**
0. Precomprobación: `comm -12 <(git -C $WT ls-tree -r --name-only fd7d50a -- .superpowers | sort) <(git -C $WT ls-files --others -- .superpowers | sort)` debe imprimir vacío; si no, `bloqueo.md` con la lista y parar.
   Luego `git -C $WT switch feature/ci-kit` (si ya está, no hace nada). Si falla por archivos sin seguimiento que se
   sobrescribirían: `bloqueo.md` y parar, sin borrar nada.
1. Comprobar worktree, rama `feature/ci-kit`, HEAD `fd7d50ad0a305bdac025454328357f45006e9482` (objeción 1 de r3, 1-2 de r4).
2. Correr la suite pytest sin Odoo (`tests/`: estructura del kit, importador XML, compose).
3. Correr la regresión de dominio del ZIP legado (`legacy/tests/*.mjs`) con `node --test`.
4. Comprobar la estructura mínima del kit (directorios con archivos y docs no vacíos).
5. Comprobar que la evidencia no usa opciones prohibidas, exigiendo que el archivo exista (objeción 2).
6. Comprobar que ningún commit del diff trae atribución a IA.
7. Comprobar que no hay cambios sin commitear en las rutas del kit.

**Tests de aceptación** (todos regresión: deben salir 0 hoy; no hay rojos)
- `git rev-parse --is-inside-work-tree` imprime `true`, `--show-toplevel` es `$WT`, rama `feature/ci-kit`, HEAD `fd7d50ad…`.
- `pytest tests` -> todos pasan, 0 fallos.
- `node --test legacy/tests/` -> `# fail 0`.
- Estructura: `compose odoo mappings seed scripts` tienen al menos un archivo; `docs/SPEC.md` y `docs/MAPPING.md` no vacíos.
- `verificacion.txt` ya tiene al menos 5 bloques (los 5 comandos anteriores)  `fin tarea=1 rojo=0 exit=0` y sin `CARGA_MAX`/`SKIP_PREPUSH`/`no-verify` en él.
- `git rev-list --count 6debbbc..HEAD` = 12 y `git log 6debbbc..HEAD` sin líneas de atribución a IA.
- `git status --porcelain` vacío en `compose odoo mappings seed scripts docs legacy tests .github README.md`.

**Verificación** (literal, en este orden)
```bash
env -C $WT bash $S/verificar.sh kit-arriendos-odoo-r4 1 'bash -c "test \"\$(git rev-parse --is-inside-work-tree)\" = true && test \"\$(git rev-parse --show-toplevel)\" = /home/cesar/ai-worktrees/kit-arriendos-odoo && test \"\$(git rev-parse HEAD)\" = fd7d50ad0a305bdac025454328357f45006e9482 && test \"\$(git rev-parse --abbrev-ref HEAD)\" = feature/ci-kit"'
env -C $WT bash $S/verificar.sh kit-arriendos-odoo-r4 1 'env PYTHONDONTWRITEBYTECODE=1 ~/bin/carga-segura kit-arriendos-odoo-r4-py -- python3 -m pytest -p no:cacheprovider tests'
env -C $WT bash $S/verificar.sh kit-arriendos-odoo-r4 1 '~/bin/carga-segura kit-arriendos-odoo-r4-node -- node --test legacy/tests/'
env -C $WT bash $S/verificar.sh kit-arriendos-odoo-r4 1 'python3 -c "import pathlib, sys; sys.exit(0 if all(any(p.is_file() for p in pathlib.Path(d).rglob(\"*\")) for d in [\"compose\", \"odoo\", \"mappings\", \"seed\", \"scripts\"]) and all(pathlib.Path(f).stat().st_size > 0 for f in [\"docs/SPEC.md\", \"docs/MAPPING.md\"]) else 1)"'
env -C $WT bash $S/verificar.sh kit-arriendos-odoo-r4 1 'python3 -c "import yaml,sys; j=yaml.safe_load(open(\".github/workflows/ci.yml\"))[\"jobs\"]; sys.exit(0 if sorted(v.get(\"name\") for v in j.values())==sorted([\"Estructura del kit y secretos\",\"Odoo instala el módulo y pasa sus tests\",\"Tests sin Odoo (estructura, importador y regresión del ZIP)\"]) and not any(\"strategy\" in v for v in j.values()) else 1)"'
env -C $WT bash $S/verificar.sh kit-arriendos-odoo-r4 1 'bash -c "f=.superpowers/minimax/kit-arriendos-odoo-r4/verificacion.txt; test \"\$(grep -cx \"### VERIFICAR fin tarea=1 rojo=0 exit=0\" \$f)\" -ge 5 && ! grep -E \"^### VERIFICAR inicio .*(CARGA_[M]AX|SKIP_[P]REPUSH|no-[v]erify|_[O]MITIR)\" \$f"'
env -C $WT bash $S/verificar.sh kit-arriendos-odoo-r4 1 'bash -c "test \"\$(git rev-list --count 6debbbc..HEAD)\" -eq 12 && ! git log 6debbbc..HEAD --format=%B%an%ae%cn%ce | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini|noreply@anthropic\""'
env -C $WT bash $S/verificar.sh kit-arriendos-odoo-r4 1 'bash -c "test -z \"\$(git status --porcelain --untracked-files=all -- compose odoo mappings seed scripts docs legacy tests .github README.md)\""'
```
Salida esperada: cada bloque cierra con `exit=0`.

**Commit**: ninguno (modo evidencia).

## Tarea final — Escáneres y CI de GitHub sobre el commit publicado

**Pasos**
1. Escáneres estáticos (salida 1 = hallazgo alto -> `bloqueo.md` y parar).
2. El coordinador empuja `feature/ci-kit` (sin `--force`, sin `--no-verify`) con
   `git -C $WT push origin feature/ci-kit` y espera que `headRefOid` de la PR #1 sea `fd7d50ad0a305bdac025454328357f45006e9482`.
3. Registrar el CI remoto fijando el SHA para no depender del estado del worktree.

**Tests de aceptación**
- `red-team-fuzzer --base 6debbbc .` sale 0.
- `universal-pattern-detector --with-semgrep --base 6debbbc .` sale 0 (no analiza YAML ni bats; la cobertura del CI la da el propio CI).
- `ci-github.sh` sale 0 y `checks-verdes.sh` sale 0: los 3 jobs del workflow `CI` verdes (`conclusion=success`, ninguno `cancelled`/`skipped`).

**Verificación**
```bash
env -C $WT bash $S/verificar.sh kit-arriendos-odoo-r4 final 'red-team-fuzzer --base 6debbbc .'
env -C $WT bash $S/verificar.sh kit-arriendos-odoo-r4 final 'universal-pattern-detector --with-semgrep --base 6debbbc .'
# push (coordinador): git -C $WT push origin feature/ci-kit   (sin --force, sin --no-verify, en segundo plano, timeout 7200000 ms)
env -C $WT bash $S/verificar.sh kit-arriendos-odoo-r4 final 'bash -c "test \"\$(gh pr view 1 -R Hefesto-spa/hefesto-arriendos-odoo --json headRefOid -q .headRefOid)\" = fd7d50ad0a305bdac025454328357f45006e9482"'
env -C $WT bash $S/verificar.sh kit-arriendos-odoo-r4 final "bash $S/ci-github.sh --repo Hefesto-spa/hefesto-arriendos-odoo --sha fd7d50ad0a305bdac025454328357f45006e9482"
env -C $WT bash $S/verificar.sh kit-arriendos-odoo-r4 final 'bash .superpowers/minimax/kit-arriendos-odoo-r4/checks-verdes.sh'
env -C $WT bash $S/verificar.sh kit-arriendos-odoo-r4 final 'bash -c "! grep -E \"^### VERIFICAR inicio .*(CARGA_[M]AX|SKIP_[P]REPUSH|no-[v]erify|_[O]MITIR)\" .superpowers/minimax/kit-arriendos-odoo-r4/verificacion.txt"'
```
Después: `ARQUITECTO_CADENA=claude bash $S/claude-arquitecto.sh revisar kit-arriendos-odoo-r4`. Con APROBADO (salida 0):
volver a correr `bash .superpowers/minimax/kit-arriendos-odoo-r4/checks-verdes.sh` (salida al reporte, no a `verificacion.txt`); solo si sale 0,
`gh pr merge 1 -R Hefesto-spa/hefesto-arriendos-odoo --merge --match-head-commit fd7d50ad0a305bdac025454328357f45006e9482` (sin borrar la rama, sin release a main). Después:
`test "$(gh pr view 1 -R Hefesto-spa/hefesto-arriendos-odoo --json state -q .state)" = MERGED` (salida al reporte
`~/Dev/reports/personal/hefesto-arriendos-odoo-kit-arriendos-odoo-r4.md`).

Contenido de `checks-verdes.sh` (no rastreado, en el directorio del slug):
```bash
#!/usr/bin/env bash
# Sale 0 solo si los 3 jobs de CI del commit fijo existen y TODOS los check-runs del commit terminaron en success.
set -euo pipefail
sha=fd7d50ad0a305bdac025454328357f45006e9482
gh api "repos/Hefesto-spa/hefesto-arriendos-odoo/commits/$sha/check-runs" --paginate \
  --jq '.check_runs[] | [.name, (.conclusion // "pendiente")] | @tsv' | python3 -c '
import sys
r = {}
for l in sys.stdin:
    n, c = l.rstrip("\n").split("\t")
    r.setdefault(n, []).append(c)
req = ["Estructura del kit y secretos", "Odoo instala el módulo y pasa sus tests",
       "Tests sin Odoo (estructura, importador y regresión del ZIP)"]
for n, cs in sorted(r.items()):
    print(f"{n}: {cs}")
falta = [n for n in req if n not in r]
malos = [n for n, cs in r.items() if any(c != "success" for c in cs)]
print("faltan:", falta, "no-verdes:", malos)
sys.exit(0 if not falta and not malos else 1)
'
```

**Commit**: ninguno.

## Fuera de alcance

- Cambiar código del addon, del importador, del compose o del CI (cualquier arreglo va en un rN nuevo).
- Desplegar, crear la isla en Contabo, DNS, certificados, release a `main`, tags.
- Tocar `docs/superpowers/plans/`, `docs/SPEC.md`, `.githooks`, la skill o los hooks.
- Datos reales de clientes.

## Datos de cliente: no

PLAN_LISTO
