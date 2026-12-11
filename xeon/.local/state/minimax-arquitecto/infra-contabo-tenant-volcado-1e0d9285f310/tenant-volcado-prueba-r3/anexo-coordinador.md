# Anexo del coordinador (dev-78, 2-dic)
- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-prueba-r3 <N|final> [--rojo] '<comando>'`, siempre con su número de tarea.
- Solo código y commits locales (`git commit --only -- <rutas>`): nunca push, merge, PR, stash ni cambio de rama.
- Sin carga en el Xeon: solo el test puntual de cada tarea; nada de suites completas, docker, builds ni installs pesados.
- Tú NO corres dentro de carga-segura: envuelve cada comando de test con ~/bin/carga-segura NOMBRE -- COMANDO (nunca a ti mismo ni a verificar.sh entero).

# Nota del arquitecto (1-dic): forma correcta del commit
Donde el plan escribe `git commit --only -- <rutas> -m "<msg>"`, usar `git commit --only -m "<msg>" -- <rutas>`: todo lo
que va después de `--` se toma como ruta.

# Crítica del plan (1-dic, crítico Opus de solo lectura) — OBLIGATORIA, cambia el diseño
Aplica `critica-opus.md` con estas decisiones del arquitecto:
- H1: la prueba verifica en STREAMING, sin extraer nunca a disco: `age -d | zstd -d | tar -tv` para contar y sumar
  por base y volumen, y `tar -xO <dump> | head -c 32` para cabeceras. Test: el directorio de trabajo solo contiene
  `*.age` y `manifiesto.json` en todo momento (y se borra al salir).
- H2/H3: corre como unidad de SISTEMA con usuario dedicado `hefesto-prueba` (no `cesar`), `ProtectHome=yes`,
  `NoNewPrivileges=yes`, `ReadWritePaths` solo del trabajo y las constancias. La identidad del Xeon se guarda cifrada con
  `systemd-creds encrypt` (TPM2 si existe; si no, la clave del host) y se entrega con `LoadCredentialEncrypted=`;
  nunca en claro en disco. El token R2 es de SOLO LECTURA y acotado al bucket `hefesto-retiro` (ver anexo del retiro).
  La pública del Xeon entra a `llavero.destinatarios` solo si César lo decide: «Lo que necesita César» lo explica; sin
  ella la prueba informa `sin_identidad` y sale 0 con aviso, sin fallar.
- H4: N efectivo = min(N, total). H5: el aviso lleva motivo y ubicación truncada, sin id de tenant.

# Decisión de César (1-dic, vía coordinador): la prueba corre en CONTABO, nunca en el Xeon — REEMPLAZA lo anterior
- La prueba semanal se traslada al nodo de Contabo como rol Ansible (`roles/retiro_prueba`, o dentro de `tenants_host`
  si el plan ya lo ubica ahí): unidad de SISTEMA `hefesto-retiro-prueba.service` + `.timer` semanal, usuario dedicado
  `hefesto-prueba` sin shell, `ProtectHome=yes`, `ProtectSystem=strict`, `NoNewPrivileges=yes`, `PrivateTmp=yes`,
  `ReadWritePaths` solo de su directorio de trabajo y constancias, todo pesado bajo `Nice` NO (usa `CPUQuota=50%` y
  `IOWeight=50` en la unidad). Verificación en streaming sin extraer a disco (anexo anterior, H1, sigue vigente).
- Identidad: una identidad age PROPIA de la prueba (`retiro-prueba`), distinta de la del llavero offline, generada en
  el nodo por el rol, guardada solo cifrada con `systemd-creds encrypt` (TPM2 si existe; si no, la clave del host) y
  entregada con `LoadCredentialEncrypted=`. Su pública entra a `llavero.destinatarios` vía una tarea del rol que la
  publica a `/etc/hefesto/retiro-age/prueba.pub` para que César la copie al repo (no se escribe al repo desde el nodo).
- Token R2 de SOLO LECTURA acotado al bucket `hefesto-retiro`, en el `.env` de la unidad (0400 del usuario dedicado),
  distinto del token de escritura del volcado.
- Aviso a Telegram solo con estado (`retiro-prueba: ok N/N` o `retiro-prueba: falla <motivo>`), sin id de tenant,
  ubicación ni contenido.
- La pública del Xeon NO entra al llavero. Borra del plan toda unidad `systemd --user`, `%h/bin/carga-segura`,
  `~/.config/hefesto/retiro-llavero.key` y `~/.cache/hefesto/retiro-prueba`.
- Tests nuevos (rojo primero):
  1. `tests/retiro-prueba-no-xeon.bats`: ningún archivo del carril referencia `systemd --user`, `%h/`, `/home/cesar`,
     `~/.config/hefesto` ni `carga-segura`; el rol solo se aplica a hosts del grupo `contabo` (comprueba
     `site.yml`/playbook con `hosts: contabo` y que el inventario `xeon`, si existe, no lo incluye).
  2. El script de la prueba se niega a correr (sale 3, `host_no_permitido`) si `hostnamectl --static` o
     `/etc/hefesto/nodo` no identifican un nodo de Hefesto: lee `/etc/hefesto/nodo` (que escribe el rol) y exige
     `entidad=hefesto`; test con `/etc/hefesto/nodo` ausente → 3 y con `entidad=muni` → 3.
  3. `llavero.destinatarios` no contiene ninguna línea con comentario `xeon`.

# Decisión de César (1-dic, segunda) — REEMPLAZA las dos secciones anteriores sobre dónde corre la prueba
La prueba de descifrado corre SOLO en el VPS DESECHABLE de restauración, una vez al mes, dentro del flujo de
`restauracion-app-viva` (`make restauracion-vps`). Ni el Xeon ni el nodo de producción de Contabo tienen NUNCA una
identidad capaz de descifrar volcados.
- Elimina la unidad, el timer, el usuario `hefesto-prueba` y todo rol o tarea en Contabo. Elimina la identidad
  `retiro-prueba` y `systemd-creds`. No hay identidad persistente de la prueba en ninguna máquina.
- Este carril entrega el script `scripts/retiro-prueba.sh` (verificación en STREAMING, sin extraer a disco; muestra de
  N volcados, N efectivo = min(N, total)) pensado para correr DENTRO del VPS desechable, más la tarea que lo invoca
  desde el flujo de restauración (ver anexo de restauracion-app-viva).
- Identidad: la llave offline de César (la del llavero). Se entrega al VPS por stdin de `ssh` a un tmpfs (`/run/retiro-prueba`,
  0700, `noexec`), nunca como argumento ni archivo en la máquina que lanza; se borra al terminar y muere con el VPS.
  Por lo tanto la prueba es MENSUAL Y LANZADA POR CÉSAR (necesita su llave); sin llave, el flujo de restauración sigue y
  la prueba informa `sin_identidad` sin fallar.
- Token R2 de SOLO LECTURA acotado al bucket `hefesto-retiro`, entregado igual (stdin → tmpfs).
- Telegram solo con estado: `retiro-prueba: ok N/N` o `retiro-prueba: falla <motivo>`, sin ids ni ubicaciones.
- Tests (rojo primero), invertidos respecto del anexo anterior:
  1. el script sale 3 (`host_no_permitido`) salvo que exista `/etc/hefesto/restauracion-desechable` con
     `entidad=hefesto` y `desechable=1` (lo escribe el aprovisionamiento del VPS de restauración); casos: ausente → 3,
     `entidad=muni` → 3, `desechable=0` → 3, hostname de Contabo/Xeon con marca falsa en `/etc/hefesto/nodo` → 3.
  2. ningún playbook con `hosts: contabo` ni ningún archivo bajo `roles/tenants_host`/`roles/islas` referencia
     `retiro-prueba`; ninguna unidad systemd del repo lo referencia; nada referencia `systemd --user`, `/home/cesar`,
     `~/.config/hefesto` ni `carga-segura`.
  3. el script no escribe fuera de `/run/retiro-prueba` (stub de `age`/`tar` que registra rutas) y nunca recibe la llave
     por argv (grep de `age -d -i` con argumento que no sea `/run/retiro-prueba/…` o `-`).

# Decisión de César (1-dic, APROBADA vía coordinador): identidad dedicada «prueba-retiro» — REEMPLAZA «la llave offline de César» de la sección anterior
- Volcado de retiro (carril tenant-volcado-retiro): la clave age por tenant (`tenants/<id>.age.key.age`) se cifra para
  `llavero.destinatarios` (llave maestra offline + segunda copia) MÁS la pública de `prueba-retiro`, en un archivo
  aparte `retiro.destinatarios-prueba` (una sola línea `age1…`), usado SOLO por el volcado de retiro, nunca por
  `recuperacion/` ni por sops. Test: `.sops.yaml` y la regla de `recuperacion/` no contienen esa pública; el volcado sí.
- La prueba mensual en el VPS desechable recibe por stdin la privada de `prueba-retiro`, nunca la maestra. Test: el
  script rechaza una identidad cuya pública esté en `llavero.destinatarios` (sale 3, `identidad_maestra_no_permitida`).
- Runbook (César, en persona, una vez):
    age-keygen -o /media/<USB-PRUEBA>/hefesto-prueba-retiro.age-identity   # medio distinto del de la llave maestra
    age-keygen -y /media/<USB-PRUEBA>/hefesto-prueba-retiro.age-identity > retiro.destinatarios-prueba
    git add retiro.destinatarios-prueba && git commit -m "retiro: pública de la identidad de prueba"
  Re-envolver las claves por tenant existentes: `make retiro-reenvolver` (lo agrega el carril; requiere la llave maestra,
  corre en el equipo de César, nunca en nube).
- Alcance de una filtración de `prueba-retiro`: solo volcados de tenants dados de baja; nunca recuperación general.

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
