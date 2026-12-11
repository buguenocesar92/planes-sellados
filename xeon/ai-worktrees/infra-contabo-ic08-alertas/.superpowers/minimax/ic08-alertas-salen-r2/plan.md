# Plan: las alertas críticas de producción tienen destino fuera del host (`ic08-alertas-salen`)

> **r2 (2-dic):** mismo plan, resellado con la verificación remota (regla de César del 2-dic, 02:30), y la
> evidencia se arma desde cero en este slug `ic08-alertas-salen-r2`. La base es `9c9906294b967822e8c31bba1b75111f44d21a56`, anterior al trabajo.
> - Las tareas YA implementadas en commits posteriores a la base no se reescriben. Para cada una:
>   1. rojo: deja en el árbol la versión de la base SOLO de los archivos de implementación de esa tarea
>      (`git checkout 9c9906294b96 -- <archivos de implementación>`), con los tests en HEAD;
>   2. corre el comando literal de la tarea con `--rojo`;
>   3. restaura con `git checkout HEAD -- <esos archivos>` y corre el verde con el mismo comando literal.
>   Nunca commitees el estado de la base. Al terminar cada tarea, `git status` limpio.
>   Si un test no da rojo así, anótalo en reporte.md con la causa.
> - Las tareas o correcciones de revisión que falten se construyen con TDD normal.
> - Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la
>   línea y PARA.


> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo `infra-contabo` (Hefesto, cuenta GitHub personal `buguenocesar92`). Worktree
`/home/cesar/ai-worktrees/infra-contabo-ic08-alertas`, rama `bugfix/ic08-alertas-salen`, base `origin/main` @ `3f3bf55`.
Solo commits locales con `git commit --only -- <rutas>`. Nada de push, PR, CI, `make apply`, `make check`, sops, `.env`
ni conexión a Contabo. Cierra IC-08 de `~/Dev/reports/personal/auditoria-hefesto-infra-contabo-20261201.md`.

**Encender el envío real en Contabo es decisión de César** (requiere una API key de Resend de solo envío y las
direcciones, cargadas por él con `sops edit`). Este plan deja: (1) un catálogo verificado que obliga a que todo tipo de
alerta crítica salga al momento por Resend, (2) la compuerta `make alertas-listo` que dice, sin descifrar nada, qué
falta en un servidor para que las alertas salgan, y (3) el runbook actualizado.

## Diagnóstico

Verificado en el worktree (números de línea de `3f3bf55`):

- `group_vars/contabo/vars.yml:40-42`: `alertas_envio_activo: false` («true solo después de cargar con sops la API key
  de Resend»). `roles/monitoreo/defaults/main.yml:4` `monitoreo_activo: false` y `:36` `monitoreo_latido_activo: false`;
  Contabo no los sobrescribe.
- `roles/alertas/files/alertas.sh:10-14`: `alerta()` escribe en `/var/log/alertas-seguridad.log` y en el journal **del
  mismo host**. Es el único destino mientras `alertas_envio` esté apagado. Un intruso con root borra la línea.
- El único canal fuera del host que el repo ya trae es **Resend** (rol `alertas_envio`): `roles/alertas_envio/files/alerta-enviar:27`
  (`API=https://api.resend.com/emails`), runbook en `README.md:374-447`. El latido de Uptime Kuma **no** sale del host:
  `roles/monitoreo/tasks/validar.yml:41-54` exige que `monitoreo_push_url` apunte a `http://<wg_servidor_ip>:3001`, es
  decir, al Kuma del propio servidor; si el servidor muere, muere con él. ntfy solo existe en `scripts/chequeo-externo.sh:14-15`,
  que corre en el Xeon (no en Contabo). Telegram solo es la allowlist del agente Hermes (`group_vars/contabo/vars.yml:295`),
  no un canal de alertas. **Canal elegido: Resend.**
- `group_vars/contabo/secretos.sops.yaml:16` tiene `resend_api_key` (solo el nombre; no se descifró), que es la clave del
  correo de Hefesto Studio (commit `55f1480`). El rol lee `alertas_envio_resend_api_key`
  (`roles/alertas_envio/templates/resend.curl.j2:3`, `tasks/validar.yml:43-51`). **No se reutiliza**: el README
  (`:418-419`) pide una clave propia «solo de envío» restringida al dominio de alertas, y mezclar la de Studio con la del
  host ampliaría lo que expone un root comprometido. Faltan también `alertas_envio_de` y `alertas_envio_para`.
- Tipos críticos que hoy **solo** saldrían con el resumen diario aunque se encienda el envío. La lista de inmediatas es
  `roles/alertas_envio/defaults/main.yml:14-29` (y su copia `alerta-enviar:33-34`, que además está desfasada: no trae
  `RESPALDO_*`, `MONITOREO_LATIDO_FALLO` ni `ISLA_DESPLIEGUE_*`). Fuera de ella quedan, entre otros:
  `ISLA_RED_INTRUSO`, `ISLA_PUERTO_INDEBIDO`, `ISLA_RED_AUSENTE`, `ISLA_BUZON_INVALIDO` (`roles/islas/files/islas-vigia:75,84,88,113`),
  `AIDE_ERROR` (`roles/integridad/files/aide-revisar:35`), `RKHUNTER_ERROR` (`roles/integridad/files/rkhunter-revisar:21`),
  `DISCO_LLENO` (`roles/alertas/files/alerta-disco:23`), `CONTENEDORES_PERMITIDOS_INVALIDO` (`alerta-contenedores:80`),
  `PUERTOS_SIN_BASE` (`alerta-puertos:33`), `DESPACHADOR_PKI` (`roles/tenants_host/files/hefesto-despachador-pki:134`),
  `CERT_ERROR` (`alerta-certificados:28`), `TENANT_DISCO_SIN_MONTAR` (`hefesto-tenant-disco:343`) y `OPS_RECHAZO`/`OPS_RITMO`
  (`roles/tenants_host/files/hefesto-ops-registrar:16,21`). Un atacante que rompe AIDE (`AIDE_ERROR`) o mete un
  contenedor en la red de islas (`ISLA_RED_INTRUSO`) tiene hasta 24 h antes de que salga el correo.
- Además, `alertas_envio_inmediatas` es una variable de defaults: un `group_vars` que la sobrescriba (por ejemplo para
  sumar un tipo) **quita** sin aviso todas las críticas (`roles/alertas_envio/templates/envio.env.j2:4` solo hace
  `join`). Nada impide que una alerta crítica quede sin destino inmediato.
- Ningún test comprueba que cada tipo que se escribe en el log esté clasificado. Los emisores: `alerta TIPO`
  (la mayoría), `avisar_una_vez "<clave>" TIPO` (`roles/respaldos/files/respaldo:59-79`), `printf '%s TIPO`
  (`roles/firewall/files/firewall-revertir:11,38`), `sed 's/^/TIPO /'` (`roles/alertas/files/alerta-puertos:39-40`) y dos
  dinámicos: `hefesto-ops-registrar:16` (`OPS_(LLAMADA|RECHAZO|RITMO)`) y el buzón de `islas-vigia:96`
  (`ISLA_DESPLIEGUE_(FALLIDO|REVERTIDO|REVERSION_FALLIDA)`).
- Ramas en curso que traen tipos nuevos (comprobado con el mismo extractor sobre `feature/respaldos-encender` @ `3287e19`,
  base `origin/feature/hefesto-desplegar`): `CERT_PUBLICO_ERROR`, `CERT_PUBLICO_POR_VENCER`, `DOMINIO_ERROR`,
  `DOMINIO_POR_VENCER`, `DOMINIO_SIN_RDAP`, `TABLERO_SALUD_FALLA`, `TABLERO_SALUD_OK`, `VENCIMIENTO_CONFIG_INVALIDA`.
  El carril `ic09-n8n-purga-humana` agrega `RESPALDO_PURGA_SOLICITADA`. Se clasifican ya aquí para que la integración de
  esas ramas no rompa el test nuevo.
- Señal de «servidor callado»: `roles/alertas/files/alerta-resumen:36` escribe `RESUMEN_DIARIO` **todos** los días a las
  08:00, aunque no haya nada, y `alerta-enviar` lo manda siempre. Con el envío encendido, que **no** llegue el correo de
  las 08:00 es la alarma de hombre muerto que hoy no existe. Se documenta (Tarea 2); un receptor externo de latidos queda
  fuera de alcance.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Es una lista de datos (dos variables en `roles/alertas_envio/vars/main.yml`), una unión en una
plantilla de una línea, un test de catálogo y un script de compuerta de ~40 líneas que solo lee nombres de claves. Un
Strategy o un Chain of Responsibility de «canales» agregaría indirección para un único canal (Resend).

## Decisiones

1. **Canal: Resend** (rol `alertas_envio`, ya construido y probado). Ni Telegram ni ntfy: no existen en Contabo.
2. **Piso de críticas no sobrescribible**: `roles/alertas_envio/vars/main.yml` (precedencia de `vars/` del rol, mayor
   que `group_vars`) define `alertas_envio_criticas`. La plantilla manda `alertas_envio_inmediatas + alertas_envio_criticas`
   sin duplicados: `group_vars` puede **sumar** inmediatas, nunca quitar críticas. `INMEDIATAS_DEFECTO` de
   `alerta-enviar` pasa a ser exactamente esa lista (por si falta `envio.env`).
3. **Catálogo cerrado**: todo tipo que algún script escribe en el log debe calzar (glob) con `alertas_envio_criticas`,
   `alertas_envio_inmediatas` o `alertas_envio_solo_resumen` (también en `vars/main.yml`, con el porqué de cada una). Un
   tipo nuevo sin clasificar hace fallar `tests/alertas-destino.bats`.
4. **Compuerta `make alertas-listo [SERVIDOR=…]`**: `scripts/alertas-listo.sh` lee `group_vars/<servidor>/vars.yml` y
   **solo los nombres de clave de primer nivel** de `secretos.sops.yaml` (YAML plano; nunca llama a sops ni imprime un
   valor). Sale 0 (`LISTO`) solo con `alertas_envio_activo: true` y las tres claves presentes; 1 con una línea `FALTA …`
   por cada cosa; 2 ante un servidor inválido o sin `vars.yml`. No se agrega a `make test` contra la config real (el
   estado de Contabo cambia cuando César lo encienda); sí sus tests con fixtures.
5. No se toca `group_vars/contabo/vars.yml` (el carril `respaldos-encender` lo edita; encender es de César) ni
   `tests/multi-servidor.bats` (su línea base de secretos ya está roja en `main` por otro motivo: el carril
   `respaldos-encender` la mueve a `f70fc0a`; agregar los nombres `alertas_envio_*` a `permitidas` lo hace César al
   cargar las claves, porque es su línea base).

## Reglas para el constructor

- Antes de empezar: `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`. Solo en este
  worktree. Si `git` o `grep` fallan por PATH: `export PATH=$HOME/.local/bin:$HOME/bin:$PATH`.
- TDD por tarea: crea el test, corre el rojo con `verificar.sh … <N> --rojo '<cmd>'` (el mismo comando literal que el
  verde), implementa, corre el verde con `verificar.sh … <N> '<cmd>'`, commitea con `git commit --only -- <rutas>`.
  Mensajes en español, sin atribución a IA ni `Co-Authored-By`. Nunca `git add -A`, `reset`, push.
- El constructor NO corre dentro de carga-segura: cada comando de test va envuelto una sola vez, sin anidar, y no subas CARGA_MAX_*. Los bats van con `PATH=/usr/bin:$PATH` (pipx roto en el Xeon).
- Ningún test llama a Resend, a curl real, a sops ni a Ansible contra un host; `ansible-playbook` solo en local
  (`tests/render/`, vía `renderizar` de `tests/ayudante.bash`).
- Regla de stubs: este plan no crea stubs nuevos. Si hiciera falta uno, guarda argv con `printf '%s\0' "$@"` (NUL),
  nunca `$*`.
- No toques `group_vars/**`, `tests/multi-servidor.bats`, `~/.claude/skills/**` ni este plan.
- Si un comando de verificación no se puede ejecutar por el entorno (no por el código), regístralo igual con
  `verificar.sh` y explica la causa en el commit.

## Tarea 1: catálogo cerrado de tipos y piso de críticas que siempre salen al momento por Resend

Archivos: `roles/alertas_envio/vars/main.yml` (nuevo), `roles/alertas_envio/templates/envio.env.j2`,
`roles/alertas_envio/files/alerta-enviar` (`:33-34`), `tests/alertas-destino.bats` (nuevo), `tests/alertas-envio.bats`.

### Implementación

1. `roles/alertas_envio/vars/main.yml` (nuevo), exactamente con estas dos listas en este orden (los comentarios con el
   porqué pueden ir al final de cada línea):

   ```yaml
   # Tipos de alerta que SIEMPRE salen al momento por Resend con el envío activo. Van en vars/ (no en defaults/) para
   # que un group_vars no pueda quitarlos: alertas_envio_inmediatas solo puede SUMAR tipos (envio.env.j2 une ambas).
   # tests/alertas-destino.bats exige que todo tipo que se escribe en el log esté aquí, en alertas_envio_inmediatas o
   # en alertas_envio_solo_resumen.
   alertas_envio_criticas:
     - AUDITD_CRITICO
     - CONTENEDOR_RIESGOSO
     - PUERTO_NUEVO
     - LOGIN_SSH
     - AUDITD_CURSOR_INVALIDO
     - AUDITD_ERROR
     - AIDE_CAMBIOS
     - RKHUNTER_AVISOS
     - "FIREWALL_*"
     - RESPALDO_FALLO
     - RESPALDO_ANTIGUO
     - RESPALDO_CUOTA
     - MONITOREO_LATIDO_FALLO
     - "ISLA_DESPLIEGUE_*"
     - AIDE_ERROR
     - RKHUNTER_ERROR
     - CONTENEDORES_PERMITIDOS_INVALIDO
     - PUERTOS_SIN_BASE
     - ISLA_RED_INTRUSO
     - ISLA_PUERTO_INDEBIDO
     - ISLA_RED_AUSENTE
     - ISLA_BUZON_INVALIDO
     - DISCO_LLENO
     - TENANT_DISCO_SIN_MONTAR
     - DESPACHADOR_PKI
     - CERT_ERROR
     - CERT_PUBLICO_ERROR
     - TABLERO_SALUD_FALLA
     - OPS_RECHAZO
     - OPS_RITMO
     - RESPALDO_PURGADO
     - RESPALDO_PURGA_SOLICITADA

   # Tipos que van a propósito solo con el RESUMEN_DIARIO (también salen del host, pero una vez al día).
   alertas_envio_solo_resumen:
     - RESUMEN_DIARIO           # es el propio resumen
     - "ALERTA_ENVIO_*"         # alerta-enviar nunca las hace inmediatas: un fallo del envío no provoca otro envío
     - RESPALDO_OK
     - RESPALDO_USO
     - RESPALDO_RESTAURACION    # un fallo de restauración sale además como RESPALDO_FALLO (crítica)
     - CERT_POR_VENCER
     - CERT_PUBLICO_POR_VENCER
     - DOMINIO_POR_VENCER
     - DOMINIO_ERROR
     - DOMINIO_SIN_RDAP
     - VENCIMIENTO_CONFIG_INVALIDA
     - TABLERO_SALUD_OK
     - PUERTOS_BASE_ACEPTADA
     - PUERTO_DESAPARECIDO
     - REINICIO_PENDIENTE
     - TENANT_HOST
     - TENANT_DISCO
     - ESCROW
     - SERVICIO_REGISTRADO
     - SERVICIO_OLVIDADO
     - TENANT_RECURSO_REGISTRADO
     - TENANT_RECURSO_OLVIDADO
     - OPS_LLAMADA
   ```

2. `roles/alertas_envio/templates/envio.env.j2:4` pasa a:

   ```jinja
   ALERTAS_ENVIO_INMEDIATAS="{{ (alertas_envio_inmediatas + alertas_envio_criticas) | unique | join(' ') }}"
   ```

   No cambies `roles/alertas_envio/defaults/main.yml` (la lista de defaults se conserva tal cual; la unión agrega al
   final, en el orden de `alertas_envio_criticas`, los que no estaban).

3. `roles/alertas_envio/files/alerta-enviar:33-34`: `INMEDIATAS_DEFECTO` pasa a ser **exactamente** la lista
   `alertas_envio_criticas` en el mismo orden, separada por espacios, entre comillas dobles (puede seguir partida en
   varias líneas con `\` al final). Actualiza el comentario de cabecera si nombra la lista vieja. Nada más cambia en el
   script.

4. `tests/alertas-envio.bats`: `DISCO_LLENO` deja de ser el ejemplo de «no crítica». Aplica **exactamente** esto (solo
   afecta a las líneas 81-262; las 301 y 307 usan un `envio.env` explícito con `DISCO_*` y no cambian):

   ```bash
   sed -i \
     -e '81,262s#DISCO_LLENO punto=/ uso=85 umbral=80#CERT_POR_VENCER dominio=ejemplo.test dias=5#g' \
     -e '81,262s#DISCO_LLENO punto=/ uso=86 umbral=80#CERT_POR_VENCER dominio=ejemplo.test dias=4#g' \
     -e '81,262s#DISCO_LLENO#CERT_POR_VENCER#g' tests/alertas-envio.bats
   ```

   y en el test `rol: remitente, destinatarios y tipos inmediatos van en el archivo de configuración` (línea ~456)
   reemplaza el `grep -qx 'ALERTAS_ENVIO_INMEDIATAS="…"'` por:

   ```bash
   grep -qx 'ALERTAS_ENVIO_INMEDIATAS="AUDITD_CRITICO CONTENEDOR_RIESGOSO PUERTO_NUEVO LOGIN_SSH AUDITD_CURSOR_INVALIDO AUDITD_ERROR AIDE_CAMBIOS RKHUNTER_AVISOS FIREWALL_\* RESPALDO_FALLO RESPALDO_ANTIGUO RESPALDO_CUOTA MONITOREO_LATIDO_FALLO ISLA_DESPLIEGUE_\* AIDE_ERROR RKHUNTER_ERROR CONTENEDORES_PERMITIDOS_INVALIDO PUERTOS_SIN_BASE ISLA_RED_INTRUSO ISLA_PUERTO_INDEBIDO ISLA_RED_AUSENTE ISLA_BUZON_INVALIDO DISCO_LLENO TENANT_DISCO_SIN_MONTAR DESPACHADOR_PKI CERT_ERROR CERT_PUBLICO_ERROR TABLERO_SALUD_FALLA OPS_RECHAZO OPS_RITMO RESPALDO_PURGADO RESPALDO_PURGA_SOLICITADA"' "$BATS_TEST_TMPDIR/envio.env"
   ```

   Ese test renderiza con `-e "@$R/defaults/main.yml"`: la plantilla necesita también `vars/main.yml`. Agrega en ese
   `renderizar` (y en el de la línea ~96, `envío: con los defaults del rol…`, y en el de `envio2.env`) el argumento
   `-e "@$R/vars/main.yml"` (en el de la línea ~96 la ruta es `$RAIZ/roles/alertas_envio/vars/main.yml`).

### Tests de aceptación: `tests/alertas-destino.bats` (nuevo, completo)

```bash
#!/usr/bin/env bats
# IC-08: toda alerta crítica tiene un destino fuera del host (Resend, al momento) y ningún tipo queda sin clasificar.
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/alertas_envio"
E="$R/files/alerta-enviar"
S="$RAIZ/tests/stubs"

# tipos_emitidos: "TIPO archivo:línea" por cada tipo que algún script escribe en el log de alertas.
tipos_emitidos() {
  python3 - "$RAIZ" <<'PY'
import pathlib, re, sys
raiz = pathlib.Path(sys.argv[1])
patrones = [
    re.compile(r'(?:^|[\s;|&({])alerta\s+"?([A-Z][A-Z0-9_]+)'),           # alerta TIPO … / alerta "TIPO …"
    re.compile(r'avisar_una_vez\s+"[^"]*"\s+([A-Z][A-Z0-9_]+)'),          # respaldo: avisar_una_vez "<clave>" TIPO …
    re.compile(r"printf\s+'%s ([A-Z][A-Z0-9_]+)"),                        # firewall-revertir: printf '%s TIPO …'
    re.compile(r"s/\^/([A-Z][A-Z0-9_]+) /"),                              # alerta-puertos: sed 's/^/TIPO /'
]
tipos = {}
archivos = sorted(raiz.glob("roles/*/files/*")) + sorted(raiz.glob("roles/*/files/*/*")) \
    + sorted(raiz.glob("roles/*/templates/*.j2"))
for f in archivos:
    if not f.is_file():
        continue
    for n, linea in enumerate(f.read_text(errors="replace").splitlines(), 1):
        if linea.lstrip().startswith("#"):
            continue
        for p in patrones:
            for m in p.finditer(linea):
                tipos.setdefault(m.group(1), f"{f.relative_to(raiz)}:{n}")
# Emisores dinámicos (el tipo llega en una variable): los fija el test «los emisores dinámicos siguen…».
for t in ("OPS_LLAMADA", "OPS_RECHAZO", "OPS_RITMO", "ISLA_DESPLIEGUE_FALLIDO", "ISLA_DESPLIEGUE_REVERTIDO",
          "ISLA_DESPLIEGUE_REVERSION_FALLIDA"):
    tipos.setdefault(t, "dinamico")
for t, donde in sorted(tipos.items()):
    print(t, donde)
PY
}

# clasificar: lee "TIPO donde" por stdin y escribe "TIPO critica|inmediata|resumen|SIN_CLASIFICAR donde".
clasificar() {
  python3 -c '
import fnmatch, sys, yaml
v = yaml.safe_load(open(sys.argv[1]))
d = yaml.safe_load(open(sys.argv[2]))
grupos = (("critica", v["alertas_envio_criticas"]), ("inmediata", d["alertas_envio_inmediatas"]),
          ("resumen", v["alertas_envio_solo_resumen"]))
for linea in sys.stdin:
    t, donde = linea.split()
    clase = next((g for g, pats in grupos if any(fnmatch.fnmatchcase(t, p) for p in pats)), "SIN_CLASIFICAR")
    print(t, clase, donde)
' "$R/vars/main.yml" "$R/defaults/main.yml"
}

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"
  export LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log"
  export ESTADO_ALERTAS="$BATS_TEST_TMPDIR/estado"
  export ALERTAS_LIB="$RAIZ/roles/alertas/files/alertas.sh"
  export LOGGER_BIN=true
  export CURL_BIN="$S/alertas-curl"
  export STUB_CURL_DIR="$BATS_TEST_TMPDIR/curl"
  export ALERTAS_ENVIO_CONF="$BATS_TEST_TMPDIR/no-existe.env"
  export ALERTAS_ENVIO_CURL_CONFIG="$BATS_TEST_TMPDIR/resend.curl"
  export ALERTAS_ENVIO_DE=alertas@ejemplo.invalid
  export ALERTAS_ENVIO_PARA=dueno@ejemplo.invalid
  export ALERTAS_ENVIO_HOST=vmi-prueba
  printf 'header = "Authorization: Bearer re_PRUEBA_SECRETA"\n' > "$ALERTAS_ENVIO_CURL_CONFIG"
  mkdir -p "$ESTADO_ALERTAS"
  : > "$LOG_ALERTAS"
  : > "$STUB_LOG"
}

escribir() { printf '%s %s\n' "$(date -Is)" "$*" >> "$LOG_ALERTAS"; }
envios() { find "$STUB_CURL_DIR" -name 'cuerpo.*' 2>/dev/null | wc -l; }

@test "catálogo: el extractor encuentra cada forma de emitir (alerta, avisar_una_vez, printf, sed y dinámicos)" {
  run tipos_emitidos
  [ "$status" -eq 0 ]
  for t in ISLA_RED_INTRUSO RESPALDO_FALLO FIREWALL_REVERTIDO PUERTO_DESAPARECIDO PUERTO_NUEVO OPS_RECHAZO \
    ISLA_DESPLIEGUE_FALLIDO AIDE_ERROR LOGIN_SSH; do
    [[ "$output" == *"$t "* ]] || { echo "el extractor no ve $t"; return 1; }
  done
  # El ejemplo del comentario de alertas.sh («alerta TIPO clave=valor») no es un tipo.
  [[ "$output" != *"TIPO "* ]]
}

@test "catálogo: todo tipo que se escribe en el log está clasificado (crítica, inmediata o solo resumen)" {
  catalogo() { tipos_emitidos | clasificar; }
  run catalogo
  [ "$status" -eq 0 ]
  [ "${#lines[@]}" -ge 40 ] || { echo "el catálogo salió corto: $output"; return 1; }
  sin=$(printf '%s\n' "$output" | grep ' SIN_CLASIFICAR ' || true)
  [ -z "$sin" ] || { echo "tipos sin destino declarado (agregarlos a roles/alertas_envio/vars/main.yml):"; echo "$sin"; return 1; }
}

@test "catálogo: ninguna crítica está también en solo_resumen, y las de seguridad del diagnóstico son críticas" {
  run python3 -c '
import fnmatch, sys, yaml
v = yaml.safe_load(open(sys.argv[1]))
crit, res = v["alertas_envio_criticas"], v["alertas_envio_solo_resumen"]
choque = [(c, r) for c in crit for r in res if fnmatch.fnmatchcase(c, r) or fnmatch.fnmatchcase(r, c)]
assert not choque, choque
assert len(crit) == len(set(crit)), "críticas repetidas"
deben = {"ISLA_RED_INTRUSO", "ISLA_PUERTO_INDEBIDO", "ISLA_RED_AUSENTE", "ISLA_BUZON_INVALIDO", "AIDE_ERROR",
         "RKHUNTER_ERROR", "DISCO_LLENO", "CONTENEDORES_PERMITIDOS_INVALIDO", "PUERTOS_SIN_BASE", "DESPACHADOR_PKI",
         "CERT_ERROR", "TENANT_DISCO_SIN_MONTAR", "OPS_RECHAZO", "OPS_RITMO", "RESPALDO_PURGA_SOLICITADA",
         "AUDITD_CRITICO", "CONTENEDOR_RIESGOSO", "AIDE_CAMBIOS", "RKHUNTER_AVISOS", "RESPALDO_FALLO"}
faltan = sorted(deben - set(crit))
assert not faltan, faltan
' "$R/vars/main.yml"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "catálogo: los emisores dinámicos siguen emitiendo solo los tipos declarados" {
  grep -qF '[[ $1 =~ ^OPS_(LLAMADA|RECHAZO|RITMO)$ ]]' "$RAIZ/roles/tenants_host/files/hefesto-ops-registrar"
  grep -qF "re_buzon='^(ISLA_DESPLIEGUE_(FALLIDO|REVERTIDO|REVERSION_FALLIDA)) " "$RAIZ/roles/islas/files/islas-vigia"
}

@test "rol: un group_vars que sobrescribe alertas_envio_inmediatas no quita ninguna crítica" {
  renderizar "$R/templates/envio.env.j2" "$BATS_TEST_TMPDIR/envio.env" -e "@$R/defaults/main.yml" \
    -e "@$R/vars/main.yml" -e '{"alertas_envio_inmediatas": ["EXTRA_DEL_SERVIDOR"]}'
  linea=$(grep '^ALERTAS_ENVIO_INMEDIATAS=' "$BATS_TEST_TMPDIR/envio.env")
  run python3 -c '
import sys, yaml
crit = yaml.safe_load(open(sys.argv[1]))["alertas_envio_criticas"]
valor = sys.argv[2].split("=", 1)[1].strip("\"").split()
assert valor[0] == "EXTRA_DEL_SERVIDOR", valor
faltan = [c for c in crit if c not in valor]
assert not faltan, faltan
assert len(valor) == len(set(valor)), "repetidos"
' "$R/vars/main.yml" "$linea"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "script: INMEDIATAS_DEFECTO de alerta-enviar es exactamente alertas_envio_criticas (mismo orden)" {
  run python3 -c '
import re, sys, yaml
crit = yaml.safe_load(open(sys.argv[1]))["alertas_envio_criticas"]
texto = open(sys.argv[2]).read()
m = re.search(r"^INMEDIATAS_DEFECTO=\"((?:[^\"\\]|\\\n)*)\"", texto, re.M)
assert m, "no está INMEDIATAS_DEFECTO"
valor = m.group(1).replace("\\\n", " ").split()
assert valor == crit, (valor, crit)
' "$R/vars/main.yml" "$E"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "script: sin envio.env, las críticas nuevas (islas, AIDE, disco, PKI) salen al momento por Resend" {
  "$E"
  for t in ISLA_RED_INTRUSO ISLA_PUERTO_INDEBIDO AIDE_ERROR RKHUNTER_ERROR DISCO_LLENO DESPACHADOR_PKI OPS_RECHAZO \
    RESPALDO_PURGA_SOLICITADA; do
    escribir "$t" n=1
  done
  escribir CERT_POR_VENCER dominio=ejemplo.test dias=5
  run "$E"
  [ "$status" -eq 0 ]
  [ "$(envios)" -eq 1 ]
  jq -r .subject "$STUB_CURL_DIR/cuerpo.1" | grep -qF '8 inmediatas'
  for t in ISLA_RED_INTRUSO AIDE_ERROR DISCO_LLENO DESPACHADOR_PKI RESPALDO_PURGA_SOLICITADA; do
    jq -r .text "$STUB_CURL_DIR/cuerpo.1" | grep -qF " $t " || { echo "no salió $t"; return 1; }
  done
  run ! bash -c "jq -r .text '$STUB_CURL_DIR/cuerpo.1' | grep -F CERT_POR_VENCER"
  # El único destino es la API de Resend (fuera del host).
  grep -qF 'https://api.resend.com/emails' "$STUB_LOG"
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic08-alertas-salen-r2 1 --rojo '~/bin/carga-segura ic08-alertas-salen-t1 -- env PATH=/usr/bin:$PATH bats tests/alertas-destino.bats tests/alertas-envio.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic08-alertas-salen-r2 1 '~/bin/carga-segura ic08-alertas-salen-t1 -- env PATH=/usr/bin:$PATH bats tests/alertas-destino.bats tests/alertas-envio.bats'
```

El rojo se corre **antes** de crear `vars/main.yml` y de tocar la plantilla y el script (con solo el archivo de tests
nuevo y el mismo comando literal del verde; falla porque `tests/alertas-destino.bats` falla). El verde incluye `tests/alertas-envio.bats` completo. Commit:
`git commit --only -- roles/alertas_envio/vars/main.yml roles/alertas_envio/templates/envio.env.j2 roles/alertas_envio/files/alerta-enviar tests/alertas-destino.bats tests/alertas-envio.bats`.

## Tarea 2: compuerta `make alertas-listo` y runbook (canal Resend, señal de servidor callado)

Archivos: `scripts/alertas-listo.sh` (nuevo, ejecutable), `Makefile`, `README.md` (sección «Envío de alertas por
correo», `:374-447`), `tests/alertas-listo.bats` (nuevo).

### Implementación

1. `scripts/alertas-listo.sh` (bash, `set -euo pipefail`, ejecutable, pasa `shellcheck`):
   - Uso: `scripts/alertas-listo.sh [servidor]`; servidor por omisión `${SERVIDOR:-contabo}`. Debe calzar
     `^[a-z0-9][a-z0-9-]{0,40}$`; si no, `ERROR servidor inválido` a stderr y sale 2.
   - Raíz del repo: `ALERTAS_LISTO_RAIZ` si está definida (solo la usan los tests); si no, el directorio padre del
     script (`$(cd "$(dirname "$0")/.." && pwd)`).
   - Si falta `<raíz>/group_vars/<servidor>/vars.yml`: `ERROR falta group_vars/<servidor>/vars.yml` a stderr, sale 2.
   - Con `python3 - "$vars" "$secretos" "$servidor" <<'PY'` (heredoc citado): carga `vars.yml` con `yaml.safe_load`; del
     `secretos.sops.yaml` (si existe; si no, conjunto vacío) toma **solo** `set(yaml.safe_load(f) or {})` menos `sops`.
     **Nunca** llama a `sops`, nunca imprime un valor de ninguno de los dos archivos.
   - Imprime, en este orden, una línea por cada condición que falte:
     - `FALTA alertas_envio_activo: true en group_vars/<s>/vars.yml` si no es exactamente `True`;
     - `FALTA alertas_envio_resend_api_key en group_vars/<s>/secretos.sops.yaml (sops edit)`;
     - `FALTA alertas_envio_de en group_vars/<s>/secretos.sops.yaml (sops edit)`;
     - `FALTA alertas_envio_para en group_vars/<s>/secretos.sops.yaml (sops edit)`;
     - y si `resend_api_key` está pero `alertas_envio_resend_api_key` no: `AVISO resend_api_key es la clave del correo de
       Studio; las alertas usan una clave propia de solo envío (README, «Activarlo»)`.
   - Sin ningún `FALTA`: `LISTO las alertas de <s> salen por Resend (make alertas-envio-prueba para probarlo)` y sale 0.
     Con algún `FALTA`: sale 1.
2. `Makefile`: junto a `alertas-envio-prueba` (`:169-172`), con un comentario de una línea:

   ```make
   # Sin descifrar nada: dice qué falta para que las alertas de SERVIDOR salgan del host por Resend (sale 0 si nada).
   alertas-listo:
   	scripts/alertas-listo.sh $(SERVIDOR)
   ```

   `SCRIPTS_SH` ya incluye `scripts/*.sh` (`Makefile:71`): no lo cambies.
3. `README.md`, sección «Envío de alertas por correo»:
   - En el párrafo de **Inmediatas** (`:382-386`): di que la lista efectiva es `alertas_envio_inmediatas` **más**
     `alertas_envio_criticas` (`roles/alertas_envio/vars/main.yml`, no sobrescribible desde `group_vars`), nombra las
     nuevas (islas, `AIDE_ERROR`, `RKHUNTER_ERROR`, `DISCO_LLENO`, `DESPACHADOR_PKI`, `CERT_ERROR`, `OPS_RECHAZO`,
     `OPS_RITMO`, `RESPALDO_PURGA_SOLICITADA`…) y que `tests/alertas-destino.bats` exige clasificar todo tipo nuevo.
   - Agrega un párrafo con este texto literal (puede ir tras «Todo lo demás…»): `**Servidor callado.** El
     RESUMEN_DIARIO sale todos los días a las 08:00 aunque no haya nada que contar. Si el resumen de las 08:00 no llega,
     el servidor (o su envío) está caído: entrar por la VPN y mirarlo. El latido de Uptime Kuma no sirve para esto,
     porque Kuma corre en el mismo servidor.`
   - En «Activarlo (lo hace el dueño)»: antes del paso 1, un paso `0.` que diga `make alertas-listo` (o
     `make alertas-listo SERVIDOR=<servidor>`) lista lo que falta sin descifrar nada; al final del paso 2, la nota:
     `No reutilizar resend_api_key (la clave del correo de Studio): las alertas llevan su propia clave de solo envío.`
     y que, al cargar las tres claves en Contabo, hay que sumar sus nombres a `permitidas` en `tests/multi-servidor.bats`
     (es la línea base de secretos que aprueba el dueño). Tras el paso 3, `make alertas-listo` debe decir `LISTO`.

### Tests de aceptación: `tests/alertas-listo.bats` (nuevo, completo)

```bash
#!/usr/bin/env bats
# IC-08: la compuerta dice qué falta para que las alertas de un servidor salgan del host. Nunca imprime valores.
bats_require_minimum_version 1.5.0
load ayudante

L="$RAIZ/scripts/alertas-listo.sh"

setup() {
  RZ="$BATS_TEST_TMPDIR/repo"
  mkdir -p "$RZ/group_vars/contabo" "$RZ/group_vars/ensayo"
  export ALERTAS_LISTO_RAIZ="$RZ"
  unset SERVIDOR
}

# servidor_completo <nombre>: vars y secretos con todo lo necesario; los valores llevan un marcador que no debe salir.
servidor_completo() {
  printf 'alertas_envio_activo: true\n' > "$RZ/group_vars/$1/vars.yml"
  cat > "$RZ/group_vars/$1/secretos.sops.yaml" <<'EOF'
ansible_become_password: ENC[AES256_GCM,data:SECRETO-NO-SALE-1,type:str]
alertas_envio_resend_api_key: ENC[AES256_GCM,data:SECRETO-NO-SALE-2,type:str]
alertas_envio_de: ENC[AES256_GCM,data:SECRETO-NO-SALE-3,type:str]
alertas_envio_para:
    - ENC[AES256_GCM,data:SECRETO-NO-SALE-4,type:str]
sops:
    version: 3.9.0
EOF
}

sin_valores() { [[ "$output" != *SECRETO-NO-SALE* && "$output" != *ENC\[* ]]; }

@test "alertas-listo: con todo cargado y el envío activo dice LISTO y sale 0" {
  servidor_completo contabo
  run "$L"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$output" = "LISTO las alertas de contabo salen por Resend (make alertas-envio-prueba para probarlo)" ]
  sin_valores
}

@test "alertas-listo: con el envío apagado lo dice y sale 1" {
  servidor_completo contabo
  printf 'alertas_envio_activo: false\n' > "$RZ/group_vars/contabo/vars.yml"
  run "$L" contabo
  [ "$status" -eq 1 ]
  [ "$output" = "FALTA alertas_envio_activo: true en group_vars/contabo/vars.yml" ]
  sin_valores
}

@test "alertas-listo: cada clave que falta en sops sale en su línea, sin descifrar ni imprimir valores" {
  servidor_completo contabo
  for k in alertas_envio_resend_api_key alertas_envio_de alertas_envio_para; do
    servidor_completo contabo
    python3 -c '
import sys, yaml
p, k = sys.argv[1], sys.argv[2]
d = yaml.safe_load(open(p)); d.pop(k)
yaml.safe_dump(d, open(p, "w"))
' "$RZ/group_vars/contabo/secretos.sops.yaml" "$k"
    run "$L" contabo
    [ "$status" -eq 1 ] || { echo "con $k ausente salió $status"; return 1; }
    [ "$output" = "FALTA $k en group_vars/contabo/secretos.sops.yaml (sops edit)" ]
    sin_valores
  done
}

@test "alertas-listo: la clave de Studio (resend_api_key) no sirve para las alertas y lo avisa" {
  printf 'alertas_envio_activo: false\n' > "$RZ/group_vars/contabo/vars.yml"
  printf 'resend_api_key: ENC[AES256_GCM,data:SECRETO-NO-SALE-5,type:str]\nsops:\n    version: 3.9.0\n' \
    > "$RZ/group_vars/contabo/secretos.sops.yaml"
  run "$L"
  [ "$status" -eq 1 ]
  [ "${lines[0]}" = "FALTA alertas_envio_activo: true en group_vars/contabo/vars.yml" ]
  [ "${lines[1]}" = "FALTA alertas_envio_resend_api_key en group_vars/contabo/secretos.sops.yaml (sops edit)" ]
  [ "${lines[2]}" = "FALTA alertas_envio_de en group_vars/contabo/secretos.sops.yaml (sops edit)" ]
  [ "${lines[3]}" = "FALTA alertas_envio_para en group_vars/contabo/secretos.sops.yaml (sops edit)" ]
  [[ "${lines[4]}" == "AVISO resend_api_key es la clave del correo de Studio;"* ]]
  [ "${#lines[@]}" -eq 5 ]
  sin_valores
}

@test "alertas-listo: SERVIDOR elige el servidor; sin secretos.sops.yaml faltan las tres claves" {
  printf 'alertas_envio_activo: true\n' > "$RZ/group_vars/ensayo/vars.yml"
  SERVIDOR=ensayo run "$L"
  [ "$status" -eq 1 ]
  [ "${#lines[@]}" -eq 3 ]
  [[ "$output" == *"FALTA alertas_envio_para en group_vars/ensayo/secretos.sops.yaml (sops edit)"* ]]
}

@test "alertas-listo: servidor inválido o sin vars.yml → 2, sin tocar nada" {
  for s in '../x' 'Contabo' 'a b' '-x' 'contabo/..'; do
    run "$L" "$s"
    [ "$status" -eq 2 ] || { echo "aceptó [$s]"; return 1; }
  done
  run "$L" noexiste
  [ "$status" -eq 2 ]
  [[ "$output" == *"falta group_vars/noexiste/vars.yml"* ]]
}

@test "alertas-listo: con el repo real sale 0 o 1 (nunca 2) y no imprime nada cifrado" {
  unset ALERTAS_LISTO_RAIZ
  run "$L" contabo
  [ "$status" -eq 0 ] || [ "$status" -eq 1 ]
  sin_valores
  run ! grep -rqE 'sops +(-d|--decrypt|decrypt|exec)' "$L"
}

@test "Makefile y README: make alertas-listo, la clave propia de alertas y la señal de servidor callado" {
  grep -qx 'alertas-listo:' Makefile
  grep -qxF $'\tscripts/alertas-listo.sh $(SERVIDOR)' Makefile
  grep -qF 'make alertas-listo' README.md
  grep -qF 'No reutilizar resend_api_key' README.md
  grep -qF 'Si el resumen de las 08:00 no llega' README.md
  grep -qF 'alertas_envio_criticas' README.md
  grep -qF 'tests/alertas-destino.bats' README.md
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic08-alertas-salen-r2 2 --rojo '~/bin/carga-segura ic08-alertas-salen-t2 -- env PATH=/usr/bin:$PATH bats tests/alertas-listo.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic08-alertas-salen-r2 2 '~/bin/carga-segura ic08-alertas-salen-t2 -- env PATH=/usr/bin:$PATH bats tests/alertas-listo.bats'
```

Commit: `git commit --only -- scripts/alertas-listo.sh Makefile README.md tests/alertas-listo.bats`.

## Tarea 3: lint y suite del carril

Sin código nuevo: corre lint y la suite de lo que toca el carril y corrige lo que salga **dentro de los archivos de
este plan**. Si algo falla fuera de ellos (p. ej. `tests/multi-servidor.bats`, roto en `main` por la línea base de
secretos), no lo arregles: anótalo en el commit.

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic08-alertas-salen-r2 3 '~/bin/carga-segura ic08-alertas-salen-t3 -- bash -c '\''shellcheck scripts/alertas-listo.sh roles/alertas_envio/files/alerta-enviar && yamllint -s roles/alertas_envio/vars/main.yml && PATH=/usr/bin:$PATH bats tests/alertas-destino.bats tests/alertas-listo.bats tests/alertas-envio.bats'\'''
```

Solo los archivos que toca el carril. `make shellcheck` y `yamllint` del repo entero, y los bats de regresión
`tests/alertas.bats` y `tests/monitoreo.bats`, los comprueba el CI del PR (job Tests).

Commit (solo si hubo correcciones): `git commit --only -- <rutas corregidas>`.

## Verificación final

Se conserva la comprobación liviana de alcance (los archivos que el carril no debe tocar), antes de los tres comandos:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic08-alertas-salen-r2 final '~/bin/carga-segura ic08-alertas-salen-tfinal -- bash -c '\''git diff --stat origin/main...HEAD -- . ":!.superpowers" && ! git diff --name-only origin/main...HEAD | grep -E "^(group_vars/|tests/multi-servidor.bats)"'\'''
```

Y después, EXACTAMENTE estos tres comandos:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic08-alertas-salen-r2 final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic08-alertas-salen-r2 final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic08-alertas-salen-r2 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

- El tercero lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los dos escáneres.
- `make shellcheck`, `yamllint` y la suite bats completa del repo los comprueba el CI del PR (job Tests).

## Fuera de alcance

- **Encender el envío en Contabo** (`alertas_envio_activo: true` en `group_vars/contabo/vars.yml`), crear la clave de
  Resend de solo envío y cargar `alertas_envio_resend_api_key`, `alertas_envio_de` y `alertas_envio_para` con
  `sops edit`, sumar esos nombres a `permitidas` en `tests/multi-servidor.bats`, `make apply TAGS=alertas-envio VIA=vpn`
  y `make alertas-envio-prueba`: lo hace César (runbook del README, compuerta `make alertas-listo`).
- Un receptor de latidos **fuera** de Contabo (Kuma u otro en otra máquina): el latido actual va al Kuma del mismo
  servidor. Elegir dónde vive (sin mezclar entidades en el Xeon) es decisión de César; mientras tanto, la señal es el
  `RESUMEN_DIARIO` que no llega.
- Encender Uptime Kuma (`monitoreo_activo`) o su latido.
- Reutilizar `resend_api_key` (Studio) para las alertas.
- IC-11 (`alerta-contenedores` sin los dockerd de las islas) e IC-14 (AIDE sin `/opt/hefesto` ni islas): otros carriles.
- La línea base de `tests/multi-servidor.bats` (roja en `main`; la mueve el carril `respaldos-encender`).
- Push, PR, `make apply`, `make check`, sops, `.env`, conexión a Contabo.

PLAN_LISTO
