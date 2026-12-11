La revisión del plan contra `criticos.sh`, `critico-gemini-copia.bats` y `aislar.bash` está terminada. Las citas de líneas del diagnóstico y de los anclajes de inserción coinciden con el código: `criticos.sh:46-54`, `474`, `579-614`, `657-662`, `422-424` y `467-470`, y `critico-gemini-copia.bats:13-70`, `52-53` y `184-198`. Los problemas están en las secciones «Por qué r2» y «R2–R5», que contradicen el cuerpo del plan sin reescribirlo.

## Objeciones

1. **R4 deja en rojo, para siempre, los tests que piden `token-devuelto`.** R4 exige que el original traiga un `id_token` JWT con `sub` («si no → 12»). Pero el `setup()` deja el original en `x` (`critico-gemini-copia.bats:22`), y gt1, gt5, gt7, gt11, gt12, gt14, gt16 y gt25 esperan `token-devuelto` con originales `x`, `[1]` o `\xff`. Ninguno de esos tests puede pasar con R4.
   - **Corrección:** reescribir esos tests en el plan con un original concreto (`{"access_token":…,"refresh_token":…,"id_token":"<JWT de prueba con sub/email/aud>","client_id":…}`), el contenido exacto que escribe la acción y la costura de tokeninfo de cada uno. No basta con poner «prevalecen sobre el texto anterior».

2. **R4 y el modo recuperación son incompatibles.** R4 dice que «`ARQ_GEMINI_TOKEN_RECUPERAR=1` también pasa por esto», pero en recuperación `dst` no existe y no hay ningún `id_token` original contra el cual comparar. El resultado es 12 siempre. Por eso gt6 y gt24 no pueden pasar, y el segundo camino de «Puesta en marcha» (líneas 253-255) no funciona.
   - **Corrección:** decidir de forma explícita una de dos cosas:
     - eliminar la recuperación (quitar gt6, gt24 y gt29, y el párrafo de puesta en marcha);
     - o definir contra qué se valida (por ejemplo, un `sub` esperado en una variable) y escribir sus tests.

3. **gt32 a gt48 solo se nombran.** R2–R5 enumeran «Tests gt32», «gt33–gt36», «gt37–gt42» y «gt43–gt48», pero no dicen qué fixture usa cada uno, qué acción hace ni qué se aserta. Un implementador sin criterio propio no puede escribirlos, y el revisor no tiene contra qué verificarlos.
   - **Corrección:** escribir cada uno con el mismo detalle que gt1 a gt31: original, acción, contenido de la costura, código de salida y líneas de `log`.

4. **No se dice dónde van R3, R4 y R5 dentro del algoritmo de 9 pasos.** No está claro si van antes o después del paso 7 (cambio externo) ni del paso 9 (comprobación final).
   - **Por qué importa:** si van antes del paso 7, gt14 y gt26 (que esperan `token-cambio-externo`) salen 12 por falta de `id_token`. gt23 pasa aunque el `finally` no exista, porque se rechaza antes de crear el `tmp`.
   - **Corrección:** numerar los pasos de nuevo con R3, R4 y R5 incluidos (propongo 8a, 8b y 8c, después del 7 y antes del 9) y declarar que la red se usa solo con el candado tomado.

5. **El código de salida del paso 8 se contradice.** El paso 8 dice «sin esa variable, sale 10 en silencio» (línea 90), y la regla de códigos de la línea 59 dice que los rechazos después del paso 4 son 12. Las líneas 237 y 239 lo agravan: gt28 exige `token-rechazado` (12) y gt29 no dice cuál espera.
   - **Corrección:** fijar 12 para el rechazo por falta de recuperación y añadir a gt29 `log | grep -q token-rechazado`.

6. **Quedan otros códigos contradictorios.** El paso 6 dice «sale 10», pero R2 exige `token-rechazado` en gt9, gt18 y gt27. El paso 2 dice «sale 10», pero gt3 y gt4 exigen `token-rechazado`.
   - **Corrección:** reescribir los pasos 1 a 9 con el código final de cada rama, en lugar de dejar parches que «prevalecen» al final.

7. **Los tests harían llamadas reales a la red.** Fuera de gt41, ningún test fija `ARQ_GEMINI_TOKENINFO_RESPUESTA_TEST` ni `ARQ_GEMINI_TOKEN_RESPUESTA_TEST`. Según R4 y R5, sin costura el host hace un POST real a `oauth2.googleapis.com`. Las suites dependerían de la red y enviarían tokens de prueba a Google.
   - **Corrección:** exigir que todos los tests que llegan a R4 o R5 fijen la costura, o que `setup()` defina un mock que haga fallar la red. Añadir un test que confirme que sin costura y sin red el resultado es 12 sin colgarse (el timeout de 10 s se mide).

8. **Riesgo de exfiltración por proxy.** `python3 -I` no ignora `HTTPS_PROXY`, `https_proxy` ni `ALL_PROXY`. Si `urllib` se usa sin más, el `access_token`, el `refresh_token` y el `client_secret` pasan por el proxy que diga el entorno. Además, «sin redirecciones» no es el comportamiento por defecto de `urllib`.
   - **Corrección:**
     - especificar `urllib.request.build_opener(urllib.request.ProxyHandler({}), <HTTPRedirectHandler que lanza error>, HTTPSHandler(context=ssl.create_default_context()))`;
     - usar la URL literal y verificar el certificado;
     - añadir un test con `HTTPS_PROXY=http://127.0.0.1:1` y la costura ausente dentro de `bwrap --unshare-net`, que debe dar 12 sin intentar conectar al proxy.

9. **La validación de las costuras no está definida.** «La ruta resuelta está dentro de `BATS_TEST_TMPDIR`» no se puede implementar sin ambigüedad: no dice si se usa `realpath` ni cómo se trata un enlace. Además, que exista `BATS_TEST_TMPDIR` en el entorno de producción no es una garantía real, porque cualquiera puede exportarla.
   - **Corrección:**
     - especificar `os.path.realpath(ruta)`, luego `os.path.commonpath([real, os.path.realpath(BATS_TEST_TMPDIR)]) == realpath(BATS_TEST_TMPDIR)` y apertura con `O_NOFOLLOW`;
     - reconocer en el plan que es una costura de prueba alcanzable desde el entorno del usuario;
     - confirmar con un test que `_entorno_agy` no pasa esas variables al sandbox.

10. **No queda claro quién construye ni qué se verifica en rojo.** La línea 278 dice que los commits b0c0e45 y 0ced77a…5d8bcb7 «se traen con fast-forward después de sellar», pero no dice quién lo hace ni si el constructor escribe código o solo integra commits ya hechos. Si se integran ya hechos, el `--rojo` de la línea 230 no se corre sobre b0c0e45, y la evidencia nueva que exige `verificar.sh` sería falsa.
    - **Corrección:** indicar de forma explícita una de dos cosas:
      - el constructor escribe desde 743259e siguiendo este plan, sin traer esos commits;
      - o los pasos exactos (`git merge --ff-only b0c0e45`, luego `verificar.sh … --rojo`, luego `git merge --ff-only 5d8bcb7`, luego la verificación en verde).
    - No pude comprobar que esos SHA existan, porque no tengo `git`.

11. **«Fuera de alcance» contradice a R5.** La línea 271 dice que en `aislar.bash` solo se agrega `ARQ_GEMINI_TOKEN_RECUPERAR` al `unset`, y R5 agrega también las dos costuras.
    - **Corrección:** listar las tres variables en «Fuera de alcance».

12. **R5 no especifica las dos llamadas a la red.** Falta el cuerpo exacto del POST a `/token` (`grant_type=refresh_token`, `refresh_token`, `client_id`, `client_secret`), cómo se calcula `expiry` (formato RFC3339 o epoch según la clave original) y qué se hace si la respuesta trae `id_token`. También falta decir qué se escribe cuando el `refresh_token` **no** cambió pero el `access_token` sí: según R4, se escribe el JSON de agy tal cual.
    - **Corrección:** definir el JSON resultante campo por campo en ambos casos y probar los dos.

13. **gt8 solo se comprueba con una mutación a mano.** Su versión mutada («el revisor quita el paso 4») no deja evidencia en `verificacion.txt`. Con R3 y R4, un token idéntico al original además se rechaza más adelante, así que gt8 también pasaría sin el paso 4.
    - **Corrección:** además del inodo, exigir en gt8 `! log | grep -q token-rechazado`, que ya está en la línea 236 y es lo que sí distingue la mutación. Agregar el comando de mutación como `verificar.sh … --rojo` con un parche temporal, o eliminar esa afirmación.

14. **La línea 289 deja sin comprobar el supuesto del que depende todo.** Si el token real no trae `id_token` ni `client_id`, el arreglo rechaza siempre, y nadie verificó el formato porque hoy el archivo no existe (líneas 26-29). El arreglo podría no resolver nunca el problema de César.
    - **Corrección:** como requisito previo antes de construir, hacer que César inicie sesión en agy y listar solo los **nombres** de las claves (`python3 -c 'import json,sys;print(sorted(json.load(open(sys.argv[1]))))' …`, sin valores). Después, ajustar R3 a R5 a las claves reales.

CRITICA: OBJECIONES
