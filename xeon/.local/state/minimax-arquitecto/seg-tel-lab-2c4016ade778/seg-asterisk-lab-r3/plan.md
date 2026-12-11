# seg-asterisk-lab-r3 — el troncal GTD solo acepta al SBC, la firma cubre método y ruta, y sin CDR de números

Worktree `/home/cesar/ai-worktrees/seg-asterisk`, rama `feature/telefonia-1511-lab-asterisk`, base = HEAD actual. Sin push. Hallazgos de la segunda casa (Opus, `~/ai-worktrees/_logs/opus2-asterisk-lab.md`).

## Diagnóstico

1. **[ALTO] Troncal abierto.** `infra/asterisk/templates/pjsip.conf.tpl:91`: el endpoint `gtd-trunk` no tiene `auth` y usa el `identify_by` por defecto (`username,ip`). Cualquier equipo de la red Tailscale entra a `from-gtd` sin clave.
2. **[ALTO] ACL demasiado amplia.** `infra/asterisk/templates/acl.conf.tpl:5` tiene `permit=100.64.0.0/10`, que abre el troncal a **toda** la red Tailscale.
3. **[MEDIO] Firma reutilizable.** `infra/asterisk/scripts/lib-firma.sh:15` no incluye el método ni la ruta en la firma: una firma válida de `/evento` sirve para `/finalizar`.
4. **[MEDIO] Números de origen guardados sin plazo.** `infra/asterisk/templates/modules.conf.tpl:2` (y `Dockerfile:10`) dejan activos `cdr_csv`, `cdr_custom` y `cel_custom`, que guardan los números de origen sin plazo (Ley 21.719).
5. **[MEDIO, test] `! grep` que no se evalúa.** En `infra/asterisk/tests/dialplan.bats:81` y `infra/asterisk/tests/hook.bats:96`, un `! grep` que no es la última línea del test no se evalúa en bats.
6. **[BAJO]** `infra/asterisk/entrypoint.sh:27` no valida el formato de `GTD_DID` ni de las IP antes de `envsubst`.
7. **[BAJO] HTTP permitido.** `lib-firma.sh:18` acepta `http://` en `TELEFONIA_URL_BASE`, y el cuerpo lleva `telefono_origen`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es configuración y scripts.

## Tarea 1 — El troncal solo acepta al SBC

1. **Tests primero (rojo)**, en `infra/asterisk/tests/dialplan.bats` o en un `pjsip.bats` nuevo, sobre las plantillas renderizadas con un `.env` de prueba:
   - **(t1)** `gtd-trunk` tiene `identify_by=ip`.
   - **(t2)** `acl.conf` renderizado **no** contiene `100.64.0.0/10` ni ningún `/8`, `/10` o `/16`. Solo permite `GTD_SBC_IP/32`.
   - **(t3)** Con `GTD_SBC_IP` vacía (laboratorio), el troncal **no** acepta a nadie: `deny=0.0.0.0/0` sin `permit`, o el endpoint no se crea. Elegir y documentar.
   - **(t4)** Prueba de humo en el contenedor: `pjsip show identifies` (o equivalente) muestra solo la IP del SBC, o nada en el laboratorio.

   Usar `run ! grep …` o `[ … ]`; **nunca** un `! grep` suelto en una línea que no es la última.
2. **Implementación:** `identify_by=ip` en `gtd-trunk`. ACL `deny=0.0.0.0/0` + `permit=${GTD_SBC_IP}/32` solo si la variable no está vacía; vacía, sin `permit`. Los anexos 101/102/999 siguen con `auth` de clave larga.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-asterisk-lab-r3 1 [--rojo] 'bats infra/asterisk/tests'`, primero el rojo y después el verde.

Commit: `fix(telefonia): el troncal GTD solo acepta la IP del SBC, sin la red Tailscale completa`.

## Tarea 2 — Firma con método y ruta, solo HTTPS

1. **Tests primero (rojo)** en `hook.bats`:
   - **(f1)** La firma es HMAC-SHA256 de `ts.nonce.MÉTODO.ruta.cuerpo`. El test calcula la esperada aparte y compara.
   - **(f2)** La misma carga firmada para `POST /evento` **no** coincide con la de `POST /finalizar`.
   - **(f3)** Con `TELEFONIA_URL_BASE=http://…`, el script no envía (registra una línea y sale 0), **salvo** que el host sea `127.0.0.1` o una IP `100.x` de Tailscale. Elegir y documentar: Opus sugiere exigir `https://` o un host de la tailnet. Usar `curl --proto =https` cuando corresponda.
2. **Implementación** en `lib-firma.sh`, `asterisk-hook.sh` y `sincronizar-horario.sh`, que usa `GET /horario`. Documentar en `infra/asterisk/README.md` el formato exacto de la cadena firmada: F2 (Laravel) lo va a verificar igual.

Verificación: `verificar.sh seg-asterisk-lab-r3 2 [--rojo] 'bats infra/asterisk/tests'`.

Commit: `fix(telefonia): la firma cubre método y ruta y el hook solo viaja por https o la tailnet`.

## Tarea 3 — Sin CDR ni CEL que guarden números; validación de entrada

1. **Tests:**
   - **(c1)** `modules.conf` renderizado tiene `noload` para `cdr_csv`, `cdr_custom`, `cel_custom` y cualquier `cdr_*` o `cel_*` de archivo.
   - **(c2)** La prueba de humo comprueba que tras un `channel originate` **no** aparece `Master.csv` ni ningún archivo nuevo en `/var/log/asterisk/cdr-*`.
   - **(e1)** El entrypoint rechaza un `GTD_DID` que no sea solo dígitos (con `+` inicial opcional) y una `GTD_SBC_IP` que no sea IPv4 válida, sin imprimir valores de secretos.
2. **Implementación:** `noload` en `modules.conf.tpl` (y en el `Dockerfile` si ahí se fuerza su carga), más las validaciones en `entrypoint.sh`.

Verificación: `verificar.sh seg-asterisk-lab-r3 3 'bats infra/asterisk/tests'`.

Commit: `fix(telefonia): sin CDR ni CEL a archivo y validación de DID e IP del SBC`.

## Tarea 4 — Recrear el laboratorio y prueba de humo

`~/bin/carga-segura seg-asterisk-up -- docker compose -f infra/asterisk/docker-compose.asterisk.yml --env-file infra/asterisk/.env up -d --build`, y después la prueba de humo, ampliada con t4 y c2.

Verificación: `verificar.sh seg-asterisk-lab-r3 4 '~/bin/carga-segura seg-asterisk-humo -- bash infra/asterisk/tests/humo.sh'`.

Commit, si cambió `humo.sh`: `test(telefonia): la prueba de humo cubre el troncal y la ausencia de CDR`.

## Verificación final

- `verificar.sh seg-asterisk-lab-r3 final 'bats infra/asterisk/tests'`
- `verificar.sh seg-asterisk-lab-r3 final '~/bin/carga-segura seg-asterisk-humo -- bash infra/asterisk/tests/humo.sh'`
- `verificar.sh seg-asterisk-lab-r3 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`. Nunca `pkill`: para bajar o recrear el contenedor, `docker compose -f <archivo exacto>`. El `.env` no va al repo.

## Fuera de alcance

La app Laravel (F1, F2, F3), el troncal real, la grabación, push, PR y merge.

## Crítica del plan

Ronda acotada por hallazgos de revisión; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
