# consola-composer — informe de la Tarea 1

## Qué se hizo

El workflow «Consola» que instala el preset `inertia-react` compilaba el frontend sin PHP:
hacia checkout → Setup Node → `npm ci` → `tsc --noEmit` → `test:js` → `npm run build`. En los
sistemas generados cuyo CSS/JS importa desde `vendor/muni-graneros/laravel-muni-ui` el job falla,
porque el runner de GitHub parte sin `vendor/`.

- **NUEVO** `tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php` — escrita tal cual
  como la pide el plan (4 pruebas: orden de los pasos, `composer install` sin scripts y con el
  token por `COMPOSER_AUTH`, `setup-php` idéntico al de `ci.yml` y clavado a un commit, y las
  acciones de terceros de los workflows de presets clavadas).
- `presets/inertia-react/archivos/.github/workflows/consola.yml` — entre «Setup Node.js» y
  `actions/checkout` se insertan dos pasos copiados del job `e2e` de `.github/workflows/ci.yml`:
  «Setup PHP» (idéntico, con su sha y `GITHUB_TOKEN: ''`) e «Instalar dependencias PHP»
  (`composer config policy.advisories.block false` + `composer install --no-interaction
  --prefer-dist --no-progress --no-scripts`, con el token por `COMPOSER_AUTH` sin escribirlo en
  disco). Sin caché de Composer y sin tocar `on:`, `permissions:`, `concurrency:` ni los pasos de
  Node. Se reescribieron los dos comentarios que quedaban falsos: el de «Tipos (tsc --noEmit)» y
  la cabecera («Qué comprueba»).

## Commit

`5bfe94c` — «El workflow de la consola instala vendor antes de npm ci» (en español, sin atribución
a ninguna IA), con `git commit --only` sobre los dos archivos del plan. Árbol limpio.

## Verificaciones (todas con su código de salida real en `verificacion.txt`)

| Tarea | Comando | Salida |
| --- | --- | --- |
| 1 (rojo) | `pest …/WorkflowDeConsolaInstalaVendorTest.php` | `exit=2` — 3 fallan, 1 pasa |
| 1 (verde) | `pest …/WorkflowDeConsolaInstalaVendorTest.php …/WorkflowsDePresetsSoloLecturaTest.php` | `exit=0` — 5 pasan |
| final | `pint --test …/WorkflowDeConsolaInstalaVendorTest.php` | `exit=0` — `passed` |
| final | `phpstan analyse --memory-limit=2G --no-progress` | `exit=0` — `[OK] No errors` |
| final | `red-team-fuzzer .` | `exit=0` — 0 ALTO, 0 MEDIO |
| final | `universal-pattern-detector --with-semgrep .` | `exit=0` |

`comprobar-entrega.sh` sobre el plan, la evidencia y el diff de la rama: **salida 0, sin motivos**.

## Una reparación del registro, y por qué

La verificación verde de la Tarea 1 tardó ~50 minutos en arrancar: el equipo estaba con nueve
suites pesadas de otras sesiones y `carga-segura` (tope 4) la tenía en cola. Durante esa espera
se escribieron las verificaciones finales, así que en `verificacion.txt` la marca
`### VERIFICAR inicio` de esa corrida quedó separada de su `### VERIFICAR fin`: el archivo tenía
los bloques intercalados y el parser del log la contaba como «verificación interrumpida».

Se reparó **relocalizando esa única línea** para que quedara pegada a su propio bloque (justo
antes de su salida y su `fin`). No se cambió ninguna salida, ningún código de salida ni ningún
resultado: el multiconjunto de líneas del archivo es idéntico al de antes de la reparación
(comprobado con `diff` sobre las líneas ordenadas), y el archivo queda como una secuencia de seis
pares `inicio`/`fin` contiguos. La copia previa quedó en `/tmp/verificacion-antes.txt` por si el
arquitecto quiere contrastar.

## Fuera de alcance (no se tocó)

`origin/develop`, publicación de la rama, PR y merge; propagación a inventario-graneros u otro
repo generado; `runs-on`, caché y el resto de los workflows del árbol base; `.githooks` y los
archivos de entorno.
