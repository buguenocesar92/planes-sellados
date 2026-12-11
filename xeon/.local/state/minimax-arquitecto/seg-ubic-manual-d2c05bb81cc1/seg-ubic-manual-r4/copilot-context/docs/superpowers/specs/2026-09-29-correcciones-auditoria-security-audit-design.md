# Correcciones de la auditoría `security-audit` (2026-09-29)

Origen: corrida 1 de la skill `security-audit` de Cloudflare sobre `a4fcd8d`
(informe en `~/Dev/auditorias/seguridad-graneros/run-1/`, fuera del repo).
Quedaron 25 pistas `needs_validation` y 0 confirmadas, porque la auditoría no
pudo ejecutar código. Este spec cierra las 25. En cada una, el test Pest que la
reproduce **es** la confirmación: tiene que fallar antes del fix y pasar después.

## Principios

- Cada corrección arranca con el test del `validation_plan.local` del registro
  en rojo, y después se hace el cambio mínimo que lo deja verde.
- Donde el defecto dependía de un dato de despliegue (colación, cabeceras del
  proxy, fallo de Reverb), el fix elimina la dependencia en el código. No se
  asume el valor que tenga producción.
- No se agregan dependencias. Las migraciones se prueban solo en local; en
  producción no se aplica ninguna (regla del ecosistema).
- Las decisiones de política se toman conforme a lo que el repo ya documenta y
  quedan anotadas aquí para que César las confirme.

## Decisiones por pista

| # | Pista | Decisión |
|---|---|---|
| 1 | Marca MFA sin atar al usuario | La sesión guarda el id del usuario que verificó (`auth.two_factor_verified_for`). `TwoFactorAuthentication` exige que ese id sea igual a `Auth::id()`. `Ingresar::authenticate` (`/admin/login`) y `POST /login` (commit 97a45110) rechazan si ya hay sesión y descartan la marca: una contraseña recién comprobada nunca hereda el segundo factor. |
| 2 | Bypass del difuminado de caras (`//`, `/./`) | `FotoPrivadaController` responde 404 si la ruta no es canónica (segmentos vacíos o `.`). Para `procedimientos/` exige una fila `ProcedimientoFoto` y sirve la copia difuminada. Si no hay copia difuminada, deja de caer al original y responde 404 para quien no tiene `ver_foto_original`. |
| 3 | «Descartar» en la consola cancela incidentes confirmados | `descartar` solo actúa sobre `SinConfirmar`. Cualquier otro estado responde 409, igual que Filament. |
| 4 | Runner self-hosted sin atar a `main` | `desplegar` declara `environment: produccion` y `if: github.ref == 'refs/heads/main'`. Además, las reglas del environment y el runner group se configuran en GitHub (lo hace César). |
| 5 | `workflow_dispatch` desde cualquier rama | `:latest` solo se publica desde `main`. `desplegar` queda atado a `main` (ver #4). |
| 6 | Dump SQL de cada deploy | Se escribe con `umask 077` y `chmod 600`. Se podan los dumps de más de 37 días, el máximo que declara `docs/privacidad/decisiones-del-municipio.md`. |
| 7 | Publicación síncrona a Reverb sin plazo | `client_options` con timeout de 2 s y connect de 1 s. `GestorDeEmisionEnVivo` agrega un corta-circuito en caché: tras un timeout, omite las emisiones durante 30 s. |
| 8 | Cabeceras con secretos en Sentry | `FiltroDeSentry` pasa las cabeceras por una lista blanca de cabeceras de diagnóstico y descarta todo lo demás, incluidas `x-camara-token`, `x-secret-token` y `referer`. |
| 9 | Colación del email en los limitadores | En `/api/terreno/token`, `/login`, el reset de contraseña y `/admin/login`, el email tiene que ser ASCII (`ascii`). Los correos del personal son ASCII. |
| 10 | Colación del folio en `/consultar` y `/vecino/vincular` | El folio se valida con el formato exacto `^\d{4}-\d{6}$`. |
| 11 | Los tokens de terreno sobreviven a un cambio de contraseña | Cuando cambia `password` en `User` (en el evento `updated`), se borran sus tokens Sanctum. Cubre el reset, el perfil y EditUser. |
| 12 | Token de reset en la URL de Sentry | `FiltroDeSentry` enmascara `/restablecer-contrasena/{token}` y elimina el query string de `url` y de `query_string`. |
| 13 | Inyección Markdown en el correo de escalamiento | `Markdown::withSecuredEncoding()` global en `AppServiceProvider`. |
| 14 | Edición cruda de procedimientos en el panel | En edición, `estado`, `ronda_id`, `iniciado_en` y `cerrado_en` quedan deshabilitados. Un procedimiento `Cerrado` o `Anulado` no se puede editar (policy). Cada edición deja `activity('procedimientos')` con el causante y los cambios. |
| 15 | El vecino puede ser expulsado y bloqueado por el tope | Solo un dispositivo que acreditó algo más que folio+RUT (el que hizo la denuncia o el que entró por enlace mágico) puede usar «dejar de compartir». El pivote registra por qué vía se vinculó cada dispositivo (migración local). |
| 16 | `/admin/login` sin tope diario | `Ingresar` agrega un contador de 50 fallos por día por cuenta. |
| 17 | La anonimización solo cubre denuncias web | Se anonimizan los incidentes de todos los orígenes. La política documentada habla de «quien reporta», sin distinguir el canal. |
| 18 | La transcripción sobrevive a la purga del audio | La purga del audio pone `texto` en null. `CronologiaDeAudio` y `dictadosListos` no muestran texto de audios purgados. |
| 19 | Flood de denuncias con RUT inventado | Se agrega `Limit::perHour(60)->by(ip)`, además de los 30 por minuto por IP. |
| 20 | Correo del vecino a una dirección no verificada | No se envía correo cuando se descarta un aviso nunca confirmado (`SinConfirmar→Cancelado`). Tope de 5 correos por día por `reportante_correo_indice`. |
| 21 | Reverb con los defaults del paquete | `config/reverb.php` propio con `max_connections` y rate limiting activados, `allowed_origins` restringido y `accept_client_events_from=none`. |
| 22 | Alertas del CAD en la misma cola que las difusiones | Las alertas van a la cola `avisos`, que se atiende antes que `default`. `VehiculoActualizoPosicion` pasa a `tries=1`. |
| 23 | Coste de decodificación GD | Una sola decodificación por foto, con un tope de 16 MP en las rutas de terreno. En `resolver`, la autorización va antes de decodificar. La cámara revisa el tamaño antes de decodificar. |
| 24 | OGG sin límite de duración | Antes de decodificar, el transcriptor revisa la duración del contenedor (PyAV) y que el codec sea opus. Si no cumple, responde 422. |
| 25 | `FotoProcesada` al canal equivocado | El evento se emite al canal `rondas.turno_id`. |

## Decisiones tomadas durante la ejecución

- **#2**: si `ruta_difuminada` es null (difuminado apagado o foto sin procesar), se sigue sirviendo el original. Es el comportamiento actual con el interruptor `difuminado-de-caras` apagado. El 404 se aplica solo cuando la copia difuminada está anotada pero falta en disco. El riesgo residual queda documentado.
- **#14**: `incidente_id` también queda fijo al editar. Al crear, las opciones se acotan a los incidentes del turno de la ronda elegida.
- **#15**: el enlace mágico hace lugar echando solo a los teléfonos vinculados por folio+RUT. Nunca echa a uno que acreditó posesión.
- **#21**: `allowed_origins` de Reverb compara solo el host (`Str::is` sobre el host), no la URL completa. Por eso la lista lleva hosts.
- **#1 (C24b)**: con `mfa.enabled=false`, `/verificar-mfa` ya no marca la sesión como verificada; solo redirige (el middleware ya deja pasar con la MFA apagada). La marca sobrevivía al encendido de la MFA y las sesiones vivas entraban sin segundo factor. Test: `C24bMfaApagadoNoMarcaTest`.

## Fuera de alcance (no es código)

- Configurar el environment `produccion` y el runner group en GitHub.
- Rotar `CAMARAS_TOKEN` si GlitchTip ya tiene eventos de la cámara.
- Borrar los dumps viejos que ya están en el VPS.
- Declarar en el RAT el periodo efectivo de retención de los respaldos.
