# Auditoría infra-contabo (1-dic-2026)
Rama y commit auditados: origin/main @ 3f3bf55 (worktree ~/ai-worktrees/auditoria-20261201/infra-contabo) · Stack: Ansible + Docker Compose (rootful para borde/Coolify, rootless por isla) + sops/age + bats · Qué hace el repo: aprovisiona y endurece el VPS Contabo de Hefesto (borde Caddy, Coolify, islas rootless, WireGuard, respaldos restic→R2, alertas, Hermes) · Toca: auth (SSH/VPN/paneles) sí / cobro no / datos personales sí (bases de islas y MVPs, respaldos)

Alcance leído: `.sops.yaml`, `.gitignore`, `ansible.cfg`, `inventario/produccion.yml`, `group_vars/contabo/{vars.yml,vpn.yml}`, estructura (solo nombres de clave) de `group_vars/*/secretos.sops.yaml`, `roles/borde/templates/*`, `roles/coolify_prerrequisitos/templates/*` y defaults, `roles/monitoreo/templates/compose.yml.j2`, `roles/firewall/templates/{docker-user,islas-salida}.rules.j2`, plantilla sshd del rol `ssh` y sus `files/`, `roles/islas/templates/{isla,islas-sitios}.caddy.j2`, `roles/respaldos/defaults/main.yml` y política de `files/respaldo`, `roles/islas-hermes/files/hermes-gh` (cabecera y validación), sudoers de hermes/tenants_host (grep), `scripts/cf-apex/*`, barrido `git log --all -G` del historial (897 commits) por 13 patrones de secreto.
No se leyó: el resto de `scripts/*.sh` (servidor.sh, wg-peer-*, isla-secretos.sh, hefesto-doctor.sh…) salvo grep de `eval`/`sh -c`/`ssh … $`; roles `tenants_host` (acciones, escrow, despachador), `n8n`, `hefesto-portal`, `hefesto-pos`, `alertas`, `integridad`, `auditoria`, `fail2ban`, `sysctl`, `vpn_acceso`, `wireguard` en detalle; `docs/` salvo puntos citados; los 91 tests bats.

Enfoque: solo seguridad y operación. No se conectó a ningún servidor, no se ejecutó ansible/docker/bats ni se descifró ningún archivo sops (solo se contaron hojas `ENC[` y se listaron nombres de clave).

## Hallazgos

### [ALTA] IC-01 Respaldos apagados en producción con el portal y los MVP con datos personales en marcha
- Categoría: seguridad (disponibilidad/integridad de datos, Ley 21.719 art. de seguridad)
- Dónde: `roles/respaldos/defaults/main.yml:4` (`respaldos_activo: false`); `group_vars/contabo/vars.yml:236-238` no lo sobrescribe ("Los respaldos siguen apagados… hasta probar una restauración"); `respaldos_repos_adicionales: []` (`roles/respaldos/defaults/main.yml:38`) tampoco se declara en contabo, aunque `secretos.sops.yaml` ya tiene claves restic `coolify` y `supabase`.
- Vector: no es un atacante: un fallo de disco, un `docker volume rm`, un ransomware o un error de operación en Contabo destruye sin copia la base del portal (isla `portal`, en producción), la isla `control` (registro + n8n) y el Postgres compartido de Supabase con los leads de los MVP (Lead Finder/Ordenia). Las claves restic y la cuenta R2 ya están cargadas: lo único que falta es encender y declarar los repos de Coolify/Supabase.
- Test que lo reproduce (pytest, lee YAML, no ejecuta nada):
  ```python
  # tests/test_respaldos_produccion.py
  import yaml, pathlib
  R = pathlib.Path(__file__).resolve().parents[1]
  def cargar(p): return yaml.safe_load((R / p).read_text()) or {}
  def test_produccion_con_islas_tiene_respaldos_encendidos():
      gv = {**cargar("roles/respaldos/defaults/main.yml"), **cargar("group_vars/contabo/vars.yml")}
      assert gv.get("islas_activo") is True
      assert gv["respaldos_activo"] is True, "Contabo sirve islas en producción sin respaldos"
  def test_coolify_y_supabase_declarados_como_repos_adicionales():
      gv = {**cargar("roles/respaldos/defaults/main.yml"), **cargar("group_vars/contabo/vars.yml")}
      nombres = {r["nombre"] for r in gv.get("respaldos_repos_adicionales", [])}
      assert {"coolify", "supabase"} <= nombres
  ```
- Arreglo sugerido: correr `make respaldo-restaurar-prueba` en la VM de ensayo, luego `respaldos_activo: true` + `respaldos_repos_adicionales` (coolify, supabase con dump `pg_dumpall`) en `group_vars/contabo/vars.yml`; el `restaurar-prueba` mensual ya existe (`respaldos_calendario_restaurar`).

### [ALTA] IC-02 `rotar-vpn.sh` administra el VPS de Hefesto a través del VPS municipal y deja la PSK en su /tmp
- Categoría: seguridad (separación de entidades, exposición de secreto)
- Dónde: `scripts/cf-apex/rotar-vpn.sh:2,5` (`REMOTE=cesar@100.70.63.120` = VPS de Graneros por Tailscale), `:11` y `:21` (`ssh … root@$VPS` desde el servidor municipal, `StrictHostKeyChecking=accept-new`), `:19` (`cat > /tmp/contabo.psk` en el servidor municipal sin `umask`, queda 0644 con la umask por omisión), `:31` (borrado al final, que no corre si falla el paso 2: `exit 1` antes).
- Vector: (a) cualquier usuario o proceso del VPS municipal (otros administradores municipales, una app municipal comprometida) lee `/tmp/contabo.psk` durante la ventana o indefinidamente si el script aborta en el paso 2; (b) el script presupone que el VPS municipal tiene una llave aceptada como `root@169.58.119.128`: si esa llave existe, comprometer el servidor municipal da root en la infraestructura de Hefesto; si no existe, el script es código muerto que contradice `PermitRootLogin no` + `fw_ssh_publico: false`. En ambos casos rompe la regla de no mezclar entidades (credencial y ruta de administración de Hefesto pasando por infraestructura municipal).
- Test que lo reproduce (bats):
  ```bash
  @test "ningún script de Hefesto pasa por hosts municipales ni deja secretos en /tmp remoto" {
    run grep -rnE '100\.70\.63\.120|vps-graneros|> */tmp/[^ ]*\.psk' "$RAIZ/scripts" "$RAIZ/roles"
    [ "$status" -eq 1 ]
  }
  @test "ningún script hace ssh root@ al VPS" {
    run grep -rnE 'root@\$?VPS|root@169\.58\.119\.128' "$RAIZ/scripts"
    [ "$status" -eq 1 ]
  }
  ```
- Arreglo sugerido: borrar `scripts/cf-apex/rotar-vpn.sh` y rotar PSK solo con `scripts/wg-peer-*.sh` + sops por la VPN de Hefesto; verificar en el VPS municipal que no quede `/tmp/contabo.psk` ni una llave con acceso a Contabo, y rotar la PSK del peer si el script llegó a correr.

### [MEDIA] IC-03 `restaurar-vpn.sh` pasa la PSK por argv a un `sudo` (queda en el log de sudo y en /proc)
- Categoría: seguridad (secreto en logs)
- Dónde: `scripts/cf-apex/restaurar-vpn.sh:10` (`sudo python3 - "$C" "$PSK"`).
- Vector: sudo registra la línea de comandos completa (`COMMAND=/usr/bin/python3 - /etc/wireguard/contabo.conf <PSK>`) en journald/`auth.log` del equipo donde se corre (el Xeon), legible por quien lea esos logs (grupo `adm`/`systemd-journal`) y por cualquier usuario local vía `/proc/<pid>/cmdline` mientras corre. La PSK es la de la VPN de administración de Contabo.
- Test que lo reproduce (bats):
  ```bash
  @test "ningún script pasa un secreto como argumento a sudo" {
    run grep -rnE 'sudo [^#]*"\$(PSK|TOKEN|CF_T|CLAVE)[A-Z_]*"' "$RAIZ/scripts"
    [ "$status" -eq 1 ]
  }
  ```
- Arreglo sugerido: pasar la PSK por stdin (`printf %s "$PSK" | sudo python3 -c '…sys.stdin…' "$C"`) o borrar el script (es de un ensayo puntual); revisar el journal del Xeon y rotar la PSK si ya se corrió.

### [MEDIA] IC-04 El 443 "solo Cloudflare" se salta desde cualquier cuenta de Cloudflare (sin Authenticated Origin Pulls)
- Categoría: seguridad (perímetro)
- Dónde: `roles/firewall/templates/docker-user.rules.j2` (bloque `fw_puertos_solo_cloudflare`, filtra solo por IP de origen), `group_vars/contabo/vars.yml:4,20-22` (IP de origen versionada), `roles/borde/templates/global.caddy.j2` (`trusted_proxies static <rangos CF>` + `client_ip_headers CF-Connecting-IP`, sin `client_auth`), `docs/dominio-hefesto-studio.md:122-123` (AOP marcado como "opcional, después").
- Vector: un tercero sin cuenta en Hefesto crea una zona propia en Cloudflare con un registro proxied apuntando a 169.58.119.128 y `Host: hefesto-studio.cl` (o un Worker con `resolveOverride`). Su tráfico sale de rangos de Cloudflare, así que pasa el DOCKER-USER y Caddy lo trata como edge de confianza: elude las reglas WAF y el rate limiting de la zona de Hefesto y el límite por IP del portal queda atado a la IP que vea su zona.
- Test que lo reproduce (pytest sobre la plantilla renderizada con las vars de contabo):
  ```python
  def test_borde_exige_origin_pull_cuando_443_es_solo_cloudflare(render):
      caddy = render("roles/borde/templates/global.caddy.j2", host="contabo") + render_isla_caddy("portal")
      assert "client_auth" in caddy and "trust_pool" in caddy, "443 filtrado solo por IP de Cloudflare"
  ```
- Arreglo sugerido: activar Authenticated Origin Pulls por zona y `tls { client_auth { mode require_and_verify; trust_pool file /etc/caddy/certs/origin-pull-ca.pem } }` en los sitios naranjas; con eso el filtro por IP queda como defensa en profundidad.

### [MEDIA] IC-05 El token de R2 de los respaldos puede borrar: root comprometido en Contabo destruye también las copias
- Categoría: seguridad (resiliencia ante ransomware)
- Dónde: `roles/respaldos/defaults/main.yml:21-22` ("R2 no ofrece tokens por prefijo ni 'escribir sin borrar'"), `roles/respaldos/files/respaldo:256-262` (el propio host ejecuta `forget --prune`).
- Vector: quien obtenga root en Contabo (o lea `/etc/respaldos/backend-r2-*.env`) usa el token Object Read & Write para borrar el bucket o hacer `restic forget --keep-last 0 --prune`; las copias "fuera del host" no sobreviven a un compromiso del host. Aplica en cuanto se cierre IC-01.
- Test que lo reproduce (pytest; documenta la propiedad exigida):
  ```python
  def test_respaldos_tienen_bloqueo_o_copia_inmutable():
      d = cargar("roles/respaldos/defaults/main.yml") | cargar("group_vars/contabo/vars.yml")
      assert d.get("respaldos_r2_bucket_lock_dias", 0) >= 30 or d.get("respaldos_copia_offline"), \
          "sin object lock ni copia pull-only, root en Contabo borra los respaldos"
  ```
- Arreglo sugerido: activar Bucket Lock (retención por reglas de R2) en el bucket de Hefesto ≥ 30 días, o un segundo destino tirado (pull) desde el Xeon con `rest-server --append-only`, y mover el `forget --prune` fuera del host.

### [BAJA] IC-06 El borde no emite HSTS ni cabeceras de seguridad
- Categoría: seguridad (TLS/cabeceras)
- Dónde: `roles/islas/templates/isla.caddy.j2`, `roles/islas/templates/islas-sitios.caddy.j2`, `roles/borde/templates/global.caddy.j2`: ninguna directiva `header` (cero coincidencias de `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options` en `roles/`).
- Vector: los nombres grises (`supabase-studio`, `n8n`, por VPN) y las apps de Coolify por el comodín dependen de que cada app ponga sus cabeceras; sin HSTS en el origen, un nombre gris es vulnerable a SSL-strip en la primera visita. En los naranjas puede estar puesto en Cloudflare (ver «Por confirmar»).
- Test que lo reproduce (bats):
  ```bash
  @test "cada sitio del borde envía HSTS" {
    run grep -c 'Strict-Transport-Security' "$RAIZ/roles/islas/templates/isla.caddy.j2"
    [ "$output" -ge 1 ]
  }
  ```
- Arreglo sugerido: snippet `(seguridad) { header Strict-Transport-Security "max-age=31536000; includeSubDomains"; header X-Content-Type-Options nosniff; header -Server }` importado en cada sitio; la CSP la sigue poniendo cada app.

### [BAJA] IC-07 Token de Cloudflare en argv de `curl` y `cf.env` construido con entrada sin validar y luego `source`
- Categoría: seguridad (secreto en /proc, inyección local)
- Dónde: `scripts/cf-apex/crear-hooks.sh:13,19,23` (`-H "Authorization: Bearer $CF_T"`), `scripts/cf-apex/guardar-token.sh:19-22` (heredoc sin comillas con `$ZID` del usuario) + `crear-hooks.sh:10` (`. "$E"`).
- Vector: mientras corre `curl`, cualquier usuario local del Xeon lee el token DNS de la zona en `/proc/<pid>/cmdline`; con él puede redirigir `hefesto-studio.cl`. El `source` de `cf.env` ejecuta lo que se haya escrito como Zone ID (impacto solo propio, por eso BAJA).
- Test que lo reproduce (bats):
  ```bash
  @test "ningún curl lleva un bearer en argv" {
    run grep -rnE 'curl [^#]*-H "Authorization: Bearer \$' "$RAIZ/scripts"
    [ "$status" -eq 1 ]
  }
  ```
- Arreglo sugerido: `curl -H @<(printf 'Authorization: Bearer %s\n' "$(<"$T")")` (o `--config` 0600), validar `ZID` con `^[0-9a-f]{32}$` y leer `cf.env` con `grep`, no con `.`.

## Por confirmar
- **PAT municipal de Hermes**: `hermes_secretos.gh_lectura_muni_graneros` se cargó cifrado en `group_vars/contabo/secretos.sops.yaml` (commits 677c6e6 y b3ddad6, rama `origin/bugfix/ci-lint-y-bats`; no está en main). El valor cifrado con la clave age de Contabo sigue en el historial. Confirmar que el PAT ya se revocó en GitHub (`README.md:1981-1999`, paso 1).
- **Hermes en main sin secretos**: `hermes_activo: true` (`group_vars/contabo/vars.yml`) pero `hermes_secretos` no existe en el sops de main, y `roles/islas-hermes/tasks/secretos.yml:13-16` lo exige: un `make apply` completo desde main fallaría en ese assert. Confirmar en qué rama vive lo desplegado.
- **Red `coolify` compartida entre MVPs y Supabase**: el borde y Traefik comparten la red `coolify`; si los MVP se conectan a la red predefinida, todos alcanzan el Postgres de Supabase compartido. La separación depende de la configuración de Coolify (fuera del repo).
- **HSTS en Cloudflare**: IC-06 baja a informativo si la zona tiene HSTS activo en el edge (no verificable desde el repo).
- **Hermes y prompt injection**: lee PR/issues (texto de terceros en repos públicos) con un PAT que alcanza repos privados de la cuenta personal; la salida va a Telegram/Discord con allowlist. Falta confirmar si el agente tiene egreso de red libre (canal de exfiltración) — no se leyó `roles/islas-hermes/tasks/contencion.yml` entero.
- Historial: los hits de `AGE-SECRET-KEY-1`, `ghp_…`, `xoxb-` y `postgres://u:p@` son fixtures, regex de gitleaks o plantillas Jinja; `group_vars/hefesto-pos/secrets.yml` (10033e7 → retirado en 16102de) tenía solo marcadores. En 76e190e/247c6bf se versionaron por error copias de `.claude/worktrees/agent-*` (ya no están en el árbol): no se inspeccionó su contenido más allá del barrido de patrones.

## Lo que está bien (breve)
- Secretos: `group_vars/contabo/secretos.sops.yaml` (51 hojas `ENC[`), `group_vars/ensayo/secretos.sops.yaml` y los 5 `wireguard/**/*.psk.sops.yaml` cifrados; `.sops.yaml` cubre exactamente esas rutas con una clave age por servidor (sin regla comodín que caiga en otra clave). `.gitignore` excluye `.env*`, `*.key`, `*.pem`, `*.psk`, `*.agekey`, `infra-*.txt`, `secretos.yaml`, `*.dec.yaml`; hay `.gitleaks.toml` y un test candado (`tests/secretos-versionados.bats`).
- Historial: sin claves PEM, AWS, Stripe, Anthropic/OpenAI, Telegram ni `PrivateKey` de WireGuard en 897 commits.
- Puertos: solo el borde Caddy publica en 0.0.0.0 (80, 443, 443/udp) con `cap_drop: ALL` + `NET_BIND_SERVICE` + `no-new-privileges`. Coolify 8000/6001/6002 y Uptime Kuma solo en la IP WireGuard (`!override` sobre el compose del CDN, también para soketi); Traefik de diagnóstico en 127.0.0.1:18080, dashboard e `api.insecure` apagados; `docker.sock` de Traefik en `:ro`.
- Firewall: cadena DOCKER-USER propia (Docker salta ufw y está cubierto), DROP de NEW en la interfaz pública salvo los puertos listados, 443 restringido a rangos de Cloudflare validados (sin rangos privados), SSH no público (`fw_ssh_publico: false`).
- SSH: `PasswordAuthentication no`, `PermitRootLogin no` (root solo `prohibit-password` desde la IP fija del contenedor de Coolify, con `from=`, sin forwarding), `AllowUsers deploy`, solo ed25519, Kex/Ciphers/MACs modernos; `deploy` con sudo por contraseña (NOPASSWD de cloud-init retirado).
- Islas rootless por uid, cada una con su dockerd, egreso y acceso entre islas por `-m owner --uid-owner` (ISLAS-SALIDA), red `islas` interna; nombres `solo_vpn` cortan por `remote_ip` real, nunca por XFF, y responden 404.
- Hermes: wrapper `hermes-gh` con verbos fijos, validación de repo/N, `env -i`, token por archivo, salida acotada y redacción de secretos/RUT; sudoers por comando.
- Respaldos (cuando se enciendan): restic cifrado, R2 fuera del host, retención por plan, `check --read-data-subset` semanal y restauración de prueba mensual automatizada.

## Segunda pasada (roles y scripts)
Mismo commit (origin/main @ 3f3bf55, worktree nuevo `~/ai-worktrees/auditoria-20261201-b/infra-contabo`, ya borrado). Leído: rol `tenants_host` completo en lo de seguridad (`ops-dispatch`, `hefesto-ops-puente`, `hefesto-despachador` y su PKI, `hefesto-secret-escrow`, `hefesto-tenant-disco`, `hefesto-odoo-info`, `acciones.sh`, acciones `coolify` (cabecera, token, `api`, dominio, env), `export-link`, `backups-purge`, sudoers, `authorized_keys`, unidades systemd), roles `n8n`, `hefesto-portal`, `hefesto-pos`, `alertas` (biblioteca, defaults, `alerta-contenedores`), `alertas_envio` (defaults), `integridad` (defaults, plantilla y scripts AIDE), `docker`, `fail2ban`, `sysctl`, `montajes`, `wireguard`, `auditoria` y `vpn_acceso` (defaults), `respaldos/files/respaldo` (purga), `islas-hermes` (unidad del agente, sudoers, allow/deny); scripts `servidor.sh`, `wg-peer-add.sh`, `wg-peer-revoke.sh`, `wg-servidor-init.sh`, `age-verificar.sh`, `isla-secretos.sh`, `hermes-secretos.sh`, `hefesto-doctor.sh`, `nuevo-servidor.sh`, `escaneo-externo.sh`, `chequeo-externo-instalar.sh` y grep de `chequeo-externo.sh`. No leído: las acciones `export-tenant`, `bootstrap`, `brand-apply`, `render`, `verify-first-backup`, `host-metrics` y el resto de `coolify` más allá de lo citado; `hefesto-deriva`; `alerta-auditd`/`alerta-puertos` línea por línea; `tests/`.

Contexto que pesa en las severidades: `tenants_host_activo: true` solo está en `group_vars/ensayo/vars.yml:43` (en Contabo el rol no se aplica); los roles `n8n` y `hefesto-portal` no los llama ningún playbook, y `playbooks/hefesto-pos-deploy.yml:3` apunta al grupo `contabo_isla`, que no existe en `inventario/`.

### Re-verificación de las altas
- **IC-01: se confirma.** `roles/respaldos/defaults/main.yml:4` `respaldos_activo: false` y `:39` (no `:38`) `respaldos_repos_adicionales: []`; `group_vars/contabo/vars.yml` no define ninguna de las dos (solo el comentario de `:236-237` «Los respaldos siguen apagados…») y sí `islas_activo: true` (`:51`) con las islas `portal` (`:58`) y `control` (`:102`). Agravante nuevo: el simulacro de restauración del portal (`roles/hefesto-portal/tasks/restaurar-drill.yml`) no funciona y no lo llama nadie (IC-12), así que tampoco hay una restauración probada que destrabe la decisión.
- **IC-02: se confirma, y el script además está mal.** `scripts/cf-apex/rotar-vpn.sh:5` `REMOTE=cesar@100.70.63.120`; `:7` `StrictHostKeyChecking=accept-new`; `:11` y `:21` `ssh … root@$VPS` lanzados DESDE el servidor municipal; `:19` `cat > /tmp/contabo.psk` en ese servidor sin `umask`; `:20` y `:22` `exit 1` antes del borrado de `:31`, así que si falla el paso 2 la PSK queda en el `/tmp` municipal. Dos datos nuevos: (a) `PEER` (`:8`) es la clave pública **del propio servidor Contabo** (`group_vars/contabo/vars.yml:12`), no la de ningún par: `wg set wg0 peer <su propia clave>` no rota nada, y si funcionara, el Xeon quedaría con una PSK nueva (`restaurar-vpn.sh`) y el servidor con la vieja, cortando la VPN; `wg-quick save wg0` (`:21`) además pisaría el `wg0.conf` que escribe Ansible. (b) Con la configuración versionada, `root@` solo entra desde la IP del contenedor de Coolify (`roles/ssh/templates/00-endurecimiento.conf.j2:21,29-31`): si el script llegó a funcionar alguna vez, el sshd del servidor no coincidía con el repo. Sigue valiendo el arreglo: borrar el script, revisar el `/tmp` y las `authorized_keys` del VPS municipal, y rotar la PSK por el flujo `wg-peer-*`.

### [MEDIA] IC-08 Las alertas de seguridad de producción no salen del servidor
- Categoría: operación (detección)
- Dónde: `group_vars/contabo/vars.yml:42` `alertas_envio_activo: false`; `roles/monitoreo/defaults/main.yml:4` `monitoreo_activo: false` y `:36` `monitoreo_latido_activo: false`, sin sobrescribir en Contabo; `roles/alertas/files/alertas.sh:10-14` (el único destino es `/var/log/alertas-seguridad.log` y el journal del mismo host).
- Vector: AIDE_CAMBIOS, RKHUNTER_AVISOS, LOGIN_SSH, CONTENEDOR_RIESGOSO, FIREWALL_*, PUERTO_NUEVO y, cuando se enciendan, RESPALDO_FALLO se escriben en un archivo que nadie lee. Un intruso con root borra la línea antes de que alguien entre a mirarla. Si el disco se llena o fallan los timers, tampoco hay latido externo que lo note: el `chequeo-externo` del Xeon solo mide disponibilidad HTTP.
- Test que lo reproduce (pytest):
  ```python
  def test_produccion_tiene_un_canal_de_alertas_fuera_del_host():
      gv = {**cargar("roles/alertas_envio/defaults/main.yml"), **cargar("roles/monitoreo/defaults/main.yml"),
            **cargar("group_vars/contabo/vars.yml")}
      assert gv["alertas_envio_activo"] or gv["monitoreo_latido_activo"], "alertas solo en el log local"
  ```
- Arreglo sugerido: cargar la API key de Resend y encender `alertas_envio_activo` (el rol ya está hecho, `README.md:376-445`), o un envío equivalente por Telegram con el bot de Hermes. Encender también el latido, para que un servidor callado se note.

### [MEDIA] IC-09 n8n puede borrar sin intervención humana los respaldos de un tenant, y el filtro «solo tenants» deja pasar ids sin configuración local
- Categoría: seguridad (integridad y disponibilidad de datos). Hoy latente: el rol solo está encendido en ensayo.
- Dónde: `roles/tenants_host/files/ops-dispatch:163-166,255-269` (`backups-purge <id>` es un verbo del perfil `ops`); `roles/tenants_host/files/acciones/backups-purge:17,27-29` (la única condición es que el tenant no tenga contenedores corriendo); `roles/respaldos/files/respaldo:525-527` (comprueba `tipo == tenant` **solo si existe** `repos/<id>.conf`) y `:505` (`rclone purge` de `restic/<id>/` con la credencial principal, sin necesitar la clave restic).
- Vector: quien controle n8n (un workflow manipulado, la credencial `n8n-ops` o la llave SSH `ops`) encadena `coolify detener <id>` y `backups-purge <id>`: borra todos los snapshots y las exportaciones locales del tenant, al instante y sin confirmación de una persona. Con un id que calce `^[a-z][a-z0-9]{2,19}$` y no tenga `.conf` en este host (el repo de otro servidor que comparta bucket y prefijo, o un repo adicional todavía sin declarar), el filtro no se aplica y `rclone purge` borra igual el prefijo entero. Sumado a IC-05, nada en el bucket sobrevive.
- Test que lo reproduce (bats, con los dobles que ya usan los tests de `respaldo`):
  ```bash
  @test "purgar se niega si el id no tiene configuración local de tenant" {
    rm -f "$DIR/repos/ajeno.conf"
    run "$RESPALDO" purgar ajeno --confirmar-borrado=ajeno
    [ "$status" -eq 2 ]
    ! grep -q 'purge' "$RCLONE_LLAMADAS"
  }
  ```
- Arreglo sugerido: que `cmd_purgar` falle cerrado (`[[ -r $DIR/repos/$id.conf ]] || return 2`); que `backups-purge` solo **marque** la purga y la ejecute un timer de root a los N días con alerta previa (IC-08), y activar el bloqueo del bucket (IC-05).

### [MEDIA] IC-10 Runner permanente de GitHub en las islas `portal` y `control` (las que tienen datos personales)
- Categoría: seguridad (cadena de suministro, aislamiento de isla)
- Dónde: `roles/islas/defaults/main.yml:17` (`runner: true` por omisión); `group_vars/contabo/vars.yml:58-64` (portal) y `:102-116` (control) sin `runner: false`; `roles/islas/tasks/isla.yml:436-440` (el propio repo reconoce que un runner permanente controla el dockerd rootless de la isla y puede leer sus secretos, «auditoría A-2»; por eso `calify` lo apaga en `:153-155`).
- Vector: cualquier código que GitHub mande a ese runner corre como `isla-portal` o `isla-control`, con `DOCKER_HOST` al socket de la isla: un workflow cambiado en una rama, un PR de Dependabot que sube una dependencia con un `postinstall` malicioso (si el workflow de PR usa `runs-on: isla-portal`) o un token de GitHub robado. Desde ahí lee `app.env`, entra a `portal-db` con `docker exec` y saca la base del portal o el registro de tenants y las credenciales de n8n. La frontera rootless no protege, porque todo eso es de la misma isla.
- Test que lo reproduce (pytest):
  ```python
  def test_islas_con_datos_personales_sin_runner_permanente():
      gv = cargar("group_vars/contabo/vars.yml")
      for isla in gv["islas_lista"]:
          if isla["slug"] in ("portal", "control"):
              assert isla.get("runner") is False, f"{isla['slug']} tiene runner permanente"
  ```
- Arreglo sugerido: `runner: false` en `portal` y `control`, y desplegar con `isla-desplegar` como `calify` (hay una rama en curso, `feature/islas-runner-off`). Mientras tanto, confirmar que ningún workflow disparado por `pull_request` corre en esos runners.

### [BAJA] IC-11 `alerta-contenedores` solo revisa el dockerd de root: los contenedores de las islas no se vigilan
- Categoría: operación (detección)
- Dónde: `roles/alertas/files/alerta-contenedores:21,87,93` (`docker ps`/`docker inspect` sin `DOCKER_HOST`, contra `/run/docker.sock`); `:32` (la lista de sockets peligrosos no incluye `/run/user/<uid>/docker.sock`); las islas usan `unix:///run/user/<uid>/docker.sock` (p. ej. `roles/hefesto-portal/vars/main.yml:12`).
- Vector: un contenedor `privileged`, con montaje del home de la isla o con el socket rootless de la isla montado (lo que haría un runner comprometido, IC-10) no genera CONTENEDOR_RIESGOSO. El daño se queda dentro del uid de la isla, por eso es BAJA, pero es justo donde están el portal y el registro.
- Test que lo reproduce (bats):
  ```bash
  @test "alerta-contenedores recorre también los dockerd rootless de las islas" {
    run grep -nE 'DOCKER_HOST|/run/user/' "$RAIZ/roles/alertas/files/alerta-contenedores"
    [ "$status" -eq 0 ]
  }
  ```
- Arreglo sugerido: iterar `islas_lista` (o `/run/user/*/docker.sock` de los uid de isla) con `DOCKER_HOST` por isla y sumar `/run/user/*/docker.sock` a `$sockets`.

### [BAJA] IC-12 Roles huérfanos `n8n` y `hefesto-portal`: si se aplican, se saltan las islas, y el simulacro de restauración no funciona
- Categoría: operación / seguridad latente
- Dónde: `playbooks/site.yml:22-53` (no los incluye, aunque `roles/hefesto-portal/tasks/main.yml:3-4` diga que corre tras `islas`). `roles/n8n/tasks/compose.yml:4-9,35-40` corre `docker_image` y `docker_compose_v2` como root, sin `become_user` ni `DOCKER_HOST`, así que n8n quedaría en el dockerd rootful, no en una isla (contra `roles/n8n/defaults/main.yml:10-11`). En `roles/hefesto-portal/tasks/restaurar-drill.yml`: `:48-51` y `:91` usan `lookup('password')` y `lookup('file')`, que corren en el **controlador**, no en el servidor; `:21` usa `hefesto_portal_restic_repo`, que no está definida; `:24` tiene `failed_when: false` en el `restic restore`; `:62-65` es `mariadb:11` sin digest y en el dockerd de root; y el volcado con datos personales queda en `/tmp/hefesto-portal-restore-drill`, que solo se borra al empezar el simulacro siguiente (`:4-8`, no hay limpieza al final).
- Vector: un `include_role` futuro que «reactive» estos roles despliega n8n fuera de su isla y deja un volcado del portal en el `/tmp` del host. Hoy el daño es otro: el simulacro da por existente una prueba de restauración que no puede correr (ver IC-01).
- Test que lo reproduce (bats):
  ```bash
  @test "todo rol de roles/ lo usa algún playbook" {
    for r in "$RAIZ"/roles/*/; do
      n=$(basename "$r"); grep -rqE "role: *$n\b|- *$n$" "$RAIZ/playbooks" || { echo "huérfano: $n"; return 1; }
    done
  }
  ```
- Arreglo sugerido: borrar `roles/n8n` (n8n vive en la isla `control`) y rehacer el simulacro dentro de la isla (`DOCKER_HOST` rootless, imagen por digest, `slurp` en vez de `lookup('file')`, borrado en un bloque `always`), o borrarlo y quedarse con el `restaurar-prueba` del rol `respaldos`.

### [BAJA] IC-13 `hefesto-pos`: imagen `latest` con pull forzado, dockerd de root y contraseña de Postgres por interpolación de entorno
- Categoría: seguridad (cadena de suministro, secretos). Latente: `contabo_isla` no existe.
- Dónde: `group_vars/hefesto-pos/vars.yml:2` `hefesto_pos_image_tag: "latest"` (cargado por `vars_files` en `playbooks/hefesto-pos-deploy.yml:5-6`, pisa el `1.0.0` de `roles/hefesto-pos/defaults/main.yml:7`, y el assert que promete el comentario de `:4-6` no existe); `defaults/main.yml:13` y `tasks/main.yml:70` fuerzan el pull; `tasks/main.yml:56-72` despliega como root sin isla; `templates/docker-compose.yml.j2:42` `DATABASE_URL: "postgres://hefesto:${POSTGRES_PASSWORD}@…"`, que Compose interpola desde el entorno de quien corre Ansible (contraseña vacía, o en claro en `docker inspect`); `:3` `postgres:16-alpine` sin digest; `handlers/main.yml:2-6` recarga un servicio `caddy` que en el host no existe (el borde es un contenedor).
- Vector: el día que se cree el grupo, cualquiera que publique `ghcr.io/buguenocesar92/hefesto-pos:latest` (un token de GHCR o un workflow comprometido) despliega su imagen en el host en el siguiente apply, y lo hace en el dockerd de root, fuera del modelo de islas.
- Test que lo reproduce (pytest):
  ```python
  def test_pos_no_usa_tags_mutables():
      tag = cargar("group_vars/hefesto-pos/vars.yml")["hefesto_pos_image_tag"]
      assert tag != "latest" and (tag.startswith("sha256:") or re.fullmatch(r"\d+\.\d+\.\d+", tag))
  ```
- Arreglo sugerido: tag inmutable o digest con su assert, `POSTGRES_PASSWORD_FILE` también en la app (o `DATABASE_URL_FILE`), y llevar el POS a una isla como el resto (o borrar el rol si ya no aplica).

### [BAJA] IC-14 AIDE no vigila el bundle de tenants ni las islas
- Categoría: seguridad (integridad)
- Dónde: `roles/integridad/defaults/main.yml:3` (vigila `/bin /sbin /usr /boot /etc /root/.ssh /home/deploy/.ssh`) contra `:27-28`, que afirma que «el checkout del bundle en /opt/hefesto … se sigue vigilando»: `/opt` no está en la lista. Tampoco `/srv/islas/*/.config/systemd/user` ni `.ssh` de las islas.
- Vector: el `render.sh` de `/opt/hefesto/bundle/<versión>` genera el compose que `coolify` manda a Coolify (`roles/tenants_host/files/acciones.sh:303-336`) y que corre en el dockerd de root. Si alguien lo cambia, el resultado puede ser `privileged` y escalar a root, y AIDE no lo vería. En las islas pasa lo mismo con una unidad `--user` agregada como persistencia. Hoy solo afecta a ensayo para el bundle; para las islas, afecta también a Contabo.
- Test que lo reproduce (bats):
  ```bash
  @test "AIDE vigila /opt/hefesto y las unidades de usuario de las islas" {
    run grep -nE '^ *- /opt/hefesto|/srv/islas' "$RAIZ/roles/integridad/defaults/main.yml"
    [ "$status" -eq 0 ]
  }
  ```
- Arreglo sugerido: sumar `/opt/hefesto` a `integridad_aide_vigilar`, y `/srv/islas` con exclusión de `datos/`, `.local/share/docker` y `runner/_work`.

### Por confirmar (segunda pasada)
- **Hermes y egreso**: `roles/islas-hermes/templates/hermes-agente.service.j2` no tiene `IPAddressDeny` y el uid de Hermes no está en ISLAS-SALIDA, así que el proceso tiene red libre (la necesita para la API del modelo). Sin embargo, `hermes_claude_allow` (`roles/islas-hermes/defaults/main.yml:65-67`) solo permite `hermes-estado` y `hermes-gh`, con `allowManagedPermissionRulesOnly`: no hay WebFetch ni Bash libre. El canal de exfiltración del «Por confirmar» de la primera pasada queda acotado a lo que el agente responda por el chat permitido. Falta confirmar que la versión de Claude Code instalada niega en `dontAsk` las herramientas que no están en allow.
- **Runners de portal/control (IC-10)**: confirmar en GitHub si `hefesto-portal` y `hefesto-registro` son privados y si algún workflow de `pull_request` usa `runs-on: isla-*`.

### Lo que está bien (segunda pasada)
- `tenants_host`: el único servicio expuesto (`hefesto-despachador`) usa TLS 1.3 mutuo con una CA propia cuya clave nunca sale del host, valida el CN por ruta, filtra por IP en el código y en systemd (`IPAddressDeny=any`), tiene plazos contra slowloris y corre sin privilegios con el sandbox de systemd completo. El puente y `ops-dispatch` vuelven a validar todo, nunca pasan por una shell, usan sudo por script fijo y no registran argumentos ni stdin. El token de Coolify va a curl por descriptor (`-H @<(…)`, ni argv ni entorno) y sin redirecciones; el render del bundle corre como `nobody` con `setpriv --no-new-privs` y se recibe por `rename` con comprobación de dueño y enlaces (corrige un TOCTOU anterior); el depósito cifra con la pública age y la privada no está en el servidor; los discos de tenant son `nodev,nosuid` y el punto de montaje queda `+i` mientras no está montado.
- Scripts del Xeon: `wg-peer-add.sh` cifra la PSK antes de escribir nada y no reutiliza IP de pares retirados; `isla-secretos.sh` y `hermes-secretos.sh` mandan los valores a `sops set --value-stdin` (nunca por argv ni a la terminal); `age-verificar.sh` aísla la clave candidata y descarta la salida; `nuevo-servidor.sh` no crea secretos ni sobrescribe nada.
- Endurecimiento base: sysctl completo (BPF sin privilegios, kexec, ptrace, protected_*), `/tmp` y `/dev/shm` `noexec`, unattended-upgrades de seguridad, auditd sobre ssh, sudoers, identidad, cron y docker, fail2ban con recidive. No se agregaron cuentas de otra entidad (los 4 pares de WireGuard son de César).
