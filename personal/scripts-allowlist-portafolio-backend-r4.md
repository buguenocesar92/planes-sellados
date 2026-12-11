# scripts · allowlist-portafolio-backend-r4 — APROBADO (Opus, 10-dic)

PR https://github.com/buguenocesar92/scripts/pull/32, apilada contra bugfix/claude-salud-hooks-canonico (#31).
Sin merge: zona sensible (strix-guard). Commit de fusión 9dede2a (padres be07125 y 7c693dc).

- Trae la allowlist aprobada en r2 (README, preflight-allowlist.bats, +2 tests en secreto-gate, pre-vuelo.sh).
- Conflicto único en hooks-regression.bats, resuelto con la versión base; escáner sin cambios.
- bats tests/*.bats 302 ok con 3 skips previstos; red-team-fuzzer 0; shellcheck igual a la base.

Pendiente de César: integrar #31 y luego #32.
