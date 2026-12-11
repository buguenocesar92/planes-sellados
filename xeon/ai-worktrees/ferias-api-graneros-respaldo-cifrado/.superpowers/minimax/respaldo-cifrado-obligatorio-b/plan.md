# Plan B: el despliegue de ferias-api-graneros respalda desde la imagen nueva con el .env vigente

## Datos de cliente: no

Slug: `respaldo-cifrado-obligatorio-b`. Segunda mitad del plan `respaldo-cifrado-obligatorio` (partido en dos tras
tres rondas de crítica). **Depende del merge de `respaldo-cifrado-obligatorio-a`** (listener
`App\Listeners\ExigirRespaldoCifradoEnProduccion` sobre `DumpingDatabase` y `BackupManifestWasCreated`, y
`'encryption' => 'aes256'` en `config/backup.php`).

Rama nueva `feature/claude-respaldo-cifrado-obligatorio-b-<AAAAMMDD>` desde `graneros/develop` **con -a ya mergeado**,
en el worktree que indique el coordinador (no el de -a). Zona sensible (`.github/workflows/`, respaldo con datos
personales): la aprobación del revisor queda provisional hasta `confirmar`.

## Objetivo

Con -a, en producción `backup:run` falla si falta `BACKUP_ARCHIVE_PASSWORD` o el cifrado no es AES-256. Falta que el
despliegue:

1. respalde antes de migrar desde un **contenedor efímero de la imagen nueva**, con el `.env` del servidor recién
   copiado (como el preflight), y no con `exec` en el contenedor viejo;
2. si el respaldo falla, aborte con un `::error::` que nombre `BACKUP_ARCHIVE_PASSWORD` (aviso al operador), sin migrar,
   sin tocar el sitio y devolviendo el checkout;
3. deje fijado por test que la clave **no** va en `environment:` de los compose.

## Diagnóstico (archivo:línea)

Líneas sobre `0cf0fae` (-a no toca estos archivos).

- `routes/console.php:21-23`: `Schedule::command('backup:run', ['--only-db'])->dailyAt('01:30')`; el planificador
  corre en el contenedor `worker` (`docker/supervisord.conf:42-44`, `schedule:work`).
- `.github/workflows/desplegar.yml:389-397` (paso «Desplegar y verificar»): `if $COMPOSE ps --status running app … ;
  then $COMPOSE exec -T --user www-data app php artisan backup:run --only-db`. Corre en el contenedor **viejo**, con su
  `config:cache` del último arranque. `:399-401` `$COMPOSE pull`; `:403-434` preflight `arranque:comprobar` en un
  contenedor efímero de la imagen nueva que copia `/app/.env.host` a `/app/.env` (si falla: `trap - EXIT`, vuelve el
  checkout, `exit 1`, «el sitio no se tocó»); `:451` `$COMPOSE up -d --wait db redis`; después `migrate:status`.
- **Por qué el respaldo tiene que salir del contenedor viejo** (riesgo real, no teórico): la app recibe
  `BACKUP_ARCHIVE_PASSWORD` por el archivo `.env` (montado como `/app/.env.host` y copiado a `/app/.env` por
  `docker/docker-entrypoint.prod.sh:28-31` **solo al arrancar**, seguido de `config:cache` `:350`). Cuando César cargue
  la clave en `ferias/produccion.enc.env`, el despliegue siguiente materializa el `.env` nuevo pero el contenedor viejo
  sigue con la configuración cacheada sin clave (mismo defecto documentado el 15-nov con `FERIAS_QR_CLAVE`). Con el
  `exec` actual: (a) en el primer despliegue de este cambio el código viejo (sin candado) generaría el zip en claro;
  (b) en los siguientes, el candado nuevo bloquearía TODOS los despliegues hasta un reinicio manual, aunque la clave ya
  esté. Respaldando desde un contenedor efímero de la **imagen nueva** con el `.env` recién copiado (el mismo patrón del
  preflight, sin `config:cache`), el candado siempre es el nuevo y la clave siempre es la vigente.
- Compose (aviso del coordinador: «los compose no pasan `BACKUP_ARCHIVE_PASSWORD`»): es cierto que no la declaran,
  pero **no hace falta y no se agrega**. `docker-compose.prod.yml` monta `./.env:/app/.env.host:ro` en `app` y en
  `worker`, y Laravel lee `/app/.env`. La prueba de que ese camino funciona en producción: `FIREBASE_PROJECT_ID`,
  `FIREBASE_APPCHECK_APP_IDS`, `FERIAS_CORS_ORIGENES` y todo `MAIL_*` tampoco están en ningún compose, y
  `ArranqueDeProduccion` corta el arranque si faltan; el sitio arranca. Las otras `BACKUP_*` que lee `config/backup.php`
  (`BACKUP_DISKS` `:170`/`:316`, `BACKUP_NOTIFICATION_EMAIL` `:252`) llegan igual. Declararla en `environment:` pondría
  la clave en `docker inspect` (`Config.Env`) y, con `${BACKUP_ARCHIVE_PASSWORD:-}`, un vacío del entorno ganaría al
  `.env` (phpdotenv no pisa variables ya definidas). El test de la Tarea 1 de este plan lo deja fijado.
- `tests/Feature/WorkflowDeDespliegueTest.php:146-169` exige UNA sola línea de código con `backup:run`, con
  `backup:run --only-db` y sin `--force`: sigue valiendo con el cambio.
- `tests/Feature/DespliegueVuelveAtrasTest.php`: su `docker` falso no devuelve id en `ps -q app`, así que la rama del
  respaldo nunca corre ahí; sigue valiendo sin cambios.
- `docker/docker-entrypoint.prod.sh:28-32`: el `.env` se copia **solo al arrancar** el contenedor. El respaldo nocturno
  corre en `worker`, y `up -d` (`desplegar.yml:500`) solo lo recrea si cambia la imagen: un `workflow_dispatch` del
  mismo SHA no lo recrea.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es reordenar un paso de bash siguiendo el patrón que el mismo
  workflow ya usa en el preflight (contenedor efímero de la imagen nueva con el `.env` copiado). Ningún patrón aporta.

## Paso 0: la dependencia está

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-b 1 'test -f app/Listeners/ExigirRespaldoCifradoEnProduccion.php && grep -q "BackupManifestWasCreated" app/Listeners/ExigirRespaldoCifradoEnProduccion.php && grep -q "'"'"'encryption'"'"' => '"'"'aes256'"'"'" config/backup.php'
```

Si no sale 0, -a no está en la rama: escribir `.superpowers/minimax/respaldo-cifrado-obligatorio-b/bloqueo.md` y parar.

Preparación del `vendor/`: el worktree necesita un `vendor/` utilizable sin `composer install` (el de -a es copia real
de `/home/cesar/ai-worktrees/shared1273-ferias-api-graneros`, con `vendor/composer/platform_check.php` vacío para
correr con el `php` 8.4 del host). Lo deja listo el coordinador al crear el worktree; si falta, `bloqueo.md` y parar.
Correr tests de Feature crea `sistema_test` (SQLite) en la raíz: no se commitea y se borra al final.

## Tarea 1: el despliegue respalda desde la imagen nueva con el .env vigente y aborta claro si falla

Archivos que se tocan: `.github/workflows/desplegar.yml`, `tests/Feature/DespliegueRespaldaCifradoTest.php` (nuevo).
Nada más.

### Test de aceptación (escribirlo PRIMERO, tal cual)

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Tag\TaggedValue;
use Symfony\Component\Yaml\Yaml;

/**
 * El respaldo previo a migrar sale de un contenedor efímero de la imagen NUEVA,
 * con el .env del servidor recién copiado (como el preflight), y si falla el
 * despliegue se detiene sin migrar ni tocar el sitio.
 *
 * Antes corría con `exec` en el contenedor VIEJO, cuya configuración cacheada es
 * la de su último arranque: una BACKUP_ARCHIVE_PASSWORD recién cargada no la
 * veía, y el código viejo no trae el candado que corta el respaldo en claro.
 *
 * Se ejecuta el bash real del paso con `docker`, `git`, `curl` y `sleep` falsos.
 */
const RESPALDO_DESPLIEGUE_SHA_NUEVO = 'cccccccccccccccccccccccccccccccccccccccc';

const RESPALDO_DESPLIEGUE_SHA_VIEJO = 'dddddddddddddddddddddddddddddddddddddddd';

function respaldoDespliegueGuion(): string
{
    $flujo = Yaml::parseFile(base_path('.github/workflows/desplegar.yml'));

    foreach ($flujo['jobs']['desplegar']['steps'] as $paso) {
        if (($paso['name'] ?? '') === 'Desplegar y verificar') {
            return (string) $paso['run'];
        }
    }

    throw new RuntimeException('no está el paso «Desplegar y verificar»');
}

/** @return list<string> líneas de código (sin comentarios ni líneas vacías) */
function respaldoDespliegueLineas(): array
{
    return array_values(array_filter(
        explode("\n", respaldoDespliegueGuion()),
        fn (string $l): bool => trim($l) !== '' && preg_match('/^\s*#/', $l) !== 1,
    ));
}

/** @return array{codigo: int, bitacora: list<string>, salida: string, marca: string} */
function respaldoDespliegueCorrer(bool $fallaRespaldo): array
{
    $dir = sys_get_temp_dir().'/respaldo-despliegue-'.bin2hex(random_bytes(4));
    $bin = "$dir/bin";
    mkdir("$dir/trabajo/.git", 0777, true);
    mkdir($bin);
    touch("$dir/trabajo/.env.host");
    file_put_contents("$dir/trabajo/.ultimo-sha-desplegado", RESPALDO_DESPLIEGUE_SHA_VIEJO."\n");
    $bitacora = "$dir/bitacora";
    $respaldo = $fallaRespaldo ? 'echo "BACKUP_ARCHIVE_PASSWORD está vacía en producción" >&2; exit 1' : 'exit 0';

    // El contenedor previo está de pie (ps -q app devuelve un id): la rama del
    // respaldo corre. El backup:run falla o no según el caso.
    file_put_contents("$bin/docker", <<<SH
#!/bin/bash
echo "docker \$*" >> '$bitacora'
case "\$*" in
  *"backup:run"*) $respaldo ;;
  *"ps -q app"*) echo cafe0001 ;;
  *"migrate:status --no-ansi"*) echo '[1] Ran' ;;
esac
exit 0
SH);
    file_put_contents("$bin/git", "#!/bin/bash\necho \"git \$*\" >> '$bitacora'\nexit 0\n");
    file_put_contents("$bin/sleep", "#!/bin/bash\n");
    file_put_contents("$bin/curl", "#!/bin/bash\necho curl >> '$bitacora'\nexit 0\n");
    foreach (['docker', 'git', 'sleep', 'curl'] as $falso) {
        chmod("$bin/$falso", 0755);
    }

    $proceso = new Process(['bash', '-c', respaldoDespliegueGuion()], "$dir/trabajo", [
        'PATH' => "$bin:".getenv('PATH'),
        'IMAGEN' => 'ghcr.io/ejemplo/sistema',
        'SHA' => RESPALDO_DESPLIEGUE_SHA_NUEVO,
        'URL_SALUD' => 'http://127.0.0.1/up',
        'APLICAR_MIGRACIONES' => '',
        'EVENTO' => 'workflow_dispatch',
    ]);
    $proceso->setTimeout(60)->run();

    $resultado = [
        'codigo' => (int) $proceso->getExitCode(),
        'bitacora' => array_values(array_filter(explode("\n", (string) @file_get_contents($bitacora)))),
        'salida' => $proceso->getOutput().$proceso->getErrorOutput(),
        'marca' => trim((string) @file_get_contents("$dir/trabajo/.ultimo-sha-desplegado")),
    ];
    (new Process(['rm', '-rf', $dir]))->run();

    return $resultado;
}

/** Índice de la primera línea de la bitácora que contiene $texto (-1 si no está). */
function respaldoDesplieguePosicion(array $bitacora, string $texto): int
{
    foreach ($bitacora as $i => $linea) {
        if (str_contains($linea, $texto)) {
            return $i;
        }
    }

    return -1;
}

function respaldoDespliegueSinBash(): bool
{
    return (new Process(['sh', '-c', 'command -v bash']))->run() !== 0;
}

it('el respaldo corre en un contenedor efímero que copia el .env vigente, no con exec en el viejo', function () {
    $conRespaldo = array_values(array_filter(
        respaldoDespliegueLineas(),
        fn (string $l): bool => str_contains($l, 'backup:run'),
    ));

    expect($conRespaldo)->toHaveCount(1);
    $linea = $conRespaldo[0];

    expect($linea)->toContain('cp /app/.env.host /app/.env')
        ->and($linea)->toContain('su-exec www-data php artisan backup:run --only-db')
        ->and($linea)->not->toContain('--force')
        ->and($linea)->not->toContain('config:cache');

    // La línea anterior abre el `run --rm` efímero de la imagen nueva dentro de un `if !`.
    $lineas = respaldoDespliegueLineas();
    $indice = array_search($linea, $lineas, true);
    expect($lineas[$indice - 1])->toMatch('/if ! \$COMPOSE run --rm --no-deps -T --entrypoint sh app -c \\\\$/');

    expect(implode("\n", $lineas))->not->toMatch('/\$COMPOSE exec[^\n]*backup:run/');
});

it('si el respaldo falla, el error nombra BACKUP_ARCHIVE_PASSWORD y no se migra', function () {
    $guion = respaldoDespliegueGuion();

    expect($guion)->toMatch('/::error::[^\n]*respaldo[^\n]*BACKUP_ARCHIVE_PASSWORD/i');
});

it('un despliegue sano respalda después del preflight de la imagen nueva y antes de mirar las migraciones', function () {
    $r = respaldoDespliegueCorrer(fallaRespaldo: false);

    $pull = respaldoDesplieguePosicion($r['bitacora'], ' pull');
    $preflight = respaldoDesplieguePosicion($r['bitacora'], 'arranque:comprobar');
    $respaldo = respaldoDesplieguePosicion($r['bitacora'], 'backup:run');
    $migraciones = respaldoDesplieguePosicion($r['bitacora'], 'migrate:status');

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($pull)->toBeGreaterThan(-1)
        ->and($preflight)->toBeGreaterThan($pull)
        ->and($respaldo)->toBeGreaterThan($preflight)
        ->and($migraciones)->toBeGreaterThan($respaldo)
        ->and($r['bitacora'][$respaldo])->toContain('run --rm --no-deps -T --entrypoint sh app')
        ->and($r['marca'])->toBe(RESPALDO_DESPLIEGUE_SHA_NUEVO);
})->skip(fn (): bool => respaldoDespliegueSinBash(), 'sin bash en este entorno');

it('si el respaldo falla, el despliegue se detiene sin migrar ni levantar nada y vuelve el checkout', function () {
    $r = respaldoDespliegueCorrer(fallaRespaldo: true);
    $todo = implode("\n", $r['bitacora']);

    expect($r['codigo'])->not->toBe(0, $r['salida'])
        ->and($r['salida'])->toContain('::error::')
        ->and($r['salida'])->toContain('BACKUP_ARCHIVE_PASSWORD')
        ->and($todo)->not->toContain('migrate:status')
        ->and($todo)->not->toContain('migrate --force')
        ->and($todo)->not->toContain('up -d --wait db redis')
        ->and($todo)->not->toContain('up -d --wait --wait-timeout')
        ->and($todo)->toContain('git reset --hard '.RESPALDO_DESPLIEGUE_SHA_VIEJO)
        ->and($r['marca'])->toBe(RESPALDO_DESPLIEGUE_SHA_VIEJO);
})->skip(fn (): bool => respaldoDespliegueSinBash(), 'sin bash en este entorno');

it('los compose no pisan las BACKUP_* del .env ni las dejan en docker inspect', function () {
    // app y worker leen BACKUP_ARCHIVE_PASSWORD del .env montado como
    // /app/.env.host (lo copia el entrypoint), igual que FIREBASE_PROJECT_ID o
    // MAIL_*. Declararla en «environment:» la pondría en `docker inspect` y un
    // valor vacío del entorno ganaría al .env.
    // `!override` llega como TaggedValue: se desenvuelve antes de mirar.
    $valor = fn (mixed $v): mixed => $v instanceof TaggedValue ? $v->getValue() : $v;

    foreach (['docker-compose.yml', 'docker-compose.prod.yml'] as $archivo) {
        $yaml = Yaml::parse((string) file_get_contents(base_path($archivo)), Yaml::PARSE_CUSTOM_TAGS);

        foreach ($yaml['services'] as $servicio => $definicion) {
            $entorno = (string) json_encode($valor($definicion['environment'] ?? []));
            expect(str_contains($entorno, 'BACKUP_'))->toBeFalse("$archivo: el servicio $servicio declara BACKUP_* en environment");
        }
    }

    $prod = Yaml::parse((string) file_get_contents(base_path('docker-compose.prod.yml')), Yaml::PARSE_CUSTOM_TAGS);
    foreach (['app', 'worker'] as $servicio) {
        expect($valor($prod['services'][$servicio]['volumes'] ?? []))->toContain('./.env:/app/.env.host:ro');
    }
});
```

Rojo antes de implementar:

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-b 1 --rojo './vendor/bin/pest tests/Feature/DespliegueRespaldaCifradoTest.php'
```

Rojo esperado: **fallan 4 de 5 casos**. Pasa desde antes «los compose no pisan las BACKUP_*…», que fija lo que ya
está bien. Otra cifra: detenerse y reportarla.

### Implementación exigida

En `.github/workflows/desplegar.yml`, paso «Desplegar y verificar»:

1. **Borrar** el bloque de `:389-397`, desde `# 2. Respaldo antes de tocar nada. Si el contenedor de antes no está`
   hasta el `fi` de `echo "⚠️  No hay contenedor previo corriendo; se omite el respaldo."` (inclusive), más la línea
   vacía que lo sigue. **No renumerar** `# 3. Trae la imagen nueva.` ni los siguientes (`# 4.` en `:502` y en
   adelante): renumerar uno solo deja un hueco y renumerar todos agranda el diff sin razón.

2. **Insertar** justo después del `fi` que cierra el preflight (el de
   `echo "::error::La imagen ${IMAGEN}:${SHA} no arrancaría con el .env del servidor …"`), y antes del comentario
   `# ── Migraciones: nunca solas ───…`, este bloque tal cual (sangría de 10 espacios):

```bash
          # ── Respaldo ANTES de migrar: cifrado o nada ────────────────────────
          # Desde un contenedor efímero de la imagen NUEVA y con el .env del
          # servidor recién copiado, como el preflight, y no con `exec` en el
          # contenedor viejo: ese tiene la configuración cacheada de su último
          # arranque (una BACKUP_ARCHIVE_PASSWORD recién cargada no la ve) y su
          # código no trae el candado que corta el respaldo en claro
          # (App\Listeners\ExigirRespaldoCifradoEnProduccion). Sin config:cache:
          # Laravel lee el .env copiado. El zip queda en el volumen de storage.
          # Si el contenedor de antes no está de pie (primera vez tras el
          # bootstrap manual), no hay nada que respaldar todavía.
          if $COMPOSE ps --status running app >/dev/null 2>&1 && [ -n "$($COMPOSE ps -q app)" ]; then
              echo "📦 Respaldando la base de datos (zip cifrado con AES-256)..."
              if ! $COMPOSE run --rm --no-deps -T --entrypoint sh app -c \
                  'cp /app/.env.host /app/.env && chmod 600 /app/.env && chown www-data:www-data /app/.env || exit 1; exec su-exec www-data php artisan backup:run --only-db --no-ansi'; then
                  # Como el preflight: nada se tocó todavía (ni base, ni app, ni
                  # worker). Sin vuelta atrás; solo se restaura el checkout.
                  trap - EXIT
                  echo "::error::El respaldo previo a migrar falló: NO se migró y el sitio no se tocó. Si arriba dice BACKUP_ARCHIVE_PASSWORD, falta la clave de archivo de los respaldos en ferias/produccion.enc.env (secretos-graneros): sin ella el respaldo saldría EN CLARO y no se genera."
                  if [ -n "$SHA_ANTERIOR" ]; then
                      git reset --hard "$SHA_ANTERIOR" || true
                  fi
                  exit 1
              fi
          else
              echo "⚠️  No hay contenedor previo corriendo; se omite el respaldo."
          fi
```

3. En el comentario `# ── Migraciones: nunca solas ──…`, la frase «con el respaldo de arriba ya hecho» sigue siendo
   cierta: no se toca.

Reglas: una sola línea de código con `backup:run` en todo el paso (lo exige también
`tests/Feature/WorkflowDeDespliegueTest.php:146`); nada de `config:cache` en ese contenedor; no tocar el preflight,
la trampa `volver_atras` ni el resto del paso.

Verde (los dos deben salir 0):

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-b 1 './vendor/bin/pest tests/Feature/DespliegueRespaldaCifradoTest.php --fail-on-skipped'
bash $S/verificar.sh respaldo-cifrado-obligatorio-b 1 './vendor/bin/pest tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Feature/HigieneDeWorkflowsTest.php'
```

(`--fail-on-skipped` en el primero: sus dos casos que corren el bash real se saltan sin `bash`, y entonces nada
probaría el orden ni el corte. Si se saltan, detenerse y reportarlo.)

Commit: `git -c core.fsmonitor=false commit --only -m 'security(despliegue): el respaldo previo a migrar sale de la imagen nueva con el .env vigente' -- .github/workflows/desplegar.yml tests/Feature/DespliegueRespaldaCifradoTest.php`
(mensaje exacto: Conventional Commits, `CLAUDE.md` §5).

## Verificación final

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-b final './vendor/bin/pest tests/Feature/DespliegueRespaldaCifradoTest.php tests/Feature/RespaldoCifradoObligatorioTest.php --fail-on-skipped'
bash $S/verificar.sh respaldo-cifrado-obligatorio-b final './vendor/bin/pest tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Feature/HigieneDeWorkflowsTest.php'
bash $S/verificar.sh respaldo-cifrado-obligatorio-b final 'actionlint -shellcheck= -ignore "label \".+\" is unknown" .github/workflows/desplegar.yml'
bash $S/verificar.sh respaldo-cifrado-obligatorio-b final './vendor/bin/pint --test tests/Feature/DespliegueRespaldaCifradoTest.php'
```

- `RespaldoCifradoObligatorioTest.php` (de -a) se corre en la final para confirmar que el candado sigue en pie en esta
  rama.
- PHPStan nivel 8 y la suite completa corren en GitHub sobre el commit publicado (`ci-github.sh`).
- `actionlint` va con `-shellcheck=` (con shellcheck integrado se cuelga en el Xeon de 72 núcleos).

## Fuera de alcance

- El listener, `config/backup.php` y `.env.example`: plan `respaldo-cifrado-obligatorio-a` (dependencia).
- Cargar `BACKUP_ARCHIVE_PASSWORD` en `ferias/produccion.enc.env`: la carga César. **Hasta que la cargue, todo
  despliegue de ferias se detiene en el respaldo** (es lo pedido: cerrado ante fallos) y el respaldo nocturno de la
  01:30 falla con correo de `BackupHasFailed`. Prerrequisito del merge a `main` (lo verifica el coordinador): la clave
  cargada **antes** del merge.
- Tras cargarla, el respaldo nocturno (contenedor `worker`) no la ve hasta que el worker se recree: `up -d`
  (`desplegar.yml:500`) solo lo recrea si cambia la imagen, así que hace falta **desplegar un commit nuevo** o correr
  `docker compose … up -d --force-recreate worker`; relanzar el workflow con el mismo SHA no basta. No se automatiza
  aquí el reinicio por cambio solo de secretos.
- **Prerrequisito del merge (coordinador; aquí no hay Docker):** comprobar que la imagen de producción trae AES-256
  en la extensión zip. Con el cierre ante fallos, sin `ZipArchive::EM_AES_256` fallarían todos los despliegues y los
  respaldos nocturnos aunque la clave esté cargada. Comando, sobre la imagen del PR:
  `docker run --rm --entrypoint php ghcr.io/graneros-municipalidad/ferias-api-graneros:<sha-del-PR> -r 'exit(defined("ZipArchive::EM_AES_256") ? 0 : 1);'`
  con salida 0. Una guarda permanente en el `Dockerfile` (como la de `:204`) iría en otro slug.
- Rotar credenciales y excluir `.env` y otros secretos del contenido del respaldo: los cubre el plan
  `rotar-credenciales-h1` (otro slug, en paralelo). Este plan no toca nada de eso.
- Re-cifrar o borrar los zips en claro que ya existen en `storage/app/private` del VPS (los cifró el coordinador hoy).
- Declarar `BACKUP_*` en los compose: decidido que no (ver Diagnóstico); el test de la Tarea 1 de este plan lo fija.
- Push, PR y merge: los hace el coordinador.

## Reglas para el constructor

- Sin Docker, sin red, sin ssh. No leer `.env` ni ningún secreto. Sin `composer install`.
- No editar `verificacion.txt` (solo lo anexa `verificar.sh`), este plan ni la skill. No tocar `vendor/`.
- Un commit por tarea con `git -c core.fsmonitor=false commit --only -m '<mensaje exacto del plan>' -- <rutas>`
  (Conventional Commits, en español), sin atribución a IA ni `Co-Authored-By`. Sin push.
- No commitear `sistema_test`.
- No quitar `--fail-on-skipped` ni ampliar el `--exclude-filter`: si un verde falla por eso, detenerse y reportarlo.
- No tocar archivos de -a (listener, `config/backup.php`, `.env.example`, su test).
- No relajar, saltar ni borrar aserciones del test de aceptación ni de los tests existentes; si un test parece
  equivocado, detenerse y reportarlo.
- Tocar solo los archivos listados en cada tarea. No registrar el listener a mano.

## Objeciones descartadas

Historia: rondas 1 y 2 sobre el plan original `respaldo-cifrado-obligatorio` (las que tocan el workflow quedaron
aplicadas aquí: commits con tipo, aviso al operador con «recrear el worker», sin renumerar, `--fail-on-skipped`).

### Ronda 1

Ninguna se descarta entera (crítica de Opus, 8 objeciones). Se aplicaron ajustadas:

- **Objeción 7, filtro de `HigieneDeDespliegueTest.php`.** El filtro propuesto excluía solo «…de los respaldos…»
  (`:131`), pero los fallos locales ajenos son dos: también `:96` («la contraseña de plantilla no puede llegar a
  producción»). Con ese filtro el comando saldría 1 en la base y el constructor se detendría por un fallo ajeno. Se
  usa el regex `la contraseña de plantilla( de los respaldos)? no puede llegar a producción`, que excluye esos dos y
  nada más.
- **Objeción 7, `RespaldosTest.php`.** Se había resuelto con una línea base en JUnit; la ronda 2 (objeción 3)
  mostró que esa comparación no podía fallar y se quitó.
- **Nota de numeración del workflow.** Se acepta: no se renumera.

### Ronda 2

Se aplican la 1, 2, 3, 4, 6 y 7. Se descarta una:

- **Objeción 5 (`pint --test config/backup.php` podría fallar en la base): falso positivo.** El arquitecto lo corrió
  sobre `0cf0fae` (`vendor/bin/pint --test config/backup.php`): `{"result":"passed"}`, código 0. No hace falta el
  paso previo; si el `pint` final falla en ese archivo, es por el bloque nuevo y el constructor lo corrige.

### Ronda 3

Las dos objeciones de la ronda 3 son de la mitad -a y se aplicaron allí. Este plan solo recibe el test de los compose,
que la crítica dio por bueno.

PLAN_LISTO
