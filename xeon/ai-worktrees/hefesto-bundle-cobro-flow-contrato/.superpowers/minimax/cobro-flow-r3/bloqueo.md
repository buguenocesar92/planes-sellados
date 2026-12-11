# Bloqueo cobro-flow-r3 (4-dic, verificación final)

Las Tareas 1 a 5 están construidas, verificadas y commiteadas (a64d5fe, 7c6cb34, 4634508). La verificación final 4 se registró con exit=0.

La verificación final 1 quedó con un bloque abierto en verificacion.txt (no se tocó, según el plan):

```
### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r3-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats
```

Causa: `carga-segura` no le dio cupo en 10 min. El Bash del orquestador tiene un tope de 10 min y mató el proceso antes de que corriera. Última línea de ~/.local/state/carga-segura.log:

```
2026-12-04 01:49:58 r3-estaticos espera: sesión sin holgura de memoria (35G bajo el tope, presión 13%)
```

Los mismos bats ya están en verde por separado con verificar.sh: Tarea 3 (fixture-registro), Tarea 4 (contrato-flow-pago, lease-y-eventos, n8n) y Tarea 5 (ci-n8n, fixture-registro).

Pendiente: decidir cómo cerrar el bloque abierto y volver a registrar las verificaciones finales 1, 2 y 3 (vía carga-segura) cuando haya cupo. Luego, el remoto (requiere el secreto HEFESTO_REGISTRO_LECTURA).
2026-12-04T01:51:39-03:00 verificar.sh: bloque abierto en verificacion.txt (línea 222: ### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r3-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.
2026-12-04T01:51:39-03:00 verificar.sh: bloque abierto en verificacion.txt (línea 222: ### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r3-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.
2026-12-04T01:51:39-03:00 verificar.sh: bloque abierto en verificacion.txt (línea 222: ### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r3-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.
2026-12-04T01:55:57-03:00 verificar.sh: bloque abierto en verificacion.txt (línea 222: ### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r3-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.
