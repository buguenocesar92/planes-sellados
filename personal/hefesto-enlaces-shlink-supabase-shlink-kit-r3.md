# hefesto-enlaces-shlink-supabase · shlink-kit-r3 (10-dic)

- Plan rN corto (1 tarea), sellado forzado tras 5 rondas Opus (la 5.ª solo menores).
- Commit 09de712: el respaldo exige que la base responda (sonda SELECT 1 por dbtools) y solo reenciende app si estaba corriendo o en restarting. 8 tests bats nuevos; rojo exit 1 (6 not ok), verde 26/26.
- Revisión Opus: APROBADO (revision-2; la 1 fue compuerta mecánica por escáneres faltantes, corridos después).
- PR #3 a develop, abierto sin merge (zona sensible: respaldo de datos personales). CI roja por fallo previo: tests/env_example.bats busca .env.example en la raíz (movido a deploy/ en 14c8ece) → slug shlink-env-example.
- Borrador del 9-dic guardado en git stash («shlink-kit-r3: borrador del constructor del 9-dic …»); crear_red con subredes fijas queda fuera de todo alcance.
