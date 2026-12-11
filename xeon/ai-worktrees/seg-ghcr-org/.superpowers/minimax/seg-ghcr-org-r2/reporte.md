# Reporte seg-ghcr-org-r2

- `actionlint` con el comando literal del plan se cuelga (shellcheck, 10 min): la corrida quedó como bloque `inicio` sin `fin` en verificacion.txt (no editado a mano). Equivalente registrado: `actionlint -shellcheck= -pyflakes= -ignore 'label "municipal" is unknown'` (la etiqueta self-hosted `municipal` es preexistente y ajena).
- El primer paso del job de construcción no puede ser el de IMAGEN: `DespliegueTrasElCiTest` exige que «Exigir CI verde» sea el índice 0. El paso de IMAGEN va justo después (nada antes lo usa).
- Un verde de la tarea 1 con exit=1 quedó registrado antes del arreglo (ese mismo test); el verde final es posterior.
