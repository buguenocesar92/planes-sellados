# Plan: apex-pages-guarda — el apex y www siguen en Cloudflare Pages; el portal nace en portal.hefesto-studio.cl solo VPN

> **r2 (2-dic):** mismo plan, resellado con la verificación remota (regla de César del 2-dic, 02:30), y la
> evidencia se arma desde cero en este slug `apex-pages-guarda-r2`. La base es `362eea569f99bc3a5c0dac0bd299658ad8450a6e`, anterior al trabajo.
> - Las tareas YA implementadas en commits posteriores a la base no se reescriben. Para cada una:
>   1. rojo: deja en el árbol la versión de la base SOLO de los archivos de implementación de esa tarea
>      (`git checkout 362eea569f99 -- <archivos de implementación>`), con los tests en HEAD;
>   2. corre el comando literal de la tarea con `--rojo`;
>   3. restaura con `git checkout HEAD -- <esos archivos>` y corre el verde con el mismo comando literal.
>   Nunca commitees el estado de la base. Al terminar cada tarea, `git status` limpio.
>   Si un test no da rojo así, anótalo en reporte.md con la causa.
> - Las tareas o correcciones de revisión que falten se construyen con TDD normal.
> - Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la
>   línea y PARA.


> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Rama `bugfix/apex-pages-guarda` desde origin/main (3f3bf55). Motor de pruebas: bats. Zona sensible (infraestructura, DNS):
crítica obligatoria antes de sellar (ver final).

## Diagnóstico (con evidencia)
- `hefesto-studio.cl` (apex) y `www` los publica **Cloudflare Pages**, proyecto «hefesto-studio», desde main de
  `buguenocesar92/hefesto-studio-docker` (confirmado por dev-30, 1-dic). DNS público: NS kenia/elijah.ns.cloudflare.com,
  A 104.21.93.215 / 172.67.215.78 (proxy), 200 con `<title>Hefesto Studio — Sistemas para avanzar…`.
- La isla portal de Contabo está VACÍA (César, 1-dic: `docker ps -a` sin contenedores, «repo: no existe»).
- `group_vars/contabo/vars.yml:63` fija `dominio: hefesto-studio.cl` para la isla portal; `:261` dice «Apex → isla
  portal»; `:267-268` declara la redirección `www → apex` «cuyo registro DNS cambia en el ÚLTIMO paso, junto con el apex».
  Describen el destino como si fuera el estado actual.
- `roles/islas/templates/dns.json.j2:2-10` genera la lista de registros DNS a crear en Cloudflare a partir de
  `islas_puertos_todos | selectattr('dominio')` y de `islas_sitios_redirecciones`: hoy esa lista incluye el apex (isla
  portal) y `www`. Quien la aplique pisa el dominio personalizado de Pages y tumba el sitio.
- `roles/islas/templates/isla.caddy.j2` y `islas-sitios.caddy.j2` publican en el borde el apex (isla portal) y `www`
  (redirección). Sin DNS hacia Contabo no rompen Pages, pero son rutas del apex y www que no deben existir sin corte.
- `scripts/cf-apex/crear-hooks.sh:14-25` escribe en la API de DNS de Cloudflare, solo `hooks` (no apex ni www).
- Decisión de César (1-dic): el portal sale primero en SUBDOMINIO (`portal.hefesto-studio.cl`), solo por VPN en su alta;
  el alta no toca el DNS del apex ni de www; el corte del apex es un paso aparte que decide César (cuando la landing del
  portal cubra el estático con 301 por URL, y él lo vea antes); abrir el portal al público por túnel también pasa por él.

## Patrones de diseño (Refactoring Guru)
No amerita patrón: es una validación declarativa (Ansible `fail`) y un filtro en plantillas Jinja. Un Guard Clause en
validar es el mecanismo idiomático del repo (validar.yml ya funciona así); introducir Strategy o Chain of Responsibility
añadiría indirección sin beneficio.


## Tarea 1: guarda del apex y de www (validar + plantilla DNS + scripts)
1. Nueva variable `islas_apex_corte_aprobado` (default `false` en `roles/islas/defaults/main.yml`, con comentario: «solo
   César la enciende, en group_vars, con fecha y referencia de su aprobación»). Nueva variable `islas_zona_apex`
   (default `hefesto-studio.cl`).
2. En `roles/islas/tasks/validar.yml`, una tarea `ansible.builtin.fail` con mensaje fijo
   «El apex y www de {{ islas_zona_apex }} están en Cloudflare Pages: ninguna isla, puerto ni sitio puede usarlos sin
   islas_apex_corte_aprobado (decisión de César).» si `islas_apex_corte_aprobado` no es true y aparece `islas_zona_apex` o
   `www.` + `islas_zona_apex` en: cualquier `islas_lista[].dominio`, `islas_lista[].puertos.*.dominio`,
   `islas_sitios_redirecciones[].desde|hacia`, `islas_sitios_coolify[].dominio`, `islas_sitios_islas[].dominio`.
3. `dns.json.j2`: además (defensa en profundidad), nunca emite un registro cuyo nombre sea el apex o www salvo con
   `islas_apex_corte_aprobado`.
4. Test estático: ningún archivo bajo `scripts/` ni `roles/` envía a la API de Cloudflare un registro con nombre `@`, el
   apex o `www` (grep sobre `"name":"@"`, `"name":"hefesto-studio.cl"`, `"name":"www"`, `name=hefesto-studio.cl`,
   `name=www.`), salvo líneas marcadas `# apex-corte` que además lean `islas_apex_corte_aprobado`/`APEX_CORTE_APROBADO`.

Tests (`tests/apex-pages-guarda.bats`, en ROJO primero contra main):
- validar con el vars.yml de Contabo actual de main (dominio apex en portal y redirección www) FALLA con el mensaje fijo;
- validar con `-e islas_apex_corte_aprobado=true` sobre la misma configuración PASA esa tarea;
- un fixture con una isla `dominio: www.hefesto-studio.cl` falla; con `portal.hefesto-studio.cl` pasa;
- un fixture con `islas_sitios_coolify: [{dominio: hefesto-studio.cl}]` falla;
- `dns.json` renderizado sin la marca no contiene ningún `nombre` igual al apex ni a www;
- el test estático de scripts pasa en el árbol y falla con un archivo temporal que haga POST con `"name":"@"`.
Verificación: `bash $S/verificar.sh apex-pages-guarda-r2 1 '~/bin/carga-segura apex-pages-guarda-t1 -- env PATH=/usr/bin:$PATH bats tests/apex-pages-guarda.bats'`.

## Tarea 2: vars.yml de Contabo al estado real; portal en subdominio solo VPN
1. Soporte de `solo_vpn: true` a nivel de ISLA (opcional, boolean; hoy solo existe por puerto): el puerto principal
   derivado de `isla.dominio` hereda `solo_vpn`. Validar como los de puerto (`validar.yml:220-243`): boolean; exige la
   red de la VPN; con `entrada: tunel` es inválido (`solo_vpn` + túnel no tiene sentido) → fail con mensaje fijo.
   `isla.caddy.j2` lo trata igual que un puerto `solo_vpn` (TLS `islas_caddy_tls_solo_vpn`, 404 fuera de la VPN) y
   `dns.json.j2` lo emite sin proxy.
2. `group_vars/contabo/vars.yml`:
   - isla portal: `dominio: portal.hefesto-studio.cl` y `solo_vpn: true`, con comentario «alta en subdominio y solo
     VPN (decisión de César, 1-dic); abrir al público por túnel lo decide César».
   - quita `portal.hefesto-studio.cl` de `islas_sitios_reservados`.
   - quita la entrada `www → apex` de `islas_sitios_redirecciones` (deja la lista vacía `[]` con comentario).
   - reescribe los comentarios de `:261` y `:267`: estado real «apex y www: Cloudflare Pages, proyecto hefesto-studio,
     desde main de buguenocesar92/hefesto-studio-docker»; destino «corte del apex a la isla portal: PENDIENTE DE
     DECISIÓN DE CÉSAR (cuando la landing del portal cubra el estático con 301 por URL)».
   - `maquetas.hefesto-studio.cl` y `MAQUETAS_HOST`, `HEFESTO_ZONA` no cambian.
3. Ajusta los tests existentes que fijaban el apex en el portal (`tests/isla-portal-tunel.bats` y sus ejemplos
   `docs/islas-portal-preparacion-ejemplo.yml`, `docs/islas-portal-corte-ejemplo.yml`, y cualquiera que `grep` encuentre
   con `dominio: hefesto-studio.cl`) para que reflejen el subdominio. Si un test de la transición al túnel deja de tener
   sentido con el portal solo VPN, NO lo borres: márcalo con la etapa futura y anótalo en reporte.md.

Tests (rojo primero):
- validar de Contabo pasa sin la marca;
- el portal renderizado: dominio `portal.hefesto-studio.cl`, Caddy con 404 fuera de la VPN (mismo patrón que los
  tests de `solo_vpn` por puerto) y `dns.json` con ese nombre `proxied: false`;
- `solo_vpn` de isla no booleano o con `entrada: tunel` falla con su mensaje;
- `grep` de vars.yml: no aparece «Apex → isla portal»; sí «Cloudflare Pages» y «PENDIENTE DE DECISIÓN DE CÉSAR».
Verificación: `bash $S/verificar.sh apex-pages-guarda-r2 2 '~/bin/carga-segura apex-pages-guarda-t2 -- env PATH=/usr/bin:$PATH bats tests/apex-pages-guarda.bats tests/isla-portal-tunel.bats tests/islas.bats tests/islas-rol.bats'`
(si alguno de esos nombres no existe, usa los bats de islas que `ls tests/islas*.bats tests/isla-*.bats` muestre y anótalo).

## Tarea 3: documentación
- `docs/URLS-Y-COMODIN.md` y `docs/dominio-hefesto-studio.md`: estado real del apex (Pages), portal en subdominio solo
  VPN, corte del apex como paso aparte de César con sus condiciones. Test por grep de esas frases.
Verificación: `bash $S/verificar.sh apex-pages-guarda-r2 3 '~/bin/carga-segura apex-pages-guarda-t3 -- env PATH=/usr/bin:$PATH bats tests/apex-pages-guarda.bats'`.

## Final
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh apex-pages-guarda-r2 final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh apex-pages-guarda-r2 final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh apex-pages-guarda-r2 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

- El tercero lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los dos escáneres.
- La suite bats completa, yamllint, `make shellcheck` y `make secretos` del repo entero ya no se corren en local: los comprueba el CI del PR (job Tests).

## Saltos esperados en local (regla del coordinador, 2-dic: todo skip se declara)

En el Xeon no hay docker para el constructor ni user namespaces sin privilegios, así que en los comandos locales de las
Tareas 2 y 3 estos tests se SALTAN y solo esos (cualquier otro skip invalida el verde):
- «firewall isla→isla: iptables-restore…» y «firewall islas: en un netns…»: `skip "sin unshare de usuario y red en este equipo"`.
- Los «Caddy real …» (5 en la Tarea 2, 2 en la Tarea 3): `skip "sin la imagen caddy:2.11.4-alpine en este equipo (no se descarga)"`.
Al registrar cada verde, la salida no puede mostrar otros `# skip`. Que esos tests corran de verdad en el CI del PR es
trabajo del carril aparte `ci-tests-reales` (descarga de la imagen y user namespaces en el job bats), no de este.

## Fuera de alcance
- Tocar Cloudflare (DNS, Pages, túnel) o el servidor: nada contra producción. `make apply` prohibido.
- El corte del apex y la apertura pública del portal (decisiones de César).
- `scripts/cf-apex/*` salvo lo que exija el test estático.

## Límites del constructor (regla del coordinador, OBLIGATORIA)
- PROHIBIDO docker en este carril (no lo necesita). PROHIBIDO `/proc/<pid>/environ` o inspeccionar procesos ajenos.
- PROHIBIDO leer env, `.env`, sops descifrado o credenciales. PROHIBIDO editar `verificacion.txt`, `revision-*.md`,
  `base.txt` o la skill. PROHIBIDO subir `CARGA_MAX` o envolver carga-segura con nice.
- Motor de pruebas: bats. Si algo exige romper estas reglas: `bloqueo.md` y detente.

## Correcciones de la crítica (Copilot, 1-dic; zona sensible — critica-copilot.md) — OBLIGATORIAS
1. Comodín: agrega `www.hefesto-studio.cl` (y el apex) a `islas_sitios_reservados`; test de que Caddy responde 404 a
   `www` ANTES del bloque comodín y que `dns.json`/el comodín no publican ni enrutan `www`. La guarda de validar también
   falla si `islas_sitios_comodin` cubriría el apex o www sin estar reservados.
2. La prueba de rechazo usa una COPIA inmutable del vars.yml previo (`tests/fixtures/apex/vars-contabo-previo.yml`,
   copiado de main 3f3bf55), no el vars.yml vivo; el vars.yml nuevo se prueba aparte (debe pasar).
3. `islas_puertos_todos` (roles/islas/defaults/main.yml) hereda `i.solo_vpn | default(false) | bool` en el puerto web
   principal; test de que el portal sale `proxied: false` y con 404 fuera de la VPN.
4. Escritores de DNS: lista blanca explícita (`scripts/cf-apex/crear-hooks.sh` y nada más) y test con `curl` simulado
   en PATH que registra endpoint y payload: ningún escritor envía nombre `@`, apex o `www`. El grep estático queda como
   red adicional; elimina la excepción `# apex-corte` (no hay escritor del apex en este carril).
5. `islas_apex_corte_aprobado` se documenta como barrera operativa, NO control de identidad: el README dice que solo se
   enciende en `group_vars` por PR revisado que cite la aprobación de César; validar además falla si viene por `-e`
   (`islas_apex_corte_aprobado` debe venir de group_vars: compara con `hostvars[inventory_hostname]`… si no es
   comprobable en Ansible, documenta el límite y no lo afirmes en tests).
6. Tests de documentación: comprueba frases en su sección (rango `sed` entre encabezados) y que NO aparezca la
   afirmación contraria («Apex → isla portal», «apunta a la isla portal») en ningún doc ni en vars.yml.

Crítica: Copilot (solo lectura) en zona sensible, 1-dic; correcciones incorporadas arriba.

PLAN_LISTO
