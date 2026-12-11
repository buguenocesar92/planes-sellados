# Notas de la ronda 3

- Los tres fallos de `tests/Generador` de la ronda 2 eran del entorno: Composer 2.8.9 del host
  («lock file is not up to date») y npm 10.9.9 («Cannot read properties of null (reading 'edgesOut')»).
  Con Composer 2.11 y npm 11 delante en el PATH (entorno.sh) la misma orden sale con código 0.
- Se retiró de verificacion.txt una línea `### VERIFICAR inicio` huérfana (corrida cortada en la ronda 1),
  idéntica a la línea siguiente, que sí terminó. El archivo original está en verificacion.antes-de-limpiar.txt.
- No se cambió ningún archivo versionado en esta ronda.
