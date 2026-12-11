# Variables de entorno pendientes de `.env.example`

Revisado el 2026-11-30 contra `develop` (`3b062ed`). Solo se miraron los
**nombres** de las variables y los comentarios de la plantilla; no se leyó ningún
archivo de entorno real ni ningún secreto.

## Lo que ya está en la plantilla

Verificado 2026-11-30, por nombre:

- Las de R2 a R5, Prompt 7 Fase 0, Prompt 8 y Prompt 12 (n8n, Estudio, `/admin`,
  proxies, auditoría, R2 de marca, logos, anonimizador, alertas, exportaciones,
  `HEFESTO_ZONA`, asistente y maquetas), desde el commit `862c62f` (2026-10-05).
- Las que llegaron en noviembre con la API pública y el área de cliente (PR #22 y
  #33): `API_PUBLICA_ORIGENES`, `API_PUBLICA_POR_MINUTO`, `AREA_CLIENTE_ORIGENES`,
  `AREA_CLIENTE_POR_MINUTO`, `CONTACTO_DESTINO`, `CONTACTO_INDICE_HMAC_KEY`,
  `RESEND_API_KEY`, `DOMINIOS_INDEXABLES`, `SITIO_*`, `PLANTILLAS_DESCARGAS_*` y
  `ASISTENTE_APAGADO`.

`EnvExampleCompletoTest` vigila que no vuelva a faltar ninguna. El criterio sigue
siendo el mismo: valor sugerido cuando no es secreto; **vacías** las que son
secretos (salen de SOPS al entorno), los correos, las redes y lo que espera una
decisión; `ADMIN_ALLOWED_CIDRS` y `TRUSTED_PROXIES` sin valor por omisión (vacías
quiere decir panel cerrado y ningún proxy de confianza).

## Lo que sigue pendiente

Dueño de los tres primeros: **César**. Un hook impide que los agentes editen
`.env.example`, así que se cambian a mano.

1. **Comentario de `N8N_RED_INTERNA`** (pendiente desde el 2026-10-05; verificado
   2026-11-30: la plantilla todavía dice «SOLO si n8n vive en la red interna de
   Docker del mismo host», que ya no es lo que valida el arranque). Reemplazar el
   comentario que está justo encima de la variable por este, sin cambiar el valor:

   ```dotenv
   # Permite N8N_INTERNAL_URL por http en producción SOLO hacia la IP del host en
   # br-islas (172.31.251.1, config('n8n.ip_red_islas')): es como la isla portal
   # alcanza los webhooks internos de la isla control. Cualquier otro host por http
   # no arranca. En la isla lo fija docker-compose.prod.yml, no este archivo.
   N8N_RED_INTERNA=false
   ```

2. **Comentario de `REGISTRY_HOST`** (mismo motivo; verificado 2026-11-30: no
   está). Agregar encima de la variable:

   ```dotenv
   # En la isla portal, REGISTRY_HOST/REGISTRY_PORT/REGISTRY_SSLMODE los fija
   # docker-compose.prod.yml desde ISLA_CONTROL_POSTGRES_* (rol islas, br-islas del
   # mismo host). REGISTRY_SSLMODE=verify-full si algún día la conexión sale del host.
   ```

3. **`N8N_RESPUESTA_FIRMADA_OBLIGATORIA=false`** (pendiente desde la decisión 6f
   del 2026-10-10; verificado 2026-11-30: la línea sigue en la plantilla). Desde
   esa decisión la firma es obligatoria en producción y la aplicación no arranca
   con `false`. Un entorno de producción copiado de la plantilla no arrancará
   hasta borrar esa línea o ponerla en `true`. Conviene borrarla de la plantilla y
   corregir el comentario, que todavía dice «false hasta que el bundle firme».

4. **`RECRAFT_API_KEY`** (verificado 2026-11-30: no está en la plantilla, y es lo
   correcto). Entra cuando César apruebe el [PUNTO DE CONTROL LOGO] y exista el
   cliente real que la lea desde `config/`. Antes no: una clave que nadie lee es
   una promesa falsa, y `EnvExampleCompletoTest` la rechaza. Dueño: César decide;
   la sesión la agrega junto con el cliente.

## Reporte de errores (opcional, sin cambio de plantilla)

El SDK compatible con Sentry ya viene en el proyecto y lee `SENTRY_LARAVEL_DSN`
desde la configuración del paquete. Solo se engancha si el DSN apunta a un destino
propio de Hefesto (un GlitchTip autoalojado, si llega a existir; **nunca** el de
otra entidad ni sentry.io). Aunque se configure, `send_default_pii`, los valores de
las consultas SQL y el `before_send` (`LimpiezaDeEventos`) están fijados en
código: no hay variable que vuelva a mandar datos personales. Sin DSN, los errores
quedan en el log JSON y lo grave alerta por correo (`ALERTAS_CORREO`).
