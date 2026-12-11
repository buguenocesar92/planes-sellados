# Transformación Hefesto

## Paquetes compartidos

Esta aplicación es Next.js/Vinext sobre Cloudflare Workers. Los paquetes
`hefesto/laravel-acceso`, `hefesto/laravel-mfa`, `hefesto/laravel-shared`,
`hefesto/laravel-panel-base` y `hefesto/laravel-ui` son paquetes Composer para
Laravel/Filament y no tienen un punto de integración en este runtime. Se deja
constancia explícita para no introducir una dependencia PHP inútil.

La interfaz usa la marca Hefesto existente en `app/layout.tsx` y `app/page.tsx`.
El servidor conserva el cálculo de las operaciones POS: el cliente solo envía
acciones y el endpoint valida/aplica el estado en `app/api/pos/route.ts`.

## CI y despliegue

`.github/workflows/ci.yml` exige Node 22 desde `.nvmrc`, lint, typecheck, la
suite completa, build y gitleaks con checksum fijo. Esta app no tiene una isla
Docker ni un runner Coolify asociado: su destino documentado es Cloudflare
Workers/Vinext, por lo que no se activa un job de imagen/servicio.

La verificación WCAG de esta transformación es estructural y está cubierta por
los tests existentes de salud, límites y middleware; una auditoría automatizada
de navegador contra una URL publicada queda pendiente hasta disponer de un
despliegue accesible.
