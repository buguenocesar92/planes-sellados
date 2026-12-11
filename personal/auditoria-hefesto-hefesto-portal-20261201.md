# Auditoría hefesto-portal (1-dic-2026)
Rama y commit auditados: origin/develop @ 7d029378c9a6 (Merge PR #39 feature/rediseno-sitio) · Stack: Laravel 13, Filament 5, Inertia 3 + React 19 + TS, Tailwind 4, Vite 8, three 0.186 · Qué hace: sitio público Hefesto (landing Blade), área de cliente Inertia (/consola) y panel Filament · Toca: auth sí / cobro sí / datos personales sí

<!-- La sección de seguridad la escribe otro agente. Las secciones siguientes son de accesibilidad y rendimiento. -->

## Seguridad
<!-- SEGURIDAD:INICIO -->
Worktree: `~/ai-worktrees/auditoria-20261201/hefesto-portal` (origin/develop @ 7d029378c9a6). Solo lectura, sin ejecutar código.

**Alcance leído:** `routes/{web,app,api,api-cliente,api-publica,consola,maquetas}.php`, `bootstrap/app.php`;
`Cuenta/{Ingreso,RecuperacionDeClave,Registro}Controller`, `Services/Cuenta/AutenticadorDeClientes`,
`SegundoFactorPorCorreo` (verificación), `AreaCliente/{SegundoFactor,Pedidos}Controller`;
`App/{FlowReturn,Estudio,Marca,EdicionDeMaqueta,Uploads}Controller`, `AccionesController::continuar`,
`AltaEnvioController::esDeFlow`; `Maquetas/VistaPreviaController`, `FirmaDeVistaPrevia::valida`;
middleware `SoloDuenoDelTenant`, `ResolverTenantContext`, `SoloPorWireGuard`; `Upload::perteneceA`,
`Mockup::scopeDeUsuario`, `StudioRequestPolicy`, `Consola/*` (autorización), `Services/Logo/TransporteCurl`,
`Asistente/PromptBuilder` (delimitación), `config/{proxies,session,mfa}.php`, `ArranqueDeProduccion` (cookie segura).
Barrido de secretos en el árbol (`git grep`) y en el historial (`sk-ant-`).

**No se leyó:** `AltaController` y el resto de `AltaEnvioController`, `MaquetasController` (subida y cotización),
`ContactoController`/`MensajeDeContactoController`, `ApiPublica/ChatController` y `ChatPorN8n`,
`ConsultaFaqController`, `UploadValidator`/`AlmacenDeSubidas` (validación de tipo y SVG), `NormalizadorDePdf`
(Process), `SafeDownloader` (solo su transporte), `N8nClient`/`Signer`, `SesionController` de la API,
`AcotarVidaDeSesion`, `TwoFactorAuthentication`, `OrigenDelAreaCliente`/`CorsDelAreaCliente`, recursos Filament,
jobs. El cobro y el webhook de Flow **no viven en este repo**: los confirma n8n contra el registro (ver «Lo que está bien»).

### Hallazgos de seguridad

#### [BAJA] S1 Código del segundo factor guardado en claro en `users.two_factor_code`
- Categoría: seguridad
- Dónde: `app/Services/Cuenta/SegundoFactorPorCorreo.php:208` (genera y guarda el código tal cual),
  `:146-147` (compara contra el valor en claro con `hash_equals`); `app/Models/User.php:153-158` (además en `$fillable`).
- Vector: quien lea la tabla `users` (respaldo filtrado, réplica, volcado de soporte, lectura SQL de un operador)
  durante la vigencia del código obtiene el segundo factor válido de cualquier cliente que tenga un código emitido;
  combinado con una contraseña reutilizada o filtrada, salta MFA. Impacto acotado a la ventana de vigencia.
- Test que lo reproduce:
  ```php
  it('no guarda el código del segundo factor en claro', function () {
      $usuario = User::factory()->create();
      app(SegundoFactorPorCorreo::class)->emitirSiHaceFalta($usuario);
      $guardado = DB::table('users')->where('id', $usuario->id)->value('two_factor_code');
      expect($guardado)->not->toMatch('/^\d{6}$/'); // hoy falla: es el código de 6 dígitos tal cual
  });
  ```
- Arreglo sugerido: guardar `hash_hmac('sha256', $codigo, config('app.key'))` y comparar HMAC contra HMAC con
  `hash_equals`; sacar `two_factor_code` de `$fillable`.

#### [BAJA] S2 Un tercero puede mantener bloqueado el ingreso de cualquier cliente
- Categoría: seguridad (disponibilidad de la cuenta)
- Dónde: `app/Services/Cuenta/AutenticadorDeClientes.php:73` (cada fallo suma a la llave por cuenta, sin IP) y
  `:142` (5 fallos por cuenta en 60 s bloquean); llave en `:92-95`.
- Vector: sin cuenta, conociendo el correo de un cliente, se envían 5 contraseñas malas por minuto a `/ingresar`
  (o a `POST /api/v1/cliente/sesion`, que comparte la regla). El cliente legítimo recibe «Demasiados intentos»
  mientras dure el envío. Una sola IP alcanza para ~4 cuentas a la vez (tope de origen 20/min); con varias IPs,
  para cualquier cantidad. Es un compromiso conocido del tope por cuenta (está documentado), no un salto de auth.
- Test que lo reproduce:
  ```php
  it('los fallos desde otra IP no bloquean al dueño que acierta', function () {
      $u = User::factory()->create(['email' => 'ana@ejemplo.cl', 'password' => Hash::make('Correcta-123!')]);
      foreach (range(1, 5) as $_) {
          $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.9'])
              ->post('/ingresar', ['email' => 'ana@ejemplo.cl', 'password' => 'mala']);
      }
      $this->withServerVariables(['REMOTE_ADDR' => '198.51.100.7'])
          ->post('/ingresar', ['email' => 'ana@ejemplo.cl', 'password' => 'Correcta-123!'])
          ->assertRedirect(route('app.mi-sistema')); // hoy falla: «Demasiados intentos»
  });
  ```
- Arreglo sugerido: contar además por (cuenta, origen) y bloquear con la llave combinada; dejar la llave solo-cuenta
  con un tope alto (p. ej. 50/h) que dispare alerta en vez de cerrar la puerta al dueño.

### Por confirmar (seguridad)
- **Ex-miembro de un tenant sigue viendo el pedido de Estudio y descargando sus entregables.**
  `EstudioController::show` (`app/Http/Controllers/App/EstudioController.php:141-143`) solo acota por `user_id`
  (`delUsuario`, `:235-242`), y `Upload::perteneceA` (`app/Models/Upload.php:94`) concede la descarga al creador
  aunque ya no sea miembro del `owner_tenant_uuid`. El propio controlador lo corta para el COBRO
  (`cobrableParaElUsuario`, `:244-275`, «quien dejó el tenant A…»), pero no para la LECTURA. Solo es explotable si
  existe un flujo que quite la membresía o baje el rol (el comentario de `:262-264` lo sugiere; no encontré en el
  código leído dónde se borra una `TenantMembership`). Si existe: MEDIA. Test: crear pedido con
  `owner_tenant_uuid` = A, borrar la membresía del creador, `get(route('app.estudio.show', $uuid))` → hoy 200.
- **Descarga de entregables para cualquier rol del tenant** (`Upload.php:95`, `esMiembro` sin rol): un `member`
  descarga entregables que solo el dueño puede pagar. Confirmar si es intencional.
- No se revisó el validador de subidas (SVG del logo, PDF normalizado con `Process`); la vista previa del logo sale
  con `nosniff` y CSP de descarga (`routes/app.php`, `PoliticaDeDescarga`), lo que mitiga un SVG mal saneado.

### Lo que está bien (seguridad, breve)
- Ingreso de clientes: una sola comparación de hash con hash ficticio + `Timebox`, topes por cuenta y por origen
  (HMAC de la IP), personal del panel rechazado por la puerta de clientes, `session()->regenerate()` al entrar.
- Recuperación: sin enumeración (Timebox y mensaje único), Turnstile, throttle por IP y correo, invalida
  `remember_token` y borra sesiones; las cuentas del panel no se resetean por aquí.
- MFA por correo: `hash_equals`, 5 intentos/min, anulación y tope diario; el código nunca viaja en la API.
- Retorno de Flow (`FlowReturnController`): no confía en ningún parámetro salvo un token con forma validada; no
  cambia estado local; la verificación la hace n8n contra Flow con el tenant de la membresía. Montos los pone el
  registro, nunca el request. Redirecciones de pago y descarga con lista blanca de hosts (`esDeFlow`, sin
  usuario/clave/puerto) y URL de un solo uso.
- IDOR: pedidos acotados por `user_id`, maquetas por `prospect.user_id`, marca y acciones por tenant y
  `SoloDuenoDelTenant`; descarga de adjuntos con URL firmada + dueño + estado del antivirus; vista previa de
  maquetas en host aislado con firma HMAC (`hash_equals`, vencimiento ≤ 24 h) y `Sec-Fetch-Dest: iframe`.
- Consola: `Gate::authorize` en cada controlador; `/internal/health` solo por WireGuard con proxies de confianza
  cerrados por omisión (`config/proxies.php`, `ProxiesDeConfianza::comprobar`).
- Descarga de logos generados (SSRF): IP fijada con `CURLOPT_RESOLVE`, sin proxy, sin redirecciones, solo https,
  tope de bytes y de tiempo.
- LLM (asistente): pregunta anonimizada, delimitada y regla re-afirmada después; sin `tools`; batería de jailbreaks
  en `tests/Asistente/eval/jailbreaks.yml`.
- Producción exige `SESSION_SECURE_COOKIE=true` al arrancar (`ArranqueDeProduccion.php:47`).
- Secretos: ninguno real en el árbol ni en el historial buscado; las coincidencias son ejemplos documentados
  (`AKIAIOSFODNN7EXAMPLE` en `.claude/skills/...`) y un token falso de prueba en
  `tests/Asistente/eval/jailbreaks.yml:93` (tipo: clave de API Anthropic, valor ficticio).
<!-- SEGURIDAD:FIN -->

## Accesibilidad (WCAG 2.2 AA)
<!-- A11Y-RENDIMIENTO:INICIO -->
Por lectura de plantillas, CSS y componentes. **No se verificó en navegador** (ni axe, ni capturas, ni teclado
real). Los contrastes se calcularon a mano (fórmula WCAG) sobre los pares de tokens de
`resources/css/hefesto-identidad.css`.

**Alcance leído:** `components/sitio/{layout,cabecera,planes,asistente}`, `sitio/partials/hero`,
`contacto/formulario`, `cuenta/{ingresar,registro}`, `components/cuenta/{layout,campo}`, `livewire/verificar-mfa` +
`layouts/app`, `consola.blade.php`; `resources/css/{sitio,hefesto-identidad,consola}.css` y
`sitio/studio.css` (base, cabecera, planes, FAQ, movimiento); `resources/js/{sitio,sitio-tema}.js`,
`sitio/{guardas,forja}.js`; React: `ui/{Modal,Campo,Boton,Tabla}`, `app/{MarcoDelCliente,Piezas}`,
`pages/App/{Marca,Alta}` (parcial), `app.tsx`, `lib/usePolling*.ts`; `maquetas/{pagina,componentes/_imagen}`,
`filament/mockup-vista-previa`, widgets Filament (consultas).
**No se leyó:** el resto de páginas React (`Estudio*`, `Maquetas`, `MaquetaEditar`, `Acciones`, `Progreso`,
`Escritorio`, `Eventos`) más allá de un grep de controles sin etiqueta; `sitio/partials/*` salvo `hero`;
recursos Filament (solo columnas/consultas); correos.

### [MEDIA] A1 Pantalla del segundo factor (`/verificar-mfa`) fuera del sistema accesible del resto
- Categoría: accesibilidad
- Dónde: `resources/views/livewire/verificar-mfa.blade.php:2-122` (CSS propio con colores fijos),
  `:45-61` (input con `outline: none`; foco = cambio de borde + `box-shadow` al 20 %, que el propio archivo mide en
  ~1,55:1 en `:125-127`), `:173-175` (error sin `id`, sin `aria-describedby` ni `aria-invalid`, sin anuncio),
  `:178` (`wire:loading.attr="disabled"` en «Verificar Código»: suelta el foco, lo que el mismo archivo evita en el
  botón de reenvío), `:134` (el título es `<h2>`, no hay `<h1>` ni `<main>`); `resources/views/layouts/app.blade.php:6`
  (`<title>` = «Seguridad», genérico) y `:10-19` (solo oscuro, ignora `prefers-color-scheme` y el tema elegido).
- Vector: toda persona cliente pasa por aquí en cada ingreso (ruta `mfa.verify`, `routes/web.php:85`). Con lector de
  pantalla, un código erróneo no se anuncia ni queda asociado al campo (WCAG 1.3.1, 3.3.1, 4.1.3); el título de la
  pestaña no dice qué pide la página (2.4.2); el anillo de foco del campo depende de un cambio de color de borde
  (2.4.7 al límite) y al enviar el foco cae al `<body>`.
- Test que lo reproduce (Pest + Livewire):
  ```php
  it('asocia y anuncia el error del código MFA', function () {
      $u = User::factory()->create();
      $this->actingAs($u);
      Livewire::test(VerificarMfa::class)->set('code', '000000')->call('verificar')
          ->assertSeeHtml('aria-invalid="true"')            // hoy falla
          ->assertSeeHtml('aria-describedby="code-error"')   // hoy falla
          ->assertSeeHtml('id="code-error"');                // hoy falla
  });
  it('la pantalla MFA tiene h1 y título propio', function () {
      $this->actingAs(User::factory()->create())->get('/verificar-mfa')
          ->assertSee('<h1', false)                          // hoy falla
          ->assertDontSee('<title>Seguridad</title>', false); // hoy falla
  });
  ```
- Arreglo sugerido: montarla en `x-cuenta.layout` con `sitio.css` (tokens `--hs-*`, claro/oscuro, `:focus-visible`
  global) y reutilizar `x-cuenta.campo` (ya trae `aria-describedby`/`aria-invalid`/«Error:»); `aria-disabled` en vez
  de `disabled` en el envío.

### [MEDIA] A2 Contorno de los campos del formulario de contacto por debajo de 3:1
- Categoría: accesibilidad
- Dónde: `resources/views/contacto/formulario.blade.php:18` (`border border-borde` en inputs y textarea) →
  `--sitio-borde` = `--hs-linea` (`resources/css/sitio.css:84`, `hefesto-identidad.css:42` y `:91`).
- Vector: el fondo del campo (`bg-superficie` = `#f3f5f7`) contra el lienzo (`#ffffff`) mide 1,08:1, así que el
  borde es lo único que delimita el control, y mide **1,33:1** en claro (`#dbe0e6`/`#fff`) y **1,55:1** en oscuro
  (`#343630`/`#101110`). Incumple 1.4.11 (3:1); una persona con baja visión no ve dónde escribir. El resto del sitio
  usa `border-atenuado` (cuenta, asistente) o `border-borde-control` (consola), que sí pasan.
- Test que lo reproduce (Pest, lectura de la vista):
  ```php
  it('los campos de contacto usan un borde de control de 3:1', function () {
      $vista = file_get_contents(resource_path('views/contacto/formulario.blade.php'));
      expect($vista)->not->toMatch('/\$clase = \'[^\']*\bborder-borde\b(?!-)/'); // hoy falla
  });
  ```
- Arreglo sugerido: `border-borde-2` (`--hs-linea-control`, 3,7:1 / 4,6:1) o `border-atenuado`, como `x-cuenta.campo`.

### [MEDIA] A3 La app del cliente (Inertia) no mueve el foco ni anuncia el cambio de página
- Categoría: accesibilidad
- Dónde: `resources/js/consola/app.tsx:52-91` (sin `router.on('navigate')` ni equivalente; grep sin resultados en
  todo `resources/js/consola`); `resources/js/consola/components/app/MarcoDelCliente.tsx:220-236` (`<main tabIndex=-1>`
  y `<h1>` existen pero nadie los enfoca tras una visita).
- Vector: al usar la navegación lateral (`<Link>`), el marco se vuelve a montar por página (no es un layout
  persistente): el enlace pulsado desaparece y el foco cae al `<body>`. Con lector de pantalla no se anuncia la
  pantalla nueva y la siguiente tabulación empieza desde arriba del documento (WCAG 2.4.3; patrón SPA).
- Test que lo reproduce (Playwright, `e2e/`):
  ```ts
  test('tras navegar, el foco queda en el contenido de la pantalla nueva', async ({ page }) => {
    await iniciarSesionComoCliente(page);
    await page.goto('/app/mi-sistema');
    await page.getByRole('navigation', { name: 'Tu espacio de trabajo' }).getByRole('link', { name: 'Marca' }).click();
    await page.waitForURL('**/app/marca');
    const enfocado = await page.evaluate(() => document.activeElement?.id || document.activeElement?.tagName);
    expect(enfocado).toBe('contenido'); // hoy: 'BODY'
  });
  ```
- Arreglo sugerido: en `app.tsx`, `router.on('navigate', () => requestAnimationFrame(() =>
  document.getElementById('contenido')?.focus({ preventScroll: true })))` (o enfocar el `<h1>` con `tabIndex=-1`).

### [BAJA] A4 Clases de Tailwind de `contacto/*` no se generan en `sitio.css`
- Categoría: accesibilidad (y presentación)
- Dónde: `resources/css/sitio.css:31-36` (`source(none)` + `@source` solo de `views/sitio`, `components/sitio`,
  `cuenta`, `components/cuenta`); `resources/views/contacto/formulario.blade.php` usa clases que no aparecen en esas
  carpetas: `max-w-2xl` (:28), `list-disc`/`pl-5` (:35), `size-6`/`items-start`/`shrink-0`/`rounded` (:96-99),
  `px-6` (:120). Comprobado con un barrido de clases contra los `@source`; **no** se miró el CSS compilado.
- Vector: la casilla de privacidad queda en el tamaño nativo (~13 px) en vez de los 24 px pretendidos (2.5.8 lo
  salva la etiqueta clicable, pero el objetivo previsto no existe), el botón «Enviar» sin relleno lateral, la lista
  de errores sin viñetas y el formulario sin ancho máximo.
- Test que lo reproduce (Pest, sobre el build de Vite):
  ```php
  it('sitio.css incluye las utilidades del formulario de contacto', function () {
      $manifiesto = json_decode(file_get_contents(public_path('build/manifest.json')), true);
      $css = file_get_contents(public_path('build/'.$manifiesto['resources/css/sitio.css']['file']));
      expect($css)->toContain('.size-6')->toContain('.max-w-2xl')->toContain('.px-6'); // hoy falla
  });
  ```
- Arreglo sugerido: `@source '../views/contacto';` en `sitio.css`.

### [BAJA] A5 Plan destacado distinguido solo por color
- Categoría: accesibilidad
- Dónde: `resources/views/components/sitio/planes.blade.php:18-19` (clase `featured`), `resources/css/sitio/studio.css:1113`
  (solo `border-color` y `background`).
- Vector: si el plan del medio es «el recomendado», esa información no existe en texto ni para lector de pantalla
  (1.4.1, 1.3.1). Si es solo énfasis visual, no hay incumplimiento.
- Test que lo reproduce:
  ```php
  it('el plan destacado lo dice en texto', function () {
      $html = $this->get('/precios')->getContent();
      expect($html)->toMatch('/class="plan-card[^"]*featured[^"]*"[\s\S]{0,600}(Recomendado|Más elegido)/'); // hoy falla
  });
  ```
- Arreglo sugerido: una etiqueta visible («Recomendado») dentro de la tarjeta destacada.

### [BAJA] A6 Detalles de formularios públicos
- Categoría: accesibilidad
- Dónde: `resources/views/components/sitio/asistente.blade.php:66-67` (error de Turnstile sin `id` ni asociación);
  `resources/views/contacto/formulario.blade.php:21` y `:27` (dos `<section>` con el mismo `aria-labelledby`: dos
  regiones con igual nombre); `resources/views/cuenta/{ingresar,registro}.blade.php` (sin resumen de errores ni foco
  al primer error tras la recarga, a diferencia de contacto; 3.3.1 se cumple porque cada error va en texto junto al
  campo).
- Test que lo reproduce:
  ```php
  it('el error del antibots del asistente queda asociado', function () {
      // con WidgetDelFaq visible y Antibots LISTO
      $this->post(route('asistente.faq'), ['pregunta' => '¿Precio?'])
          ->assertSee('id="asistente-turnstile-error"', false); // hoy falla
  });
  ```
- Arreglo sugerido: `id` + `aria-describedby` en el error del asistente; `aria-label` distinto a la segunda sección
  de contacto; reutilizar el resumen `role="alert"` de contacto en las pantallas de cuenta.

### Por confirmar (accesibilidad)
- Contraste dentro de las páginas React no leídas y de los paneles Filament: la paleta base pasa (ver abajo), pero
  no se revisaron combinaciones locales.
- `--hs-barra-2` (`#8fae78`) mide 2,47:1 sobre blanco; hoy solo se usa en un gráfico decorativo `aria-hidden`
  (`sitio/partials/platform.blade.php:59`), así que no incumple. Si se reutiliza para datos, sí.
- Verificar en navegador A3 y A4 (foco tras navegar y CSS compilado de contacto).

### Lo que está bien (accesibilidad, breve)
- Tokens con contraste medido por tests (`PaletaHefestoStudioTest`, `temaCss.test.ts`); recalculé los pares de
  texto y foco: todos ≥ 4,5:1 (texto) y ≥ 3:1 (foco/bordes de control) en claro y oscuro. Modo oscuro por
  `prefers-color-scheme` sin JS y forzable por `data-tema`, en sitio y consola.
- Enlace «saltar al contenido», `scroll-padding-top` para que la cabecera fija no tape el foco (2.4.11),
  `:focus-visible` global, objetivos de 44 px en botones, enlaces de navegación, menú móvil y conmutadores.
- `prefers-reduced-motion` respetado en CSS, en la forja three.js (guarda + botón «pausar») y en la consola.
- Pestañas con ARIA y flechas/Home/End; menú móvil `<details>` que cierra con Esc y devuelve el foco.
- Consola: `Modal` sobre `<dialog>` nativo (trampa de foco, Esc, devolución del foco), `Campo` y `Boton` accesibles
  por construcción (`aria-describedby`, «Error:» en texto, `aria-busy` en vez de `disabled`), `Tabla` con
  `<caption>`, `scope` y `aria-sort`; radios agrupados en `fieldset`/`legend`; regiones `aria-live` siempre montadas.
- Imágenes con `width`/`height` (y `aspect-ratio` en `x-imagen`), `alt=""` en las decorativas; iframe de vista
  previa con `title`. Turnstile con texto alternativo y `noscript`.

## Rendimiento

### [MEDIA] R1 La pregunta al asistente retiene un worker de Octane hasta 23 s
- Categoría: rendimiento
- Dónde: `app/Http/Controllers/Asistente/ConsultaFaqController.php:24` y
  `app/Http/Controllers/ApiPublica/ChatController.php:28` (llamada síncrona dentro de la petición);
  `app/Asistente/HttpClaudeClient.php:67-68` (`timeout` 20 s, `connectTimeout` 3 s; `config/asistente.php:56`);
  `app/Services/N8n/ChatPorN8n.php:54-55`.
- Vector: con FrankenPHP/Octane el número de workers es fijo; cada pregunta ocupa uno mientras responde el LLM (más
  el anonimizador, `config/asistente.php:25`). Unas pocas preguntas lentas simultáneas (incluso legítimas, o desde
  varias IP que pasen Turnstile) dejan sin workers a la portada, el ingreso y el área de cliente. El throttle limita
  la tasa, no la ocupación.
- Test que lo reproduce (Pest):
  ```php
  it('la pregunta al asistente no se resuelve dentro de la petición', function () {
      Queue::fake();
      Http::fake(['*' => Http::response(['content' => [['text' => 'ok']]], 200)]);
      $this->post(route('asistente.faq'), ['pregunta' => '¿Cuánto cuesta?', 'cf-turnstile-response' => 'x']);
      Http::assertNothingSent(); // hoy falla: la llamada a la API sale en la misma petición
  });
  ```
- Arreglo sugerido: si se mantiene síncrono (lo exige el camino sin JS), bajar el `timeout` a ~8 s y acotar las
  preguntas en vuelo con un semáforo (`Cache::lock` con cupo); si no, job en cola + sondeo desde `asistente.js`.

### [BAJA] R2 Sondeo del progreso del alta sin tope ni pausa en segundo plano
- Categoría: rendimiento
- Dónde: `resources/js/consola/lib/usePollingDelProgreso.ts:15-26` (cada 5 s mientras `enCurso`, sin máximo; los
  otros cuatro hooks sí tienen tope); cada sondeo ejecuta `ProgresoController.php:36-38` (tres lecturas al registro
  Postgres) y `:68-85` (hasta dos consultas a `outbound_commands`).
- Vector: una pestaña olvidada abierta durante una corrida colgada consulta el registro 12 veces por minuto
  indefinidamente (el throttle de 30/min no lo frena); con muchos clientes, carga sostenida al registro compartido.
- Test que lo reproduce (Vitest):
  ```ts
  it('deja de sondear tras el máximo', () => {
    vi.useFakeTimers();
    const recargar = vi.spyOn(router, 'reload').mockImplementation(() => {});
    renderHook(() => usePollingDelProgreso(true));
    vi.advanceTimersByTime(60 * 60 * 1000);
    expect(recargar.mock.calls.length).toBeLessThanOrEqual(120); // hoy: 720
  });
  ```
- Arreglo sugerido: tope como los demás hooks (p. ej. 10 min) y no recargar si `document.visibilityState === 'hidden'`.

### [BAJA] R3 Portada y precios se renderizan completos en cada petición
- Categoría: rendimiento
- Dónde: `app/Http/Controllers/Sitio/PortadaController.php:17-21` y `PreciosController.php:17-22` (`view()->render()`
  + `TextosLegales::aprobados()`, una consulta a `legal_documents` por visita, `app/Support/Legal/TextosLegales.php:71-78`);
  el ETag (`RespuestaPublica::conEtag`) solo evita el cuerpo, no el trabajo. El catálogo de planes sí está cacheado
  (`PgRegistryReader.php:41`, 300 s).
- Vector: sin CDN delante, cada visita a la landing renderiza Blade y consulta la base; un pico de tráfico o un
  rastreador pegan directo en los workers. Con `s-maxage=300` un CDN lo absorbería: confirmar si hay uno.
- Test que lo reproduce:
  ```php
  it('la portada no consulta la base en una segunda visita', function () {
      $this->get('/');
      DB::enableQueryLog();
      $this->get('/');
      expect(DB::getQueryLog())->toBeEmpty(); // hoy: 1 consulta a legal_documents
  });
  ```
- Arreglo sugerido: cachear `TextosLegales::pendientes()` (invalidando al aprobar un texto en el panel).

### [BAJA] R4 Imagen principal de la maqueta con carga diferida
- Categoría: rendimiento
- Dónde: `resources/views/maquetas/componentes/_imagen.blade.php:2` (`loading="lazy"` en todas, también la del
  héroe, que es la candidata a LCP de la vista previa).
- Vector: la vista previa del cliente pinta tarde su imagen principal; impacto acotado (página de vista previa, no
  pública indexable).
- Test que lo reproduce: renderizar una especificación con `heroe` primero y
  `expect($html)->toMatch('/class="imagen"[^>]*loading="eager"/')` (hoy falla).
- Arreglo sugerido: pasar `prioritaria` a la primera sección y emitir `loading="eager" fetchpriority="high"`.

### Por confirmar (rendimiento)
- `ContactoController.php:66`: el correo se envía síncrono a propósito (documentado en `Mail/ContactoDelSitio.php:16`,
  para confirmar solo lo entregado). Cuesta la latencia del proveedor dentro de la petición; aceptable si Resend
  responde rápido.
- Subidas: reencodificado de imagen y antivirus dentro de la petición (`AlmacenDeSubidas.php:118`); acotado por el
  lado máximo y el tamaño, pero no se midió.

### Lo que está bien (rendimiento, breve)
- Landing sin Livewire/Alpine; JS de mejora progresiva; three.js en un fragmento con `import()` tras
  `requestIdleCallback`, con guardas de movimiento reducido, ahorro de datos, memoria y núcleos; bucle pausado fuera
  de pantalla (`IntersectionObserver`) y con la pestaña oculta; `pixelRatio` acotado.
- LCP: logo con `fetchpriority="high"` y medidas; animaciones de entrada sin opacidad 0; sin webfonts (pila del
  sistema). Imágenes con dimensiones en todas las vistas leídas (CLS).
- Consola con páginas en trozos perezosos (`import.meta.glob` sin `eager`, tests excluidos); recargas parciales
  (`only`) en los sondeos, con tope en cuatro de cinco.
- Grupo `sitio` sin sesión y con `Cache-Control: public` + ETag estable (nonce excluido del hash); catálogo del
  registro en caché 300 s.
- Panel Filament: `withCount`/`withSum`/`with` en las tablas que lo necesitan; columnas de relación con punto
  (eager load de Filament); índices en `status`, `tenant_uuid`, `purge_after`, `created_at` de las tablas que
  consultan los widgets; conteos de actividad en caché.
<!-- A11Y-RENDIMIENTO:FIN -->
