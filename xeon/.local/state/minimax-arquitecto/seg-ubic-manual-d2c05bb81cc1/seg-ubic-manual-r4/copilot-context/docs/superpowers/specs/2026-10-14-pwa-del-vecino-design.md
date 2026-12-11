# Spec: PWA del Vecino (`/vecino`) — branding y exposición — `seguridad-graneros` — 2026-10-14

## Why

La superficie PWA del Vecino vive en `seguridad-graneros/resources/js/vecino/` (Inertia + React), con su propio bundle (`vecino.css`, `vecino/app.tsx`), su propio middleware (`HandleInertiaRequestsVecino`), un service worker (`/vecino/sw.js`, scope `/vecino/`, registrado sólo por `resources/js/vecino/lib/registro-del-worker.ts`), cookie propia `vecino_dispositivo` (`config('vecino.cookie')`, HttpOnly + Secure + SameSite=Strict + Path=/vecino, separada de la sesión Laravel del funcionario) e interruptor Pennant `pwa-del-vecino` que **nace apagado**. Es la tercera superficie Inertia + React del sistema (junto a `/consola` y `/denuncia`), con middleware propio para no contaminar auth/Ziggy desde el resto, y el candado `InertiaVaSoloDondeCorrespondeTest` la cruza con `/consola` y `/denuncia`.

El guardia/operador la ve en su equipo municipal con el F12 abierto, y un vecino en su teléfono con cero controles. El branding municipal debería ser ubicuo en esa superficie (escudo, paleta petróleo/celeste, O'Higgins 630 en el footer). El layout/UX actual no fue mapeado en detalle por los sub-agentes iniciales — sólo se confirmó que `resources/views/vecino.blade.php:18` declara la paleta institucional y que el middleware `HandleInertiaRequestsVecino` comparte solo lo público (`errors`, `app.nombre`, `flash`, `app.urlInicio`). Falta confirmar si el bundle React en `resources/js/vecino/` también la aplica consistentemente o si quedó drift como en `atencionvecino`.

## What changes

- `resources/views/vecino.blade.php` (raíz Blade del shell) — verificar y alinear:
  - `<title>` con "Municipalidad de Graneros" o, si no aplica, al menos visible para el usuario en el `app.urlInicio` que el middleware comparte.
  - `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">` (hoy solo `width=device-width, initial-scale=1`).
  - `<meta name="theme-color" content="#0D5963">` (paleta institucional).
  - `<link rel="apple-touch-icon" href="/vendor/muni-ui/logo-graneros.png">`.
- `resources/js/vecino/ui/` — garantizar que el shell React consuma los tokens de `gob-escudo`, `gob-stripe`, `gob-footer` (vía `<x-muni::…>` en la Blade no aplica acá; el bundle debe importar los SVGs/PNG ya publicados o consumirlos por `<img src="/vendor/muni-ui/logo-graneros.png">`). Si el bundle trae su propio logo en código o constantes, moverlo a `vendor/muni-ui`.
- `resources/js/vecino/lib/tema.ts` (si existe, mapeo pendiente) — toggle automático/claro/oscuro con `data-muni-theme` y persistencia en `localStorage` (cookie `vecino_dispositivo` no debe llevar el tema porque es de plataforma, no de UX de la app).
- Si la tarea de branding se descarta, **deja la PWA como está**: el `CLAUDE.md` del repo es claro en que la app vive dentro de un APK Capacitor (la del terreno) o como PWA-installable (la del vecino y la denuncia, separadas); mezclar trabajo con la PWA del terreno retirada es uno de los errores más caros del ecosistema (`docs/DESPLIEGUE.md` cubre el caso).

## Verification

- `tests/Feature/Vecino/SuperficieDelVecinoTest.php` (existe) — extiende para exigir "Municipalidad de Graneros" en el HTML que devuelve `GET /vecino`.
- `tests/Feature/Vecino/PwaDelVecinoAcotadaTest.php` (existe) — verificar que **NO** se introducen registros nuevos de service worker ni en Blade ni en `resources/js/vecino/` distintos a los dos admitidos: `/vecino/sw.js` y `/denuncia-sw.js`. El candado del ecosistema está en `tests/Feature/CandadosDelEcosistemaTest.php`.
- Feature test con `php artisan test --compact --filter=Vecino` para evitar tocar otras suites; luego `php artisan test --compact` para la suite completa.
- E2E con `cd e2e && npx playwright test accesibilidad` para WCAG 2.2 AA en `/vecino` (claro/oscuro y por teclado, foco visible, área táctil 24×24).
- Verificar visualmente con `chrome-devtools` que la paleta petróleo/celeste se aplica al shell y a las dos superficies de los interruptores (auto/claro/oscuro).

## Risks

- **SCOPE del ecosistema**: `InertiaVaSoloDondeCorrespondeTest` cruza las tres superficies (`/consola`, `/denuncia`, `/vecino`); cualquier middleware nuevo o compartido rompe ese test. **No tocar `app/Http/Middleware/HandleInertiaRequestsVecino` para evitar meter `auth` o `ziggy`.**
- **Cookies cruzadas**: la PWA del Vecino usa `vecino_dispositivo` con `Path=/vecino`; el funcionario en el mismo navegador tiene `Path=/`. Si por error comparten nombre o ruta, el vecino podría capturar la sesión del funcionario y viceversa. Tests existentes lo cubren.
- **Web Push SSRF**: la lista blanca `config('vecino.push.hosts_permitidos')`/`sufijos_permitidos` debe limitar el `endpoint` del navegador al suscribir y al enviar. No incluir hosts en código fuera de config.
- **Brand drift**: si se mete un logo o color ad-hoc en el bundle, hay que revertir usando el asset publicado por `muni-graneros/laravel-muni-ui`. Candado: `SuiteDeMarcaDelVecinoTest` (nuevo en este spec) verifica que el bundle React NO contiene colores hex fuera de `oklch(...)` o nombres `--sp-*` de la paleta.

## Out of scope

- **Push al switch** `pwa-del-vecino` (nace apagado): lo decide César en el runbook, no en este spec.
- **Service worker nuevo**: prohibido salvo para los dos admitidos por el candado del ecosistema.
- **No migrar `atencionvecino` a esta PWA**: son sistemas distintos; `atencionvecino` es Laravel 12 + Blade puro, el `/vecino` es Laravel 13 + Inertia + React.
- **No tocar** el piloto `laravel-muni-mfa` (en curso por otra sesión).
- Push a `main`, merge — todo queda local hasta tu mano.
