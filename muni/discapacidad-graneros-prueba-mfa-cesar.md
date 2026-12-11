# discapacidad-graneros: prueba de MFA (laravel-muni-mfa 1.26.0)

Verificado el 23-nov-2026 entre las 12:00 y las 12:20, solo con lecturas en producción (`ssh graneros`, Docker rootless del
usuario `app-inclusion`). No se tocó nada: ni migraciones, ni caché, ni reinicios, ni escrituras en la base. No se
imprimieron secretos ni datos personales; los usuarios aparecen solo como conteos.

**Veredicto: no hay nada que impida la prueba.** Hay un matiz: el **dispositivo confiable no aparece** hasta que se
encienda la «verificación en dos pasos» (`step_up`) en `/mfa/ajustes`. Por eso la guía lo pone en ese orden.

## 1. Estado verificado

| Punto | Evidencia | Resultado |
|---|---|---|
| Contenedores | `docker ps`: `frankenphp`, `worker` y `reverb` con `ghcr.io/muni-graneros/discapacidad-graneros:sha-bbd1c93`, `Up 54 minutes (healthy)`; `redis` healthy; `mariadb:11` `Up 54 minutes` | OK. `mariadb` no tiene healthcheck definido (`State.Health = null`), así que aparece «Up» y no «healthy» |
| Código en el VPS | `git log -1` en `/srv/app-inclusion/repo`: `bbd1c93 Merge pull request #126`, igual a `origin/main` | OK |
| `/up` | `curl 127.0.0.1:8070/up` → `200`; `https://siredic.municipalidadgraneros.cl/up` → `200` | OK |
| Versión del paquete | `Composer\InstalledVersions::getPrettyVersion('muni-graneros/laravel-muni-mfa')` → `v1.26.0` | OK |
| Migraciones MFA | `migrate:status`: `crear_codigos_mfa_recuperacion` [5]; `crear_dispositivos_mfa_confiables`, `crear_ajustes_mfa`, `crear_canales_mfa_confirmados` y `agregar_telegram_chat_id_a_users` [6] Ran. Pendientes: 0 | OK. Las 4 de hoy forman el lote 6 |
| Tablas | `mfa_recovery_codes`, `mfa_dispositivos_confiables`, `mfa_settings`, `mfa_canales_confirmados` | OK |
| Rutas (`route:list --path=mfa -v`) | `verificar-mfa` (desafío: web, auth, AcotarVidaDeSesion); `mfa/metodos` (inscripción de TOTP y passkey, códigos de recuperación y dispositivos confiables: + `ExigirMfaVerificado`); `mfa/respaldo` (bienvenida); `mfa/metodos/passkey*` y `verificar-mfa/passkey/*` (+ throttle `muni-mfa-passkey`); `mfa/ajustes` (web, auth, AcotarVidaDeSesion, **`ExigirAccesoAjustesMfa`**, `ExigirMfaVerificado`) | OK. Los dispositivos confiables y los códigos de recuperación no tienen ruta propia: viven dentro de `mfa/metodos` |
| Rutas públicas | `/login` 200, `/discapacidad/login` 200; sin sesión, `/verificar-mfa` y `/mfa/ajustes` dan 302 → `/ingresar` | OK, ninguna da 500 |

### Configuración efectiva (`config:cache` activo)

| Clave | Valor |
|---|---|
| `muni-mfa.enabled` / `show_code` | `true` / `false` (correcto en producción) |
| Canales encendidos | `passkey`, `totp`, `email`, `recuperacion` = true; `telegram` = false, `whatsapp` = false |
| Requisitos de Telegram y WhatsApp | ninguno cargado (todos vacíos). En `/mfa/ajustes` aparecerán sin poder encenderse, con su motivo |
| `metodo_minimo` | `null`: no se obliga a nadie a inscribir TOTP ni passkey |
| `ofrecer_respaldo` | `true` |
| Tope diario `intentos_por_dia` | `{"maximo":30,"segundos":86400}` ✔; 5 por minuto; código vigente 10 min |
| `ajustes.rol` | `"administrador"` ✔ (`cache_ttl` 300) |
| `step_up` (dispositivos confiables) | `enabled=false` en configuración y **sin fila en `mfa_settings`** (la tabla está vacía), así que hoy está apagado. TTL de 30 días, máximo 10 dispositivos |
| `webauthn.rp_id` | `siredic.municipalidadgraneros.cl` |
| `mail.default` | `graph` (Microsoft Graph). Sus 6 claves están cargadas; el vencimiento del secreto es `2028-08-12` |
| Notificación del código | `CodigoDeAcceso` implementa `ShouldQueue` → la cola `redis`/`default` la procesan 2 `queue:work` en el worker. La cola tiene 0 trabajos pendientes y `failed_jobs` = 0 |
| `app.url` / entorno | `https://siredic.municipalidadgraneros.cl`, `production`, `debug=false` |

### Usuarios (solo conteos)

- Usuarios en total: **3**, los 3 con el rol `administrador`. El rol `super_admin` no existe en este sistema.
- Con TOTP: 0. Con passkey: 0. Con códigos de recuperación: 0. Dispositivos confiables: 0.
- `mfa_respaldo_ofrecido_en` está lleno en las 3 cuentas: la pantalla de bienvenida «Agrega un método de respaldo» no se
  volverá a mostrar sola.
- No pude identificar la cuenta de César sin leer datos personales: ningún correo contiene «bugueno» ni «cesar». Como las 3
  cuentas son administradoras y ninguna tiene un método fuerte, lo que sigue vale para cualquiera de ellas.

**¿Se le exigirá inscribir MFA a César al entrar?** No se le obligará a inscribir nada (`metodo_minimo = null` y la
bienvenida ya se ofreció). Sí se le exigirá el **segundo factor**: después de la contraseña irá a `/verificar-mfa` y
recibirá un código por **correo**, que siempre está disponible. TOTP y passkey los inscribe él de forma voluntaria desde
«Métodos de verificación».

## 2. Guía de prueba para César

URL: **https://siredic.municipalidadgraneros.cl/login** (el panel está en `/discapacidad`).

1. **Entrar.** Escribe tu usuario y tu contraseña.
   *Deberías ver* «Verificación en dos pasos». Te llega un correo con un código de 6 dígitos, que vale 10 minutos. Escríbelo
   y pulsa «Verificar e ingresar». Si no llega, usa «Enviar otro código» (máximo 3 cada 5 minutos). Después entras a
   `/discapacidad`.
2. **Inscribir TOTP.** En el menú de usuario del panel, abre «Métodos de verificación» (`/mfa/metodos`) → «Aplicación
   autenticadora» → «Configurar aplicación autenticadora». Escanea el QR, o usa «Clave para escribir a mano», y escribe el
   código de 6 dígitos que muestra la app.
   *Deberías ver* el TOTP registrado y, por ser tu primer método fuerte, **los códigos de recuperación en pantalla una
   sola vez** («No se volverán a mostrar»).
   (Opcional: «Passkeys» funciona en el mismo dominio; el correo ya está activo y no requiere inscripción.)
3. **Guardar los códigos de recuperación.** Cópialos (hay un botón para el portapapeles) y guárdalos fuera del equipo.
   Después pulsa «Ya los guardé».
   *Deberías ver* la sección «Códigos de recuperación» con «Te quedan N códigos sin usar» y el botón «Generar códigos
   nuevos», que invalida los anteriores.
4. **Abrir `/mfa/ajustes` como administrador.** Usa el enlace del menú o entra directo.
   *Deberías ver* «Ajustes del segundo factor» con una casilla por canal: passkey, TOTP, correo (no se puede apagar),
   recuperación, Telegram y WhatsApp (estos dos sin poder encenderse, porque les faltan credenciales) y la verificación en
   dos pasos. El campo «Motivo del cambio (obligatorio)» queda registrado en la auditoría.
   - Para probar los dispositivos confiables, **enciende la verificación en dos pasos (`step_up`)**. Escribe un motivo, por
     ejemplo «prueba MFA César 23-nov», y pulsa «Guardar cambios». Deberías ver «Cambios guardados.».
   - Efecto real: desde ahora, toda cuenta con 2 o más canales reales tendrá que verificar dos factores distintos. Hoy eso
     solo te afecta a ti, porque las otras 2 cuentas solo tienen correo. El ajuste se guarda en caché hasta 300 s.
5. **Marcar un dispositivo confiable.** La sección solo aparece con `step_up` encendido y en una sesión que se verificó
   con **dos factores distintos**. Cierra la sesión («¿No eres tú? Cerrar sesión» o el menú) y vuelve a entrar.
   *Deberías ver* que te pide un factor y luego otro distinto, por ejemplo TOTP y después el código por correo. Ya dentro,
   en `/mfa/metodos` → «Dispositivos confiables» → «Confiar este dispositivo».
   *Deberías ver* «Este dispositivo quedó confiado. La próxima vez te pediremos un solo factor.» y el navegador en la lista.
6. **Probar el cierre y el reingreso.**
   - En el mismo navegador: cierra sesión y entra de nuevo. *Deberías ver* que te pide **un solo** factor.
   - En una ventana privada u otro navegador: *deberías ver* que te pide **dos** factores.
   - Prueba de rescate (opcional): en la ventana privada, elige «Códigos de recuperación» en «Elige cómo verificarte» y usa
     uno. Después en `/mfa/metodos` quedará un código menos.
   - Si usas «Revocar todos los dispositivos», el navegador vuelve a pedir dos factores.
7. **Al terminar.** Si no quieres dejar `step_up` encendido en producción, apágalo en `/mfa/ajustes`, con su motivo.

Topes que conviene conocer: 5 intentos fallidos por minuto y **30 por día por cuenta**. Acertar no reinicia el contador
diario. La sesión dura como máximo 12 horas (`AcotarVidaDeSesion`).

## 3. Bloqueos y observaciones

- **Bloqueos de la prueba: ninguno.** Las migraciones están completas, las rutas responden sin 500, el mailer Graph está
  configurado y su secreto vigente, y el worker está procesando la cola.
- **El dispositivo confiable depende de `step_up`.** Con la configuración actual la sección no se muestra. No es un
  defecto: así funciona el paquete (`stepUpHabilitado`). La guía lo resuelve encendiéndolo desde `/mfa/ajustes`.
- **No validé el envío real del correo.** Para no generar escrituras, no disparé ningún código. Los últimos errores de
  Graph en `laravel.log` son del 24-ago y del 13-nov. Si el código no llega, revisa `storage/logs/worker.log` y
  `failed_jobs`.
- **Ajeno a MFA, pero importante (no corregido):**
  - **Los respaldos fallan a diario.** Mensaje: «falta la clave de cifrado. Configura BACKUP_ARCHIVE_PASSWORD». Hoy
    fallaron `backup:run`, `backup:clean` y `backup:monitor` (56 errores en el log). Corrección propuesta: cargar
    `BACKUP_ARCHIVE_PASSWORD` en el secreto de la isla vía sops y recrear app y worker.
  - `laravel.log` pesa 47 MB, con 3 484 errores históricos de DNS de `redis` y 240 de «La bitácora de accesos no está
    activa». Hoy no hubo errores de Redis. El único error de base de hoy (11:16:54, PDO 2002) coincide con el reinicio del
    despliegue.
  - `mariadb` no tiene healthcheck en el compose.
