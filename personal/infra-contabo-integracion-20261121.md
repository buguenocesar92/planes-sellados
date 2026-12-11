# infra-contabo — integración 21/22-nov-2026 (carril infra-contabo)

Estado al cierre: ver «Resumen» del informe del carril (respuesta final). Este archivo guarda la secuencia de
despliegue para César y las decisiones pendientes.

## PR y orden de merge (actualizado 22-nov 09:30)

1. #54 `feature/claude-integracion-20261121` → `main` (8ce1253): incluye #50, #49, #51, #52, ghcr-lectura,
   rotacion-islas, #53, `auditoria-islas` (A-2/A-3/A-4 + `cloudflare-ufw-ipv6`, Gemini APROBADO r4) y
   `vpn-revocar-ip` (Gemini APROBADO r5). Local: `bats tests/` 1..1477 sin `not ok` (7 skips), yamllint,
   ansible-lint, make shellcheck y syntax-check en 0.
2. Antes de fusionar: #54 está CONFLICTING con `main` (#56 `bugfix/ci-runner-xeon`, solo `.github/workflows/ci.yml`).
   Plan sellado `integracion-main-ci` (crítica DeepSeek OK) en el worktree de la integración; sin constructor
   disponible (MiniMax sin saldo, Codex sin cuota hasta el 27-nov).
3. Cerrar #49–#53 sin fusionar una vez fusionado #54.

## Decisiones de César (no técnicas)

- Encender respaldos (`respaldos_activo`) y cargar `respaldos_r2_cuentas.hefesto` (token R2 acotado). Falta también
  la clave restic de `servidor` si se respalda el host.
- Retención de calify (`premium`: 7 diarios, 4 semanales, 3 mensuales) frente a Ley 21.719 (datos de salud).
- Segundo destino Hetzner para calify (hoy apagado).
- Contraseña de sudo de `deploy`: si `make sudo-probar` da `SUDO_FALLA`, rotarla en el servidor y en sops.
- Encender `vpn_acceso_activo` (apagado): solo tras `make sudo-probar` en verde.
- Runner `despliegue` de recordatorios (job en cola): `recordatorios` no es una isla de infra-contabo. Opciones:
  (a) MVP → Coolify (sin runner; despliega Coolify), coherente con la regla «MVP = Coolify»; (b) proyecto serio →
  isla `recordatorios` en `islas_lista` con `runner: true` y `runner_labels: [despliegue]`, registrado con
  `make apply TAGS=islas VIA=vpn EXTRA='-e {"islas_runner_tokens": {"recordatorios": "<token de un solo uso>"}}'`
  (token de Settings → Actions → Runners del repo, vence en 1 h). Con A-2 el runner es permanente y controla el
  dockerd de su isla: aceptarlo es decisión de César; la recomendación es (a), o cambiar el workflow a un
  despliegue por `isla-desplegar` sin runner.

## Secuencia de despliegue (César, con su sudo)


Convenciones. **[C]** = equipo de control de César (checkout de `infra-contabo` en `main` ya fusionado, WireGuard
arriba, clave age `~/.config/sops/age/infra-contabo.txt`). **[S]** = `ssh contabo` (usuario `deploy`; `sudo` pide su
contraseña). **[I]** = como la isla, en el servidor: `sudo -u isla-calify -H env XDG_RUNTIME_DIR=/run/user/2110 DOCKER_HOST=unix:///run/user/2110/docker.sock bash -lc '<cmd>'`.
Todo `make` va con `VIA=vpn`. Cada paso termina en una verificación; si no da lo esperado, **parar**.

### 0. Prerrequisitos (antes de tocar el servidor)

| # | Dónde | Comando | Verificación esperada |
|---|---|---|---|
| 0.1 | [C] | `git switch main && git pull --ff-only && git log -1 --oneline` | el merge de la integración |
| 0.2 | [C] | `make dependencias && make test && make lint` | `bats` sin `not ok`; lint sin salida |
| 0.3 | [C] | `ping -c 3 10.77.0.1 && make doctor` | 3/3 respuestas; doctor sin `fail` |
| 0.4 | [C] | `make sudo-probar VIA=vpn` | `SUDO_OK` (si `SUDO_FALLA`: [S] `passwd` como deploy y `sops set group_vars/contabo/secretos.sops.yaml '["ansible_become_password"]'` con valor por stdin; repetir 0.4) |
| 0.5 | [C] | `sops --decrypt --extract '["islas_secretos"]["calify"]' group_vars/contabo/secretos.sops.yaml \| python3 -c 'import sys,yaml;print(sorted(yaml.safe_load(sys.stdin)))'` | las 11 variables, sin imprimir valores |
| 0.6 | [C] | `make respaldo-clave REPO=isla-calify` (target nuevo, rama de auditoría) y copiar la clave a Vaultwarden; `git commit --only -- group_vars/contabo/secretos.sops.yaml -m "respaldos: clave restic de isla-calify"` | `grep -A8 '^respaldos_restic_claves:' group_vars/contabo/secretos.sops.yaml \| grep -c isla-calify` → `1` |
| 0.7 | [C] | GHCR: `make isla-secreto-pegar ISLA=calify VARIABLE=GHCR_READ_TOKEN` (token solo `read:packages`) y bloque `ghcr:` en la isla calify | `make check TAGS=islas VIA=vpn` sin `ISLAS_GHCR` |
| 0.75 | [C] | `docker manifest inspect ghcr.io/buguenocesar92/hefesto-gw@sha256:cfd25a2bc8f8c826e4757ae0f7a796f8e6628800acd0b3dfb6c4c24b18d8f678` (con login de solo lectura) y `grep -c 'sha256:cfd25a2b' group_vars/contabo/vars.yml` | manifiesto sin `unauthorized`; `1` (ya fijado por digest en la isla calify, `HEFESTO_GW_IMAGEN`) |
| 0.8 | Cloudflare | `admin-calify` registro **gris** a la IP pública; túnel de calify creado, `api-calify` → `http://gateway:8080` | `dig +short admin-calify.hefesto-studio.cl` = IP pública |

### 1. Firewall y borde (con reversión automática de 10 min)

| # | Dónde | Comando | Verificación |
|---|---|---|---|
| 1.1 | [C] | `make check TAGS=firewall VIA=vpn` y `make check TAGS=borde VIA=vpn` (dos pasadas, auditoría V-4) | diff: DOCKER-USER con reglas `-s <rango CF> … --ctorigdstport 443` (IPv4 tcp+udp: 30; IPv6: 14), el 80 sin cambio; `cert_issuer acme { disable_tlsalpn_challenge }` en el global de Caddy |
| 1.2 | [C] | `make apply TAGS=firewall VIA=vpn`, **dentro de 10 min** `make confirmar VIA=vpn`; después `make apply TAGS=borde VIA=vpn` | `confirmar` sale 0; el apply del borde sale 0 |
| 1.3 | [S] | `sudo iptables -S DOCKER-USER \| grep -c 'dport 443'` y `sudo ip6tables -S DOCKER-USER \| grep -c 'dport 443'` | `30` y `14` |
| 1.3b | [S] | `sudo ufw status \| grep -E '^443' \| grep -c Anywhere` y `make verificar ROL=firewall VIA=vpn` (rama #55 + `cloudflare-ufw-ipv6`) | `0` (ningún 443 abierto a Anywhere ni Anywhere (v6)); verificador en verde |
| 1.4b | fuera de CF, con IPv6 | `curl -6 -sk -o /dev/null -m 8 -w '%{http_code}\n' 'https://[2a02:c207:2347:9100::1]/'` | `000` (sin esto, docker-proxy atiende el 443 IPv6 por INPUT saltándose DOCKER-USER) |
| 1.4 | fuera de CF (4G) | `curl -sk -o /dev/null -m 8 -w '%{http_code}\n' --resolve hefesto-studio.cl:443:169.58.119.128 https://hefesto-studio.cl/` | `000` |
| 1.5 | cualquiera | `curl -sS -o /dev/null -w '%{http_code}\n' https://hefesto-studio.cl/` | `200`/`301` (por Cloudflare) |
| 1.6 | [C] VPN | `curl -sk -o /dev/null -w '%{http_code}\n' --resolve n8n.hefesto-studio.cl:443:10.77.0.1 https://n8n.hefesto-studio.cl/` | `200`/`302` |
| 1.7 | [S] | `sudo docker exec vps-ingress caddy validate --config /etc/caddy/Caddyfile` | `Valid configuration` |

Vuelta atrás de 1: no confirmar (la reversión vuelve sola a los 10 min) o `fw_puertos_solo_cloudflare: []` + `make apply TAGS=firewall VIA=vpn` + `make confirmar VIA=vpn`.

### 2. Isla calify (runbook `docs/runbook-isla-calify.md`)

| # | Dónde | Comando | Verificación |
|---|---|---|---|
| 2.1 | [C] | `make check TAGS=firewall VIA=vpn` y `make check TAGS=islas VIA=vpn` | sin bloque Caddy ni ufw para 18010 ni `api-calify`; sí `admin-calify` con 404 fuera de la VPN; sin `actions-runner.service` para calify |
| 2.2 | [C] | `make apply TAGS=firewall VIA=vpn` → `make confirmar VIA=vpn` → `make apply TAGS=islas VIA=vpn` | `confirmar` sale 0; el apply de islas sale 0 |
| 2.3 | [S] | `sudo ls -ln /var/lib/islas-secretos/calify/*/ \| grep -c '^-'` | `15` (16 con `ghcr/token`) |
| 2.4 | [S] | `sudo -u isla-calify XDG_RUNTIME_DIR=/run/user/2110 systemctl --user is-enabled actions-runner.service` | `not-found` o `disabled`; `sudo ls /home/isla-calify/.config/systemd/user/ \| grep -c actions-runner` → `0` |
| 2.5 | [I] | `docker run --rm --network none -u 0:0 -v /srv/islas/calify/datos:/d postgres:17-alpine@sha256:d3244e8ce3f165ee3c93d9c4a4b1d0fe48b3a89e2287b717fdcbbde92d405065 sh -c 'install -d -o 70 -g 70 -m 0700 /d/postgres && install -d -o 999 -g 1000 -m 0700 /d/redis'` | [S] `sudo stat -c '%u %g %a' /srv/islas/calify/datos/postgres /srv/islas/calify/datos/redis` → `300655429 300655429 700` y `300656358 300656359 700` |
| 2.6 | [I] | `cd ~/repo && git fetch && git checkout <sha> && APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml build` | build sale 0 |
| 2.7 | [I] | `… run --rm api php artisan migrate --pretend` y luego `--force` (README-despliegue de calify-fit-api) | SQL revisado; `migrate` sale 0 |
| 2.8 | [I] | `cd ~/repo && ISLA_COMPOSE_ARCHIVOS=docker-compose.endurecido.yml ISLA_READYZ_SERVICIOS="api backoffice" /usr/local/sbin/isla-desplegar <sha>` | `DESPLIEGUE_OK`, sale 0 (si sale 1 en el primero: `… stop cloudflared` y ver logs) |
| 2.9 | cualquiera | `curl -sS -o /dev/null -w '%{http_code}\n' https://api-calify.hefesto-studio.cl/api/v1/<ruta pública>` | respuesta del gateway (p. ej. 401), nunca 502/1033/403 `gateway_rejected` |
| 2.10 | fuera de CF | `curl -sk -o /dev/null -m 8 -w '%{http_code}\n' --resolve admin-calify.hefesto-studio.cl:443:169.58.119.128 https://admin-calify.hefesto-studio.cl/admin` | `000` |
| 2.11 | [C] VPN | lo mismo con `:443:10.77.0.1` | `200`/`302` |
| 2.12 | [C] | `make verificar ROL=islas VIA=vpn` | verde |
| 2.13 | [I] | ensayo de vuelta atrás: `isla-desplegar <sha2>` y luego `isla-desplegar <sha>` | dos `DESPLIEGUE_OK`; 2.9 sigue respondiendo |

### 3. Respaldos de calify (decisión de César: encenderlos antes de datos reales)

| # | Dónde | Comando | Verificación |
|---|---|---|---|
| 3.1 | [C] | cargar `respaldos_r2_cuentas.hefesto` en sops (token R2 acotado al bucket), `respaldos_activo: true`, `respaldos_restaurar_activo: true`; `make check TAGS=respaldos VIA=vpn` | sin `Falta respaldos_restic_claves` |
| 3.2 | [C] | `make apply TAGS=respaldos VIA=vpn` | sale 0 |
| 3.3 | [C] | `make respaldo-ahora REPO=isla-calify VIA=vpn` y `make respaldo-restaurar-prueba REPO=isla-calify VIA=vpn` | `RESTAURACION_OK` |
| 3.4 | [S]+[I] | prueba de PostgreSQL del runbook (§8, «Prueba de restauración») | `count(*)` igual al de `calify-db` |

### 4. Isla portal por túnel (`docs/runbook-isla-portal-tunel.md`; dos etapas)

| # | Dónde | Comando | Verificación |
|---|---|---|---|
| 4.1 | Cloudflare | túnel del portal, `api.hefesto-studio.cl` → la puerta | — |
| 4.2 | [C] | `make isla-secreto-pegar ISLA=portal VARIABLE=CLOUDFLARED_TUNNEL_TOKEN`; copiar `docs/islas-portal-preparacion-ejemplo.yml` a `islas_lista`; `make test && make lint` | verdes |
| 4.3 | [C] | `make check TAGS=firewall VIA=vpn`, `make check TAGS=islas VIA=vpn`; `make apply TAGS=firewall VIA=vpn` → `make confirmar VIA=vpn` → `make apply TAGS=islas VIA=vpn` | diff del runbook §4; `confirmar` 0 |
| 4.4 | [S] | `sudo ls -ln /var/lib/islas-secretos/portal/cloudflared/` | `tunnel_token` 0400 |
| 4.5 | — | desplegar hefesto-portal con `docker-compose.prod.yml` + `portal-tunel.compose.yml` | `docker compose … ps` con `puerta` y `cloudflared` arriba |
| 4.6 | cualquiera | `curl -sS -o /dev/null -w '%{http_code}\n' https://api.hefesto-studio.cl/api/v1/publico/schema` y `https://hefesto-studio.cl/` | 200 y lo de siempre |
| 4.7 | [C] | `make verificar ROL=islas VIA=vpn && make verificar ROL=firewall VIA=vpn` | verdes |
| 4.8 | [C] | Etapa 2 (corte) solo tras 4.6–4.7 estables: `docs/islas-portal-corte-ejemplo.yml`, `make apply TAGS=firewall VIA=vpn` → `make confirmar VIA=vpn` → `make apply TAGS=islas VIA=vpn`; verificar §8 del runbook (`sudo ufw status \| grep 18001` vacío) | — |

### 5. Escaneo externo final

[C] con la VPN abajo: `make escaneo` → `OK: solo responde lo esperado.` (con la restricción espera solo 80/tcp).

### No encender en esta pasada
`vpn_acceso_activo` (PR #51, apagado por omisión): solo después de `make sudo-probar` en verde y siguiendo
`docs/runbook-vpn-por-isla.md` §1–§2.

