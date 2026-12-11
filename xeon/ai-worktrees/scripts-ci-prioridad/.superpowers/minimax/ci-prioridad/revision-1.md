He revisado las tres tareas contra el plan sellado, mirando el diff, los tests y `verificacion.txt`. No encuentro nada que obligue a cambios.

**Tarea 1. Leer la prioridad desde el archivo**
- `CI_PRIORIDAD_CONF` tiene el valor por defecto que pide el contrato (`config.sh:866`), y el comentario de `CI_REPOS` está actualizado.
- `prioridad_cargar` (`despachador.sh:956`) cumple el contrato:
  - Lee el archivo como dato con `read`, sin `eval` y sin expandir comodines.
  - Valida cada palabra con la regex del plan y rechaza un `#` en mitad de línea.
  - Aplica los límites de 50 niveles y 64 KiB, y rechaza lo que no sea un archivo regular legible.
  - Con un archivo inválido vuelve a cero niveles; nunca usa "el último válido".
  - El log sale solo cuando cambia la firma, y el motivo no copia la palabra rechazada.
- `prioridad_nivel` respeta el primer nivel que casa y lleva el `# shellcheck disable=SC2053`. `prioridad_ordenar` ordena de forma estable.
- Los 9 tests son literalmente los del plan, y el rojo dio 9 `not ok` con status 127, como se esperaba.
- Inyección: los patrones solo admiten `[A-Za-z0-9._*-]`, así que el `[[ == $p ]]` no deja pasar `?`, `[`, ni paréntesis de extglob. El test 4 comprueba que un `$(touch …)` metido en el archivo no se ejecuta.

**Tarea 2. Reparto por niveles en cada vuelta**
- `repartir_vuelta` está definida antes del guard y conserva el cuerpo original del bucle: la línea «esperan slot», el freno de memoria, `lanzar` y los contadores.
- Recorre los niveles con `sort -n -u`. Con todo en el nivel 0 el reparto queda igual que antes, y A1–B3 y Q1 siguen en verde.
- El bucle principal llama a `prioridad_cargar` en su propia línea, después ordena y arma `NIVEL`. La rotación no cambia.
- Las variables `slot`, `hubo` y `libre_gb` ahora son locales de la función, pero no se usan después (`despachador.sh:1287-1300`), así que no rompe nada.
- Los tres archivos de test exportan `CI_PRIORIDAD_CONF` a su tmpdir. Los tests P1–P5 coinciden con el plan.

**Tarea 3. Señal de demanda municipal y préstamo**
- `demanda_publicar` solo escribe en la instancia municipal y con un número válido. La escritura es atómica (archivo temporal más `mv -f`) y la función siempre retorna 0. El script corre con `set -uo pipefail`, sin `set -e`, así que un fallo de `mv` no tumba el despachador.
- `demanda_muni_permite`:
  - Sin el archivo de señal, permite el préstamo (la heurística de siempre).
  - Valida cada campo con regex antes de la aritmética y rechaza basura de más.
  - Falla cerrado si la señal es vieja o dice que hay cola.
- Está puesta como último chequeo de `prestamo_disponible`. Los slots propios de la personal no pasan por ahí (lo prueba D6).
- Solo publica en vueltas completas, porque la pausa, la falta de token y la falta de cuota cortan la vuelta antes (`continue`). D1–D7 y P6 son los del plan. El rojo coincide con lo esperado: D2, D4, D5 y D7 en `not ok`, y D1, D3 y D6 en `ok`.

**Verificación y alcance**
- La salida final coincide con lo esperado: `1..309`, ningún `not ok`, un solo skip (la prueba con red), shellcheck limpio, los dos escáneres sin hallazgos y exit 0.
- Contrasté esa salida con el diff y con `log.txt`: los tests listados existen y los cinco commits son coherentes con lo declarado.
- Los archivos tocados son solo los permitidos más la evidencia en `.superpowers/minimax/ci-prioridad/`. No hay secretos, ni llamadas a `systemctl` o `sudo`, ni cambios fuera de alcance.

Hay dos detalles menores que no bloquean la aprobación:
- Si `mv -f` fallara en `demanda_publicar` (`despachador.sh:899`), quedaría un `.demanda.XXXXXX` huérfano en el directorio de estado.
- El plan solo pidió aislar el archivo de prioridad en tres archivos de test. Otros tests que corran el bucle principal podrían leer el `~/.config/ci-xeon/prioridad.conf` real el día que se cree. Hoy no afecta, porque ese archivo no existe, y el plan prohibía tocar otros tests; es un hueco del plan, no del constructor.

VEREDICTO: APROBADO
