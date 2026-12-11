# alertas-wg-clasificar: clasificar WG_REVERSION_FALLIDA y WG_REVERTIDO en el catálogo de alertas (main en rojo)

Base: `b18bb4fe` (main, merge de #73). Rama `bugfix/alertas-wg-clasificar`. Zona sensible (infra-contabo).

## Diagnóstico

- `main` está en rojo desde `b18bb4fe`: CI «Tests (bats)» falla en `tests/alertas-destino.bats:97` («catálogo: todo
  tipo que se escribe en el log está clasificado»), con `WG_REVERSION_FALLIDA SIN_CLASIFICAR
  roles/wireguard/files/wg-revertir:11` y `WG_REVERTIDO SIN_CLASIFICAR roles/wireguard/files/wg-revertir:20`.
- Causa: #73 (ic02) agregó `roles/wireguard/files/wg-revertir`, que escribe esos dos tipos en el log de alertas
  (`:11` y `:20`; `wg-confirmar:52-53` los lee). #78 (ic08) agregó el catálogo cerrado
  (`roles/alertas_envio/vars/main.yml`) y el test que exige clasificar todo tipo emitido. Cada PR pasó solo.
- Clasificación: ambos en `alertas_envio_criticas`.
  - `WG_REVERSION_FALLIDA`: wg-revertir no pudo restaurar la PSK anterior; la VPN puede quedar a medias. Es una alerta.
  - `WG_REVERTIDO`: la reversión automática de una rotación de PSK no confirmada. El catálogo ya trata su análogo
    `FIREWALL_REVERTIDO` (reversión automática del firewall) como crítica vía `"FIREWALL_*"`
    (`roles/alertas_envio/vars/main.yml:14`); se sigue ese precedente.
- El test de `:100` («las de seguridad del diagnóstico son críticas») suma los dos tipos a `deben`, para que no
  puedan bajar a `solo_resumen` sin que el test lo note.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es agregar dos entradas a una lista declarativa y a sus dos espejos literales; no hay comportamiento nuevo que encapsular.

## Tarea 1: los dos tipos de wg-revertir son críticas

- Test (`tests/alertas-destino.bats`, test de `:100`): en el set `deben`, la línea
  `"AIDE_BASE_ACEPTADA", "PUERTOS_BASE_ACEPTADA",` pasa a
  `"AIDE_BASE_ACEPTADA", "PUERTOS_BASE_ACEPTADA", "WG_REVERSION_FALLIDA", "WG_REVERTIDO",`.
- Implementación (`roles/alertas_envio/vars/main.yml`): después de `  - RESPALDO_PURGA_SOLICITADA` y antes del
  comentario «Declaradas de antemano», dos ítems:
  `  - WG_REVERSION_FALLIDA     # wg-revertir no pudo volver a la PSK anterior: la VPN puede quedar a medias` y
  `  - WG_REVERTIDO             # reversión automática de la rotación de PSK (como FIREWALL_REVERTIDO)`.
- Espejo de la lista en el script (`tests/alertas-destino.bats:157` exige que `INMEDIATAS_DEFECTO` de
  `roles/alertas_envio/files/alerta-enviar:34-41` sea igual a `alertas_envio_criticas`, mismo orden):
  `RESPALDO_PURGADO RESPALDO_PURGA_SOLICITADA \` pasa a
  `RESPALDO_PURGADO RESPALDO_PURGA_SOLICITADA WG_REVERSION_FALLIDA WG_REVERTIDO \`.
- Espejo en el test del render (`tests/alertas-envio.bats:456`, `grep -qx` de la lista literal):
  `RESPALDO_PURGA_SOLICITADA AIDE_BASE_ACEPTADA` pasa a
  `RESPALDO_PURGA_SOLICITADA WG_REVERSION_FALLIDA WG_REVERTIDO AIDE_BASE_ACEPTADA`.
- (Crítica Claude 1, objeciones 1–2.)

Verificación:
- Rojo (tras cambiar el test, antes del cambio en vars): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh alertas-wg-clasificar 1 --rojo '~/bin/carga-segura alertas-wg-clasificar-t1 -- env PATH=/usr/bin:$PATH bats -f "catálogo" tests/alertas-destino.bats'`
  → falla por `:97` (los dos `SIN_CLASIFICAR`) y por `:100` (`faltan` con los dos tipos).
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh alertas-wg-clasificar 1 '~/bin/carga-segura alertas-wg-clasificar-t1 -- env PATH=/usr/bin:$PATH bats tests/alertas-destino.bats tests/alertas-envio.bats tests/wg-reversion.bats tests/alertas-listo.bats'` → 0.
- Verde, lint del archivo cambiado: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh alertas-wg-clasificar 1 '~/bin/carga-segura alertas-wg-clasificar-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s roles/alertas_envio/vars/main.yml'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "alertas: WG_REVERSION_FALLIDA y WG_REVERTIDO son críticas (main en rojo por #73 con el catálogo de #78)" -- tests/alertas-destino.bats tests/alertas-envio.bats roles/alertas_envio/vars/main.yml roles/alertas_envio/files/alerta-enviar`.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh alertas-wg-clasificar final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count b18bb4fe..HEAD)" = 1 && test "$(git diff --name-only b18bb4fe..HEAD | sort | tr "\n" " ")" = "roles/alertas_envio/files/alerta-enviar roles/alertas_envio/vars/main.yml tests/alertas-destino.bats tests/alertas-envio.bats "'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh alertas-wg-clasificar final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh alertas-wg-clasificar final 'universal-pattern-detector --with-semgrep .'`

### Final remoto (solo el arquitecto)

Tras empujar y abrir el PR contra `main` (número N), lo corre el arquitecto (el guion no):
`bash $S/verificar.sh alertas-wg-clasificar final 'P=N && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
(N se fija al abrir el PR; el texto del cuerpo se actualiza con el número real antes de correrlo).

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-alertas-wg alertas-wg-clasificar`:
cada bloque shell corre con `bash -euo pipefail` en el worktree; un fallo escribe `bloqueo.md` y PARA. Sin bloques
`codigo`: los cambios los aplica `python3` con reemplazos exactos que exigen una sola aparición.

```guion tarea=0 fase=shell
/home/cesar/Dev/scripts/sesion estado .
git log --oneline -1
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "$(git rev-parse HEAD)" = "$(git rev-parse b18bb4fe)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
# no reanudable: si cortó a medias, revisar git diff de los dos archivos antes de --desde
python3 - tests/alertas-destino.bats <<'PY'
import sys
p = sys.argv[1]; s = open(p, encoding="utf-8").read()
viejo = '"AIDE_BASE_ACEPTADA", "PUERTOS_BASE_ACEPTADA",\n'
nuevo = '"AIDE_BASE_ACEPTADA", "PUERTOS_BASE_ACEPTADA", "WG_REVERSION_FALLIDA", "WG_REVERTIDO",\n'
assert s.count(viejo) == 1, s.count(viejo)
open(p, "w", encoding="utf-8").write(s.replace(viejo, nuevo))
PY
~/bin/carga-segura alertas-wg-clasificar-espera -- true
set +e
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh alertas-wg-clasificar 1 --rojo '~/bin/carga-segura alertas-wg-clasificar-t1 -- env PATH=/usr/bin:$PATH bats -f "catálogo" tests/alertas-destino.bats'
rc=$?
set -e
test "$rc" -eq 0
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'rojo=1 exit=1'
python3 - roles/alertas_envio/vars/main.yml <<'PY'
import sys
p = sys.argv[1]; s = open(p, encoding="utf-8").read()
ancla = "  - RESPALDO_PURGA_SOLICITADA\n"
nuevo = (ancla
         + "  - WG_REVERSION_FALLIDA     # wg-revertir no pudo volver a la PSK anterior: la VPN puede quedar a medias\n"
         + "  - WG_REVERTIDO             # reversión automática de la rotación de PSK (como FIREWALL_REVERTIDO)\n")
assert s.count(ancla) == 1, s.count(ancla)
open(p, "w", encoding="utf-8").write(s.replace(ancla, nuevo))
PY
python3 - roles/alertas_envio/files/alerta-enviar tests/alertas-envio.bats <<'PY'
import sys
for p, viejo, nuevo in ((sys.argv[1], 'RESPALDO_PURGADO RESPALDO_PURGA_SOLICITADA \\\n',
                         'RESPALDO_PURGADO RESPALDO_PURGA_SOLICITADA WG_REVERSION_FALLIDA WG_REVERTIDO \\\n'),
                        (sys.argv[2], 'RESPALDO_PURGA_SOLICITADA AIDE_BASE_ACEPTADA',
                         'RESPALDO_PURGA_SOLICITADA WG_REVERSION_FALLIDA WG_REVERTIDO AIDE_BASE_ACEPTADA')):
    s = open(p, encoding="utf-8").read()
    assert s.count(viejo) == 1, (p, s.count(viejo))
    open(p, "w", encoding="utf-8").write(s.replace(viejo, nuevo))
PY
~/bin/carga-segura alertas-wg-clasificar-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh alertas-wg-clasificar 1 '~/bin/carga-segura alertas-wg-clasificar-t1 -- env PATH=/usr/bin:$PATH bats tests/alertas-destino.bats tests/alertas-envio.bats tests/wg-reversion.bats tests/alertas-listo.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh alertas-wg-clasificar 1 '~/bin/carga-segura alertas-wg-clasificar-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s roles/alertas_envio/vars/main.yml'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
git -c core.fsmonitor=false commit --only -m "alertas: WG_REVERSION_FALLIDA y WG_REVERTIDO son críticas (main en rojo por #73 con el catálogo de #78)" -- tests/alertas-destino.bats tests/alertas-envio.bats roles/alertas_envio/vars/main.yml roles/alertas_envio/files/alerta-enviar
```

```guion tarea=final fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh alertas-wg-clasificar final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count b18bb4fe..HEAD)" = 1 && test "$(git diff --name-only b18bb4fe..HEAD | sort | tr "\n" " ")" = "roles/alertas_envio/files/alerta-enviar roles/alertas_envio/vars/main.yml tests/alertas-destino.bats tests/alertas-envio.bats "'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura alertas-wg-clasificar-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh alertas-wg-clasificar final 'red-team-fuzzer .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura alertas-wg-clasificar-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh alertas-wg-clasificar final 'universal-pattern-detector --with-semgrep .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/alertas-wg-clasificar/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de alertas-wg-clasificar (2026-12-04 05:19, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> Hay objeciones: el verde de la Tarea 1 no pasaría tal como está el plan, y tampoco pasaría el CI.
>
> **Lo que está bien**
> - El extractor de `tests/alertas-destino.bats:18` encuentra las líneas `printf '%s WG_…` de `wg-revertir:11` y `:20`.
> - El rojo con `-f "catálogo"` falla por el motivo pedido: en `:91` por los dos `SIN_CLASIFICAR`, y en `:100` por `faltan`.
> - `make hooks` existe (`Makefile:60`).
> - Los reemplazos con `python3` exigen que el texto aparezca una sola vez, y las dos anclas son únicas.
> - Los comandos de `verificar.sh` del guion coinciden con los del cuerpo del plan.
> - No hay Docker, ni red, ni secretos.
>
> **Defectos**
>
> 1. **El verde de la Tarea 1 falla (`plan.md:26-29`, guion `:82-94`).** El test `tests/alertas-destino.bats:157` exige que `INMEDIATAS_DEFECTO` en `roles/alertas_envio/files/alerta-enviar:34-41` sea exactamente `alertas_envio_criticas`, en el mismo orden. El plan agrega los dos tipos solo en `vars/main.yml`. Por eso el comando verde de `:34`/`:93`, que corre todo `alertas-destino.bats`, sale distinto de 0, y el guion se bloquea.
>
> 2. **El CI seguiría en rojo y el verde local no lo detecta.** `tests/alertas-envio.bats:456` compara con `grep -qx` la línea `ALERTAS_ENVIO_INMEDIATAS` renderizada con la lista literal completa, `… RESPALDO_PURGA_SOLICITADA AIDE_BASE_ACEPTADA …`. Insertar los dos tipos rompe ese test, que no está en el comando verde.
>
> 3. **El commit y la verificación final quedan cortos (`plan.md:37`, `:41`, guion `:97` y `:101`).** Al corregir 1 y 2 cambian tres archivos, no dos. El commit y la comprobación de `git diff --name-only` tienen que incluirlos.
>
> VEREDICTO: OBJECIONES
> 1. `plan.md:26-29` y guion `plan.md:82-91`: agregar un tercer reemplazo exacto en `roles/alertas_envio/files/alerta-enviar`. El texto `RESPALDO_PURGADO RESPALDO_PURGA_SOLICITADA \` pasa a `RESPALDO_PURGADO RESPALDO_PURGA_SOLICITADA WG_REVERSION_FALLIDA WG_REVERTIDO \`, con `assert count == 1`. Así se mantiene el mismo orden que en `vars/main.yml`, como exige `tests/alertas-destino.bats:157`.
> 2. `plan.md:23-25` y guion `plan.md:67-74`: agregar un reemplazo exacto en `tests/alertas-envio.bats:456`. El texto `RESPALDO_PURGA_SOLICITADA AIDE_BASE_ACEPTADA` pasa a `RESPALDO_PURGA_SOLICITADA WG_REVERSION_FALLIDA WG_REVERTIDO AIDE_BASE_ACEPTADA`, con `assert count == 1`. Además, sumar `tests/alertas-envio.bats` al comando verde de `plan.md:34` y del guion `plan.md:93`, con el mismo texto en ambos.
> 3. `plan.md:37` y guion `plan.md:97`: añadir `roles/alertas_envio/files/alerta-enviar` y `tests/alertas-envio.bats` a las rutas de `git commit --only`.
> 4. `plan.md:41` y guion `plan.md:101`: cambiar el valor esperado por `"roles/alertas_envio/files/alerta-enviar roles/alertas_envio/vars/main.yml tests/alertas-destino.bats tests/alertas-envio.bats "`, sin quitar el espacio final.
> 5. `plan.md:114` («Fuera de alcance»): aclarar que `alerta-enviar` solo cambia en `INMEDIATAS_DEFECTO`, para que no contradiga la tarea.

Respuesta del arquitecto: Objeciones 1–5 aceptadas: se agregan los espejos de la lista (INMEDIATAS_DEFECTO de alerta-enviar y la línea literal de tests/alertas-envio.bats:456), alertas-envio.bats entra al verde, y commit y comprobación final pasan a cuatro archivos. Corrida en seco sobre b18bb4fe: 76/76 ok y yamllint 0.

## Fuera de alcance

- Cambiar `wg-revertir`, `wg-confirmar` o los tipos que emiten. De `alerta-enviar` solo cambia `INMEDIATAS_DEFECTO`.
- Cualquier otro tipo del catálogo, `defaults/`, README o CHANGELOG.
- Push, PR y final remoto (los hace el arquitecto). Docker no. `CARGA_MAX` no se toca.

## Datos de cliente: no

PLAN_LISTO
