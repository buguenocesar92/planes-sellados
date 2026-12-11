# Plan — CSP con `spatie/laravel-csp`

Spec: `docs/superpowers/specs/2026-09-10-csp-con-spatie-design.md`
Rama: `fix/aflojar-candados-de-acceso` (se commitea acá; no se hace checkout)

## Inventario ANTES (curl real, contenedor `seguridad-graneros-app-frankenphp`)

```
docker exec seguridad-graneros-app-frankenphp curl -sD - -o /dev/null http://localhost:8000<ruta>
```

| Cabecera | `/` | `/denuncia` | `/consultar` | `/admin/login` | `/up` | `/salud` |
|---|---|---|---|---|---|---|
| `Content-Security-Policy` | estricta + nonce | + `unsafe-eval` + nonce | estricta + nonce | `unsafe-eval` + `unsafe-inline` | — (204, no HTML) | estricta + nonce |
| `X-Content-Type-Options` | nosniff | nosniff | nosniff | nosniff | nosniff | nosniff |
| `X-Frame-Options` | SAMEORIGIN | SAMEORIGIN | SAMEORIGIN | SAMEORIGIN | SAMEORIGIN | SAMEORIGIN |
| `Referrer-Policy` | strict-origin-when-cross-origin | ídem | ídem | ídem | ídem | ídem |
| `X-Permitted-Cross-Domain-Policies` | none | none | none | none | none | none |
| `Permissions-Policy` | `geolocation=(self), camera=(), microphone=()` | ídem | ídem | ídem | ídem | ídem |
| `Cross-Origin-Opener-Policy` | same-origin | same-origin | same-origin | same-origin | same-origin | same-origin |
| `X-Robots-Tag` | — | — | — | noindex, nofollow | noindex, nofollow | noindex, nofollow |
| `Strict-Transport-Security` | — (HTTP local) | — | — | — | — | — |
| `X-Powered-By` | ausente | ausente | ausente | ausente | ausente | ausente |

Política completa de `/` (la estricta):

```
default-src 'self'; script-src 'self' 'nonce-…'; style-src 'self' 'unsafe-inline';
img-src 'self' data: blob: https://tile.openstreetmap.org; font-src 'self' data:;
worker-src 'self' blob:; connect-src 'self' https://tile.openstreetmap.org ws://localhost:8080;
media-src 'self' blob:; object-src 'none'; base-uri 'self'; form-action 'self'; frame-src 'self'
```

`/terreno`, `/verificar-mfa` y `/horizon` responden 302 sin ninguna cabecera: la redirección
la produce una excepción de autenticación que salta el post-proceso del middleware. No es
una regresión de este cambio y **no cambia** con la migración (spatie tiene el mismo punto
de enganche); queda anotado en el informe.

## Tareas (TDD por tarea: rojo → mínimo → verde → pint → commit)

### T1 — Instalar el paquete y publicar la configuración
- `composer require spatie/laravel-csp:^3.29` (resuelve 3.29.0, comprobado con
  `composer show --available`).
- `config/csp.php` propio (no el publicado): presets = `[PoliticaDelSitio::class]`,
  `enabled => true` sin `env()`, `nonce_generator => NonceParaVite::class`,
  `report_only_*` vacíos.
- Test rojo primero: `PoliticaDeSpatieTest::el paquete está instalado y configurado`.

### T2 — El nonce: `NonceParaVite` + `NoncePorPeticion`
- Rojo: dos peticiones seguidas al mismo proceso devuelven nonces distintos, y
  `Vite::cspNonce()` coincide con `app('csp-nonce')`, y `$cspNonce` existe en las vistas.
- Verde: las dos clases del patrón de `control-acceso`, más `View::share('cspNonce', …)`
  dentro de `generate()` para que las tres vistas que hoy usan `{{ $cspNonce }}` sigan
  funcionando sin tocarlas.

### T3 — Las cuatro políticas
- Rojo: `PoliticaDeContenidoTest` con una directiva por caso (worker/blob, media/blob,
  connect con el origen de Reverb, sin `frame-ancestors`, `object-src 'none'`).
- Verde: `PoliticaBase`, `PoliticaDelSitio`, `PoliticaConAlpine`, `PoliticaDelPanel`.

### T4 — `CabecerasDeEndurecimiento`
- Rojo: las nueve cabeceras + la retirada de `X-Powered-By` + la lista blanca de
  indexables, comprobadas en `web` y en el panel.
- Verde: el middleware, valores idénticos a los de `SecurityHeaders`.

### T5 — Registro en las tres superficies y borrado de `SecurityHeaders`
- Rojo: `SinCabecerasArtesanalesTest` (la clase no existe; ningún archivo de `app/`
  escribe `'Content-Security-Policy'`; las tres piezas registradas en `bootstrap/app.php`
  y en `AdminPanelProvider`).
- Verde: registrar en `bootstrap/app.php` (grupo `web` + ruta `/salud`),
  `AdminPanelProvider`, y en `routes/web.php` para `/terreno`, `/denuncia` (GET y POST) y
  `/verificar-mfa`. Borrar `SecurityHeaders.php` y `composer dump-autoload`.

### T6 — `connect-src` acotado
- `CspConnectSrcAcotadoTest`: ni ` ws: ` ni ` wss: ` sueltos; sí el origen concreto que
  sale de `broadcasting.connections.reverb.cliente`.

### T7 — Verificación
- `make test` completo en verde (933+ pruebas).
- `curl` real contra el contenedor reconstruido: tabla DESPUÉS comparada con la de ANTES.
- Contraprueba de cada candado: revertir el arreglo y enseñar el test en rojo.
- `vendor/bin/pint` y `make stan`.
