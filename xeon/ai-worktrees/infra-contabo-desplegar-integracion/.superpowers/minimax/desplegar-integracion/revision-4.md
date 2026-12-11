**Revisión ronda 4 de `desplegar-integracion`: aprobada.** La revisé contra el plan sellado.

**Lo que comprobé leyendo los archivos tal como quedaron:**

- **Tarea 1 (fusión de `desplegar-comando`).** El orden de las fusiones en `log.txt` es comando → firma-canales → vencimientos → tablero-costo → paquete → restauracion, y después el commit de la spec. Los padres de cada fusión son los commits que exige la tabla del Diagnóstico.
- **Tarea 2 (`desplegar-firma-canales` y ajustes de tests).** Los cuatro ajustes están exactamente como dice el plan:
  - `tests/islas-canales-rol.bats:144` lee las islas con `"$(vars_contabo)"`. Las líneas 155 y 159, que sí leen `vars.yml`, no se tocaron.
  - `tests/hefesto-islas.bats:172-176` admite `islas_firma_saltar` como única clave nueva y exige que todo lo demás siga idéntico.
  - El barrido de `tests/hefesto-islas.bats:194-201` tiene la lista cerrada `mixtos`, que solo contiene `islas-canales-rol`.
  - `tests/multi-servidor.bats:129-132` agrega `islas_firma_saltar` como `dict` en `validadas_en_otro_test`.
- **Tarea 4 (`desplegar-tablero-costo`, cinco conflictos).** Las resoluciones conservan los dos lados:
  - `Makefile:82-83`.
  - `roles/alertas_envio/defaults/main.yml:30-34`, con el orden pedido.
  - `roles/islas/defaults/main.yml:219-268`: los dos bloques, separados por una línea en blanco.
  - `tests/alertas-envio.bats:456`: las 17 alertas inmediatas.
  - En `tests/multi-servidor.bats:116-121`, las cuatro variables `islas_tablero_*` quedan fijadas con el tablero apagado y las tarifas en cero.
- **Tarea 5 (`desplegar-paquete` y `desplegar-restauracion`).** En el `Makefile`, el `.PHONY` (líneas 48-51) incluye `empaquetar` y `islas-validar`. `SCRIPTS_SH` (línea 72) incluye `bin/hefesto`, `scripts/hefesto-empaquetar` y `docs/plantillas/paquete/instalar.sh`, y en la línea 76 está `hefesto-restauracion`.
- **Tarea 6 (spec).** La §4.2, líneas 102-118, coincide literalmente con el texto del plan y no hay otros cambios en el archivo.
- **Rojos conocidos.** `rojos-integracion.txt` tiene exactamente 12 líneas: los 11 de entorno más el de `smoke`. La compuerta usa comparación exacta (`grep -qxF`), así que no puede pasar por coincidencia parcial.

**Lo que dice `verificacion.txt`:** todas las tareas terminan en `exit=0`.

- Las huellas de árbol de las tareas 1 a 6 coinciden con las del plan.
- La suite completa da `COMPUERTA_SUITE_OK 12 rojos conocidos`, dentro del máximo de 12 del plan.
- `make lint`, `make shellcheck` y `gitleaks` pasan, este último sin filtraciones.
- `red-team-fuzzer` da 0 hallazgos altos y 0 medios.
- `universal-pattern-detector` solo reporta un hallazgo bajo ya previsto: `scripts/hefesto-esquema.py:119`, del carril `desplegar-comando`, que el plan dice no tocar.

**Seguridad y alcance:** no encontré secretos en el código ni cambios fuera de alcance. Las únicas ediciones a mano son las que autoriza el plan, y `.superpowers` sale del índice en cada fusión. La revisión 3 no dejó nada pendiente, así que no hay ítems repetidos.

**Una inconsistencia en la evidencia, que no bloquea:** el registro de las líneas 186-187 de `verificacion.txt` no es posible. Repite la huella de árbol de la tarea 5 con `exit=0` después del commit de la spec, cuando HEAD ya debería dar la huella de la tarea 6. Esa línea es posterior a la ejecución y la anotación de César la cita, así que no tomé esa línea como evidencia. La verificación válida de la tarea 5 son las líneas 30-31, que están en la secuencia correcta.

El arreglo de `smoke.cmd` (lista contra texto) sigue pendiente para el carril `desplegar-smoke-argv`, como decide el plan. Hasta que se cierre, una isla generada con `hefesto desplegar --proyecto` no pasa la validación del rol.

VEREDICTO: APROBADO
