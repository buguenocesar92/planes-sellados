# infra-contabo: rotacion-islas (2026-11-16) — APROBADO (Codex + Gemini, rondas 3 y 4)

Objetivo: que la política de rotación de secretos cubra los secretos de las islas rootless (los 11 que exige el
ejemplo de calify, la clave restic, la credencial compartida del registro y las credenciales R2 de un repo de isla),
con ruta, consumidor, rotación, reinicio, verificación y rollback por fila.

- Tarea 1: `tests/rotacion-doc.bats` suma el test de contrato que lee solo `docs/islas-calify-ejemplo.yml` y la tabla
  Markdown, y falla nombrando los secretos requeridos que no tienen fila. El rojo quedó registrado con la lista de los
  11 nombres, antes de tocar la documentación.
- Tarea 2: `docs/rotacion-secretos.md` conserva sus cinco columnas y añade 14 filas (los 11 secretos de la isla, la
  clave restic `isla-<slug>`, la credencial de lectura del registro y las credenciales R2 del repositorio), cada una con
  ruta, consumidor, rotación, reinicio, verificación y rollback. La sección nueva documenta dónde vive cada secreto
  (rutas, sin valores), los contratos `make isla-secretos` / `make isla-secreto-pegar` / apply / `isla-desplegar`, el
  orden obligatorio de la clave restic, y las advertencias destructivas de `APP_KEY` y de la clave restic. Todo lo que el
  repo no respalda (SQL de cambio de contraseña efectiva, bucket y prueba S3, creación y revocación del token de
  Cloudflare, periodicidades) queda marcado `NO VERIFICADO`.
- Tarea 3 (ítem repetido de la revisión): la evidencia compara contra la base `c8bf427b98e5ab5290fefc1abf9539689600de70`,
  no contra el árbol de trabajo (que está limpio por el commit por tarea).

Verificación (salidas reales en `verificacion.txt`):
- `bats tests/rotacion-doc.bats` → rojo antes de la documentación (`faltan filas:` con los 11 nombres) y luego `1..6`,
  seis `ok`.
- `make test` → 1323/1323 verde, ningún `not ok`.
- `make lint` → exit 0: yamllint, ansible-lint (0 fallos, 0 avisos), shellcheck y gitleaks (530 commits, sin fugas).
- `ansible-playbook --syntax-check` de los 5 playbooks → todos correctos.
- `git diff --check` (árbol e histórico contra la base) → sin salida, exit 0.
- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO, 0 BAJO.
- Alcance: el diff contra la base contiene exactamente `docs/rotacion-secretos.md` y `tests/rotacion-doc.bats`, y mide
  19.725 bytes (bajo el límite de 20 KiB del plan).

Commits: `be4d6ec` (candado TDD) y `67b031e` (política de islas), sobre la base `c8bf427`. Rama local
`feature/minimax-rotacion-islas` en el worktree `/tmp/ai-worktrees/infra-contabo-rotacion-islas`. Sin push ni merge: el
plan los deja fuera de alcance.

Nota de entorno: una corrida de `make test` abortó por un fallo del andamiaje de bats (el directorio temporal bajo `/tmp`
desapareció; ningún test falló) y otra fue cortada por el límite de tiempo del harness. La corrida definitiva, con
`BATS_TMPDIR` privado, terminó 1323/1323 en verde y es la que figura en la evidencia.
