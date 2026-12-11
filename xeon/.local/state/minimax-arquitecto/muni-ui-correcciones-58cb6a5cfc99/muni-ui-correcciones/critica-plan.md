Contrasté el plan con el código. Las anclas CSS (`muni-ui.css:44,160,229,291,386`; `muni-ui-filament.css:2,157,602`), los helpers de `tests/Pest.php:50-94`, el candado de `tests/ArchivosDePruebaIndependientesTest.php` (los prefijos `dsc`/`bdp` no lo rompen), el orden que exige `tests/CatalogoTest.php:85-87`, el comando de CI (`.github/workflows/ci.yml:105`) y las líneas de `tests/` que se reemplazan coinciden con lo que dice el plan. Las medidas de contraste también cuadran: `#0b0f14` sobre `#ef4444` da unos 5,1:1. Quedan estas objeciones:

1. **La Tarea 3 deja documentos oficiales con dos municipios a la vez.** En `resources/views/components/hoja.blade.php:115` el escudo sale de `<x-muni::gob-escudo :src="$crestSrc">`, así que tomará el escudo de la config. Pero el nombre del membrete viene de la prop `'organization' => 'Municipalidad de Graneros'` (`:8`) y se pinta en `:119`. Un sistema que configure `Codegua` imprimirá un acta con el escudo de Codegua bajo el texto «Municipalidad de Graneros». Además, el texto nuevo de DESIGN §1 («`gob-footer` … todavía no está parametrizado») es falso: también quedan fijos `error-page.blade.php:7` y `auth-shell.blade.php:4` (`system` por omisión «Municipalidad de Graneros»), y el «GRA» de `topbar.blade.php:33` y de `auth-shell` (prop `logo`, `:6`).
   **Corrección:** agregar `hoja` a la Tarea 3:
   - cambiar a `'organization' => null, // institución emisora; null = «Municipalidad de» + muni-ui.municipio.nombre`;
   - en el `@php`, `$organization = $organization ?? 'Municipalidad de '.(config('muni-ui.municipio.nombre') ?: 'Graneros');`;
   - añadir a `MunicipioConfigurableTest` un caso con `Blade::render('<x-muni::hoja type="Acta">x</x-muni::hoja>')` y la config en Codegua que exija `Municipalidad de Codegua` y `not->toContain('Municipalidad de Graneros')`;
   - permitir en el criterio (a/b/c) de la Tarea 4 la línea de documentación de la prop `organization` en el catálogo.

   Por último, cambiar la frase de DESIGN §1 y la sección «Fuera de alcance» para que digan: «Siguen fijos: `gob-footer`, el `home` de `gob-bar`, el `system` por omisión de `auth-shell` y `error-page`, y el «GRA» de `topbar`/`auth-shell`».

2. **La config vacía o nula rompe la salida.** Si un host publica la config y deja `'escudo' => null` o `''`, `config('muni-ui.municipio.escudo', '…')` devuelve ese valor y no el por omisión, porque la clave existe. Resultado: `asset(null)` o `src` vacío. Con `nombre` vacío queda «Municipalidad de ».
   **Corrección:** usar `config('muni-ui.municipio.nombre') ?: 'Graneros'` y `config('muni-ui.municipio.escudo') ?: 'vendor/muni-ui/logo-graneros.png'` en `gob-bar`, `gob-escudo` (y `hoja`), y añadir el caso `config()->set('muni-ui.municipio', ['nombre' => '', 'escudo' => null])` → `Municipalidad de Graneros` y el `src` del logo de Graneros.

3. **No hay regla para cuando falla una prueba existente.** Las Tareas 2 y 3 exigen la suite completa en verde, pero cambian selectores que pueden estar fijados en pruebas actuales: `.muni-btn--primary:hover` (`button.blade.php:40,43,46,49`) y el `cursor:pointer` en línea (`:17`). No pude buscar en todas las pruebas con las herramientas disponibles, y el plan no dice qué hacer si alguna falla. Un implementador sin criterio propio podría editar la prueba para que pase.
   **Corrección:** añadir a las Tareas 1, 2 y 3: «Si falla una prueba existente distinta de las listadas en "Archivos", no la edites ni ajustes la aserción: detente y repórtalo con la salida». Además, agregar a la Tarea 1 el verde de `vendor/bin/pest` completo, hoy ausente: solo corre siete archivos.

4. **El test de deshabilitado no cubre todo lo que se pide.** Las reglas `.muni-btn[aria-disabled="true"]` y `:disabled:active { transform:none }` pueden faltar y el test igual pasa.
   **Corrección:** añadir en `BotonDePeligroTest`:
   - `expect($html)->toMatch('/\.muni-btn\[aria-disabled="true"\][^{]*\{[^}]*cursor:\s*not-allowed/');`
   - `expect($html)->toMatch('/\.muni-btn:disabled:active[^{]*\{[^}]*transform:\s*none/');`

5. **El detector de correos es frágil y depende del entorno.** `dscCorreosNoPermitidos()` recorre todo `demo/catalogo/node_modules` (playwright incluido) y lo descarta archivo por archivo. También lee archivos no versionados (reportes locales) y la expresión marcaría un `logo@2x.png` como correo.
   **Corrección:**
   - podar directorios con `new RecursiveIteratorIterator(new RecursiveCallbackFilterIterator(new RecursiveDirectoryIterator(…, SKIP_DOTS), fn ($f) => ! ($f->isDir() && in_array($f->getFilename(), ['node_modules', 'vendor', 'test-results', 'playwright-report'], true))))`;
   - descartar coincidencias cuyo dominio termine en `.(png|jpe?g|webp|svg|gif|avif)`;
   - cubrir ese descarte en el primer `it` con `expect(dscCorreoPermitido('logo@2x.png'))->toBeTrue()` o con un filtro previo equivalente.

6. **Ambigüedad en DESIGN §2.** La fila `| Botón | --muni-btn-danger-fg-hover |` no tiene posición definida.
   **Corrección:** «insertarla inmediatamente después de la fila `| Estado | … |` (`DESIGN.md:44`)».

CRITICA: OBJECIONES
