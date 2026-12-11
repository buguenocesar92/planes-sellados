Revisé el plan contra el código real. Las referencias que cita son correctas:

- **Página del perfil:** `PerfilDeInstitucion.php` tiene 35 literales que el escáner marca, en `:46`, `:48`, `:83-167`, `:216` y `:260-265`. La vista tiene 4.
- **Patrón a copiar:** `SaludDelSistema.php:41-49` existe tal como se cita.
- **PHPStan:** la ruta del módulo de requerimientos está en `phpstan.neon:104`.
- **Último uso del token:** el middleware está en `:107-116`.
- **Texto del pie:** está en `pie.blade.php:39`.
- **Locale con `withLocale`:** está en `CadenasDeAccesoYCorreosTest.php:48`.
- **`lang="pt-BR"`:** la aserción está en `ConfiguracionRegionalTest.php:148`.
- **Ejecución local:** `CadenasDelEscritorioTest` no usa `RefreshDatabase`, así que corre en local, y `CadenasDelSitioTest.php:9` sí lo usa.
- **Cuenta de claves:** la tabla tiene 39 claves y la cuenta de 43 tests (1 + 3 + 39) cuadra.

Quedan estas objeciones:

1. **Tarea 2, paso 4: la comprobación local deja pasar un `travel` mal puesto, y el CI tampoco lo detecta.** `grep -Pzoq` solo exige que haya al menos una coincidencia, y `grep -c ... -eq 2` cuenta en todo el archivo. Si el constructor pone los dos `$this->travel(1)->seconds();` en el `foreach` de «con intervalo cero» (`UltimoUsoDelTokenTest.php:87-89`), la verificación pasa. Además, el test «tres lecturas seguidas…» (`:61-69`) sigue en verde sin `travel`: en el mismo segundo Eloquent no escribe nada aunque el intervalo de 60 s esté roto. Ese hueco es justo el que el plan dice cerrar.
   **Corrección:** reemplazar en la verificación de la Tarea 2 el `grep -Pzoq … && test "$(grep -c "this->travel(1)->seconds()" …)" -eq 2` por:
   `test "$(grep -Pzo "rendimientoLeerListado\\(\\\$this->emitido\\[.plainTextToken.\\]\\);\\s*\\\$this->travel\\(1\\)->seconds\\(\\);" tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php | tr "\\0" "\\n" | grep -c "travel(1)")" -eq 2 && test "$(grep -c "travel(1)" tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php)" -eq 2 && test "$(awk "/tres lecturas seguidas/,/^}\\);/" tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php | grep -c "travel(1)")" -eq 1`
   Esto exige un `travel` dentro de cada test.

2. **Tarea 2, paso 4: el comentario obligatorio no se verifica.** El plan exige un comentario exacto antes de cada `foreach`, pero ningún `grep` lo comprueba.
   **Corrección:** añadir `&& test "$(grep -cF "// Cada uso en un segundo distinto: Eloquent no escribe si last_used_at no cambia (diag. 6)." tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php)" -eq 2`.

3. **Tareas 3 y 4: falta correr en local el candado de paridad de catálogos, que no necesita base.** `tests/Feature/I18n/ParidadDeCatalogosTest.php:44-70` no usa `RefreshDatabase`. Exige que `lang/en` y `lang/pt_BR` tengan los mismos archivos que `lang/es`, las mismas claves, ningún valor vacío y los mismos marcadores `:x`. La Tarea 3 solo comprueba `isset`. La Tarea 4 solo compara claves con un `diff` hecho a mano, sin revisar vacíos ni marcadores, y su verde en CI llegaría tarde.
   **Corrección:** al final de la verificación de la Tarea 3 y de la Tarea 4, añadir:
   `&& XDEBUG_MODE=off ~/bin/carga-segura mejoras-r6-paridad -- ./vendor/bin/pest tests/Feature/I18n/ParidadDeCatalogosTest.php --colors=never`
   Agregar también `ParidadDeCatalogosTest` a la lista del criterio de la Tarea final.

4. **Tarea 4: el filtro de Pest depende de caracteres con tilde.** Las frases «institución», «catálogo» y «español» dependen de cómo Pest traduce la descripción al nombre que filtra PHPUnit. No da un falso verde, porque se exige `tests=43`, pero puede bloquear la tarea sin necesidad.
   **Corrección:** usar fragmentos ASCII en las dos corridas (rojo y verde): `--filter="no tienen texto en duro|traduce su navegaci|del perfil en espa"`. Antes hay que confirmar que ese patrón no captura «salud y respaldos traducen su navegación» (`CadenasDelEscritorioTest.php:22`). Lo captura, porque contiene «traducen su navegaci». Por eso conviene usar `"no tienen texto en duro|perfil de la instituci|logo del perfil en espa"` y mantener el control `tests=43`.

5. **Tarea 2, paso 2: el `is_file` elimina el candado en silencio.** Si `app/Rules/RutValido.php` se mueve o se borra por error en el propio scaffold, el escáner deja de revisarlo sin avisar.
   **Corrección:** dejar el comentario del plan y añadir en el mismo test, antes del `expect`, `expect(is_file(app_path('Rules/RutValido.php')) || ! is_dir(base_path('packages')))->toBeTrue('RutValido desapareció del scaffold');`. Así se exige el archivo cuando existe `packages/` (el scaffold) y no en el proyecto generado, que no lo trae.

6. **Detalle de forma: la numeración del diagnóstico salta del 7 al 9.** No hay punto 8, y las tareas citan «diag. 9» y «diag. 10». Hay que renumerar o dejar escrito que el 8 no existe, para que el constructor no lo busque.

CRITICA: OBJECIONES
