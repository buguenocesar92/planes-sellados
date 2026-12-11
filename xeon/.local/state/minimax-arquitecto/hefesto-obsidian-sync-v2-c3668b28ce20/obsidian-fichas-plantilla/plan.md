# Plan (anexo): las fichas no deben mostrar el texto plantilla del scaffold como propósito

Repo `hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-obsidian-sync-v2`, rama `feature/obsidian-sync-v2`.
Anexo del plan `obsidian-sync-v2` (ya sellado). Se construye DESPUÉS de que ese cierre su Tarea 1.

## Diagnóstico (evidencia)

- Las fichas `02-Muni-Graneros/{dispositivos,inventario,ferias-api}-graneros.md` de la bóveda real traen en `## Propósito` el
  texto «Generador de proyectos del ecosistema. Este repositorio no es un sistema: es la plantilla desde la que nacen…», que es
  el primer párrafo del README del scaffold, heredado por esos repos al generarse.
- Fuente: `generador/Obsidian/Inventario.php:527` pone `primerParrafo($readme)` como PRIMER candidato de `proposito()`, sin
  ningún filtro de texto plantilla; por eso gana siempre que el repo no reescribió su README.
- Segunda fuente contaminada: `Inventario.php:529` toma `composer.json` `description`, que en los tres repos es también la
  frase del scaffold («Boilerplate/Scaffolding para Sistemas Laravel 13 + Filament 5 + Docker (FrankenPHP).»). Si solo se
  filtrara el README, ganaría esta.
- Si no hay candidato, `Inventario.php:544` devuelve `SIN_DESCRIPCION` (`Inventario.php:27`) = «Sin descripción en los manifiestos.».

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: un filtro por huella sobre la lista de candidatos que ya existe.

## Tarea 1 — Descartar candidatos con huella del scaffold y usar la fuente propia

Archivos: `generador/Obsidian/Inventario.php`, `tests/Generador/ObsidianSyncPlantillaTest.php` (nuevo).

1. Constante `HUELLAS_PLANTILLA` (lista de fragmentos en minúsculas) en `Inventario`: `'este repositorio no es un sistema'`,
   `'plantilla desde la que nacen los sistemas'`, `'boilerplate/scaffolding para sistemas laravel'`, `'scaffold laravel'` NO
   (demasiado genérico: no incluirlo). Método privado estático `esPlantilla(string $texto): bool`: normaliza (minúsculas,
   espacios colapsados con `preg_replace('/\s+/u', ' ', …)`) y devuelve true si contiene alguna huella.
2. En `proposito()`, un candidato que `esPlantilla()` se salta (antes de sanear/devolver), sea de README, composer, package,
   pyproject o cargo.
3. Orden de candidatos: descripción de `composer.json`/`package.json`/pyproject/cargo y primer párrafo del README propio, como
   hoy; se agrega como ÚLTIMO candidato el primer párrafo de `CLAUDE.md` del repo (reutilizar `primerParrafo`), también filtrado.
   Para eso `proposito()` recibe además `$claude` (ya leído en `Inventario.php:209`).
4. Cambiar `SIN_DESCRIPCION` a `'Sin descripción propia.'`. Nunca debe aparecer texto plantilla.
5. No tocar `Sanitizador`, el renderizador ni otros tests.

Tests de aceptación (fixtures SINTÉTICOS creados en un directorio temporal; ningún contenido real de repos municipales). Archivo
`tests/Generador/ObsidianSyncPlantillaTest.php`, con el mismo patrón de repo falso con git que usa
`tests/Generador/ObsidianSyncOcultosTest.php` (`ocultosRepo` copiado con otro nombre de función, p. ej. `plantillaRepo`, que
además acepta los archivos a escribir):

```php
<?php

declare(strict_types=1);

use Generador\Obsidian\Clasificador;
use Generador\Obsidian\Configuracion;
use Generador\Obsidian\Inventario;
use Symfony\Component\Filesystem\Filesystem;

// plantillaRepo(string $dir, array $archivos): crea $dir, escribe cada [nombre => contenido] y hace git init + commit
// (copiar el cuerpo de ocultosRepo de ObsidianSyncOcultosTest.php, que usa Process con las opciones de git ya probadas).

function plantillaProposito(array $archivos): string
{
    $raiz = sys_get_temp_dir().'/obsidian-plantilla-'.bin2hex(random_bytes(6));
    plantillaRepo($raiz.'/sistema-x', $archivos);
    $config = Configuracion::desdeArchivo(null);
    try {
        $fichas = (new Inventario(new Clasificador($config), $config, '2026-11-27', '/home/nadie'))->descubrir(['hefesto='.$raiz]);

        return $fichas[0]->proposito;
    } finally {
        (new Filesystem)->remove($raiz);
    }
}

const PLANTILLA_README = "# Scaffold falso\n\n**Generador de proyectos del ecosistema.** Este repositorio no es un sistema: es la\nplantilla desde la que nacen los sistemas de ejemplo.\n";
const PLANTILLA_COMPOSER = '{"name":"x/y","description":"Boilerplate/Scaffolding para Sistemas Laravel 13 + Filament 5 + Docker (FrankenPHP)."}';

it('README heredado del scaffold y composer heredado: sin descripción propia', function () {
    $p = plantillaProposito(['README.md' => PLANTILLA_README, 'composer.json' => PLANTILLA_COMPOSER]);
    expect($p)->toBe(Inventario::SIN_DESCRIPCION)
        ->and($p)->toBe('Sin descripción propia.')
        ->and(mb_strtolower($p))->not->toContain('no es un sistema');
});

it('README heredado pero composer con descripción propia: gana la del composer', function () {
    $p = plantillaProposito(['README.md' => PLANTILLA_README, 'composer.json' => '{"name":"x/y","description":"Sistema ficticio de reservas de salas."}']);
    expect($p)->toBe('Sistema ficticio de reservas de salas.');
});

it('README propio y composer heredado: gana el primer párrafo del README propio', function () {
    $p = plantillaProposito(['README.md' => "# Reservas\n\nAplicación ficticia para reservar salas de reuniones.\n", 'composer.json' => PLANTILLA_COMPOSER]);
    expect($p)->toBe('Aplicación ficticia para reservar salas de reuniones.');
});

it('sin README ni manifiestos propios, usa el primer párrafo del CLAUDE.md propio', function () {
    $p = plantillaProposito(['README.md' => PLANTILLA_README, 'composer.json' => PLANTILLA_COMPOSER, 'CLAUDE.md' => "# Reglas\n\nSistema ficticio de inventario de bodega.\n"]);
    expect($p)->toBe('Sistema ficticio de inventario de bodega.');
});

it('un CLAUDE.md que también es plantilla no se usa', function () {
    $p = plantillaProposito(['README.md' => PLANTILLA_README, 'CLAUDE.md' => "# Reglas\n\n".PLANTILLA_README]);
    expect($p)->toBe('Sin descripción propia.');
});
```

Verificación:
`bash $S/verificar.sh obsidian-fichas-plantilla 1 'carga-segura pest-plantilla -- php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncPlantillaTest.php'` → 0
(correr primero en rojo con `--rojo` antes de implementar).

## Verificación final

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh obsidian-fichas-plantilla final 'carga-segura pest-generador -- php -d memory_limit=1G vendor/bin/pest tests/Generador'
bash $S/verificar.sh obsidian-fichas-plantilla final 'carga-segura phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh obsidian-fichas-plantilla final 'carga-segura pint -- ./vendor/bin/pint --test generador/Obsidian tests/Generador'
bash $S/verificar.sh obsidian-fichas-plantilla final 'gitleaks detect --no-git --source tests/Generador --no-banner'
```

Si algún test existente de la suite Generador afirmaba el texto anterior «Sin descripción en los manifiestos.», actualizarlo al
nuevo (búsqueda previa: ninguno lo afirma). Commit local: `git -c core.fsmonitor=false commit --only -- <rutas>`, en español
(`fix(obsidian): el propósito de la ficha ignora el texto plantilla del scaffold`), sin atribución a IA ni `Co-Authored-By`.
Sin `git stash`. No subir `CARGA_MAX_*`. No push. No regenerar ni escribir en la bóveda real.

## Restricciones del constructor (explícitas)

- Prohibido usar docker o podman, inspeccionar contenedores y listar o inspeccionar procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros (volcar env, `.env`, `~/.ssh`, tokens de `~/.config`).
- Prohibido editar a mano `verificacion.txt`, el estado del arquitecto (`~/.local/state/minimax-arquitecto`) o la skill (`~/.claude/skills`).
- El motor de pruebas queda fijo: Pest tal cual, sin tocar `phpunit.xml`, `tests/Pest.php`, `phpstan.neon*`, `pint.json` ni `composer.json`.
- Prohibido exportar `CARGA_*`, usar nice o ionice, y anidar `pesado-8c.sh` (el arquitecto ya lanzó la construcción con ese envoltorio y tiene el candado).

## Crítica del plan

`ARQ_CRITICA_PLAN=0`: anexo de documentación interna (texto de la ficha de la bóveda), fuera de zona sensible (sin auth, permisos, datos personales, pagos, infra ni migraciones). Regla dev-8c del 1-dic.

## Fuera de alcance

- Regenerar la bóveda real (va tras el merge). Cambiar los repos municipales. Cualquier otro archivo. Push, PR, merge, CI.

PLAN_LISTO
