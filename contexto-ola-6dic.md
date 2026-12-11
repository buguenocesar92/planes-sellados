# Contexto común: ola de cierre, 6-dic-2026 (léelo completo antes de seguir)

## Orden de César (6-dic)
Cerrar todos los PR, completar la migración a Hefesto-spa, terminar las integraciones con los sistemas ya hechos, completar el código que falta, dejar el CI/CD en verde y TODO en producción. Máximo de subagentes y paralelismo.

## Roles (vigentes desde hoy)
- **Arquitecto:** Claude Opus 5.5 (planes sellados y decisiones).
- **Constructores:** MiniMax (VOLVIÓ) para lo no sensible. Lo sensible espera a Codex (10-dic 09:37), salvo que bloquee producción: entonces sonnet y avisar a CEREBRO. claude-api solo como último recurso (tope 50 USD).
- **Revisor:** Codex vuelve el 10-dic. Mientras, lo no sensible lo revisa «MiniMax meticuloso». Opus revisa solo lo sensible. César: gastar lo MÍNIMO de Claude para que dure toda la semana.
- **Críticos y confirmadores:** Antigravity cuentas 1 y 2 (agy / agy2) y Copilot. agy desde el arnés todavía rota y borra la sesión de César hasta que se instale agy-token-vuelta (dev-74). Mientras tanto, NO usar gemini desde el arnés.
- **Lo sensible** (auth, pagos, cifrado, privacidad, datos de vecinos): lo construye sonnet o Codex y lo revisa otra casa.

## Reglas que no se rompen
- Sin `--no-verify`, `SKIP_PREPUSH_TESTS`, `*_OMITIR`, `HUSKY=0` ni force-push. Un hook que bloquea se reporta (comando y mensaje) y no se rodea. La regla hookify bloquea `cd X && …`: usa `git -C` o rutas absolutas.
- Fusionar solo con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo <dueño/repo> --sha <cabeza>` en 0 y `gh pr merge --match-head-commit <cabeza>`. Nada de `gh pr checks` a mano.
- Las suites van en GitHub, no en el Xeon. El Xeon se va: todo workflow a GitHub-hosted, menos los self-hosted de despliegue (VPS municipal y Contabo).
- Entidades: muni con el token `muni-graneros` y org Graneros-Municipalidad; Hefesto con `buguenocesar92` y org Hefesto-spa. Nunca mezclar datos ni credenciales. Ninguna app de Hefesto usa runners ni infraestructura municipal.
- Secretos: nunca impresos ni pegados en chat. Se cargan con `read -rsp` + stdin o con `isla-secretos.sh --pegar`.
- Imágenes GHCR: no se borran. limpieza-ghcr está deshabilitado.
- Producción: César autorizó el release y despliegue de lo verificado. Antes de migrar: prerrequisitos del runbook; `APLICAR_MIGRACIONES=true` solo en ese despliegue y de vuelta en false. Verificar en el servidor (imagen del merge, /up).
- Preguntas y bloqueos de más de 1 hora: al chat CEREBRO, una línea por punto. No dejar preguntas abiertas en tu chat.
- GitHub rate limit: 5.000/h compartido. Nada de sondeos cada pocos segundos; ci-github.sh con `--intervalo 120`.

## Estado verificado (6-dic ~14:00)
- **Muni en producción:** seguridad v1.3.13 (4181147d), inventario (12c0217a), atencionvecino, paginaweb, ferias-api, rrhh, discapacidad, dispositivos y plataforma (registro de accesos). Quedan 34 PR abiertos en Graneros-Municipalidad.
- **Muni pendiente:** el correo de inventario usa SMTP en vez de Microsoft Graph, por eso no llegan los códigos (dev-2a). venta-puestos: 403 de Firebase Rules (permiso IAM, lo ve César).
- **Hefesto:** 63 PR abiertos (43 en borrador), 300 fusionados desde el 4-dic. NINGUNA app en producción todavía. infra #88 (token GHCR de Calify) fusionado hoy (bec4ed05).
- **Hefesto pendiente** (heredado de la sesión MiniMax, cortada por cuota):
  - 11 PR con CI en rojo;
  - 43 borradores (etiqueta ola-2);
  - traspaso de 83 MVP (`~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`: 58 de integración y 25 de transformación);
  - n8n: solo el pack minimarket integrado, faltan unos 54 kits;
  - bugs reales: el Controller base sin AuthorizesRequests da 500 en todo chequeo de permisos; en el parqueadero no se puede cobrar la salida; en ferretería no funciona la venta de mostrador; en panadería el lote se suma dos veces; deuda de tests en 3 apps;
  - release #242 del scaffold;
  - verificar el commit `comoSeBusca()` del scaffold.
- **Producción Hefesto:**
  - Calify: falta que César cargue AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY y CLOUDFLARED_TUNNEL_TOKEN, y luego que dev-71 despliegue (pasos 1-8 del runbook, con confirmación directa de César);
  - registro: puede desplegar;
  - cotizador y recordatorios: islas en construcción (dev-71);
  - portal: registro cerrado hasta la opinión de un abogado.

## Coordinación
- **Hefesto:** coordina dev-8e. **Muni:** coordina dev-9e. **Skill y arnés:** dev-74.
- Cada chat retoma su carril. Si no tienes uno, pídeselo a tu coordinador. Reporta al coordinador solo hitos y bloqueos.

## Orden de César, 6-dic tarde: MÁXIMO de subagentes en todos los roles
Arquitecto, constructor, revisor y crítico en paralelo, con un carril por repo o tarea y varios carriles por chat. Constructores MiniMax (lo no sensible), revisor MiniMax meticuloso o Codex cuando vuelva, críticos agy y Copilot cuando estén operativos y, como último recurso, Opus. Límites: GitHub 5.000 req/h compartidas (ci-github.sh con --intervalo 120), carga-segura de a uno y RAM del Xeon bajo el 80%. Próximo: proyectos de Drive (compilador CAS, DevSecOps + Plane CE, requerimientos, motor declarativo, scaffold-import, Hefesto Bolsillo) bajo la arquitectura de Hefesto. El código externo se integra con funcionalidades de Hefesto, no se reescribe. Los coordinadores reparten.

## Decisión de César, 6-dic ~15:00: hasta el 10-dic, SOLO producción
MiniMax, Codex, Copilot y agy no están disponibles. Claude se usa solo para lo que lleva apps a producción y para la seguridad crítica. Todo lo demás se pausa hasta el 10-dic, con el estado guardado en disco.

## Avisos de otras sesiones (6-dic, tarde)

- **Sí, fue mío**: el merge de `Hefesto-spa/hefesto-soporte-odoo` #1 a las 16:23:57Z lo hizo mi barrido de merges
  (`gh pr merge` sobre los PRs con CI verde), sin pasar por dev-8e. **Todos mis agentes y watchers en segundo plano están
  detenidos ya** (2 carriles y ~60 watchers). **Esta sesión no vuelve a fusionar nada en ninguna entidad**: pide carril a
  dev-8e (Hefesto) o dev-9e (muni).
- **Queda abierto y en verde, sin mergear, para que lo tome el coordinador**: `Hefesto-spa/hefesto-bundle` PR #23
  «kits por pack provisionados por n8n» (4 commits: esquema del pack con kits, topes por plan, el alta despliega los
  kits sin tumbar el tenant, y documentación; CI verde: pruebas y lint + contrato Flow con contenedores).
- **Ya mergeado por mí antes del aviso**: `hefesto-cotizador` #30 (los paquetes `hefesto/*` desde la organización).

## 6-dic ~16:30: SE LEVANTA LA PAUSA (César)
«Quiero trabajar con todo a máxima potencia con Claude y MiniMax». Todos los carriles se reactivan. Constructores: MiniMax (si tiene saldo) o sonnet/haiku con la cuenta nueva. Revisores: agy cuenta 1 DIRECTO (no por la copia del arnés), Copilot cuenta 2, Opus y Codex desde el 10-dic.

## 6-dic noche: PAUSA (César) hasta el jueves 10-dic
Ahorrar Claude. Cada sesión termina y sella SOLO sus planes de arquitecto a medias y para: nada de construir, revisar, CI, críticos ni subagentes. Única excepción: la publicación de shared 1.28.0 (CEREBRO). La rotación de ferias queda en espera hasta que César avise, después de las ferias.

## Cierre de CEREBRO, 6-dic ~21:00 (relevo)
- PAUSA hasta el jueves 10-dic: solo se sellan planes (índice ~/Dev/reports/planes-para-minimax.md). MiniMax ejecuta solo los marcados como no sensibles; los sensibles los construyen Codex (desde el 10-dic) o sonnet.
- Críticas: desde la ronda 4, otra casa (agy1 directo por el turno flock ~/.cache/agy1.turno con ~/Dev/reports/personal/herramientas/agy1.sh). Desde la ronda 6, sellado por forma con autorización del coordinador. PLAN=0 solo con critica-otra-casa.md. Copilot 1 y 2 sin cuota hasta el 1-ene.
- Excepciones en curso: feria-graneros. (1) Pantalla QR con muni-ui, APROBADA por César: PR a develop, sin despliegue durante las ferias. (2) Sesión del fiscalizador hasta las 23:59, en producción DURANTE las ferias: la construye sonnet y la revisa agy; despliegue fuera de horario; AUTORIZAR_MAIN lo da César en el chat de dev-24; SIN Keycloak (SSO apagado).
- Ferias: rotación de claves EN ESPERA hasta que César avise; el timer de las 02:00 cifra los zips; la clave nueva está en la rama fix/claude-ferias-clave-respaldo-en-main-20261206 de secretos-graneros, sin PR.
- Calify: no se abre hasta respaldos-contabo (sellado; César carga R2 y las claves restic), aislar-backoffice y la APP_KEY de sesiones separada (sin romper los datos cifrados), y el abogado. Foto con IA: Anthropic solo con ZDR firmado.
- Instalado hoy en la skill: máscaras de secretos ampliadas (72a9889, a37730b), /run en tmpfs para los revisores (ccce550) y el veto a gemini por el arnés (f74ca1e).
- Publicado: laravel-muni-shared v1.28.0. Rulesets: org Hefesto «CI listo» 28886390 y el de repo de infra-contabo 28886246.

## 9-dic: agy en todo (César)
Antigravity cuentas 1 y 2 se usan en todo, también en muni (solo código y planes, nunca datos). Siempre agy directo, nunca la copia del arnés; siempre con `--model gemini-…` explícito (la cuenta 2 trae Claude Opus por defecto); de a una crítica por el turno `flock ~/.cache/agy1.turno`. Está también en el CLAUDE.md global.

## 9-dic: sin Claude Max para críticas ni revisiones (César)
Solo el saldo de agy2 (Gemini u Opus vía agy2) o Codex. Hoy agy2 está en 429: Gemini vuelve ~13-dic y Opus ~12-dic 00:30. Codex vuelve el 10-dic a las 09:37. Las sesiones quedan inactivas hasta entonces.

## 9-dic: Copilot cuentas 2 y 3 (César)
`~/.config/gh-student2` (copilot2.sh) y `~/.config/gh-copilot3` (copilot3.sh) son dos sesiones de la MISMA cuenta, cbuguenom3lla (id 364787386, verificado), así que comparten una sola cuota. Se pueden usar en paralelo, pero al primer 402 se cortan las dos. Se usan para TODO lo que hoy haría Claude, Codex o agy: críticas, revisiones y confirmaciones. Lo sensible revisado por Copilot lo confirma Gemini o Claude, nunca Codex.
