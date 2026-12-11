# ci-guardia-token — informe de construcción

Plan: `.superpowers/minimax/ci-guardia-token/plan.md` · rama `fix/ci-guardia-token` · base `5d5e82b`.

## Qué se hizo

| Tarea | Qué | Commit |
|---|---|---|
| 2 | `tools/ci/probar-guardia-token.sh` (nuevo, ejecutable): extrae el bloque `if … fi` de la guardia **tal cual está en `ci.yml`** y lo corre en tres escenarios | `1e1056a` |
| 1 | La guardia al final del `run:` de los dos pasos «(push/manual confiable)» de `.github/workflows/ci.yml` | `5467c4b` |

La guardia es la del plan, textual:

```bash
if [ -n "$COMPOSER_GH_TOKEN" ] && grep -rqF -- "$COMPOSER_GH_TOKEN" vendor; then
    echo "::error::El token de Composer quedó dentro de vendor: no se guarda la caché."
    exit 1
fi
```

El diff son 14 líneas: 7 en cada paso. No se tocó ningún otro paso, workflow ni el resto de `ci.yml`
(`git diff --stat` = 1 archivo, 14 inserciones).

## Orden TDD

1. **Tarea 2 primero**, para registrar el rojo: `bash tools/ci/probar-guardia-token.sh` salió **2**
   («no encontré la guardia en ci.yml») — el rojo que el plan anticipaba, porque la guardia todavía no
   estaba en el workflow. Commit `1e1056a`.
2. **Tarea 1 después**: la guardia entra en `ci.yml`. Commit `5467c4b`.
3. Verde de la Tarea 2: el mismo script sale **0** («guardia OK»).

## Evidencia (`verificacion.txt`, con el código de salida real)

| Verificación | Exit |
|---|---|
| T2 (rojo) `bash tools/ci/probar-guardia-token.sh` | 2 (rojo esperado) |
| T1 `actionlint .github/workflows/ci.yml` | 0 |
| T1 `test "$(grep -c …)" -eq 2` (la guardia aparece 2 veces) | 0 |
| T1 `bash tools/ci/probar-guardia-token.sh` | 0 |
| T2 `bash tools/ci/probar-guardia-token.sh` | 0 |
| final `actionlint … && bash tools/ci/probar-guardia-token.sh && shellcheck tools/ci/probar-guardia-token.sh` | 0 |
| final `red-team-fuzzer .` (2 archivos analizados) | 0 |
| final `universal-pattern-detector --with-semgrep .` | 0 |
| final `universal-pattern-detector --with-semgrep .github/workflows/ci.yml` | 0 |
| final `universal-pattern-detector --with-semgrep tools/ci/probar-guardia-token.sh` | 0 |
| final `bash /tmp/sim-guardia-token.sh "$PWD"` (simulación end-to-end) | 0 |

## Comprobaciones que van más allá del plan

**Simulación end-to-end del paso** (`/tmp/sim-guardia-token.sh`, archivo de esta corrida, **no** commiteado):
corre el `run:` COMPLETO del paso con las reglas de shell reales de Actions (`bash -e {0}`) y un
`composer` simulado que deja el token dentro de `vendor`:

- sin token dentro de `vendor` → el paso sale **0** (no rompe el paso sano);
- con el token dentro de `vendor` → el paso sale **1**, con el mensaje `::error::` y **sin** que el
  token aparezca en la salida.

El test del plan extrae solo el bloque `if`; esta simulación comprueba el paso entero, que es donde
vive la propiedad que importa: al fallar el paso, `actions/cache` no guarda la caché de `vendor`.

**Tests del repo que afirman sobre `ci.yml`**: no hay `vendor/` en este worktree, así que no se pudo
correr Pest; se replicaron sus aserciones una por una contra el `ci.yml` nuevo:

- `tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php` → **siguen en verde**. Es el que más
  riesgo tenía: mira una ventana de 8 líneas alrededor de cada `composer config policy.advisories.block
  false`, y mi inserción de 7 líneas desplaza esa ventana. Las 4 ocurrencias (123, 138, 291, 306)
  siguen con el comentario que las explica dentro de la ventana.
- `tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php` → el job `tests` sigue con
  `setup-node` (índice 2) antes de `Pest` (índice 11); no agregué ni moví pasos.
- `tests/Feature/PuertaDeAccesibilidadCiTest.php` → mira el job `e2e:`, que no toqué.
- `tests/Feature/WorkflowDeDespliegueTest.php` → lee `desplegar.yml` y `migrar.yml`, no `ci.yml`.

El YAML se validó con un parser real (`yaml.safe_load`): 4 jobs, los dos pasos modificados con la
guardia al final del `run:`.

## Límites que conviene saber

- **`universal-pattern-detector` no cubre `.yml` ni `.sh`**: su lista de extensiones es
  `{'.php','.ts','.js','.jsx','.tsx','.py','.go','.rs'}`, así que sobre este diff reporta «0 archivos
  analizados». No es un diff limpio: es un archivo fuera de su alcance. Por eso se pasó también
  archivo por archivo (mismo 0) y el que sí leyó los dos archivos fue `red-team-fuzzer` (2 archivos,
  0 hallazgos). La cobertura real de este cambio la dan `actionlint`, `shellcheck` y la simulación
  end-to-end.
- **No se corrió la suite Pest completa**: este worktree no tiene `vendor/` y el cambio no toca PHP
  ni JS (solo un workflow y un script de shell). Lo anterior cubre los tests que sí leen `ci.yml`.
- La guardia **no** aplica a los pasos «(PR sin secretos)»: las PR nunca reciben el token, y el plan
  los deja fuera a propósito.

## Sin push

El plan lo dice: el cambio va en un PR aparte, después de #147. Nada se subió ni se fusionó.

## Revisión de seguridad automática (hook) — hallazgo evaluado

El hook marcó **MEDIUM · Command Injection / Dynamic Code Evaluation** en
`tools/ci/probar-guardia-token.sh`, por el `bash -c "set -e; $bloque"` donde `$bloque` es texto
sacado de `ci.yml`. Se evaluó y **se decidió no cambiar el archivo**, por esto:

1. **El texto no viene de una fuente externa.** `raiz` se deriva de `$0` (`dirname "$0"/../..`), así que
   el `ci.yml` que se extrae es **siempre el del mismo checkout donde vive el script**. No hay
   entrada de red, ni variable de entorno, ni ruta parametrizable: el origen es el propio repo.
2. **No hay frontera de privilegio que cruzar.** El script también es un archivo del repo. Quien
   pueda escribir dentro de `ci.yml` puede escribir dentro de `tools/ci/probar-guardia-token.sh` (o en
   cualquier `.php` del repo) y obtener ejecución directa, sin necesitar el truco de la extracción. La
   extracción no le da a un atacante ninguna capacidad que no tuviera antes.
3. **Lo que sí es cierto, y es regla general del repo**: correr herramientas de un checkout en la
   máquina de alguien es ejecutar código del repo. El script corre el bloque con el entorno del
   usuario (HOME, PATH, credenciales). La práctica ya establecida en este repo para eso es correr la
   suite en un contenedor (`make test`, `tools/dev/test-aislado.sh`), que es lo que el plan no pide
   para esta comprobación puntual y local.

**Por qué no se aplicó el arreglo sugerido** (mover la guardia a `tools/ci/guardia-token.sh` y que
`ci.yml` la invoque): contradice dos criterios de aceptación sellados del plan — «agregar exactamente»
el bloque inline en `ci.yml` y «la guardia se prueba fuera del workflow con **el mismo texto que
quedó en `ci.yml`»». Con el arreglo, el test probaría el script y no el texto que CI ejecuta, que es
justo la propiedad que este trabajo quiere garantizar. El bloque inline además deja la guardia a la
vista en el workflow, que es donde se lee y se audita.

Riesgo residual, asumido a conciencia: quien corra este script sobre un checkout que no sea de
confianza ejecuta código de ese checkout. Es la misma regla que aplica a cualquier `./vendor/bin/pest`
sobre una rama ajena, y no es específico de este script.
