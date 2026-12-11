# Plan sellado — Carril A `fix-promesa-api`: descripción veraz del cifrado y candado contra «conocimiento cero»

- **Repo:** `calify-fit-api` (Hefesto / KraftDo SpA, cuenta `buguenocesar92`). Datos de salud: zona sensible (Ley 21.719).
- **Worktree:** `/tmp/ai-worktrees/calify-fit-api-claude-fix-promesa-api` · **Rama:** `bugfix/claude-promesa-api` · **Base:** rama local `feature/backend-api` (`ef10732`, 6 commits sin remoto).
- **Constructor:** Claude sin interfaz (Sonnet). **Revisión:** otra casa que el constructor: `ARQUITECTO_CADENA=codex,claude` (la aprobación en zona sensible queda provisional hasta `confirmar`).

## Diagnóstico

1. **Hallazgo central: este repo NO contiene hoy ninguna afirmación «zero-knowledge».** Comprobado el 2026-11-14 con `grep -rniIE "zero[- _]?knowledge|conocimiento[- _]cero|no podemos leer|e2ee|end[- _]to[- _]end enc"` sobre todo el árbol (sin `vendor`, `node_modules`, `.git`, locks): cero coincidencias. Las únicas que aparecen son inocuas: «Zero-Exposure» (postura de red del scaffold: `README.md:299`, `docs/ARQUITECTURA-HEADLESS-ASTRO-CLI-ANYTHING.md`, `HANDOFF-CIERRE-2026-10-29.md:6`) y «pruebas de extremo a extremo» (Playwright: `CLAUDE.md:254`, `tests/Feature/HerramientasDelProyectoTest.php:30`, `tests/Feature/LimiteDeIntentosDelPanelTest.php:186`, `docs/ARQUITECTURA-HEADLESS-ASTRO-CLI-ANYTHING.md:29`). La promesa que motivó el encargo vive en la PWA (`calify-fit`), otro repositorio: ver «Fuera de alcance».
2. **Ningún campo o endpoint de la API declara `zero_knowledge`.** Sin coincidencias en `app/`, `routes/`, `app/Data/Calify/*`, `resources/types/generated.d.ts` ni `docs/HEADLESS-API-OPENAPI.md`. El contrato no se toca: no hay campo que corregir (entrega 3 = nada que cambiar; queda blindado por el candado de la Tarea 2, que escanea `app/` y `resources/`).
3. **Realidad técnica (lo que el texto veraz debe decir).** El servidor recibe el dato en claro por TLS y lo cifra en reposo con el cast nativo de Laravel: `app/Models/HealthProfile.php:32`, `JournalEntry.php:39`, `HabitEntry.php:36`, `MealRecord.php:39`, `NutritionPlan.php:34`, `PanicEvent.php:37` (`'payload' => 'encrypted:array'`) y `WeightEntry.php:39` (`'weight_kg' => 'encrypted'`). La clave es `APP_KEY` del servidor: quien administre el servidor o tenga esa clave puede descifrar todo. `AccountController::export` los entrega descifrados (`app/Http/Controllers/Api/V1/AccountController.php:42`). En claro en la base quedan `user_id`, fechas, estado/origen y pasos/minutos (`README.md:162-168`).
4. **El README describe el cifrado pero no dice quién lo puede leer**: `README.md:162-168` («Qué se cifra») y termina en `no se guarda ni se analiza.` sin mencionar al operador ni la clave. Esa omisión es la que deja espacio a la promesa falsa.
5. **Frase demasiado fuerte, de control de acceso:** `app/Policies/Calify/HealthRecordPolicy.php:11` dice «son de su dueño y de nadie más». Es verdad para la API (propiedad), pero leído sin contexto sugiere que ni el operador accede. Se aclara en el docblock (solo comentario; no cambia comportamiento).
6. **Consentimiento (entrega 4): se registra pero NO se valida.** `app/Http/Controllers/Api/V1/ProfileController.php:59-65` fija `consentedAt` la primera vez que `acceptedDisclaimer` llega en `true` (lo cubre `tests/Feature/Calify/RecordsEndpointsTest.php:190-213`). Pero (a) `acceptedDisclaimer` puede ser `false` (`:47`, regla `boolean`, no `accepted`) y el perfil se guarda igual; (b) ningún otro controlador de salud comprueba el consentimiento: `grep -rn "consent" app routes database` solo toca `ProfileController` y `HealthProfileData` (`app/Data/Calify/HealthProfileData.php:14-68`), así que peso, diario, pánico, comidas, pauta, hábitos y actividad se guardan sin consentimiento previo; (c) no hay retiro de consentimiento (si luego llega `false`, `consentedAt` se conserva, `:61-65`), ni versión del texto aceptado. Exige diseño: queda en «Fuera de alcance».
7. **Cómo corren los tests aquí (comprobado el 2026-11-14 en el worktree, tras `composer install --no-interaction`).** `phpunit.xml` fuerza `DB_DATABASE=sistema_test` (`force="true"`) y `tests/bootstrap.php:23` exige que termine en `_test`. **SQLite NO sirve para la suite completa:** `DB_CONNECTION=sqlite` falla en la migración `database/migrations/2026_08_18_120000_create_personas_table.php:58` (`no such function: REGEXP_REPLACE`): 93 tests fallan por eso, no por el cambio. **Los dos tests nuevos de este plan son de `tests/Unit` y no tocan base de datos:** corren sin servicios. Comprobado: `APP_KEY=<valor falso> ./vendor/bin/pest tests/Unit tests/Feature/Calify/SkeletonTest.php` → 45 passed (más 5 advertencias preexistentes de `file_get_contents` en SkeletonTest; no son fallos). La suite Feature completa necesita MariaDB: no existe base propia de este repo; ver el comando propuesto en «Verificación final».
8. **Línea base (2026-11-14):** `./vendor/bin/pint --test` → `{"tool":"pint","result":"passed"}`; `./vendor/bin/phpstan analyse --memory-limit=2G` → `[OK] No errors` (154 archivos; `phpstan.neon` solo analiza `app` y `tools`). `composer.json` real: `php ^8.4`, `laravel/framework ^13.0`, `pestphp/pest ^4.7`, `larastan/larastan ^3.10`; el host trae PHP 8.4.
9. `tests/Pest.php` enlaza `TestCase` solo a `Feature` y `Generador`: los tests de `tests/Unit` son Pest puro (sin app). Los helpers de test en este repo son funciones globales (`AccountPrivacyTest.php:20` define `sembrar`): los nombres nuevos tienen que ser únicos (`grep -rn "function leerArchivoDelProyecto\|function patronesDePromesaFalsa\|function escanearPromesasFalsas" tests` hoy: sin resultados).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son un párrafo de README, un comentario y un test con tres funciones sueltas; no hay familias de comportamiento ni acoplamiento que lo justifique.

## Decisiones de diseño

- **No se inventa un campo `zero_knowledge: false`** en la API: no existe hoy y añadirlo ampliaría el contrato (y los tipos generados) para negar algo que nunca se afirmó. El candado de la Tarea 2 impide que aparezca uno afirmativo.
- **El candado apunta a la promesa, no a «extremo a extremo» en general:** esa frase es legítima para las pruebas E2E (hay 4 usos reales). Solo se prohíbe junto a «cifrad[o]» / «encrypt» (`cifrado de extremo a extremo`, `end-to-end encryption`), más «conocimiento cero», `zero-knowledge`/`zero_knowledge`/`ZeroKnowledge`, `E2EE` y «no podemos leer tus datos».
- **El texto veraz evita las propias frases prohibidas** (no escribe «no es zero-knowledge»): así el candado no necesita excepciones por negación.
- **Alcance del escáner:** `*.md` de la raíz y `app`, `config`, `routes`, `database`, `resources`, `docs`, `tests` con extensiones `php, md, json, ts, yml, yaml, txt`. Se excluye por ruta solo el propio archivo del candado. No se escanea `.claude/`, `.agents/`, `.ai/` ni `public/` (guías generadas y assets compilados ajenos al producto).
- **El consentimiento no se implementa** (entrega 4): exige diseño (texto versionado, retiro, qué endpoints bloquea y con qué código HTTP).

## Reglas para el constructor (valen para todas las tareas)

- TDD: primero el test (rojo con `verificar.sh <slug> <N> --rojo '<cmd>'`), después el cambio mínimo, después el verde con `verificar.sh <slug> <N> '<cmd>'`. La Tarea 2 no tiene un rojo natural (el repo ya está limpio): su rojo es la comprobación de mutación indicada en ella.
- Un commit local por tarea: `git commit --only -- <rutas>`. Mensaje en español con el porqué. **Sin `Co-Authored-By` ni atribución a IA** (el harness puede sugerirla: se ignora). Nunca `--no-verify`, nada de `rebase`/`squash`/`--amend`.
- No tocar nada fuera de los archivos listados. No tocar `.superpowers/` (salvo `bloqueo.md` y `desviaciones.md`), `~/.claude`, `~/.config-claude` ni el arnés de revisión. Sin `push`, PR ni merge. No instalar toolchains.
- Si falta un archivo que el plan no lista y el cambio es de una línea y obvio, hazlo, anótalo en `.superpowers/minimax/fix-promesa-api/desviaciones.md` (archivo, línea, motivo) y continúa; solo detente con `bloqueo.md` si exige una decisión de diseño.
- Los tests de este plan son el contrato: se pueden pasar por Pint, pero no se cambian, quitan ni debilitan casos ni aserciones. Si un caso parece equivocado, `bloqueo.md` con la evidencia.
- Prohibido tocar contenedores ni bases de datos en marcha (ni los `scaffold-laravel-filament-pwa-app-*`, de otra entidad, ni los `hefesto-*`). No abrir `.env` ni llaves. En el worktree: `composer install --no-interaction` primero (nace sin `vendor/`). **Nunca `make test`.**
- Comandos de test: variable `APP_KEY` con un valor falso obvio solo en el comando (ver cada tarea); no la escribas en ningún archivo. Si una ejecución crea el archivo `sistema_test` en la raíz (SQLite), bórralo: no se commitea.
- Un hook de Bash del equipo bloquea comandos compuestos largos: ejecuta cada comando por separado.

## Tarea 1

**Texto veraz en README y en la policy de salud.**

Archivos:
- `tests/Unit/DescripcionVeridicaDelCifradoTest.php` (nuevo).
- `README.md` (editar: insertar un párrafo).
- `app/Policies/Calify/HealthRecordPolicy.php` (editar: solo el docblock de la clase, líneas 10-15).

Test de aceptación completo (pegar tal cual):

```php
<?php

/**
 * El README tiene que decir la verdad sobre quién puede leer los datos de salud:
 * el servidor los recibe en claro por TLS y los cifra en reposo con `APP_KEY`.
 */
function leerArchivoDelProyecto(string $ruta): string
{
    return (string) file_get_contents(dirname(__DIR__, 2).'/'.$ruta);
}

it('el README dice quién puede leer los datos de salud', function () {
    $readme = leerArchivoDelProyecto('README.md');

    expect($readme)->toContain('**Quién puede leer los datos.**')
        ->and($readme)->toContain('en claro por TLS')
        ->and($readme)->toContain('`APP_KEY`')
        ->and($readme)->toContain('quien administre el servidor');
});

it('la policy de salud describe control de acceso y no cifrado de cliente', function () {
    $policy = leerArchivoDelProyecto('app/Policies/Calify/HealthRecordPolicy.php');

    expect($policy)->not->toContain('de nadie más')
        ->and($policy)->toContain('control de acceso de la aplicación')
        ->and($policy)->toContain('`APP_KEY`');
});
```

Cambio en `README.md`: insertar, justo después de la línea 168 (`valida y se descarta: no se guarda ni se analiza.`) y antes de `**Contratos que la aplicación web todavía no tiene**`, una línea en blanco y este párrafo (conservando la línea en blanco posterior):

```markdown
**Quién puede leer los datos.** La API recibe los datos de salud en claro por TLS y el
servidor los cifra en reposo con su propia clave (`APP_KEY`). El cifrado protege una copia
de la base de datos o de un respaldo, no frente al operador: quien administre el servidor, o
tenga `APP_KEY`, puede leerlos, y `GET /me/export` los entrega descifrados. La aplicación web
no cifra los datos antes de enviarlos a esta API. Las cuentas con rol (panel) no tienen
pantalla sobre estos datos y la policy `HealthRecordPolicy` los limita a su dueño.
```

Cambio en `app/Policies/Calify/HealthRecordPolicy.php`: reemplazar la primera línea del docblock (`Los datos de salud de Calify son de su dueño y de nadie más.`) por estas tres líneas, dejando intacto el resto del docblock y todo el código:

```php
 * Los datos de salud de Calify solo los ve, cambia o borra, a través de la API, su dueño.
 * Es control de acceso de la aplicación, no cifrado de cliente: el servidor los guarda
 * cifrados con su `APP_KEY`, así que quien opere el servidor puede descifrarlos.
```

Debe quedar la cadena exacta `control de acceso de la aplicación` (el test la busca): usa «Es control de acceso de la aplicación, no cifrado de cliente» en una sola línea sin cortarla, es decir, la segunda línea queda exactamente ` * Es control de acceso de la aplicación, no cifrado de cliente: el servidor los guarda`.

Verificación:
- Rojo: `bash $S/verificar.sh fix-promesa-api 1 --rojo './vendor/bin/pest tests/Unit/DescripcionVeridicaDelCifradoTest.php'` → 2 failed (comprobado el 2026-11-14: «Tests: 2 failed»).
- Verde: `bash $S/verificar.sh fix-promesa-api 1 './vendor/bin/pest tests/Unit/DescripcionVeridicaDelCifradoTest.php'` → 2 passed.
- Estilo: `./vendor/bin/pint --test tests/Unit` y `./vendor/bin/pint --test app/Policies/Calify` → `passed`.

Criterios de aceptación: ambos tests verdes; `git diff --stat` solo muestra esos tres archivos; el diff de la policy es solo de comentario; el párrafo del README no contiene ninguna frase que el candado de la Tarea 2 prohíba.

Commit: `git commit --only -- README.md app/Policies/Calify/HealthRecordPolicy.php tests/Unit/DescripcionVeridicaDelCifradoTest.php` — «Documenta quién puede leer los datos de salud: el servidor los cifra con APP_KEY».

## Tarea 2

**Candado que falla si la promesa falsa reaparece.**

Archivos: `tests/Unit/NoPromesaDeConocimientoCeroTest.php` (nuevo). Nada más.

Test de aceptación completo (pegar tal cual; ya se ejecutó el 2026-11-14 en este worktree: 13 passed, Pint `passed`):

```php
<?php

/**
 * Candado: el repositorio no puede prometer que el operador no lee los datos.
 *
 * Los datos de salud llegan en claro por TLS y el servidor los cifra en reposo
 * con `APP_KEY`: quien opere el servidor y tenga esa clave los lee. Una frase
 * como «conocimiento cero» sobre esto es una promesa falsa sobre datos de salud
 * (Ley 21.719, Ley 19.496). Este test falla si reaparece en código o documentos.
 */

/** @return list<string> */
function patronesDePromesaFalsa(): array
{
    return [
        '/zero[\s_-]*knowledge/i',
        '/conocimiento[\s_-]*cero/i',
        '/cifrad[oa]s?\s+de\s+extremo\s+a\s+extremo/i',
        '/end[\s-]*to[\s-]*end\s+(encrypt|cifr)/i',
        '/\be2ee\b/i',
        '/no\s+(podemos|puede[mn]?os?|pueden)\s+(leer|ver|acceder\s+a)\s+(tus|sus|los)\s+datos/i',
        '/ni\s+(nosotros|el\s+operador|el\s+servidor)\s+(puede|pueden|podemos)\s+(leer|ver|acceder)/i',
    ];
}

/** @return list<string> rutas relativas con alguna frase prohibida */
function escanearPromesasFalsas(string $raiz, array $excluir = []): array
{
    $hallazgos = [];
    $carpetas = ['app', 'config', 'routes', 'database', 'resources', 'docs', 'tests'];
    $extensiones = ['php', 'md', 'json', 'ts', 'yml', 'yaml', 'txt'];
    $archivos = glob($raiz.'/*.md') ?: [];

    foreach ($carpetas as $carpeta) {
        if (! is_dir($raiz.'/'.$carpeta)) {
            continue;
        }

        $iterador = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($raiz.'/'.$carpeta, FilesystemIterator::SKIP_DOTS));

        foreach ($iterador as $archivo) {
            if ($archivo->isFile() && in_array($archivo->getExtension(), $extensiones, true) && $archivo->getSize() < 1_000_000) {
                $archivos[] = $archivo->getPathname();
            }
        }
    }

    foreach ($archivos as $ruta) {
        $relativa = ltrim(substr($ruta, strlen($raiz)), '/');

        if (in_array($relativa, $excluir, true)) {
            continue;
        }

        $texto = (string) file_get_contents($ruta);

        foreach (patronesDePromesaFalsa() as $patron) {
            if (preg_match($patron, $texto) === 1) {
                $hallazgos[] = $relativa;
                break;
            }
        }
    }

    sort($hallazgos);

    return $hallazgos;
}

it('detecta las formulaciones de la promesa falsa', function (string $frase) {
    $coincide = false;

    foreach (patronesDePromesaFalsa() as $patron) {
        $coincide = $coincide || preg_match($patron, $frase) === 1;
    }

    expect($coincide)->toBeTrue();
})->with([
    'zero-knowledge' => 'Arquitectura zero-knowledge para tus datos',
    'ZeroKnowledge' => 'ZeroKnowledge',
    'campo' => "'zero_knowledge' => true",
    'conocimiento cero' => 'Cifrado de conocimiento cero',
    'e2ee' => 'Protegido con E2EE',
    'extremo a extremo' => 'Tus datos van cifrados de extremo a extremo',
    'end-to-end' => 'end-to-end encryption',
    'no podemos leer' => 'No podemos leer tus datos',
]);

it('no confunde las pruebas de extremo a extremo ni Zero-Exposure con la promesa', function (string $frase) {
    foreach (patronesDePromesaFalsa() as $patron) {
        expect(preg_match($patron, $frase))->toBe(0);
    }
})->with([
    'e2e' => 'playwright: pruebas de extremo a extremo y regresión visual',
    'zero-exposure' => 'Arquitectura Headless Zero-Exposure con Cloudflare Tunnel',
    'checklist' => 'Checklist de Validación End-to-End',
]);

it('el escáner marca un archivo con la frase y deja pasar uno limpio', function () {
    $raiz = sys_get_temp_dir().'/promesa-'.bin2hex(random_bytes(4));
    mkdir($raiz.'/docs', 0777, true);
    file_put_contents($raiz.'/docs/mala.md', "Calify es zero-knowledge.\n");
    file_put_contents($raiz.'/docs/buena.md', "El servidor cifra con APP_KEY.\n");
    file_put_contents($raiz.'/README.md', "Sin promesas.\n");

    try {
        expect(escanearPromesasFalsas($raiz))->toBe(['docs/mala.md'])
            ->and(escanearPromesasFalsas($raiz, ['docs/mala.md']))->toBe([]);
    } finally {
        array_map('unlink', glob($raiz.'/docs/*') ?: []);
        unlink($raiz.'/README.md');
        rmdir($raiz.'/docs');
        rmdir($raiz);
    }
});

it('ningún archivo versionado promete conocimiento cero ni cifrado que el operador no pueda leer', function () {
    expect(escanearPromesasFalsas(dirname(__DIR__, 2), ['tests/Unit/NoPromesaDeConocimientoCeroTest.php']))->toBe([]);
});
```

Verificación:
- Verde: `bash $S/verificar.sh fix-promesa-api 2 './vendor/bin/pest tests/Unit/NoPromesaDeConocimientoCeroTest.php'` → al menos 13 passed.
- **Rojo por mutación** (el repo ya está limpio, así que el rojo se fabrica): crear `docs/_mutacion.md` con el texto `Somos zero-knowledge`, correr `bash $S/verificar.sh fix-promesa-api 2 --rojo './vendor/bin/pest tests/Unit/NoPromesaDeConocimientoCeroTest.php'` → debe salir «1 failed» con `docs/_mutacion.md` en el diff del fallo (comprobado el 2026-11-14); **borrar `docs/_mutacion.md`** y repetir el verde. El archivo no se commitea.
- Estilo: `./vendor/bin/pint --test tests/Unit` → `passed`.

Criterios de aceptación: el candado pasa sobre el árbol real (incluye el README de la Tarea 1); falla si se agrega una frase prohibida; no hay falsos positivos con «pruebas de extremo a extremo», «End-to-End» ni «Zero-Exposure»; `git status --short` limpio salvo el archivo nuevo.

Commit: `git commit --only -- tests/Unit/NoPromesaDeConocimientoCeroTest.php` — «Agrega candado contra promesas de conocimiento cero que el servidor no cumple».

## Verificación final (antes de `revisar`)

`APP_KEY` solo en el comando, con un valor falso obvio (cualquier base64 de 32 bytes), p. ej. `base64:YWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWE=`.

```bash
bash $S/verificar.sh fix-promesa-api final 'APP_KEY=base64:YWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWE= ./vendor/bin/pest tests/Unit tests/Feature/Calify/SkeletonTest.php tests/Feature/EstructuraDelReadmeTest.php tests/Feature/HigieneDeDespliegueTest.php && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=2G && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```

Esperado: sin fallos (los 45 de la línea base más los 15 nuevos, 2 + 13, más los dos tests del README, que solo dan advertencias preexistentes de `file_get_contents`); Pint `passed`; PHPStan `[OK] No errors`; los dos escáneres con salida 0 (salida 1 = hallazgo alto, se corrige).

**Suite Feature completa (no la corre el constructor).** Este repo no trae una base de pruebas propia y SQLite no sirve (Diagnóstico 7). Comando propuesto para quien tenga MariaDB de este proyecto: `tools/dev/test-aislado.sh promesaapi` (usa `docker run --rm` con base propia `sistema_def_promesaapi_test` y deduce MariaDB e imagen del `docker-compose.yml`). El constructor NO lo ejecuta ni toca contenedores ajenos; el cambio de este plan es solo texto, un comentario y tests sin base de datos, por lo que no altera ningún test Feature existente (verificado el 2026-11-14: los únicos tests que leen `README.md` son `tests/Feature/EstructuraDelReadmeTest.php` y `tests/Feature/HigieneDeDespliegueTest.php:73`, que no dependen de DB y siguen pasando con el párrafo insertado; ninguno lee la policy). Esos dos van en la verificación final.

## Fuera de alcance

- **Consentimiento para datos de salud (Ley 21.719): diagnóstico, sin implementar** (exige diseño: texto y versión del consentimiento, retiro, qué endpoints bloquea y con qué código, migración de perfiles ya guardados). Evidencia: `app/Http/Controllers/Api/V1/ProfileController.php:47` (`acceptedDisclaimer` solo `boolean`, el perfil se guarda con `false`), `:59-65` (`consentedAt` se fija al primer `true` y nunca se retira), y ausencia total de comprobación en `WeightController`, `JournalController`, `PanicController`, `MealController`, `NutritionPlanController`, `HabitController` y `HealthController` (`grep -rn "consent" app routes database` solo devuelve `ProfileController` y `HealthProfileData.php:14-68`). Tampoco hay consentimiento específico para el futuro envío de fotos a un tercero (etapa `ia-foto`).
- **La promesa original está en la PWA (`calify-fit`), otro repo.** No se toca aquí. Hallazgo para ese repo: `.superpowers/minimax/album-drive/plan.md:831` y `:867` contienen el texto «Google no puede ver tus fotos y, sin la contraseña del álbum, nadie puede abrirlas»; además `docs/` de la PWA presenta «SecureStore» como cifrado local mientras lo sincronizado viaja en claro (`AppContext.tsx:114`, `api.ts:174-177`). Requiere un plan propio sobre ese repo.
- Cifrado de cliente / sincronización de blobs cifrados (lo único que haría cierta una promesa de conocimiento cero), índices ciegos, rotación de `APP_KEY` con `previous_keys`, auditoría de `LogsActivity` en los otros siete modelos, supresión en respaldos. Todo es trabajo de diseño aparte.
- Cambios a `resources/types/generated.d.ts`, al contrato de `/api/v1/*` y a cualquier controlador.
- Ejecutar la suite Feature completa (necesita MariaDB propia, ver arriba).

PLAN_LISTO
