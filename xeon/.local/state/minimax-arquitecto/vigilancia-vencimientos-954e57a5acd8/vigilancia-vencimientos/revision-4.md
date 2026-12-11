**Revisión ronda 4: vigilancia-vencimientos**

Los dos ítems de la ronda 3 están corregidos y no encontré problemas nuevos en el diff incremental.

1. **`PATH` en las unidades systemd: corregido.**
   - Las dos unidades `.service` fijan `Environment=PATH=%h/.local/bin:/usr/local/bin:/usr/bin:/bin` en `[Service]` (línea 5 de cada una).
   - El comentario de `vigilar-vencimientos.sh:14` ya describe cómo se resuelve `avisar-telegram`.
   - El test nuevo en `tests/vigilar.bats:191-193` revisa todas las unidades `.service`. Comprueba lo que dice el archivo, no que el aviso funcione bajo el timer real.

2. **Errores de `avisar-telegram`: corregido.** `vigilar-vencimientos.sh:56` ahora descarta solo stdout, así que la causa de un fallo llega al journal.

**Verificación:** según `verificacion.txt`, la última corrida de `bats tests/vigilar.bats` dio 16/16 con salida 0. Los 16 nombres coinciden con los del archivo de tests. No ejecuté comandos.

Los tests siguen cubriendo los criterios de la Tarea 1. En lo revisado no vi secretos en el código ni cambios fuera de alcance. El commit `42e0c19` solo saca del repo los archivos de estado del arquitecto que había incluido `2f21d90`.

**Limitaciones (no bloquean):**
- **Escáneres:** en su última corrida, contra `2f21d90`, los dos analizaron 0 archivos, así que esa salida 0 no prueba nada. En la anterior, `red-team-fuzzer` analizó 7 archivos sin hallazgos, pero `universal-pattern-detector` también analizó 0. Por lo tanto, ese segundo detector no muestra haber revisado el script.
- **Despliegue:** falta comprobar en el equipo donde se instale que `avisar-telegram` esté en `~/.local/bin` y que un aviso llegue desde una unidad `systemd --user`. Los tests no lo demuestran.

VEREDICTO: APROBADO
