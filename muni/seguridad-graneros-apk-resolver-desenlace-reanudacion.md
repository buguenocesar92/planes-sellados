# seguridad-graneros: apk-resolver-desenlace-reanudacion (2026-11-27)

- Falla: CI PR #354, E2E APK `terreno-apk.spec.ts:524` (y :531 Doze), «Resolver» disabled.
- Causa: 46a537f5 exige elegir «Cómo terminó» (IncidenteAsignado.tsx:242/:560, turno.ts resolver); el spec se actualizó en :411 y :550 pero no en `laColaSaleAlVolverAAbrir` (:477-481).
- Veredicto: precondición legítima (caso a), no bug del producto. Arreglo: radio «Resuelto en el lugar» antes de Resolver.
- Commit f7ef600a (rama release/claude-integracion-11-20261125, sin push). Revisión Opus: APROBADO (ronda 1).
- Pendiente: confirmar en el CI del emulador tras el push.
