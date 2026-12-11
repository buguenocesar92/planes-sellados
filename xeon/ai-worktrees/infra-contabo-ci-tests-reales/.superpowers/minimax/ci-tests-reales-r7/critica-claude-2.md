# Crítica Codex 2 de ci-tests-reales-r7 (2026-12-04 11:03, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

No encontré defectos reales en el plan `ci-tests-reales-r7`.

- **Guardas:** las 10 que cita están en las líneas indicadas: `docker.bats` 46, 76 y 90; `coolify.bats` 266, 273, 294, 305 y 344; `firewall.bats` 26; `vpn-acceso-firewall.bats` 146. Todas están dentro de `@test`, no en `setup_file`. El patrón nuevo no encuentra nada más en `tests/`, y el propio `ci-tests-reales.bats` no se autodetecta.
- **Conteos:** fuera de `ci-tests-reales.bats` hay hoy 25 líneas con `saltar_o_fallar "`, repartidas en 3+1+2+5+2+6+2+4. Con las 10 nuevas suman 35. Los mensajes nuevos («sin docker…», «sin dockerd…», «sin unshare…») encajan en el patrón de la línea 15.
- **Reemplazos en Python:** las tres cadenas de `ci-tests-reales.bats` (líneas 10, 15 y 16–17) aparecen exactamente una vez cada una, también tras aplicar el reemplazo anterior. Los `\n` llegan bien a Python porque el heredoc va entre comillas (`'PY'`). Los `assert count` (1, 2, 5, 1, 1) coinciden con el árbol.
- **Rojo:** falla por el motivo pedido. El `grep` encuentra las 10 líneas, `status` vale 0 y se ejecuta `echo "$output"; false`. La salida pasa por tubería, así que bats usa el formato TAP con el prefijo `# `. `verificar.sh` termina con `### VERIFICAR fin … rojo=1 exit=1`, que es lo que comprueban las líneas 106 y 108. El `awk` toma el último bloque.
- **Verde:** no pasaría sin el cambio, porque el `grep` ampliado y los conteos de 35 lo impiden.
- **Comandos de `verificar.sh`:** los del guion son idénticos a los del cuerpo (37↔105, 46↔141, 47↔143, 49↔145, 55↔151, 56↔154, 57↔157), y el commit también (51↔147).
- **Resto:**
  - `make hooks` existe.
  - `$SLUG` lo define `construir-b.py`.
  - En local no se usa docker: `bats --count` solo preprocesa y los tests de guardas no lo tocan.
  - No contacta servidores reales; el final remoto queda fuera del guion.
  - No hay secretos ni restauraciones pendientes.
  - El bloque 1 no es reanudable, pero el plan ya lo dice.

VEREDICTO: APROBADO
