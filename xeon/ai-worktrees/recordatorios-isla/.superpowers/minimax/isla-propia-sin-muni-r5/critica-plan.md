Revisé el plan contra el código y la evidencia de la r4: `verificacion.txt` de la r4, `ci-github.sh`, `ci.yml`, `.gitignore` y el brief de carriles. Lo que sí está bien:

- La lógica del 4b nuevo coincide con el formato real de la salida de Pest. El bloque 4b-bis de la r4 terminó con `exit=0` con `103 warnings, 6 passed` (r4 `verificacion.txt:397-400`).
- El formato TSV que busca 7b es el que emite `ci-github.sh:213`.
- Los cuatro nombres de job salen de `ci.yml:19,128,159,348`.
- `.superpowers/` está ignorado (`.gitignore:61`).
- En el repo solo hay dos workflows, `ci.yml` e `imagen.yml`.

Objeciones:

1. **7b puede volver a dejar evidencia imposible de poner en verde, igual que en la r4.** El plan solo dice «cuando 7a ya terminó», no que haya terminado bien. `ci-github.sh` sale 1 si algún check falla (`:227-228`), 124 si se acaba el tiempo (`:255`), 4 si no hay checks (`:252`) y 2 si falla la API (`:239`, `:247`). En cualquiera de esos casos 7b queda en rojo en `verificacion.txt` y la compuerta obliga a una r6.
   - **Corrección:** «7b se corre solo si 7a salió con 0. Con cualquier otra salida: no correr 7b, escribir `bloqueo.md` con la salida de 7a y PARAR».

2. **La autorización que se cita pone una condición previa que el plan se salta.** El brief, en «Publicar», dice «**solo con APROBADO** y verificación final verde» (`brief-carril.md:33`). El plan hace push y abre el PR (pasos 5 y 6) antes de `revisar` (paso 8).
   - **Corrección:** decir explícitamente que el push y el PR en borrador son el paso «Suites en GitHub» de la skill, que necesita el commit publicado para la CI, y que no son la publicación del brief. Esa publicación (`gh pr ready`) queda solo después del APROBADO.
   - Si no se acepta esa lectura, invertir el orden: `revisar` con la evidencia local y, después, push, PR y CI.

3. **El marcador de sesión ajeno no detiene el trabajo.** El paso 0.1 solo dice que hay que «mirar log/status» si el marcador es ajeno. El brief manda saltar la fila si hay un marcador ajeno de hoy con PID vivo (`brief-carril.md:11`).
   - **Corrección:** «Si hay marcador ajeno de hoy y `ps -p <PID>` lo da vivo: no tocar nada, escribir `bloqueo.md` y PARAR».

4. **El plan no contempla que la rama o el PR ya existan.** Si la r4 u otra sesión ya publicó `ci/isla-propia-sin-muni`, `gh pr create` falla, y el push puede salir non-fast-forward.
   - **Corrección:** antes del paso 5, correr `git -C … ls-remote hefesto refs/heads/ci/isla-propia-sin-muni` y `gh pr list -R Hefesto-spa/recordatorios --head ci/isla-propia-sin-muni --state all --json number,state,isDraft`.
     - Si ya hay un PR abierto, reutilizarlo con `gh pr edit --body-file`, sin crear otro.
     - Si la rama remota tiene otro SHA que no es ancestro de `d77718c`, escribir `bloqueo.md`.
     - Nunca usar force-push.

5. **La comprobación del pin en el paso 4 puede bloquear sin motivo.** `repos/actions/checkout/commits/v7` resuelve la etiqueta mayor `v7`, que se mueve. Si salió una v7.x.y después del pin, el SHA cambia aunque `3d3c42e…` siga siendo un commit legítimo de v7, y se bloquea el push.
   - **Corrección:** `gh api repos/actions/checkout/compare/3d3c42e5aac5ba805825da76410c181273ba90b1...v7 --jq .status`, aceptando `identical` o `ahead`. Así se comprueba que el pin está en la línea de v7. El valor que se compara no es secreto.

6. **El filtro del `pr.md` (paso 6) es corto para un repo con candado de probidad.** No busca «Graneros» ni rutas locales, y el plan pide volcar «la evidencia» en el cuerpo de un PR que se publica.
   - **Corrección:** ampliar el grep a `! grep -niE 'graneros|vps-municipal|GH_PAT_MUNI|secretos-graneros|muni-graneros/|laravel-muni-|Muni\\\\|/home/|\.local/state' pr.md`.
   - Exigir que la evidencia vaya resumida (comandos y exit codes), sin pegar `focal.txt` ni `verificacion.txt`.

7. **La condición de éxito de 7b no coincide con lo que dice el plan.** El texto dice que basta con que los cuatro jobs de `CI` salgan en `success`. Pero el comando también exige `rc=0` de `ci-github.sh`, que falla ante cualquier check no verde del commit, incluidos checks ajenos al workflow.
   - Además, `Trivy (vulnerabilidades)` lleva `continue-on-error: true` a nivel de job (`ci.yml:133`), y entonces su check run puede salir `failure` aunque el workflow quede verde.
   - **Corrección:** dejar escrito que el criterio es «todos los checks del SHA verdes, y los cuatro en `success`». Si Trivy sale `failure`, se escribe `bloqueo.md` (no se reinterpreta).

8. **No hay una regla para saber cuándo el arquitecto terminó el paso 0.** Si el constructor arranca con el HEAD todavía en `8a94c75` (estado actual del worktree), el paso 1 de la Tarea 1 sale 1. Eso deja un rojo permanente en el par (1, cmd1), con el mismo problema de la r4.
   - **Corrección:** el arquitecto deja `.superpowers/minimax/isla-propia-sin-muni-r5/paso0.ok` con el SHA de HEAD, y el constructor comprueba ese archivo **fuera de `verificar.sh`** antes del primer comando. Si falta o no coincide, escribe `bloqueo.md` y PARA, sin correr nada en `verificar.sh`.

CRITICA: OBJECIONES
