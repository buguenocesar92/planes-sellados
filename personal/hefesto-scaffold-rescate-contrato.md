# hefesto-scaffold · rescate-contrato (R3/R4, carril 1A) — aprobado 29-nov

- Rama local `feature/rescate-contrato` (sobre spec a8fc3f4), HEAD c667a63, sin push.
- Entrega: schemas `schemas/rescate/` (rescate-v1 con camino gratis y fixtures), paquete `packages/hefesto-rescate`
  (modelo, migraciones, enums, máquina de estados con 113 transiciones contra referencia independiente, outbox con
  cursor, firma bearer+HMAC+nonce ±300 s, GET eventos, POST comandos idempotentes, resumen del rescate).
- Verificación: Pest 336 passed, PHPStan 8 sin errores, Node 136/136, gitleaks sin hallazgos, red-team-fuzzer y
  universal-pattern-detector sin ALTO.
- Constructor: MiniMax ronda 1 (se quedó sin turnos antes de escáneres), sonnet/MiniMax rondas 2-3.
- Revisión: 5 rondas (Codex/Copilot en enfriamiento, Antigravity sin sesión); Copilot aprobó ronda 3, Claude pidió
  regex con modificador D y opcionales en blanco; aprobado por Claude en ronda 5.
- No fusionable solo: se integra con rescate-contrato-b (prueba Ed25519, custodia, colas, panel, CI).

## rescate-contrato-b — aprobado 29-nov 22:2x
- HEAD 7887cec1 sobre c667a63 (misma rama feature/rescate-contrato), sin push. Pest 438, PHPStan 8 OK, Node 141,
  gitleaks limpio, escáneres sin ALTO/MEDIO.
- Entrega: prueba Ed25519 + dominio registrable (PSL), custodia con llave por rescate y borrado con constancia
  (base Odoo sellada), colas estrictas pago/gratis, acciones de César por la máquina, CI del paquete + manifiesto de
  isla, plugin Filament mínimo (no registrado en ninguna host).
- Revisión Fable: ronda 1 compuerta (tarea 6 sin número), ronda 2 CAMBIOS (gratis se perdía al ceder, catch errado en
  panel, validación no atómica, nonce en carrera), ronda 3 APROBADO.
- Pendiente: parada de UI con César (capturas del panel en el plan de integración en la host: guard staff, VPN, MFA);
  concurrencia real FOR UPDATE en Postgres/MariaDB; decisión de César: ¿tope de espera para trabajos gratis?

## rescate-red-segura (carril 2, paquete hefesto/red-segura) — aprobado 30-nov
- Rama feature/rescate-red-segura sobre feature/rescate-contrato (7887cec1), HEAD 370480c2, PR apilado sobre #154.
- ClienteHttpSeguro: URL normalizada, redes prohibidas (incl. SIIT, NAT64, ULA, metadatos), IP fijada con CONNECT_TO
  y revalidada en el transporte, TLS estricto, topes medidos sobre el cuerpo descomprimido, plazo total, ritmo por host,
  vía cerrada postJsonRpc de solo lectura para Odoo, PSL versionada, desafío con el formato del portal, Secreto
  redactado, escáner de salidas exportable (bin/red-segura-escanear) para los consumidores.
- Pest 337, PHPStan 8 OK, gitleaks limpio, escáneres sin ALTO/MEDIO.
- Revisión: Opus r3 APROBADO + auditoría de seguridad (0 altos, 2 medios, 7 bajos) → carril de endurecimiento
  aprobado a la primera (Opus).
- Pendiente: nftables de la isla rescate y libcurl de la imagen (infra-contabo); rescate-red-segura-b (integración
  en el motor, borra la copia del Desafio) adaptado a las firmas nuevas.
