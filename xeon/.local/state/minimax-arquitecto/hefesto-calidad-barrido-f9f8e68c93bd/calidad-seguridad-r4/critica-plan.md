Contrasté el plan con el código y no encontré objeciones.

**Lo comprobado:**
- La constante `WORKFLOWS_HOSPEDADOS` está en `tests/Generador/CiDelNucleoTest.php:13` y le falta `headless-pgsql`. La línea que propone el plan es la actual más `'headless-pgsql'` entre `'generador'` y `'integracion-nucleo'`, en orden alfabético y sin otros cambios.
- `.github/workflows/` tiene 17 archivos. Con el cambio, los 15 hospedados más `desplegar` y `migrar` (los dos de la isla, `CiDelNucleoTest.php:69`) cubren todos, así que la aserción de `CiDelNucleoTest.php:74-75` pasa a verde.
- `headless-pgsql.yml:35-37` tiene un solo job, `tests-pgsql`, con `runs-on: ubuntu-24.04`, y el archivo no menciona `ubuntu-latest`. El nuevo caso del dataset (`:62-66`) pasa.
- El recorrido de `:350-353` revisa que ningún workflow hospedado contenga `--test-directory=packages/hefesto-php/tests`, y `headless-pgsql.yml` no lo contiene (`:101`). Las citas de línea del plan son correctas.
- El test de `timeout-minutes` (`:83-87`) usa su propia lista, no `WORKFLOWS_HOSPEDADOS`, así que el cambio no lo afecta.
- La semántica de `--rojo` que asume el plan es la de `verificar.sh:13,25`: sale 0 si el comando falló. El paso 1 ("sale 0 (Pest falla)") es correcto.
- El cambio no toca `app/`, workflows ni secretos, así que no hay riesgo de seguridad.

**Detalles que no bloquean:**
- En la Tarea final, la frase «si hay hallazgos nuevos, corregirlos» choca en teoría con «No tocar … ningún otro código» de Fuera de alcance. En la práctica no puede pasar: el diff solo agrega una cadena a un arreglo de un test.
- `pint --test` aparece como comprobación. La guía de Boost solo pide no usarlo para formatear, así que como verificación es válido.

CRITICA: SIN_OBJECIONES
