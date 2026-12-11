Los siete ítems de la ronda 1 quedaron corregidos. No encontré problemas nuevos.

1. **Firma quitable.** `verificar_firma` ahora rechaza con código 2 un manifiesto sin firma cuando hay clave pública configurada. El test nuevo comprueba que `check_backup.py` y `restore.py` salen con 2 y que no se llega a escribir en el volumen. La regla quedó documentada en `deploy/README.md` y en `catalogo.yaml`.
2. **Redes Docker en el ensayo.** El `mapfile` pasa cada ID como argumento propio. El ensayo se volvió a correr hasta `ENSAYO REAL OK`, con sha256 idéntico entre origen y destino.
3. **`docs/CONTRATO-RESPALDO.md`.** Las líneas 32-42 están revertidas, así que el documento compartido vuelve a coincidir con la base.
4. **`respaldo.prueba`.** Ya existe en `catalogo.yaml`, con la errata corregida y fechado el 2026-12-09. Un test nuevo en `tests/catalogo.bats` exige que no esté vacío, que contenga `ensayo-restauracion.sh` y que lleve fecha. La parte de citar el esquema de referencia no pude contrastarla porque está fuera del repo. Aun así, la clave coincide con la tabla de la Tarea 7.
5. **Rojos que faltaban.** Hay un `tarea=3 rojo=1` con exit 1, corrido sobre el commit anterior, con 8 de 9 tests fallando. También hay un `tarea=8 rojo=1` con exit 1.
6. **`kuma.db` exacto.** `check_backup.py` y `backup.py` aceptan solo `kuma.db` o `./kuma.db` y exigen que sea archivo regular. El ensayo real, que usa el tar con `./`, pasó.
7. **Errata.** «alertas asociadas» está corregida.

La verificación final de MiniMax coincide con el diff: `bats tests/` pasó 66/66 (se sumaron los dos tests nuevos), `py_compile` y `shellcheck` pasaron, y `red-team-fuzzer` y gitleaks dieron 0. `universal-pattern-detector` marca 3 olores BAJO. El tercero, `construir_respaldo` con 51 líneas, es nuevo respecto a la ronda anterior, pero es de severidad baja y no es un criterio del plan.

VEREDICTO: APROBADO
