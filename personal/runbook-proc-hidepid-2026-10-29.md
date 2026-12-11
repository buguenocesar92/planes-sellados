# Runbook: /proc con hidepid=invisible en el Xeon (2026-10-29)

Meta: que otro uid local no lea `/proc/<pid>/cmdline` de `cesar` (el prompt de `copilot-worker` va en argv,
`~/.local/bin/copilot-worker:106`). Kernel 7.0.0-38-generic, Ubuntu, systemd. **Nada de esto está aplicado.**
Leyenda: [V] verificado en este equipo, [D] por documentación/deducción, no probado.

## 1. Estado actual
- [V] `/proc` lo monta systemd, no está en fstab: `proc rw,nosuid,nodev,noexec,relatime` (sin hidepid).
- [V] Hoy `cesar` lee `/proc/<pid>/cmdline` de `runner-muni`; cualquier uid puede leer el de cesar.
- [V] No existe grupo `procview` ni gid 1500. Sin node-exporter, sin code-server de sistema, sin unidades que usen hidepid.
- [V] VS Code server, `copilot-runtime`, claude, codex: todos corren como `cesar` (ven lo suyo, no cambia).

## 2. Qué se puede romper (necesita excepción por gid= solo lo marcado SI)
| Servicio (uid) | Excepción | Evidencia |
|---|---|---|
| polkit (polkitd 987) | **SI** | [V] bounding set solo setuid/setgid, sin CAP_SYS_PTRACE; [D] lee /proc/PID/stat del solicitante |
| systemd-logind (root) | **SI** | [V] bounding set sin CAP_SYS_PTRACE (el ptrace_may_access de root falla); [D] lee /proc de líderes de sesión |
| docker, containerd, tailscaled, snapd, anydesk, xrdp-sesman, gdm, udisks2, cron (root) | no | [V] bounding set completo: root conserva CAP_SYS_PTRACE y ve todo |
| Contenedores (uids 10001, 70, 82, dnsmasq-map) | no | [D] cada pidns tiene su propio procfs; [V] ningún contenedor usa `--pid=host` |
| actions-runner-muni (runner-muni), ci-xeon-vm@N (ci-xeon), ollama, mysql, redis, www-data/php-fpm | no | [V] solo miran sus propios procesos |
| systemd-oomd, NetworkManager, upower (caps recortadas) | no probable | [V] sin PTRACE; [D] usan cgroups/netlink, no /proc ajeno. Vigilar tras aplicar |
| node-exporter, otro monitoreo | n/a | [V] no instalado |
Efecto colateral [D]: `ps`, `top`, `htop` de usuarios no root solo mostrarán sus procesos. Root (sudo) ve todo.
La excepción NO debe incluir a ningún uid de servicio no listado: quien esté en el grupo ve el argv de cesar.

## 3. Prueba sin root
- [V] `unshare -U true` funciona, pero `unshare -r -m -p -f --mount-proc ...` falla: `error de escritura /proc/self/uid_map:
  Operación no permitida`. Causa: `kernel.apparmor_restrict_unprivileged_userns=1` (Ubuntu) quita las capacidades dentro
  del namespace sin root (CapEff=0 dentro), y sin ellas no hay mount. No se evadió. **Que hidepid funcione en 7.0 queda
  [D]** (opción estándar de procfs desde 3.3, `invisible`=hidepid=2 y `gid=` desde 5.8): se prueba en el paso 5.

## 4. Aplicar (como root, desde sesión con acceso de respaldo: consola local o segunda ssh)
```bash
groupadd -r procview; GID_P=$(getent group procview | cut -d: -f3)
for s in polkit systemd-logind; do mkdir -p /etc/systemd/system/$s.service.d
  printf '[Service]\nSupplementaryGroups=procview\n' > /etc/systemd/system/$s.service.d/procview.conf; done
systemctl daemon-reload && systemctl restart polkit
# logind: reiniciar con la sesión gráfica cerrada, o dejar que aplique en el próximo reboot
systemctl restart systemd-logind
```
Línea de `/etc/fstab` (conserva nosuid,nodev,noexec actuales; `defaults` los perdería):
`proc /proc proc nosuid,nodev,noexec,hidepid=invisible,gid=<GID_P> 0 0`  (gid numérico, no nombre).
En caliente (después de los drop-ins y reinicios): `mount -o remount,hidepid=invisible,gid=$GID_P /proc`
No agregar a `cesar` al grupo (no hace falta; cesar ya ve lo suyo). Reinicio completo opcional para confirmar fstab.

## 5. Verificar
```bash
sleep 600 SECRETO_PRUEBA & P=$!                       # como cesar
sudo -u nobody cat /proc/$P/cmdline                   # esperado: No existe el fichero
sudo -u nobody sh -c "ls /proc | grep -x $P"          # esperado: vacío
sudo -u polkitd cat /proc/$P/cmdline                  # esperado: OK (excepción, solo por no estar en la sesión; es del grupo)
cat /proc/$P/cmdline | tr '\0' ' '                    # cesar sigue viendo lo suyo
grep ' /proc ' /proc/mounts                           # debe mostrar hidepid=invisible,gid=<N>
pkcheck --action-id org.freedesktop.login1.reboot --process $$ ; loginctl list-sessions
journalctl -b -u polkit -u systemd-logind --since -5min | grep -Ei 'error|denied|fail'
```
Después abrir/cerrar sesión gráfica (gdm), `systemctl reboot` con dry-run no existe: probar apagado desde GNOME, un job del
runner, `docker ps`, `tailscale status`. Si algo falla, revertir.
Nota: `sudo -u polkitd` NO lleva el grupo suplementario del drop-in; esa línea sirve para ver la diferencia, no como prueba
de polkit (la prueba real es `pkcheck`/loginctl).

## 6. Revertir
```bash
mount -o remount,hidepid=off,gid=0 /proc      # inmediato
sed -i '\#^proc /proc proc#d' /etc/fstab
rm /etc/systemd/system/{polkit,systemd-logind}.service.d/procview.conf
systemctl daemon-reload && systemctl restart polkit; groupdel procview
```

## 7. Límites (importante)
- hidepid no protege contra root, contra procesos de `cesar` (cualquiera que corra como cesar lee el argv) ni contra
  el log/`journal` si el prompt se imprime. Es mitigación; el arreglo de fondo es no pasar el prompt por argv
  (stdin o archivo 0600 en `copilot-worker`; `gh copilot -p`/`copilot -p` hoy exigen argv: ver `copilot-worker:13`).
