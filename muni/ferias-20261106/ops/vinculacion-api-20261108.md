# Vinculación de cuentas Firebase con la API de ferias — 2026-11-08

## Síntoma
El panel (venta-puestos, `app/src/lib/apiAuth.js:29`) mostraba «Tu cuenta aún no está vinculada con la API municipal»,
que corresponde solo al código `identidad_no_vinculada`.

## Causa
- API desplegada: imagen `0608a0dd…` (`/srv/app-ferias/app/.ultimo-sha-desplegado`). `origin/main` ya está en `8f3e908`, sin cambios en el flujo de auth.
- `app/Http/Controllers/Auth/ApiAuthenticationController.php:73-85`: después de verificar token, MFA, directorio y rol,
  busca en `firebase_identities` una fila con `firebase_project_id=ferias-graneros`, `firebase_uid`, `active=1` y sin `revoked_at`.
- En producción la tabla `firebase_identities` tenía **0 filas**: no se había vinculado ninguna cuenta. El diseño exige
  vincular a mano, no hay creación automática (comentario del controlador y `app/Console/Commands/ManageFirebaseIdentity.php`).
- Log de Caddy (`/var/log/caddy/api-ferias.log`), `POST /api/v1/auth/exchange`:
  - 19:28:31 → 403, 90 bytes = `mfa_requerida` (antes del segundo factor)
  - 19:34:31, 19:34:53, 19:34:54, 19:37:54, 19:38:22 → 403, 111 bytes = `identidad_no_vinculada`.
  - El código se identificó por el tamaño de la respuesta: el JSON de cada código tiene una longitud distinta.
- **El modo estricto (`ferias.tenant_estricto=true`) no es la causa**: el directorio y la comprobación de rol van antes
  del chequeo de vínculo. Si fallaran, la respuesta sería `sin_permiso` o `servicio`, no `identidad_no_vinculada`.
  Además, con el modo estricto encendido, las 5 fichas resuelven en el directorio (ver verificación).

## Qué se hizo (procedimiento oficial)
Comando `php artisan ferias:identidad-firebase <uid>` dentro de `ferias-api-graneros-app-frankenphp` (Docker rootless de
`app-ferias`), una vez por cada documento de `usuarios/` en Firestore que tenía `activo=true` y una cuenta en Auth sin
deshabilitar. Los UID se obtuvieron con la API REST de Firestore e Identity Toolkit `accounts:lookup` y el token del owner.
Se pasaron por stdin, sin imprimirlos.

Se creó 1 fila por cuenta en `firebase_identities` con `firebase_project_id=ferias-graneros`, `active=1` y `revoked_at=NULL`.
No se borró nada ni se tocaron otras tablas.

| # | UID (prefijo) | rol | MFA en Auth | vinculada | pasa el rol de la API (`ferias.roles_api`) |
|---|---|---|---|---|---|
| 1 | FNRO… | vendedor | no | sí | sí |
| 2 | cDsw… | devs | no | sí | sí |
| 3 | hRVZ… (César) | devs | sí | sí | sí |
| 4 | sRyr… | devs | no | sí | sí |
| 5 | zslv… | alcalde | no | sí | **no** |

## Verificación
Se ejecutó en tinker, dentro del contenedor y con el modo estricto activo, la misma lógica que usa el controlador:
`DirectorioUsuarios::buscar` → `puede(...roles_api)` → consulta de `FirebaseIdentity`. Para la cuenta de César el
resultado fue directorio=true, rol_api_ok=true y vinculada=true. La tabla quedó con 5 filas activas.
No se hizo un intercambio real porque requiere el ID token de César. La confirmación final llega cuando vuelva a entrar:
`/auth/exchange` debería responder 200.

## Pendientes
- Las cuentas 1, 2, 4 y 5 no tienen segundo factor: recibirán `mfa_requerida` hasta que lo registren.
- El rol `alcalde` no está en `ferias.roles_api`, así que esa cuenta recibirá `sin_permiso`. Si debe usar la API, hay que
  agregar el rol a `FERIAS_ROLES_*`. Es una decisión de negocio y no se cambió.
- Las cuentas que se creen en adelante también deben vincularse con `ferias:identidad-firebase` (y revocarse con `--revoke`).
  Conviene dejarlo en el runbook de altas.
