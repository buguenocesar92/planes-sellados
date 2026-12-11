# Compuerta de entrega apagada (10-dic, arquitecto Opus)

Motivo: error de comando del plan, no de lo construido.

- La verificación 3 de la Tarea 3 y la de la tarea final llaman `shellcheck` con severidad por defecto (`style`).
- `shellcheck` 0.11.0 sale con 1 por avisos SC2016 de nivel *info* que ya existían en la base (`7453387d`):
  6 en `check-workflow-policy.test.sh` y 1 en `check-workflow-policy.canonico.test.sh`, los mismos en HEAD
  (son argumentos de `sed`/`mutar` entre comillas simples a propósito; el plan prohíbe tocar esas líneas).
- Evidencia complementaria registrada en `verificacion.txt`: la misma cadena de la Tarea 3 con `shellcheck -S warning`
  (exit 0) y en la final `shellcheck -S warning` de las dos suites (exit 0) más el recuento base=HEAD de avisos.
- Se repite `revisar` con `ARQ_COMPUERTA_ENTREGA=0`; el revisor juzga el fondo.
- El bloqueo del constructor (bloqueo.md) es este mismo error de comando; se conserva como bloqueo-resuelto-20261210.md.

## Decisión del arquitecto tras revision-1 (CAMBIOS)

- Se aceptan los dos ítems: directivas `# shellcheck disable=SC2016` con motivo sobre cada aviso (1 en canonico.test.sh, 6 en test.sh), en UN commit.
- La parte `git diff --name-only HEAD~1 HEAD` de la cadena `plan.md:254` dejaría de describir la Tarea 3 tras el commit nuevo.
  Se registra la cadena con el commit de la Tarea 3 fijado por hash (`92f2f44e~1 92f2f44e`) y `shellcheck` sin `-S` sobre HEAD.
  Nota: las marcas `-S warning` de `verificacion.txt` las registró el arquitecto, no el constructor (que sí escribió bloqueo.md).
- Vuelta 2 (bloqueo-resuelto-20261210-b.md): la directiva solo cubre el comando siguiente; decisión: partir cada `nuevo; mutar …` en dos líneas y la directiva encima de `mutar`; en el `for forma in \` la directiva va encima del `for`.
