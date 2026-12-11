Revisé el plan contra el código real. Encontré 9 objeciones; las tres primeras rompen tareas o dejan una verificación sin valor.

1. **Tarea 4: borrar el `describe('páginas interiores')` se lleva tests que el plan dice conservar.** `frontend-astro/tests/dist.test.ts:192-232` es un solo `describe`. Los tests de legal (`:216-222`), de `aria-current` (`:224-227`, que la Tarea 2 reescribe) y del 404 (`:229-231`) están dentro de ese bloque. Si el implementador borra «el describe», se pierden.
   - **Corrección:** borrar solo los tres `it` de `:193-214` y mantener el `describe` con `:216-231`.

2. **Tareas 2, 3 y 4: falta `class="scene"` en `#forge-scene`, así que la imagen de respaldo nunca se oculta.** La regla está escrita con la clase: `.scene.is-ready .scene-fallback { display: none; }` (`resources/css/sitio/studio.css:416`). `forja.js:226` agrega `is-ready` al host, pero el contrato de la Tarea 2 (`<div id="forge-scene" role="img" …>`) no pone la clase `scene`. Al copiar la regla tal cual, la imagen queda siempre debajo del lienzo. En Blade pasa lo mismo: la Tarea 4 solo pide conservar `#forge-scene` e `img.scene-fallback`, pero los estilos van por `.hero`, `.scene`, `.fire-shade` y `.scene canvas` (`studio.css:322-416`, `hero.blade.php:12-31`).
   - **Corrección:** el contrato exige `<section id="inicio" class="hero">` y `<div class="scene" id="forge-scene" …>` en Astro y en Blade. La Tarea 3 porta también `.scene canvas` y las variables `--hs-*` que esas reglas usan. Agregar en `portada-corporativa.test.ts` un `expect(p).toMatch(/class="scene"[^>]*id="forge-scene"|id="forge-scene"[^>]*class="scene"/)`.

3. **Tarea 4: pasar `CupoDeContactoTest.php:95-113` a la API deja un test que pasa aunque el código esté mal.** La API no envía el correo dentro de la petición: lo encola (`EnviarMensajeDeContacto::dispatch`, `MensajeDeContactoController.php:47`), y el `beforeEach` hace `Queue::fake()`. Por eso `Mail::shouldReceive('send')->andThrow(...)` nunca se ejecuta y el test pasa en vacío. Además, `:83-93` convertido a API repite `:52-64`.
   - **Corrección:** borrar los dos `it` «formulario Blade» (`:83-93` y `:95-113`), que solo prueban el controlador retirado. Reescribir `:115-127` como dos `postJson` (202 y luego 429) con `Mail::assertNothingSent()`.

4. **Tarea 4: `WidgetDelFaqTest.php:144` no está en la lista y quedará en rojo.** Esa línea hace `$this->get('/asistente')->assertSee('Error:', false)`, que hoy espera 200. Con el cambio responde 301.
   - **Corrección:** agregar `:144` a la lista y cambiarlo por `->assertStatus(301)` con `Location` `https://next-ia.cl/asistente`. Dejar anotado en el informe que, sin JavaScript, se pierde el error en texto (es el mismo efecto que ya está declarado).

5. **Tarea 4: no se dice dónde va el botón `[data-movimiento]` de Blade.** Hoy vive en `resources/views/sitio/partials/hero.blade.php:38-39`, partial que la tarea retira. Sin embargo, `SitioStudioTest` conserva los tests del «botón de movimiento» y la Tarea 3 fija para Blade el contrato `data-texto-pausar/activar`. El plan no dice si el botón va en `corporativo.blade.php` o en `cabecera.blade.php`.
   - **Corrección:** fijarlo en `resources/views/components/sitio/cabecera.blade.php`, dentro de `.header-actions`, como en Astro. Usar `hidden`, `data-texto-pausar="{{ __('sitio.corporativo.pausar') }}"` y `data-texto-activar="{{ __('sitio.corporativo.reanudar') }}"`, sin `aria-pressed`. Agregar al test de la portada Blade una aserción de que hay exactamente un `data-movimiento`.

6. **Tarea 4: la descripción de la portada Blade en español sigue siendo comercial.** `portada.blade.php:7` usa `config('sitio.descripcion')` para `es`, y su valor por defecto es «…listos en minutos o hechos a medida.» (`config/sitio.php:43`). Cambiar `meta.descripcion` no lo toca.
   - **Corrección:** el nuevo `portada.blade.php` usa `__('sitio.meta.descripcion')` en los dos idiomas. Agregar en `RedireccionesComercialesTest` un `expect($html)->toContain('<meta name="description" content="Hefesto es la empresa de software detrás de Next-IA')`.

7. **Tarea 4: «`ruta()` acepta solo las páginas que quedan» (`Idioma.php:44-54`) es ambiguo.** No dice qué hace con el resto (¿lanza una excepción? ¿devuelve la portada?). `ruta()` también resuelve `legal.*` vía `sitio.{$pagina}`, y un filtro mal hecho rompe los enlaces legales.
   - **Corrección:** cambiar solo `PAGINAS_BILINGUES = ['portada']` y dejar `ruta()` sin tocar. Una página retirada ya falla sola porque `route()` lanza `RouteNotFoundException`, y el `git grep` de la tarea lo vigila.

8. **Tarea 4: el caso «con barra final» del test PHP no prueba nada, y la verificación Blade e2e mira otro código.**
   - `$this->get('/plataforma/')` pasa por `MakesHttpRequests::prepareUrlForRequest`, que hace `trim(url($uri), '/')`: la barra se quita antes de llegar al router. **Corrección:** para `"$desde/"`, usar `$this->app->make(\Illuminate\Contracts\Http\Kernel::class)->handle(\Illuminate\Http\Request::create('http://localhost'.$desde.'/'))` y aseverar el 301 y el `Location`.
   - La «Verificación de interfaz» corre `e2e/tests/*` contra el stack del checkout principal. Según el CLAUDE.md del repo, ese contenedor monta el checkout PRINCIPAL, no este worktree, así que probaría código ajeno. **Corrección:** declarar esa e2e Blade como `PENDIENTE` (se corre en CI tras publicar) y no permitir que cuente como verde desde el worktree.

9. **Detalles menores que el implementador interpretará mal:**
   - (a) **Test PHP repetido en la Tarea 1.** La verificación pasa `tests/Feature/Sitio tests/Feature/Sitio/MarcaDeLosTextosDelSitioTest.php`, y el archivo queda incluido dos veces. Pest puede abortar con `TestAlreadyExist`. Dejar solo `tests/Feature/Sitio`.
   - (b) **Script de bundle.** `comprobar-bundle-inicial.mjs` debe escribir «firma no encontrada» en **stderr**: el `toThrow(/firma no encontrada/)` depende de que `execFileSync` lo incluya en el mensaje del error.
   - (c) **Prueba de capturas sin tarea asignada.** La prueba «portada: capturas» no está en ninguna `## Tarea N`, y la Tarea 3 habla de «las cinco pruebas nuevas». Asignarla a la Tarea 3 y decir seis.
   - (d) **Turnstile ya no se usa en el Astro.** Sin el formulario de contacto, la CSP del Astro (`escribir-estaticos.mjs:67,72`) sigue autorizando `challenges.cloudflare.com` sin uso. Quitarlo en la Tarea 4 y ajustar `estaticos.test.ts:61`, que hoy lo exige, para que lo prohíba. Así se reduce la superficie expuesta.

CRITICA: OBJECIONES
