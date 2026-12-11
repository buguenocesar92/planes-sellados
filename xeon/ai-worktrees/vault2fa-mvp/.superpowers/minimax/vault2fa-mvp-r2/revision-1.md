Las siete objeciones de la ronda 1 quedaron corregidas según el plan r2 y no encuentro cambios pendientes.

**Tarea 1 (túnel SSH, seguridad):**
- `scripts/coolify-despliegue.sh:155-160` es exactamente el `awk` del plan: compara la dirección local exacta, exige que el primer proceso del socket sea `ssh` y que el pid sea el del proceso ssh. La entrada llega con here-string, sin tubería.
- La línea `local` conserva `pid_esperado`, así el script no muere por variable sin definir.
- La validación de `COOLIFY_SSH_PID` está en `:179-185`, antes de usarlo en `:203`, y el comentario del canónico se agregó en `:39-42`.
- Los siete tests coinciden con el plan, y `_ss_falso` escribe la línea con `write_text` y la imprime con `cat`, sin pasar por `echo`.
- Los cinco rojos fallan por la razón esperada (salida 0 con el código viejo). En verde: 20 tests, `shellcheck` sin avisos y el `grep` no encuentra ninguna comparación por subcadena.

**Tarea 2:**
- El comentario de `desplegar.yml:20` ya no nombra la cuenta personal.
- Los dos tests miran el texto completo del workflow y el docstring se ajustó.
- Hay rojo de verdad (2 FAIL) y después verde, y los dos `grep` pasan.

**Tarea 3:**
- `CATALOGO.md` trae los seis campos sin ninguna URL.
- El test compara los seis campos con `catalogo.yaml` (Código, Nombre, Propósito, Stack, Estado con los dos valores y Recipe completo) leyéndolo sin PyYAML.
- La línea `REVISION_ENV_RCLONE` quedó insertada justo después de «exige re-consentir».
- Hay rojo de los 3 tests y después verde.

**Tarea 4:**
- El bats exige que existan `GUARD` y `PREFLIGHT` y los mensajes concretos.
- Rojo (a), sin el guard: fallan los 7 tests que el plan nombra, mientras el bats viejo pasaba «el destino remoto sin verificar se rechaza» con salida 127.
- Rojo (b), con un guard que sale 1 sin dar motivo: el bats nuevo da `not ok 3` y el viejo `ok 3`.
- La salida del rojo (b) está cortada porque `grep -q` corta el `tee`; el `grep` salió 0, así que cuenta como evidencia válida.

**Tarea 5:**
- Los nombres de los tests son los del plan.
- Rojo con un buscador que devuelve vacío (`[] is not true`) y con el tope en 50 (`50 != 20`).
- El commit extra `454e7fe` (`with e:` en el helper de `tests/test_privacidad.py`) no estaba en el plan, pero es la misma ruta de la Tarea 5. Cierra el `HTTPError` para que su ResourceWarning no parta la línea del test, sin debilitar ninguna aserción, y era necesario porque la verificación del plan salió 1 por ese motivo antes del arreglo. Lo acepto.

**Tarea 6:**
- `tests/visual/capturas.py` cumple la especificación: servidor propio en 127.0.0.1 con puerto libre, `do_GET` y los métodos que no son GET sobrescritos, `Content-Type` JSON, espera explícita del estado, captura antes del `Tab`, comprobación del skip-link y de la cabecera PNG.
- Se generaron 8 capturas. Miré 4 de ellas, una por cada combinación de modo y esquema (las otras 4 no las abrí; el propio script comprobó el estado esperado en las 8):
  - En `datos` se ven las 2 filas, «Conectado» y la base legal.
  - En `sin-api` se lee «API no disponible en la captura».
- Que el error salga sin estilo está declarado fuera de alcance.
- La línea `docs/transformacion-hefesto.md:137` quedó actualizada.

**Tarea final:**
- «Ran 91 tests» coincide con el número exacto que fija el plan.
- `bats` pasa 15/15. `lint:shell`, `check-secrets` y `gitleaks` pasan, este último sin fugas.
- `red-team-fuzzer` no encontró nada alto ni medio. `universal-pattern-detector` solo dio 2 avisos BAJO en `api/server.py`, que este cambio no toca.
- El working tree está limpio.

**Seguridad:** no hay secretos en el código; los tests usan `TOKEN_FALSO` y valores sintéticos. El cliente no elige el destino y el servidor de capturas es solo local.

No pude confirmar que se borrara el worktree temporal `.tmp-vault2fa-rojo` (paso 6 de la Tarea 4), porque está fuera de las rutas que tengo permitido leer. No afecta al diff.

VEREDICTO: APROBADO
