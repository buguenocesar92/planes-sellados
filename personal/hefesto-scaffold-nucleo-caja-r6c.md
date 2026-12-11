# hefesto-scaffold — nucleo-caja-r6c (4-dic)

Rama `feature/nucleo-caja` (local, sin push ni PR). Zona sensible: dinero, tenant, IDOR.

## Qué corrige
- `importarCobro`, `reembolsar` y `cobrar` revalidan el destino bajo el tenant (`destinoPersistido`, con
  `lockForUpdate` dentro de la transacción); falla cerrado si la clase del destino no usa `PerteneceATenant`.
- `anularCobro` usa el cobro persistido (`cobroPersistido`, bloqueado); `esperado` e `ingresosDeSesion`, la sesión persistida.
- `LoteDeImportacion` no se borra por `delete()` de instancia; `crearLote` sin actor queda probado.
- Los fiados cuentan las llamadas a `cargar`; test de arquitectura sobre los métodos públicos de `Caja` y sobre
  toda implementación de `Cobrable` (presets, tests, app, packages).

## Proceso
- Plan sellado 06:03 (base 0af1383e) con la excepción de Brain (agy sin sesión, 4-dic): crítica de Codex
  registrada, 4 objeciones incorporadas, `ARQ_CRITICA_PLAN=0`. r6 y r6b quedaron inválidos (bloque abierto por
  SIGPIPE; caja `'caja-b'` no registrada).
- Construcción por opción B: Codex `workspace-write` solo escribió código; el script corrió los 16 `verificar.sh`
  literales y commiteó por tarea: `9dcceccf`, `a02cf04f`, `86b9b3b0`, `f94ca552`.
- Incidente del script (no del plan): un rc=75 (candado del slug aún ocupado) se tomó como verde fallido y dejó un
  bloqueo; evidencia intacta. Bloqueo apartado como `bloqueo-driver-rc75-0612.md`; script corregido y reanudado.

## Auditoría (a–e)
- a) `verificacion.txt` idéntico a su espejo; 16 inicio / 16 fin, ninguno abierto.
- b) Rojos por su motivo (el comando lo comprueba): T1 12 failed, T2 1, T3 2 (`2 is identical to 1`), T4 1 con
  `esperado($sesion)` e `ingresosDeSesion($sesion)`. Verdes en 0.
- c) Suite de caja: 91 casos, 0 fallos (warnings por `.env` ausente), 271 aserciones (>217). PHPStan `[OK] No errors`. Pint `--test` 0.
- d) Diff solo en los 6 archivos permitidos.
- e) Sin `CARGA_MAX`, Docker, `--no-verify` ni atribución a IA.

## Revisión (decisión de Brain vía dev-8e, 4-dic: sensible de Hefesto sin Gemini)
- Revisa Claude (`ARQUITECTO_CADENA=claude,claude-api`, `ARQ_REPLAN_AUTO=0`); confirma Copilot (`ARQ_CONFIRMAR_CADENA=copilot`).
- **Constructor (Codex) y confirmador (Copilot) son ambos GPT**; el revisor es Claude.
- Revisión 1, Claude (opus): **VEREDICTO: APROBADO** (`revision-1.md`). Nota no bloqueante: el docblock de `cobrar` (`Caja.php:204-208`) aún dice que el reintento no revalida; ahora revalida el destino y falla cerrado (va en un rN).
- Confirmación Copilot: `confirmar` respondió «no hay APROBADO-PROVISIONAL pendiente» (rc=1). El arnés trata la aprobación de Claude como final y no la encola; la confirmación de Copilot queda pendiente de cómo ejecutarla.
- Por orden de dev-8e, `revisar` con cadena copilot (`ARQ_REPLAN_AUTO=0`):
  - 06:19: rc=6, «gh copilot rc=1» con un contexto de 10 MB.
  - 06:51 y 07:21: no llegó a Copilot, porque otras sesiones renuevan el enfriamiento global con «repo fuera de una entidad conocida».
  - 07:22, con `ARQ_ENFRIAMIENTO_MIN=0` y `COPILOT_MAX_BYTES=1` (8 archivos de estado, 259.305 bytes, sin código): rc=6, `copilot-worker: Copilot no disponible para buguenocesar92 (gh copilot rc=1)`.
- Causa real (dev-8e, 4-dic): cuota MENSUAL de Copilot agotada en buguenocesar92 (HTTP 402 «exceeded your monthly quota»). No se reintenta.
- Queda en la opción (b): espera a Gemini y no se fusiona. Escalado a Brain/César.

## Pendiente
- Condición de entrega (en la lista de merges de dev-8e): no fusionar `feature/nucleo-caja` antes de `comun-tenant-update-masivo` en develop.
- Prueba concurrente del sobre-reembolso: `nucleo-caja-r7`.
