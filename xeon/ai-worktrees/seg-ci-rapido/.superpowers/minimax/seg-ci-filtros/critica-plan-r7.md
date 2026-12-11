## Crítica del plan `seg-ci-filtros`

Contrasté el plan con `ci.yml`, `ReleaseSinRepetirLaSuiteTest.php`, `JobsLivianosEnGitHubTest.php` y los candados que recorren todos los jobs. Lo central está bien: los cuatro `if:` solo tienen que *contener* fragmentos (`ReleaseSinRepetirLaSuiteTest.php:158-160`), el `!cancelled()` hace que corran aunque `cambios` falle, `ci-listo` usa lista blanca y la regex de `cambios-terreno` (`ci.yml:1142`) no calza con los prefijos exentos. Quedan estas objeciones:

1. **La exención de Playwright (`e2e=false`) no tiene evidencia ni candado.**
   - El diagnóstico prueba que Pest no lee `vision/{app,tests}` ni `transcriptor/{app,tests}`. Para la lista de exentos de `e2e` (`tests/Unit/`, `tests/Feature/`, `android/`, `tools/e2e-android/`, `deploy/`, `.githooks/`, `.github/workflows/`) no dice nada.
   - El job `e2e` corre `npm run build`, `app:build`, `app:build:espejo` y `test:bundle` (`ci.yml:736-809`). Las specs del bundle (`e2e/playwright.bundle.config.ts:18`, p. ej. `terreno-servidor-fijado`) podrían leer `android/` o `tools/`. Si una lo hace, un PR que toca solo `android/…` salta Playwright y nadie se entera.
   - **Corrección:**
     - Agregar al diagnóstico la salida de `grep -rnE "android/|tools/e2e-android|deploy/|\.githooks|tests/(Unit|Feature)/" e2e/ resources/js resources/app-terreno vite*.config.* package.json --exclude-dir=node_modules`, con archivo:línea, o quitar del exento lo que aparezca.
     - Sumar un caso de estructura al test. Recorre `e2e/` (sin `node_modules`, `.auth`, `playwright-report`) y los `vite*.config.*`, y por cada prefijo exento de `e2e` exige que no aparezca como cadena.

2. **La lista cerrada de exentos de Pest no tiene candado contra deriva futura.**
   - Si mañana se agrega un test de Pest que lee `vision/app/…`, un PR que toque solo eso salta Pest sin aviso.
   - El grep del diagnóstico (`"vision/|transcriptor/"`) tampoco ve rutas armadas por partes (`'vision'.'/app'`, `base_path('vision')`).
   - **Corrección:** caso de estructura en `FiltrosPorRutaDelCiTest`. Recorre `tests/**/*.php` y `tests/js/**` (excluyendo el propio test) y falla si alguno contiene `vision/app`, `vision/tests`, `transcriptor/app`, `transcriptor/tests` o la regex `#['"]/?(vision|transcriptor)['"]#`. El mensaje del fallo tiene que decir que hay que sacar ese prefijo de `EXENTOS_DE_PEST`. «Sin grep dinámico» vale para el script, no para el candado.

3. **El `git` falso está ambiguo y puede dar verdes o rojos falsos con líneas en blanco.**
   - «imprime `$FAKE_CAMBIOS`» no dice si lleva salto final. Con `echo ""` el caso d (diff vacío) emite una línea vacía. Una línea vacía como ruta «no exenta» puede poner `pest=true` en el caso g.
   - **Corrección:** fijar el cuerpo del doble así: `[ "${FAKE_FALLA:-0}" = 1 ] && exit 1; [ -n "${FAKE_CAMBIOS:-}" ] && printf '%s\n' "$FAKE_CAMBIOS"; exit 0`. Exigir en el script que descarte líneas vacías antes de aplicar las reglas 2 a 4. Sumar un caso: `FAKE_CAMBIOS="vision/app/caras.py\n\n"` da f/f/t/f.

4. **Solo el caso s comprueba que el script no imprime rutas.**
   - **Corrección:** en todos los casos de PR (g a z), exigir que stdout+stderr no contenga ninguna de las rutas de `FAKE_CAMBIOS`. Aplicar el mismo `assertStringNotContains` sobre el archivo `GITHUB_OUTPUT` (debe tener exactamente las 4 líneas `clave=(true|false)` y nada más).

5. **El JSON de prueba de `ci-listo` no queda atado a los jobs reales.**
   - «todo success → 0 con `count($jobs)` líneas» no dice de dónde sale `$jobs`. Si es una lista escrita a mano, un job nuevo en `ci.yml` no cambia nada en el test.
   - **Corrección:** construir `$jobs` con `array_diff(array_keys(Yaml::parseFile(...)['jobs']), ['ci-listo'])`, con `outputs` vacíos salvo los de `cambios`, `ya-probado` y `cambios-terreno`.

6. **«Cualquier otro `skipped` → 1» no define el mensaje.** Todos los demás rechazos llevan `::error::<job> <result>`; este no.
   - **Corrección:** exigir `::error::<job> skipped` también ahí, y que el test lo compruebe en el caso «`redis-reinicio` skipped → 1».

7. **`jq` se exige en los casos que no lo usan.** El `->skip(...)` con `jq` se aplica también a los casos de `cambios-por-ruta.sh`, que no necesita `jq`. En un entorno sin `jq` se saltarían sin motivo.
   - **Corrección:** el skip por `jq` va solo en los casos de `ci-listo.sh`. Los de `cambios-por-ruta.sh` se saltan solo por `bash`.

8. **El checkout de los jobs nuevos no está fijado con precisión.** «checkout fijado por sha igual al existente» no menciona el comentario de versión. `AccionesDeTercerosFijadasTest.php:22-52` exige el SHA de 40 caracteres y el `# vX.Y`.
   - **Corrección:** escribir literal `uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` (`ci.yml:1110`) en `cambios` (con `fetch-depth: 0`) y en `ci-listo`.

9. **El plan contradice el flujo sobre quién commitea.**
   - «Fuera de alcance» dice que el constructor es Codex con `-s workspace-write` y no puede commitear. El flujo vigente (CLAUDE.md global) dice que construye MiniMax y que commitea por tarea con `git commit --only`. Un ejecutor literal no sabe cuál seguir.
   - **Corrección:** dejar una sola instrucción, coherente con el constructor que de verdad lanza `minimax-construye.sh`. Si es MiniMax: `git commit --only -- <rutas>` por tarea, mensaje en español, sin atribución a IA.

10. **No hay salida si falla un test de documentación distinto de `DocumentacionAlDiaTest`.**
    - El único archivo extra permitido es `README.md`, y solo si `DocumentacionAlDiaTest` cae por el conteo. Ese conteo tolera hasta 100 pruebas de diferencia (`DocumentacionAlDiaTest.php:154-174, 291-310`), así que casi seguro no cae.
    - Si otro test del comando de verificación exige que `docs/CI-RUNNERS-XEON.md` u otro doc nombre los jobs, el constructor queda bloqueado: no puede tocar el test ni el doc.
    - **Corrección:** permitir explícitamente `docs/CI-RUNNERS-XEON.md` si un test existente lo exige, o decir «si cae un test de documentación que no sea el conteo, detenerse y reportarlo».

11. **La demostración del salto queda fuera del criterio de aceptación.** La prueba del salto en un PR real (Verificación final) ocurre después del merge, que a su vez espera a la release #407. Ningún paso del plan verifica que en GitHub un job saltado por `cambios` aparezca como `skipping` y que «CI listo» pase.
    - **Corrección:** declararlo explícitamente como pendiente en el informe de cierre, con el comando exacto a correr (`gh pr checks <N> -R Graneros-Municipalidad/seguridad-graneros`). Agregar un caso de `ci-listo.sh` alimentado con un `toJSON(needs)` real copiado de una corrida (fixture estático), para que la forma del JSON (claves `result`/`outputs`) no sea supuesta.

CRITICA: OBJECIONES
