Revisé el commit 795572af contra el plan r2. El script `check-toolchain-pins.sh` cumple las reglas 1 a 7: comprueba si cada componente está presente, falla cerrado, entra en modo scaffold por las tres marcas o por `--scaffold`, ya no hace ruido de `sed` y su salida en verde lleva el formato pedido. Los conteos de los casos 2, 11 y 13 cuadran con las 9 comparaciones.

`verificacion.txt` coincide con el diff:
- el rojo da exit=1 con el check viejo;
- la batería, Pest, shellcheck, `pint --test` y los dos conteos en el scaffold dan exit=0;
- el final reemplaza actionlint por los pasos reales de la CI.

Pest muestra «3 warnings» en vez de «3 passed». Son los avisos del `.env` ausente que el plan ya declara (línea 9), y Pest sale con 0.

No encontré inyección, IDOR, SSRF ni secretos. El alcance se respeta: no se tocan `supply-chain.yml` ni `Exclusiones.php`.

Faltan tres criterios de aceptación en la batería:

1. **`tools/security/check-toolchain-pins.test.sh:209-212` (caso 9):** el plan pide «la copia completa sin `generador/` y sin `gateway-go/`, corrida con `--scaffold`». El test usa `copia_generado`, donde faltan los 8 componentes. El mensaje de `gateway-go` sale igual, así que el caso no demuestra que `--scaffold` falle por un solo componente ausente. **Corrección:** reemplazar `copia_generado` por `copia` y conservar `rm -rf "$tmp/repo/gateway-go"` y `esperar 1 'componente ausente en el scaffold: gateway-go' --scaffold`. Así `gateway-go` queda como el único componente ausente.

2. **`tools/security/check-toolchain-pins.test.sh:301-311` (caso 4, copia completa):** el plan dice: «El mismo caso se agrega sobre la copia completa». Sobre la copia completa solo se cambia la versión de wasm-bindgen en `build.sh` y en `integracion-nucleo.yml`. Nunca se cambia en `core-wasm.yml`, y el caso 7 borra la línea en vez de cambiar su versión. **Corrección:** junto a los casos originales, agregar `copia`, luego `sed -i -E 's/^( +run: cargo install --locked --version )[0-9.]+( wasm-bindgen-cli)$/\10.0.1\2/' "$tmp/repo/.github/workflows/core-wasm.yml"` y después `esperar 1 'wasm-bindgen:'`.

3. **`tools/security/check-toolchain-pins.test.sh:264` (caso 16):** el plan pide «Antes, `test -x tools/security/check-toolchain-pins.sh` en el repo real». La batería no lo comprueba: copia el script con `cp -a` y lo ejecuta, y si pierde el bit ejecutable el caso sale por un error genérico. Hoy solo lo comprueba la verificación manual, no un test que corra en la CI. **Corrección:** antes de `copia_generado` en el caso 16, agregar `[[ -x "$script" ]] || { printf 'FALLO: check-toolchain-pins.sh no es ejecutable en el repo\n' >&2; exit 1; }`.

VEREDICTO: CAMBIOS
