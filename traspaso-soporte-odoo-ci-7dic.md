# Traspaso — `soporte-odoo-ci` (Hefesto) — 7-dic-2026

Ficha para que otra casa (Codex o el coordinador, 10-dic) lo cierre sin releer todo.

| Dato | Valor |
|---|---|
| Slug | `soporte-odoo-ci` |
| Repo | `Hefesto-spa/hefesto-soporte-odoo` |
| Worktree | `/home/cesar/ai-worktrees/soporte-odoo-ci` |
| Rama | `feature/soporte-odoo-ci` (2 commits, **sin pushear**) |
| Base | `6fe59c1` = `origin/develop` (merge-base exacto, 0 behind) |
| HEAD | `81cea00` |
| Plan sellado | `.superpowers/minimax/soporte-odoo-ci/plan.md` (idéntico al de `~/.local/state/minimax-arquitecto/soporte-odoo-ci-96e4abde6122/soporte-odoo-ci/plan.md`) |
| Diff | 3 archivos **nuevos**, 153 inserciones, 0 modificaciones |
| Estado de la revisión | `ronda 0`, «revisor (sin revisión)», «sin pendientes» → **nadie ha revisado este diff todavía** |

**Por qué está trabado.** El diff toca `.github/workflows/tests.yml`, que calza con `(^|/)\.github/workflows/`
(`/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/zonas-sensibles.txt:11`). Esa coincidencia:
- bloquea a MiniMax (`proveedores.sh:1001-1002` → rc 5 → `claude-arquitecto.sh:1278-1279`, salida **5**), y
- vuelve **provisional** la aprobación de Codex/Gemini (`claude-arquitecto.sh:1307-1323`, salida **4**), que queda en
  cola a falta de un `confirmar` de otra casa (`claude-arquitecto.sh:1300-1304`).

Ojo: el propio plan dice «**Zona sensible:** no» (`plan.md:4`) — la regla mecánica lo contradice. Para este slug la
etiqueta del plan es incorrecta y no sirve de criterio. `grep` sobre `cambiados.txt` con el ERE de la lista da
**exactamente un archivo**: `.github/workflows/tests.yml`. `.github/dependabot.yml` **no** calza con ninguna zona.

---

## 1. Qué hace el cambio (5 líneas)

1. **`.github/workflows/tests.yml`** (37 líneas, nuevo): job `test` en `ubuntu-latest` con `timeout-minutes: 15`
   (`:19`), disparado en `push` y `pull_request` contra `main` y `develop` (`:3-7`), `permissions: contents: read`
   (`:9-10`), `concurrency` con `cancel-in-progress` solo en PR (`:12-14`). Sin secretos y sin `pull_request_target`.
2. Tres acciones **fijadas por SHA de 40 hex** con el tag en comentario: `actions/checkout@3d3c42e…` (`:21`) con
   `persist-credentials: false` (`:23`), `actions/setup-python@6d4fd22…` con `python-version: "3.12"` (`:25-27`),
   `actions/setup-node@8fccf151…` con `node-version: "22"` (`:29-31`).
3. Ejecuta la suite real, no un smoke: `pip install --quiet pytest==9.0.2 pyyaml==6.0.3` (`:33`),
   `python -m pytest -q mappings tests` (`:35`) y `node --test tests/*.test.mjs` (`:37`).
4. **`.github/dependabot.yml`** (7 líneas, nuevo): `package-ecosystem: github-actions`, `directory: "/"`,
   `target-branch: develop`, `interval: weekly` (`:3-7`) — sin esto, las acciones fijadas por SHA quedan congeladas.
5. **`tests/test_ci_workflow.py`** (109 líneas, nuevo): 7 tests de contrato que leen el YAML y fallan si algo se
   desvía — permisos mínimos (`:28`), SHA completo y checkout sin credenciales (`:37`), suite real con versiones
   fijadas y sin `${{ github.event` en `run:` (`:49`), ningún `continue-on-error` ni `if` en job o paso (`:62`),
   versiones de Python/Node (`:70`), triggers + concurrencia + timeout ≤ 15 (`:80`), dependabot a `develop` (`:95`).

## 2. Evidencia (qué se corrió y con qué resultado)

Todo sale de `.superpowers/minimax/soporte-odoo-ci/verificacion.txt` y `escaneres.txt` (escritos por
`verificar.sh`, no a mano):

| Verificación | Resultado | Evidencia |
|---|---|---|
| Paso 0 (herramientas) | PyYAML 6.0.3 · pytest 9.0.2 · ruff 0.17.6 · node v22.23.4 · red-team-fuzzer · universal-pattern-detector · semgrep — `exit=0` | `verificacion.txt:1-9` |
| **T1 en rojo real** | `7 failed in 0.27s` — `exit=1` | `verificacion.txt:10-14` |
| **T2 en verde** | contrato `7 passed` + `mappings tests` **`36 passed`** (= 29 del importador + 7 del contrato; contados: 29 `def test_` en `mappings/test_import.py`) + node seed `1 pass / 0 fail` + `ruff: All checks passed!` + árbol limpio — `exit=0` | `verificacion.txt:15-37` |
| **T1 en verde de nuevo** | `7 passed in 0.07s` — `exit=0` | `verificacion.txt:38-41` |
| `red-team-fuzzer` | diff contra `6fe59c1`, **3 archivos analizados**, `0 ALTO, 0 MEDIO` | `verificacion.txt:42-48`, `escaneres.txt:1-6` |
| `universal-pattern-detector --with-semgrep` | `0 ALTO, 0 MEDIO, 0 BAJO` | `verificacion.txt:49-54`, `escaneres.txt:7-12` |

Commits (ambos con hooks, sin `--no-verify`, sin atribución de IA):

- `1bfdc9a` — `test: contrato de la CI de la organización (rojo)` — solo `tests/test_ci_workflow.py` (+109).
- `81cea00` — `ci: workflow de tests (pytest y node) con acciones fijadas por SHA y dependabot a develop` —
  `.github/workflows/tests.yml` (+37) y `.github/dependabot.yml` (+7).

**Dos salvedades honestas sobre esa evidencia:**

- `universal-pattern-detector` corrió sobre **0 archivos analizados** (`escaneres.txt:9`): su «0 hallazgos» pesa mucho
  menos que el del fuzzer, que sí miró los 3 archivos del diff.
- Los dos escáneres son estáticos: su propio texto lo dice («esto no prueba ausencia de vulnerabilidades»,
  `escaneres.txt:6`; «no certifica calidad ni seguridad», `escaneres.txt:12`).
- **La CI nunca se ejecutó en GitHub**: el repo no tenía `.github/` antes de este diff. Todo lo verde es local.

## 3. Lo que NO se comprobó (lo importante)

### 3.1 Los tres SHA de las acciones no estaban verificados en la evidencia del constructor

El constructor tenía prohibido `gh`, red, push y PR (`plan.md:43`), así que no pudo re-verificar por `gh api` los tres
SHAs que el diagnóstico (`plan.md:17-20`) dice haber comprobado el 6-dic. **Ese dato era una afirmación del plan, no
evidencia ejecutada.** El plan lo reconoce y lo deja como paso pendiente antes del push (`plan.md:265-269`).

**Lo que yo agregué hoy (7-dic, solo lectura, `gh api`): los tres SHA son correctos a esta hora.**

```
gh api repos/actions/checkout/git/ref/tags/v7.0.1     --jq '.object.sha,.object.type'
→ 3d3c42e5aac5ba805825da76410c181273ba90b1  type=commit
gh api repos/actions/setup-python/git/ref/tags/v7.1.0 --jq '.object.sha,.object.type'
→ 6d4fd22b20465ccc0f7354476588e8df7c9ca0e0  type=commit
gh api repos/actions/setup-node/git/ref/tags/v7.2.0   --jq '.object.sha,.object.type'
→ 8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce  type=commit
```

Los tres coinciden **carácter a carácter** con los del workflow (`.github/workflows/tests.yml:21,25,29`), los tres
`object.type` son `commit` (no tags anotados, así que no hay que desreferenciar) y los tres tags **existen** (el API
respondió 200; un tag borrado daría 404). Corroboración extra: `checkout` y `setup-python` usan los mismos SHA en
`origin/main` de `hefesto-distribuidora-odoo`, que ya está fusionado y en verde (`git show origin/main:.github/workflows/tests.yml`
líneas 21 y 25). `setup-node` es el único nuevo.

**Aun así, la comprobación hay que repetirla justo antes del push**: un tag puede moverse entre hoy y el push, y el
plan lo exige como condición (`plan.md:267`). Mi verificación no la reemplaza, la adelanta.

### 3.2 Los tres archivos son copia literal del plan (comparado hoy, byte a byte)

Extraje los tres bloques de código del plan y los comparé con los archivos del repo:

| Archivo | Bytes (plan) | Bytes (repo) | Idéntico |
|---|---|---|---|
| `tests/test_ci_workflow.py` | 5649 | 5649 | sí |
| `.github/workflows/tests.yml` | 1049 | 1049 | sí |
| `.github/dependabot.yml` | **183** | **183** | sí |

Ojo con el dato que circulaba: `dependabot.yml` tiene **183 bytes, no 179**. La diferencia son 3 bytes (la flecha
`→` del comentario, que son 3 bytes en UTF-8) más el salto de línea final. El plan y el repo coinciden exactamente,
que es lo que importa.

### 3.3 Lo que el contrato de tests no puede comprobar por diseño

`tests/test_ci_workflow.py` solo valida el **formato** del SHA (`re.compile(r"^[\w.-]+/[\w.-]+@[0-9a-f]{40}$")`,
`:16`); no puede saber, sin red, que ese SHA apunte al tag correcto. La propia crítica del plan lo dice
(`critica-plan.md:11`): «el test no puede comprobar sin red que cada SHA corresponda a su tag. Esa comprobación está en
el paso 1 de “Después”, que hace quien publique antes del push». Con 3.1 esto queda cubierto, pero **no automatizado**:
es un paso manual, y por eso conviene que quede escrito en el PR.

### 3.4 Lo que tampoco se comprobó

- Que el workflow **funcione** en GitHub (nunca corrió; el repo no tenía CI). El primer push es la prueba real.
- El gate de la organización (`ruleset`) y que la rama pase los checks requeridos al abrir el PR.
- El `ci-github.sh` del PR: no hay PR todavía.
- `ESTADO.md` (`.superpowers/minimax/soporte-odoo-ci/ESTADO.md`) **está desactualizado**: dice «Plan NO escrito» y es
  del 6-dic (pausa). No sirve de estado. Lo real es el plan sellado + `verificacion.txt`.
- `HANDOFF.md` en la raíz del repo es del 14-oct y habla de otro repo y otra cuenta (`buguenocesar52`). No lo sigas.

## 4. Qué falta para cerrarlo (pasos literales)

### Paso 0 — Contexto de la máquina de estados (read-only, gratis)

```bash
export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
cd /home/cesar/ai-worktrees/soporte-odoo-ci
bash $S/claude-arquitecto.sh estado soporte-odoo-ci
```

Hoy responde: `plan v1, ronda 0, revisor (sin revisión), arquitecto sin-arquitecto` y `sin pendientes`. O sea: **la
revisión nunca corrió a terminus**; no hay nada en la cola de `APROBADO-PROVISIONAL`. El log
`~/.local/state/minimax-arquitecto/soporte-odoo-ci-96e4abde6122/soporte-odoo-ci/consultas.log:7-11` muestra los 5
intentos del 7-dic (09:47, 10:22, 15:47, 16:17, 16:50), todos con la cadena `codex,minimax`: Codex en enfriamiento de
cuota → cae a MiniMax → **bloqueado por zona sensible** → salida 5. Ahora todas las cuotas están «enfriamiento
vencido» (el `estado` de arriba lo dice), así que la cadena debería avanzar.

### Paso 1 — Re-verificar los tres SHA (justo antes del push)

```bash
export GH_TOKEN="$(gh auth token --user buguenocesar92)"
gh api repos/actions/checkout/git/ref/tags/v7.0.1     --jq '.object.sha + " " + .object.type'
gh api repos/actions/setup-python/git/ref/tags/v7.1.0 --jq '.object.sha + " " + .object.type'
gh api repos/actions/setup-node/git/ref/tags/v7.2.0   --jq '.object.sha + " " + .object.type'
```

**Qué se mira:** (a) que `.object.sha` sea **exactamente** el SHA del workflow (`:21`, `:25`, `:29`); (b) que
`.object.type` sea `commit` — si fuera `tag` hay que desreferenciar con
`gh api repos/actions/<accion>/git/tags/<sha> --jq '.object.sha'` (`plan.md:267`); (c) que el comando **no dé 404**
(tag borrado o movido). Si algo no coincide: corregir el SHA en el workflow, volver a correr el test de contrato
(que debe seguir verde: solo mira el formato), y commitear en la misma rama.

### Paso 2 — La revisión que MiniMax no puede dar (otra casa)

Esto es lo que falta de verdad: **una revisión de zona sensible por una casa que no sea MiniMax**, y después el
`confirmar`.

- En una **sesión MiniMax** (`ANTHROPIC_BASE_URL` de MiniMax) la cadena por defecto es `codex,gemini,copilot,minimax`
  (`comun.sh:16-22`). `bash $S/claude-arquitecto.sh revisar soporte-odoo-ci` con Codex con cuota da **APROBADO-PROVISIONAL
  y salida 4** (porque hay zonas tocadas: `claude-arquitecto.sh:1307-1312`), y queda en la cola de pendientes.
  Después, `bash $S/claude-arquitecto.sh confirmar soporte-odoo-ci` usa la cadena `gemini,copilot` (saca a MiniMax y al
  que ya aprobó: `claude-arquitecto.sh:1099-1113`) y **su aprobación es final** (`claude-arquitecto.sh:1300-1304`) →
  salida 0.
- En una **sesión Claude**, la cadena es `claude,claude-api,codex,minimax,copilot` y el `confirmar` usa
  `claude,claude-api` (`claude-arquitecto.sh:1456`).
- **Nunca Codex como confirmador de zona sensible**: comparte proveedor GPT con Copilot y además, si aprobara en
  `confirmar`, se autoaprobaría.

**Qué tiene que mirar el revisor** (checklist de `~/Dev/reports/paquete-codex-10dic.md:157-162`): `permissions:`
explícito y mínimo (`:9-10` → `contents: read` ✔); nada de `pull_request_target` con checkout de código ajeno (aquí
solo hay `push` y `pull_request`, `:3-7` ✔); secretos solo donde hacen falta y nunca impresos en `run:` (aquí no hay
secretos ✔); acciones fijadas por SHA (`:21`, `:25`, `:29` ✔); y nada que pueda silenciar un fallo (el propio contrato
lo prohíbe: `tests/test_ci_workflow.py:62`).

### Paso 3 — Push y PR (⚠️ el remoto importa)

En este worktree hay **dos remotos**:

- `origin` → `https://github.com/buguenocesar92/hefesto-soporte-odoo.git` — **el fork personal**.
- `hefesto` → `git@github.com:Hefesto-spa/hefesto-soporte-odoo.git` — **la organización**.

El push va **por SSH a la org** (`~/.claude/agents/publicador-hefesto.md:16`), o el PR quedaría apuntando al fork:

```bash
cd /home/cesar/ai-worktrees/soporte-odoo-ci
git fetch hefesto
git push hefesto feature/soporte-odoo-ci:feature/soporte-odoo-ci
gh pr create -R Hefesto-spa/hefesto-soporte-odoo \
  --base develop --head feature/soporte-odoo-ci \
  --title "ci: workflow de tests (pytest y node) con acciones fijadas por SHA y dependabot a develop" \
  --body "Añade el workflow de tests (pytest del importador + contrato de CI, node del seed) con las tres acciones fijadas por SHA, y dependabot apuntando a develop. Sin secretos: permissions contents: read y persist-credentials false."
```

Estado verificado hoy en la org: `gh api repos/Hefesto-spa/hefesto-soporte-odoo/git/refs/heads` → `develop 6fe59c1`,
`feature/soporte-odoo-acl e9f9b0d`, `feature/soporte-odoo-integracion-20261206 810c66e`, `main 1298b4a`.
**`feature/soporte-odoo-ci` no existe todavía en la org**: no se ha pusheado nada.

Después: `gh pr checks <n> -R Hefesto-spa/hefesto-soporte-odoo` en bucle (30-60 s entre consultas) y, con la CI verde,
**merge `--merge` (nunca squash)** a `develop` (`publicador-hefesto.md:19-20`).

### Paso 4 — Solo después, el PR #2 (`soporte-odoo-acl`)

Hoy el PR #2 está **OPEN**, base `develop`, `mergeable: MERGEABLE`, `mergeStateStatus: CLEAN`, y
`statusCheckRollup: []` → **0 checks**. Eso es exactamente lo que le impedía fusionar (`plan.md:10`: `ci-github.sh`
daba salida 4, «0 checks»). Con este CI ya mergeado a `develop`:

```bash
cd /home/cesar/ai-worktrees/soporte-odoo-acl
git fetch hefesto && git merge hefesto/develop   # **merge, nunca rebase** (plan.md:271)
git push hefesto feature/soporte-odoo-acl:feature/soporte-odoo-acl
```

y recién ahí `ci-github.sh` del PR #2.

### Trampas conocidas

- `ESTADO.md` y `HANDOFF.md` del repo están viejos (ver 3.4).
- `origin` es el fork: un `git push origin` deja la rama en el sitio equivocado y `gh pr create` falla.
- La rama del ACL está en la org, no en el fork, aunque el remoto `origin` del worktree muestre
  `origin/feature/soporte-odoo-acl`.
- El gate local `mavis-main-gate` exige `AUTORIZAR_MAIN=1` para mergear a `main`; aquí no se toca `main`.

## 5. Qué NO hice y por qué

- **No escribí nada en el repo.** Ni commit, ni push, ni PR, ni merge, ni `amend`, ni `reset`, ni cambio de archivos.
  Solo lectura: `git log/diff/status/merge-base`, `gh pr view`, `gh api` de lectura y `grep`/`Read`.
- **No toqué `/home/cesar/ai-worktrees/soporte-odoo-acl`.** Su merge con `develop` es posterior al merge de este CI.
- **No ejecuté `revisar` ni `confirmar`**: son la revisión de otra casa y consumen cuota de modelo; además, en esta
  sesión MiniMax la approval de zona sensible quedaría provisional.
- **No verifiqué que la CI funcione en GitHub**: no se puede sin pushear, y pushear no estaba autorizado.
- **No borré ni fusioné nada de la cola de `APROBADO-PROVISIONAL`**: no había nada encolado (`sin pendientes`).
- **No corregí la etiqueta «Zona sensible: no» del plan** (`plan.md:4`): el plan sellado es intocable; la corrección
  vive en este informe y en la regla mecánica, que manda.

---

## Estado

**¿puede cerrarse hoy? no — el trabajo está terminado y verificado (tests verdes, SHA de las acciones comprobados
hoy por mí), pero el cierre exige dos pasos que no puedo hacer desde una sesión MiniMax: la revisión de zona sensible
por otra casa y el `confirmar`; y después, el push con `hefesto` (no `origin`), el PR a `develop` y el merge. El
bloqueo es de proceso, no de código: en cuanto Codex tenga cuota y una casa dé la `confirmar`, se cierra en minutos.**
