1. `github-app/lib.sh:230-235`: el token devuelto por la API se guarda y se usa para revocar antes de validar su formato. Como `gha_api` lo interpola en una configuración de `curl -K -`, un valor con comillas o saltos de línea puede inyectar opciones de curl. Validar el token antes de escribirlo o usarlo, rechazar credenciales con caracteres de control en `gha_api` y agregar un test con una respuesta malformada que compruebe que no se intenta `DELETE` ni otra transferencia.

2. `github-app/lib.sh:111-126`: `gha_no_compartida` ignora errores al leer la configuración de la otra entidad. Si su `client-id` o clave existe pero no es legible o válida, las comparaciones quedan vacías y la función permite continuar, incumpliendo el aislamiento entre entidades. Validar el directorio, `client-id` y clave de la otra entidad con las mismas funciones seguras y fallar cerrado; agregar tests con permisos inseguros o archivos ilegibles.

3. `github-app/instalar-gh-app-secretos:64-69`: `|| true` descarta el código de salida de `gh auth token`; si `gh` imprime texto y luego sale distinto de cero, ese texto se acepta como token. El contrato exige fallar ante cualquier `rc != 0`. Capturar y comprobar explícitamente el estado antes de aceptar una salida no vacía, y probar el caso “salida presente + estado fallido”.

4. `github-app/instalar-gh-app-secretos:83-86`: una salida inválida o truncada de `gh secret list --json` hace fallar `jq`, pero el script la interpreta como “no contiene `COMPOSER_GH_TOKEN`” y puede terminar exitosamente con destinos omitidos. Validar primero que cada respuesta sea un arreglo JSON con nombres válidos y abortar antes de escribir ante cualquier error de parseo; agregar el test correspondiente.

5. `github-app/gh-app-token:117-130`: si la ruta de `--composer-auth` ya es un directorio, `mv -f` mueve el temporal dentro de él, conserva el token y anuncia falsamente que escribió exactamente la ruta solicitada. Rechazar destinos que sean directorios o usar una operación equivalente a `mv -T`, verificando después que la ruta exacta sea un archivo regular; agregar un test para este caso.

6. `docs/github-app/PASOS-CESAR.md:135-136`: el ejemplo asigna a `COMPOSER_AUTH` la ruta del archivo, pero Composer espera el JSON, no un nombre de archivo. El comando documentado falla por autenticación malformada. Debe leer el contenido, por ejemplo mediante `COMPOSER_AUTH="$(cat /tmp/composer-auth.json)" composer install`, y `pasos.bats` debe comprobar la forma correcta.

7. `docs/github-app/PASOS-CESAR.md:221-226`: los comandos para obtener el token de la cuenta no eliminan `GH_TOKEN` ni `GITHUB_TOKEN` del entorno, pese a que el propio plan identifica que esas variables hacen que `gh auth token --user` ignore la cuenta solicitada. Documentar la obtención con ambas variables removidas, comprobar su estado y usar después la variable resultante para `gh secret delete`; incluir también el ejemplo para cada entidad.

8. `docs/github-app/PASOS-CESAR.md:191-194,273-275`: se afirma que una App no instalada o una action no permitida hace caer el CI al PAT. El workflow no tiene `continue-on-error`: si el paso de la action se ejecuta y falla, el job se detiene; el respaldo solo opera cuando el paso se omite por faltar secretos. Corregir ambas explicaciones para distinguir “secretos ausentes” de “action ejecutada con error”.

VEREDICTO: CAMBIOS
1. `github-app/lib.sh:230-235`: el token devuelto por la API se guarda y se usa para revocar antes de validar su formato. Como `gha_api` lo interpola en una configuración de `curl -K -`, un valor con comillas o saltos de línea puede inyectar opciones de curl. Validar el token antes de escribirlo o usarlo, rechazar credenciales con caracteres de control en `gha_api` y agregar un test con una respuesta malformada que compruebe que no se intenta `DELETE` ni otra transferencia.

2. `github-app/lib.sh:111-126`: `gha_no_compartida` ignora errores al leer la configuración de la otra entidad. Si su `client-id` o clave existe pero no es legible o válida, las comparaciones quedan vacías y la función permite continuar, incumpliendo el aislamiento entre entidades. Validar el directorio, `client-id` y clave de la otra entidad con las mismas funciones seguras y fallar cerrado; agregar tests con permisos inseguros o archivos ilegibles.

3. `github-app/instalar-gh-app-secretos:64-69`: `|| true` descarta el código de salida de `gh auth token`; si `gh` imprime texto y luego sale distinto de cero, ese texto se acepta como token. El contrato exige fallar ante cualquier `rc != 0`. Capturar y comprobar explícitamente el estado antes de aceptar una salida no vacía, y probar el caso “salida presente + estado fallido”.

4. `github-app/instalar-gh-app-secretos:83-86`: una salida inválida o truncada de `gh secret list --json` hace fallar `jq`, pero el script la interpreta como “no contiene `COMPOSER_GH_TOKEN`” y puede terminar exitosamente con destinos omitidos. Validar primero que cada respuesta sea un arreglo JSON con nombres válidos y abortar antes de escribir ante cualquier error de parseo; agregar el test correspondiente.

5. `github-app/gh-app-token:117-130`: si la ruta de `--composer-auth` ya es un directorio, `mv -f` mueve el temporal dentro de él, conserva el token y anuncia falsamente que escribió exactamente la ruta solicitada. Rechazar destinos que sean directorios o usar una operación equivalente a `mv -T`, verificando después que la ruta exacta sea un archivo regular; agregar un test para este caso.

6. `docs/github-app/PASOS-CESAR.md:135-136`: el ejemplo asigna a `COMPOSER_AUTH` la ruta del archivo, pero Composer espera el JSON, no un nombre de archivo. El comando documentado falla por autenticación malformada. Debe leer el contenido, por ejemplo mediante `COMPOSER_AUTH="$(cat /tmp/composer-auth.json)" composer install`, y `pasos.bats` debe comprobar la forma correcta.

7. `docs/github-app/PASOS-CESAR.md:221-226`: los comandos para obtener el token de la cuenta no eliminan `GH_TOKEN` ni `GITHUB_TOKEN` del entorno, pese a que el propio plan identifica que esas variables hacen que `gh auth token --user` ignore la cuenta solicitada. Documentar la obtención con ambas variables removidas, comprobar su estado y usar después la variable resultante para `gh secret delete`; incluir también el ejemplo para cada entidad.

8. `docs/github-app/PASOS-CESAR.md:191-194,273-275`: se afirma que una App no instalada o una action no permitida hace caer el CI al PAT. El workflow no tiene `continue-on-error`: si el paso de la action se ejecuta y falla, el job se detiene; el respaldo solo opera cuando el paso se omite por faltar secretos. Corregir ambas explicaciones para distinguir “secretos ausentes” de “action ejecutada con error”.

VEREDICTO: CAMBIOS
