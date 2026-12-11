Revisé los tres commits contra el plan sellado. Se cumplen la mayoría de los criterios de aceptación, pero hay dos defectos en la medición de cercanía.

**Lo que está bien:**
- Los tests de aceptación de las tres tareas están completos. Dos diferencias equivalentes: se importan `CifrasDePrecio` y `CorpusDelFaq` con `use` en vez de nombre completo, y el caso «negativo: autoridad competente» cambió de posición en el dataset.
- El dataset previo, el test principal y el mensaje de `fail` no cambiaron.
- La raíz, las extensiones y la exclusión del PR #41 cumplen el plan.
- `VigenciaLeyDatos::parsear()` aplica el regex estricto antes de `createFromFormat`.
- No hay cambios fuera de alcance ni secretos. Tampoco hay superficie de inyección, IDOR o SSRF: todo es código de test más una validación de formato.
- `verificacion.txt` coincide con el diff. Tiene rojo y verde por tarea:
  - Tarea 1: 45 fallos en rojo, verde con exit 0.
  - Tarea 2: verde con 111 tests y 144 assertions.
  - Tarea 3: rojo solo por `2027-1-5`, verde con 117 tests y 156 assertions.
  - Final: Pint `passed`, y los dos escáneres sin hallazgos.

**CAMBIOS**

1. `tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php:277-280`: la cercanía de ≤120 se mide en bytes, no en caracteres.
   - **Qué está mal:** `$posicion` y `$posicionLey` son offsets en bytes de `PREG_OFFSET_CAPTURE`, y la resta se compara contra 120. El plan pide «≤120 caracteres». En texto en español cada tilde, `ñ`, `°` o `º` ocupa 2 bytes, así que la ventana real queda bajo 120 caracteres.
   - **Por qué importa:** es una regresión que deja pasar textos malos. El patrón anterior, `[^\n]{0,120}` con `/u`, sí contaba caracteres.
   - **Caso que falla:** `'La Ley 21.719 '.str_repeat('á', 100).' 16 de octubre de 2027.'`. Son 101 caracteres entre la ley y la fecha, pero 201 bytes, y hoy no se marca.
   - **Corrección:** medir la distancia en caracteres. Por ejemplo, para «antes»: `mb_strlen(substr($unidad['texto'], $posicion + strlen($fragmento), $posicionLey - ($posicion + strlen($fragmento))), 'UTF-8') <= 120`, y lo análogo para «después». Hay que mantener la comparación de orden en bytes.
   - **Test:** agregar al dataset del guardia endurecido el caso `'fecha mala lejos en bytes pero cerca en caracteres' => ['La Ley 21.719 '.str_repeat('á', 100).' 16 de octubre de 2027.', true]`.

2. `tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php:216-219`: la excepción de fecha de publicación usa una ventana de 25 bytes que puede cortar un carácter UTF-8 por la mitad.
   - **Qué está mal:** `substr($texto, max(0, $posicion - 25), 25)` toma 25 bytes, no los «≤25 caracteres» del plan. Si el corte cae dentro de un carácter de varios bytes, `$precedente` queda como UTF-8 inválido. Entonces `preg_match_all(... /iu ...)` devuelve `false`, la función devuelve `false` y una fecha de publicación legítima se marca como hallazgo.
   - **Caso que falla:** `'La Ley 21.719 entra en vigencia el 15 de octubre de 2027 (Ley N° 21.855 · publicada el 23-11-2026).'`. El byte 25 hacia atrás es el segundo byte de `°`, y hoy da hallazgo.
   - **Corrección:** `$precedente = mb_substr(substr($texto, 0, $posicion), -25, null, 'UTF-8');`. Con eso se puede quitar la comprobación `=== false` de `substr`, porque no aplica en PHP 8.
   - **Test:** agregar al dataset `'negativo: publicación con carácter multibyte en la ventana' => ['La Ley 21.719 entra en vigencia el 15 de octubre de 2027 (Ley N° 21.855 · publicada el 23-11-2026).', false]`.

Ambas correcciones van en la tarea 1. Después hay que volver a registrar con `verificar.sh` el rojo con los casos nuevos, el verde y Pint final, y hacer el commit con `--only -- tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php`.

VEREDICTO: CAMBIOS
