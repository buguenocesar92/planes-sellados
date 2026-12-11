hefesto-sso-oidc: hefesto-portal como proveedor OIDC (Passport 13 + capa propia) solo para fundadores

## Objetivo
Next-IA (y luego Next-IA Sitios) entran con la cuenta de Hefesto: Authorization Code + PKCE S256, id_token RS256, logout único.

## Archivos acotados
- composer (laravel/passport ^13), config/sso.php, provider SSO, migraciones de Passport + users.sso_sub + sso_clientes
- app/Sso/*, app/Http/Controllers/Sso/*, app/Http/Middleware/{ExigirPkce,SoloFundadoresSso}.php, app/Jobs/AvisarCierreDeSesionSso.php
- routes/sso.php, resources/views/sso/*, RolesSeeder (fundador), comando hefesto:sso-cliente
- IngresoController.php:69, AutenticadorDeClientes.php:128, RecuperacionDeClaveController.php:135-163

## Invariantes
- redirect_uri por comparación exacta; desconocido => 400 sin Location
- PKCE S256 y nonce obligatorios; código 60 s de un uso; access 10 min; refresh 12 h con rotación
- Aprobar responde 200 con página intermedia; form-action 'self' NO se toca
- MFA del mismo usuario antes de emitir; solo fundadores mientras SSO_SOLO_FUNDADORES=true
- Back-channel en cola, destino solo del registro, sin redirecciones, https
- Llaves fuera del repo; ningún token en logs; claims mínimos (Ley 21.719)

## No tocar
- next-ia/filament-admin (cliente: plan aparte), CSP form-action, two_factor_code, /registro
- Panel /admin y su WireGuard
- Push, PR, merge, despliegue, Docker, llaves o clientes de producción

## Estado y siguiente paso
Construir después de hefesto-portada-ingreso. Empezar por la Tarea 1.
