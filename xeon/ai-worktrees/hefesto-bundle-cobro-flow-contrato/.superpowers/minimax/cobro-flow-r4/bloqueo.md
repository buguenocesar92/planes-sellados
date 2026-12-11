# Bloqueo cobro-flow-r4 (4-dic, ~02:20)

Tareas 1 y 2 construidas por Codex, en verde y commiteadas (e4469e4, 06ebd62). Verificaciones finales 4, 5 y 6
registradas con exit=0. La final 1 dejó un bloque abierto; las finales 2 y 3 no se corrieron.

## Causa

La final 1 (`~/bin/carga-segura r4-estaticos -- env LC_ALL=C bats ...`) estuvo ~20 min en la cola de carga-segura
sin arrancar nunca. Log de carga-segura, cada minuto:

    2026-12-04 02:18:29 r4-estaticos espera: sesión sin holgura de memoria (38G bajo el tope, presión 19%)

El shell del orquestador tiene un tope de 10 min en segundo plano. A las 02:18:30 maté solo el proceso carga-segura
(pid 4126743, nunca llegó a lanzar bats) para que verificar.sh cerrara el bloque con su código real, pero su `sleep 60`
huérfano mantuvo abierto el pipe y el harness mató el grupo de verificar.sh antes de que anexara el `fin`.

Error literal de verificar.sh ahora:

    verificar.sh: bloque abierto en verificacion.txt (línea 57: ### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r4-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.
    exit=65

## Para seguir

- Nuevo slug (cobro-flow-r5) con la evidencia de r4 rehecha, o las finales 1–3 en una sesión sin tope de 10 min
  y con el Xeon con holgura de memoria (la carga-segura espera holgura de sesión, no CPU).
- Lección: no lanzar finales con carga-segura desde un shell con tope de tiempo cuando la cola está llena; matar a
  carga-segura no cierra el bloque si deja un `sleep` hijo con el pipe abierto.
