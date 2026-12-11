# Crítica Codex 1 de registro-tls-r5 (2026-12-04 05:37, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

El plan no tiene defectos.

- **Cambio:** el texto viejo `comp = {n: 'relleno' + 'y' * 24 for i in` aparece una sola vez, en `tests/registro-tls-islas.bats:56`, así que el `assert count == 1` del guion se cumple. El valor nuevo tiene más de 24 caracteres, es distinto por cada compartido y no lleva comillas simples ni saltos de línea. Pasa el chequeo `islas_malos` de `validar.yml:697-703` y los cuatro problemas del panel en `validar.yml:858-867`.
- **Rojo:** el helper actual da el mismo valor a `pg_portal_panel_reader`, `pg_portal_reader`, `hmac_portal_n8n` y los demás compartidos de `islas/control.yml:34-42` e `islas/portal.yml:47-52`. Por eso `validar.yml:862` falla en las pruebas que esperan `status 0` (líneas 99, 107 y 156). Con `--rojo`, `verificar.sh` sale 0 y escribe `rojo=1 exit=1` como última línea (`verificar.sh:179-184`), que es lo que el guion comprueba con `tail -n 1`.
- **Verde:** las 11 suites adicionales existen. Sin el cambio, el verde falla por esas mismas 3 pruebas.
- **Coherencia:** los comandos de `verificar.sh` del guion (líneas 70, 84, 90, 93 y 96) coinciden byte a byte con los del cuerpo (36, 38, 44, 45 y 46). El objetivo `make hooks` existe (`Makefile:61`). `$SLUG` lo exporta `construir-b.py:78`.
- **Limpieza:** el cambio se hace en un archivo versionado y se commitea. El final exige el árbol limpio fuera de `.superpowers`, un solo commit sobre `e43779e` y ese único archivo cambiado.
- **Riesgos:** no hay Docker ni contacto con servidores reales; el push y el final remoto quedan para el arquitecto. No hay secretos: los valores son relleno de test. No hay bloques `codigo`, que sería lo coherente con «Sin bloques `codigo`».

No pude ejecutar nada (el hook bloqueó Bash), así que la revisión es solo por lectura.

VEREDICTO: APROBADO
