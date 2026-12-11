# Pendiente: recordatorios-mvp — 2026-12-09

**Repo:** `~/Dev/personal/recordatorios-mvp` · **Rama:** `bugfix/strix-recordatorios-mvp-2026-10-20`
(sin cambios; 22 commits detrás de `origin/main`)

## Qué estaba a medias

Dos ficheros sin commitear:

- `scripts/hooks/strix-guard.sha256` **modificado**: el pin versionado apuntaba al escáner
  anterior (`be8c47…`) y el escáner instalado vale hoy `da34f9b8…`. El hook `pre-push` compara el
  SHA256 del escáner externo con ese pin y, si no coinciden, **cancela el push** («el escaner no
  coincide con el pin: no se declara limpio»). O sea: el repo no podía publicar nada.
- `.worktrees/` sin ignorar (un worktree local, `pii-fixture`).

## Qué completé

- Versioné el pin vigente del escáner, el mismo valor que pinan el resto de repos del ecosistema
  (verificado contra `~/Dev/scripts/strix-guard/strix-guard`, no de memoria).
- Añadí `.worktrees/` al `.gitignore`, con su porqué.

## Evidencia

- `sha256sum ~/Dev/scripts/strix-guard/strix-guard` → `da34f9b8…`, igual al pin versionado.
- `npm test` → **6 passed, 0 failed** (exit 0).
- El cambio no altera código: no hay comportamiento que probar más allá de la suite.

## Commits

- `c1591d6` — `chore(seguridad): actualiza el pin del escáner strix-guard`
- `11c5995` — `chore(repo): ignora los worktrees locales`

## Qué quedó fuera

- No se tocó el worktree `pii-fixture` ni su rama: es trabajo de otra fecha.
- La rama sigue 22 commits detrás de `origin/main`; no se fusionó nada.
- Sin push, PR, merge, release ni despliegue.
