# Reporte seg-tel-f5a-r5

Commits: 2322b0ca (Tarea 1), f0756955 (Tarea 2). Verificaciones finales en verde (bats 85/85, pytest, fuzzer 0, detector exit 0).

## Desviaciones / notas
- `build.context` sale absoluto en el JSON renderizado (g3a lo comprueba); no hizo falta `--project-directory`.
- Los secretos efímeros y el perfil `transcripcion` se activan ANTES del render (quedan congelados en él); con `TRANSCRIBIR_LAB=1` en el entorno el perfil va desde el primer render, y si solo viene del `.env` se re-renderiza una vez.
- Test `i6` ajustado: ahora lee el cuerpo de `activar_transcripcion()` en lugar del bloque post-guarda (los `export` se movieron).
- Rojo de la Tarea 2: la mutación (comentar `escritor.close()` final del servidor) colgaba el suite completo (`async with servidor` espera `wait_closed` y los demás tests esperan 60 s). Dos corridas del pytest completo quedaron como bloques `inicio` sin `fin` en `verificacion.txt` (cortadas por tiempo; no las edité). El rojo válido se registró con el mismo comando más `-k "a1 or a3"`. Además el helper `conversar_abierta` usa `servidor.close()` sin `wait_closed` para que un servidor que no cierra falle en vez de colgar.
- Mutación revertida con `git checkout`; no se commiteó.

## Ronda 3 (revisión 2)
- Commit 3ce30da. `humo.sh`: `render_con_url_inalcanzable` (copia 600 del render con `TELEFONIA_URL_BASE` inalcanzable, borrada por el trap) para la prueba 4b; sin prefijos de entorno sobre `COMPOSE`; `TRANSCRIPCION_ACTIVADA` decide el re-render (ya no depende de `COMPOSE_PROFILES`).
- Tests g3c, g3d, g3e (rojo registrado como tarea 3, luego verde). En g3e se quita el stub de openssl; el envoltorio de g3 ahora añade (`>>`) al `.env`.
- Finales en verde: bats 88/88, pytest, fuzzer 0, detector exit 0.
