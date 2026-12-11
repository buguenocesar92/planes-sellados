# reporte r3 (opción B)
ansible: ansible-playbook [core 2.21.6]

## Tarea 1 (r3, opción B)
M	README.md
M	docs/runbook-v6-doctor-gw.md
M	scripts/chequeo-externo-instalar.sh
A	scripts/chequeo-externo.objetivos
M	scripts/chequeo-externo.sh
+@test "todo sano: ningun aviso y los estados de portal y calify quedan up" {
+@test "cada objetivo se pide con su propia URL como argumento separado" {
+@test "codigo esperado distinto de 200 (control 404) es sano; otro codigo es fallo" {
+@test "palabra: 200 sin la palabra en el cuerpo es fallo palabra_ausente; con la palabra es sano" {
+@test "TLS: certificado que vence en menos de 14 dias avisa por objetivo con el plazo de 14 dias" {
+@test "TLS: sin conexion al 443 cuenta como fallo y nombra el host de Hefesto" {
+@test "el token del canal ntfy no aparece en ningun argumento de curl ni en el log" {
+@test "configuracion invalida: sale con 2, dice el motivo y no llama a curl" {
+@test "veto: un objetivo con kraftdo (cualquier mayuscula) hace salir con 2 sin chequear nada" {
+@test "objetivos versionados: validos, sin kraftdo y con cada isla de islas/*.yml que tiene dominio" {
+@test "lo que vigila el chequeo no contiene kraftdo (script, instalador, objetivos, stub y sección del README)" {
+@test "instalador: escribe solo bajo HOME (binario, objetivos, unidades), Description de Hefesto, sin secretos" {
+@test "chequeo externo: el README describe los objetivos de Hefesto y ya no dice que esta desfasado" {
+@test "chequeo externo: el script ya no trae valores por omision de KraftDo y lee la lista de objetivos" {
 tests/chequeo-externo.bats         | 230 +++++++++++++++++++++++++++++--------
 tests/documentacion-desfasada.bats |  14 +--
 tests/stubs/chequeo-curl           |  48 +++++---
 3 files changed, 221 insertions(+), 71 deletions(-)
not ok 1 todo sano: ningun aviso y los estados de portal y calify quedan up
not ok 2 cada objetivo se pide con su propia URL como argumento separado
not ok 3 un solo fallo no avisa (antirrebote)
not ok 4 dos fallos seguidos: up a down avisa una vez por notify-send y ntfy
not ok 6 down a up avisa la recuperacion una vez y reinicia la cuenta
not ok 7 un exito entre dos fallos reinicia la cuenta (no cuenta como seguidos)
not ok 8 codigo esperado distinto de 200 (control 404) es sano; otro codigo es fallo
not ok 9 palabra: 200 sin la palabra en el cuerpo es fallo palabra_ausente; con la palabra es sano
not ok 10 TLS: certificado que vence en menos de 14 dias avisa por objetivo con el plazo de 14 dias
not ok 11 TLS: sin conexion al 443 cuenta como fallo y nombra el host de Hefesto
not ok 15 configuracion invalida: sale con 2, dice el motivo y no llama a curl
not ok 16 veto: un objetivo con kraftdo (cualquier mayuscula) hace salir con 2 sin chequear nada
not ok 17 objetivos versionados: validos, sin kraftdo y con cada isla de islas/*.yml que tiene dominio
not ok 18 lo que vigila el chequeo no contiene kraftdo (script, instalador, objetivos, stub y sección del README)
not ok 23 instalador: escribe solo bajo HOME (binario, objetivos, unidades), Description de Hefesto, sin secretos
not ok 26 O7: caida del sitio o del nodo (kuma) va urgent; una isla, un TLS o una recuperacion van default
not ok 27 O7: CHEQUEO_URGENTE cambia que componentes despiertan y un valor raro sale con 2
not ok 28 vigilante: tras una pasada completa hace UN ping con la URL por stdin, nunca en argv ni en el log
not ok 30 vigilante: con la configuracion de objetivos invalida no hay ping (Healthchecks avisa por plazo vencido)
not ok 31 vigilante: archivo ilegible, invalido o ping fallido quedan en el log sin la URL y la salida es 0
not ok 32 instalador: servicio con prioridad baja y tope de memoria; timer cada minuto
not ok 34 instalador: comandos e instalar terminan en 30 s y no se llaman a sí mismos
not ok 39 chequeo externo: el README describe los objetivos de Hefesto y ya no dice que esta desfasado
not ok 40 chequeo externo: el script ya no trae valores por omision de KraftDo y lee la lista de objetivos
probatorio: todo sano: ningun aviso y los estados de portal y calify quedan up
probatorio: cada objetivo se pide con su propia URL como argumento separado
probatorio: codigo esperado distinto de 200 (control 404) es sano; otro codigo es fallo
probatorio: palabra: 200 sin la palabra en el cuerpo es fallo palabra_ausente; con la palabra es sano
probatorio: TLS: certificado que vence en menos de 14 dias avisa por objetivo con el plazo de 14 dias
probatorio: TLS: sin conexion al 443 cuenta como fallo y nombra el host de Hefesto
probatorio: configuracion invalida: sale con 2, dice el motivo y no llama a curl
probatorio: veto: un objetivo con kraftdo (cualquier mayuscula) hace salir con 2 sin chequear nada
probatorio: objetivos versionados: validos, sin kraftdo y con cada isla de islas/*.yml que tiene dominio
probatorio: lo que vigila el chequeo no contiene kraftdo (script, instalador, objetivos, stub y sección del README)
probatorio: instalador: escribe solo bajo HOME (binario, objetivos, unidades), Description de Hefesto, sin secretos
probatorio: chequeo externo: el README describe los objetivos de Hefesto y ya no dice que esta desfasado
probatorio: chequeo externo: el script ya no trae valores por omision de KraftDo y lee la lista de objetivos

## Tarea 2 (r3, opción B)
M	README.md
M	scripts/chequeo-externo-instalar.sh
M	scripts/chequeo-externo.sh
+@test "O7: caida del sitio o del nodo (kuma) va urgent; una isla, un TLS o una recuperacion van default" {
+@test "O7: CHEQUEO_URGENTE cambia que componentes despiertan y un valor raro sale con 2" {
+@test "vigilante: tras una pasada completa hace UN ping con la URL por stdin, nunca en argv ni en el log" {
+@test "vigilante: sin archivo configurado no hay ping" {
+@test "vigilante: con la configuracion de objetivos invalida no hay ping (Healthchecks avisa por plazo vencido)" {
+@test "vigilante: archivo ilegible, invalido o ping fallido quedan en el log sin la URL y la salida es 0" {
+@test "instalador: servicio con prioridad baja y tope de memoria; timer cada minuto" {
+@test "instalador: comandos explica el vigilante de Healthchecks sin ninguna URL real" {
 tests/chequeo-externo.bats | 101 +++++++++++++++++++++++++++++++++++++++++++++
 1 file changed, 101 insertions(+)
not ok 26 O7: caida del sitio o del nodo (kuma) va urgent; una isla, un TLS o una recuperacion van default
not ok 27 O7: CHEQUEO_URGENTE cambia que componentes despiertan y un valor raro sale con 2
not ok 28 vigilante: tras una pasada completa hace UN ping con la URL por stdin, nunca en argv ni en el log
not ok 31 vigilante: archivo ilegible, invalido o ping fallido quedan en el log sin la URL y la salida es 0
probatorio: O7: caida del sitio o del nodo (kuma) va urgent; una isla, un TLS o una recuperacion van default
probatorio: O7: CHEQUEO_URGENTE cambia que componentes despiertan y un valor raro sale con 2
probatorio: vigilante: tras una pasada completa hace UN ping con la URL por stdin, nunca en argv ni en el log
probatorio: vigilante: archivo ilegible, invalido o ping fallido quedan en el log sin la URL y la salida es 0

## Tarea 3 (r3, opción B)
M	README.md
M	docs/dominio-hefesto-studio.md
M	roles/respaldos/defaults/main.yml
M	roles/respaldos/files/respaldo
M	roles/respaldos/templates/general.env.j2
+@test "calendario del respaldo: cada 6 horas con aleatorio de 30 min" {
+@test "systemd acepta el calendario y dispara cuatro veces por dia" {
+@test "general.env lleva RESPALDOS_MAX_HORAS del default" {
+@test "respaldo lee RESPALDOS_MAX_HORAS y conserva 26 como valor por omision" {
+@test "politica: cada plan conserva las 4 ultimas copias ademas de sus diarios, semanales y mensuales" {
 tests/respaldos-6h.bats  | 39 +++++++++++++++++++++++++++++++++++++++
 tests/respaldos-rol.bats |  2 +-
 tests/respaldos.bats     |  7 ++++---
 3 files changed, 44 insertions(+), 4 deletions(-)
not ok 1 calendario del respaldo: cada 6 horas con aleatorio de 30 min
not ok 3 general.env lleva RESPALDOS_MAX_HORAS del default
not ok 5 politica: cada plan conserva las 4 ultimas copias ademas de sus diarios, semanales y mensuales
not ok 27 forget: la política sale del plan (básico 7d, intermedio 7d+4s, premium 7d+4s+3m) y siempre con --prune
not ok 80 plantillas: backup diario, forget y check semanales con jitter; Hetzner con --backend hetzner
probatorio: calendario del respaldo: cada 6 horas con aleatorio de 30 min
probatorio: general.env lleva RESPALDOS_MAX_HORAS del default
probatorio: politica: cada plan conserva las 4 ultimas copias ademas de sus diarios, semanales y mensuales

## Tarea 4 (r3, opción B)
M	Makefile
M	README.md
M	group_vars/contabo/vars.yml
M	roles/monitoreo/defaults/main.yml
M	roles/monitoreo/tasks/validar.yml
A	scripts/monitoreo-listo.sh
+@test "todo listo con el latido apagado: LISTO, aviso del paso 2 y salida 0" {
+@test "kuma apagado o digest sin verificar: una linea FALTA por cada cosa y salida 1" {
+@test "latido encendido sin la push URL en sops: FALTA; con la clave: LISTO; nunca imprime valores" {
+@test "servidor invalido o inexistente: salida 2" {
+@test "contabo: el repo NO enciende Kuma (lo hace Cesar), latido apagado y digest pendiente de verificar (critica H1)" {
+@test "rol: validar rechaza monitoreo_activo sin el digest verificado y lo acepta verificado (critica H1)" {
+@test "runbook: tras el encendido, el primer paso es crear la cuenta de administrador de Kuma" {
+@test "make monitoreo-listo usa el script y por omision mira contabo" {
 tests/monitoreo-listo.bats | 95 ++++++++++++++++++++++++++++++++++++++++++++++
 tests/monitoreo.bats       |  6 ++-
 2 files changed, 99 insertions(+), 2 deletions(-)
not ok 1 todo listo con el latido apagado: LISTO, aviso del paso 2 y salida 0
not ok 2 kuma apagado o digest sin verificar: una linea FALTA por cada cosa y salida 1
not ok 3 latido encendido sin la push URL en sops: FALTA; con la clave: LISTO; nunca imprime valores
not ok 4 servidor invalido o inexistente: salida 2
not ok 5 contabo: el repo NO enciende Kuma (lo hace Cesar), latido apagado y digest pendiente de verificar (critica H1)
not ok 6 rol: validar rechaza monitoreo_activo sin el digest verificado y lo acepta verificado (critica H1)
not ok 7 runbook: tras el encendido, el primer paso es crear la cuenta de administrador de Kuma
not ok 8 make monitoreo-listo usa el script y por omision mira contabo
probatorio: todo listo con el latido apagado: LISTO, aviso del paso 2 y salida 0
probatorio: kuma apagado o digest sin verificar: una linea FALTA por cada cosa y salida 1
probatorio: latido encendido sin la push URL en sops: FALTA; con la clave: LISTO; nunca imprime valores
probatorio: servidor invalido o inexistente: salida 2
probatorio: contabo: el repo NO enciende Kuma (lo hace Cesar), latido apagado y digest pendiente de verificar (critica H1)
probatorio: rol: validar rechaza monitoreo_activo sin el digest verificado y lo acepta verificado (critica H1)
probatorio: runbook: tras el encendido, el primer paso es crear la cuenta de administrador de Kuma
probatorio: make monitoreo-listo usa el script y por omision mira contabo

## Tarea 5 (r3, opción B)
Tarea 5: bats --count tenants-host = 82 sin filtro, 81 con filtro
M	README.md
M	roles/tenants_host/defaults/main.yml
M	roles/tenants_host/files/hefesto-deriva
M	roles/tenants_host/handlers/main.yml
A	roles/tenants_host/tasks/deriva.yml
M	roles/tenants_host/tasks/main.yml
M	roles/tenants_host/templates/deriva.conf.j2
+@test "por omision la guarda independiente esta apagada y contabo no la enciende" {
+@test "deriva.conf: sin host de tenants DETENER=0 aunque detener sea true; con host de tenants, 1" {
+@test "deriva.yml instala script, directorios, conf y unidades, y habilita guarda y barrido" {
+@test "main.yml incluye deriva.yml en el modo completo y en el solo-aviso, con condiciones excluyentes" {
+@test "las tareas de la guarda ya no estan duplicadas a mano en main.yml" {
+@test "apagada del todo: un bloque retira guarda y barrido sin fallar si no existen" {
+@test "el modo solo-aviso exige la biblioteca de alertas y /run/hefesto antes de incluir deriva.yml" {
+@test "H2: la marca deriva.solo-aviso fuerza DETENER=0 aunque falte deriva.conf o diga DETENER=1" {
+@test "H2: deriva.yml pone la marca solo sin host de tenants y la quita en el modo completo" {
+@test "H2: el handler que reinicia la guarda tambien corre en el modo solo-aviso" {
 tests/deriva-solo-aviso.bats | 158 +++++++++++++++++++++++++++++++++++++++++++
 tests/tenants-host.bats      |  12 ++--
 2 files changed, 165 insertions(+), 5 deletions(-)
not ok 1 por omision la guarda independiente esta apagada y contabo no la enciende
not ok 2 deriva.conf: sin host de tenants DETENER=0 aunque detener sea true; con host de tenants, 1
not ok 3 deriva.yml instala script, directorios, conf y unidades, y habilita guarda y barrido
not ok 4 main.yml incluye deriva.yml en el modo completo y en el solo-aviso, con condiciones excluyentes
not ok 5 las tareas de la guarda ya no estan duplicadas a mano en main.yml
not ok 6 apagada del todo: un bloque retira guarda y barrido sin fallar si no existen
not ok 7 el modo solo-aviso exige la biblioteca de alertas y /run/hefesto antes de incluir deriva.yml
not ok 8 H2: la marca deriva.solo-aviso fuerza DETENER=0 aunque falte deriva.conf o diga DETENER=1
not ok 9 H2: deriva.yml pone la marca solo sin host de tenants y la quita en el modo completo
not ok 10 H2: el handler que reinicia la guarda tambien corre en el modo solo-aviso
not ok 114 deriva: el rol instala el script, su configuración y las unidades, y las habilita con tenants_host activo
probatorio: por omision la guarda independiente esta apagada y contabo no la enciende
probatorio: deriva.conf: sin host de tenants DETENER=0 aunque detener sea true; con host de tenants, 1
probatorio: deriva.yml instala script, directorios, conf y unidades, y habilita guarda y barrido
probatorio: main.yml incluye deriva.yml en el modo completo y en el solo-aviso, con condiciones excluyentes
probatorio: las tareas de la guarda ya no estan duplicadas a mano en main.yml
probatorio: apagada del todo: un bloque retira guarda y barrido sin fallar si no existen
probatorio: el modo solo-aviso exige la biblioteca de alertas y /run/hefesto antes de incluir deriva.yml
probatorio: H2: la marca deriva.solo-aviso fuerza DETENER=0 aunque falte deriva.conf o diga DETENER=1
probatorio: H2: deriva.yml pone la marca solo sin host de tenants y la quita en el modo completo
probatorio: H2: el handler que reinicia la guarda tambien corre en el modo solo-aviso

## Tarea 6 (r3, opción B)
M	README.md
A	docs/operacion-continuidad.md
A	docs/plantillas/aviso-brecha.md
A	docs/plantillas/posmortem.md
+@test "existen las diez secciones con sus encabezados exactos" {
+@test "O1: 99,5 %, RPO de 6 h en los tres planes y el RTO de Premium sin publicar" {
+@test "O4 y O6: otra cuenta en COMPLIANCE; aviso de brecha en 24 h e informe en 48 h con su plantilla" {
+@test "O7: solo plataforma caida o riesgo de perdida de datos despiertan, con la prioridad urgent" {
+@test "Cloudflare: declara DNS, WAF, tunel y R2 en una sola cuenta y que pasa si cae" {
+@test "ningun texto del repo promete restauracion a un punto en el tiempo" {
+@test "las plantillas advierten que no llevan datos de clientes" {
 tests/operacion-continuidad.bats | 63 ++++++++++++++++++++++++++++++++++++++++
 1 file changed, 63 insertions(+)
not ok 1 existen las diez secciones con sus encabezados exactos
not ok 2 O1: 99,5 %, RPO de 6 h en los tres planes y el RTO de Premium sin publicar
not ok 3 O4 y O6: otra cuenta en COMPLIANCE; aviso de brecha en 24 h e informe en 48 h con su plantilla
not ok 4 O7: solo plataforma caida o riesgo de perdida de datos despiertan, con la prioridad urgent
not ok 5 Cloudflare: declara DNS, WAF, tunel y R2 en una sola cuenta y que pasa si cae
not ok 7 las plantillas advierten que no llevan datos de clientes
probatorio: existen las diez secciones con sus encabezados exactos
probatorio: O1: 99,5 %, RPO de 6 h en los tres planes y el RTO de Premium sin publicar
probatorio: O4 y O6: otra cuenta en COMPLIANCE; aviso de brecha en 24 h e informe en 48 h con su plantilla
probatorio: O7: solo plataforma caida o riesgo de perdida de datos despiertan, con la prioridad urgent
probatorio: Cloudflare: declara DNS, WAF, tunel y R2 en una sola cuenta y que pasa si cae
probatorio: las plantillas advierten que no llevan datos de clientes

## Tarea 8 (r3, opción B)
+@test "instalador: comandos e instalar terminan en 30 s y no se llaman a sí mismos" {
+@test "instalador: la sonda detecta un instalador que se llama a sí mismo" {
 tests/chequeo-externo.bats                         | 30 ++++++++++++++++++++++
 .../fixtures/chequeo-externo/instalar-recursivo.sh |  8 ++++++
 2 files changed, 38 insertions(+)
not ok 6 instalador: la sonda detecta un instalador que se llama a sí mismo
probatorio: instalador: la sonda detecta un instalador que se llama a sí mismo
 .gitignore                                         |   3 +
 .sops.yaml                                         |   6 +
 Makefile                                           |  18 +-
 README.md                                          | 109 +++++--
 docs/URLS-Y-COMODIN.md                             |   4 +-
 docs/borde-hefesto.md                              |   2 +-
 docs/dominio-hefesto-studio.md                     |  24 +-
 docs/islas-hefesto-ejemplo.yml                     |   2 +-
 docs/lista-produccion-hefesto.md                   |   8 +-
 docs/operacion-continuidad.md                      |  93 ++++++
 docs/plantillas/aviso-brecha.md                    |  28 ++
 docs/plantillas/dedicado/vars.yml                  |   6 +-
 docs/plantillas/posmortem.md                       |  35 ++
 docs/plantillas/vigia/vars.yml.ejemplo             |  20 ++
 docs/recuperacion-perdida-contabo.md               |  70 ++++
 docs/rotacion-secretos.md                          |  20 +-
 docs/runbook-isla-calify.md                        |   4 +-
 docs/runbook-v6-doctor-gw.md                       |  11 +-
 docs/secretos-pruebas.md                           |   2 +-
 docs/vigia.md                                      | 104 ++++++
 group_vars/contabo/vars.yml                        |  10 +
 playbooks/vigia.yml                                |  14 +
 recuperacion/LEEME.md                              |  14 +
 recuperacion/llaves.ejemplo.yaml                   |  23 ++
 roles/monitoreo/defaults/main.yml                  |  24 ++
 roles/monitoreo/files/monitoreo-latido             |   4 +-
 roles/monitoreo/tasks/main.yml                     |  31 ++
 roles/monitoreo/tasks/validar.yml                  |  66 +++-
 roles/monitoreo/templates/Caddyfile.publico.j2     |  23 ++
 roles/monitoreo/templates/compose.yml.j2           |  31 ++
 roles/monitoreo/templates/latido.service.j2        |   3 +-
 roles/respaldos/defaults/main.yml                  |  12 +-
 roles/respaldos/files/respaldo                     |  11 +-
 roles/respaldos/tasks/main.yml                     |   2 +-
 roles/respaldos/templates/general.env.j2           |   1 +
 roles/tenants_host/defaults/main.yml               |   6 +-
 roles/tenants_host/files/hefesto-deriva            |   4 +-
 roles/tenants_host/handlers/main.yml               |   2 +-
 roles/tenants_host/tasks/deriva.yml                |  81 +++++
 roles/tenants_host/tasks/main.yml                  | 105 ++++--
 roles/tenants_host/templates/deriva.conf.j2        |   2 +-
 scripts/chequeo-externo-instalar.sh                |  28 +-
 scripts/chequeo-externo.objetivos                  |   9 +
 scripts/chequeo-externo.sh                         | 135 ++++++--
 scripts/monitoreo-listo.sh                         |  39 +++
 scripts/nuevo-servidor.sh                          |   2 +-
 scripts/recuperacion-listo.sh                      | 106 ++++++
 tests/chequeo-externo.bats                         | 361 ++++++++++++++++++---
 tests/deriva-solo-aviso.bats                       | 158 +++++++++
 tests/documentacion-desfasada.bats                 |  14 +-
 .../fixtures/chequeo-externo/instalar-recursivo.sh |   8 +
 tests/monitoreo-listo.bats                         |  95 ++++++
 tests/monitoreo-publico.bats                       |  92 ++++++
 tests/monitoreo-receptor-externo.bats              |  75 +++++
 tests/monitoreo.bats                               |   6 +-
 tests/operacion-continuidad.bats                   |  63 ++++
 tests/recuperacion-llaves.bats                     | 213 ++++++++++++
 tests/respaldos-6h.bats                            |  39 +++
 tests/respaldos-rol.bats                           |   2 +-
 tests/respaldos.bats                               |   7 +-
 tests/stubs/chequeo-curl                           |  48 ++-
 tests/tenants-host.bats                            |  12 +-
 tests/vigia.bats                                   | 101 ++++++
 63 files changed, 2410 insertions(+), 241 deletions(-)
