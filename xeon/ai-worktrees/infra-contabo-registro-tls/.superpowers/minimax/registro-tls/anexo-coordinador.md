# Anexo del coordinador (dev-78, 2-dic)
- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls <N|final> [--rojo] '<comando>'`, siempre con su número de tarea.
- Solo código y commits locales (`git commit --only -- <rutas>`): nunca push, merge, PR, stash ni cambio de rama.
- Sin carga en el Xeon: solo el test puntual de cada tarea; nada de suites completas, docker, builds ni installs pesados.
- Tú NO corres dentro de carga-segura: envuelve cada comando de test con ~/bin/carga-segura NOMBRE -- COMANDO (nunca a ti mismo ni a verificar.sh entero).

# Decisión del arquitecto (1-dic, revisión de dev-64): ajustes al «Contrato con hefesto-registro»

Reemplaza lo que diga el plan sellado en estos tres puntos (documentación del contrato y tests de infra que lo citen):
1. `pgtls` lleva subred FIJA `10.210.2.112/28`: la última /28 del pool del dockerd de la isla control
   (`islas/control.yml` subred 10.210.2.0/24; `daemon-isla.json.j2` reparte 10.210.2.0/25 en /28 desde el inicio),
   así queda dentro de `ISLA_SUBRED` (ufw/ISLAS-SALIDA siguen valiendo) y lejos de lo que se asigna solo.
   pg_hba usa esa CIDR exacta, no `samenet` (samenet también aceptaba `datos`, donde vive n8n).
2. pg_hba (orden exacto): `local all postgres peer` / `local all portal_reader,portal_panel_reader reject` /
   `local all all scram-sha-256` / `hostssl hefesto_registry portal_reader,portal_panel_reader 10.210.2.112/28 scram-sha-256` /
   `host all portal_reader,portal_panel_reader all reject` / `host all all all scram-sha-256`.
   El socket sigue abierto para init (entra como postgres, peer) y para la suite del registro; solo los lectores
   del portal quedan obligados a TLS por la red pgtls.
3. SAN por IP con verify-full exige libpq ≥ 14 en el cliente: el contrato lo declara como requisito del portal.
Si un test de infra fija `samenet` o la línea `local all all reject`, ajústalo a esto. Anota el desvío en reporte.md.
# Corrección (1-dic, segunda revisión de dev-64): el pg_hba del anexo anterior abría el proxy a otros roles
El punto 2 del anexo anterior queda REEMPLAZADO por este orden exacto (primera coincidencia gana):
  local    all               postgres                             peer
  local    all               portal_reader,portal_panel_reader    reject
  local    all               all                                  scram-sha-256
  hostssl  hefesto_registry  portal_reader,portal_panel_reader    10.210.2.112/28  scram-sha-256
  host     all               all                                  10.210.2.112/28  reject
  host     all               portal_reader,portal_panel_reader    all              reject
  host     n8n               n8n_app                              samenet          scram-sha-256
  host     hefesto_registry  n8n_writer                           samenet          scram-sha-256
  host     all               all                                  127.0.0.1/32     scram-sha-256
  host     all               all                                  all              reject
Motivo: con `host all all all` al final, cualquiera que llegue por el proxy (10.210.2.112/28) entraba como n8n_writer,
registry_admin u ops_reader con la clave. Ahora la red pgtls se rechaza antes de las líneas de n8n (por eso `samenet`
ya es seguro ahí: solo queda `datos`), n8n entra únicamente a su base (`n8n`/`n8n_app`, compose:139-143) y al registro
como `n8n_writer`, y el login humano solo por 127.0.0.1 dentro del contenedor. Si N8N_DB_NOMBRE/N8N_DB_USUARIO cambian
de su valor por omisión, el pg_hba debe cambiar con ellos (documentarlo en el contrato).
# Ajuste final acordado con dev-64 (1-dic): subred de `datos` también fija
`datos` lleva subred FIJA `10.210.2.96/28` y las dos líneas de n8n usan esa CIDR en vez de `samenet`:
  host  n8n               n8n_app     10.210.2.96/28  scram-sha-256
  host  hefesto_registry  n8n_writer  10.210.2.96/28  scram-sha-256
El resto del orden del anexo anterior no cambia (`host all all all reject` al final). Las líneas de n8n siguen a
N8N_DB_NOMBRE/N8N_DB_USUARIO y a la credencial pg-registry-writer: si cambian, cambian el pg_hba y su test.

# Crítica del plan (1-dic, crítico Opus de solo lectura) — OBLIGATORIA
Aplica los hallazgos 1–11 de `critica-opus.md` (tests en rojo primero). Precisiones:
- H5: el contrato del plan se reescribe con SOLO la versión final del pg_hba y las subredes de este anexo (borra las
  versiones con `samenet` y `host all all all scram-sha-256`).
- H6: saca 10.210.2.96/27 del pool automático del dockerd de la isla control (`daemon-isla.json.j2`) y documenta
  `docker compose down` (sin `-v`) antes del `up` que cambia la subred de `datos`.
- H2: actualiza `tests/fixtures/esquemas/secretos-prueba.json` con certificados de PRUEBA generados para el fixture
  (CA + hoja, SAN IP:172.31.251.1, 10 años) y `REGISTRO_TLS_CLAVE` con relleno no-PEM; suma `tests/hefesto-islas.bats` y
  `tests/hefesto-desplegar.bats` a la verificación de la Tarea 4 y final.
- H8: README y cuerpo del PR dicen en la primera línea que tras el merge ningún `make apply` de islas pasa hasta correr
  `registro-tls-ca` y `registro-tls-emitir`.
- H11: documenta que la clave de la CA usa la misma clave age que el resto (no es offline); no la cambies en este carril.
- ORDEN DE DESPLIEGUE (acordado con dev-64, 1-dic), literal en el README y con test de orden por números de línea:
  1) comprobar libpq ≥ 14 en el portal sin cambiar sslmode (el portal sigue con `sslmode=prefer`);
  2) migraciones 0020 y 0021 aplicadas en el registro (bin/migrar exige orden estricto);
  3) `registro-tls-ca` y `registro-tls-emitir` (César, en persona);
  4) `docker compose down` (sin -v) + `up` de la isla control con registro-tls;
  5) migración 0022; 6) secreto `pg_portal_panel_reader`; 7) release del portal con `verify-full` y
  `REGISTRY_SSLROOTCERT` (carril de dev-cc); 8) recrear app, worker y scheduler del portal.
  Un portal con verify-full NUNCA antes del paso 4.
- CA en el portal (dev-cc, 1-dic): con Docker rootless, el uid/mode de `secrets: file:` no se aplica dentro del contenedor
  y el dueño 82 se mapea a un subuid. Como la CA es PÚBLICA, `secretos_archivos.app.registro_ca` se instala con
  `mode: "0444"` (excepción explícita SOLO para archivos marcados `publico: true` en `secretos_archivos`; el resto sigue
  0400). Directorios contenedores sin cambios. Test: `registro_ca` queda 0444 y cualquier secreto no marcado `publico`
  sigue 0400; `publico: true` en un secreto cuyo nombre contenga `clave|key|password|token` falla en validar.
- ORDEN DE DESPLIEGUE v2 (dev-64 y dev-cc, 1-dic) — REEMPLAZA el anterior: 1) libpq ≥ 14 sin cambiar sslmode;
  2) `registro-tls-ca` + `registro-tls-emitir` (César); 3) down (sin -v) / up de control con TLS SIN MIGRACIONES;
  4) release del portal con verify-full y `app.tenant_uuid` por conexión (dev-cc); 5) 0020 → 0021 → 0022;
  6) secreto `pg_portal_panel_reader`; 7) recrear app, worker y scheduler del portal.
- El target del down/up NO aplica migraciones: si el `init` del compose de control o el `up` corren `bin/migrar` o
  cualquier migración pendiente, sepáralo con una variable explícita (`REGISTRO_MIGRAR=0` por omisión en ese target).
  Test con el stub de docker/compose: el target de TLS nunca invoca `bin/migrar`; las migraciones solo corren con su
  propio target y `REGISTRO_MIGRAR=1`.
- Lectura del tag del portal (autorizada por César, 2026-12-01, una sola vez, solo `docker compose ps`), registro:
  2026-12-01 21:08:34 -0300 · `ssh deploy@10.77.0.1 "sudo -n -u isla-portal env XDG_RUNTIME_DIR=… DOCKER_HOST=…
  docker compose --project-directory /srv/islas/portal/repo --env-file /srv/islas/portal/config/app.env ps --format …"`
  · resultado: `sudo: a password is required`, rc=1. No se leyó nada; no se reintentó por otra vía. El tag sigue
  desconocido (dato no necesario para construir este carril; sí para el orden de despliegue).
- ORDEN DE DESPLIEGUE v3 (1-dic, evidencia: César leyó la isla portal de Contabo — `docker ps -a` sin contenedores,
  «repo: no existe» — así que el portal es un ALTA DESDE CERO) — REEMPLAZA v1 y v2, literal en el README y en su test:
  1) `registro-tls-ca` + `registro-tls-emitir` (César); 2) down (sin -v) / up de control con registro-tls SIN
  migraciones; 3) 0020 → 0021 → 0022; 4) secreto `pg_portal_panel_reader`; 5) alta del portal con verify-full,
  libpq ≥ 14 y `app.tenant_uuid` por transacción (dev-cc). Fuera: «libpq ≥ 14 con prefer», «release del portal» y
  «recrear el portal».
- REQUISITO del paso 5 (alta del portal), hasta que César decida otra cosa: el portal nace en
  `portal.hefesto-studio.cl` SOLO por la VPN; el alta NO toca el DNS del apex `hefesto-studio.cl` ni de `www` (hoy sirven
  el sitio estático de studio desde un origen fuera de infra-contabo), y el corte del apex es un paso APARTE, decidido por
  César. En este carril: solo documentación (README, sección del orden) + test por grep de esas tres frases; NO cambies
  `dominio:` de la isla portal ni `islas_sitios_reservados` en vars.yml (eso va en el carril del alta).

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

# Regla del coordinador (2-dic) — OBLIGATORIA
Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Bloqueo de CI (2-dic, 05:17)
- GitHub Actions de la cuenta personal no arranca jobs (facturación; lo decide César). PROHIBIDO correr o registrar
  cualquier comando con `gh pr checks`, `gh run` o el final remoto: lo corre el arquitecto cuando vuelva el CI.
  Termina tareas, verdes puntuales y escáneres; luego PARA y deja en reporte.md que falta el final remoto.

## Revisión (2-dic)
- revisar/confirmar los corre el arquitecto con CLAUDE_ARQUITECTO_MODEL=opus y CLAUDE_REVISOR_MODEL=opus (sin caída a
  sonnet). El constructor no corre revisar ni confirmar.
