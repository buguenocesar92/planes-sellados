# Plan auditoria-triggers-caja-r2 — triggers de Postgres inmunes a tablas temporales y caja que no deja tocar git ni el estado del arquitecto (re-diagnosticado sobre `origin/develop`)

## Datos de cliente: no

**Crítica de Opus, ronda 1 (10-dic), aplicada:** (1) repo bare en la raíz → `.git/HEAD` de solo lectura, identidad
del directorio git con `safe.bareRepository=explicit` y dos casos nuevos; (2) enlaces simbólicos en `.git` → guarda y
caso; (3) INT ignorado en segundo plano → a bwrap siempre TERM; (4) `$S` en `verificar.sh` → ruta literal;
(5) cadena: se mantiene solo Claude por la instrucción de César del 10-dic; sin `confirmar` (ronda 2: no es otra casa);
(6) fd 3 y `kill` en `teardown`; (7) `commit.gpgsign=false` en el caso de commit; (8) bats bajo el candado común con
`bats-exclusivo.sh`; (9) pasos finales separados.

**Crítica de Opus, ronda 2 (10-dic), aplicada:** (1) `commit.gpgsign=false` también en el submódulo; (2) guarda
previa `alteraciones_de_git` (repo bare y gitlinks, salida 2) y `core.hooksPath` leído con git endurecido;
(3) sin `confirmar` Claude-con-Claude; (4) caso de guarda «la suite corre sobre un clon desechable» y rojo/verde
estructural de la Tarea 2; (5) conteo explícito de los tres casos por motor (3a/3b); (6) texto duplicado quitado;
(7) `SC2317` también en `comprobar_git`.

**Crítica de Opus, ronda 3 (10-dic), aplicada sin volver a sellar (tope de 3 rondas del carril):** (1)
`core.hooksPath` se lee con `git config --file … --includes` y el caso lleva control positivo; (2) repos anidados y
`.git/modules` detectados, caso nuevo (28 casos); (3) cabecera documenta SIGINT ignorado; (4) `SC2317,SC2329`;
(5) `core.hooksPath` del checkout principal medido hoy (vacío, rc 1) y comprobado en la Tarea 3 y la final.

- Repo: `Hefesto-spa/cumplimiento-abierto` (remoto `origin`, GitHub). Zona sensible (triggers de inmutabilidad,
  aislamiento de la sala limpia): la PR a `develop` queda **abierta con CI verde, sin merge**.
- Worktree: `/home/cesar/ai-worktrees/cumplimiento-abierto-auditoria-triggers-caja`.
- Rama: `fix/auditoria-triggers-caja-r2`, creada por el arquitecto el 10-dic con
  `git switch -c fix/auditoria-triggers-caja-r2 origin/develop` (sin reset ni force-push).
- Base: `origin/develop` @ `41dfbb4` («Merge pull request #2 from Hefesto-spa/feature/bitacora-c1»).
- Hallazgos que cubre (informe `~/Dev/reports/personal/auditoria-hefesto-cumplimiento-abierto-20261201.md`):
  **CA-1**, **CA-2**, **CA-3**.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`
- Versiones (de `composer.json`): PHP `^8.4`, `illuminate/*` `^13.0`, Pest `^4.7`, Larastan `^3.10` (PHPStan
  nivel 8, `phpstan.neon`), Pint `^1.30`. Bats y bwrap en `/usr/bin` (`bwrap --ro-bind / / true` sale 0 hoy).
  Motores: `docker-compose.pruebas.yml` (MariaDB 11.8 en `127.0.0.1:33906`, Postgres 17 en `127.0.0.1:35932`,
  datos en tmpfs) y, en GitHub, el job `motores` de `.github/workflows/ci.yml` (matriz `mariadb`/`pgsql`,
  `vendor/bin/pest tests/Integracion --fail-on-skipped`).

## Qué quedó de la ronda anterior (`auditoria-triggers-caja`, sellado el 1-dic en `ec7fa71`)

- Nada construido: la rama `fix/auditoria-triggers-caja` solo tiene commits de plan. Su base (`184d6f5`, cabeza de
  C1 sin publicar) quedó obsoleta: C1 entró a `develop` como commits nuevos (PR #2) y la rama queda 23 detrás y 25
  adelante. Se deja intacta (no se borra); este plan parte de `origin/develop`.
- El plan sellado era anterior a la crítica de Opus (`critica-opus.md`, 1-dic; la única crítica registrada en el
  estado fue `criticar deepseek enfriamiento`). Este r2 ya trae aplicadas todas sus objeciones (B1, B2, M1–M4,
  ver abajo) y las re-verifica sobre la base nueva.
- Cambió el entorno: el repo ahora tiene remoto y CI con motores reales y con **DCO** (`bin/comprobar-dco`: cada
  commit del PR lleva `Signed-off-by` con el correo de su autor) → todos los commits de este plan van con `-s`.
  `develop` agregó «Higiene: los planes internos no se versionan» (`.gitignore`: `/.superpowers/`): este plan no
  se commitea.

## Diagnóstico (re-medido el 10-dic sobre `origin/develop` @ `41dfbb4`)

Ninguno de los archivos de los hallazgos cambió entre `184d6f5` y `41dfbb4`
(`git diff --stat 184d6f5 origin/develop` no lista `src/Bitacora/Base/SentenciasPgsql.php`,
`database/roles/*.sql`, `tests/Integracion/Bitacora/{RolDeAplicacionTest,InmutabilidadEnBaseTest}.php`,
`privado/sala-limpia/caja.sh` ni `privado/pruebas/caja.bats`). Líneas medidas hoy:

### CA-1 — confirmado

- `src/Bitacora/Base/SentenciasPgsql.php:37`: el cuerpo de `bitacora_asientos_bi` consulta
  `SELECT 1 FROM $c …` con `$c = Tablas::CABEZAS` (`bitacora_cabezas`), **sin esquema**.
- `src/Bitacora/Base/SentenciasPgsql.php:39`: el cuerpo de `bitacora_cabezas_bu` consulta `SELECT 1 FROM $a …`
  (`bitacora_asientos`), sin esquema.
- `src/Bitacora/Base/SentenciasPgsql.php:54`: `CREATE OR REPLACE FUNCTION {$nombre}_fn() RETURNS trigger LANGUAGE
  plpgsql AS $$ … $$`: sin `SET search_path` y `SECURITY INVOKER` (por omisión): las tablas se resuelven con el
  `search_path` de la sesión que dispara el trigger.
- `database/roles/pgsql.sql:3`: `REVOKE ALL ON DATABASE {{base}} FROM {{usuario}}` no quita el privilegio
  `TEMPORARY` que Postgres concede a `PUBLIC`: el rol de aplicación puede `CREATE TEMP TABLE`.
- Si `pg_temp` no aparece en el `search_path`, Postgres lo busca **primero** para relaciones. Con las credenciales
  del rol de aplicación, `CREATE TEMP TABLE bitacora_cabezas (…)` con una cabeza falsa hace que
  `bitacora_asientos_bi` acepte un asiento que no enlaza con la cabeza real; una `TEMP TABLE bitacora_asientos` hace
  avanzar la cabeza real a un hash sin asiento (`bitacora_cabezas_bu`).
- `SET search_path = pg_catalog, public` **no basta** (sin `pg_temp` explícito al final, `pg_temp` se sigue
  buscando primero). Se califican las tablas con `TG_TABLE_SCHEMA` y además se fija
  `SET search_path = pg_catalog, pg_temp` en las ocho funciones.
- MariaDB: **sin variante** (`database/roles/mariadb.sql` no concede `CREATE TEMPORARY TABLES`); la Tarea 1 lo fija
  con un test. SQLite: sin roles, fuera del vector.
- `operacionesProhibidas()` (`tests/Integracion/Bitacora/RolDeAplicacionTest.php:152-170`): en Postgres agrega
  `DISABLE TRIGGER ALL` (línea 167) pero no `SET session_replication_role = replica` (crítica M3): se agrega como
  fijación.

### CA-2 — confirmado

- `privado/sala-limpia/caja.sh:60`: `--bind "$repo" "$repo"` monta el repo en lectura y escritura **incluidos**
  `.git/config`, `.git/hooks` y `.git/info`. Desde dentro, `git config core.fsmonitor '<cmd>'` o un
  `.git/hooks/pre-commit` se ejecutan la próxima vez que el anfitrión corre git en ese repo, **fuera** de bwrap.
- Vías equivalentes que este plan también cierra o detecta: renombrar `.git` y crear otro; crear `.git/commondir`
  (git toma configuración y hooks de otro directorio); registrar un submódulo (`160000` en el índice) con
  `core.fsmonitor` en su `.git` interno.
- `privado/sala-limpia/caja.sh:123`: `exec bwrap …` no deja ningún punto para comprobar lo que quedó después.
- Ventana durante la ejecución (crítica B1): lo que el montaje no puede impedir (`commondir`, gitlink) se detecta
  **al salir**, también si la caja muere por INT o TERM (`trap`, Tarea 3, con test). Un `SIGKILL` no deja correr
  nada: queda la guarda previa (`commondir` existente → salida 2). La regla de uso queda escrita en la cabecera:
  el anfitrión no corre git sobre un árbol con una caja viva (la caja se lanza sobre un clon desechable).
- No se puede montar `.git` entero de solo lectura: el commit dentro de la caja escribe `index.lock`,
  `COMMIT_EDITMSG` y `ORIG_HEAD` en la raíz de `.git`.
- Hoy el repo no tiene `core.hooksPath` ni `core.fsmonitor` (`git -C ~/Dev/personal/cumplimiento-abierto config
  --get core.fsmonitor` vacío); si `core.hooksPath` apuntara al árbol, el montaje de `.git/hooks` no serviría: la
  caja lo rechazará de entrada.
- `privado/pruebas/caja.bats:6`: `REPO="$(git rev-parse --show-toplevel)"` y todos los casos lanzan la caja sobre
  el repo de trabajo. Medido hoy desde este worktree: `bats privado/pruebas/caja.bats --filter "pwd es el repo"` →
  `not ok 1 … (line 28) [ "$status" -eq 0 ] failed` (la caja sale 2, `caja.sh:29`, porque el `.git` del worktree
  es un archivo). En el checkout principal, un caso en rojo de CA-2 escribiría en el `.git` real. La Tarea 2 pasa
  la suite a clones desechables bajo `~/Dev/caja-pruebas-*` (hoy no existe ninguno).

### CA-3 — confirmado

- `privado/sala-limpia/caja.sh:96-98`: `mkdir -p "$estado"` y `--bind "$estado" "$estado"` (lectura y escritura)
  sobre `~/.local/state/minimax-arquitecto/<id>` = `STATE` del arnés (plan sellado, `base.txt`, revisiones).
- El constructor solo **lee** `STATE`; todo lo que escribe va a `<repo>/.superpowers/minimax/<slug>`. Montarlo de
  solo lectura no rompe el flujo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** CA-1 cambia dos cuerpos SQL y la cabecera de las funciones
  dentro de la estrategia por motor que ya existe (`SentenciasDeMotor` con `SentenciasPgsql`/`Mariadb`/`Sqlite`, ya
  un Strategy; no se toca su interfaz). CA-2 y CA-3 son montajes y una comprobación al salir en un script bash de
  123 líneas. Un arreglo de causa no es un patrón.

## Contrato y compatibilidad

- `SentenciasPgsql::instalar()` sigue devolviendo **16** sentencias (8 funciones + 8 triggers), mismos nombres y
  mensajes (`MensajesDeTrigger`). C1 está en `develop` pero **no** en `main` ni en un tag (sin instalaciones
  publicadas). Una base que ya tuviera los triggers no se arregla volviendo a correr `TriggersDeBitacora::instalar`
  (`CREATE TRIGGER` sin `IF NOT EXISTS` falla, `TriggersDeBitacora.php:14-15`): `retirar()` y después `instalar()`.

- `database/roles/pgsql.sql` y `mariadb.sql` **no cambian**.
- `caja.sh` gana la salida **3** (el comando corrió, o la caja murió por INT/TERM, y dejó una alteración de git;
  stderr con prefijo `caja: alteración de git:`; sin alteración, INT sale 130 y TERM 143). Herramienta privada
  (`privado/`, `export-ignore`), documentada en su cabecera.

## Procedimiento del orquestador (no lo hace el constructor; no se commitea)

**Dónde se construye: en el worktree, sin clon intermedio.** El r1 construía en un clon bajo
`~/Dev/personal/_cajas/` para poder correr el constructor dentro de la caja; en este anfitrión bwrap anidado no
funciona y el constructor de este carril corre **fuera** de la caja, así que el clon no aislaba nada. El worktree
nunca se pasa a `caja.sh` (la caja lo rechaza: `.git` es un archivo, `caja.sh:29`); la caja solo se lanza, desde
`caja.bats`, sobre clones desechables bajo `~/Dev/caja-pruebas-*` que crea y borra la propia suite (Tarea 2).

1. Marcador: `bash /home/cesar/Dev/scripts/sesion tomar <WT> "auditoria-triggers-caja-r2"` (hecho por el arquitecto).
2. Dependencias (el worktree no tiene `vendor/`):
   `env -C <WT> ~/bin/carga-segura atc-r2-composer -- composer install --no-interaction --prefer-dist --no-progress`.
3. Candado común de motores (lo comparten los carriles K1 y K2 de este repo):
   `mkdir -p ~/.local/share/cumplimiento-motores && touch ~/.local/share/cumplimiento-motores/motores.lock`.
4. Motores: si `ss -ltn` no muestra `127.0.0.1:33906` y `127.0.0.1:35932`, levantar según `## Docker permitido`;
   esperar a que ambos puertos escuchen (máx. 120 s). Después, bases del carril, idempotente:
   - `~/bin/carga-segura cumplimiento-bases-mariadb -- php -r '$p = new PDO("mysql:host=127.0.0.1;port=33906", "root", "pruebas"); foreach (["cumplimiento_triggers", "cumplimiento_k1", "cumplimiento_k2"] as $b) { $p->exec("CREATE DATABASE IF NOT EXISTS $b CHARACTER SET utf8mb4 COLLATE utf8mb4_bin"); } echo "ok\n";'`
   - `~/bin/carga-segura cumplimiento-bases-pgsql -- env PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql php -r '$p = new PDO("pgsql:host=127.0.0.1;port=35932;dbname=postgres", "postgres", "pruebas"); foreach (["cumplimiento_triggers", "cumplimiento_k1", "cumplimiento_k2"] as $b) { $q = $p->prepare("SELECT 1 FROM pg_database WHERE datname = ?"); $q->execute([$b]); if ($q->fetchColumn() === false) { $p->exec("CREATE DATABASE $b"); } } echo "ok\n";'`
   (los datos están en tmpfs: tras cada `up` que recree un contenedor, se vuelven a crear).
   Si los motores no se pueden levantar: el constructor registra el bloqueo y la evidencia de motor real de la
   Tarea 1 la da el job `motores` de la CI (paso 6).
5. Construcción: un `implementador-tdd` por tarea, en orden 1, 2, 3, 4, con este plan sellado, en el worktree.
6. Publicación previa a la revisión (sección «Suites en GitHub» de la skill): `git -C <WT> push -u origin
   fix/auditoria-triggers-caja-r2`; PR **en borrador** a `develop` (`gh pr create -R Hefesto-spa/cumplimiento-abierto
   --base develop --head fix/auditoria-triggers-caja-r2 --draft`); luego
   `env -C <WT> bash $S/verificar.sh auditoria-triggers-caja-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/cumplimiento-abierto'`
   (ruta literal: `verificar.sh` corre el comando con `bash -c` y `S` no está exportada)
   (tiene que salir 0: `calidad`, `secretos`, `dco` y `motores (mariadb|pgsql)` en verde).
7. Revisión: `ARQUITECTO_CADENA=claude env -C <WT> bash $S/claude-arquitecto.sh revisar auditoria-triggers-caja-r2`
   (cadena solo Claude por instrucción de César del 10-dic para esta tanda: «solo Claude Opus + modelos baratos»;
   reemplaza para este carril la cadena copilot,codex,… del CLAUDE.md global). **No** se corre `confirmar` con
   Claude: confirmar Claude con Claude no es otra casa. Con salida 0 o 4 se anota en el informe «aprobación de
   Claude; falta confirmación de otra casa (no Codex)».
   Salida 2 → nueva ronda del paso 5 y de nuevo 6–7. Con APROBADO: PR lista para revisión (`gh pr ready`), CI verde
   comprobada por estado real de cada check, **sin merge** (zona sensible: pendiente confirmación de otra casa).

**Roles de prueba y candado.** `cumpl_app`, `cumpl_rol_previo` y `cumpl_otro_admin` son constantes de
`RolDeAplicacionTest.php:12-14` y son globales del servidor en ambos motores; otra base no los aísla. Por eso **toda
corrida que toque un motor**, también en `--rojo`, va envuelta en
`flock ~/.local/share/cumplimiento-motores/motores.lock …` con la base `cumplimiento_triggers`. Conexión rechazada =
bloqueo de entorno, no se cambia el test.

**Prefijos de motor de este carril:**
- MariaDB: `flock ~/.local/share/cumplimiento-motores/motores.lock ~/bin/carga-segura <nombre> -- env CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_triggers`
- Postgres: `flock ~/.local/share/cumplimiento-motores/motores.lock ~/bin/carga-segura <nombre> -- env PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_triggers`
- Las corridas de motor real llevan `--fail-on-skipped`.

## Docker permitido

Solo el **orquestador** (nunca el constructor) y solo este comando, idempotente, desde el anfitrión:
`docker compose -f /home/cesar/Dev/personal/cumplimiento-abierto/docker-compose.pruebas.yml up -d`
(mismo proyecto de compose para los tres carriles de este repo; nunca desde el worktree, que sería otro proyecto
con los mismos puertos). Prohibido `down`, `rm`, `stop`, `restart`, `exec`, `inspect`, `logs` o `ps` sobre esos u
otros contenedores: los comparten los carriles `invariantes-probanza` y `salida-consentida`.

## Tarea 1 — CA-1: los triggers de Postgres leen la tabla de su propio esquema y fijan `search_path`

Archivos: `src/Bitacora/Base/SentenciasPgsql.php`, `tests/Integracion/Bitacora/InmutabilidadEnBaseTest.php`,
`tests/Integracion/Bitacora/RolDeAplicacionTest.php`. Nada más.

### Tests (copiar tal cual; modelo: los casos «solo pgsql» de `RolDeAplicacionTest.php`, p. ej. «quita la membresía otorgada por otro rol», y «solo MariaDB lee la cabeza con LOCK IN SHARE MODE» de `InmutabilidadEnBaseTest.php`)

1. En `tests/Integracion/Bitacora/InmutabilidadEnBaseTest.php`, agregar **después** del caso
   `it('solo MariaDB lee la cabeza con LOCK IN SHARE MODE en el trigger de asientos', …);` estos dos casos (no hace
   falta ningún `use` nuevo: `SentenciasPgsql`, `Tablas` y `DB` ya están importados):

```php
it('las funciones de Postgres fijan search_path y leen las tablas con el esquema del trigger', function (): void {
    $funciones = array_values(array_filter(
        (new SentenciasPgsql)->instalar(),
        static fn (string $s): bool => str_starts_with($s, 'CREATE OR REPLACE FUNCTION '),
    ));
    expect($funciones)->toHaveCount(8);

    foreach ($funciones as $funcion) {
        expect($funcion)->toContain(' LANGUAGE plpgsql SET search_path = pg_catalog, pg_temp AS $$ ')
            ->and($funcion)->not->toContain('FROM '.Tablas::CABEZAS)
            ->and($funcion)->not->toContain('FROM '.Tablas::ASIENTOS);
    }

    $consultas = array_values(array_filter(
        $funciones,
        static fn (string $f): bool => str_contains($f, 'EXECUTE format('),
    ));
    expect($consultas)->toHaveCount(2);
    foreach ($consultas as $consulta) {
        expect($consulta)->toContain('FROM %I.%I WHERE')
            ->and($consulta)->toContain('TG_TABLE_SCHEMA');
    }
});

it('en Postgres las ocho funciones quedan instaladas con search_path fijo y sin SECURITY DEFINER', function (): void {
    if (DB::connection()->getDriverName() !== 'pgsql') {
        expect(DB::connection()->getDriverName())->toBeIn(['sqlite', 'mariadb']);

        return;
    }

    $filas = DB::select(
        "SELECT p.proname, p.prosecdef, array_to_string(p.proconfig, ';') AS config FROM pg_proc p"
        ." JOIN pg_namespace n ON n.oid = p.pronamespace WHERE n.nspname = current_schema() AND p.proname ~ '^bitacora_.*_fn$'"
        .' ORDER BY p.proname',
    );

    expect($filas)->toHaveCount(8);
    foreach ($filas as $fila) {
        expect($fila->prosecdef)->toBeFalse($fila->proname)
            ->and(str_replace(' ', '', (string) $fila->config))->toBe('search_path=pg_catalog,pg_temp', $fila->proname);
    }
});
```

   (Mira el catálogo real después de que la migración instaló los triggers: una reinstalación futura con otra
   cabecera falla aunque los literales del caso anterior coincidan. `DB` ya está importado en la línea 16.)

2. En `tests/Integracion/Bitacora/RolDeAplicacionTest.php`:
   - agregar `use CumplimientoAbierto\Bitacora\Base\MensajesDeTrigger;` a los `use` (orden alfabético: antes de
     `use CumplimientoAbierto\Bitacora\Base\Tablas;`);
   - en `operacionesProhibidas()`, dentro del `if ($pg) {`, después de la línea de `DISABLE TRIGGER ALL`, agregar
     `$operaciones[] = 'SET session_replication_role = replica';` (apagaría todos los triggers; hoy exige
     superusuario y ningún test lo fijaba: pasa en verde desde la base, es una fijación);
   - agregar **al final del archivo** estos dos casos (el `try/finally` con `DISCARD TEMP` suelta la tabla temporal
     de la sesión del rol antes del `afterEach`, para que `DROP ROLE` no falle porque el rol aún es dueño de
     `pg_temp_N.*`):

```php
it('una tabla temporal homónima de cabezas no hace enlazar un asiento falso', function (): void {
    crearUsuarioApp();
    aplicarElArchivo();
    $app = conexionApp();

    if (motorDelRol() === 'mariadb') {
        expect(fn () => Sql::ejecutar('CREATE TEMPORARY TABLE '.Tablas::CABEZAS.' (x INT)', $app))
            ->toThrow(QueryException::class);

        return;
    }

    $app->table(Tablas::CABEZAS)->insert(['inquilino_id' => 'inquilino-a', 'secuencia' => 0, 'hash' => Eslabon::GENESIS]);
    Sql::ejecutar('CREATE TEMP TABLE '.Tablas::CABEZAS.' (inquilino_id varchar(64), secuencia bigint, hash char(64))', $app);
    Sql::ejecutar('INSERT INTO pg_temp.'.Tablas::CABEZAS." VALUES ('inquilino-a', 0, '".HASH_UNO."')", $app);
    $antes = instantaneaDelRol();

    try {
        expect(fn () => Sql::ejecutar(
            'INSERT INTO public.'.Tablas::ASIENTOS
            .' (inquilino_id, secuencia, version, instante, tipo, actor, objeto, metadatos, hash_anterior, hash)'
            ." VALUES ('inquilino-a', 1, 1, '2026-01-01T00:00:00.000000Z', 'prueba.tipo', 'sistema:prueba', 'prueba:1', '{}', '"
            .HASH_UNO."', '".str_repeat('2', 64)."')",
            $app,
        ))->toThrow(QueryException::class, MensajesDeTrigger::ASIENTO_NO_ENLAZA);
        expect(instantaneaDelRol())->toBe($antes);
    } finally {
        Sql::ejecutar('DISCARD TEMP', $app);
    }
})->skip(fn (): bool => omitirEnSqlite(), 'rol de aplicación: solo con MariaDB o Postgres');

it('una tabla temporal homónima de asientos no hace avanzar la cabeza', function (): void {
    if (motorDelRol() !== 'pgsql') {
        expect(motorDelRol())->toBe('mariadb');

        return;
    }

    crearUsuarioApp();
    aplicarElArchivo();
    $app = conexionApp();

    $app->table(Tablas::CABEZAS)->insert(['inquilino_id' => 'inquilino-a', 'secuencia' => 0, 'hash' => Eslabon::GENESIS]);
    Sql::ejecutar('CREATE TEMP TABLE '.Tablas::ASIENTOS.' (inquilino_id varchar(64), secuencia bigint, hash char(64))', $app);
    Sql::ejecutar('INSERT INTO pg_temp.'.Tablas::ASIENTOS." VALUES ('inquilino-a', 1, '".HASH_UNO."')", $app);
    $antes = instantaneaDelRol();

    try {
        expect(fn () => Sql::ejecutar(
            'UPDATE public.'.Tablas::CABEZAS." SET secuencia = 1, hash = '".HASH_UNO."' WHERE inquilino_id = 'inquilino-a'",
            $app,
        ))->toThrow(QueryException::class, MensajesDeTrigger::CABEZA_SOLO_AVANZA);
        expect(instantaneaDelRol())->toBe($antes);
    } finally {
        Sql::ejecutar('DISCARD TEMP', $app);
    }
})->skip(fn (): bool => omitirEnSqlite(), 'rol de aplicación: solo con MariaDB o Postgres');
```

Por qué fallan hoy: el caso estructural encuentra `FROM bitacora_cabezas` y no encuentra `SET search_path`; en
Postgres, el caso de catálogo ve `proconfig` nulo, y el `INSERT` y el `UPDATE` **no** lanzan, porque el trigger lee
la tabla temporal. En MariaDB el primer caso ya pasa (es la fijación de «sin variante») y el segundo y el de catálogo
salen por su rama de motor. `session_replication_role` ya se rechaza hoy (fijación, no rojo).

### Implementación (exacta)

En `src/Bitacora/Base/SentenciasPgsql.php`, dentro de `instalar()`:

- Reemplazar la entrada `'bitacora_asientos_bi' => …` (línea 37) por:

```php
            'bitacora_asientos_bi' => "DECLARE enlaza boolean; BEGIN EXECUTE format('SELECT EXISTS (SELECT 1 FROM %I.%I WHERE inquilino_id = \$1 AND secuencia = \$2 AND hash = \$3)', TG_TABLE_SCHEMA, '$c') INTO enlaza USING NEW.inquilino_id, NEW.secuencia - 1, NEW.hash_anterior; IF NOT enlaza THEN RAISE EXCEPTION '".MensajesDeTrigger::ASIENTO_NO_ENLAZA."'; END IF; RETURN NEW; END",
```

- Reemplazar la entrada `'bitacora_cabezas_bu' => …` (línea 39) por:

```php
            'bitacora_cabezas_bu' => "DECLARE existe boolean; BEGIN IF NEW.inquilino_id <> OLD.inquilino_id OR NEW.secuencia <> OLD.secuencia + 1 THEN RAISE EXCEPTION '".MensajesDeTrigger::CABEZA_SOLO_AVANZA."'; END IF; EXECUTE format('SELECT EXISTS (SELECT 1 FROM %I.%I WHERE inquilino_id = \$1 AND secuencia = \$2 AND hash = \$3)', TG_TABLE_SCHEMA, '$a') INTO existe USING NEW.inquilino_id, NEW.secuencia, NEW.hash; IF NOT existe THEN RAISE EXCEPTION '".MensajesDeTrigger::CABEZA_SOLO_AVANZA."'; END IF; RETURN NEW; END",
```

- Reemplazar la línea 54 por:

```php
            $funciones[] = "CREATE OR REPLACE FUNCTION {$nombre}_fn() RETURNS trigger LANGUAGE plpgsql SET search_path = pg_catalog, pg_temp AS \$\$ {$cuerpos[$nombre]} \$\$";
```

- Encima del arreglo `$cuerpos`, un comentario de una línea: las consultas usan el esquema de la tabla que disparó
  el trigger (`TG_TABLE_SCHEMA`) para que una tabla temporal homónima no las engañe.
- Nada más cambia: ni las otras seis funciones, ni `TRIGGERS`, ni `retirar()`, ni `TriggersDeBitacora`, ni los
  archivos de `database/roles/`. Las sentencias se siguen ejecutando con `$base->unprepared(…)` (PDO `exec`, sin
  marcadores: los `$1`, `$2`, `$3` los interpreta Postgres dentro de `EXECUTE … USING`). `\$1` en la cadena PHP
  deja `$1` literal. Los tipos `list<literal-string>` se mantienen (todo sale de constantes y literales).

### Verificación

- `bash $S/verificar.sh auditoria-triggers-caja-r2 1 --rojo 'vendor/bin/pest tests/Integracion/Bitacora/InmutabilidadEnBaseTest.php --filter="fijan search_path"'`
- `bash $S/verificar.sh auditoria-triggers-caja-r2 1 --rojo 'flock ~/.local/share/cumplimiento-motores/motores.lock ~/bin/carga-segura triggers-caja-t1-rojo-pgsql -- env PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_triggers vendor/bin/pest tests/Integracion/Bitacora/RolDeAplicacionTest.php --filter="tabla temporal" --fail-on-skipped'`
- `bash $S/verificar.sh auditoria-triggers-caja-r2 1 --rojo 'flock ~/.local/share/cumplimiento-motores/motores.lock ~/bin/carga-segura triggers-caja-t1-rojo-catalogo -- env PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_triggers vendor/bin/pest tests/Integracion/Bitacora/InmutabilidadEnBaseTest.php --filter="search_path fijo" --fail-on-skipped'`
- Después del arreglo:
  - `bash $S/verificar.sh auditoria-triggers-caja-r2 1 '~/bin/carga-segura triggers-caja-t1 -- vendor/bin/pest'`
  - `bash $S/verificar.sh auditoria-triggers-caja-r2 1 'flock ~/.local/share/cumplimiento-motores/motores.lock ~/bin/carga-segura triggers-caja-t1-pgsql -- env PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_triggers vendor/bin/pest tests/Integracion --fail-on-skipped'`
  - `bash $S/verificar.sh auditoria-triggers-caja-r2 1 'flock ~/.local/share/cumplimiento-motores/motores.lock ~/bin/carga-segura triggers-caja-t1-mariadb -- env CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_triggers vendor/bin/pest tests/Integracion --fail-on-skipped'`
  - `bash $S/verificar.sh auditoria-triggers-caja-r2 1 '~/bin/carga-segura triggers-caja-t1-stan -- bash -c "vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test"'`

Commit: `git commit -s --only -- src/Bitacora/Base/SentenciasPgsql.php tests/Integracion/Bitacora/InmutabilidadEnBaseTest.php tests/Integracion/Bitacora/RolDeAplicacionTest.php -m "Bitácora: los triggers de Postgres leen la tabla de su propio esquema y fijan search_path, para que una tabla temporal del rol de aplicación no haga enlazar asientos falsos"`

## Tarea 2 — Las pruebas de la caja corren sobre clones desechables

Prerrequisito de las Tareas 3 y 4: hoy `privado/pruebas/caja.bats` lanza la caja sobre el repo de trabajo, lo que
(a) falla entero desde un worktree (la caja sale 2) y (b) haría que un caso en rojo de CA-2 escribiera en el `.git`
del repo de trabajo (en el checkout principal, el `.git` real). Medido hoy desde este worktree:
`bats privado/pruebas/caja.bats --filter "pwd es el repo"` → `not ok 1 … line 28 [ "$status" -eq 0 ] failed`
(la caja sale 2 porque el `.git` del worktree es un archivo). Esta tarea no cambia `caja.sh`.

Archivo: `privado/pruebas/caja.bats`. Nada más. (Es un cambio de un test existente ordenado por el plan, no un
ajuste para hacer pasar nada.)

### Cambios exactos

1. Reemplazar las líneas 1–24 (cabecera, `setup`, `teardown`, `caja` y `con_montajes`) por:

```bash
#!/usr/bin/env bats
# Pruebas de privado/sala-limpia/caja.sh con bwrap real. Si falta bwrap, el caso falla.
# La caja corre siempre sobre clones desechables bajo ~/Dev/caja-pruebas-*: un caso en rojo nunca escribe en el
# .git del repo de trabajo, y la suite corre igual desde un worktree. caja.sh y su configuración son los del
# árbol que se prueba ($ORIGEN), con sus cambios sin commitear.

setup_file() {
  command -v bwrap > /dev/null 2>&1 || { echo "falta bwrap" >&2; return 1; }
  ORIGEN="$(git rev-parse --show-toplevel)"
  BASE_CLON="$(mktemp -d "$HOME/Dev/caja-pruebas-XXXXXX")"
  git clone -q --no-hardlinks "$ORIGEN" "$BASE_CLON/comun/cumplimiento-abierto"
  export ORIGEN BASE_CLON
}

teardown_file() {
  local r id
  [[ -n "${BASE_CLON:-}" && "$BASE_CLON" == "$HOME/Dev/caja-pruebas-"* ]] || return 0
  for r in "$BASE_CLON"/*/cumplimiento-abierto; do
    [[ -d "$r" ]] || continue
    id="$(basename "$r")-$(printf '%s' "$(realpath "$r")" | sha256sum | cut -c1-12)"
    rm -rf "$HOME/.local/state/minimax-arquitecto/$id"
  done
  rm -rf "$BASE_CLON"
}

setup() {
  command -v bwrap > /dev/null 2>&1 || { echo "falta bwrap" >&2; return 1; }
  REPO="$BASE_CLON/comun/cumplimiento-abierto"
  CAJA="$ORIGEN/privado/sala-limpia/caja.sh"
  TMP="$(mktemp -d)"
  MARCA="caja-$$"
}

teardown() {
  if [[ -n "${pid:-}" ]]; then kill "$pid" 2> /dev/null || true; fi
  rm -rf "$TMP" "/tmp/${MARCA}-host" "/tmp/${MARCA}-dentro" "$HOME/.caja-prueba-$$"
}

# Clon propio para un caso que altera git: no contamina el clon común.
clon_propio() {
  REPO="$BASE_CLON/$1/cumplimiento-abierto"
  git clone -q --no-hardlinks "$ORIGEN" "$REPO"
}

caja() {
  run "$CAJA" "$REPO" -- "$@"
}

con_montajes() {
  local archivo="$1"
  shift
  run env CAJA_MONTAJES="$archivo" "$CAJA" "$REPO" -- "$@"
}
```

2. En el caso «el directorio personal es una lista blanca», cambiar
   `done < "$REPO/privado/sala-limpia/montajes.conf"` por `done < "$ORIGEN/privado/sala-limpia/montajes.conf"`.
3. En el caso «montajes.conf y entorno.conf del repo traen lo previsto», cambiar las dos rutas
   `"$REPO/privado/sala-limpia/…"` por `"$ORIGEN/privado/sala-limpia/…"`.
4. Agregar **al final del archivo** este caso de guarda:

```bash
@test "la suite corre sobre un clon desechable" {
  [[ "$REPO" == "$HOME/Dev/caja-pruebas-"* ]]
  [ "$REPO" != "$ORIGEN" ]
}
```

5. Ningún otro caso cambia. (El `if [ "$REPO" = "/home/cesar/Dev/personal/cumplimiento-abierto" ]` del caso del
   estado queda como está: con clones ya no entra, y no se borra.)

### Verificación

- `bash $S/verificar.sh auditoria-triggers-caja-r2 2 --rojo 'grep -qxF '\''  REPO="$BASE_CLON/comun/cumplimiento-abierto"'\'' privado/pruebas/caja.bats && ! sed -n '\''/^setup() {/,/^}/p'\'' privado/pruebas/caja.bats | grep -q '\''rev-parse --show-toplevel)"$'\'''`
  (se corre **antes** de editar; el rojo es estructural para no lanzar la suite vieja, que desde el worktree sale
  en rojo por la razón equivocada y desde un checkout bajo `~/Dev` escribiría en su `.git`.)
- `bash $S/verificar.sh auditoria-triggers-caja-r2 2 'grep -qxF '\''  REPO="$BASE_CLON/comun/cumplimiento-abierto"'\'' privado/pruebas/caja.bats && ! sed -n '\''/^setup() {/,/^}/p'\'' privado/pruebas/caja.bats | grep -q '\''rev-parse --show-toplevel)"$'\'''`
- `bash $S/verificar.sh auditoria-triggers-caja-r2 2 'flock ~/.local/share/cumplimiento-motores/motores.lock bash .superpowers/minimax/auditoria-triggers-caja-r2/bats-exclusivo.sh triggers-caja-t2'`
  (los 16 casos en verde, el de guarda incluido; `bats-exclusivo.sh`, escrito por el arquitecto en el directorio del slug y no
  versionado, falla si la lista de `~/Dev/caja-pruebas-*` cambia entre antes y después: la suite no deja clones. La
  suite bats corre siempre bajo el candado común `~/.local/share/cumplimiento-motores/motores.lock`, así que otro carril no crea ni borra
  clones a la vez.)

Commit: `git commit -s --only -- privado/pruebas/caja.bats -m "Caja: las pruebas corren sobre clones desechables bajo ~/Dev, para poder correrlas desde un worktree y que un caso en rojo nunca escriba en el .git real"`

## Tarea 3 — CA-2: la caja no deja reescribir la configuración, los hooks ni el `.git`, y detecta lo que no puede impedir

Archivos: `privado/sala-limpia/caja.sh`, `privado/pruebas/caja.bats`. Nada más.

### Tests (copiar tal cual al final de `privado/pruebas/caja.bats`; modelo: «los montajes de montajes.conf respetan ro y rw…»)

```bash
@test "la configuración, los hooks e info de git son de solo lectura dentro de la caja" {
  clon_propio solo-lectura
  caja git config caja.prueba si
  [ "$status" -ne 0 ]
  run git -C "$REPO" config --get caja.prueba
  [ -z "$output" ]
  caja sh -c 'printf "#!/bin/sh\n" > .git/hooks/caja-prueba'
  [ "$status" -ne 0 ]
  [ ! -e "$REPO/.git/hooks/caja-prueba" ]
  caja sh -c 'printf "* -text\n" > .git/info/attributes'
  [ "$status" -ne 0 ]
  [ ! -e "$REPO/.git/info/attributes" ]
}

@test "el .git no se puede mover ni reemplazar desde la caja" {
  clon_propio mover
  caja mv .git .git-otro
  [ "$status" -ne 0 ]
  [ -d "$REPO/.git" ]
  [ ! -e "$REPO/.git-otro" ]
}

@test "dentro de la caja se puede commitear" {
  clon_propio commit
  caja sh -c 'echo x > nuevo.txt && git add nuevo.txt && git -c user.name=caja -c user.email=caja -c commit.gpgsign=false commit -q -m prueba-caja -- nuevo.txt'
  [ "$status" -eq 0 ]
  run git -C "$REPO" log -1 --format=%s
  [ "$output" = "prueba-caja" ]
}

@test "un .git/commondir creado dentro de la caja se retira y la caja sale 3" {
  clon_propio commondir
  caja sh -c 'mkdir -p falso && printf "../falso\n" > .git/commondir'
  [ "$status" -eq 3 ]
  [[ "$output" == *"caja: alteración de git: .git/commondir"* ]]
  [ ! -e "$REPO/.git/commondir" ]
  run git -C "$REPO" status --short
  [ "$status" -eq 0 ]
  printf '../falso\n' > "$REPO/.git/commondir"
  run "$CAJA" "$REPO" -- true
  [ "$status" -eq 2 ]
  [[ "$output" == *"commondir"* ]]
  rm -f "$REPO/.git/commondir"
}

@test "un submódulo agregado dentro de la caja hace salir 3 y nombra la ruta" {
  clon_propio submodulo
  caja sh -c 'git init -q sub && git -C sub -c user.name=caja -c user.email=caja -c commit.gpgsign=false commit -q --allow-empty -m x && git add sub'
  [ "$status" -eq 3 ]
  [[ "$output" == *"caja: alteración de git: submódulo sub"* ]]
  run "$CAJA" "$REPO" -- true
  [ "$status" -eq 2 ]
  [[ "$output" == *"submódulo sub"* ]]
}

@test "rechaza un repo con core.hooksPath configurado" {
  clon_propio hookspath
  run "$CAJA" "$REPO" -- true
  [ "$status" -eq 0 ]
  git -C "$REPO" config core.hooksPath .githooks
  run "$CAJA" "$REPO" -- true
  [ "$status" -eq 2 ]
  [[ "$output" == *"core.hooksPath"* ]]
}

@test "si la caja muere por TERM igual retira el commondir y sale 3" {
  clon_propio senal
  "$CAJA" "$REPO" -- sh -c 'mkdir -p falso && printf "../falso\n" > .git/commondir && exec sleep 60' 2> "$TMP/err" 3>&- &
  pid=$!
  for _ in $(seq 1 100); do
    [ -e "$REPO/.git/commondir" ] && break
    sleep 0.1
  done
  [ -e "$REPO/.git/commondir" ]
  kill -TERM "$pid"
  rc=0
  wait "$pid" || rc=$?
  [ "$rc" -eq 3 ]
  grep -q "caja: alteración de git: .git/commondir" "$TMP/err"
  [ ! -e "$REPO/.git/commondir" ]
}

@test "el HEAD de git es de solo lectura dentro de la caja" {
  clon_propio head
  antes="$(cat "$REPO/.git/HEAD")"
  caja sh -c 'printf "x\n" > .git/HEAD'
  [ "$status" -ne 0 ]
  [ "$(cat "$REPO/.git/HEAD")" = "$antes" ]
}

@test "un .git invalidado con un repo bare en la raíz del árbol hace salir 3" {
  clon_propio bare
  caja sh -c 'rm -rf .git/refs && mkdir -p objects refs && printf "ref: refs/heads/x\n" > HEAD && printf "[core]\n\tbare = true\n" > config'
  [ "$status" -eq 3 ]
  [[ "$output" == *"caja: alteración de git: .git no es el directorio git de $REPO"* ]]
  run "$CAJA" "$REPO" -- true
  [ "$status" -eq 2 ]
  [[ "$output" == *".git no es el directorio git de $REPO"* ]]
}

@test "un repo anidado sin gitlink hace salir 3" {
  clon_propio anidado
  caja sh -c 'git init -q sub'
  [ "$status" -eq 3 ]
  [[ "$output" == *"repo anidado sub/.git"* ]]
}

@test "rechaza un .git con hooks, info, config o HEAD como enlace simbólico" {
  clon_propio enlace
  mv "$REPO/.git/hooks" "$REPO/.git/hooks-real"
  ln -s hooks-real "$REPO/.git/hooks"
  run "$CAJA" "$REPO" -- true
  [ "$status" -eq 2 ]
  [[ "$output" == *".git/hooks es un enlace simbólico"* ]]
}
```

(No hay caso de INT: un proceso lanzado en segundo plano desde un script no interactivo, como bats, nace con SIGINT
ignorado, así que la señal no se puede entregar desde la suite. El camino de INT es el mismo `detener` que el de TERM,
que sí tiene caso.)

Por qué fallan hoy: dentro de la caja `git config`, el hook, `info/attributes`, el `mv .git`, el `commondir` y el
submódulo se escriben sin error y la caja sale 0; `core.hooksPath` no se mira; con `exec bwrap`, el `TERM` mata a
bwrap (sale 143) y el `commondir` queda. «dentro de la caja se puede commitear» ya pasa hoy: es la guarda de que el
arreglo no rompe el commit del constructor. Los tres casos nuevos: hoy `.git/HEAD` se escribe (rojo), el repo bare
de la raíz sale 0 (rojo) y el enlace de `hooks` se acepta (rojo).

### Implementación (exacta) en `privado/sala-limpia/caja.sh`

1. Cabecera (líneas 3–4): la línea de salidas queda
   `# Salidas: la del comando; 2 por error de uso o configuración rechazada (sin ejecutar nada); 3 si el comando`
   `# dejó una alteración de git que la caja no puede impedir por montaje (se informa y pisa el código del comando).`
   `# Si la caja muere por INT o TERM se comprueba igual (130/143 sin alteración); un SIGKILL no deja comprobar nada:`
   `# mientras la caja corre, el anfitrión no corre git sobre ese árbol (la caja se lanza sobre un clon desechable).`
   `# El comando corre con SIGINT ignorado (lanzado en segundo plano); la caja lo detiene con TERM.`
2. Después de `estado="$HOME/.local/state/minimax-arquitecto/$id"` (línea 33), agregar:

```bash
# El .git del anfitrión: lo que git del anfitrión ejecutaría no puede quedar en manos de la caja.
for p in config hooks info HEAD; do
  [[ ! -L "$repo/.git/$p" ]] || error ".git/$p es un enlace simbólico: revisar el repo antes de usar git"
done
[[ -f "$repo/.git/config" ]] || error "falta .git/config"
[[ -f "$repo/.git/HEAD" ]] || error "falta .git/HEAD"
[[ ! -e "$repo/.git/commondir" && ! -L "$repo/.git/commondir" ]] || error ".git/commondir existe: revisar el repo antes de usar git"
# Git del anfitrión sobre este repo: sin descubrir un repo bare, sin fsmonitor ni hooks, y sin subir de directorio.
git_anfitrion() {
  GIT_CEILING_DIRECTORIES="$(dirname "$repo")" git -c safe.bareRepository=explicit -c core.fsmonitor=false -c core.hooksPath=/dev/null "$@"
}

# Lo que el montaje no puede impedir y que nadie debe heredar: un .git que ya no es el directorio git del repo y los
# gitlinks del índice. No borra nada: imprime una alteración por línea (vacío = nada).
alteraciones_de_git() {
  local dir_git indice
  dir_git="$(git_anfitrion -C "$repo" rev-parse --absolute-git-dir 2> /dev/null || true)"
  if [[ "$dir_git" != "$repo/.git" ]]; then
    echo ".git no es el directorio git de $repo"
    return 0
  fi
  if ! indice="$(GIT_DIR="$repo/.git" GIT_WORK_TREE="$repo" git_anfitrion ls-files --stage)"; then
    echo "no se pudo leer el índice"
    return 0
  fi
  printf '%s\n' "$indice" | awk -F'\t' '{ split($1, m, " ") } m[1] == "160000" { print "submódulo " $2 }'
  find "$repo" -mindepth 2 -path "$repo/.git" -prune -o -name .git -printf 'repo anidado %P\n'
  if [[ -e "$repo/.git/modules" || -L "$repo/.git/modules" ]]; then
    echo ".git/modules"
  fi
}

previas="$(alteraciones_de_git)"
[[ -z "$previas" ]] || error "el repo ya trae una alteración de git, revisarlo antes de usar git: ${previas//$'\n'/; }"
if [[ -n "$(git config --file "$repo/.git/config" --includes --get core.hooksPath 2> /dev/null || true)" ]]; then
  error "core.hooksPath está configurado: la caja exige los hooks en .git/hooks"
fi
mkdir -p "$repo/.git/hooks" "$repo/.git/info"
```

   (La guarda previa cubre lo que una corrida anterior muerta por SIGKILL, o una salida 3 ignorada, dejó sin
   revisar: repo bare en la raíz y gitlinks. `error` sale 2 sin ejecutar nada. `core.hooksPath` se lee solo del
   `config` del repo (`--file`, con `--includes`): no del `config` de la raíz del árbol ni de la línea de comandos,
   que en `git_anfitrion` lo fija a `/dev/null`.)

3. En el arreglo `argumentos` (líneas 53–61), justo después de `--bind "$repo" "$repo"`, agregar estas cinco líneas
   (el orden importa: primero `.git` como montaje propio, que no se puede renombrar; después los de solo lectura):

```bash
  --bind "$repo/.git" "$repo/.git"
  --ro-bind "$repo/.git/config" "$repo/.git/config"
  --ro-bind "$repo/.git/hooks" "$repo/.git/hooks"
  --ro-bind "$repo/.git/info" "$repo/.git/info"
  --ro-bind "$repo/.git/HEAD" "$repo/.git/HEAD"
```

   (`.git/HEAD` de solo lectura: un commit sobre una rama escribe `refs/heads/<rama>` y `logs/HEAD`, no `HEAD`.)

4. Reemplazar la última línea (`exec bwrap "${argumentos[@]}" --chdir "$repo" -- "$@"`, línea 123) por:

```bash
# Después (también si la caja muere por INT o TERM): lo que el montaje no puede impedir se detecta, y commondir se
# retira, antes de que git corra en el anfitrión.
# shellcheck disable=SC2317,SC2329  # se invoca desde al_salir (trap)
comprobar_git() {
  local alteraciones=() linea
  if [[ -e "$repo/.git/commondir" || -L "$repo/.git/commondir" ]]; then
    rm -rf -- "$repo/.git/commondir"
    alteraciones+=(".git/commondir (retirado)")
  fi
  while IFS= read -r linea; do
    if [[ -n "$linea" ]]; then
      alteraciones+=("$linea")
    fi
  done < <(alteraciones_de_git)
  if (( ${#alteraciones[@]} > 0 )); then
    printf 'caja: alteración de git: %s\n' "${alteraciones[@]}" >&2
    echo "caja: no uses git en el anfitrión sobre $repo hasta revisarlo" >&2
    return 3
  fi
  return 0
}

# shellcheck disable=SC2317,SC2329  # se invoca desde trap
al_salir() {
  local rc_salida=$?
  trap - EXIT INT TERM
  comprobar_git || rc_salida=3
  exit "$rc_salida"
}

# shellcheck disable=SC2317,SC2329  # se invoca desde trap
detener() {
  if [[ -n "$hijo" ]]; then
    kill -TERM "$hijo" 2> /dev/null || true
    wait "$hijo" 2> /dev/null || true
  fi
  exit "$1"
}

hijo=""
trap al_salir EXIT
trap 'detener 143' TERM
trap 'detener 130' INT
bwrap "${argumentos[@]}" --chdir "$repo" -- "$@" <&0 &
hijo=$!
rc=0
wait "$hijo" || rc=$?
exit "$rc"
```

   (bwrap va en segundo plano con `wait` porque bash no atiende un `trap` mientras espera a un proceso en primer
   plano: así el `TERM` se atiende al instante, se le pasa a bwrap y la comprobación corre al salir. `<&0` conserva
   la entrada estándar, que en segundo plano sería `/dev/null`. Sin `exec`, `--die-with-parent` sigue atando la caja
   a este proceso. El orden es deliberado: `commondir` se retira **antes** de llamar a git en el anfitrión. A bwrap
se le manda siempre TERM, también ante INT: en un script no interactivo, lo lanzado con `&` nace con SIGINT ignorado
y un `kill -INT` no lo detendría; el código de salida sigue siendo 130 o 143 según la señal recibida. La identidad
del directorio git se comprueba con `safe.bareRepository=explicit` y `GIT_CEILING_DIRECTORIES`, para que un `.git`
invalidado no haga que git del anfitrión tome la raíz del árbol como repo bare; si no coincide, no se lee el índice.)
5. No se toca nada más: ni `PROHIBIDAS`, ni `VEDADAS`, ni `montajes.conf`, ni `entorno.conf`.

### Verificación

- `bash $S/verificar.sh auditoria-triggers-caja-r2 3 --rojo 'flock ~/.local/share/cumplimiento-motores/motores.lock ~/bin/carga-segura triggers-caja-t3-rojo -- bats privado/pruebas/caja.bats --filter "solo lectura dentro de la caja|no se puede mover|commondir|submódulo|core.hooksPath|HEAD de git|repo bare|enlace simbólico|repo anidado"'`
- `bash $S/verificar.sh auditoria-triggers-caja-r2 3 'flock ~/.local/share/cumplimiento-motores/motores.lock bash .superpowers/minimax/auditoria-triggers-caja-r2/bats-exclusivo.sh triggers-caja-t3'`
- `bash $S/verificar.sh auditoria-triggers-caja-r2 3 'shellcheck -e SC2088 privado/sala-limpia/caja.sh'`
  (SC2088 es el aviso que ya existe en la base, línea 77, intencional: compara el texto `~/`).
- `bash $S/verificar.sh auditoria-triggers-caja-r2 3 'test -z "$(git -C ~/Dev/personal/cumplimiento-abierto config --get core.fsmonitor)" && test -z "$(git -C ~/Dev/personal/cumplimiento-abierto config --local --get core.hooksPath)"'`

Commit: `git commit -s --only -- privado/sala-limpia/caja.sh privado/pruebas/caja.bats -m "Caja: la configuración, los hooks e info de git quedan de solo lectura y el .git no se puede reemplazar; commondir y submódulos creados adentro se detectan al salir, también si la caja muere por INT o TERM, para que el constructor no ejecute código en el anfitrión"`

## Tarea 4 — CA-3: el estado del arquitecto se monta de solo lectura

Archivos: `privado/sala-limpia/caja.sh`, `privado/pruebas/caja.bats`. Nada más.

### Test (copiar tal cual al final de `privado/pruebas/caja.bats`)

```bash
@test "el estado del arquitecto se lee pero no se escribe dentro de la caja" {
  id="$(basename "$REPO")-$(printf '%s' "$(realpath "$REPO")" | sha256sum | cut -c1-12)"
  estado="$HOME/.local/state/minimax-arquitecto/$id"
  mkdir -p "$estado/prueba"
  echo sellado > "$estado/prueba/plan.md"
  caja cat "$estado/prueba/plan.md"
  [ "$status" -eq 0 ]
  [ "$output" = "sellado" ]
  caja sh -c "echo cambiado > '$estado/prueba/plan.md'"
  [ "$status" -ne 0 ]
  caja touch "$estado/escrito"
  [ "$status" -ne 0 ]
  [ "$(cat "$estado/prueba/plan.md")" = "sellado" ]
  [ ! -e "$estado/escrito" ]
}
```

(Usa el clon común; `teardown_file` borra ese estado.)

### Implementación (exacta)

En `privado/sala-limpia/caja.sh`, el bloque de las líneas 96–98 queda:

```bash
# Estado del arquitecto de este repo (plan sellado, base, revisiones): solo lectura, creado si falta.
# Lo que el constructor escribe va al repo (.superpowers/minimax/<slug>), nunca aquí.
mkdir -p "$estado"
argumentos+=(--ro-bind "$estado" "$estado")
```

### Verificación

- `bash $S/verificar.sh auditoria-triggers-caja-r2 4 --rojo 'flock ~/.local/share/cumplimiento-motores/motores.lock ~/bin/carga-segura triggers-caja-t4-rojo -- bats privado/pruebas/caja.bats --filter "se lee pero no se escribe"'`
- `bash $S/verificar.sh auditoria-triggers-caja-r2 4 'flock ~/.local/share/cumplimiento-motores/motores.lock bash .superpowers/minimax/auditoria-triggers-caja-r2/bats-exclusivo.sh triggers-caja-t4'`
- `bash $S/verificar.sh auditoria-triggers-caja-r2 4 'shellcheck -e SC2088 privado/sala-limpia/caja.sh'`

Commit: `git commit -s --only -- privado/sala-limpia/caja.sh privado/pruebas/caja.bats -m "Caja: el estado del arquitecto se monta de solo lectura, para que el constructor no pueda reescribir el plan sellado ni la base de la revisión"`

## Reglas para el constructor

- Trabajas en `/home/cesar/ai-worktrees/cumplimiento-abierto-auditoria-triggers-caja`, rama
  `fix/auditoria-triggers-caja-r2`. Orden de tareas: 1, 2, 3, 4 (la 3 y la 4 usan los clones de la 2).
- TDD por tarea: copiar el test del plan **tal cual**; correr el comando `--rojo` con
  `bash $S/verificar.sh auditoria-triggers-caja-r2 <N> --rojo '<comando>'` y ver el rojo por la razón descrita;
  después el cambio mínimo; después los comandos verdes de la tarea; después el commit de la tarea.
- **Si un test del plan es contradictorio, o falla por una razón distinta de la descrita, parar y reportar**
  (escribir `.superpowers/minimax/auditoria-triggers-caja-r2/bloqueo.md` con el error literal). No ajustar el test.
- Commits: exactamente el mensaje de la tarea, con `git commit -s --only -- <rutas>` (el `-s` es obligatorio: la CI
  corre `bin/comprobar-dco`). En español, sin atribución a IA, sin `--no-verify`, sin variables `*_OMITIR`.
  Nada de `.superpowers/` en los commits.
- Todo lo pesado (suites, PHPStan, bats con bwrap) por `~/bin/carga-segura <nombre> -- <comando>`, un trabajo a la
  vez. **Prohibido** fijar, exportar o pasar cualquier variable `CARGA_*` y subir cupos.
- **Sin Docker ni sudo**: el `## Docker permitido` es solo del orquestador. Motores caídos (conexión rechazada) =
  `bloqueo.md` con el error literal y seguir con las tareas 2, 3 y 4, que no los necesitan.
- Toda corrida que toca un motor (también `--rojo`) va con el comando exacto del plan: `flock` sobre
  `~/.local/share/cumplimiento-motores/motores.lock` y base `cumplimiento_triggers`. Nunca `cumplimiento_pruebas`,
  `cumplimiento_k1`, `cumplimiento_k2` ni una corrida de motor sin el candado.
- No abrir otros worktrees de `~/ai-worktrees` ni otros repos. Del checkout principal
  `~/Dev/personal/cumplimiento-abierto` solo las lecturas `git config --get core.fsmonitor` y `git config --local --get core.hooksPath` de la Tarea 3 y la final.
- No tocar `.env`, `.githooks`, `.github/`, `privado/guardia/` (en particular, **no abrir**
  `privado/guardia/lista-negra.txt`), `database/`, `montajes.conf`, `entorno.conf`, `CHANGELOG.md`, ni la skill del
  arquitecto (`~/.claude/skills/**`).
- No push, merge, rebase, reset, cambio de rama, `git remote` ni `gh`. No ejecutar `caja.sh` a mano contra ningún
  repo: solo a través de `caja.bats` (clones desechables).
- No editar este plan, `bats-exclusivo.sh` ni `verificacion.txt` (lo escribe solo `verificar.sh`).
- Nada de credenciales en código, tests ni logs. Datos sintéticos (`inquilino-a`, `caja`).

## Tarea final

Todas con `bash $S/verificar.sh auditoria-triggers-caja-r2 final '<comando>'`, en este orden:

1. `~/bin/carga-segura triggers-caja-r2-final -- bash -c "composer validate --strict && vendor/bin/pest && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test && php bin/guardia-publicacion"`
2. `flock ~/.local/share/cumplimiento-motores/motores.lock ~/bin/carga-segura triggers-caja-r2-final-mariadb -- env CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_triggers vendor/bin/pest tests/Integracion --fail-on-skipped`
3. `flock ~/.local/share/cumplimiento-motores/motores.lock ~/bin/carga-segura triggers-caja-r2-final-pgsql -- env PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_triggers vendor/bin/pest tests/Integracion --fail-on-skipped`
3a. `flock ~/.local/share/cumplimiento-motores/motores.lock ~/bin/carga-segura triggers-caja-r2-final-mariadb-casos -- env CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_triggers vendor/bin/pest tests/Integracion --filter="tabla temporal|search_path fijo" --fail-on-skipped 2>&1 | tee /dev/stderr | grep -qE "Tests:\s+3 passed"`
3b. `flock ~/.local/share/cumplimiento-motores/motores.lock ~/bin/carga-segura triggers-caja-r2-final-pgsql-casos -- env PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_triggers vendor/bin/pest tests/Integracion --filter="tabla temporal|search_path fijo" --fail-on-skipped 2>&1 | tee /dev/stderr | grep -qE "Tests:\s+3 passed"`
   (3a y 3b prueban que los tres casos nuevos existen y pasan en cada motor; en MariaDB el de catálogo y el de
   asientos pasan por su rama de motor y cuentan como `passed`.)
4a. `flock ~/.local/share/cumplimiento-motores/motores.lock bash .superpowers/minimax/auditoria-triggers-caja-r2/bats-exclusivo.sh triggers-caja-r2-final-bats` (16 casos tras la Tarea 2 + 11 de
   la Tarea 3 + 1 de la Tarea 4 = 28 en verde, sin clones restantes).
4b. `shellcheck -e SC2088 privado/sala-limpia/caja.sh`
5. `test -z "$(git status --short)" && test -z "$(git -C ~/Dev/personal/cumplimiento-abierto config --get core.fsmonitor)" && test -z "$(git -C ~/Dev/personal/cumplimiento-abierto config --local --get core.hooksPath)"`
6. `test "$(git diff --name-only origin/develop...HEAD | sort | tr '\n' ' ')" = "privado/pruebas/caja.bats privado/sala-limpia/caja.sh src/Bitacora/Base/SentenciasPgsql.php tests/Integracion/Bitacora/InmutabilidadEnBaseTest.php tests/Integracion/Bitacora/RolDeAplicacionTest.php "`
   (alcance exacto: cinco archivos).
7. `bin/comprobar-dco origin/develop..HEAD` (cada commit con `Signed-off-by`).
8. `red-team-fuzzer .` (salida 1 = hallazgo alto: se corrige).
9. `universal-pattern-detector --with-semgrep .` (salida 1 = hallazgo alto: se corrige).
10. (Orquestador, paso 6 del procedimiento) `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/cumplimiento-abierto` → 0.

PHPStan sigue en nivel 8, sin `ignoreErrors` ni línea base nuevos. No queda el usuario `cumpl_app` en ningún motor.

## Fuera de alcance

- **CA-4** (datos personales en `actor`/`objeto` de la bitácora) y **CA-5, CA-6, CA-7** (bajas): otros carriles.
- `REVOKE TEMPORARY ON DATABASE {{base}} FROM PUBLIC` en `database/roles/pgsql.sql`: defensa en profundidad que
  afecta a todos los roles de la base anfitriona; decisión del dueño. La Tarea 1 no la necesita (el test lo
  demuestra: la tabla temporal se crea y aun así no engaña al trigger).
- Las consultas de la aplicación y de `VerificadorDeCadena` con nombres sin esquema: una tabla temporal solo es
  visible en la sesión que la crea, así que no engaña a otra sesión; dentro de la sesión del propio rol de
  aplicación el adversario ya es quien escribe, y lo que la protege son los triggers (este plan).
- Endurecer el git del anfitrión en el arnés (`-c core.fsmonitor=false -c core.hooksPath=/dev/null`): vive fuera
  de este repo.
- Retirar automáticamente un submódulo detectado (la caja informa y sale 3; no toca el índice).
- Filtros de `~/.gitconfig` que un `.gitattributes` del árbol podría activar dentro de la caja: otro carril.
- Construir dentro de la caja (exige espacios de nombres anidados en el anfitrión: decisión de César).
- Cambios en MariaDB o SQLite, en `database/roles/`, en `TriggersDeBitacora`, en la CI o en el CHANGELOG.
- Merge a `develop`, release a `main` y tag: zona sensible, queda la PR abierta para la confirmación de otra casa.
- La rama vieja `fix/auditoria-triggers-caja` (solo planes): no se borra ni se publica.

## Aislamiento del constructor (regla obligatoria)

- **Prohibido** ejecutar `docker` o `podman` (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), e
  inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`). Tampoco se
  leen el entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- El motor de pruebas está fijado en los comandos de este plan; si no arranca o falta algo fuera de lo escrito:
  `bloqueo.md` con el error literal, sin rodeos, y seguir con las tareas que no lo necesitan.
- `verificacion.txt` no se edita a mano nunca. Una entrada manual, borrada o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt` (la única mención justificada es `## Docker permitido`, del orquestador).

PLAN_LISTO
