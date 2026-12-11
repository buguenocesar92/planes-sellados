## Datos de cliente: no

# nucleo-comun-r8: el cargador del módulo deja de desplazar al de Composer

## Diagnóstico (léelo primero)

- dev-9c y dev-8e (3-dic) encontraron un defecto del commit `374228d3`, y el arquitecto lo reprodujo. Está en `tests/Generador/Modulos/Comun/Arranque.php:48`: `new ClassLoader(base_path('vendor'))` seguido de `register(true)`.
- `ClassLoader::register(true)` con `vendorDir` hace `self::$registeredLoaders = [$vendorDir => $this] + self::$registeredLoaders` (`vendor/composer/ClassLoader.php:395-396`). Como la clave es el mismo `vendorDir` de Composer, el cargador del módulo **reemplaza** al de Composer en `ClassLoader::getRegisteredLoaders()`.
- Desde ese momento, ningún cargador registrado sabe dónde está `Illuminate\Foundation\Application` ni `App\`. Esa lista la usan `Application.php`, los helpers de filament/support, `InstalledVersions` y el descubrimiento de paquetes. Es solo de tests, pero puede dar verdes o rojos falsos.
- Reproducción del arquitecto, con `php -r` en este worktree: antes del registro, `true`; tras un cargador sin `vendorDir`, `true`; tras uno con `vendorDir`, `false`.
- La corrección es `new ClassLoader()`, sin argumento. Sin `vendorDir`, `register(true)` solo hace `spl_autoload_register(..., true, true)`: el cargador sigue antepuesto, así que el arreglo de r4 contra el falso verde de `->throws` se mantiene, y no toca la lista de Composer.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Crítica para sellar: Codex, 4-dic (agy sin sesión, 4-dic)

Brain autorizó el 4-dic, mientras agy siga sin sesión, Copilot sin respuesta y DeepSeek con 402, sellar con una crítica de Codex registrada y `ARQ_CRITICA_PLAN=0`. La salida completa está en `critica-codex.txt`, junto a este plan, y su veredicto literal va en el anexo del final. Las 5 objeciones quedan incorporadas así:

1. **`$S` sin definir.** Corregida: las reglas duras y el paso 0 definen `S` con su ruta absoluta y comprueban que `verificar.sh` exista.
2. **Falsos verdes y rojos del test de texto.** Corregida en parte:
   - el caso 3 quita los comentarios con `PhpToken::tokenize` antes de buscar, y marca también un alias de `ClassLoader` importado con `use … as`;
   - la garantía de conducta sigue en los casos 1 y 2, que ejercitan `Arranque`. Otro test que cree su propio cargador con `vendorDir` por un camino que el caso 3 no reconozca queda fuera de esta garantía, y lo cubre el carril `modulos-throws-transversal`.
3. **Advertencias del `.env` ausente.** Corregida. Pest marca como advertencia todo test que pasa y lee `.env`; en r5 y r7 los verdes dieron «N warnings» y ningún «passed». El criterio ya no cuenta «pasados»: cuenta casos sin `failed`, `skipped` ni `incomplete`, y una comprobación nueva exige que toda advertencia de `verificacion.txt` sea la del `.env` ausente.
4. **Pint.** Corregida: antes del commit corre `./vendor/bin/pint --dirty --format agent`, como pide `AGENTS.md:153`, y `--test` queda como comprobación.
5. **Repositorio del final remoto.** Corregida: el repo es `Hefesto-spa/hefesto-scaffold`, que es el `origin` actual tras la migración de la org.

## Respuesta a la crítica previa (Codex a mano, 3-dic, insumo del borrador; no cuenta para sellar)

- **Corregidas en este borrador.**
  - (1) El caso 2 ahora comprueba en `spl_autoload_functions()` que el cargador del módulo va antes que el de Composer. El arquitecto lo probó en PHP: con `register(true)` da 0 < 1 y con `register(false)` da 3 > 0.
  - (2) El `sed` del rojo se ancla a la asignación `$loader = new ClassLoader();`, no al comentario.
  - (5) El final remoto rechaza todo `skipping` fuera de los dos jobs declarados.
  - (7) El rojo aborta si `Arranque.php` tiene cambios sin commitear, antes de mutarlo.
- **Respondidas sin cambio.**
  - (3) `verificar.sh` corre el comando en el entorno del proceso que lo llama: el `export APP_KEY` previo se hereda, así se hizo en caja-r4 y comun-r7, con evidencia en sus `verificacion.txt`. No se escribe en el comando para que el valor no quede en `verificacion.txt`.
  - (4) `$S` es la ruta de los scripts de la skill que el constructor ya tiene definida, y `~/bin/carga-segura` se expande dentro de `bash -c` porque va sin comillas: es la misma forma de r3, r4 y r7, que corrieron.
  - (6) El test de texto es una barrera barata contra la forma que ya ocurrió. La garantía de conducta la dan los casos 1 y 2, que no dependen de cómo se escriba la llamada.

## Patrones de diseño (Refactoring Guru)

No aplica: un argumento de constructor y un test.

## Reglas duras para el constructor

- Antes de todo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (es la ruta absoluta; no la cambies).
- Solo tocas `tests/Generador/Modulos/Comun/Arranque.php` (la línea 48 y su comentario) y creas `tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php`. No tocas `presets/` ni `vendor/`.
- El comentario nuevo de `Arranque.php` no escribe literalmente la llamada con argumento, porque el test de arquitectura la buscaría. Escribe algo como «sin vendorDir: con él, register(true) reemplaza al cargador de Composer en getRegisteredLoaders()».
- Antes de cada Pest: `export APP_KEY="base64:$(head -c32 /dev/urandom | base64)"`, nueva en cada corrida y solo en el entorno. No crees ni leas `.env`.
- Sin Docker y sin composer. Pest por `~/bin/carga-segura`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo.
- `verificacion.txt` solo se anexa. Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español y sin atribución a IA. El pre-commit del repo (`.githooks/pre-commit`: gitleaks, pint y PHPStan sobre lo staged; sin Docker) corre: nada de `core.hooksPath=/dev/null`, `--no-verify` ni `SKIP=`. Si falla, corrige lo que señala o escribe bloqueo.md. Sin push y sin PR.
- Si un comando no da el resultado esperado: bloqueo.md con la salida y PARA.

## Paso 0 (antes de escribir nada)

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
test -f "$S/verificar.sh" || { echo "falta $S/verificar.sh"; exit 2; }
bash $S/verificar.sh nucleo-comun-r8 1 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit'
```

Este comando tiene que salir con 0: sin `core.hooksPath` apuntando a `.githooks`, el pre-commit no correría. Si sale distinto de 0, escribe bloqueo.md y PARA. No configures `core.hooksPath` por tu cuenta. El arquitecto comprobó el 3-dic que este worktree devuelve `.githooks`.

## Tarea 1: el cargador del módulo no reemplaza al de Composer

Archivo nuevo `tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php`. Lleva `declare(strict_types=1);` y estos `use`: `App\Providers\AppServiceProvider`, `Composer\Autoload\ClassLoader`, `Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto`, `Illuminate\Foundation\Application`, `Illuminate\Support\Facades\File` y `Tests\Generador\Modulos\Comun\Arranque`.

```php
it('tras registrarAutoload, el cargador de vendor sigue siendo el de Composer y resuelve vendor y App', function () {
    Arranque::registrarAutoload();

    $cargador = ClassLoader::getRegisteredLoaders()[base_path('vendor')] ?? null;

    expect($cargador)->not->toBeNull('no hay cargador registrado con la clave de vendor')
        ->and($cargador->findFile(Application::class))->not->toBeFalse('el cargador de vendor no encuentra Illuminate: lo reemplazó el del módulo')
        ->and($cargador->findFile(AppServiceProvider::class))->not->toBeFalse('el cargador de vendor no resuelve App\\');
});

it('el cargador del módulo queda antes que el de Composer en la pila de spl_autoload y resuelve sus clases', function () {
    Arranque::registrarAutoload();

    $pila = spl_autoload_functions();
    $posicion = fn (callable $es) => collect($pila)
        ->search(fn ($f) => is_array($f) && $f[0] instanceof ClassLoader && $es($f[0]));
    $modulo = $posicion(fn (ClassLoader $l) => array_key_exists('Hefesto\\Modulos\\Comun\\', $l->getPrefixesPsr4()));
    $composer = $posicion(fn (ClassLoader $l) => $l->findFile(Application::class) !== false);

    expect($modulo)->not->toBeFalse('no hay cargador con el PSR-4 del módulo')
        ->and($composer)->not->toBeFalse('no hay cargador que encuentre Illuminate')
        ->and($modulo)->toBeLessThan($composer, 'el cargador del módulo ya no está antepuesto: vuelve el falso verde de ->throws (r4)')
        ->and(class_exists(TenantNoResuelto::class))->toBeTrue();
});

it('ningún archivo de tests crea un ClassLoader con vendorDir', function () {
    $sinComentarios = fn (string $php) => collect(PhpToken::tokenize($php))
        ->reject(fn (PhpToken $t) => $t->is([T_COMMENT, T_DOC_COMMENT]))
        ->map(fn (PhpToken $t) => $t->text)->implode('');
    $ofende = function (string $php) use ($sinComentarios): bool {
        $codigo = $sinComentarios($php);
        $nombres = ['(\\\\?Composer\\\\Autoload\\\\)?ClassLoader'];
        if (preg_match_all('/use\s+\\\\?Composer\\\\Autoload\\\\ClassLoader\s+as\s+(\w+)\s*;/i', $codigo, $m)) {
            array_push($nombres, ...$m[1]);
        }

        return preg_match('/new\s+('.implode('|', $nombres).')\s*\(\s*[^)\s]/', $codigo) === 1;
    };
    $ofensores = collect(File::allFiles(base_path('tests')))
        ->filter(fn ($f) => $f->getExtension() === 'php' && $ofende($f->getContents()))
        ->map(fn ($f) => $f->getRelativePathname())
        ->values()->all();

    expect($ofensores)->toBe([]);
});
```

Lo que debe hacer el caso 3:
- **Marca:** `new ClassLoader(base_path('vendor'))`, `new \Composer\Autoload\ClassLoader($v)`, la llamada partida en dos líneas y `use Composer\Autoload\ClassLoader as Cargador; … new Cargador($v)`.
- **No marca:** `new ClassLoader()`, `new ClassLoader( )`, el texto del propio patrón, ni la llamada con argumento escrita dentro de un comentario `//`, `/* */` o `/** */`.

`PhpToken` es una clase global de PHP 8: no necesita `use`.

En `Arranque.php:48`, cambia la llamada a `new ClassLoader()` y ajusta el comentario de arriba según la regla dura.

Antes del commit: `./vendor/bin/pint --dirty --format agent` (regla de `AGENTS.md:153`).

Verificación. Primero commitea. Después corre el rojo **en el sitio**: vuelve a poner el argumento y restáuralo siempre con `trap`.

```bash
bash $S/verificar.sh nucleo-comun-r8 1 --rojo 'bash -c '"'"'git diff --quiet HEAD -- tests/Generador/Modulos/Comun/Arranque.php || { echo "Arranque.php tiene cambios sin commitear: no se muta"; exit 3; }; trap "git checkout HEAD -- tests/Generador/Modulos/Comun/Arranque.php" EXIT; sed -i "s/\$loader = new ClassLoader();/\$loader = new ClassLoader(base_path(\"vendor\"));/" tests/Generador/Modulos/Comun/Arranque.php && grep -qF "\$loader = new ClassLoader(base_path(" tests/Generador/Modulos/Comun/Arranque.php && DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8-rojo -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php --fail-on-skipped --fail-on-incomplete'"'"''
bash $S/verificar.sh nucleo-comun-r8 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8-verde -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r8 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8-suite -- ./vendor/bin/pest tests/Generador/Modulos/Comun/CantidadRangoTest.php tests/Generador/Modulos/Comun/DineroYCantidadTest.php tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php tests/Generador/Modulos/Comun/IdempotenciaTest.php tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php tests/Generador/Modulos/Comun/OutboxTest.php tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php tests/Generador/Modulos/Comun/TenantArquitecturaTest.php tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r8 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8-throws -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r8 1 './vendor/bin/pint --test tests/Generador/Modulos/Comun/Arranque.php tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php'
bash $S/verificar.sh nucleo-comun-r8 1 'test "$(sed "s/\x1b\[[0-9;]*m//g" .superpowers/minimax/nucleo-comun-r8/verificacion.txt | grep -aE "^ *! " | grep -avc "file_get_contents(.*/\.env): Failed to open stream")" = 0'
```

El salto declarado del cuarto comando es el caso «reproduce el registro de Pest…» de r4. Por eso ese comando no lleva `--fail-on-skipped`.

Criterios de aceptación:
- El rojo sale distinto de 0 por los casos 1 y 3, no por un error de arranque. Después del rojo, `Arranque.php` queda como en HEAD.
- El verde sale con 0 y su línea `Tests:` suma 3 casos, sin `failed`, `skipped` ni `incomplete`. Pest muestra los casos que pasan como `warnings` por el `.env` ausente: es esperado.
- La última comprobación sale con 0: toda advertencia de `verificacion.txt` es la del `.env` ausente. Si aparece otra, escribe bloqueo.md con ella y PARA.
- La suite de comun sale con 0, sin `failed` ni `skipped`, y con más de 125 aserciones.
- `ThrowsResuelve…` sale con 0, así que el arreglo de r4 se mantiene.
- Si `getRegisteredLoaders()` usa otra forma de ruta para la clave (por ejemplo, un enlace simbólico resuelto), el caso 1 falla en el verde: escribe bloqueo.md con `var_export(array_keys(ClassLoader::getRegisteredLoaders()))` y PARA. No cambies la clave por tu cuenta.

Commit: `test(comun): el cargador del módulo deja de reemplazar al de Composer en getRegisteredLoaders`.

## Verificación final

- `bash $S/verificar.sh nucleo-comun-r8 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-comun-r8 final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh nucleo-comun-r8 final 'test -z "$(git status --short)"'`

## Final remoto (lo corre el arquitecto cuando Actions vuelva; el constructor no)

El repo se movió a la org Hefesto-spa el 4-dic y su CI corre en runners hosted de la org. El arquitecto lo corre después del push; se usa el `origin` actual:

```bash
gh pr checks 212 -R Hefesto-spa/hefesto-scaffold --json name,bucket -q '[.[] | select(.bucket != "pass" and (.bucket != "skipping" or (.name != "Firma Cosign keyless" and .name != "Provenance y attestation SBOM")))] | length' | grep -qx 0 && for j in "Pint + Pest" "Proyecto generado (mariadb, stan + test)" "Proyecto generado (postgres, stan + test)" "Secretos (gitleaks)" "Trivy (vulnerabilidades)" "Política de workflows"; do test "$(gh pr checks 212 -R Hefesto-spa/hefesto-scaffold --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done
```

- **Jobs obligatorios:** tienen que estar en `pass` por su nombre exacto. Son los seis del `for`.
- **Jobs que pueden quedar en `skipping`:**
  - «Firma Cosign keyless» y «Provenance y attestation SBOM», porque no corren en los PR;
  - ningún otro.

## Revisión

Va con r2, r5, r6 y r7 en el PR #212, en zona sensible. Queda PROVISIONAL hasta la confirmación de otra casa.

## Fuera de alcance

- `tests/Generador/Modulos/Caja/Arranque.php:46` tiene el mismo defecto, pero vive en la rama `feature/nucleo-caja`. Lo corrige `nucleo-caja-r5`, que además trae este r8.
- `tests/Generador/Modulos/Requerimientos/Arranque.php` lo corrige dev-9c en #213.
- La consolidación en todos los módulos la hace el carril transversal `modulos-throws-transversal`.

## Anexo: veredicto literal de Codex (4-dic, agy sin sesión, 4-dic)

Archivo `critica-codex.txt`, sha256 `87978b49ea15fc5983d60da1dd39160b0f5f13952ec7167e093cd78cf961dd20`. Las objeciones están incorporadas arriba, en «Crítica para sellar».

````text
La corrección central sí está bien diagnosticada: `Arranque.php:48` pasa el mismo `vendorDir` y `vendor/composer/ClassLoader.php:387-400` reemplaza el registro. Encontré estas objeciones:

1. **`$S` no está definido en el plan.**  
   **Dónde:** `.superpowers/.../plan.md:42,97-101,117-119`.  
   **Por qué:** en este entorno `S` está unset; los comandos se expanden a `bash /verificar.sh`, aunque el script existe en `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`. La respuesta de la línea 23 depende de estado externo no declarado.  
   **Corrección:** definir `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de ejecutar o usar la ruta absoluta.

2. **El test textual de `ClassLoader` puede dar falsos verdes y falsos rojos.**  
   **Dónde:** plan, líneas 77-85; también la restricción de comentario en línea 33.  
   **Por qué:** el regex no detecta aliases (`use ... as Loader; new Loader($v)`) ni comentarios entre clase y paréntesis, pero sí puede marcar texto en comentarios. Los casos 1 y 2 solo ejercitan `Arranque`, por lo que otro test podría volver a pisar Composer sin que la barrera global lo detecte.  
   **Corrección:** analizar tokens PHP y resolver aliases, o limitar explícitamente la garantía a `Arranque.php`.

3. **La salida “verde” seguirá mostrando warnings ambientales no controlados.**  
   **Dónde:** plan, líneas 34 y 98-109.  
   **Por qué:** no existe `.env`; la evidencia previa `.superpowers/minimax/nucleo-comun-r5/verificacion.txt:4-8,19` muestra warnings de `file_get_contents(.env)`. Exportar `APP_KEY` evita la clave ausente, pero no elimina ese warning. `--fail-on-skipped` no falla por warnings, así que Pest puede salir 0 con la ejecución marcada como warnings.  
   **Corrección:** suprimir/controlar explícitamente ese warning o añadir una política de warnings y ajustar los criterios de aceptación para distinguir casos pasados de warnings.

4. **La verificación de Pint no cumple la regla local para PHP modificado.**  
   **Dónde:** plan, líneas 36 y 101; `AGENTS.md:149-154`; `.githooks/pre-commit:42-43`.  
   **Por qué:** el plan solo ejecuta `pint --test`, mientras la regla exige `vendor/bin/pint --dirty --format agent`. Además, el hook ignora fallos de Pint con `|| true`.  
   **Corrección:** ejecutar el comando correctivo requerido antes del commit/finalización; dejar `--test` como comprobación adicional.

5. **La comprobación remota puede consultar otro repositorio.**  
   **Dónde:** plan, líneas 123-126.  
   **Por qué:** el checkout actual tiene `origin=git@github.com:Hefesto-spa/hefesto-scaffold.git`, pero el comando fija `buguenocesar92/hefesto-scaffold`. Sin confirmar que el PR 212 vive intencionalmente en ese fork, podría validar un PR distinto.  
   **Corrección:** derivar el repositorio desde `origin` o documentar y verificar explícitamente el fork/PR objetivo.

CRITICA: OBJECIONES
````

PLAN_LISTO
