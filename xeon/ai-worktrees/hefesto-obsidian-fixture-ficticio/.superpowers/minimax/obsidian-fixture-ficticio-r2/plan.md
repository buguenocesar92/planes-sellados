# Plan: obsidian-fixture-ficticio-r2

## Por qué r2 (4-dic)
- r1 (slug `obsidian-fixture-ficticio`) construyó la Tarea 1 en `b80a4c88`, con su rojo registrado (`rojo=1 exit=1`
  en `.superpowers/minimax/obsidian-fixture-ficticio/verificacion.txt`). El constructor MiniMax llegó a su tope de
  turnos en la Tarea 2: los cuatro archivos quedaron editados y SIN commit en el árbol de trabajo.
- La verificación 5 de la Tarea 2 de r1 era un defecto del plan: pedía PHPStan nivel 8 sobre cuatro archivos de
  `tests/`, que `phpstan.neon` deja fuera de la cobertura a propósito (la suite del scaffold). Dio 103 errores que no
  vienen de este cambio. r2 la quita. PHPStan se mantiene sobre el archivo nuevo de la Tarea 1, que pasó.
- r2 rehace la evidencia de las dos tareas. La Tarea 1 ya está commiteada: sus verificaciones comprueban el commit
  (el rojo queda citado en r1). La Tarea 2 sigue sobre lo que dejó MiniMax: se revisa contra la tabla, se corrige lo que
  haga falta y se commitea.

Repo `Hefesto-spa/hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-obsidian-fixture-ficticio`, rama
`fix/obsidian-fixture-ficticio` desde `origin/develop` (`c4830398`, ya incluye el PR #200 de obsidian-sync).

## Crítica del plan: Codex (agy sin sesión, 4-dic); ARQ_CRITICA_PLAN=0 por excepción de Brain. Veredicto literal en critica-codex-20261204.md.

## Datos de cliente: no

## Variables (antes de cualquier tarea)
Todo comando de este plan se corre desde la raíz del worktree, en una shell donde antes se ejecutó:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
```

## Por qué
Los tests de `obsidian:sync` que entraron con el PR #200 usan como fixture nombres REALES de repos, de la organización de
GitHub, del alias SSH y de la carpeta de bóveda de la otra entidad (la municipal). Hefesto no puede llevar nombres internos
de otra entidad en su código. Se reemplazan por nombres ficticios sin perder lo que prueban los tests (clasificación por
entidad, aislamiento entre dominios y redacción), y se agrega un test guardián sobre TODOS los archivos versionados que
falla si la palabra vuelve a aparecer, también armada por partes dentro de una línea.
En este plan la palabra prohibida se escribe **P** (el nombre de la comuna, siete letras, empieza por «gran»; el
constructor la ve en los archivos y en el `git grep` de abajo), para no mandar nombres internos de la otra entidad a los
críticos externos del plan. No se reescribe la historia de develop.

## Diagnóstico
Búsqueda `git grep -inI P` (sin distinguir mayúsculas) sobre los 1630 archivos versionados en `c4830398` (52 líneas); la
búsqueda compactada (solo letras ASCII de cada línea, que atrapa concatenaciones) da exactamente las mismas líneas:

**tests/ (todo se reemplaza; 39 líneas):**
- `tests/Generador/ObsidianSyncTest.php` (18 líneas): fixture `obsEcosistema()` en `:127` (repo `cas-P` bajo la raíz hefesto
  con remoto `git@github-P:muni-P/cas-P.git`) y `:130-133` (repo `seguridad-P` bajo la raíz muni, mismo alias y dueño);
  config de `:135-136` sin `duenos` (usa el dueño por omisión `muni-P` de `Configuracion::porDefecto()`); aserciones
  `:220-223`, `:241-242`, `:261`, `:289`, `:409-411`, `:427-433` (carpeta `02-Muni-P`, MOC `MOC-MUNI-P`, enlaces
  `[[seguridad-P]]`, `[[cas-P]]`, `repo_github: "muni-P/cas-P"`); `:393` reescribe la config; fuente GitHub falsa `:500`
  (`manuales-P`, dueño `muni-P`) y aserción `:514`.
- `tests/Generador/ObsidianSyncEscritorTest.php` (9 líneas): fixture `escEcosistema()` `:120-122` (repo `seguridad-P`,
  remoto real), config `:124-125` sin `duenos`; `:333` reescribe la config; carpeta `02-Muni-P` en `:228-229`, `:237`,
  `:278`, `:451`, `:458-459`.
- `tests/Generador/ObsidianSyncClasificadorTest.php` (11 líneas): `:30` (dueños por omisión del helper), `:77`, `:112`,
  `:135-139`, `:157`, `:195-199`, `:228` (nombres `cas-P`, `informe-P`, `plane-P`, dueño `muni-P`).
- `tests/Generador/AegisFactoryTest.php:10`: `'nombre' => 'Automatización P'`. Hoy no se asierta (`:14-15` solo miran
  `cascaron` y `opcionales`); `MotorDeRecomendacion.php:326` lo pasa al manifiesto y `Manifiesto::toArray()` lo expone
  (`generador/Manifiesto/Manifiesto.php:248`), así que la Tarea 2 agrega la aserción de `manifiesto.nombre`.

**Fuera de tests (se queda; 13 excepciones por `archivo:línea` + sha256 del contenido de la línea):**
- `generador/Obsidian/Dominio.php:19,29,39`: `carpeta()`, `moc()` y `etiqueta()` del caso `Dominio::Muni` dan la carpeta
  `02-Muni-P`, el MOC `MOC-MUNI-P` y la etiqueta «Muni P». Son la estructura REAL de la bóveda del ecosistema
  (`~/ObsidianVaultEcosistema/`), que obsidian:sync escribe y audita. Cambiarlas movería o dejaría huérfanas todas las fichas
  y MOCs existentes del dominio Muni y rompería los enlaces `[[MOC-MUNI-P]]` escritos a mano. No es un fixture: es dato de
  la instalación. Sacarlo a configuración es un cambio de diseño aparte (ver Fuera de alcance).
- `generador/Obsidian/EscritorDeBoveda.php:23`: la constante `CARPETAS` repite la carpeta del dominio Muni. Misma razón.
- `generador/Obsidian/CompiladorDeMocs.php:60`: el MOC maestro enlaza `[[MOC-MUNI-P]]`. Misma razón.
- `generador/Obsidian/Configuracion.php:35`: `porDefecto()` mapea el dueño de GitHub `muni-P` a `Dominio::Muni`. Es la regla
  real de clasificación. Se queda.
- `data-py/src/hefesto_data/synthetic/comunas_cut.json:512` y `packages/hefesto-php/resources/comunas-cut.json:93`: catálogo
  público CUT de comunas de Chile; P es el nombre de una comuna (dato geográfico público). Se quedan.
- `docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md:25` y
  `docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md:21,41,42,44`: especificaciones históricas ya
  integradas. Se quedan (ver Fuera de alcance).

**Cómo clasifica hoy (para no romper la semántica):** `Inventario.php:405` toma `dueño/repo` de cualquier remoto cuyo host
contenga `github` (así que `git@github-ejemplo:org-ejemplo/x.git` da `org-ejemplo/x`). `Clasificador::dominio()` usa
`Configuracion::$duenos[dueño]`; `Configuracion::desdeArchivo()` reemplaza los dueños por omisión cuando la config trae la
clave `duenos`. Por eso, al cambiar el dueño de los fixtures a `org-ejemplo`, cada config JSON de esos dos archivos de test
tiene que declarar `duenos` explícitamente.

**Tests saltados condicionales (existentes, no se tocan):** solo saltan si el proceso corre como root (uid 0):
`ObsidianSyncEscritorTest.php:297,312,329,349`, `ObsidianSyncRestosTest.php:163,181,200,297,371` y
`ObsidianSyncAvisosTest.php:256,272` (`markTestSkipped` con motivo «como root los permisos no se aplican» o «root lee
cualquier directorio»). Con uid distinto de 0 no salta ninguno.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es reemplazar literales de fixtures y agregar un test de búsqueda de texto; no hay variación de comportamiento ni acoplamiento que resolver.

## Precondiciones (las deja listas el arquitecto antes de lanzar el constructor; el constructor solo las comprueba)
- `vendor/` instalado con el `composer.lock` de la base (sha256 empieza por `8b7a7770f87dc84d`). Comprobación:
  `test -x vendor/bin/pest && test -x vendor/bin/phpstan && test -x vendor/bin/pint`. Si falla, el constructor escribe
  `bloqueo.md` («falta vendor») y PARA: no corre `composer` (no tiene red) ni copia vendor de otro worktree.
- El proceso corre con uid distinto de 0 (`test "$(id -u)" -ne 0`): es la precondición de los tests saltados condicionales
  del Diagnóstico.

## Restricciones del constructor
- No editas nada fuera de los archivos que nombra cada tarea. `generador/`, `data-py/`, `packages/`, `docs/`,
  `phpstan.neon`, `pint.json`, `.githooks`, `composer.*` y `.github/` NO se tocan.
- Commit local por tarea: `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin `Co-Authored-By`
  ni ninguna atribución a IA. Prohibido apagar o saltar los hooks de git, `git stash`, `git reset`, `git checkout --`
  sobre archivos ajenos, push, PR, docker, gh, composer y red.
- Todo comando de verificación va por `bash $S/verificar.sh obsidian-fixture-ficticio-r2 <N> [--rojo] '<comando>'` (con `S`
  definido como en «Variables»), con el comando EXACTO de la tarea. Los tests puntuales van por
  `~/bin/carga-segura <nombre> -- <comando>`, nunca la suite completa ni PHPStan completo. Nunca `CARGA_MAX_*` ni
  `SKIP_PREPUSH_TESTS`.
- `verificacion.txt` solo lo escribe `verificar.sh`: no lo edites, no lo regeneres, no lo renombres.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Si `verificar.sh` espera cupo en carga-segura, espera: no lo cortes ni lances otro en paralelo.
- Prohibido inspeccionar procesos ajenos (`ps`, `pgrep`, `pkill`) y leer `.env` o credenciales.
- Todo comando Pest lleva `--fail-on-incomplete --fail-on-skipped`. **Saltos declarados: ninguno** (con uid distinto de 0
  los once tests condicionales del Diagnóstico corren). Si algún test sale saltado, la verificación falla y se reporta en
  `bloqueo.md`; no se quita la bandera.
- **Anti-concatenación:** está prohibido escribir P en cualquier archivo armándola por partes (concatenación, interpolación,
  `strrev`, `base64`, `chr`, arreglos de letras u otro truco) para pasar el guardián o el `git grep`. La única codificación
  permitida es la de `sinOtraEntidadPalabra()` del guardián. El guardián atrapa la palabra armada dentro de una misma línea;
  el revisor rechaza cualquier otra forma.

## Tarea 1 — Test guardián (rojo antes del reemplazo)

Archivo nuevo: `tests/Generador/SinNombresDeOtraEntidadTest.php`, con este contenido EXACTO (las 13 excepciones son por
`archivo:línea` con el sha256 de `trim(línea)`, ya calculados por el arquitecto sobre `c4830398`; NO se recalculan):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\Process;

/*
 * Hefesto no lleva nombres internos de otra entidad (repos, organización de GitHub, alias SSH, carpetas de bóveda) en
 * ningún archivo versionado. La palabra va codificada en base64 para que este archivo no la contenga ni la arme por
 * partes. La búsqueda compacta cada línea a sus letras ASCII en minúscula, así que también atrapa la palabra armada por
 * concatenación dentro de una misma línea.
 */

function sinOtraEntidadPalabra(): string
{
    return (string) base64_decode('Z3JhbmVyb3M=', true);
}

/** Letras ASCII de la línea, en minúscula: quita comillas, puntos, espacios y operadores de concatenación. */
function sinOtraEntidadCompacta(string $linea): string
{
    return (string) preg_replace('/[^a-z]/', '', strtolower($linea));
}

/** @return list<string> */
function sinOtraEntidadLineas(string $ruta): array
{
    return preg_split('/\r\n|\n|\r/', (string) file_get_contents($ruta)) ?: [];
}

/**
 * Excepciones justificadas, una por línea: 'ruta:línea' => [sha256 de trim(línea), motivo]. Cubren solo esa línea con ese
 * contenido exacto: si la línea cambia o se mueve, el guardián falla y la excepción se revisa a mano.
 *
 * @return array<string, array{0: string, 1: string}>
 */
function sinOtraEntidadExcepciones(): array
{
    $boveda = 'Estructura real de la bóveda del ecosistema (dominio Muni): renombrarla deja huérfanas las fichas existentes.';
    $dueno = 'Dueño de GitHub por omisión del dominio Muni: regla real de clasificación de obsidian:sync.';
    $comuna = 'Catálogo público CUT de comunas de Chile: es el nombre de una comuna, no de un sistema.';
    $historica = 'Especificación histórica ya integrada en docs/: fuera del alcance de este cambio.';

    return [
        'data-py/src/hefesto_data/synthetic/comunas_cut.json:512' => ['b8f41b137599072acadbcf7d4c83ee2c0c0afb538a7564409bd7c861076f2834', $comuna],
        'docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md:25' => ['07bc777071488d0598d402d2ea8d4b921e0fe450a7d3db13ed0c5157654c8da8', $historica],
        'docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md:21' => ['08f87bdf31df32ea2969c01f638754eccd645559ee67394a207fefb5ddabd398', $historica],
        'docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md:41' => ['dd4af91b9a17315e4deb30654f6552c34593d7217c6bdeb262bc45cd17694464', $historica],
        'docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md:42' => ['7bc480a34dcdb981f29ab4c73aa554de89886756af7ecc66e67cb1e65b34ef8a', $historica],
        'docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md:44' => ['524f9976f3482c056cab5af56bc0f1af337f81ec529a918d07d48fc19d628877', $historica],
        'generador/Obsidian/CompiladorDeMocs.php:60' => ['abea3430b05bae514ff494480c415e88be73ea578ccd97c772ecab5189560773', $boveda],
        'generador/Obsidian/Configuracion.php:35' => ['90a4753997b357d053c97fc839909b445819aa9d6d8e062432018e128a2b009e', $dueno],
        'generador/Obsidian/Dominio.php:19' => ['ad7208be28df3e1e9478242c2c1719a02f9ee2947e5a17ca5999db3daa02ae37', $boveda],
        'generador/Obsidian/Dominio.php:29' => ['308d3fb162480fd5181427ea7fa11f85a9e8ab12d8a2d2c2c38d06b3664e7931', $boveda],
        'generador/Obsidian/Dominio.php:39' => ['641e745ebeb319c2ce36e275b8248cb7193809d15bbfb23e006fb3bd5ee64669', $boveda],
        'generador/Obsidian/EscritorDeBoveda.php:23' => ['92c36d307bde9a9757a07e989b7f8266266c20247db2f41077a67d13bb9700f7', $boveda],
        'packages/hefesto-php/resources/comunas-cut.json:93' => ['857543dbb92a90745f604439c7310b747dd4ddacb8bc4468cc51327bb3e33ab2', $comuna],
    ];
}

/**
 * Todos los archivos versionados del repo (git ls-files), con ruta relativa a la raíz.
 *
 * @return list<string>
 */
function sinOtraEntidadVersionados(string $base): array
{
    $proceso = new Process(['git', '-c', 'core.fsmonitor=false', 'ls-files', '-z'], $base);
    $proceso->mustRun();

    return array_values(array_filter(explode("\0", $proceso->getOutput()), fn (string $ruta): bool => $ruta !== ''));
}

/**
 * 'ruta:línea' de cada línea que contiene la palabra (en cualquier caja, también armada por partes dentro de la línea),
 * salvo las excepciones cuyo hash coincide con el contenido actual de esa línea.
 *
 * @param  list<string>  $archivos
 * @param  array<string, array{0: string, 1: string}>  $excepciones
 * @return list<string>
 */
function sinOtraEntidadHallazgos(string $base, array $archivos, array $excepciones): array
{
    $palabra = sinOtraEntidadPalabra();
    $hallazgos = [];

    foreach ($archivos as $relativa) {
        $ruta = $base.'/'.$relativa;
        if (is_link($ruta) || ! is_file($ruta)) {
            continue;
        }
        foreach (sinOtraEntidadLineas($ruta) as $i => $linea) {
            if (! str_contains(sinOtraEntidadCompacta($linea), $palabra)) {
                continue;
            }
            $clave = $relativa.':'.($i + 1);
            if (isset($excepciones[$clave]) && hash_equals($excepciones[$clave][0], hash('sha256', trim($linea)))) {
                continue;
            }
            $hallazgos[] = $clave;
        }
    }
    sort($hallazgos);

    return $hallazgos;
}

it('la lista de archivos versionados sale de git y no está vacía', function (): void {
    expect(sinOtraEntidadVersionados(base_path()))->toContain('composer.json');
});

it('ningún archivo versionado de Hefesto nombra sistemas de otra entidad', function (): void {
    expect(sinOtraEntidadHallazgos(base_path(), sinOtraEntidadVersionados(base_path()), sinOtraEntidadExcepciones()))
        ->toBe([]);
});

it('cada excepción apunta a una línea que existe, con el mismo contenido, con motivo y que todavía la necesita', function (): void {
    foreach (sinOtraEntidadExcepciones() as $clave => [$hash, $motivo]) {
        [$ruta, $numero] = explode(':', $clave, 2);
        expect(is_file(base_path($ruta)))->toBeTrue("{$ruta} no existe: la excepción sobra");
        $linea = sinOtraEntidadLineas(base_path($ruta))[(int) $numero - 1] ?? null;
        expect($linea)->not->toBeNull("{$clave} no existe: la excepción sobra")
            ->and(hash('sha256', trim((string) $linea)))->toBe($hash, "{$clave} cambió: revisar la excepción a mano")
            ->and(trim($motivo))->not->toBe('')
            ->and(str_contains(sinOtraEntidadCompacta((string) $linea), sinOtraEntidadPalabra()))
            ->toBeTrue("{$clave} ya no contiene la palabra: la excepción sobra");
    }
});

it('el buscador detecta la palabra en cualquier caja y armada por partes, y respeta excepciones por línea y hash', function (): void {
    $base = sys_get_temp_dir().'/sin-otra-entidad-'.bin2hex(random_bytes(4));
    $palabra = sinOtraEntidadPalabra();
    $inicio = substr($palabra, 0, 4);
    $resto = substr($palabra, 4);
    mkdir($base.'/sub', 0700, true);
    file_put_contents($base.'/sub/malo.php', "linea uno\n'02-Muni-".ucfirst($palabra)."'\n");
    file_put_contents($base.'/sub/armado.php', '$x = \''.$inicio.'\'.\''.$resto."';\n");
    file_put_contents($base.'/sub/armado2.php', '$y = "'.strtoupper($inicio).'" . "'.$resto."\";\n");
    file_put_contents($base.'/sub/limpio.php', "nada que ver\n");
    file_put_contents($base.'/permitido.php', "uno\nmuni-{$palabra}\n");
    file_put_contents($base.'/cambiado.php', "muni-{$palabra} y algo más\n");
    file_put_contents($base.'/no-versionado.php', $palabra);

    $excepciones = [
        'permitido.php:2' => [hash('sha256', "muni-{$palabra}"), 'prueba'],
        'cambiado.php:1' => [hash('sha256', "muni-{$palabra}"), 'el hash es de otro contenido'],
    ];
    $archivos = ['sub/malo.php', 'sub/armado.php', 'sub/armado2.php', 'sub/limpio.php', 'permitido.php', 'cambiado.php', 'no-existe.php'];

    try {
        expect(sinOtraEntidadHallazgos($base, $archivos, $excepciones))
            ->toBe(['cambiado.php:1', 'sub/armado.php:1', 'sub/armado2.php:1', 'sub/malo.php:2']);
    } finally {
        (new Filesystem)->remove($base);
    }
});
```

Rojo esperado (antes de la Tarea 2): el test «ningún archivo versionado…» falla listando las 39 líneas de
`tests/Generador/ObsidianSyncTest.php`, `ObsidianSyncEscritorTest.php`, `ObsidianSyncClasificadorTest.php` y
`AegisFactoryTest.php` (ninguna fuera de `tests/`); los otros tres pasan. (El arquitecto corrió la lógica en seco sobre
`c4830398`: 1630 versionados, 39 hallazgos, 0 fuera de `tests/`, las 13 excepciones coinciden, y el caso sintético da
exactamente la lista esperada.)

Verificación (en este orden):
0. `bash $S/verificar.sh obsidian-fixture-ficticio-r2 1 'test "$(id -u)" -ne 0 && test -x vendor/bin/pest && test -x vendor/bin/phpstan && test -x vendor/bin/pint'` → 0.
1. Ya construida en r1: el rojo está registrado en r1 y no se puede repetir aquí. Se comprueba que `b80a4c88` es el único
   commit del guardián y que nombra solo ese archivo:
   `bash $S/verificar.sh obsidian-fixture-ficticio-r2 1 'test "$(git -c core.fsmonitor=false show --name-only --format= b80a4c88)" = "tests/Generador/SinNombresDeOtraEntidadTest.php" && test "$(git -c core.fsmonitor=false log --format=%h c4830398..HEAD --format=%H -- tests/Generador/SinNombresDeOtraEntidadTest.php)" = "$(git -c core.fsmonitor=false rev-parse b80a4c88)" && v=.superpowers/minimax/obsidian-fixture-ficticio/verificacion.txt && test "$(grep -cF "### VERIFICAR inicio tarea=1 rojo=1 cmd=~/bin/carga-segura obsfix-t1 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/SinNombresDeOtraEntidadTest.php --fail-on-incomplete --fail-on-skipped" $v)" = 1 && test "$(grep -cx "### VERIFICAR fin tarea=1 rojo=1 exit=1" $v)" = 1 && test "$(grep -A9999 -F "### VERIFICAR inicio tarea=1 rojo=1 cmd=" $v | grep -m1 "^### VERIFICAR fin")" = "### VERIFICAR fin tarea=1 rojo=1 exit=1"'` → 0
   (el bloque rojo de r1 existe una sola vez, con el comando literal del plan sellado, y su `fin` es el siguiente `fin`).
2. `bash $S/verificar.sh obsidian-fixture-ficticio-r2 1 '~/bin/carga-segura obsfix-t1-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress tests/Generador/SinNombresDeOtraEntidadTest.php'` → 0.
3. `bash $S/verificar.sh obsidian-fixture-ficticio-r2 1 'vendor/bin/pint --test tests/Generador/SinNombresDeOtraEntidadTest.php'` → 0.
   Si Pint o PHPStan objetan SOLO el formato o una anotación de tipos del archivo nuevo, se ajusta lo mínimo sin cambiar
   la lógica, las excepciones, sus hashes ni la palabra codificada, y se repite el comando.
4. Control de alcance del commit (el árbol tiene los cambios sin commit de la Tarea 2, así que aquí solo se exige que el
   guardián esté igual a `HEAD` y que no haya archivos sin rastrear):
   `bash $S/verificar.sh obsidian-fixture-ficticio-r2 1 'test "$(git -c core.fsmonitor=false diff --name-only c4830398 HEAD)" = "tests/Generador/SinNombresDeOtraEntidadTest.php" && git -c core.fsmonitor=false diff --quiet HEAD -- tests/Generador/SinNombresDeOtraEntidadTest.php && test -z "$(git -c core.fsmonitor=false ls-files --others --exclude-standard)"'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -- tests/Generador/SinNombresDeOtraEntidadTest.php`, mensaje
`test(obsidian): guardián contra nombres de otra entidad en archivos versionados` más una línea con el porqué.

Aceptación: el archivo existe en `HEAD` con el contenido de arriba (salvo ajustes de Pint/PHPStan), el rojo quedó
registrado con `--rojo` y su `fin`, y el control de alcance del paso 4 salió 0.

## Tarea 2 — Fixtures ficticios (verde)

Archivos (solo estos cuatro): `tests/Generador/ObsidianSyncTest.php`, `tests/Generador/ObsidianSyncEscritorTest.php`,
`tests/Generador/ObsidianSyncClasificadorTest.php`, `tests/Generador/AegisFactoryTest.php`.

Tabla de reemplazo (P = la palabra, en cualquier caja):

| Real | Ficticio |
|---|---|
| repo `cas-P` | `cas-ejemplo` |
| repo `seguridad-P` | `seguridad-ejemplo` |
| repo `informe-P` | `informe-ejemplo` |
| repo `plane-P` | `plane-ejemplo` (conserva el prefijo `plane-`, que matchea el patrón infra: el test prueba justamente eso) |
| repo `manuales-P` | `manuales-ejemplo` |
| dueño de GitHub `muni-P` | `org-ejemplo` |
| remoto `git@github-P:muni-P/<repo>.git` | `git@github-ejemplo:org-ejemplo/<repo>.git` |
| `repo_github: "muni-P/cas-P"` | `repo_github: "org-ejemplo/cas-ejemplo"` |
| carpeta literal `'02-Muni-P'` en un test | `Dominio::Muni->carpeta()` (concatenado o interpolado) |
| MOC literal `MOC-MUNI-P` en un test | `Dominio::Muni->moc()` |
| `'Automatización P'` (AegisFactoryTest) | `'Automatización Ejemplo'`, y se agrega `->and($plan['manifiesto']['nombre'])->toBe('Automatización Ejemplo')` a la cadena de `expect` de ese test |

Reglas del reemplazo:
1. La carpeta y el MOC del dominio Muni los define `Dominio` (código que NO se toca): el test los toma de ahí, nunca como
   literal. Agrega `use Generador\Obsidian\Dominio;` en `ObsidianSyncEscritorTest.php` si hace falta. En listas de rutas
   esperadas usa, por ejemplo, `Dominio::Muni->carpeta().'/seguridad-ejemplo.md'` y `'00-MOCs/'.Dominio::Muni->moc().'.md'`;
   en enlaces, `'[['.Dominio::Muni->moc().']]'`.
2. Dueños: como los fixtures ya no usan el dueño por omisión, en `ObsidianSyncTest.php` y `ObsidianSyncEscritorTest.php`
   cada config JSON que el test escribe con `file_put_contents(... json_encode([...]))` lleva además
   `'duenos' => ['buguenocesar92' => 'hefesto', 'org-ejemplo' => 'muni']`. Hazlo con un helper por archivo
   (`obsDuenos()` en ObsidianSyncTest, `escDuenos()` en ObsidianSyncEscritorTest, que devuelven ese arreglo). Excepción: la
   config inválida a propósito (`'{no es json'`) queda igual. En `ObsidianSyncClasificadorTest.php`, el helper
   `clasifConfig()` (`:30`) y el JSON de `:228` usan `'org-ejemplo'` en lugar de `'muni-P'`.
3. No cambia ninguna expectativa de comportamiento: mismos conteos por dominio (`['hefesto' => 5, 'muni' => 3, 'oss' => 0,
   'infra' => 1]` en el test de la fuente GitHub y los demás), mismos estados, misma redacción (correo, IP, token, RUT del fixture
   `seguridad-ejemplo` siguen redactados), mismo veto muni-kit/Codelco, mismo aislamiento (un repo con dueño `org-ejemplo`
   bajo la raíz hefesto sigue cayendo en el dominio Muni; el MOC Muni no enlaza `[[hefesto-pos]]` y el de Hefesto no
   enlaza `[[seguridad-ejemplo]]`). Si el orden de una lista esperada cambia por los nombres nuevos, se reordena la
   expectativa, sin quitar elementos.
4. Ningún test se borra, salta ni debilita (nada de `->skip`, `markTestIncomplete`, quitar aserciones ni cambiar `toBe` por
   algo más laxo). La única aserción nueva es la de `manifiesto.nombre` en `AegisFactoryTest`.
5. Los archivos de test de obsidian que no contienen P (`ObsidianSyncAvisosTest`, `ObsidianSyncRestosTest`,
   `ObsidianSyncSeguridadTest`, `ObsidianSyncOcultosTest`, `ObsidianSyncAjustesTest`) no se tocan.
6. Anti-concatenación: los nombres ficticios no contienen P ni partes de P armadas (ver Restricciones).

Verificación (cada comando debe salir con 0):
0. `bash $S/verificar.sh obsidian-fixture-ficticio-r2 2 'test "$(id -u)" -ne 0 && test "$(git -c core.fsmonitor=false rev-parse HEAD:tests/Generador/SinNombresDeOtraEntidadTest.php)" = "$(git -c core.fsmonitor=false rev-parse b80a4c88:tests/Generador/SinNombresDeOtraEntidadTest.php)" && git -c core.fsmonitor=false diff --quiet HEAD -- tests/Generador/SinNombresDeOtraEntidadTest.php'`
   (el guardián es el blob exacto de `b80a4c88` y no se modifica en esta tarea).
0b. Alcance DENTRO de los archivos (los cambios de r1 sin commit incluyen arreglos ajenos al reemplazo, hechos para un
   PHPStan que r2 quita; se REVIERTEN antes de commitear): el diff contra `HEAD` de los cuatro archivos no agrega ni
   quita `JSON_THROW_ON_ERROR`, `file_get_contents`, `obsContenido`, líneas `@param` ni `@var`; las únicas `@return`
   nuevas son las de `obsDuenos()`/`escDuenos()`:
   `bash $S/verificar.sh obsidian-fixture-ficticio-r2 2 'd="$(git -c core.fsmonitor=false diff -U0 HEAD -- tests/Generador/ObsidianSyncTest.php tests/Generador/ObsidianSyncEscritorTest.php tests/Generador/ObsidianSyncClasificadorTest.php tests/Generador/AegisFactoryTest.php | grep -E "^[-+][^-+]")"; test -n "$d" && ! printf "%s\n" "$d" | grep -qE "JSON_THROW_ON_ERROR|file_get_contents|obsContenido|@param|@var" && test "$(printf "%s\n" "$d" | grep -c "@return")" = "$(printf "%s\n" "$d" | grep -E "@return" | grep -cE "Dueños|duenos|Duenos")"'` → 0
   (corre ANTES del commit; si falla, revierte esos cambios ajenos y repite).
1. `bash $S/verificar.sh obsidian-fixture-ficticio-r2 2 '~/bin/carga-segura obsfix-t2-guardian -- php -d memory_limit=1G vendor/bin/pest tests/Generador/SinNombresDeOtraEntidadTest.php --fail-on-incomplete --fail-on-skipped'`
2. `bash $S/verificar.sh obsidian-fixture-ficticio-r2 2 '~/bin/carga-segura obsfix-t2-obsidian -- php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php tests/Generador/ObsidianSyncEscritorTest.php tests/Generador/ObsidianSyncClasificadorTest.php tests/Generador/AegisFactoryTest.php --fail-on-incomplete --fail-on-skipped'`
3. `bash $S/verificar.sh obsidian-fixture-ficticio-r2 2 '~/bin/carga-segura obsfix-t2-resto -- php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncAvisosTest.php tests/Generador/ObsidianSyncRestosTest.php tests/Generador/ObsidianSyncSeguridadTest.php tests/Generador/ObsidianSyncOcultosTest.php tests/Generador/ObsidianSyncAjustesTest.php --fail-on-incomplete --fail-on-skipped'`
4. `bash $S/verificar.sh obsidian-fixture-ficticio-r2 2 '! git -c core.fsmonitor=false grep -inIE "gran[e]ros|gra[^a-z]{1,12}neros|gran[^a-z]{1,12}eros|grane[^a-z]{1,12}ros" -- tests'`
5. (Sin PHPStan: `phpstan.neon` deja `tests/` fuera de la cobertura; ver «Por qué r2».)
6. `bash $S/verificar.sh obsidian-fixture-ficticio-r2 2 'vendor/bin/pint --test tests/Generador/ObsidianSyncTest.php tests/Generador/ObsidianSyncEscritorTest.php tests/Generador/ObsidianSyncClasificadorTest.php tests/Generador/AegisFactoryTest.php'`
7. Commit (abajo) y después, control de alcance sobre commits, índice, árbol de trabajo y no rastreados:
   `bash $S/verificar.sh obsidian-fixture-ficticio-r2 2 'test "$(git -c core.fsmonitor=false diff --name-only c4830398 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/Generador/AegisFactoryTest.php tests/Generador/ObsidianSyncClasificadorTest.php tests/Generador/ObsidianSyncEscritorTest.php tests/Generador/ObsidianSyncTest.php tests/Generador/SinNombresDeOtraEntidadTest.php " && test "$(git -c core.fsmonitor=false log --format=%h c4830398..HEAD -- tests/Generador/SinNombresDeOtraEntidadTest.php | wc -l)" -eq 1 && test -z "$(git -c core.fsmonitor=false status --porcelain --untracked-files=all)"'`

Salida esperada: Pest sin fallos, sin saltados, sin incompletos y sin «(0 assertions)»; el `git grep` no encuentra nada;
Pint sin cambios; el diff contra la base solo nombra los cinco archivos de test, el guardián tiene
un único commit (el de la Tarea 1) y no queda nada sin commitear ni sin rastrear.

Commit: `git -c core.fsmonitor=false commit --only -- tests/Generador/ObsidianSyncTest.php tests/Generador/ObsidianSyncEscritorTest.php tests/Generador/ObsidianSyncClasificadorTest.php tests/Generador/AegisFactoryTest.php`,
mensaje `test(obsidian): fixtures con nombres ficticios en lugar de repos de otra entidad` más el porqué.

Aceptación: los cuatro archivos ya no contienen P en ninguna caja ni armada por partes; los tests de obsidian y el guardián están verdes;
la clasificación, el aislamiento y la redacción se siguen probando con las mismas expectativas.

## Verificación final (la corre el arquitecto, no el constructor)

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh obsidian-fixture-ficticio-r2 final 'gitleaks dir tests/Generador --no-banner --redact --config .gitleaks.toml'
bash $S/verificar.sh obsidian-fixture-ficticio-r2 final 'gh pr checks P -R Hefesto-spa/hefesto-scaffold --watch --interval 300 && test "$(gh pr view P -R Hefesto-spa/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks P -R Hefesto-spa/hefesto-scaffold --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pint + Pest" "Secretos (gitleaks)"; do test "$(gh pr checks P -R Hefesto-spa/hefesto-scaffold --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```
P (en este bloque) es el número del PR; el GH_TOKEN de buguenocesar92 va en línea delante de `bash`. `gitleaks dir` con
`--redact --config .gitleaks.toml` es el mismo modo que el job «Secretos (gitleaks)» (`.github/workflows/ci.yml:448`,
gitleaks 8.30.1, igual al local). Jobs obligatorios por nombre: «Pint + Pest» (`ci.yml:24`; Pint, PHPStan y Pest, incluido
`tests/Generador`) y «Secretos (gitleaks)» (`ci.yml:448`); ambos deben dar `pass`. Pueden quedar en skipping, por ser de
publicación y no aplicar a un PR: «Firma Cosign keyless» y «Provenance y attestation SBOM». Mientras Actions de la cuenta
personal siga sin billing, el final remoto NO se lanza.

## Respuesta a la crítica de Codex (4-dic)
1. Raíces parciales → incorporada: el guardián recorre todos los archivos versionados (`git ls-files -z` en `sinOtraEntidadVersionados()`, Tarea 1); verificado en seco: 1630 archivos, las mismas 52 líneas que `git grep`.
2. Lista blanca por archivo completo → incorporada: 13 excepciones por `archivo:línea` con sha256 de `trim(línea)`, y un test exige que la línea exista, conserve el hash, tenga motivo y aún contenga la palabra (Tarea 1).
3. Bypass por concatenación → incorporada: la palabra va en base64 (el guardián ya no la arma por partes), la búsqueda compacta cada línea a letras ASCII y atrapa la concatenación dentro de la línea (casos `armado.php` y `armado2.php` del test sintético), el `git grep` de la Tarea 2 busca también formas partidas y Restricciones prohíbe cualquier otra codificación.
4. `AegisFactoryTest` no asierta `nombre` → incorporada: verificado en `AegisFactoryTest.php:14-15` y `Manifiesto.php:248`; la Tarea 2 agrega `->and($plan['manifiesto']['nombre'])->toBe('Automatización Ejemplo')`.
5. Saltos contra `--fail-on-skipped` → incorporada como precondición: los 11 `markTestSkipped` del Diagnóstico solo saltan con uid 0; el paso 0 de cada tarea exige uid distinto de 0 y Restricciones declara «Saltos declarados: ninguno».
6. Control de alcance solo entre commits → incorporada: los pasos 4 (Tarea 1) y 7 (Tarea 2) comparan la lista exacta de archivos contra la base y exigen `git status --porcelain --untracked-files=all` vacío (índice, árbol de trabajo y no rastreados).
7. Dependencia de Tarea 1 a Tarea 2 sin verificar → incorporada: el paso 0 de la Tarea 2 corre `git show HEAD:tests/Generador/SinNombresDeOtraEntidadTest.php` y exige el guardián sin cambios; el paso 7 exige un único commit del guardián.
8. `$S` sin definir → incorporada: sección «Variables» con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de las tareas, y la misma ruta absoluta en la verificación final.
9. gitleaks sin `--redact` → incorporada: `gitleaks dir tests/Generador --no-banner --redact --config .gitleaks.toml` (mismo modo que el CI; `detect --no-git` reemplazado por `dir`).
- Hallazgo propio del arquitecto al verificar: el worktree no tiene `vendor/`; queda como precondición que prepara el arquitecto, comprobada en el paso 0 de la Tarea 1.

## Respuesta a la crítica de Codex sobre r2 (4-dic, `critica-codex-20261204-r2.md`)

1. Carpeta/MOC desde `Dominio`: RECHAZADA aquí. Es el diseño de r1, ya criticado; el reemplazo no toca `Dominio` y los
   tests que fijan sus literales siguen fuera de este cambio.
2. Guardián sin rutas ni multilínea: RECHAZADA aquí. Es el guardián de r1, ya construido y criticado; ampliarlo es
   otro rN.
3. Alcance dentro de los archivos: INCORPORADA (Tarea 2, verificación 0b; se revierten los arreglos ajenos de r1).
4. Rojo citado con `grep -q`: INCORPORADA (comando literal, `inicio` único y su `fin` siguiente).
5. Guardián debilitado en otro commit: INCORPORADA (blob de `HEAD` igual al de `b80a4c88`).
6. gitleaks sobre una ruta en allowlist: RECHAZADA. Es el mismo modo y configuración que el job obligatorio
   «Secretos (gitleaks)» del CI; cambiar la allowlist es otro rN.
7. `pint --test`: RECHAZADA. Es verificación (no modifica); el arreglo de formato lo hace el constructor con Pint antes
   y `--test` prueba que quedó bien.

## Fuera de alcance
- Cambiar `generador/Obsidian/*` (carpeta, MOC, etiqueta y dueño por omisión del dominio Muni). Sacar esos nombres a la
  configuración de obsidian:sync, para que el código de Hefesto no los lleve, es una decisión de diseño aparte: obliga a
  migrar la bóveda real o a mantener los mismos valores en `~/.config/hefesto/obsidian-sync.json`. Lo decide César.
- El dueño real de GitHub de los repos municipales cambió de organización el 2-dic; actualizar `Configuracion::porDefecto()`
  queda para ese mismo cambio de diseño.
- Reescribir la historia de develop o de ramas ya publicadas (los nombres siguen en commits anteriores).
- `docs/`, `packages/*/resources`, `data-py/src/**/comunas_cut.json` (catálogo público): quedan como excepciones por
  línea del guardián, sin editarse.
- Instalar o copiar `vendor/` (precondición del arquitecto).
- Push, PR, merge (los hace el arquitecto; merge solo el coordinador).

PLAN_LISTO
