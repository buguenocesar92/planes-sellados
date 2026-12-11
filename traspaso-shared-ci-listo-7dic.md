# Traspaso: `shared-ci-listo` (hefesto-laravel-shared)

- **Fecha:** 7-dic-2026 · **Repo:** `Hefesto-spa/hefesto-laravel-shared`
- **Worktree:** `/home/cesar/ai-worktrees/hefesto-laravel-shared-ci-listo`
- **Rama:** `feature/claude-ci-listo` (local, **sin push**) · **Base:** `1b7157c` · **HEAD:** `947a573`
- **Plan sellado:** `/home/cesar/ai-worktrees/hefesto-laravel-shared-ci-listo/.superpowers/minimax/shared-ci-listo/plan.md`
- **Estado del arquitecto:** `/home/cesar/.local/state/minimax-arquitecto/hefesto-laravel-shared-ci-listo-8c35097b6676/shared-ci-listo/`
- **Por qué está parado:** el diff toca `.github/workflows/ci.yml`, que `zonas-sensibles.txt:11` marca como zona sensible. MiniMax no puede aprobarlo (salida 5) y Codex estaba sin cuota hasta el 10-dic 09:37.

---

## 1. Qué hace el cambio

1. Agrega el job `ci-listo` a `.github/workflows/ci.yml:155` (bloque 152-172; la base terminaba en la 151). Es hermano de `test-pgsql:` y no toca los tres jobs previos (`test:13`, `test-mariadb:43`, `test-pgsql:104`).
2. El job se llama **`CI listo`** (`ci.yml:156`) — ese `name` es exactamente el contexto que el ruleset de la org 28886390 exige como `required_status_checks` (`~/Dev/reports/personal/rulesets/org-ci-listo.json`, `rules[0].parameters.required_status_checks[0].context == "CI listo"`, `integration_id 15368`).
3. Corre siempre (`if: always()`, `ci.yml:157`), depende de los tres jobs (`needs: [test, test-mariadb, test-pgsql]`, `ci.yml:158`) y falla si alguno termina en algo que no sea `success` o `skipped` (`ci.yml:167-172`). Los resultados llegan por `env` (`RESULTADOS`, `ci.yml:165`), no interpolados en el script.
4. `runs-on: ubuntu-24.04` (159), `timeout-minutes: 5` (160), `permissions: {}` (161). Es el mismo bloque que ya usa `hefesto-laravel-ui` (`ci.yml:61-79` en su develop), con `needs` ajustado a los tres jobs de shared.
5. `CHANGELOG.md:8-10` agrega `### Cambiado` bajo `## [Sin publicar]` (línea 6).

**Relación con el ruleset:** hoy `hefesto-laravel-shared` **no** está en el ruleset 28886390; aparece en la lista de "quedan FUERA" de `~/Dev/reports/personal/rulesets/ci-listo-repos.md:98`. Este cambio deja el repo listo para que lo sumen, pero **el alta exige que el check exista en `main` y en `develop`** (ver `altas-ci-listo.sh`), no solo en develop.

Estado real verificado hoy: `bash ~/Dev/reports/personal/rulesets/altas-ci-listo.sh hefesto-laravel-shared` → `PENDIENTE hefesto-laravel-shared: main:sin-check develop:sin-check`.

---

## 2. Evidencia

Todo sale de `.superpowers/minimax/shared-ci-listo/verificacion.txt` (espejo idéntico en el estado del arquitecto).

| Verificación | Resultado | Líneas |
|---|---|---|
| Rojo T1 (`check.py` antes del cambio) | `FALLA 1: no hay job ci-listo`, **exit=1** — falla por la razón correcta, no por PyYAML ausente | `verificacion.txt:1-3` |
| Verde T1 (`check.py` después) | `OK: ci-listo agrega ['test', 'test-mariadb', 'test-pgsql'] ; paso correcto en 8 casos; jobs previos intactos; CHANGELOG ok`, **exit=0** | `verificacion.txt:4-6` |
| `actionlint -no-color .github/workflows/ci.yml` | sin salida, **exit=0** | `verificacion.txt:7-8` |
| `red-team-fuzzer .` | diff contra `1b7157cfff9f`, 2 archivos, **0 ALTO, 0 MEDIO**, exit=0 | `verificacion.txt:9-16` |
| `universal-pattern-detector --with-semgrep .` | diff contra `1b7157cfff9f`, **0 archivos analizados**, 0 ALTO/0 MEDIO/0 BAJO, exit=0 | `verificacion.txt:17-24` |

**Qué quedó en el commit** `947a573` ("ci: job agregador «CI listo» que exige el ruleset de la org"): 2 archivos, **+25 / -0** — `.github/workflows/ci.yml` (+21) y `CHANGELOG.md` (+4). Nada más. El árbol está limpio (`git status`: clean). `check.py`, `plan.md` y el resto de `.superpowers/` están ignorados por `.gitignore:2` (`/.superpowers/`), así que no entraron al commit.

**Estado de la máquina de revisiones (importante):**

- `ronda.txt` = 1 y `revisor-1.txt` = `compuertas`: **ningún modelo ha emitido veredicto sobre este diff**. `revision-1.md` es la compuerta mecánica, no una revisión.
- `revision-1.md` dice `VEREDICTO: CAMBIOS` con dos ítems ("falta red-team-fuzzer", "falta universal-pattern-detector"). **Esos dos escáneres sí están en `verificacion.txt`**, pero con mtime posterior (`revision-1.md` 09:47:52, `verificacion.txt` 09:48:28): la compuerta se evaluó antes de que el constructor los anotara y nunca se volvió a correr. Re-correrla debería dar verde; no lo corrí (mandato de solo lectura, y escribe estado).
- `consultas.log`: seis intentos de revisión con Codex hoy — 4 "enfriamiento" (09:48, 10:14, 10:46, 15:47) y 2 "cuota" (16:17, 16:50). `error.tmp` cierra con `ERROR: You've hit your usage limit... try again at Dec 10th, 2026 9:37 AM`.
- `pendientes.tsv` **no tiene ninguna entrada para este slug**: hoy no hay nada en cola, así que `confirmar` **aún no se puede ejecutar** (el script muere con "no hay APROBADO-PROVISIONAL pendiente"). La cola se llena recién cuando una revisión aprueba.

---

## 3. Qué falta para cerrarlo (pasos y comandos literales)

Todos desde el worktree. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

**Paso 1 — Revisión de zona sensible por otra casa (Codex, desde el 10-dic 09:37).**
MiniMax está bloqueado por `zonas-sensibles.txt:11`; Copilot no tiene cuota hasta el 1-ene. La revisión de Codex, al tocar zona sensible, queda **provisional** (`claude-arquitecto.sh:1301-1310`: `encolar codex` + salida 4).

```bash
cd /home/cesar/ai-worktrees/hefesto-laravel-shared-ci-listo
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
ARQUITECTO_CADENA=codex bash $S/claude-arquitecto.sh revisar shared-ci-listo
```
Esperado: `VEREDICTO: APROBADO` + `APROBADO-PROVISIONAL (codex)` y **salida 4**. Si sale 2, hay que volver a construir; si sale 5/6, falta de cuota en toda la cadena.

**Paso 2 — `confirmar` (otra casa, nunca Codex si aprobó Copilot; aquí Codex aprobó, así que confirma Claude).**
Tiene que correrse **en el mismo worktree**, porque `pendientes.tsv` guarda el `realpath` del repo.

```bash
cd /home/cesar/ai-worktrees/hefesto-laravel-shared-ci-listo
bash $S/claude-arquitecto.sh confirmar shared-ci-listo
```
Esperado: **salida 0** (desencola). En una sesión MiniMax haría falta `ARQ_CONFIRMAR_CADENA` explícita.

**Paso 3 — Push de la rama.** El hook `pre-push` de strix-guard está activo en `/home/cesar/Dev/personal/hefesto-laravel-shared/.git/hooks/pre-push`; si bloquea, se reporta y se corrige, **no se rodea** ni se usa `SKIP_PREPUSH`.

```bash
cd /home/cesar/ai-worktrees/hefesto-laravel-shared-ci-listo
git push -u origin feature/claude-ci-listo
```

**Paso 4 — PR a `develop`.** El repo tiene el ruleset de org 28756283 "develop y main protegidas": exige PR (0 aprobaciones, `merge`/`squash`/`rebase` permitidos) y `require_extra_approval_for_unattributed_changes: true`. El commit 947a573 no está firmado, pero **sí queda atribuido** a `buguenocesar92` (commits locales previos como `647b2058` y `1c156651` también figuran `author.login: buguenocesar92` y se fusionaron sin problema), así que no debería pedir aprobación extra.

```bash
gh pr create -R Hefesto-spa/hefesto-laravel-shared --base develop --head feature/claude-ci-listo \
  --title "ci: job agregador «CI listo» que exige el ruleset de la org" \
  --body "Agrega el job agregador «CI listo» (name: CI listo), que es el contexto que exige el ruleset de la org 28886390. Falla si algún job de CI termina en failure o cancelled."
```

**Paso 5 — CI verde antes de fusionar.**

```bash
bash $S/ci-github.sh --repo Hefesto-spa/hefesto-laravel-shared --sha "$(git rev-parse HEAD)"
gh pr checks <N> -R Hefesto-spa/hefesto-laravel-shared
```
`ci-github.sh` debe salir **0** y `gh pr checks` debe mostrar **«CI listo» en verde**. Ojo: en este PR el job nuevo ya existe, así que el check debe aparecer en el propio PR.

**Paso 6 — Merge a `develop`** (merge normal, sin squash; no borrar la rama).

```bash
gh pr merge <N> -R Hefesto-spa/hefesto-laravel-shared --merge
```

**Paso 7 — Que el check llegue a `main`.** `altas-ci-listo.sh` exige el check en **main y develop**; después del merge a develop, `main` sigue sin él. Hay que hacer el release `develop → main` (rama `release/shared-X.Y.Z`, como el PR #25) y el back-merge `main → develop` (como el PR #26). Referencia: en `hefesto-laravel-ui` el commit que agrego el job (`8b2c3f71`) quedó en **ambas** ramas.

**Paso 8 — Alta al ruleset 28886390 (avisando a dev-b6; la aplica Brain).**

```bash
bash ~/Dev/reports/personal/rulesets/altas-ci-listo.sh hefesto-laravel-shared
```
Debe imprimir `ALTA hefesto-laravel-shared` (hoy `PENDIENTE ... main:sin-check develop:sin-check`). Según `reparto-hefesto-6dic.md:43` y `estado-dev-b6-6dic.md:87`, **dev-b6 prepara la entrada y Brain la aplica** (hace falta `admin:org`; ninguna cuenta de esta máquina lo tiene — `gh api orgs/Hefesto-spa/rulesets/28886390` → 404).

Aviso (solo estado y nombres):

```bash
~/.local/bin/avisar-telegram "Hefesto-spa/hefesto-laravel-shared: «CI listo» ya en develop (PR #N, merge <sha>); falta el release a main para el alta al ruleset 28886390"
```

**Paso 9 — Cierre.** Informe corto en `~/Dev/reports/personal/hefesto-laravel-shared-shared-ci-listo.md` y `avisar-telegram "hefesto-laravel-shared: shared-ci-listo aprobado"`.

---

## 4. Riesgos declarados por el plan

- **`merge_group` (el riesgo que nombra el plan, `plan.md:82`):** si el ruleset 28886390 usara merge queue, `ci.yml` necesitaría el disparador `merge_group`, que hoy no tiene (`ci.yml:2-6`: solo `push` y `pull_request` sobre `main`/`develop`). El plan no lo agrega; se haría en un carril aparte y solo si Brain lo confirma. **Dato nuevo:** el snapshot `org-ci-listo.json` (6-dic 17:22) **no tiene regla `merge_queue`**, así que el riesgo parece bajo, pero el ruleset vivo no se puede leer desde esta máquina (404, falta `admin:org`) → que lo confirme quien lo aplique.
- **El job `ci-listo` es un contrato:** si mañana se agrega un job nuevo a `ci.yml`, hay que sumarlo a `needs` (`ci.yml:158`) o el check seguirá verde sin cubrirlo. El comentario en `ci.yml:153-154` lo dice, pero nada lo hace cumplir.
- **El repo no está en el ruleset todavía**, así que el merge de este PR no está bloqueado por el check: si el job nuevo se rompe, el merge entra igual. La protección real llega recién con el alta.
- **El token del workflow:** `permissions: {}` en el job nuevo y `contents: read` global (`ci.yml:9-10`); ningún paso escribe en el repo.
- **Coste de runner:** `runs-on: ubuntu-24.04` hospedado (no el Xeon), acorde a la política de «CI fuera del Xeon» de dev-b6.

---

## 5. Lo que NO verifiqué

- **No re-corrí la compuerta mecánica** que dejó `revision-1.md` en CAMBIOS. Leí que los dos escáneres están en `verificacion.txt` con exit=0 y que el orden de mtimes sugiere que la compuerta quedó desfasada, pero no ejecuté `comprobar-entrega.sh` para confirmarlo (escribe estado; el mandato era solo lectura).
- **No ejecuté la suite del repo** (Pest/PHPStan/Pint). Este diff solo toca YAML y markdown, y el plan lo declara fuera de alcance, pero tampoco hay evidencia de suite completa en `verificacion.txt`.
- **No corrí el workflow en GitHub.** Que el job «CI listo» produzca un check con ese nombre exacto y ese `integration_id` (15368) está inferido del bloque copiado de `hefesto-laravel-ui` y del ruleset, no observado en un run real. El paso 5 lo confirma.
- **No leí el ruleset 28886390 en vivo** (404 sin `admin:org`). Lo que digo de él sale del snapshot `org-ci-listo.json` del 6-dic.
- **No verifiqué que exista merge queue** en ese ruleset (misma limitación de permisos).
- **`universal-pattern-detector` analizado 0 archivos** (`verificacion.txt:20`): su heurística es de código PHP y el diff es YAML+markdown. Su "0 hallazgos" **no es evidencia de nada** sobre este diff; `red-team-fuzzer` sí miró los 2 archivos.
- **No comprobé la CI de `hefesto-laravel-shared` hoy**: no hay ni una rama publicada con este cambio, así que no hay run que mirar.
- **No toqué el repo**: ni commit, ni push, ni PR, ni edición de `verificacion.txt` (que es de solo anexar). El único archivo que escribí es este informe.
- **No verifiqué el resto del estado del slug**: `ESTADO.md` del slug (6-dic 17:29) dice "Rama local ... sin commits ni push" y "falsa alarma, no es urgente" — **está desfasado**: hoy hay un commit (947a573) y lo único que falta es la aprobación. `~/Dev/reports/planes-para-minimax.md:66` marca este slug como "sensible: no", lo que **contradice** la guarda de runtime (`zonas-sensibles.txt:11`); conviene corregir esa fila para que nadie vuelva a intentar cerrarlo con MiniMax.

---

## Estado: ¿puede cerrarse hoy?

**No —** el código está listo y verificado (verde de T1, actionlint, red-team-fuzzer, commit limpio y sin push), pero la aprobación no existe: la zona sensible (`.github/workflows/`) bloquea a MiniMax (salida 5) y Codex estaba sin cuota hasta el **10-dic 09:37**. El 10-dic, con Codex, son tres pasos encadenados: `revisar` (→ provisional, salida 4) → `confirmar` (→ salida 0) → push + PR a develop + CI verde; y el alta al ruleset 28886390 queda para después de que el release lleve el job a `main` (dev-b6 prepara, Brain aplica).
