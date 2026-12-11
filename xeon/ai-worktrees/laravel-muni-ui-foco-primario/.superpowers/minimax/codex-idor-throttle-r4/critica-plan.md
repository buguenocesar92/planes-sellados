## Crítica del plan `codex-idor-throttle-r4`

Revisé el código contra lo que dice el plan:

- **`CreateSolicitud.php`:** `reservarIntento()` está en `:189-206` con `RateLimiter::increment` en `:194`, `decrement` en `:202` y la comparación `max($conteos) <= 5` en `:197`. `cerrarIntento()` en `:215-226` no hace `hit`. No queda ningún `tooManyAttempts` ni `RateLimiter::hit`.
- **`SolicitudResource.php:241`:** tiene `->preventFilePathTampering()`.
- **Tests:** `IntentosDeCredencialDelAltaTest.php` tiene 13 `it(` y no usa `->with(`. La prueba que debe fallar con el código viejo está en `:265`. En `PanelArcopTest.php` están `:797` (protección activada), `:801` (ruta escrita a mano) y `:816` (control). Los filtros del plan eligen exactamente los dos casos que deben fallar.
- **CI:** `.github/workflows/ci.yml:20,69,128` tiene los nombres «Pint + PHPStan + Pest», «Catálogo» y «Livewire 3». `ci-github.sh:213` imprime `valor\tnombre\turl`, así que el `grep -cE "^success[[:space:]]+(…)"` del plan funciona.
- **`verificar.sh`:** corre el comando con `bash -c` desde la raíz del repo (`:112`, `:175`). Con `--rojo` devuelve 0 si el comando falló (`:181-184`).

Quedó sin comprobar: los hashes de los commits, el conteo de líneas del CHANGELOG y el `--base` de los escáneres. Ni yo ni el agente que mandé teníamos shell.

### Objeciones

1. **El procedimiento de espera falla en la primera verificación (líneas 40-51).** Pide esperar «en llamadas separadas», pero usa variables de shell (`$pid`, `$antes`, `$D`, `$V`, `$S`). En la herramienta Bash del constructor solo se conserva el directorio de trabajo entre llamadas, no las variables. En la segunda llamada pasa esto:
   - `$pid` llega vacío, `kill -0` da error y el bucle termina al instante.
   - `[ "$ahora" -gt "" ]` da error, así que se escribe `bloqueo.md` y se corta la ejecución con `exit 1` aunque `verificar.sh` siga corriendo.
   - Además, ese `exit 1` cierra la shell del constructor.

   **Corrección:** guardar el estado en archivos fuera de `$D` y releerlos en cada llamada.
   - Al lanzar: `echo "$pid" > /tmp/r4-verificar.pid; echo "$antes" > /tmp/r4-verificar.antes`.
   - En cada espera: `S=…; D=…; V=$D/verificacion.txt; pid=$(cat /tmp/r4-verificar.pid); antes=$(cat /tmp/r4-verificar.antes); timeout 540 bash -c "while kill -0 $pid 2>/dev/null; do sleep 20; done"`.
   - Para comprobar el `fin`: cambiar `exit 1` por `false` y escribir en el plan: «si no hay `fin` nuevo, escribir `bloqueo.md` y no lanzar nada más».

2. **El patrón que detecta las pruebas que deben fallar es demasiado amplio (líneas 115 y 134).** `"Tests:.*2 failed"` también coincide con «12 failed» o «22 failed», y `"Tests:.*1 failed"` con «11 failed». Si el filtro de Pest se ampliara, la prueba aceptaría un fallo por otra causa.

   **Corrección:** usar `grep -qE "Tests:[[:space:]]+2 failed"` y `grep -qE "Tests:[[:space:]]+1 failed"`. Agregar además que en la salida aparezcan los nombres esperados:
   - Tarea 1: `grep -q "rutas manipuladas"` y `grep -q "escrita a mano"`.
   - Tarea 2: `grep -q "ya está contado"`.

3. **No dice qué hacer si un escáner sale con un código distinto de 0 y 1 (líneas 158-159).** El plan solo trata la salida 1. Una salida 2 (por ejemplo, un `--base` no reconocido o semgrep ausente) quedaría registrada con `exit=2` y el constructor no sabría si seguir.

   **Corrección:** «cualquier salida distinta de 0 de `red-team-fuzzer` o `universal-pattern-detector` → `bloqueo.md` con la salida y terminar».

4. **Riesgo de tomar un token equivocado en el paso 2 (línea 177).** `gh auth token --user muni-graneros` se corre con el entorno heredado. `ci-github.sh:98` quita a propósito `GH_TOKEN`, `GITHUB_TOKEN`, `GH_HOST` y los de enterprise antes de pedir el token; la línea 177 no lo hace.

   **Corrección:** `GH_TOKEN="$(env -u GH_TOKEN -u GITHUB_TOKEN -u GH_HOST -u GH_ENTERPRISE_TOKEN -u GITHUB_ENTERPRISE_TOKEN gh auth token --hostname github.com --user muni-graneros)" gh pr view 57 …`.

5. **`ci-github.sh` termina con salida 0 apenas los checks que ya ve están completos (`:225-230`).** Si en ese momento solo aparece un workflow (por ejemplo «Secretos (gitleaks)»), el `grep -c … -eq 3` falla y el constructor escribe `bloqueo.md` cuando en realidad faltaba esperar.

   **Corrección:** antes de llamar a `ci-github.sh`, comprobar con `gh pr checks 57 … --json name` (con el token del punto 4) que los tres nombres ya existen. Si no, esperar con la misma plantilla de espera y repetir. Agregar `--timeout 5400` explícito.

6. **El criterio de aceptación de CI no menciona «Secretos (gitleaks)».** Hoy `ci-github.sh` igual sale 1 si ese check falla, así que funciona, pero de forma implícita.

   **Corrección:** decirlo en el texto: «todos los checks verdes, incluido "Secretos (gitleaks)"». También puede agregarse `success[[:space:]]+Secretos \(gitleaks\)` al grep, con conteo 4.

7. **Hueco de seguridad dejado para otro slug (líneas 189-191), en zona sensible.** No hay prueba de una ruta manipulada cuando `solicitante = titular`, es decir, con el campo de la acreditación oculto. `rutaDeAcreditacion()` (`CreateSolicitud.php:141-146`) toma `$data['acreditacion_path']` sin mirar quién es el solicitante. Que el campo oculto no llegue a `$data` depende de que Filament no envíe al servidor los campos ocultos. Nadie lo ha probado. Con eso, la versión 0.24.1 podría publicarse diciendo «corrige la ruta manipulada del poder» con una vía sin probar.

   **Corrección:** no hace falta ampliar este slug, pero el plan debe dejarlo como condición antes de publicar. Concretamente: crear un slug `codex-idor-throttle-r5` que agregue esa prueba antes de etiquetar la 0.24.1, y defensa en profundidad en `rutaDeAcreditacion()`: devolver `null` cuando `Solicitante::from($data['solicitante'])` es el titular. Esto debe quedar escrito como bloqueante de la etiqueta, no como «deuda conocida».

8. **El CHANGELOG solo se verifica con `grep -q`, que pasa aunque las cadenas estén en otra sección (línea 150).**

   **Corrección:** verificar que estén dentro de `## [Sin publicar]` → `### Seguridad`. Por ejemplo: `awk '/^## \[Sin publicar\]/{s=1} s&&/^## \[0/{exit} s' CHANGELOG.md | awk '/^### Seguridad/{f=1;next} /^### /{f=0} f' | grep -q "preventFilePathTampering()"`, y lo mismo para `RateLimiter::increment`.

CRITICA: OBJECIONES
