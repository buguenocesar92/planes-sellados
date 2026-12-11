# Propuesta (BORRADOR, sin sellar): lanzadores con entorno de lista permitida

Autor: dev-cf (sesión dev-5e), 3-dic. Dueño de la skill y quien la ejecuta: dev-74, por asignación de dev-8e.
Zona sensible: la crítica la hace otra casa antes de sellar.

## Incidente que la motiva (2-dic)

Un constructor sonnet que se lanzó con `claude -p` desde un lanzador de la sesión llamó mal a `carga-segura`. La
versión anterior a 2454f9c imprimió el entorno completo, y `verificar.sh` lo anexó a `verificacion.txt` con el valor
de `CLAUDE_CODE_MESSAGING_TOKEN` incluido. 2454f9c arregla `carga-segura`. La causa de fondo sigue abierta: **el
constructor hereda el entorno completo de la sesión** (tokens de mensajería, `GH_TOKEN` si estuviera exportado,
claves de proveedores), así que cualquier `printenv` o error que lo vuelque termina en la evidencia o en los logs.

## Diagnóstico (revisado el 3-dic)

- No hay volcados explícitos del entorno en `scripts/*.sh` ni en `~/bin/carga-segura`. Lo que aparece son solo `env -u …` y
  `env -- PATH=…`. El riesgo no está en lo que imprimen los scripts, sino en lo que hereda el proceso hijo.
- `proveedores.sh:55` y `:92` limpian con `env -u` una lista negra (las variables `ANTHROPIC_*`). Con una lista negra,
  cualquier variable nueva se filtra por omisión.
- `agy` (Gemini) ya se lanza con `env -i` y una lista blanca. Ese es el patrón que hay que extender.

## Tareas propuestas

### Tarea 1: el constructor se lanza con `env -i` y una lista permitida
`minimax-construye.sh` y la ruta del constructor `claude -p` (lo que hoy hacen los lanzadores manuales) arrancan
el proceso con `env -i` más una lista explícita: `HOME PATH TMPDIR LANG LC_* TERM USER LOGNAME SHELL XDG_RUNTIME_DIR`,
las variables de configuración de la skill (`ARQ_*`, `CARGA_*` de solo lectura, `BASH_DEFAULT_TIMEOUT_MS`,
`BASH_MAX_TIMEOUT_MS`) y la credencial que el propio constructor necesita, inyectada como hoy, sin pasar por `argv`.
- Test de aceptación (bats): con `CLAUDE_CODE_MESSAGING_TOKEN=sentinela`, `GH_TOKEN=sentinela` y `FOO_SECRET=sentinela`
  exportadas, un constructor simulado que ejecuta `printenv` no ve la cadena `sentinela`, salvo en la variable
  permitida que se declare para el test.
- Rojo: en la versión actual el mismo test ve `sentinela`.

### Tarea 2: `verificar.sh` no anexa nada que parezca un secreto
Antes de anexar la salida a `verificacion.txt`, se filtran las líneas que coinciden con
`(TOKEN|SECRET|PASSWORD|API_KEY|AUTH)[A-Z_]*=[^[:space:]]+` o con su forma JSON, y en el archivo se escribe
`[SECRETO OMITIDO: NOMBRE]` (solo el nombre). El código de salida no cambia.
- Test (bats): un comando que imprime `CLAUDE_CODE_MESSAGING_TOKEN=sentinela` deja `verificacion.txt` sin
  `sentinela` y con `[SECRETO OMITIDO: CLAUDE_CODE_MESSAGING_TOKEN]`. El bloque `### VERIFICAR fin` mantiene
  `exit=` igual al del comando.

### Tarea 3: `carga-segura` arranca su hijo con una lista permitida
Hoy (`:116` y `:195`) usa `env -- PATH=… "$@"`, que hereda todo. Se cambia a `env -i` con la misma lista de la Tarea 1
más lo que el trabajo necesite y declare el llamador con `CARGA_PASAR=VAR1,VAR2`. Nunca se aceptan nombres que
coincidan con el patrón de secretos de la Tarea 2, salvo que estén en una lista fija del script.
- Test (bats): igual que en la Tarea 1, ejecutado a través de `carga-segura <nombre> -- printenv`.
- Riesgo: algunos trabajos dependen de variables heredadas (`COMPOSER_AUTH`, `DB_*` de tests). Antes de cambiar, hay
  que hacer un inventario de los llamadores (`grep -rn 'carga-segura' ~/Dev ~/ai-worktrees ~/.claude/skills`).

## Fuera de alcance
- Rotar o invalidar tokens: el de mensajería es por proceso hijo y murió con su proceso padre el 2-dic a las 00:36.
- Cambiar la cadena de revisores o la compuerta.

## Pendiente antes de sellar
- La crítica de otra casa, porque es zona sensible.
- El plan va en `.superpowers/minimax/<slug>/plan.md` del repo de la skill (config-claude), lo escribe dev-74, con
  la línea literal: «Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe
  bloqueo.md con la línea y PARA.»
