1. `tests/ensayo.bats` está ausente. El plan exige cuatro pruebas de contrato y la suite final registra 39 pruebas (`verificacion.txt:383-415`), no las 40 esperadas. Añadir las cuatro pruebas del plan y verificar rojo/verde.

2. `scripts/ensayo_restauracion.sh:152-154,189-205` cuenta archivos, pero no exige `secretkey.txt` en origen y destino ni compara `ARCHIVOS_DESTINO` con `ARCHIVOS_ORIGEN`. Añadir esas comprobaciones exactas.

3. `tests/stubs/docker:167-175` acepta cualquier `--dbname=`, por lo que un destino incorrecto puede pasar. Debe exigir literalmente `--dbname="$PGDATABASE"` y `tests/backup_restore.bats:272-280` debe probar esa relación, no dos coincidencias independientes.

4. `tests/backup_restore.bats:229-239` solo exige fallo genérico de la mitad de archivos; no prueba código `1`. Tampoco prueba los discriminantes `restaurado_base` y `restaurado_archivos`. Añadir las pruebas previstas en el plan.

5. `scripts/verificar_receta_deploy.sh:42-68` no emite la salida exigida (`RENDER=ok`, líneas `BIND ...`, `RUTAS=ok`); la verificación registrada solo muestra mensajes genéricos (`verificacion.txt:522-526`). Ajustar la salida y registrar los marcadores esperados.

6. `scripts/verificar_receta_deploy.sh:33-35` y `.github/workflows/ci.yml:78-82` omiten la verificación con código 0 si falta la receta o el script. Deben fallar, porque la CI debe renderizar siempre ambos Compose.

7. `verificacion.txt:527` registra solo una ejecución cruda del ensayo; falta la comprobación envolvente exigida por el plan que valide todos los marcadores y emita `MARCADORES=ok`. Repetirla exactamente.

No encontré secretos expuestos ni nuevos problemas de inyección, IDOR o SSRF.

VEREDICTO: CAMBIOS
1. `tests/ensayo.bats` está ausente. El plan exige cuatro pruebas de contrato y la suite final registra 39 pruebas (`verificacion.txt:383-415`), no las 40 esperadas. Añadir las cuatro pruebas del plan y verificar rojo/verde.

2. `scripts/ensayo_restauracion.sh:152-154,189-205` cuenta archivos, pero no exige `secretkey.txt` en origen y destino ni compara `ARCHIVOS_DESTINO` con `ARCHIVOS_ORIGEN`. Añadir esas comprobaciones exactas.

3. `tests/stubs/docker:167-175` acepta cualquier `--dbname=`, por lo que un destino incorrecto puede pasar. Debe exigir literalmente `--dbname="$PGDATABASE"` y `tests/backup_restore.bats:272-280` debe probar esa relación, no dos coincidencias independientes.

4. `tests/backup_restore.bats:229-239` solo exige fallo genérico de la mitad de archivos; no prueba código `1`. Tampoco prueba los discriminantes `restaurado_base` y `restaurado_archivos`. Añadir las pruebas previstas en el plan.

5. `scripts/verificar_receta_deploy.sh:42-68` no emite la salida exigida (`RENDER=ok`, líneas `BIND ...`, `RUTAS=ok`); la verificación registrada solo muestra mensajes genéricos (`verificacion.txt:522-526`). Ajustar la salida y registrar los marcadores esperados.

6. `scripts/verificar_receta_deploy.sh:33-35` y `.github/workflows/ci.yml:78-82` omiten la verificación con código 0 si falta la receta o el script. Deben fallar, porque la CI debe renderizar siempre ambos Compose.

7. `verificacion.txt:527` registra solo una ejecución cruda del ensayo; falta la comprobación envolvente exigida por el plan que valide todos los marcadores y emita `MARCADORES=ok`. Repetirla exactamente.

No encontré secretos expuestos ni nuevos problemas de inyección, IDOR o SSRF.

VEREDICTO: CAMBIOS
