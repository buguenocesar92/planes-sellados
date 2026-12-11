# Bloqueo: verificacion.txt con un bloque abierto (Tarea 2, rojo)

## Qué pasó

1. Escribí los tests de aceptación de la Tarea 2 en `tests/Unit/LimpiezaGhcrTest.php` (sin commitear; están en el
   working tree) y lancé el rojo exactamente como dice el plan:
   `bash $S/verificar.sh inv-ghcr-org 2 --rojo '~/bin/carga-segura inv-ghcr -- /home/cesar/ai-worktrees/.herramientas/inv-ghcr-pest.sh tests/Unit/LimpiezaGhcrTest.php'`
2. `carga-segura` dejó el trabajo en espera porque el Xeon estaba cargado (log `~/.local/state/carga-segura.log`:
   varios trabajos `espera: ... carga=13`, load average 13-18). Pest no llegó a arrancar.
3. El harness de mi sesión mató ese comando al llegar a su tope de 10 minutos en segundo plano. `verificar.sh`
   alcanzó a escribir `### VERIFICAR inicio tarea=2 rojo=1 ...` (línea 265 de `verificacion.txt`) pero nunca el `fin`.
4. Al relanzarlo, `verificar.sh` sale con 65:
   «bloque abierto en verificacion.txt (línea 265: ...): la verificación anterior se cortó. No se anexa nada: rehaz con
   un slug r2 y evidencia desde cero.»

## Por qué me detengo

El plan sellado fija el slug `inv-ghcr-org` en todos los comandos de verificación, y yo no puedo crear un slug r2
(requiere plan nuevo/sellado del arquitecto) ni editar `verificacion.txt` (solo anexar). Sin el rojo registrado de la
Tarea 2 no puedo seguir con su verde ni con la Tarea 3 sin improvisar la evidencia.

## Estado del árbol

- Commit de la Tarea 1 (`4cba451`) intacto.
- `tests/Unit/LimpiezaGhcrTest.php` modificado, SIN commitear: tests de la Tarea 2 escritos según el plan (gh falso con
  `$FAKE_LLAMADAS`/`$FAKE_TIPO_DUENO`, `llamadas` en el retorno, `hayJqParaLimpieza()` lanza `RuntimeException`,
  casos Organization/User/__falla__/Bot/vacío y el del comentario de cabecera). Reutilizables en el r2.
- `limpieza-ghcr.yml`, `ci.yml`, compose y README de la Tarea 3: sin tocar.
- Entorno: `command -v age age-keygen jq` → los tres presentes.

## Qué hace falta

Que el arquitecto abra el slug r2 (p. ej. `inv-ghcr-org-r2`) con la Tarea 1 ya hecha y las Tareas 2 y 3 pendientes.
Al relanzar, correr `verificar.sh` en segundo plano con un timeout largo (hasta 2 h), porque `carga-segura` puede
esperar turno más de 10 minutos.
