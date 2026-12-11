# venta-puestos: cierre de la evidencia de los pendientes de seguridad (22-nov-2026)

Rama `bugfix/claude-seguridad-pendientes-20261121`, worktree `/tmp/ai-worktrees/venta-puestos-seguridad-pendientes`.
Base `9ec6406e`, HEAD `34df0da`. Plan sellado `.superpowers/minimax/seguridad-pendientes/plan.md` (revisión 5).
Veredicto del arquitecto (Gemini, ronda 5): **APROBADO** (`revision-5.md`).

Sin push, PR ni deploy: el plan deja esas acciones fuera de alcance.

## Qué se pidió
Cerrar la evidencia de los pendientes de seguridad. El código de las cuatro tareas ya estaba construido y
aprobado en contenido desde la ronda 1; lo que faltaba era la evidencia registrada.

## Qué se cambió
Ninguna línea de `app/`. Los cuatro commits de las tareas ya existían:

- `1277de37` — reglas: `update` y `delete` de inscripciones acotados al municipio de la feria (`app/firestore.rules`).
- `08bf7fc` — `verificarCorreoPropio`: límite propio de 5 llamadas por usuario cada 10 minutos, en transacción.
- `c12dbe77` — el QR no se muestra ni se recuerda para un puesto que ya no está vendido.
- `34df0da` — el comprobante abierto se entera de la anulación y deja de mostrar el QR.

En esta ronda se creó y ejecutó el guion de cierre de evidencia:

- `depurar_verificacion.py` — depura `verificacion.txt`: conserva 20 bloques (línea base, rojos y verdes reales
  de las tareas 1-4, y una única corrida `final` con `exit=0` de cada comando de la batería) y retira 39 bloques
  (segunda y tercera pasada, rojos falsos con `exit=0`, corridas con la base equivocada y una corrida interrumpida).
  Lo retirado quedó en `verificacion-retirada.txt`, bajo la nota `### RETIRADO depurado-revision-3`.
- `cerrar_evidencia.sh` — recorre precondiciones, depuración, las tres marcas `final` y la comprobación final.

## Verificación
- `verificacion.txt` quedó en 870 líneas con 23 bloques: los 2 de `tarea=0`, un rojo real (`exit=1`) y un verde
  (`exit=0`) por tarea, las 3 corridas de batería y las 3 marcas `final`.
- Las tres marcas `final`, contra la base buena `9ec6406e92eb`: `git diff --check` sin salida; `red-team-fuzzer`
  con 9 archivos analizados, 0 ALTO y 0 MEDIO; `universal-pattern-detector` con 4 archivos analizados, 0 ALTO,
  0 MEDIO y 4 BAJO (los mismos de la línea base, ya aceptados en la revisión 3).
- Sin residuos: ni `rojo=1 exit=0`, ni `INTERRUMPIDO`, ni `34df0daf0f27`.
- `depurar_verificacion.py --comprobar` → `COMPROBADO: evidencia limpia`. `comprobar-entrega.sh` → 0.
- Árbol de `app/` limpio, HEAD en `34df0da`.

## Una desviación del guion (y por qué)
La precondición «no hay una verificación en curso» usaba `pgrep -f` sobre la cadena del comando: en esta sesión
el propio proceso del constructor la trae escrita en su línea de comandos, así que el guion se bloqueaba a sí mismo
(`BLOQUEO en verificar-en-curso`). Se acotó a las invocaciones reales de `verificar.sh` (un `bash` ejecutando el
script), con la misma semántica de fallo. Nada más del guion se tocó.
