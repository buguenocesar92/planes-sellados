# Plan: el test de doble consentimiento vigente deja usable la transacción en PostgreSQL

Slug `shared-consentimiento-pgsql`. Repo `hefesto-laravel-shared` (Hefesto, cuenta `buguenocesar92`). Rama
`bugfix/consentimiento-pgsql` desde `origin/develop` (9681df1), worktree
`~/ai-worktrees/hefesto-laravel-shared-consentimiento-pgsql`. Solo cambia un test.

**Por qué ahora:** el job «Pest sobre PostgreSQL» del CI está rojo en develop por este test (lo muestran el PR #7 y el
PR #11, run 46829175191, dos intentos), y eso bloquea mezclar cualquier PR de shared con CI estricto, incluido el
arreglo de `ReporteDeErrores` que necesita candados H-05.

## Diagnóstico

- `tests/Privacidad/ConsentimientoTest.php:65-89`: el segundo `Consentimiento::create()` viola el índice único de
  `vigente_clave` y el test espera `QueryException` con `->throws()`. En PostgreSQL ese error deja ABORTADA la
  transacción de `RefreshDatabase` (`tests/TestCase.php:22`) y la consulta siguiente del arnés falla con
  `SQLSTATE[25P02] ... select max("batch") as "aggregate" from "migrations"`, que es lo que reporta el CI.
- `tests/Pest.php:17-20` ya trae el remedio del repo: `intento(Closure $escritura): Closure` envuelve la escritura en
  `DB::transaction()` (un savepoint dentro de la transacción de afuera), que se revierte solo y deja usable la
  transacción. `tests/Privacidad/InmutabilidadEnPostgresTest.php:34` lo usa con `expect(intento(fn () => ...))->toThrow(...)`.
- En SQLite (local) y MariaDB el test pasa hoy: el rojo solo se ve en el CI de PostgreSQL. La evidencia del rojo es el
  CI del PR #11 (run 46829175191, job «Pest sobre PostgreSQL», intentos 1 y 2).

## Patrones de diseño (Refactoring Guru)

No aplica: se reutiliza el ayudante `intento()` que ya existe en `tests/Pest.php`.

## Reglas para el constructor (obligatorias)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Un `verificar.sh` a la vez, lanzado en segundo plano (run_in_background) y esperando a que termine; nunca en paralelo.
- `verificacion.txt` solo crece por `verificar.sh`: nunca borrarlo, moverlo, truncarlo ni regenerarlo.
- Antes de la Tarea 1, una sola vez: copiar el vendor ya instalado del checkout principal con
  `cp -a ~/Dev/personal/hefesto-laravel-shared/vendor .` solo si `composer.json` es idéntico
  (`cmp composer.json ~/Dev/personal/hefesto-laravel-shared/composer.json`); si difiere,
  `~/bin/carga-segura shared-composer -- composer install --no-interaction --no-progress`.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin ninguna atribución a IA.
- Prohibido: docker, `CARGA_MAX_*`, editar `carga-segura` o la skill, `git stash`, `git reset --hard`, push, leer `.env`,
  tocar `composer.json`, `phpunit.xml`, `phpstan.neon`, `.github/` o cualquier archivo de `src/`.

## Tarea 1 — envolver la segunda inserción en `intento()`

**Archivo:** `tests/Privacidad/ConsentimientoTest.php`. Reemplazar el test de las líneas 65-89 por este, literal:

```php
it('la base de datos, no el orden de llamadas, impide dos consentimientos vigentes para el mismo par', function () {
    $clave = sha1($this->titular::class.'|'.$this->titular->getKey().'|'.$this->difusion->getKey());

    Consentimiento::create([
        'titular_type' => $this->titular::class,
        'titular_id' => $this->titular->getKey(),
        'finalidad_id' => $this->difusion->getKey(),
        'vigente_clave' => $clave,
        'otorgado_en' => now(),
        'medio' => MedioDeConsentimiento::FirmaPapel,
    ]);

    // Segunda fila vigente con la misma clave, insertada sin pasar por
    // Consentimientos::otorgar() (que la habría cerrado antes): si esto no
    // reventara, dos vigentes convivirían y nadie podría acreditar cuál texto
    // aceptó el titular. Va en un savepoint (intento()) para que PostgreSQL no
    // deje abortada la transacción de RefreshDatabase.
    expect(intento(fn () => Consentimiento::create([
        'titular_type' => $this->titular::class,
        'titular_id' => $this->titular->getKey(),
        'finalidad_id' => $this->difusion->getKey(),
        'vigente_clave' => $clave,
        'otorgado_en' => now(),
        'medio' => MedioDeConsentimiento::FirmaDigital,
    ])))->toThrow(QueryException::class)
        ->and(Consentimiento::count())->toBe(1);
});
```

**Comando (tarea 1):**
- Verde local (SQLite): `bash $S/verificar.sh shared-consentimiento-pgsql 1 'XDEBUG_MODE=off ~/bin/carga-segura shared-pest -- ./vendor/bin/pest tests/Privacidad/ConsentimientoTest.php'`
  (sin `--rojo` local: el defecto solo existe en PostgreSQL; su rojo es el CI del PR #11).

**Criterios:** `0 failed` en el archivo; el test nuevo exige la excepción Y que siga habiendo una sola fila (la
consulta posterior además prueba que la transacción quedó usable); no se toca nada fuera de ese test. Commit
`test(privacidad): el doble consentimiento vigente se prueba en un savepoint para PostgreSQL`.

## Tarea 2 — verificación final (la hace el arquitecto)

La suite completa en MariaDB y PostgreSQL, Pint y PHPStan los corre el CI del PR a develop; el arquitecto registra
`final` con el comando literal de evidencia remota. El constructor no corre la tarea `final`.

## Antes de revisar (lo hace el arquitecto)

grep de `docker`, `inspect`, `_PASSWORD` y `CARGA_MAX` sobre el diff y `verificacion.txt`;
`git diff 9681df1 -- src composer.json phpunit.xml phpstan.neon .github` vacío.

## Crítica del plan (registro)

`ARQ_CRITICA_PLAN=0`: cambio de un solo test, sin código de producción ni datos personales; reutiliza un ayudante que
ya existe y cuyo uso está probado en `InmutabilidadEnPostgresTest`.

## Fuera de alcance

- Revisar otros tests con `->throws(QueryException::class)` en PostgreSQL: el CI solo marca este.
- CHANGELOG (cambio solo de tests), versión, tags y publicación.

PLAN_LISTO
