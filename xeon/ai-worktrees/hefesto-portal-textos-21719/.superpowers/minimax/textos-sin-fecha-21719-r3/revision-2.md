## Revisión r3, ronda 2: textos de la Ley 21.719 con fecha verificada

**Resultado: apruebo.** Contrasté el diff completo desde `1d7c13e` con el plan sellado, `verificacion.txt` y la revisión anterior. No queda ningún ítem pendiente: la revisión 1 aprobó sin pedir cambios, así que tampoco hay nada [REPETIDO].

**Constante y formateadores (`app/Support/Legal/VigenciaLeyDatos.php`)**
- La clase es `final`, sin estado, y sus dos constantes coinciden exactamente con el plan:
  - `FECHA_21719 = '2027-10-15'`.
  - `FUENTE_21719`, con la referencia a la Ley 21.855 y su enlace de la BCN.
- `const string` es válido porque `composer.json` exige PHP 8.4 o superior.
- Las fechas inválidas se rechazan como pide el plan: `createFromFormat('!Y-m-d')`, revisión de `getLastErrors()` e `InvalidArgumentException`.
- Los docblocks quedaron corregidos en `a9afe7f`.

**Textos públicos**
- **`lang/es/sitio.php` y `lang/en/sitio.php`:** cambiaron solo las seis cadenas de la tabla (a), filas 1 a 6, con el texto exacto del test. Ningún texto promete cumplimiento legal.
- **`config/asistente/faq.yml:42`:** queda en una sola línea y sin «N°», como autorizó la corrección de r2. El test (líneas 1107-1108 del diff) quedó alineado con esa versión.
- **`resources/views/cuenta/registro.blade.php:4`:** dice exactamente lo que pide el plan.
- **`resources/legal/borradores/`:** no se tocaron, como manda el punto 4 de la Tarea 1.

**Tests**
- **`SinVigenciaDeLaLey21719Test.php`:** es igual al del plan salvo las dos cosas autorizadas por el arquitecto: `RefreshDatabase` (r3) y la quita del «N°» (r2). Ninguna aserción se debilitó. Los conteos, 41 tests y 62 aserciones, cuadran con el código.
- **`SitioRedisenoTest.php` y `PortadaTest.php`:** cambió solo la aserción prevista en cada uno. La de `SitioRedisenoTest` ahora deriva la fecha de la constante.
- **`CitasDeLeyEnComentariosTest.php`:** coincide con el plan. Agrega `uses(TestCase::class)`, necesario para que `base_path()` funcione en `tests/Unit`.

**Tarea 2 (comentarios del código)**
- Los cambios en `app/`, `config/`, `routes/` y `database/` son solo de comentarios y docblocks.
- Algunas citas que cruzaban el salto de línea se juntaron, como permite el plan.
- No cambió código ejecutable ni `CifrasDePrecio.php`.

**Evidencia en `verificacion.txt`**
- Los ocho bloques están completos y con `exit=0`, y cubren exactamente la lista de r2/r3:
  - Tarea 1: el test nuevo, `FaqTest` y el CI.
  - Tarea 2: `CitasDeLeyEnComentariosTest`.
  - Final: `pint --test`, el CI, `red-team-fuzzer` y `universal-pattern-detector`.
- El comando del CI exige que todos los checks del PR #43 estén en verde y que el commit evaluado por GitHub (`headRefOid`) sea igual a `HEAD`.
- Los dos escáneres dieron 0 hallazgos altos y 0 medios. Los 15 hallazgos bajos son olores de código preexistentes, sin relación con este cambio.

**Seguridad y alcance**
- No hay inyección, IDOR, SSRF ni secretos.
- La única edición fuera del código es la del plan de la ronda anterior (`910eb1a`): es la enmienda del arquitecto por el régimen del 2-dic y no toca código.
- Los commits están en español y sin atribución a IA.

VEREDICTO: APROBADO
