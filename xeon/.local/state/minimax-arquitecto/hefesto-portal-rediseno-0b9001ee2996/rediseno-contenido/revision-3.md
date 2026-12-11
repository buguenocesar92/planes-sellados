Revisión de `rediseno-contenido`, ronda 3: sin ítems de cambio.

- **Alcance:** el diff toca solo `database/seeders/SiteContentSeeder.php` (+1 línea) y `tests/Feature/ApiPublica/ContenidoTest.php` (+7 líneas), en un único commit (`f22c650`) con mensaje en español, con el porqué y sin atribución a IA.
- **Cambio:** `database/seeders/SiteContentSeeder.php:29` agrega `productos`, `arcop` y `camino` a la portada en `PAGINA_POR_SECCION`. `run()` y `paginaDe()` quedan intactos, como exige el plan.
- **Test:** `tests/Feature/ApiPublica/ContenidoTest.php:58-63` es el test del plan tal cual, ubicado justo después de «asigna cada sección a su página…» y no dentro de él. Usa las tres claves del plan; el commit declara que existen en `lang/es/sitio.php`.
- **Rojo:** el bloque `tarea=1 rojo=1` termina con `exit=2`, 2 fallas por `ModelNotFoundException` en `ContenidoTest.php:24` vía `:60`. Es la falla esperada (la fila no existe), no un error de sintaxis ni de entorno. Las tres líneas «INTERRUMPIDA» son anotaciones del arquitecto y no cuentan.
- **Verde tarea 1:** `tests/Feature/ApiPublica` y `tests/Feature/Sitio` dan 238 passed, `exit=0`. Incluye los dos casos de «copia cada texto…» que antes fallaban y los dos casos nuevos.
- **Final:** Pest sobre las dos carpetas `exit=0` (238 passed), PHPStan sobre el seeder «No errors» `exit=0`, y Pint `passed` `exit=0`.
- **Escáneres:** `red-team-fuzzer` sin hallazgos altos ni medios; `universal-pattern-detector` solo marca 2 bajos por el tamaño de `lang/{es,en}/sitio.php`, archivos que este diff no toca.
- **Seguridad:** es un mapa constante, sin entrada de usuario, consultas nuevas, URLs ni secretos; no abre inyección, IDOR ni SSRF. Las tres secciones pasan a exponerse por la API pública de contenido, que es el objetivo del plan.

No ejecuté nada: lo anterior sale de contrastar `verificacion.txt` con el diff y con los dos archivos leídos en el worktree.

VEREDICTO: APROBADO
