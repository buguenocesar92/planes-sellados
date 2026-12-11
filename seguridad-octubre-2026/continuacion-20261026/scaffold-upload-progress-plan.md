# Scaffold: desactivar upload_progress de PHP

Especificación de arquitecto Codex, 2026-10-27. Preparada para revisión/sellado, no ejecutada. Repositorio: `/home/cesar/Dev/muni/scaffold-laravel-filament-pwa`. Base inspeccionada: `origin/develop` local `3ad0293`; actualizar refs antes de crear un worktree exclusivo y comprobar que ninguna sesión ya implementó este cambio. No tocar el checkout compartido ni planes sellados de otros frentes.

## Entrega e implementación coordinada

- Worktree único de entrega: `/home/cesar/Dev/muni/.worktrees/continuacion-20261027-scaffold-php`.
- Rama: `bugfix/codex-upload-progress-scaffold-20261027`.
- Slug de la skill: `scaffold-php-20261027`.
- Plan a sellar por el padre: `.superpowers/minimax/scaffold-php-20261027/plan.md` dentro de ese worktree. El documento presente es la especificación revisable; no se ha sellado por escribir PLAN_LISTO.
- El padre hará fetch y creará ese worktree desde origin/develop; este plan no autoriza crear otro ni hacer switch/reset del checkout principal. Verificar antes de editar que el archivo `.git` existe en la ruta y que el toplevel de Git coincide exactamente.

Leer AGENTS aplicables y ejecutar las comprobaciones Git de sesión. Usar el máximo de **subagentes reales MiniMax** que permita la capacidad ya autorizada, con un solo coordinador: un responsable modifica el INI y el test de la Tarea 1; otro responsable verifica COPY/imagen y escribe únicamente evidencia de la Tarea 2. El verificador puede analizar en paralelo, pero la prueba verde de imagen ocurre tras el commit del implementador. Ningún agente duplica edits, compite por la misma etiqueta de imagen ni convierte una revisión propia en APROBADO externo. Registrar IDs reales y reparto; si el proveedor no admite subagentes o no hay slots, dejarlo explícito y ejecutar en secuencia, sin aumentar el pool ni relanzar workers ya activos. No asignar un agente por línea ni añadir tests cosméticos para justificar concurrencia.

## Diagnóstico

`Dockerfile:162` de esa referencia usa `dunglas/frankenphp:1.13.2-php8.5-alpine`; la etapa final copia `docker/php-seguridad.ini` a `/usr/local/etc/php/conf.d/zz-seguridad.ini` en `:206`. El INI contiene expose_php/upload_max_filesize/post_max_size/pcov/zend.exception_ignore_args, pero no `session.upload_progress.enabled`. No se encontró otra directiva de upload_progress en Dockerfile, docker/, entrypoint, configuración ni compose de esa referencia. El compose productivo usa una misma APP_IMAGE para app/worker/reverb (`docker-compose.prod.yml:19,49,68`); ninguno modifica PHP_INI_SCAN_DIR ni añade un `-d` que cambie upload_progress.

Los tests existentes `tests/Unit/IniDeProduccionSinArgumentosTest.php` ya verifican el INI y su COPY en la etapa final. Falta una prueba que ejecute PHP leyendo ese INI y exija el apagado de upload_progress. Apagarlo es una **mitigación de configuración** del tercer fallo PHP2Shell citado por el plan maestro; no se presentará como instalación de un parche del intérprete ni como prueba del estado de producción.

Se comprobó una reproducción de base de solo lectura: el INI de origin/develop se extrajo a `/tmp/scaffold-laravel-filament-pwa-upload-source.ini` y `/usr/bin/php -c <ese-ini> -r 'echo ini_get("session.upload_progress.enabled");'` con `PHP_INI_SCAN_DIR` vacío devolvió **`1`**, PHP CLI local 8.4.27, rc 0. Esto prueba que el INI fuente no desactiva la función en ese intérprete; no afirma nada nuevo de la imagen de producción. El test de aceptación debe demostrar rojo→verde en el worktree de entrega.

## Tarea 1 — Test rojo y cambio mínimo del INI

Archivos exactos: crear `tests/Unit/UploadProgressDesactivadoTest.php`; modificar únicamente `docker/php-seguridad.ini`. No modificar Dockerfile, compose, entrypoints, versiones, memoria ni política de subidas.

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

La prueba usa Symfony Process ya disponible por Laravel; no arranca la aplicación, no conecta a BD, no lee `.env`, no instala paquetes y no toca servicios. PHP_INI_SCAN_DIR vacío aísla el ensayo de otros INI del host. No usar `php -n`: ignoraría el INI que queremos probar. Con el INI antiguo el valor por omisión de PHP permanece encendido, por lo que el test debe fallar.

Después del rojo añadir al final del INI, conservando las directivas existentes:

```ini
; Laravel gestiona su sesión; no necesita el progreso de subidas de PHP.
; Mitigación defensiva de PHP2Shell: no escribir progreso en sesiones nativas.
session.upload_progress.enabled = Off
```

No cambiar `upload_max_filesize`, `post_max_size`, `zend.exception_ignore_args`, `expose_php` ni pcov. El generador copia este INI por su flujo existente, sin otro archivo que mantener.

Comandos focalizados desde el worktree con vendor propio o montado legítimamente y lock idéntico:

```bash
DB_DATABASE=upload_progress_scaffold_test php ./vendor/bin/pest \
  tests/Unit/UploadProgressDesactivadoTest.php \
  tests/Unit/IniDeProduccionSinArgumentosTest.php
./vendor/bin/pint --test tests/Unit/UploadProgressDesactivadoTest.php
git diff --check
```

Guardar comando, salida y rc del rojo y del verde en `.superpowers/minimax/scaffold-php-20261027/verificacion.txt` usando pipefail si se usa tee. Esperado tras el cambio: ambos archivos verdes y Pint/validación de diff con rc 0. No exigir suite con RefreshDatabase para probar un INI; si se corre una regresión funcional usar entorno aislado de verdad. El helper existente `tools/dev/test-aislado.sh` monta el worktree y usa BD propia; no ejecutar make test en un contenedor compartido creyendo que monta este checkout. Commit local `fix(seguridad): desactiva el progreso nativo de subidas de PHP`.

## Tarea 2 — Comprobar la configuración efectiva de una imagen candidata

Sin nuevos archivos de producto. Construir una imagen **local de prueba del worktree** mediante el build existente, sin push, sin compose up, sin puertos ni reemplazo de contenedores en uso. No copiar credenciales de otro checkout para poder construir; si el builder requiere un acceso no disponible, registrar el bloqueo y usar el mecanismo autorizado del proyecto. Ejemplo de etiqueta local exclusiva: `local/scaffold-upload-progress:revision-20261027`.

```bash
docker build --progress plain --tag local/scaffold-upload-progress:revision-20261027 .
docker run --rm --pull=never --network none --entrypoint php \
  local/scaffold-upload-progress:revision-20261027 -r \
  '$v=ini_get("session.upload_progress.enabled"); echo "PHP=".PHP_VERSION." upload_progress=".var_export($v,true).PHP_EOL; exit($v!==false && in_array(strtolower((string)$v),["","0","off","false","no"],true) ? 0 : 1);'
```

El `--entrypoint php` evita iniciar Laravel, DB, migraciones o supervisord y no usa secretos. La comprobación se hace **sin** `-c`, sin `-d` y sin un INI bind-montado: debe demostrar que la imagen final carga su propio INI horneado. Esperado rc 0. Conservar tag, ID local de imagen/commit y salida real. Una prueba con el INI montado sobre la imagen base no sustituye este chequeo de la candidata final.

Los tests existentes del COPY ya demuestran que la etapa final copia el archivo; revisar que app/worker/reverb siguen usando esa misma imagen y que no hay un montaje posterior de conf.d. No imprimir un compose resuelto contra `.env` ni consultar producción. Si no se puede construir/verificar la imagen, la implementación sigue pendiente de validación de imagen: no declarar la mitigación desplegada.

Antes de revisión ejecutar `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` según la skill, guardar rc reales y tratar herramientas ausentes como pendiente explícito. El coordinador solicita revisión externa; los cambios Docker/seguridad se tratan como sensibles. Máximo de subagentes reales permitido por la cola, pero esta tarea de dos archivos la implementa un único responsable para evitar solapamiento; no aumentar el pool ni duplicar workers activos.

La revisión debe recibir `git diff <base>...HEAD` de los dos archivos de producto, evidencia separada de los tests rojos/verdes, ID de la candidata y valor observado sin overrides. Solo declarar “mitigación preparada y validada localmente” cuando ambos niveles pasen. La integración/publicación se tramita por el padre después del APROBADO definitivo requerido por la skill; no publicar desde un subagente.

## Fuera de alcance

Publicación, merge, release, despliegue; imágenes/runtime del host; cambios en Redis/secretos; actualizaciones masivas; otros archivos del generador; limpiar trabajo ajeno; desactivar hooks/pins; tocar producción o bases. Se entrega mitigación local con evidencia, no un CVE de runtime cerrado.

PLAN_LISTO
