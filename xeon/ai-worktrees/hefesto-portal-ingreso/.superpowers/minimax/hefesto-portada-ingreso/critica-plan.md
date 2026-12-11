# Crítica del plan `hefesto-portada-ingreso`

Hay tres objeciones que bloquean (1 a 3): con el plan tal como está, el constructor no puede dejar la suite en verde sin salirse de las reglas del propio plan, o la CI fallará después de publicar. Las demás son ambigüedades y tests que pasarían aunque el código estuviera mal.

1. **Tarea 2 choca con `pie.derechos`.**
   - El test `portada-corporativa.test.ts` pide `expect(p).not.toMatch(/hefesto studio/iu)` sobre toda la página.
   - El mismo plan conserva `pie.derechos` en el pie, y hoy vale `'© :anio Hefesto Studio'` (`lang/es/sitio.php:450`).
   - La Tarea 1 no cambia esa clave, así que el test no puede quedar en verde sin tocar algo que el plan no autoriza.
   - **Corrección:** en la Tarea 1, agregar `pie.derechos` a «Claves existentes que cambian»: es `'© :anio Hefesto'`, en `'© :anio Hefesto'`. Incluirla en la migración `2026_12_11_000100_…` con la misma regla de «solo si sigue el valor viejo» y en el `it` de `corporativo-contenido.test.ts` (`expect(mapa.get('pie.derechos')?.texto).not.toMatch(/Studio/)`).

2. **El plan no nombra `tests/Feature/Landing/LandingTest.php`, y la suite completa de la Tarea 4 va a fallar.**
   - El archivo asevera «Quiero mi sistema listo» y «Quiero algo a medida» en `/` (`:41-50`).
   - También usa `route('sitio.plataforma|estudio|precios')`, que pasa a lanzar `RouteNotFoundException` (`:46-47`, `:66`, `:71`, `:98`, `:112`, `:122`, `:138`, `:144`).
   - El permiso de cambiar tests solo cubre `tests/Feature/Sitio/*`, `Contacto` y `Asistente`. El barrido con `git grep` encuentra los nombres de ruta, pero no las aserciones de contenido sobre `/`.
   - **Corrección:** listar el archivo en la Tarea 4.
     - El `it` de `:41-50` se reescribe contra la portada nueva: el `<h1>` y los enlaces legales.
     - Los `it` de `:68-128` (planes, catálogo, degradado de plataforma y precios) se borran, porque solo prueban páginas retiradas. Sus 301 ya los cubre `RedireccionesComercialesTest`.
     - Los datasets de `:52-66`, `:130-138` y `:140-144` quedan en `['sitio.portada', 'sitio.legal.terminos', 'sitio.legal.privacidad']`.
   - Agregar una regla general: «todo test fuera de las carpetas listadas que asevere contenido viejo de `/` se reescribe contra la portada nueva», con el comando `git grep -nE "Forjamos tu|Quiero mi sistema|#planes|\.dashboard" -- tests e2e` como barrido obligatorio.

3. **El e2e Blade va a fallar en CI y el plan solo menciona `e2e/tests/sitio.spec.ts:45`.**
   - En `e2e/tests/sitio.spec.ts`:
     - `:64` hace capturas de `/plataforma`.
     - `:119-133` asevera `h1` «Forjamos tu», `#planes` y `.dashboard` en `/`.
     - `:135-140` busca el enlace «Plataforma» en el menú.
     - `:158-167` prueba las pestañas de la Plataforma en `/`.
   - `e2e/tests/asistente.spec.ts` prueba entero la tarjeta en `/` y la página `/asistente`, que pasan a no existir y a dar 301.
   - **Corrección:** enumerar estos cambios en la Tarea 4.
     - `:64`: queda solo `['portada','/']`.
     - `:119-133`: se reescribe con «La empresa detrás de Next-IA.», `dl`, `#lineas`, `#confianza` y `.scene-fallback`.
     - `:135-140`: se busca el enlace «Ingresar».
     - `:158-167`: se borra.
     - `asistente.spec.ts`: se borra, junto con su proyecto en `e2e/playwright.config.ts` si existe, y queda declarado en el informe para César.

4. **`WidgetDelFaqTest` queda ambiguo y pierde cobertura.**
   - El plan dice que `:62` y `:76` «pasan a la misma aserción de 301», pero esos `it` siguen con aserciones sobre `$html` y `$r`: `<label for="asistente-pregunta"`, `_token`, `aria-live`, `no-store` y la CSP con Turnstile (`:64-70`, `:78-79`). Si solo se cambia la línea indicada, el test cae.
   - **Corrección:** reescribir esos dos `it` completos.
     - El primero hace `post('/asistente/faq', ['pregunta' => '¿Hay periodo de prueba gratis?', 'cf-turnstile-response' => 'x'])->assertOk()` y conserva las aserciones del formulario sobre esa respuesta, porque `ConsultaFaqController` renderiza `sitio.asistente`.
     - El segundo comprueba `no-store` y `challenges.cloudflare.com` en la misma respuesta POST.
     - El 301 de `/asistente` se prueba en un `it` aparte.

5. **`PortadaController` sigue dependiendo del registro de planes.**
   - `app/Http/Controllers/Sitio/PortadaController.php:26-36` llama a `$catalogo->planes()`. Si el registro falla, la portada sale «degradada», sin caché, aunque ya no muestre ningún plan.
   - **Corrección:** en la Tarea 4, quitar `CatalogoPublico` y `$planes` del controlador (se conserva `conEtag`), y agregar un test: con `FakeRegistryReader->fallarCon(...)`, `/` responde con `Cache-Control` público y ETag. Si `CacheDeLaPortadaTest` asevera la degradación de `/`, se permite cambiar esa aserción.

6. **El test de la Tarea 6 sobre la página 429 pasa aunque no exista la prop `panel`.**
   - `assertDontSee('fundadores')` y `assertDontSee('Tu cuenta')` pasan en vacío si la Tarea 5 nunca pintó esos textos, y `MarcaDelIngresoTest` no los asevera.
   - **Corrección:** en `MarcaDelIngresoTest`, agregar a `/ingresar`:
     - `->toContain('Por ahora el ingreso está abierto solo para fundadores.')`
     - `->toContain('Tu cuenta para entrar a Next-IA y a Next-IA Sitios.')`
     - `->toContain('src="/imagenes/sitio/hefesto-logo-128.webp"')` (la banda móvil)

7. **«Encender la forja no mueve el diseño» puede pasar sin que la forja encienda nunca.**
   - Con SwiftShader o sin WebGL, `#forge-scene` nunca recibe `is-ready`, y el test mide un diseño estático.
   - **Corrección:** antes de la segunda `boundingBox`, poner `await expect(page.locator('#forge-scene')).toHaveClass(/is-ready/, { timeout: 8000 })`. Si el navegador del entorno no tiene WebGL, anotar `PENDIENTE: forja sin WebGL` en `bloqueo.md` en vez de contarlo como verde.

8. **Colores fijos en vistas Blade, contra la regla del repo.**
   - `.ai/rules/sitio-publico.md:77` dice «Ningún hex en vistas ni en utilidades», con tokens en `resources/css/hefesto-identidad.css`.
   - La Tarea 5 fija `#1b252b`, `#e9e1db`, `#c4bbb3`, `#dd7f4b`, `#44566c` y `#eab02c` sin decir dónde viven.
   - **Corrección:** declararlos como custom properties `--hs-tinta`, `--hs-papel`, `--hs-papel-2` y `--hs-franja-1..3` en `hefesto-identidad.css`, y usarlos desde clases de `resources/css/sitio/studio.css`. Agregar al test: `expect($html)->not->toMatch('/#[0-9a-f]{6}/i')` sobre el cuerpo del layout.

9. **No dice qué reemplaza a los enlaces que quedan rotos fuera del sitio.**
   - El `git grep` de la Tarea 4 exige que quede vacío en `app resources routes`, incluido `resources/js` (Ziggy en `/app` y `/consola`), pero no dice a dónde apuntan después.
   - **Corrección:** fijar la regla: «cada uso fuera del sitio público se reemplaza por la URL absoluta del destino en `redirecciones-comerciales.json`, leída con `RedireccionesComerciales::cargar()[$desde]`, nunca escrita a mano». Agregar al barrido las rutas literales `git grep -nE "['\"](/plataforma|/precios|/estudio|/contacto)['\"]" -- app resources/views resources/js`.

10. **La verificación e2e de la Tarea 2 no compila antes.** `npx playwright test … --grep "(/|/en) en (claro|oscuro):"` corre sin `PUBLIC_API_MODE=mock npm run build`, y el `dist/` puede ser de otro modo; la memoria del proyecto registra que un build en modo live ensucia `dist`.
    - **Corrección:** anteponer `PUBLIC_API_MODE=mock npm run build &&`, como en las Tareas 3 y 4.

11. **El migrador de la Tarea 1 cubre menos claves de las que cambian.** Con la objeción 1, cambian cinco claves: `meta.nombre`, `meta.titulo_portada`, `meta.descripcion`, `nav.inicio_marca` y `pie.derechos`. El test PHP solo prueba dos.
    - **Corrección:** el test siembra las cinco con su valor viejo en `es` y `en` y asevera las cinco nuevas, más el caso de una fila editada a mano que no se pisa.

12. **Los prefijos protegidos tienen una semántica ambigua.** La lista mezcla `/asistente/`, con barra, con prefijos sin barra como `/up` y `/app`, y no se sabe si es prefijo de texto o de segmento. `escribir-estaticos.mjs` tiene que copiar exactamente la misma regla.
    - **Corrección:** definir `$desde === $p || str_starts_with($desde, $p.'/')` con la lista sin barras finales (`/asistente` sale de la lista y se valida aparte con `str_starts_with($desde, '/asistente/')`). Agregar al dataset de rechazo `/upx` → aceptado y `/up/x` → rechazado, para fijar la semántica en PHP y en JS.

CRITICA: OBJECIONES
