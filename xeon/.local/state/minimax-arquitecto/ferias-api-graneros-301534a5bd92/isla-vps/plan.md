# Plan: isla `app-ferias` en el VPS municipal para la API (despliegue sin GitHub todavía)

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones`. El constructor SOLO escribe
archivos del repo y corre tests locales: **nunca se conecta por SSH al VPS ni ejecuta nada allá** (eso lo hace el
orquestador tras revisar). Reglas: commit por tarea `git commit --only -- <rutas>`, español Conventional Commits, sin
Co-Authored-By, sin push; Pint/PHPStan limpios; verificación con
`2>&1 | tee -a .superpowers/minimax/isla-vps/verificacion.txt`.

## Diagnóstico (hechos del VPS, relevados por el orquestador)

- Islas: usuario `app-<x>`, home `/srv/app-<x>`, Docker **rootless** por usuario (linger, `dockerd-rootless-setuptool`),
  delegate.conf compartido (no pisar). Molde: `/home/cesar/Dev/muni/plataforma-graneros/deploy/vault/isla-vault.sh`
  (leerlo y seguir su estilo y sus comentarios: subuid/subgid una sola línea, `sudo -iu … env XDG_RUNTIME_DIR=…`).
- UIDs en uso hasta 1012 (`app-escaneo`). Para esta isla: `UID_ISLA=1013`, usuario `app-ferias`.
- Puertos de loopback ocupados: 8010 8030 8040 8050 8051 8060 8070 8080 8090 8120 8130. **Esta isla: 8140.**
  (El 8070 que tenía `docker-compose.prod.yml` está tomado por otra isla: cambiarlo.)
- Caddy del host: `/etc/caddy/Caddyfile`, binario en `/usr/local/bin/caddy`, respaldo previo con nombre
  `Caddyfile.antes-<sistema>-<fecha>`, validar con `caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile`
  antes de `systemctl reload caddy`. Bloques existentes usan `encode zstd gzip`, log en `/var/log/caddy/<x>.log`
  con `roll_size 20mb`/`roll_keep 10` y cabeceras `?Strict-Transport-Security …`, `-Server`.
- 443 del origen restringido a Cloudflare (`/root/origen-solo-cloudflare.sh`): el DNS de la API va en **naranja**.
- Correo municipal: Microsoft Graph (`MAIL_MAILER=graph`, variables `MICROSOFT_GRAPH_TENANT_ID`, `_CLIENT_ID`,
  `_CLIENT_SECRET`, `_REMITENTE`, `_SECRET_VENCE`) ya configurado en `/srv/app-atencion/repo/.env`.
- Sin repo en GitHub aún: el código llega por `rsync` desde el Xeon y la imagen se construye **en la isla** (como
  `isla-validar.sh` de app-atencion: override con `build:` y `pull_policy: never`).

## Tarea 1 — Compose de producción

`docker-compose.prod.yml`: app en `127.0.0.1:8140:8000`. Credencial de Firebase montada de solo lectura desde
`${FIREBASE_SA_HOST_PATH:-/srv/app-ferias/secretos/firebase-sa.json}` a `/run/secrets/firebase-sa.json`, y
`FIREBASE_CREDENTIALS=/run/secrets/firebase-sa.json` en app y worker. Nuevo `deploy/compose.isla.yml` (override de
construcción local: `build: {context: ., dockerfile: Dockerfile}`, `pull_policy: never`, imagen `ferias-api:isla` para
app y worker). Verificación: `docker compose -f docker-compose.yml -f docker-compose.prod.yml -f deploy/compose.isla.yml config -q`.

## Tarea 2 — `deploy/isla-ferias-api.sh` (root, idempotente)

Basado en `isla-vault.sh`, 7 pasos con mensajes `msg/ok`:
1. Usuario `app-ferias` uid 1013, home `/srv/app-ferias` (si el uid está tomado, fallar).
2. subuid/subgid: exactamente una línea.
3. delegate.conf: si existe, respetarlo; si no, crearlo.
4. linger + Docker rootless (igual que el molde).
5. Directorios `/srv/app-ferias/repo` y `/srv/app-ferias/secretos` (700, dueño app-ferias). Si se pasa
   `--firebase-sa <ruta>`, instalarlo como `secretos/firebase-sa.json` 0400 dueño app-ferias (no imprimir contenido).
6. `.env` en `/srv/app-ferias/repo/.env` (600) **solo si no existe**: generado en el servidor desde `.env.example` con
   `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL=https://api-ferias.municipalidadgraneros.cl`, `APP_KEY` nuevo
   (`base64:` + `openssl rand -base64 32`), contraseñas de base y Redis aleatorias (`openssl rand -hex 24`),
   `FIREBASE_PROJECT_ID=ferias-graneros`, `FIREBASE_PROJECT_NUMBER=806399320643`,
   `FERIAS_CORS_ORIGENES=https://ferias.municipalidadgraneros.cl,https://ferias-graneros.web.app`,
   `TRUSTED_PROXIES=127.0.0.1,172.16.0.0/12`, `MAIL_MAILER=graph` y las 5 variables `MICROSOFT_GRAPH_*` **copiadas por
   `grep` desde `/srv/app-atencion/repo/.env` sin mostrarlas** (si no existen, dejar `MAIL_MAILER=log` y avisar).
   Nunca imprimir valores.
7. Nada más: el arranque lo hace el script de despliegue.
Al final imprime los pasos manuales (DNS naranja `api-ferias` → IP del VPS; bloque de Caddy de la Tarea 3; validar y
recargar; comprobar `curl https://api-ferias.municipalidadgraneros.cl/up`).

## Tarea 3 — `deploy/Caddyfile.ferias-api` (bloque listo para pegar)

```
# API de inscripciones de ferias (isla app-ferias, 127.0.0.1:8140). DNS en naranja (Cloudflare):
# la IP real llega en CF-Connecting-IP y el 443 del origen solo acepta rangos de Cloudflare.
api-ferias.municipalidadgraneros.cl {
    encode zstd gzip
    reverse_proxy 127.0.0.1:8140 {
        header_up X-Forwarded-For {remote_host}
    }
    log {
        output file /var/log/caddy/api-ferias.log {
            roll_size 20mb
            roll_keep 10
        }
    }
    header {
        ?Strict-Transport-Security "max-age=31536000; includeSubDomains"
        ?X-Content-Type-Options "nosniff"
        ?X-Frame-Options "DENY"
        ?Referrer-Policy "no-referrer"
        -Server
    }
}
```

## Tarea 4 — `deploy/desplegar-isla.sh` (se corre en el Xeon)

`deploy/desplegar-isla.sh [--host graneros]`:
1. Verifica que el árbol esté limpio y muestra el commit.
2. `rsync -az --delete` del repo a `graneros:/srv/app-ferias/repo/` excluyendo `.git`, `vendor`, `node_modules`,
   `.env`, `storage/logs/*`, `.superpowers`, `docker-compose.override.yml`, `public/storage`; luego `chown -R
   app-ferias:app-ferias` (vía `ssh graneros`).
3. En la isla (como app-ferias, con el entorno rootless del molde): `docker compose --env-file .env -f
   docker-compose.yml -f docker-compose.prod.yml -f deploy/compose.isla.yml build app` y `up -d --wait`;
   `php artisan migrate --force` dentro del contenedor app; `php artisan config:cache`.
4. Salud: `curl -fsS http://127.0.0.1:8140/up` desde el VPS; si falla, mostrar `logs app --tail 40` y salir con error.
Idempotente, `set -euo pipefail`, sin imprimir secretos.

## Tarea 5 — App Check de desarrollo (solo local)

Para probar el formulario contra la API local: si `app()->environment('local')` **y** `FIRESTORE_EMULATOR_HOST`
está definida, el binding de `VerificadorAppCheck` acepta el token literal `dev`. En cualquier otro entorno, `dev` se
rechaza. Test EXACTO `tests/Feature/Ferias/AppCheckDevTest.php`:
```php
<?php
// tests/Feature/Ferias/AppCheckDevTest.php — no modificar sin el arquitecto.
use App\Ferias\Contratos\VerificadorAppCheck;

it('fuera de local el token dev se rechaza', function () {
    app()->detectEnvironment(fn () => 'production');
    putenv('FIRESTORE_EMULATOR_HOST=127.0.0.1:8181');
    app()->forgetInstance(VerificadorAppCheck::class);
    expect(app(VerificadorAppCheck::class)->verificar('dev'))->toBeFalse();
    putenv('FIRESTORE_EMULATOR_HOST');
});

it('en local sin emulador el token dev se rechaza', function () {
    app()->detectEnvironment(fn () => 'local');
    putenv('FIRESTORE_EMULATOR_HOST');
    app()->forgetInstance(VerificadorAppCheck::class);
    expect(app(VerificadorAppCheck::class)->verificar('dev'))->toBeFalse();
});
```

## Tarea 6 — README-despliegue

Sección "Isla app-ferias": orden exacto (1. `scp`/instalar firebase-sa; 2. `isla-ferias-api.sh`; 3.
`desplegar-isla.sh`; 4. Caddy; 5. DNS), cómo rotar la cuenta de servicio, y que al existir el repo en GitHub se pasa
al patrón de runner + GHCR de las demás islas. Advertencia: la cuenta de servicio es de un proyecto Firebase en una
cuenta personal (decisión de César, temporal).

## Verificación
`make test` verde (suite completa), PHPStan 0 errores, `bash -n deploy/*.sh` sin errores de sintaxis,
`shellcheck deploy/*.sh` si está disponible, `docker compose … config -q` OK.

## Fuera de alcance
Conectarse al VPS, DNS, Caddy real, GitHub.

PLAN_LISTO
