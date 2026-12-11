# hefesto-scaffold — req-api (API REST del portal de jefaturas, R6 sin UI)

Fecha: 2026-11-27. Rama local: `feature/req-api` (worktree `~/ai-worktrees/hefesto-req-api`, base `feature/req-integracion`).
Veredicto: **APROBADO** por Opus en la ronda 1. No hubo push, PR ni CI.

## Construido

Constructor: fable (`claude-fable-5-2`), que tuvo cuota en todo el carril.

| Commit | Contenido |
|---|---|
| f2861d2, a050bbe | Plan v1 y v2. La v2 corrige un caso del test (la caída simulada no queda registrada por el fake HTTP) |
| f933bde | `RequerimientoEvento::deSistema()`: el evento de sistema queda en un solo punto (antes estaba repetido en 3 clases) |
| c3ce5f6 | Cliente del gatekeeper (data-py): `ClienteGatekeeper`, `GatekeeperHttp`, falla cerrada sin config, host solo desde `.env`, sin redirecciones y validación estricta de la respuesta |
| 58a6c1b | Rutas `/api/requerimientos/v1` (web + auth + throttle): crear, listar y ver, con resources y sin `descripcion_original` |
| feaa770, 7c9742b | Analizar (todo o nada), responder clarificaciones (estado verificado con la fila bloqueada) y vista previa con la huella |
| 05bcf03 | Aprobar (sella SHA-256), emergencia (rol + step-up MFA + motivo), comprobante JSON firmado con HMAC y PDF con marca neutra |
| 01e6e8a | Contrato OpenAPI 3.1 `presets/modulos/requerimientos/resources/openapi/requerimientos-v1.json` con test de deriva, y README |

## Verificación

- Pasa la suite completa del módulo. `LosTestsDelGeneradorNoViajanTest` pasa.
- PHPStan nivel 8 sin errores y Pint en verde.
- `red-team-fuzzer` y `universal-pattern-detector` salen 0.

## Pendientes (no bloquean)

- N+1 en el listado: `clarificaciones_pendientes` hace una consulta por fila.
- La regex de URL del gatekeeper usa `$`; debería ser `\z`.
- La traza «última» se toma sin un orden explícito por id.
- Errores del framework (401/403/404/429): salen como `{message}`, no `{error}`; el contrato declara las dos formas.
- Firma del comprobante: deriva de `APP_KEY`, así que rotar la clave invalida los comprobantes ya emitidos. Además, la firma del PDF no se puede recalcular solo con el PDF.
- Sin probar: la protección CSRF real (la suite la omite), la concurrencia del bloqueo de fila y el render visual del PDF.
- El cliente TypeScript y la UI v0 esperan a que César reconecte v0.
- DeepSeek no criticó el plan porque no tenía saldo.

## Cierre de pendientes: plan req-api-cierre (APROBADO por Opus en la ronda 1)

| Commit | Contenido |
|---|---|
| e9f372c | Plan |
| 2e6b5fd | Listado sin N+1 (`withCount`) y traza última ordenada por id |
| d86b39a | Regex de la URL del gatekeeper anclada con `\z` |
| 4033505 | Comprobante firmado con `REQUERIMIENTOS_COMPROBANTE_KEY` y `kid`. Rotación con `REQUERIMIENTOS_COMPROBANTE_KEYS_PREVIAS`. Sin clave responde 503. Comando `requerimientos:verificar-comprobante`. No usa `APP_KEY` |
| 77a7476 | Test de CSRF real (419) con el middleware del grupo `web` |
| 8b71c6a | Test de bloqueo de fila al aprobar: MariaDB con dos conexiones y error 1205 |

Pendientes:
- Sin `REQUERIMIENTOS_COMPROBANTE_KEY` y `REQUERIMIENTOS_COMPROBANTE_KID` el comprobante responde 503. Hay que agregarlas al `.env` de cada despliegue y a `.env.example`, que no se tocó.
- El test de bloqueo detecta que falta el `lockForUpdate` de la transición por el tipo de excepción: el `lockForUpdate` posterior de la probanza también bloquea.
