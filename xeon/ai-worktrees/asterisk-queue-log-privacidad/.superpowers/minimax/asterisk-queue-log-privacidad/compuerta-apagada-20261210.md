# Compuerta de entrega apagada (10-dic, arquitecto Opus)

El único rojo de `verificacion.txt` es un comando de evidencia de CI que escribió el arquitecto (no el constructor ni
el plan): su última condición, `grep -cE "FALLA|no se pudo"` sobre todo el log del run 48648952637, coincidía con el
texto del `RUN` del Dockerfile que se imprime en el paso «Construir la imagen» (`echo "FALLA: no aplica …"`), no con
una falla de la prueba de humo. El mismo run es `success` en `c0b56a73`.

Se registró después el comando corregido, acotado al paso «Prueba de humo» (seis líneas `ok`/`HUMO OK` esperadas,
ninguna `queue_log` en el listado de diagnóstico, ninguna línea `FALLA `): `exit=0`. Se repite `revisar` con
`ARQ_COMPUERTA_ENTREGA=0` solo por ese bloque; Opus juzga el fondo.
