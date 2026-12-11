# scripts — strix-instalador-aparte-20261103 (PR buguenocesar92/scripts#11)

Fecha: 2026-11-03. Rama `feature/strix-hooks-rango-nuevo-20261031`, push ad5b83a..00c1264 (sin merge).

- Seis bloqueantes reproducidos ejecutando el codigo. Cinco confirmados (1, 2, 3, 5 y 6). El 4 se confirmo en parte: un `sed` que falla aborta el instalador entero y deja un temporal, pero no abre el gate.
- `strix-guard/strix-guard` vuelve byte a byte a origin/main (sha256 da34f9b8…): los pins de la flota no cambian.
- Instalador nuevo `strix-guard/instalar-hooks` + plantilla `strix-guard/hooks/pre-push`: escritura atomica, preflight de pre-push y post-commit, correccion validada del rango y `--not --remotes=${1:?…}`.
- El propagador delega en el instalador y certifica tanto el directorio de hooks efectivo como el versionado. Rechaza un destino fuera del repo, salvo el `.git` comun de un worktree.
- Revision: Copilot dio un APROBADO provisional en la ronda 6, y Claude lo confirmo con un APROBADO en la ronda 8.
- Pendiente (Cesar): re-propagar los hooks de la flota con el propagador, repo por repo; revisar los 36 PRs de flota ya abiertos, que llevan `--not --remotes` sin nombre de remoto; marcar `strix-guard instalar-hook` como obsoleto cuando se pueda re-pinear.
