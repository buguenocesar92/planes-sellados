Revisé el plan contra el código. Las referencias son correctas: `criticos.sh:46-54, 422-424, 467-474, 579-614, 657-662`, `proveedores.sh:219-224, 333-343, 447`, `claude-arquitecto.sh:25`, `critico-gemini-copia.bats:13-70, 52-53, 64, 184-198` y `aislar.bash:16-24`. El diseño general es sólido. Antes de sellar hay que corregir estas objeciones:

1. **Instrucciones contradictorias para el mock de gt12.** En `plan.md:151-163` el mock de `python3` usa un heredoc sin comillas con `$REAL_PY` expandido. En `plan.md:208` se dice que «gt12 y gt15 usan esta misma forma (heredoc con comillas más `printf %q`)». Un implementador que sigue el texto al pie de la letra no sabe cuál aplicar.
   **Corrección:** dejar una sola forma, la de gt23 (`printf 'REAL_PY=%q'` más el heredoc `<<'EOF'`), y reescribir el bloque de gt12 con ella. La rama `*devolver-token*)` hace el `flock -n …` sin `exec`, y gt15 usa `exit 1 ;;`.

2. **gt27 no prueba el tope de `dst`.** El texto dice «la copia tiene un JSON válido». Si la acción no hace nada, la copia sigue siendo el original de 70 000 bytes: el paso 2 la rechaza y el paso 6 nunca se ejecuta. El test pasaría aunque faltara el tope de `dst`.
   **Corrección:** el original es `{"t":"<70000 a>"}`, generado con el mismo `python3 -c` de gt10. La acción escribe `{"t":"n"}` en la copia, con las mismas claves para que el paso 8 no la rechace por otra causa. Se exige que el original no cambie (comparar con `cmp` contra una copia guardada antes de `run`) y que el log no tenga `token-devuelto` ni `token-cambio-externo`.

3. **gt26 es frágil y el paso 9 cita mal los tests.**
   - El parche de `os.fsync` vuelve a escribir `dst` en *cada* llamada. Si el implementador agrega, con razón, un `os.fsync(dd)` del directorio después del `rename`, el parche pisa el token ya devuelto y gt26 falla aunque el código esté bien.
   - En `plan.md:95` dice «gt23 y gt26 lo interceptan» sobre `os.rename`, pero gt26 intercepta `fsync`.

   **Corrección:**
   - El parche dispara una sola vez: `_n=[0]` y `if not _n[0]: _n[0]=1; open(...)…`.
   - El paso 9 exige `import os` y llamadas por atributo (`os.rename`, `os.fsync`), nunca `from os import …`, porque si no los parches no aplican.
   - La frase pasa a decir «gt23 intercepta `os.rename`».

4. **El valor de `ARQ_GEMINI_TOKEN_RECUPERAR` no está acotado.** Bash pasa el valor crudo (`${ARQ_GEMINI_TOKEN_RECUPERAR:-0}`), pero el plan dice «con valor `1` o `0`» sin decir qué hace Python con otro valor.
   **Corrección:** en el paso 8, la recuperación ocurre solo si `sys.argv[5] == "1"`, y cualquier otro valor equivale a `0`. Agregar el test gt29: como gt6, pero con `ARQ_GEMINI_TOKEN_RECUPERAR=si`. El original sigue ausente y no hay `token-devuelto`.

5. **El paso 8 usa `nuevo` sin definirlo.**
   **Corrección:** en el paso 3, `nuevo = json.loads(datos)` y se exige `isinstance(nuevo, dict)`. El paso 8 compara `set(nuevo) != set(d)`.

6. **Todos los rechazos son silenciosos y no hay cómo verificar el arreglo después de instalarlo.** El plan asume el formato del token sin haberlo visto (`plan.md:26-29`) y deja la comprobación a «Brain lo verifica después de instalar». Pero el código 10 no registra nada, así que un rechazo por formato no se distingue de «no hubo rotación». Lo mismo pasa si `~/.gemini` es un enlace simbólico: `criticos.sh:484` lo acepta con `-d`, pero el `O_NOFOLLOW` del paso 5 lo rechaza siempre. En ese caso el arreglo nunca hace nada y nadie se entera.
   **Corrección:**
   - Python sale con 12 cuando el token cambió (ya pasó el paso 4) y aun así se rechaza en los pasos 5, 6, 8 o 9.
   - Bash registra `_critico_registrar gemini token-rechazado`, sin contenido.
   - Se agregan `token-rechazado` en gt2, gt3, gt4, gt10, gt20 y gt28, y la ausencia de `token-rechazado` en gt8 y gt13.

7. **En el estado actual de César, el arreglo no recupera nada por sí solo.** El propio diagnóstico (`plan.md:27`) dice que hoy el token original no existe. Sin `ARQ_GEMINI_TOKEN_RECUPERAR=1`, el paso 8 sale 10 y agy sigue sin sesión.
   **Corrección:** agregar una sección «Puesta en marcha». Indica que, tras instalar, se hace un login interactivo de agy, o una crítica con `ARQ_GEMINI_TOKEN_RECUPERAR=1` que corre la persona y no el constructor. Después se comprueba con `log | grep token-` que hubo `token-devuelto` o `token-rechazado`.

8. **No se verifica la reescritura de los comentarios.** `plan.md:101` ordena reescribir `criticos.sh:422-423` y `:467-470`, pero ningún criterio la comprueba.
   **Corrección:** agregar al gt5, o a un gt30, `! grep -q 'NUNCA vuelve a ~/.gemini' "$BATS_TEST_DIRNAME/../scripts/criticos.sh"` y `! grep -q "lo que agy escriba ahí no vuelve" …`, más un `grep -q '_critico_devolver_token'` en esos comentarios.

9. **El lugar donde se calcula la huella es ambiguo.** «Después del `chmod 600` (línea 605)» puede leerse como dentro del `if !` o después del bloque.
   **Corrección:** la línea de `token_orig` va dentro del `for`, justo después del `fi` de la línea 612 y antes de `copiados=$((copiados + 1))` en la línea 613.

10. **No se prueba la rama `desconocido` ni la validación del paso 1.**
    **Corrección:** agregar el test gt31, que invoca solo el script Python con `bash -c 'source …/criticos.sh; python3 -I -c "$CRITICO_PY_DEVOLVER" devolver-token "$priv" "$G" desconocido 1'` sobre directorios preparados con un token nuevo válido. Se exige salida 10 y que el destino no cambie. Repetir con `token_orig=ZZ` y con 5 argumentos en vez de 6.

CRITICA: OBJECIONES
