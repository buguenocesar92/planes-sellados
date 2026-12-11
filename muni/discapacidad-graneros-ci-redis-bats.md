# discapacidad-graneros — ci-redis-bats (2026-11-16)

- Objetivo: que `tests/bash/redis-reinicio.bats` corra en el CI en cada PR y push (regresión del 502 del 2026-11-16).
- PR #119 contra `main` (abierto, sin fusionar; el merge lo hace César): https://github.com/muni-graneros/discapacidad-graneros/pull/119
- Commit `9473e8a`: job `redis-reinicio` en `.github/workflows/ci-cd.yml` (en `needs` de `build-and-push`) y `tests/Unit/RedisReinicioEnCiTest.php`.
- CI real del PR (run 43853788718): todo verde; job nuevo 24 s, 4/4.
- Detección real (run 43853858407, rama temporal sin el `rm -f`, ya eliminada): job en rojo, tests 2-4 con `Permission denied`.
- Revisión: Copilot sin cuota; Codex pidió CAMBIOS tres veces (salida 2); Claude Opus aprobó (salida 0, definitiva).
- Discrepancia abierta: Codex quería `runs-on: ubuntu-latest`; se descartó porque los runners hosted no arrancan en la cuenta y el CI va al Xeon por decisión del 12-nov. Evidencia de aislamiento de la VM en el plan sellado.
- Pendiente: merge a `main`; llevar el cambio a `develop` (va 5 commits por detrás); `sops-variables-nuevas.bats` sigue sin correr en el CI.
