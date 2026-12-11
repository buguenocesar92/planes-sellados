# Barrido de dependencias: paquetes Laravel sin composer.lock (2026-11-28)

Método: copia de cada worktree detached (`/home/cesar/ai-worktrees/deps-audit/<repo>`) a caché sin `.git` ni `.env`, `composer update --no-interaction --no-scripts`, `composer audit --format=json`, suite Pest. Solo lectura sobre los repos; no hubo ramas, commits ni push.

Ningún repo versiona `composer.lock`, así que cada resolución es la del momento del barrido y no un lock auditado.

| Repo | PHP (composer.json) | Avisos composer audit | Abandonados | Tests (Pest) | PR abiertos |
|---|---|---|---|---|---|
| hefesto-laravel-acceso | ^8.4 | 0 | 0 | 127 passed, **3 failed** (`CandadosDeAccesoTest`, "el segundo factor protege las acciones del panel": 404 donde se esperaba 200) | #10 `feature/adopcion-ui-1` (Adoptar hefesto/laravel-ui 1.0 y CI en el Xeon) |
| hefesto-laravel-arcop-panel | ^8.3 | 0 | 0 | 87 passed, 1 skipped | #7 `feature/reescritura-limpia` (Reescritura limpia 1.0.0) |
| hefesto-laravel-candados | ^8.4 (laravel ^13) | 0 | 0 | 161 passed | ninguno |
| hefesto-laravel-centinela | ^8.3 | 0 | 0 | 191 passed | ninguno |
| hefesto-laravel-mfa | ^8.4 | 0 | 0 | 307 passed | ninguno |
| hefesto-laravel-onboarding | ^8.3 | 0 | 0 | 48 passed | ninguno |
| hefesto-laravel-panel-base | ^8.3 | 0 | 0 | 45 passed, **1 failed** (`PluginTest`, "it inyecta solo el estilo": `TypeError`, Arr.php:868, `$hook` espera Closure y recibe string) | ninguno |

## Hallazgos

- **Avisos de seguridad: ninguno** en los 7 paquetes con la resolución del día. No hay nada que corregir por CVE/GHSA.
- **Fallos de suite, no de seguridad:**
  - `hefesto-laravel-acceso`: 3 tests de `CandadosDeAccesoTest` fallan con 404 donde esperan 200 en rutas del panel. Probablemente la ruta no está registrada en el entorno de test o cambió con la resolución nueva. No investigado a fondo.
  - `hefesto-laravel-panel-base`: `PluginTest` falla por un `TypeError` al pasar un string donde Laravel (Arr) espera un Closure. Es un patrón de hook/callable que sí puede venir de la restricción del paquete o del test. Pendiente de diagnóstico.
  - Estos dos fallos solo se han visto con la resolución de hoy. No se sabe si pasaban con una resolución anterior; no se probó.
- **Accionable en el paquete:** ninguno confirmado por avisos. Los fallos de `acceso` y `panel-base` son el único punto que requeriría trabajo en el paquete, y hay que diagnosticarlos antes de decidir.
- Los PR abiertos están solo en `acceso` (#10) y `arcop-panel` (#7). El resto no tiene PR abiertos.

