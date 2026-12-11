# ferias-api-graneros — release 2026-11-17 (desplegado)

- PR #85 (`release/claude-ferias-integracion-20261117`) → `main` b445b734, desplegado 19:41 (run de despliegue 44191101918).
- Contenido: registro del reenvío por corrección de correo; `POST …/inscripciones/{id}/datos` (corregir nombre, teléfono,
  giro); ventas sin cobro en voucher, fiscalización, exportes y totales («Sin cobro» a secas en lo que ve la persona);
  autocorrección de correo (credencial en el 201 del alta, `POST /inscripciones/{feria}/corregir-correo`, tabla
  `credenciales_de_correccion`); segundo factor del panel tras `FERIAS_EXIGIR_MFA_PANEL` (apagado); auditoría de npm
  del CI con excepciones fechadas (GHSA-fc5q-39xc-vjpf, picomatch, vence 2026-12-01); test con fecha fija arreglado.
- Verificación previa: suite 4301 pasan / 0 fallan, PHPStan, Pint, pruebas de Node, CI del PR y de main en verde.
- Verificación en producción: imagen b445b734 en app y worker (healthy); migración `2026_11_17_120000` aplicada;
  `/up` 200; `/api/v1/salud` ok (dio «falla» una vez en el primer minuto tras el reinicio); `/datos` sin credencial
  401; `corregir-correo` sin App Check 403; consulta nueva de totales probada en solo lectura contra dos ferias reales,
  con y sin filtro de día, sin errores de índice; 0 trabajos fallidos; `APLICAR_MIGRACIONES` de vuelta en `false`.
- Pendiente: encender `FERIAS_EXIGIR_MFA_PANEL` tras comprobar que todas las cuentas tienen segundo factor; quitar la
  excepción de picomatch cuando exista versión corregida; tests con fecha fija 2026-12-07; fase 2 (SMS) sin construir.

## Segundo despliegue (23:37) — PR #86, main d282d9ce
- El voucher en PDF y los correos de una venta sin cobro dicen «Sin cobro (ayuda social)» (decisión de César, reemplaza
  «Sin cobro» a secas); el voucher sin cobro por completo dice «Total:» (sin «a Pagar») y no imprime datos ni cita de
  pago; el correo de asignación no da instrucciones de pago en ese caso. La justificación sigue sin mostrarse.
- Verificado en producción: imagen d282d9ce en app y worker (healthy), `/up` 200, salud «ok» (dio «falla» en el primer
  minuto tras el reinicio, igual que en el despliegue anterior: sin diagnosticar), constante nueva dentro del contenedor.
- No verificado: un voucher real con QR; clientes de correo reales; plantillas de correo propias de una feria.
