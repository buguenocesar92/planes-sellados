# Anexo `rescate-compose-develop-r2` (11-dic-2026): veredicto vigente y por qué se rehízo

## Lo que este slug ya tiene

- Plan sellado, crítico omitido (`critico-plan.txt` = `ninguno`) con el porqué escrito en el plan.
- `verificacion.txt` completo: 760 líneas, 9 verdes de `tarea=1` y 9 de `final`, todos con `exit=0`, y la copia
  en el espejo coincide byte a byte.
- `revision-2.md` (4-dic 08:50): **VEREDICTO: APROBADO**. La compuerta de entrega sigue en verde hoy.

Ese veredicto es del árbol de `9df97d1b`, que era el HEAD el 4-dic a las 06:48.

## Por qué se rehízo en r3

A las 09:15 del 4-dic el HEAD pasó a `e6e0549c` (merge de `origin/develop@165f2f71`), después de que el veredicto
estuviera escrito: **ese merge no lo cubre ninguna evidencia**. Y la base que el script dejó aquí es `9df97d1b`
(`sellar` guarda el HEAD del momento de sellar, y el constructor ya había commiteado), así que el diff que se
revisaba era el contenido nuevo de develop, no el trabajo del carril.

## Revisión del 11-dic (bloqueada por cuota, no por el trabajo)

`bash claude-arquitecto.sh revisar rescate-compose-develop-r2` → salida 5:
`BLOQUEADO: zona sensible, MiniMax no puede aprobar: .github/workflows/data-py.yml`.

Causa, medida el 11-dic 09:40:

| Proveedor | Estado |
|---|---|
| `codex` | sin cuota (enfriamiento de 30 min) |
| `copilot` (auto y `gpt-6.1-sol`) | sin cuota |
| Gemini vía `agy` (cuenta 1) | sin cuota en los siete modelos que prueba la cadena |
| Antigravity directo `agy2` (cuenta 2) | `Individual quota reached ... Resets in 52h34m18s` |
| `claude` (suscripción) | sin cuota |
| `claude-api` (crédito de la consola) | `Invalid API key` (la clave de `~/.config/anthropic/arquitecto-api.key` no sirve) |
| MiniMax | disponible, pero **no puede aprobar zona sensible** |

Además, este carril es sensible por los caminos del diff: `.github/workflows/data-py.yml` (CI de develop) y
`.superpowers/minimax/fix-secretos-redirect-fifo/plan.md` (la ERE `[Ss]ecret` del catálogo de zonas sensibles lo
toma por secreto). Aunque MiniMax tuviera cuota, su aprobación en zona sensible queda provisional.

## `composer audit` (exit 1) no es de este carril

`laravel/framework` 13.45 y `guzzlehttp/guzzle` 8.6.2 tienen avisos publicados el 9 y el 10-dic; develop ya los
corrigió (13.46 y 8.7.0) y esta rama los hereda por ser una foto de `origin/develop@165f2f71`. `laravel/mcp` 0.9.4
sigue con avisos **también en develop** (lo trae `hefesto/laravel-shared`). Subir la rama al `origin/develop` de
hoy son 1151 commits de develop: es otra carril.
