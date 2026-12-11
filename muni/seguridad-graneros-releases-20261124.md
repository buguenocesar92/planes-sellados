# seguridad-graneros: releases del 23-24 nov 2026

## Release #306 (triangulación) — en producción y verificada
- Main 05cbd422. Incluye #292 (triangulación de avisos), #294 (deuda: pánico nunca principal, captura en papelera con alcance, aria-label «llama al N, por: …»), #298 (tests de sesiones) y #300 (B-1: reproducción respeta la policy).
- Migración aditiva `agregar_agrupado_en_a_incidentes`; RolesSeeder, TiposIncidenteSeeder, Procedimientos y OnboardingTours.
- Primer deploy cancelado por timeout de 30 min en el export de caché GHA (cache-to); el rerun pasó. Verificada en vivo por dev-b4.

## Release #308 — en producción y verificada
- Main 193195ca, desde la integración #307 (un solo CI sobre el árbol combinado): #299 cierre de turno de la app, #302 guardado de ubicación del panel, #303 2FA de la APK en cada petición (migración `segundo_factor_en`), #304 diálogo de actualización de la APK, #301 método fuerte (M-1), #297 caché GHA con `ignore-error`.
- #307 salió rojo por una regresión real de #299 (pausar el rastro al cerrar perdía los 500 puntos del escenario 01); corregido: el cierre vuelve a entregar el rastro completo antes de cerrar. Luego solo faltó actualizar la cantidad de pruebas del README (5752).
- Primer deploy falló al mover `:latest` por un reset de red con ghcr.io; el rerun pasó. Verificada en vivo por dev-b4 (token sin 2FA → 401).
- APLICAR_MIGRACIONES=false.

## En develop para la próxima release
- #309: el foco del «mismo hecho» va al título en el mismo commit (useLayoutEffect); test determinista.

## Pendiente
- #305 (prueba de carga del tiempo real, borrador de dev-26, toca el despacho): fuera de las releases. Correrla contra producción requiere autorización directa de César.
- Decisión de César: el cierre de turno espera el rastro completo con mala red (no se pierde ningún punto) vs. aceptar en el servidor puntos previos al cierre.
- denuncia-rápida con ubicación y geolocalizar-panel (autocompletado, mapa, solo-Graneros): carriles detenidos por César; worktrees y planes en disco.
