1. `docs/superpowers/specs/2026-11-29-r7-whatsapp-transaccional-design.md:313-314` — La afirmación de que el plan Intermedio incluye WhatsApp introduce una decisión comercial ajena al plan de R7. Elimínala de este cambio y deja abierto quién paga el costo por mensaje, como indicaba la spec.

El ítem anterior sobre revocar una fila ya revocada está corregido: el test cubre que la baja repetida no altere el consentimiento posterior y la salida registrada muestra el rojo esperado y luego 190 pruebas aprobadas. El diff incremental no modifica código ni añade una superficie de seguridad.

VEREDICTO: CAMBIOS
