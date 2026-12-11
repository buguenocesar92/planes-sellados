# Plan: el inventario ignora repos ocultos (idempotencia sobre la bóveda real)

Repo `hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-obsidian-sync`, rama `feature/obsidian-sync`.

## Diagnóstico

- Sobre la bóveda real, la segunda corrida de `obsidian:sync --apply` sigue informando `crear: 2`. Causa: en `~/Dev` hay dos
  directorios git ocultos (`.agy-bridge-build`, `.wt-scaffold-develop`, worktrees/builds de herramientas). `Inventario::descubrir`
  (`generador/Obsidian/Inventario.php:51`) solo descarta `.` y `..`, así que los inventaría y el renderizador escribe
  `03-…/.agy-bridge-build.md`. `EscritorDeBoveda::indice()` (`generador/Obsidian/EscritorDeBoveda.php:175`) usa `glob('*.md')`, que no
  ve archivos ocultos: la nota se recrea en cada corrida (rompe la idempotencia) y además Obsidian no muestra archivos ocultos.
- Un directorio oculto nunca es un proyecto que deba tener ficha: es estado de herramientas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una condición de filtrado que faltaba.

## Tarea 1 — Saltar hijos ocultos en el inventario

Archivos: `generador/Obsidian/Inventario.php`, `tests/Generador/ObsidianSyncOcultosTest.php` (copia literal de
`.superpowers/minimax/obsidian-ocultos/ObsidianSyncOcultosTest.php.txt`, sin editar).

- En `descubrir`, todo hijo cuyo nombre empiece por `.` se omite (antes de cualquier lectura o llamada a git).
- Nada más cambia. El escritor no se toca: con el inventario corregido nunca recibe una nota oculta.

Test (escrito primero; el adjunto es la fuente):

```php
<?php

declare(strict_types=1);

use Generador\Obsidian\Clasificador;
use Generador\Obsidian\Configuracion;
use Generador\Obsidian\Inventario;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\Process;

function ocultosRepo(string $dir): void
{
    mkdir($dir, 0700, true);
    file_put_contents($dir.'/README.md', "# x\n\nAlgo.\n");
    foreach ([['init', '-q', '-b', 'main'], ['add', '-A'], ['commit', '-q', '-m', 'x']] as $args) {
        (new Process(
            ['git', '-c', 'core.fsmonitor=false', '-c', 'core.hooksPath=/dev/null', '-c', 'user.name=t', '-c', 'user.email=t@example.com', '-c', 'commit.gpgsign=false', '-C', $dir, ...$args],
            null,
            ['GIT_CONFIG_NOSYSTEM' => '1', 'GIT_CONFIG_GLOBAL' => '/dev/null', 'GIT_AUTHOR_DATE' => '2026-11-20T12:00:00Z', 'GIT_COMMITTER_DATE' => '2026-11-20T12:00:00Z'],
        ))->mustRun();
    }
}

it('no inventaría directorios ocultos aunque sean repos git', function () {
    $raiz = sys_get_temp_dir().'/obsidian-ocultos-'.bin2hex(random_bytes(6));
    ocultosRepo($raiz.'/visible');
    ocultosRepo($raiz.'/.wt-oculto');
    $config = Configuracion::desdeArchivo(null);

    try {
        $fichas = (new Inventario(new Clasificador($config), $config, '2026-11-27', '/home/nadie'))->descubrir(['hefesto='.$raiz]);
        expect(array_map(fn ($f) => $f->nombre, $fichas))->toBe(['visible']);
    } finally {
        (new Filesystem)->remove($raiz);
    }
});
```

Verificación:
`bash $S/verificar.sh obsidian-ocultos 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncOcultosTest.php tests/Generador/ObsidianSyncTest.php tests/Generador/ObsidianSyncAjustesTest.php'` → 0.

## Verificación final

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh obsidian-ocultos final 'cmp tests/Generador/ObsidianSyncOcultosTest.php .superpowers/minimax/obsidian-ocultos/ObsidianSyncOcultosTest.php.txt'
bash $S/verificar.sh obsidian-ocultos final 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncOcultosTest.php tests/Generador/ObsidianSyncTest.php tests/Generador/ObsidianSyncAjustesTest.php tests/Generador/Nucleo/ProvisionTest.php'
bash $S/verificar.sh obsidian-ocultos final './vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh obsidian-ocultos final 'vendor/bin/pint --test generador tests/Generador/ObsidianSyncOcultosTest.php'
bash $S/verificar.sh obsidian-ocultos final 'red-team-fuzzer .'
bash $S/verificar.sh obsidian-ocultos final 'universal-pattern-detector --with-semgrep .'
```

Commit local con `git commit --only -- <rutas>`, en español, sin `Co-Authored-By`.

## Fuera de alcance

- Borrar las dos notas ocultas ya escritas en la bóveda real (lo hace el arquitecto). Cualquier otro cambio. Push, PR, merge, CI.

PLAN_LISTO
