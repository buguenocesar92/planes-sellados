# Plan: ajustes de `obsidian:sync` tras la prueba con el ecosistema real

Repo `hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-obsidian-sync`, rama `feature/obsidian-sync` (sobre el slug `obsidian-sync`, ya APROBADO).

## Diagnóstico

- `generador/Obsidian/CompiladorDeMocs.php:19` estima tokens con `ceil(mb_strlen / 4)`. Sobre la bóveda real el MOC de Hefesto
  quedó en 1.499 «estimados»: en tablas markdown con `[[…]]` y texto en español la razón real es menor a 4 caracteres por token,
  así que el MOC pasa del presupuesto real de 1.500. Se cambia a una estimación conservadora: `ceil(mb_strlen / 3)`. El recorte de
  filas ya depende de `tokensEstimados`, así que los MOCs se achican solos.
- `generador/Obsidian/CompiladorDeMocs.php:54` dice «Hefesto y Muni no comparten código, datos ni credenciales». Es falso desde la
  decisión de César del 2026-11-23: `hefesto-scaffold` es la base única de código y los sistemas de Graneros se generan desde ella.
  Lo que no se comparte son datos ni credenciales.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos correcciones de una línea (una constante de cálculo y un texto).

## Tarea 1 — Estimación conservadora y regla de dominios correcta

Archivos: `generador/Obsidian/CompiladorDeMocs.php`, `tests/Generador/ObsidianSyncAjustesTest.php` (copia literal de
`.superpowers/minimax/obsidian-ajustes/ObsidianSyncAjustesTest.php.txt`, sin editar).

- `CompiladorDeMocs::tokensEstimados(string $texto): int` = `(int) ceil(mb_strlen($texto) / 3)`.
- La viñeta del MOC maestro pasa a ser exactamente:
  `- No cruzar dominios: Hefesto y Muni no comparten datos ni credenciales (la base de código común es hefesto-scaffold).`
- Nada más cambia.

Test (escrito primero; el adjunto es la fuente):

```php
<?php

declare(strict_types=1);

use Generador\Obsidian\CompiladorDeMocs;
use Generador\Obsidian\Dominio;
use Generador\Obsidian\Estado;
use Generador\Obsidian\FichaDeProyecto;

function ajusteFicha(string $nombre, Dominio $dominio): FichaDeProyecto
{
    return new FichaDeProyecto(
        nombre: $nombre, dominio: $dominio, estado: Estado::DesarrolloActivo, stack: ['php'],
        repoLocal: null, repoGithub: null, proposito: 'Prueba.', ultimoCommitFecha: '2026-11-20',
        ultimoCommitAsunto: 'feat: x', paquetes: [], requiere: [], servicios: [], reglas: [], docs: [],
    );
}

it('estima tokens de forma conservadora: un token cada 3 caracteres, redondeando hacia arriba', function () {
    expect(CompiladorDeMocs::tokensEstimados(''))->toBe(0)
        ->and(CompiladorDeMocs::tokensEstimados('abc'))->toBe(1)
        ->and(CompiladorDeMocs::tokensEstimados('abcd'))->toBe(2)
        ->and(CompiladorDeMocs::tokensEstimados(str_repeat('ñ', 300)))->toBe(100);
});

it('con 300 proyectos cada MOC cabe en 1.500 tokens con la estimación conservadora', function () {
    $fichas = [];
    for ($i = 0; $i < 300; $i++) {
        $fichas[] = ajusteFicha(sprintf('proyecto-%03d', $i), [Dominio::Hefesto, Dominio::Muni, Dominio::Infra][$i % 3]);
    }
    foreach ((new CompiladorDeMocs)->compilar($fichas, '2026-11-27') as $nota) {
        expect(mb_strlen($nota->texto()))->toBeLessThanOrEqual(4500);
    }
});

it('el MOC maestro no dice que Hefesto y Muni no comparten código', function () {
    $notas = (new CompiladorDeMocs)->compilar([ajusteFicha('a', Dominio::Hefesto)], '2026-11-27');
    $maestro = collect($notas)->first(fn ($n) => $n->rutaRelativa === '00-MOCs/MOC-MASTER-ECOSISTEMA.md')->texto();

    expect($maestro)->not->toContain('no comparten código')
        ->and($maestro)->toContain('no comparten datos ni credenciales (la base de código común es hefesto-scaffold)');
});
```

Verificación:
`bash $S/verificar.sh obsidian-ajustes 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncAjustesTest.php tests/Generador/ObsidianSyncTest.php'` → 0.

## Verificación final

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh obsidian-ajustes final 'cmp tests/Generador/ObsidianSyncAjustesTest.php .superpowers/minimax/obsidian-ajustes/ObsidianSyncAjustesTest.php.txt'
bash $S/verificar.sh obsidian-ajustes final 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncAjustesTest.php tests/Generador/ObsidianSyncTest.php tests/Generador/Nucleo/ProvisionTest.php'
bash $S/verificar.sh obsidian-ajustes final './vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh obsidian-ajustes final 'vendor/bin/pint --test generador tests/Generador/ObsidianSyncAjustesTest.php'
bash $S/verificar.sh obsidian-ajustes final 'red-team-fuzzer .'
bash $S/verificar.sh obsidian-ajustes final 'universal-pattern-detector --with-semgrep .'
```

Commit local con `git commit --only -- <rutas>`, en español, sin `Co-Authored-By`.

## Fuera de alcance

- Cualquier otro cambio en `generador/`, en `tests/Generador/ObsidianSyncTest.php` o fuera del repo. Push, PR, merge, CI.

PLAN_LISTO
