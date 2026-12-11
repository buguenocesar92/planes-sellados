# Bloqueo filament-5122 (Tarea 1, verificación 1 posterior al update)

**Comando:** el `composer update` acotado de la Tarea 1 paso 2 (salió 0, "No security vulnerability advisories found").

**Esperado por el plan:** `filament/*` en `v5.12.2` (resultado de la prueba en seco del 2026-11-30).

**Obtenido:** todos los `filament/*` quedaron en `v5.12.3` (Packagist ya publicó 5.12.3 después de la prueba en seco).
`verificar.sh filament-5122 1 'filament-todos.py composer.lock v5.12.2 && lock.py ...'` salió 1:
`filament/* fuera de v5.12.2: actions, filament, forms, infolists, notifications, query-builder, schemas, support, tables, widgets = v5.12.3`.

**Estado:** Paso 0 completo (herramientas, lock de partida, install, suite base 58 tests en verde, sin `[memo]`),
rojo de Tarea 1 válido (audit-cero salió 1, 37 avisos, filament/* listado). El lock local de prueba ya está en
Filament 5.12.3 con cero avisos. No se corrigió nada, no se reintentó con otros flags (regla de parada general).

**Decisión que necesita el arquitecto:** o bien aceptar 5.12.3 (cambiar los literales `v5.12.2` del plan y del texto
del CHANGELOG a 5.12.3; 5.12.3 ≥ 5.12.1, así que cubre los avisos), o fijar `--with=filament/*:5.12.2` (el plan
prohíbe flags adicionales). Tareas 2, 3 y Final no se ejecutaron.
