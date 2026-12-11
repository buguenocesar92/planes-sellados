**Revisión ronda 3 de `github-app-tokens`: apruebo.** Los nueve ítems de la ronda 2 quedaron corregidos y no encontré problemas nuevos. Revisé el código y los tests; no ejecuté nada.

**Ítems de la ronda 2**
1. **Token manipulado:** `github-app/lib.sh:248` valida el formato del token antes de guardarlo y `lib.sh:193` rechaza cualquier credencial con caracteres fuera de `^[A-Za-z0-9._-]+$`. El test 28 de `token.bats` usa un token con comilla y salto de línea y comprueba que no hay `DELETE`, ni `GET /repos`, ni la cabecera inyectada. En la corrida en rojo el test 28 falló justo en el `DELETE`, así que detecta el fallo anterior.
2. **App compartida, fallo cerrado:** `gha_no_compartida` (`lib.sh:106-133`) valida la otra entidad con `gha_seguro`, `gha_client_id` y `gha_clave`. Los tests 29 a 32 cubren permisos 755, clave como enlace, `client-id` inválido y una clave que no es clave.
3. **Estado de `gh auth token`:** `instalar-gh-app-secretos:66-73` guarda el código de salida y exige que sea 0 y que la salida no esté vacía. El test 23 cubre el caso de salida presente con código distinto de cero.
4. **Salida de `gh secret list`:** `instalar-gh-app-secretos:95-100` valida con `jq -e` que sea un arreglo de objetos con `name` textual, y si no, aborta antes de escribir. Los tests 24 (salida truncada) y 25 (esquema equivocado) lo cubren.
5. **Destino de `--composer-auth`:** `gh-app-token:85-92` rechaza un directorio o un enlace antes de llamar a la API, `:136` usa `mv -T --` y `:141` comprueba que el resultado sea un archivo regular. Tests 33 y 34.
6. **Ejemplo de `COMPOSER_AUTH`:** `PASOS-CESAR.md:137` ahora pasa el JSON (`COMPOSER_AUTH="$(cat …)"`). Lo comprueba `pasos.bats` test 6.
7. **Retirada del secreto:** `PASOS-CESAR.md:235-241` pide el token con `env -u GH_TOKEN -u GITHUB_TOKEN`, comprueba el estado con `|| exit 1` y cubre las dos entidades. Test 7.
8. **Respaldo al PAT:** `PASOS-CESAR.md:29-32`, `:197-203` y `:290-292` ahora dicen que el PAT solo se usa si el paso de la App se omite, y que si ese paso falla el job se detiene. Test 8.
9. **`reporte.md`:** el commit f477c30 lo sacó del cambio; ya no está versionado y no aparece en `archivos.txt`.

**Verificaciones en `verificacion.txt`**
- Cada corrección tiene su corrida en rojo con los tests nuevos fallando y después la corrida en verde.
- La corrida final dio 135 tests en verde con salida 0: shellcheck limpio, ninguna clave PEM en archivos versionados y los dos escáneres sin hallazgos.
- Las tareas 3 y 4 (pilotos) también siguen en verde.
- Contrasté esa salida con el código y los tests y coinciden. Los stubs implementan las variables nuevas que usan los tests y `ayudante.bash` las limpia en cada test.

**Desviaciones del plan, sin bloqueo**
- `tests/ayudante.bash` y los stubs tienen añadidos respecto del contenido exacto del plan. Son necesarios para los tests que pidió la ronda 2.
- `gha_no_compartida` ahora falla si existe el directorio de la otra entidad aunque esté incompleto. El plan dejaba pasar ese caso; la ronda 2 pidió fallar cerrado.

**Detalle menor:** el `|| exit 1` de `PASOS-CESAR.md:235-236` cierra la terminal si se pega en una sesión interactiva. No bloquea.

VEREDICTO: APROBADO
