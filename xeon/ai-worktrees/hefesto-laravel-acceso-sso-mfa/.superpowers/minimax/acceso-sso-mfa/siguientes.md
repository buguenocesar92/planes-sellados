# Hallazgos para acceso 0.2.2 (auditoría dev-e7, fuera de 0.2.1)

Índice: ~/Dev/reports/personal/auditoria-hefesto-indice-20261201.md. Líneas sobre origin/develop @ 93df29d.

- **ACC-01: tope de contraseña con carrera.** `src/Filament/Ingresar.php:167` comprueba
  `RateLimiter::tooManyAttempts` y `:197-198` cuenta con `RateLimiter::hit` después del intento:
  peticiones concurrentes pasan todas antes de que cuente la primera. Arreglo: `hit` primero y decidir
  por su valor de retorno, como ya hace `src/Livewire/VerificarMfa.php:119` y `:138`.
- **ACC-02: `eximir_tokens_api` exime cualquier token Sanctum.** `src/Http/Middleware/TwoFactorAuthentication.php:152-161`
  (`entroConTokenDeApi`) solo mira que sea un `PersonalAccessToken`, sin habilidades: un token `*`
  o de cualquier ámbito salta la MFA. Arreglo: exigir una habilidad configurable (`tokenCan`) y
  rechazar `*`. **No lo toca el arreglo de SSO** (0.2.1 cambia `SesionSso`, camino aparte en `:89`).
- **ACC-03: MFA apagada deja sesiones «verificadas».** `src/Livewire/VerificarMfa.php:67-68` marca la
  sesión (`TwoFactorAuthentication::marcar`) cuando `acceso.mfa.activa` es false; al reencenderla
  esas sesiones siguen sin segundo factor. Arreglo: no marcar con la MFA apagada (el middleware ya
  deja pasar mientras esté apagada) o atar la marca a una época/configuración.
- **Choque con el paquete mfa al instalarlos juntos.** Misma ruta `mfa.verify`
  (`src/HefestoAccesoServiceProvider.php:133`), mismo alias `mfa` (`:56`) y misma marca de sesión
  `auth.two_factor_verified` (`src/Http/Middleware/TwoFactorAuthentication.php:43`). Arreglo:
  detectar el otro paquete y fallar al arrancar, o prefijar alias/ruta/marca.
- **(0.3.0) Identidad con tenant/conexión.** La marca pasa a clase + id en 0.2.1; dos registros de la misma clase e id en conexiones o tenants distintos seguirían colisionando. El paquete hoy no soporta multi-tenancy (crítica Copilot, slug acceso-marca-tipo).
