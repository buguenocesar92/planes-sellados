# Bloqueo (6-dic): cola de carga-segura

El ensayo de la Tarea 2 (`tests/ensayo-restauracion.sh`) está escrito y pasa `bash -n`/`shellcheck`, pero no ha
podido ejecutarse: `carga-segura ensayo-hefesto-activos-snipeit-mariadb` espera cupo (carga 22-27, ~20 cargas de otras
sesiones) más de 60 min sin arrancar (ver ~/.local/state/carga-segura.log). No se ha eludido el cupo.
Un primer intento sí arrancó y fracasó por «all predefined address pools have been fully subnetted»; se corrigió con
`compose.ensayo.yaml` (network_mode: bridge + links). Los cortes por `timeout` propio dejaron bloques abiertos en
verificacion.txt (slug original y r2), por eso la evidencia nueva va en los slugs -r2/-r3/-r4.
Pendiente hasta ver el ensayo en verde: commit de la Tarea 2, Tarea 3 (catálogo con `ensayo_resultado` real) y escáneres finales.
