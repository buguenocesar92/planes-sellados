## Checklist ejecutable

> Es un índice: el detalle y los porqués están en las secciones citadas. **Nada de este documento se ejecutó.** Fases 1 y 2 no borran nada en el Xeon; todo lo destructivo está en la Fase 3, que es **solo el día de la entrega**.
> Entidades separadas: Graneros (`muni-graneros`, repos `Graneros-Municipalidad/*`) y Hefesto/personal (`buguenocesar92`) nunca comparten receptores age, carpeta de destino ni token. Sin `gh auth switch`: `GH_TOKEN="$(gh auth token --user <cuenta>)" gh …`.
> Ningún paso imprime claves, tokens ni contenido de archivos age/sops. Los NVMe (WD Blue SN570 y WD Green SN3000) se **retiran** y no se borran salvo que se entreguen.

### Fase 1 — Inventario (solo lectura; repetible)
- [ ] 1.1 Git: commits sin push, stashes, worktrees, ramas y árboles sucios — `git -C <repo> --no-optional-locks log --branches --not --remotes --oneline` (§1.1). Sin `fetch --prune`.
- [ ] 1.2 Identidad git por carpeta (muni ↔ `muni-graneros`, personal ↔ `buguenocesar92`) — `~/bin/identidad-git-carpeta.sh` (§1.1.6).
- [ ] 1.3 Docker: volúmenes, contenedores y stacks — `docker system df`, `docker volume ls`, `docker compose ls --all` (§1.2).
- [ ] 1.4 Bases (nombres y tamaños, sin volcar) — MariaDB, PostgreSQL, Redis (§1.3).
- [ ] 1.5 Claves age/sops y otros secretos: solo rutas y nombres, nunca contenido (§1.4).
- [ ] 1.6 Tailscale y WireGuard — `tailscale status` (§1.5).
- [ ] 1.7 Timers y servicios de usuario — `systemctl --user list-timers --all --no-pager` (§1.6).
- [ ] 1.8 Anotar lo no inventariado y el motivo (§1.7); `gh auth refresh` y `sudo` quedan para la Fase 3.
- [ ] 1.9 Decidir con César: contraseña (`age -p`) o custodia física para las identidades age (§2.7), y a qué entidad pertenece `~/.cf-token`.

### Fase 2 — Respaldo cifrado + sha256 + prueba de descifrado en seco (escribe solo en el disco externo)
- [ ] 2.1 Conectar el disco externo y confirmar que NO es un NVMe — `lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN,MOUNTPOINT` (§2.0).
- [ ] 2.2 Montar `ro`, comprobar contenido, luego `remount,rw`; crear `$DEST/{muni,personal}` y los ayudantes `cif`, `ent`, `ent_git` (§2.0).
- [ ] 2.3 Receptores age por entidad (`receptores-muni.txt`, `receptores-personal.txt`) — `wc -l` → muni 6 (§2.1).
- [ ] 2.4 Volcados de MariaDB, PostgreSQL y Redis directo a `age`, por entidad (§2.2).
- [ ] 2.5 Volúmenes Docker con datos, `tar | cif <entidad>` (§2.2).
- [ ] 2.6 Identidades age con `age -p`, bundle de `secretos-graneros`, `.env` y worktrees, tokens y config (§2.3).
- [ ] 2.7 Bundles, stashes, sin-push y árboles sucios de cada repo, cifrados (§2.4). Revisar `inventario/fallos.txt` y `sin-clasificar.txt`.
- [ ] 2.8 Memorias, reportes, informes y bóveda de Obsidian (§2.5).
- [ ] 2.9 Manifiesto de integridad — `cd "$DEST" && find . -type f ! -name SHA256SUMS -print0 | sort -z | xargs -0 sha256sum > SHA256SUMS` (§2.6.1).
- [ ] 2.10 Verificarlo — `sha256sum -c SHA256SUMS | tail -5` → todo `OK` (§2.6.1).
- [ ] 2.11 Descifrado en seco con la identidad de CADA entidad: `age -d -i <identidad> <archivo>.age > /dev/null; echo $?` → 0 (§2.6.2 a).
- [ ] 2.12 Prueba de integridad real: hash del descifrado == hash del original (§2.6.2 b); `age-verificar.sh` (§2.6.3).
- [ ] 2.13 Prueba de restauración en otra máquina: `git bundle verify` y `git clone` desde el bundle descifrado (§2.8).
- [ ] 2.14 Repasar la tabla «lo que no puede quedar en el Xeon» (§2.7): cada fila con copia cifrada confirmada.
- [ ] 2.15 Avisar a César que la Fase 2 terminó y entregarle el disco de respaldo (custodia física).

### Fase 3 — SOLO el día de la entrega (irreversible; NO EJECUTAR antes)
- [ ] 3.1 Avisar a César (los `*-cd.timer` dejan de desplegar). Abrir la compuerta: `DEST=…; export ENTREGA=SI; guard` (§3.0.0).
- [ ] 3.2 Repetir el delta del respaldo si pasaron días (§2.2, §2.4) y volver a `sha256sum -c SHA256SUMS`.
- [ ] 3.3 Parar los timers: listar y luego `guard && … | xargs -r -n1 systemctl --user disable --now` (§3.0.1).
- [ ] 3.4 Llaves SSH de cuenta en GitHub, una cuenta a la vez con su token: `gh auth refresh -u <cuenta> -s admin:public_key`; listar huellas; borrar solo las que coinciden con las del Xeon — `guard && GH_TOKEN="$(gh auth token --user <cuenta>)" gh api -X DELETE /user/keys/<id>` (§3.1.1).
- [ ] 3.5 Deploy keys: verificar que ninguna coincide con el Xeon; si alguna sí, borrarla con el token de su entidad (§3.1.2).
- [ ] 3.6 Runner `venta-puestos-munigraneros`: parar servicio, listar, borrar con `GH_TOKEN="$(gh auth token --user muni-graneros)"`, comprobar `null`, y solo entonces `rm -rf ~/actions-runner-venta-puestos` (§3.4). Antes del paso 3.7.
- [ ] 3.7 Revocar tokens en los paneles (GitHub CLI por cuenta, Cloudflare por entidad, MiniMax ×2, Codex) y luego borrar los locales con `guard &&` (§3.2.2 a §3.2.5).
- [ ] 3.8 `gh auth logout -h github.com -u <cuenta>` ×3 y `rm -f ~/.config/gh/hosts.yml` — lo último que usa `gh` (§3.2.1).
- [ ] 3.9 Dejar el VPS sin la ruta del Xeon (túnel `tunel-ssh-contabo`), luego `hostname`, `guard && tailscale logout`, `tailscale status` → «Logged out», y recién entonces desactivar `tailscaled` y borrar `/var/lib/tailscale` (§3.3). Eliminar el nodo y la auth key en la consola de Tailscale.
- [ ] 3.10 Retirar los NVMe (decisión por defecto): anotar modelo y serial de cada uno — `for d in /sys/block/nvme*n1; do echo "$d $(cat $d/device/model) $(cat $d/device/serial)"; done` (§3.5.2).
- [ ] 3.11 SOLO si el 2º NVMe se entrega: `DISCO`, `MODELO_ESPERADO`, `SERIAL_ESPERADO`, `disco_ok` → COINCIDE; desmontar los dos binds y `/srv/rapido`; comentar `/etc/fstab` 15-17 con respaldo (§3.5.3).
- [ ] 3.12 SOLO si se entrega: sanear una vez — `guard && disco_ok && sudo nvme format "$DISCO" --ses=1` o `sudo nvme sanitize "$DISCO" --sanact=2`; luego `nvme sanitize-log` (§3.5.3). Nunca `blkdiscard --secure` en NVMe.
- [ ] 3.13 SOLO si el disco de `/` se entrega: máquina apagada, Live USB, repetir la verificación de modelo y serial y sanear desde ahí (§3.5.4). Nunca en caliente.
- [ ] 3.14 Verificación final (§3.6): sin credenciales visibles, sin git sin respaldar, sin contenedores ni bases, `tailscale status` fuera.
- [ ] 3.15 Borrar el historial de shell y rotar el journal (lo último que se teclea) (§3.6 punto 4).
- [ ] 3.16 `guard && sudo poweroff`, desconectar la red eléctrica y retirar los dos NVMe; etiquetarlos con modelo y serial y entregarlos a César (§3.5.2).
- [ ] 3.17 Avisar a César: «migración Xeon completa». Solo estado, sin datos ni claves.

---

# Runbook de migración del Xeon (host `xeon-x99`) — antes de venderlo

**Fecha del inventario:** 2026-12-07
**Host:** `xeon-x99` · Linux 7.0.0-44-generic · Ubuntu · Docker 29.10.1 · git 2.53.0 · age 1.3.1 · sops 3.13.3 · nvme-cli 2.16 · util-linux 2.41.3
**Alcance:** documento y procedimientos. **Todo lo descrito abajo se ejecutó en modo solo lectura.** No se escribió en ningún repo, no se empujó nada, no se borró nada, no se revocó ningún token, no se tocó ningún disco, no se descifró nada real.

> **Advertencia operativa.** Este equipo guarda material de las tres entidades (Graneros, Hefesto, personal) **más** las llaves privadas de `age` que descifran `secretos-graneros`, `~/.config-claude`, las memorias de las sesiones y `~/Dev/reports`. Vendido tal cual, es un incidente de seguridad y de datos, no una venta de hardware. La sección 3 no es opcional: es la condición de la venta.

---

## 0. Estado del host y una advertencia de capacidad

```
$ lsblk -o NAME,SIZE,TYPE,MODEL,MOUNTPOINT
nvme1n1  931,5G  disk  WD Blue SN570 1TB    ├─nvme1n1p1 1G   /boot/efi
                                           └─nvme1n1p2 930,5G  /
nvme0n1  931,5G  disk  WD Green SN3000 1TB  └─nvme0n1p1 931,5G  /srv/rapido
zram0     30,2G  disk  (swap)

$ df -hT / /srv/rapido
/dev/nvme1n1p2  ext4  916G  822G  47G  95%  /
/dev/nvme0n1p1  ext4  916G  311G  596G 35%  /srv/rapido

$ free -h
Mem: 60Gi usada 37Gi · Swap 38Gi usada 37Gi
```

**Advertencia de capacidad:** `/` está al **95 %** con solo 47 GB libres. No hay forma de armar una copia local intermedia. El respaldo de la sección 2 **debe escribirse directo al disco externo**, nunca a un directorio temporal del Xeon.

### El segundo NVMe no está vacío: dos bind mounts

El **WD Green SN3000** (`nvme0n1`, montado en `/srv/rapido`, 311 GB usados) no es un disco vacío. Guarda dos volúmenes que además están **bind-mounted** desde `/etc/fstab`:

```
$ grep -nE "rapido|ai-worktrees" /etc/fstab
15:LABEL=rapido /srv/rapido ext4 noatime,nofail,x-systemd.device-timeout=10s 0 2
16:/srv/rapido/cesar/ai-worktrees /home/cesar/ai-worktrees none bind,nofail,x-systemd.requires-mounts-for=/srv/rapido,x-systemd.before=docker.service 0 0
17:/srv/rapido/ci-xeon /var/lib/ci-xeon none bind,nofail,x-systemd.requires-mounts-for=/srv/rapido 0 0

$ findmnt -T /home/cesar/ai-worktrees
TARGET                   SOURCE                              FSTYPE OPTIONS
/home/cesar/ai-worktrees /dev/nvme0n1p1[/cesar/ai-worktrees] ext4   rw,noatime,stripe=128
```

| Ruta en el 2º NVMe | Bind en | Tamaño | Qué es |
|---|---|---|---|
| `/srv/rapido/cesar/ai-worktrees` | `~/ai-worktrees` | **285 GB** | Los 1.367 worktrees de trabajo (1.197 repos) |
| `/srv/rapido/ci-xeon` | `/var/lib/ci-xeon` | **27 GB** | Imágenes QEMU de CI (`golden.qcow2` 15,6 GB, `golden.fallida.qcow2` 4,8 GB, `golden.pre-cache-fix.qcow2` 4,6 GB, `golden.v1-cache-sin-noexec.qcow2` 4,6 GB) + `cache/`, `logs/`, `tmp/` |
| `/srv/rapido/lost+found` | — | 16 KB | del sistema de archivos |

**Consecuencia directa:** los 285 GB de worktrees **no están en el disco raíz, están en el disco que se retira por defecto** (§3.5). Si ese NVMe se sanitiza, los worktrees mueren con él, y el respaldo por bundles y parches (§2.4) deja de ser una recomendación y pasa a ser **la única vía**. Los volúmenes de Docker, en cambio, sí están en el disco raíz (`/var/lib/docker` → `/dev/nvme1n1p2`).

> Los binds se desmontan con `systemctl unmount home-cesar-ai\\x2dworktrees.mount` y `systemctl unmount var-lib-ci\\x2dxeon.mount` (o `umount /home/cesar/ai-worktrees` y `umount /var/lib/ci-xeon`). Hay que hacerlo **antes** de sanitizar el disco (§3.5.3), y quitar las líneas 16 y 17 del `/etc/fstab` si el disco deja de estar.

**No hay ningún disco externo conectado ahora mismo.** Los directorios de `/mnt` (`backup_origen`, `disco`, `graneros-keys`, `raiz-base`, `windows_share`, `win-viejo`, `dep_informatica`, `escaner`) están todos sobre `nvme1n1` (la raíz), no sobre un dispositivo extraíble, y dos de ellos ni siquiera tienen dispositivo montado:

```
$ df -hT /mnt/*
/dev/nvme1n1p2  ext4  916G  822G  47G  95%  /mnt/backup_origen
…
/mnt/dep_informatica: No existe el dispositivo
/mnt/escaner: No existe el dispositivo
```

→ Hay que **conectar el disco externo antes de empezar** la sección 2, y confirmar con `lsblk -o NAME,SIZE,MODEL,TRAN,MOUNTPOINT` que aparece con `TRAN` distinto de `nvme`.

---

# 1. Inventario vivo (comandos de solo lectura)

> **FASE 1 — solo lectura.** Todos los comandos de esta sección son de lectura. Se pueden volver a correr tal cual.
> Aquí no hay ni debe haber `rm`, `shred`, `dd`, `mkfs`, `nvme format/sanitize`, `git reset/push --force`, `docker ... rm/prune`,
> `systemctl stop/disable`, `tailscale logout` ni `gh auth logout/refresh`. Lo destructivo vive solo en la Fase 3 (§3).

## 1.1 Git: commits sin push, stashes, worktrees y ramas

### Comando base

```bash
for root in ~/Dev/personal ~/Dev/muni; do
  for d in "$root"/*/; do
    git -C "$d" rev-parse --git-dir >/dev/null 2>&1 || continue
    n=$(git -C "$d" --no-optional-locks log --branches --not --remotes --oneline | wc -l)
    [ "$n" -gt 0 ] && echo "$(basename "$d") → $n"
  done
done
```

> **Caveat honesto:** `--branches --not --remotes` compara contra las *referencias de seguimiento remotas locales*, no contra el remoto real. Un commit ya subido pero cuyo remoto no está fichasteado localmente aparece como "sin push". Para la decisión de venta hay que confirmar en el remoto: `git ls-remote origin` (solo lectura; **no** `git fetch --prune` en la Fase 1: reescribe referencias locales y borra las de seguimiento. Si hace falta fetch, se hace sin `--prune` y con el token de la cuenta dueña del remoto, nunca con la de la otra entidad) (no forzar si el remoto pide credenciales que no están).

### Resultado agregado

| Ámbito | Repos | Commits "sin push" (suma bruta) |
|---|---|---|
| `~/Dev/personal` | 50 | **≈ 553** |
| `~/Dev/muni` | 41 | **≈ 1.701** |
| Suma distincta (descontando clones duplicados) | — | **≈ 1.719** |

**91 repos** en total (50 en `personal`, 41 en `muni`); **62 con commits sin push**.

Los clones duplicados que inflan la suma y **no** son repos distintos:

- `~/Dev/muni/seguridad-graneros-mfa` → 390 commits = los mismos objetos que `seguridad-graneros`.
- `~/Dev/muni/ferias-api-despliegue-20261026` → 145 commits = los mismos que `ferias-api-graneros`.
- `~/Dev/personal/wt-body-parser-*`, `wt-ci-node-*`, `wt-hefesto-pos*` → worktrees de otros repos, ya contados.

### Repos con más commits sin push (top 15, con los 5 más recientes)

| Repo | Sin push | Últimos 5 commits (hash, fecha, asunto resumido) |
|---|---|---|
| `muni/seguridad-graneros` (+ clon `seguridad-graneros-mfa`) | **390** | ver detalle en §1.1.1 |
| `muni/venta-puestos` | **367** | ver detalle en §1.1.2 |
| `personal/hefesto-scaffold` | **250** | ver detalle en §1.1.3 |
| `muni/scaffold-laravel-filament-pwa` | 36 | — |
| `muni/web-graneros` | 37 | — |
| `personal/hefesto-portal` | 66 | — |
| `muni/ferias-api-graneros` (+ clon `ferias-api-despliegue-20261026`) | 145 | — |
| `personal/portafolio` | 30 | — |
| `personal/cumplimiento-abierto` | 29 | — |
| `personal/hefesto-laravel-candados` | 29 | — |
| `personal/portafolio-backend` | 27 | — |
| `personal/infra-contabo` | 20 | — |
| `muni/control-acceso-graneros` | 18 | — |
| `muni/discapacidad-graneros` | 17 | — |
| `muni/dispositivos-graneros` | 16 | — |

#### 1.1.1 `muni/seguridad-graneros` (390 commits sin push)

```
$ git -C ~/Dev/muni/seguridad-graneros log --branches --not --remotes --oneline -5
```

Top 5 (hash `fecha` asunto):
- `…` 2026-12-06 — ramas de endurecimiento de auditoría, sala de consistencia, a11y de Blade, rendimiento del panel, sala de avisos en vivo, resto de terreno, CVE-2026-10-27, oráculo 429 de token y zona, CI de Asterisk endurecido r2, feature de token de GitHub App, destinatarios de reporte, candados diarios.

Ramas locales adelantadas respecto del upstream (las que hay que empujar o archivar):

```
bugfix/claude-endurecimiento-auditoria        [ahead 12, behind 1703]
bugfix/claude-panico-terreno                  [ahead  7, behind 1703]
bugfix/claude-sala-consistencia                [ahead 17, behind 1703]
bugfix/codex-a11y-blade                        [ahead  2, behind 1703]
bugfix/codex-hallazgos-menores                 [ahead  3, behind 1703]
bugfix/codex-rendimiento-panel                 [ahead  7, behind 1703]
bugfix/codex-sala-avisos-vivo                 [ahead  5, behind 1703]
bugfix/codex-terreno-resto                     [ahead  4, behind 1703]
bugfix/minimax-cve-2026-10-27                  [ahead  6]
bugfix/minimax-cve-20261103                    [ahead  1, behind 1825]
bugfix/oraculo-429-token-y-zona-20261201       [ahead  2, behind  157]
ci/asterisk-endurecido-r2                      [ahead 10, behind  105]
feature/ci-github-app-token                    [ahead  1, behind  445]
feature/claude-destinatarios-reporte-20261124   [ahead 13]
feature/claude-seg-candados-diarios-20261127    [ahead  5, behind    1]
```

#### 1.1.2 `muni/venta-puestos` (367 commits sin push)

```
feature/claude-codigos-servidor-develop-20261206 [ahead 243]
feature/claude-s57-entorno-tutorial-20251102    [ahead  40, behind 1045]
feature/claude-tesoreria-pagos-20251115         [ahead  28, behind  339]
feature/claude-demo-matriz-20251112             [ahead  17, behind  408]
bugfix/claude-venta-ajustes-20251112            [ahead  7]
fix/claude-unicidad-venta-20251109              [ahead  8, behind  520]
```

#### 1.1.3 `personal/hefesto-scaffold` (250 commits sin push)

```
feature/mejoras-nucleo-specs          [ahead  23, behind 435]
feature/docs-passkey-dueno-spec       [ahead   9, behind 653]
feature/graduar-g5                    [ahead   7]
feature/docs-lead-finder-nucleo-spec  [ahead   5, behind 653]
feature/api-openapi-conformidad       [ahead   5, behind 377]
feature/docs-spec-pruebas-faltantes-20261201 [ahead 5, behind 653]
```

### 1.1.2 Stashes (`git stash list`)

**36 stashes en 11 repos** (27 distintos: 9 de ellos están duplicados en el clon `seguridad-graneros-mfa`). **Estos NO están en ningún remoto**: un `git push` no los lleva. Hay que respaldarlos explícitamente (§2.4).

```
personal/hefesto-laravel-shared
  stash@{0}: On fix/auditoria-borrado-rutas: fuera-de-plan: canonizacion del prefijo (MiniMax, 2-dic)

muni/atencionvecino
  stash@{0}: On fix/despliegue-sin-servicios-centrales: respaldo local 2026-10-22 (sops-variables / mimetest)

muni/control-acceso-graneros
  stash@{0}: On develop: wip preexistente, no tocar
  stash@{1}: On fix/sesion-y-cache-fuera-del-panel: wip pre-existente: bump muni-shared/candados
  stash@{2}: On fix/auditoria-2026-08-30: reversion-externa-UserPolicy-1021
  stash@{3}: WIP on feat/reportes-unificados-y-topologia-red: 556fbf3 plan: ciclo 1 …

muni/credenciales-graneros
  stash@{0}: On develop: respaldo local 2026-10-22 (php2shell staged)

muni/discapacidad-graneros
  stash@{0}: On develop: respaldo local 2026-10-22 (sops-variables / mimetest)
  stash@{1}: On develop: staged ajeno preservado 2026-09-09 (mas viejo que origin/develop)
  stash@{2}: On develop: wip preexistente, no tocar
  stash@{3}: On feature/reagendar-entre-meses: wip pre-existente sin relacion, preservado …

muni/feria-graneros
  stash@{0}: On fix/sesion-y-cache-fuera-del-panel: wip pre-existente sin relacion, preservado …

muni/rrhh-graneros
  stash@{0}: WIP on fix/filament-cve-2026-104181: 3ec75a6 Merge pull request #23 …

muni/scaffold-laravel-filament-pwa
  stash@{0}: WIP on (no branch): 44d03ac Merge remote-tracking branch 'origin/bugfix/strix-gate-rango-test-20261031' into HEAD
  stash@{1}: On bugfix/claude-correo-en-log-2026-10-29: WIP: herramientas de agente ajenas al fix

muni/seguridad-graneros  (y el clon seguridad-graneros-mfa, idénticos)
  stash@{0..1}: On feature/telefonia-1511-lab-asterisk: r6 avisos / r6 interrumpida (CUTOVER_GTD)
  stash@{2}: On develop: respaldo local 2026-10-22 (gradle-wrapper)
  stash@{3}: WIP on (no branch): be0b77cb Integrar develop en feature/mfa-unificado …
  stash@{4}: On feat/ui-completa-seguridad-graneros: WIP: Marco.test.tsx - trabajo ajeno no comiteado
  stash@{5}: WIP on main: 714679e2 Release: la cookie de «Recordarme» queda inerte …
  stash@{6}: On fix/sesion-y-cache-fuera-del-panel: wip pre-existente …
  stash@{7}: On fix/xss-onboarding-titulo-descripcion: ajenos: .env.example, docker-compose.yml, e2e/tsconfig.json
  stash@{8}: On fix/xss-onboarding-titulo-descripcion: wip pre-existente composer.lock

muni/web-graneros
  stash@{0}: On fix/xss-onboarding-titulo-descripcion: wip pre-existente …
  stash@{1}: On develop: shield del otro agente + pendientes (comparativa CI)
  stash@{2}: WIP on fix/seeders-demo-produccion: a5b917f El carrusel de la portada …
```

### 1.1.3 Worktrees

```bash
git -C <repo> worktree list     # por repo
ls -1 ~/ai-worktrees            # el gran depósito
```

- `~/ai-worktrees`: **1.367 entradas** — 1.197 con `.git` (worktrees/clones) y 52 sin `.git` (directorios de trabajo, capturas, logs, venvs). Peso: **285 GB** en total (48 GB excluyendo `vendor/`, `node_modules/` y `.git`). Ojo: son casi todas **copias del mismo repo**, así que el peso bruto no es el peso que hay que respaldar (§2.0). **Este directorio es un bind mount del segundo NVMe** (`/srv/rapido/cesar/ai-worktrees`), no una carpeta del disco raíz (§0). Junto a él hay `/srv/rapido/cesar/precopia-worktrees.log` (0 B), que es el área de precopia ya usada en el ecosistema.
- Subdirectorios de servicio: `_integrados`, `_cuarentena`, `_clones`, `_carriles`, `_ref`, `_logs`, `_prompts`, `_planes`, `_planes-respaldo`, `_venvs`, `_tmp-*`, `_pruebas-*`.
- **No tocar `~/ai-worktrees/hefesto-determinismo-100`**: lo está construyendo otra sesión en este momento.
- Repos con más worktrees: `seguridad-graneros` 111 · `hefesto-scaffold` 219 · `infra-contabo` 70 · `hefesto-portal` 44 · `ferias-api-graneros` 43 · `venta-puestos` 38 · `calify-fit-api` 33 · `scaffold-laravel-filament-pwa` 31 · `hefesto-laravel-shared` 23 · `hefesto-laravel-ui` 22 · `discapacidad-graneros` 21.
- `/tmp/ai-worktrees` está **vacío** (los worktrees se movieron a `~/ai-worktrees`).
- `~/Dev/muni/.worktrees/` — depósito de worktrees de los repos de muni: **38 entradas, 16 GB**. No es un bind mount: vive en el disco raíz. Contiene **16 archivos `.env`** (12 a depth 3 desde `~/Dev/muni`, ya cubiertos por §2.3.3, y 4 en `e2e/node_modules/@ffmpeg-installer/ffmpeg/`), de los cuales 6 tienen contenido (>0 B). **2 son secretos reales de la app y exigen respaldo cifrado**: `~/Dev/muni/.worktrees/web-mfa3-20261112/.env` (69 variables con valor) y `~/Dev/muni/.worktrees/web-canal-ferias-20261108/.env` (52 variables con valor); los otros 4 no vacíos son plantillas de terceros (`@ffmpeg-installer`, 54 B cada una). También guarda `secretos-ferias-sops-20261109/`, un worktree de `secretos-graneros` con 6 `.enc.env` (§1.4.2). Los otros tres roots `.worktrees` (`~/Dev/.worktrees`, `~/Dev/scripts/.worktrees`, `~/Dev/ai-core/.worktrees`) **no tienen ningún `.env`**.

### 1.1.4 Ramas locales

Total de ramas locales: hasta **316** en `hefesto-scaffold`, **271** en `seguridad-graneros`, **214** en `venta-puestos`, **120** en `infra-contabo` y `ferias-api-graneros`, **87** en `dispositivos-graneros` y `control-acceso-graneros`, **84** en `scaffold-laravel-filament-pwa`, **81** en `discapacidad-graneros`, **85** en `hefesto-portal`.

Ramas que están **adelantadas** respecto de su upstream (las que contienen trabajo no publicado):

```bash
git -C <repo> for-each-ref --format='%(refname:short)|%(upstream:track)' refs/heads | awk -F'|' '$2 ~ /ahead/'
```

Casos notables: `hefesto-lead-finder feature/lead-finder-omision-segura [ahead 40]` · `hefesto-portal feature/registro-rls-prospecto [ahead 15]` · `infra-contabo feat/sub-plan-c-n8n [ahead 88]` · `infra-contabo feat/islas-runner-off [ahead 70]` · `infra-contabo feat/respaldos-encender [ahead 18]` · `calify-fit feature/claude-integracion-20261121 [ahead 57, behind 12]` · `portafolio-backend bugfix/ci-listo-hospedado [ahead 65]` · `patron-oportuno feature/po-calibracion-lenguaje-r2 [ahead 27]` · `inventario-graneros feature/healthchecks-20261127 [ahead 164]` · `hefesto-laravel-onboarding feature/minimax-cierre-onboarding-5dic [ahead 14]`.

### 1.1.5 Árboles de trabajo con cambios sin commitear

`git status --porcelain` (usar `--no-optional-locks` para no tocar el índice compartido). **58 de los 91 repos tienen cambios sin commitear.** Los de mayor volumen:

| Repo | Archivos modificados |
|---|---|
| `muni/ordenia-docker-coolify-supabase` | 42 |
| `personal/hefesto-scaffold` | 29 |
| `muni/scaffold-laravel-filament-pwa` | 29 |
| `personal/hefesto-portal` | 23 |
| `personal/recordatorios` | 15 |
| `personal/wt-ci-node-arcop-open-gen-auditor-sistema-completo` | 15 |
| `personal/configsync` | 13 |
| `personal/ytm-curator-d` | 11 |
| `muni/SIGDOM` | 9 |
| `personal/calify-fit` | 2 · `muni/feria-graneros` 5 · resto ≤ 3 |

**Estos cambios no están en ningún `git push`.** Un `tar` del working tree es obligatorio en el respaldo (§2.4).

### 1.1.6 Identidad de git por carpeta: a qué cuenta se atribuye cada firma

Una máquina que se vende arrastra el historial de firmas. Si un repo de `~/Dev/muni` firma con el correo de la cuenta personal, ese commit queda atribuido a la cuenta equivocada — y esa mezcla queda como evidencia en el equipo vendido.

#### El script que ya existía

`~/.claude/skills/minimax-con-arquitecto-claude/scripts/contexto/identidad-git.sh` tiene un modo de **solo diagnóstico** (sin argumentos), que no escribe nada:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/contexto/identidad-git.sh
```

Salida (2026-12-07):

```
Identidad de git por carpeta (diagnóstico: no escribe nada)
Global: name=buguenocesar92 email=buguenocesar92@gmail.com
Ya aplicado el include municipal: /home/cesar/.gitconfig-muni

muni (/home/cesar/Dev/muni):
  atencionvecino → name=César Bugueño email=desarrollogranerosweb@gmail.com
  ciberseguridad-graneros → name=César Bugueño email=desarrollogranerosweb@gmail.com
  control-acceso-graneros → name=César Bugueño email=desarrollogranerosweb@gmail.com
  credenciales-graneros → name=César Bugueño email=desarrollogranerosweb@gmail.com
  dahua-bridge → name=César Bugueño email=desarrollogranerosweb@gmail.com

personal (/home/cesar/Dev/personal):
  arcop-open-gen-auditor-sistema-completo → name=buguenocesar92 email=buguenocesar92@gmail.com
  calify-fit → name=buguenocesar92 email=buguenocesar92@gmail.com
  calify-fit-api → name=buguenocesar92 email=buguenocesar92@gmail.com
  configsync → name=buguenocesar92 email=buguenocesar92@gmail.com
  cotizador-stealth → name=buguenocesar92 email=buguenocesar92@gmail.com

Lo que haría --aplicar --ok-cesar --nombre NOMBRE --correo CORREO:
  1) /home/cesar/.gitconfig-muni con la identidad municipal (600)
  2) respaldo de /home/cesar/.gitconfig en /home/cesar/.gitconfig.bak-AAAAMMDD-HHMMSS
  3) /home/cesar/.gitconfig gana la línea "includeIf.gitdir:~/Dev/muni/.path = /home/cesar/.gitconfig-muni"
El correo NO se deduce: lo pasas tú.
```

**No basta para este inventario**: corta en los **5 primeros repos** de cada carpeta (de 50 y 41), no da veredicto por repo, y no cruza la identidad con el dueño del remoto. Por eso se escribió el script de abajo.

> El script original advierte —con razón— que **el correo nunca se deduce: lo pasa César**. El script nuevo respeta esa regla: **no propone ni escribe ningún correo**, solo lee el que ya está configurado en `~/.gitconfig` y en `~/.gitconfig-muni`, y lo compara con el que resuelve cada repo.

#### El script nuevo (solo lectura)

**Ruta:** `/home/cesar/bin/identidad-git-carpeta.sh` (modo `755`).

> **Por qué vive ahí y no junto al original.** El directorio de la skill (`~/.claude/skills/…` → `~/.config-claude/skills/…`) está dentro del repo `~/.config-claude`; escribir ahí dejaría un archivo sin seguimiento en ese repo, y esta tarea es de solo documento. `~/bin/` **no es un repositorio** y ya guarda los scripts operativos del ecosistema (`xeon-diario.sh`, `xeon-limpieza.sh`, `xeon-alivio.sh`, `vigilar-fable`…). Si César quiere que viva en la skill, el archivo se mueve tal cual: no tiene dependencias fuera de `git`.

Qué hace y qué **no** hace:

| Hace (solo lectura) | NO hace |
|---|---|
| Lee `~/.gitconfig` y `~/.gitconfig-muni` con `git config --file` | No escribe `~/.gitconfig` ni `~/.gitconfig-muni` |
| Lee la identidad efectiva de cada repo con `git -C <repo> config --get user.email/user.name` | No crea ni modifica ningún `includeIf` |
| Lee la URL de los remotos (`git remote get-url`) y extrae el dueño | No toca ningún repo: ni working tree, ni índice, ni refs, ni remotos |
| Compara con la identidad esperada de cada carpeta y da veredicto `OK` / `DISTINTA` / `SIN-IDENTIDAD` | No hace `fetch`, `push`, ni ninguna operación de red |
| Informa el dueño del remoto y si es el esperado para esa carpeta | No corrige nada: la corrección la decide César |

Detalle de diseño: **la identidad esperada de cada carpeta se lee de su archivo de origen, saltándose el `includeIf`.** Si el `includeIf` no estuviera aplicado, un repo de `muni` resolvería al correo personal y el script tiene que notarlo; si leyera la esperada a través del `includeIf`, compararía el personal contra el personal y daría **verde falso**.

```bash
bash ~/bin/identidad-git-carpeta.sh          # solo las diferencias
bash ~/bin/identidad-git-carpeta.sh --todos  # tabla completa de los 91 repos
bash ~/bin/identidad-git-carpeta.sh personal # solo una carpeta
```

Salidas: `0` sin diferencias · `1` hay diferencias (solo informa) · `64` uso incorrecto.

#### Salida del script (2026-12-07 14:39 UTC)

```
Identidad de git por carpeta (SOLO LECTURA: no escribe nada)
Fecha: 2026-12-07 14:39 UTC

-- Configuración de git (leída, no modificada) --
Global (/home/cesar/.gitconfig):
  user.name  = buguenocesar92
  user.email = buguenocesar92@gmail.com
Municipal (/home/cesar/.gitconfig-muni):
  user.name  = César Bugueño
  user.email = desarrollogranerosweb@gmail.com
includeIf municipal aplicado: /home/cesar/.gitconfig-muni
  (si está vacío, los repos de muni resuelven al correo personal: eso se reporta abajo)

-- personal (/home/cesar/Dev/personal) --
Cuenta esperada: buguenocesar92
Identidad esperada: name=buguenocesar92 email=buguenocesar92@gmail.com
Propietarios aceptados en el remoto: buguenocesar92 Hefesto-spa
  DISTINTA     hefesto-pos                            name=César Bugueño email=cesar@hefesto.cl | Hefesto-spa | remoto-ok
  DISTINTA     infra-contabo                          name=César Bugueño email=cesar.bugueno@hefesto.studio | Hefesto-spa | remoto-ok
  DISTINTA     wt-hefesto-pos                         name=César Bugueño email=cesar@hefesto.cl | Hefesto-spa | remoto-ok
  Resumen personal: 50 repos · 47 OK · 3 con identidad distinta · 0 sin identidad · 1 sin remoto · 0 con remoto de otro dueño

-- muni (/home/cesar/Dev/muni) --
Cuenta esperada: muni-graneros
Identidad esperada: name=César Bugueño email=desarrollogranerosweb@gmail.com
Propietarios aceptados en el remoto: Graneros-Municipalidad
  Resumen muni: 41 repos · 41 OK · 0 con identidad distinta · 0 sin identidad · 3 sin remoto · 0 con remoto de otro dueño

Total de diferencias: 3 (solo informa: no corrige, no escribe, no toca ningún repo)
Veredicto: hay diferencias. No se corrigen aquí: la corrección la decide César.
```

(Con `--todos` salen las 91 filas; arriba van solo las diferencias, que es lo que importa.)

#### Resultado y lectura

| Carpeta | Repos | Correcto | Distinto | Sin remoto | Dueño de remoto inesperado |
|---|---|---|---|---|---|
| `~/Dev/personal` → `buguenocesar92` | 50 | **47** | **3** | 1 | 0 |
| `~/Dev/muni` → `muni-graneros` | 41 | **41** | 0 | 3 | 0 |

**`~/Dev/muni`: 41 de 41 correctos.** El `includeIf` municipal está aplicado y funcionando: todos los repos de muni resuelven a `César Bugueño <desarrollogranerosweb@gmail.com>`, la identidad de la cuenta `muni-graneros`. Ningún repo de muni firma con la identidad personal. Los 3 sin remoto son `informe-graneros`, `plane-graneros` y `vigilancia-vencimientos` (repos locales sin publicar).

**`~/Dev/personal`: 47 de 50 correctos.** Tres repos firman con un correo distinto del global:

| Repo | Correo con el que firma | Dónde está definido |
|---|---|---|
| `personal/hefesto-pos` | `cesar@hefesto.cl` | `user.email` local del repo |
| `personal/wt-hefesto-pos` | `cesar@hefesto.cl` | `user.email` local del repo |
| `personal/infra-contabo` | `cesar.bugueno@hefesto.studio` | `user.email` local del repo |

Los tres son **identidades locales dentro del repo** (`git config --local`), no del global. Otros 6 repos de `personal` tienen también un `user.email` local, pero con `buguenocesar92@gmail.com` (idéntico al global), así que no cambian nada.

**Lo que no se puede afirmar desde esta máquina:** si `cesar@hefesto.cl` y `cesar.bugueno@hefesto.studio` están o no vinculados a la cuenta de GitHub `buguenocesar92`. `GET /user/emails` devuelve **404** porque al token de `gh` le falta el scope `user` (`gh auth refresh -h github.com -s user` lo arregla). Si esos correos **no** están en la cuenta `buguenocesar92`, los commits de esos tres repos quedan **sin atribuir** (o atribuidos a otra cuenta) en GitHub — que es exactamente el tipo de mezcla que un comprador podría leer en el historial. **Hay que resolverlo antes de la entrega** (§3.1.1).

Ningún repo tiene el remoto en un dueño inesperado. Repartición de dueños de remoto entre los 91: `Hefesto-spa` 44 · `Graneros-Municipalidad` 38 · `buguenocesar92` 5 · sin remoto 4 (`ytm-curator-d`, `informe-graneros`, `plane-graneros`, `vigilancia-vencimientos`).

---

## 1.2 Docker: volúmenes, contenedores y stacks

```bash
docker system df
docker system df -v
docker volume ls
docker ps -a --format '{{.Names}}|{{.Image}}|{{.Status}}'
docker compose ls --all --format json
```

### 1.2.1 Espacio

```
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          168       79        85.43GB   37.41GB (43%)
Containers      192       78        1.533GB   346.3MB (22%)
Local Volumes   345       113       44.74GB   23.3GB (52%)
Build Cache     0         0         0B        0B
```

**345 volúmenes**: 137 con nombre legible + 208 anónimos (hash de 64 caracteres). 113 en uso.

### 1.2.2 Volúmenes con nombre (los legibles, para el mapa de respaldo)

```
aidiag-av-e592fff_storage            ai-diag-db-e592fff_data
asterisk-f5_horario-1511             asterisk_horario-1511
atencion-ensayo_redis                atencion-ensayo_redis_destino
atencion-ensayo_storage              atencion-ensayo_storage_destino
atencionvecino_node_modules_atencionvecino   atencionvecino_storage
av_timeouts_mariadb_data             clamav_escaneo_db
dbpath-migr / dbpath-prueba-nueva / dbpath-prueba-vieja
deploy_bridge-data                    dgm-db-datos
e2e-storage-r6                        ensemble-actas-2569550_uploads
feria_cierre_hmac_mariadb             ferias-demo-mariadb / ferias-demo-storage
firma_graneros_claves                 hefesto-flujos-node-red-it-data
hefesto-lead-finder_exports_data     hefesto-lead-finder_postgres_data
hefesto-lead-finder_redis_data        hefesto-real-actual-restore_data
hefesto_reservas_db-data              hefesto_reservas_odoo-data
lic-bp-ts-data / lic-ts-data-1726 / licencias-graneros_proxy_caddy_data
mariadb_atencionvecino_data           mariadb_calify-fit-api_data
mariadb_licencias-graneros_data       mariadb_seguridad-graneros_data
mariadb_ferias-api-graneros_data      mariadb_hefesto-portal_data
mariadb_seguridad-nivelar_data        ollama_licencias_data
plataforma-graneros_kc_db_data        plataforma-graneros_wiki_data
plataforma-graneros_glitchtip_pg      plataforma-graneros_kuma_sistemas_data
network_discovery_netdisc_db          sg m-db-datos / seg-demo-db-data / seg-f3env-mariadb
typesense_licencias-graneros_data     sigdom-audit_postgres-data
```

### 1.2.3 Volúmenes por tamaño (los que importan para el respaldo)

| Volumen | Tamaño |
|---|---|
| `ollama_licencias_data` | 7.599 GB |
| `mariadb_seguridad-graneros_data` | 2.806 GB |
| `hefesto-trivy-cache` | 1.852 GB |
| `trivy-cache` | 1.847 GB |
| `muni-trivy-cache` | 1.826 GB |
| `trivy-cache-from-rrhh` | 1.759 GB |
| `mariadb_seguridad-nivelar_data` | 1.420 GB |
| `plataforma-graneros_glitchtip_pg` | 1.201 GB |
| `mariadb_ferias-api-graneros_data` | 1.007 GB |
| `mariadb_hefesto-portal_data` | 747 MB |
| `mariadb_licencias-graneros_data` | 349.9 MB |
| `mariadb_atencionvecino_data` | 203.7 MB |
| `seg-demo-db-data` | 204 MB |
| `sgm-db-datos` | 201.9 MB |
| `dgm-db-datos` | 159.7 MB |
| `network_discovery_netdisc_db` | 167 MB |
| `deps_cotizador_tmp_pgdata` | 99.85 MB |
| `plataforma-graneros_wiki_data` | 84.84 MB |
| `plataforma-graneros_kuma_sistemas_data` | 72.87 MB |
| `plataforma-graneros_kc_db_data` | 69.92 MB |

Los `*-trivy-cache` / `*-cache*` son cachés de escaneo y **no** se respaldan (se regeneran). Los `*_data` de MariaDB/Postgres **sí**.

### 1.2.4 Stacks compose activos (35 proyectos)

```
adguard-home            running(1)          ~/Dev/adguard-home/docker-compose.yml
ai-quota-monitor        running(1)          ~/ai-quota-monitor/docker-compose.yml
asterisk                running(1)          ~/ai-worktrees/seg-asterisk/infra/asterisk/…
asterisk-f5             running(3)          ~/ai-worktrees/seg-tel-f5/infra/asterisk/…
calify-fit-api          running(2)          ~/Dev/personal/calify-fit-api/docker-compose.yml
calify-pgtest           running(2)          ~/ai-worktrees/deps-calify-fit-api/…
control-acceso-graneros exited(4)          ~/Dev/muni/control-acceso-graneros/docker-compose.yml
cumplimiento-abierto    running(2)          ~/Dev/personal/cumplimiento-abierto/docker-compose.pruebas.yml
dispositivos-graneros  running(2)          ~/Dev/muni/dispositivos-graneros/…
ferias-api-graneros     running(4)          ~/Dev/muni/ferias-api-graneros/…
hefesto-portal          running(4)          ~/ai-worktrees/hc-hefesto-portal/…
hefesto-scaffold        running(2)          ~/Dev/personal/hefesto-scaffold/docker-compose.yml
inventario-graneros     running(4)          ~/Dev/muni/inventario-graneros/…
monitoring              running(2)          ~/Dev/network_discovery/monitoring/…
plataforma-graneros     running(3)          ~/Dev/muni/plataforma-graneros/…
portafolio-backend      running(4)          ~/Dev/personal/portafolio-backend/docker-compose.yml
recordatorios           running(2)          ~/ai-worktrees/hc-recordatorios/
scaffold-laravel-filament-pwa running(3)    ~/Dev/muni/scaffold-laravel-filament-pwa/…
seguridad-graneros      running(8)          ~/Dev/muni/seguridad-graneros/docker-compose.yml
vigilancia-ia           running(1)          ~/vigilancia-ia/docker-compose.yml
xeon-monitor             running(2)          ~/xeon-monitor/docker-compose.yml
```

**Contenedores: 192 en total, 78 activos.** Los `seg-mfa-{db,redis}-*` (10 pares) son de pruebas de MFA y no se respaldan.

### 1.2.5 Nota sobre Docker rootless

**No hay Docker rootless en esta máquina.** El único contexto es el rootful por socket del sistema:

```
$ docker context ls
default *   unix:///var/run/docker.sock
$ echo "$DOCKER_HOST"   → (vacío)
$ ls ~/.local/share/docker → No existe el archivo o el directorio
```

→ Todos los volúmenes del punto 1.2.1 están en `/var/lib/docker/volumes/`. **No hay un segundo almacén rootless queventoryar.** Si el `docker context ls` mostrara un contexto `rootless` en el futuro, hay que repetir `docker volume ls` y `docker system df -v` **contra ese contexto** (`docker --context rootless volume ls`).

---

## 1.3 PostgreSQL, MariaDB y Redis (nombres y tamaños, sin volcar datos)

### 1.3.1 MariaDB — 13 instancias accesibles con credencial de root del contenedor

```bash
docker exec <contenedor> sh -c 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb -u"${MARIADB_ROOT_USER:-root}" -e "SELECT table_schema AS bd, ROUND(SUM(data_length+index_length)/1048576,1) AS mb FROM information_schema.tables GROUP BY table_schema;"'
```

| Contenedor | Base principal | Tamaño | Bases `*_test` (cant.) |
|---|---|---|---|
| `seguridad-graneros-app-mariadb` | `sistema` | **114.5 MB** + `mysql` 37.0 MB | muchas (~100) |
| `mariadb_licencias-graneros_data` (volumen) | `mariadb_licencias-graneros_data` | 349.9 MB | — |
| `cumplimiento-abierto-mariadb-1` | `cumplimiento_pruebas` | 0.0 MB | — |
| `calify-fit-api-app-mariadb` | `sistema` | 1.4 MB + `mysql` 17.2 MB | ~18 |
| `inventario-graneros-app-mariadb` | `sistema` | 1.7 MB + `mysql` 13.8 MB | ~25 |
| `ferias-api-graneros-app-mariadb` | `sistema` | 1.5 MB + `mysql` 28.2 MB | ~40 |
| `scaffold-laravel-filament-pwa-app-mariadb` | `sistema` | 1.3 MB + `mysql` 10.9 MB | ~30 |
| `dispositivos-graneros-app-mariadb` | `sistema` | 1.6 MB + `mysql` 12.0 MB | ~30 |
| `recordatorios-app-mariadb` | `sistema` | 0.7 MB + `mysql` 5.8 MB | ~8 |
| `hefesto-scaffold-app-mariadb` | `sistema_def_*_test` | ~1.4 MB c/u | ~14 |
| `hefesto-portal-app-mariadb` | `sistema` | 4.3 MB + `mysql` 19.2 MB | ~20 |

Todas las demás instancias (`seg-mfa-db-*`, `req-carreras-db`, `inv-importar-planillas-db`, `pest-develop-verde-db`, `seg-f3env-mariadb`, `av-mariadb-timeouts-test`, `cag-timeouts-mariadb`, `cap-auditoria-mariadb`, `cve126714-mariadb-r3`, `ca-mfa126-db`, `candados-aislado-db`, `app-base-mariadb`) son **de pruebas**, no se respaldan.

### 1.3.2 PostgreSQL — 4 instancias

```bash
docker exec <contenedor> sh -c 'PGPASSWORD="$POSTGRES_PASSWORD" psql -U "${POSTGRES_USER:-postgres}" -d "${POSTGRES_DB:-postgres}" -tAc "SELECT datname, pg_size_pretty(pg_database_size(datname)) FROM pg_database WHERE datistemplate = false ORDER BY pg_database_size(datname) DESC;"'
```

| Contenedor | Bases | Tamaño mayor |
|---|---|---|
| `calify-pgtest-postgres` | `sistema_def_calify_legal_test` | 18 MB |
| | `sistema_def_cobros_conciliacion_r2_test` | 17 MB |
| | `sistema_def_calify_lapida_vault_test` | 11 MB |
| `portafolio-backend-app-postgres` | `sistema_test` | 12 MB |
| | `sistema` | 9894 kB |
| `cumplimiento-abierto-postgres-1` | `cumplimiento_pruebas` | 7590 kB |
| `cotiz-org-pg` | — | (proyecto en curso, `postgres:17-alpine`) |

Las cuatro son de desarrollo/pruebas. **Ninguna base de producción vive en el Xeon**: producción está en Contabo y en el VPS municipal. Aun así, las dos `sistema` de `portafolio-backend` y `hefesto-portal` se respaldan por costo cero.

### 1.3.3 Redis — 21 instancias

```bash
docker exec <contenedor> sh -c 'redis-cli DBSIZE; redis-cli INFO memory | grep used_memory_human'
```

| Contenedor | DBSIZE | Memoria |
|---|---|---|
| `seguridad-graneros-app-redis` | **1.594** | 4.73 MB |
| `seg-r3-redis` | 10 | 2.10 MB |
| `seg-mfa-redis-c736b6` | 3 | 1.86 MB |
| `ferias-api-graneros-app-redis` | 1 | 1.31 MB |
| `portafolio-backend-app-redis` | 0 | 1.28 MB |
| `hefesto-portal-app-redis` | 0 | 1.08 MB |
| `calify-fit-api-app-redis`, `hefesto-scaffold-app-redis`, `calify-pgtest-redis`, `recordatorios-app-redis`, `seg-mfa-redis-*` (9) | 0 | ~0.99 MB c/u |
| `dispositivos-graneros-app-redis` | — | `NOAUTH` (requiere clave) |
| `scaffold-laravel-filament-pwa-app-redis` | — | `NOAUTH` (requiere clave) |

**Redis del sistema (host, fuera de Docker):** `redis-server.service` activo, `DBSIZE 41`, `used_memory_human 4.46 MB`, `dir` y `dbfilename` por defecto, `/var/lib/redis` con 4 KB. **Este es el único Redis del host y sí guarda estado de sesión** → respaldar.

Los `seg-mfa-redis-*` son de pruebas de MFA: no respaldar.

---

## 1.4 Claves age y sops — **solo rutas y nombres, ningún contenido**

> Nada de este apartado se imprime: ni claves privadas, ni claves públicas derivadas, ni contenido cifrado. Solo rutas, tamaños y nombres de archivo.

### 1.4.1 Identidades privadas (las que descifran todo lo demás)

| Ruta | Tamaño | Nota |
|---|---|---|
| `/home/cesar/.age/key.txt` | 189 B | identidad age principal (`0600`) |
| `/home/cesar/.age/keygen.log` | 75 B | bitácora de creación |
| `/home/cesar/.config/sops/age/keys.txt` | — | identidad age de sops (la que usa `sops`) |
| `/home/cesar/.config/sops/age/keys.txt.nuevo` | — | identidad secundaria |
| `/home/cesar/.config/sops/age/hefesto.txt` | — | identidad de la entidad Hefesto |
| `/home/cesar/.config/sops/age/infra-contabo.txt` | — | identidad de infra-contabo |
| `/home/cesar/.config/sops/age/infra-ensayo.txt` | — | identidad de infra-ensayo |
| `/home/cesar/.config/sops/age/` | — | directorio completo (5 archivos de clave) |

### 1.4.2 Archivos cifrados con sops en los repos

| Ruta | Contenido |
|---|---|
| `~/Dev/muni/secretos-graneros/atencion/produccion.enc.env` | variables de producción de atención |
| `~/Dev/muni/secretos-graneros/web-graneros/produccion.enc.env` | variables de producción del portal web |
| `~/Dev/muni/secretos-graneros/seguridad/produccion.enc.env` | variables de producción de seguridad |
| `~/Dev/muni/secretos-graneros/dispositivos/produccion.enc.env` | variables de producción de dispositivos |
| `~/Dev/muni/secretos-graneros/inclusion/produccion.enc.env` | variables de producción de inclusión |
| `~/Dev/muni/secretos-graneros/bin/panel.env` | variables del panel (cifradas) |
| `~/Dev/muni/secretos-graneros/bin/panel.env.ejemplo` | **plantilla**, no contiene secretos |
| `~/Dev/muni/.worktrees/secretos-ferias-sops-20261109/atencion/produccion.enc.env` | copia física en worktree — contenido cubierto por el bundle (§2.3.2) |
| `~/Dev/muni/.worktrees/secretos-ferias-sops-20261109/ferias/produccion.enc.env` | copia física en worktree — **no existe en el HEAD canónico**; contenido cubierto por el bundle (§2.3.2) |
| `~/Dev/muni/.worktrees/secretos-ferias-sops-20261109/seguridad/produccion.enc.env` | copia física en worktree — contenido cubierto por el bundle (§2.3.2) |
| `~/Dev/muni/.worktrees/secretos-ferias-sops-20261109/dispositivos/produccion.enc.env` | copia física en worktree — contenido cubierto por el bundle (§2.3.2) |
| `~/Dev/muni/.worktrees/secretos-ferias-sops-20261109/inclusion/produccion.enc.env` | copia física en worktree — contenido cubierto por el bundle (§2.3.2) |
| `~/Dev/muni/.worktrees/secretos-ferias-sops-20261109/web-graneros/produccion.enc.env` | copia física en worktree — contenido cubierto por el bundle (§2.3.2) |
| `~/Dev/personal/infra-contabo/group_vars/contabo/secretos.sops.yaml` | secretos de la infra Contabo |
| `~/Dev/personal/infra-contabo/group_vars/ensayo/secretos.sops.yaml` | secretos del ensayo |
| `~/Dev/personal/mvp/hefesto-bundle/.sops.yaml` | recipients |
| `~/Dev/personal/mvp/hefesto-s3-gateway-rclone-gdrive/.sops.yaml` | recipients |

Configuraciones sops: `~/Dev/muni/secretos-graneros/.sops.yaml` (6 recipients) · `~/Dev/personal/infra-contabo/.sops.yaml` (2 recipients) · `hefesto-bundle` (1) · `hefesto-s3-gateway-rclone-gdrive` (1).

> **`.enc.env`: 5 en el repo canónico + 6 en el worktree = 11 copias físicas.** Las 5 primeras son las de la tabla de arriba, en `~/Dev/muni/secretos-graneros/` (la sexta cifrada de ese repo es `bin/panel.env`, que **no** es `.enc.env`). Las 6 del worktree están en `~/Dev/muni/.worktrees/secretos-ferias-sops-20261109/` e incluyen `ferias/produccion.enc.env`, que **no existe en el HEAD canónico** (solo en la rama `feature/claude-ferias-sops-20261109`). **El contenido de las 6 sí queda cubierto por el bundle** (§2.3.2): esa rama es una ref viva del repo canónico (`eac885f`) y `git bundle create --all` la arrastra; lo que faltaba era la lista de rutas físicas.

**Los recipients públicos** (clave pública, no secreta) están declarados en esos `.sops.yaml` y se extraen sin mostrar nada sensible:

```bash
grep -oE 'age1[0-9a-z]{58}' <repo>/.sops.yaml | sort -u
```

### 1.4.3 Other secrets on the machine

| Ruta | Qué es |
|---|---|
| `~/.cf-token`, `~/.cf-token-muni` | tokens de Cloudflare |
| `~/.config/cf-graneros.token`, `~/.config/cf-kraftdo.token` | tokens de Cloudflare (muni / Hefesto) |
| `~/.config/panel-graneros-secret`, `~/.config/panel-inclusion-secret` | secretos del panel |
| `~/.config/.wrangler/` | sesión de wrangler (Cloudflare) |
| `~/.docker/.token_seed` | semilla de token de Docker |
| `~/.claude/.credentials.json` (5.801 B) | credencial OAuth de Claude Code |
| `~/.codex/auth.json` (3.976 B) | credencial de Codex |
| `~/.config/minimax/api-key`, `~/.config/minimax/cuentas/cuenta2.key` | llaves de MiniMax (2 cuentas) |
| `~/.config/gh/hosts.yml` (398 B) | 3 tokens de GitHub |
| `~/.git-credentials` | vacío |
| `~/.wg/private.key`, `~/.wg/public.key` (45 B c/u) | **llave privada de WireGuard** |
| `~/.nuevo-secreto.txt` | archivo suelto con un secreto |
| `~/.emulator_console_auth_token` | token de emulador |
| `~/.ansible/galaxy_token` | token de Ansible Galaxy |
| `~/.azure/msal_token_cache.json` | caché de sesión Azure |
| `~/actions-runner-venta-puestos/.credentials`, `.credentials_rsaparams` | **token de registro del runner** |

Además, **74 archivos `.env`** en `personal` y `muni` a profundidad ≤3: **26 en la raíz de los repos** (de 0 B —`seguridad-graneros-mfa`— a 28.184 B —`seguridad-graneros`—) y **48 un nivel más abajo** (subdirectorios de repo y `~/Dev/muni/.worktrees/`). **34 de los 74 tienen contenido** (>0 B). Todos son secretos en claro.

---

## 1.5 Tailscale y WireGuard

### 1.5.1 Tailscale

```bash
tailscale status
tailscale status --json
tailscale debug prefs | grep -E '"(ExitNodeID|AdvertiseRoutes|ShieldsUp|CorpDNS|Hostname)"'   # filtrado: no volcar el JSON completo
tailscale serve status
```

| Dato | Valor |
|---|---|
| Tailnet | `tail864b6d.ts.net` |
| Nodo propio | `xeon-x99` · `100.88.136.51` · `fd7a:115c:a1e0::7732:8834` |
| Estado del backend | `Running` |
| Peers | 5 |
| Rutas anunciadas (`AdvertiseRoutes`) | `null` |
| Exit node | ninguno (`ExitNodeID` vacío) |
| DNS corporativo | `false` |
| `ShieldsUp` | `false` |
| `tailscale serve` | sin configuración |
| Servicio | `tailscaled.service` (system), activo |

Peers:

| Nombre | IP Tailscale | Estado |
|---|---|---|
| `vps-graneros` (tagged-devices) | 100.70.63.120 | online |
| `cesar-thinkpad-e490` | 100.113.251.71 | online |
| `cesar` (Windows) | 100.70.105.19 | offline, hace 11 d |
| `habitacin-familiar` (Android) | 100.82.57.96 | offline, hace 5 h |
| `redmi-note-15-pro-5g` | 100.88.30.76 | offline, hace 3 d |

La **clave de estado de Tailscale** vive en `/var/lib/tailscale` (root) → **no inspeccionada** (requiere privilegios). El estado en disco se borra con `tailscale logout` (§3.3).

### 1.5.2 WireGuard

```bash
which wg        → /usr/bin/wg
ls -la ~/.wg/   → private.key (600, 45 B), public.key (600, 45 B)
sudo -n wg show → «sudo: interactive authentication is required»
```

**`wg show` NO se pudo ejecutar: requiere privilegios de root.** No hay archivo `wg0.conf` en `~/.wg/`; la configuración de la interfaz está en otro lugar (no inspeccionado).

→ **Antes de entregar la máquina hay que enumerar las interfaces con `sudo wg show` y confirmar que ninguna queda activa.** Un `wg` con una interfaz arriba es una puerta abierta a la red de la VPS.

---

## 1.6 `systemctl --user`: unidades y timers

```bash
systemctl --user list-unit-files --state=enabled --no-pager
systemctl --user list-timers --all --no-pager
systemctl --user cat <timer>.timer
```

### 1.6.1 Timers activos (27) — qué hace cada uno

| Timer | Calendario | Qué hace |
|---|---|---|
| `xeon-alivio.timer` | cada 1 min | Apaga stacks prescindibles y limita el CI cuando el host se satura |
| `xeon-monitor-cd.timer` | cada 2 min | Despliega `xeon-monitor` de `main` si su CI está verde |
| `xeon-monitor-vigila.timer` | cada 2 min | Publica unidades caídas, bucles de reinicio y despliegues que no corren |
| `xeon-rc-orchestrator-cd.timer` | cada 2 min | Despliega `xeon-rc-orchestrator` de `origin/main` con CI verde |
| `xeon-rc-orchestrator-cuenta.timer` | cada 5 min | Traspasa el Remote Control cuando cambia la cuenta de Claude Code |
| `ai-quota-monitor-cd.timer` | cada 5 min | Despliega el monitor de cuotas de IA si el CI está verde |
| `patron-oportuno-cd.timer` | cada 5 min | Despliega `patron-oportuno` de `main` con CI verde |
| `vigilar-fable.timer` | cada 5 min | Avisa por Telegram cuando una sesión de Claude queda sin uso |
| `reporte-proyectos.timer` | cada 30 min | Reporte de avance por Telegram (solo si cambió) |
| `xeon-podar-contenedores.timer` | cada 1 h | `docker stop` de contenedores de test huérfanos |
| `xeon-limpieza.timer` | cada 6 h (00/6:30) | Limpieza de disco (Docker, CI, cachés) |
| `muni-vencimientos.timer` | 07:30 diario | Vigilante de vencimientos de dominios y certificados (muni) |
| `muni-vencimientos-vigilante.timer` | 12:00 diario | Alerta si el vigilante lleva > 3 días sin éxito |
| `notion-obsidian.timer` | cada 15 min | Sincroniza Notion → bóveda de Obsidian |
| `vigia-vpn-ssh.timer` | cada 15 min | Mide VPN/SSH a Graneros, RAM y carga |
| `xeon-diario.timer` | 22:00 diario | Resumen diario del Xeon a Telegram |
| `minimax-nocturno.timer` | 02:30 diario | Auditoría `ponytail-audit` de N repos de Graneros en rotación (solo lectura) |
| `strix-guard.timer` | 03:40 diario | Escaneo de seguridad con Strix de N repos en rotación |
| `strix-guard-salud-hooks.timer` | 04:20 diario | Verificación de salud de los hooks del gate (solo lectura) |
| `limpiar-tmp.timer` | 04:15 diario | Limpieza de temporales viejos de `/tmp` |
| `limpieza-semanal.timer` | semanal | Limpieza semanal del equipo (Docker y cachés, parte sin root) |
| `revision-semanal.timer` | domingo 02:30 | `/code-review`, `/security-review` y codex review de los repos activos (solo lectura) |
| `launchpadlib-cache-clean.timer` | diario 00:26 | Limpieza de caché de launchpadlib (del sistema) |
| `ubuntu-insights-*.timer` | sistema | Recolección de telemetría de Ubuntu (sin relación con el proyecto) |
| `snap.firmware-updater.firmware-notifier.timer` | sistema | Notificador de firmware |
| `recordatorio-kuma-12dic.timer` | 2026-12-12 09:00 | Recordatorio puntual (transient) |

### 1.6.2 Servicios de usuario habilitados (los que hay que detener el día de la entrega)

```
actions-runner-venta-puestos.service   ← runner de GitHub Actions (ver §3.4)
asistente-cas-backend.service          asistente-cas-web.service
ci-xeon-bot-telegram.service           claude-rc.service
claude-usage-relay.service             cswap-tablero.service
disco-guardian.service                 filter-chain.service
syncthing.service                      tunel-ssh-contabo.service
vigilancia-ia.service                  xeon-rc-orchestrator.service
xeon-telegram-listener.service         xeon-rc-orchestrator-cuenta.path
```

`actions-runner-ferias.service` está **disabled** pero instalado.

`asistente-cas-*` y `syncthing` tocan datos de la bóveda; `tunel-ssh-contabo` y `claude-rc` son túneles de control remoto; `disco-guardian` y `filter-chain` vigilan el disco.

### 1.6.3 Servicios del sistema relevantes

```
docker.service        active running
redis-server.service  active running
ssh.service           active running
tailscaled.service    active running
```

No hay MariaDB ni PostgreSQL a nivel de sistema: **todas las bases viven en Docker**.

---

## 1.7 Lo que NO se pudo inventariar (y por qué)

> Los `gh auth refresh ...` de la columna «Cómo resolverlo» **modifican los scopes del token local**: no son de la Fase 1. Se hacen el día de la entrega (§3.1), por cuenta y con `-u <cuenta>`, nunca con `gh auth switch`.

| Ítem | Motivo | Cómo resolverlo antes de entregar |
|---|---|---|
| Llaves SSH **de cuenta** en GitHub (`buguenocesar92`, `muni-graneros`, `cbuguenom3lla`) | El token de `gh` no tiene el scope `admin:public_key` → `GET /user/keys` devuelve 404 | `gh auth refresh -h github.com -s admin:public_key` y luego `gh api /user/keys` |
| Runners a nivel de **organización** `Hefesto-spa` | El token no tiene `admin:org` → 403 | `gh auth refresh -h github.com -s admin:org` y luego `gh api /orgs/Hefesto-spa/actions/runners` |
| `sudo wg show` (interfaces WireGuard) | Requiere contraseña de sudo interactiva | Correr con `sudo` antes de la entrega |
| `/var/lib/tailscale` (clave de estado del nodo) | Requiere root | Se elimina con `tailscale logout` |
| `/etc/redis/redis.conf` completo | Lectura parcial: solo `dir`, `dbfilename`, `port`, `bind`; el resto exige root | `sudo grep -vE '^\s*#' /etc/redis/redis.conf` |
| Contenido de `/etc/`, `/srv/rapido` y `/opt` | Fuera del alcance inventariado | Revisión manual antes de entregar |
| Tamaño total de `~/ai-worktrees` (1.367 entradas) | Medido: **285 GB** (48 GB sin `vendor/`, `node_modules/` ni `.git`). 9 directorios `storage/` con dueño root dan "Permission denied" y no se contaron | `sudo du -sh ~/ai-worktrees` para el total con los directorios de root |
| Volúmenes Docker **rootless** | No hay Docker rootless en esta máquina | Repetir `docker --context rootless volume ls` si algún día existe |
| Si `cesar@hefesto.cl` y `cesar.bugueno@hefesto.studio` están vinculados a la cuenta `buguenocesar92` | `GET /user/emails` devuelve **404**: al token de `gh` le falta el scope `user` | `gh auth refresh -h github.com -s user` y luego `gh api /user/emails` (§3.1.1) |
| `.env` dentro de los worktrees (no en la raíz de los repos) | Inventariados a profundidad ≤3: 74 en total, 34 no vacíos (§1.4.3) | `find ~/ai-worktrees ~/Dev/muni/.worktrees -name '.env' -not -path '*/vendor/*'` antes del respaldo |

---

# 2. Respaldo cifrado

> **FASE 2 — escribe SOLO en el disco externo.** Nada de esta sección borra ni modifica nada en el Xeon (ni `rm` sobre datos de origen, ni revocaciones).
> **Separación de entidades:** todo se cifra **por entidad** con sus propios receptores age (`receptores-muni.txt` solo para Graneros, `receptores-personal.txt` solo para Hefesto/personal) y se guarda en `$DEST/muni/` o `$DEST/personal/`. Nunca se cifra material de una entidad a los receptores de la otra. Lo que no se puede clasificar se **omite y se anota** (`SIN-CLASIFICAR`) para decidirlo a mano.

**Objetivo:** que, con el Xeon apagado y sin red, se pueda reconstruir todo el material de las tres entidades desde el disco externo.

**Restricción dura:** `/` está al 95 % (47 GB libres). **Nada se escribe en el Xeon.** Todo se genera y se cifra en streaming directo al disco externo.

## 2.0 Preparación

```bash
set -o pipefail      # un fallo en cualquier parte de una tubería debe cortar, no producir un .age vacío

# 1. Conectar el disco externo y verificar que NO es ninguno de los dos NVMe
lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN,MOUNTPOINT
#    → el externo debe aparecer con TRAN distinto de nvme y con su propio MODELO/SERIAL
EXT=/dev/<XDG>       # partición del disco externo, copiada de la salida anterior
[ "$(lsblk -dno TRAN "/dev/$(lsblk -no PKNAME "$EXT")")" != "nvme" ] && echo "externo OK" || echo "ES UN NVMe: PARAR"

# 2. Montarlo (SOLO lectura al principio, para inventariar antes de escribir)
sudo mkdir -p /mnt/respaldos-xeon
sudo mount -o ro,noatime "$EXT" /mnt/respaldos-xeon
ls /mnt/respaldos-xeon          # confirmar que es el disco correcto y qué contiene
sudo mount -o remount,rw /mnt/respaldos-xeon    # solo tras esa confirmación

# 3. Estructura de destino: una rama por entidad
DEST=/mnt/respaldos-xeon/xeon-2026-12-07
sudo mkdir -p "$DEST"/inventario "$DEST"/{muni,personal}/{bases,secretos,git,config,memoria,reportes}
sudo chown -R "$USER" "$DEST"

# 4. Ayudantes (se pegan una vez por sesión)
cif() { age -R "$DEST/inventario/receptores-$1.txt"; }      # uso: ... | cif muni > salida.age
# Entidad de un contenedor/volumen por nombre; lo desconocido NO se respalda hasta clasificarlo a mano.
ent() { case "$1" in
  *hefesto*|*calify*|*lead-finder*|*scaffold*) echo personal;;
  *graneros*|*atencion*|*seguridad*|*ferias*|*dispositivos*|*inventario*|*licencias*|*firma*|*sigdom*|*dgm*|*sgm*|*clamav*|*recordatorios*|*nivelar*) echo muni;;
  *) echo SIN-CLASIFICAR;; esac; }
# Entidad de un árbol git por el dueño de su remoto
ent_git() { case "$(git -C "$1" remote get-url origin 2>/dev/null)" in
  *Graneros-Municipalidad*|*github-graneros*) echo muni;;
  *Hefesto-spa*|*buguenocesar92*) echo personal;;
  *) echo SIN-CLASIFICAR;; esac; }
```

**Antes de escribir nada, calcular el espacio necesario.** El peso bruto de todo lo que hay en el Xeon es de **~435 GB**, pero ese número es engañoso: las 1.197 entradas de `~/ai-worktrees` son casi todas **copias del mismo repo** (mismo `.git`, mismo historial). Hay dos estrategias y la elección cambia el disco que hace falta.

> **La estrategia A no es solo una opción más cómoda: es obligatoria si el segundo NVMe se sanitiza.** Los 285 GB de worktrees viven en `/srv/rapido`, que es el disco que se retira por defecto (§0, §3.5). Si ese disco se borra, lo único que sobrevive del material de trabajo son los bundles y los parches.

**Estrategia A — la recomendada (bundles + parches).** El bundle de git (§2.4.1) ya lleva **todo el historial y todas las ramas**; el parche de stashes (§2.4.2), el mbox de commits sin push (§2.4.3) y los archivos sin commitear (§2.4.4) llevan **todo lo que no está en el bundle**. No hace falta copiar 285 GB de worktrees: se respaldan los repos originales y lo que está sucio.

| Origen | Tamaño (estrategia A) |
|---|---|
| Bundles de git de los 91 repos + parches + sin-push | ~15–25 GB |
| Bases de datos (MariaDB + PostgreSQL dumps) | ~3 GB comprimido |
| Volúmenes de datos Docker (solo los `*_data` con contenido real) | ~20 GB |
| Secretos, claves age, `.env`, credenciales | ~1 GB |
| `~/Dev/reports` + `~/Dev/informes` | ~5 GB |
| `~/.config-claude` + `~/.claude/projects/*/memory` | ~1 GB (de los 20 GB de `~/.claude`, solo las memorias) |
| **Disco externo mínimo** | **≥ 80 GB** |

> **Los `qcow2` de CI (27 GB en `/var/lib/ci-xeon`) no se respaldan por defecto.** Son imágenes base de las VMs de `ci-xeon`: se regeneran, y perderlas cuesta tiempo de CI, no datos. Si César quiere conservar `golden.qcow2` (la que ahorra más tiempo), basta con copiarla al disco externo; los otros tres son variantes de diagnóstico y se pueden dejar.

**Estrategia B — copia literal (todo el árbol de archivos).** Se copian también los worktrees, los `vendor/` y los `node_modules/`:

| Origen | Tamaño (estrategia B) |
|---|---|
| `~/ai-worktrees` | **285 GB** (48 GB sin `vendor/`, `node_modules/` ni `.git`) |
| `~/Dev/muni` | 78 GB |
| `~/Dev/personal` | 22 GB |
| `~/.claude` | 20 GB |
| `~/Dev/ai-worktrees` | 16 GB |
| `~/.codex` | 5,3 GB |
| `~/Dev/reports` + `~/Dev/informes` | ~5 GB |
| Volúmenes Docker con datos | ~20 GB |
| `~/Dev/worktrees` | 1,1 GB |
| **Total bruto** | **~435 GB** → disco externo de **≥ 500 GB** |

Con `restic` o `borg` la estrategia B baja mucho: los worktrees son copias del mismo repo, así que la deduplicación colapsa casi todo lo repetido. Con la estrategia A el disco externo de 80 GB alcanza de sobra.

> **Nota sobre `~/.claude` (20 GB) y `~/.codex` (5,3 GB):** son, sobre todo, historial de sesiones y cachés. Lo que hay que respaldar sí o sí son las **memorias** (`~/.claude/projects/*/memory`, §2.5) y `~/.config-claude` (§2.3.6). El resto del historial de sesiones es material de trabajo de IA, no material de negocio: conviene decidir explícitamente si se respalda o se descarta, y no arrastrarlo por inercia.

## 2.1 Receptores age

Los receptores son **claves públicas** (públicas por definición; no son la clave privada). Un archivo por entidad, extraído de los `.sops.yaml` de esa entidad y de ninguna otra:

```bash
grep -oE 'age1[0-9a-z]{58}' ~/Dev/muni/secretos-graneros/.sops.yaml | sort -u > "$DEST/inventario/receptores-muni.txt"
{ grep -oE 'age1[0-9a-z]{58}' ~/Dev/personal/infra-contabo/.sops.yaml
  grep -oE 'age1[0-9a-z]{58}' ~/Dev/personal/mvp/hefesto-bundle/.sops.yaml; } | sort -u > "$DEST/inventario/receptores-personal.txt"
wc -l "$DEST"/inventario/receptores-*.txt     # esperado: muni 6, personal ≥2
```

**Usar los mismos recipients que los `.sops.yaml`** para que el respaldo se pueda descifrar con la herramienta que ya existe en el ecosistema.

## 2.2 Volcados de bases de datos

### MariaDB

```bash
for c in $(docker ps --format '{{.Names}}' | grep -Ei 'mariadb|mysql'); do
  e=$(ent "$c"); [ "$e" != SIN-CLASIFICAR ] || { echo "clasificar a mano: $c" >> "$DEST/inventario/sin-clasificar.txt"; continue; }
  name="mariadb-$(echo "$c" | tr '/' '_')"
  docker exec "$c" sh -c '
    MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-dump \
      --single-transaction --routines --triggers --events --quick \
      -u"${MARIADB_ROOT_USER:-root}" --all-databases' \
    | cif "$e" > "$DEST/$e/bases/$name.sql.age" || echo "FALLÓ: $c" >> "$DEST/inventario/fallos.txt"
done
```

- `--single-transaction` es indispensable: no bloquea las escrituras.
- `MYSQL_PWD` en vez de `-p` evita que la contraseña aparezca en `ps`.
- `--all-databases` incluye `sistema` **y** las bases `*_test`. Para no inflar el respaldo, filtrar después: son < 5 MB en total.
- Redis y Postgres se tratan aparte (§2.2.2, §2.2.3).

### PostgreSQL

```bash
for c in $(docker ps --format '{{.Names}}' | grep -Ei 'postgres|pg-'); do
  e=$(ent "$c"); [ "$e" != SIN-CLASIFICAR ] || { echo "clasificar a mano: $c" >> "$DEST/inventario/sin-clasificar.txt"; continue; }
  name="pg-$(echo "$c" | tr '/' '_')"
  docker exec "$c" sh -c '
    PGPASSWORD="$POSTGRES_PASSWORD" pg_dumpall -U "${POSTGRES_USER:-postgres}"' \
    | cif "$e" > "$DEST/$e/bases/$name.sql.age" || echo "FALLÓ: $c" >> "$DEST/inventario/fallos.txt"
done
```

### Redis

El RDB nunca se escribe en claro en el disco externo: va por tubería directo a `age`.

```bash
# Redis de Docker: RDB (formato nativo). El volcado se genera en el contenedor, se envía por tubería y se borra allí (/tmp del contenedor).
for c in $(docker ps --format '{{.Names}}' | grep -Ei 'redis' | grep -v 'seg-mfa'); do
  e=$(ent "$c"); [ "$e" != SIN-CLASIFICAR ] || { echo "clasificar a mano: $c" >> "$DEST/inventario/sin-clasificar.txt"; continue; }
  name="redis-$(echo "$c" | tr '/' '_')"
  docker exec "$c" sh -c '
    redis-cli --no-auth-warning ${REDIS_PASSWORD:+-a "$REDIS_PASSWORD"} --rdb /tmp/dump.rdb >/dev/null 2>&1 \
      && cat /tmp/dump.rdb; rm -f /tmp/dump.rdb' \
    | cif "$e" > "$DEST/$e/bases/$name.rdb.age" || echo "FALLÓ: $c" >> "$DEST/inventario/fallos.txt"
done

# Redis del sistema (host) — el que tiene estado de sesión (¿de qué entidad? es de sesiones de apps municipales: confirmar antes)
T=$(mktemp) && sudo redis-cli --rdb "$T" >/dev/null 2>&1 \
  && cif muni < "$T" > "$DEST/muni/bases/redis-host.rdb.age" ; rm -f "$T"   # $T es un mktemp propio, fuera del origen
```

### Volúmenes de Docker con contenido (sin bases ya volcadas)

```bash
# Copiar el volumen como tar y cifrarlo POR ENTIDAD. Omitir cachés y volúmenes de prueba.
for v in mariadb_seguridad-nivelar_data ollama_licencias_data \
         plataforma-graneros_glitchtip_pg plataforma-graneros_wiki_data \
         plataforma-graneros_kuma_sistemas_data sigdom-audit_postgres-data \
         atencionvecino_storage hefesto-lead-finder_postgres_data \
         hefesto-lead-finder_exports_data hefesto-lead-finder_redis_data \
         firma_graneros_claves dgm-db-datos sgm-db-datos clamav_escaneo_db; do
  e=$(ent "$v"); [ "$e" != SIN-CLASIFICAR ] || { echo "clasificar a mano: $v" >> "$DEST/inventario/sin-clasificar.txt"; continue; }
  sudo tar --numeric-owner -C "/var/lib/docker/volumes/$v/_data" -cf - . \
    | cif "$e" > "$DEST/$e/bases/vol-$v.tar.age" || echo "FALLÓ: $v" >> "$DEST/inventario/fallos.txt"
done
```

**No respaldar** los `*-trivy-cache`, `*-composer-cache`, `*_typesense-data` de prueba, `*_test`, ni los `seg-mfa-*`. `docker system df` dice que 23.3 GB de los 44.74 GB de volúmenes son reclamables (basura). **Esto es solo información: no se ejecuta ningún `docker volume rm` ni `docker system prune`** (ni siquiera en la Fase 3: con los NVMe retirados no hace falta).

## 2.3 Secretos, estado y configuración

```bash
# 2.3.1 Las identidades age privadas (LO MÁS CRÍTICO: sin esto no se descifra nada).
# Van con contraseña (age -p), NO a los receptores: cifrarlas a receptores derivados de esas mismas
# claves sería circular (si el Xeon se pierde, no habría con qué abrirlas). Es la decisión de §2.7:
# si César prefiere solo custodia física del disco, hay que guardar una identidad aparte fuera del Xeon.
# Clasificación por entidad: verificarla con §2.6.3 (qué .sops.yaml descifra cada una) antes de dar el respaldo por bueno.
tar -C "$HOME" -cf - --ignore-failed-read .age .config/sops/age/keys.txt .config/sops/age/keys.txt.nuevo \
  | age -p > "$DEST/muni/secretos/claves-age.tar.age"
tar -C "$HOME" -cf - --ignore-failed-read .config/sops/age/hefesto.txt .config/sops/age/infra-contabo.txt .config/sops/age/infra-ensayo.txt \
  | age -p > "$DEST/personal/secretos/claves-age.tar.age"

# 2.3.2 El repo de secretos de Graneros (ya está cifrado con sops; el bundle además va cifrado con age)
git -C ~/Dev/muni/secretos-graneros bundle create - --all | cif muni > "$DEST/muni/secretos/secretos-graneros.bundle.age"

# 2.3.3 Los .env en claro de todos los repos, cada entidad con sus receptores
# maxdepth 3, no 2: los .env de `~/Dev/<carpeta>/<repo>/.env` están a depth 2,
# pero hay 48 más un nivel más abajo (subdirectorios de repo y `~/Dev/muni/.worktrees/`).
# Hoy son 74 en total, 34 no vacíos (>0 B).
for e in muni personal; do
  find ~/Dev/$e -maxdepth 3 -name '.env' -type f | while read -r f; do
    cif "$e" < "$f" > "$DEST/$e/secretos/env-$(echo "$f" | tr '/' '_').age"
  done
done

# 2.3.4 Los .env de los worktrees (¡no olvidar!). La entidad sale del remoto del worktree, no del nombre.
# `~/Dev/muni/.worktrees/` (38 entradas, 16 GB) es un depósito de worktrees con
# 16 .env: 12 ya cubiertos por §2.3.3 (depth 3) y 4 más en
# `e2e/node_modules/@ffmpeg-installer/ffmpeg/` (plantillas de terceros).
# Los 2 con secretos reales de la app son web-mfa3-20261112 y web-canal-ferias-20261108.
# Los otros tres roots `.worktrees` (`~/Dev/.worktrees`, `~/Dev/scripts/.worktrees`,
# `~/Dev/ai-core/.worktrees`) no tienen ningún `.env`: se listan para que la
# verificación del día de la entrega sea exhaustiva.
find ~/ai-worktrees ~/Dev/ai-worktrees ~/Dev/worktrees ~/Dev/muni/.worktrees ~/Dev/.worktrees ~/Dev/scripts/.worktrees ~/Dev/ai-core/.worktrees \
     -name '.env' -type f -not -path '*/vendor/*' 2>/dev/null | while read -r f; do
  e=$(ent_git "$(dirname "$f")")
  [ "$e" != SIN-CLASIFICAR ] || { echo "clasificar a mano: $f" >> "$DEST/inventario/sin-clasificar.txt"; continue; }
  cif "$e" < "$f" > "$DEST/$e/secretos/wt-env-$(echo "$f" | tr '/' '_').age"
done

# 2.3.5 Tokens y credenciales de terceros, por entidad.
# NO se respalda ~/.config/gh/hosts.yml: mezcla los tokens de 3 cuentas (muni y personal) y se REVOCA igual en §3.2.1.
for f in ~/.config/cf-graneros.token ~/.cf-token-muni ~/.config/panel-graneros-secret ~/.config/panel-inclusion-secret \
         ~/actions-runner-venta-puestos/.credentials ~/actions-runner-venta-puestos/.credentials_rsaparams; do
  [ -f "$f" ] || continue
  cif muni < "$f" > "$DEST/muni/secretos/$(echo "$f" | tr '/' '_').age"
done
for f in ~/.cf-token ~/.config/cf-kraftdo.token \
         ~/.docker/.token_seed ~/.docker/config.json \
         ~/.claude/.credentials.json ~/.codex/auth.json \
         ~/.config/minimax/api-key ~/.config/minimax/cuentas/cuenta2.key \
         ~/.git-credentials ~/.wg/private.key ~/.wg/public.key ~/.wg/wg0.conf \
         ~/.nuevo-secreto.txt ~/.emulator_console_auth_token \
         ~/.ansible/galaxy_token ~/.azure/msal_token_cache.json; do
  [ -f "$f" ] || continue
  cif personal < "$f" > "$DEST/personal/secretos/$(echo "$f" | tr '/' '_').age"
done
# (`~/.cf-token` no declara entidad: se asume personal; confirmar a qué cuenta de Cloudflare pertenece.)

# 2.3.6 Configuración del arnés y SSH. Las llaves SSH de Graneros van a muni; el resto, a personal.
# (~/.claude y ~/.codex NO se copian enteros: sus credenciales están en 2.3.5 y sus memorias en 2.5; ~/.config/sops va por 2.3.1.)
tar -C "$HOME" -cf - --ignore-failed-read .ssh/id_ed25519_graneros .ssh/id_ed25519_graneros.pub \
    .ssh/id_ed25519_srv_graneros .ssh/id_ed25519_srv_graneros.pub | cif muni > "$DEST/muni/config/ssh-graneros.tar.age"
tar -C "$HOME" -cf - --exclude='.ssh/*graneros*' .ssh .config-claude .config/minimax .config/.wrangler \
  | cif personal > "$DEST/personal/config/home-estado.tar.age"

# 2.3.7 Estado del sistema: unidades de usuario, scripts, crontabs
tar -C "$HOME" -cf - .config/systemd bin .local/bin 2>/dev/null | cif personal > "$DEST/personal/config/estado-usuario.tar.age"
```

## 2.4 Git: lo que no está en ningún remoto

```bash
# Todo va cifrado y por entidad (el directorio ~/Dev/<muni|personal> ya define la entidad).
for e in muni personal; do
  for d in ~/Dev/$e/*/; do
    git -C "$d" rev-parse --git-dir >/dev/null 2>&1 || continue
    n=$(basename "$d")

    # 2.4.1 Bundle de TODO el repo (refs locales, stashes y todo el historial)
    git -C "$d" bundle create - --all 2>/dev/null | cif "$e" > "$DEST/$e/git/$n.bundle.age" \
      || echo "bundle FALLÓ: $e/$n" >> "$DEST/inventario/fallos.txt"

    # 2.4.2 Stashes como parches (los bundles NO incluyen los stashes de forma utilizable)
    git -C "$d" stash list --format='%gd %H %s' | while read -r ref sha rest; do
      git -C "$d" stash show -p "$ref" | cif "$e" > "$DEST/$e/git/stash-$n-${ref//\//_}.patch.age"
    done

    # 2.4.3 Commits sin push, como parches (red de seguridad sobre los bundles)
    git -C "$d" --no-optional-locks log --branches --not --remotes --format='%H' | while read -r sha; do
      git -C "$d" format-patch -1 --stdout "$sha"
    done | cif "$e" > "$DEST/$e/git/sin-push-$n.mbox.age"

    # 2.4.4 Árboles de trabajo con cambios sin commitear
    [ "$(git -C "$d" --no-optional-locks status --porcelain | wc -l)" -gt 0 ] || continue
    git -C "$d" --no-optional-locks diff HEAD | cif "$e" > "$DEST/$e/git/dirty-$n.patch.age"
    git -C "$d" --no-optional-locks ls-files --others --exclude-standard \
      | tar -C "$d" -cf - -T - | cif "$e" > "$DEST/$e/git/untracked-$n.tar.age"
  done
done
```

**Cuidado:** `git bundle --all` sobre un repo con 300 ramas y 250 commits sin push produce bundles grandes pero es la única forma de llevarse todo el historial. Los clones duplicados (`seguridad-graneros-mfa`, `ferias-api-despliegue-20261026`) se pueden omitir si el original está respaldado.

## 2.5 Memoria de las sesiones, reportes e informes

```bash
# Memorias de Claude Code: una por proyecto, a la entidad que indica la ruta del proyecto.
# Ojo: `-home-cesar-Dev` (la raíz) mezcla las dos entidades; va a personal y queda anotada como mixta.
for p in ~/.claude/projects/*/; do
  [ -d "$p/memory" ] || continue
  case "$p" in *-Dev-muni*) e=muni;; *) e=personal;; esac
  [ "$(basename "$p")" != "-home-cesar-Dev" ] || echo "memoria MIXTA (muni+personal): $p" >> "$DEST/inventario/sin-clasificar.txt"
  tar -C "$p" -cf - memory | cif "$e" > "$DEST/$e/memoria/claude-memory-$(basename "$p").tar.age"
done

# Reportes (la convención es ~/Dev/reports/<muni|personal>/): cada subcarpeta a su entidad.
tar -C ~/Dev/reports -cf - muni      | cif muni     > "$DEST/muni/reportes/reports-muni.tar.age"
tar -C ~/Dev/reports -cf - --exclude=./muni --exclude=muni . | cif personal > "$DEST/personal/reportes/reports-resto.tar.age"
# ~/Dev/informes: PDFs con el formato informe-graneros → se asume muni; confirmar antes de darlo por bueno.
tar -C ~/Dev -cf - informes | cif muni > "$DEST/muni/reportes/informes.tar.age"

# Bóveda de Obsidian (describe las dos entidades: va a personal y queda anotada como mixta).
# Ojo: ~/ObsidianVaultEcosistema es un ENLACE SIMBÓLICO a ~/Dev/obsidian-vault-ecosistema (du da 0 porque no sigue enlaces). La bóveda real está en
# ~/Dev/obsidian-vault-ecosistema (8 MB). Se respaldan las dos por si acaso:
echo "bóveda MIXTA: obsidian-vault-ecosistema" >> "$DEST/inventario/sin-clasificar.txt"
for b in "$HOME/Dev/obsidian-vault-ecosistema" "$HOME/ObsidianVaultEcosistema"; do
  [ -d "$b" ] || continue
  tar -C "$(dirname "$b")" -cf - "$(basename "$b")" | cif personal > "$DEST/personal/memoria/obsidian-$(basename "$b").tar.age"
done
```

## 2.6 `sha256sum` de cada archivo y prueba de descifrado en seco

### 2.6.1 Manifiesto de integridad

```bash
cd "$DEST"
find . -type f ! -name 'SHA256SUMS' -print0 | sort -z | xargs -0 sha256sum > SHA256SUMS
sha256sum -c SHA256SUMS | tail -5
# → todas las líneas deben decir: OK
```

### 2.6.2 Prueba de descifrado en seco (NO se descifra nada real)

```bash
# (a) Solo comprobar que el cifrado abre: la salida se descarta. Cada entidad con SU identidad.
age -d -i ~/.config/sops/age/keys.txt "$DEST/muni/bases/mariadb-seguridad-graneros-app-mariadb.sql.age" > /dev/null
echo "exit=$?"        # 0 = abre

# (b) Prueba REAL de integridad con un archivo NO secreto: el hash del descifrado debe coincidir con el del original.
#     El original NO se borra (el Xeon no se toca en la Fase 2).
T=~/Dev/reports/migracion-xeon.md
cif personal < "$T" > "$DEST/inventario/prueba-integridad.age"
sha256sum < "$T"
age -d -i ~/.config/sops/age/infra-contabo.txt "$DEST/inventario/prueba-integridad.age" | sha256sum
# → los dos hashes deben ser idénticos (se imprimen hashes, nunca contenido)
```

### 2.6.3 Verificación de las claves age (script ya existente en el repo)

```bash
~/Dev/personal/infra-contabo/scripts/age-verificar.sh \
  ~/.config/sops/age/keys.txt \
  ~/Dev/muni/secretos-graneros/.sops.yaml
# → "OK: ... descifra ..." o "FALLA: ..." (falla cerrado, no imprime nada)
```

## 2.7 Lista de verificación: lo que **no puede quedar en el Xeon**

> **Nota de interpretación.** El encargo dice «lo que NO puede quedar fuera del Xeon». Los cinco ítems que enumera (`~/.config/sops/age/*`, `secretos-graneros`, `~/.config-claude`, las memorias y `~/Dev/reports`) **están hoy dentro del Xeon**, así que la lectura coherente es la que se aplica aquí: **no pueden seguir en el Xeon el día de la entrega**. Es decir, se respaldan cifrados (§2.3, §2.5) y después **se destruyen localmente** (§3.6).
>
> **Excepción con aviso:** las identidades privadas de `age` son la llave de todo lo demás. No se pueden borrar sin copia. La copia va al disco externo **cifrada**, y el disco externo queda bajo custodia física de César. Hay que decidir explícitamente si además se cifra con una contraseña (`age -p`) o si la custodia física del disco es el control suficiente. **Es una decisión de César, no del runbook.** La tabla deja la decisión marcada.

| # | Ruta en el Xeon | Qué es | Tamaño | ¿Va cifrado al disco externo? | ¿Se destruye en el Xeon? | Verificación |
|---|---|---|---|---|---|---|
| 1 | `~/.config/sops/age/*` (5 archivos) | Identidades privadas age. **Descifran todo lo demás** | — | **Sí** (§2.3.1). Además considerarlo para la nube | **Sí**, solo después de verificar la copia | `ls ~/.config/sops/age/` vacío |
| 2 | `~/.age/key.txt`, `~/.age/keygen.log` | Identidad age principal | 189 B + 75 B | **Sí** (§2.3.1) | **Sí** | `ls ~/.age/` vacío |
| 3 | `~/Dev/muni/secretos-graneros` | Repo con los `.enc.env` de producción | — | **Sí**: bundle git (§2.3.2) | **Sí** | `git -C … bundle verify` OK |
| 4 | `~/.config-claude` | Configuración, hooks y skills del arnés | 93 MB | **Sí** (§2.3.6) | **Sí** | `ls ~/.config-claude` vacío o solo el `.git` vacío |
| 5 | `~/.claude/projects/*/memory/` | Memorias de las sesiones (decisiones, rutas, nombres) | ~1 GB | **Sí** (§2.5) | **Sí** | `find … -name memory \| wc -l` → 0 |
| 6 | `~/Dev/reports` (2.8 GB, ~60 archivos) | Informes, auditorías y planes | 2.8 GB | **Sí** (§2.5) | **Sí** | `ls ~/Dev/reports` vacío |
| 7 | `~/Dev/informes` (2.4 GB) | Informes PDF | 2.4 GB | **Sí** (§2.5) | **Sí** | — |
| 8 | `.env` de los 74 repos y subdirectorios (26 en la raíz de repo + 48 un nivel más abajo; 34 no vacíos) | Secretos en claro. 2 tienen variables con valor y exigen respaldo cifrado: `~/Dev/muni/.worktrees/web-mfa3-20261112/.env` y `~/Dev/muni/.worktrees/web-canal-ferias-20261108/.env` | ~200 KB | **Sí** (§2.3.3) | **Sí** | `find ~/Dev/personal ~/Dev/muni -maxdepth 3 -name '.env' -type f` → 0 |
| 9 | `.env` de los worktrees, incluido `~/Dev/muni/.worktrees/` (16 `.env`; 2 con secretos reales de la app) | Secretos en claro | — | **Sí** (§2.3.4) | **Sí** | `find ~/ai-worktrees ~/Dev/ai-worktrees ~/Dev/worktrees ~/Dev/muni/.worktrees ~/Dev/.worktrees ~/Dev/scripts/.worktrees ~/Dev/ai-core/.worktrees -name .env` → 0 |
| 10 | Tokens de Cloudflare, MiniMax, Codex, gh, Docker, WireGuard, runner | Credenciales de terceros | — | **Sí** (§2.3.5) | **Sí** | ver §3.2 |
| 11 | `~/Dev/muni`, `~/Dev/personal`, `~/ai-worktrees` | Repos, historial y árboles sucios | ~385 GB brutos (o ~25 GB con la estrategia A de bundles) | **Sí** (§2.4) | **Sí** | — |
| 12 | `~/Dev/ai-core` | Daemons, `daemons.env`, `backups/` | 481 MB | **Sí** | **Sí** | — |
| 13 | `/srv/rapido/ci-xeon` (bind en `/var/lib/ci-xeon`) | Imágenes QEMU de CI (`golden.qcow2` 15,6 GB + 3 variantes) | 27 GB | **Opcional** (regenerables; copiar solo `golden.qcow2` si se quiere) | Sanitizar con el disco | — |
| 14 | `/srv/rapido/cesar/ai-worktrees` (bind en `~/ai-worktrees`) | 1.367 worktrees, 285 GB | 285 GB | **Sí**, pero por **bundles + parches** (§2.4), no copiando el árbol | Con el disco | — |

> **Qué significa «se destruye en el Xeon» con la decisión por defecto (§3.5.2).** Si los dos NVMe se **retiran** y no se entregan, **no se borra nada**: el Xeon sale sin discos y la columna «¿Se destruye?» se cumple por el retiro físico. Solo si algún disco se **entrega** se sanea (§3.5.3) tras verificar modelo y serial. La columna «Verificación» (`ls … vacío`) aplica únicamente si el disco se queda en la máquina.

**Casilla que no puede quedar en blanco:** `~/Dev/reports` y las memorias de `~/.claude/projects/*/memory` contienen **nombres, rutas, decisiones de negocio y referencias a las tres entidades**. Aunque no haya un token, ese material no debe ir a un comprador.

## 2.8 Prueba de restauración (obligatoria antes de la entrega)

```bash
# En otra máquina (o en un contenedor limpio), con las identidades age disponibles (una por entidad):
age -d -i <identidad-muni> "$DEST/muni/bases/mariadb-seguridad-graneros-app-mariadb.sql.age" \
  | grep -m1 -E '^-- (MariaDB|MySQL) dump'      # solo la cabecera del dump, no su contenido
age -d -i <identidad-muni> "$DEST/muni/secretos/secretos-graneros.bundle.age" > /tmp/x.bundle
git bundle verify /tmp/x.bundle
```

Restaurar un bundle sobre un repo nuevo:

```bash
age -d -i <identidad-personal> "$DEST/personal/git/hefesto-scaffold.bundle.age" > /tmp/hs.bundle
git bundle verify /tmp/hs.bundle && git clone /tmp/hs.bundle /tmp/prueba-hefesto-scaffold
git -C /tmp/prueba-hefesto-scaffold branch -a
git -C /tmp/prueba-hefesto-scaffold stash list
```

Si el bundle no restaura las ramas locales y los stashes, el respaldo no sirve.

---

# 3. Sanitización — **solo el día de la entrega**

> **FASE 3 — NO EJECUTAR antes del día de entrega.** Todo lo destructivo o irreversible del runbook está aquí y solo aquí. Es un procedimiento documentado; no se ejecutó.
> Cada comando destructivo lleva el prefijo `guard &&`: no corre si no se declaró el día de entrega ni si el respaldo (§2) no verifica. Es una red de seguridad contra pegar un bloque por error, no sustituye la lectura de cada paso.
> **Separación de entidades:** los comandos `gh` contra repos de Graneros usan `GH_TOKEN="$(gh auth token --user muni-graneros)" gh … Graneros-Municipalidad/…`; los de Hefesto/personal, `--user buguenocesar92`. **Nunca `gh auth switch`** (estado global). Ningún paso copia ni mueve datos entre entidades.

## 3.0 Orden de operaciones

```
[ ] 0. Compuerta de entrega (§3.0.0) y aviso a César
[ ] 1. Parar los timers del usuario (§3.0.1)
[ ] 2. Respaldo completo y verificado (§2); repetir el delta (§2.2, §2.4) si pasaron días — con su SHA256SUMS verificado
[ ] 3. Prueba de restauración OK (§2.8)
[ ] 4. Revocar llaves SSH de cuenta y revisar deploy keys en GitHub (§3.1)
[ ] 5. Deregistrar el runner de GitHub Actions (§3.4)   ← ANTES de cerrar sesión de gh, que necesita el token de muni-graneros
[ ] 6. Revocar tokens locales y remotos (§3.2); el `gh auth logout` es lo ÚLTIMO que usa gh
[ ] 7. Sacar el Xeon de Tailscale (§3.3)               ← después de dejar el VPS sin la ruta del Xeon (se pierde el acceso por VPN)
[ ] 8. Solo si el 2º NVMe se entrega: desmontar binds y sanearlo (§3.5.3). Si se retira, no se borra nada
[ ] 9. Verificación final (§3.6) y borrado del historial de shell y de los logs (lo último que se teclea)
[ ] 10. Apagar, retirar los dos NVMe (§3.5.2); el disco de `/` solo se sanea desde Live USB y solo si se entrega (§3.5.4)
```

### 3.0.0 Compuerta de entrega

```bash
# Se pega UNA vez, el día de la entrega, con el disco de respaldo montado.
DEST=/mnt/respaldos-xeon/xeon-2026-12-07
guard() {
  [ "${ENTREGA:-}" = "SI" ] && ( cd "$DEST" && sha256sum -c --quiet SHA256SUMS ) \
    || { echo "NO EJECUTAR: falta ENTREGA=SI o el respaldo no verifica" >&2; return 1; }
}
export ENTREGA=SI         # se escribe a mano, solo el día de la entrega
guard && echo "compuerta abierta"
```

### 3.0.1 Parar los timers antes de tocar nada

```bash
# Primero SOLO listar (no cambia nada) y revisar la lista:
systemctl --user list-timers --all --no-legend | grep -oE '[^ ]+\.timer' | sort -u
# Después, detenerlos:
guard && systemctl --user list-timers --all --no-legend | grep -oE '[^ ]+\.timer' | sort -u \
  | xargs -r -n1 systemctl --user disable --now
```

Con eso se detienen `xeon-alivio`, `xeon-limpieza`, `xeon-diario`, `strix-guard`, `minimax-nocturno`, `revision-semanal`, `notion-obsidian`, `xeon-rc-orchestrator-cd`, `xeon-monitor-cd`, `patron-oportuno-cd`, `ai-quota-monitor-cd`, `reporte-proyectos`, `vigiar-fable`, `muni-vencimientos*`, `limpieza-*`, `xeon-podar-contenedores`, `vigia-vpn-ssh` y `strix-guard-salud-hooks`.

> **Esto corta la automatización del ecosistema en el Xeon.** La memoria del proyecto dice que el CI del Xeon ya está en GitHub, pero los despliegues continuos (`*-cd.timer`) sí dependen de esta máquina. Hay que avisar a César **antes** de ejecutar este paso, no después.

## 3.1 Revocar llaves SSH y deploy keys en GitHub

### 3.1.1 Llaves SSH de cuenta (las del Xeon)

**El token de `gh` actual NO tiene el scope `admin:public_key`**, así que `GET /user/keys` devuelve 404. Hay que ampliarlo primero:

```bash
# Por cuenta, SIN `gh auth switch`: `-u` actúa sobre esa cuenta y GH_TOKEN vale solo para ese comando.
for u in buguenocesar92 muni-graneros cbuguenom3lla; do
  gh auth refresh -h github.com -u "$u" -s admin:public_key      # abre el navegador; amplía el scope de ESA cuenta
done

# Listar (id, título, huella SHA256) de cada cuenta y comparar con la tabla de abajo. Solo se imprimen huellas públicas.
for u in buguenocesar92 muni-graneros cbuguenom3lla; do
  echo "== $u"
  GH_TOKEN="$(gh auth token --user "$u")" gh api /user/keys --jq '.[] | [.id, .title, .key] | @tsv' \
    | while IFS=$'\t' read -r id title key; do
        printf '%s\t%s\t%s\n' "$id" "$title" "$(printf '%s' "$key" | ssh-keygen -lf - | awk '{print $2}')"
      done
done
```

Huellas de las llaves públicas que están en el Xeon ahora mismo:

| Archivo | Huella SHA256 | Tipo |
|---|---|---|
| `~/.ssh/id_ed25519_github_personal.pub` | `SHA256:PlBkkNCOAFp3KHFpHH9HIxh26J5aPs5AnW8SyNiFLak` | ED25519 |
| `~/.ssh/id_ed25519_graneros.pub` | `SHA256:LyAEMUp6Lc974PAoq3hLiJX/e8z4ffb0EwuMksqQ+BE` | ED25519 |
| `~/.ssh/id_ed25519.pub` | `SHA256:qWJ6HMSUKWErsHkY7An4wAj6vVEMjWS80Ojy4o1W4rU` | ED25519 |
| `~/.ssh/id_ed25519_srv_graneros.pub` | `SHA256:/yJ+8z+7tHsouRqCw3HgX8kpWLQNcQ2krpHjBNRgJ0w` | ED25519 |
| `~/.ssh/id_ed25519_srv_note.pub` | `SHA256:xHxg4U4EWmwmQ1CVh+i002LhCjr4T6vSJMTEkq0oX2w` | ED25519 |
| `~/.ssh/hostgator_rsa.pub` | `SHA256:jJxw9YU2tYrsvqL+ZNCxZUhKWkh0GLt0+RZyiAuzJPg` | RSA |

**Cualquier llave de GitHub cuya huella coincida con estas, en cualquiera de las tres cuentas, se revoca.** (La comprobación automática: comparar las dos columnas.)

Además, hay que resolver la **atribución de los commits** (§1.1.6). Tres repos de `~/Dev/personal` firman con `cesar@hefesto.cl` (`hefesto-pos`, `wt-hefesto-pos`) y `cesar.bugueno@hefesto.studio` (`infra-contabo`). Para saber si esos correos están en la cuenta `buguenocesar92` hace falta el scope que hoy falta:

```bash
gh auth refresh -h github.com -u buguenocesar92 -s user       # solo la cuenta personal: los correos son de Hefesto/personal
GH_TOKEN="$(gh auth token --user buguenocesar92)" gh api /user/emails --jq '.[] | "\(.email) primary=\(.primary) verified=\(.verified)"'
```

Si alguno de esos dos correos **no** está en `buguenocesar92`, hay que decidir antes de la entrega si se cambia la identidad local de esos repos (la decisión es de César, no del runbook) o si se acepta la atribución tal cual.

Borrar una llave de cuenta. **Antes de borrar**, confirmar que la huella de esa fila (columna 3 de la lista) figura en la tabla de arriba: nunca se borra una llave por su título ni por su id a ciegas, porque las llaves del VPS y de Contabo no deben tocarse. Una cuenta por vez, con el token de **esa** cuenta:

```bash
guard && GH_TOKEN="$(gh auth token --user <cuenta>)" gh api -X DELETE /user/keys/<id>
```

### 3.1.2 Deploy keys registradas (5 en total)

**Ninguna coincide con una llave pública del Xeon** (verificado por huella). Todas son del VPS o de Contabo, y **no deben borrarse** porque el VPS las usa para el despliegue:

| Repo | id | Título | Huella |
|---|---|---|---|
| `Graneros-Municipalidad/atencionvecino` | 160957691 | VPS municipal — isla app-atencion (solo lectura) | `SHA256:Lurk+88eLoqOgIcIXv9GFmmuwD/17MkX5syX/E/Qj4s` |
| `Graneros-Municipalidad/ferias-api-graneros` | 167653589 | ferias-api-isla (VPS, solo lectura) | `SHA256:O9xHeGba+cvg24CNPNtknadNzl6gFumm4rSZrSDcmxY` |
| `Graneros-Municipalidad/paginaweb-graneros` | 160744753 | vps-municipal · app-web código (solo lectura) | `SHA256:/5VXTLj7OTErAUY2tab3ZyAbi8+PdVt6LcxDWOxoFdI` |
| `Graneros-Municipalidad/seguridad-graneros` | 161045657 | VPS municipal - isla app-seguridad (solo lectura) | `SHA256:vhF2kZsqaorSjT7W32i5EiYDdf/JhyE7viefT5dUdQ4` |
| `Hefesto-spa/hefesto-registro` | 172307235 | isla control (vmi3479100) despliegue, solo lectura | `SHA256:+vpLPILfraLf9BKA88EKLW71oJr4qB4Js2zZiOSPsAs` |

**Acción en la entrega:** ninguna. Se documentan para que quede claro que **el Xeon no tiene ninguna deploy key activa**. Si aparece alguna nueva con huella de las del Xeon, se borra:

```bash
# Confirmar primero la huella (no borrar por id a ciegas). Token según el dueño del repo:
#   Graneros-Municipalidad/*  → --user muni-graneros      Hefesto-spa/* y buguenocesar92/* → --user buguenocesar92
guard && GH_TOKEN="$(gh auth token --user muni-graneros)" gh api -X DELETE repos/Graneros-Municipalidad/<repo>/keys/<id>
guard && GH_TOKEN="$(gh auth token --user buguenocesar92)" gh api -X DELETE repos/Hefesto-spa/<repo>/keys/<id>
```

**Ojo con la cuenta de GitHub:** el remote del repo `muni-graneros` es `github-graneros` → `Graneros-Municipalidad/<repo>`, y la **cuenta** de GitHub es `muni-graneros`. No es la misma cosa. Para `Graneros-Municipalidad/*` hay que usar el token de `muni-graneros`:

```bash
GH_TOKEN="$(gh auth token --user muni-graneros)" gh api repos/Graneros-Municipalidad/<repo>/keys
```

## 3.2 Revocar los tokens locales de gh, Cloudflare, MiniMax y Codex

### 3.2.1 GitHub CLI (3 cuentas)

> **Orden:** esto va **después** de §3.1 y de §3.4. `gh auth logout` borra el token local; sin él ya no se pueden listar/borrar llaves ni deregistrar el runner.

```bash
# 1) Registrar qué cuentas y scopes hay (gh auth status no imprime el token)
gh auth status

# 2) Revocar en GitHub, por cuenta: Settings → Applications → Authorized OAuth Apps → «GitHub CLI» → Revoke
#    (o Settings → Developer settings → Personal access tokens → eliminar). `gh auth logout` NO revoca el token en GitHub.
#    Los tokens de las 3 cuentas tienen scopes `repo` y `workflow`: son la credencial más urgente.
#      gh api -X DELETE /applications/<client_id>/token   # solo OAuth app propia, requiere client_id/secret

# 3) Limpiar el token local, cuenta por cuenta (sin `gh auth switch`)
guard && gh auth logout -h github.com -u buguenocesar92
guard && gh auth logout -h github.com -u muni-graneros
guard && gh auth logout -h github.com -u cbuguenom3lla
# y luego borrar el archivo (NO se respalda: mezcla los tokens de 3 cuentas y se revoca igual, §2.3.5):
guard && rm -f ~/.config/gh/hosts.yml
```

Los tres tokens tienen los mismos scopes: `gist`, `read:org`, `repo`, `workflow`. **`repo` + `workflow` es acceso de escritura a todos los repos de esas cuentas** — es la credencial más urgente de revocar.

### 3.2.2 Cloudflare

```bash
# Tokens de API en el disco (respaldados en §2.3.5, cada uno en su entidad):
guard && rm -f ~/.cf-token ~/.cf-token-muni ~/.config/cf-graneros.token ~/.config/cf-kraftdo.token
guard && rm -rf ~/.config/.wrangler/config          # sesión de wrangler

# Revocación real: en el panel de Cloudflare → My Profile → API Tokens → Revoke
# Cada token se revoca en la cuenta de SU entidad: cf-graneros / cf-token-muni en la cuenta de Graneros;
# cf-kraftdo y ~/.cf-token en la de Hefesto/personal. Son tokens con permisos de "Edit zone".
```

### 3.2.3 MiniMax (2 llaves)

```bash
guard && rm -f ~/.config/minimax/api-key ~/.config/minimax/cuentas/cuenta2.key
# Revocar en el panel de MiniMax: las dos cuentas se llaman "cuenta" y "cuenta2".
```

### 3.2.4 Codex

```bash
guard && rm -f ~/.codex/auth.json ~/.codex/auth.lock
# Revocar la sesión en el panel de la cuenta de Codex/OpenAI que corresponda.
```

### 3.2.5 Otros (no pedidos, pero se van con la máquina)

```bash
guard && rm -f \
  ~/.claude/.credentials.json \
  ~/.docker/.token_seed ~/.docker/config.json \
  ~/.wg/private.key ~/.wg/public.key \
  ~/.nuevo-secreto.txt ~/.emulator_console_auth_token \
  ~/.ansible/galaxy_token ~/.azure/msal_token_cache.json \
  ~/.config/panel-graneros-secret ~/.config/panel-inclusion-secret \
  ~/actions-runner-venta-puestos/.credentials ~/actions-runner-venta-puestos/.credentials_rsaparams   # solo tras §3.4
```

## 3.3 Sacar el Xeon de Tailscale

```bash
# 0) Antes: dejar el VPS sin la ruta del Xeon (ver el aviso de abajo). Después de salir del tailnet, `ssh graneros` ya no llega.
# 1) Confirmar que ESTE nodo es el que se da de baja
hostname                  # → xeon-x99
tailscale ip -4           # → 100.88.136.51

# 2) Salir del tailnet (sesión del nodo) — irreversible sin volver a autenticar
guard && tailscale logout

# 3) Verificar que quedó fuera
tailscale status          # → "Logged out" (o similar)

# 4) Solo si el paso 3 confirmó «Logged out»: parar el servicio y borrar la clave de estado del nodo
tailscale status 2>&1 | grep -qiE 'logged out|NeedsLogin' \
  && guard && sudo systemctl disable --now tailscaled \
  && guard && sudo find /var/lib/tailscale -mindepth 1 -delete
```

**En la consola de Tailscale (admin):** eliminar el nodo `xeon-x99` y **revocar la auth key** con la que se registró, si se usó una (en *Settings → Keys*). Si la clave es reutilizable, se revoca.

**La VPN hacia Graneros:** `tunel-ssh-contabo.service` y `vigia-vpn-ssh.timer` usan la ruta SSH (`Host graneros`, llave `~/.ssh/id_ed25519_srv_graneros`). Con `tailscale logout` esa ruta se cae; hay que reversar el túnel en el VPS (`ssh graneros`).

## 3.4 Deregistrar el runner de GitHub Actions

**Este es el runner que vive en el Xeon:**

```
/home/cesar/actions-runner-venta-puestos/.runner
  agentName  = venta-puestos-munigraneros
  poolName   = Default
  serverUrl  = https://pipelinesghubeus9.actions.githubusercontent.com/c5U2oiLAd5czP0W6SSlhAoB77wp1R3G23P1BsaQNuObAnMFeQM/
  workFolder = _work
```

Registrado en `Graneros-Municipalidad/venta-puestos`, etiquetas `self-hosted/Linux/X64/munigraneros/despliegue`, estado `online`.

**Los demás runners del ecosistema NO están en el Xeon** (son del VPS y de Contabo) y **no se tocan**:

| Runner | Dónde |
|---|---|
| `vps-municipal-atencionvecino` | VPS municipal |
| `ferias-api-isla` | VPS municipal |
| `vps-app-web` | VPS municipal |
| `venta-puestos-municipal-pr-2` / `-pr-3` | VPS municipal |
| `vmi3479100-isla-portal` | Contabo (vmi3479100) |
| `vmi3479100-isla-control` | Contabo (vmi3479100) |

Deregistrar (hacerlo **antes** de `gh auth logout`, §3.2.1). El runner es de `Graneros-Municipalidad`, así que siempre con el token de `muni-graneros`:

```bash
# 1) Detener el servicio del runner
guard && systemctl --user disable --now actions-runner-venta-puestos.service

# 2) Listar y confirmar a ojo que el id es el de `venta-puestos-munigraneros` (no uno del VPS/Contabo, ver tabla)
GH_TOKEN="$(gh auth token --user muni-graneros)" \
  gh api repos/Graneros-Municipalidad/venta-puestos/actions/runners \
  --jq '.runners[] | "\(.id) \(.name) \(.status)"'

guard && GH_TOKEN="$(gh auth token --user muni-graneros)" \
  gh api -X DELETE repos/Graneros-Municipalidad/venta-puestos/actions/runners/<runner_id>

# 3) Verificar que ya no está registrado (debe imprimir `null`; si imprime un número, NO continuar)
GH_TOKEN="$(gh auth token --user muni-graneros)" \
  gh api repos/Graneros-Municipalidad/venta-puestos/actions/runners \
  --jq '[.runners[].name] | index("venta-puestos-munigraneros")'

# 4) Solo con el `null` de arriba: borrar la credencial de registro del disco
guard && rm -rf ~/actions-runner-venta-puestos
```

> **Por qué es crítico:** mientras el runner siga registrado, GitHub le sigue despachando trabajos. El comprador del Xeon recibiría la máquina con un token de registro capaz de ejecutar código arbitrario en los repos de `Graneros-Municipalidad` — y el `.credentials_rsaparams` es material criptográfico que no puede quedar en un disco vendido.

## 3.5 Los dos NVMe de 1 TB

### 3.5.1 Estado actual

| Dispositivo | Modelo | Capacidad | Punto de montaje | Uso | Qué guarda |
|---|---|---|---|---|---|
| `nvme1n1` | **WD Blue SN570 1TB** | 931.5 GB | `/` (partición `nvme1n1p2`, 930.5 GB) | 822 GB usados (95 %) | Sistema, repos de `~/Dev`, **volúmenes de Docker** (`/var/lib/docker`), `~/.claude` (20 GB), `~/.codex` (5,3 GB) |
| `nvme0n1` | **WD Green SN3000 1TB** | 931.5 GB | `/srv/rapido` (`nvme0n1p1`, 931.5 GB) | 311 GB usados (35 %) | **`~/ai-worktrees` (285 GB, bind mount)** y **`/var/lib/ci-xeon` (27 GB, bind mount)** |

### 3.5.2 Decisión por defecto: **RETIRAR**

**Los dos NVMe se retiran y NO se entregan.** El comprador recibe la placa, la CPU, la RAM y la fuente; César se queda con los discos (que contienen los datos). Con la decisión por defecto **no se ejecuta ningún borrado**: ni `nvme format`, ni `nvme sanitize`, ni `blkdiscard`, ni `wipefs`, ni `mkfs`, ni `dd`. Lo único que hay que decidir es qué pasa con los datos que quedan en los discos retirados:

- **Opción A (recomendada):** los discos se quedan **sin sanitizar**, con los datos, bajo custodia de César. Es la más segura para no perder nada y la más simple. **Solo vale si César se queda físicamente con los dos discos**, y eso está claro en el encargo.
- **Opción B:** los discos retirados se **sanean** más adelante (fuera de la máquina vendida, en un equipo de César) y quedan vacíos para reutilizarse. Solo se hace con el respaldo de §2 verificado y restaurado (§2.8).

> **Si algún disco se sanea o se entrega, el respaldo por bundles y parches (§2.4) es obligatorio, no opcional:** los 285 GB de worktrees están en el segundo NVMe y se van con él (§0). Lo mismo con las imágenes de CI del 2º disco: `golden.qcow2` se regenera, pero tarda.

**Procedimiento de retiro (sin borrar nada):**

```bash
# 1) Anotar modelo y serial de CADA disco ANTES de apagar (sirve para etiquetarlos y para §3.5.3). Son datos del hardware, no secretos.
for d in /sys/block/nvme*n1; do echo "$d  $(cat "$d/device/model")  $(cat "$d/device/serial")"; done
# 2) Apagar la máquina (los dos discos retirados con ella apagada y desconectada de la red eléctrica)
guard && sudo poweroff
# 3) Retirar físicamente WD Blue SN570 1TB (/) y WD Green SN3000 1TB (/srv/rapido); etiquetarlos con modelo y serial y guardarlos.
```

### 3.5.3 Si **algún** disco se entrega: verificar el modelo antes de tocarlo

> **NO EJECUTAR antes del día de entrega, y solo si el disco se entrega.** `nvme format` y `nvme sanitize` son **irreversibles**. Nada de esto aplica a la decisión por defecto (retirar).

```bash
# 1) Verificar modelo Y serial EXACTOS (nunca por /dev/nvmeXn1 a ciegas: el orden de enumeración puede cambiar entre arranques)
for d in /sys/block/nvme*n1; do echo "$d  $(cat "$d/device/model")  $(cat "$d/device/serial")"; done
#    nvme0n1 → WD Green SN3000 1TB   |   nvme1n1 → WD Blue SN570 1TB   (los seriales, los anotados en §3.5.2)
DISCO=/dev/nvme0n1                      # el disco que se entrega
MODELO_ESPERADO='WD Green SN3000 1TB'   # para nvme1n1: 'WD Blue SN570 1TB'
SERIAL_ESPERADO='<serial anotado en §3.5.2>'
disco_ok() {
  [ "$(cat /sys/block/${DISCO##*/}/device/model | xargs)" = "$MODELO_ESPERADO" ] \
  && [ "$(cat /sys/block/${DISCO##*/}/device/serial | xargs)" = "$SERIAL_ESPERADO" ] \
  || { echo "MODELO/SERIAL NO COINCIDEN: NO BORRAR" >&2; return 1; }
}
disco_ok && echo "COINCIDE: es el disco a sanear"
sudo nvme id-ctrl "$DISCO" | grep -E '^(mn|sn|fr|sanicap) '      # confirmación cruzada con nvme-cli

# 2) Desmontar los DOS bind mounts PRIMERO (§0), y después el disco.
#    Si se omite este paso, el sanitize falla o deja datos vivos en los binds.
#    Ojo con el nombre de la unidad: lleva un backslash literal (\x2d), va entre comillas.
sudo systemctl unmount 'home-cesar-ai\x2dworktrees.mount'
sudo systemctl unmount 'var-lib-ci\x2dxeon.mount'
sudo umount /srv/rapido

# 3) Verificar que no queda nada montado ni en uso
findmnt -R /srv/rapido          # → sin resultados
findmnt -T /home/cesar/ai-worktrees  # → debe caer al disco raíz, NO al 2º NVMe
lsblk -o NAME,SIZE,MODEL,MOUNTPOINT "$DISCO"   # → sin MOUNTPOINT
lsof +D /srv/rapido 2>/dev/null | head         # → sin procesos
sudo fuser -vm /srv/rapido                     # → sin procesos

# 4) Si el disco deja de estar en la máquina, COMENTAR sus líneas del /etc/fstab
#    (15, 16 y 17), o el arranque intentará montarlo y fallará.
#    Primero se muestran, para que un humano las reconozca:
guard && sudo cp -p /etc/fstab /etc/fstab.bak-$(date +%Y%m%d-%H%M%S)
grep -nE 'rapido' /etc/fstab
#    OJO con el delimitador: '#' NO sirve, choca con el '#' del comentario.
#    Con '@' como delimitador funciona (verificado sobre una copia):
guard && sudo sed -i -E 's@^(LABEL=rapido|/srv/rapido.*)@#\1@' /etc/fstab
grep -nE 'rapido' /etc/fstab    # → las tres líneas, ahora comentadas
systemd-analyze verify /etc/fstab 2>/dev/null || true   # comprobación de sintaxis
```

**Corrección técnica importante:** `blkdiscard --secure` **no aplica a NVMe**: usa el ioctl de borrado seguro del bloque (`SECURE ERASE`/`SECURE DISCARD`), que el controlador NVMe de Linux no implementa. En NVMe las herramientas correctas son `nvme format` y `nvme sanitize`. Cada comando va protegido por `guard` **y** por `disco_ok` (modelo y serial verificados):

```bash
# 5) Sanear. Elegir UNA de las tres.
# (a) Secure erase con formato (borra los datos de usuario del namespace). --ses=1 = "User Data Erase".
#     Requiere que el namespace NO esté montado y sin I/O. Destructivo e irreversible.
guard && disco_ok && sudo nvme format "$DISCO" --ses=1

# (b) Sanitize por borrado de bloques (--sanact=2 = Block Erase)
guard && disco_ok && sudo nvme sanitize "$DISCO" --sanact=2

# (c) Sanitize por borrado criptográfico (--sanact=4 = Crypto Erase): solo si `sanicap` del paso 1 lo declara.
#     Más rápido; solo es seguro si el disco cifra siempre sus datos con clave interna.
guard && disco_ok && sudo nvme sanitize "$DISCO" --sanact=4
```

- `nvme sanitize` corre en segundo plano en el controlador: no desconectar ni apagar hasta que el registro diga «completado».
- **`blkdiscard --secure` queda solo para discos SATA/SAS**, si algún día hay un disco de ese tipo.

```bash
# 6) Verificar el resultado
sudo nvme sanitize-log "$DISCO"        # registro de la operación (estado y progreso)
sudo nvme id-ctrl "$DISCO" | grep -E '^(mn|sn|sanicap|fna) '
```

### 3.5.4 Secuencia completa para el disco de `/`

> **NO EJECUTAR antes del día de entrega, y solo si el disco de `/` se entrega.** Con la decisión por defecto (retirarlo) esta sección no se usa.

```bash
# El disco de la raíz solo se puede sanear tras apagar el sistema que corre desde él:
# → Con la máquina apagada, arrancar un Live USB de Ubuntu y, EN ESE SISTEMA, repetir §3.5.3 paso 1 (modelo + serial,
#   con DISCO=/dev/nvme1n1 y MODELO_ESPERADO='WD Blue SN570 1TB'); después:
#      disco_ok && sudo nvme format /dev/nvme1n1 --ses=1
#      o
#      disco_ok && sudo nvme sanitize /dev/nvme1n1 --sanact=2
```

**Nunca sanear `/` en caliente.** Programar esta operación para el día de la entrega, con la máquina apagada.

## 3.6 Verificación final (la lista que se muestra al comprador)

```bash
# 1) No queda ninguna credencial conocida (solo nombres de archivo, nunca contenido)
ls ~/.ssh/ ~/.age/ ~/.config/sops/age/ ~/.config/gh/ ~/.config/minimax/ ~/.codex/ 2>&1
ls ~/.config-claude ~/.claude/projects/*/memory ~/Dev/reports 2>&1
# Esto solo aplica si el disco se queda en la máquina. Con los NVMe retirados, la verificación es que NO estén conectados.

# 2) No queda ningún trabajo de git sin respaldar
for d in ~/Dev/personal/*/ ~/Dev/muni/*/; do
  git -C "$d" rev-parse --git-dir >/dev/null 2>&1 || continue
  echo "$(basename "$d"): $(git -C "$d" --no-optional-locks log --branches --not --remotes --oneline | wc -l) sin push, $(git -C "$d" stash list | wc -l) stashes"
done

# 3) No queda ninguna llave, ni container, ni base de datos
docker ps -a --format '{{.Names}}'
docker volume ls
systemctl --user list-units --type=service --state=running
tailscale status

# 4) No queda nada en el historial de shell (lo ÚLTIMO que se hace, ya sin más comandos que registrar)
history -c
guard && rm -f ~/.bash_history ~/.zsh_history ~/.local/share/fish/fish_history
guard && sudo rm -f /root/.bash_history
# Y en los logs de systemd, por si quedó algo registrado
guard && sudo journalctl --rotate && guard && sudo journalctl --vacuum-time=1s
```

**También revisar, antes de apagar:** `/var/log`, `~/.cache`, `/tmp`, `/var/tmp`, `~/.local/share/Trash`, y los logs de los contenedores (`docker logs`).

---

# Resumen (≤ 15 líneas)

1. Host `xeon-x99`: 2 NVMe de 1 TB (WD Blue SN570 → `/` al 95 %, 47 GB libres; WD Green SN3000 → `/srv/rapido`), 60 GB RAM, Docker rootful, 35 stacks compose activos.
2. **~1.719 commits sin push** en 91 repos (50 en `personal`, 41 en `muni`; 62 repos con trabajo sin publicar; los clones `seguridad-graneros-mfa` y `ferias-api-despliegue-20261026` inflan la suma).
3. **36 stashes en 11 repos** (27 distintos; no van en ningún push) y **58 repos con árbol de trabajo sucio**; `hefesto-scaffold` acumula 250 commits y 316 ramas, `seguridad-graneros` 390 y 271, `venta-puestos` 367 y 214.
4. **Identidad git por carpeta** (`~/bin/identidad-git-carpeta.sh`, solo lectura): `~/Dev/muni` → **41 de 41** correctos en la cuenta `muni-graneros` (el `includeIf` municipal funciona); `~/Dev/personal` → **47 de 50**, y 3 firman con otro correo local (`hefesto-pos` y `wt-hefesto-pos` con `cesar@hefesto.cl`, `infra-contabo` con `cesar.bugueno@hefesto.studio`) que hay que verificar contra la cuenta antes de entregar.
5. `~/ai-worktrees` tiene **1.367 entradas** (1.197 son worktrees) y ocupa **285 GB**, pero es un **bind mount del segundo NVMe** (`/srv/rapido/cesar/ai-worktrees`), junto a `/var/lib/ci-xeon` (27 GB de imágenes QEMU de CI); con `~/Dev/muni` 78 GB, `~/.claude` 20 GB y `~/Dev/personal` 22 GB el peso bruto es ~435 GB → con bundles de git basta un disco de **80 GB**, con copia literal 500 GB.
6. Docker: 168 imágenes (85 GB), **345 volúmenes (44,7 GB, 23,3 GB reclamables)** y 192 contenedores (78 activos); **no hay Docker rootless**.
7. Bases: MariaDB en 13 instancias (la mayor, `seguridad-graneros`, 114 MB útiles + ~100 bases de prueba), PostgreSQL en 4 (todas de pruebas), Redis en 21 contenedores **más el Redis del sistema** (41 claves, 4,5 MB) que guarda estado de sesión.
8. age/sops: 6 identidades privadas en 7 archivos (`~/.age/` y `~/.config/sops/age/`: 5 en `~/.config/sops/age/` más `~/.age/key.txt` y `~/.age/keygen.log`, este último es la bitácora de creación), 6 recipients en `secretos-graneros`, 2 en `infra-contabo`; **11 `.enc.env`** (5 en el repo canónico + 6 en el worktree `~/Dev/muni/.worktrees/secretos-ferias-sops-20261109/`, contenido cubierto por el bundle) y **74 `.env` en claro** (34 no vacíos), 12 de ellos en `~/Dev/muni/.worktrees/`.
9. Tailscale: nodo `xeon-x99` (100.88.136.51) en `tail864b6d.ts.net` con 5 peers, sin exit node ni rutas; WireGuard instalado con llave privada en `~/.wg/` (`wg show` no inspeccionado: requiere root).
10. `systemctl --user`: **27 timers** (CD cada 2–5 min, `strix-guard` 03:40, `minimax-nocturno` 02:30, `xeon-limpieza` cada 6 h) y ~19 servicios habilitados, incluido el **runner de Actions**.
11. GitHub: **1 solo runner en el Xeon** (`venta-puestos-munigraneros` en `Graneros-Municipalidad/venta-puestos`) y 5 deploy keys que **no** coinciden con ninguna llave local del Xeon (son del VPS/Contabo); los 3 tokens de `gh` (`repo`+`workflow`) **no** tienen `admin:public_key` ni `user`: hay que hacer `gh auth refresh -s admin:public_key -s user` antes de poder listar y revocar las llaves SSH de cuenta y verificar los correos vinculados.
12. El respaldo debe ir **directo al disco externo** (`/` está al 95 %): dumps cifrados con `age -R`, bundles de git, parches de stashes y `SHA256SUMS` por archivo, más prueba de descifrado con `age -d … | sha256sum` contra el hash del original.
13. Checklist de salida: 12 rutas que **no pueden quedar en el Xeon** (identidades age, `secretos-graneros`, `~/.config-claude`, memorias de `~/.claude/projects/*/memory`, `~/Dev/reports`, `.env`, tokens) — se respaldan cifradas y después se destruyen; **decisión pendiente de César**: si la copia cifrada de las llaves age se protege con contraseña o solo con la custodia física del disco.
14. Sanitización (día de la entrega): revocar llaves y deploy keys, revocar los 3 tokens de gh + Cloudflare + MiniMax + Codex, deregistrar el runner (antes de `gh auth logout`), `tailscale logout`, y **retirar los dos NVMe sin borrarlos**; solo si algún disco se entrega: desmontar sus dos bind mounts (`~/ai-worktrees` y `/var/lib/ci-xeon`), comentar sus líneas del `/etc/fstab` y `nvme format --ses=1` o `nvme sanitize --sanact=2|4` ( **`blkdiscard --secure` no aplica a NVMe** ) previa verificación de modelo **y serial**. Todo comando destructivo va tras la compuerta `guard` (§3.0.0).
15. **No inventariado:** llaves SSH de cuenta en GitHub (falta el scope `admin:public_key`), correos vinculados a `buguenocesar92` (falta `user`), runners a nivel de organización (falta `admin:org`), `wg show` y `/var/lib/tailscale` (requieren root), `/etc` y `/srv/rapido` (fuera de alcance), y 9 directorios `storage/` de `~/ai-worktrees` con dueño root que `du` no pudo leer (el total de 285 GB los excluye).
