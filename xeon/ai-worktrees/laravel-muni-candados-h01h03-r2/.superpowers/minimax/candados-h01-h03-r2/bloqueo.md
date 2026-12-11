# Bloqueo — Tarea 1, rojo cortado por espera de cupo en carga-segura

El rojo de la tarea 1 (paso 2) no terminó. `carga-segura candados-r2-t1` esperó cupo más de 10 min
(hay otras sesiones en cola: candados-cabeceras-csp, cons-r7-whatsapp-r2, inv-endurecer-predespliegue-r2).
El tope de 600000 ms de la herramienta de shell mató el proceso a medias, así que `verificacion.txt`
quedó con un bloque `### VERIFICAR inicio tarea=1 rojo=1 ...` SIN `fin`.

Según el plan ("Si un bloque queda cortado, se escribe bloqueo.md y se para"), no relancé nada:
- `verificacion.txt` intacto (solo ese `inicio` huérfano; no lo edité).
- Estado del árbol: paso 1 hecho (11 rutas de test/fixtures de 596ab8a en el índice). `src/` sigue en b975e15.
  No se hicieron pasos 3-5 ni ningún commit. Tareas 2, 3 y final sin empezar.

Necesita el arquitecto: slug nuevo o ampliar el tiempo de espera (la herramienta de shell limita a 10 min
y `carga-segura` puede tardar más en cola).
