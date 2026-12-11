# Reporte r2

Commits (sobre origin/bugfix/coolify-supabase-integracion): f569102 (T1), 9343ff1 (T2), 96d05e1 (T3), b93d122 (T4),
cdcd69c (T5 docs), e34af8b (ruff E501 en el docstring del test de la 0015).

- Rojos/verdes de T2, T3 y T4 repetidos en serie con el comando literal, en `verificacion.txt` (el rojo de T3 aparece dos
  veces: el primero falló por una base de restauración equivocada de mi parte, `e751167`; el válido es el segundo).
- Cierre: suite completa, ruff check, ruff format --check, gen_env_example --check, red-team-fuzzer y
  universal-pattern-detector, todos exit 0 (solo avisos MEDIO, sin ALTOS).
- Defecto del plan: el comando `! grep -R CARGA_MAX verificacion.txt` de la Tarea 6 siempre da exit 1, porque
  `verificar.sh` escribe el propio comando (que contiene `CARGA_MAX`) en el archivo. Las únicas coincidencias son
  esas dos líneas del comando; no se usó ninguna variable `CARGA_MAX_*`.
- El segundo comando de la Tarea 1 (árbol limpio) se corrió al final, con todo commiteado: exit 0.
- Cambio fuera de lo literal: se acortó el docstring de `tests/test_personal_data_backfill_migration.py` (E501);
  ninguna aserción tocada.
- Decisión pendiente para César: correos de dominio gratuito como dato personal (ver plan).
