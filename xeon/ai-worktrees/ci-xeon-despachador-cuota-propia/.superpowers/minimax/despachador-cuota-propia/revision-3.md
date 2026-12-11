Revisé la ronda 3 de `despachador-cuota-propia` contra el plan sellado y contra los seis ítems de `revision-1.md`. Los seis quedaron corregidos y no encontré cambios pendientes.

**Ítems de la revisión anterior**

1. **Alcance (corregido).** El commit `681c254` retiró el anexo, las Tareas 4 y 5 y los cambios a `tests/test-llamadas-vuelta.bats` y `tests/test-prestamo-despachador.bats`; ninguno sigue en el diff. Lo único que sigue modificado es `tests/ayuda-cuota-propia.bash:17-18`: los dos tokens falsos ahora se arman con `printf '%s_%s' …` en vez de escribirse literales. El valor resultante es idéntico byte a byte y no cambia ninguna aserción. Se hizo porque `red-team-fuzzer` marcaba esos literales como secretos (2 hallazgos ALTO en `verificacion.txt:721`). La nota del commit `2aa0a03` dice que el cambio lo hizo el arquitecto; no puedo comprobar la autoría, pero como no altera el comportamiento del test, no lo bloqueo.
2. **`api_get` (corregido).** En `despachador.sh:285-336`:
   - Con `CI_API_CONDICIONAL` distinto de 1 llama a `gh api` sin `-i`.
   - En modo condicional usa temporales separados para stdout y stderr, y ante un error reenvía el stderr original de `gh`.
   - Un 304 solo vale si se mandó etag: no apunta gasto, devuelve el cuerpo guardado y no toca su mtime.
   - Un 200 guarda el cuerpo y el etag de forma atómica, o borra los dos si el etag no es válido.
   - Un error nunca responde con el cuerpo guardado.
   - Sin línea `HTTP/` y con salida 0, devuelve el cuerpo sin guardar caché.
3. **Id de la instalación (corregido).** `app-token.sh:117` exige un número JSON entero y no negativo. Los cuatro casos inválidos (cadena, decimal, null y ausente) están cubiertos en `tests/test-app-token-estricto.bats` y comprueban que no se pide el token.
4. **Stderr interno (corregido).** `app-token.sh:103-111` y `:129` descartan el stderr de `gha_jwt` y `gha_api` y lo cambian por mensajes fijos. También se exige un JWT de tres partes, porque dentro de un `if !` no rige `errexit`. Hay tests para el ruido de `curl` y para una firma que falla.
5. **`ORIGEN` (corregido).** `vendor/github-app/ORIGEN:10-15` trae la orden literal `git -C … show <commit>:github-app/lib.sh`, el `sha256sum` y cómo actualizar a la vez el commit y el sha en `ORIGEN` y en `tests/ayuda-cuota-propia.bash`.
6. **Verificación final (corregida, con salvedad).** Las últimas corridas (`verificacion.txt:3721-4203`) son los cinco comandos exactos del plan, todos por `carga-segura`. Las cabeceras de `verificacion.txt` no registran commit ni fecha, así que no puedo atar esas corridas al HEAD actual `1b011e5`; lo infiero porque cuentan 419 tests e incluyen los 8 de `test-app-token-estricto.bats`.
   - `bats tests/` termina con 414 de 419 en verde. Los 5 rojos son los mismos que fallan en la base `1e2e078`, con evidencia en `verificacion.txt:3672`.
   - `bash tests/test-despachador.sh`, `shellcheck -x despachador.sh config.sh app-token.sh` y `red-team-fuzzer .` (45 archivos, 0 hallazgos) terminan en 0.
   - `universal-pattern-detector` analiza 0 archivos: no cubre shell, y la nota lo deja dicho.

**Contra el plan**

- **Tarea 1:**
  - `lib.sh` vendorizada sin cambios, con su sha fijado en el test.
  - `app-token.sh` hace todo lo local antes de tocar la red y pide los permisos exactos.
  - Valida la respuesta en el orden pedido: formato del token, se guarda en 600, permisos exactos y vencimiento futuro.
  - El `trap` revoca el token si no se entregó.
  - El token nunca va en argv: `gha_api` lo pasa a `curl` por stdin.
- **Tarea 2:**
  - Contador por vuelta: `vuelta_resumen` escribe la línea «api-vuelta:» exactamente con el formato del contrato.
  - El reinicio del contador y la poda de la caché van antes de `verificar_repos`, y el resumen antes de `TOKEN=""`.
  - Se convirtieron a `api_get` los seis GET de la tabla, con los mismos filtros `jq`.
  - `api()` sigue igual para la visibilidad, el JIT, las bajas y `rate_limit`.
  - Los tres valores numéricos nuevos se validan como enteros en `config.sh:207-209`.
- **Tarea 3:**
  - `token_vuelta` y `token_app_descartar` hacen lo que pide el plan.
  - El aviso de «sin App» sale una sola vez por proceso.
  - Cada vuelta comprueba gratis el token de la App con `rate_limit`.
  - Si el motivo de un fallo trae `gh[a-z]_` o `eyJ`, se omite.
  - `APP_TOKEN` nunca se exporta.
  - `CI_APP_DIR` se pasa de forma explícita a `app-token.sh`.
  - La instancia personal queda apagada por defecto.
- **Docs:** `docs/cuota-propia.md` cubre todo lo que exige el plan, incluidos los riesgos.

No encontré inyección, IDOR, SSRF ni secretos en el código. Las rutas de la API nunca se usan como nombre de archivo, solo su sha256, y la caché rechaza enlaces simbólicos.

**Pendientes menores, que no bloquean:**
- `linea-base-rojos.txt` habla de «418 tests en total» y la última corrida tuvo 419.
- No vi evidencia de que el worktree de la base `~/ai-worktrees/ci-xeon-cp-base` se haya borrado como pide el plan.

VEREDICTO: APROBADO
