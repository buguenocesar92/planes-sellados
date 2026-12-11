# Anexo del carril `deps-menores` — estado real del carril y lo que falta

Anotación para el arquitecto. No es el plan (el plan sellado está en
`~/.local/state/minimax-arquitecto/control-acceso-graneros-deps-menores-b5baba7238c7/deps-menores/`
y en `.superpowers/minimax/deps-menores/plan.md`, versión 2).

## 1. El carril NO está mergeado en `develop`

- `git merge-base --is-ancestor 7fe5c38 origin/develop` → **no** está.
- `git merge-base --is-ancestor c5ed81f origin/develop` → **no** está.
- El trabajo sigue sin integrar: `origin/develop` conserva el candado viejo
  (`laravel-muni-mfa` `v1.26.2`, `laravel-muni-ui` `v0.22.2`, `filament/filament` `v5.12.3`,
  `livewire/livewire` `v4.4.10`) y los tests siguen fijando `v1.26.2`/`v0.22.2` a la
  referencia exacta.
- Los assets republicados tampoco están: `public/vendor/muni-ui/filament.css` y los assets
  de Filament 5.12.5 (`public/js/filament/**`) difieren entre `origin/develop` y `7fe5c38`.

O sea: **no hay trabajo integrado que cerrar**. Falta lo que siempre faltó: la evidencia
de CI, porque el commit nunca se publicó.

## 2. La rama nunca se publicó

`git ls-remote --heads origin` no lista `chore/claude-deps-menores-20261206`. El upstream
configurado (`origin/dependabot/composer/develop/menores-cb171b7516`) está `[gone]`: el PR
#199 se cerró. Sin push no hay checks y `ci-github.sh` no puede cerrar en verde para
`7fe5c38`.

## 3. El base del carril está vencido (esto es lo importante antes de publicar)

El plan fija `c5ed81f` (la rama de Dependabot del PR #199) como base de comparaciones, y
`base.txt` = `d6df328` (el `develop` del 6-dic). Hoy `develop` ya no está ahí:

| Paquete | `origin/develop` (hoy) | PR #207 abierto (`8862815`) | Carril `7fe5c38` |
|---|---|---|---|
| laravel/framework | `v13.46.0` (PR #206, mergeado hoy) | `v13.46.0` | `v13.45.0` **↓ downgrade** |
| livewire/livewire | `v4.4.10` | `v4.4.12` | `v4.4.11` **↓ detrás** |
| filament/filament | `v5.12.3` | `v5.12.5` | `v5.12.5` |
| muni-graneros/laravel-muni-ui | `v0.22.2` | `v0.22.4` | `v0.22.4` |
| muni-graneros/laravel-muni-mfa | `v1.26.2` | `v1.26.3` | `v1.26.3` |
| muni-graneros/laravel-muni-shared | `v1.27.3` | `v1.28.0` | `v1.27.4` |

Consecuencias:

- `git merge-tree d6df328 origin/develop 7fe5c38` → **conflicto en `CLAUDE.md` y en
  `composer.lock`** (las dos rutas que el carril toca).
- Resolver el lock tomando «theirs» deja `laravel/framework` en `v13.45.0`, es decir
  **degrada** el repo respecto de `develop` (que ya va en `v13.46.0` por el PR #206).
- El PR #207 (Dependabot, abierto, `MERGEABLE`) ya sube el mismo grupo «menores» sobre el
  `develop` actual: es el reemplazo natural del #199, no el carril.

**Recomendación:** rehacer el carril sobre el head del PR #207 (`8862815`), actualizando
los tres pines de `CLAUDE.md` (`laravel/framework v13.46.0`, `livewire/livewire v4.4.12`,
`filament/filament v5.12.5`) y republicando los assets de Filament 5.12.5 y el tema de
`muni-ui` 0.22.4 desde ese lock. Los tests de serie (`v1.26.x` / `v0.22.x` con mínimo) ya
quedan bien con ese lock: no hay que volver a tocarlos.

## 4. Evidencia anexada en esta ronda (Tarea 3)

Todo por `verificar.sh`, con salida real en `.superpowers/minimax/deps-menores/verificacion.txt`:

- diff y árbol contra `c5ed81f`: `### VERIFICAR fin tarea=final rojo=0 exit=0`
- `red-team-fuzzer --base c5ed81f .`: 0 ALTO, 0 MEDIO → `exit=0`
- `universal-pattern-detector --with-semgrep --base c5ed81f .`: sin ALTO → `exit=0`

Tarea 1: cumplida sin cambios nuevos (`HEAD` = `7fe5c38`, árbol limpio, `composer.json`
intacto, lock con mfa `v1.26.3` / ui `v0.22.4`, tabla de `CLAUDE.md:278-280` correcta).

Tarea 2: bloqueada, ver `bloqueo.md`.
