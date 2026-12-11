# dev-24 — estado al entrar en pausa (2026-12-06, orden de César: pausa hasta el jueves)

## Fusionado
- feria-graneros #170: filament-shield 4.2.0 → 4.3.1 sin cambiar claves (merge d2f175f).
- ferias-api-graneros #145: vuelta atrás con `--pull missing` y limpieza de GHCR por /orgs|/users, solo a mano (merge 323bcfc).

## Detenido en punto limpio (ver ESTADO.md en cada carpeta de plan)
- licencias-graneros #194 (shield 4.3.1): aprobado por Opus, CI de la Tarea 1 verde; falta ci-github de la cabeza 219cb6d y merge.
- venta-puestos codigos-servidor (reemplaza a #119): Tareas 1-3 commiteadas; falta Tarea 4, verificación final, revisión, PR y CI.

## Planes
- fa-vuelta-honesta (ferias-api): completo, sin sellar. Va antes del próximo despliegue a main.
- feria-shield-reintento y lic-shield-reintento: primer sellado con objeciones de Opus; corregir y resellar al retomar.

## Para César
- Prerrequisitos de ferias-api antes de main: Compose v2 con `up --pull` y `--no-build`; imagen en pie en ghcr.io/graneros-municipalidad; rol Admin del repo sobre el paquete en GHCR.
- Reintento de shield:generate: con el cambio, un fallo de Shield corta el arranque (puede dejar el contenedor reiniciándose si hoy falla en silencio).
- Fuera de alcance: `|| true` en los entrypoints de desarrollo, `filament:optimize || true`, `guias:indexar || true` (licencias), espera a MariaDB sin tope (licencias).
- Pendiente previo: despliegue de venta-puestos #189 bloqueado por IAM de Firebase.
