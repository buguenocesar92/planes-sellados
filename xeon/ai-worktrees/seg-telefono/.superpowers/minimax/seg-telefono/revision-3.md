**Revisión 3: seg-telefono**

El diff cumple el plan en lo funcional, pero introduce una regresión en la página de error que hay que corregir antes de aprobar.

1. **`resources/views/components/sitio/error.blade.php:21-22`: la página de 500/503 ahora depende de la caché y de la base.**
   - **Qué está mal:** el componente lo usan `errors/500.blade.php` y `errors/503.blade.php`, y su propio comentario (líneas 6-7) dice «sin sesión ni base de datos: un 500 no puede depender de lo que falló». `TelefonoDeEmergencia::numero()` llama a `Cache::remember` y a la tabla `ajustes`, y solo atrapa `QueryException`. Con el almacén de caché caído, el render de la página de error lanza y el vecino pierde la página con marca y el 133, justo cuando más se necesita. Ningún test lo cubre: `PaginasDeErrorConMarcaTest` renderiza con caché y base sanas.
   - **Corrección:** `TelefonoDeEmergencia` está fuera de alcance, así que el arreglo va en la vista. Reemplazar las líneas 21-22 por:
     ```blade
     @php
         try {
             $numeroDeSeguridad = app(\App\Support\Publico\TelefonoDeEmergencia::class)->numero();
         } catch (\Throwable) {
             $crudo = config('denuncia.emergencia.telefono');
             $crudo = is_string($crudo) ? \App\Support\Publico\TelefonoDeEmergencia::limpiar($crudo) : '';
             $numeroDeSeguridad = \App\Support\Publico\TelefonoDeEmergencia::valido($crudo) ? $crudo : null;
         }
     @endphp
     ```
   - **Comentario:** actualizar las líneas 6-7 a «sin sesión; el teléfono de Seguridad Municipal se lee de `TelefonoDeEmergencia` y, si la caché o la base fallan, vale la configuración: un 500 no puede depender de lo que falló».
   - **Test nuevo (rojo primero)** en `tests/Feature/Sitio/TelefonoDeSeguridadEnLasVistasTest.php`: con `Cache::shouldReceive('remember')->andThrow(new RuntimeException('caché caída'))`, `view('errors.500', ['exception' => new HttpException(500)])->render()` no lanza y contiene `Algo falló de nuestro lado`, `href="tel:133"` y `href="tel:1511"`. Registrar el rojo y el verde con `verificar.sh seg-telefono 1` y repetir las verificaciones finales.

2. **`resources/views/sitio/preguntas-frecuentes.blade.php:2-4`: el comentario quedó falso.**
   - **Qué está mal:** dice «Sin consultar la sesión ni la base -igual que la portada-», y desde este cambio la vista lee `TelefonoDeEmergencia` (caché de 5 min sobre `ajustes`).
   - **Corrección:** «Sin sesión ni datos por usuario -igual que la portada-, para que se pueda cachear en un proxy compartido; lo único que lee es el teléfono configurable de Seguridad Municipal (`TelefonoDeEmergencia`, en caché)».

**Lo demás, contrastado y sin observaciones:**
- **Tests t1–t3:** cubren las cinco páginas (portada, preguntas frecuentes, `/consultar`, resultado con máximo de datos y 404) y prueban el comportamiento real: fila con valor, sin fila y fila en `null`.
- **Rojo y verde:** rojo registrado con 20 fallos; verde con 44 tests y 167 aserciones, en la tarea 1 y en la final. Los avisos son el ruido conocido del `.env` ausente en el worktree.
- **Otras verificaciones:** `DocumentacionAlDiaTest` y PHPStan pasan; `universal-pattern-detector` da 0 hallazgos.
- **`red-team-fuzzer`:** 0 ALTO y 5 MEDIO. Tres son contraseñas de ejemplo en un plan antiguo de `docs/`. Dos son los `{!! !!}` de preguntas frecuentes, que son falsos positivos: el valor pasa por `e()` y `numero()` solo devuelve `^\+?[0-9]{3,15}$`.
- **Seguridad:** no hay inyección, IDOR, SSRF ni secretos nuevos.
- **Alcance:** el diff toca solo lo que el plan pide; el árbol no tiene cambios sin commitear.
- **Grep de la Tarea 2:** el comando registrado es un `git grep` que además excluye `.superpowers/`, donde el propio plan contiene `1402`. El plan permitía ajustar las exclusiones por archivo, y las 42 líneas del diagnóstico cuadran con el diff. No pude ejecutar el grep yo mismo.
- **Pendiente fuera de alcance:** las capturas `.webp` de `docs/manual/img` siguen mostrando 1402 y hay que recapturarlas; los `alt` ya dicen 1511.

VEREDICTO: CAMBIOS
