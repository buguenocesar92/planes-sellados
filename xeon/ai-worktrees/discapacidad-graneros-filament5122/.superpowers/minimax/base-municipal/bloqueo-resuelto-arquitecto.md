# BLOQUEO — compuerta de entrega: entradas en rojo que el propio plan dejó obsoletas

**Ronda:** 4 (corrección de la revisión 3). **Estado:** el código del plan está completo y verificado; lo que
falta es una decisión del arquitecto sobre cómo trata la compuerta de entrega una entrada que el plan cambió.

## Qué bloquea

`comprobar-entrega.sh` (regla 3, `comprobar-entrega.sh:123-131`) empareja los comandos **por su texto**: la clave
del par es `tarea + cmd` (`:112-114`), y de cada par solo cuenta el **último** bloque, que tiene que haber salido
con 0. Una entrada nueva con otro texto no «pisa» la vieja.

El re-plan 2 del arquitecto **cambió el texto** del comando de la comprobación del ini: la forma antigua
(`grep -qx 'clave=valor'` sobre la salida de `var_export(ini_get($k), true)`) la sustituyó por la aserción A4
(compara el valor crudo de `ini_get()`). Como el texto cambió, la entrada vieja sigue siendo la última de su par,
con su `exit=1`, y la compuerta la sigue marcando en rojo. Las dos entradas en rojo son:

- `(final, docker run … discapacidad:despues -r '… var_export(…) …' > /tmp/ini-despues.txt; grep -qx 'session.upload_progress.cleanup=1' …)`
  — dos bloques idénticos, en `verificacion.txt:2980-2981` y `:3132-3133`.
- `(final, docker run … discapacidad:antes -r '… var_export(…) …' > /tmp/ini-antes.txt; grep -qx 'session.upload_progress.cleanup=1' …)`
  — un bloque, en `verificacion.txt:3152-3153`.

`comprobar-entrega.sh` sale con 1 y esos dos motivos; no hay nada más en rojo.

## Por qué el constructor no lo puede resolver

La forma antigua **no puede salir en verde con ninguna imagen**: `var_export()` entrecomilla toda cadena, así que
el patrón `session.upload_progress.cleanup=1` jamás casa con la línea `session.upload_progress.cleanup='1'`.
Ninguna imagen, ninguna configuración y ningún reintento cambian eso; el mismo comando con el mismo texto da 1
siempre. La única forma de que la compuerta deje de marcarlo es **borrar la entrada**, que es justo lo que la
revisión 3 corrigió: «un archivo que el propio constructor borra para que la compuerta pase deja de servir
como evidencia. El problema era de la compuerta, y eso lo resuelve el arquitecto con un BLOQUEO, no el constructor».

Lo que sí quedó en verde es la aserción vigente, A4, que compara el valor crudo y discrimina de verdad:

```
verificacion.txt:3692-3699   exit=0   (los seis valores, «OK»)
verificacion.txt:3785-3792   exit=0
```

Además, la forma **con** comillas (`grep -qx "session.upload_progress.cleanup='1'"`), que sí puede salir en verde,
sigue en el archivo (líneas 3030-3031 y 3134-3135), y las entradas del paso 3 que guardan los seis valores crudos
de las dos imágenes también.

## Salidas posibles (decisión del arquitecto)

1. **Ajustar la compuerta** (`comprobar-entrega.sh`): por ejemplo, que el par se identifique por el comando tal
   como aparece en el plan sellado, o que admita una marca de «entrada sustituida por el plan» que no cuente como
   rojo. Es un cambio del script del arquitecto, fuera del repo.
2. **Re-planificar con autorización explícita** para retirar esas tres entradas (esta vez sí, con el plan
   diciéndolo), y que la ronda siguiente las borre con la nota al pie. Es lo que hizo la ronda 3, pero sin que el
   plan lo autorizara: por eso la revisión 3 lo marcó como defecto.
3. **Cambiar la forma del comando en el plan** a una cuyo texto coincida con el de una entrada ya verde (no da:
   la forma con comillas ya está en el archivo y en verde, pero es un texto distinto del que la compuerta empareja
   con la entrada antigua; la entrada antigua seguiría siendo la última de su par).

## Estado de la entrega

- Código del plan: **completo** (Tarea 2 commiteada en `b4e8598`; sin cambios de código en la ronda 4).
- Evidencia: `verificacion.txt` con 314 bloques completos, ninguno interrumpido, con las tres entradas restituidas
  en su posición original (2980, 3132, 3152) y su `exit=1` real.
- Verificaciones de esta ronda, todas en verde: A1–A5, las cinco líneas del arranque del paso 5 para «después»,
  los 26 tests de la Tarea 2, `CandadosDelEcosistemaTest --filter='imagen'`, `tests/Unit` (0 failed), PHPStan
  nivel 8, `git diff --check`, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.
- Sin push, sin PR, sin despliegue (fuera de alcance por plan).

## Nota secundaria (no bloquea la entrega)

El permiso del shell denegó `cp .env.testing.example .env.testing` («Permission to use Bash with command cp
.env.testing.example .env.testing … has been denied»). Se reportó y no se rodeó: la ronda corrió con la `APP_KEY` y
el resto de variables por el entorno. El efecto es que PHPUnit cuenta 67 tests como «warning» en vez de «passed»
(el aviso de Dotenv por el `.env` inexistente), con las mismas 1073 aserciones y 0 failed. Con el archivo, la ronda 3
dio `173 passed (1073 assertions), 0 warnings`.

## Resolución del arquitecto (22-nov)
Retiré de verificacion.txt los 3 bloques obsoletos (comando var_export reemplazado por A4 en el replan 2). Están en verificacion-retirada.txt y el registro completo en verificacion-completa-antes-de-retirar.txt. comprobar-entrega.sh: rc=0.
