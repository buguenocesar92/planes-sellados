# Plan — ci-dependabot-sin-xeon

- Repo: hefesto-scaffold (Hefesto, cuenta personal). Worktree `~/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon`,
  rama `fix/ci-dependabot-sin-xeon`, desde `origin/develop a62d497a`.
- Encargo: coordinador de Hefesto (dev-8a vía dev-86), 2-dic. César apagó el CI/CD del Xeon («nada de carga en este
  xeon nunca más, todo por github»). Los sistemas generados no deben traer la cláusula que manda las PR de
  dependabot al Xeon (`|| github.actor == 'dependabot[bot]'` junto al conmutador `RUNNER_CI`/`xeon`).

## Diagnóstico

1. **La cláusula no está hoy en el scaffold.** `git grep "dependabot\[bot\]"` sobre `origin/develop` solo
   encuentra el comentario de `tests/Generador/CiDelNucleoTest.php:22`, que explica por qué NO se usa. Ningún
   workflow propio (`.github/workflows/*.yml`) ni de preset (`presets/*/archivos/**/.github/workflows/*.yml`) la
   contiene. Sí existía en sistemas generados antes y en otros repos del ecosistema.
2. **Lo que viaja a un proyecto generado:** `generador/Consola/ComandoNew.php` copia el árbol del scaffold (menos
   `generador/Operaciones/Exclusiones.php`), incluidos los workflows de `.github/workflows/`, y cada preset agrega
   los suyos desde `presets/<preset>/archivos/` (hoy: `astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml`,
   `terreno/archivos/.github/workflows/terreno-cloudflare-pages.yml`,
   `python-fastapi/archivos/services/automation/.github/workflows/python-fastapi.yml`). Algunas herramientas
   reescriben workflows al aplicar opciones (`tools/aplicar-motor-db.php`, `tools/aplicar-frontend-astro-react.php`).
3. **Qué falta:** un candado. `CiDelNucleoTest.php:76-80` ya exige el `runs-on` exacto (sin dependabot) en los 14
   workflows propios listados en `WORKFLOWS_HOSPEDADOS`, pero no cubre workflows fuera de esa lista, ni los de los
   presets, ni las condiciones `if:` de los jobs, ni el código que genera o reescribe workflows.
4. **Sin rojo posible:** como la cláusula no existe, el test pasa al escribirlo. El rojo se demuestra con un caso
   unitario sobre un YAML de ejemplo (abajo), no sobre el árbol.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un test de candado que recorre archivos y aplica una
  expresión; no hay variantes ni acoplamiento que justifiquen un patrón.

## Reglas para el constructor

- **Entorno (2-dic):** en el Xeon no hay carga. Prohibido en local: `docker`, `tools/dev/test-aislado.sh`, `pest`,
  `phpstan`, `pint`, `composer`, `npm`, `~/bin/carga-segura` y cualquier build. El PHP del host es 8.4 (el proyecto
  exige 8.5) y no hay `vendor/`. Solo editar, `php -l` (sintaxis compatible con 8.4), `git` y los escáneres de la
  verificación final. Los tests corren en el CI del PR en GitHub.
- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando con `$S`.
- Commit con `git commit --only -- <rutas>`, en español, sin `Co-Authored-By` ni atribución a una IA. Nada de push:
  el PR lo abre el arquitecto.
- Registrar cada verificación con `bash $S/verificar.sh ci-dependabot-sin-xeon <N|final> '<comando literal>'`.
  Prohibido editar `verificacion.txt` a mano.
- Si encuentras la cláusula en algún archivo rastreado (contra lo que dice el diagnóstico), quítala dejando el
  `runs-on` igual a `RUNS_ON_CONMUTABLE` de `CiDelNucleoTest.php:26` y dilo en el commit.

## Tarea 1 — Candado: ningún workflow que viaja a un proyecto generado manda dependabot al Xeon

Archivos: `tests/Generador/CiSinDependabotAlXeonTest.php` (nuevo). Nada más, salvo lo que diga la última regla.

Diseño:
- Recorre con `Symfony\Component\Finder\Finder` (como `tests/Generador/CiDelNucleoTest.php`), desde `base_path()`:
  (a) `.github/workflows/*.yml|*.yaml`; (b) todo archivo `*.yml|*.yaml` bajo `presets/` cuya ruta contenga
  `/.github/workflows/`; (c) los archivos `*.php`, `*.sh`, `*.stub` bajo `generador/`, `tools/` y `presets/`
  (código que escribe o reescribe workflows). Excluye `vendor` y `node_modules`.
- Función `clausulasDependabotAlXeon(string $contenido): list<int>` (nombre único en la suite: comprobar con
  `grep -rn 'function clausulasDependabotAlXeon' tests/`): devuelve los números de línea (desde 1) de cada línea que
  contenga `dependabot[bot]` **y**, en esa misma línea, `runs-on`, `RUNNER_CI`, `xeon` o `self-hosted` (sin
  importar mayúsculas). Además, en archivos YAML (a) y (b), parsea con `Symfony\Component\Yaml\Yaml::parse` y marca
  cualquier job cuyo `runs-on` (cadena o lista convertida a texto) contenga `dependabot`; esos se informan como
  «job <nombre>».
- El mensaje de fallo dice ruta relativa y línea o job; nada más.

Test de aceptación (copiar tal cual; las funciones auxiliares son del propio archivo):

```php
<?php

declare(strict_types=1);

it('detecta la cláusula que manda dependabot al Xeon en un runs-on de ejemplo', function () {
    $yaml = <<<'YAML'
    jobs:
      pest:
        runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
        steps: []
    YAML;

    expect(clausulasDependabotAlXeon($yaml))->toBe([3]);
});

it('no marca menciones de dependabot que no deciden el runner', function () {
    $yaml = <<<'YAML'
    # Las PR de dependabot[bot] no reciben secretos.
    jobs:
      pest:
        if: github.actor != 'dependabot[bot]'
        runs-on: ubuntu-24.04
    YAML;

    expect(clausulasDependabotAlXeon($yaml))->toBe([]);
});

it('ningún workflow ni generador del scaffold manda las PR de dependabot al Xeon', function () {
    expect(hallazgosDependabotAlXeonEnElArbol())->toBe([]);
});
```

`hallazgosDependabotAlXeonEnElArbol(): list<string>` devuelve entradas `"<ruta relativa>:<línea>"` o
`"<ruta relativa>: job <nombre>"`. Comprobar también que su nombre no existe ya en `tests/`.

Verificación (local, solo sintaxis):
1. `bash $S/verificar.sh ci-dependabot-sin-xeon 1 'php -l tests/Generador/CiSinDependabotAlXeonTest.php && git diff --check HEAD'`

Además, para el informe: `git grep -n "dependabot\[bot\]"` (el constructor pega la salida en el mensaje del commit).

## Verificación final

En local, con `bash $S/verificar.sh ci-dependabot-sin-xeon final '<cmd>'`, salida 0:
1. `red-team-fuzzer .`
2. `universal-pattern-detector --with-semgrep .`

Después el arquitecto empuja, abre el PR a `develop` y registra
`gh pr checks <N> --watch --fail-fast -R buguenocesar92/hefesto-scaffold` (pass/skipping, `headRefOid` = HEAD).
Fallos ajenos conocidos en `develop` (composer audit de Filament, que arregla #178; gitleaks sobre la historia,
asignado a otra sesión): el arquitecto los distingue en el log y los informa, no los arregla este plan.

## Fuera de alcance

- Sistemas ya generados y otros repos del ecosistema que tengan la cláusula: los arregla el carril de cada repo.
- Quitar el conmutador `RUNNER_CI` entero de los workflows (decisión aparte; hoy `RUNNER_CI=github` lo deja en
  GitHub).
- Generar un proyecto completo en el test: los workflows de un proyecto generado son copia de las fuentes que este
  test recorre (scaffold + presets + herramientas que los reescriben), y generar uno cuesta minutos de CI sin
  agregar cobertura sobre esta regla.

## Excepción de crítica

ARQ_CRITICA_PLAN=0: la cadena automática no tuvo crítico disponible (Copilot y DeepSeek fueron omitidos por sus
compuertas), y el crítico directo de Antigravity no respondió dentro de la ventana operativa; se intentó con
`gemini-4-neon-high` mediante `agy2 --model ... --print` y se interrumpió tras múltiples esperas sin salida.
El plan conserva su crítica mecánica y se sella por la autorización explícita del encargo.

Reintento del 11-dic-2026 (mismo criterio, sin cambio en el plan): el crítico directo de Antigravity se llamó
bajo `flock ~/.cache/agy1.turno`, primero con `agy2` (cuenta 2) y después con `agy` (cuenta 1), con
`gemini-4-neon-high`, `gemini-4-carbon-high` y `gemini-4-hydrogen-high`: las dos cuentas respondieron
`429 RESOURCE_EXHAUSTED — Individual quota reached` (restablecimiento en ~52 h 30 m). No hay crítico de otra
casa disponible hoy; el plan conserva su crítica mecánica y se sella con `ARQ_CRITICA_PLAN=0` y este porqué.

## Nota de la base y del diff que se revisa

- Base de la revisión: `a62d497a`, el `origin/develop` del que sale la rama que declara este plan. Con esa base
  el diff incluye el entregable del plan (los dos commits que tocan
  `tests/Generador/CiSinDependabotAlXeonTest.php`).
- El diff `base..HEAD` incluye además el *merge* de `develop` que el arquitecto hizo en la rama el 6-dic
  (718 archivos de `develop`, ya revisados y mergeados por otras sesiones; entre ellos, el arreglo de
  `tests/Generador/CiHospedadoSinXeonTest.php` que excluye a este test del candado del Xeon). No son cambios de
  este carril.
- `HEAD` local = `e6e2554` = `headRefOid` del PR #187 (ya MERGED): es lo que exige el comando de verificación
  final, que compara el HEAD local con el commit que validó la CI. La rama local estaba atrás, en `393e941a`, y se
  puso al día con `git merge --ff-only origin/fix/ci-dependabot-sin-xeon`.

PLAN_LISTO
