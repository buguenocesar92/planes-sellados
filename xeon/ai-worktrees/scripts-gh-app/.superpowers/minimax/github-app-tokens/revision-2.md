1. [REPETIDO] `github-app/lib.sh:178-191,230-235`: se persiste y usa para revocar el token antes de validar su formato; un valor manipulado puede inyectar configuración en `curl -K -`. Validar el token antes de escribirlo, restringir `gha_api` a credenciales `^[A-Za-z0-9._-]+$` y añadir un test que confirme que una respuesta malformada no provoca `DELETE` ni otra transferencia.

2. [REPETIDO] `github-app/lib.sh:103-126`: `gha_no_compartida` sigue leyendo la otra entidad con `head`/`openssl` y descartando errores. Debe validar su directorio, `client-id` y clave mediante `gha_seguro`, `gha_client_id` y `gha_clave`, fallando cerrado. Añadir casos con permisos inseguros, enlaces y contenido inválido.

3. [REPETIDO] `github-app/instalar-gh-app-secretos:64-69`: `|| true` aún descarta el estado de `gh auth token`; texto emitido antes de un fallo se acepta como token. Capturar y comprobar el estado real, además de exigir salida no vacía, y probar “salida presente + exit distinto de cero”.

4. [REPETIDO] `github-app/instalar-gh-app-secretos:83-87`: JSON inválido o con esquema incorrecto de `gh secret list` todavía se interpreta como ausencia del secreto. Validar primero con `jq -e` que sea un arreglo de objetos con `name` textual; cualquier error debe abortar antes de escribir. Añadir el test con salida truncada o malformada.

5. [REPETIDO] `github-app/gh-app-token:77-87,117-131`: un destino de `--composer-auth` que ya sea directorio sigue haciendo que `mv -f` escriba dentro de él y anuncie falsamente la ruta solicitada. Rechazarlo antes de llamar a la API, usar `mv -T --` y comprobar que la ruta exacta resultante sea un archivo regular. Añadir el test correspondiente.

6. [REPETIDO] `docs/github-app/PASOS-CESAR.md:135-136`: el ejemplo sigue pasando a `COMPOSER_AUTH` una ruta, cuando Composer espera el JSON. Debe usar, por ejemplo, `COMPOSER_AUTH="$(cat /tmp/composer-auth.json)" composer install`, y `github-app/tests/pasos.bats` debe comprobar esa forma.

7. [REPETIDO] `docs/github-app/PASOS-CESAR.md:221-226`: la retirada del secreto aún obtiene el token sin eliminar `GH_TOKEN` y `GITHUB_TOKEN`, y solo muestra la entidad municipal. Obtenerlo con ambas variables removidas, comprobar el estado antes de ejecutar `gh secret delete` y documentar el procedimiento para ambas entidades; cubrirlo en `pasos.bats`.

8. [REPETIDO] `docs/github-app/PASOS-CESAR.md:191-194,273-275`: todavía afirma que una App no instalada o una action bloqueada cae al PAT. Si el paso de la action se ejecuta y falla, el job se detiene. Corregir el texto: el respaldo solo se usa cuando el paso se omite porque faltan los secretos.

9. `.superpowers/minimax/github-app-tokens/reporte.md:1-50`: este reporte está versionado aunque no figura entre los archivos del plan ni forma parte del producto solicitado. Retirarlo del cambio; si se necesita como artefacto de construcción, mantenerlo fuera del commit de implementación.

VEREDICTO: CAMBIOS
1. [REPETIDO] `github-app/lib.sh:178-191,230-235`: se persiste y usa para revocar el token antes de validar su formato; un valor manipulado puede inyectar configuración en `curl -K -`. Validar el token antes de escribirlo, restringir `gha_api` a credenciales `^[A-Za-z0-9._-]+$` y añadir un test que confirme que una respuesta malformada no provoca `DELETE` ni otra transferencia.

2. [REPETIDO] `github-app/lib.sh:103-126`: `gha_no_compartida` sigue leyendo la otra entidad con `head`/`openssl` y descartando errores. Debe validar su directorio, `client-id` y clave mediante `gha_seguro`, `gha_client_id` y `gha_clave`, fallando cerrado. Añadir casos con permisos inseguros, enlaces y contenido inválido.

3. [REPETIDO] `github-app/instalar-gh-app-secretos:64-69`: `|| true` aún descarta el estado de `gh auth token`; texto emitido antes de un fallo se acepta como token. Capturar y comprobar el estado real, además de exigir salida no vacía, y probar “salida presente + exit distinto de cero”.

4. [REPETIDO] `github-app/instalar-gh-app-secretos:83-87`: JSON inválido o con esquema incorrecto de `gh secret list` todavía se interpreta como ausencia del secreto. Validar primero con `jq -e` que sea un arreglo de objetos con `name` textual; cualquier error debe abortar antes de escribir. Añadir el test con salida truncada o malformada.

5. [REPETIDO] `github-app/gh-app-token:77-87,117-131`: un destino de `--composer-auth` que ya sea directorio sigue haciendo que `mv -f` escriba dentro de él y anuncie falsamente la ruta solicitada. Rechazarlo antes de llamar a la API, usar `mv -T --` y comprobar que la ruta exacta resultante sea un archivo regular. Añadir el test correspondiente.

6. [REPETIDO] `docs/github-app/PASOS-CESAR.md:135-136`: el ejemplo sigue pasando a `COMPOSER_AUTH` una ruta, cuando Composer espera el JSON. Debe usar, por ejemplo, `COMPOSER_AUTH="$(cat /tmp/composer-auth.json)" composer install`, y `github-app/tests/pasos.bats` debe comprobar esa forma.

7. [REPETIDO] `docs/github-app/PASOS-CESAR.md:221-226`: la retirada del secreto aún obtiene el token sin eliminar `GH_TOKEN` y `GITHUB_TOKEN`, y solo muestra la entidad municipal. Obtenerlo con ambas variables removidas, comprobar el estado antes de ejecutar `gh secret delete` y documentar el procedimiento para ambas entidades; cubrirlo en `pasos.bats`.

8. [REPETIDO] `docs/github-app/PASOS-CESAR.md:191-194,273-275`: todavía afirma que una App no instalada o una action bloqueada cae al PAT. Si el paso de la action se ejecuta y falla, el job se detiene. Corregir el texto: el respaldo solo se usa cuando el paso se omite porque faltan los secretos.

9. `.superpowers/minimax/github-app-tokens/reporte.md:1-50`: este reporte está versionado aunque no figura entre los archivos del plan ni forma parte del producto solicitado. Retirarlo del cambio; si se necesita como artefacto de construcción, mantenerlo fuera del commit de implementación.

VEREDICTO: CAMBIOS
