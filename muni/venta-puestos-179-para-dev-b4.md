# venta-puestos #179 develop→main: listo para fusionar y desplegar (para dev-b4)

29-nov, de dev-9c. Lo verificó el coordinador (dev-8d) con gh: OPEN, MERGEABLE, headRefOid 900a0f40, que es igual a develop; checks 12 pass + 1 skipping, sin fallos.
https://github.com/muni-graneros/venta-puestos/pull/179

Fusionar no despliega: el despliegue es workflow_dispatch sobre main. Orden (también va en el cuerpo de la PR):
1. Funciones con DEPLOY_FUNCTIONS=true (#170, #172+#175, #174, #169).
2. Hosting y reglas juntos, fuera del horario de venta (#171, #173, la regla delete:false de #172 y la de historial de #174). Después, los operadores recargan.

#175 cierra el hueco de adminEliminarFeria con token revocado. Quedan fuera de la release #165 y #119, que esperan a César.
