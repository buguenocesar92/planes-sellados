# Anexo del coordinador
- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic02-rotar-vpn <N|final> [--rojo] '<comando>'`, siempre con el número de tarea (la de escáneres también con su N además de `final`).
- uv: `export UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/_venvs/ic02-rotar-vpn`. Nunca `data-py/.venv` ni symlinks fuera del repo.
- Docker solo con contenedores desechables con nombre propio del carril; bájalos al terminar aunque algo falle.
- Una suite pesada a la vez: usa los tests acotados del plan; la suite completa solo al cierre.
- Antes de terminar, vuelve a correr TODAS las verificaciones sobre el último commit.
- Solo código y commits locales: nunca push, merge, PR, stash ni cambio de rama. Nada de CI remoto.

# Decisión del arquitecto (1-dic ~20:30): reversión automática del lado del servidor (obligatoria)

Motivo: la segunda pasada de la auditoría (dev-64, `auditoria-hefesto-infra-contabo-20261201.md` §«Segunda pasada»)
confirma que el `PEER` de `rotar-vpn.sh` era la clave pública del propio Contabo. Además, `make apply TAGS=wireguard
VIA=vpn` corre POR la VPN y `fw_ssh_publico: false`. Si el `wg syncconf` del servidor aplica la PSK nueva y el paso
`aplicar-local` falla, la VPN queda cortada y no hay otra vía de entrada al servidor.

AUTORIZADO y EXIGIDO, como tarea nueva antes de dar el carril por terminado:
1. Antes del `wg syncconf`, el rol `wireguard` deja en el servidor una copia de `wg0.conf` vigente
   (`wg0.conf.anterior`, 0600 root) y arma un temporizador de systemd de una sola vez (`wg-revertir.timer`, por
   ejemplo 5 min). Si no se cancela, restaura `wg0.conf.anterior` y hace `wg syncconf`: vuelve a la PSK previa.
   Solo se arma cuando cambia la PSK de un peer (variable del rol, por omisión apagada; `make rotar-psk` la enciende).
2. `make rotar-psk`, después de `aplicar-local` y de `make verificar` en verde POR LA VPN, desarma el temporizador
   (`systemctl stop wg-revertir.timer` por la VPN). Si `aplicar-local` o `verificar` fallan, NO lo desarma: el
   servidor vuelve solo a la PSK previa. Además el script restaura el `.psk.sops.yaml` anterior en el repo
   (`git checkout` del archivo) y la PSK previa en la interfaz local, sin imprimirla.
3. Tests bats (los stubs registran argv con separador NUL):
   - con el temporizador armado y la verificación en rojo, no hay ninguna llamada que lo desarme y el `.psk.sops.yaml`
     del repo queda igual al de antes;
   - con todo en verde, se desarma exactamente una vez;
   - un test de la plantilla o tarea del rol: la unidad restaura `wg0.conf.anterior` y llama a `wg syncconf`, y no se
     arma si la variable está apagada;
   - el `peer` de `wg set` local es `wg_servidor_clave_publica` (el remoto), nunca la clave pública local, comprobado
     contra `wg show <interfaz> public-key`.
4. Runbook: explicar el temporizador y qué hacer si la VPN no vuelve en 5 min (esperar la reversión automática;
   nunca abrir SSH público).
Registra las verificaciones con su número de tarea y en `final`, y anota el desvío en reporte.md.

# Regla del coordinador (1-dic, por un incidente): límites del constructor (OBLIGATORIA)
- PROHIBIDO usar `docker inspect`, `docker exec`, `docker logs`, `/proc/<pid>/environ` o cualquier inspección de contenedores
  o procesos que no haya creado este carril. Los únicos contenedores permitidos son los efímeros que levanta este carril,
  con nombre propio del carril, claves al vuelo por `--env-file` 0600 (borrado al terminar) y puertos publicados solo en 127.0.0.1.
  Si el plan no los usa, docker queda prohibido del todo.
- PROHIBIDO leer variables de entorno, `.env`, sops descifrado o credenciales de otros servicios o sesiones.
- PROHIBIDO editar `verificacion.txt` a mano: sale íntegro de `verificar.sh`. Tampoco `revision-*.md`, `base.txt` ni la skill.
- El motor de pruebas del carril es el que fija el plan (bats/pest). No se cambia.
- Si algo exige violar estas reglas, escribe `bloqueo.md` con la causa y detente.

# Ronda 2 (1-dic, tras la pausa de #407)
Las tareas 1–3 ya están commiteadas; su verificación corrió durante una pausa de carga y se descarta. Implementa la
reversión automática de arriba como Tarea 4 (con sus bats en rojo primero) y después VUELVE a correr con `verificar.sh`
el verde de las tareas 1, 2, 3 y 4 y el `final`, desde cero. No toques `verificacion.txt` a mano: las entradas nuevas se agregan solas.

# Crítica del plan (1-dic, crítico Opus de solo lectura) — OBLIGATORIA, REEMPLAZA el diseño de la Tarea 4
Aplica TODOS los hallazgos 1–10 de `critica-opus.md`. Donde contradiga lo de arriba, manda esto:
- La reversión copia el patrón de `roles/firewall/files/firewall-armar-reversion` y `firewall-confirmar`: scripts
  `wg-armar-reversion` (copia y arma ANTES de la tarea «Escribir wg0.conf»; si ya hay temporizador activo conserva la
  copia previa y solo rearma; ventana larga ≥ 15 min durante el apply y `--rearmar` corto al final) y `wg-confirmar`
  (salidas CONFIRMADO / YA REVERTIDO / REVIRTIENDO, marca `ultimo.armado`; solo desarma si `wg show wg0
  latest-handshakes` del peer es POSTERIOR al armado; borra `wg0.conf.anterior` al confirmar).
- Orquestación en `scripts/wg-peer-rotar-psk.sh rotar` con `trap`; el target `rotar-psk` es UNA llamada y exige
  `VIA=vpn`. Bucle de confirmación con `ping 10.77.0.1` hasta ~200 s. Cualquier resultado ≠ CONFIRMADO (incluido rc 4 de
  Ansible) restaura la PSK previa en la interfaz local y el `.psk.sops.yaml` previo desde una copia 0600 en
  `$XDG_RUNTIME_DIR` (no `git checkout`).
- `aplicar-local` exige que `pub_servidor` esté en `wg show <if> peers` antes de `wg set`.
- Tests: los del hallazgo 6 (con `llamada_exacta`, casos YA REVERTIDO y rc 4), scripts nuevos en `SCRIPTS_SH`,
  variable del rol con `| bool`, runbook reescrito conservando las cadenas de `tests/rotar-psk-runbook.bats`.
