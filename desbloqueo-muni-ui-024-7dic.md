# Desbloqueo `muni-ui-024` — verificación de solo lectura (2026-12-07)

Repo: `Graneros-Municipalidad/dispositivos-graneros` · Worktree: `/home/cesar/ai-worktrees/dispositivos-graneros-muniui024`
Paquete bloqueante: `muni-graneros/laravel-muni-mfa` · Cuenta: `muni-graneros` (nunca `gh auth switch`)

**Veredicto: el desbloqueo NO está hecho.** Publicar `v1.26.4` es **necesario pero no suficiente**: el comando del
paso 2 del plan sigue exiting 2 aunque el tag exista, porque Composer no desbloquea solo el paquete *dependiente*.
Faltan tres cosas del lado del coordinador (dev-9e): **mergear el PR #30, publicar el tag, y re-sellar el plan**
(el paso 2 y el diff del paso 5 tienen que cambiar). Todo está verificado con la API de GitHub y con una prueba
real de Composer; nada se escribió en el repo.

---

## 1. PR #30 de `laravel-muni-mfa` — sigue abierto

Nombre canónico del repo tras el traspaso: `Graneros-Municipalidad/laravel-muni-mfa` (`private: true`,
`default_branch: develop`). La ruta `muni-graneros/laravel-muni-mfa` sigue resolviendo (redirección de la API) y es
la que `ci-github.sh` usa para asignar la cuenta (`graneros-municipalidad|muni-graneros` → cuenta `muni-graneros`).

| Campo de la API (`repos/…/pulls/30`) | Valor |
|---|---|
| `state` | `open` |
| `merged` / `merged_at` | `false` / `null` |
| `mergeable` | `true` |
| `mergeable_state` | **`clean`** |
| `base.ref` | `develop` |
| `head.ref` | `bugfix/claude-mfa-muni-ui-024-20261204` |
| `head.sha` | `f3703332d7f6014f7d4ab6b1af83548a716177c7` |
| `merge_commit_sha` | `e11649234a5b3832de15df88a66b6b57bd9cf668` |
| `reviewDecision` | `null` (nadie revisó; no bloquea el merge) |
| `created_at` / `updated_at` | `2026-12-04T16:38:06Z` (sin movimiento desde entonces) |
| `title` | `fix(deps): acepta laravel-muni-ui ^0.24 (1.26.4)` |

Checks de la cabeza `f3703332` (`commits/f3703332/check-runs`, `total_count: 2`):

| Nombre del check | `status` | `conclusion` |
|---|---|---|
| `Pint + PHPStan + Pest` | `completed` | `success` |
| `Secretos (gitleaks)` | `completed` | `success` |

`gh pr checks 30 -R muni-graneros/laravel-muni-mfa` → ambos `pass`.

Archivos que toca el PR: `CHANGELOG.md` (+6/-0), `composer.json` (+1/-1), `tests/Feature/CompatibilidadConMuniUiTest.php` (+2/-2).

Contexto de integración: `develop` HEAD = `4bc09b0a947876e0972018672b6cb83e9d83c825` (Merge PR #29,
`fix(ci): el token de Composer solo por COMPOSER_AUTH`, mergeado 2026-11-28). **No hay ningún PR abierto hacia
`main`** en este repo → la condición 4a del gate se cumple hoy.

## 2. Tags — la última versión publicada sigue siendo `v1.26.3`; **no existe `v1.26.4`**

13 tags en total (todos `v*`): `v1.26.3`, `v1.26.2`, `v1.26.1`, `v1.26.0`, `v1.25.2`, `v1.25.1`, `v1.25.0`, `v1.24.3`,
`v1.24.2`, `v1.24.1`, `v1.24.0`, `v1.23.0`, `v1.22.0`.

- Más alta publicada: **`v1.26.3`** → commit `492e83183c60a899951a84ef06fc33e3e9a54931`.
- **`v1.26.4` NO existe.** → el desbloqueo no está hecho.
- 11 releases de GitHub (`gh release list`): el más reciente `v1.26.3` (2026-11-24T11:57:47Z, marcado `Latest`).
  No todos los tags tienen release, pero las últimas 4 versiones (`v1.26.0`…`v1.26.3`) sí.
- `v1.26.3` es un **tag anotado**: objeto `716a55d6a2b2ea3b47f8695870bf49281a040270`, mensaje
  `1.26.3: acepta laravel-muni-ui ^0.23`, tagger `buguenocesar92`, fecha `2026-11-24T11:56:42Z` — es decir, 5 s
  después del merge `492e8318` (el commit de merge del PR #28).

## 3. `composer.json` de `laravel-muni-mfa` — `^0.24` **no** está en `develop`

- Rama por defecto `develop`, `composer.json:26`:
  `"muni-graneros/laravel-muni-ui": "^0.19 || ^0.20 || ^0.21 || ^0.22 || ^0.23"` → **no acepta `^0.24`**.
- Cabeza del PR (`f3703332`), `composer.json:26`:
  `"muni-graneros/laravel-muni-ui": "^0.19 || ^0.20 || ^0.21 || ^0.22 || ^0.23 || ^0.24"` → sí lo acepta.
- `composer.json:25` en ambas ramas: `"muni-graneros/laravel-muni-shared": "^1.23"` (el PR no lo toca).
- El PR no cambia la versión declarada del paquete (la versión la da el tag); el `CHANGELOG.md` del PR ya trae el
  bloque `## [1.26.4] - 2026-12-04` con «Acepta `muni-graneros/laravel-muni-ui` `^0.24`».

O sea: `^0.24` entra a `develop` **solo cuando se mergee el PR #30**. Hoy `develop` no lo tiene.

## 4. Estado del slug en su worktree

Worktree `/home/cesar/ai-worktrees/dispositivos-graneros-muniui024`, rama `chore/claude-muni-ui-024-20261206`,
HEAD `0b86bcea21c77a578f90c984dea068014bd23550`.

`git log --oneline -3`:
```
0b86bce test(deps): candado de laravel-muni-ui 0.24 y tema republicado
0938b67 Merge pull request #154 from Graneros-Municipalidad/fix/shared-version-coherente
293d0fd fix(cableado): el paquete compartido vuelve a la versión que exige el composer.json
```
`git status --short` → `?? ESTADO.md` (única entrada; archivo sin seguimiento).

`bloqueo.md` (`.superpowers/minimax/muni-ui-024/bloqueo.md`, 128 líneas) — motivo, error literal (rc 2),
diagnóstico, por qué no se puede sortear dentro del plan, estado en que queda el worktree, «qué desbloquea este
slug» (3 puntos) y la tabla de comandos. Todo lo que afirma coincide con lo verificado: el PR #30 sigue abierto y
sin tag.

`ESTADO.md` (raíz del worktree, sin seguimiento) — dos entradas: la pausa del 6-dic y el bloqueo del 7-dic. Su
línea 10 dice: *«Reanudar: publicar `laravel-muni-mfa v1.26.4`, **re-sellar el plan** (el `diff` del paso 5 tiene
que admitir ese paquete) y relanzar desde el paso 2.»*

`verificacion.txt`: el rojo del paso 1 está registrado (`### VERIFICAR fin tarea=1 rojo=1 exit=1`, 6 failed /
4 passed). De la verificación final, hoy fallan dos: el diff de la lista de archivos (exit 1 — pasos 3 a 7 sin
hacer) y `test -z "$(git status --porcelain)"` (exit 1 — por el `ESTADO.md` sin seguimiento, no por trabajo hecho).

Estado del manifiesto y del lock en el worktree:
- `composer.json:25` `"muni-graneros/laravel-muni-mfa": "^1.26"` · `:26` `"muni-graneros/laravel-muni-shared": "^1.27.3"` · `:27` `"muni-graneros/laravel-muni-ui": "^0.19"`.
- `composer.lock`: `mfa v1.26.2` · `shared v1.27.3` · `ui v0.19.0`.
- `composer.json:99-124` (`repositories`): `laravel-muni-mfa`, `muni-ui`, `muni-shared` y `muni-candados` son de
  tipo **`vcs` con `no-api: true`** → Composer lee los tags del propio repo de GitHub, **sin esperar a Packagist**.

---

## 5. HALLAZGO NUEVO (lo que faltaba): publicar `v1.26.4` **no basta** — el paso 2 del plan sigue dando rc 2

Verificado empíricamente con los **paquetes reales**, en un proyecto aparte (no se tocó el repo; el proyecto de
prueba se borró al terminar).

Reproduje exactamente la forma del bloqueo: raíz con `muni-graneros/laravel-muni-mfa: ^1.26` y
`muni-graneros/laravel-muni-ui: ^0.19 || ^0.23`, lock con mfa `v1.26.2` (que exige ui `^0.19 || ^0.20 || ^0.21 || ^0.22`)
y ui `v0.19.0` — y con **`laravel-muni-mfa v1.26.3` visible en el pool y compatible** (acepta `^0.23`).

**(a) Solo nombrando `ui` → rc 2**, aunque exista una versión nueva de mfa que ya serviría:

```
$ composer update muni-graneros/laravel-muni-ui:0.23.1 --dry-run
Your requirements could not be resolved to an installable set of packages.

  Problem 1
    - Root composer.json requires muni-graneros/laravel-muni-ui ^0.19 || ^0.23, found muni-graneros/laravel-muni-ui[v0.19.0, v0.23.0, v0.23.1] but these were not loaded, likely because it conflicts with another require.
  Problem 2
    - muni-graneros/laravel-muni-mfa is locked to version v1.26.2 and an update of this package was not requested.
    - muni-graneros/laravel-muni-mfa v1.26.2 requires muni-graneros/laravel-muni-ui ^0.19 || ^0.20 || ^0.21 || ^0.22 -> found muni-graneros/laravel-muni-ui[v0.19.0, ..., v0.22.4] but it conflicts with your temporary update constraint (muni-graneros/laravel-muni-ui:0.23.1).

Use the option --with-all-dependencies (-W) to allow upgrades, downgrades and removals for packages currently locked to specific versions.
RC=2
```

Es **el mismo error** que dejó bloqueado el slug, con `0.23.1` en vez de `0.24.0`: Composer **no desbloquea** el
paquete dependiente por su cuenta, aunque exista una versión nueva compatible. Publicar `v1.26.4` no cambia esto.

**(b) Nombrando los dos → rc 0** (mfa se desbloquea y toma la versión más alta compatible):

```
$ composer update muni-graneros/laravel-muni-ui:0.23.1 muni-graneros/laravel-muni-mfa --dry-run
  - Installing muni-graneros/laravel-muni-ui (v0.23.1)
  - Installing muni-graneros/laravel-muni-mfa (v1.26.3)
RC=0
```

**(c) `--with-dependencies` NO sirve** (rc 2, mismo error): mfa es *dependiente* de ui, no dependencia de ui.

**Traducción al slug.** El paso 2 del plan tiene que ser:

```
composer update muni-graneros/laravel-muni-ui:0.24.0 muni-graneros/laravel-muni-mfa
```

(sigue sin `-w`/`-W`; con `v1.26.4` publicado, Composer escogerá mfa `v1.26.4`, la más alta que satisface `^1.26` y
acepta ui `^0.24`). `laravel-muni-shared` y `laravel-muni-candados` **no se mueven**: mfa v1.26.4 sigue exigiendo
`laravel-muni-shared ^1.23` y el lock ya tiene v1.27.3.

**Consecuencia para el paso 5.** El diff del plan (`map(select(.name!="muni-graneros/laravel-muni-ui"))`) va a fallar,
porque `mfa` pasa de `v1.26.2` a `v1.26.4` en el lock. El plan tiene que **excluir también
`muni-graneros/laravel-muni-mfa`** de ese diff, o mejor: comprobar explícitamente que mfa queda en `v1.26.4` y que
`shared`/`candados` no cambian.

---

## 6. Pasos para el coordinador de muni (dev-9e) — literales

Contexto: usar siempre `GH_TOKEN="$(gh auth token --user muni-graneros)"`; **nunca** `gh auth switch`.

### Paso 1 — Mergear el PR #30 (con la compuerta de CI)

```bash
# 1.a) Verificar el verde de la cabeza
GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks 30 -R muni-graneros/laravel-muni-mfa
# esperado: "Pint + PHPStan + Pest  pass" y "Secretos (gitleaks)  pass"

# 1.b) Compuerta de CI (espera a que el sha exista en GitHub; exit 0 = todo verde)
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh \
  --repo Graneros-Municipalidad/laravel-muni-mfa \
  --sha f3703332d7f6014f7d4ab6b1af83548a716177c7 --intervalo 120
# esperado en la última línea: "...: 2 checks, 2 verdes, 0 no verdes, 0 pendientes" y rc 0

# 1.c) Condición 4a + base developed + head intacto (gate del ecosistema)
GH_TOKEN="$(gh auth token --user muni-graneros)" bash -c \
  '. /home/cesar/Dev/scripts/ci-xeon/gate-8a51.sh
   gate_4a_condicion laravel-muni-mfa &&
   gate_base_desarrollada laravel-muni-mfa 30 &&
   gate_head_intacto laravel-muni-mfa 30 f3703332d7f6014f7d4ab6b1af83548a716177c7 &&
   echo GATE_OK'

# 1.d) Merge con --match-head-commit
GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr merge 30 -R muni-graneros/laravel-muni-mfa \
  --merge --match-head-commit f3703332d7f6014f7d4ab6b1af83548a716177c7

# 1.e) El merge a develop dispara la CI otra vez (ci.yml corre en push a develop):
#      esperar el verde del commit de merge ANTES de taguear
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh \
  --repo Graneros-Municipalidad/laravel-muni-mfa --sha <MERGE_SHA> --intervalo 120
```

### Paso 2 — Publicar el tag `v1.26.4`

Precedente exacto (v1.26.3): tag **anotado** sobre el **commit de merge** del PR (no sobre la cabeza del PR),
creado 5 s después del merge. Tagger del precedente más reciente (`laravel-muni-ui v0.24.0`, 2026-12-01):
`muni-graneros <desarrollo@municipalidadgraneros.cl>` (el v1.26.3 de mfa lo tagueó `buguenocesar92`).

```bash
cd /home/cesar/Dev/muni/laravel-muni-mfa
git fetch origin develop
MERGE_SHA=$(GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr view 30 -R muni-graneros/laravel-muni-mfa \
  --json mergeCommit --jq .mergeCommit.oid)

git -c user.name=muni-graneros -c user.email=desarrollo@municipalidadgraneros.cl \
    tag -a v1.26.4 "$MERGE_SHA" -m "1.26.4: acepta laravel-muni-ui ^0.24"

git push origin refs/tags/v1.26.4      # solo ese ref, no --tags

# Release de GitHub (las 4 últimas versiones lo tienen)
GH_TOKEN="$(gh auth token --user muni-graneros)" gh release create v1.26.4 -R muni-graneros/laravel-muni-mfa \
  --title "v1.26.4" --notes "1.26.4: acepta laravel-muni-ui ^0.24" --target "$MERGE_SHA"
```

Trampas:
- `core.hooksPath = .githooks` → el `pre-push` (strix-guard) corre **también** en el push del tag. **No** usar
  `--no-verify`. El clon local tiene `M .githooks/strix-guard.sha256` sin commitear; el gate lee el pin del working
  tree, así que si el pin está desactualizado respecto del binario el push se bloquea (es lo correcto: se actualiza
  el pin, no se salta el hook).
- `git push --tags` subiría los 13 tags locales: usar el refspec explícito `refs/tags/v1.26.4`.
- El tag debe ir sobre el **commit de merge**, no sobre `f3703332`: así el release incluye lo que hay en `develop`
  (igual que hizo `v1.26.3`).

### Paso 3 — Verificar que el tag quedó publicado (criterio de aceptación)

```bash
# 3.a) El tag existe y peels al commit
git ls-remote --tags https://github.com/muni-graneros/laravel-muni-mfa.git 'v1.26.4*'
# esperado: dos líneas -> refs/tags/v1.26.4  y  refs/tags/v1.26.4^{} <sha del commit>

# 3.b) El release existe
GH_TOKEN="$(gh auth token --user muni-graneros)" gh release view v1.26.4 -R muni-graneros/laravel-muni-mfa

# 3.c) Composer lo ve como la versión más alta (los repos son vcs/no-api: se lee el tag del repo, sin Packagist)
cd /home/cesar/ai-worktrees/dispositivos-graneros-muniui024
bash /home/cesar/ai-worktrees/dev26/composer-muni.sh show --all muni-graneros/laravel-muni-mfa | head -5
# esperado: v1.26.4 como la más alta estable

# 3.d) Prueba de fuego: el comando que fallaba, ahora en modo seco
bash /home/cesar/ai-worktrees/dev26/composer-muni.sh update \
  muni-graneros/laravel-muni-ui:0.24.0 muni-graneros/laravel-muni-mfa --dry-run --no-interaction --no-scripts
# esperado: rc 0, con "muni-graneros/laravel-muni-mfa (v1.26.4)"
```

### Paso 4 — Re-sellar el plan (falta; es del arquitecto, no del constructor)

El plan sellado vive en `.superpowers/minimax/muni-ui-024/plan.md` del worktree. Hoy su `## Fuera de alcance`
declara intocable `laravel-muni-mfa` y su paso 5 exige que **solo** cambie `muni-graneros/laravel-muni-ui`. Los tres
cambios que tiene que absorber:

1. **Paso 2**: el comando de actualización debe ser
   `composer update muni-graneros/laravel-muni-ui:0.24.0 muni-graneros/laravel-muni-mfa`
   (probado: sin nombrar mfa sale rc 2 aunque exista `v1.26.4`).
2. **Paso 5**: el diff del lock debe excluir `muni-graneros/laravel-muni-mfa` (o comprobar que queda en `v1.26.4`),
   porque mfa pasa de `v1.26.2` a `v1.26.4`.
3. **Fuera de alcance**: `laravel-muni-mfa` deja de ser intocable (es un cambio de **versión dentro del lock**, no una
   edición del paquete).

Sellado (desde la raíz del worktree; `sellar` fija `base.txt` con `git rev-parse HEAD`, que debe quedar en `0b86bce`):

```bash
cd /home/cesar/ai-worktrees/dispositivos-graneros-muniui024
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh sellar muni-ui-024
```

Requisitos para que el `sellar` no falle: el plan debe seguir terminando en `PLAN_LISTO`, traer la sección
`## Patrones de diseño (Refactoring Guru)` (compuerta de patrones) y tener `BRIEF.md` de ≤ 35 líneas si existe.
El `sellar` corre la crítica de otra casa antes de congelar y **limpia rondas y revisiones**: hay que volver a
correr `revisar` después.

### Paso 5 — Relanzar el slug desde el paso 2

El paso 1 ya está hecho (test de aceptación commiteado en `0b86bce`, rojo registrado en `verificacion.txt`); los
pasos 3 a 7 no se hicieron. Relanzar el constructor sobre el plan re-sellado:

```bash
cd /home/cesar/ai-worktrees/dispositivos-graneros-muniui024
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh muni-ui-024
```

### Paso 6 — Antes de la verificación final: `ESTADO.md` sin seguimiento

`test -z "$(git status --porcelain)"` (verificación final del plan) sale **1** hoy por el `ESTADO.md` sin
seguimiento, no por trabajo hecho. Lo más limpio es el exclude local del worktree, que no se versiona y no altera
la lista de archivos que el plan exige en el paso 7:

```bash
echo 'ESTADO.md' >> "$(git rev-parse --git-common-dir)/info/exclude"
```

---

## 7. Si el desbloqueo ya estuviera hecho

**No lo está.** Con lo verificado hoy:

| Punto | Estado real |
|---|---|
| PR #30 | `state: open`, `merged: false`, `mergeable_state: clean`, CI verde (2/2) |
| Tags | 13 tags; la más alta es `v1.26.3`; **`v1.26.4` no existe** |
| `develop` de laravel-muni-mfa | `composer.json:26` = `^0.19 … ^0.23` (**sin `^0.24`**) |
| Slug | HEAD `0b86bce` (solo paso 1), `?? ESTADO.md`, bloqueado |

Y aunque se mergease y se publicara el tag hoy, **el slug no se podría relanzar tal cual**: el paso 2 del plan
seguiría dando rc 2 (probado en §5). Hacen falta los tres: merge, tag y re-sellar el plan.

## 8. Comandos fallidos y salidas literales

- Ningún comando de lectura falló. Las dos salidas con rc≠0 son las pruebas deliberadas del §5 (rc 2 con el
  `Problem 2` transcrito arriba) y el rc 0 del caso que funciona.
- `gh pr checks 30`, `gh api …/pulls/30`, `…/tags`, `…/releases`, `…/commits/{sha}/check-runs`,
  `…/contents/composer.json` y los `git log/status` del worktree: todos ok.
- Sin secretos en ninguna salida: los tokens se tomaron con `gh auth token --user muni-graneros` y se pasaron por
  `GH_TOKEN`; `composer-muni.sh` (wrapper del phar verificado por sha256) mantiene el token fuera de stdout.
- El proyecto de prueba usado en §5 (`/home/cesar/Dev/.scratch-mfa-test`) se eliminó al terminar.
