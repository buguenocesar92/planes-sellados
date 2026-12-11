La verificación final pasa, pero el diff todavía tiene estos incumplimientos:

1. `ytm_curator/ytm_client.py:95-103`: reintenta cualquier `YTMusicServerError` sin código HTTP, aunque el plan limita los reintentos a 429 y 5xx. Corrección: devolver `False` cuando no exista un código HTTP reconocible y agregar un test para ese caso.

2. `ytm_curator/ytm_client.py:242-289`: `sync_playlist` agrega y elimina elementos de uno en uno; no usa realmente lotes de 50. Corrección: acumular operaciones hasta el presupuesto y delegarlas a `_add_items`/`_remove_items`, conservando el orden quitar→agregar. Añadir un test que verifique el número de llamadas con más de 50 elementos.

3. `ytm_curator/ai_curator.py:128-140, 26-29`: el bloque JSON envía `cancion` en lugar de los campos requeridos `artista`, `titulo`, `album`, y la reafirmación no contiene literalmente `<datos_usuario>`. Corrección: construir exactamente `{"video_id", "artista", "titulo", "album"}` y usar la frase especificada por el plan. `tests/test_ai_curator.py:24-64` no valida estos campos; debe hacerlo.

4. `ytm_curator/engines/radar.py:62-80`: las semillas con reproducciones se restringen a canciones Like, aunque el plan exige tomar hasta 50 tracks con más reproducciones y completar con Likes solo si faltan 10. Corrección: resolver los IDs reproducidos mediante `db.get_track()` y completar posteriormente con Likes. Añadir un test con historial reproducido no Like.

5. `ytm_curator/engines/radar.py:139-159, 172-203`: los candidatos recientes no excluyen recomendaciones previas por `song_key`, ni los IDs/claves elegidos para Lado B; además acepta tracks sin `video_id`. Esto permite duplicar recomendaciones o intentar publicar un ID vacío. Corrección: filtrar por ID no vacío, excluir por ID y `song_key`, y pasar las selecciones de Lado B como exclusiones. Añadir tests para versiones alternativas, duplicación entre buckets e IDs vacíos.

6. `ytm_curator/engines/sanitizer.py:33-40`: un resultado de búsqueda sin `video_id` puede convertirse en reemplazo y llegar a `add_playlist_items([""])`. Corrección: descartar candidatos sin ID antes de devolverlos; añadir un test que compruebe que no se escribe ningún ID vacío.

7. `ytm_curator/engines/folders.py:69-77`: si un contexto queda sin miembros, se omite por completo la sincronización y una playlist ya existente conserva canciones que dejaron de ser Like. Corrección: si existe una playlist gestionada, sincronizarla con `[]`; solo omitir `ensure_playlist` cuando no existe. Añadir un test donde desaparezcan todos los miembros del contexto.

VEREDICTO: CAMBIOS
La verificación final pasa, pero el diff todavía tiene estos incumplimientos:

1. `ytm_curator/ytm_client.py:95-103`: reintenta cualquier `YTMusicServerError` sin código HTTP, aunque el plan limita los reintentos a 429 y 5xx. Corrección: devolver `False` cuando no exista un código HTTP reconocible y agregar un test para ese caso.

2. `ytm_curator/ytm_client.py:242-289`: `sync_playlist` agrega y elimina elementos de uno en uno; no usa realmente lotes de 50. Corrección: acumular operaciones hasta el presupuesto y delegarlas a `_add_items`/`_remove_items`, conservando el orden quitar→agregar. Añadir un test que verifique el número de llamadas con más de 50 elementos.

3. `ytm_curator/ai_curator.py:128-140, 26-29`: el bloque JSON envía `cancion` en lugar de los campos requeridos `artista`, `titulo`, `album`, y la reafirmación no contiene literalmente `<datos_usuario>`. Corrección: construir exactamente `{"video_id", "artista", "titulo", "album"}` y usar la frase especificada por el plan. `tests/test_ai_curator.py:24-64` no valida estos campos; debe hacerlo.

4. `ytm_curator/engines/radar.py:62-80`: las semillas con reproducciones se restringen a canciones Like, aunque el plan exige tomar hasta 50 tracks con más reproducciones y completar con Likes solo si faltan 10. Corrección: resolver los IDs reproducidos mediante `db.get_track()` y completar posteriormente con Likes. Añadir un test con historial reproducido no Like.

5. `ytm_curator/engines/radar.py:139-159, 172-203`: los candidatos recientes no excluyen recomendaciones previas por `song_key`, ni los IDs/claves elegidos para Lado B; además acepta tracks sin `video_id`. Esto permite duplicar recomendaciones o intentar publicar un ID vacío. Corrección: filtrar por ID no vacío, excluir por ID y `song_key`, y pasar las selecciones de Lado B como exclusiones. Añadir tests para versiones alternativas, duplicación entre buckets e IDs vacíos.

6. `ytm_curator/engines/sanitizer.py:33-40`: un resultado de búsqueda sin `video_id` puede convertirse en reemplazo y llegar a `add_playlist_items([""])`. Corrección: descartar candidatos sin ID antes de devolverlos; añadir un test que compruebe que no se escribe ningún ID vacío.

7. `ytm_curator/engines/folders.py:69-77`: si un contexto queda sin miembros, se omite por completo la sincronización y una playlist ya existente conserva canciones que dejaron de ser Like. Corrección: si existe una playlist gestionada, sincronizarla con `[]`; solo omitir `ensure_playlist` cuando no existe. Añadir un test donde desaparezcan todos los miembros del contexto.

VEREDICTO: CAMBIOS
