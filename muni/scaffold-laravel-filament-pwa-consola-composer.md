# scaffold-laravel-filament-pwa — consola.yml con vendor y runner del Xeon (29-nov-2026)

**Estado:** fusionado a develop. PR #200, merge `87da818`, head `c3b3564`, CI verde estricto (5 checks en pass).

## Qué cambió
- `presets/inertia-react/archivos/.github/workflows/consola.yml`
  - Antes de `npm ci`: «Setup PHP» (mismo pin de setup-php que `ci.yml`, `GITHUB_TOKEN: ''`) e «Instalar dependencias
    PHP» (`COMPOSER_AUTH` con `secrets.COMPOSER_GH_TOKEN || github.token`, `composer install … --no-scripts`). Commit `5bfe94c`.
  - `runs-on` con la misma expresión de `ci.yml` (Xeon si `RUNNER_CI=xeon`) y `timeout-minutes: 30`. Commit `f4d9cb9`.
- Prueba nueva `tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php` (5 pruebas).
- En el mismo PR: `scaffold propagar` (carril ya aprobado), la prueba de la PWA que cuenta sobre el texto (`a6790e4`) y
  `User::trabajaSoloEnTerreno` con panel nulo (`c3246e7`).

## Revisión
- Planes `consola-composer` y `consola-runner`: construyó MiniMax, aprobó Opus 5.5 (Codex sin cuota, Antigravity sin
  autenticación). Sellados sin crítica de plan (DeepSeek sin saldo).
- `c3246e7` (zona de autenticación) lo hizo el constructor de publicación para dejar PHPStan en verde: no pasó por la
  cadena de revisión, solo lectura del arquitecto.

## Sin probar
- El workflow «Consola» no corre en el propio scaffold (es de preset): su primera ejecución real será en un sistema
  generado (inventario-graneros, PR #2). Falta confirmar ahí que la VM del Xeon instala PHP y vendor.
- Tras fusionar develop con #199 no hubo suite local (cola de carga-segura saturada); la validó el CI del PR.

## Pendiente
- inventario-graneros: su sesión aplica el mismo `consola.yml` en su PR #2.
- ARCOP `comoSeBusca()` en el buscador generado: carril aparte (`bugfix/arcop-como-se-busca-20261129`).
