# Crítica del plan `vault2fa-mvp-r2`

Contrasté las seis tareas con el código. La mayor parte del plan se sostiene:

- **Tarea 1:** `socket_de_ssh` está en `scripts/coolify-despliegue.sh:151-172`, la lectura del túnel en `:178-190` y `set -euo pipefail` en `:39`. Los cinco rojos fallan de verdad con la comparación por subcadena actual (`:155`, `:159`, `:164`). El `awk` propuesto compara `$4` con la columna de dirección local de `ss -ltnpH`. El mensaje que buscan las aserciones sale de `:209`.
- **Tarea 2:** las líneas `tests/test_ci.py:84-90`, `tests/test_despliegue.py:3,26-30` y `.github/workflows/desplegar.yml:20` coinciden con lo que dice el plan.
- **Tarea 3:** `catalogo.yaml:4-19` y `estado_coolify` en `:46` encajan con los regex. La inserción después de `docs/transformacion-hefesto.md:153` y antes de `:154` es correcta.
- **Tarea 4:** los textos «TLS sin verificar» y «verify-ca no se admite» existen en `ops/tls_destino.sh:168,181`. Cuento 3 + 4 = 7 `not ok`. `verificar.sh:175` corre `bash -c` sin `pipefail`, como el plan supone.
- **Tarea 5:** `api/privacidad/buscador.py:70` lee el global `TOPE_RESULTADOS`, así que el mutante de tope 50 da rojo. Los tests van de 83 a 91 (+7, +3, −2).
- **Tarea 6:** los ids `#file-list`, `#mount-status`, `#error` y `a.skip-link` existen en `ui/index.html:4,7,11`. `ui/app.js:20` exige el tipo JSON en la respuesta.

## Objeciones

1. **Tarea 1, paso 2: la frase «En el último» es ambigua.** El último test de la lista es `test_tunel_rechaza_pid_no_numerico`, no `test_tunel_acepta_listener_ssh_exacto`. Un implementador literal aplicaría `assertEqual(returncode, 0)` y `assertTrue(marca.exists())` al test de rechazo. Eso contradice sus propias aserciones y bloquea la tarea.
   **Corrección:** cambiar «En el último:» por «En `test_tunel_acepta_listener_ssh_exacto`:». Cambiar «En los cinco primeros» por la lista explícita de los cinco nombres. Escribir también `resultado.returncode` en vez de `returncode`.

2. **Tarea 6: con `full_page=False` la revisión visual no se puede hacer.** En escritorio (1280×800) el contenido ocupa aproximadamente lo siguiente (`ui/style.css:248-308`):
   - barra superior: 84 px
   - encabezado: unos 180 px
   - tarjetas: unos 150 px
   - privacidad con 5 filas: unos 230 px

   Con eso, la tabla `#file-list` y `#error` quedan por debajo de los 800 px, porque están dentro de `.files-panel` (`ui/index.html:9-11`). En móvil es peor: a 800 px o menos las tres tarjetas se apilan en una columna (`style.css:442`). El paso 4, que pide ver «la tabla con dos filas» y «el mensaje de error», no podría comprobarse en ninguna de las 8 capturas.
   **Corrección:** usar `page.screenshot(path=…, full_page=True)`. Así la comprobación de `IHDR` cambia a: ancho == ancho del viewport y alto ≥ alto del viewport. Sobra el comentario de que el foco tapa la cabecera, porque la captura sigue tomándose antes del `Tab`.

3. **Tarea 6, paso 1.1: no se espera a que cargue la privacidad.** `privacidad()` (`ui/app.js:203-227`) es una petición independiente de `load()` y `health()`. La captura puede salir con «Consultando la base legal del sistema…», y el paso 4 exige ver la base legal.
   **Corrección:**
   - En `datos`, agregar `page.wait_for_function("document.querySelectorAll('#privacidad-datos dt').length === 5")`.
   - En `sin-api`, agregar `page.wait_for_function("document.getElementById('privacidad-resumen').textContent === 'No se pudo consultar la base legal del sistema.'")`.
   - En `sin-api`, esperar además `document.getElementById('mount-status').textContent === 'Sin conexión'`. Si no, la captura puede salir con «Conectando…».

4. **Tarea 6: hay un defecto visual sin decisión.** `error()` asigna `className = 'error'` a `#error` (`ui/app.js:12`), pero la hoja solo estiliza `#message.error` (`ui/style.css:389`). El error de la serie `sin-api` saldrá como texto plano sin caja de peligro, y el arquitecto lo verá en la revisión del paso 4 sin saber qué hacer.
   **Corrección:** elegir una de dos.
   - Agregar en esta tarea `#error.error { margin: 0 25px 16px; padding: 12px 14px; background: var(--hf-danger-bg); color: var(--hf-danger-fg); border: 1px solid var(--hf-danger-border); border-radius: var(--hf-radius-sm); font-size: 12px; }`, con su ruta en el commit. Habría que confirmar que `tests/test_accesibilidad.py` sigue en verde.
   - O anotarlo explícitamente en `## Fuera de alcance` para que el paso 4 no lo rechace.

5. **Tarea 4, paso 3: `HEAD~1` depende de que no entre ningún commit en medio.** Si el paso 2 se repite (por ejemplo, un commit de corrección del bats), `HEAD~1` ya no tiene el bats viejo. En ese caso los dos «Contraste» pasarían igual o fallarían sin probar nada.
   **Corrección:** usar `git -C <wt> show "$(git -C <wt> log -1 --format=%H -- tests/tls_destino.bats)~1:tests/tls_destino.bats" > <tmp>/tests/tls_viejo.bats`, es decir, el padre del último commit que tocó el bats. Después verificar con `! grep -q 'TLS sin verificar' <tmp>/tests/tls_viejo.bats`.

CRITICA: OBJECIONES
