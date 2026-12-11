## Crítica del plan `calify-legal`

Contrasté el plan con el código del worktree. Casi todas las citas y supuestos se sostienen:

- `routes/sitio.php:5-8,29-33`, `pie.blade.php:25` y `AppServiceProvider.php:139`.
- `FronteraDeRol.php:35`.
- El grupo `sitio` en `bootstrap/app.php:108-116`. `SetCacheHeaders` no cachea un 429 porque hace `! isSuccessful()` en `:62`, así que un límite agotado no queda en la caché pública.
- `ExigirPuertaDelGateway` es global en el rol `api` (`bootstrap/app.php:58-61`) y rechaza con 403.
- `getEditAuthorizationResponse` sí respeta el `canEdit()` sobrescrito (`vendor/filament/filament/src/Resources/Resource/Concerns/HasAuthorization.php:137-140` y `:72-101`). `getDelete*` no lo consulta (`:142-150`).
- `Action::isAuthorized()` existe (`vendor/filament/actions/src/Concerns/CanBeAuthorized.php:91`).
- `PoliciesCubrenTodoTest.php:106,155-156`, `RutasDeCobroDetrasDelGatewayTest.php:18,34`, `GatewayDeCalifyEnElComposeTest.php:76-94` y `README-despliegue.md:321,327-328,557,568`.
- `DocumentacionDelGatewayDeCalifyTest.php:38-46` exige cada ruta del compose entre backticks, y el párrafo nuevo del README las trae.
- `MigracionesPortablesTest.php:112-113` acepta la estructura `in_array($driver…)`.
- Los borradores tienen las cadenas que exige la Tarea 3 y no dicen «abogado».

Quedan tres objeciones:

1. **Tarea 2: el test del límite pasa aunque no se agrupe por origen.** Es «el límite es de 60 por minuto y por origen» y solo usa IPv4 (`203.0.113.5`/`.6`). Con `->by('legal:'.$request->ip())` también pasaría, aunque el comentario del limitador y el README prometen «un /64 de IPv6 es una sola cubeta» (`OrigenDeRed.php:60-63`).
   **Corrección:** agregar al final de `PaginasLegalesTest.php` este test:
   ```php
   it('el límite agrupa un /64 de IPv6 en una sola cubeta', function () {
       documentoLegal('tos');

       foreach (range(1, 60) as $i) {
           $this->withServerVariables(['REMOTE_ADDR' => '2001:db8:0:1::'.dechex($i)])->get(route('sitio.legal.terminos'))->assertOk();
       }

       $this->withServerVariables(['REMOTE_ADDR' => '2001:db8:0:1::ffff'])->get(route('sitio.legal.terminos'))->assertStatus(429);
       $this->withServerVariables(['REMOTE_ADDR' => '2001:db8:0:2::1'])->get(route('sitio.legal.terminos'))->assertOk();
   });
   ```

2. **Tarea 2: las páginas legales no tienen los candados que `.ai/rules/sitio-publico.md:18-21,37-38` exige a toda página pública.** Son tres: sin JavaScript ni Livewire, sin sesión ni cookies, y cacheable con `Cache-Control: public`. Hoy solo los vigila `PortadaTest` (`:41-60`), y solo para `/`.
   - En el rol `backoffice` y en `completo` nadie comprueba `/legal/*`. La Tarea 5 mira las cookies solo en el rol `api`.
   - `PaginasLegalesTest` no hace `Livewire::flushState()`. Por eso un `<script>` de Livewire autoinyectado no se detectaría.

   **Corrección:** en `PaginasLegalesTest.php`, poner `beforeEach(function () { Livewire\Livewire::flushState(); $this->travelTo(now()->setTime(12, 0)); });` y agregar:
   ```php
   it('la página legal no lleva Livewire ni scripts ejecutables, no emite cookies y es cacheable', function () {
       documentoLegal('tos');

       $respuesta = $this->get(route('sitio.legal.terminos'))->assertOk();
       $html = (string) $respuesta->getContent();

       expect($html)->not->toContain('wire:')->and($html)->not->toContain('livewire')->and($html)->not->toContain('x-data')
           ->and($respuesta->headers->getCookies())->toBe([])
           ->and((string) $respuesta->headers->get('Cache-Control'))->toContain('public');

       preg_match_all('/<script\b([^>]*)>/i', $html, $scripts);
       foreach ($scripts[1] as $atributos) {
           expect($atributos)->toContain('application/ld+json');
       }
   });
   ```

3. **Tarea 1: la base acepta una aprobación sin nota, aunque el modelo la exige.** El trigger deja pasar `approved_at` sin `approved_note` (en MariaDB, la condición de `:87`, y en PostgreSQL la de `:107-109`, solo actúan si `OLD.approved_at IS NOT NULL`). Un `DB::table()->update(['approved_at' => now()])` queda aprobado para siempre sin la nota de «quién y por qué medio», justo la traza que el objetivo pide conservar. El test «la base deja marcar una vez la aprobación» manda nota, así que no lo detecta.
   **Corrección:**
   - **MariaDB:** sumar a la condición del `IF` `OR (OLD.approved_at IS NULL AND NEW.approved_at IS NOT NULL AND (NEW.approved_note IS NULL OR TRIM(NEW.approved_note) = ''))`.
   - **PostgreSQL:** sumar la misma condición con `btrim(NEW.approved_note) = ''`.
   - **Test nuevo:** en `DocumentoLegalInmutableTest.php` agregar este caso y confirmar que da rojo sin el cambio:
     ```php
     it('la base no acepta una aprobación sin nota', function () {
         $doc = documentoLegal('privacy', aprobado: false);
         expect(fn () => DB::transaction(fn () => DB::table('legal_documents')->where('id', $doc->id)->update(['approved_at' => now()])))
             ->toThrow(QueryException::class);
     });
     ```

**Sin objeción, ya marcado `[REVISAR CÉSAR]` en el plan:** con la Tarea 5, la canónica y el JSON-LD de `/legal/*` publican `app.url`, el dominio del backoffice (solo por VPN), en el dominio público de la API (`seo.blade.php:17,26`). Revela un nombre interno. La gravedad es baja porque el acceso sigue cerrado por la VPN, pero conviene que César lo acepte de forma explícita antes del merge.

CRITICA: OBJECIONES
