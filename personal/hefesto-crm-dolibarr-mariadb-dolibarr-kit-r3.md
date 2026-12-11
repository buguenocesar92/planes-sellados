# hefesto-crm-dolibarr-mariadb — dolibarr-kit-r3 (10-dic-2026)

- Veredicto: APROBADO por Opus (`revision-2.md`, ronda 2). La ronda 1 fue solo de compuerta: la Tarea 6 se registró como `final`, como manda el plan (ver `compuerta-apagada-20261210.md`).
- Rama local `feature/minimax-integracion-grupo-a-dolibarr-r3` (worktree `~/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb`), commits 8f7510c, ab1dbdc, be49e07, 502919b, 31c08e1.
- Cierra las 6 objeciones de la revisión 1 de r2: el ensayo real firma con un par efímero; la firma offline usa el CLI; aviso «SIN FIRMA» por stderr; la clave nace 0600 en `certs/respaldo-firma.pub`; ventana de impacto y comentario de gitleaks.
- Evidencia: bats 46/46 sin skips, ensayo real con Docker en verde, ruff F, fuzzer y detector sin hallazgos altos, gitleaks limpio.
- **Sin publicar:** el remoto `Hefesto-spa/hefesto-crm-dolibarr-mariadb` no tiene `develop` (solo `main`). Zona sensible (respaldo firmado): cuando haya PR, queda sin merge hasta que otra casa confirme.
- Pendiente fuera de alcance: conectar `extraer_tar_seguro` a `scripts/restore.py:184-187`; la contradicción en `docs/CONTRATO-RESPALDO.md:179-182`; el `# noqa` mal escrito en `scripts/respaldo_firma_cli.py:103`.
