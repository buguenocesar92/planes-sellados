# Crítica del plan `hefesto-sso-oidc`

Contrasté el diagnóstico con el código y las líneas citadas cuadran. En `bootstrap/app.php:255-257`, `TwoFactorAuthentication.php:54`, `AcotarVidaDeSesion.php:39,110-112`, `VerificarMfa.php:65-66,240-242`, `User.php:80-87,109-132`, `AutenticadorDeClientes.php:128` y `CabecerasDeEndurecimiento.php:36-37`, el código dice lo que el plan afirma. Los problemas están en los tests y en algunos contratos.

## Objeciones

1. **Tarea 3, el test del refresco denegado falla por dos motivos.** El test `el refresh se niega si ya no es fundador…` (plan:581-594) no puede pasar con el contrato de `GrantDeRefrescoDelSso` (plan:356):
   - `OAuthServerException::accessDenied()` de league responde **401**, no 400. El test exige `assertStatus(400)`.
   - El contrato dice que se lanza «ANTES de emitir nada», así que el access token original sigue con `revoked=false`. Entonces `where('revoked', false)->count()` da 1, no 0.

   **Corrección:** lanzar `OAuthServerException::invalidGrant('…')` (400, `invalid_grant`, el error correcto según RFC 6749 §5.2). Antes de lanzarla, revocar en `oauth_access_tokens` y `oauth_refresh_tokens` los tokens de ese usuario y cliente.

2. **Tarea 3, el test de vencimiento del código no puede funcionar.** El test `el código vence a los 60 segundos` (plan:549-559) usa `$this->travel(61)->seconds()`. Esa función solo mueve el reloj de Carbon. `AuthCodeGrant` de league calcula la expiración con `new DateTimeImmutable()` y la valida con `time() > expire_time`, ambos con el reloj real. El código sigue vigente y el test se queda en rojo para siempre.

   **Corrección:** quitar el `travel` y medir la vida guardada:
   ```php
   $vence = \Illuminate\Support\Carbon::parse(DB::table('oauth_auth_codes')->value('expires_at'));
   expect($vence->lessThanOrEqualTo(now()->addSeconds(61)))->toBeTrue()
       ->and($vence->greaterThan(now()->addSeconds(50)))->toBeTrue();
   ```

3. **Después de la Tarea 5, los tests de la Tarea 3 dejan de probar `GrantDeRefrescoDelSso`.** La Tarea 5 agrega ganchos en `AsignacionDeRol`:
   - en `created`, si el usuario tiene acceso al panel, `revocarTodo`;
   - en `deleted`, si se quita `fundador`, `revocarTodo`.

   Los dos casos del dataset (`removeRole('fundador')` y `assignRole('super_admin')`) revocan los tokens por esos ganchos. El 400 sale igual aunque `GrantDeRefrescoDelSso` se borre. Es un test que pasa con el código mal.

   **Corrección:** en ese test, cambiar el estado sin pasar por el pivote. Para «sin rol»: `Role::findByName('fundador')->revokePermissionTo('sso.acceder'); app(PermissionRegistrar::class)->forgetCachedPermissions();`. Para «con panel»: dar el permiso `access_panel_admin` al rol `fundador`. Agregar además, antes del refresh, una aserción de que el refresh token sigue sin revocar.

4. **Un invitado en `/verificar-mfa` pierde el regreso al authorize.** `redirectGuestsTo` se ejecuta dentro de `redirect()->guest()` del manejador de `AuthenticationException`. Ese método **sobrescribe** `url.intended` con la URL actual (`/verificar-mfa`). Después del ingreso, `intended()` lleva a `/verificar-mfa` y, tras el segundo factor, a `homePath()`, no a `/oauth/authorize`.

   Pasa algo parecido en `AcotarVidaDeSesion`: la condición «`verificar-mfa` con `url.intended` del SSO» (plan:368) hay que evaluarla **antes** de `invalidate()`, que borra la sesión. El plan no fija ese orden.

   **Corrección:**
   - En `withExceptions`, para `AuthenticationException` en `verificar-mfa` con `url.intended` del SSO, responder `redirect()->route('ingresar')` sin `guest()`.
   - En `AcotarVidaDeSesion::cerrar`, leer `url.intended` antes de invalidar y volver a escribirlo después.
   - En los tests `un invitado en /verificar-mfa…` y `una sesión vencida en /oauth…`, agregar `->assertSessionHas('url.intended', <url del authorize>)`.

5. **La idempotencia de `RevocadorSso` vía `request()->attributes` falla fuera de una petición HTTP** (plan:786). En un worker de cola o en un comando largo, `request()` es una sola instancia durante toda la vida del proceso. Después de la primera revocación de un usuario, las siguientes de ese mismo usuario se saltarían hasta reiniciar el proceso.

   **Corrección:** quitar la marca y hacer la operación idempotente por los datos. Los destinatarios se calculan solo con tokens **no revocados** y filas de `sso_consentimientos`; como el paso (3) las revoca o borra, una segunda llamada no encuentra a nadie. El test `una sola vez por petición` sigue valiendo tal cual.

6. **Los ganchos de `AsignacionDeRol` pueden leer roles viejos** (plan:787, 790). En `created` y `deleted` del pivote, el `User` de Spatie todavía tiene la relación `roles` en memoria sin refrescar.

   **Corrección:** especificar que el gancho carga `User::query()->find($pivot->getAttribute(GuardaDeRolAdministrador::columnaDelModelo()))` y llama a `forgetCachedPermissions()` antes de `canAccessPanel`. Además, despachar `AvisarCierreDeSesionSso` con `->afterCommit()`: Filament guarda los roles dentro de una transacción.

7. **`SSO_SOLO_FUNDADORES` deja en el `.env` un interruptor que abre el SSO a cualquier cliente** (plan:139). Eso contradice D7: abrir el SSO a no fundadores está fuera de alcance.

   **Corrección:** quitar la variable y la clave `solo_fundadores`, y que `SoloFundadoresSso` exija siempre `esFundador()`. La otra opción es forzar `true` fuera de `local` y `testing` con `InterruptorDeSeguridad`, como ya hace `config/portal.php:34`.

8. **El limitador `oauth-token` puede dar 500** (plan:154). Si `client_id` llega como arreglo (`client_id[]=x`), `$r->input('client_id').'|'` lanza «Array to string conversion».

   **Corrección:** `$id = $r->input('client_id'); $id = is_string($id) ? $id : ($r->getUser() ?? '-');` y agregar ese caso al test de límites de la Tarea 4.

9. **`ExigirPkce` no dice qué hacer si falta `redirect_uri`** (plan:641). league acepta omitirlo cuando el cliente tiene un solo URI.

   **Corrección:** exigir `redirect_uri` presente, de tipo string y exacto. Agregar al dataset `exige PKCE S256 y nonce` el caso `'sin redirect_uri' => [['redirect_uri' => null]]` y también `'client_id arreglo'`.

10. **Los cambios a `CabecerasDeEndurecimiento` no traen el test escrito** (plan:372). Solo se describen los «casos nuevos». El flujo exige tests de aceptación completos en un middleware global de zona sensible.

    **Corrección:** escribir los casos en el plan, por ejemplo:
    ```php
    it('respeta DENY y no-referrer y pisa los valores laxos', function () {
        Route::middleware('web')->get('/__estricta', fn () => response('x')->withHeaders(['X-Frame-Options' => 'DENY', 'Referrer-Policy' => 'no-referrer']));
        Route::middleware('web')->get('/__laxa', fn () => response('x')->withHeaders(['X-Frame-Options' => 'ALLOWALL', 'Referrer-Policy' => 'unsafe-url']));
        $this->get('/__estricta')->assertHeader('X-Frame-Options', 'DENY')->assertHeader('Referrer-Policy', 'no-referrer');
        $this->get('/__laxa')->assertHeader('X-Frame-Options', 'SAMEORIGIN')->assertHeader('Referrer-Policy', 'strict-origin-when-cross-origin');
    });
    ```
    Agregar también un caso con `same-origin`.

11. **`$esperado` en `recorrido completo` depende del host** (plan:460). `Request::create($this->url)` arma la URL con `http://localhost`, pero las peticiones del test van a `config('app.url')`.

    **Corrección:** `$esperado = \Illuminate\Http\Request::create(url($this->url))->fullUrl();`. Así toma el mismo host y ordena la query igual que `redirect()->guest()`. Hacer lo mismo en plan:472.

12. **Los enganches de Passport en el contenedor son ambiguos** (plan:152, 352, 356). «Se vuelve a registrar el grant», «registrado en el contenedor» y «con `enableGrantType`» no dicen cómo. Un implementador sin criterio puede llamar a `enableGrantType` en `boot()` sobre un singleton todavía no resuelto, o crear una recursión al resolver `Bridge\AuthCodeRepository` dentro de su propio binding.

    **Corrección:**
    - Usar `$this->app->afterResolving(AuthorizationServer::class, fn ($s) => $s->enableGrantType($grant, Passport::tokensExpireIn()))`.
    - El grant se arma con `setRefreshTokenTTL(Passport::refreshTokensExpireIn())` y `revokeRefreshTokens(Passport::$revokeRefreshTokenAfterUse)`.
    - Los decoradores instancian el original con `new \Laravel\Passport\Bridge\AuthCodeRepository()` y `new …\AccessTokenRepository(app(TokenRepository::class), app(Dispatcher::class))`, según la firma real en `vendor`, nunca con `app()` sobre la misma clase.

13. **La versión de `lcobucci/jwt` queda fija sin necesidad** (plan:121). `composer require lcobucci/jwt:<esa versión>` deja una versión exacta y bloquea los parches de seguridad que traiga `composer update`.

    **Corrección:** `composer require "lcobucci/jwt:^<major>.<minor>"`, con el major y minor que resuelva league/oauth2-server.

14. **Al validar URIs en `hefesto:sso-cliente` falta exigir host** (plan:256). `https:///cb` o `https://` pasan las reglas escritas.

    **Corrección:** `parse_url` debe dar `scheme === 'https'` y un `host` no vacío. Además, rechazar IPs literales privadas o link-local en `--backchannel`: es el destino de un POST del servidor (SSRF por error de registro). Agregar `'https:///cb'` y `'https://169.254.169.254/bc'` al dataset de URIs rechazadas.

15. **Faltan verificaciones de interfaz.** Las tareas 3, 4 y 6 agregan cinco vistas públicas (consentimiento, continuar, solicitud inválida, confirmar cierre, herramientas) y ninguna tarea corre accesibilidad ni captura. Eso choca con WCAG 2.2 AA y con la regla de verificar en vivo.

    **Corrección:** en la Tarea final, `cd e2e && npx playwright test accesibilidad movil` sobre esas rutas. Si el constructor no puede levantar el stack, anotarlo como `PENDIENTE` en `bloqueo.md`, nunca como verde.

CRITICA: OBJECIONES
