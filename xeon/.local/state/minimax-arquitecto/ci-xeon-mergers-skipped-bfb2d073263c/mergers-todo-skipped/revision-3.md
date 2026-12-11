**Revisión ronda 3: sin ítems de cambio.**

Contrasté el diff con el plan sellado, tarea por tarea; no ejecuté nada, la evidencia de ejecución es la de `verificacion.txt`.

- **Tarea 1 (`gate-8a51.sh`)**: la función `gate_pr_checks_verdes` y las seis líneas de contrato son las del plan, y el diff del archivo solo agrega líneas. Una sola llamada a `gh pr checks <pr> -R muni-graneros/<repo> --json name,bucket`, todo el conteo en `jq`, salidas 0/1/2 y precedencia según el plan.
- **Tarea 2 (`merge-verdes.sh`)**: 2 líneas agregadas y 2 borradas, sin `awk` ni `malos`. Las guardas siguen en las líneas 40, 41 y 42 según el `grep` de la verificación.
- **Tarea 3 (`release-main.sh`)**: carga del gate, informe `checks verdes` / `checks NO verdes (<motivo>)`, condición `"$checks" == verdes` e índice de la línea 2 exactos. El motivo se imprime como argumento de `printf '%s'`, no como formato.
- **Tarea 4 (`fusionar-desde-develop.sh`)**: quinta cuenta dentro del mismo programa `jq` de una línea, y el bloque de cinco líneas como primera instrucción dentro del `if` estricto. La coherencia del recuento y el resto del criterio no cambian.
- **Tarea 5 (`tren.sh`)**: las dos ramas `elif` nuevas, el caso `verde|saltado` con `PROBAR_RES="$est"`, el caso `desconocido` y los comentarios son los del plan. `seleccionar`, `resolver`, `mergear` y `principal` no aparecen en el diff, y `tren-pruebas.sh` tampoco.

**Tests.** Los cinco `.bats` nuevos (modo 644) coinciden con el texto del plan y el `cmp` contra la copia sellada pasa en cada verificación. Prueban comportamiento real: afirman que no hay `gh pr merge` en el registro del `gh` falso, y cubren el token, la consulta exacta y los nombres hostiles.

**Verificación.**
- Los rojos coinciden con lo previsto: 10/10, 5 (1, 5, 6, 7, 8), 7 (1, 2, 5, 6, 7, 8, 9), 4 (1, 2, 6, 7) y 6 (1, 4, 6, 7, 8, 11).
- Los verdes por tarea salen con exit 0 y los conteos esperados (21, 8, 9, 7, 13 y 32/32).
- La final sale con exit 0 en sus tres comandos: `suite completa: 142 ok, 41 not ok (todos en la linea base)`, `red-team-fuzzer` con 0 hallazgos altos y medios, y `universal-pattern-detector` con 0 altos y medios.
- Los 9 hallazgos bajos del detector son de `bot-telegram.py`, que este cambio no toca.

**Seguridad.** Sin secretos en código (solo el token falso de los stubs). El nombre del check no puede fabricar campos ni filas, y los caracteres de control se limpian antes de imprimir. Todos los caminos de lectura fallida, vacía o ilegible fallan cerrado. No aplica IDOR ni SSRF: el host y el owner siguen fijos.

**Alcance.** El diff contiene exactamente los diez archivos del plan. Los cinco commits usan los mensajes y cuerpos pedidos, sin atribución a IA, y no versionan `verificacion.txt` ni los `revision-*.md`.

`archivos.txt` lista muchos más archivos (`.gitignore`, `bot-telegram.py`, `despachador.sh`, entre otros) que no están en `diff.patch` ni en `log.txt`. Parece calculado contra otra base; no lo tomo como cambio fuera de alcance porque el diff y los cinco commits no los tocan.

**Revisión anterior** (`revision-2.md`): fue APROBADO sin ítems; no hay nada pendiente ni repetido.

VEREDICTO: APROBADO
