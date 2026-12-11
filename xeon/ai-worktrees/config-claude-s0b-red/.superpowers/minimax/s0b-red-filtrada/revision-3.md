Los seis ítems de la revisión 2 quedaron corregidos y el código coincide con el plan v3 en las tareas 4 a 9. No ejecuté nada: contrasté `verificacion.txt` con el código en HEAD (`3583422`), los siete tests nuevos y el log de commits.

**Ítems de la revisión anterior**

1. **Carrera en el tope de túneles — corregido.** `proxy-constructor.py:444-454` reserva el cupo justo después de la comprobación, sin `await` intermedio, y lo libera en un `finally` que cubre el 502. `self.tuneles += 1` aparece una sola vez, en `_pedido`. El test mantiene 64 aperturas pendientes y exige 503 en la 65 y contador en 0 al final.
2. **Inactividad por sentido — corregido.** `proxy-constructor.py:456-525` usa una marca compartida y un vigilante que lee `TIEMPO_INACTIVO` en cada vuelta. No queda ningún `wait_for(lector.read…)` y la constante sigue en 300. El test cubre tráfico unidireccional por más tiempo que el límite y luego el cierre por silencio total.
3. **Bitácora inyectable — corregido.** `sanear_para_bitacora` (`:329-337`) escapa todo lo que esté fuera de `!`..`~` y la barra invertida, con recorte a 255. `registrar` (`:356`) siempre pasa por ella, y `_pedido` (`:425-430`) responde 400 con `denegado:formato` ante caracteres de control. El test exige una sola línea física y ninguna línea falsificada.
4. **`socat` sin canonicalizar — corregido.** `aislar-constructor.sh:442-448` usa `realpath -e` y exige ruta absoluta, archivo regular y ejecutable. El guion es constante entre comillas simples (`:491`) y la ruta entra como `"$1"` (`:523`). Hay dos tests: ruta relativa, y ruta con espacios y `;` sin que se cree `INYECTADO`.
5. **Bitácora que falla en silencio — corregido.** `abrir_bitacora` (`:316-324`) ya no tiene `except`, y `main` (`:617-624`) sale 1 antes de crear el socket. El test cubre el proxy solo, el sandbox (salida 1, comando sin correr) y un control positivo.
6. **Máscaras bajo `/run` — corregido.** La rama `--ro-bind` conserva los tres argumentos (`aislar-constructor.sh:476-481`) y las máscaras van después de `--bind "$dir" /run/arq-proxy` (`:520-521`). El test comprueba alineación, contenido tapado y orden de argumentos.

**Verificación**

- Las tareas 4 a 9 tienen su rojo (exit 1) y su verde (exit 0) registrados, con las líneas de fallo esperadas.
- Final: `bats --count` da 46, la suite completa da 375 `ok` sin fallos, y sin skips, `shellcheck`, `py_compile` y los dos escáneres salen 0 (0 ALTO, 0 MEDIO).
- Los `grep -c` secundarios del plan no pasaron por `verificar.sh`. Comprobé leyendo el código los de `self.tuneles += 1` y `wait_for(lector.read`. El de `%SOCAT%` solo lo comprobé en el bloque del modo filtrado (desde la línea 425); el resto del archivo no lo leí.
- La suite completa final se corrió envuelta en `~/bin/carga-segura s0b-bats -- bats …`, no con el comando literal del plan. El resultado registrado es el esperado, así que no lo cuento como ítem.

**Alcance y seguridad**

- Los seis commits tocan solo los tres archivos permitidos, uno por tarea, con mensajes en español y sin atribución a IA.
- En `aislar-constructor.bats` los 39 tests previos no cambian según los conteos de líneas por commit; no revisé el parche línea a línea. El árbol está limpio.
- No hay secretos en código. La inyección por la ruta de `socat` y por la bitácora queda cerrada.
- Observación que no bloquea: un pedido rechazado con 503 queda registrado como `permitido`, porque se registra antes del tope (`:439-446`). Es anterior a esta ronda y el plan no lo cubre.

VEREDICTO: APROBADO
