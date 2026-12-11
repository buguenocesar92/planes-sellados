# Plataforma/personas: desactivar upload_progress de PHP

Especificación de arquitecto Codex, 2026-10-27. Preparada para revisión/sellado, no ejecutada. Repositorio padre `/home/cesar/Dev/muni/plataforma-graneros`; subapp `personas-graneros/`; base inspeccionada `origin/develop` local `36f32d8`. Fetch/verificación de trabajo concurrente antes de worktree exclusivo del **repo padre**; no crear una falsa rama en la subcarpeta ni modificar el checkout compartido.

## Entrega e implementación coordinada

- Worktree único de entrega: `/home/cesar/Dev/muni/.worktrees/continuacion-20261027-personas-php`.
- Rama: `bugfix/codex-upload-progress-personas-20261027`.
- Slug de la skill: `personas-php-20261027`.
- Copia a sellar: `.superpowers/minimax/personas-php-20261027/plan.md` en la raíz del worktree del padre.
- El padre hará fetch y creará esa ruta desde origin/develop. No crear otro checkout ni ejecutar switch/reset sobre el compartido. Comprobar `.git` y toplevel exacto antes de editar; los commits pertenecen a plataforma-graneros, no a un repositorio anidado supuesto.

Leer AGENTS y comprobaciones Git aplicables. Un coordinador MiniMax y el máximo de subagentes **reales** permitido por el pool ya autorizado, repartidos sin colisión: propietario de INI/test de Tarea 1; verificador de COPY/imagen/evidencia de Tarea 2. El verificador analiza primero y espera el commit para su comprobación de imagen; no cambia el INI ni el test de aceptación. Registrar IDs/logs reales. Si no hay slots o capacidad de subagentes en el proveedor, dejarlo constatado y avanzar en secuencia; no subir límites ni duplicar colas. El coordinador presenta una revisión externa única; no sirven autoaprobaciones.

## Diagnóstico

`personas-graneros/Dockerfile:18` declara `dunglas/frankenphp:1.13.2-php8.4-alpine AS php-base`; su etapa final `FROM php-base` en `:79` copia `docker/php-seguridad.ini` a conf.d en `:130`. El INI termina con `zend.exception_ignore_args = On` y no declara `session.upload_progress.enabled`. Otras cuatro subapps de plataforma sí copian un 99-php2shell-hardening.ini con Off; personas no lo copia ni necesita adoptar sus otros ajustes de memoria.

El test existente `personas-graneros/tests/Unit/IniDeProduccionSinArgumentosTest.php` verifica el COPY y otras directivas. `tests/Unit/MitigacionPhp2ShellTest.php` verifica la frontera de memoria/cgroup y explica expresamente que personas no fija memory_limit=-1. Mantener ambos contratos. app/worker/reverb usan una APP_IMAGE común (`personas-graneros/docker-compose.prod.yml:7,44,65`); no aparece override de upload_progress ni PHP_INI_SCAN_DIR. Apagar esta función es una **mitigación de configuración**, no sustituye el parche PHP ni acredita despliegue.

Reproducción de base realizada sin modificar el repo: el INI de origin/develop se extrajo a `/tmp/plataforma-graneros-upload-source.ini`; PHP CLI local 8.4.27, con `-c <ese-ini>` y `PHP_INI_SCAN_DIR` vacío, devolvió **`1`** para la directiva, rc 0. Es observación real del intérprete local con esa configuración fuente; no se probó la isla ni se declara el valor efectivo de producción.

## Tarea 1 — Test rojo y directiva mínima en el INI existente

Archivos exactos: crear `personas-graneros/tests/Unit/UploadProgressDesactivadoTest.php`; modificar únicamente `personas-graneros/docker/php-seguridad.ini`. No copiar el INI de otra subapp, no cambiar memoria/cgroup, Dockerfile, composer.lock, compose ni entrypoint.

Test completo, primero:

```php
<?php

declare(strict_types=1);

namespace Tests\Unit;

use PHPUnit\Framework\TestCase;
use Symfony\Component\Process\Process;

class UploadProgressDesactivadoTest extends TestCase
{
    public function test_php_carga_el_ini_revisado_y_apaga_el_progreso_nativo(): void
    {
        $ini = dirname(__DIR__, 2).'/docker/php-seguridad.ini';
        $this->assertFileExists($ini);

        $proceso = new Process(
            [PHP_BINARY, '-c', $ini, '-r',
                'echo json_encode(["ini" => php_ini_loaded_file(), "valor" => ini_get("session.upload_progress.enabled")], JSON_THROW_ON_ERROR);'],
            null,
            ['PHP_INI_SCAN_DIR' => ''],
        );
        $proceso->setTimeout(15);
        $proceso->run();

        $this->assertTrue($proceso->isSuccessful(), $proceso->getErrorOutput());
        $salida = json_decode($proceso->getOutput(), true, flags: JSON_THROW_ON_ERROR);
        $this->assertSame(realpath($ini), realpath((string) $salida['ini']));
        $this->assertNotSame(false, $salida['valor'], 'PHP no reconoce la directiva de la extensión session.');
        $this->assertContains(
            strtolower((string) $salida['valor']),
            ['', '0', 'off', 'false', 'no'],
            'La configuración real de PHP mantiene activo session.upload_progress.enabled.',
        );
    }
}
```

Es una prueba PHPUnit sin aplicación/BD. Symfony Process es una dependencia ya disponible. El proceso hijo solo ejecuta PHP con el INI fuente; PHP_INI_SCAN_DIR vacío evita interferencia del host. No usa -n, que ignoraría la configuración. Esperado en base: rojo porque la directiva no está apagada explícitamente.

Tras el rojo, añadir al final de `personas-graneros/docker/php-seguridad.ini`:

```ini
; Laravel gestiona su sesión; no necesita el progreso de subidas de PHP.
; Mitigación defensiva de PHP2Shell: no escribir progreso en sesiones nativas.
session.upload_progress.enabled = Off
```

Conservar expose_php y exception_ignore_args. Ningún cambio en memory_limit, mem_limit, mem_reservation ni uploads de Livewire.

Verificación focalizada **desde la subapp del worktree del padre**:

```bash
cd personas-graneros
DB_DATABASE=upload_progress_personas_test php ./vendor/bin/pest \
  tests/Unit/UploadProgressDesactivadoTest.php \
  tests/Unit/IniDeProduccionSinArgumentosTest.php \
  tests/Unit/MitigacionPhp2ShellTest.php \
  tests/Unit/ImagenAutocontenidaTest.php
./vendor/bin/pint --test tests/Unit/UploadProgressDesactivadoTest.php
git diff --check
```

Esperado tras el cambio: cero fallos y rc 0. Guardar rojo/verde, comandos y rc reales en `.superpowers/minimax/personas-php-20261027/verificacion.txt` en la raíz del repo padre; usar rutas absolutas para la evidencia al cambiar cwd y pipefail con tee. No usar `make test` del padre para probar personas: ese target ejecuta microservicios Python. El Makefile de la subapp sí tiene Pest/stan/pint, pero usa docker compose exec sobre app compartida; no usarlo desde un worktree sin demostrar que el contenedor monta exactamente ese checkout. Los unitarios citados no necesitan conectarse al padrón ni a MariaDB; mantener las guardias `_test` y ausencia de config cacheada del bootstrap.

Commit local en el repo padre `fix(personas): desactiva el progreso nativo de subidas de PHP`.

## Tarea 2 — Validar una imagen candidata sin levantar servicios

Sin nuevos archivos de aplicación. Construir imagen local del worktree con contexto **personas-graneros**, no con el monorepo completo, y tag exclusivo. El builder debe usar únicamente accesos ya disponibles/autorizados del proyecto; nunca copiar `.env`/auth.json ni imprimir tokens para desbloquear el build.

```bash
docker build --progress plain --tag local/personas-upload-progress:revision-20261027 personas-graneros
docker run --rm --pull=never --network none --entrypoint php \
  local/personas-upload-progress:revision-20261027 -r \
  '$v=ini_get("session.upload_progress.enabled"); echo "PHP=".PHP_VERSION." upload_progress=".var_export($v,true).PHP_EOL; exit($v!==false && in_array(strtolower((string)$v),["","0","off","false","no"],true) ? 0 : 1);'
```

Ejecutar estos dos comandos desde la raíz del repo padre, después de volver del cd de la verificación. La prueba de imagen no monta INI ni usa -c/-d: debe medir lo que el Dockerfile final hornea. El entrypoint php evita Laravel, DB/migraciones y servicios; sin red ni puertos. Esperado rc 0; guardar ID de imagen, commit, versión de PHP y valor real. No declarar ese resultado como despliegue del Maestro.

Ejecutar también los tests existentes de imagen/COPY y cgroups del comando anterior. Revisar estáticamente que los tres servicios PHP siguen usando la misma imagen y no montan un conf.d posterior; no resolver compose contra `.env` real ni contactar infraestructura. Si el build falla por credenciales/acceso ausente, dejar bloqueo y completar el resto; la aceptación de imagen queda pendiente, sin inventar verde.

Antes de revisión, escáneres `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` de la skill en el repo padre, con salida/rc reales y alcance del diff. Coordinador único y propietario MiniMax de estos dos archivos; otro subagente puede implementar el plan del scaffold en otro repo si hay slot, sin ampliar el pool activo. Revisión externa obligatoria para configuración de seguridad; ninguna aprobación provisional habilita publicación.

Aceptar solo con diff de los dos archivos de producto de personas, evidencia roja/verde, regresiones existentes sin debilitar y una imagen candidata cuyo INI efectivo dé Off sin overrides. Si falta la imagen, el informe separa “cambio fuente listo” de “validación de imagen pendiente”. Ningún subagente publica, despliega ni reemplaza servicios del Maestro.

## Fuera de alcance

Producción, switches, padrón de personas/BD, nuevos secretos, cambios de host Node, otros microservicios, cambios a memoria/cgroups, actualización de PHP/baseimage, dependencias, deploy/release/merge/push, aplicación del pin rechazado y edición de planes sellados. La entrega es una mitigación local con validación real de imagen; no una afirmación de CVE de runtime eliminado.

PLAN_LISTO
