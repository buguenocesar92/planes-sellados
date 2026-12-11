# ESTADO crypto-shredding: pausa hasta el jueves (2026-12-06T17:29-03:00)
- El plan es un borrador sin sellar, basado en 0.4.0. Espera el merge de shared #21 (0.4.0).
- Al retomar: cambiar la cabecera a ARQ_CRITICOS=copilot,opus (Copilot por copilot2.sh, nunca por el arnés), criticar y sellar.

## 2026-12-06T18:13:20-03:00: pausa; espera crítica de otra casa (Codex, 10-dic) y la fusión de shared #21
- Plan completo y **sin sellar**, 1094 líneas (respaldo plan-r1.md). Aplica las 4 objeciones de fondo de Copilot 2 (critica-otra-casa-r1.md): línea DESTRUIDO y procedimiento tras restaurar, tabla `cifrado_tenants` con candado por tenant, DEK en reposo sin caché y reinicio de procesos largos, `--referencia` obligatoria y aviso de retenciones.
- Decisiones del arquitecto (César puede revisarlas): reenvolver al rotar APP_KEY queda fuera de 0.5.0; crear o rotar un tenant destruido lanza `DatoDestruido::alCrearClave()`; `claveActiva` lee sin candado y solo lo toma al crear.
- La corrida de la crítica salió vacía (rc=1, Copilot 2 sin cuota): `critica-otra-casa-vacia-rc1.md`. Al retomar: Codex critica, luego ARQ_CRITICA_PLAN=0 sellar y fila en planes-para-minimax.md (sensible sí, depende de shared #21 fusionado con merge normal).

## 2026-12-09T19:16:34-03:00: carril copilot2 cortado; plan sin sellar
- Rondas del 9-dic aplicadas (r2 a r5): ULID con strtolower, CAS byte a byte por motor, check-skips.sh (skipped por job = base + 0), apartado de aplicabilidad legal en la EIPD, TenantNoResuelto (falla cerrado sin tenant; sin_tenant da salida 1), DEK en un WeakMap estático, --referencia opaca y rechazada por igualdad, contenido o segmento igual al tenant, «completo» no prueba la eliminación de respaldos, evidencia en la misma transacción o sale 2 (T2.15b). Rechazo escrito: bloquear la lectura de v1.
- La crítica del plan vigente no se pidió: el carril se cortó por un rc=1 en la bitácora. Al retomar: crítica de otra casa, luego sellar (sensible sí; depende de shared #21 fusionado).
