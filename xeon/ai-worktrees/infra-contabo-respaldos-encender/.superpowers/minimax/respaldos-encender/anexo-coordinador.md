# Anexo del coordinador (dev-78, 2-dic)
- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender <N|final> [--rojo] '<comando>'`, siempre con su número de tarea.
- Solo código y commits locales (`git commit --only -- <rutas>`): nunca push, merge, PR, stash ni cambio de rama.
- Sin carga en el Xeon: solo el test puntual de cada tarea; nada de suites completas, docker, builds ni installs pesados.
- Tú NO corres dentro de carga-segura: envuelve con  cada comando de test (nunca a ti mismo ni a verificar.sh entero).


# Regla del coordinador (1-dic, por un incidente): límites del constructor (OBLIGATORIA)
- PROHIBIDO usar `docker inspect`, `docker exec`, `docker logs`, `/proc/<pid>/environ` o cualquier inspección de contenedores
  o procesos que no haya creado este carril. Los únicos contenedores permitidos son los efímeros que levanta este carril,
  con nombre propio del carril, claves al vuelo por `--env-file` 0600 (borrado al terminar) y puertos publicados solo en 127.0.0.1.
  Si el plan no los usa, docker queda prohibido del todo.
- PROHIBIDO leer variables de entorno, `.env`, sops descifrado o credenciales de otros servicios o sesiones.
- PROHIBIDO editar `verificacion.txt` a mano: sale íntegro de `verificar.sh`. Tampoco `revision-*.md`, `base.txt` ni la skill.
- El motor de pruebas del carril es el que fija el plan (bats/pest). No se cambia.
- Si algo exige violar estas reglas, escribe `bloqueo.md` con la causa y detente.

# Ronda 2 (1-dic, revisión 2: CAMBIOS) — OBLIGATORIA
Bug: el manifiesto se sube con un segundo `restic backup` (respaldo:324), creando un snapshot sin el dump; la
restauración toma el último snapshot (respaldo:585) y falla en hefesto-restauracion:171.
1. PRIMERO el test que lo reproduce, en ROJO contra el código actual (regístralo con `verificar.sh … 3 --rojo`):
   - en `tests/respaldos-conteos.bats` (stub de restic que registra cada `backup` y sus rutas/stdin-filename): una corrida
     de `respaldo` produce EXACTAMENTE un `restic backup` por base, y ese único snapshot incluye el dump y el manifiesto;
   - en `tests/integracion/restauracion-desechable.bats` (contenedores propios del carril): tomar el ÚLTIMO snapshot
     (`restic snapshots --latest 1`), comprobar que contiene el `.dump` y el manifiesto, restaurarlo y que los conteos
     coincidan.
2. Corrección: dump y manifiesto en UN snapshot, sin escribir el dump en el disco del host (por ejemplo, ambos al mismo
   `restic backup` desde un directorio tmpfs efímero del contenedor, o un tar por stdin con `--stdin-filename`). Nada de
   dumps en claro en disco persistente.
3. Vuelve a correr en verde las verificaciones de las tareas 3 y 5 y `final` con `verificar.sh`. No toques
   `verificacion.txt` a mano.

# Regla de César (2-dic 02:30): nada de carga en el Xeon; la verificación pesada la hace el CI de GitHub — OBLIGATORIA, MANDA SOBRE EL PLAN
Cita: «nada de carga en este xeon nunca más, todo por github, solo construcción de código».
- En local corre SOLO el test puntual de cada tarea (el archivo de test que nombra su línea de verificación, p. ej.
  `bats tests/<archivo>.bats` o `pest tests/.../<Archivo>Test.php`), con `verificar.sh <slug> <N> [--rojo] '<cmd>'`.
  Tú NO corres dentro de `carga-segura`: el comando de test va envuelto, `verificar.sh <slug> <N> '~/bin/carga-segura <nombre> -- bats …'`.
  Nunca envuelvas a un constructor ni subas `CARGA_MAX` (regla del coordinador, 2-dic: interbloqueo de cupos).
- PROHIBIDO en local: `make test` o cualquier suite completa, PHPStan completo, E2E/Playwright, docker (incluidos los
  tests de integración con Docker real: quedan en `skip` y NO se corren), builds de imagen, `composer install/update`
  o `npm install` pesados, ansible-lint/yamllint/`make shellcheck`/`make secretos` de todo el repo.
- Las verificaciones del `## Final` del plan que caen en esa lista NO las corres: las cubre el CI del PR (bats completo,
  yamllint, ansible-lint, shellcheck, gitleaks, PHPStan, Pest). En `final` solo registras, sobre el último commit:
  `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (la compuerta los exige).
- Si una tarea exigía Docker o una suite para su verde, registra su test puntual con stubs y anota en `reporte.md` qué
  verificación queda para el CI o para la máquina destino.
- El arquitecto empuja la rama, abre el PR y registra la evidencia final del CI con
  `verificar.sh <slug> final 'gh pr checks <N> --watch --fail-fast -R <dueño>/<repo>'`. Tú nunca haces push ni PR.

# Ronda 2 sin Docker en el Xeon (2-dic) — OBLIGATORIA
- La verificación de integración de la Tarea 3 con `RESPALDOS_INTEGRACION_DOCKER=1` y la comprobación `docker ps … `
  quedan FUERA: no las corras. El test de integración se conserva tal cual (con su `skip`) y el runbook dice que se
  corre en la VPS de restauración desechable, no en el Xeon.
- El test que reproduce el hallazgo de la revisión 2 (manifiesto en una instantánea aparte) va con los stubs de restic
  y docker: una sola llamada a `restic backup` por base, cuya instantánea contiene el `.dump` y el manifiesto, sin dejar
  el volcado en el disco del host. Rojo primero contra el código actual, luego verde.
- Vuelve a correr en verde, con `verificar.sh`, los tests puntuales de las tareas 3 y 5 y los dos escáneres en `final`.

# Ronda 3 (2-dic): el CI de GitHub del PR #71 falla en tests que el carril no corrió — OBLIGATORIA
La rama ya trae mezclada `origin/feature/hefesto-desplegar` (que a su vez trae main) y el plan salió del índice
(commit b9042c6, lo exigía tests/gitignore.bats; NO lo vuelvas a agregar). Corrige SOLO esto, cada uno con su test en
rojo primero (corre únicamente el test puntual, con `bats -f '<nombre>' tests/<archivo>.bats`):
1. `tests/hefesto-islas.bats:198` («barrido: los 27 tests de la base están clasificados…»): falla con
   «sin clasificar: respaldos-adicionales-contabo.bats». Clasifica ese test nuevo donde corresponda según el criterio del
   propio test (lee el bloque de la clasificación); no cambies el criterio.
2. `tests/hefesto-islas.bats:179` («migración: islas_lista después … es estructuralmente igual a la de a318168»): el
   AssertionError lista `respaldos_activo`, `respaldos_r2_bucket_lock_dias`, `respaldos_repos_adicionales`,
   `respaldos_restaurar_activo`, `respaldos_supabase_uuid` (y `islas_firma_saltar`, que NO es de este carril: no la toques;
   si el test sigue fallando solo por ella, anótalo en reporte.md). Las claves `respaldos_*` son cambios intencionales de
   este carril: decláralas como diferencias esperadas del modo más acotado que el test permita (lista explícita con
   comentario «respaldos-encender, 2-dic»), sin aflojar la comparación de islas_lista.
3. `tests/multi-servidor.bats:161` («sin SERVIDOR, vmi3479100 resuelve las mismas variables no secretas que antes»):
   misma causa; agrega las claves `respaldos_*` cambiadas por este carril a las diferencias permitidas de ese test, con su
   comentario, sin tocar el candado de secretos ni BASE_SECRETOS.
Verificaciones (con `verificar.sh respaldos-encender <N>`): usa N=6 para estas tres, un rojo y un verde por test, y en
`final` solo los dos escáneres. El CI completo lo corre GitHub.
