# seguridad-graneros — endurecimiento tras la auditoría del 2026-11-10

Rama `bugfix/claude-endurecimiento-auditoria` · worktree `/tmp/ai-worktrees/seguridad-endurecimiento`
· base `8d410b63` · plan `.superpowers/minimax/endurecimiento-auditoria/plan.md` (Codex; v1 sellado con
6 tareas, re-planificado a v1 con la tarea 7).

**Revisión del arquitecto: APROBADO-PROVISIONAL** (Codex, zona sensible). La segunda opinión quedó
**pendiente por cuota del proveedor**: Copilot responde «SIN CUOTA/DISPONIBILIDAD» y reinicia una ventana
de 30 min en cada llamada; Gemini queda fuera por entidad (`sin-entidad`: su cuenta es personal y el
código municipal no puede salir del municipio, así que **no** se fuerza con `ARQ_GEMINI_MUNI=1`).

Intentos desde esta sesión, todos con el mismo resultado: 17:58, 18:38, 19:18 y 20:23 — «SIN CUOTA/DISPONIBILIDAD:
copilot-gpt-6.1-sol (enfriamiento 30 min)», con esperas de 6, 11, 40 y 65 minutos entre llamadas: el
límite del proveedor siguió vigente más de dos horas y media. Es un bloqueo técnico de la casa de
copia, no un defecto de la entrega.

Si no entra, la confirma la sesión de Claude (`claude-arquitecto.sh confirmar endurecimiento-auditoria`,
cuya cadena sí incluye a Claude; en esta sesión no se usa Claude).
**Sin push**: el plan lo excluye y la aprobación provisional no habilita publicar.

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 (ALTA) | Los canales de la central exigen `access_panel_admin`: `App\Support\Central\AccesoALosCanales`, en el callback de cada canal | `cd912ec5` |
| 2 (MEDIA) | Tope por RUT en `consulta-folio` (20/h, RUT normalizado con `RutHelper`, llave en HMAC) | `16a2aee7` |
| 3 (BAJA) | Caddy redacta el token de `/vecino/enlace/{token}` además del de ubicación | `0eaee4b2` |
| 4 (BAJA) | El canal de cámaras deja **una** fila de bitácora por IP y hora, no una por 401 | `67f606f8` |
| 5 (ALTA) | `/up` fuera del grupo `web` (sin sesión ni CSRF, con las cabeceras de endurecimiento) y el arranque espera a MariaDB como la app | `76e90080` |
| 6 | Runbook: `panicos:corregir-autoasignados`, `DB_ROOT_PASSWORD` obligatoria y `activitylog:clean --force` | `c279f176`, `5fb11905`, `5eccbaf1` |
| 7 (v1) | El candado del compose aísla `DB_ROOT_PASSWORD` del proceso hijo | `344df6dc` |
| ajustes | Comentario del healthcheck sin repetir el párrafo; el candado del compose, como lo dejó el plan | `b295107c`, `2a74bbaa` |

La app de terreno no se rompe: el token de habilidad `terreno` sigue firmando `terreno.usuario.{id}` y
`turno.{su turno}` — dos casos de regresión explícitos en `tests/Feature/CanalesDeLaCentralSinAccesoAlPanelTest.php`.

## Verificación (en `verificacion.txt`)

- Suite completa en paralelo: **5294 en verde**, 1 risky, 1 skipped, 0 fallos (881 s).
- `pint --test`: limpio. `phpstan analyse --memory-limit=2G`: sin errores (nivel 8).
- `red-team-fuzzer .`: **0 ALTO / 0 MEDIO**. `universal-pattern-detector --with-semgrep .`:
  **0 ALTO / 0 MEDIO** (7 bajos preexistentes: `boot` de 643 líneas, `bootstrap/app.php` como archivo
  gods, un `switch` de 3 ramas).
- Las cuatro verificaciones de la Tarea 6 y la verificación específica de la Tarea 7, en verde.
- El único cambio posterior a la suite completa fue un texto de `docs/DESPLIEGUE.md`; los tests que
  leen esa documentación se volvieron a correr después del cambio, en verde (110).
- Diff: 17 archivos, +810/−40. Árbol de trabajo limpio; todo commiteado.

## Lo que hubo que replanificar (y por qué)

La Tarea 6 del plan v1 deja `DB_ROOT_PASSWORD` **obligatoria** antes de cualquier `docker compose`, y
el candado de `tests/Feature/Strix/ConfiguracionSinSecretosTest.php` comprueba que el compose **no** es
válido sin ella. En una máquina que cumple la Tarea 6 —o sea, cualquier máquina seria— ese candado es
imposible: Laravel exporta la variable al proceso, el `docker compose` hijo la hereda y el compose sale
válido sin ella. Se comprobó que Compose da prioridad al entorno sobre `--env-file` (con la variable
presente el `--env-file` no cambia nada; con la variable vacía, tampoco).

El archivo del test no estaba en el alcance sellado, y la revisión pidió dos veces devolverlo tal como
estaba: con esa versión la suite queda roja y la compuerta de entrega bloquea antes de gastar modelo.
Se documentó el conflicto en `bloqueo.md` y se re-planificó con el arquitecto, que metió el archivo
dentro del alcance (Tarea 7) con el cambio exacto: `Process::env(['DB_ROOT_PASSWORD' => false])` antes
del `Process::run`, sin tocar `docker-compose.yml` ni la exigencia de la variable.

## Pendiente

- La confirmación del APROBADO-PROVISIONAL (bloqueada por cuota de Copilot; la puede hacer la sesión de
  Claude).
- `docs/PENDIENTE.md` §4 sigue diciendo que «el `activitylog:clean` global no borra nada en producción»:
  quedó viejo el 2026-10-02, cuando `24b09cc2` agendó el `activitylog:clean --force` sin actualizarlo.
  Es una desviación **anterior a esta rama** y fuera del alcance sellado (la revisión pidió revertirla),
  así que queda para un plan aparte.
- El plan v2 quedó escrito dos veces en el mismo `plan.md` (salida del arquitecto): cosmético, pero
  conviene mirarlo cuando se lea.
