# hefesto-tareas-vikunja-supabase — integracion-r2 (+ integracion-r3), 10-dic-2026

- Rama `feature/minimax-integracion-vikunja-8dic`, PR #9 a `develop`: https://github.com/Hefesto-spa/hefesto-tareas-vikunja-supabase/pull/9
- `integracion-r2`: APROBADO por Opus (ronda 3). Commits 4eeac8d, aa24524, 891a5ec, 7d119df, bdbfa72.
- `integracion-r3` (CI sin PyYAML: la suite fallaba en GitHub): APROBADO por Opus (ronda 3). Commit a780585.
- CI de la PR #9 sobre a780585: verde (validación y Trivy).
- Sin merge: toca el contrato de respaldo y la herramienta de despliegue (Coolify y su token): zona sensible.
- Decisiones del arquitecto: el render de `deploy/compose.yaml` del plan era imposible (variables obligatorias vacías
  a propósito): se verificó con valores sintéticos (compuerta apagada documentada). semgrep marcó `os.chmod(…, 0o755)`
  en `tests/puerta_rota.py`: pasa a 0o600.
- Riesgo conocido (decide César): `revisar_binds` no detecta volúmenes con nombre con `driver_opts` `o: bind`.
