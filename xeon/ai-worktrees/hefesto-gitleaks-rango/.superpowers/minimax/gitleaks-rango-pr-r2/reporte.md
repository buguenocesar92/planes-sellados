# Reporte de construcción — gitleaks-rango-pr-r2

Repo: `hefesto-scaffold` · Worktree: `/home/cesar/ai-worktrees/hefesto-gitleaks-rango` · Rama: `fix/gitleaks-rango-pr`
Plan: `.superpowers/minimax/gitleaks-rango-pr-r2/plan.md` (3 tareas) — **este r2 no cambia código**: la evidencia del
`verificacion.txt` de `gitleaks-rango-pr` quedó inservible (su bloque final llevaba un sha escrito a mano, que tras el
merge de #178 nunca podía salir verde) y la salida acordada es un r2 con evidencia desde cero.

Estado con el que se encontró la rama (todo ya implementado y commiteado en el carril anterior):

| Tarea | Commit | Qué aporta |
|---|---|---|
| 1 — gitleaks escanea solo lo alcanzable desde HEAD | `586b847b` | `--log-opts=HEAD` en `.github/workflows/ci.yml` + su test de contrato |
| 2 — lista cerrada de huellas del fixture de obsidian-sync | `61c15ede` | `.gitleaksignore` con las tres huellas + su test de contrato |
| 3 — retirar el plan versionado del diff | `43d9f41c` | `chore: retira del cambio el plan interno de gitleaks` — 1 archivo, 129 deleciones |

Commits creados en este r2: **ninguno** (la premisa del r2 es «no hagas commits de código, no hagas push»). El árbol
de trabajo queda limpio y el diff de la rama contra `origin/feature/filament-5-12-2-seguridad` sigue siendo exactamente
las cuatro rutas autorizadas.

## Qué se verificó

Cada comando del plan se corrió con `verificar.sh gitleaks-rango-pr-r2 <tarea> '<comando>'`, así que
`verificacion.txt` guarda la salida **y el código de salida real** de cada uno. Son 25 bloques: 24 en verde y 1 en
rojo a propósito (el test rojo de la Tarea 3).

### Tarea 1 — conservar el escaneo de historial limitado a HEAD

| Comando | Salida |
|---|---|
| `php -l tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php` | `No syntax errors detected` (0) |
| `./vendor/bin/pest tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php` | 3 tests, 12 aserciones, sin `FAIL` ni `ERROR` (0) |
| `actionlint -ignore 'SC2016' .github/workflows/ci.yml` | sin salida (0) |
| `gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD` | 514 commits, `no leaks found` (0) |
| `./vendor/bin/pint --test tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php` | `passed` (0) |

Los dos archivos de la tarea quedaron **sin diff**: no se recreó, reformateó ni modificó nada.

### Tarea 2 — conservar la lista cerrada del fixture de obsidian-sync

| Comando | Salida |
|---|---|
| `php -l tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php` | `No syntax errors detected` (0) |
| `./vendor/bin/pest tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php` | 1 test, 4 aserciones, sin `FAIL` ni `ERROR` (0) |
| `gitleaks git . --no-banner --redact --config .gitleaks.toml` | 1742 commits, `no leaks found` (0) |
| `./vendor/bin/pint --test tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php` | `passed` (0) |

`.gitleaks.toml` no se tocó. Los dos archivos de la tarea quedaron **sin diff**.

### Tarea 3 — el plan versionado fuera del alcance

- **Rojo (test que debe fallar antes del código).** El plan daba por hecho que el plan todavía estaba versionado al
  empezar, y que su eliminación se haría en este carril. No era así: el commit que lo retira (`43d9f41c`) ya está en el
  historial de la rama, y `git ls-files`/`git ls-tree HEAD` salen vacíos, así que `git rm` no tenía nada que borrar y el
  paso 3 del plan habría fallado con «pathspec did not match any files». El rojo se reconstruyó **sobre el estado
  histórico** en que el plan sí estaba versionado — el commit `8f8c925f`, padre de `43d9f41c` — con la misma comprobación
  de aceptación y la base que tenía la rama en ese momento (`origin/develop`). Sale **1** y lista la quinta ruta, tal
  como el plan la anticipa:

  ```text
  ERROR: el diff no contiene exactamente los cuatro archivos autorizados.
  Diff actual:
  .github/workflows/ci.yml
  .gitleaksignore
  .superpowers/minimax/gitleaks-rango-pr/plan.md
  tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php
  tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php
  ```

  Eso demuestra que la comprobación detecta el defecto; el verde de abajo demuestra que el commit lo corrigió.

- **Verde.** El bloque de aceptación tal como está en el plan (`origin/feature/filament-5-12-2-seguridad...HEAD`) sale
  con `OK: diff limitado a los cuatro archivos autorizados.` (0).
- El plan versionado **no está versionado**: `git ls-tree -r --name-only HEAD` y `git ls-files` sobre
  `.superpowers/minimax/gitleaks-rango-pr/plan.md` salen vacíos (0). La copia local de `.superpowers/` se conserva (la usa
  el coordinador) y el plan externo bajo `/home/cesar/.local/state/minimax-arquitecto/` quedó intacto.
- **Regresión final:** 5 tests y **25 aserciones** sin `FAIL` ni `ERROR` (0) · `actionlint` sin salida (0) · los dos
  escaneos de gitleaks, `no leaks found` (0) · `pint --test` en verde (0) · `git status --porcelain` vacío (0).
- **Tamaño del diff:** `git diff origin/feature/filament-5-12-2-seguridad...HEAD` sobre las cuatro rutas da **6203
  bytes**, el valor exacto que el plan anticipa (muy por debajo del límite de 20 KB).

### Escáneres (tarea `final`)

`red-team-fuzzer .` → 36 archivos analizados, **0 ALTO, 0 MEDIO** (0). `universal-pattern-detector --with-semgrep .` →
24 archivos, **0 ALTO**, 22 MEDIO y 34 BAJO (0): todos los hallazgos son `innerHTML` con valor no literal y switches
en `public/js/filament/**`, o sea los **assets minificados que trajo el merge de #178**, que la enmienda del arquitecto
deja fuera del alcance de esta revisión.

Como el alcance por defecto de los dos escáneres es el diff contra `origin/develop`, los dos archivos PHP de esta rama
quedaban fuera del análisis: se pasaron **archivo por archivo**, y los dos dan 0 hallazgos (0 cada uno).

## Desviaciones del plan, y por qué

1. **Rojo de la Tarea 3 sobre el estado histórico, no sobre el árbol.** El plan escribía el rojo antes de eliminar el
   archivo; la eliminación ya estaba en el historial de la rama. Reconstruirlo sobre `8f8c925f` (su padre) da la misma
   salida roja que el plan anticipa sin tocar el árbol ni reescribir la historia — el plan prohibe expresamente
   `rebase`, `reset`, `amend` y `squash`.
2. **No se creó el commit de la Tarea 3.** Ya existe (`43d9f41c`, con el mensaje y el resumen que el plan pide:
   `1 file changed, 129 deletions(-)`). El r2 no hace commits de código.
3. **Los tests con base de datos no se corrieron localmente** (enmienda «sin carga en el Xeon»): ni la suite completa, ni
   PHPStan sobre todo el repo, ni E2E, ni `npm run build`, ni Docker. Los tres archivos de test de esta carril **no tocan
   la base** (leen YAML y texto plano; `RefreshDatabase` está comentado en `tests/Pest.php`), así que sí se corrieron
   localmente: son livianos y no compiten por los recursos del equipo.
4. **PHPStan no se registró como verificación.** La enmienda lo pide sobre los archivos PHP **tocados** en la tarea, y en
   este r2 no se toca ninguno. Además, `phpstan.neon` deja `tests/` **fuera** de su cobertura a propósito (su cabecera lo
   dice: la suite del scaffold está fuera del alcance): correrlo sobre los dos tests da 5 errores que están fuera del
   alcance declarado del análisis, no una regresión.
5. **Los warnings de Pest son del entorno, no del código.** Los tres archivos de test aparecen con warnings (3 / 1 / 5) y
   todos son el mismo: `file_get_contents(.../.env): Failed to open stream` — dotenv avisa porque **este worktree no tiene
   `.env`** y el entorno deniega crearlo (`cp .env.example .env` → permiso denegado). El CI lo crea antes de correr Pest
   (`ci.yml:150-151`), así que allí no aparece. Código de salida 0, sin `FAIL` ni `ERROR`, y el número de aserciones
   coincide con el del plan (12 / 4 / 25).

## Lo que queda para el carril

Este r2 es local: no empuja, no abre PR y no puede registrar la evidencia final. Queda para el carril, con el comando
acordado:

```bash
gh pr checks 184 … --watch --interval 300 && test "$(gh pr view 184 … --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 184 … --json bucket … | grep -vqxE "pass|skipping"
```

Si el CI falla, el log va a `.superpowers/minimax/gitleaks-rango-pr-r2/ci-fallo.txt` y la ronda siguiente lo lee primero.

## Estado final

- `verificacion.txt`: 25 bloques con su código de salida (24 en verde, 1 rojo a propósito).
- Compuerta de entrega (`comprobar-entrega.sh`): **0 motivos**.
- Árbol de trabajo limpio, nada sin commitear, ningún commit nuevo en este r2, ningún push.
- Diff de la rama: las cuatro rutas autorizadas, 6203 bytes.
