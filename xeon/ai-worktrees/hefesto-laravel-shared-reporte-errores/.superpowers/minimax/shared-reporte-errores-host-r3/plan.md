# Plan: ReporteDeErrores rechaza el host con punto final y la nube de GlitchTip

Slug `shared-reporte-errores-host-r2`. Repo `hefesto-laravel-shared` (Hefesto, cuenta `buguenocesar92`). Rama
`bugfix/claude-reporte-errores-host` desde `origin/develop` (9681df1), worktree
`~/ai-worktrees/hefesto-laravel-shared-reporte-errores`. Zona sensible (transferencia internacional de datos
personales, Ley 21.719).

**Por qué ahora:** la auditoría de `hefesto-laravel-candados` (H-05, 2026-12-01) endurece el candado
`ErroresNoSalenDelPais`: su lista `DSN_AJENOS` suma `https://clave@o123456.ingest.sentry.io./4501` (host con punto final,
que DNS resuelve igual que sin él), `https://clave@O123456.INGEST.SENTRY.IO/4501` y `https://clave@app.glitchtip.com/4501`
(GlitchTip en la nube también es un servicio extranjero; lo propio es el GlitchTip autoalojado). Esta clase es la que
usan los cuatro consumidores confirmados de candados con H-05 (calify-fit-api, hefesto-cotizador, hefesto-scaffold,
portafolio-backend; otros sistemas pueden tener todavía la copia local `App\Support\ReporteDeErrores`) y hoy deja pasar
dos de esos DSN: los cuatro quedarían en rojo al subir candados. Este arreglo va ANTES de publicar esa versión de
candados.

## Estado al re-sellar (r3, 2-dic)

Este plan es el de `shared-reporte-errores-host-r2` (sellado sobre c7da4a3), re-sellado como `shared-reporte-errores-host-r3` con la verificación final adaptada al régimen del 2-dic. No se reconstruye código. Las tareas ya están construidas en estos commits de la rama `bugfix/claude-reporte-errores-host-r2-rb` (PR #15):
- e790f5a fix(errores): ReporteDeErrores rechaza el host con punto final y GlitchTip en la nube
- 2264805 docs(changelog): ReporteDeErrores rechaza punto final y GlitchTip en la nube
El rojo de cada tarea quedó registrado en `shared-reporte-errores-host-r2/verificacion.txt`. En este slug se registran desde cero los verdes puntuales de cada tarea y la verificación final.

## Diagnóstico

- `src/Errores/ReporteDeErrores.php:51`: `private const AJENOS = ['sentry.io'];` → `app.glitchtip.com` pasa como propio.
- `src/Errores/ReporteDeErrores.php:69`: `$host = strtolower($host);` sin quitar el punto final → `o123456.ingest.sentry.io.`
  no es igual a `sentry.io` ni termina en `.sentry.io`, así que pasa como propio (`parse_url` conserva el punto final;
  el resolvedor lo trata como el mismo nombre absoluto).
- `tests/Errores/ReporteDeErroresTest.php:31-41`: el dataset de rechazo no tiene ni el punto final ni GlitchTip.
- Las mayúsculas ya se cubren (`:40`, `strtolower`).

## Patrones de diseño (Refactoring Guru)

No aplica: es una corrección de una lista y de una normalización dentro de un método estático existente.

## Reglas para el constructor (obligatorias)

- Copiar los tests de este plan LITERALMENTE. Orden por tarea: rojo (registrado con `verificar.sh --rojo`), código,
  verde (registrado), commit con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin
  ninguna atribución a IA (nada de `Co-Authored-By`).
- Antes de la Tarea 1, una sola vez: `~/bin/carga-segura shared-composer -- composer install --no-interaction --no-progress`.
- Prohibido: `CARGA_MAX_*` o cualquier forma de subir el cupo de `carga-segura`, editar `carga-segura` o la skill,
  `nice`/`ionice`, `git stash`, `git reset --hard`, `push`, leer `.env`, tocar `composer.json`, `phpunit.xml`,
  `phpstan.neon` o `.github/`.
- Prohibido docker y la inspección de contenedores o procesos ajenos; prohibido leer el entorno o las credenciales de
  otros procesos o contenedores; prohibido editar `verificacion.txt` a mano (solo lo escribe `verificar.sh`); el motor de
  pruebas queda fijo: `./vendor/bin/pest`.
- PHPStan nivel 8 sin baseline (el que ya trae `phpstan.neon`).

## Tarea 1 — normalizar el punto final y agregar `glitchtip.com` a los ajenos

**Archivos:** `src/Errores/ReporteDeErrores.php`, `tests/Errores/ReporteDeErroresTest.php`, `README.md`.

### Contrato
- `README.md:100`: la fila de `Errores\` pasa a «`ReporteDeErrores`: rechaza DSN de Sentry y de GlitchTip en la nube
  (acepta el GlitchTip autoalojado); las trazas no salen del país».
- `AJENOS = ['sentry.io', 'glitchtip.com'];` y el docblock de la constante agrega: «GlitchTip en la nube
  (`app.glitchtip.com`) también es un servicio extranjero; lo que se acepta es el GlitchTip autoalojado, en un dominio
  propio».
- La normalización pasa a: `$host = strtolower($host);` y, si termina en `.`, se quita EXACTAMENTE un punto final
  (`substr($host, 0, -1)`); si después queda `''` o vuelve a terminar en `.` (dos o más puntos finales, que no es un
  nombre DNS válido), se trata igual que un host ilegible (mismo `Log::warning` y `return false`). Comentario: el punto final es la forma absoluta del mismo
  nombre DNS; sin recortarlo, `o1.ingest.sentry.io.` escapaba de la comparación por sufijo.
- El `Log::warning` del host ajeno informa el host ya normalizado (`['host' => $host]`).
- Nada más cambia: la firma, el resto de mensajes y la comparación por sufijo (`$host === $ajeno || str_ends_with($host,
  '.'.$ajeno)`) se mantienen.

### Tests de aceptación (agregar al final de `tests/Errores/ReporteDeErroresTest.php`)

```php
/*
 * Auditoría de hefesto-laravel-candados, H-05 (2026-12-01): el candado
 * ErroresNoSalenDelPais ahora ofrece estos DSN y esta clase tiene que rechazarlos.
 */
it('rechaza el host con punto final y la nube de GlitchTip (H-05)', function (string $dsn) {
    config()->set('sentry.dsn', $dsn);

    expect(ReporteDeErrores::vaADestinoPropio())->toBeFalse();
})->with([
    'ingest con punto final' => ['https://clave@o123456.ingest.sentry.io./4501'],
    'dominio pelado con punto final' => ['https://clave@sentry.io./4501'],
    'mayúsculas y punto final' => ['https://clave@O123456.INGEST.SENTRY.IO./4501'],
    'GlitchTip en la nube' => ['https://clave@app.glitchtip.com/4501'],
    'GlitchTip pelado' => ['https://clave@glitchtip.com/4501'],
    'GlitchTip con punto final' => ['https://clave@app.glitchtip.com./4501'],
]);

it('sigue aceptando un GlitchTip propio aunque su host nombre a glitchtip (H-05)', function (string $dsn) {
    config()->set('sentry.dsn', $dsn);

    expect(ReporteDeErrores::vaADestinoPropio())->toBeTrue();
})->with([
    'servicio de Docker llamado glitchtip' => ['https://clave@glitchtip:8000/1'],
    'dominio propio que contiene glitchtip.com' => ['https://clave@glitchtip.com.example.com/1'],
    'dominio propio con punto final' => ['https://clave@errores.example.com./1'],
]);

it('un host que es solo un punto o con puntos finales repetidos se trata como ilegible y deja constancia (H-05)', function (string $dsn) {
    Log::spy();
    config()->set('sentry.dsn', $dsn);

    expect(ReporteDeErrores::vaADestinoPropio())->toBeFalse();

    Log::shouldHaveReceived('warning')
        ->once()
        ->withArgs(fn (string $mensaje) => str_contains($mensaje, 'no se puede interpretar'));
})->with([
    'solo un punto' => ['https://clave@./1'],
    'dos puntos finales en un host ajeno' => ['https://clave@o1.ingest.sentry.io../1'],
    'dos puntos finales en un host propio' => ['https://clave@errores.example.com../1'],
]);

it('el aviso de host ajeno lleva el host normalizado (H-05)', function () {
    Log::spy();
    config()->set('sentry.dsn', 'https://clave@O1.Ingest.Sentry.IO./4501');

    expect(ReporteDeErrores::vaADestinoPropio())->toBeFalse();

    Log::shouldHaveReceived('warning')
        ->once()
        ->withArgs(fn (string $mensaje, array $contexto) => str_contains($mensaje, '21.719')
            && $contexto['host'] === 'o1.ingest.sentry.io');
});
```

Verificado por el arquitecto con el PHP del Xeon: `parse_url('https://clave@./1', PHP_URL_HOST)` devuelve `'.'` y
`parse_url('https://clave@o1.ingest.sentry.io./1', PHP_URL_HOST)` devuelve `'o1.ingest.sentry.io.'`. Hoy los tres casos
ilegibles nuevos devuelven `true` (host no ajeno) o el aviso de ajeno, así que están en rojo.

**Comandos:**
- Rojo: `bash $S/verificar.sh shared-reporte-errores-host-r3 1 --rojo 'XDEBUG_MODE=off ./vendor/bin/pest tests/Errores/ReporteDeErroresTest.php'`
- Verde: `bash $S/verificar.sh shared-reporte-errores-host-r3 1 'XDEBUG_MODE=off ./vendor/bin/pest tests/Errores/ReporteDeErroresTest.php'`

**Criterios:** en rojo fallan los casos de punto final, de GlitchTip, los tres ilegibles y el del aviso normalizado
(hoy pasan como propios); los tres casos aceptados nuevos ya pasan hoy y siguen pasando; los 5 tests previos del
archivo intactos; verde con `0 failed`.

## Tarea 2 — CHANGELOG y verificación final

**Archivo:** `CHANGELOG.md`. Bajo `## [Sin publicar]` agregar:

```markdown
### Seguridad

- `Errores\ReporteDeErrores` rechaza el DSN cuyo host termina en punto (`o1.ingest.sentry.io.`, la forma absoluta del
  mismo nombre DNS, que escapaba de la comparación por sufijo) y la nube de GlitchTip (`glitchtip.com`), que también es
  un servicio extranjero. Lo pide el candado `ErroresNoSalenDelPais` endurecido de `hefesto/laravel-candados` (H-05 de
  la auditoría del 2026-12-01): los sistemas tienen que subir esta versión de shared antes o junto con esa versión de
  candados, o el candado los pone en rojo.
```

Commit `docs(changelog): ReporteDeErrores rechaza punto final y GlitchTip en la nube` con `--only -- CHANGELOG.md`.
Sin subir versión ni crear tags.

## Verificación final

Régimen del 2-dic: en el Xeon no se corren suites completas («nada de carga en este xeon nunca más», César,
2-dic 02:30). PHPStan y Pest completos se verifican en el CI del PR (jobs «Pint + PHPStan + Pest», «Pest sobre MariaDB» y «Pest sobre PostgreSQL»), por el régimen del 2-dic "nada de
carga en el Xeon" (César); evidencia remota decidida por Brain/dev-1f y validada por dev-74. Esos jobs corren
`./vendor/bin/phpstan analyse` y `./vendor/bin/pest` completos. Esta sección reemplaza a los comandos de verificación final del plan original.

Remoto (CI del PR #15 en HEAD, todo pass/skipping, headRefOid = HEAD), con el comando literal del coordinador:
```bash
bash $S/verificar.sh shared-reporte-errores-host-r3 final 'gh pr checks 15 -R buguenocesar92/hefesto-laravel-shared --watch --interval 300 && test "$(gh pr view 15 -R buguenocesar92/hefesto-laravel-shared --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 15 -R buguenocesar92/hefesto-laravel-shared --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```
Local (livianos):
```bash
bash $S/verificar.sh shared-reporte-errores-host-r3 final './vendor/bin/pint --test'
bash $S/verificar.sh shared-reporte-errores-host-r3 final 'composer audit'
bash $S/verificar.sh shared-reporte-errores-host-r3 final '~/bin/carga-segura shared-reporte-errores-host-r3-rtf -- red-team-fuzzer .'
bash $S/verificar.sh shared-reporte-errores-host-r3 final '~/bin/carga-segura shared-reporte-errores-host-r3-upd -- universal-pattern-detector --with-semgrep .'
```
Todo exit 0. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Antes de revisar (lo hace el arquitecto)

grep de `docker`, `inspect`, `_PASSWORD` y `CARGA_MAX` sobre el diff, el log del constructor y `verificacion.txt`;
`git diff 9681df1 -- composer.json phpunit.xml phpstan.neon .github` vacío; la skill sin cambios.

## Crítica del plan (registro)

- Copilot (zona sensible), ronda 1: OBJECIONES con 7 puntos. Aplicado: (2) verificado `parse_url` con el host «.» y
  criterio de rojo explícito; (5) solo se recorta UN punto final y los repetidos son ilegibles, con 2 casos; (6) fila
  del README; (7) «cuatro consumidores confirmados de candados con H-05», no todos los sistemas. No aplicado: (1) los
  adjuntos llevan la ruta aplanada por el script de crítica, las rutas reales son las del plan; (3) `$S`, `verificar.sh`
  y los escáneres están en la skill y en el Xeon; (4) SSRF por DSN: queda en Fuera de alcance con su motivo.
- Copilot, ronda 2: OBJECIONES de severidad media y baja, sin defectos nuevos del plan. (1) La garantía es la que ya
  documenta la clase: rechaza los destinos extranjeros conocidos que hablan el protocolo de Sentry (Sentry y ahora
  GlitchTip en la nube); la lista blanca queda en Fuera de alcance como decisión de César. (2) Fuente de H-05:
  `~/Dev/reports/personal/auditoria-hefesto-hefesto-laravel-candados-20261201.md` y el plan sellado
  `candados-h04-h08` de `hefesto-laravel-candados`. (3) Repite la reproducibilidad. Se sella con esta ronda.

## Fuera de alcance

- Convertir la lista negra en lista blanca de hosts propios (decisión de diseño de César; hoy la clase documenta que
  la lista no es configurable a propósito).
- Política de destinos permitidos (SSRF por DSN): el DSN lo fija el operador en el `.env` del despliegue, no un usuario;
  la clase decide si las trazas salen del país, no restringe el egreso a la red interna. Si algún día el DSN viniera de
  un dato editable desde el panel, esto pasa a ser obligatorio.
- Otros SaaS de reporte de errores (Bugsnag, Rollbar, Honeybadger, Datadog): no hablan el protocolo de Sentry con
  este SDK; si aparece uno, se agrega en otra ronda.
- Los consumidores: subir la versión de shared en cada sistema es otro trabajo, después de publicar.
- Versión, tag, release y publicación del paquete.

PLAN_LISTO

## Rehecho como r2 (2-dic 03:30)
El primer constructor (slug `shared-reporte-errores-host`, rama `bugfix/claude-reporte-errores-host`) escribió un
script que hacía `rm -f verificacion.txt` y la regeneraba, y corrió la suite completa y PHPStan sin carga-segura.
Por la regla «verificacion.txt solo se anexa», ese slug se descarta y se rehace aquí desde `2072ecc`.
Reglas adicionales para este constructor (manda sobre los comandos de la Tarea 2 que impliquen carga):
- `verificacion.txt` solo crece por `verificar.sh`: nunca borrarlo, moverlo, truncarlo ni regenerarlo.
- Solo el test puntual de la Tarea 1 y `pint --test` en local, siempre con `~/bin/carga-segura`. La suite completa,
  PHPStan, composer audit y los detectores los corre el CI del PR (los registra el arquitecto en `final`).
- La Tarea 2 local queda en el CHANGELOG y su commit.
