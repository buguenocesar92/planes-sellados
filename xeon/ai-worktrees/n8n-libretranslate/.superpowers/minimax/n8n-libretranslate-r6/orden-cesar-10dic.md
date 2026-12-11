# Orden vigente para el carril c15 (copia del brief del 10-dic)

# Carril de cierre de planes — instrucciones (César, 10-dic: «solo Claude Opus + modelos baratos, máximos subagentes, planes de inicio a fin con pasos ultra detallados»)

Eres el ARQUITECTO (Opus) de un carril. Tu entrada es un TSV con columnas:
ruta	rama	repo	categoria	sensible	commits_unicos	resumen
Todas las filas de tu archivo pertenecen a los mismos repos: ninguna otra sesión de esta tanda los toca.

## Reglas fijas
- Lee ~/.claude/skills/minimax-con-arquitecto-claude/SKILL.md (flujo, salidas de `revisar`) y el CLAUDE.md/AGENTS.md del repo antes de tocarlo.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Usa siempre `git -C <ruta>` y `gh ... -R <repo>`; no uses `cd` (un hook lo bloquea).
- Repos de `Graneros-Municipalidad/*`: `GH_TOKEN="$(gh auth token --user muni-graneros)" gh <cmd> -R <repo>`. Nunca `gh auth switch`. Nunca mezclar entidades.
- `bash /home/cesar/Dev/scripts/sesion estado <ruta>` antes de tocar; si hay marcador ajeno de hoy con PID vivo (`ps -p`), salta esa fila y repórtala.
- Tú NO editas código. Escribes planes, sellas, revisas y publicas. El código lo escribe un subagente `implementador-tdd` (Sonnet) lanzado con la herramienta Agent; trabajo mecánico → `formateador` (Haiku). Si la herramienta Agent no está disponible, sella los planes y reporta los slugs para que el orquestador lance los constructores.
