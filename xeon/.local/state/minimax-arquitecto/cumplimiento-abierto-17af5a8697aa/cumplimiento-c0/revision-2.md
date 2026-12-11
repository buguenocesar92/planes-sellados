Ronda 2: los tres ítems de la revisión anterior quedaron corregidos y no encontré problemas nuevos en el diff incremental.

## Ítems de la revisión anterior

1. **`privado/sala-limpia/caja.sh:40` — segmento `.` en `montajes.conf`: corregido.** Está la línea pedida, que rechaza cualquier ruta con un segmento `.`. `privado/pruebas/caja.bats:132-133` suma los cuatro casos (`ro ~/.`, `ro ~/./.ssh`, `ro ~/./Dev`, `ro ~/.config/.`) al bucle que exige salida 2 y nombrar la línea. Hay rojo previo (`bats … --filter peligrosos`, exit 1) y verde después (exit 0).

2. **`bin/comprobar-dco:12` — rango inválido: corregido.** `git rev-list` corre ahora en una asignación con `|| { …; exit 2; }` y el bucle se alimenta con `<<< "$commits"`. El rango vacío válido sigue saliendo 0, y su test sigue en verde. El test nuevo en `tests/Higiene/ComprobarDcoTest.php:102` usa `no-existe..main` y exige salida 2, con rojo previo (exit 1) y verde después.

3. **`herramientas/Guardia/ReglaUrlNoReservada.php:31-52` — `false` de `preg_*` y guion bajo: corregido.** Un `null` de `preg_replace` o un `false` de cualquiera de los dos `preg_match` lanza `RuntimeException`, que `ReglaPorLinea::examinar` convierte en `línea no examinable`. El patrón del host admite `_`. El test en `tests/Herramientas/Guardia/ReglasTest.php:70` exige el detalle exacto `srv_interno`, con rojo previo (exit 1) y verde después.

## Verificación

Contrasté `verificacion.txt` con el diff y los tests:

- **Suite final tras los arreglos:** 148 tests (uno más que en la ronda 1, el del DCO), PHPStan `[OK] No errors`, pint y `composer audit` limpios, exit 0.
- **Privado:** bats 40/40, `guardia-privada`, `actionlint` y la guardia pública, exit 0.
- **Corrida intermedia en rojo:** la suite final falló una vez por PHPStan (`identical.alwaysFalse` en `ReglaUrlNoReservada.php:42`). Lo resolvieron quitando la comparación redundante `$host === ''`, sin `ignoreErrors` ni línea base; el host vacío lo sigue descartando el patrón.
- **Sin omitidos:** desde la línea 4089 del registro no hay `not ok`, `FAIL` ni tests omitidos.

## Para el arquitecto (no son ítems del constructor)

- **Lo que no se repitió tras los arreglos:** las corridas de MariaDB y Postgres, `red-team-fuzzer` y `universal-pattern-detector`. Sus salidas en verde son de la ronda 1. Los tres arreglos no tocan `tests/Integracion`, `src/` ni la conexión, y los revisé a mano. Los escáneres ya cubrían poco en la ronda 1, así que su salida 0 sigue sin decir nada del carril.
- **Sigue abierto para C1:** la caja se puede reconfigurar desde adentro, porque `caja.sh`, `montajes.conf`, `entorno.conf` y `.git/` quedan escribibles. El ítem 1 cierra el salto por texto, no ese problema.
- **Sin cambios fuera de alcance:** tres commits, uno por arreglo, en español y sin atribución a IA; no hay secretos, remoto ni push.

VEREDICTO: APROBADO
