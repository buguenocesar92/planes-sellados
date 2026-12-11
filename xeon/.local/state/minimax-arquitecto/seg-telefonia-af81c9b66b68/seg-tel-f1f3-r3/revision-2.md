Los tres ítems de la revisión anterior quedaron corregidos. No hay ítems [REPETIDO].

1. **Filtro del `catch` por índice:**
   - `RegistroDeIncidenteEnSala.php` compara contra `incidentes_clave_de_envio_hash_unique`.
   - `Incidente::save()` compara contra `incidentes_folio_unique`.
   - i7 usa un SQL con la columna `clave_de_envio_hash` en el INSERT y un índice ajeno (`incidentes_otro_unique`), así que ya no pasa por casualidad.
   - i8 cuenta los eventos `creating` y espera 2: el del ganador y un único intento del alta. Con el filtro viejo, los reintentos de folio subirían el conteo.
2. **Papelera:**
   - `previoDeLaClave` usa `withTrashed()`.
   - Si el previo está borrado, lanza `ClaveDeEnvioReutilizada`.
   - i9 cubre el caso en el servicio y deja `withTrashed()->count()` en 1.
   - El test HTTP espera 409 con el mismo conteo.
3. **CHANGELOG:** se borró la frase del marcador «en curso» y los 150 minutos. La entrada ya no contradice la línea nueva.

**Verificación:** según `verificacion.txt`, la Pest final dio 1354 pasados y salida 0. Son 3 más que los 1351 de la ronda anterior, que coinciden con los tres tests nuevos. No leí las líneas de PHPStan ni de los escáneres posteriores a esta ronda. Solo vi que el bloque final cierra con `fin tarea=final … exit=0`. No quedan bloques sin cerrar.

No vi cambios fuera de alcance en el diff incremental.

VEREDICTO: APROBADO
