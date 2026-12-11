# Plan org-hefesto-spa (hefesto-portal): destrabar el CD tras mover el repo a Hefesto-spa

## Datos de cliente: no

## Diagnóstico
- El repo pasó de `buguenocesar92/hefesto-portal` a `Hefesto-spa/hefesto-portal` (3-dic, decisión de César vía Brain).
- `.github/workflows/desplegar.yml:48` y `.github/workflows/migrar.yml:40` tienen `if: github.repository == 'buguenocesar92/hefesto-portal' && …`: desde la transferencia los jobs se saltan y no hay despliegue.
- `.github/workflows/ci.yml:188` hace checkout de `buguenocesar92/hefesto-registro` (también movido a `Hefesto-spa/hefesto-registro`); funciona solo por la redirección de GitHub.
- Textos con el dueño viejo: `ci.yml:79` (comentario) y `ci.yml:181` (mensaje de error del token).
- `tests/Feature/WorkflowDeDespliegueTest.php:141` exige la cadena vieja.
- Se mantiene el repositorio completo en la condición (no `repository_owner`): otro repo de la org con una copia del workflow no debe desplegar en la isla.

## Patrones de diseño (Refactoring Guru)
¿Amerita un patrón? No. Es un cambio de configuración (literal del dueño del repositorio en condiciones de workflow, rutas de checkout y documentación); no hay lógica nueva que se beneficie de un patrón. Introducir una abstracción (por ejemplo, una variable de repositorio para el dueño) agregaría indirección sin ganancia y debilitaría el candado por repositorio exacto.

## Tarea 1: condición de despliegue y checkout con el dueño nuevo
Test primero (rojo): en `tests/Feature/WorkflowDeDespliegueTest.php:141` cambiar la cadena esperada a `"github.repository == 'Hefesto-spa/hefesto-portal'"`. Agregar en el mismo archivo un test:
```php
it('hace checkout de hefesto-registro desde Hefesto-spa', function () {
    $ci = file_get_contents(base_path('.github/workflows/ci.yml'));
    expect($ci)->toContain('repository: Hefesto-spa/hefesto-registro')
        ->and($ci)->not->toContain('buguenocesar92');
});
```
Implementación:
- `desplegar.yml:48` y `migrar.yml:40`: `buguenocesar92/hefesto-portal` → `Hefesto-spa/hefesto-portal`. El resto de la condición no cambia.
- `ci.yml:188`: `repository: Hefesto-spa/hefesto-registro`. `ci.yml:79` y `ci.yml:181`: `buguenocesar92/hefesto-registro` → `Hefesto-spa/hefesto-registro`; en el mensaje de :181 el token puede ser el secret de organización.
Verificación (sin vendor en el worktree; Pest corre en el CI del PR):
- `! git grep -n buguenocesar92 -- .github/workflows tests/Feature/WorkflowDeDespliegueTest.php`
- `git grep -c "github.repository == 'Hefesto-spa/hefesto-portal'" -- .github/workflows/desplegar.yml .github/workflows/migrar.yml` (1 en cada uno)
- `php -l tests/Feature/WorkflowDeDespliegueTest.php`
- `python3 -c "import yaml,sys;[yaml.safe_load(open(f)) for f in sys.argv[1:]]" .github/workflows/ci.yml .github/workflows/desplegar.yml .github/workflows/migrar.yml`

## Fuera de alcance
- `resources/views/sitio/partials/experience.blade.php:60` (enlace al perfil personal de GitHub: es contenido, no infraestructura).
- `tests/Feature/RunnerDeCiSegunCuotaTest.php`, composer, imágenes, secretos, environments y runners.
- No usar docker ni gh. No tocar `.env` ni `.githooks`. Commit con `git -c core.fsmonitor=false commit --only -- <rutas>` (sin hooksPath=/dev/null).

## Crítica y excepción
Crítica: Codex, solo lectura, 4-dic. Archivo `critica-codex.txt` junto a este plan, con su veredicto literal «VEREDICTO: OBJECIONES». Excepción autorizada por Brain: agy sin sesión, 4-dic (Copilot no responde, DeepSeek 402). Se sella con ARQ_CRITICA_PLAN=0 después de incorporar las objeciones de abajo.
Construcción (opción B, Brain 4-dic): Codex en sandbox escribe el código, sin red; un script determinista corre los verificar.sh y commitea por tarea. Antes de cada commit: `git status --porcelain` y `git diff --stat`, con solo rutas de este plan.
Nota del arquitecto: una primera versión de estas enmiendas no llegó al archivo por un error del script del arquitecto. La primera pasada de construcción trabajó sobre el plan sin ellas; su resultado queda en el working tree y se corrige con estas enmiendas.
Las enmiendas de abajo MANDAN sobre el texto anterior, incluidos los comandos de verificación.

## Enmiendas por la crítica de Codex (4-dic)
1. Alcance: también `README-despliegue.md` (196-198 y toda mención de `buguenocesar92/hefesto-portal` o `buguenocesar92/hefesto-registro`) pasa a Hefesto-spa.
2. No se activa ningún despliegue: el cambio va a develop. El coordinador comprueba runner, environment, variable y deploy key antes de cualquier release; queda fuera del constructor.
3. El mensaje de error de `ci.yml:181` pide un fine-grained con `Contents: read` sobre `Hefesto-spa/hefesto-registro`, sin otro alcance. No nombra ningún token concreto.
4. El test (`tests/Feature/WorkflowDeDespliegueTest.php`) parsea `ci.yml` con `Symfony\Component\Yaml\Yaml::parseFile`, busca el paso `uses: actions/checkout@…` con `with.path === '.hefesto-registro-ci'` y afirma `with.repository === 'Hefesto-spa/hefesto-registro'`; además afirma `not->toContain('buguenocesar92')` sobre ci.yml. Esa aserción negativa es la única línea del test con el literal.
5. `.github/actionlint.yaml` no existe: se crea con `self-hosted-runner: labels:` con `isla-portal` y cualquier otra etiqueta propia que usen ci.yml, desplegar.yml o migrar.yml.
Verificación de la Tarea 1 (reemplaza a la anterior):
- `! git grep -n buguenocesar92 -- .github/workflows README-despliegue.md`
- `test "$(git grep -c buguenocesar92 -- tests/Feature/WorkflowDeDespliegueTest.php | cut -d: -f2)" = 1`
- `test "$(git grep -l "github.repository == 'Hefesto-spa/hefesto-portal'" -- .github/workflows/desplegar.yml .github/workflows/migrar.yml | wc -l)" = 2`
- `php -l tests/Feature/WorkflowDeDespliegueTest.php`
- `actionlint .github/workflows/ci.yml .github/workflows/desplegar.yml .github/workflows/migrar.yml`
- Pest de WorkflowDeDespliegueTest corre en el CI del PR (sin vendor en el worktree); el coordinador lo exige por nombre en el final remoto.

## Re-evidencia (4-dic)
Slug solo de evidencia: el código ya está commiteado en la rama; las verificaciones de org-hefesto-spa se rehacen aquí con los comandos vigentes de las enmiendas, porque el registro anterior conserva comandos reemplazados en rojo. Sin cambios de código.

PLAN_LISTO
