# Informe de la ronda — `scaffold-propagar`

Rondas 3 y 4. La ronda 2 pidió CAMBIOS por compuertas mecánicas; la ronda 3 (Codex)
pidió CAMBIOS por SIETE defectos de código. Todo lo de estas rondas está en
`verificacion.txt` con su código de salida real.

## Ronda 2: las compuertas mecánicas

`revision-2.md` no señalaba un defecto del código: señalaba cinco huecos de la
**evidencia**. La compuerta de entrega (`comprobar-entrega.sh`) los reproduce
exactos:

1. Verificación en rojo (tarea 3): `./vendor/bin/pest tests/Feature/IngresoDelOperadorDeTerrenoTest.php`
2. Verificación en rojo (tarea 9): `./vendor/bin/pest tests/Generador --exclude-group=lento && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
3. Tarea 9 sin verificación en verde.
4. Falta el escáner `red-team-fuzzer` con salida 0.
5. Falta el escáner `universal-pattern-detector` con salida 0.

### Por qué estaban en rojo (la causa era del entorno, no del código)

**Tarea 3.** El test ya pasaba: la evidencia era la que había quedado vieja. El
código de `IngresoDelOperadorDeTerrenoTest` ya registraba la ruta `terreno.escaner`
y refrescaba la tabla de nombres (`Route::getRoutes()->refreshNameLookups()`), que
es lo que hace que `Route::has()` la vea. La corrida registrada era de antes de ese
cambio.

**Tarea 9.** El fallo era `ElProyectoGeneradoTraePwaYTiempoRealTest`: «The lock file
is not up to date with the latest changes in composer.json». La causa es la versión
de Composer del host:

- El lock del scaffold se regeneró con **Composer 2.11** (lo dice el commit
  `72ff7d1`), y el host tiene **2.8.9**: las dos versiones no calculan el mismo
  `content-hash` del lock, así que `composer validate` dice que el lock está
  desfasado aunque esté bien.
- Con Composer 2.11.3 en el `PATH`, `composer validate` dice `./composer.json is
  valid` y el test pasa.
- `composer.json` y `composer.lock` **no están tocados por esta rama**
  (`git diff 4a4ead8..HEAD -- composer.json composer.lock` sale vacío): el
  desfasado es del entorno, no de este trabajo.

Las dos corridas se hicieron con `PATH="/tmp/propagar-tools/bin:$HOME/.nvm/versions/node/v24.22.0/bin:$PATH"`
(Composer 2.11.3 y npm 11.19.1). **El comando registrado es el del plan, sin tocar**:
lo que cambia es el entorno, y por eso es honesto repetir la misma orden.

## Ronda 3: los siete defectos de código (Codex)

| # | Hallazgo | Arreglo | Test que lo cubre |
|---|---|---|---|
| 1 | La línea imprimible del PR no escapaba sus argumentos: un `--worktrees` con `$()` o backticks quedaba vivo al copiarla | `escapeshellarg()` en cada valor dinámico de `lineaDelComandoDelPr()` | `PropagadorTest`: corre la línea con un `gh` de mentira y comprueba que el valor llega **literal** y que no se ejecutó el `$(…)` |
| 2 | `git commit --only` recibía rutas crudas: `--` corta las opciones, no la magia de pathspec (`*`, `?`, `[]`, `:(…)`) | `Git` ahora pasa `--literal-pathspecs` en **todas** las llamadas y `Git::pathspec()` devuelve la ruta tal cual (escapar con barras no alcanzaba: la barra es un carácter más del nombre y el `:(…)` seguía siendo magia) | `GitTest`: un archivo con `*` en el nombre y otro con `:(top)` al principio; `PropagadorTest`: la propagación de un archivo con `*` |
| 3 | `--fecha` se concatenaba sin validar: `foo` armaba una rama `chore/scaffold-sync-foo` | `Propagador::validarLaFecha()`: ocho dígitos y un día que exista, **antes** del plan y de tocar el repositorio | `PropagadorTest`: `--fecha=foo` y `--fecha=20261332` fallan y no dejan rama ni worktree |
| 4 | El aplicador del terreno daba por declarada la PWA con que la ruta **apareciera** en el `vite.config.js`: una mención en un comentario lo dejaba sin entrada, y el panel respondía 500 en producción | `App\Support\EntradasDeVite`: se lee el arreglo `input` del plugin de Laravel, ignorando comentarios. El aplicador pregunta por la ENTRADA, no por la mención | `LaPwaDelPanelEsUnaEntradaDeViteTest`: un `vite.config.js` que sólo nombra la PWA en un comentario |
| 5 | El candado de Vite ignoraba los literales con comillas dobles y daba por válida una ruta comentada (`toContain` sobre el archivo entero) | El candado compara contra las ENTRADAS, y `rutasPedidasEn()` detecta las dos formas de comillas en `Vite::asset()` y `@vite()` | `EntradasDeViteTest`: comillas dobles, `@vite([…])` y la ruta comentada |
| 6 | El caso del archivo borrado sólo probaba la clasificación, no que no se borrara a ciegas ni qué quedó en la rama | El test afirma el contenido del worktree **y** el de la rama, según si fue conflicto (marcadores y las dos versiones) o rechazo (el archivo intacto, en los dos lados) | `PropagadorTest`: el caso del archivo borrado |
| 7 | La tarea 9 no registraba `pint --test` ni la comprobación del directorio de pruebas; y quedó un temporal de la corrida de vitest | El temporal se borró; la corrida de vitest ahora **se limpia sola** (crea su sandbox, corre y lo borra); se registran `pint --test` y el directorio vacío | Los registros de `verificacion.txt` de la tarea 2, la 9 y `final` |

Cada test nuevo se comprobó **en rojo antes del arreglo**: se revirtieron los tres
cambios del propagador (`--literal-pathspecs`, el escapado y la validación de la
fecha) y los tests correspondientes fallaron; y se revirtió el aplicador a
`str_contains` y el test de la mención en un comentario falló.

## La ronda 4 fue una carrera, no un defecto

`revision-4.md` dijo «Verificación interrumpida (tarea 9): `php vendor/bin/pest
--exclude-group=lento`». La compuerta lee `verificacion.txt` mientras corre, y
en ese momento estaba escribiendo ese mismo bloque: vio la marca de «inicio» y
todavía no la de «fin». Al terminar la corrida, el bloque quedó cerrado con
`exit=0` y la compuerta vuelve a salir **0**.

La moraleja: **no corras verificaciones mientras la revisión está mirando**.
La revisión lee el archivo a mitad de camino y ve un bloque cortado.

## La ronda 5 no pudo arrancar: no hay cuota de arquitecto

`claude-arquitecto.sh revisar` salió **6** («nadie en la cadena tiene cuota»):
codex y claude-opus estaban en enfriamiento de 30 minutos, y copilot en 10. No
es un defecto del trabajo: es cuota. Se relanzó la revisión esperando a que
venciera el enfriamiento.

Mientras tanto, la compuerta de entrega —que no gasta modelo— sale **0**, la
suite completa del repo está en verde y todo está commiteado.

## Verificaciones de estas rondas

| Tarea | Comando | Salida |
|---|---|---|
| 1 | `./vendor/bin/pest tests/Generador --filter="Vite|Anclajes"` | 0 (23 pruebas) |
| 1 | `php vendor/bin/pest tests/Feature/EntradasDeViteTest.php --compact` | 0 (4 pruebas) |
| 2 | vitest del `Escaner.test.tsx` (sandbox que se borra solo) | 0 (2 pruebas) |
| 3 | `./vendor/bin/pest tests/Feature` | 0 (936 pruebas, 5 skipped) |
| 4 | `./vendor/bin/pest tests/Generador/Propagacion/FiltroTest.php tests/Generador/Propagacion/GitTest.php` | 0 (20 pruebas) |
| 6 | `./vendor/bin/pest tests/Generador/Propagacion` | 0 (53 pruebas) |
| 7 | `./vendor/bin/pest tests/Generador/Propagacion/ComandoPropagarTest.php` | 0 (8 pruebas) |
| 9 | `./vendor/bin/pest tests/Generador --exclude-group=lento && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` | 0 (468 pruebas; PHPStan sin errores) |
| 9 | `./vendor/bin/pint --test` | 0 |
| 9 | `php vendor/bin/pest tests/Generador --group=lento && php vendor/bin/pest tests/Unit` | 0 (6 + 185 pruebas) |
| 9 | el directorio `~/ai-worktrees/_pruebas-propagar` quedó vacío | 0 |
| final | `red-team-fuzzer .` | 0 (0 ALTO, 0 MEDIO) |
| final | `universal-pattern-detector --with-semgrep .` | 0 (0 ALTO, 1 MEDIO, 16 BAJO) |

La compuerta de entrega (`comprobar-entrega.sh`) sale **0** con estos archivos.

## Lo que queda, y por qué no se tocó

- **El MEDIO de semgrep** (`tools/aplicar-frontend-terreno.php:669`): es el
  `exec(sprintf('cd %s && npm install …', escapeshellarg($dest)))` que YA estaba
  antes de esta rama — el valor va con `escapeshellarg`. No lo introduce este
  trabajo y está fuera del alcance del plan.
- **Los 16 BAJO**: métodos de 50-87 líneas y constructores con 5-14 parámetros.
  Los que se pueden quitar sin meter un patrón nuevo se quitaron (los de
  `Propagador` y el del lector de entradas). Los que quedan son los value objects
  que el plan pide (`Opciones`, `Resultado`, `EntradaDelPlan`), el `switch` interno
  del `Filtro` —que es justamente el Strategy que el plan evalúa— y archivos ports
  del scaffold (`Escaner.tsx`, `aplicar-frontend-terreno.php`).
- **La batería de `tests/Feature` completa** se corrió (936 pruebas). La de
  `tests/Generador` con el grupo `lento` también (6 pruebas), aparte.
