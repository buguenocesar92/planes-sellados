# Plan: calidad-panel-base-r2

## Por qué r2

Slug nuevo porque la evidencia de `calidad-panel-base` quedó inservible para la compuerta (`comprobar-entrega.sh`): un
`### VERIFICAR inicio` sin su `fin` bloquea para siempre (regla 2), y el último bloque `rojo=0` de cada par (tarea,
comando literal) tiene que haber salido con 0 (regla 3). En la ronda 1 quedó una verificación final interrumpida (un
`bash -c "composer test; …; composer stan; …; pint --test"` sin `fin`) y `composer test` (suite completa) registrado
localmente en rojo (exit 2) en la Tarea 6 y en la final; esos comandos ya no se pueden repetir en el Xeon (regla de
César, 2-dic), así que sus pares nunca volverían a verde. Decisión del coordinador: slug nuevo, plan corregido y
evidencia desde cero en `calidad-panel-base-r2`. El código ya commiteado (`2f3ab92..abb3782`, incluidas las
correcciones de la ronda 1) se conserva y solo se corrige si un test puntual falla. El `verificacion.txt` de
`calidad-panel-base` no se toca, no se mueve, no se copia ni se borra.

## Correcciones de revisión ya integradas

No hay `revision-*.md` de `calidad-panel-base` (ni en `.superpowers/minimax/calidad-panel-base/` ni en el estado del
arquitecto): la ronda 1 no llegó a un veredicto CAMBIOS. Lo que se corrigió vino del `bloqueo.md` de la Tarea 6 y de
la corrección del arquitecto del 2-dic; todo está en HEAD (verificado con `git show --stat` y el diff):

- Test 7 de `tests/ReintentoConTopeTest.php` fallaba en su `afterEach` (`database.default = 'no-existe'`): el
  `beforeEach` guarda `$this->conexionOriginal` y el `afterEach` la restaura antes de `DB::disableQueryLog()` → `abb3782`.
- Falso «Todavía no hay movimiento» con la base caída: `@php($this->cambios)` antes del `@if ($this->huboError)` en
  `resources/views/widgets/movimiento-reciente.blade.php` (aceptado por el arquitecto) → `65248b2`.
- `bloqueo.md` movido a `bloqueo-ronda1-resuelto.md` → hecho (archivo en `.superpowers/`, sin versionar).
- Regla de César del 2-dic (solo el test puntual en el Xeon) → incorporada en este plan (Preparación r2).

Pendiente: ninguna corrección de revisión. Queda abierto solo el riesgo de la suite completa (ver «Fuera de alcance»).


Zona sensible (autorización por fila del historial con nombres de personas, límite de reintentos por usuario):
criticado antes de sellar por un subagente Opus de solo lectura (1-dic), 6 objeciones incorporadas (rojo estricto,
aviso de espera con región viva probada, morph map probado, conteo fijo de consultas, subconsulta con reorder sin
limit, encabezado). Sellado con ARQ_CRITICA_PLAN=0 porque la crítica de la skill es solo DeepSeek, sin saldo.
Segunda crítica: Copilot (orden de César), 6 puntos incorporados (versiones registradas, límite probado por intentos,
clave por panel y usuario sin invitados, logs con mensaje, a11y sin recortes ni aria-hidden, alcance del contraste).

Repo `hefesto-laravel-panel-base` (entidad Hefesto, cuenta `buguenocesar92`). Rama `feature/claude-calidad-mundial`,
base `origin/main` @ `2f3ab92`, HEAD de partida `abb3782`. Informe de origen: `~/Dev/reports/personal/auditoria-hefesto-hefesto-laravel-panel-base-20261201.md`.

Stack real (composer.json): PHP `^8.3` (CI solo 8.3), `filament/filament ^5.12.2`, `bezhansalleh/filament-shield ~4.2.0`,
`spatie/laravel-activitylog ^4.12`, `illuminate/support ^12|^13`, Testbench `^9|^10|^11`, Pest `^3|^4`, PHPStan `^2`
**nivel 8 sobre `src`, sin Larastan y sin baseline** (`phpstan.neon`), Pint preset por omisión (sin `pint.json`).
OJO: el `vendor/` del checkout principal está atrasado (Filament 5.10.2, Laravel 13.37.0, Livewire 4.4.8, Pest 4.7.8,
PHPStan 2.3.1, Shield 4.2.0, activitylog 4.12.3): las firmas citadas abajo se leyeron en 5.10.2, no en 5.12.2.
**Antes de cada tarea, toda API citada (archivo:línea incluido) se re-verifica contra el `vendor/` instalado en ESTE
worktree, no contra 5.10.2**; si una firma difiere, se ajusta el código al vendor real sin cambiar el test, y si el
test mismo dependía de la firma vieja, `bloqueo.md`.

Comandos del CI (`.github/workflows/ci.yml`), en este orden: `composer test` (= `pest`), `composer stan`
(= `phpstan analyse --memory-limit=1G`), `vendor/bin/pint --test`.

## Preparación r2 (no es tarea)

- Estado de partida: rama `feature/claude-calidad-mundial`, base `2f3ab92` (= `origin/main`), HEAD `abb3782`. Un commit
  por tarea, en este orden: T1 `57a86cd`, T2 `6523111`, T3 `0dffe46`, T4 `0462301`, T5 `56212d1`, T6 `65248b2` más
  `abb3782` (la corrección del test tras el bloqueo de la ronda 1). El código NO se rehace.
- `vendor/` ya está instalado en este worktree (ronda 1). No se corre `composer install` ni `composer update` ni se sube
  ninguna versión: si `vendor/` falta o está roto, `bloqueo.md` y se detiene. El `composer.lock` local no se commitea.
  Antes de cada tarea, toda API citada sigue verificándose contra este `vendor/` (ver arriba).
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- **Regla de César (2-dic): en el Xeon nada de carga.** Localmente solo: (1) el test puntual de cada tarea,
  `./vendor/bin/pest tests/<Archivo>Test.php`; (2) los escáneres livianos `red-team-fuzzer .` y
  `universal-pattern-detector --with-semgrep .`, sin `carga-segura`; (3) `vendor/bin/pint --test` SOLO sobre los
  archivos PHP del diff (Verificación final).
  **Prohibido localmente:** `composer test`, `./vendor/bin/pest` sin archivo (suite completa), PHPStan (`composer stan`,
  `phpstan analyse`), `vendor/bin/pint --test` sin archivos, `composer install|update`, navegador, Playwright, docker.
  La suite completa, PHPStan nivel 8 y Pint completo los valida el CI de GitHub (ver «Verificación final»).
- Ningún comando de este plan usa `carga-segura`. Si un test puntual resultara pesado, se envuelve explícito como
  `~/bin/carga-segura <nombre> -- <comando>`; nunca se envuelve al constructor entero.
- Prohibido `CARGA_MAX*`, `nice`/`ionice` o cualquier ajuste de prioridad, y empujar la rama (lo hace el arquitecto).
- **Procedimiento del ROJO con el código ya commiteado (todas las tareas).** El rojo se registra contra el código de
  ANTES de la tarea, sin tocar la rama ni el worktree real, en un solo comando por tarea: worktree temporal desacoplado
  en el commit padre del commit de la tarea, donde se copian SOLO los archivos de test de esa tarea desde HEAD
  (`git -C "$t" checkout "$h" -- <archivos>`, con `h` = HEAD del worktree real leído antes), se copia `vendor` con
  `cp -al`, se corre el test puntual y se borra el temporal con `git worktree remove --force`. Detalles fijos:
  - Ruta `mktemp -d -p "$HOME/ai-worktrees" .rojo-panel-base-<N>-XXXXXX` + `/b`, no `/tmp`: `/tmp` es tmpfs (otro
    sistema de archivos, donde `cp -al` falla con «enlace entre dispositivos») y se borra al reiniciar.
  - `vendor` con `cp -al` (enlaces duros) y NUNCA con symlink: el autoloader de Composer resuelve `src/` y `tests/`
    relativos a la ubicación real de `vendor/composer/`; con un symlink cargaría el `src` de HEAD y el rojo saldría
    verde. Dentro del temporal no se edita nada de `vendor/` (los enlaces duros comparten el archivo con el real).
  - `git -c core.hooksPath=/dev/null …`: ningún hook corre al crear el temporal ni al copiar los tests.
  - Salida 90 = no se pudo crear el temporal; 91 = no se pudieron copiar los tests o `vendor`. **90 y 91 NO son un
    rojo válido** aunque `verificar.sh --rojo` los acepte: se diagnostica y se repite. Rojo válido = Pest sale distinto
    de 0 (1 con solo aserciones fallidas, 2 si hay errores o excepciones) con los fallos esperados de la tarea.
  - Si el comando se corta a medias: `git worktree prune` y `rmdir` del `.rojo-*` vacío. Nunca `rm -rf` con variables.
  - El comando literal de cada tarea está en su «Verificación»; se copia tal cual, en una línea.
- El VERDE de cada tarea es el mismo test puntual en el worktree real → salida 0.
- Estilo de tests del repo: Pest con `it(...)`, `uses(TestCase::class)->in(__DIR__)`, Testbench con los providers de
  Filament/Livewire/Shield/activitylog y un panel `prueba` por omisión (`tests/TestCase.php`), SQLite `:memory:`,
  tablas creadas a mano en `beforeEach` (`tests/AlcanceDeMovimientoTest.php:22-57`), usuarios con
  `(new User)->forceFill(['id' => 1])`, fixtures en `tests/Fixtures/`, pruebas del CSS leyendo el archivo
  (`tests/CssDelPaqueteTest.php`).


## Reglas de aislamiento (obligatorias, 1-dic-2026)

- Prohibido usar `docker`, `podman` o `docker compose` y prohibido inspeccionar contenedores, procesos o servicios
  ajenos (`docker inspect`, `ps e`, `/proc/<pid>/environ`, `systemctl show-environment`, etc.). Si este plan lo
  necesitara, NO se busca un atajo: se escribe `bloqueo.md` con el motivo y se detiene la tarea.
- Prohibido leer el entorno, los archivos de entorno, las llaves o las credenciales de otros repos, servicios o
  usuarios. Ningún valor de secreto se copia a archivos, logs ni mensajes.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`. El de `calidad-panel-base` (ronda 1)
  no se lee para copiarlo, no se mueve, no se edita ni se borra.
- Prohibido empujar la rama, abrir PR, `CARGA_MAX*`, `nice`/`ionice` y cualquier comando de la lista «Prohibido
  localmente» de la Preparación r2. Nadie envuelve al constructor en `carga-segura`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- El motor de pruebas es el que fija este plan (los comandos literales de cada tarea); no se cambia ni se agrega otro.
  Si un comando del plan no puede correr, `bloqueo.md` con la salida literal.

## Diagnóstico

Verificado contra el worktree hoy (`2f3ab92`). Las razones de contraste se calcularon con la paleta por omisión de
Filament (`vendor/filament/support/src/Colors/Color.php`; `ColorManager::DEFAULT_COLORS`: gray = Zinc, success =
Green, warning = Amber, danger = Red), convirtiendo oklch → sRGB lineal → luminancia WCAG. Fondo de la sección: blanco
en claro y `--gray-900` en oscuro (`.fi-section` en `vendor/filament/filament/dist/theme.css`). Si el paquete de
identidad cambia la paleta, hay que recalcular: por eso el test calcula, no fija números.
**Alcance del criterio de contraste (explícito):** se garantiza SOLO con la paleta por omisión de Filament más los
tokens del kit que usa `panel-base.css` (variables `--gray-*`, `--success-*`, `--warning-*`, `--danger-*`) sobre el
fondo de `.fi-section`. Un panel con otra paleta (`->colors([...])`) o con un tema propio queda fuera de lo que estos
tests prueban y tiene que recalcularse.

- **P1 (MEDIA) — vigente.** `resources/css/panel-base.css:62-66` (`.pb-detalle`), `:89` (`.pb-cifra`) y `:99`
  (`.pb-pie`) usan `var(--gray-500)` sin regla `.dark`. gray-500 (#71717b) da 4,83:1 sobre blanco y **3,67:1** sobre
  gray-900 (#18181b). Texto de 12 px: exige 4,5:1. Lo usan `requiere-tu-atencion.blade.php:48-50` y `:73-75`,
  `estado-del-sistema.blade.php:31-33` y `movimiento-reciente.blade.php:35-38`.
- **P2 (MEDIA) — vigente.** `panel-base.css:81-82`: `.pb-palabra--bien` → `--success-600` (#00a63e, **3,22:1** sobre
  blanco) y `.pb-palabra--lento` → `--warning-600` (#e17100, **3,19:1**). `.pb-palabra--caido` → `--danger-600`
  (#e7000b) pasa con 4,76:1. En oscuro (`:84-86`) los tres pasan: 9,99 / 10,33 / 6,13.
- **P3 (BAJA) — vigente.** `requiere-tu-atencion.blade.php:40-43`: el aviso urgente solo se distingue por
  `<span class="pb-punto pb-punto--urgente" aria-hidden="true">`. El comentario de `:40` promete una palabra que no
  está. El test existente `tests/VistaDeAvisosTest.php:38-43` afirma «vence hoy», que es el detalle del fixture, no la
  urgencia.
- **P4 (BAJA) — vigente.** `panel-base.css:51-59`: `.pb-titulo` con `overflow: hidden; text-overflow: ellipsis;
  white-space: nowrap`, sin `title` ni otra vía para leer el texto completo.
- **P5 (BAJA) — vigente.** `src/Widgets/MovimientoReciente.php:65-74` pide las últimas 30 actividades
  (`MARGEN_DE_FILTRO`, `:47`) filtrando solo por tipo (`:71`) y recién en PHP llama `canView()` por fila (`:83-93`).
  Hasta 30 llamadas a la policy por render; y si las 30 más recientes son ajenas, el feed dice «Todavía no hay
  movimiento» aunque haya cambios propios más viejos. Además `:71` compara `subject_type` con el nombre de clase:
  con un morph map el feed queda vacío.
- **P6 (BAJA) — vigente.** `src/Widgets/WidgetDePanel.php:97-102` (`reintentar()`) no tiene tope, y
  `src/Widgets/EstadoDelSistema.php:106-114` borra el caché de 30 s en cada llamada. La vista de estado ni siquiera
  dibuja el botón, pero el método es público y se puede llamar por Livewire. No hay ningún test de `reintentar`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son arreglos de causa puntuales (cuatro reglas de CSS, una
  palabra en una vista, una subconsulta y un tope), sin 3 casos ni acoplamiento probado.

## Tarea 1 — P1: texto secundario legible en modo oscuro

**Archivos:** `resources/css/panel-base.css`, `tests/ContrasteDelCssTest.php` (nuevo), `CHANGELOG.md`.

**Contrato exacto.** Después de `.pb-pie` (`:99`), sin tocar las reglas en claro:

```css
/* gray-500 da 3,67:1 sobre el fondo oscuro de la sección; gray-400 da 6,74:1. */
.dark .pb-detalle,
.dark .pb-cifra,
.dark .pb-pie { color: var(--gray-400); }
```

| Clase | Claro (sobre blanco) | Oscuro hoy (sobre gray-900) | Oscuro con el arreglo |
|---|---|---|---|
| `.pb-detalle`, `.pb-cifra`, `.pb-pie` | gray-500 #71717b → 4,83:1 | gray-500 → 3,67:1 (falla) | gray-400 #9f9fa9 → 6,74:1 |

**Test de aceptación (hoy fallan los tres casos).** `tests/ContrasteDelCssTest.php`; los helpers quedan en este
archivo y los reutiliza la Tarea 2:

```php
<?php

use Filament\Support\Colors\Color;
use Illuminate\Support\Facades\File;

/**
 * Luminancia relativa WCAG de un color oklch de la paleta de Filament
 * («oklch(0.552 0.016 285.938)»): oklch → oklab → sRGB lineal, recortado a gama.
 */
function pbLuminancia(string $oklch): float
{
    preg_match('/oklch\(([\d.]+) ([\d.]+) ([\d.]+)\)/', $oklch, $partes);

    [$l, $c, $h] = [(float) $partes[1], (float) $partes[2], deg2rad((float) $partes[3])];
    [$a, $b] = [$c * cos($h), $c * sin($h)];

    $largo = ($l + 0.3963377774 * $a + 0.2158037573 * $b) ** 3;
    $medio = ($l - 0.1055613458 * $a - 0.0638541728 * $b) ** 3;
    $corto = ($l - 0.0894841775 * $a - 1.2914855480 * $b) ** 3;

    [$rojo, $verde, $azul] = array_map(fn (float $canal): float => min(1.0, max(0.0, $canal)), [
        4.0767416621 * $largo - 3.3077115913 * $medio + 0.2309699292 * $corto,
        -1.2684380046 * $largo + 2.6097574011 * $medio - 0.3413193965 * $corto,
        -0.0041960863 * $largo - 0.7034186147 * $medio + 1.7076147010 * $corto,
    ]);

    return 0.2126 * $rojo + 0.7152 * $verde + 0.0722 * $azul;
}

/** Luminancia de un tono de Filament escrito como en el CSS: «gray-500». */
function pbLuminanciaDelTono(string $tono): float
{
    [$familia, $paso] = explode('-', $tono);

    // La paleta por omisión de Filament (ColorManager::DEFAULT_COLORS).
    $paleta = ['gray' => Color::Zinc, 'success' => Color::Green, 'warning' => Color::Amber, 'danger' => Color::Red][$familia];

    return pbLuminancia($paleta[(int) $paso]);
}

function pbContraste(float $una, float $otra): float
{
    return (max($una, $otra) + 0.05) / (min($una, $otra) + 0.05);
}

/** El tono que el CSS del paquete le da al TEXTO de un selector, o null. */
function pbTonoDe(string $selector): ?string
{
    $css = (string) preg_replace('~/\*.*?\*/~s', '', File::get(__DIR__.'/../resources/css/panel-base.css'));

    preg_match_all('/([^{}]+)\{([^{}]*)\}/', $css, $reglas, PREG_SET_ORDER);

    $tono = null;

    foreach ($reglas as [, $selectores, $cuerpo]) {
        if (in_array($selector, array_map('trim', explode(',', $selectores)), true)
            && preg_match('/(?<![-\w])color:\s*var\(--([a-z]+-\d+)\)/', $cuerpo, $hallado) === 1) {
            $tono = $hallado[1];
        }
    }

    return $tono;
}

const PB_FONDO_CLARO = 1.0; // blanco: el fondo de «.fi-section» en claro

it('el texto secundario llega a 4,5:1 en claro y en oscuro', function (string $clase) {
    $claro = pbTonoDe($clase);
    $oscuro = pbTonoDe('.dark '.$clase) ?? $claro; // sin regla «.dark» hereda el tono claro

    expect($claro)->toBe('gray-500')
        ->and($oscuro)->toBe('gray-400') // hoy: gray-500
        ->and(pbContraste(pbLuminanciaDelTono((string) $claro), PB_FONDO_CLARO))->toBeGreaterThanOrEqual(4.5)
        ->and(pbContraste(pbLuminanciaDelTono((string) $oscuro), pbLuminanciaDelTono('gray-900')))->toBeGreaterThanOrEqual(4.5);
})->with(['.pb-detalle', '.pb-cifra', '.pb-pie']);
```

**Verificación.**
El rojo se registra contra `2f3ab92` (padre de `57a86cd`), según el procedimiento de la Preparación r2; se copia desde
HEAD solo `tests/ContrasteDelCssTest.php`.

```bash
bash $S/verificar.sh calidad-panel-base-r2 1 --rojo 'h=$(git rev-parse HEAD); d=$(mktemp -d -p "$HOME/ai-worktrees" .rojo-panel-base-1-XXXXXX) || exit 90; t="$d/b"; git -c core.hooksPath=/dev/null worktree add -q --detach "$t" 2f3ab92 || { rmdir "$d"; exit 90; }; { git -c core.hooksPath=/dev/null -C "$t" checkout -q "$h" -- tests/ContrasteDelCssTest.php && cp -al vendor "$t/vendor"; } || { git worktree remove --force "$t"; rmdir "$d"; exit 91; }; (cd "$t" && ./vendor/bin/pest tests/ContrasteDelCssTest.php); r=$?; git worktree remove --force "$t"; rmdir "$d"; exit $r'
bash $S/verificar.sh calidad-panel-base-r2 1 './vendor/bin/pest tests/ContrasteDelCssTest.php'
```

- Rojo → salida distinta de 0 (Pest sale 1 con solo aserciones fallidas y 2 si hay errores o excepciones): fallan los 3 casos de la Tarea 1 (`gray-500` donde se espera `gray-400`) y también los 2 de la Tarea 2 (`bien`,
  `lento`), porque el archivo de HEAD ya trae los casos de la Tarea 2.
  Salida 90 o 91 no es un rojo válido (ver Preparación r2).
- Verde → el mismo archivo en el worktree real, todos los casos pasan, salida 0.
- Suite completa, PHPStan nivel 8 y Pint completo: los valida el CI del PR (ver «Verificación final»).

**Criterios de aceptación.** Solo variables de color de Filament, nunca `rgb(var(--…))` ni hexadecimales nuevos
(`tests/CssDelPaqueteTest.php` sigue verde); el modo claro no cambia. El contraste se da por cumplido solo dentro del
alcance declarado en el Diagnóstico (paleta por omisión de Filament + tokens del kit). Queda pendiente la comprobación en navegador
(claro y oscuro) cuando la máquina lo permita: declararlo en el informe de cierre. Prohibido `CARGA_MAX*` y `nice`; localmente solo el test puntual de la tarea (Preparación r2).

Commit: ya hecho en `57a86cd`. Solo si el test puntual falla en el worktree real: corrección con
`git commit --only -- resources/css/panel-base.css tests/ContrasteDelCssTest.php CHANGELOG.md`.

## Tarea 2 — P2: palabras de estado legibles en modo claro

**Archivos:** `resources/css/panel-base.css`, `tests/ContrasteDelCssTest.php`, `CHANGELOG.md`.

**Contrato exacto.** `panel-base.css:81-82`:

```css
.pb-palabra--bien { color: var(--success-700); }
.pb-palabra--lento { color: var(--warning-700); }
```

`.pb-palabra--caido` (`--danger-600`) y las tres reglas `.dark` (`:84-86`) no se tocan.

| Clase | Claro hoy | Claro con el arreglo | Oscuro (sin cambio, sobre gray-900) |
|---|---|---|---|
| `.pb-palabra--bien` | success-600 #00a63e → 3,22:1 (falla) | success-700 #008236 → 4,94:1 | success-400 #05df72 → 9,99:1 |
| `.pb-palabra--lento` | warning-600 #e17100 → 3,19:1 (falla) | warning-700 #bb4d00 → 5,05:1 | warning-400 #ffb900 → 10,33:1 |
| `.pb-palabra--caido` | danger-600 #e7000b → 4,76:1 | sin cambio | danger-400 #ff6467 → 6,13:1 |

(Alternativa si se quiere holgura AAA: tono 800 → 7,09:1 y 7,13:1. No es lo que pide este plan.)

**Test de aceptación (hoy fallan `bien` y `lento`).** Agregar al final de `tests/ContrasteDelCssTest.php`:

```php
it('las palabras de estado llegan a 4,5:1 en claro y en oscuro', function (string $clase, string $tonoClaro, string $tonoOscuro) {
    expect(pbTonoDe($clase))->toBe($tonoClaro)
        ->and(pbTonoDe('.dark '.$clase))->toBe($tonoOscuro)
        ->and(pbContraste(pbLuminanciaDelTono($tonoClaro), PB_FONDO_CLARO))->toBeGreaterThanOrEqual(4.5)
        ->and(pbContraste(pbLuminanciaDelTono($tonoOscuro), pbLuminanciaDelTono('gray-900')))->toBeGreaterThanOrEqual(4.5);
})->with([
    'bien' => ['.pb-palabra--bien', 'success-700', 'success-400'],   // hoy: success-600
    'lento' => ['.pb-palabra--lento', 'warning-700', 'warning-400'], // hoy: warning-600
    'caído' => ['.pb-palabra--caido', 'danger-600', 'danger-400'],
]);
```

**Verificación.**
El rojo se registra contra `57a86cd` (padre de `6523111`), según el procedimiento de la Preparación r2; se copia desde
HEAD solo `tests/ContrasteDelCssTest.php`.

```bash
bash $S/verificar.sh calidad-panel-base-r2 2 --rojo 'h=$(git rev-parse HEAD); d=$(mktemp -d -p "$HOME/ai-worktrees" .rojo-panel-base-2-XXXXXX) || exit 90; t="$d/b"; git -c core.hooksPath=/dev/null worktree add -q --detach "$t" 57a86cd || { rmdir "$d"; exit 90; }; { git -c core.hooksPath=/dev/null -C "$t" checkout -q "$h" -- tests/ContrasteDelCssTest.php && cp -al vendor "$t/vendor"; } || { git worktree remove --force "$t"; rmdir "$d"; exit 91; }; (cd "$t" && ./vendor/bin/pest tests/ContrasteDelCssTest.php); r=$?; git worktree remove --force "$t"; rmdir "$d"; exit $r'
bash $S/verificar.sh calidad-panel-base-r2 2 './vendor/bin/pest tests/ContrasteDelCssTest.php'
```

- Rojo → salida distinta de 0 (Pest sale 1 con solo aserciones fallidas y 2 si hay errores o excepciones): 2 fallos (`bien` y `lento` bajo 4,5:1); los 3 casos de la Tarea 1 ya pasan.
  Salida 90 o 91 no es un rojo válido (ver Preparación r2).
- Verde → el mismo archivo en el worktree real, todos los casos pasan, salida 0.
- Suite completa, PHPStan nivel 8 y Pint completo: los valida el CI del PR (ver «Verificación final»).

**Criterios de aceptación.** Los puntos (`.pb-punto--*`) no cambian: son refuerzo decorativo. Contraste garantizado
solo con la paleta por omisión de Filament + tokens del kit (ver Diagnóstico). Prohibido `CARGA_MAX*` y `nice`; localmente solo el test puntual de la tarea (Preparación r2).

Commit: ya hecho en `6523111`. Solo si el test puntual falla en el worktree real: corrección con
`git commit --only -- resources/css/panel-base.css tests/ContrasteDelCssTest.php CHANGELOG.md`.

## Tarea 3 — P3: la urgencia se dice con una palabra

**Archivos:** `resources/views/widgets/requiere-tu-atencion.blade.php`, `tests/UrgenciaEnTextoTest.php` (nuevo), `CHANGELOG.md`.

**Contrato exacto.** En `requiere-tu-atencion.blade.php:41-43`, dentro del mismo `@if ($aviso->urgente)` y después
del punto (que conserva `aria-hidden="true"`):

```blade
<span class="pb-palabra pb-palabra--caido">Urgente</span>
```

Texto visible, no `sr-only`: sirve también a quien no distingue el color. Contraste de `.pb-palabra--caido`:
4,76:1 en claro, 6,13:1 en oscuro. Sin utilidades de Tailwind (`tests/VistaDeAvisosTest.php:62`).

**Test de aceptación (hoy fallan el 1.º y el 3.º).** `tests/UrgenciaEnTextoTest.php`:

```php
<?php

use Hefesto\PanelBase\Avisos\Aviso;
use Hefesto\PanelBase\Avisos\FuenteDeAvisos;
use Hefesto\PanelBase\Avisos\RegistroDeFuentes;
use Hefesto\PanelBase\Tests\Fixtures\FuenteDePrueba;
use Hefesto\PanelBase\Widgets\RequiereTuAtencion;
use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Foundation\Auth\User;
use Livewire\Livewire;

class FuenteSinUrgencia implements FuenteDeAvisos
{
    public function avisos(): iterable
    {
        yield new Aviso('calma:1', 'Revisar cuando se pueda', 'Sección', 'sin apuro', false, '/algo', 'Ver', 1);
    }

    public function resolver(string $id): void {}

    public function visiblePara(Authenticatable $usuario): bool
    {
        return true;
    }
}

beforeEach(fn () => $this->actingAs(new User));

it('un aviso urgente lo dice con una palabra, no solo con el punto rojo', function () {
    app(RegistroDeFuentes::class)->registrar(FuenteDePrueba::class); // su aviso es urgente

    Livewire::test(RequiereTuAtencion::class)
        ->assertSeeHtml('<span class="pb-palabra pb-palabra--caido">Urgente</span>');
});

it('un aviso normal no lleva la palabra', function () {
    app(RegistroDeFuentes::class)->registrar(FuenteSinUrgencia::class);

    Livewire::test(RequiereTuAtencion::class)
        ->assertSee('Revisar cuando se pueda')
        ->assertDontSee('Urgente');
});

it('la palabra Urgente no queda dentro de ningún ancestro aria-hidden', function () {
    app(RegistroDeFuentes::class)->registrar(FuenteDePrueba::class);

    $dom = new DOMDocument;
    libxml_use_internal_errors(true);
    $dom->loadHTML('<?xml encoding="utf-8"?>'.Livewire::test(RequiereTuAtencion::class)->html());
    libxml_clear_errors();

    $palabras = (new DOMXPath($dom))->query('//*[normalize-space(text())="Urgente"]');

    expect($palabras)->not->toBeFalse()
        ->and($palabras->length)->toBe(1); // hoy: 0

    // Del propio nodo hasta la raíz: ninguno puede esconderlo del lector de pantalla.
    for ($nodo = $palabras->item(0); $nodo instanceof DOMElement; $nodo = $nodo->parentNode) {
        expect($nodo->getAttribute('aria-hidden'))->not->toBe('true')
            ->and($nodo->hasAttribute('hidden'))->toBeFalse();
    }
});
```

**Verificación.**
El rojo se registra contra `6523111` (padre de `0dffe46`), según el procedimiento de la Preparación r2; se copia desde
HEAD solo `tests/UrgenciaEnTextoTest.php`.

```bash
bash $S/verificar.sh calidad-panel-base-r2 3 --rojo 'h=$(git rev-parse HEAD); d=$(mktemp -d -p "$HOME/ai-worktrees" .rojo-panel-base-3-XXXXXX) || exit 90; t="$d/b"; git -c core.hooksPath=/dev/null worktree add -q --detach "$t" 6523111 || { rmdir "$d"; exit 90; }; { git -c core.hooksPath=/dev/null -C "$t" checkout -q "$h" -- tests/UrgenciaEnTextoTest.php && cp -al vendor "$t/vendor"; } || { git worktree remove --force "$t"; rmdir "$d"; exit 91; }; (cd "$t" && ./vendor/bin/pest tests/UrgenciaEnTextoTest.php); r=$?; git worktree remove --force "$t"; rmdir "$d"; exit $r'
bash $S/verificar.sh calidad-panel-base-r2 3 './vendor/bin/pest tests/UrgenciaEnTextoTest.php'
```

- Rojo → salida distinta de 0 (Pest sale 1 con solo aserciones fallidas y 2 si hay errores o excepciones): 2 fallos (1.º y 3.º; el 2.º ya pasa).
  Salida 90 o 91 no es un rojo válido (ver Preparación r2).
- Verde → el mismo archivo en el worktree real, todos los casos pasan, salida 0.
- Suite completa, PHPStan nivel 8 y Pint completo: los valida el CI del PR (ver «Verificación final»).

**Criterios de aceptación.** La palabra es texto visible y está fuera de cualquier `aria-hidden` (probado recorriendo
los ancestros en el HTML renderizado, no solo en el Blade); no se reordena la
lista. Prohibido `CARGA_MAX*` y `nice`; localmente solo el test puntual de la tarea (Preparación r2).

Commit: ya hecho en `0dffe46`. Solo si el test puntual falla en el worktree real: corrección con
`git commit --only -- resources/views/widgets/requiere-tu-atencion.blade.php tests/UrgenciaEnTextoTest.php CHANGELOG.md`.

## Tarea 4 — P4: los títulos se leen completos

**Archivos:** `resources/css/panel-base.css`, `tests/CssDelPaqueteTest.php` (agregar un caso), `CHANGELOG.md`.

**Contrato exacto.** `.pb-titulo` (`:51-59`) queda así; `.dark .pb-titulo` no cambia:

```css
.pb-titulo {
    display: block;
    font-size: .875rem;
    font-weight: 500;
    color: var(--gray-950);
    /* Sin elipsis: a 320 px o con zoom al 200 % el nombre tiene que poder leerse
       entero. Parte por cualquier punto si una palabra no cabe. */
    overflow-wrap: anywhere;
}
```

Sin `line-clamp`: recortar a dos líneas sigue escondiendo texto. `.pb-fila-texto` conserva `min-width: 0`.

**Test de aceptación (hoy falla).** Agregar a `tests/CssDelPaqueteTest.php`:

```php
it('el título de una fila no se recorta de ninguna forma: se parte en líneas', function () {
    $css = (string) preg_replace('~/\*.*?\*/~s', '', $this->css);

    // TODAS las reglas cuyo selector nombra «.pb-titulo» (también «.dark .pb-titulo»).
    preg_match_all('/([^{}]*\.pb-titulo(?![-\w])[^{}]*)\{([^{}]*)\}/', $css, $reglas, PREG_SET_ORDER);
    preg_match('/(?:^|\})\s*\.pb-titulo\s*\{([^{}]*)\}/', $css, $base);

    expect($reglas)->not->toBeEmpty()
        ->and($base[1] ?? null)->not->toBeNull()
        ->and($base[1])->toContain('overflow-wrap: anywhere');

    foreach ($reglas as [, , $cuerpo]) {
        $cuerpo = (string) preg_replace('/\s+/', ' ', $cuerpo);

        expect($cuerpo)->not->toContain('nowrap')
            ->and($cuerpo)->not->toContain('ellipsis')
            ->and($cuerpo)->not->toContain('line-clamp')   // también «-webkit-line-clamp»
            ->and($cuerpo)->not->toContain('max-height')
            ->and($cuerpo)->not->toMatch('/overflow(-[xy])?\s*:\s*(hidden|clip)/');
    }
});
```

**Verificación.**
El rojo se registra contra `0dffe46` (padre de `0462301`), según el procedimiento de la Preparación r2; se copia desde
HEAD solo `tests/CssDelPaqueteTest.php`.

```bash
bash $S/verificar.sh calidad-panel-base-r2 4 --rojo 'h=$(git rev-parse HEAD); d=$(mktemp -d -p "$HOME/ai-worktrees" .rojo-panel-base-4-XXXXXX) || exit 90; t="$d/b"; git -c core.hooksPath=/dev/null worktree add -q --detach "$t" 0dffe46 || { rmdir "$d"; exit 90; }; { git -c core.hooksPath=/dev/null -C "$t" checkout -q "$h" -- tests/CssDelPaqueteTest.php && cp -al vendor "$t/vendor"; } || { git worktree remove --force "$t"; rmdir "$d"; exit 91; }; (cd "$t" && ./vendor/bin/pest tests/CssDelPaqueteTest.php); r=$?; git worktree remove --force "$t"; rmdir "$d"; exit $r'
bash $S/verificar.sh calidad-panel-base-r2 4 './vendor/bin/pest tests/CssDelPaqueteTest.php'
```

- Rojo → salida distinta de 0 (Pest sale 1 con solo aserciones fallidas y 2 si hay errores o excepciones): 1 fallo (el caso nuevo de `.pb-titulo`); los casos previos del archivo pasan.
  Salida 90 o 91 no es un rojo válido (ver Preparación r2).
- Verde → el mismo archivo en el worktree real, todos los casos pasan, salida 0.
- Suite completa, PHPStan nivel 8 y Pint completo: los valida el CI del PR (ver «Verificación final»).

**Criterios de aceptación.** `.sr-only` conserva su `white-space: nowrap` (no lleva `.pb-titulo` en su selector). Ninguna
regla de `.pb-titulo` usa `nowrap`, `ellipsis`, `line-clamp`, `max-height` ni `overflow: hidden|clip`.
**No es criterio de aceptación de este plan:** 320 px de ancho y zoom 200 % sin desborde horizontal quedan **no
verificados automáticamente**; pendientes de navegador en el cierre de rama, y el informe lo dice así. Prohibido `CARGA_MAX*` y `nice`; localmente solo el test puntual de la tarea (Preparación r2).

Commit: ya hecho en `0462301`. Solo si el test puntual falla en el worktree real: corrección con
`git commit --only -- resources/css/panel-base.css tests/CssDelPaqueteTest.php CHANGELOG.md`.

## Tarea 5 — P5: el alcance se filtra en SQL y `canView()` queda como segunda llave

**Archivos:** `src/Widgets/MovimientoReciente.php`, `tests/Fixtures/TramiteAcotadoResource.php` (nuevo),
`tests/Fixtures/TramiteOrdenadoResource.php` (nuevo), `tests/AlcanceEnSqlTest.php` (nuevo), `README.md`,
`CHANGELOG.md`.

**Contrato exacto.** En `cambios()` la consulta (`:65-74`) deja de filtrar solo por tipo. Por cada recurso visible se
acota a los registros que el propio recurso lista, con `Resource::getEloquentQuery()` (método público estático,
`vendor/filament/filament/src/Resources/Resource.php:88`; es donde Filament indica acotar por permisos):

```php
$registros = Activity::query()
    ->with(['causer', 'subject'])
    ->where(function (Builder $consulta) use ($recursos): void {
        foreach ($recursos as $recurso) {
            $modelo = new ($recurso::getModel());
            $visibles = $recurso::getEloquentQuery();

            // Lo que el historial muestra de un registro en la papelera no se pierde.
            if (config('activitylog.subject_returns_soft_deleted_models')) {
                $visibles->withoutGlobalScope(SoftDeletingScope::class);
            }

            $consulta->orWhere(function (Builder $deEsteTipo) use ($modelo, $visibles): void {
                // «getMorphClass()» y no el nombre de clase: con un morph map
                // «subject_type» guarda el alias.
                $deEsteTipo->where('subject_type', $modelo->getMorphClass());

                // La subconsulta solo sirve en la misma conexión que el historial.
                if ($modelo->getConnectionName() === (new Activity)->getConnectionName()) {
                    $deEsteTipo->whereIn('subject_id', self::idsVisibles($visibles, $modelo));
                }
            });
        }
    })
    ->latest('id')
    ->limit(self::MARGEN_DE_FILTRO)
    ->get();
```

Método privado nuevo en `MovimientoReciente` (contrato exacto, docblock incluido):

```php
/**
 * Los ids que el recurso lista, como subconsulta para «whereIn».
 *
 * «toBase()» aplica los scopes globales del modelo (multi-oficina, multi-
 * empresa, etc.): se conservan TODOS salvo el que se quitó a propósito antes de
 * llegar acá (SoftDeletingScope, cuando el historial muestra la papelera).
 * Se quitan el orden, el límite y el desplazamiento que el recurso haya puesto
 * en «getEloquentQuery()»: son paginación de su listado, no alcance, y MySQL
 * rechaza LIMIT dentro de una subconsulta IN.
 *
 * @param  Builder<Model>  $visibles
 */
private static function idsVisibles(Builder $visibles, Model $modelo): QueryBuilder
{
    $ids = $visibles->toBase()->reorder();
    $ids->limit = null;
    $ids->offset = null;

    return $ids->select($modelo->getQualifiedKeyName());
}
```

(`Builder` = `Illuminate\Database\Eloquent\Builder`; `QueryBuilder` = `Illuminate\Database\Query\Builder`, cuyas
propiedades `$limit` y `$offset` son públicas (`Query/Builder.php:172` y `:186`); se asignan a `null` en vez de
`limit(null)` porque `limit()` declara `int` y PHPStan nivel 8 lo rechaza, y `offset()` fuerza `0`, que compila un
`offset 0` sin `limit` (error de sintaxis en SQLite). `reorder()` vacía `orders` y sus bindings
(`Query/Builder.php:3330`). `whereIn` acepta un builder como subconsulta: `Query\Builder::isQueryable()`. El
`withoutGlobalScope(SoftDeletingScope::class)` va ANTES de `idsVisibles()`, porque `toBase()` aplica los scopes en
ese momento.) El `->filter(...)` con `$recurso::canView($sujeto)` (`:83-93`) se
conserva TAL CUAL como segunda llave, igual que `->take(self::CAMBIOS)`. El docblock de `MARGEN_DE_FILTRO` se
actualiza: el margen ahora cubre solo a los recursos que deciden por policy sin acotar su consulta. El README agrega:
«para que el feed sea exacto y barato, acota `getEloquentQuery()` en el recurso; `canView()` sigue mandando».
PHPStan nivel 8 pasa sin `@phpstan-ignore` nuevos (ajustar tipos locales si hace falta).

**Límite que queda declarado:** un recurso que solo decide en la policy (sin acotar `getEloquentQuery()`) sigue con el
margen de 30 y puede dar el falso vacío. No se pagina aquí: paginar multiplicaría las llamadas a la policy.

**Fixture nuevo.** `tests/Fixtures/TramiteAcotadoResource.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\PanelBase\Tests\Fixtures;

use Filament\Resources\Resource;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

/**
 * Como «TramiteResource», pero además acota su consulta al dueño, que es lo
 * que Filament pide hacer en «getEloquentQuery()». Cuenta las veces que se le
 * pregunta «canView()» para probar que el filtro ya llega hecho desde SQL.
 */
class TramiteAcotadoResource extends Resource
{
    protected static ?string $model = Tramite::class;

    public static int $vecesQueSePreguntoCanView = 0;

    public static function canViewAny(): bool
    {
        return true;
    }

    public static function getEloquentQuery(): Builder
    {
        return parent::getEloquentQuery()->where('propietario_id', auth()->id());
    }

    public static function canView(Model $record): bool
    {
        self::$vecesQueSePreguntoCanView++;

        return $record->getAttribute('propietario_id') === auth()->id();
    }
}
```

**Fixture nuevo.** `tests/Fixtures/TramiteOrdenadoResource.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\PanelBase\Tests\Fixtures;

use Illuminate\Database\Eloquent\Builder;

/**
 * Un recurso que ordena y pagina su listado dentro de «getEloquentQuery()».
 * Ese orden y ese límite son del listado, no del alcance: el feed no puede
 * quedarse con un solo trámite por culpa de ellos.
 */
class TramiteOrdenadoResource extends TramiteAcotadoResource
{
    public static function getEloquentQuery(): Builder
    {
        return parent::getEloquentQuery()->orderByDesc('titulo')->limit(1);
    }
}
```

`canView()` en el mapa de recursos sigue usando `$sujeto::class` (`MovimientoReciente.php:90`): con un morph map el
sujeto ya llega resuelto a su clase, así que esa línea no cambia.

**Test de aceptación (hoy fallan el 1.º, el 2.º y el 4.º; el 3.º, el 5.º y el 6.º son guardas que ya pasan).** `tests/AlcanceEnSqlTest.php`:

```php
<?php

use Filament\Facades\Filament;
use Filament\Panel;
use Filament\PanelRegistry;
use Hefesto\PanelBase\Tests\Fixtures\Tramite;
use Hefesto\PanelBase\Tests\Fixtures\TramiteAcotadoResource;
use Hefesto\PanelBase\Tests\Fixtures\TramiteOrdenadoResource;
use Hefesto\PanelBase\Tests\Fixtures\TramiteResource;
use Hefesto\PanelBase\Widgets\MovimientoReciente;
use Illuminate\Database\Eloquent\Relations\Relation;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Foundation\Auth\User;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Spatie\Activitylog\Models\Activity;

/** Un cambio propio y, después, treinta ajenos más recientes. */
function sembrarUnoPropioBajoTreintaAjenos(): void
{
    $propio = Tramite::create(['titulo' => 'Solicitud propia', 'propietario_id' => 1]);
    Activity::create(['log_name' => 'default', 'description' => 'created', 'subject_type' => Tramite::class, 'subject_id' => $propio->id]);

    foreach (range(1, 30) as $n) {
        $ajeno = Tramite::create(['titulo' => 'Solicitud ajena '.$n, 'propietario_id' => 2]);
        Activity::create(['log_name' => 'default', 'description' => 'created', 'subject_type' => Tramite::class, 'subject_id' => $ajeno->id]);
    }
}

function usarPanelCon(string $id, string $recurso): void
{
    app(PanelRegistry::class)->register(Panel::make()->id($id)->resources([$recurso]));
    Filament::setCurrentPanel($id);
}

beforeEach(function () {
    // Mismas tablas que «AlcanceDeMovimientoTest»: activitylog publica sus
    // migraciones, no las corre.
    Schema::create('activity_log', function (Blueprint $tabla) {
        $tabla->id();
        $tabla->string('log_name')->nullable();
        $tabla->text('description');
        $tabla->nullableMorphs('subject', 'subject');
        $tabla->nullableMorphs('causer', 'causer');
        $tabla->json('properties')->nullable();
        $tabla->timestamps();
        $tabla->index('log_name');
    });

    Schema::create('tramites', function (Blueprint $tabla) {
        $tabla->id();
        $tabla->string('titulo');
        $tabla->unsignedBigInteger('propietario_id');
        $tabla->timestamps();
    });

    TramiteAcotadoResource::$vecesQueSePreguntoCanView = 0;

    $this->actingAs((new User)->forceFill(['id' => 1]));
});

afterEach(function () {
    DB::disableQueryLog();
    DB::flushQueryLog();
    // El morph map es estático: sin limpiarlo contamina al resto de la suite.
    Relation::morphMap([], false);
    Schema::dropIfExists('activity_log');
    Schema::dropIfExists('tramites');
});

it('muestra el cambio propio aunque haya treinta ajenos más recientes, en un número fijo de consultas', function () {
    usarPanelCon('prueba-sql', TramiteAcotadoResource::class);
    sembrarUnoPropioBajoTreintaAjenos();

    DB::flushQueryLog();
    DB::enableQueryLog();

    $filas = (new MovimientoReciente)->cambios();

    $consultas = array_column(DB::getQueryLog(), 'query');

    expect($filas->pluck('sobre')->all())->toBe(['Solicitud propia']) // hoy: [] (falso vacío)
        // 2 consultas, no 3: (1) el historial con la subconsulta de ids
        // visibles dentro, (2) el eager de «subject» (una por TIPO de sujeto;
        // acá hay uno). El eager de «causer» no consulta porque las filas no
        // tienen «causer_type» (MorphTo::buildDictionary salta los tipos
        // vacíos). Con autores habría una tercera por tipo de autor, nunca una
        // por fila. Hoy da 2 también, pero el arreglo no puede subirlo.
        ->and($consultas)->toHaveCount(2)
        ->and($consultas[0])->toContain('"activity_log"')
        ->and($consultas[0])->toContain('in (select "tramites"."id" from "tramites"') // hoy: sin subconsulta
        ->and($consultas[1])->toStartWith('select * from "tramites"');
});

it('no le pregunta a la policy por las filas que SQL ya descartó', function () {
    usarPanelCon('prueba-sql-policy', TramiteAcotadoResource::class);
    sembrarUnoPropioBajoTreintaAjenos();

    (new MovimientoReciente)->cambios();

    expect(TramiteAcotadoResource::$vecesQueSePreguntoCanView)->toBe(1); // hoy: 30
});

it('canView sigue siendo la segunda llave cuando el recurso no acota su consulta', function () {
    // «TramiteResource» deja pasar todo en SQL y solo decide en «canView()».
    usarPanelCon('prueba-segunda-llave', TramiteResource::class);

    $propio = Tramite::create(['titulo' => 'Solicitud propia', 'propietario_id' => 1]);
    $ajeno = Tramite::create(['titulo' => 'Solicitud ajena', 'propietario_id' => 2]);
    Activity::create(['log_name' => 'default', 'description' => 'created', 'subject_type' => Tramite::class, 'subject_id' => $propio->id]);
    Activity::create(['log_name' => 'default', 'description' => 'created', 'subject_type' => Tramite::class, 'subject_id' => $ajeno->id]);

    expect((new MovimientoReciente)->cambios()->pluck('sobre')->all())->toBe(['Solicitud propia']);
});

it('con un morph map encuentra la actividad guardada con el alias', function () {
    Relation::morphMap(['tramite' => Tramite::class]);
    usarPanelCon('prueba-morph', TramiteAcotadoResource::class);

    $propio = Tramite::create(['titulo' => 'Solicitud propia', 'propietario_id' => 1]);
    Activity::create(['log_name' => 'default', 'description' => 'created', 'subject_type' => 'tramite', 'subject_id' => $propio->id]);

    expect((new MovimientoReciente)->cambios()->pluck('sobre')->all())->toBe(['Solicitud propia']); // hoy: []
});

it('el orden y el límite del listado del recurso no recortan el feed', function () {
    usarPanelCon('prueba-orden', TramiteOrdenadoResource::class);

    foreach (['Solicitud A', 'Solicitud B', 'Solicitud C'] as $titulo) {
        $tramite = Tramite::create(['titulo' => $titulo, 'propietario_id' => 1]);
        Activity::create(['log_name' => 'default', 'description' => 'created', 'subject_type' => Tramite::class, 'subject_id' => $tramite->id]);
    }

    DB::flushQueryLog();
    DB::enableQueryLog();

    $sobre = (new MovimientoReciente)->cambios()->pluck('sobre')->all();
    $historial = strtolower(DB::getQueryLog()[0]['query']);

    // Si la subconsulta conservara «limit 1», solo saldría «Solicitud C».
    expect($sobre)->toBe(['Solicitud C', 'Solicitud B', 'Solicitud A'])
        // Un solo ORDER BY (el del feed, «latest('id')») y un solo LIMIT
        // (el margen de 30): los del recurso se quitaron de la subconsulta.
        ->and(substr_count($historial, 'order by'))->toBe(1)
        ->and(substr_count($historial, 'limit'))->toBe(1);
});

it('si el historial falla, al log va solo el tipo: ni el mensaje ni el contexto llevan la ruta o la credencial', function () {
    usarPanelCon('prueba-log', TramiteAcotadoResource::class);

    // Una conexión rota cuyo «DSN» lleva un valor centinela: el mensaje de la
    // excepción lo repite, así que si algo del mensaje crudo llegara al log, se vería.
    $centinela = 'CENTINELA-clave-s3cr3t';
    config()->set('database.connections.rota', ['driver' => 'sqlite', 'database' => '/no/existe/'.$centinela.'.sqlite', 'prefix' => '']);
    config()->set('activitylog.database_connection', 'rota');

    // Precondición: la excepción cruda SÍ trae el centinela (si no, el test no probaría nada).
    $crudo = '';
    try {
        DB::connection('rota')->select('select 1');
    } catch (Throwable $e) {
        $crudo = $e->getMessage();
    }
    expect($crudo)->toContain($centinela);
    DB::purge('rota');

    $registros = [];
    Event::listen(MessageLogged::class, function (MessageLogged $evento) use (&$registros): void {
        $registros[] = ['nivel' => $evento->level, 'mensaje' => $evento->message, 'contexto' => $evento->context];
    });

    $widget = new MovimientoReciente;
    $filas = $widget->cambios();

    expect($filas)->toHaveCount(0)
        ->and($widget->huboError)->toBeTrue()
        ->and($registros)->toHaveCount(1)
        ->and($registros[0]['nivel'])->toBe('error')
        ->and($registros[0]['mensaje'])->toBe('El escritorio no pudo leer la actividad')
        ->and(array_keys($registros[0]['contexto']))->toBe(['tipo'])
        ->and($registros[0]['contexto']['tipo'])->toMatch('/^\w+$/') // un nombre de clase corto, nada más
        ->and($registros[0]['mensaje'])->not->toContain($centinela)
        ->and((string) json_encode($registros[0]['contexto']))->not->toContain($centinela)
        ->and((string) json_encode($registros[0]['contexto']))->not->toContain('/no/existe');
});
```

Imports adicionales del archivo para el 6.º: `Illuminate\Log\Events\MessageLogged`, `Illuminate\Support\Facades\Event`.
El 6.º no lee ningún `.env` ni credencial real: el centinela es un literal del test.

Nota sobre el 5.º: hoy pasa porque el código actual no usa subconsulta; es la guarda de `reorder()` + `limit = null`
(SQLite admite LIMIT en una subconsulta IN, MySQL no: por eso se afirma sobre el SQL y no solo sobre el resultado).

**Verificación.**
El rojo se registra contra `0462301` (padre de `56212d1`), según el procedimiento de la Preparación r2; se copian desde
HEAD solo `tests/AlcanceEnSqlTest.php`, `tests/Fixtures/TramiteAcotadoResource.php`, `tests/Fixtures/TramiteOrdenadoResource.php`.

```bash
bash $S/verificar.sh calidad-panel-base-r2 5 --rojo 'h=$(git rev-parse HEAD); d=$(mktemp -d -p "$HOME/ai-worktrees" .rojo-panel-base-5-XXXXXX) || exit 90; t="$d/b"; git -c core.hooksPath=/dev/null worktree add -q --detach "$t" 0462301 || { rmdir "$d"; exit 90; }; { git -c core.hooksPath=/dev/null -C "$t" checkout -q "$h" -- tests/AlcanceEnSqlTest.php tests/Fixtures/TramiteAcotadoResource.php tests/Fixtures/TramiteOrdenadoResource.php && cp -al vendor "$t/vendor"; } || { git worktree remove --force "$t"; rmdir "$d"; exit 91; }; (cd "$t" && ./vendor/bin/pest tests/AlcanceEnSqlTest.php); r=$?; git worktree remove --force "$t"; rmdir "$d"; exit $r'
bash $S/verificar.sh calidad-panel-base-r2 5 './vendor/bin/pest tests/AlcanceEnSqlTest.php'
```

- Rojo → salida distinta de 0 (Pest sale 1 con solo aserciones fallidas y 2 si hay errores o excepciones): 3 fallos (1.º `[]` y sin subconsulta, 2.º `30`, 4.º `[]` por el morph map); el 3.º, el 5.º y el 6.º pasan.
  Salida 90 o 91 no es un rojo válido (ver Preparación r2).
- Verde → el mismo archivo en el worktree real, todos los casos pasan, salida 0.
- Suite completa, PHPStan nivel 8 y Pint completo: los valida el CI del PR (ver «Verificación final»).

**Criterios de aceptación.** Ninguna fila llega a la vista sin pasar `canView()`; el `try/catch` y el log solo con el
tipo (`:118-129`) no cambian (el 6.º test lo fija: mensaje fijo, contexto `['tipo']` y ningún rastro del centinela
ni en el mensaje ni en el contexto); no se agrega ninguna consulta por fila (el 1.º test fija 2 consultas); los scopes
globales del modelo se conservan en la subconsulta salvo `SoftDeletingScope` cuando el historial muestra la papelera.
Prohibido `CARGA_MAX*` y `nice`; localmente solo el test puntual de la tarea (Preparación r2).

Commit: ya hecho en `56212d1`. Solo si el test puntual falla en el worktree real: corrección con
`git commit --only -- src/Widgets/MovimientoReciente.php tests/Fixtures/TramiteAcotadoResource.php tests/Fixtures/TramiteOrdenadoResource.php tests/AlcanceEnSqlTest.php README.md CHANGELOG.md`.

## Tarea 6 — P6: «Reintentar» con tope por persona

**Archivos:** `src/Widgets/WidgetDePanel.php`, `resources/views/widgets/requiere-tu-atencion.blade.php`,
`resources/views/widgets/movimiento-reciente.blade.php`, `tests/Fixtures/TarjetaQueCuenta.php` (nuevo),
`tests/ReintentoConTopeTest.php` (nuevo), `README.md`, `CHANGELOG.md`.

**Contrato exacto.** En `WidgetDePanel` (import `Illuminate\Support\Facades\RateLimiter`; `tooManyAttempts($key, $maxAttempts)`
y `hit($key, $decaySeconds = 60)` en `vendor/laravel/framework/src/Illuminate/Cache/RateLimiter.php:128` y `:148`;
`Filament::auth()`, `Filament::getCurrentPanel()` y `Panel::getId()` se verifican en el vendor del worktree):

```php
/** Reintentos que una persona puede pedir por ventana, por tarjeta y por panel. */
private const REINTENTOS_POR_VENTANA = 3;

private const VENTANA_DE_REINTENTO_SEGUNDOS = 30;

/** Se pidió reintentar más veces de las que la ventana permite. */
public bool $reintentoEnEspera = false;

/**
 * Volver a intentarlo sin recargar la página, con tope por persona.
 *
 * Sin sesión no hay reintento: no hay a quién asignarle el cupo, y un cupo
 * compartido por todos los invitados lo agotaría cualquiera. La clave la arma
 * el servidor con el panel, la tarjeta y el usuario de la sesión; nada sale
 * del navegador.
 *
 * El tope es aproximado: «tooManyAttempts()» y «hit()» no son una operación
 * atómica, así que dos peticiones simultáneas pueden pasar ambas el último
 * cupo. Con varias instancias de la app el límite solo vale si el caché del
 * limitador es compartido (Redis); con «array» o «file» cada instancia cuenta
 * por su lado.
 */
public function reintentar(): void
{
    if (! Filament::auth()->check()) {
        return;
    }

    $clave = 'panel-base:reintentar:'.sha1(implode('|', [
        Filament::getCurrentPanel()?->getId() ?? 'sin-panel',
        static::class,
        (string) Filament::auth()->id(),
    ]));

    if (RateLimiter::tooManyAttempts($clave, self::REINTENTOS_POR_VENTANA)) {
        $this->reintentoEnEspera = true;

        return;
    }

    RateLimiter::hit($clave, self::VENTANA_DE_REINTENTO_SEGUNDOS);

    $this->reintentoEnEspera = false;
    $this->huboError = false;

    $this->olvidarLoCalculado();
}
```

`EstadoDelSistema::olvidarLoCalculado()` no cambia. En las dos vistas que dibujan el botón
(`movimiento-reciente.blade.php:11-14` y `requiere-tu-atencion.blade.php:19-26`), dentro de `.pb-error` y después del
`<p>` existente, una región viva que se dibuja SIEMPRE (un lector de pantalla solo anuncia cambios dentro de una
región que ya estaba en el DOM; si el `<p role="status">` aparece junto con su texto, muchos no lo leen), con el texto
solo cuando hay espera. Línea exacta, en una sola línea para que el HTML sea predecible:

```blade
<p role="status">{{ $this->reintentoEnEspera ? 'Espera unos segundos antes de volver a intentar.' : '' }}</p>
```

(Un botón que no responde sin decir por qué es peor que el defecto.) Sin clases ni utilidades de Tailwind.
El README agrega una línea: «“Reintentar” tiene tope de 3 por 30 s por persona, panel y tarjeta; el tope es aproximado
y con varias instancias necesita un caché compartido (Redis) para el limitador».

**Fixture nuevo.** `tests/Fixtures/TarjetaQueCuenta.php` (el espía: cuenta cuántas veces se olvidó lo calculado, que es
exactamente lo que un reintento permitido hace):

```php
<?php

declare(strict_types=1);

namespace Hefesto\PanelBase\Tests\Fixtures;

use Hefesto\PanelBase\Widgets\WidgetDePanel;

/** Una tarjeta mínima que cuenta los reintentos que de verdad llegaron a recalcular. */
class TarjetaQueCuenta extends WidgetDePanel
{
    public static int $vecesQueOlvido = 0;

    protected function olvidarLoCalculado(): void
    {
        self::$vecesQueOlvido++;
    }
}
```

Si `WidgetDePanel`/`Widget` en el vendor del worktree exige algo más para instanciar la subclase con `new` (p. ej. una
vista), se agrega lo mínimo al fixture (nunca al código del paquete) y se anota en el informe.

**Test de aceptación (hoy fallan los nueve).** `tests/ReintentoConTopeTest.php`:

```php
<?php

use Filament\Facades\Filament;
use Filament\Panel;
use Filament\PanelRegistry;
use Hefesto\PanelBase\Tests\Fixtures\TarjetaQueCuenta;
use Hefesto\PanelBase\Tests\Fixtures\TramiteResource;
use Hefesto\PanelBase\Widgets\EstadoDelSistema;
use Hefesto\PanelBase\Widgets\MovimientoReciente;
use Illuminate\Cache\RateLimiter as Limitador;
use Illuminate\Foundation\Auth\User;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\RateLimiter;
use Livewire\Livewire;

function selectsDeLatido(): int
{
    return collect(DB::getQueryLog())->where('query', 'select 1')->count();
}

/** Llama «reintentar()» n veces sobre la misma tarjeta y devuelve la tarjeta. */
function reintentarVeces(TarjetaQueCuenta $tarjeta, int $veces): TarjetaQueCuenta
{
    foreach (range(1, $veces) as $intento) {
        $tarjeta->reintentar();
    }

    return $tarjeta;
}

beforeEach(function () {
    // Caché explícito en memoria para el limitador: el test no depende del
    // driver que traiga Testbench ni de un Redis. Se olvida la instancia ya
    // resuelta para que el limitador tome el store nuevo.
    config()->set('cache.default', 'array');
    config()->set('cache.limiter', 'array');
    app()->forgetInstance(Limitador::class);
    RateLimiter::clearResolvedInstances();
    Cache::flush();

    TarjetaQueCuenta::$vecesQueOlvido = 0;
    $this->conexionOriginal = config('database.default');
    Filament::setCurrentPanel('prueba');
    $this->actingAs((new User)->forceFill(['id' => 7]));
});

afterEach(function () {
    // El test de la base rota cambia la conexión por omisión: se restaura antes de
    // tocar el facade DB, o el propio afterEach falla (bloqueo.md de la ronda 1).
    config()->set('database.default', $this->conexionOriginal);
    DB::disableQueryLog();
});

it('reintentar en bucle no dispara un select por llamada', function () {
    $tarjeta = Livewire::test(EstadoDelSistema::class);

    DB::enableQueryLog();

    foreach (range(1, 20) as $intento) {
        $tarjeta->call('reintentar');
    }

    expect(selectsDeLatido())->toBeLessThanOrEqual(3); // hoy: 20
    $tarjeta->assertSet('reintentoEnEspera', true, true);
});

it('permite exactamente tres reintentos por ventana', function () {
    $tarjeta = reintentarVeces(new TarjetaQueCuenta, 20);

    expect(TarjetaQueCuenta::$vecesQueOlvido)->toBe(3) // hoy: 20
        ->and($tarjeta->reintentoEnEspera)->toBeTrue();
});

it('dos usuarios no comparten cupo', function () {
    reintentarVeces(new TarjetaQueCuenta, 20);

    $this->actingAs((new User)->forceFill(['id' => 8]));
    $otra = reintentarVeces(new TarjetaQueCuenta, 1);

    expect(TarjetaQueCuenta::$vecesQueOlvido)->toBe(4) // 3 del usuario 7 + 1 del 8; hoy: 21
        ->and($otra->reintentoEnEspera)->toBeFalse();
});

it('el mismo usuario en otro panel tiene su propio cupo', function () {
    app(PanelRegistry::class)->register(Panel::make()->id('otro-panel'));

    reintentarVeces(new TarjetaQueCuenta, 20);

    Filament::setCurrentPanel('otro-panel');
    $enOtroPanel = reintentarVeces(new TarjetaQueCuenta, 1);

    expect(TarjetaQueCuenta::$vecesQueOlvido)->toBe(4) // hoy: 21
        ->and($enOtroPanel->reintentoEnEspera)->toBeFalse();
});

it('sin sesión no se reintenta ni se gasta cupo', function () {
    Auth::logout();

    $tarjeta = reintentarVeces(new TarjetaQueCuenta, 5);

    expect(TarjetaQueCuenta::$vecesQueOlvido)->toBe(0) // hoy: 5
        ->and($tarjeta->reintentoEnEspera)->toBeFalse()
        ->and($tarjeta->huboError)->toBeFalse();
});

it('pasada la ventana se puede reintentar de nuevo', function () {
    $tarjeta = reintentarVeces(new TarjetaQueCuenta, 20);

    $this->travel(31)->seconds();
    reintentarVeces($tarjeta, 1);

    expect(TarjetaQueCuenta::$vecesQueOlvido)->toBe(4) // hoy: 21
        ->and($tarjeta->reintentoEnEspera)->toBeFalse();
});

it('al topar, la tarjeta con error dice que hay que esperar, dentro de una región viva que ya existía', function () {
    // Un panel con un recurso visible hace que el widget lea el historial; la
    // base rota hace que falle y se dibuje el bloque de error con el botón.
    app(PanelRegistry::class)->register(Panel::make()->id('prueba-espera')->resources([TramiteResource::class]));
    Filament::setCurrentPanel('prueba-espera');
    config()->set('database.default', 'no-existe');

    $tarjeta = Livewire::test(MovimientoReciente::class)
        ->assertSee('No se pudo leer la actividad.')
        // La región viva está desde el primer dibujo, vacía.
        ->assertSeeHtml('<p role="status"></p>')
        ->assertDontSee('Espera unos segundos');

    foreach (range(1, 4) as $intento) {
        $tarjeta->call('reintentar');
    }

    $tarjeta->assertSet('reintentoEnEspera', true, true)
        ->assertSee('Espera unos segundos')
        ->assertSeeHtml('<p role="status">Espera unos segundos antes de volver a intentar.</p>');
});

it('las dos vistas con botón Reintentar dibujan siempre la región viva', function (string $vista) {
    $blade = File::get(__DIR__.'/../resources/views/widgets/'.$vista.'.blade.php');

    // La región no puede estar dentro de un @if: tiene que existir antes de
    // que cambie su texto para que el lector de pantalla lo anuncie.
    expect($blade)->toContain(
        "<p role=\"status\">{{ \$this->reintentoEnEspera ? 'Espera unos segundos antes de volver a intentar.' : '' }}</p>"
    );
})->with(['movimiento-reciente', 'requiere-tu-atencion']);
```

Si `Livewire::test(MovimientoReciente::class)` no monta con `database.default = 'no-existe'` por una causa ajena al
plan (no por el código de esta tarea), `bloqueo.md` con la salida literal; no se cambia el test.

**Verificación.**
El rojo se registra contra `56212d1` (padre de `65248b2`), según el procedimiento de la Preparación r2; se copian desde
HEAD solo `tests/ReintentoConTopeTest.php`, `tests/Fixtures/TarjetaQueCuenta.php`.

```bash
bash $S/verificar.sh calidad-panel-base-r2 6 --rojo 'h=$(git rev-parse HEAD); d=$(mktemp -d -p "$HOME/ai-worktrees" .rojo-panel-base-6-XXXXXX) || exit 90; t="$d/b"; git -c core.hooksPath=/dev/null worktree add -q --detach "$t" 56212d1 || { rmdir "$d"; exit 90; }; { git -c core.hooksPath=/dev/null -C "$t" checkout -q "$h" -- tests/ReintentoConTopeTest.php tests/Fixtures/TarjetaQueCuenta.php && cp -al vendor "$t/vendor"; } || { git worktree remove --force "$t"; rmdir "$d"; exit 91; }; (cd "$t" && ./vendor/bin/pest tests/ReintentoConTopeTest.php); r=$?; git worktree remove --force "$t"; rmdir "$d"; exit $r'
bash $S/verificar.sh calidad-panel-base-r2 6 './vendor/bin/pest tests/ReintentoConTopeTest.php'
```

- Rojo → salida distinta de 0 (Pest sale 1 con solo aserciones fallidas y 2 si hay errores o excepciones): 9 fallos (el 1.º por 20 selects y `reintentoEnEspera` inexistente; del 2.º al 6.º por el contador del espía o la
  propiedad inexistente; el 7.º porque la región viva no existe; el dataset de vistas, 2 casos, por lo mismo).
  Salida 90 o 91 no es un rojo válido (ver Preparación r2).
- Verde → el mismo archivo en el worktree real, todos los casos pasan, salida 0.
- Suite completa, PHPStan nivel 8 y Pint completo: los valida el CI del PR (ver «Verificación final»).

**Criterios de aceptación.** La clave la arma el servidor con panel + clase de la tarjeta + id del usuario de la sesión
y no usa nada que mande el navegador; sin sesión `reintentar()` no hace nada (ni recalcula ni gasta cupo); el número
de reintentos permitidos (3 por 30 s) está probado contando llamadas reales a `olvidarLoCalculado()`, no solo por
consultas; el docblock deja escrito que el tope es aproximado (no atómico) y que con varias instancias exige caché
compartido para el limitador; el aviso de espera es texto dentro de un
`<p role="status">` que se dibuja siempre dentro de `.pb-error` (región viva estable), sin utilidades de Tailwind; el primer reintento sigue volviendo a preguntar de verdad. Prohibido `CARGA_MAX*` y `nice`; localmente solo el test puntual de la tarea (Preparación r2).

Commit: ya hecho en `65248b2` + `abb3782`. Solo si el test puntual falla en el worktree real: corrección con
`git commit --only -- src/Widgets/WidgetDePanel.php resources/views/widgets/requiere-tu-atencion.blade.php resources/views/widgets/movimiento-reciente.blade.php tests/Fixtures/TarjetaQueCuenta.php tests/ReintentoConTopeTest.php README.md CHANGELOG.md`.

## Verificación final

**Local (constructor)**, cada uno por separado y sin `carga-segura`:

```bash
bash $S/verificar.sh calidad-panel-base-r2 final 'red-team-fuzzer .'
bash $S/verificar.sh calidad-panel-base-r2 final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh calidad-panel-base-r2 final 'vendor/bin/pint --test src/Widgets/MovimientoReciente.php src/Widgets/WidgetDePanel.php tests/AlcanceEnSqlTest.php tests/ContrasteDelCssTest.php tests/CssDelPaqueteTest.php tests/Fixtures/TarjetaQueCuenta.php tests/Fixtures/TramiteAcotadoResource.php tests/Fixtures/TramiteOrdenadoResource.php tests/ReintentoConTopeTest.php tests/UrgenciaEnTextoTest.php'
```

Salida esperada: 0 en los tres. Escáner con salida 1 = hallazgo alto: se corrige con un commit acotado
(`git commit --only -- <rutas>`) y se vuelve a correr el test puntual de la tarea afectada; no prueban ausencia de
vulnerabilidades. Pint distinto de 0: `vendor/bin/pint <los mismos archivos>`, commit acotado de estilo y se repite el
comando literal. (Las vistas Blade del diff no las formatea Pint.)

**Remota (evidencia del CI de GitHub).** La registra el ARQUITECTO después de empujar la rama y abrir el PR `P` contra
`main`; el constructor NO empuja, no abre PR y no corre este comando. `P` se reemplaza por el número del PR:

```bash
bash $S/verificar.sh calidad-panel-base-r2 final 'gh pr checks P -R buguenocesar92/hefesto-laravel-panel-base --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-laravel-panel-base --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/hefesto-laravel-panel-base --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Qué valida ese CI (`.github/workflows/ci.yml`, un solo job `tests`, en `push` a `main`/`develop` y en `pull_request`;
con `RUNNER_CI=xeon` y un PR del mismo repo corre en el runner `self-hosted`/`xeon-ci`, si no en `ubuntu-24.04`):
PHP **8.3 solamente** (sin matriz; extensiones `pdo`, `pdo_sqlite`, `mbstring`), `composer install` (sin lock: resuelve
dentro de los rangos de `composer.json`), `composer test` (Pest, suite completa: incluye `AlcanceDeMovimientoTest`,
`MovimientoRecienteTest`, `VistaDeAvisosTest` y los cinco archivos de test de este plan), `composer stan` (PHPStan
nivel 8 sobre `src`, sin baseline) y `vendor/bin/pint --test` (todo el repo). **No corre** `composer audit`, los
escáneres, navegador, Playwright/axe ni PHP 8.4/8.5.

## Fuera de alcance

- Subir versiones de Filament, Shield, activitylog o de cualquier dependencia; `composer update` (la subida a
  Filament 5.12.2 ya está en `main`; el worktree `laravel-panel-base-filament5122` es de otra entidad y no se toca).
- Los tres «Por confirmar» del informe salvo el morph map, que cae dentro de la consulta de la Tarea 5.
- Paginar el feed, widgets o pantallas nuevas, cambios a la paleta o a `hefesto-ui`.
- Verificación en navegador y Playwright/axe: queda pendiente y declarada, no se ejecuta en este plan.
- `phpstan.neon`, `composer.json`, `.github/workflows/ci.yml` (los toca la rama ajena `plan/hefesto-laravel-panel-base`).
- Archivos `.env`, tags, releases, push y PR.
- Agregar o cambiar jobs del CI (`.github/workflows/*`).
- Rehacer el código de la ronda 1: solo se corrige un commit si su test puntual falla en el worktree real.
- **Riesgo pendiente — suite completa:** en la ronda 1 `composer test` quedó registrado en rojo (exit 2) en la Tarea 6
  y en la final. No consta si fue antes o después de `abb3782` (que arregla el único fallo que declaraba el bloqueo).
  En r2 no se corre localmente: lo decide el CI del PR. Si sale rojo, el arquitecto replanifica; el constructor no
  corre la suite para diagnosticarlo.
- **Riesgo pendiente — versiones de PHP:** `composer.json` declara `^8.3` y el CI solo prueba 8.3; 8.4/8.5 quedan sin
  evidencia (el plan original tampoco las corría).
- **Riesgo pendiente — navegador:** contraste en claro/oscuro, 320 px y zoom 200 % siguen sin verificación automática
  (ni local ni en CI), como ya declaraba el plan original.

PLAN_LISTO
