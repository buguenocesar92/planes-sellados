Encontré tres objeciones. El resto del plan coincide con el código.

**Lo que comprobé y está bien:**
- **Error de PHPStan.** El retorno `?Carbon` está en `SecurityTxtController.php:106` y `setMicrosecond(0)` en `:131`. Al dejar `use Illuminate\Support\Carbon` (`:9`), `createFromFormat` (`:115`) sigue funcionando.
- **Conteos del test.** El test tiene 22 casos (`SecurityTxtTest.php:19-130`), así que «22 passed», «1 failed, 21 passed» con la mutación y «24 passed» en la Tarea 3 son correctos.
- **Mutación.** Sin `setMicrosecond(0)`, el vencimiento queda en `23:59:59.999999`. Así falla solo «deja de publicarse» (`:60-65`), y `Expires:` (`:26`) no cambia porque el formato no muestra microsegundos.
- **Exclusión por clase.** `withoutMiddleware(SetCacheHeaders::class)` sí quita `'cache.headers:public;…'` del grupo (`bootstrap/app.php:134`), porque `Router.php:877-879` compara la clase sin los parámetros.
- **Solo añade líneas.** El bloque `security_txt` de `config/sitio.php:85-111` es nuevo de punta a punta, así que la regla de «cero borrados frente a develop» es alcanzable.
- **Docker.** `pest.sh:11-13` hace exactamente los `docker exec` que permite `## Docker permitido`, y no imprime la credencial.

**Objeciones:**

1. **Tarea 3, paso 3 (regla en `.ai/rules/sitio-publico.md`): el texto de referencia no se comprueba después del merge.** El 2b revisa los dos textos que se reemplazan y el `use` de Route, pero no el ancla del bullet nuevo. Hoy el bullet `- **Cacheable.**` está en `.ai/rules/sitio-publico.md:75-76`, pero ese archivo puede haber cambiado en los 187 commits de develop. Si cambió, el constructor no sabrá dónde insertar el bullet. Además, el plan no menciona el bullet de `:91-92` («Nuevas URLs públicas se registran en el sitemap… y se prueban en `SitemapTest`»), que es justo la regla que la excepción contradice.
   **Corrección:** agregar al 2b
   `bash $S/verificar.sh security-txt-r3 3 'test "$(grep -c "^- \*\*Cacheable\.\*\* \`Cache-Control: public\` + ETag" .ai/rules/sitio-publico.md)" -eq 1 && grep -q "^- \*\*Nuevas URLs públicas\*\*" .ai/rules/sitio-publico.md'`
   con «si falla: `bloqueo.md` y PARA». En el texto del bullet nuevo, cambiar «No va en el sitemap.» por «No va en el sitemap (excepción a «Nuevas URLs públicas»: no es una página indexable).».

2. **Tarea 3, paso 4 (verde): solo corre el test de security.txt, no el resto del sitio ni los candados de rutas.** Quitar un middleware de una ruta del grupo `sitio` es justo lo que vigilan los candados de inventario de rutas (los 20 archivos con `getRoutes()`) y la suite `tests/Feature/Sitio` (por ejemplo `CacheDeLaPortadaTest.php:37-46`). Hoy esos candados recién corren en la Tarea final, ya con el commit hecho. Si uno falla ahí, el plan manda «`bloqueo.md` y PARA», con un commit de la Tarea 3 que nunca pasó esas pruebas.
   **Corrección:** antes del commit de la Tarea 3, agregar al paso 4 estas dos líneas:
   `<PEST tests/Feature/Sitio>`
   `<PEST $(grep -rlE "getRoutes\(\)" tests | LC_ALL=C sort)>`
   Agregar también: «Si falla un candado que exige `cache.headers` o sitemap a toda ruta del grupo `sitio`: `bloqueo.md` con el nombre del test y PARA, sin tocar el candado».

3. **Tarea 3, paso 1: el segundo test pasaría aunque el código estuviera mal.** El plan lo admite («hoy ya pasa»). Comprueba solo que no aparezcan `public` ni `s-maxage`, y Symfony pone `no-cache, private` en cualquier 404. Así que el test no detecta una regresión de la ruta. Por ejemplo, si alguien borra el `withoutMiddleware`, el 404 sigue sin `public` y el test queda en verde.
   **Corrección:** dejar escrito en el plan que el segundo test es documental y no vigila nada. O mejor, reemplazarlo por uno que sí falle sin el `withoutMiddleware`:
   ```php
   it('la ruta de security.txt no lleva la caché pública del grupo', function () {
       $ruta = app('router')->getRoutes()->getByName('sitio.security_txt');
       expect(app('router')->gatherRouteMiddleware($ruta))
           ->each->not->toStartWith(\Illuminate\Http\Middleware\SetCacheHeaders::class);
   });
   ```
   Ajustar después los conteos del rojo («1 failed, 23 passed» pasa a «2 failed, 22 passed», con los dos nombres en el grep) y mantener el verde en «24 passed».

CRITICA: OBJECIONES
