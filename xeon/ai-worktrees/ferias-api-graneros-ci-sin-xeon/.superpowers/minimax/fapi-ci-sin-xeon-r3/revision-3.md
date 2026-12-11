## Revisión, ronda 3: `fapi-ci-sin-xeon-r3`

Los dos puntos de la revisión 2 están corregidos y no aparece nada nuevo, así que apruebo.

**Puntos de la revisión 2**
1. **Antes [REPETIDO]: la evidencia del CI con el comando sellado.** Corregido.
   - `evidencia-ci.sh:14` ahora tiene los dos `-e` en el `sed`: uno quita el byte ESC y otro el texto literal `^[[…m`.
   - Comparé el archivo con el bloque `bash` del plan (`plan.md:176-198`) y son idénticos.
   - El comando literal `bash .superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci.sh` sale `exit=0` con `OK: corrida 48638307188 sobre 610c2ae0719490bfdf2b1c1d67f63fc901114c44` (`verificacion.txt:90-92`). Es el último bloque de ese par.
   - Ese verde es creíble: es el mismo resultado que había dado la copia con el `sed` corregido (`verificacion.txt:62-64`).
2. **La atribución falsa en `evidencia-ci-ansi-literal.sh`.** Corregido: el archivo ya no existe (lo comprobé al intentar leerlo).

**Criterios de la Tarea 2**
- **Rojo:** el bloque `tarea=2 rojo=1` termina en `exit=1` (`verificacion.txt:65-87`). Su `diff` muestra el `sed` con una sola expresión frente al del plan con dos `-e`, que es el rojo válido que pide el plan. Se corrió antes que el verde.
- **Verde:** el bloque `tarea=2 rojo=0` termina en `exit=0` y no imprime nada (`verificacion.txt:88-89`). Con eso queda comprobado que el script es igual al plan, que la copia ya no existe y que `bash -n` pasa.
- **Sin cambios versionados:** `status.txt` está limpio (0 archivos sin rastrear) y el último commit de `log.txt` es `610c2ae`. La ronda no tocó nada versionado.

**Alcance y seguridad**
- El diff contra `dacc30b` contiene tres cosas:
  - `.github/workflows/desplegar.yml`: +2 líneas, exactamente las del plan.
  - el test de la Tarea 1, ya aprobado.
  - `composer.lock`: viene del merge de develop (#148), que el plan documenta.
- Esta ronda no añadió nada fuera de alcance.
- El script de evidencia saca el token con `gh auth token --user muni-graneros` en el momento y no lo imprime. No hay secretos escritos en el código, ni rutas de inyección, IDOR o SSRF.

**Pendiente del arquitecto (no es un fallo de esta entrega)**
- Leer las reglas de protección del environment `produccion`, sus variables y sus secretos, siempre solo por nombre (pasos 4 y 6 de «Antes de `revisar`»).
- Sin `required_reviewers`, el despliegue sigue saliendo sin que nadie lo apruebe.

VEREDICTO: APROBADO
