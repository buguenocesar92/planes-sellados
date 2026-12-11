# healthchecks-muni (Fase 3, Graneros) 2026-11-27

Antes: `antes-healthchecks-muni.txt` (docker ps + docker stats). Rama `feature/healthchecks-20261127`, worktrees en
`~/ai-worktrees/hc-muni-<repo>`, constructor haiku (YAML literal). **Sin push ni PR** por orden de dev-49 (slots de CI);
los PR a develop (cuenta muni-graneros) quedan por abrir.

| Servicio | Healthcheck | mem_limit (sin cambio) | Antes | Después | Commit local |
|---|---|---|---|---|---|
| plataforma-graneros-kc-db | pg_isready -U keycloak | 512m (uso 10 MiB) | sin hc | healthy | 9a76c7b (rama plataforma) |
| plataforma-graneros-keycloak | bash /dev/tcp :9000 /health/ready + KC_HEALTH_ENABLED=true | 1g (uso 288 MiB) | sin hc | healthy | idem |
| ferias-api-...-mariadb / -redis | healthcheck.sh --connect --innodb_initialized / redis-cli ping | 1g / 256m | sin hc | healthy ambos | 8177797 |
| dispositivos-...-mariadb | healthcheck.sh (redis ya tenía hc) | 1g | sin hc | healthy | b88bb5d |
| inventario-...-mariadb | healthcheck.sh (redis ya tenía hc) | 1g | sin hc | healthy | 8fdc0a7 (rama desde develop local) |
| scaffold-...-mariadb | healthcheck.sh (redis ya tenía hc) | 1g | sin hc | healthy | 56088e7 |
| cas-graneros-app-redis | redis-cli ping | 256m | sin hc | healthy | 67f39a4 |
| seguridad-...-mariadb, -redis, -osrm | healthcheck.sh / redis-cli ping / bash /dev/tcp /nearest | 1g/256m/512m | sin hc | **sin recrear** (orden de dev-49); siguen sin hc, uptime desde 2026-11-26 20:34 | 9aed19b6 (local, sin push) |

mem_limit y restart ya eran correctos (uso << límite): no se tocaron. Recreación: `compose up -d --no-deps` desde el YAML del
worktree con `--project-directory` del checkout principal (rutas y .env intactos); volúmenes nombrados conservados (mismo
nombre), no se tocó ningún depends_on ni frankenphp/app. Respaldos `docker-compose.yml.bak-20261127` en cada checkout.

## Pendiente / hallazgos
- seguridad-graneros: PR cuando dev-49 libere; traer develop por merge y resolver CHANGELOG (Sin publicar).
- dahua-reports y smokeping HECHOS (los compose se habían mudado a `~/Dev/muni/dahua-reports/deploy/` y
  `~/Dev/muni/network_discovery/monitoring/`; constructor fable). dahua: python3 urllib a :8100/health (cc14152), 512m ya existía,
  uso 70 MiB; smokeping: `curl -fsS http://localhost/` (302 en `/`; `/smokeping/` da 500) + mem_limit 256m/reserva 64m (3e48896), uso 43 MiB.
  Ambos recreados con `--no-deps` y en `healthy`. Ojo: smokeping montaba el directorio VIEJO `~/Dev/network_discovery/monitoring/`
  (casi vacío, 4 KB); al recrear desde la ruta nueva monta `~/Dev/muni/network_discovery/monitoring/` (111 MB de datos RRD reales).
  network_discovery no tiene remoto real (solo `dbg` en /tmp): rama solo local.
- Efecto lateral: ferias-redis pasó de 7.4.5 a 7.4.12 (digest fijado en develop) y las mariadb a la imagen local 11.8.9.
- Anomalía: cas-graneros está bajo `~/Dev/personal` pero es de Graneros (remoto muni-graneros); no se movió.
- Efímeros no tocados: seg-int11r45-db/-redis, seg-mfa-db-050622/-redis-050622 (sin compose, de tests).
- Fuera de lista, sin hc: hefesto-portal, recordatorios, vigilancia-ia-mediamtx, xeon-monitor (otros carriles/entidad).
- Revisión del arquitecto (verificar/revisar/confirmar) no corrida: queda pendiente junto con los PR.

## Cierre del flujo (sin push, por orden de César/dev-49)
- `verificar.sh` tarea N (docker compose config -q + healthy del contenedor, salvo seguridad: solo config, no se recreó) y `final`
  (red-team-fuzzer + universal-pattern-detector --with-semgrep): exit=0 en los 9 repos. Nota: en `final` los comandos van con `;`,
  así que el exit refleja el último (el escáner de patrones), no un AND estricto.
- `revisar`: la primera pasada con Codex dio falsos CAMBIOS (el ejecutor falló con bwrap, sin revisar nada; descartado). Con cadena
  `claude,claude-api` (Copilot en enfriamiento, Gemini vetado en muni): APROBADO en los 9 (rc=0, sin provisional), por lo que
  `confirmar` no hizo falta (solo aplica a rc 4). Las aprobaciones no ejecutan el código: la evidencia real es el healthy en vivo.
- Estado: 9 ramas `feature/healthchecks-20261127` commiteadas en local en `~/ai-worktrees/hc-muni-<repo>`, listas para publicar.
  Esperan: liberación de CI por dev-49 (seguridad-graneros en producción) para push + PR a develop (cuenta muni-graneros);
  seguridad: además merge de develop (no rebase) y CHANGELOG «Sin publicar», y recrear sus 3 servicios cuando dev-49 lo autorice.
  inventario-graneros: la rama sale de `develop` local (no hay origin/develop); revisar base al publicar.

## Corrección del `final` (escáneres por separado)
Registrados como dos entradas independientes `verificar.sh healthchecks-20261127 final` en los 9 repos:
`red-team-fuzzer .` exit=0 y `universal-pattern-detector --with-semgrep .` exit=0 en todos. Sin hallazgos altos
(el diff es solo YAML de compose); nada que anotar fuera de alcance.
