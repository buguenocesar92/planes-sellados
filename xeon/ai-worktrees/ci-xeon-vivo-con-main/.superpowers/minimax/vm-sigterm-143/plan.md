# Plan vm-sigterm-143: la parada ordenada de una VM del CI no es una unidad fallida

## Diagnóstico
- `instalar-host.sh:197-230` (heredoc de `/etc/systemd/system/ci-xeon-vm@.service`): el `[Service]` no declara `SuccessExitStatus`.
- El despachador apaga una VM ociosa con `lanzar-vm detener N`; systemd manda SIGTERM al wrapper bash de `qemu-vm`, que sale con 143 (128+15). 143 es un CÓDIGO de salida, no una señal: systemd lo marca `failed` (Result=exit-code) y xeon-monitor publica «ci-xeon-vm@N.service (fallida)» en Telegram. Falsa alarma.
- Verificado por el arquitecto con una unidad transitoria de usuario (`systemd-run --user -p SuccessExitStatus=143 -p RuntimeMaxSec=2 ...`): al vencer RuntimeMaxSec la unidad queda `ActiveState=failed`, `Result=timeout` aunque tenga `SuccessExitStatus=143`. El OOM (SIGKILL, `Result=oom-kill` o señal no declarada como éxito) tampoco depende de `SuccessExitStatus`, que solo reinterpreta el código de salida 143 del proceso principal. Por tanto timeout y OOM siguen contando como fallos reales.
- `tests/test-instalar-host.bats:8-24`: patrón existente: un `awk` extrae el heredoc de la unidad del script (sin ejecutar nada ni necesitar root) y se afirma sobre el texto.

## Patrones de diseño (Refactoring Guru)
- ¿La solución amerita un patrón de diseño? **No**: es una directiva declarativa de una línea en una unidad systemd.

## Tarea 1
Archivos: `instalar-host.sh` y `tests/test-instalar-host.bats` (solo estos dos).

1. Añadir al final de `tests/test-instalar-host.bats` este test, tal cual:

```bash
@test "la unidad de VM trata la salida 143 (parada por SIGTERM) como éxito" {
  run awk '
    /^cat > \/etc\/systemd\/system\/ci-xeon-vm@\.service <<EOF$/ { unidad=1 }
    unidad { print }
    unidad && /^EOF$/ { exit }
  ' "$SCRIPT"

  [ "$status" -eq 0 ]
  [ "$(grep -cFx 'SuccessExitStatus=143' <<<"$output")" -eq 1 ]

  # Dentro de [Service], no en [Unit] ni en [Install].
  svc_line="$(grep -nFx '[Service]' <<<"$output" | cut -d: -f1)"
  ok_line="$(grep -nFx 'SuccessExitStatus=143' <<<"$output" | cut -d: -f1)"
  [ "$ok_line" -gt "$svc_line" ]

  # El porqué queda documentado y no se debilitan los fallos reales.
  grep -Fq '1-dic-2026' <<<"$output"
  grep -Fq 'Result=timeout' <<<"$output"
  grep -Fq 'oom-kill' <<<"$output"
  grep -Fqx 'RuntimeMaxSec=${CI_VIDA_MAX}' <<<"$output"
  grep -Fqx 'OOMScoreAdjust=1000' <<<"$output"
}
```

2. En `instalar-host.sh`, dentro del heredoc de `ci-xeon-vm@.service`, en `[Service]` justo después de la línea `RuntimeMaxSec=${CI_VIDA_MAX}`, insertar (sin `$`, comillas invertidas ni paréntesis con `$` en los comentarios: el heredoc no es literal):

```
# 1-dic-2026: el despachador apaga una VM ociosa con «lanzar-vm detener N»; systemd manda SIGTERM
# y el wrapper bash de qemu-vm sale con 143 (128+15). 143 es un código de salida, no una señal,
# así que systemd marcaba la unidad como fallida y xeon-monitor avisaba por Telegram de una falsa
# alarma. Declararlo éxito solo afecta a esa salida. RuntimeMaxSec vencido sigue dando
# Result=timeout, y el OOM (SIGKILL, Result=oom-kill) sigue siendo fallo: ninguno depende de esto.
SuccessExitStatus=143
```

Comandos de verificación:
- Rojo: `bash $S/verificar.sh vm-sigterm-143 1 --rojo 'bats tests/test-instalar-host.bats'` (debe fallar ANTES de editar `instalar-host.sh`: escribir el test, correr el rojo, luego editar).
- Verde: `bash $S/verificar.sh vm-sigterm-143 1 'bats tests/test-instalar-host.bats && shellcheck -S warning instalar-host.sh'`

Criterios: el bats nuevo y el existente de MemorySwapMax pasan; shellcheck sin avisos; diff solo en las 2 rutas; `instalar-host.sh` NO se ejecuta; `bash -n instalar-host.sh` OK. Commit: «Unidad de VM del CI: la salida 143 por SIGTERM no es fallo».

## Fuera de alcance
- Ejecutar o instalar `instalar-host.sh`, tocar `/etc`, reiniciar servicios, tocar `qemu-vm`, `lanzar-vm` o el despachador, cambiar el checkout `~/Dev/scripts/ci-xeon`.
- Cambiar el monitor (otro repo).

PLAN_LISTO
