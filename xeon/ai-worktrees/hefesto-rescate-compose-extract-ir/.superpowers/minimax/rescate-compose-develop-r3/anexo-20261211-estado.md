# Anexo `rescate-compose-develop-r3` (11-dic-2026): qué es este slug y en qué quedó

## Qué es

El carril **ya estaba construido y aprobado**; r3 no reconstruye nada. Deja la evidencia al día con el árbol
actual y vuelve a poner el diff que se revisa en el alcance del carril.

- `rescate-compose-develop` (v1): superado por su propio arquitecto; su `verificacion.txt` quedó con un bloque
  abierto (phpstan cortado el 11-dic 04:06) y su plan exige un verde imposible (Requerimientos en sqlite).
  Ver su anexo.
- `rescate-compose-develop-r2`: veredicto APROBADO del 4-dic 08:50, pero su evidencia es del árbol de
  `9df97d1b` y no cubre el merge posterior `e6e0549c` (merge de `origin/develop@165f2f71`, 4-dic 09:15). Su base
  quedó en `9df97d1b`, así que el diff que se revisaba era el contenido nuevo de develop, no el del carril.
  Ver su anexo.
- **r3**: plan sellado con la base `dfa525561d41f4c6a2ba41883a387660e7debc11` (el arranque del carril, como el
  plan de r2 ya decía: «r2 se sella sobre la base dfa52556») y con los tres commits del carril en el diff:
  `ca88bb7a` (merge de develop), `9df97d1b` (los planes fuera del índice) y `e6e0549c` (merge posterior).

## Crítica del plan

Los críticos de otra casa no respondieron el 11-dic: `copilot` sin cuota, `deepseek` sin saldo, `opus` no se
llama desde una sesión MiniMax, y Antigravity directo tampoco (`agy` agota los siete modelos que prueba la
cadena; `agy2` responde `Individual quota reached ... Resets in 52h34m18s`). Se sella con `ARQ_CRITICA_PLAN=0` y
el porqué queda escrito en el plan (`## Crítica del plan`).

## Evidencia

16 bloques verdes (8 de `tarea=1` y 8 de `final`), todos con `exit=0`, y la copia del espejo coincide byte a byte.

Los dos escáneres se corrieron **con `--base dfa525561d41f4c6a2ba41883a387660e7debc11`**: sin ese argumento
comparan contra `HEAD` y, con el trabajo ya commiteado, analizan 0 archivos. Quedan en el registro cuatro
intentos previos que analizaron cero archivos (son el par anterior, con `exit=0`); Codex los señaló y los
descontó: los válidos son los que usan `--base`.

`composer audit` queda en exit 1 y **no** se exige en este plan: `laravel/framework` 13.45 y `guzzlehttp/guzzle`
8.6.2 tienen avisos publicados el 9 y el 10-dic (develop ya los corrigió con 13.46 y 8.7.0, y esta rama los
hereda por ser una foto de `origin/develop@165f2f71`), y `laravel/mcp` 0.9.4 sigue con avisos también en
develop: lo trae `hefesto/laravel-shared`. Subir la rama al `origin/develop` de hoy son 1151 commits de develop:
es otra carril.

## Revisión

`bash claude-arquitecto.sh revisar rescate-compose-develop-r3` (11-dic) → **Codex, VEREDICTO: APROBADO**, salida 4
(APROBADO-PROVISIONAL: el diff toca zona sensible, `.github/workflows/data-py.yml` de develop y
`.superpowers/minimax/fix-secretos-redirect-fifo/plan.md`, que la ERE `[Ss]ecret` toma por secreto). Queda en
cola: lo confirma otra casa con `claude-arquitecto.sh confirmar rescate-compose-develop-r3`.

## La confirmación no se pudo hacer (11-dic, sin cuota en ninguna casa)

`confirmar rescate-compose-develop-r3` salió 6 tres veces, con la cadena por defecto y con la fijada a mano
(`ARQ_CONFIRMAR_CADENA`):

| Casa | Respuesta (11-dic) |
|---|---|
| `gemini` vía `agy` (cuenta 1) | `SIN CUOTA` en los modelos que prueba la cadena |
| `copilot` | `SIN CUOTA` |
| `claude` (opús, sonnet y `claude-fable-5-2`) | `SIN CUOTA` |
| `claude-api` (crédito de la consola) | `Invalid API key`: la clave de `~/.config/anthropic/arquitecto-api.key` no sirve |
| Antigravity directo `agy2` (cuenta 2) | `Individual quota reached ... Resets in 52h34m18s` |
| `codex` | es el que aprobó; no se autoaprueba |

Lo que queda pendiente es **una sola llamada**: cuando una casa con cuota responda,
`bash claude-arquitecto.sh confirmar rescate-compose-develop-r3` libera la cola y el carril queda APROBADO.

