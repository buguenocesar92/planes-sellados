# Cambios

Formato: [Keep a Changelog](https://keepachangelog.com/es/1.1.0/). Versionado semántico.

## [Sin publicar]

### Seguridad

- **El step-up ya no falla abierto.** `MfaStepUp::requiresTwoChannels()` mezcla
  dos preguntas y las respondía con una sola: si la cuenta tenía menos de dos
  canales, la exigencia se apagaba sola y la verificación quedaba cumplida con
  un solo factor. Ahora la **exigencia** (el interruptor y la confianza del
  dispositivo) y la **disponibilidad** (los canales de la cuenta) son dos
  preguntas separadas: `requiresTwoChannels()` devuelve `true` con el step-up
  habilitado y el dispositivo desconocido, y si no hay un segundo canal
  utilizable el segundo factor **no se marca como verificado** — se lanza
  `Hefesto\Mfa\Errores\StepUpSinSegundoCanal`, un error controlado, nunca un
  `false` que deja pasar. El código de rescate tampoco cierra un step-up
  pendiente: es un solo factor. **Cambio incompatible** para quien tenía el
  step-up habilitado y cuentas con un solo canal: esas cuentas quedan esperando
  un segundo canal (o la exigencia apagada) en vez de entrar con un factor.
- Las acciones del CI quedan fijadas a un sha de 40 caracteres
  (`actions/checkout` y `shivammathur/setup-php`): una etiqueta móvil es una
  etiqueta que cualquiera puede mover, y lo que corre en el CI tiene que ser la
  versión que se revisó. Hay una prueba que avisa si alguna vuelve a flotar.
- **La auditoría de los accesos con segundo factor pasa a ser obligatoria.**
  `spatie/laravel-activitylog` (`^4.12`) sale de `suggest` (donde decía «sin
  él, el paquete funciona igual y **no audita**») y entra en `require`. Los tres
  eventos (`mfa.fallido`, `mfa.verificado`, `mfa.rescate_emitido`) quedan
  siempre escritos. Sin la dependencia, el paquete **no arranca**: se dice al
  principio, y no a mitad de un ataque de fuerza bruta. **Cambio incompatible:**
  quien construía un sistema sin `activitylog` tiene que instalarlo.
- **La purga de códigos MFA en claro pasa de `.stub` a migración instalable.**
  `database/migrations/2026_10_20_000000_purgar_los_codigos_mfa_en_claro.php`
  sustituye al `.stub` (que se borra) y se publica con
  `vendor:publish --tag=hefesto-mfa-migrations`; después, `php artisan migrate`.
  Mientras la migración no se publica, los códigos en claro se quedan en la
  base (y en el respaldo de esa noche).
- El pre-push versionado rechaza el push de tags (`refs/tags/*`, también el borrado)
  salvo `HUMAN_OVERRIDE=1`: los tags los publica César a mano.

### Cambiado

- `hefesto/laravel-shared` y `hefesto/laravel-ui`: `^0.1` → `^0.2`.
- Larastan `^3.0` → `^3.11` (el mismo piso que `hefesto/laravel-shared`).
- `Auditoria` ya no tiene interruptor: se quitan `disponible()` y
  `forzarDisponibilidad()`, y con ellos la clave de configuración
  `hefesto-mfa.auditoria.disponible`. **Cambio incompatible** para quien las
  usara: la auditoría es obligatoria y siempre.
- Los tres eventos de auditoría tienen nombre y método propios
  (`Auditoria::EVENTO_FALLIDO`, `Auditoria::fallo()`, `Auditoria::verificado()`,
  `Auditoria::rescateEmitido()`), para que un consumidor pueda correlacionar la
  auditoría con la cola de correo.

### Corregido

- La purga de códigos MFA en claro conservaba los hashes `$2y$`, `$2b$`,
  `argon2i` y `argon2id`, pero borraba los `$2a$`: son el mismo algoritmo de
  bcrypt y `password_verify` los acepta, así que un código hasheado así era
  válido y la migración —irreversible a propósito— lo dejaba sin código.
  Ahora `$2a$` se conserva, y el SQL que se revisa a mano dice lo mismo que
  corre la migración.
- El README decía que la `v0.2` de `hefesto/laravel-shared` y
  `hefesto/laravel-ui` «aún no está publicada»: ya lo está (`v0.2.0`, y `ui`
  además `v0.2.1`), y es la que resuelve `^0.2`.

## [0.2.0] — 2026-12-01

### Actualización

- **Paso obligatorio antes de desplegar**: publicar y correr las migraciones
  nuevas. Sin esto, la pantalla del segundo factor da error 500 y nadie entra
  al panel:

  ```bash
  php artisan vendor:publish --tag=hefesto-mfa-new-migrations
  php artisan migrate
  ```

  Las tablas nuevas son `mfa_recovery_codes`, `mfa_trusted_devices` y
  `mfa_settings`. La última la lee el registro de
  canales en cada carga de la pantalla MFA: si no existe, el error aparece al
  entrar, no al instalar.

### Seguridad

- Piso de Filament subido a `^5.12.2`: las versiones `< 5.12.1` están
  afectadas por 18 avisos publicados (bypass de autorización en acciones
  montadas, XSS del `RichEditor`, enumeración de correos en el login y
  aislamiento de tenancy). La suite (Pest), PHPStan nivel 8 y Pint pasaron con
  la versión nueva sin cambios de código.
- La auditoría del segundo factor ya no guarda la huella de la IP ni el tipo
  de dispositivo que se deducía del user-agent: la constancia dice quién
  intentó, cuándo y por qué, y nada más. La IP tampoco se lee (Ley 21.719,
  minimización: para ver que una cuenta acumula intentos no hace falta saber
  desde dónde).
- Piso de Filament subido a `^5.10.1`: las versiones `>=5.0.0 <5.10.0` están
  afectadas por cuatro avisos publicados el 2026-10-08 (GHSA-6p72-cx74-63f5,
  GHSA-jpwg-8rw9-v3jj, GHSA-q2ph-j76w-c7qx, GHSA-9g92-9qj5-cqjc). Notas de
  actualización de 5.10: `FileUpload` guarda con un nombre generado por hash,
  el estado de autenticación (MFA por correo) queda acotado por guard y modelo,
  y las peticiones iniciales de widgets y relation managers pasan por la
  autorización. La suite pasa sin cambios de código.
- El paquete ya no guarda estado mutable en propiedades estáticas: bajo Octane
  el proceso sirve muchas peticiones y lo que una dejaba en una estática se lo
  heredaba a la siguiente. `Auditoria` decide por configuración (no por una
  estática), `Estilos` lee el CSS en cada render y los patrones de exención
  viven en `PatronesDelPanel`, un servicio que solo memoriza nombres de ruta.
  El código nunca sale de la base en claro (sigue hasheado) y ningún canal
  guarda cuentas, códigos ni sesiones.

### Agregado

- Códigos de recuperación de un solo uso.
- Dispositivos confiables, step-up de dos canales y página Filament de
  superadmin con ajustes persistidos y auditoría sin secretos.

- Canales del segundo factor (patrón Strategy): `MfaChannelInterface`
  (`Hefesto\Mfa\Contracts`) es el contrato de un canal, `MfaChannelRegistry`
  elige el habilitado, disponible y prioritario, y `CorreoMfaChannel` es el
  primer canal: el correo, con su comportamiento intacto. Los canales se
  registran con la etiqueta `hefesto-mfa.channels`, así que un sistema puede
  agregar su propio canal sin tocar la pantalla. `MfaChallenge` es el
  resumen que devuelve un canal (nunca lleva el código en claro) y
  `MfaChannelConDesafio` es el contrato opcional de los canales que reutilizan
  o reemplazan el desafío vigente.
- Configuración `hefesto-mfa.canales` (por ahora, el correo): `etiqueta`,
  `habilitado` y `prioridad`. El correo es obligatorio y no se puede apagar.
- CI en GitHub Actions (`.github/workflows/ci.yml`): Pint, PHPStan nivel 8, Pest y
  `composer audit` en PHP 8.4 y 8.5. Instala `hefesto/laravel-ui` y
  `hefesto/laravel-shared` (privados) con `COMPOSER_AUTH` y el secreto
  `HEFESTO_READ_TOKEN`.

### Seguridad

- `ruta_de_salida` solo exime si es el nombre exacto de una ruta registrada
  (`Route::has`) que no alcanza al panel: un comodín como `filament.*` ya no
  apaga el segundo factor de todo el panel.
- El tope diario de intentos (`intentos_por_dia`) cuenta solo los códigos que
  llegan a compararse: lo que ya rechazó el tope por minuto, o un código mal
  formado, no lo gasta. Una ráfaga ya no bloquea 24 horas a la persona legítima.

### Corregido

- Verificar el código y consumirlo es ahora atómico (UPDATE condicional): dos
  sesiones con el mismo código ya no quedan ambas verificadas.
- La página de ajustes MFA se registra en la configuración del panel Filament y
  hereda sus middlewares, incluido el segundo factor; ya no existe una ruta
  paralela fuera del panel.
- Las tres migraciones nuevas se publican con la etiqueta
  `hefesto-mfa-new-migrations`, separada de la migración de purga histórica.
- La migración de purga y su SQL reconocen también hashes argon2i/argon2id y
  bcrypt `$2b$`; antes borraban códigos válidos con esos drivers.

### Cambiado

- `make audit` (`composer audit`) y se incluye en `make check`.
- El paquete exige PHP 8.4+ y Laravel 13 (`illuminate/*` a `^13.0`), y el CI
  prueba PHP 8.4 y 8.5.
- La pantalla del segundo factor (`VerificarMfa`) ya no sabe de correo: pide un
  desafío al canal que le elige el registro y lo verifica por el mismo canal
  por el que se envió. Su comportamiento (topes, cola caída, reenvío, auditoría
  y consumo atómico) no cambia.

### Eliminado

- Los canales Telegram y WhatsApp no salen en esta versión (decisión del 1-dic-2026): se quitaron su código, configuración, rutas, vistas, migración y pruebas, y la dependencia `chillerlan/php-qrcode`. Nunca se publicaron; quien haya instalado el paquete desde develop y corrido sus migraciones debe borrar la tabla `mfa_telegram_links` (guardaba el `chat_id` cifrado) y las variables `HEFESTO_MFA_TELEGRAM_*` y `HEFESTO_MFA_WHATSAPP_*` de su `.env`.

## [0.1.0] — 2026-10-05

### Agregado

- Primera versión de `hefesto/laravel-mfa`, importada desde una base propia:
  pantalla de verificación en dos pasos por correo, middleware
  `ExigirSegundoFactor` persistente en Livewire, notificación en cola,
  `panel:codigo-de-rescate`, topes por minuto, por día, de reenvío y de envío
  al recargar, auditoría con huella de IP (HMAC) y configuración `hefesto-mfa`
  con etiquetas de publicación `hefesto-mfa-config`, `hefesto-mfa-views` y
  `hefesto-mfa-migrations`.
- Marca de la pantalla neutra y configurable (`marca.logo`, `marca.pie`,
  `titulo`, `subtitulo`).
