# hefesto-scaffold · muni-p0-perfil-institucion-r4 (10-dic)

PR #267 (feature/muni-p0-perfil-institucion-r2 → develop). Veredicto Opus: APROBADO (revision-2). CI 8ff3e9e: 13/13 verdes.
Sin merge: zona sensible (migración, workflows, .env.example, página con permisos).

Causas de los 9 fallos y corrección (develop manda):
- administrator 302: era el segundo factor (MFA activo por omisión), no un permiso. Test con `auth.two_factor_verified` (patrón de develop). Develop ya concede el permiso vía RolesSeeder.
- último super_admin: el test crea otra cuenta con el rol; la regla queda intacta.
- zona_horaria NOT NULL: `fill([])` no aplica defaults de Filament → `fill(null)`; campo required; el modelo pone America/Santiago en `saving`.
- base caída: el código ya atrapaba; fallaba el cierre de RefreshDatabase sobre la conexión caída. Los tests restauran `database.default` en `finally`.
- pie mutilado (3 tests): el comentario Blade contenía la directiva PHP y Blade la extrae antes de quitar comentarios; se tragaba el <footer>. Comentario corregido y aviso de develop (Ley 21.719) restaurado.
- SinNombresDeOtraEntidadTest: excepción obsoleta borrada (la línea ya no tiene la palabra).

Rojo en GitHub del commit A: 7 fallos exactos previstos (run 48639992350). Verde en B (run 48641295367).
Pregunta abierta para César: ¿perfil editable por administrator o solo super_admin?
