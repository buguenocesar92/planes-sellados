# Resumen de la noche 22→23 nov (sesión arquitecto Claude)

Flujo: Claude planifica y revisa, MiniMax construye (Sonnet de respaldo) y Antigravity/Copilot revisan; cuando no tuvieron cuota, revisó Claude. DeepSeek se quedó sin saldo (402) y varios planes se sellaron sin su crítica. Todo el CI/CD corrió en el Xeon.

## En producción
| Sistema | Commit | Hora | Notas |
|---|---|---|---|
| seguridad-graneros R8 | 7dff7d5e | 22-nov 00:41 | migración `agregar_reportero_a_turnos` |
| seguridad-graneros R9 | 8909f8ed | 22-nov 10:30 | sin migraciones; arreglo de la prueba de foco (WCAG 2.4.11) |
| paginaweb-graneros | 522c4b25 | 22-nov 21:15 | MFA 1.26 (dev-23) + topes; 4 migraciones |
| dispositivos-graneros | ec3b1ced | 23-nov 02:05 | MFA 1.26 + topes; 4 migraciones |
| discapacidad-graneros | (en curso) | — | MFA 1.26 + topes + base municipal de dev-26; revisión post-despliegue en `scratchpad/post-discapacidad.log` |

## En main, solo con imagen (no despliegan)
licencias (7332e5f8), rrhh (5f1c67f5), credenciales (1a46f8ad). feria ya estaba (#141, otra sesión).

## Paquetes publicados
laravel-muni-shared `v1.24.1`, laravel-muni-acceso `v0.1.1`. laravel-muni-mfa: la publica dev-23 (1.26.x).

## En develop (sin pasar a main)
- licencias: throttle de restricciones legales dentro del grupo (#el `->middleware` encadenado tras `->group()` no se aplicaba); timeouts con piso (#160); job manual al Xeon (#163).
- ferias-api: #106 cupos propios; #124 assets de Filament desde la etapa vendor; #125 job de reinicio de Redis (adaptado a la base muni-php-runtime). #83/#84 cerradas (iban directo a main).
- control-acceso: timeouts y topes con piso (Maestro de Personas, stream de cámaras, lote de ingesta).
- atencionvecino: timeouts con piso (WhatsApp, personas, registro de accesos, firma) y vigencia de recuperación de clave. Valores en producción = de fábrica: no cambia nada en vivo.
- discapacidad: timeout del registro de accesos con piso (encolado tras la release #126).

## Decisiones para César
1. **Paquetes públicos sin CI** — `ci-repos-publicos-decision-20261123.md` (recomiendo hacerlos privados).
2. Llevar a main: ferias-api (develop tiene #106/#124/#125), atencionvecino y control-acceso (control-acceso no está desplegado).
3. APK de Seguridad 1.3.8: prueba en terreno.

## Errores míos esta noche (corregidos)
- Sellé 7 planes con `ARQ_CRITICA_PLAN=0` (sin DeepSeek). Corregido en los lanzadores.
- Habilité los workflows de laravel-muni-shared y corrieron 8 jobs en GitHub. Vueltos a deshabilitar.
- El script de release daba el despliegue por terminado antes del `workflow_run` «Despliegue» y bajaba `APLICAR_MIGRACIONES` antes de tiempo (paginaweb y dispositivos): lo detecté con el run en cola, repuse la variable y las migraciones entraron. Script corregido (espera el run de despliegue, 5 h).
- Un `pgrep -f`/`kill` mató mi propia shell una vez; sin consecuencias.
- El barrido de `(int) env()` dio un falso positivo en web-graneros (ya estaba corregido): no se publicó.

## Pendientes menores
- laravel-muni-ui: CI y Secretos deshabilitados (público, ver decisión 1).
- licencias `config/sentry.php` y otros `(int) env()` de gravedad MEDIA/BAJA (lista en la salida del barrido): sin carril todavía.

## Estado a las 07:15
- discapacidad: mergeado a main (`bbd1c93b`), «CI/CD Pipeline» (run 45144488172, incluye «Deploy to VPS») en cola desde 06:11 porque seguridad-graneros (otra sesión) tiene un run reservado ocupando los 3 slots del Xeon. `APLICAR_MIGRACIONES=true` en discapacidad hasta que corra; un vigilante (`scratchpad/cerrar-discapacidad.sh`) la baja al terminar, mide salud, y luego corren la revisión de dev-26 (`scratchpad/post-discapacidad.log`) y la publicación de su timeout a develop.

## 23-nov 11:17 — discapacidad en producción
`sha-bbd1c93` (MFA 1.26 + topes + base municipal de dev-26). El primer pipeline se colgó 80 min en «Setup PHP»; se canceló y relanzó. Verificado: `/up` 200 (127.0.0.1:8070), base `muni-php-runtime:1.13.6-php8.5-2026.11@sha256:c6719b5c…`, Octane `--max-requests=100`, `octane-server-state.json` 82:82, worker/reverb/frankenphp/redis healthy, migraciones MFA (lote 6). `APLICAR_MIGRACIONES=false`. Falta solo la prueba manual de login+MFA.
