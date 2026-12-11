Encontré dos problemas, así que no apruebo la entrega. Las Tareas 1 y 3 están bien: `adb` tiene tope y lo prueba un `adb` falso; el token se busca en `terreno.seguro` y un test lo ata a `TokenSeguro.java`; en `ci.yml` no se imprime nada sensible. La revisión anterior no dejó ítems pendientes, así que no hay ninguno [REPETIDO].

1. **`.github/workflows/ci.yml:1426-1445` — el paso «Guardar el logcat del emulador» no guarda nada, porque corre cuando el emulador ya está apagado.**
   - **Por qué:** corre después de los dos pasos que levantan el emulador, y los dos lo apagan al terminar:
     - `emulador-horneado.sh` hace `trap apagar EXIT` → `adb emu kill` (`tools/e2e-android/emulador-horneado.sh:35-40`).
     - `reactivecircus/android-emulator-runner` lo mata al acabar el `script` (el mismo comentario de `ci.yml:1343` lo menciona).
   - **Qué pasa entonces:** `adb logcat -d` queda en «waiting for device» hasta el `timeout 60`, gasta un minuto y deja un `logcat.txt` vacío. El comentario de `ci.yml:1417-1421` dice que cubre el caso del runner colgado, y es justo el caso en que menos sirve. El criterio de la Tarea 2 («guarde `adb logcat -d` en el artifact») se cumple en la letra, pero no en lo que hace.
   - **Corrección esperada:** volcar el logcat mientras el emulador sigue vivo.
     - En `tools/e2e-android/correr.sh`, justo después de `adb wait-for-device`, definir una función `volcar_logcat` con el mismo `{ timeout 60 adb logcat -d || true; } | node "$RAIZ/tools/e2e-android/redact-logcat.mjs" > "$RAIZ/e2e/test-results/logcat.txt" || rm -f …`.
     - Registrarla con `trap volcar_logcat EXIT INT TERM`, para que también corra si Playwright muere o el paso se cancela, y quitar el volcado suelto del final.
     - En `ci.yml`, borrar ese paso, o dejarlo solo para avisar si `e2e/test-results/logcat.txt` no existe, con un comentario que diga la verdad. En ese caso, sacar `${{ runner.temp }}/logcat.txt` del `path` del artefacto (`ci.yml:1458`).
     - Ajustar el candado de `e2e/tests/redaccion.vitest.ts:983-986`, que hoy exige que `ci.yml` mencione `redact-logcat.mjs`.

2. **`verificacion.txt` — falta correr la verificación de la Tarea 2 sobre el estado final.**
   - **Por qué:** el plan pide `npx playwright test -c playwright.android.config.ts --list`. La última vez que corrió fue a las 16:42 (bloque `tarea=final`, línea ~278). Después entraron `a815a9c6` (16:50) y `73ab9b24` (16:51), que cambian lo que cargan los dos specs de Android: `dispositivo.ts` y `servidor.ts` ahora importan el módulo CommonJS `./redaccion.js` desde TypeScript.
   - **Qué falta:** los bloques finales (líneas 2355-2369 y 2770-2784) solo corren `tsc`, Vitest y `actionlint`. `tsc` no prueba que el cargador de Playwright resuelva ese import.
   - **Corrección esperada:**
     - Registrar con `verificar.sh seg-1311-e2e-diagnostico final '<cmd>'`, sobre el HEAD final, `cd e2e && npx tsc --noEmit && npx playwright test -c playwright.android.config.ts --list && actionlint -ignore SC2012 ../.github/workflows/ci.yml`. La salida tiene que listar los 8 tests en los 2 archivos.
     - Después del arreglo del ítem 1, volver a correr `npx vitest run e2e/tests/`, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.

VEREDICTO: CAMBIOS
