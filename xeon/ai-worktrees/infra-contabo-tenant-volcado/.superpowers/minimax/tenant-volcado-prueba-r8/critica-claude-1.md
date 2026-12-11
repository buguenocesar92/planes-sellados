# Crítica Codex 1 de tenant-volcado-prueba-r8 (2026-12-04 07:09, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

No encontré defectos que bloqueen el plan.

**Lo que comprobé (solo leyendo archivos; no ejecuté nada):**
- **Anclas.** Todos los reemplazos exactos de los bloques python calzan una sola vez con el código actual: `validar.yml:112-113`, `:123-124` y `:132-133`; `acciones.sh:376-377` y `:395`; `tenant-retire-dump:19`, `:117` y `:133-134`; `tenant-retire-verify:6-8`, `:15`, `:37` y `:53-54`; `README.md:1030`, `:1140-1141` y `:1148-1149`; y los tests `acciones-retiro-verificar.bats:55`, `:58-60` y `:71`, más los anclajes de `acciones-retiro-lib.bats:37`, `tenants-host.bats:1158` y `acciones-retiro-volcado.bats:65`. Los ayudantes que usan los tests nuevos existen: `con_lib`, `validar`, `con`, `R2R_OK`, `PREF`, `volcar_acme` y `$HEFESTO_CONF/retiro-r2.env`.
- **Rojos.** En la Tarea 1 fallan 3 tests y en dos sale «aceptó otro-bucket», porque hoy la regex acepta el nombre. En la Tarea 2, con el código viejo, salen así:
  - listado truncado y estado sin bytes: dan `ok`;
  - manifiesto truncado: da `manifiesto_alterado`;
  - el test del volcado: el estado no tiene `listado_bytes`;
  - el test del README: el texto todavía no está.
  
  Son exactamente 5. Los dos tests ajustados pasan con el código viejo. El cambio de `"retiro"` a `"RETIRA"` conserva el tamaño y altera la huella, así que da `manifiesto_alterado`.
- **Verdes.** Ninguno pasa sin el cambio. `volcado_vacio` registra ahora `manifiesto_bytes`, y el listado no se toca. El test existente que usa el mismo bucket para retiro y exportaciones sigue fallando por `:129-130`.
- **Comandos.** Los de `verificar.sh` del guion coinciden letra por letra con los del cuerpo del plan. El bloque se lee bien con el formato real de `verificar.sh`: marcas `### VERIFICAR inicio/fin` y `--rojo` invertido. El target `make hooks` existe. La lista final de 10 archivos está bien ordenada con `LC_ALL=C`.
- **Límites.** No hay Docker, ni `gh`, ni ssh ni secretos en los bloques `guion`. El final remoto con `gh` queda fuera del guion. Los commits usan `--only` con sus rutas exactas.

**Nota menor, sin objeción:** `plan.md:191-192` dice que un hallazgo preexistente de los escáneres «se anota en reporte.md». En cambio, el bloque `tarea=final` (`:557-559`) corre con `bash -e`, así que una salida distinta de 0 lo para con `bloqueo.md`. Ante un hallazgo el guion se detiene en vez de seguir, que es lo seguro, y en la prueba en seco los escáneres no encontraron nada. Solo el texto queda impreciso.

VEREDICTO: APROBADO
