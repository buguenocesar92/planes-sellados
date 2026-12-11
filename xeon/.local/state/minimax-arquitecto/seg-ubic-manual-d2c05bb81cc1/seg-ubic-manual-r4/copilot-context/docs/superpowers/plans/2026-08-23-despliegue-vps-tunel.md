# Plan — Poner Seguridad Graneros en el VPS municipal (acceso por túnel)

Fecha: 2026-08-23

## Objetivo

Sacar el sistema de la máquina de desarrollo y dejarlo corriendo en el VPS
municipal como una isla más, **sin exponerlo a internet**: publica en la
loopback y se entra por VPN + `ssh -L`, igual que `atencionvecino`.

Publicarlo con dominio propio (Caddy + DNS) es una entrega **posterior**, y por
eso cada decisión que dependa de ello queda anotada acá y en el `.env`.

## Qué queda fuera, y por qué importa

| Fuera del alcance | Consecuencia mientras tanto |
|---|---|
| Dominio y HTTPS público | El panel solo se alcanza por túnel |
| **La app de terreno (APK)** | **No sirve**: los patrulleros están en la calle, sin VPN |
| **Denuncia ciudadana** | Inalcanzable de hecho: ningún vecino llega a `/denuncia` |
| Keystore de firma del APK | Lo genera la Muni; sin él el APK va sin firmar |

## Fase 0 — Higiene del repositorio

- [ ] Resolver los cambios sin commitear: Motion One (`package.json`, `app.js`)
      y la sección de diseño de `CLAUDE.md`.
- [ ] `make pint-test`, `make stan`, `make test`, `make test-js` en verde, con
      la salida a la vista.
- [ ] Empujar los commits pendientes de `develop`.

## Fase 1 — Empaquetado (es donde están los dos defectos de seguridad)

- [ ] **`.dockerignore`**: no existe, y el `Dockerfile` hace `COPY . .`. Hoy la
      imagen se lleva `.env`, `auth.json` (token de paquetes privados), `.git`,
      `node_modules` y `capacitor-www`.
- [ ] **`composer install` en el build**, con
      `--mount=type=secret,id=composer_auth`, en lugar de `COPY vendor ./vendor`.
      El contenido del secreto es el JSON pelado, **sin** el prefijo
      `COMPOSER_AUTH=`.
- [ ] **`docker-compose.prod.yml`**: imagen real
      `ghcr.io/muni-graneros/seguridad-graneros`; publicar en `127.0.0.1:8050`
      (hoy expone `0.0.0.0:8000`); añadir los overrides que faltan de **`reverb`**
      (loopback `127.0.0.1:8051`, sin puerto público, entrypoint de producción)
      y **`osrm`** (`restart`, sin puerto).
- [ ] **Reemplazar `deploy.yml` por `imagen.yml`** con el patrón vigente
      (GHCR + runner self-hosted + comprobación de que la imagen no lleva
      credenciales + reversión automática). El `deploy.yml` actual construye en
      el servidor por SSH y corre `shield:generate --all`, que **escribe
      archivos** y fue una de las cinco causas del incidente del 13-07-2026:
      va `--option=permissions`.
- [ ] **`trustProxies` con `config/proxies.php`** (hoy ausente). No cambia nada
      mientras se entre por túnel; evita que el día que se publique los tres
      rate limiters caigan en una sola cubeta.
- [ ] Verificar el resultado con `docker compose ... config` antes de subir nada.

## Fase 2 — La isla `app-seguridad` en el VPS

Orden no negociable: el `delegate.conf` va **antes** de que exista la sesión de
usuario, o `cpus` no se aplica nunca y el mensaje culpa al kernel.

- [ ] `/etc/systemd/system/user@.service.d/delegate.conf` presente.
- [ ] Usuario `app-seguridad` (uid 1008), `loginctl enable-linger`.
- [ ] Docker rootless propio, `/srv/app-seguridad/repo`.
- [ ] Dos llaves de despliegue de solo lectura: código y `secretos-graneros`
      (una llave no sirve en dos repositorios).
- [ ] Runner self-hosted `[self-hosted, municipal]` como servicio de usuario.
- [ ] Secretos por SOPS/age: `APP_KEY` de **32 bytes** (el generador del
      scaffold produjo una de 36 que tumba el worker), `BACKUP_ARCHIVE_PASSWORD`
      real —hoy trae el marcador del scaffold—, credenciales propias de Reverb,
      correo por Graph, `MFA_ENABLED=true`, `MFA_SHOW_CODE=false`,
      `APP_DEBUG=false`, `TURNO_HORAS_MAXIMAS`, `DESPACHO_RASTRO_DIAS`.
- [ ] `SESSION_SECURE_COOKIE=false` **con comentario**: el túnel no es HTTPS y
      el cifrado lo pone SSH. Pasa a `true` el día que se publique.
- [ ] Grafo de OSRM generado en el servidor (`make osrm-datos`), midiendo la RAM
      antes y después.

## Fase 3 — Primer arranque

- [ ] `up -d --wait` (con `up -d` a secas los `artisan` salen contra una app a
      medio arrancar).
- [ ] `migrate --force`, `RolesSeeder`, superadmin real. **Sin** los cinco
      usuarios de demostración.
- [ ] La migración `patrullas → vehículos` de `PENDIENTE.md` **no aplica**: esta
      base nace vacía, no hay datos viejos que convertir.
- [ ] Ciclo de respaldo completo: `backup:run`, extraer con la clave real y
      restaurar en una base de prueba —nunca sobre la real—.

## Fase 4 — Verificación, con evidencia

- [ ] Las cinco comprobaciones del postmortem: Octane como `www-data`; `.env`
      con dueño `www-data` y `-rw-------`; `config("app.key")` no vacía;
      `/login` responde 200; `production` / `debug=false`.
- [ ] Túnel documentado y probado de punta a punta desde esta máquina.
- [ ] En el navegador, sobre el túnel: login con segundo factor, tablero de
      despacho, mapa, y un incidente real viajando por Reverb.
- [ ] `docs/DESPLIEGUE.md` y `docs/PENDIENTE.md` actualizados con lo que quedó
      corriendo y lo que sigue pendiente.

## Dependencias de terceros

- **Datos reales** (patrullas, tipología de incidentes, usuarios de la
  Dirección): los carga la Muni desde el panel.
- **Keystore del APK**: lo genera la Muni. Si se pierde, la app publicada no se
  puede volver a actualizar.
- **Prueba del APK en un teléfono real**: nunca se ha hecho.
