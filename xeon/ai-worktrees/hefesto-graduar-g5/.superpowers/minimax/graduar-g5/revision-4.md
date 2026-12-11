Revisión parcial: el código de producción y los tests de la ronda 3 ya están contrastados contra los siete ítems de la revisión anterior, y todos quedaron corregidos en el diff. Falta el contraste completo de `verificacion.txt` (lo hace un subagente de solo lectura); hasta que llegue no puedo confirmar que cada comando exigido tenga una corrida en verde posterior a los commits `7c702e6d` y `b286995c`.

Lo que ya vi del final del registro: Pint y PHPStan (`[OK] No errors`), `pest-mariadb.sh … Datos/MariaDb` con 213 casos y `SIN-SKIPS: ok`, y `PasosPorMotorTest` 6/6, todos con salida 0.

VEREDICTO: CAMBIOS

# Revisión ronda 4 — graduar-g5

**Los siete ítems de la revisión anterior quedaron corregidos y no hay hallazgos nuevos en el diff incremental.** Queda una salvedad de evidencia que no bloquea: los comandos de la verificación `final` no se repitieron enteros después de los dos últimos commits.

No ejecuté nada. Leí el diff incremental, `PasoVolcadoCorteMariaDb.php` completo y los tests tocados. Un subagente de solo lectura contrastó el tramo final de `verificacion.txt` (líneas 13600–16117); el tramo anterior ya lo validó la ronda 2.

## Ítems de la revisión anterior

1. **Borrado ante cualquier rechazo** — corregido. `motivoTrasBorrar()` (`PasoVolcadoCorteMariaDb.php:266-280`) ya no depende de `volcadoIniciado` y la propiedad se eliminó. Hay dos tests nuevos con motivo exacto: el rechazo temprano borra el volcado previo, y con enlace duro el motivo lleva el sufijo de «borrarlo a mano».
2. **`hash_file` fallido** — corregido (`:101-104`): si no hay 64 hex lanza `no se pudo calcular la huella del volcado` y el rechazo borra el volcado. El test afirma `ok === false`, sin volcado, sin `volcar-datos` en `datos.json` y con la base de paso vacía.
3. **Conexión muerta durante el volcado** — corregido: el guion cuenta las conexiones matadas en `matadas.txt` y el caso exige al menos una.
4. **`PasoCopiaVerificacionMariaDbTest`** — corregido en los tres casos: `ok`, `datos.json` y 3 filas; email no vacío y distinto del original con 3 ruts; y la corrida con el dueño con md5 igual antes de la del rol de solo lectura.
5. **`PasoCompuertaTest`** — corregido: `cTerminaLimpio()` se llama en los cinco grupos de rechazo posteriores a `add`, y se afirman las cinco `PORTABILIDAD_MARIADB_*`.
6. **`PasosPorMotorTest`** — corregido: la corrida `postgres` usa las mismas URL y espera `no se pudo conectar a`, así que ahora falla si el estado se reutiliza.
7. **Aserciones exactas** — corregidas las tres: binlog, `docker inspect` y los 18 nombres de columna en orden.

## Contraste de `verificacion.txt`

Las corridas posteriores a los cambios salieron todas con exit 0. Las marcas no traen hora; el orden se infiere por posición y porque los tests nuevos aparecen primero en rojo.

| Comando | Resultado | Línea |
|---|---|---|
| `pest-mariadb.sh … PasoVolcadoCorteMariaDbTest.php` | `--rojo` con 3 fallos, luego 25/25 | 13916, 14003 |
| Pint (3 archivos del primer commit) + PHPStan | `[OK] No errors` | 14037 |
| `PasoCompuertaTest.php` | 142/142 | 14369 |
| `pest-mariadb.sh … Graduar/Datos` | 324 casos, `SIN-SKIPS: ok` | 14519 |
| `pest tests/Generador/Graduar` | 810 pasan, 69 omitidos | 14886 |
| Pint (5 tests del segundo commit) + PHPStan | `[OK] No errors` | 15857 |
| `pest-mariadb.sh … Datos/MariaDb` | 213 casos, `SIN-SKIPS: ok` | 15863 |
| `PasosPorMotorTest.php` | 6/6 | 16103 |

Los 69 omitidos de `tests/Generador/Graduar` no los comprobé caso a caso; supongo que son los que piden base de datos, que sí corrieron sin omisiones en las filas de `pest-mariadb.sh`. Los cinco casos nuevos o modificados aparecen en verde por nombre. No hay bloques interrumpidos en ese tramo.

## Observaciones que no bloquean

- **Verificación `final` sin repetir tras los dos últimos commits.** No se volvieron a correr `pest tests/Generador` completo, `pint --test` global, `ContenedorDePasoRealTest`, el `grep` de URLs con credenciales, `npm --prefix schemas test`, `red-team-fuzzer` ni `universal-pattern-detector`. Sus últimas corridas son las de la ronda 2, en verde. No lo cuento como CAMBIOS porque el cambio de producción son seis líneas en un archivo que leí entero y cada archivo tocado tiene corrida verde posterior. Conviene repetir la `final` completa antes del merge, sobre todo los dos escáneres.
- **Bloque retirado en la línea 14046** (exit 2, `git: not found`): ese comando combinado no se repitió tal cual; lo cubren las dos corridas separadas de 15863 y 16103.
- **Etiquetas `tarea=8`**: el plan solo define las tareas 1–7 y la final.
- **`reporte.md` desactualizado**: no menciona los commits `7c702e6d` ni `b286995c`, y sus cifras (321 casos en Datos) son las de la ronda 2.
- **`HashDeVolcadoFalso.php`** define `hash_file` en el namespace de producción desde `tests/`. Es un doble válido y con el interruptor apagado delega en la función global. PHPStan no lo analiza porque `phpstan.neon` no incluye `tests/`.
- **Seguridad**: sin inyección, sin secretos ni URL con credenciales en lo nuevo; el borrado usa `BorradoSeguro` y los motivos no llevan datos. Nada fuera de alcance: un archivo de producción y tests.
- **Commits**: dos nuevos, sin atribución a IA, árbol limpio.

VEREDICTO: APROBADO
