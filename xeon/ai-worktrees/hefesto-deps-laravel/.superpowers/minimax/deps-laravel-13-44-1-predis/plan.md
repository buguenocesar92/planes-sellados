# deps-laravel-13-44-1-predis: Laravel 13.44.1 y predis como cliente Redis (resto de #162)

## Diagnóstico

- #162 (`feature/deps-ultimo`) traía tres cambios. Filament ya entró a develop con #184 (`e7644b23`, `filament/filament v5.12.4`), y #162 se cerró. Quedan dos, que este carril trae contra el develop actual:
  - `composer.json:22` pide `"laravel/framework": "^13.0"` y el lock fija `v13.42.0`. `v13.44.1` es la primera 13.x con soporte para PHP 8.6 (laravel/framework#61771, publicada el 2026-11-24). Existe `v13.45.0`, pero tiene menos de dos semanas: se queda en 13.44.1.
  - `predis/predis` no está en `composer.json`. Las imágenes PHP 8.6 no traen la extensión redis hasta que phpredis 6.4.0 salga estable, y necesitan `REDIS_CLIENT=predis`. Hoy una isla 8.6 arrancaría con «Class "Redis" not found» en el primer job. Se toma `^3.7.1` (existe 3.8.0, pero es más nueva de lo que permite la regla de antigüedad). `>= 3.3.0` cierra la inyección de comandos por CRLF de 2026-09.
- `.env.example:142-144` define `REDIS_HOST`, `REDIS_PASSWORD` y `REDIS_PORT`, pero no `REDIS_CLIENT`.
- `config/database.php` no redefine `redis`, y no se toca: el framework fusiona su sección `redis`, y una clave local la reemplazaría entera.
- Fuente: los archivos de `origin/feature/deps-ultimo` (`tests/Feature/ClienteDeRedisTest.php`, `tests/Generador/VersionesDelNucleoPhpTest.php` y los bloques de `.env.example`, `CHANGELOG.md` y `CLAUDE.md`). Se portan con los ajustes de abajo.

## Patrones de diseño (Refactoring Guru)

No aplica: es una actualización de dependencias, configuración documentada y tests de contrato.

## Reglas duras para el constructor

- Sin Docker, sin suite completa, sin PHPStan de todo el repo, sin E2E, sin `npm run build`. Los comandos de verificación van por `~/bin/carga-segura <nombre> -- <comando>`; el constructor no se envuelve a sí mismo.
- `composer update` solo en la forma acotada de la Tarea 1. Prohibido subir `CARGA_MAX*`.
- Cada verificación va con `bash $S/verificar.sh deps-laravel-13-44-1-predis <N> '<comando>'`. `verificacion.txt` solo se anexa.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Los tests que necesiten base de datos no corren en local (MariaDB por `REGEXP_REPLACE`, sin Docker): los cubre el CI del PR. Si un test de este plan resulta necesitar base de datos, se anota y se sigue.
- No hagas push ni abras PR. Commits por tarea con `git commit --only -- <rutas>`, mensajes en español y sin atribución a IA.

## Tarea 1: Laravel ^13.44.1 y predis ^3.7.1

Pasos:
1. Si falta `vendor/autoload.php`: `~/bin/carga-segura deps-install -- composer install --no-interaction --no-progress`.
2. `~/bin/carga-segura deps-require -- composer require 'laravel/framework:^13.44.1' 'predis/predis:^3.7.1' --no-update --no-interaction`
3. `~/bin/carga-segura deps-update -- composer update laravel/framework predis/predis --with-dependencies --with 'laravel/framework:13.44.1' --with 'predis/predis:3.7.1' --no-interaction --no-progress`
4. Commit de `composer.json` y `composer.lock`.

Verificación:

```bash
~/bin/carga-segura deps-validate -- composer validate --no-check-publish --no-interaction
~/bin/carga-segura deps-audit -- composer audit --locked --no-interaction
python3 -c "import json;l={p['name']:p['version'] for p in json.load(open('composer.lock'))['packages']};print(l['laravel/framework'],l['predis/predis'],l['filament/filament']);assert l['laravel/framework']=='v13.44.1' and l['predis/predis']=='v3.7.1' and l['filament/filament']=='v5.12.4'"
```

Criterios de aceptación:
- `composer.json` pide `laravel/framework: ^13.44.1` y `predis/predis: ^3.7.1`.
- El lock fija `laravel/framework v13.44.1` y `predis/predis v3.7.1`. Filament sigue en `v5.12.4`, sin bajar. `bezhansalleh/filament-shield` sigue en `~4.2.0`, sin cambios.
- `composer audit --locked` sale con 0.
- El `git diff` de `composer.lock` toca solo `laravel/framework`, `predis/predis` y lo que arrastre `--with-dependencies`. Ningún `filament/*` cambia de versión.

## Tarea 2: REDIS_CLIENT explícito y su candado

Pasos:
1. En `.env.example`, justo debajo de `REDIS_PORT=6379`, agregar este bloque exacto (el mismo de #162):
   ```
   # Cliente de Redis: phpredis (la extensión, por defecto; la traen las imágenes PHP 8.5)
   # o predis (PHP puro, predis/predis ya viene en composer.json). Las imágenes PHP 8.6
   # usan REDIS_CLIENT=predis hasta que phpredis 6.4.0 salga estable.
   REDIS_CLIENT=phpredis
   ```
2. `git show origin/feature/deps-ultimo:tests/Feature/ClienteDeRedisTest.php > tests/Feature/ClienteDeRedisTest.php`, literal. Tiene 5 casos: la plantilla lo fija y documenta predis; sin variable se cae a phpredis; `config/database.php` no tiene clave `redis`; con phpredis se usa `PhpRedisConnector`; con predis se arma `PredisConnection` con `Predis\Client`. Ningún caso abre una conexión.
3. Commit de `.env.example` y del test.

Verificación:

```bash
~/bin/carga-segura deps-lint-redis -- php -l tests/Feature/ClienteDeRedisTest.php
~/bin/carga-segura deps-pest-redis -- ./vendor/bin/pest tests/Feature/ClienteDeRedisTest.php
grep -qxE 'REDIS_CLIENT=phpredis' .env.example
```

Criterios de aceptación:
- Los 5 casos de `ClienteDeRedisTest` en verde. Si alguno necesitara base de datos, lo decide el CI.
- `config/database.php` sin cambios.

## Tarea 3: candado de versiones del núcleo y documentación

Pasos:
1. `git show origin/feature/deps-ultimo:tests/Generador/VersionesDelNucleoPhpTest.php > tests/Generador/VersionesDelNucleoPhpTest.php`, y ajustar solo lo de Filament: la restricción esperada pasa de `^5.12.0` a `^5.12.3`, que es lo que pide develop en `composer.json` y `packages/hefesto-php/composer.json`. El comentario de cabecera dice que Filament ya está en `^5.12.3` desde #184. Laravel `^13.44.1` y predis `^3.7.1` quedan como en #162.
2. `CLAUDE.md`, tabla de versiones: `laravel/framework` → `v13.44.1`, y agregar la fila `predis/predis` → `v3.7.1`, cliente Redis de las imágenes PHP 8.6 (`REDIS_CLIENT=predis`). Las filas de Filament y Livewire quedan como están en develop.
3. `CHANGELOG.md`, «Sin publicar»: una entrada «Laravel 13.44.1 y predis como cliente Redis», con los puntos de Laravel, predis y `REDIS_CLIENT` de la entrada de #162, sin el párrafo de Filament (ya publicado con #184) ni el de `MfaProtegeAccionesTest`. El comando para sistemas ya generados queda así: `composer require 'laravel/framework:^13.44.1' 'predis/predis:^3.7.1' --no-update` y `composer update laravel/framework predis/predis --with-dependencies --with 'predis/predis:3.7.1'`.
4. Commit de los tres archivos.

Verificación:

```bash
~/bin/carga-segura deps-lint-ver -- php -l tests/Generador/VersionesDelNucleoPhpTest.php
~/bin/carga-segura deps-pest-ver -- ./vendor/bin/pest tests/Generador/VersionesDelNucleoPhpTest.php
grep -q 'predis/predis' CLAUDE.md
grep -q 'Laravel 13.44.1 y predis como cliente Redis' CHANGELOG.md
```

Criterios de aceptación:
- `VersionesDelNucleoPhpTest` en verde con Laravel `^13.44.1`, Filament `^5.12.3` y predis `^3.7.1`.
- `CLAUDE.md` y `CHANGELOG.md` dicen lo mismo que el lock.

## Evidencia final

La registra el carril: empuja la rama `fix/deps-laravel-13-44-1-predis`, abre el PR a develop y anexa `verificar.sh deps-laravel-13-44-1-predis final` con el comando literal acordado (`gh pr checks <N> … --watch --interval 300 && test headRefOid = $(git rev-parse HEAD) && ningún bucket fuera de pass/skipping`). La suite completa, PHPStan completo y los tests con base de datos son ese CI.

Revisión: dependencias, así que revisa Gemini y confirma Opus en solo lectura (decisión de dev-8a, 2-dic; Codex y Copilot sin cuota). Crítica del plan omitida (ARQ_CRITICA_PLAN=0): es el resto de un plan ya criticado y revisado en #162, sin código de aplicación.

## Fuera de alcance

- Filament, sus assets publicados y `MfaProtegeAccionesTest`: ya están en develop desde #184.
- `config/database.php`, `bezhansalleh/filament-shield` y cualquier otra dependencia.
- Laravel 13.45.0 y predis 3.8.0: son más nuevas de lo que permite la regla de antigüedad.

PLAN_LISTO
