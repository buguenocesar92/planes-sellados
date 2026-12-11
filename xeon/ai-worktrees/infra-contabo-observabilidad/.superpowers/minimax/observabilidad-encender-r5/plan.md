# Plan: SSRF del chequeo externo y plantilla del vigía (`observabilidad-encender-r5`)

> **r5 (4-dic):** corrige los dos hallazgos de la revisión de r4 (Codex, `revision-1.md`, VEREDICTO: CAMBIOS) y deja
> en el diagnóstico los merges de la base posteriores a r4 para que la revisión los cubra. Dos tareas nuevas, un
> commit cada una. r5 **no** repite la evidencia de las Tareas 1–11 de r4: está en
> `.superpowers/minimax/observabilidad-encender-r4/verificacion.txt` (final local de r4 aprobado por la compuerta) y el
> CI del PR #84 sobre el HEAD nuevo la vuelve a dar (final remoto).
> - **Rama y HEAD:** worktree `/home/cesar/ai-worktrees/infra-contabo-observabilidad`, rama
>   `feature/observabilidad-encender`, **HEAD esperado `52221b1fff6dbdf597d3506ae380a816000be180`** (primer padre
>   `8d969a7`, segundo `f14f805`, «Merge pull request #80 … feature/registro-tls»). PR **Hefesto-spa/infra-contabo#84**,
>   base `feature/hefesto-desplegar`. Al cerrar: `git rev-list --count 52221b1..HEAD` = **2** y
>   `git diff --name-only 52221b1 HEAD` = los 6 archivos de las Tareas 1 y 2.
> - **Sellado antes de construir; base de la revisión = `f14f80544923f2b4f36d842d0e005dbeca7acf5d`** (la punta de
>   `feature/hefesto-desplegar` que entró en `52221b1`). El diff revisado es lo que #84 lleva a su base: r1–r4, el
>   efecto neto de los tres merges y r5. Con `65f0bbe` el diff traería además el contenido de #74, #75, #79, #80 y #81
>   (ya revisados y fusionados en la base), que la revisión tomaría por fuera de alcance (pasó en #85).
>   El constructor no toca `base.txt`.
> - **Lanzamiento (arquitecto):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-observabilidad observabilidad-encender-r5`
>   (opción B). El guion no tiene bloques `codigo`: todos los cambios son reemplazos exactos de texto que hace un bloque
>   shell con `python3` (cada cadena vieja debe estar exactamente 1 vez; si ya está la nueva, no hace nada; si no, sale
>   1 y PARA) más un archivo nuevo escrito con `cat <<'EOF'` (`tests/stubs/chequeo-getent`). El script corre la sección
>   «Guion del ejecutor (opción B)» en orden y exporta `BASH_DEFAULT_TIMEOUT_MS=3600000` y `BASH_MAX_TIMEOUT_MS=3600000`.
> - **Rojos reales (TDD):** en cada tarea el bloque A escribe primero el test (y el stub nuevo) y corre el rojo contra
>   el código de antes del cambio; el bloque B cambia el código, corre los verdes y commitea. Si un rojo **pasa**,
>   `verificar.sh --rojo` sale 1 y el guion PARA (el diagnóstico estaría mal; no hay rojo «no probatorio» en r5). Si
>   falla sin mostrar todo lo esperado, se anota en reporte.md y sigue (lo juzga la revisión).
> - **Paso 0 (regla de dev-8e):** `make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1`
>   (`.githooks/pre-commit` = `gitleaks protect --staged`; corre en los dos commits).
> - **Docker no permitido** (no hay `## Docker permitido`): ningún comando de r5 usa Docker. `tests/chequeo-externo.bats`
>   simula curl, openssl, notify-send y el resolver; `tests/vigia.bats` solo corre `ansible-playbook` en local contra
>   `tests/render/tareas.yml` y `make -n` sobre una copia del Makefile; «docker» aparece solo como texto
>   (`docker buildx imagetools inspect`). Comprobado en el ensayo (4-dic).
> - PATH fijo: `env PATH=$HOME/.local/bin:/usr/bin:$PATH` (ansible-playbook y yamllint de pipx primero; `bats`
>   `/usr/bin/bats` 1.13.0; `shellcheck` `/usr/bin`). Una verificación a la vez, en primer plano; antes de cada
>   `verificar.sh`, `~/bin/carga-segura observabilidad-encender-r5-espera -- true`.
> - Commits: `git -c core.fsmonitor=false commit --only -m "<mensaje en español>" -- <rutas>` (`-m` antes de `--`;
>   nunca `core.hooksPath=/dev/null`, `--no-verify`, `git add -A`, `reset` ni push). El archivo nuevo de la Tarea 1 se
>   agrega antes con `git add -- tests/stubs/chequeo-getent` (sin eso `commit --only` no lo conoce). Sin atribución a IA.
> - `bloqueo.md` y `reporte.md` nunca se commitean (`.superpowers` está en `.gitignore`).

Verificación según la regla de César (2-dic): en local solo los tests de cada tarea, por `carga-segura`; la suite
completa, ansible-lint y shellcheck del repo entero los corre el CI del PR #84 (final remoto, lo corre el arquitecto).

## Diagnóstico

Verificado en `52221b1` (4-dic).

**Hallazgo 1 de la revisión (SSRF desde el Xeon).**
- `scripts/chequeo-externo.sh:68` solo exige la forma `^https://[A-Za-z0-9.-]+(:[0-9]+)?(/…)?$`: acepta `localhost`,
  IPs literales internas (`https://127.0.0.1/`, `https://10.77.0.1/`, incluso `https://2130706433/`, que glibc lee
  como 127.0.0.1), nombres que resuelven a loopback, RFC1918, enlace local (169.254.169.254), CGNAT/Tailscale
  (100.64.0.0/10), ULA/enlace local IPv6 o `::ffff:` mapeadas, y cualquier puerto.
- `:139` y `:141` llaman a `curl` con la URL tal cual (curl resuelve por su cuenta) y `:156-161` (`tls()`) extrae el
  host y hace `openssl s_client -connect "$host:443"`: los dos contactan esos destinos y resuelven cada uno por
  separado (sin fijar la dirección, el DNS puede cambiar entre una comprobación y el uso). Además `tls()` ignora el
  puerto de la URL (siempre 443) mientras `http()` lo respeta.
- Puertos usados de verdad: solo 443 (`scripts/chequeo-externo.objetivos:6-9`, ninguna URL lleva puerto; `docs/vigia.md`
  «Monitores» y el README no nombran otro). Se restringe a 443 (con o sin `:443` explícito).
- El resolver no se puede simular hoy: el script resuelve dentro de curl/openssl. `tests/chequeo-externo.bats:15-31`
  ya simula comandos por variable (`CURL_BIN`, `OPENSSL_BIN`, `NOTIFY_SEND_BIN` → `tests/stubs/chequeo-*`); el
  resolver se agrega igual (`GETENT_BIN` → `tests/stubs/chequeo-getent`). Sin ese stub, los tests de la Tarea 1
  harían DNS real.
- `tests/chequeo-externo.bats:185-218` («configuracion invalida…») no tiene casos de destino interno ni de puerto.
- Lo que **no** es parte del hallazgo: `CHEQUEO_KUMA_ARCHIVO` (`:170-197`) apunta **a propósito** al Kuma de Contabo por
  la VPN (`http://10.77.0.1:3001/…`, `tests/chequeo-externo.bats:274`); como `CHEQUEO_NOTIFICAR_ARCHIVO` y
  `CHEQUEO_VIGILANTE_ARCHIVO`, es un archivo 0600 del operador fuera del repo, no un objetivo de
  `chequeo-externo.objetivos`. El filtro de r5 aplica a los objetivos (ver «Fuera de alcance»).

**Hallazgo 2 de la revisión (plantilla del vigía).**
- `docs/plantillas/vigia/vars.yml.ejemplo:5-6` pone `monitoreo_activo: true` y no dice nada de
  `monitoreo_digest_verificado`; `roles/monitoreo/defaults/main.yml:18` la deja en `false` y
  `roles/monitoreo/tasks/validar.yml:29-36` rechaza `monitoreo_activo` sin ella: una copia de la plantilla hace fallar
  `make vigia-apply` en validar sin decir qué hacer. `docs/vigia.md:47-49` (paso 4 de «Crear el servidor») tampoco lo
  menciona. `tests/vigia.bats:27-38` solo hace `grep` de la plantilla; nada la pasa por `validar.yml`.

**Merges de la base posteriores al trabajo de r4** (r4 terminó en `a77c976`; `git log --first-parent a77c976..52221b1`):
1. `b7adcd7` (padres `a77c976`, `aecbc2e` = PR #81 `feature/registro-panel-reader`). Único conflicto: `Makefile:48-51`,
   `.PHONY`: unión de las dos listas (`islas-validar isla-operar recuperacion-listo vigia-apply monitoreo-listo`).
2. `8d969a7` (padres `b7adcd7`, `3ad063f` = PR #79 `bugfix/ic09-n8n-purga-humana`; es el HEAD que revisó Codex en r4,
   `revisado-head.txt`). Conflictos: `Makefile` `.PHONY` (unión: `purgas-pendientes purga-aprobar` de la base más
   `recuperacion-listo vigia-apply monitoreo-listo` del carril) y `README.md` «Baja de un tenant»: se tomó el párrafo
   de purga de la base, con «de Vaultwarden» reemplazado por «de `recuperacion/llaves.sops.yaml`»
   (`README.md`, «borrar también la clave de sops y de `recuperacion/llaves.sops.yaml`»), porque
   `tests/recuperacion-llaves.bats:204` («ningun texto vigente del repo menciona Vaultwarden») lo exige.
3. `52221b1` (padres `8d969a7`, `f14f805` = PR #80 `feature/registro-tls`). Conflicto: `Makefile` `.PHONY` (unión:
   `… recuperacion-listo vigia-apply monitoreo-listo registro-tls-ca registro-tls-emitir registro-tls-revisar`) y los dos
   bloques de recetas, ambos conservados: `recuperacion-listo`/`monitoreo-listo` del carril y `registro-tls-*` de #80
   (`Makefile:308-325`). Resueltos solos por git (sin conflicto, `git show --cc` los muestra por cambios vecinos):
   `.sops.yaml` (regla `pki/<servidor>/…` de #80 más la regla `recuperacion/llaves.sops.yaml` del carril) y
   `scripts/nuevo-servidor.sh` (regex `pki/$nombre` de #80 más la copia offline del carril).
La verificación final de r5 registra la evidencia local de esas resoluciones (Vaultwarden, `.PHONY` y que `make -n`
resuelve las cinco recetas sin avisos de receta duplicada); el resto lo da el CI del PR.

## Patrones de diseño (Refactoring Guru)

**No.** Son dos funciones de shell (`resolver_objetivos`, `publicas`) que se ejecutan una vez antes del bucle y un
parámetro más en `http()`/`tls()`, más un comentario en una plantilla. Un Proxy o un Chain of Responsibility para
«validar destino» agregaría indirección en bash sin un segundo uso; la clasificación de direcciones la hace
`ipaddress` de la biblioteca estándar de Python (`is_global`), que ya encapsula las tablas de IANA.

## Decisiones

1. **Resolver una vez, rechazar todo lo no público y fijar la dirección.** Antes de contactar ningún objetivo,
   `resolver_objetivos` resuelve cada host con `getent ahosts` (`GETENT_BIN`, simulable) y exige que **todas** sus
   direcciones sean públicas (una sola interna basta para rechazar: evita el rebinding por una respuesta mixta). Si una
   no lo es: salida 2 con `destino_no_publico <nombre> host=<host>` y cero conexiones (tampoco a los objetivos
   válidos, ni el ping del vigilante: Healthchecks avisa por plazo vencido, como con cualquier configuración inválida).
   `curl --resolve <host>:443:<ip>` y `openssl s_client -connect <ip>:443 -servername <host>` usan esa dirección.
   Se fija una sola: la primera IPv4 (el Xeon tiene IPv4 fiable) o, si no hay, la primera IPv6, entre corchetes.
2. **Un host que no resuelve no es configuración inválida:** es una caída real del DNS del sitio, así que queda como
   `FALLO <nombre> … dns_sin_respuesta host=<host>` (y su `tls_<nombre>`), con el antirrebote de siempre, y no se
   contacta nada. Salir con 2 ahí apagaría la vigilancia justo cuando hace falta.
3. **Clasificación con `python3 -I` y `ipaddress`** (`is_global` y además `is_multicast`, `is_reserved`,
   `is_unspecified`; también la IPv4 embebida en `::ffff:`, 6to4 y NAT64 `64:ff9b::/96`). Comprobado en el Xeon
   (Python 3.14.4): 127/8, 10/8, 172.16/12, 192.168/16, 169.254/16, 100.64/10 (incluida 100.100.100.100 de Tailscale),
   0.0.0.0, ::1, fc00::/7, fe80::/10 y `::ffff:127.0.0.1` dan `is_global=False`; 224.0.0.1 da `True` (por eso
   `is_multicast`) y `64:ff9b::7f00:1` da `True` (por eso NAT64). El script ya usa `jq`; `python3` y `getent` están en
   el Xeon. Una dirección ilegible o un fallo del clasificador salen con 2 (`destino_ilegible`), nunca dejan pasar.
4. **Solo puerto 443**: `puerto_invalido (solo 443)` con salida 2; `:443` explícito sigue valiendo.
5. **Plantilla del vigía: la clave va comentada y `monitoreo_activo: true` se queda.** La plantilla existe para
   encender Kuma en el vigía (`tests/vigia.bats:28` lo fija y `docs/vigia.md` es el runbook de ese encendido); ponerla
   en `false` obligaría a editar dos líneas en vez de una y escondería el paso. Con la clave comentada y la instrucción
   explícita (verificar `monitoreo_digest` con `docker buildx imagetools inspect` y recién entonces descomentar), el
   repo nunca da por verificado un digest que nadie comprobó y la copia falla en validar **con el motivo**, que es lo
   que pidió la revisión. Un test pasa la copia por `validar.yml`: falla sin descomentar y pasa al descomentar.

## Límites del constructor

Iguales a r4 (cabecera y «Límites del constructor» de `observabilidad-encender-r4/plan.md`): nada de contenedores ni
procesos ajenos; no leer `.env`, sops descifrado, `~/.ssh`, tokens ni entorno ajeno; `verificacion.txt`, `base.txt`, el
plan y `~/.claude/skills/**` no se tocan a mano; `bats` de `/usr/bin/bats`, Python solo como `python3 -I`/`python3 -`
con la biblioteca del sistema; nada de instalar paquetes; sin `pkill`/`killall`; heredocs con `<<'EOF'`; nunca subir
`CARGA_MAX_*`. Ningún test llama a curl, openssl ni al DNS reales (r5 agrega el stub del resolver justamente para eso).
Si una tarea exige saltarse algo de esto: `bloqueo.md` y PARA (lo hace el guion).

## Tarea 1: el chequeo externo solo contacta destinos públicos, resueltos una vez y fijados (SSRF)

Archivos: `scripts/chequeo-externo.sh`, `tests/chequeo-externo.bats`, `tests/stubs/chequeo-getent` (nuevo, 0755). Un
commit. El texto exacto de cada cambio está en los dos bloques `tarea=1` del guion; aquí, qué hace cada uno.

**Tests primero (bloque A).**
- `setup` (`tests/chequeo-externo.bats:15-31`): `GETENT_BIN="$S/chequeo-getent"`, `STUB_DNS_TABLA`, `STUB_DNS_LOG`;
  cabecera del archivo: el resolver también se simula.
- «configuracion invalida…» (`:185`): dos filas nuevas en `CASOS`, `https://hefesto-studio.cl:8443/up` y
  `https://hefesto-studio.cl:22/` → `puerto_invalido`.
- Cuatro tests nuevos «SSRF: …» tras el test del veto (`:220-229`):
  1. «SSRF: un host que resuelve a una direccion no publica sale con 2, lo dice y no contacta ningun objetivo»:
     objetivos `portal` (público) + `interno` (que resuelve a cada una de 127.0.0.1, 10.0.0.5, 172.16.4.4, 192.168.1.10,
     169.254.169.254, 100.64.0.1, 100.100.100.100, 0.0.0.0, 224.0.0.1, ::1, fc00::1, fd7a:115c:a1e0::1, fe80::1,
     ::ffff:127.0.0.1, ::ffff:10.0.0.5 y la mezcla «104.16.1.1 10.0.0.5»): salida 2, `destino_no_publico interno
     host=interno.hefesto-studio.cl`, `STUB_LOG` vacío (ni curl ni openssl: cero conexiones, tampoco a `portal`) y el
     resolver consultado (`STUB_DNS_LOG`).
  2. «SSRF: localhost o una IP interna escrita en la URL salen con 2 sin contactar nada»: `https://localhost/up`,
     `https://127.0.0.1/up`, `https://10.77.0.1/`.
  3. «SSRF: HTTP y TLS usan la direccion ya resuelta (curl --resolve, openssl -connect), IPv4 primero e IPv6 entre
     corchetes»: con `2606:4700::6810:1 104.16.1.1` el argv de curl trae `"--resolve", "hefesto-studio.cl:443:104.16.1.1"`
     justo antes de la URL (`:443` explícito vale) y openssl `s_client -connect 104.16.1.1:443 -servername
     hefesto-studio.cl`; con solo IPv6, `hefesto-studio.cl:443:[2606:4700::6810:1]` y `-connect [2606:4700::6810:1]:443`.
  4. «SSRF: un host que no resuelve no se contacta; es FALLO dns_sin_respuesta, avisa tras dos pasadas y sale 0».
- Stub `tests/stubs/chequeo-getent`: solo `ahosts <host>`, salida con la forma de glibc (tres líneas por dirección);
  fila `<host> <dir> [<dir>…]` de `STUB_DNS_TABLA` (`-` = no resuelve, sale 2); sin fila, una IPv4 literal se devuelve
  tal cual y cualquier otro host da `1.1.1.1` (pública: los 35 tests existentes siguen sin DNS real). Registra en
  `STUB_DNS_LOG`, nunca en `STUB_LOG` (que es el que cuenta conexiones).

**Rojo** (código de antes): fallan los 5 tests filtrados. Ensayo del arquitecto (4-dic, worktree descartable en
`52221b1`): `not ok 1 configuracion invalida…` («no salió con 2: portal https://hefesto-studio.cl:8443/up 200 sitio»),
`not ok 2 SSRF: un host que resuelve…` («no salió con 2: 127.0.0.1»), `not ok 3 SSRF: localhost…` («no salió con 2:
https://localhost/up»), `not ok 4 SSRF: HTTP y TLS…` (argv sin `--resolve`) y `not ok 5 SSRF: un host que no
resuelve…` (sin `chequeo.log`: el script contactó y todo dio 200).

**Cambio (bloque B), `scripts/chequeo-externo.sh`:**
- Cabecera: párrafo «Destinos (SSRF)» con la regla. `GETENT="${GETENT_BIN:-getent}"` tras `OPENSSL` (`:29`).
- `cargar_objetivos`: antes de la regex de `:68`, `puerto_invalido (solo 443)` si la URL trae otro puerto; la regex
  pasa a `(:443)?`; cada objetivo guarda `O_HOST` (sin esquema, ruta ni puerto).
- Funciones nuevas antes de `cargar_objetivos` (`:79`): `publicas` (clasificador, Decisión 3), `resolver_objetivos`
  (Decisión 1: `getent ahosts | awk '!visto[$1]++'`, salida 2 `destino_no_publico`/`destino_ilegible`, `O_IP` con la
  primera IPv4 o la primera) y `con_corchetes`. Se llama `resolver_objetivos` justo después de `cargar_objetivos`,
  antes de `mkdir` y de cualquier conexión.
- `http()` (`:135-142`): recibe `<host> <ip>` y pasa `--resolve "<host>:443:<ip>"` en las dos llamadas a curl.
- `tls()` (`:156-161`): recibe `<host> <ip>`; `-connect "<ip>:443" -servername "<host>"` (mismo mensaje
  `tls_sin_conexion host=<host>`, que fija `:154` del test).
- Bucle final (`:221-224`): sin `O_IP`, `registrar <nombre> 0 "dns_sin_respuesta host=<host>"` y lo mismo para
  `tls_<nombre>`, sin contactar; si no, `http`/`tls` con host e IP.

**Verde** (ensayo: 5/5, archivo entero 39/39, shellcheck sin avisos).

```bash
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 1 --rojo '~/bin/carga-segura observabilidad-encender-r5-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^SSRF: |^configuracion invalida" tests/chequeo-externo.bats'
# not ok esperados: «configuracion invalida: …» y los cuatro «SSRF: …»
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 1 '~/bin/carga-segura observabilidad-encender-r5-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^SSRF: |^configuracion invalida" tests/chequeo-externo.bats'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 1 '~/bin/carga-segura observabilidad-encender-r5-t1b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/chequeo-externo.bats'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 1 '~/bin/carga-segura observabilidad-encender-r5-t1c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH shellcheck scripts/chequeo-externo.sh tests/stubs/chequeo-getent'
```

Commit (tras `git add -- tests/stubs/chequeo-getent`):
`git -c core.fsmonitor=false commit --only -m "chequeo-externo: resuelve cada objetivo antes de contactarlo, rechaza destinos no públicos y puertos distintos de 443 y fija la dirección en curl y openssl, porque la revisión de r4 encontró SSRF desde el Xeon" -- scripts/chequeo-externo.sh tests/chequeo-externo.bats tests/stubs/chequeo-getent`.

## Tarea 2: la plantilla del vigía trae el digest de Kuma verificado comentado, con su instrucción

Archivos: `docs/plantillas/vigia/vars.yml.ejemplo`, `docs/vigia.md`, `tests/vigia.bats`. Un commit. Texto exacto en
los dos bloques `tarea=2` del guion.

**Test primero (bloque A)**, nuevo en `tests/vigia.bats` tras `:34-38`: «ejemplo de vars: el digest de Kuma verificado
va comentado con su instruccion y la copia solo pasa validar al descomentarlo». Comprueba: la plantilla trae la línea
exacta `# monitoreo_digest_verificado: true` y ninguna sin comentar; nombra `docker buildx imagetools inspect`;
`docs/vigia.md` nombra `monitoreo_digest_verificado`. Luego copia la plantilla como la dejaría César (dominio
`estado.ejemplo.net` en lugar de `<dominio-estado>`, digest de Caddy de prueba por `-e`) y la pasa por
`roles/monitoreo/tasks/validar.yml` con `ansible-playbook tests/render/tareas.yml` (como `tests/monitoreo-listo.bats:75-86`):
sin descomentar falla nombrando `monitoreo_digest_verificado`; descomentada pasa.

**Rojo** (plantilla de antes): ensayo 4-dic, `not ok 1 ejemplo de vars: el digest de Kuma verificado va comentado…`
en `grep -qx '# monitoreo_digest_verificado: true'`.

**Cambio (bloque B):** tras `monitoreo_activo: true` (`vars.yml.ejemplo:6`), tres líneas de instrucción (el rol lo
rechaza; comprobar `monitoreo_digest` con `docker buildx imagetools inspect`, README «Comprobar el digest»; recién
entonces descomentar; sin descomentar `make vigia-apply` falla al validar) y `# monitoreo_digest_verificado: true`. En
`docs/vigia.md:49`, el paso 4 dice que esa línea va comentada y se descomenta solo tras comprobar el digest de Kuma.
Sin palabras que `tests/vigia.bats:31` veta (`token|password|secret|…`); todas las líneas ≤ 120 (yamllint).

**Verde** (ensayo: 1/1, `tests/vigia.bats` entero 11/11, yamllint sin errores).

```bash
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 2 --rojo '~/bin/carga-segura observabilidad-encender-r5-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^ejemplo de vars: el digest de Kuma" tests/vigia.bats'
# not ok esperado: «ejemplo de vars: el digest de Kuma verificado va comentado …»
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 2 '~/bin/carga-segura observabilidad-encender-r5-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^ejemplo de vars: el digest de Kuma" tests/vigia.bats'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 2 '~/bin/carga-segura observabilidad-encender-r5-t2b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/vigia.bats'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 2 '~/bin/carga-segura observabilidad-encender-r5-t2c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s docs/plantillas/vigia/vars.yml.ejemplo'
```

Commit:
`git -c core.fsmonitor=false commit --only -m "vigía: la plantilla trae monitoreo_digest_verificado comentado con la instrucción de verificar el digest de Kuma, porque una copia con monitoreo_activo fallaba en validar sin decir qué hacer" -- docs/plantillas/vigia/vars.yml.ejemplo docs/vigia.md tests/vigia.bats`.

## Verificación final

Alcance, acotado a los 2 commits de r5; árbol limpio; evidencia local de los merges (Vaultwarden fuera del README,
`.PHONY` unido y las cinco recetas de los merges resueltas por `make -n` sin avisos):

```bash
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 final '! git log --name-only --format= 52221b1..HEAD | grep -E "secretos\.sops\.yaml|(^|/)\.env($|\.)|\.env$|\.agekey$|\.pem$|\.key$|\.psk$|CARGA[_]MAX" && ! git log -p --format= 52221b1..HEAD -- . ":!.superpowers" | grep -E "^\+.*CARGA[_]MAX"'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 final 'test -z "$(git status --short -- . ":!.superpowers")"'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 final '~/bin/carga-segura observabilidad-encender-r5-merges -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "ningun texto vigente del repo menciona Vaultwarden|^make monitoreo-listo usa el script" tests/recuperacion-llaves.bats tests/monitoreo-listo.bats'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 final 'test -z "$(make -n registro-tls-ca registro-tls-emitir registro-tls-revisar recuperacion-listo monitoreo-listo 2>&1 > /dev/null)" && grep -qxE "[[:space:]]+islas-validar isla-operar recuperacion-listo vigia-apply monitoreo-listo registro-tls-ca registro-tls-emitir registro-tls-revisar" Makefile'
```

Después, los dos escáneres (ensayo 4-dic sobre el árbol con los cambios: los dos salen 0; `red-team-fuzzer`
0 ALTO/0 MEDIO en 217 archivos; `universal-pattern-detector` 0 ALTO/0 MEDIO y 1 BAJO preexistente en
`scripts/hefesto-esquema.py:119`, ajeno a r5; solo mira `.php/.ts/.js/.py` fuera de `tests/`, así que su 0 no cubre
el bash de este diff):

```
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 final 'red-team-fuzzer .'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 final 'universal-pattern-detector --with-semgrep .'
```

Cierre local (lo hace el guion, sin registrar): árbol limpio fuera de `.superpowers`, `git rev-list --count
52221b1..HEAD` = **2** (exactamente dos commits nuevos), `HEAD~2` = `52221b1`, `git diff --name-only 52221b1 HEAD` =
`docs/plantillas/vigia/vars.yml.ejemplo docs/vigia.md scripts/chequeo-externo.sh tests/chequeo-externo.bats
tests/stubs/chequeo-getent tests/vigia.bats`, el stub con modo `100755` en el índice y sin merge en curso.

**Final remoto (solo el arquitecto, tras empujar la rama; el constructor nunca lo registra):**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 final 'P=84 && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Exige `headRefOid` = HEAD y los tres jobs por nombre exacto en `pass` (como r4). Es la evidencia de la suite completa
(incluido `tests/tenants-host.bats:127`, que en local no corre por `visudo-rs`), de ansible-lint y de shellcheck de
todo el repo sobre el HEAD con los merges.

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-observabilidad observabilidad-encender-r5`
sobre el plan sellado: cada bloque `shell` corre con `bash -euo pipefail` en el worktree (con `$S` y `$SLUG`
exportados); un fallo escribe `bloqueo.md` y PARA todo (reanudable con `--desde K`). Sin bloques `codigo`. Orden: paso
0, Tarea 1 (A: tests y stub, rojo; B: script, verdes, commit), Tarea 2 (igual), verificación final local, cierre.

- Un rojo que pasa hace salir 1 a `verificar.sh --rojo` y el guion PARA. Un rojo que falla sin mostrar todo lo
  esperado se anota en reporte.md y sigue.
- Reemplazos de texto idempotentes: si la cadena nueva ya está 1 vez, no se toca (se mira primero la nueva porque en
  varias inserciones la nueva contiene a la vieja); si no, la vieja debe estar exactamente 1 vez.
- Toda cadena `a && b` termina en `|| exit 1` o va en un `if`; cada bloque de tarea lleva `# no reanudable: …` con lo
  que hay que comprobar a mano antes de `--desde`.

```guion tarea=0 fase=shell
R=".superpowers/minimax/$SLUG/reporte.md"
/home/cesar/Dev/scripts/sesion estado .
git status
git log --oneline -3
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "${BASH_MAX_TIMEOUT_MS:-0}" -ge 3600000
test "$(git rev-parse HEAD)" = 52221b1fff6dbdf597d3506ae380a816000be180
test "$(git rev-parse HEAD^1)" = 8d969a706ef1f36585a0467d5a22ba8df30eaa2f
test "$(git rev-parse HEAD^2)" = f14f80544923f2b4f36d842d0e005dbeca7acf5d
git merge-base --is-ancestor 65f0bbe44b0012ffdaa4134deba36e7ff441ad5c HEAD
if git rev-parse -q --verify MERGE_HEAD > /dev/null; then echo "merge en curso: PROHIBIDO en r5" >&2; exit 1; fi
test -z "$(git status --short)"
printf '# reporte r5 (opción B)\nansible: %s\n' "$(env PATH=$HOME/.local/bin:/usr/bin:$PATH ansible-playbook --version | sed -n 1p)" >> "$R"
```

```guion tarea=1 fase=shell
# no reanudable: si se cortó, antes de `--desde` comprobar que `git status --porcelain --untracked-files=all` es a lo
# sumo ` M tests/chequeo-externo.bats` y `?? tests/stubs/chequeo-getent` (el bloque es idempotente; reanudar repite el rojo)
R=".superpowers/minimax/$SLUG/reporte.md"; V=".superpowers/minimax/$SLUG/verificacion.txt"
ultimo_bloque() { awk '/^### VERIFICAR inicio /{n=0} {l[++n]=$0} END{for(i=1;i<=n;i++) print l[i]}' "$V"; }
printf '\n## Tarea 1 (r5, opción B)\n' >> "$R"
test "$(git rev-list --count 52221b1..HEAD)" = 0
test -z "$(git status --short -- . ':!tests/chequeo-externo.bats' ':!tests/stubs/chequeo-getent')"
python3 - <<'PY'
import sys
cambios = [
    ('tests/chequeo-externo.bats',
     r'''# curl, openssl y notify-send simulados; argv del stub de curl leído con separador NUL.
''',
     r'''# curl, openssl, notify-send y el resolver (getent) simulados; argv del stub de curl leído con separador NUL.
'''),
    ('tests/chequeo-externo.bats',
     r'''  export NOTIFY_SEND_BIN="$S/chequeo-notify-send"
''',
     r'''  export NOTIFY_SEND_BIN="$S/chequeo-notify-send"
  # Resolver simulado: ningún test consulta DNS real (tests/stubs/chequeo-getent; sin fila responde 1.1.1.1).
  export GETENT_BIN="$S/chequeo-getent"
  export STUB_DNS_TABLA="$BATS_TEST_TMPDIR/dns"
  export STUB_DNS_LOG="$BATS_TEST_TMPDIR/dns.log"
  : > "$STUB_DNS_TABLA"
'''),
    ('tests/chequeo-externo.bats',
     r'''portal https://hefesto-studio.cl/up 200 sitio a;b|palabra_invalida
CASOS
''',
     r'''portal https://hefesto-studio.cl/up 200 sitio a;b|palabra_invalida
portal https://hefesto-studio.cl:8443/up 200 sitio|puerto_invalido
portal https://hefesto-studio.cl:22/ 200 sitio|puerto_invalido
CASOS
'''),
    ('tests/chequeo-externo.bats',
     r'''    [[ $output == *vetado_kraftdo* ]]
    [ ! -s "$STUB_LOG" ]
  done
}
''',
     r'''    [[ $output == *vetado_kraftdo* ]]
    [ ! -s "$STUB_LOG" ]
  done
}

# --- SSRF (revisión de r4): solo destinos públicos, resueltos antes de contactar nada y fijados en curl y openssl ---
@test "SSRF: un host que resuelve a una direccion no publica sale con 2, lo dice y no contacta ningun objetivo" {
  local d
  while IFS= read -r d; do
    printf 'interno.hefesto-studio.cl %s\n' "$d" > "$STUB_DNS_TABLA"
    printf '%s\n%s\n' "portal $P 200 sitio" "interno https://interno.hefesto-studio.cl/up 200 islas" > "$CHEQUEO_OBJETIVOS"
    : > "$STUB_LOG"
    : > "$STUB_DNS_LOG"
    run "$C"
    [ "$status" -eq 2 ] || { echo "no salió con 2: $d"; return 1; }
    [[ $output == *"destino_no_publico interno host=interno.hefesto-studio.cl"* ]] || { echo "sin motivo ($d): $output"; return 1; }
    [ ! -s "$STUB_LOG" ] || { echo "contactó algo con $d:"; cat "$STUB_LOG"; return 1; }
    grep -q 'ahosts interno.hefesto-studio.cl' "$STUB_DNS_LOG" || { echo "no consultó el resolver: $d"; return 1; }
  done <<'DIRECCIONES'
127.0.0.1
10.0.0.5
172.16.4.4
192.168.1.10
169.254.169.254
100.64.0.1
100.100.100.100
0.0.0.0
224.0.0.1
::1
fc00::1
fd7a:115c:a1e0::1
fe80::1
::ffff:127.0.0.1
::ffff:10.0.0.5
104.16.1.1 10.0.0.5
DIRECCIONES
}

@test "SSRF: localhost o una IP interna escrita en la URL salen con 2 sin contactar nada" {
  local u
  printf 'localhost 127.0.0.1 ::1\n' > "$STUB_DNS_TABLA"
  for u in https://localhost/up https://127.0.0.1/up https://10.77.0.1/; do
    printf '%s\n' "interno $u 200 islas" > "$CHEQUEO_OBJETIVOS"
    : > "$STUB_LOG"
    run "$C"
    [ "$status" -eq 2 ] || { echo "no salió con 2: $u"; return 1; }
    [[ $output == *destino_no_publico* ]] || { echo "sin motivo ($u): $output"; return 1; }
    [ ! -s "$STUB_LOG" ] || { echo "contactó algo con $u:"; cat "$STUB_LOG"; return 1; }
  done
}

@test "SSRF: HTTP y TLS usan la direccion ya resuelta (curl --resolve, openssl -connect), IPv4 primero e IPv6 entre corchetes" {
  printf '%s\n' "portal https://hefesto-studio.cl:443/up 200 sitio" > "$CHEQUEO_OBJETIVOS"
  printf 'hefesto-studio.cl 2606:4700::6810:1 104.16.1.1\n' > "$STUB_DNS_TABLA"
  run "$C"
  [ "$status" -eq 0 ]
  run argv_curl
  [[ $output == *'"--resolve", "hefesto-studio.cl:443:104.16.1.1", "https://hefesto-studio.cl:443/up"'* ]] || { echo "$output"; return 1; }
  grep -q '^openssl s_client -connect 104.16.1.1:443 -servername hefesto-studio.cl$' "$STUB_LOG"
  printf 'hefesto-studio.cl 2606:4700::6810:1\n' > "$STUB_DNS_TABLA"
  : > "$STUB_LOG"
  rm -rf "$STUB_ARGV_DIR"
  run "$C"
  [ "$status" -eq 0 ]
  run argv_curl
  [[ $output == *'"--resolve", "hefesto-studio.cl:443:[2606:4700::6810:1]"'* ]] || { echo "$output"; return 1; }
  grep -q '^openssl s_client -connect \[2606:4700::6810:1\]:443 -servername hefesto-studio.cl$' "$STUB_LOG"
}

@test "SSRF: un host que no resuelve no se contacta; es FALLO dns_sin_respuesta, avisa tras dos pasadas y sale 0" {
  printf '%s\n' "portal $P 200 sitio" > "$CHEQUEO_OBJETIVOS"
  printf 'hefesto-studio.cl -\n' > "$STUB_DNS_TABLA"
  run "$C"
  [ "$status" -eq 0 ]
  "$C"
  grep -q 'FALLO portal n=1 dns_sin_respuesta host=hefesto-studio.cl' "$CHEQUEO_LOG"
  grep -q 'CAIDO portal' "$CHEQUEO_LOG"
  grep -q 'CAIDO tls_portal' "$CHEQUEO_LOG"
  run ! grep -qE "^curl .*$P|^openssl s_client" "$STUB_LOG"
}
'''),
]
for ruta, vieja, nueva in cambios:
    t = open(ruta, encoding='utf-8').read()
    nv, nn = t.count(vieja), t.count(nueva)
    if nn == 1:
        continue  # ya aplicado (la cadena nueva puede contener a la vieja: por eso se mira primero la nueva)
    if nv != 1 or nn != 0:
        sys.exit(f'{ruta}: se esperaba la cadena vieja 1 vez (hay {nv}) o ya la nueva 1 vez (hay {nn})')
    open(ruta, 'w', encoding='utf-8').write(t.replace(vieja, nueva))
PY
cat > tests/stubs/chequeo-getent <<'EOF'
#!/usr/bin/env bash
# getent simulado para tests/chequeo-externo.bats: solo `ahosts <host>`, con la forma de glibc (tres líneas por
# dirección). Deja "ahosts <host>" en STUB_DNS_LOG si está definido (NUNCA en STUB_LOG, que cuenta las conexiones).
# Respuestas: la fila "<host> <dirección> [<dirección>…]" de STUB_DNS_TABLA (la última gana; "-" = no resuelve y sale 2
# como getent); sin fila, una IPv4 literal se devuelve tal cual y cualquier otro host resuelve a 1.1.1.1 (pública).
set -u
[[ ${1:-} == ahosts && $# -eq 2 ]] || exit 1
host=$2
if [[ -n ${STUB_DNS_LOG:-} ]]; then echo "ahosts $host" >> "$STUB_DNS_LOG"; fi
dirs=""
if [[ -n ${STUB_DNS_TABLA:-} && -r ${STUB_DNS_TABLA:-} ]]; then
  while read -r h resto; do
    if [[ $h == "$host" ]]; then dirs=$resto; fi
  done < "$STUB_DNS_TABLA"
fi
if [[ -z $dirs ]]; then
  if [[ $host =~ ^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$ ]]; then dirs=$host; else dirs=1.1.1.1; fi
fi
if [[ $dirs == - ]]; then exit 2; fi
for d in $dirs; do
  printf '%-15s STREAM %s\n%-15s DGRAM  \n%-15s RAW    \n' "$d" "$host" "$d" "$d"
done
EOF
chmod 0755 tests/stubs/chequeo-getent
test "$(git status --porcelain --untracked-files=all | LC_ALL=C sort | tr '\n' '|')" = " M tests/chequeo-externo.bats|?? tests/stubs/chequeo-getent|"
git diff -- tests/chequeo-externo.bats >> "$R"
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 1 --rojo '~/bin/carga-segura observabilidad-encender-r5-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^SSRF: |^configuracion invalida" tests/chequeo-externo.bats'
b=$(ultimo_bloque)
printf '%s\n' "$b" | { grep -E '^(not ok |# no salió)' || test $? = 1; } >> "$R"
if [[ $b != *"not ok 1 configuracion invalida"* || $b != *"not ok 2 SSRF: un host que resuelve"* || $b != *"not ok 3 SSRF: localhost"* || $b != *"not ok 4 SSRF: HTTP y TLS"* || $b != *"not ok 5 SSRF: un host que no resuelve"* ]]; then
  echo "Tarea 1: el rojo no muestra todo lo esperado (ver verificacion.txt); queda a juicio de la revisión" >> "$R"
fi
```

```guion tarea=1 fase=shell
# no reanudable: si se cortó antes del commit, comprobar a mano que el estado es solo los 3 archivos de la tarea
# (el cambio es idempotente); si el commit ya existe (rev-list = 1), reanudar desde el bloque siguiente
R=".superpowers/minimax/$SLUG/reporte.md"
test "$(git rev-list --count 52221b1..HEAD)" = 0
python3 - <<'PY'
import sys
cambios = [
    ('scripts/chequeo-externo.sh',
     r'''# Un objetivo que nombre al cliente que salió de Contabo (el nombre vetado) hace salir con 2: no se vigila lo que ya no es nuestro.
''',
     r'''# Un objetivo que nombre al cliente que salió de Contabo (el nombre vetado) hace salir con 2: no se vigila lo que ya no es nuestro.
# Destinos (SSRF): solo https al puerto 443. ANTES de contactar nada se resuelve cada host (GETENT_BIN, por omisión
# `getent ahosts`); si alguna de sus direcciones no es pública (loopback, RFC1918, enlace local, CGNAT/Tailscale
# 100.64.0.0/10, fc00::/7, fe80::/10, ::ffff: mapeada, 0.0.0.0, multicast…) sale con 2 sin conectar a ningún objetivo.
# curl (--resolve) y openssl (-connect <ip>) usan la dirección ya comprobada: el DNS no puede cambiarla entre la
# comprobación y el uso. Un host que no resuelve es un FALLO dns_sin_respuesta de ese objetivo (se avisa), no config.
'''),
    ('scripts/chequeo-externo.sh',
     r'''OPENSSL="${OPENSSL_BIN:-openssl}"
''',
     r'''OPENSSL="${OPENSSL_BIN:-openssl}"
GETENT="${GETENT_BIN:-getent}"
'''),
    ('scripts/chequeo-externo.sh',
     r'''  local linea nombre url codigo componente palabra extra nombres=" "
  O_NOMBRE=() O_URL=() O_CODIGO=() O_PALABRA=() O_COMPONENTE=()
''',
     r'''  local linea nombre url codigo componente palabra extra host nombres=" "
  O_NOMBRE=() O_URL=() O_CODIGO=() O_PALABRA=() O_COMPONENTE=() O_HOST=()
'''),
    ('scripts/chequeo-externo.sh',
     r'''    [[ $url =~ ^https://[A-Za-z0-9.-]+(:[0-9]+)?(/[A-Za-z0-9._~/-]*)?$ ]] || { echo "chequeo-externo: objetivos url_invalida" >&2; exit 2; }
''',
     r'''    # Solo el puerto 443 (los objetivos son https públicos): cualquier otro puerto es configuración inválida.
    if [[ $url =~ ^https://[^/]*:([0-9]*)(/|$) ]] && [[ ${BASH_REMATCH[1]} != 443 ]]; then
      echo "chequeo-externo: objetivos puerto_invalido (solo 443)" >&2; exit 2
    fi
    [[ $url =~ ^https://[A-Za-z0-9.-]+(:443)?(/[A-Za-z0-9._~/-]*)?$ ]] || { echo "chequeo-externo: objetivos url_invalida" >&2; exit 2; }
'''),
    ('scripts/chequeo-externo.sh',
     r'''    nombres+="$nombre "
    O_NOMBRE+=("$nombre") O_URL+=("$url") O_CODIGO+=("$codigo") O_PALABRA+=("$palabra") O_COMPONENTE+=("$componente")
''',
     r'''    nombres+="$nombre "
    host=${url#https://}
    host=${host%%/*}
    host=${host%%:*}
    O_NOMBRE+=("$nombre") O_URL+=("$url") O_CODIGO+=("$codigo") O_PALABRA+=("$palabra") O_COMPONENTE+=("$componente")
    O_HOST+=("$host")
'''),
    ('scripts/chequeo-externo.sh',
     r'''cargar_objetivos
mkdir -p "$ESTADO" "$(dirname "$LOG")"
''',
     r'''# publicas: lee direcciones IP (separadas por blancos) y sale 0 si TODAS son públicas; 1 si alguna no lo es
# (loopback, RFC1918, enlace local, CGNAT/Tailscale 100.64.0.0/10, fc00::/7, fe80::/10, sin especificar, multicast o
# reservada, también la IPv4 dentro de ::ffff:, 6to4 o NAT64) y 2 si una no se puede leer.
publicas() {
  python3 -I -c '
import ipaddress, sys
nat64 = ipaddress.ip_network("64:ff9b::/96")
for s in sys.stdin.read().split():
    try:
        ip = ipaddress.ip_address(s.split("%")[0])
    except ValueError:
        sys.exit(2)
    vistas = [ip]
    if ip.version == 6:
        vistas += [v for v in (ip.ipv4_mapped, ip.sixtofour) if v is not None]
        if ip in nat64:
            vistas.append(ipaddress.IPv4Address(int(ip) & 0xFFFFFFFF))
    for v in vistas:
        if not v.is_global or v.is_multicast or v.is_reserved or v.is_unspecified:
            sys.exit(1)
'
}

# resolver_objetivos: ANTES de contactar ningún objetivo, resuelve cada host y exige que TODAS sus direcciones sean
# públicas; si una no lo es, sale con 2 sin conectar a nada. O_IP queda con la dirección que usan curl (--resolve) y
# openssl (-connect): la primera IPv4 o, si no hay, la primera. Un host que no resuelve deja O_IP vacía.
resolver_objetivos() {
  local i dirs rc
  O_IP=()
  for i in "${!O_NOMBRE[@]}"; do
    O_IP[i]=""
    dirs=$("$GETENT" ahosts "${O_HOST[$i]}" 2> /dev/null | awk '!visto[$1]++ {print $1}')
    [[ -n $dirs ]] || continue
    printf '%s\n' "$dirs" | publicas
    rc=$?
    if ((rc == 1)); then
      echo "chequeo-externo: objetivos destino_no_publico ${O_NOMBRE[$i]} host=${O_HOST[$i]}" >&2; exit 2
    elif ((rc != 0)); then
      echo "chequeo-externo: objetivos destino_ilegible ${O_NOMBRE[$i]} host=${O_HOST[$i]}" >&2; exit 2
    fi
    O_IP[i]=$(printf '%s\n' "$dirs" | awk 'index($0, ":") == 0 {print; exit}')
    [[ -n ${O_IP[i]} ]] || O_IP[i]=${dirs%%$'\n'*}
  done
}

# con_corchetes <ip>: una IPv6 va entre corchetes (así la piden curl --resolve y openssl -connect).
con_corchetes() { if [[ $1 == *:* ]]; then printf '[%s]' "$1"; else printf '%s' "$1"; fi; }

cargar_objetivos
resolver_objetivos
mkdir -p "$ESTADO" "$(dirname "$LOG")"
'''),
    ('scripts/chequeo-externo.sh',
     r'''http() { # http <nombre> <url> <código esperado> [palabra]
  local code detalle cuerpo=""
  if [[ -n ${4:-} ]]; then
    cuerpo=$(mktemp "$ESTADO/.cuerpo.XXXXXX")
    code=$("$CURL" -sS -m 15 -o "$cuerpo" -w '%{http_code}' "$2" 2> /dev/null) || code=000
  else
    code=$("$CURL" -sS -m 15 -o /dev/null -w '%{http_code}' "$2" 2> /dev/null) || code=000
  fi
''',
     r'''http() { # http <nombre> <url> <código esperado> <palabra o vacío> <host> <dirección resuelta>
  local code detalle cuerpo="" fijo
  # La conexión va a la dirección ya comprobada por resolver_objetivos, nunca a otra que el DNS dé después.
  fijo="$5:443:$(con_corchetes "$6")"
  if [[ -n ${4:-} ]]; then
    cuerpo=$(mktemp "$ESTADO/.cuerpo.XXXXXX")
    code=$("$CURL" -sS -m 15 -o "$cuerpo" -w '%{http_code}' --resolve "$fijo" "$2" 2> /dev/null) || code=000
  else
    code=$("$CURL" -sS -m 15 -o /dev/null -w '%{http_code}' --resolve "$fijo" "$2" 2> /dev/null) || code=000
  fi
'''),
    ('scripts/chequeo-externo.sh',
     r'''tls() { # tls <nombre> <url>
  local host cert
  host=${2#https://}
  host=${host%%/*}
  host=${host%%:*}
  if ! cert=$("$OPENSSL" s_client -connect "$host:443" -servername "$host" < /dev/null 2> /dev/null); then
''',
     r'''tls() { # tls <nombre> <host> <dirección resuelta>
  local host=$2 cert
  if ! cert=$("$OPENSSL" s_client -connect "$(con_corchetes "$3"):443" -servername "$host" < /dev/null 2> /dev/null); then
'''),
    ('scripts/chequeo-externo.sh',
     r'''for i in "${!O_NOMBRE[@]}"; do
  http "${O_NOMBRE[$i]}" "${O_URL[$i]}" "${O_CODIGO[$i]}" "${O_PALABRA[$i]}"
  tls "tls_${O_NOMBRE[$i]}" "${O_URL[$i]}"
done
''',
     r'''for i in "${!O_NOMBRE[@]}"; do
  if [[ -z ${O_IP[$i]} ]]; then
    registrar "${O_NOMBRE[$i]}" 0 "dns_sin_respuesta host=${O_HOST[$i]}"
    registrar "tls_${O_NOMBRE[$i]}" 0 "dns_sin_respuesta host=${O_HOST[$i]}"
    continue
  fi
  http "${O_NOMBRE[$i]}" "${O_URL[$i]}" "${O_CODIGO[$i]}" "${O_PALABRA[$i]}" "${O_HOST[$i]}" "${O_IP[$i]}"
  tls "tls_${O_NOMBRE[$i]}" "${O_HOST[$i]}" "${O_IP[$i]}"
done
'''),
]
for ruta, vieja, nueva in cambios:
    t = open(ruta, encoding='utf-8').read()
    nv, nn = t.count(vieja), t.count(nueva)
    if nn == 1:
        continue  # ya aplicado (la cadena nueva puede contener a la vieja: por eso se mira primero la nueva)
    if nv != 1 or nn != 0:
        sys.exit(f'{ruta}: se esperaba la cadena vieja 1 vez (hay {nv}) o ya la nueva 1 vez (hay {nn})')
    open(ruta, 'w', encoding='utf-8').write(t.replace(vieja, nueva))
PY
test "$(git status --porcelain --untracked-files=all | LC_ALL=C sort | tr '\n' '|')" = " M scripts/chequeo-externo.sh| M tests/chequeo-externo.bats|?? tests/stubs/chequeo-getent|"
git diff -- scripts/chequeo-externo.sh >> "$R"
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 1 '~/bin/carga-segura observabilidad-encender-r5-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^SSRF: |^configuracion invalida" tests/chequeo-externo.bats'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 1 '~/bin/carga-segura observabilidad-encender-r5-t1b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/chequeo-externo.bats'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 1 '~/bin/carga-segura observabilidad-encender-r5-t1c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH shellcheck scripts/chequeo-externo.sh tests/stubs/chequeo-getent'
test "$(git status --porcelain --untracked-files=all | LC_ALL=C sort | tr '\n' '|')" = " M scripts/chequeo-externo.sh| M tests/chequeo-externo.bats|?? tests/stubs/chequeo-getent|"
git add -- tests/stubs/chequeo-getent
git -c core.fsmonitor=false commit --only -m "chequeo-externo: resuelve cada objetivo antes de contactarlo, rechaza destinos no públicos y puertos distintos de 443 y fija la dirección en curl y openssl, porque la revisión de r4 encontró SSRF desde el Xeon" -- scripts/chequeo-externo.sh tests/chequeo-externo.bats tests/stubs/chequeo-getent
test -z "$(git status --short)"
test "$(git rev-list --count 52221b1..HEAD)" = 1
test "$(git ls-files -s tests/stubs/chequeo-getent | cut -c1-6)" = 100755
```

```guion tarea=2 fase=shell
# no reanudable: si se cortó, comprobar que `git status --short` es a lo sumo ` M tests/vigia.bats` (idempotente; reanudar repite el rojo)
R=".superpowers/minimax/$SLUG/reporte.md"; V=".superpowers/minimax/$SLUG/verificacion.txt"
ultimo_bloque() { awk '/^### VERIFICAR inicio /{n=0} {l[++n]=$0} END{for(i=1;i<=n;i++) print l[i]}' "$V"; }
printf '\n## Tarea 2 (r5, opción B)\n' >> "$R"
test "$(git rev-list --count 52221b1..HEAD)" = 1
test -z "$(git status --short -- . ':!tests/vigia.bats')"
python3 - <<'PY'
import sys
cambios = [
    ('tests/vigia.bats',
     r'''  grep -qF '{port: 443, proto: tcp}' "$E"
}
''',
     r'''  grep -qF '{port: 443, proto: tcp}' "$E"
}

@test "ejemplo de vars: el digest de Kuma verificado va comentado con su instruccion y la copia solo pasa validar al descomentarlo" {
  local R="$RAIZ/roles/monitoreo" copia="$BATS_TEST_TMPDIR/vigia-vars.yml" caddy
  # Comentada, nunca activa: el repo no da por verificado un digest que nadie comprobó.
  grep -qx '# monitoreo_digest_verificado: true' "$E"
  run ! grep -qE '^monitoreo_digest_verificado:' "$E"
  grep -qF 'docker buildx imagetools inspect' "$E"
  grep -qF 'monitoreo_digest_verificado' "$D"
  # La copia como la deja César: dominio de estado y digest de Caddy reales (aquí, de prueba).
  caddy="sha256:$(printf 'a%.0s' {1..64})"
  sed 's/<dominio-estado>/estado.ejemplo.net/' "$E" > "$copia"
  run ansible-playbook "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/validar.yml" -e "@$R/defaults/main.yml" \
    -e "@$copia" -e wg_servidor_ip=10.79.1.1 -e "monitoreo_caddy_digest=$caddy" < /dev/null
  [ "$status" -ne 0 ]
  [[ $output == *monitoreo_digest_verificado* ]]
  sed -i 's/^# monitoreo_digest_verificado: true$/monitoreo_digest_verificado: true/' "$copia"
  run ansible-playbook "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/validar.yml" -e "@$R/defaults/main.yml" \
    -e "@$copia" -e wg_servidor_ip=10.79.1.1 -e "monitoreo_caddy_digest=$caddy" < /dev/null
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}
'''),
]
for ruta, vieja, nueva in cambios:
    t = open(ruta, encoding='utf-8').read()
    nv, nn = t.count(vieja), t.count(nueva)
    if nn == 1:
        continue  # ya aplicado (la cadena nueva puede contener a la vieja: por eso se mira primero la nueva)
    if nv != 1 or nn != 0:
        sys.exit(f'{ruta}: se esperaba la cadena vieja 1 vez (hay {nv}) o ya la nueva 1 vez (hay {nn})')
    open(ruta, 'w', encoding='utf-8').write(t.replace(vieja, nueva))
PY
test "$(git status --porcelain --untracked-files=all | LC_ALL=C sort | tr '\n' '|')" = " M tests/vigia.bats|"
git diff -- tests/vigia.bats >> "$R"
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 2 --rojo '~/bin/carga-segura observabilidad-encender-r5-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^ejemplo de vars: el digest de Kuma" tests/vigia.bats'
b=$(ultimo_bloque)
printf '%s\n' "$b" | { grep -E '^(not ok |#   `)' || test $? = 1; } >> "$R"
if [[ $b != *"not ok 1 ejemplo de vars: el digest de Kuma verificado va comentado"* || $b != *"# monitoreo_digest_verificado: true"* ]]; then
  echo "Tarea 2: el rojo no muestra todo lo esperado (ver verificacion.txt); queda a juicio de la revisión" >> "$R"
fi
```

```guion tarea=2 fase=shell
# no reanudable: si se cortó antes del commit, comprobar a mano que el estado es solo los 3 archivos de la tarea
# (idempotente); si el commit ya existe (rev-list = 2), reanudar desde el bloque siguiente
R=".superpowers/minimax/$SLUG/reporte.md"
test "$(git rev-list --count 52221b1..HEAD)" = 1
python3 - <<'PY'
import sys
cambios = [
    ('docs/plantillas/vigia/vars.yml.ejemplo',
     r'''# Kuma del vigía, panel solo por la VPN del vigía; la página de estado sale por Caddy en el dominio de abajo.
monitoreo_activo: true
''',
     r'''# Kuma del vigía, panel solo por la VPN del vigía; la página de estado sale por Caddy en el dominio de abajo.
monitoreo_activo: true
# El rol rechaza monitoreo_activo sin el digest de Kuma verificado (roles/monitoreo/tasks/validar.yml): comprobar
# monitoreo_digest (roles/monitoreo/defaults/main.yml) con `docker buildx imagetools inspect` (README, «Comprobar
# el digest») y recién entonces descomentar la línea de abajo. Sin descomentar, `make vigia-apply` falla al validar.
# monitoreo_digest_verificado: true
'''),
    ('docs/vigia.md',
     r'''   rol rechaza). El rol `monitoreo` exige Docker con el plugin compose ya instalado en el VPS.
''',
     r'''   rol rechaza). La plantilla trae `# monitoreo_digest_verificado: true` comentado: se descomenta solo después de
   comprobar también el digest de Kuma (README, «Comprobar el digest»); sin eso el rol se niega a encender Kuma.
   El rol `monitoreo` exige Docker con el plugin compose ya instalado en el VPS.
'''),
]
for ruta, vieja, nueva in cambios:
    t = open(ruta, encoding='utf-8').read()
    nv, nn = t.count(vieja), t.count(nueva)
    if nn == 1:
        continue  # ya aplicado (la cadena nueva puede contener a la vieja: por eso se mira primero la nueva)
    if nv != 1 or nn != 0:
        sys.exit(f'{ruta}: se esperaba la cadena vieja 1 vez (hay {nv}) o ya la nueva 1 vez (hay {nn})')
    open(ruta, 'w', encoding='utf-8').write(t.replace(vieja, nueva))
PY
test "$(git status --porcelain --untracked-files=all | LC_ALL=C sort | tr '\n' '|')" = " M docs/plantillas/vigia/vars.yml.ejemplo| M docs/vigia.md| M tests/vigia.bats|"
git diff -- docs/plantillas/vigia/vars.yml.ejemplo docs/vigia.md >> "$R"
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 2 '~/bin/carga-segura observabilidad-encender-r5-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^ejemplo de vars: el digest de Kuma" tests/vigia.bats'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 2 '~/bin/carga-segura observabilidad-encender-r5-t2b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/vigia.bats'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 2 '~/bin/carga-segura observabilidad-encender-r5-t2c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s docs/plantillas/vigia/vars.yml.ejemplo'
test "$(git status --porcelain --untracked-files=all | LC_ALL=C sort | tr '\n' '|')" = " M docs/plantillas/vigia/vars.yml.ejemplo| M docs/vigia.md| M tests/vigia.bats|"
git -c core.fsmonitor=false commit --only -m "vigía: la plantilla trae monitoreo_digest_verificado comentado con la instrucción de verificar el digest de Kuma, porque una copia con monitoreo_activo fallaba en validar sin decir qué hacer" -- docs/plantillas/vigia/vars.yml.ejemplo docs/vigia.md tests/vigia.bats
test -z "$(git status --short)"
test "$(git rev-list --count 52221b1..HEAD)" = 2
```

```guion tarea=final fase=shell
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 final '! git log --name-only --format= 52221b1..HEAD | grep -E "secretos\.sops\.yaml|(^|/)\.env($|\.)|\.env$|\.agekey$|\.pem$|\.key$|\.psk$|CARGA[_]MAX" && ! git log -p --format= 52221b1..HEAD -- . ":!.superpowers" | grep -E "^\+.*CARGA[_]MAX"'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 final 'test -z "$(git status --short -- . ":!.superpowers")"'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 final '~/bin/carga-segura observabilidad-encender-r5-merges -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "ningun texto vigente del repo menciona Vaultwarden|^make monitoreo-listo usa el script" tests/recuperacion-llaves.bats tests/monitoreo-listo.bats'
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 final 'test -z "$(make -n registro-tls-ca registro-tls-emitir registro-tls-revisar recuperacion-listo monitoreo-listo 2>&1 > /dev/null)" && grep -qxE "[[:space:]]+islas-validar isla-operar recuperacion-listo vigia-apply monitoreo-listo registro-tls-ca registro-tls-emitir registro-tls-revisar" Makefile'
git diff --stat 52221b1 HEAD -- . ':!.superpowers' >> ".superpowers/minimax/$SLUG/reporte.md"
```

```guion tarea=final fase=shell
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 final 'red-team-fuzzer .'
```

```guion tarea=final fase=shell
~/bin/carga-segura observabilidad-encender-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r5 final 'universal-pattern-detector --with-semgrep .'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count 52221b1..HEAD)" = 2
test "$(git rev-parse HEAD~2)" = 52221b1fff6dbdf597d3506ae380a816000be180
test "$(git diff --name-only 52221b1 HEAD | LC_ALL=C sort | tr '\n' ' ')" = "docs/plantillas/vigia/vars.yml.ejemplo docs/vigia.md scripts/chequeo-externo.sh tests/chequeo-externo.bats tests/stubs/chequeo-getent tests/vigia.bats "
test "$(git ls-files -s tests/stubs/chequeo-getent | cut -c1-6)" = 100755
if git rev-parse -q --verify MERGE_HEAD > /dev/null; then echo "merge en curso: PROHIBIDO en r5" >&2; exit 1; fi
```

El final remoto (`gh pr checks`) no va en el guion: lo corre el arquitecto.

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/observabilidad-encender-r5/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de observabilidad-encender-r5 (2026-12-04 07:06, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> No encontré defectos reales. Leí el plan entero, `construir-b.py` y el código que cita: `scripts/chequeo-externo.sh`, los stubs `chequeo-curl` y `chequeo-openssl`, `tests/chequeo-externo.bats`, `tests/vigia.bats`, `validar.yml`, los defaults del rol `monitoreo`, `docs/vigia.md`, la plantilla y el `Makefile`. El hook no me dejó correr comandos, así que no ejecuté nada: el veredicto sale de la lectura del código.
>
> - **Reemplazos de texto:** cada cadena vieja de los bloques Python está exactamente una vez en el código actual (`chequeo-externo.sh` líneas 12, 29, 53-54, 68, 74-75, 79-80, 135-142, 156-161 y 221-224; el bats en 4, 22, 203-204 y 226-229; `vars.yml.ejemplo` 5-6; `docs/vigia.md` 49). Mirar primero la cadena nueva hace que reaplicar no cambie nada.
> - **Rojos:** los cinco del filtro de la Tarea 1 fallan por el motivo pedido con el script actual:
>   - acepta cualquier puerto, así que `:8443` sale con 0;
>   - no consulta el resolver ni pasa `--resolve`;
>   - y con DNS `-` contacta igual.
>
>   El rojo de la Tarea 2 falla en `grep -qx '# monitoreo_digest_verificado: true'`. El orden de los tests (1 = configuración inválida, 2-5 = SSRF) coincide con lo que el guion busca en `verificacion.txt`.
> - **Verdes:** ninguno pasaría sin el cambio. El stub de curl toma como URL solo los argumentos `https://…`, así que el valor de `--resolve` no lo confunde. El de openssl registra `openssl s_client -connect <ip>:443 -servername <host>`, que es justo el formato que comprueba el test 3. En el test 5 el aviso por ntfy no contiene `$P` ni `s_client`, así que el `run ! grep` final vale.
> - **Tests existentes:** `setup` exporta `GETENT_BIN`, y el stub devuelve `1.1.1.1` cuando no hay fila, así que los 35 tests actuales y el de objetivos versionados no hacen DNS real. Ningún otro archivo de tests ejecuta el script.
> - **Tarea 2:** la copia de la plantilla pasa todos los asserts de `validar.yml` salvo el de `monitoreo_digest_verificado`: el latido viene apagado por omisión, el dominio de prueba cumple la regex y el digest de Caddy de prueba no es el marcador de ceros. Las líneas nuevas miden como mucho unos 116 caracteres y no contienen palabras del veto de `vigia.bats:31`.
> - **Comandos de `verificar.sh`:** los del guion son idénticos a los del cuerpo del plan (líneas 189-196 contra 474/651-655, 228-235 contra 714/761-765, y 248-266 contra 774-791).
> - **Verificación final:** la línea 51 del `Makefile` coincide con el `grep -qxE`. Los dos tests filtrados existen (`recuperacion-llaves.bats:204` y `monitoreo-listo.bats:95`), y el de Vaultwarden excluye `.superpowers`.
> - **Árbol, Docker, secretos y servidores:** los `git status` esperados están bien ordenados con `LC_ALL=C`. El stub queda en `100755` tras `chmod` y `git add`. Docker aparece solo como texto. No hay secretos ni contacto con servidores reales.
>
> Hay dos cosas que no pude comprobar por lectura y que el paso 0 o la verificación final cortarían si fallan: que `make -n` de las recetas de los merges no deje nada en stderr, y que el objeto `65f0bbe` exista en el repo.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones. Base de la revisión: la punta de la base que entró en 52221b1 (f14f805), para que la revisión vea lo que #84 lleva a su base sin el contenido ya fusionado de otros PR.

## Fuera de alcance

- Push, PR, CI, `make apply`, `make check`, sops, `.env` y cualquier conexión a Contabo o al vigía. Reinstalar el
  chequeo en el Xeon con el script nuevo (`scripts/chequeo-externo-instalar.sh instalar`): César, tras el merge.
- Filtrar `CHEQUEO_KUMA_ARCHIVO`, `CHEQUEO_NOTIFICAR_ARCHIVO` y `CHEQUEO_VIGILANTE_ARCHIVO`: son archivos 0600 del
  operador fuera del repo; el de Kuma apunta a una IP de WireGuard **a propósito** (modo *pull* por la VPN). El
  vigilante ya exige `https://` por regex (`:207`). Si se quisiera atar el de Kuma a `10.77.0.0/16`, es otro carril.
- Verificación de hostname del certificado en `tls()` (hoy solo mira el vencimiento; con `-connect <ip>` y
  `-servername` sigue igual): cambio de comportamiento aparte.
- README «Chequeo externo desde el Xeon»: no cambia; la regla de destinos queda en la cabecera del script.
- Cualquier cambio a los merges `b7adcd7`, `8d969a7` y `52221b1` (se revisan, no se rehacen) y a los planes hermanos
  `recuperacion-llaves` y `vigia-externo` más allá de la plantilla y el paso 4 de `docs/vigia.md`.
- Re-evidencia local de las Tareas 1–11 de r4 (está en `observabilidad-encender-r4/verificacion.txt`; la suite completa
  sobre el HEAD nuevo la da el final remoto).
- Encender Kuma en Contabo o en el vigía y marcar `monitoreo_digest_verificado`: César.

## Datos de cliente: no

Plan de infraestructura (bash, bats, plantillas YAML y documentación): no contiene ni maneja datos de clientes; los
tests usan hosts y direcciones de prueba y ningún secreto.

PLAN_LISTO
