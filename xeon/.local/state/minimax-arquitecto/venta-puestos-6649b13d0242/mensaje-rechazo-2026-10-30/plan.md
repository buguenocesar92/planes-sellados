# Plan: el mensaje de venta rechazada no afirma una causa que no conoce (venta-puestos, 2026-10-30)

## Diagnóstico
Verificación adversarial del slug `reloj-cliente-2026-10-29`: `app/src/lib/jornadaDia.js:~99` (`mensajeRechazoVenta`) traduce cualquier `permission-denied` a "La jornada de venta no está abierta…" o al texto de puesto heredado, aunque la causa pueda ser sesión sin rol/App Check, cupo agotado o puesto tomado por otro operador.

## Tarea 1
- Tests unitarios primero (rojo): con `config/dia` vigente según lo leído por el cliente y un `permission-denied`, el mensaje NO afirma que la jornada está cerrada: es neutro y enumera las causas posibles (jornada cerrada o vencida, cupo del día agotado, puesto tomado o con una venta anterior que debe anularse con código, sesión sin permisos: volver a ingresar); con `config/dia` ausente o `fecha` nula, el mensaje de jornada no abierta sigue igual; el texto de puesto heredado solo se usa si NO hay otra causa conocida (cupo restante > 0 y jornada vigente según lo leído) y aun así dice "posiblemente".
- Código mínimo en `jornadaDia.js` y su llamador; sin tocar reglas.

## Verificación
`cd app && npm run test:unit` y `npm run build`. `verificacion.txt` con `tee -a` y `echo "EXIT=$?"`. Commit `git commit --only -- <rutas>`, en español, sin atribución a IA.

## Fuera de alcance
Reglas de Firestore, publicar.

PLAN_LISTO
