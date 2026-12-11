**Revisión ronda 3: `cms-webhook-dedup-contenido-r2`**

Desde `81cf327f` no hay código nuevo: `diff-incremental.patch` está vacío y `log.txt` no trae commits posteriores. En esta ronda solo se agregó evidencia a `verificacion.txt`, así que lo que reviso es si esa evidencia corrige los dos ítems de la revisión 2.

**Ítem 1 de la revisión 2 (faltaban los verdes de la Tarea 2): corregido.** Los 8 comandos de `plan.md:161-168` están registrados con `tarea=2` y salieron con exit 0. Usan las mismas cadenas que el plan; los números de línea de abajo son de `verificacion-recortada.txt`:

- **`cfd2-firma`** (línea 369): es exactamente la cadena del `--rojo` de la línea 99. Antes fallaban 4 tests; ahora corren los 10 de `FirmaVectoresTest`, incluidos los de `canonical_v2`/`sign_v2`, `verify_v2`, la ventana v1 por omisión, `config/headless.php` y la ventana mal configurada. Pest muestra los 10 con aviso («warnings») y ninguno falla; los mismos avisos ya salían en los verdes aprobados de la Tarea 5.
- **Grep de `ACCEPT_V1., true)` y `sha256=`** (línea 402): confirma que la ventana v1 queda abierta por omisión y que ningún otro test firma con `sha256=`. No lista archivos, así que no corresponde `bloqueo.md`.
- **Grep de `X-Hefesto-Signature` / `HTTP_X_HEFESTO_SIGNATURE`** (línea 404): tampoco lista archivos fuera de los dos esperados.
- **`cfd2-firma-develop`** (línea 406): cierra con la misma cadena el rojo conocido de la Tarea 1 (línea 19).
- **`cfd2-nucleo`** (línea 439): `CiDelNucleoTest` en verde.
- **`gateway-go`** (líneas 477 y 487): gofmt limpio, `go vet` y `go test -race` en verde, y la cuenta de exactamente 7 `--- PASS` con `pipefail`.
- **`cfd2-pint2`** (línea 489): Pint pasa sobre los PHP de la firma.

Todos estos verdes están registrados después de la Tarea final y no hay cambios de código entre medio. Por lo tanto sirven para el `HEAD` revisado, y lo que validó la ronda 2 (PHPStan, Pint, la lista de 21 archivos y los escáneres sin ALTO) sigue valiendo.

**Ítem 2 de la revisión 2 (`ci-github.sh` y `CASOS-OK`): sigue pendiente, pero no es del constructor.** Según `plan.md:327-345`, ese paso lo hace el arquitecto después del push, así que no bloquea esta ronda. Lo dejo dicho para que no se olvide: **los tests Feature del dedup (el 409, el 200 idempotente, la carrera, la fila antigua sin hash y el 429) todavía no han corrido en ninguna parte.** Hasta que el arquitecto registre en `verificacion.txt` las dos líneas de `plan.md:330` y `plan.md:340` con exit 0, el comportamiento del dedup no está probado. Si alguna sale distinta de 0, el plan pide `bloqueo.md` y un re-plan `-r3`.

**Seguridad y alcance:** no cambió nada desde la ronda 2. No hay inyección, IDOR, SSRF ni secretos nuevos, y no hay archivos fuera de alcance.

VEREDICTO: APROBADO
