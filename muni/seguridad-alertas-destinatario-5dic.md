# Alertas técnicas sin destinatario — diagnóstico y cambio preparado

**Fecha:** 5-dic-2026 · **Sistema:** `seguridad-graneros` (CAD), isla `app-seguridad`
**Autor del cambio:** sesión MiniMax (constructor), bajo el encargo de César
**No se desplegó nada.** El PR quedó abierto, sin fusionar.

Todas las citas del código son contra `origin/develop` de `~/Dev/muni/seguridad-graneros`
(el checkout local estaba atrasado; el trabajo real está en `origin/develop`).

---

## 1. El hecho, explicado

La revisión `DestinatarioDeAlertas` avisa en el 100 % de las corridas porque en producción:

- `HEALTH_NOTIFICATIONS_ENABLED` **no está definida** → `config/health.php:43` la resuelve con
  el valor por omisión `true` → los avisos quedan **encendidos**;
- `HEALTH_TO_ADDRESS` **no está definida** → `config/health.php:72` la resuelve con `''`.

Con las dos así, la revisión cae exactamente en la rama que lo dice
(`app/Support/Salud/DestinatarioDeAlertasCheck.php:35-39`):

```php
if (! CanalDeCorreo::hayDestinatario()) {
    return $resultado
        ->shortSummary('sin destinatario')
        ->warning('Las alertas técnicas no tienen a quién llegar: falta HEALTH_TO_ADDRESS.');
}
```

Si los avisos estuvieran apagados, el mensaje sería otro («correo apagado»,
`DestinatarioDeAlertasCheck.php:29-33`). Que salga el de "falta HEALTH_TO_ADDRESS" en el
100 % confirma que en producción el canal está **encendido y mudo**.

Las 7.498 corridas equivalen a unos 5,2 días de `health:check` cada minuto
(`routes/console.php:357-365`).

El hecho está ya medido y documentado en
`~/Dev/reports/muni/seguridad-salud-crecimiento-5dic.md` (§7.1, línea 545-548; la tabla de
la línea 259 cuenta `DestinatarioDeAlertas` en 7.498 corridas y la de la línea 489 lo
lista como pendiente «Poner `HEALTH_TO_ADDRESS` en producción»). Este informe es la
ejecución de ese pendiente.

Fuente única de la decisión sí/no: `app/Support/Salud/DestinatarioDeAlertas.php:19-41`
(`encendidas()`, `definido()`, `mudas()`), usada por el preflight, por la revisión y por
la pantalla del panel.

---

## 2. Formato que exige y por dónde sale

**Formato: un correo.** No hay webhook, ni Reverb, ni cola para este canal.

- `config/health.php:45-47` → `CheckFailedNotification::class => ['mail']`.
- `HEALTH_TO_ADDRESS` es la dirección del correo. El Notifiable de Spatie la usa como
  `routeNotificationForMail` (`vendor/spatie/laravel-health/src/Notifications/Notifiable.php:12-15`),
  que acepta un string o un arreglo. El `.env.example` y el resto del código la tratan
  como **una sola casilla**.

Hay **dos salidas de correo**, y las dos van al mismo destinatario (misma variable,
mismo Notifiable):

1. **Recordatorio de Spatie Health** — como mucho uno por hora
   (`config/health.php:62`, `throttle_notifications_for_minutes => 60`).
   Se arma en `vendor/spatie/laravel-health/src/Commands/RunHealthChecksCommand.php:40,115-141`
   y usa la vista `health::mail.checkFailedNotification` del propio paquete.
2. **Correo de alerta técnica** — al abrir, agravarse o cerrarse una alerta.
   `app/Support/AlertasTecnicas/CanalDeCorreo.php:26-42` lo dice explícitamente: *"el MISMO
   destinatario que ya usa Spatie Health (health.notifications.mail.to, variable
   HEALTH_TO_ADDRESS) y su misma clase Notifiable. No se inventa otra casilla ni otra variable."*
   La notificación es `app/Notifications/AlertaTecnica.php:25-41` (MailMessage en línea,
   sin vista propia) y **no implementa `ShouldQueue` a propósito**: sale en el acto desde
   el planificador, porque «la cola caída es una de las alertas que este correo tiene que
   poder contar».

El canal de mensajería (`CanalDeMensajeria`) existe pero está **apagado y sin
implementación**: encenderlo hoy sólo deja una línea en el log
(`app/Support/AlertasTecnicas/CanalDeMensajeria.php:9-35`, `config/alertas-tecnicas.php:106-109`).

---

## 3. Qué pasa hoy con la alerta cuando falta el destinatario

**Se pierde, y sin error.** El detalle:

| Dónde | Qué pasa |
|---|---|
| Revisión de salud | Queda en **aviso** y se guarda en `health_check_result_history_items`. Visible en `/salud` (con secreto) y en «Salud del sistema» (fila en estado *atención*). |
| Avisador de alertas técnicas | `CanalDeCorreo::activo()` es **false** (`CanalDeCorreo.php:26-29`), así que **no se intenta** el correo. Ni error ni log. |
| Notificación de Spatie | Se construye y **se descarta en silencio**: `vendor/laravel/framework/src/Illuminate/Notifications/Channels/MailChannel.php:57-60` corta el envío cuando el destinatario está vacío. El throttle de 60 min hace que sólo se intente una vez por hora. |
| Lo que sí sobrevive | La **bitácora del panel** (canal `alertas-tecnicas`, `CanalDeBitacora.php:21-32`) y la **franja para quien está de turno** (`config/alertas-tecnicas.php:116-122`, widget `app/Filament/Widgets/AlertasDeLaSala.php`). |
| Preflight de despliegue | **Avisa** y no falla: `app/Console/Commands/PreflightDespliegue.php:294-309` → «⚠ Alertas: los avisos de salud están encendidos pero HEALTH_TO_ADDRESS está vacía». Código de salida 0. |

O sea, hoy **se entera sólo quien tiene el panel abierto**. Si el contenedor del worker o
el planificador mueren, no sale nada: las revisiones corren en el mismo contenedor que
Horizon (`docs/ALERTAS-TECNICAS.md:45-48`).

---

## 4. Lo que falta exactamente

En `seguridad/produccion.enc.env` (rama `origin/main`, 84 claves verificadas):

| Variable | Estado | Efecto |
|---|---|---|
| `HEALTH_TO_ADDRESS` | **ausente** | El hueco principal: las alertas no tienen a quién llegar. |
| `HEALTH_NOTIFICATIONS_ENABLED` | **ausente** | Queda implícita en `true` por el valor por omisión de `config/health.php:43`, al revés de lo que declara `.env.example:778` (`false`). Ojo con la divergencia: el `.env` de **desarrollo local** sí la tiene en `false`, así que en la máquina de trabajo el canal está apagado y en producción está prendido. Por eso la línea explícita `true` en los secretos: fija el canal en un solo lugar y evita que dependa de qué archivo se materialice. |
| `ALERTAS_TECNICAS_SONDEO_TOKEN` | **ausente** | `GET /salud/avisos` responde **404**: no hay sondeo externo de la cola. |
| `ALERTAS_TECNICAS_MENSAJERIA_ACTIVA` | ausente | Apagado; y sin implementar de todos modos. |
| `REPORTE_DIARIO_DESTINATARIOS` | **presente pero vacía** | El reporte diario a la jefatura no sale a nadie (`app/Console/Commands/EnviarReporteDiarioJefatura.php:59-63`). Mismo patrón de variable ausente/vacía. |

**Lo que NO bloquea (verificado):** el correo real sí está configurado en producción.
`MAIL_MAILER=graph` y las cuatro credenciales de Graph (`MICROSOFT_GRAPH_TENANT_ID`,
`_CLIENT_ID`, `_CLIENT_SECRET`, `_REMITENTE`) están definidas; y `MAIL_FROM_ADDRESS`
coincide exactamente con `MICROSOFT_GRAPH_REMITENTE`, que es lo que exige
`ConfiguracionDeCorreo::problemas()` (`vendor/muni-graneros/laravel-muni-shared/src/Correo/ConfiguracionDeCorreo.php:100-108`).
O sea: con sólo agregar el destinatario, el correo sale de verdad.

---

## 5. El cambio preparado (hecho)

**Repositorio:** `~/Dev/muni/secretos-graneros`
**Rama:** `feature/claude-alertas-destinatario-20261205` (worktree `~/ai-worktrees/secretos-alertas-destinatario`)
**Commit:** `8a50fa0` — `feat(seguridad): define el destinatario de las alertas tecnicas`
**PR:** <https://github.com/Graneros-Municipalidad/secretos-graneros/pull/53> — base `main`, **abierto, sin fusionar**

Qué cambió en `seguridad/produccion.enc.env`:

- `HEALTH_NOTIFICATIONS_ENABLED=true` (explícito; el valor efectivo actual no cambia).
- `HEALTH_TO_ADDRESS` = **el mismo valor que `BACKUP_NOTIFICATION_EMAIL`**, la casilla que
  **ya** recibe los avisos de respaldo de este sistema (mismo público: fallas automáticas
  del servicio).

El valor **no salió en claro a ningún lado**: se copió desde el propio archivo cifrado con
`sops set --value-file` (el valor viaja por archivo, no por `argv`), nunca se imprimió, y
no se escribió en ningún archivo sin cifrar. El diff es de **4 inserciones / 2 borraciones**
(las dos claves nuevas + `sops_lastmodified` + `sops_mac`): los dos recipients `age`
—César y el usuario del servidor municipal— quedan intactos, y el resto de los valores no
se tocó.

### Comandos literales (para reproducir o para cambiar la casilla)

```bash
# 1) dejar el valor en un archivo temporal, sin imprimirlo
umask 077
sops --decrypt --extract '["BACKUP_NOTIFICATION_EMAIL"]' \
    --input-type dotenv --output-type dotenv \
    seguridad/produccion.enc.env > /tmp/valor.txt
chmod 600 /tmp/valor.txt
jq -jRs '@json' /tmp/valor.txt > /tmp/valor.json      # sops exige que el valor sea JSON

# 2) cifrar el cambio (sops 3.13.3; --value-file evita que el valor aparezca en `ps`)
sops --config .sops.yaml set --value-file \
    --input-type dotenv --output-type dotenv \
    seguridad/produccion.enc.env '["HEALTH_TO_ADDRESS"]' /tmp/valor.json

printf '"true"' | sops --config .sops.yaml set --value-stdin \
    --input-type dotenv --output-type dotenv \
    seguridad/produccion.enc.env '["HEALTH_NOTIFICATIONS_ENABLED"]'

# 3) borrar el temporal
shred -u /tmp/valor.txt /tmp/valor.json

# 4) publicar
git add seguridad/produccion.enc.env
git commit -m "feat(seguridad): define el destinatario de las alertas tecnicas"
git push -u origin feature/claude-alertas-destinatario-20261205
```

**Para ponerlo en producción hacen falta dos pasos que NO se ejecutaron:**

1. fusionar el PR #53 a `main` (el `.env` se materializa desde el archivo cifrado en cada
   despliegue: `secretos-graneros/bin/materializar.sh:38-49`, que corre dentro del VPS);
2. redesplegar la isla `app-seguridad`.

Sin esos dos, el correo sigue sin salir.

---

## 6. Lo que depende de una decisión de César

1. **La casilla.** Usé la que ya recibe los avisos de respaldo, porque es un buzón real ya
   configurado y del mismo público; no inventé ninguna dirección. Si corresponde la de
   Informática, es el paso 2 de los comandos de arriba con el valor de Informática y un
   redeploy. **Es la decisión que hay que ratificar antes de fusionar.**
2. **El canal de mensajería** (Reverb/Telegram) para las alertas técnicas: apagado y sin
   implementar; exige un plan aparte (`docs/ALERTAS-TECNICAS.md:116-124`).
3. **Quién sondea desde afuera del VPS** el endpoint `GET /salud/avisos`, que hoy responde
   404 porque `ALERTAS_TECNICAS_SONDEO_TOKEN` no existe (`docs/ALERTAS-TECNICAS.md:69-77`).
4. **El endurecimiento del preflight**: ahora que `HEALTH_TO_ADDRESS` va a existir, el
   preflight debería **fallar** (y no sólo avisar) si el canal queda encendido sin
   destinatario. Ya está escrito en `docs/ALERTAS-TECNICAS.md:98` y el punto exacto de
   cambio es `PreflightDespliegue::verificarDestinatarioDeAlertas()`
   (`app/Console/Commands/PreflightDespliegue.php:294-309`) más los casos «avisa sin fallar»
   de `tests/Feature/Console/PreflightDespliegueTest.php`. Es un cambio en el repo de la
   app, no en el de secretos; queda pendiente.

---

## 7. De punta a punta: qué falta todavía

| Pieza | Estado | Dónde |
|---|---|---|
| Envío real de correo | **Listo** | `MAIL_MAILER=graph` + credenciales Graph en los secretos |
| Plantilla de correo | **Listo** | `AlertaTecnica` (MailMessage en línea) + vista `health::mail.checkFailedNotification` del paquete |
| Planificador corriendo | **Listo** | `docker/supervisord.conf:58-67` → `php /app/artisan schedule:work` |
| `health:check` agendado | **Listo** | cada minuto, `routes/console.php:357-365` |
| `alertas-tecnicas:avisar` agendado | **Listo** | cada minuto, `routes/console.php:374-380` (va después de `health:check` a propósito) |
| Pantalla del panel | **Listo** | «Salud del sistema» (`app/Filament/Pages/SaludDelSistema.php:364-384`), bitácora, franja de la sala |
| **Destinatario definido** | **Falta** | PR #53, sin fusionar + sin redesplegar |
| **Sondeo externo de la cola** | **Falta** | falta `ALERTAS_TECNICAS_SONDEO_TOKEN` y falta decidir quién sondea desde afuera |
| **Canal de mensajería** | **Falta** | apagado y sin implementar |
| **Lo que la app no puede ver de sí misma** | **Falta** | Octane caído, 502/503 del proxy, VPS abajo, certificado por vencer (`docs/ALERTAS-TECNICAS.md:126-129`) |

---

## 8. Lo que NO se hizo (a propósito)

- **No se desplegó** y **no se fusionó** el PR: el encargo era no desplegar, y el merge a
  `main` del repo de secretos dispara la materialización del `.env` en el VPS.
- **No se tocó el repo de la app** (`seguridad-graneros`): no hizo falta ningún cambio de
  código para que la alerta llegue.
- **No se imprimió ni se escribió en claro** el valor de ninguna variable.
- No se modificó ningún otro valor de los secretos: el diff son 4 líneas.
