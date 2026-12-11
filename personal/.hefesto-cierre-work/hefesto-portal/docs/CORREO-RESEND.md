# Correo con Resend: contacto público de Hefesto

El formulario público (`/contacto`, `/en/contact`) manda un correo real desde el servidor con
Resend. La clave de la API **solo vive en el servidor**: nunca llega al navegador, nunca va en
Git y nunca se imprime.

## Qué hace el formulario

- **Remitente:** `Hefesto Studio <contacto@hefesto-studio.cl>` (`MAIL_FROM_ADDRESS` / `MAIL_FROM_NAME`).
- **Destinatario:** `contacto@hefesto-studio.cl` (`CONTACTO_DESTINO`).
- **Reply-To:** el correo del visitante, ya validado.
- **Asunto:** `[Hefesto] Contacto: <asunto del visitante o «mensaje del sitio»>`, en una sola línea.
- **Envío síncrono.** No va por la cola: la confirmación solo aparece si Resend aceptó el mensaje.
  Si falla (clave ausente, Resend caído, dominio sin verificar), el visitante vuelve al formulario
  con lo que escribió y un aviso; **no** hay un «gracias» falso.
- **No se guarda nada en base de datos** (Ley 21.719, minimización). El registro de fallos lleva
  solo la clase de la excepción, nunca el mensaje ni el correo del visitante.
- **Protecciones:** CSRF y sesión (grupo `web`), Turnstile verificado en el servidor, honeypot,
  validación sin saltos de línea en nombre/correo/asunto/empresa (anti inyección de cabeceras),
  candado L19 (sin textos legales aprobados no recibe datos) y tres límites por hora: por
  conexión (5, con IPv6 agrupada por /64 y llave con HMAC), por correo (3) y global (60) —
  `config/contacto.php`. El global cuenta solo **mensajes aceptados**: una petición inválida
  o sin Turnstile no lo gasta, y el envío que el transporte rechaza lo devuelve.
- **El formulario Blade no guarda nada y su correo sí lleva la consulta con `Reply-To`.** La
  API pública es otra cosa: guarda el mensaje cifrado y su aviso por correo es un aviso sin
  datos personales, solo con el enlace a la ficha del panel (`docs/API-PUBLICA.md`).

## Variables definitivas

| Variable | Valor | Notas |
|---|---|---|
| `MAIL_MAILER` | `resend` en producción | `log` en local (escribe el correo en `storage/logs`). |
| `RESEND_API_KEY` | la clave `re_…` | **Secreto.** Tipo *Sending access* restringido al dominio. |
| `MAIL_FROM_ADDRESS` | `contacto@hefesto-studio.cl` | Dominio verificado en Resend. |
| `MAIL_FROM_NAME` | `Hefesto Studio` | |
| `CONTACTO_DESTINO` | `contacto@hefesto-studio.cl` | Sin valor, el formulario no manda nada. |

## Cargar la clave

- **Isla (Contabo):** la clave ya está cifrada en sops como `resend_api_key`
  (`infra-contabo`, `group_vars/<servidor>/secretos.sops.yaml`). Hay que llevarla al env-file de la
  isla (el que se monta como `/app/.env.host`) como `RESEND_API_KEY`, junto a `MAIL_MAILER=resend`.
- **Coolify:** variable de entorno `RESEND_API_KEY` marcada como **secreta** y **sin** «Build
  Variable», para que no quede en la imagen. Las demás van como variables normales.
- **Local:** nunca la clave real. Con `MAIL_MAILER=log` basta para desarrollar.

Después de cambiar variables: `docker compose up -d --force-recreate app worker` (o reiniciar la
aplicación en Coolify). No hace falta reconstruir la imagen.

## DNS de Resend (la zona `hefesto-studio.cl` tiene DMARC en `p=reject`)

Resend exige DKIM (`resend._domainkey`) y SPF/MX en el subdominio de envío (`send.`), que Resend
indica en *Domains*. Con DMARC en `p=reject`, un correo sin DKIM alineado **se rechaza**. Antes de
confiar en el envío: en Resend → Domains el dominio debe decir **Verified**, y en Cloudflare →
DNS tienen que existir esos registros.

## Probar una vez y comprobar la entrega

1. Con la clave cargada, abre `/contacto`, escribe un mensaje y envíalo (una sola vez).
2. **Comprobar en Resend:** Resend → Emails → el mensaje debe aparecer con estado **Delivered**. Si
   dice *Bounced* o *Failed*, el motivo está ahí.
3. **No des por entregado un correo hasta verlo en la bandeja** (revisa también Spam). El `id` que
   devuelve la API significa solo que Resend lo aceptó, no que llegó.

## Qué probarlo en tests

`tests/Feature/Contacto/ContactoTest.php` cubre validación, honeypot, límites, Turnstile, el candado
L19, header injection, que la clave no aparece en el HTML, el remitente/destinatario/Reply-To y que
un fallo del transporte conserva lo escrito sin confirmar. Usa un transporte falso: **no envía
correos reales**.

## Pendiente de dependencias

`resend/resend-php` (`^1.0`, instalado v1.16.0) está en `composer.json`. `composer audit` avisa de
una vulnerabilidad **ya existente** en `filament/filament` (CVE-2026-104181, severidad media: las
acciones de MFA no piden reautenticación; afecta `>=5.0.0,<5.8.2`) que conviene resolver subiendo
Filament por separado.
