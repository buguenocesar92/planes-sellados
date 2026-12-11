# Plan: el token de Composer no se escribe en disco (CI e imagen)

Plantilla para aplicar **repo por repo** (un slug y un sellado por repo). Borrador: no está sellado.

**Repos y orden** (refs `origin/develop` locales al 2026-11-16, sin `git fetch`; `origin/main` tiene las mismas ocurrencias):

1. Token en una capa de la etapa `vendor` exportada a la caché de Actions (partes A y B):
   `scaffold-laravel-filament-pwa` (primero: es la plantilla que genera los demás), `dispositivos-graneros`, `ferias-api-graneros`.
2. Jobs que construyen imagen y además instalan con `--global` (parte A):
   `control-acceso-graneros` (`imagen.yml:119`), `licencias-graneros` (`cd.yml:164`), `rrhh-graneros` (`cd.yml:177`, `ci.yml:372`),
   `discapacidad-graneros` (`ci-cd.yml:500`), `feria-graneros` (`ci.yml:472`).
3. Solo `ci.yml` y afines (parte A): `paginaweb-graneros`, `seguridad-graneros`, `atencionvecino`, `credenciales-graneros`,
   `plataforma-graneros`, `laravel-muni-mfa`, `laravel-muni-ui`.

`web-graneros` y `ferias-api-despliegue-20261026` son segundos checkouts de `paginaweb-graneros` y `ferias-api-graneros`:
no se tocan aparte. `seguridad-graneros-mfa` es otro checkout de `seguridad-graneros`.

## Diagnóstico

- **El runner del CI es efímero (verificado en el código del host).** `/etc/systemd/system/ci-xeon-vm@.service:14` arranca
  `qemu-vm slot-%i job no`; `/home/cesar/Dev/scripts/ci-xeon/host/qemu-vm:45` traduce `no` a `snap=on` y la línea 93 monta
  `golden.qcow2` con `snapshot=on`. El guest corre un solo job con JIT y se apaga
  (`/home/cesar/Dev/scripts/ci-xeon/guest/ci-xeon-arranque:89-95`). La caché compartida es un squashfs de solo lectura y solo cubre
  `~/.cache/composer`, `~/.npm`, Playwright y el tool cache (`ci-xeon-arranque:66-83`); `~/.config/composer` no se comparte.
  Luego `composer config --global github-oauth` **no deja el token para un job posterior**.
- **Lo que sí queda:** dentro del mismo job, `~/.config/composer/auth.json` sigue legible para todos los pasos siguientes
  (tests, `npm ci`, Playwright, build de imagen). Es exposición innecesaria aunque la VM se destruya.
- **Ningún job de despliegue** (`[self-hosted, municipal|despliegue|vps|escaneo|accesos|munigraneros]`) corre Composer ni recibe
  `COMPOSER_GH_TOKEN`: solo `GITHUB_TOKEN` para bajar la imagen.
- **Hallazgo más serio, en Dockerfile:** `scaffold-laravel-filament-pwa/Dockerfile:66-73`, `dispositivos-graneros/Dockerfile:65-72` y
  `ferias-api-graneros/Dockerfile:84-91` escriben el token en `$COMPOSER_HOME/auth.json` (`/tmp/auth.json` en `composer:2`) dentro de
  la etapa `vendor` y no lo borran. El secreto entra por `--mount=type=secret`, pero el archivo queda en la capa. La imagen final
  no lo lleva (solo copia `/app/vendor`), pero `desplegar.yml` exporta con `cache-to: type=gha,mode=max`, que incluye las capas de
  etapas intermedias. Que el token esté hoy en esa caché es inferido, no se inspeccionó.
- **Por qué `COMPOSER_AUTH` y no `COMPOSER_HOME: ${{ runner.temp }}/composer`:** `COMPOSER_AUTH` no escribe nada. Comprobado con
  Composer 2.8.9 local: `COMPOSER_AUTH='{"github-oauth":{"github.com":"…"}}' composer config --list` muestra el token y no crea
  ningún `auth.json`; un JSON inválido hace fallar a Composer; la cadena vacía se ignora. Mover `COMPOSER_HOME` sigue escribiendo
  el token a disco y además cambia `cache-dir` a `$COMPOSER_HOME/cache` cuando no hay `COMPOSER_CACHE_DIR` (comprobado en la
  misma prueba), lo que rompería la caché de descargas en `ubuntu-latest`. `COMPOSER_AUTH` no toca `COMPOSER_CACHE_DIR` (el que
  fija el guest del Xeon) ni el `actions/cache` de `vendor`.
- La variable se arma en el shell y **no** con `env: COMPOSER_AUTH: '{…${{ secrets.X }}…}'`: en las PR de Dependabot el secreto
  llega vacío y un token vacío hace que Composer mande una autenticación inválida y falle hasta con paquetes públicos (lo dicen
  los comentarios de los propios `ci.yml`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es cambiar cómo el CI entrega una credencial a Composer; no hay estructura de código que diseñar.

## Tarea 1

Rama `fix/token-composer-sin-disco` desde `develop`. TDD: primero el test candado (rojo), luego los reemplazos (verde).

### Test de aceptación (candado)

Crear `tests/Feature/TokenDeComposerNoQuedaEnDiscoTest.php`. Usa `dirname(__DIR__, 2)` y no `base_path()` para que sirva también
en los paquetes con Testbench (`laravel-muni-mfa`, `laravel-muni-ui`).

```php
<?php

/*
 * El token de los paquetes privados llega a Composer por la variable COMPOSER_AUTH, que no escribe nada.
 * `composer config [--global] github-oauth…` lo deja en un auth.json: en el runner queda legible para el
 * resto del job, y en un Dockerfile queda en la capa (y en la caché de build exportada con mode=max).
 */
function lineasQueGuardanElTokenDeComposer(string $texto): array
{
    $malas = [];

    foreach (explode("\n", $texto) as $numero => $linea) {
        if (preg_match('/^\s*#/', $linea) === 1 || str_contains($linea, '--unset')) {
            continue;
        }

        if (preg_match('/\bcomposer\s+config\b[^\n]*github-oauth/', $linea) === 1) {
            $malas[] = ($numero + 1).': '.trim($linea);
        }
    }

    return $malas;
}

it('ningún workflow ni acción guarda el token de Composer con composer config', function (): void {
    $raiz = dirname(__DIR__, 2);
    $archivos = array_merge(
        glob($raiz.'/.github/workflows/*.y*ml') ?: [],
        glob($raiz.'/.github/actions/*/*.y*ml') ?: [],
    );
    $hallazgos = [];

    foreach ($archivos as $ruta) {
        foreach (lineasQueGuardanElTokenDeComposer((string) file_get_contents($ruta)) as $linea) {
            $hallazgos[] = basename($ruta).':'.$linea;
        }
    }

    expect($archivos)->not->toBeEmpty()->and($hallazgos)->toBe([]);
});

it('ninguna instrucción RUN de un Dockerfile deja el token de Composer en la capa', function (): void {
    $raiz = dirname(__DIR__, 2);
    $hallazgos = [];

    foreach (array_merge(glob($raiz.'/Dockerfile*') ?: [], glob($raiz.'/*/Dockerfile*') ?: []) as $ruta) {
        // Una instrucción por elemento: las líneas terminadas en «\» se unen.
        $instrucciones = preg_split('/(?<!\\\\)\n/', (string) file_get_contents($ruta)) ?: [];

        foreach ($instrucciones as $instruccion) {
            $escribe = preg_match('/\bcomposer\s+config\b(?![^\n]*--unset)[^\n]*github-oauth/', $instruccion) === 1
                || preg_match('/\b(cp|mv|tee|cat)\b[^\n]*auth\.json/', $instruccion) === 1;
            $limpia = preg_match('/--unset\s+github-oauth|\brm\b[^\n]*auth\.json/', $instruccion) === 1;

            if ($escribe && ! $limpia) {
                $hallazgos[] = str_replace($raiz.'/', '', $ruta).': '.substr(trim($instruccion), 0, 80);
            }
        }
    }

    expect($hallazgos)->toBe([]);
});
```

El segundo caso admite el patrón «poner y quitar en la misma RUN» que ya usan `atencionvecino` y `plataforma-graneros`
(no se reescriben en este plan). En un repo sin Dockerfile pasa en vacío.

### Parte A — workflows (todos los repos de la lista)

En **cada** paso que hoy hace `composer config --global github-oauth.github.com …`, reemplazar ese bloque y dejar el resto del
paso igual (se conserva tal cual la expresión `env: COMPOSER_GH_TOKEN:` que ya tenga el repo, sea `secrets.COMPOSER_GH_TOKEN`,
`secrets.COMPOSER_GH_TOKEN || secrets.GITHUB_TOKEN` o `secrets.GITHUB_TOKEN`):

```yaml
      - name: Instalar dependencias
        env:
          COMPOSER_GH_TOKEN: ${{ secrets.COMPOSER_GH_TOKEN }}
        run: |
          # El token viaja en COMPOSER_AUTH, solo en el entorno de este paso: no se escribe
          # en ~/.config/composer/auth.json y los pasos siguientes del job no lo ven.
          # Con el token en blanco (PR de Dependabot) no se define: un token vacío hace
          # fallar a Composer hasta con los paquetes públicos.
          if [ -n "$COMPOSER_GH_TOKEN" ]; then
              COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$COMPOSER_GH_TOKEN")"
              export COMPOSER_AUTH
          else
              echo "::notice::Sin COMPOSER_GH_TOKEN: solo se podrán bajar paquetes públicos."
          fi
          composer config policy.advisories.block false
          composer install --no-interaction --prefer-dist --no-progress
```

- La última línea (`composer install …`, con sus reintentos y banderas) es la que ya tenga cada paso: no se cambia.
- Si un paso posterior del mismo job vuelve a bajar paquetes privados (`generador.yml:171` del scaffold), lleva su propio bloque.
- Borrar el comentario «`--global`: el token queda en el home del runner…», que deja de ser cierto.
- **Sin paso de limpieza `if: always()`:** no se escribe ningún archivo, así que no hay nada que borrar. El candado es la garantía.
- `paginaweb-graneros` tiene `tests/Feature/PaquetePrivadoEnCiYDespliegueTest.php`, que localiza estos pasos por la cadena
  `github-oauth` (sigue presente en el JSON): correrlo y ajustarlo solo si falla.

### Parte B — Dockerfile (solo `scaffold-laravel-filament-pwa`, `dispositivos-graneros`, `ferias-api-graneros`)

Reemplazar la RUN de la etapa `vendor` que copia o configura `auth.json` por:

```dockerfile
RUN --mount=type=secret,id=composer_auth,required=false \
    if [ -s /run/secrets/composer_auth ]; then \
        credencial="$(tr -d '[:space:]' < /run/secrets/composer_auth)"; \
        case "$credencial" in \
            '{'*) COMPOSER_AUTH="$(cat /run/secrets/composer_auth)" ;; \
            *) COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$credencial")" ;; \
        esac; \
        export COMPOSER_AUTH; \
    fi && \
    composer config policy.advisories.block false && \
    composer install --no-dev --no-interaction --prefer-dist \
        --no-scripts --no-autoloader
```

Mantiene los dos formatos que el Dockerfile ya acepta (token crudo desde `desplegar.yml`, JSON desde `docker-compose.yml`).
Este fragmento no se construyó en esta sesión: el constructor debe verificarlo. Actualizar el comentario de cabecera de la RUN.

### Verificación

```bash
./vendor/bin/pest tests/Feature/TokenDeComposerNoQuedaEnDiscoTest.php      # rojo antes, verde después
./vendor/bin/pest                                                           # suite completa
./vendor/bin/phpstan analyse --memory-limit=2G
# Solo repos con parte B (con un token ficticio; no usar el real):
printf 'ficticio' > "$TMPDIR/tok" && docker build --target vendor --secret id=composer_auth,src="$TMPDIR/tok" -t candado-vendor . \
  ; docker run --rm --entrypoint sh candado-vendor -c 'test ! -e /tmp/auth.json && test ! -e /root/.composer/auth.json && echo SIN_TOKEN_EN_CAPA'
```

El build con token ficticio puede fallar en `composer install` (401 en los paquetes privados); en ese caso verificar la capa con
`--target vendor` sin secreto y revisar que la RUN no contenga escrituras de `auth.json`. El CI del PR en el Xeon confirma la
instalación real con el secreto.

## Fuera de alcance

- Rotar `COMPOSER_GH_TOKEN` y purgar la caché de Actions (`gh cache delete --all`) de los tres repos de la parte B: lo decide y
  ejecuta César tras el merge. Recomendado, porque las capas viejas de la etapa `vendor` siguen en la caché hasta que expiren.
- `docker-compose.prod.yml` con `COMPOSER_AUTH=${COMPOSER_AUTH:-}` en los servicios de producción (`control-acceso-graneros:86,129`,
  `credenciales-graneros:40,60`, `discapacidad-graneros:85,122,155`, `feria-graneros:68,97,131`): si el `.env` del VPS lo define, el PAT
  vive en el entorno de los contenedores. No se leyó ningún `.env`; hallazgo aparte.
- Reescribir los Dockerfile de `atencionvecino` y `plataforma-graneros` (ponen y quitan el token en la misma RUN) y los de
  `paginaweb-graneros` y `seguridad-graneros` (ya usan `--mount=type=secret,…,env=COMPOSER_AUTH`).
- Cambios en `ci-xeon`, en los runners de despliegue, o en `--no-scripts`/`--no-plugins` de `composer install`.
- Push, PR, merge y despliegue: fuera de este plan.

PLAN_LISTO
