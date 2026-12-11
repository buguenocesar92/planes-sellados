# Reporte: tenant-volcado-retiro-r3

Las tareas 1 a 8 ya estaban implementadas. Las acredité con el procedimiento r2/r3: dejé la versión de la base `7415aab` de los
archivos de implementación (o quité el archivo, si es nuevo), registré el rojo con `--rojo`, restauré con
`git checkout HEAD --` y registré el verde con el mismo comando literal. No commiteé el estado de la base. Después de cada tarea
`git status` quedó limpio.

- Tareas 1 a 5, 7 y 8: rojo registrado (exit ≠ 0) y verde con exit 0. No cambié código.
- Tarea 6 (lo nuevo de r3):
  - Comprobé que el texto viejo de #41 (`:574-575`) y de #60 (`:820-829`) era literal el del archivo.
  - Actualicé solo la cadena esperada de #41 y agregué `RETIRO_MIN_HORAS=1416` y `RETIRO_EXIGIR=1` en #60. No toqué ningún
    otro test.
  - Con el filtro, `bats --count` da 87 de 88 (queda fuera solo el #10, el de sudoers/visudo-rs).
  - Rojo con los archivos de la base: 9 tests en rojo (#40, #56, #59 y #82 a #87 en la numeración filtrada). Verde: 87/87 y
    yamllint sin errores (exit 0).
  - Commit `911067d` (solo `tests/tenants-host.bats`).
- Tarea 8: el test de `hefesto-purga` sigue en `skip` hasta que se integre IC-09.
- Final local:
  - `red-team-fuzzer .`: 0 hallazgos (33 archivos).
  - `universal-pattern-detector --with-semgrep .`: 0 hallazgos, pero analizó 0 archivos, así que ese «0» no prueba nada en
    este repo.

## Pendiente (no corrido en local, según la regla del 2-dic)
- **Falta el final remoto**, es decir `gh pr checks` del PR. El CI de la cuenta personal está bloqueado por facturación y lo
  corre el arquitecto cuando vuelva.
- Lo cubre el CI del PR:
  - suite bats completa, incluido el #10 de `tests/tenants-host.bats` con el `visudo` de Ubuntu;
  - shellcheck, yamllint, ansible-lint y gitleaks del repo entero;
  - Docker.
