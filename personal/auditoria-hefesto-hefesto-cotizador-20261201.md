# Auditoría hefesto-cotizador (1-dic-2026)

Rama y commit auditados: `origin/develop` @ `c854948577aad810e4e0f91aa09b99cbc6dbc343` (22-nov-2026, merge PR #4) ·
worktree `~/ai-worktrees/auditoria-20261201/hefesto-cotizador`
Stack: Laravel 13 + Filament 5 + Octane/FrankenPHP (derivado de hefesto-scaffold), motor externo `hefesto-bom` por
proceso, sitio público Astro + islas React (`frontend-astro`), Cloudflare Turnstile.
Qué hace: cotizador público de hardware (lista de materiales + carrito con precios en CLP) a partir de plantilla,
unidades, opciones y ciudad; el catálogo y los parámetros se administran en el panel Filament.
Toca: auth (panel Filament + MFA, heredado del scaffold) sí · cobro no (solo estima precios, no cobra) · datos
personales: el flujo del cotizador NO (no guarda nombre, correo, IP ni UA); el modelo heredado `Persona` sí.

**Corrección del encargo:** el repo NO tiene enlaces públicos de cotización, ni generación de PDF (dompdf está en
`composer.json` pero no se usa en `app/`, `resources/` ni `config/`), ni multi-organización (no hay `organization`,
`tenant` ni `team_id`). Por eso no hay hallazgos de IDOR entre organizaciones ni de SSRF/inyección en PDF: esa
superficie no existe en esta rama.

Alcance leído: `routes/*.php`, `bootstrap/app.php`, `PublicQuoteController`, `StoreQuoteRequest`, `ProcessBomEngine`,
`TurnstileVerifier`, `config/{cotizador,cors,headless,despliegue,proxies}.php`, el limitador en
`AppServiceProvider`, `EnsureVpnOrTunnelAccess`, `FronteraDeRol`, `CmsRebuildWebhookController`,
`HeadlessApiToken::findValid`, policies del cotizador, `Quote`, `Persona` (campos), `cloudflared/config.yml`,
`docker-compose.tunnel.yml`, `docker-compose.endurecido.yml` (servicios), `docker/caddy`, `frontend-astro`
(`QuoteForm.tsx`, `QuoteResult.tsx` por grep, `quote-api.ts`, tokens de color). Búsqueda de secretos con `git grep`.
No se leyó: el resto del andamio heredado (UserResource, MFA/`VerificarMfa`, `AutoFilamentApiController`,
privacidad/ARCOP, observabilidad), `CloudflareGitRebuilder`/`CmsWebhookSignature`, el código del motor
`hefesto-bom` (otro repo), tests. Nada se verificó en navegador ni se ejecutó.

## Hallazgos

### [MEDIA] COT-1 El tope por IP del cotizador no limita a IPv6 y el tope global se agota antes de Turnstile
- Categoría: seguridad (disponibilidad)
- Dónde: `app/Providers/AppServiceProvider.php:346-354` (limitador `cotizador.public`, clave `'ip:'.$request->ip()`),
  `routes/api.php:83` (el throttle corre antes que el controlador), `app/Http/Controllers/Api/PublicQuoteController.php:50-61`
  (Turnstile se comprueba dentro del controlador), `config/cotizador.php` (`ip` 5/min, `global` 100/min).
- Vector: un anónimo con un /64 IPv6 (cualquier VPS) rota la dirección de origen en cada petición: cada IP tiene su
  propia cubeta, así que el tope por IP no le aplica. Las peticiones sin testigo Turnstile válido igual descuentan
  de la cubeta `global` (el throttle se evalúa antes de verificar el testigo). Con 100 POST basura por minuto deja
  el cotizador respondiendo 429 a todos los visitantes reales, sin resolver nunca el reto.
- Test que lo reproduce (Pest):
  ```php
  it('no deja que un solo /64 IPv6 agote el tope global sin pasar Turnstile', function () {
      config(['cotizador.rate_limits.global.max_attempts' => 10, 'cotizador.turnstile_enabled' => true,
              'cotizador.turnstile_secret' => 'x']);
      Http::fake(['challenges.cloudflare.com/*' => Http::response(['success' => false])]);
      foreach (range(1, 10) as $i) {
          $this->withServerVariables(['REMOTE_ADDR' => "2001:db8::{$i}"])
              ->postJson('/api/public/v1/quotes', peticionValida());
      }
      $r = $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.7'])
          ->postJson('/api/public/v1/quotes', peticionValida());
      expect($r->status())->not->toBe(429); // hoy: 429 para un visitante legítimo
  });
  ```
- Arreglo sugerido: clave por /64 en IPv6 (y /24 o /32 en IPv4) y no descontar la cubeta global hasta que el
  testigo Turnstile sea válido (limitador global aplicado con `RateLimiter::hit` dentro del controlador después
  de `verify`), o validar Turnstile en un middleware que vaya antes del throttle global.

### [MEDIA] COT-2 La ruta pública del cotizador no queda publicada en ningún modelo de despliegue
- Categoría: seguridad (fronteras de red) / funcional
- Dónde: `app/Http/Middleware/FronteraDeRol.php:32-36` (rol `api` solo atiende `api/v1` y `api/v1/*`),
  `routes/api.php:83-88` (ruta en `api/public/v1/quotes`), `cloudflared/config.yml:7-9` (túnel solo `^/api/v1`),
  `docker-compose.endurecido.yml` (servicio `api` con `HEFESTO_ROL: api`; `backoffice` en `net-private-admin`).
- Vector: en el despliegue endurecido el contenedor público (`api`) responde 404 a `/api/public/v1/quotes`; el único
  que la atiende es `backoffice`, que vive detrás de Cloudflare Access/VPN. Consecuencia doble: el cotizador público
  no funciona, y la presión para "hacerlo funcionar" empuja a exponer el backoffice o a abrir la frontera por
  rol a mano. Hoy también falta el binario del motor en la imagen (ver Por confirmar), así que el endpoint fallaría
  cerrado con 503 aunque llegara.
- Test que lo reproduce (Pest):
  ```php
  it('el rol api atiende la cotización pública', function () {
      config(['despliegue.rol' => 'api']);
      $this->postJson('/api/public/v1/quotes', peticionValida())->assertStatus(fn ($s) => $s !== 404);
      // hoy: 404 desde FronteraDeRol
  });
  ```
- Arreglo sugerido: añadir `api/public/v1/*` a la lista blanca del rol `api` (y sacarla del `backoffice`) y a la
  regla de ingreso del túnel público; con un test de candado que fije las dos cosas.

### [BAJA] COT-3 El testigo Turnstile no se reinicia tras usarlo: la segunda cotización siempre falla
- Categoría: accesibilidad / funcional (WCAG 3.3 — el usuario recibe un error que no causó)
- Dónde: `frontend-astro/src/components/react/QuoteForm.tsx:68-72` (sin `expired-callback` ni `timeout-callback`),
  `:104-128` (tras enviar no se llama `window.turnstile.reset()` ni se limpia `token`).
- Vector: un visitante cotiza, cambia una opción y vuelve a cotizar: se reenvía el mismo testigo, Cloudflare lo
  rechaza por duplicado y el servidor devuelve `turnstile_failed` ("Recarga la página"). Lo mismo si el testigo
  expira (~300 s). Con lector de pantalla o teclado, recargar y rehacer el formulario es una barrera real.
  Además, `:76-78` dice "Puedes cotizar igual" cuando el script no carga, pero el servidor rechazará sin testigo.
- Test que lo reproduce (vitest + Testing Library):
  ```ts
  it('reinicia Turnstile tras cada envío', async () => {
    const reset = vi.fn(); window.turnstile = { render: (_el, o) => { o.callback('t1'); return 'w'; }, reset } as any;
    vi.mocked(requestQuote).mockResolvedValue({ ok: true, quote: cotizacionFalsa });
    render(<QuoteForm apiBase="https://x" turnstileSiteKey="k" />);
    await userEvent.click(await screen.findByRole('button', { name: 'Cotizar' }));
    expect(reset).toHaveBeenCalled(); // hoy: nunca
  });
  ```
- Arreglo sugerido: guardar el id del widget, `turnstile.reset(id)` + `setToken('')` en el `finally` del envío y
  manejar `expired-callback`; corregir el texto del aviso de carga fallida.

### [BAJA] COT-4 Errores de campo sin anuncio ni foco tras enviar
- Categoría: accesibilidad (WCAG 3.3.1 / 4.1.3)
- Dónde: `frontend-astro/src/components/react/QuoteForm.tsx:105-111` (valida y pinta errores sin mover el foco),
  `:164-168` y equivalentes (los `<p>` de error aparecen sin región viva), `:303-307` (el `role="status"` se monta
  y desmonta con el estado, lo que varios lectores no anuncian).
- Vector: quien usa lector de pantalla pulsa «Cotizar», no oye nada y no sabe qué campo falló.
- Test que lo reproduce (Playwright + axe no lo detecta; test de comportamiento):
  ```ts
  test('el foco va al primer campo inválido', async ({ page }) => {
    await page.goto('/cotizar'); await page.fill('#quote-units', '0'); await page.click('text=Cotizar');
    await expect(page.locator('#quote-units')).toBeFocused(); // hoy: el foco queda en el botón
  });
  ```
- Arreglo sugerido: enfocar el primer campo con `aria-invalid` tras validar y dejar un contenedor `role="status"`
  siempre montado cuyo texto cambia.

### [BAJA] COT-5 La tabla `quotes` crece sin poda y guarda la salida completa del motor
- Categoría: rendimiento
- Dónde: `app/Http/Controllers/Api/PublicQuoteController.php:107-121` (`result => $output` por cada cotización
  anónima), `app/Models/Quote.php` (sin `Prunable`), `routes/console.php` (sin `model:prune` de `Quote`).
- Vector: cada POST válido inserta una fila con el JSON entero (BOM + carrito). Al tope global (100/min) son hasta
  ~144 000 filas/día; no hay nada que las lea por `public_id` (no hay endpoint GET), así que se acumulan sin uso.
- Test que lo reproduce (Pest): `expect(in_array(Prunable::class, class_uses_recursive(Quote::class)))->toBeTrue();`
  (hoy falso).
- Arreglo sugerido: `Prunable` con retención explícita (p. ej. 90 días) y `model:prune` en el scheduler; o guardar
  solo totales si el JSON completo no tiene consumidor.

### [BAJA] COT-6 Trabajo por petición sin caché y CORS sin `max_age`
- Categoría: rendimiento
- Dónde: `PublicQuoteController.php:67-85` (lee hasta 2 000 `BomOffer` y `QuoteSetting` y los serializa en cada
  petición), `config/cors.php` (`'max_age' => 0`: el POST JSON dispara un preflight `OPTIONS` en cada cotización).
- Vector: latencia doble por preflight y consulta+serialización de hasta ~1 MiB por petición en el camino síncrono.
- Test que lo reproduce: `expect(config('cors.max_age'))->toBeGreaterThan(0);` (hoy 0).
- Arreglo sugerido: `max_age` de 600–3600 s; cachear el lote de candidatos serializado invalidándolo desde el
  observer de `BomOffer`/`QuoteSetting`.

## Por confirmar
- **Motor ausente en la imagen:** ni `Dockerfile`, ni `docker/`, ni los compose mencionan `hefesto-bom`
  (`config('cotizador.engine_binary')` = `/usr/local/bin/hefesto-bom`). Si no se monta desde fuera, el endpoint
  responde siempre 503 en producción (falla cerrado, correcto en seguridad). Confirmar cómo llega el binario.
- **`Persona` con datos personales en claro** (`app/Models/Persona.php:47-58`: documento, teléfono, correo, fecha de
  nacimiento, dirección; sin cast cifrado). Es andamio heredado y el cotizador no lo usa (solo
  `app/Privacidad/BuscadorDePersonas.php`). Si no hay personas reales cargadas, es BAJA; si las hay, Ley 21.719 pide
  cifrar (las columnas `*_norm` generadas impiden cifrar sin rediseñar la búsqueda).
- **Sitio Astro sin CSP propia:** `frontend-astro` no trae `public/_headers` ni cabeceras; si Cloudflare Pages no las
  define, la página del cotizador (carga script de `challenges.cloudflare.com`) queda sin CSP. Revisar la
  configuración de Pages.
- Contraste: `--hf-muted` `#4f5b6b` sobre blanco ≈ 6,9:1 (cumple); no se midió el modo oscuro ni el foco
  (`focus-visible:outline-brand`) en navegador.

## Lo que está bien (breve)
- Lista cerrada de campos en `StoreQuoteRequest` (rechaza claves desconocidas) y `Quote` con `forceFill` solo del
  servidor: no hay mass assignment del total ni del `public_id`.
- Motor sin shell ni argv, con ruta absoluta validada, tope de 1 MiB, timeout y validación estricta del contrato.
- `TurnstileVerifier`: URL fija (sin SSRF), comprueba `hostname` y `action`, falla cerrado si se apaga en producción.
- El controlador no expone `id` ni `source_url` de las ofertas; no guarda IP, UA ni identidad (minimización).
- CORS con origen único y sin credenciales; ruta pública sin sesión ni cookies; `sin-cache`.
- API headless y webhook: VPN o Cloudflare Access con `hash_equals`, tokens hasheados (SHA-256), scopes, allowlist de
  recursos vacía (nada publicado), `quotes`/`quote-settings` excluidos; webhook con HMAC, tolerancia e idempotencia
  por `event_id`.
- Proxies de confianza explícitos (`TRUSTED_PROXIES` validado en `ProxiesDeConfianza`), panel tras VPN y MFA.
- Policies del cotizador: `QuoteSetting` no se crea ni se borra desde el panel; `BomOffer` por permisos de Shield.
- Formulario: labels asociados, `aria-invalid`/`aria-describedby`, áreas táctiles `min-h-11`, `motion-reduce`,
  tablas de resultado con `caption` y `scope`, región `aria-live` en el resultado.
- `git grep` de secretos: solo ejemplos ficticios en `.agents/skills/.../config.md:35` y
  `.claude/skills/.../config.md:35` (documentación de skills, no credenciales reales).
