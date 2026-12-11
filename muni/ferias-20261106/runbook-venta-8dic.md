# Contingencia — venta de puestos, feria 8 de diciembre 2026 (borrador 9-nov)

Canal: Telegram municipal «Ferias – Operaciones Muni» (por crear). Nada de RUT, nombres ni correos en el chat.

## A. Falla `registrarVenta` (Cloud Function)
1. Confirmar en Cloud Logging (proyecto `ferias-graneros`, servicio `registrarventa`, buscar `venta_error`): ¿App Check,
   cuota, `maxInstances=10`, MFA?
2. Modo contingencia: en Firestore `ferias/{feriaId}` poner `ventaServidor: false`. Solo rol `devs` o propietario del
   proyecto. Anotar hora y motivo en la bitácora. En este modo los topes por RUT/rubro solo los revisa la pantalla:
   vender con un solo operador por sector mientras dure.
3. Vendedores recargan el panel.
4. Al terminar: quitar `ventaServidor: false` (o poner `true`) y conciliar `cupos_diarios`.

## B. Buzón M365 bloqueado («User restricted from sending email»)
TI municipal (Exchange Administrator):
    Connect-ExchangeOnline
    Get-BlockedSenderAddress
    Remove-BlockedSenderAddress -SenderAddress <remitente-del-sistema>
Revisar la causa en Defender → «Restricted entities». Luego en la isla: `php artisan queue:retry all`.
Inscripciones afectadas: `ferias:recordar-confirmacion <feria> --plazo="AAAA-MM-DD HH:MM" --aplicar` antes de que la
purga horaria las borre (48 h + 24 h de margen).

## C. API caída (isla app-ferias en graneros)
    sudo -iu app-ferias
    cd ~/app
    C="docker compose --env-file .env.host -f docker-compose.yml -f docker-compose.prod.yml"
    $C ps
    $C logs --tail=200 app worker
    $C restart worker    # o app; nunca `down -v`
    curl -fsS https://api-ferias.municipalidadgraneros.cl/up

## D. Firestore / App Check
- Muchos 403 `appcheck`: consola Firebase → App Check → métricas; revisar clave reCAPTCHA y dominios. No desactivar la
  exigencia sin decisión de devs.
- 503 `servicio`: status.firebase.google.com y cuotas.

## E. Restaurar datos (desde 9-nov-2026)
- Firestore `ferias-graneros`: PITR activo (7 días, a cualquier minuto), respaldo diario (14 días), protección contra
  borrado. Restaurar SIEMPRE a una base nueva (`databases:restore --destination-database=...`) y comparar antes de tocar
  `(default)`.

## Contactos / roles
- Coordinación de la venta: Fomento Productivo (Daniel Torrealba).
- devs (`ventaServidor`, isla, despliegues): César.
- TI municipal (M365 / Exchange): [completar].
- Proveedor de red/servidor graneros: [completar].
