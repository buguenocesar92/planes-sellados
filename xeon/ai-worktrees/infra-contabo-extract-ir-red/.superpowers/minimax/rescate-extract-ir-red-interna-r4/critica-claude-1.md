# Crítica Codex 1 de rescate-extract-ir-red-interna-r4 (2026-12-04 07:11, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

No encontré defectos reales en el plan de r4.

- **Referencias.** En el worktree, HEAD (`feature/rescate-extract-ir-red-interna`) apunta a `6eff16dedc7c…` y `origin/feature/hefesto-desplegar` apunta a `f14f80544923…`, como dice el plan. El orden que exige el log (`5e976e1 … 6c8e56b`) es el de `git log` de esos cinco commits, del más nuevo al más antiguo. No pude ejecutar git porque el hook lo bloquea, así que no confirmé que esos cinco sean los únicos commits sin merge en el rango. Eso lo comprueba el propio bloque final.
- **Comandos de `verificar.sh`.** Los del guion coinciden literalmente con los del cuerpo: la línea 56 con la 25, la 58 con la 26, y la 63, 66 y 69 con la 30, 31 y 32. El chequeo `tail -n 1 … | grep -qF 'exit=0'` sirve, porque `verificar.sh` termina siempre con `### VERIFICAR fin … exit=<rc>` (verificar.sh:179).
- **Archivos y herramientas.** Existen las cinco `.bats` citadas, `tests/red-interna.bash` y `roles/islas/files/isla-desplegar`. Los objetivos `make hooks` (Makefile:61) y `make shellcheck` (Makefile:96) también existen. `sesion estado` siempre sale con 0, así que la tarea 0 no se corta por un marcador ajeno.
- **Docker.** El plan tiene su sección `## Docker permitido`. Sin `CI=true`, `guarda_paridad` (red-interna.bash:42) hace `skip` antes de llamar a `docker`, así que en local nada toca Docker. Con `CI=true` falla si falta Docker, en vez de saltarse el test, y el final remoto lo exige (línea 39).
- **Árbol, rojos y verdes.** No hay bloques de código ni commits, así que ninguna restauración puede dejar el árbol sucio. El único archivo que escribe el ejecutor es `construccion-b.log`, dentro de `.superpowers/`, que queda excluido de la comprobación de `git status`. Al no haber cambio, no aplican rojos ni verdes que pasarían sin él.
- **Secretos y servidores.** No hay fugas de secretos. El guion no contacta servidores reales: lo remoto (`gh`) está solo en el «Final remoto» del arquitecto, sin bloque guion.

VEREDICTO: APROBADO
