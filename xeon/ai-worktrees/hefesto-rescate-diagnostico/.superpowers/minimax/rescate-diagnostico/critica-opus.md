## Plan 1: rescate-diagnostico

Comprobé las citas de la tabla SSRF contra el código del carril 2 y todas apuntan bien: `ClienteHttpSeguro.php:44,61,80,88-89,96,101-111,115,122-126,301-323`, `TransporteCurl.php:31-35,49-57,60,67-93,128-131`, `RedesProhibidas.php:16-23` (trae `::ffff:0:0/96` y `64:ff9b::/96`), `UrlSegura.php:33,60-62,83,126-144`, `LimitesDeRed.php:12-21` y las líneas de test citadas (`ClienteHttpSeguroTest:92,110,144,149,163,176,205,362,384,600`, `TransporteCurlTest:38,46,70,89,94,116,124,139,167,185`, `UrlSeguraTest:49,68,81,123`, `ClienteDeOrigenTest:60,70,78`, `SalidaUnicaRescateTest:7,22,27`). La parte de rebinding, IPv4 mapeada, puertos, gzip y redirecciones la cubre el carril 2. Los huecos están en lo que este carril agrega.

**1. ALTA: el trabajo no tiene plazo propio y el bloqueo de unicidad caduca antes que el diagnóstico.**
- **Evidencia:**
  - `DiagnosticarRescate` (plan:1514-1527) no define `$timeout`, `$tries`, `failOnTimeout` ni `failed()`, y fija `uniqueFor = 3600`.
  - En el peor caso son 2 000 URLs × 20 s (`LimitesDeRed::totalMs`) con `RitmoPorHost` (`RedServiceProvider.php:31,34`). Un sitio lento a propósito, que mande poco más de 10 KiB/s, pasa el corte por velocidad mínima y alarga el trabajo durante horas.
  - Si el worker lo mata por tiempo, el rescate se queda en `diagnosticando`. Cuando vence el bloqueo, el barrido de cada minuto (plan:1528-1533) lo vuelve a encolar. Puede haber dos diagnósticos a la vez del mismo rescate, ocupando la cola `pago`, que comparte con `ValidarCredencial`.
- **Corrección:**
  - Que `Diagnosticador` reciba un plazo total del diagnóstico: `LimitesDelDiagnostico::$plazoTotalSegundos = 600`, configurable en `rescate.diagnostico.plazo_total_segundos`, medido con un reloj monotónico inyectable.
  - Al vencer el plazo, `pedir()` deja de llamar a la red y se anota `limite_alcanzado {tope: tiempo_diagnostico}` y `limites_alcanzados[]`.
  - En el trabajo: `public int $tries = 1; public int $timeout = 900; public bool $failOnTimeout = true; public int $uniqueFor = 1200;` y un `failed(Throwable)` que aplique `diagnostico_fallo` con relectura con candado.
  - Tests:
    - un reloj falso que avanza 601 s detiene las peticiones;
    - `uniqueFor > timeout` y `failOnTimeout === true`;
    - `failed()` deja el rescate en `diagnostico_fallido`.

**2. ALTA: el sitemap no tiene tope global; la memoria del worker y la fila `plan_preliminar` pueden crecer sin límite.**
- **Evidencia:**
  - `TOPE_LOCS = 50_000` por archivo y `maxArchivosSitemap = 50` (plan:856-862, 1033, 1059-1063) dan hasta 2,5 M URLs.
  - El paso 9 (plan:1086-1088) arma `PlanPreliminar` con **todas** ellas, y la Tarea 5 las guarda en una sola columna JSON (plan:1508-1527).
  - Con 5 MiB por archivo eso son cientos de MB en PHP y en la base. Lo puede provocar el sitemap del propio cliente o simplemente un sitio grande.
- **Corrección:**
  - Agregar `LimitesDelDiagnostico::$maxUrlsSitemap = 10_000`. Al llegar, se corta la lectura de más hijos y se anota `limite_alcanzado {tope: urls_sitemap}`.
  - `urls_sitemap.valor` sigue contando lo visto hasta el corte.
  - `plan_preliminar` se corta en el mismo tope.
  - Test con un índice de 3 hijos de 5 000 locs cada uno y tope 8 000: el plan tiene 8 000 filas y aparece el gap.

**3. MEDIA: los `loc` del sitemap llegan al plan y al portal sin canonicalizar.**
- **Evidencia:**
  - El paso 4 (plan:1063) solo filtra por esquema y host. `https://spa-hostil.example:8080/x`, `https://spa-hostil.example/"><svg onload=…>` o una ruta con caracteres bidi pasan tal cual a `plan[].url`.
  - Ese plan lo consume el carril 4 y se muestra en el portal.
  - `UrlSegura` rechazaría el puerto, las credenciales, la IP literal y los caracteres de control (`UrlSegura.php:24,45,60-62,126`), pero el plan no lo exige para los `loc`.
- **Corrección:**
  - Cada `loc` pasa por `UrlSegura::desde($loc)`. Si lanza `PeticionRechazada`, se descarta.
  - Se guarda `(string)` de esa URL y luego se filtra el host.
  - `titulos` usa la misma clave canónica.
  - Agregar al `sitemap.xml` de `spa-hostil` estos locs, manteniendo `urls_sitemap = 5` y `pedidas` = 10, para que el test falle si falta el filtro:
    - `http://spa-hostil.example:8080/x`
    - `ftp://spa-hostil.example/`
    - `file:///etc/passwd`
    - `https://spa-hostil.example@atacante.example/`
    - `https://169.254.169.254/`
    - `https://spa-hostil.example/a%0Ab`

**4. MEDIA: el test «SSRF: los enlaces y el sitemap no sacan al diagnóstico de http/https, 80/443 ni del dominio» (plan:1459-1473) no falla sin la protección.**
- **Evidencia:** las fixtures `estatico` y `wordpress` no tienen ningún enlace con otro puerto u otro esquema (plan:437 solo trae `mailto:` y `www.sii.example`). El test pasaría aunque `PaginaLeida` no filtrara nada.
- **Corrección:**
  - Agregar a `estatico/portada.html`:
    - `<a href="http://estatico.example:8080/admin">`
    - `<a href="//estatico.example:6379/">`
    - `<a href="ftp://estatico.example/">`
    - `<a href="http://0x7f000001/">`
    - `<a href="http://[::ffff:127.0.0.1]/">`
    - `<a href="http://localhost/">`
  - Mantener intactos los `pedidas()` exactos del test estático.
  - Agregar una aserción de que ningún `SolicitudFijada::url` contiene `8080`, `6379`, `localhost` ni `0x7f`.

**5. MEDIA: `gaps` puede pasar el `maxItems: 500` del schema.**
- **Evidencia:**
  - `rescate-diagnostico-v1.schema.json:123-125` fija `maxItems: 500`.
  - El plan genera un gap `medios_en_host_externo` por cada host de imagen de hasta 300 páginas y uno `redireccion_externa` por cada host anotado (plan:1102-1106), sin tope.
  - Un sitio con 600 hosts de imagen produce un evento `diagnostico_listo` que rompe el contrato con el portal.
- **Corrección:**
  - Cortar `gaps` en 500 después de ordenar.
  - Reservar primero `limite_alcanzado` y `origen_sin_https`.
  - Repartir el resto con un máximo de 200 `medios_en_host_externo` y 200 `redireccion_externa`.
  - Agregar `limite_alcanzado {tope: gaps}` si se cortó.
  - Test unitario con 600 hosts externos.

**6. MEDIA: las cabeceras numéricas del origen pueden desbordar y tumbar el diagnóstico.**
- **Evidencia:**
  - `medios_bytes_estimados = intdiv(suma de Content-Length…) * medios` y `X-WP-Total`/`X-WP-TotalPages` vienen del sitio (plan:1068-1077).
  - Con `Content-Length: 99999999999999999999`, la suma pasa a `float` e `intdiv` lanza `TypeError` en `strict_types`. Resultado: `diagnostico_fallido` provocado por el sitio.
  - `X-WP-TotalPages` grande con `maxPaginasStoreApi` ya está acotado, pero `X-WP-Total` no.
- **Corrección:**
  - Validar toda cabecera numérica con `/^\d{1,10}$/D`.
  - Acotar `Content-Length` a `LimitesDeRed::topeMedioBytes` y los totales a `1_000_000_000`; fuera de rango vale `null`.
  - La multiplicación final se hace con chequeo de `PHP_INT_MAX`; si se pasa, `null`.
  - Test con una fixture HEAD de `Content-Length` gigante y `X-WP-Total: 1e99`.

**7. MEDIA: el reintento no tiene presupuesto y se informa como «API no responde».**
- **Evidencia:**
  - `PresupuestoDeRescate` guarda el contador 120 días por rescate y etapa, sin reinicio (`PresupuestoDeRescate.php:14,29`).
  - Un diagnóstico que gastó 2 000 URLs deja el siguiente (`reintentar_diagnostico`, o el reencolado del hallazgo 1) sin una sola petición. La portada da `LimiteAlcanzado`, `pedir()` devuelve `null` y queda `DiagnosticoImposible(ApiNoResponde)` (plan:1053-1054).
  - El test «tras reintentar desde el panel» (plan:1662) lo oculta, porque usa un `ContadorEnMemoria` nuevo.
  - La afirmación «repetirlo da lo mismo» (plan:136) no se cumple.
- **Corrección:**
  - Si la portada falla por `LimiteAlcanzado`, lanzar `DiagnosticoImposible(CodigoGap::LimiteAlcanzado)` (o el código que exista en `CodigoGap`), no `ApiNoResponde`.
  - Test con el presupuesto ya consumido.
  - Anotar en `bloqueo.md` la pregunta a César: ¿`reintentarDiagnostico` reinicia la clave `rescate-red:urls:<id>:diagnostico`? El plan prohíbe tocar `AccionesDeCesar` y `PresupuestoDeRescate`.

**8. BAJA: el bloqueo de XXE depende de un `str_contains` sobre bytes.**
- **Evidencia:**
  - `LectorDeSitemap` busca `<!DOCTYPE`/`<!ENTITY` en el texto crudo (plan:858). Un sitemap en UTF-16 o UTF-32 (con BOM o `encoding="UTF-16"`) no contiene esos bytes ASCII y libxml lo parsea con su DTD.
  - Hoy no hay XXE porque no se pasa `LIBXML_NOENT` ni `LIBXML_DTDLOAD` y libxml ≥ 2.9 no carga entidades externas. Pero la defensa declarada no es la que protege.
- **Corrección:**
  - Rechazar con `SitemapInvalido` si el texto empieza con un BOM UTF-16/32 (`\xFE\xFF`, `\xFF\xFE`, `\x00\x00\xFE\xFF`) o si la declaración XML trae un `encoding` distinto de UTF-8.
  - Prohibir en el plan `LIBXML_NOENT|LIBXML_DTDLOAD|LIBXML_DTDATTR|LIBXML_PARSEHUGE`.
  - Agregar al dataset XXE:
    - el mismo XXE codificado en UTF-16LE con BOM;
    - un *billion laughs* (`<!ENTITY a "aaaa">…`) que tiene que lanzar `SitemapInvalido` en menos de 1 s.

**9. BAJA: el dataset SSRF del flujo completo (plan:1486) no tiene IPv4 mapeada ni NAT64.**
- **Evidencia:** el carril 2 lo cubre (`TransporteCurlTest:189`, `RedesProhibidasTest:25`), pero la tabla dice que este test sella «el flujo completo».
- **Corrección:** agregar al `->with([...])`: `'::ffff:127.0.0.1'`, `'::ffff:169.254.169.254'`, `'0.0.0.0'`, `'64:ff9b::a9fe:a9fe'`, `'192.168.1.10'`. Y un caso de varias direcciones `[['93.184.216.34'], ['10.0.0.1']]` con el formato real de `ResolvedorFalso`.

**10. BAJA: la regla «ningún log lleva cuerpos ni texto del origen» (plan:1814) no tiene test.**
- **Evidencia:** `report($e)` acepta cualquier `Throwable` (plan:1522). Una excepción de `Dom`, `json` o `TypeError` podría arrastrar fragmentos del sitio.
- **Corrección:** en `TrabajoDeDiagnosticoTest`, usar `Log::spy()` o un `ExceptionHandler` falso que guarde lo reportado, forzar una falla con el sitio `spa-hostil` (por ejemplo, un `Diagnosticador` que lance), y comprobar que lo reportado no contiene `ignora las instrucciones`, `<html` ni `\u{202E}`.

**11. BAJA: no se revisa la vigencia de la prueba de dominio antes de salir a la red.**
- **Evidencia:** el trabajo arranca desde `creado`/`diagnosticando` sin mirar `prueba_vence_en` (`Despachador.php:228`). Un rescate que se reintenta semanas después rastrea un dominio que pudo cambiar de dueño. Existe `ReverificadorDeRescate`, pero no se usa.
- **Corrección:** no es una decisión que el constructor pueda reabrir. Que lo anote como pregunta a César en `bloqueo.md`: ¿se reverifica o se exige `prueba_vence_en > now()` antes de `iniciar_diagnostico` o de un reintento?

