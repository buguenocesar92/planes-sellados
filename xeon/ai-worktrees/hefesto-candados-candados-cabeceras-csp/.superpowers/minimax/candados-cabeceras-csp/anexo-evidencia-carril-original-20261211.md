<!--
Anexo: evidencia original del carril `candados-cabeceras-csp` (la del slug base, 2-dic).

Se conserva acá, byte a byte, el `verificacion.txt` que dejó `verificar.sh` en el carril base:
la Tarea 1 (rojo exit=2 y verde exit=0 con 17 passed), la Tarea 2 (rojo exit=1 y verde exit=0) y la
verificación final (CI del PR #13 + red-team-fuzzer + universal-pattern-detector, todo exit 0).

El espejo de ese archivo (el registro de `verificar.sh` fuera del repo) se perdió con la purga del
estado del 10-dic, y el mando remoto que cita (`gh pr checks 13`) ya no se puede correr: el PR #13 se
cerró sin fusionar y su headRefOid (`bb2b082`) no es HEAD. Por eso, en el slug reconstruido la
evidencia se registra desde cero, con el mando remoto sobre el PR #19.

Debajo del separador va el archivo original completo, sin cambios.
-->
────────────────────────────────────────────────────────────────────────

### VERIFICAR inicio tarea=1 rojo=1 cmd=XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/CabecerasDeSeguridadTest.php

  [39;41;1m FAIL [39;49;22m[39m Tests\Candados\CabecerasDeSeguridadTest[39m
  [31;1m⨯[39;22m[90m [39m[90mit detecta que la portada y el acceso del panel no sirven ninguna c[39m[90m…[39m [90m0.41s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit detecta que la app de prueba no sirve ninguna CSP[39m[90m                [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit pasa con las cabeceras seguras en la portada y el panel[39m[90m          [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit detecta la CSP abierta para Alpine y para CDNs, fuente por fuent[39m[90m…[39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit no cuenta unsafe-inline cuando hay nonce, porque el navegador lo[39m[90m…[39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit acepta unsafe-eval con motivo y rechaza la excepción sin motivo[39m[90m  [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit usa default-src cuando no hay script-src y detecta el comodín[39m[90m    [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit detecta un host con comodín en script-src y no acepta un nonce v[39m[90m…[39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit evalúa script-src-attr y hereda object-src de default-src[39m[90m        [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit no acepta strict-dynamic sin nonce ni hash como excusa para unsa[39m[90m…[39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit acepta la CSP estricta con strict-dynamic, que deja https: y uns[39m[90m…[39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit evalúa script-src-elem, que el navegador usa en lugar de script-[39m[90m<script>[39m[90m…[39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit no acepta frame-ancestors desde una CSP Report-Only[39m[90m              [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit rechaza una CSP solo en Report-Only salvo que se declare el moti[39m[90m…[39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit acepta X-Frame-Options como protección contra el enmarcado[39m[90m       [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit detecta HSTS ausente y HSTS corto sobre HTTPS[39m[90m                    [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit no exige HSTS a la app cuando lo pone el proxy y se declara el m[39m[90m…[39m [90m0.03s[39m  
  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it detecta que l… [41;1m Error [49;22m  
[39;1m  Class "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39;22m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m29[39m
     25▕ // --- El caso real: la app de prueba es un Laravel recién instalado ---------
     26▕ 
     27▕ it('detecta que la portada y el acceso del panel no sirven ninguna cabecera de seguridad', function (): void {
     28▕     try {
  ➜  29▕         (new CabecerasDeSeguridad)->cabecerasBasicas();
     30▕         test()->fail('el candado no detectó las cabeceras ausentes');
     31▕     } catch (AssertionFailedError $falla) {
     32▕         $mensaje = $falla->getMessage();
     33▕

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m29[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it detecta que la app d…   
[39;1m  Expected: [39;22m[31mClass "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39m[39;1m

  To contain: [39;22m[32mno trae ninguna Content-Security-Policy[39m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m44[39m
     40▕ });
     41▕ 
     42▕ it('detecta que la app de prueba no sirve ninguna CSP', function (): void {
     43▕     expect(fn () => (new CabecerasDeSeguridad)->cspSinComodinesNiInseguros())
  ➜  44▕         ->toThrow(AssertionFailedError::class, 'no trae ninguna Content-Security-Policy');
     45▕ });
     46▕ 
     47▕ it('pasa con las cabeceras seguras en la portada y el panel', function (): void {
     48▕     conCabecerasSeguras();

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m44[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it pasa con las…  [41;1m Error [49;22m  
[39;1m  Class "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39;22m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m50[39m
     46▕ 
     47▕ it('pasa con las cabeceras seguras en la portada y el panel', function (): void {
     48▕     conCabecerasSeguras();
     49▕ 
  ➜  50▕     $candado = new CabecerasDeSeguridad;
     51▕ 
     52▕     $candado->cabecerasBasicas();
     53▕     $candado->hstsSobreHttps();
     54▕     $candado->cspSinComodinesNiInseguros();

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m50[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it detecta la CS… [41;1m Error [49;22m  
[39;1m  Class "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39;22m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m63[39m
     59▕ it('detecta la CSP abierta para Alpine y para CDNs, fuente por fuente', function (): void {
     60▕     Route::get('/__prueba/permisiva', fn () => 'ok')->middleware(CabecerasPermisivas::class);
     61▕ 
     62▕     try {
  ➜  63▕         (new CabecerasDeSeguridad(rutas: ['/__prueba/permisiva']))->cspSinComodinesNiInseguros();
     64▕         test()->fail('el candado no detectó la CSP permisiva');
     65▕     } catch (AssertionFailedError $falla) {
     66▕         $mensaje = $falla->getMessage();
     67▕

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m63[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it no cuenta uns… [41;1m Error [49;22m  
[39;1m  Class "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39;22m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m81[39m
     77▕     rutaConCabeceras('/__prueba/nonce', [
     78▕         'Content-Security-Policy' => "script-src 'self' 'unsafe-inline' 'nonce-abc'; object-src 'none'; base-uri 'none'",
     79▕     ]);
     80▕ 
  ➜  81▕     (new CabecerasDeSeguridad(rutas: ['/__prueba/nonce']))->cspSinComodinesNiInseguros();
     82▕ });
     83▕ 
     84▕ it('acepta unsafe-eval con motivo y rechaza la excepción sin motivo', function (): void {
     85▕     rutaConCabeceras('/__prueba/eval', [

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m81[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it acepta unsafe… [41;1m Error [49;22m  
[39;1m  Class "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39;22m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m89[39m
     85▕     rutaConCabeceras('/__prueba/eval', [
     86▕         'Content-Security-Policy' => "default-src 'self'; script-src 'self' 'unsafe-eval'; object-src 'none'; base-uri 'self'",
     87▕     ]);
     88▕ 
  ➜  89▕     (new CabecerasDeSeguridad(
     90▕         rutas: ['/__prueba/eval'],
     91▕         excepcionesCsp: ["'unsafe-eval'" => 'Alpine sin build CSP hasta adoptar el modo CSP de Livewire'],
     92▕     ))->cspSinComodinesNiInseguros();
     93▕

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m89[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it usa default-s… [41;1m Error [49;22m  
[39;1m  Class "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39;22m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m107[39m
    103▕         'Content-Security-Policy' => "default-src *; base-uri 'self'",
    104▕     ]);
    105▕ 
    106▕     try {
  ➜ 107▕         (new CabecerasDeSeguridad(rutas: ['/__prueba/comodin']))->cspSinComodinesNiInseguros();
    108▕         test()->fail('el candado no detectó el comodín en default-src');
    109▕     } catch (AssertionFailedError $falla) {
    110▕         $mensaje = $falla->getMessage();
    111▕

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m107[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it detecta un ho… [41;1m Error [49;22m  
[39;1m  Class "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39;22m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m124[39m
    120▕         'Content-Security-Policy' => "script-src 'self' https://*.cdn-ejemplo.com 'nonce-' 'unsafe-inline'; object-src 'none'; base-uri 'self'",
    121▕     ]);
    122▕ 
    123▕     try {
  ➜ 124▕         (new CabecerasDeSeguridad(rutas: ['/__prueba/comodin-host']))->cspSinComodinesNiInseguros();
    125▕         test()->fail('el candado no detectó el comodín ni el nonce vacío');
    126▕     } catch (AssertionFailedError $falla) {
    127▕         $mensaje = $falla->getMessage();
    128▕

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m124[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it evalúa script… [41;1m Error [49;22m  
[39;1m  Class "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39;22m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m140[39m
    136▕         'Content-Security-Policy' => "default-src 'self'; script-src 'self'; script-src-attr 'unsafe-inline'; base-uri 'self'",
    137▕     ]);
    138▕ 
    139▕     try {
  ➜ 140▕         (new CabecerasDeSeguridad(rutas: ['/__prueba/attr']))->cspSinComodinesNiInseguros();
    141▕         test()->fail('el candado no detectó script-src-attr ni object-src heredado');
    142▕     } catch (AssertionFailedError $falla) {
    143▕         $mensaje = $falla->getMessage();
    144▕

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m140[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it no acepta strict-dyn…   
[39;1m  Expected: [39;22m[31mClass "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39m[39;1m

  To contain: [39;22m[32m'unsafe-inline'[39m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m156[39m
    152▕         'Content-Security-Policy' => "script-src 'strict-dynamic' 'unsafe-inline'; object-src 'none'; base-uri 'none'",
    153▕     ]);
    154▕ 
    155▕     expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/strict-sin-nonce']))->cspSinComodinesNiInseguros())
  ➜ 156▕         ->toThrow(AssertionFailedError::class, "'unsafe-inline'");
    157▕ });
    158▕ 
    159▕ it('acepta la CSP estricta con strict-dynamic, que deja https: y unsafe-inline solo para navegadores viejos', function (): void {
    160▕     rutaConCabeceras('/__prueba/estricta', [

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m156[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it acepta la CSP… [41;1m Error [49;22m  
[39;1m  Class "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39;22m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m164[39m
    160▕     rutaConCabeceras('/__prueba/estricta', [
    161▕         'Content-Security-Policy' => "script-src 'nonce-abc' 'strict-dynamic' https: 'unsafe-inline'; object-src 'none'; base-uri 'none'",
    162▕     ]);
    163▕ 
  ➜ 164▕     (new CabecerasDeSeguridad(rutas: ['/__prueba/estricta']))->cspSinComodinesNiInseguros();
    165▕ });
    166▕ 
    167▕ it('evalúa script-src-elem, que el navegador usa en lugar de script-src para los <script>', function (): void {
    168▕     rutaConCabeceras('/__prueba/elem', [

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m164[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it evalúa script-src-el<script>…   
[39;1m  Expected: [39;22m[31mClass "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39m[39;1m

  To contain: [39;22m[32mscript-src-elem[39m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m173[39m
    169▕         'Content-Security-Policy' => "script-src 'self'; script-src-elem 'self' 'unsafe-inline'; object-src 'none'; base-uri 'self'",
    170▕     ]);
    171▕ 
    172▕     expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/elem']))->cspSinComodinesNiInseguros())
  ➜ 173▕         ->toThrow(AssertionFailedError::class, 'script-src-elem');
    174▕ });
    175▕ 
    176▕ it('no acepta frame-ancestors desde una CSP Report-Only', function (): void {
    177▕     rutaConCabeceras('/__prueba/enmarcado-report-only', [

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m173[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it no acepta frame-ance…   
[39;1m  Expected: [39;22m[31mClass "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39m[39;1m

  To contain: [39;22m[32mframe-ancestors[39m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m187[39m
    183▕     expect(fn () => (new CabecerasDeSeguridad(
    184▕         rutas: ['/__prueba/enmarcado-report-only'],
    185▕         motivoReportOnly: 'fuera de producción la CSP solo informa',
    186▕     ))->cabecerasBasicas())
  ➜ 187▕         ->toThrow(AssertionFailedError::class, 'frame-ancestors');
    188▕ });
    189▕ 
    190▕ // --- Report-Only ------------------------------------------------------------
    191▕

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m187[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it rechaza una CSP solo…   
[39;1m  Expected: [39;22m[31mClass "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39m[39;1m

  To contain: [39;22m[32mReport-Only y no bloquea nada[39m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m198[39m
    194▕         'Content-Security-Policy-Report-Only' => "default-src 'self'; object-src 'none'; base-uri 'self'",
    195▕     ]);
    196▕ 
    197▕     expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/report-only']))->cspSinComodinesNiInseguros())
  ➜ 198▕         ->toThrow(AssertionFailedError::class, 'Report-Only y no bloquea nada');
    199▕ 
    200▕     (new CabecerasDeSeguridad(
    201▕         rutas: ['/__prueba/report-only'],
    202▕         motivoReportOnly: 'fuera de producción la CSP solo informa; en producción bloquea',

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m198[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it acepta X-Fram… [41;1m Error [49;22m  
[39;1m  Class "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39;22m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m215[39m
    211▕         'Referrer-Policy' => 'no-referrer',
    212▕         'X-Frame-Options' => 'DENY',
    213▕     ]);
    214▕ 
  ➜ 215▕     (new CabecerasDeSeguridad(rutas: ['/__prueba/xfo']))->cabecerasBasicas();
    216▕ });
    217▕ 
    218▕ // --- HSTS --------------------------------------------------------------------
    219▕

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m215[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it detecta HSTS ausente…   
[39;1m  Expected: [39;22m[31mClass "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39m[39;1m

  To contain: [39;22m[32mStrict-Transport-Security[39m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m225[39m
    221▕     rutaConCabeceras('/__prueba/sin-hsts', ['X-Content-Type-Options' => 'nosniff']);
    222▕     rutaConCabeceras('/__prueba/hsts-corto', ['Strict-Transport-Security' => 'max-age=300']);
    223▕ 
    224▕     expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/sin-hsts']))->hstsSobreHttps())
  ➜ 225▕         ->toThrow(AssertionFailedError::class, 'Strict-Transport-Security');
    226▕ 
    227▕     expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/hsts-corto']))->hstsSobreHttps())
    228▕         ->toThrow(AssertionFailedError::class, 'max-age=300');
    229▕ });

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m225[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it no exige HSTS… [41;1m Error [49;22m  
[39;1m  Class "Hefesto\Candados\Candados\CabecerasDeSeguridad" not found[39;22m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m234[39m
    230▕ 
    231▕ it('no exige HSTS a la app cuando lo pone el proxy y se declara el motivo', function (): void {
    232▕     rutaConCabeceras('/__prueba/sin-hsts', ['X-Content-Type-Options' => 'nosniff']);
    233▕ 
  ➜ 234▕     (new CabecerasDeSeguridad(
    235▕         rutas: ['/__prueba/sin-hsts'],
    236▕         motivoHstsEnElProxy: 'Caddy agrega HSTS a todas las respuestas del dominio',
    237▕     ))->hstsSobreHttps();
    238▕ });

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m234[39;22m


  [90mTests:[39m    [31;1m17 failed[39;22m[90m (6 assertions)[39m
  [90mDuration:[39m [39m1.01s[39m

### VERIFICAR fin tarea=1 rojo=1 exit=2
### VERIFICAR inicio tarea=1 rojo=0 cmd=XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/CabecerasDeSeguridadTest.php

  [39;41;1m FAIL [39;49;22m[39m Tests\Candados\CabecerasDeSeguridadTest[39m
  [31;1m⨯[39;22m[90m [39m[90mit detecta que la portada y el acceso del panel no sirven ninguna c[39m[90m…[39m [90m0.43s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit detecta que la app de prueba no sirve ninguna CSP[39m[90m                [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit pasa con las cabeceras seguras en la portada y el panel[39m[90m          [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit detecta la CSP abierta para Alpine y para CDNs, fuente por fuent[39m[90m…[39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit no cuenta unsafe-inline cuando hay nonce, porque el navegador lo[39m[90m…[39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit acepta unsafe-eval con motivo y rechaza la excepción sin motivo[39m[90m  [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit usa default-src cuando no hay script-src y detecta el comodín[39m[90m    [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit detecta un host con comodín en script-src y no acepta un nonce v[39m[90m…[39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit evalúa script-src-attr y hereda object-src de default-src[39m[90m        [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit no acepta strict-dynamic sin nonce ni hash como excusa para unsa[39m[90m…[39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit acepta la CSP estricta con strict-dynamic, que deja https: y uns[39m[90m…[39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit evalúa script-src-elem, que el navegador usa en lugar de script-[39m[90m<script>[39m[90m…[39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit no acepta frame-ancestors desde una CSP Report-Only[39m[90m              [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit rechaza una CSP solo en Report-Only salvo que se declare el moti[39m[90m…[39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit acepta X-Frame-Options como protección contra el enmarcado[39m[90m       [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit detecta HSTS ausente y HSTS corto sobre HTTPS[39m[90m                    [39m [90m0.03s[39m  
  [31;1m⨯[39;22m[90m [39m[90mit no exige HSTS a la app cuando lo pone el proxy y se declara el m[39m[90m…[39m [90m0.03s[39m  
  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it detecta…  [41;1m ParseError [49;22m  
[39;1m  syntax error, unexpected token "<", expecting variable[39;22m

  at [32msrc/Candados/CabecerasDeSeguridad.php[39m:[32m264[39m
    260▕     /**
    261▕      * La protección contra el enmarcado: la `frame-ancestors` de la CSP de
    262▕      * BLOQUEO (una Report-Only no impide el enmarcado) o el `X-Frame-Options`.
    263▕      */
  ➜ 264▕     private function estaProtegidaContraElEnmarcado(TestResponse<Response> $respuesta): bool
    265▕     {
    266▕         $csp = (string) $respuesta->headers->get('Content-Security-Policy');
    267▕ 
    268▕         if ($csp !== '') {

  [33m1   [39m[39;1msrc/Candados/CabecerasDeSeguridad.php[39;22m:[39;1m264[39;22m
  [33m2   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m29[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it detecta que la app d…   
[39;1m  Expected: [39;22m[31msyntax error, unexpected token "<", expecting variable[39m[39;1m

  To contain: [39;22m[32mno trae ninguna Content-Security-Policy[39m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m44[39m
     40▕ });
     41▕ 
     42▕ it('detecta que la app de prueba no sirve ninguna CSP', function (): void {
     43▕     expect(fn () => (new CabecerasDeSeguridad)->cspSinComodinesNiInseguros())
  ➜  44▕         ->toThrow(AssertionFailedError::class, 'no trae ninguna Content-Security-Policy');
     45▕ });
     46▕ 
     47▕ it('pasa con las cabeceras seguras en la portada y el panel', function (): void {
     48▕     conCabecerasSeguras();

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m44[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it pasa con… [41;1m ParseError [49;22m  
[39;1m  syntax error, unexpected token "<", expecting variable[39;22m

  at [32msrc/Candados/CabecerasDeSeguridad.php[39m:[32m264[39m
    260▕     /**
    261▕      * La protección contra el enmarcado: la `frame-ancestors` de la CSP de
    262▕      * BLOQUEO (una Report-Only no impide el enmarcado) o el `X-Frame-Options`.
    263▕      */
  ➜ 264▕     private function estaProtegidaContraElEnmarcado(TestResponse<Response> $respuesta): bool
    265▕     {
    266▕         $csp = (string) $respuesta->headers->get('Content-Security-Policy');
    267▕ 
    268▕         if ($csp !== '') {

  [33m1   [39m[39;1msrc/Candados/CabecerasDeSeguridad.php[39;22m:[39;1m264[39;22m
  [33m2   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m50[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it detecta…  [41;1m ParseError [49;22m  
[39;1m  syntax error, unexpected token "<", expecting variable[39;22m

  at [32msrc/Candados/CabecerasDeSeguridad.php[39m:[32m264[39m
    260▕     /**
    261▕      * La protección contra el enmarcado: la `frame-ancestors` de la CSP de
    262▕      * BLOQUEO (una Report-Only no impide el enmarcado) o el `X-Frame-Options`.
    263▕      */
  ➜ 264▕     private function estaProtegidaContraElEnmarcado(TestResponse<Response> $respuesta): bool
    265▕     {
    266▕         $csp = (string) $respuesta->headers->get('Content-Security-Policy');
    267▕ 
    268▕         if ($csp !== '') {

  [33m1   [39m[39;1msrc/Candados/CabecerasDeSeguridad.php[39;22m:[39;1m264[39;22m
  [33m2   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m63[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it no cuent… [41;1m ParseError [49;22m  
[39;1m  syntax error, unexpected token "<", expecting variable[39;22m

  at [32msrc/Candados/CabecerasDeSeguridad.php[39m:[32m264[39m
    260▕     /**
    261▕      * La protección contra el enmarcado: la `frame-ancestors` de la CSP de
    262▕      * BLOQUEO (una Report-Only no impide el enmarcado) o el `X-Frame-Options`.
    263▕      */
  ➜ 264▕     private function estaProtegidaContraElEnmarcado(TestResponse<Response> $respuesta): bool
    265▕     {
    266▕         $csp = (string) $respuesta->headers->get('Content-Security-Policy');
    267▕ 
    268▕         if ($csp !== '') {

  [33m1   [39m[39;1msrc/Candados/CabecerasDeSeguridad.php[39;22m:[39;1m264[39;22m
  [33m2   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m81[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it acepta u… [41;1m ParseError [49;22m  
[39;1m  syntax error, unexpected token "<", expecting variable[39;22m

  at [32msrc/Candados/CabecerasDeSeguridad.php[39m:[32m264[39m
    260▕     /**
    261▕      * La protección contra el enmarcado: la `frame-ancestors` de la CSP de
    262▕      * BLOQUEO (una Report-Only no impide el enmarcado) o el `X-Frame-Options`.
    263▕      */
  ➜ 264▕     private function estaProtegidaContraElEnmarcado(TestResponse<Response> $respuesta): bool
    265▕     {
    266▕         $csp = (string) $respuesta->headers->get('Content-Security-Policy');
    267▕ 
    268▕         if ($csp !== '') {

  [33m1   [39m[39;1msrc/Candados/CabecerasDeSeguridad.php[39;22m:[39;1m264[39;22m
  [33m2   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m89[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it usa defa… [41;1m ParseError [49;22m  
[39;1m  syntax error, unexpected token "<", expecting variable[39;22m

  at [32msrc/Candados/CabecerasDeSeguridad.php[39m:[32m264[39m
    260▕     /**
    261▕      * La protección contra el enmarcado: la `frame-ancestors` de la CSP de
    262▕      * BLOQUEO (una Report-Only no impide el enmarcado) o el `X-Frame-Options`.
    263▕      */
  ➜ 264▕     private function estaProtegidaContraElEnmarcado(TestResponse<Response> $respuesta): bool
    265▕     {
    266▕         $csp = (string) $respuesta->headers->get('Content-Security-Policy');
    267▕ 
    268▕         if ($csp !== '') {

  [33m1   [39m[39;1msrc/Candados/CabecerasDeSeguridad.php[39;22m:[39;1m264[39;22m
  [33m2   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m107[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it detecta…  [41;1m ParseError [49;22m  
[39;1m  syntax error, unexpected token "<", expecting variable[39;22m

  at [32msrc/Candados/CabecerasDeSeguridad.php[39m:[32m264[39m
    260▕     /**
    261▕      * La protección contra el enmarcado: la `frame-ancestors` de la CSP de
    262▕      * BLOQUEO (una Report-Only no impide el enmarcado) o el `X-Frame-Options`.
    263▕      */
  ➜ 264▕     private function estaProtegidaContraElEnmarcado(TestResponse<Response> $respuesta): bool
    265▕     {
    266▕         $csp = (string) $respuesta->headers->get('Content-Security-Policy');
    267▕ 
    268▕         if ($csp !== '') {

  [33m1   [39m[39;1msrc/Candados/CabecerasDeSeguridad.php[39;22m:[39;1m264[39;22m
  [33m2   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m124[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it evalúa s… [41;1m ParseError [49;22m  
[39;1m  syntax error, unexpected token "<", expecting variable[39;22m

  at [32msrc/Candados/CabecerasDeSeguridad.php[39m:[32m264[39m
    260▕     /**
    261▕      * La protección contra el enmarcado: la `frame-ancestors` de la CSP de
    262▕      * BLOQUEO (una Report-Only no impide el enmarcado) o el `X-Frame-Options`.
    263▕      */
  ➜ 264▕     private function estaProtegidaContraElEnmarcado(TestResponse<Response> $respuesta): bool
    265▕     {
    266▕         $csp = (string) $respuesta->headers->get('Content-Security-Policy');
    267▕ 
    268▕         if ($csp !== '') {

  [33m1   [39m[39;1msrc/Candados/CabecerasDeSeguridad.php[39;22m:[39;1m264[39;22m
  [33m2   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m140[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it no acepta strict-dyn…   
[39;1m  Expected: [39;22m[31msyntax error, unexpected token "<", expecting variable[39m[39;1m

  To contain: [39;22m[32m'unsafe-inline'[39m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m156[39m
    152▕         'Content-Security-Policy' => "script-src 'strict-dynamic' 'unsafe-inline'; object-src 'none'; base-uri 'none'",
    153▕     ]);
    154▕ 
    155▕     expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/strict-sin-nonce']))->cspSinComodinesNiInseguros())
  ➜ 156▕         ->toThrow(AssertionFailedError::class, "'unsafe-inline'");
    157▕ });
    158▕ 
    159▕ it('acepta la CSP estricta con strict-dynamic, que deja https: y unsafe-inline solo para navegadores viejos', function (): void {
    160▕     rutaConCabeceras('/__prueba/estricta', [

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m156[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it acepta l… [41;1m ParseError [49;22m  
[39;1m  syntax error, unexpected token "<", expecting variable[39;22m

  at [32msrc/Candados/CabecerasDeSeguridad.php[39m:[32m264[39m
    260▕     /**
    261▕      * La protección contra el enmarcado: la `frame-ancestors` de la CSP de
    262▕      * BLOQUEO (una Report-Only no impide el enmarcado) o el `X-Frame-Options`.
    263▕      */
  ➜ 264▕     private function estaProtegidaContraElEnmarcado(TestResponse<Response> $respuesta): bool
    265▕     {
    266▕         $csp = (string) $respuesta->headers->get('Content-Security-Policy');
    267▕ 
    268▕         if ($csp !== '') {

  [33m1   [39m[39;1msrc/Candados/CabecerasDeSeguridad.php[39;22m:[39;1m264[39;22m
  [33m2   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m164[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it evalúa script-src-el<script>…   
[39;1m  Expected: [39;22m[31msyntax error, unexpected token "<", expecting variable[39m[39;1m

  To contain: [39;22m[32mscript-src-elem[39m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m173[39m
    169▕         'Content-Security-Policy' => "script-src 'self'; script-src-elem 'self' 'unsafe-inline'; object-src 'none'; base-uri 'self'",
    170▕     ]);
    171▕ 
    172▕     expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/elem']))->cspSinComodinesNiInseguros())
  ➜ 173▕         ->toThrow(AssertionFailedError::class, 'script-src-elem');
    174▕ });
    175▕ 
    176▕ it('no acepta frame-ancestors desde una CSP Report-Only', function (): void {
    177▕     rutaConCabeceras('/__prueba/enmarcado-report-only', [

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m173[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it no acepta frame-ance…   
[39;1m  Expected: [39;22m[31msyntax error, unexpected token "<", expecting variable[39m[39;1m

  To contain: [39;22m[32mframe-ancestors[39m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m187[39m
    183▕     expect(fn () => (new CabecerasDeSeguridad(
    184▕         rutas: ['/__prueba/enmarcado-report-only'],
    185▕         motivoReportOnly: 'fuera de producción la CSP solo informa',
    186▕     ))->cabecerasBasicas())
  ➜ 187▕         ->toThrow(AssertionFailedError::class, 'frame-ancestors');
    188▕ });
    189▕ 
    190▕ // --- Report-Only ------------------------------------------------------------
    191▕

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m187[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it rechaza una CSP solo…   
[39;1m  Expected: [39;22m[31msyntax error, unexpected token "<", expecting variable[39m[39;1m

  To contain: [39;22m[32mReport-Only y no bloquea nada[39m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m198[39m
    194▕         'Content-Security-Policy-Report-Only' => "default-src 'self'; object-src 'none'; base-uri 'self'",
    195▕     ]);
    196▕ 
    197▕     expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/report-only']))->cspSinComodinesNiInseguros())
  ➜ 198▕         ->toThrow(AssertionFailedError::class, 'Report-Only y no bloquea nada');
    199▕ 
    200▕     (new CabecerasDeSeguridad(
    201▕         rutas: ['/__prueba/report-only'],
    202▕         motivoReportOnly: 'fuera de producción la CSP solo informa; en producción bloquea',

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m198[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it acepta X… [41;1m ParseError [49;22m  
[39;1m  syntax error, unexpected token "<", expecting variable[39;22m

  at [32msrc/Candados/CabecerasDeSeguridad.php[39m:[32m264[39m
    260▕     /**
    261▕      * La protección contra el enmarcado: la `frame-ancestors` de la CSP de
    262▕      * BLOQUEO (una Report-Only no impide el enmarcado) o el `X-Frame-Options`.
    263▕      */
  ➜ 264▕     private function estaProtegidaContraElEnmarcado(TestResponse<Response> $respuesta): bool
    265▕     {
    266▕         $csp = (string) $respuesta->headers->get('Content-Security-Policy');
    267▕ 
    268▕         if ($csp !== '') {

  [33m1   [39m[39;1msrc/Candados/CabecerasDeSeguridad.php[39;22m:[39;1m264[39;22m
  [33m2   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m215[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it detecta HSTS ausente…   
[39;1m  Expected: [39;22m[31msyntax error, unexpected token "<", expecting variable[39m[39;1m

  To contain: [39;22m[32mStrict-Transport-Security[39m

  at [32mtests/Candados/CabecerasDeSeguridadTest.php[39m:[32m225[39m
    221▕     rutaConCabeceras('/__prueba/sin-hsts', ['X-Content-Type-Options' => 'nosniff']);
    222▕     rutaConCabeceras('/__prueba/hsts-corto', ['Strict-Transport-Security' => 'max-age=300']);
    223▕ 
    224▕     expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/sin-hsts']))->hstsSobreHttps())
  ➜ 225▕         ->toThrow(AssertionFailedError::class, 'Strict-Transport-Security');
    226▕ 
    227▕     expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/hsts-corto']))->hstsSobreHttps())
    228▕         ->toThrow(AssertionFailedError::class, 'max-age=300');
    229▕ });

  [33m1   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m225[39;22m

  [31m────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Candados\CabecerasDeSeguridadTest[22m [90m>[39m it no exige… [41;1m ParseError [49;22m  
[39;1m  syntax error, unexpected token "<", expecting variable[39;22m

  at [32msrc/Candados/CabecerasDeSeguridad.php[39m:[32m264[39m
    260▕     /**
    261▕      * La protección contra el enmarcado: la `frame-ancestors` de la CSP de
    262▕      * BLOQUEO (una Report-Only no impide el enmarcado) o el `X-Frame-Options`.
    263▕      */
  ➜ 264▕     private function estaProtegidaContraElEnmarcado(TestResponse<Response> $respuesta): bool
    265▕     {
    266▕         $csp = (string) $respuesta->headers->get('Content-Security-Policy');
    267▕ 
    268▕         if ($csp !== '') {

  [33m1   [39m[39;1msrc/Candados/CabecerasDeSeguridad.php[39;22m:[39;1m264[39;22m
  [33m2   [39m[39;1mtests/Candados/CabecerasDeSeguridadTest.php[39;22m:[39;1m234[39;22m


  [90mTests:[39m    [31;1m17 failed[39;22m[90m (6 assertions)[39m
  [90mDuration:[39m [39m1.00s[39m

### VERIFICAR fin tarea=1 rojo=0 exit=2
### VERIFICAR inicio tarea=1 rojo=0 cmd=XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/CabecerasDeSeguridadTest.php

  [30;43;1m WARN [39;49;22m[39m Tests\Candados\CabecerasDeSeguridadTest[39m
  [32;1m✓[39;22m[90m [39m[90mit detecta que la portada y el acceso del panel no sirven ninguna c[39m[90m…[39m [90m0.60s[39m  
  [32;1m✓[39;22m[90m [39m[90mit detecta que la app de prueba no sirve ninguna CSP[39m[90m                [39m [90m0.05s[39m  
  [32;1m✓[39;22m[90m [39m[90mit pasa con las cabeceras seguras en la portada y el panel[39m[90m          [39m [90m0.06s[39m  
  [32;1m✓[39;22m[90m [39m[90mit detecta la CSP abierta para Alpine y para CDNs, fuente por fuent[39m[90m…[39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit no cuenta unsafe-inline cuando hay nonce, porque el navegador lo[39m[90m…[39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit acepta unsafe-eval con motivo y rechaza la excepción sin motivo[39m[90m  [39m [90m0.04s[39m  
  [32;1m✓[39;22m[90m [39m[90mit usa default-src cuando no hay script-src y detecta el comodín[39m[90m    [39m [90m0.04s[39m  
  [32;1m✓[39;22m[90m [39m[90mit detecta un host con comodín en script-src y no acepta un nonce v[39m[90m…[39m [90m0.04s[39m  
  [32;1m✓[39;22m[90m [39m[90mit evalúa script-src-attr y hereda object-src de default-src[39m[90m        [39m [90m0.04s[39m  
  [32;1m✓[39;22m[90m [39m[90mit no acepta strict-dynamic sin nonce ni hash como excusa para unsa[39m[90m…[39m [90m0.04s[39m  
  [32;1m✓[39;22m[90m [39m[90mit acepta la CSP estricta con strict-dynamic, que deja https: y uns[39m[90m…[39m [90m0.05s[39m  
  [32;1m✓[39;22m[90m [39m[90mit evalúa script-src-elem, que el navegador usa en lugar de script-[39m[90m<script>[39m[90m…[39m [90m0.04s[39m  
  [32;1m✓[39;22m[90m [39m[90mit no acepta frame-ancestors desde una CSP Report-Only[39m[90m              [39m [90m0.04s[39m  
  [32;1m✓[39;22m[90m [39m[90mit rechaza una CSP solo en Report-Only salvo que se declare el moti[39m[90m…[39m [90m0.04s[39m  
  [32;1m✓[39;22m[90m [39m[90mit acepta X-Frame-Options como protección contra el enmarcado[39m[90m       [39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit detecta HSTS ausente y HSTS corto sobre HTTPS[39m[90m                    [39m [90m0.04s[39m  
  [33;1m![39;22m[90m [39m[90mit no exige HSTS a la app cuando lo pone el proxy y se declara el m[39m[90m…[39m [90m0.04s[39m  

  [90mTests:[39m    [33;1m1 risky[39;22m[90m,[39m[39m [39m[32;1m16 passed[39;22m[90m (80 assertions)[39m
  [90mDuration:[39m [39m1.37s[39m

### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/CabecerasDeSeguridadTest.php
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/CabecerasDeSeguridadTest.php

  [30;42;1m PASS [39;49;22m[39m Tests\Candados\CabecerasDeSeguridadTest[39m
  [32;1m✓[39;22m[90m [39m[90mit detecta que la portada y el acceso del panel no sirven ninguna c[39m[90m…[39m [90m0.56s[39m  
  [32;1m✓[39;22m[90m [39m[90mit detecta que la app de prueba no sirve ninguna CSP[39m[90m                [39m [90m0.04s[39m  
  [32;1m✓[39;22m[90m [39m[90mit pasa con las cabeceras seguras en la portada y el panel[39m[90m          [39m [90m0.05s[39m  
  [32;1m✓[39;22m[90m [39m[90mit detecta la CSP abierta para Alpine y para CDNs, fuente por fuent[39m[90m…[39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit no cuenta unsafe-inline cuando hay nonce, porque el navegador lo[39m[90m…[39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit acepta unsafe-eval con motivo y rechaza la excepción sin motivo[39m[90m  [39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit usa default-src cuando no hay script-src y detecta el comodín[39m[90m    [39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit detecta un host con comodín en script-src y no acepta un nonce v[39m[90m…[39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit evalúa script-src-attr y hereda object-src de default-src[39m[90m        [39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit no acepta strict-dynamic sin nonce ni hash como excusa para unsa[39m[90m…[39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit acepta la CSP estricta con strict-dynamic, que deja https: y uns[39m[90m…[39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit evalúa script-src-elem, que el navegador usa en lugar de script-[39m[90m<script>[39m[90m…[39m [90m0.04s[39m  
  [32;1m✓[39;22m[90m [39m[90mit no acepta frame-ancestors desde una CSP Report-Only[39m[90m              [39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit rechaza una CSP solo en Report-Only salvo que se declare el moti[39m[90m…[39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit acepta X-Frame-Options como protección contra el enmarcado[39m[90m       [39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit detecta HSTS ausente y HSTS corto sobre HTTPS[39m[90m                    [39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit no exige HSTS a la app cuando lo pone el proxy y se declara el m[39m[90m…[39m [90m0.03s[39m  

  [90mTests:[39m    [32;1m17 passed[39;22m[90m (81 assertions)[39m
  [90mDuration:[39m [39m1.23s[39m

### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=2 rojo=1 cmd=XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Adopcion

  [41;1m Error [49;22m

[39;1m  Call to undefined method Hefesto\Candados\Candados::cabecerasDeSeguridad()[39;22m

  at [32mtests/Adopcion/CabecerasDeSeguridadTest.php[39m:[32m21[39m
     17▕     assert($kernel instanceof KernelDeLaravel);
     18▕     $kernel->pushMiddleware(CabecerasSegurasDePrueba::class);
     19▕ });
     20▕ 
  ➜  21▕ Candados::cabecerasDeSeguridad();
     22▕



### VERIFICAR fin tarea=2 rojo=1 exit=1
### VERIFICAR inicio tarea=2 rojo=0 cmd=XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Adopcion

  [30;42;1m PASS [39;49;22m[39m Tests\Adopcion\CabecerasDeSeguridadTest[39m
  [32;1m✓[39;22m[90m [39m[90mit las respuestas traen nosniff, Referrer-Policy y protección contr[39m[90m…[39m [90m0.52s[39m  
  [32;1m✓[39;22m[90m [39m[90mit sobre HTTPS las respuestas traen HSTS de al menos un año[39m[90m         [39m [90m0.04s[39m  
  [32;1m✓[39;22m[90m [39m[90mit la CSP no abre script-src con comodines ni con unsafe-inline o u[39m[90m…[39m [90m0.04s[39m  

  [30;42;1m PASS [39;49;22m[39m Tests\Adopcion\TodosTest[39m
  [32;1m✓[39;22m[90m [39m[90mit ningún seeder siembra credenciales sin excluir producción[39m[90m        [39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit la guardia de entorno va antes de la primera contraseña[39m[90m          [39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit la imagen base de FrankenPHP está fijada a una versión concreta[39m[90m  [39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit la imagen sabe decir si está sana, y lo dice con una shell[39m[90m       [39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit la imagen trae la herramienta con la que se comprueba a sí misma[39m[90m [39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit sin DSN no se engancha nada[39m[90m                                      [39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit rechaza la nube de Sentry, que está fuera de Chile with ('https:[39m[90m…[39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit rechaza la nube de Sentry, que está fuera de Chile with ('https:[39m[90m…[39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit rechaza la nube de Sentry, que está fuera de Chile with ('https:[39m[90m…[39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit rechaza la nube de Sentry, que está fuera de Chile with ('https:[39m[90m…[39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit acepta el GlitchTip propio with ('https://clave@errores.example.[39m[90m…[39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit acepta el GlitchTip propio with ('https://clave@127.0.0.1:8400/1[39m[90m…[39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit acepta el GlitchTip propio with ('https://clave@glitchtip-web:80[39m[90m…[39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit un DSN ilegible no se da por bueno with ('esto-no-es-una-url')[39m[90m   [39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit un DSN ilegible no se da por bueno with (' ')[39m[90m                    [39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit un DSN ilegible no se da por bueno with ('https://')[39m[90m             [39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit bootstrap/app.php usa la comprobación y no class_exists a secas[39m[90m  [39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit no se confía en cualquier proxy[39m[90m                                  [39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit la lista de proxies sale de la configuración, no del código[39m[90m      [39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit la lista se declara UNA vez, y desde la configuración[39m[90m            [39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit una cabecera de origen falsificada no cambia la dirección que ve[39m[90m…[39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit ningún código del sistema vuelve a pedir la cookie de recordar[39m[90m   [39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit la portada no autentica desde la cookie y la vence en el navegad[39m[90m…[39m [90m0.13s[39m  
  [32;1m✓[39;22m[90m [39m[90mit la pantalla de acceso de fuera del panel tampoco autentica desde[39m[90m…[39m [90m0.11s[39m  
  [32;1m✓[39;22m[90m [39m[90mit el panel vence la cookie además de rechazarla[39m[90m                    [39m [90m0.11s[39m  
  [32;1m✓[39;22m[90m [39m[90mit sin la cookie no toca nada[39m[90m                                       [39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit la migración olvida los testigos repartidos antes del arreglo[39m[90m    [39m [90m0.10s[39m  
  [32;1m✓[39;22m[90m [39m[90mit el formulario de acceso de fuera del panel no deja cookie de rec[39m[90m…[39m [90m0.19s[39m  
  [32;1m✓[39;22m[90m [39m[90mit el paquete que trae la guarda de credenciales de plantilla está[39m[90m… [39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit el sistema no le apaga el auto-descubrimiento al proveedor que e[39m[90m…[39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit la guarda existe de verdad en el vendor instalado[39m[90m                [39m [90m0.02s[39m  
  [32;1m✓[39;22m[90m [39m[90mit no se sirve ningún service worker que nadie registre[39m[90m             [39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit no se sirve ningún manifest que nadie enlace[39m[90m                     [39m [90m0.03s[39m  
  [32;1m✓[39;22m[90m [39m[90mit cada service worker registrado existe en public/[39m[90m                 [39m [90m0.02s[39m  

  [90mTests:[39m    [32;1m37 passed[39;22m[90m (111 assertions)[39m
  [90mDuration:[39m [39m2.15s[39m

### VERIFICAR fin tarea=2 rojo=0 exit=0
### VERIFICAR inicio tarea=final rojo=0 cmd=gh pr checks 13 -R buguenocesar92/hefesto-laravel-candados --watch --interval 300 && test "$(gh pr view 13 -R buguenocesar92/hefesto-laravel-candados --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 13 -R buguenocesar92/hefesto-laravel-candados --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"
Pest + PHPStan + Pint + audit (8.4)	pass	35s	https://github.com/buguenocesar92/hefesto-laravel-candados/actions/runs/46830953479/job/143287599466	
Pest + PHPStan + Pint + audit (8.5)	pass	32s	https://github.com/buguenocesar92/hefesto-laravel-candados/actions/runs/46830953479/job/143287599743	
Pest + PHPStan + Pint + audit (8.4)	pass	35s	https://github.com/buguenocesar92/hefesto-laravel-candados/actions/runs/46830953479/job/143287599466	
Pest + PHPStan + Pint + audit (8.5)	pass	32s	https://github.com/buguenocesar92/hefesto-laravel-candados/actions/runs/46830953479/job/143287599743	
hint: if you need to wait for this pull request to be reviewed, merged, or closed before continuing, use this instead of polling:
    gh event listen --resource https://github.com/buguenocesar92/hefesto-laravel-candados/pull/13 --event com.github.pull_request.review.submitted.v1,com.github.pull_request.state.changed.v1
  - It prints the first event as a JSON line on stdout and exits; run it again to wait for the next one.
  - Add `--timeout` to stop waiting after a while, for example `--timeout 30m`; it then exits with status 8.
  - Events carry no details; read the pull request to see what changed.
  - It misses changes made before it starts, so read the pull request once it is running.
  - See `gh event listen --help` for other event types.
  - Event subscriptions are in preview and may not be enabled for your account.
### VERIFICAR fin tarea=final rojo=0 exit=0
### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura candados-scan -- red-team-fuzzer .
red-team-fuzzer — escáner estático de patrones de seguridad (no hace fuzzing)
Objetivo: /home/cesar/ai-worktrees/hefesto-candados-candados-cabeceras-csp
Alcance:  diff contra 641ef0154383 · 9 archivos analizados
Hallazgos: 0 ALTO, 0 MEDIO

Resultado: sin hallazgos en las reglas estáticas (esto no prueba ausencia de vulnerabilidades).
### VERIFICAR fin tarea=final rojo=0 exit=0
### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura candados-scan -- universal-pattern-detector --with-semgrep .
universal-pattern-detector — olores de código (heurísticas) + semgrep local opcional
Objetivo: /home/cesar/ai-worktrees/hefesto-candados-candados-cabeceras-csp
Alcance:  diff contra 641ef0154383 · 2 archivos analizados · semgrep: /home/cesar/.config/universal-pattern-detector/semgrep-rules.yml
Hallazgos: 0 ALTO, 0 MEDIO, 5 BAJO

[1] [BAJO] src/Candados.php:110
    olor:     Lista Larga de Parámetros (Long Parameter List)
    detalle:  Método 'erroresNoSalenDelPais' recibe 7 parámetros (umbral: 5).
    patrón:   Parameter Object / Data Transfer Object (DTO) / Builder Pattern (https://refactoring.guru/smells/long-parameter-list)
    ajuste:   SÍ conviene → Builder
    umbral:   más de 5 argumentos o arrays asociativos sin tipar (medido: 7 argumentos, 0 arrays)
    motivo:   El método tiene 7 argumentos: conviene un DTO/Parameter Object para que la firma deje de crecer.
    ref:      https://refactoring.guru/es/design-patterns/builder

[2] [BAJO] src/Candados.php:160
    olor:     Lista Larga de Parámetros (Long Parameter List)
    detalle:  Método 'cookieDeRecordarInerte' recibe 9 parámetros (umbral: 5).
    patrón:   Parameter Object / Data Transfer Object (DTO) / Builder Pattern (https://refactoring.guru/smells/long-parameter-list)
    ajuste:   SÍ conviene → Builder
    umbral:   más de 5 argumentos o arrays asociativos sin tipar (medido: 9 argumentos, 0 arrays)
    motivo:   El método tiene 9 argumentos: conviene un DTO/Parameter Object para que la firma deje de crecer.
    ref:      https://refactoring.guru/es/design-patterns/builder

[3] [BAJO] src/Candados.php:210
    olor:     Lista Larga de Parámetros (Long Parameter List)
    detalle:  Método 'higieneDeLaEtapaDeAssets' recibe 6 parámetros (umbral: 5).
    patrón:   Parameter Object / Data Transfer Object (DTO) / Builder Pattern (https://refactoring.guru/smells/long-parameter-list)
    ajuste:   SÍ conviene → Builder
    umbral:   más de 5 argumentos o arrays asociativos sin tipar (medido: 6 argumentos, 0 arrays)
    motivo:   El método tiene 6 argumentos: conviene un DTO/Parameter Object para que la firma deje de crecer.
    ref:      https://refactoring.guru/es/design-patterns/builder

[4] [BAJO] src/Candados/CabecerasDeSeguridad.php:1
    olor:     Clase Diosa / Objeto Masivo (Large Class / God Object)
    detalle:  Archivo/Clase masiva con 493 líneas (umbral: 350).
    patrón:   Extract Class / Single Responsibility (https://refactoring.guru/smells/large-class)
    ajuste:   SÍ conviene → Extract Class
    umbral:   más de 350 líneas o más de 20 métodos (medido: 493 líneas y 21 métodos)
    motivo:   El código medido tiene 493 líneas y 21 métodos: conviene dividirlo en clases especializadas (Extract Class).
    ref:      https://refactoring.guru/smells/large-class

[5] [BAJO] src/Candados/CabecerasDeSeguridad.php:323
    olor:     Método Extenso (Long Method / Bloater)
    detalle:  Método 'hallazgosDeLaCsp' contiene 54 líneas (umbral: 50).
    patrón:   Extract Method / Command Pattern (https://refactoring.guru/smells/long-method)
    ajuste:   SÍ conviene → Command
    umbral:   más de 50 líneas (medido: 54)
    motivo:   El método tiene 54 líneas: conviene extraer y encapsular la operación (Extract Method / Command).
    ref:      https://refactoring.guru/es/design-patterns/command

### VERIFICAR fin tarea=final rojo=0 exit=0
### VERIFICAR inicio tarea=final rojo=0 cmd=gh pr checks 13 -R buguenocesar92/hefesto-laravel-candados --watch --interval 300 && test "$(gh pr view 13 -R buguenocesar92/hefesto-laravel-candados --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 13 -R buguenocesar92/hefesto-laravel-candados --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"
Pest + PHPStan + Pint + audit (8.4)	pass	35s	https://github.com/buguenocesar92/hefesto-laravel-candados/actions/runs/46830953479/job/143287599466	
Pest + PHPStan + Pint + audit (8.5)	pass	32s	https://github.com/buguenocesar92/hefesto-laravel-candados/actions/runs/46830953479/job/143287599743	
Pest + PHPStan + Pint + audit (8.4)	pass	35s	https://github.com/buguenocesar92/hefesto-laravel-candados/actions/runs/46830953479/job/143287599466	
Pest + PHPStan + Pint + audit (8.5)	pass	32s	https://github.com/buguenocesar92/hefesto-laravel-candados/actions/runs/46830953479/job/143287599743	
hint: if you need to wait for this pull request to be reviewed, merged, or closed before continuing, use this instead of polling:
    gh event listen --resource https://github.com/buguenocesar92/hefesto-laravel-candados/pull/13 --event com.github.pull_request.review.submitted.v1,com.github.pull_request.state.changed.v1
  - It prints the first event as a JSON line on stdout and exits; run it again to wait for the next one.
  - Add `--timeout` to stop waiting after a while, for example `--timeout 30m`; it then exits with status 8.
  - Events carry no details; read the pull request to see what changed.
  - It misses changes made before it starts, so read the pull request once it is running.
  - See `gh event listen --help` for other event types.
  - Event subscriptions are in preview and may not be enabled for your account.
### VERIFICAR fin tarea=final rojo=0 exit=0
