# hefesto-enlaces-shlink-supabase · shlink-kit-r4 (10-dic)

- PR Hefesto-spa/hefesto-enlaces-shlink-supabase#3 → develop, fusionada (merge f054d77, head 6001916).
- Causa del rojo: no fue el merge de develop (46e416a tiene el mismo árbol que 09de712; la CI ya estaba roja antes).
  1. `tests/env_example.bats` seguía leyendo `.env.example` en la raíz; 14c8ece lo había movido a `deploy/` (tests 37, 40, 41; el 38 pasaba sin comparar nada).
  2. La CI no instalaba `age`: los tests 1-26 de `backup_restore.bats` fallaban en GitHub (en el Xeon `age` está instalado).
- Corrección: los tests apuntan a `deploy/` y se endurecen (grep con estado 1, el compose tiene que existir, las claves sensibles van sin valor); la CI instala `age` y `tests/ci_workflow.bats` comprueba que lo haga antes de la suite.
- Crítica del plan: 2 rondas Opus. Revisión: Opus APROBADO (revision-2). CI: 61/61 bats en verde sobre 6001916.
