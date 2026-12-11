# Reporte
- Evidencia: verificacion.txt del slug original quedó con un bloque abierto (corrida cortada); toda la evidencia está en el slug `integ-actas-hedgedoc-supabase-r2` (verificar.sh lo exige).
- T1 (ya commiteada antes): receta.bats, .env.example, README. T2: ensayo real OK (seeded_rows=1, tables_after_drop=0, restored_rows=1, restored_files=1). Se corrigió la espera de la base (pg_isready por TCP; el servidor temporal de init daba falso listo).
- T3: catalogo.yaml (digest, ensayo, ensayo_resultado, verificado) + test. T4: CI con shellcheck/bash -n sobre tests/*.sh; .gitleaks.toml solo [allowlist] (gitleaks nuevo rechazaba ambas formas). gitleaks, red-team-fuzzer y universal-pattern-detector: 0 hallazgos.
- Revertido: cambio previo a docs/RESPALDOS.md (fuera de los archivos del plan). Esa doc aún cita `--accept-restored-content`, que restore.py ya no usa: pendiente fuera de alcance.
