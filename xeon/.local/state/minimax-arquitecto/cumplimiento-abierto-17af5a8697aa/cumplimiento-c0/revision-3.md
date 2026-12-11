Ronda 3: apruebo. El diff incremental está vacío (no hay cambios desde `df8c77f`), así que releí el código actual para confirmar los tres ítems de la revisión anterior y contrasté el final de `verificacion.txt`.

## Ítems de la revisión anterior

1. **`privado/sala-limpia/caja.sh:40` — segmento `.` en `montajes.conf`: corregido.** La línea rechaza cualquier ruta con un segmento `.` antes de mirar las zonas vedadas. `privado/pruebas/caja.bats:133` suma `ro ~/.`, `ro ~/./.ssh`, `ro ~/./Dev` y `ro ~/.config/.` al bucle que exige salida 2 y nombrar la línea.

2. **`bin/comprobar-dco:12` — rango inválido: corregido.** `git rev-list` corre en una asignación con `|| { …; exit 2; }` y el bucle lee de `<<< "$commits"`; el rango vacío válido sigue saliendo 0. `tests/Higiene/ComprobarDcoTest.php:102` usa `no-existe..main` y exige salida 2.

3. **`herramientas/Guardia/ReglaUrlNoReservada.php:31-52` — `false` de `preg_*` y guion bajo: corregido.** Un `null` de `preg_replace` o un `false` de cualquiera de los dos `preg_match` lanza `RuntimeException`, que `ReglaPorLinea::examinar` (líneas 23-27) convierte en `línea no examinable`. El patrón del host admite `_`, y `tests/Herramientas/Guardia/ReglasTest.php:70` exige el detalle exacto `srv_interno`.

## Verificación

- **Rojo previo del ítem 3:** el test de `srv_interno` falló con exit 1 antes del arreglo (`verificacion.txt:4088-4113`).
- **Suite final:** 148 tests en verde, PHPStan `[OK] No errors`, pint y `composer audit` limpios, exit 0 (`verificacion.txt:4688-4696`).
- **Privado:** bats 40/40, `guardia-privada`, `actionlint` y la guardia pública, exit 0 (`verificacion.txt:4697-4744`).
- **Corrida intermedia en rojo:** la suite final falló una vez por PHPStan (`identical.alwaysFalse` en la línea 42). El código actual ya no trae esa comparación, y `phpstan.neon` no figura en los commits de arreglo.
- **Sin omitidos:** en el tramo final del registro no hay `not ok`, `FAIL` ni tests omitidos.

## Para el arquitecto (no son ítems del constructor)

- **Lo que no se repitió tras los arreglos:** MariaDB, Postgres, `red-team-fuzzer` y `universal-pattern-detector`. Sus salidas en verde son de la ronda 1; los tres arreglos no tocan `tests/Integracion`, `src/` ni la conexión.
- **Sigue abierto para C1:** la caja se puede reconfigurar desde adentro, porque el repo se monta escribible y con él `caja.sh`, `montajes.conf`, `entorno.conf` y `.git/`.
- **Alcance:** los tres commits de arreglo tocan solo los seis archivos esperados, con mensajes en español y sin atribución a IA. `archivos.txt` lista además `.superpowers/minimax/cumplimiento-c1/plan.md` y `vectores-bitacora-v1.json`, que no aparecen en ningún commit de `log.txt`; no los abrí, los tomo por material tuyo.

VEREDICTO: APROBADO
