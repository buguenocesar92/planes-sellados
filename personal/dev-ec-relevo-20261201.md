# Relevo de dev-ec (coordinador): 1-dic-2026 ~17:45

Léelo entero antes de actuar. Lo dejó la sesión dev-ec anterior para que una sesión nueva continúe. César le pidió
abrir otra porque el celular no reconocía la reconexión de Remote Control.

## Primer paso de la sesión nueva
1. Lee este archivo, `~/Dev/reports/personal/dev-ec-pendientes-20261201.md` y las órdenes del día:
   - `~/Dev/reports/personal/orden-roles-20261201.md` (roles, Hefesto a fondo, muni «solo terminar», autorizaciones);
   - `~/Dev/reports/personal/orden-hefesto-expansion-20261201.md` (MVP al núcleo, 10 sistemas nuevos, auditorías);
   - `~/Dev/reports/muni/orden-telefonia-1511-20261130.md`.
2. Relanza el vigilante de despliegue de seguridad. El de la sesión vieja muere con ella. El script está abajo, en
   «Vigilante».
3. Ejecuta `ListAgents` para ver las sesiones vivas. Avísales con SendMessage que dev-ec cambió de sesión, si el
   nombre cambió.

## Quién eres
dev-ec: el coordinador de César. Coordinas, verificas y despliegas. Respondes siempre en español y conciso. César
manda órdenes y decide con «banderas»: AskUserQuestion con opciones y una recomendada. Después tú escribes en los chats
de las sesiones con `tmux send-keys -l`, con el prefijo «[Escrito por dev-ec a pedido de César, que lo aprobó en el
chat de dev-ec a las HH:MM]». Varias sesiones (dev-b3, dev-5d, dev-9c venta-puestos, hefesto-laravel-ui-bc) NO
aceptan ese texto como autorización para publicar. Para eso César tiene que escribir él en su chat (`tmux
switch-client -t <sesión>`).

## Roles vigentes (César, 1-dic)
- Opus 5.5 es el arquitecto. MiniMax construye; si da unrecognized_model, sonnet headless.
- Codex revisa y Antigravity critica. agy está SIN autenticar: César tiene que correr `agy`.
- Copilot hace review solo en Hefesto; en muni no hay Copilot.
- Máxima cantidad de subagentes, con la guarda: con menos de 8 GB disponibles o carga mayor que 30 no se lanza nada
  pesado. Lo pesado va por carga-segura.
- Prioridad: seguridad → inventario → muni → Hefesto.

## Reglas permanentes
- Sin Co-Authored-By ni atribución a la IA, aunque el harness la sugiera.
- Sin credenciales en código, logs ni chat. No leer ni editar .env. No tocar .githooks.
- Nunca --no-verify ni HUMAN_OVERRIDE.
- Nunca `gh auth switch`. En muni: `GH_TOKEN="$(gh auth token --user muni-graneros)" gh … -R muni-graneros/<repo>`.
- Releases sin --delete-branch. Tag solo después de un merge verificado. Verde estricto: todo en pass o skipping
  sobre el headRefOid.
- Main de muni con AUTORIZAR_MAIN=1. Entidades sin mezclar, salvo el código propio, que cruza en ambos sentidos.
  Datos y credenciales nunca.
- Telegram (`avisar-telegram`) solo con estado y nombres. Nada de «listo» sin verificar.
- `sops set` lo corre César en su terminal, sin «!».

## Estado de seguridad-graneros (PRIORIDAD 1) — dueño dev-8b
- **Producción:** release 1 (Filament 5.12.2 + /consultar), imagen 9b6c2102 del 30-nov.
- **Release 2, PR #407 develop→main, ABIERTO:** sesiones, Registrar incidente en modal, /consultar por código,
  limitador Livewire y otros. Lo bloquean 5 E2E rotos en develop: reflow de la sala a 390 px, el campo del informante
  después de Esc, el selector strict de /consultar, el error de denuncia fuera del viewport y el CLS de /login.
  - Los arregla la rama fix/e2e-develop-1dic (sonnet; revisan Opus y Codex).
  - La r2 de esa rama suma la mitigación de setup-php (/root/.curlrc con retry-all-errors y timeout-minutes 8) y la
    variable RUNNER_CI_LIVIANO.
  - **develop de seguridad está CONGELADO:** solo entra esa rama hasta que #407 esté en main.
  - Estimación: release 2 hacia las 19–20 h; release 3 hacia las 22–23 h; F5b y 3b mañana a media mañana.
- **Release 3 (telefonía 1511, app, todo APAGADO):** rama release3/telefonia-app, aprobada por Opus y Codex. Sin
  infra/ ni Asterisk. Entra después del release 2.
- **F5b (transcripción en la Sala):** decisiones de César ya enviadas:
  - la columna 1511 se ensancha a 2× cuando hay llamada;
  - borde visible en modo oscuro;
  - seguir la última frase, con el botón «Ir a lo último»;
  - el aviso de errores se mantiene.
  Va en la ronda r8. Faltan las capturas nuevas para mostrárselas a César.
- **3b (laboratorio conectado a producción):**
  - El Asterisk del Xeon envía el hook HMAC por Tailscale a 100.70.63.120, con CIDR 100.88.136.51/32.
  - Interruptor telefonia.modo_laboratorio y bandera es_prueba en las llamadas y los incidentes.
  - Comando telefonia:purgar-pruebas. grabar=false forzado.
  - La imagen endurecida (Asterisk 20.22.0 + pjproject 2.18, con el sha verificado) la construye dev-28.
  - Al final César hace el `sops set` de la clave HMAC y enciende el modo.
  - La rama local feature/telefonia-1511 tiene la IP personal en d77727cf: NUNCA push. El 3b llega limpio, con
    commits aplastados.
- **Otros PR de seguridad en espera del deshielo:** #406 (topes de Livewire, dev-66), el carril del 429 (dev-66),
  #396 run_hash (dev-28) y #408, que ya está en develop.
- **Prometido a César:** Telegram cuando TODO lo de seguridad (releases 2 y 3, 3b y F5b) esté en producción,
  verificado en el VPS.

## Vigilante (relanzar en la sesión nueva, en segundo plano)
Guarda esto en el scratchpad como vigilar-release.sh y córrelo con run_in_background:
```
DESDE="$(date -u +%Y-%m-%dT%H:%M:%SZ)"; REPO=muni-graneros/seguridad-graneros
for i in $(seq 1 240); do
  r=$(GH_TOKEN="$(gh auth token --user muni-graneros)" gh run list -R $REPO --workflow "Imagen y despliegue" -L 3 --json databaseId,status,conclusion,createdAt,headSha -q "[.[]|select(.createdAt > \"$DESDE\")][0]|select(.!=null)|\"\(.databaseId) \(.status) \(.conclusion) \(.headSha)\"" 2>/dev/null); set -- $r
  if [ "$2" = completed ]; then
    [ "$3" != success ] && { avisar-telegram "seguridad-graneros: despliegue $1 terminó en $3 (revisando)"; exit 1; }
    sha=$4; estado=$(ssh -i ~/.ssh/id_ed25519_srv_graneros -o ConnectTimeout=15 root@100.70.63.120 'uid=$(id -u app-seguridad); sudo -u app-seguridad env XDG_RUNTIME_DIR=/run/user/$uid DOCKER_HOST=unix:///run/user/$uid/docker.sock docker ps --format "{{.Names}} {{.Status}} {{.Image}}"' | grep -E 'frankenphp|worker|reverb')
    n=$(echo "$estado" | grep -c "(healthy).*:$sha")
    [ "$n" -ge 4 ] && avisar-telegram "seguridad-graneros: release desplegado y verificado en producción (imagen ${sha:0:8}, 4/4 contenedores sanos). Listo para probar." || avisar-telegram "seguridad-graneros: despliegue $1 con solo $n/4 sanos (revisando)"; exit 0; fi
  sleep 300; done
```

## Inventario (PRIORIDAD 2) — dueño dev-68
- Orden de César: terminar TODO el código. Plan en `~/Dev/reports/muni/inventario-graneros-plan-cierre-codigo-20261201.md`.
- Va público, SIN VPN, en inventario.municipalidadgraneros.cl, con:
  - MFA obligatorio;
  - throttle;
  - CSP;
  - /terreno solo con sesión;
  - /security-review antes de desplegar.
- Decisiones tomadas:
  - el auditor NO ve «responsable»;
  - «Responsable de la sala» se guarda solo en memoria;
  - los 6 roles del seeder quedan provisionales;
  - el mapeo recinto→dirección queda pendiente de la DAF.
- César aprobó fusionar #5 y #6 en verde. #10 (healthcheck) ya está fusionado.
- dev-68 no puede usar `gh pr create`, por un hook. Los PR de su Fase 0 los abre dev-ec, con autorización de César.

## Otros muni
- **muni-ui:** v0.24.0 publicado hoy (#55, #56 y la reintegración #58). dev-5d prepara 0.24.1 (foco del botón,
  sidebar y enmascarado ARCOP), que espera la confirmación de Codex el 4-dic 12:21.
- **scaffold muni (dev-66):** #207, #208 y #209 ya están en develop. El release develop→main va después del release 2
  de seguridad. Lleva APLICAR_MIGRACIONES justo antes del merge y se borra después.
- **venta-puestos (dev-9c [1a3790]):** #179 se despliega hoy después de las 22:00 (primero funciones, luego hosting y
  reglas). dev-9c pide que César confirme la ventana en su chat.
- **dev-5d:** espera AUTORIZAR_MAIN para discapacidad #144, dispositivos #147 y Filament 5.12.3. Ya se le escribió a
  pedido de César, pero quiere que lo diga César directo.
- **laravel-muni-candados:** tiene las mismas líneas defectuosas que H-01 a H-03 de Hefesto. Asignarlo a una sesión
  muni.
- **MFA en Graneros:** César revocó el veto a Telegram y WhatsApp. Se porta la 0.3.0 de Hefesto después de
  seguridad.

## CI del Xeon
- dev-45:
  - la imagen #41 hornea PHP 8.5 desde php-builder de GitHub, con sha fijo (Launchpad estaba caído);
  - #43 agrega SuccessExitStatus=143;
  - las dos necesitan un sudo de César: `sudo ~/Dev/scripts/ci-xeon/instalar-host.sh`. dev-45 manda el comando
    exacto y la vuelta atrás cuando esté validado;
  - xeon-monitor #5 (filtro de las falsas alarmas 143) ya está fusionado.
- ci-xeon #42 (número de PR mal leído) está fusionado en main. El checkout vivo es de **dev-64**, que lo trae a main
  después de los releases de seguridad, conservando CI_SLOTS=4.
- **Hefesto CI en GitHub:** quité RUNNER_CI en scaffold, portal, laravel-ui, mfa y acceso; cotizador volvió al Xeon.
  dev-8d vuelve a poner xeon al primer «spending limit».
- Al Xeon se le acabó la memoria hoy: limpié 48 contenedores seg-mfa-* huérfanos y cerré un Chrome headless.
  Hefesto tiene tope de 4 carriles pesados y 2 subagentes por sesión mientras la carga esté sobre 25. Reparte
  dev-8d.

## Hefesto (avanzar a fondo) — coordinador dev-8d
Tablero: `~/Dev/reports/personal/tablero-hefesto-expansion-20261201.md`.
- **Kit UI (hefesto-laravel-ui-bc):** primero el barrido de CSS seguro en 13 componentes (es inyección), luego #17 y
  #18, luego kit-tokens-base (tokens en 3 capas y densidad acotada, opción A: criterio de dev-ec), luego los
  cimientos del botón en los 5 stacks. Las olas siguientes ya están aprobadas.
  - Tema en cookie.
  - PR #9 cerrado.
  - César confirmó que es el titular de laravel-muni-ui (Ley 17.336).
  - Astro recibe el kit por git con tag; la deploy key la pone César en el carril 4.
  - «Mi Hefesto» (dev-e7) se rehace cuando el set React esté en el sistema de diseño.
- **MFA 0.3.0 (dev-8c):** TODOS los canales, incluido TOTP y passkeys desde muni. Telegram apagado por omisión.
  Política por organización y step-up. Va antes acceso 0.2.1, que arregla el SSO que eximía la MFA sin amr/acr.
  mfa 0.2.0 NO se etiqueta.
- **Plataforma unificada (dev-e7, PR #174):** decididas D11–D21, menos D8b (razón social). WhatsApp: Twilio al
  partir y 360dialog al crecer. Lleva las 12 mejoras de la auditoría.
- **MVP al núcleo:** se portan 11 de código propio. Primero las piezas comunes (dev-2c: spec con D1–D4 abiertas),
  luego cotizaciones → POS → reservas → taller → veterinaria → arriendos → mantenciones → soporte. 55 pasan a
  servicios gestionados (dev-34). Inventario de MVP en `mvp-a-nucleo-inventario-20261201.md`.
- **10 sistemas nuevos (dev-9c [f9fae9]):** Cobra, Karin, Licita y Caja tienen brief con preguntas para César en
  `~/Dev/reports/personal/sistemas-nuevos/0N-*-brief.md`. Esperan su «ok recomendaciones».
- **Auditoría (dev-e7):** 0 críticos, 8 altos, ya repartidos. Índice en `auditoria-hefesto-indice-20261201.md`.
- **Portafolio (dev-b3):** el lienzo del rediseño está en https://claude.ai/artifact/8TSUBVzQcCvUH1mprQ2UHS, para
  mostrar a César con las decisiones (a) a (f).
  - PR #6 y la excepción de strix-guard: César tiene que escribirlo en el chat de dev-b3.
  - Faltan las apps de LinkedIn y Meta, Cloudflare R2 y la política de privacidad.
- **Portal (dev-75):** lienzo §3c en https://claude.ai/artifact/SPPrbhscJsmnjccbMCKKqh. Studio→Astro decidido:
  ambos al PR #31, por túnel, sin precios y archivando portable/.
  - Se recomienda ASISTENTE_APAGADO=true.
  - Hay preguntas sobre subencargados y sobre la passkey del Dueño.
- **Lead finder:** deploy/prueba.env sale del árbol y se rota lo real (dev-c3). Reescribir la historia lo decide
  César.

## Decisiones que César todavía debe tomar (preséntalas como bandera)
1. D8b, la razón social de Hefesto: bloquea Meta, Twilio, ChileCompra y los términos.
2. IC-01: cuándo se encienden los respaldos de Contabo (hoy NO hay respaldos; corren 3 islas con datos) y si se
   activa Bucket Lock R2 de 30 días o más.
3. IC-02: ¿quedó /tmp/contabo.psk en el VPS municipal? ¿Ese VPS tiene root en Contabo? Si sí, hay que rotar la PSK y
   quitar la llave.
4. Briefs de Cobra, Karin, Licita y Caja (ok a las recomendaciones), y a nombre de quién va el ticket de ChileCompra.
5. Lienzos del portafolio y del portal, y PR #6.
6. Piezas comunes D1–D4: redondeo del IVA, supresión frente a conservación tributaria, BlindIndex y agenda propia.
7. Subencargados y passkey del Dueño (dev-75).
8. Lo que solo puede hacer César:
   - autenticar agy;
   - poner los tags de acceso 0.2.0 y panel-base 0.1.1;
   - `gh auth refresh -s user`, para ver los minutos;
   - la deploy key de Astro;
   - el acceso del PAT del cotizador a candados;
   - recargar DeepSeek;
   - tokens de Telegram y WhatsApp para la MFA.

## Remote Control
La sesión vieja arrancó como `claude` sin `--remote-control`. La nueva debe abrirse con:
`claude --remote-control dev-ec` (y pegar «lee ~/Dev/reports/personal/dev-ec-relevo-20261201.md y continúa»).
