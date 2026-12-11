# Plan: arcop-como-se-busca (laravel-muni-shared)

Repo: `~/ai-worktrees/laravel-muni-shared-arcop` (rama `bugfix/claude-arcop-como-se-busca-20261129`, desde
`origin/develop` = `0e6bbccde3a372fab1edde52c13cf3a17d2d7912`, versión publicada actual `v1.26.0`).
Entidad: muni. Paquete público, CI deshabilitado por diseño: **la verificación es local**.

Objetivo: declarar en el módulo un contrato OPCIONAL para que un buscador de titulares diga cómo se busca,
sin agregar nada obligatorio a `BuscaTitulares` (romper ese contrato rompería a los consumidores del paquete: `CLAUDE.md`, «Consumidores a actualizar tras
publicar», lista 12).
Es la mitad «dueña del contrato» del arreglo; la otra mitad (consumirlo sin 500) es el plan hermano en
`~/ai-worktrees/laravel-muni-ui-arcop/.superpowers/minimax/arcop-como-se-busca/plan.md`, que depende de este.

## Diagnóstico

- `laravel-muni-ui/src/Filament/Privacidad/SolicitudResource.php:172` (en `origin/develop` 89602e9) hace
  `->helperText(self::plugin()->buscador()->comoSeBusca())`. `PanelArcopPlugin::buscador()`
  (`laravel-muni-ui/src/Filament/Privacidad/PanelArcopPlugin.php:160`) devuelve
  `Muni\Shared\Privacidad\Contratos\BuscaTitulares`.
- El contrato de ESTE repo, `src/Privacidad/Contratos/BuscaTitulares.php:30-47`, declara solo `buscar()` y
  `encontrar()`. `comoSeBusca()` existía en la interfaz original de muni-ui (commit `1e8d45d`, línea añadida
  `public function comoSeBusca(): string;`) y se perdió cuando el contrato bajó a este paquete (plan
  `docs/superpowers/plans/2026-08-24-ciclo0-nucleo-del-ciclo-arcop.md`, «Task 8»).
- Resultado: un adoptante que implementa literalmente el contrato publicado provoca, al abrir el alta de
  solicitudes ARCOP, `Error: Call to undefined method <Buscador>::comoSeBusca()` → HTTP 500. Reproducido por el
  arquitecto (2026-11-29) montando `CreateSolicitud` de muni-ui con un buscador anónimo que implementa solo este
  contrato: `ViewException: Call to undefined method Muni\Shared\Privacidad\Contratos\BuscaTitulares@anonymous::comoSeBusca()
  … at src/Filament/Privacidad/SolicitudResource.php:172`. El test versionado de la reproducción está en el plan de
  muni-ui (Tarea 2); en este repo no hay código que llame al método.
- Baseline de PHPStan en muni-ui: **confirmado**. `laravel-muni-ui/phpstan-baseline.neon` (tanto en el
  checkout principal como en `origin/develop`) tiene UNA entrada:
  `message: '#^Call to an undefined method Muni\\Shared\\Privacidad\\Contratos\\BuscaTitulares\:\:comoSeBusca\(\)\.$#'`,
  `identifier: method.notFound`, `path: src/Filament/Privacidad/SolicitudResource.php`. `phpstan.neon:3-9` la
  incluye con un comentario que dice que «desaparece sola en cuanto se corrija el contrato en el repo dueño».
- Por qué NO se agrega `comoSeBusca()` a `BuscaTitulares`: todo adoptante que hoy lo implementa sin ese método
  pasaría a dar un error fatal al cargar su clase (método abstracto sin implementar), es decir, se rompería
  TODO el sistema, no solo el alta. Una interfaz aparte y opcional no rompe a nadie: es una versión **menor**
  (SemVer) → **1.27.0** (`CHANGELOG.md` tiene `## [Sin publicar]` vacío y la última es `## [1.26.0] - 2026-11-23`).
- `phpstan.neon` de este repo es nivel 5 para todo `src`; el código nuevo se verifica además a nivel 8
  acotado a los archivos tocados (no se agrega baseline ni `ignoreErrors`).
- Buscadores existentes con `comoSeBusca()` sin la interfaz nueva: la interfaz original de muni-ui
  (commit `1e8d45d`) exigía el método, así que los buscadores escritos contra ella lo tienen —hoy
  `discapacidad-graneros` y `seguridad-graneros` (`app/Privacidad/BuscadorDePersonas.php`)—. El alias deprecado
  de muni-ui (`src/Filament/Privacidad/Contratos/BuscaTitulares.php:15`) es una interfaz VACÍA que extiende el
  contrato de este paquete: implementarlo no exige ni aporta `comoSeBusca()`. muni-ui 0.23.1 (plan hermano)
  respeta el método sin la interfaz como transición hasta su 0.24.0; desde ahí, sin `implements
  DescribeComoSeBusca`, el alta muestra el texto por defecto. El CHANGELOG y el manual lo dicen así.
- Commits: el historial del repo usa frases en español sin prefijo (`9094868 versión 1.26.0: sugerencias de
  dirección acotadas a una comuna`, `d4a14de documenta el filtro por comuna de las sugerencias`,
  `54bc1a8 sugerencias de dirección acotadas a una comuna`). Los mensajes de este plan siguen ese estilo, sin
  atribución a IA.
- Push y tag: `CLAUDE.md`, «Cómo se publica» punto 3 («El push del tag lo hace César, salvo que pida lo
  contrario en la sesión») y «Qué NO hacer aquí» («No hacer `git push` ni `git merge`: los hace César»).
  Este plan **no** empuja, no mergea ni etiqueta.
- Escáneres (verificado con `command -v` y `--help`, 2026-11-29): `/usr/local/bin/red-team-fuzzer
  [--base BASE] [--todo] [--json] [--informe] [ruta]` y `/usr/local/bin/universal-pattern-detector [--base BASE]
  [--todo] [--json] [--with-semgrep] [--semgrep-rules SEMGREP_RULES] [--max-smells MAX_SMELLS] [--conveniencia]
  [ruta]`. `--base <ref>` calcula el diff contra esa ref.
- Pint: `pint.json` usa el preset `laravel`; el repo no define script de lint, se usa `vendor/bin/pint --test`
  sobre los archivos tocados y, como plan B, `vendor/bin/pint --dirty` (formatea solo lo modificado o nuevo).

## Patrones de diseño (Refactoring Guru)

**No.** La solución es una interfaz de rol (segregación de interfaces: un método opcional en su propio
contrato) consultada con `instanceof` por el consumidor; no hay variación de algoritmos, construcción
compleja ni adaptación entre interfaces incompatibles que justifique Strategy, Adapter o Decorator. Un
patrón agregaría una clase sin resolver nada que la interfaz sola no resuelva.

## Estado inicial (antes de la Tarea 1)

Guardar el estado del working tree para compararlo al final:

```bash
cd ~/ai-worktrees/laravel-muni-shared-arcop
git status --short > .superpowers/minimax/arcop-como-se-busca/status-inicial.txt
cat .superpowers/minimax/arcop-como-se-busca/status-inicial.txt   # se espera vacío
test -d vendor || ~/bin/carga-segura arcop-shared-install -- composer install --no-interaction --no-progress
```

## Tarea 1: interfaz opcional `DescribeComoSeBusca`

Archivos:
- Crear `src/Privacidad/Contratos/DescribeComoSeBusca.php`
- Modificar (solo el docblock) `src/Privacidad/Contratos/BuscaTitulares.php`
- Crear `tests/Privacidad/Ciclo/DescribeComoSeBuscaTest.php`

### 1.1 Test (escribirlo PRIMERO, tal cual)

`tests/Privacidad/Ciclo/DescribeComoSeBuscaTest.php`:

```php
<?php

use Illuminate\Database\Eloquent\Model;
use Muni\Shared\Privacidad\Contratos\BuscaTitulares;
use Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca;
use Muni\Shared\Privacidad\Contratos\TitularDeDatos;

/*
 * Cómo se busca al titular es OPCIONAL: vive en su propia interfaz para que agregarla
 * no rompa a ningún adoptante que ya implementa BuscaTitulares sin ese método.
 */

it('un buscador puede declarar cómo se busca sin que el contrato base lo exija', function () {
    $conAyuda = new class implements BuscaTitulares, DescribeComoSeBusca
    {
        public function buscar(string $termino): array
        {
            return [];
        }

        public function encontrar(int|string $clave): (Model&TitularDeDatos)|null
        {
            return null;
        }

        public function comoSeBusca(): string
        {
            return 'Busca por RUT o por nombre.';
        }
    };

    $sinAyuda = new class implements BuscaTitulares
    {
        public function buscar(string $termino): array
        {
            return [];
        }

        public function encontrar(int|string $clave): (Model&TitularDeDatos)|null
        {
            return null;
        }
    };

    expect($conAyuda)->toBeInstanceOf(DescribeComoSeBusca::class)
        ->and($conAyuda->comoSeBusca())->toBe('Busca por RUT o por nombre.')
        ->and($sinAyuda)->toBeInstanceOf(BuscaTitulares::class)
        ->and($sinAyuda)->not->toBeInstanceOf(DescribeComoSeBusca::class);
});

it('el contrato base sigue declarando solo buscar y encontrar', function () {
    $metodos = array_map(
        fn (ReflectionMethod $metodo): string => $metodo->getName(),
        (new ReflectionClass(BuscaTitulares::class))->getMethods(),
    );
    sort($metodos);

    expect($metodos)->toBe(['buscar', 'encontrar']);
});

it('la descripción es una interfaz aparte, que no extiende al buscador', function () {
    $contrato = new ReflectionClass(DescribeComoSeBusca::class);

    expect($contrato->isInterface())->toBeTrue()
        ->and($contrato->getInterfaceNames())->toBe([])
        ->and(array_map(fn (ReflectionMethod $metodo): string => $metodo->getName(), $contrato->getMethods()))
        ->toBe(['comoSeBusca'])
        ->and((string) $contrato->getMethod('comoSeBusca')->getReturnType())->toBe('string');
});
```


### 1.2 Rojo (comprobado por el mensaje de error exacto)

```bash
cd ~/ai-worktrees/laravel-muni-shared-arcop
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-como-se-busca 1 --rojo '~/bin/carga-segura arcop-shared-rojo -- vendor/bin/pest --colors=never tests/Privacidad/Ciclo/DescribeComoSeBuscaTest.php'
# El rojo tiene que ser por la interfaz que falta y nada más. No basta con buscar "DescribeComoSeBusca":
# aparece en la ruta del test. Se exigen los dos mensajes exactos y el resumen 2 fallidos / 1 pasado:
bash $S/verificar.sh arcop-como-se-busca 1 '~/bin/carga-segura arcop-shared-rojo-motivo -- vendor/bin/pest --colors=never tests/Privacidad/Ciclo/DescribeComoSeBuscaTest.php > /tmp/claude-arcop-shared-rojo.txt 2>&1; grep -qF '"'"'Interface "Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca" not found'"'"' /tmp/claude-arcop-shared-rojo.txt && grep -qF '"'"'Class "Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca" does not exist'"'"' /tmp/claude-arcop-shared-rojo.txt && grep -qE "2 failed, 1 passed" /tmp/claude-arcop-shared-rojo.txt; rc=$?; cat /tmp/claude-arcop-shared-rojo.txt; rm -f /tmp/claude-arcop-shared-rojo.txt; exit $rc'
```

Se esperan 2 fallos (el primer test con `Interface "Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca" not found`
y el tercero con `Class "Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca" does not exist`) y 1 pase (el
contrato base, que protege la compatibilidad y pasa antes y después). Si el texto exacto de Pest/PHP difiere
(p. ej. otra versión de PHP), NO aflojar el grep a un nombre suelto: copiar el mensaje real de la salida,
que debe nombrar la interfaz como no encontrada, y anotarlo en el reporte.

### 1.3 Implementación mínima

`src/Privacidad/Contratos/DescribeComoSeBusca.php`:

```php
<?php

namespace Muni\Shared\Privacidad\Contratos;

/**
 * Lo que un buscador de titulares le dice al funcionario sobre cómo buscar.
 *
 * Es OPCIONAL y vive aparte de {@see BuscaTitulares} a propósito: agregar el
 * método a ese contrato haría que cada adoptante que ya lo implementa sin él
 * diera un error fatal al cargar su clase, o sea, el sistema entero caído por
 * un texto de ayuda. Un buscador que quiera explicar por qué datos busca
 * implementa las dos interfaces; el panel consulta esta con `instanceof` y, si
 * no está, muestra su propio texto por defecto.
 *
 * El texto se muestra bajo el selector de titular del formulario de recepción
 * ARCOP. Texto plano, corto y sin datos de ninguna persona: es igual para todos
 * los funcionarios del sistema.
 */
interface DescribeComoSeBusca
{
    /** Por qué datos busca este sistema al titular (p. ej. «Busca por RUT o por nombre.»). */
    public function comoSeBusca(): string;
}
```

En `src/Privacidad/Contratos/BuscaTitulares.php`, solo el docblock de la interfaz: agregar al final, antes de
` */`, este párrafo (sin tocar firmas):

```php
 *
 * Para decirle al funcionario por qué datos se busca, el buscador puede
 * implementar además {@see DescribeComoSeBusca}. No es parte de este contrato
 * para no romper a quien ya lo implementa.
```

### 1.4 Verde y verificación de la tarea

```bash
cd ~/ai-worktrees/laravel-muni-shared-arcop
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-como-se-busca 1 '~/bin/carga-segura arcop-shared-verde -- vendor/bin/pest tests/Privacidad/Ciclo/DescribeComoSeBuscaTest.php tests/Privacidad/Ciclo/BuscaTitularesTest.php'
bash $S/verificar.sh arcop-como-se-busca 1 '~/bin/carga-segura arcop-shared-stan8 -- vendor/bin/phpstan analyse --no-progress --memory-limit=1G --level=8 src/Privacidad/Contratos/DescribeComoSeBusca.php src/Privacidad/Contratos/BuscaTitulares.php'
bash $S/verificar.sh arcop-como-se-busca 1 'vendor/bin/pint --test src/Privacidad/Contratos/DescribeComoSeBusca.php src/Privacidad/Contratos/BuscaTitulares.php tests/Privacidad/Ciclo/DescribeComoSeBuscaTest.php'
```

**Plan B de Pint:** si `pint --test` falla (por ejemplo, porque el preset `laravel` pide importar
`ReflectionClass`/`ReflectionMethod`), el constructor PUEDE aplicar el formato que Pint propone, sin cambiar
nada más: `vendor/bin/pint --dirty` (solo lo modificado o nuevo de este worktree), y vuelve a correr las tres
verificaciones de arriba con `verificar.sh` (test, PHPStan y `pint --test`) antes de commitear.

Commit (los archivos nuevos se registran primero con `git add` explícito: `commit --only` no acepta rutas que
git todavía no sigue):

```bash
git add -- src/Privacidad/Contratos/DescribeComoSeBusca.php tests/Privacidad/Ciclo/DescribeComoSeBuscaTest.php
git -c core.fsmonitor= commit -m "contrato opcional DescribeComoSeBusca para el texto de ayuda del buscador de titulares

BuscaTitulares no declara comoSeBusca() y muni-ui lo llama: un adoptante que implementa el contrato
publicado recibe un 500 en el alta ARCOP. Agregarlo al contrato rompería a todos los consumidores, así que
va en una interfaz aparte que el panel consulta con instanceof." --only -- src/Privacidad/Contratos/DescribeComoSeBusca.php src/Privacidad/Contratos/BuscaTitulares.php tests/Privacidad/Ciclo/DescribeComoSeBuscaTest.php
```

## Tarea 2: documentación y CHANGELOG (1.27.0)

Archivos: `CHANGELOG.md`, `docs/privacidad/modulo.md`.

### 2.0 Rojo (antes de editar)

```bash
cd ~/ai-worktrees/laravel-muni-shared-arcop
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-como-se-busca 2 --rojo 'sed -n "/## \[Sin publicar\]/,/## \[1.26.0\]/p" CHANGELOG.md | grep -qF "DescribeComoSeBusca"'
bash $S/verificar.sh arcop-como-se-busca 2 --rojo 'grep -qF "DescribeComoSeBusca" docs/privacidad/modulo.md'
```

### 2.1 `CHANGELOG.md`

Bajo `## [Sin publicar]` (dejar el encabezado, agregar debajo):

```markdown
Se publicará como **1.27.0** (menor): sin migraciones ni configuración nueva.

### Añadido

- `Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca` con `comoSeBusca(): string`: interfaz OPCIONAL para
  que el buscador de titulares de un sistema diga por qué datos se busca (p. ej. «Busca por RUT o por nombre.»).
  `BuscaTitulares` no cambia: un buscador que no la implemente sigue siendo válido. `laravel-muni-ui` la usa para
  el texto de ayuda del selector de titular del alta ARCOP, que hasta ahora llamaba a un método que el contrato
  no declaraba (500 con un buscador que cumplía el contrato al pie de la letra).

### Qué hacer al subir

- Si el buscador de tu sistema ya define `comoSeBusca()` (lo exigía la interfaz original de muni-ui; hoy
  discapacidad y seguridad), agrégale `implements DescribeComoSeBusca`. El alias deprecado
  `Muni\Ui\Filament\Privacidad\Contratos\BuscaTitulares` es una interfaz vacía: implementarlo NO cuenta como
  declarar la ayuda. muni-ui 0.23.1 respeta todavía el método sin la interfaz, como transición; desde muni-ui
  0.24.0 el alta mostrará el texto por defecto si falta el `implements`.
```

### 2.2 `docs/privacidad/modulo.md`

Después del párrafo que termina en «un adoptante que ya lo implementaba no se rompe.» (línea ~44) y antes de
«Quien implemente el buscador tiene dos obligaciones…», agregar:

```markdown
Para que el formulario de recepción le diga al funcionario por qué datos se busca,
el buscador puede implementar además `DescribeComoSeBusca` (`comoSeBusca(): string`,
desde v1.27.0). Es opcional a propósito: va aparte de `BuscaTitulares` para que
agregarla no rompa a quien ya implementa el contrato. Sin ella, el panel muestra
un texto por defecto. Un buscador que ya tenía `comoSeBusca()` (lo exigía la
interfaz original de muni-ui) tiene que agregar el `implements`: el alias
deprecado de muni-ui no lo incluye, y desde muni-ui 0.24.0 el método solo no
basta.
```

### 2.3 Verificación (una por archivo) y commit

```bash
cd ~/ai-worktrees/laravel-muni-shared-arcop
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-como-se-busca 2 'sed -n "/## \[Sin publicar\]/,/## \[1.26.0\]/p" CHANGELOG.md > /tmp/claude-arcop-sinpub.txt; grep -qF "DescribeComoSeBusca" /tmp/claude-arcop-sinpub.txt && grep -qF "1.27.0" /tmp/claude-arcop-sinpub.txt && grep -qF "implements DescribeComoSeBusca" /tmp/claude-arcop-sinpub.txt && grep -qF "interfaz vacía" /tmp/claude-arcop-sinpub.txt; rc=$?; rm -f /tmp/claude-arcop-sinpub.txt; exit $rc'
bash $S/verificar.sh arcop-como-se-busca 2 'grep -qF "DescribeComoSeBusca" docs/privacidad/modulo.md && grep -qF "desde v1.27.0" docs/privacidad/modulo.md && grep -qF "alias" docs/privacidad/modulo.md'
git -c core.fsmonitor= commit -m "documenta DescribeComoSeBusca en el manual del módulo y en el CHANGELOG (1.27.0)" --only -- CHANGELOG.md docs/privacidad/modulo.md
```

## Verificación final

```bash
cd ~/ai-worktrees/laravel-muni-shared-arcop
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
B=0e6bbccde3a372fab1edde52c13cf3a17d2d7912
# Los escáneres existen y aceptan --base (verificado por el arquitecto; se repite por si cambiaron):
bash $S/verificar.sh arcop-como-se-busca final 'command -v red-team-fuzzer && red-team-fuzzer --help | grep -qF -- "--base" && command -v universal-pattern-detector && universal-pattern-detector --help | grep -qF -- "--base" && universal-pattern-detector --help | grep -qF -- "--with-semgrep"'
bash $S/verificar.sh arcop-como-se-busca final '~/bin/carga-segura arcop-shared-pest -- vendor/bin/pest'
bash $S/verificar.sh arcop-como-se-busca final '~/bin/carga-segura arcop-shared-mariadb -- composer test:mariadb'
bash $S/verificar.sh arcop-como-se-busca final '~/bin/carga-segura arcop-shared-stan -- vendor/bin/phpstan analyse --no-progress --memory-limit=1G'
bash $S/verificar.sh arcop-como-se-busca final '~/bin/carga-segura arcop-shared-stan8 -- vendor/bin/phpstan analyse --no-progress --memory-limit=1G --level=8 src/Privacidad/Contratos/DescribeComoSeBusca.php src/Privacidad/Contratos/BuscaTitulares.php'
bash $S/verificar.sh arcop-como-se-busca final 'vendor/bin/pint --test src/Privacidad/Contratos/DescribeComoSeBusca.php src/Privacidad/Contratos/BuscaTitulares.php tests/Privacidad/Ciclo/DescribeComoSeBuscaTest.php'
bash $S/verificar.sh arcop-como-se-busca final "~/bin/carga-segura arcop-shared-rtf -- red-team-fuzzer --base $B ."
bash $S/verificar.sh arcop-como-se-busca final "~/bin/carga-segura arcop-shared-upd -- universal-pattern-detector --with-semgrep --base $B ."
# Sin baseline nuevo ni ignoreErrors nuevos:
bash $S/verificar.sh arcop-como-se-busca final "test ! -e phpstan-baseline.neon && git diff --quiet $B -- phpstan.neon"
# El diff toca solo lo previsto:
bash $S/verificar.sh arcop-como-se-busca final "test \"\$(git diff --name-only $B..HEAD | sort | tr '\n' ' ')\" = 'CHANGELOG.md docs/privacidad/modulo.md src/Privacidad/Contratos/BuscaTitulares.php src/Privacidad/Contratos/DescribeComoSeBusca.php tests/Privacidad/Ciclo/DescribeComoSeBuscaTest.php '"
# Estado final igual al inicial (nada sin commitear ni archivos sueltos):
bash $S/verificar.sh arcop-como-se-busca final 'git status --short > .superpowers/minimax/arcop-como-se-busca/status-final.txt; diff .superpowers/minimax/arcop-como-se-busca/status-inicial.txt .superpowers/minimax/arcop-como-se-busca/status-final.txt'
```

Si `composer test:mariadb` no puede levantar Docker, NO se da por verde: se reporta con su salida (el README lo
exige antes de publicar la versión; la publica César). Si un escáner sale con 1 (hallazgo alto) sobre lo
tocado, se corrige; si el hallazgo es de un archivo que este plan no toca, se reporta sin tocarlo.

## Fuera de alcance

- Push, PR, tag `v1.27.0`, rama `release/1.27.0` y merge: los hace César (`CLAUDE.md`, «Cómo se publica»
  punto 3 y «Qué NO hacer aquí»).
- Mover el texto por defecto o la decisión del `instanceof` a este paquete: vive en el panel (muni-ui).
- Agregar `comoSeBusca()` a `BuscaTitulares` o cualquier cambio de firma en contratos existentes.
- Tocar `laravel-muni-ui` (plan hermano), `hefesto-scaffold`/scaffold municipal (lo hace la sesión dev-66) o
  cualquier sistema adoptante.
- Corregir la cifra «11 sistemas» de la línea 3 del `CHANGELOG.md` (el `CLAUDE.md` lista 12 consumidores): es
  texto ajeno a esta tarea; se anota para César.
- Subir el nivel de PHPStan del repo o tocar su `ignoreErrors`.
- `~/.claude` y el arnés de la skill.

## Respuesta a la crítica

Crítica: `critica-plan.md` (claude-opus-5-5, 2026-11-29 18:39). Las 9 objeciones se aceptan.

1. **Commit de archivos nuevos.** Aceptada: `git add -- <rutas nuevas>` explícito antes del `commit --only`
   de la Tarea 1 (la Tarea 2 solo modifica archivos ya seguidos).
2. **Motivo del rojo.** Aceptada: 1.2 exige los dos mensajes exactos (`Interface "…DescribeComoSeBusca" not
   found` y `Class "…DescribeComoSeBusca" does not exist`) y el resumen `2 failed, 1 passed`, no el nombre.
3. **Verificación de documentación.** Aceptada: una verificación por archivo, cada una con sus propios `grep -q`
   encadenados con `&&`, y un rojo previo (2.0) por archivo.
4. **CHANGELOG veraz.** Aceptada: se quitó «nada que hacer al subir»; la sección «Qué hacer al subir» y el
   manual dicen que el alias deprecado de muni-ui es una interfaz vacía, que los buscadores con
   `comoSeBusca()` deben agregar `implements DescribeComoSeBusca`, y que muni-ui 0.23.1 los respeta como
   transición hasta 0.24.0 (decisión ya aplicada en el plan hermano). Verificado: el diff de `1e8d45d` agrega
   `public function comoSeBusca(): string;` a la interfaz original.
5. **Estilo de commits.** Aceptada: se quitó la cita a un «§5» (el `CLAUDE.md` de `origin/develop` no la
   tiene; el arquitecto había leído por error el `CLAUDE.md` del checkout principal, que es otro archivo).
   Mensajes en el estilo del historial: frases en español sin prefijo.
6. **Fuente de «push y tag los hace César».** Aceptada: `CLAUDE.md`, «Cómo se publica» punto 3 y «Qué NO
   hacer aquí». (El README de `origin/develop` también lo dice, en la línea 382, no en la 297.)
7. **Escáneres.** Aceptada: corrí `command -v` y `--help`; ambos están en `/usr/local/bin` y aceptan
   `--base BASE` (opciones reales en el Diagnóstico). La verificación final lo vuelve a comprobar antes de usarlos.
8. **Plan B de Pint.** Aceptada: si `pint --test` falla, `vendor/bin/pint --dirty` y se repiten test, PHPStan y
   Pint antes de commitear. La verificación final de Pint queda acotada a los archivos tocados.
9. **Número de consumidores.** Aceptada: el plan cita los 12 del `CLAUDE.md`; la cifra 11 del CHANGELOG queda
   fuera de alcance y anotada.

> Crítica del plan (29-nov): claude (claude-opus-5-5) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
