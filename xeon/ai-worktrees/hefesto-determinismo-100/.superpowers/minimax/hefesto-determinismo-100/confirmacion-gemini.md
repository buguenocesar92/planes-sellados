revisor=agy cuenta 2 (directo, bwrap solo lectura) casa=Google/Gemini modelo=gemini-4-carbon-high
fecha: 2026-12-09T11:49:20-03:00 contexto: git archive HEAD 647919b + .superpowers/minimax/hefesto-determinismo-100/plan.md .superpowers/minimax/hefesto-determinismo-100/checklist-otra-casa.md .superpowers/minimax/hefesto-determinismo-100/diff-7f7b9b1-647919b.patch .superpowers/minimax/hefesto-determinismo-100/verificacion.txt
---
1: OK
2: FALLA — skills/minimax-con-arquitecto-claude/scripts/determinista/estado.sh:47 — `_redis_separar` inicializa `REDIS_PUB="$REDIS_URL"` (línea 44) y solo separa credenciales si calza `^(rediss?)://([^:@/]*):([^@/]*)@(.+)$`; con URLs válidas sin `:` (`redis://clave@host:puerto`, que `redis-cli -u` autentica con `AUTH clave`), o contraseñas con `/` (p. ej. base64) o `@`, la contraseña queda en `REDIS_PUB`, viaja en claro en el `argv` de `redis-cli -u` (`ps`, líneas 71-73) y se imprime en claro por `stderr` en `_redis_mascarado` (`redis://***@clave@host`, líneas 57-58).
3: OK
4: OK
5: OK
6: OK
7: OK
8: OK
9: OK

Otros hallazgos de fondo:
- skills/minimax-con-arquitecto-claude/scripts/determinista/estado.sh:71 — `redis-cli` se invoca sin `-e`: cuando Redis responde `PONG` al `PING` pero rechaza comandos con error de protocolo (`-OOM`, `-MISCONF`, `-READONLY`, `-NOPERM`), `redis-cli` sale con código `0`; `_lock_redis` (líneas 150-152) interpreta el error como lock ocupado (`1`) en vez de caer a disco (`2`), y `_set_redis` (línea 242) descarta stdout y da por guardada una escritura rechazada.
- skills/minimax-con-arquitecto-claude/scripts/determinista/mant/locks-vencidos.sh:17 — carrera TOCTOU contra `_lock_disco`: lee `expira` y ejecuta `rm -f "$meta"` (línea 20) sin tomar `flock` sobre `"${meta%.meta}.lock"`; si otro proceso adquiere el lock vencido y reemplaza `.meta` entre la lectura y el `rm -f`, el limpiador borra un lock recién tomado y rompe la exclusión mutua.
- skills/minimax-con-arquitecto-claude/tests/det-ronda.bats:122 — `ro5` pasa aunque `ronda.sh paquete` borre o modifique `verificacion.txt`: en el setup del test `verificacion.txt` no existe, ambos `sha256sum ... 2>/dev/null` devuelven vacío y `[ "$antes" = "$despues" ]` (línea 129) evalúa `[ "" = "" ]`.
- skills/minimax-con-arquitecto-claude/tests/det-invariantes.bats:52 — `di3` pasa con una implementación incorrecta: solo busca si `<<'EOF'` apareció en alguna línea anterior a `systemctl --user (enable|start)` (`1..numero-1`), sin comprobar que el heredoc no se haya cerrado ya con `EOF`; un `systemctl --user enable` real después de `EOF` pasa el test en verde.
- skills/minimax-con-arquitecto-claude/tests/det-bordes.bats:361 — la guarda `^a:rediss?://[^ ]*:[^ ]*@` (igual en `skills/minimax-con-arquitecto-claude/tests/det-estado.bats:282`) exige `:` antes de `@`, por lo que tampoco detectaría credenciales `redis://clave@host` filtradas al `argv`.

VEREDICTO: CAMBIOS
--- rc=0
