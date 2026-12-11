Revisé el panel contra el plan sellado. No encontré nada que bloquee: lo pedido está hecho y los tests prueban el comportamiento real.

**Tarea 1 · Avatar local**
- El panel usa el avatar propio (`AdminPanelProvider.php:55`), que ya no consulta `ui-avatars.com`. El color de fondo sale de la constante `LUMINOSIDAD = 30` (`AvatarLocalProvider.php:31,68`) y las iniciales se escapan con `htmlspecialchars(…, ENT_XML1 | ENT_QUOTES)` (`AvatarLocalProvider.php:73`).
- Las tres funciones de `tests/Pest.php:42-69` ahora reciben `array $atributos = []`. `ProbeTest.php` ya no existe y el borrado de `DumpHtmlTest.php` quedó commiteado.
- Los tests cubren los criterios 1 a 5:
  - nombre `& <`: el SVG es XML válido, con `&amp;&lt;` tanto en `aria-label` como en `<text>`;
  - nombre `"a b`: XML válido, con `"B` en `aria-label`;
  - nombre vacío: muestra `?`;
  - contraste del texto blanco sobre los 256 tonos posibles, leyendo la luminosidad desde la constante;
  - color exacto para `Ana`, `Juana Pérez` y `''`.
- Verificación: la fase roja falló como debía (7 fallos, salida 2) y después la suite completa pasó (44 tests) con PHPStan sin errores.

**Tarea 2 · Tema Next-IA**
- `tema.css` está entero dentro de un único `@media screen`, con los valores exactos del plan. Mantiene el `!important` del kit donde corresponde. Redefine las reglas de `:203-212`, `:214`, `:236-244`, `:253`, `:272` y `:397`, y en `.dark` redeclara los colores de acento y de fondo.
- La hoja se carga después de la del kit, con `?v=filemtime` (`AdminPanelProvider.php:80`). `config/hefesto-ui.php:22,26` tiene el nombre y el logo como literales, sin `env()`. El monograma es idéntico a `astro-front/public/favicon.svg`.
- `TemaNextIaTest.php` cubre los criterios 1 a 9, incluido el 9b:
  - el analizador lee el CSS por profundidad de llaves e ignora los bloques que empiezan con `@`;
  - la fusión de la cascada en `temaResolver` es la que pide el plan;
  - todas las funciones globales llevan el prefijo `tema`.
- Hubo un rojo intermedio. Venía de `toHaveKey($k, $msg)` en Pest, que compara el segundo argumento como valor esperado; se corrigió con `array_key_exists`, que es correcto. Al final la suite completa pasó (54 tests) con PHPStan sin errores.
- Las capturas `admin-escritorio-{claro,oscuro}` muestran la barra lateral `#162038 → #0e1629`, la franja en naranja oscuro, azul y cian, y el pie con «Next-IA» y el monograma. Están las 8 capturas pedidas. El archivo de base de datos temporal y el puerto quedaron liberados (salida 0).

**Ítems de la revisión 1 que no pido corregir**
- **Escáneres que salieron con código 2:** no es un fallo del código. `red-team-fuzzer` y `universal-pattern-detector` aceptan una sola ruta, así que el comando del plan, con varias rutas, no podía funcionar. MiniMax los volvió a correr ruta por ruta, pero esas pasadas analizaron 0 archivos porque comparaban contra el último commit (`99023ae`). La pasada válida es la que compara contra `dbfad09` sobre `filament-admin`: el fuzzer analizó 16 archivos y el detector 3, con 0 hallazgos altos. El único hallazgo BAJO, «Método Extenso» en `AdminPanelProvider.php:37`, no bloquea.
- **Los 11 archivos de `astro-front/` sin commitear:** son trabajo pendiente del plan `nextia-completar`. Ya estaban antes de este plan y caen en su «Fuera de alcance». El constructor hizo bien en no tocarlos.

**Seguridad:** no encontré inyección, ya que el SVG se escapa y la URL de la hoja la arma el servidor con `asset()` + `e()`. Tampoco hay secretos en el código ni peticiones a terceros.

VEREDICTO: APROBADO
