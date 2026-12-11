# scripts · mavis-gate-instalador-canonico-r2 — APROBADO (Opus, 10-dic)

PR https://github.com/buguenocesar92/scripts/pull/31 (bugfix/claude-salud-hooks-canonico → main), abierta sin merge:
zona sensible (strix-guard). Commits 5769c90, d3b438a, be07125 sobre a589de9.

- Pin de la flota cf5ef520 (decisión de César 10-dic) en strix-guard/tests/pin-flota.bash; remotos anidados con
  git config (git 2.53). `bats tests/` de main pasa de 4 fallos a 288/288.
- salud-hooks --reparar usa instalar-hooks (canónico) y no la copia embebida vieja; exit 2 ante instalador o escáner
  inexistentes; STRIX_GUARD_ESCANER solo para el instalador.
- Verificación: bats 288 ok, shellcheck limpio, red-team-fuzzer 0; universal-pattern-detector sin cobertura en shell.

Pendiente de César: merge de la PR #31; republicar el pin cf5ef520 en los repos de la flota.
