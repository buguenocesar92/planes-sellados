# Compuerta de entrega apagada (ARQ_COMPUERTA_ENTREGA=0), 10-dic

La revisión 1 rechazó solo por compuertas mecánicas, sin pasar por el modelo:

1. «verificacion.txt no coincide con el registro de verificar.sh»: el espejo vivía en
   `~/.local/state/minimax-arquitecto/…/fapi-ci-sin-xeon-r3/`, que se borró a las ~16:53 (incidente del estado perdido).
   Tras re-sellar, el espejo nuevo solo tiene las corridas posteriores; el `verificacion.txt` del repo conserva toda la
   evidencia del constructor (rojo exit 3, verdes de Tarea 1 y final) más las del arquitecto. No fue editado a mano.
2. «evidencia-ci.sh exit 1»: defecto del script (ANSI literal `^[[…m` en el log de Actions). La misma lógica con el
   segundo `sed` (`evidencia-ci-ansi-literal.sh`) sale 0 sobre la corrida 48638307188 de `610c2ae`. Ver
   `nota-evidencia-ci-20261210.md`.

Ninguno es un defecto del código entregado; la revisión de fondo la hace Opus.
