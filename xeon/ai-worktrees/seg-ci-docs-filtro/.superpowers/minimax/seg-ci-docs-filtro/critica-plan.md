Revisé el plan contra el código real. Lo que está bien:

- Las rutas y líneas citadas existen: `cambios-por-ruta.sh:15`, `ci.yml:26-34`, `FiltrosPorRutaDelCiTest.php:181/185/516`.
- Los nuevos casos `zc`–`zh` dan lo que el plan espera con la lógica de prefijos de `cambios-por-ruta.sh:91-98`.
- El rojo de 4 está bien contado.
- `Yaml::parseFile` deja la clave `on` como texto, así que `$workflow['on']` funciona.

Encontré estas objeciones:

1. **El candado no escanea `database/`, y el job E2E siembra la base.** `ci.yml` corre `php artisan migrate --force --seed` (pasos 783–792, según la lectura de un subagente) antes de las E2E. Un seeder o una migración que lea `docs/` haría que las E2E dependan de `docs/`, y ni el candado ni el grep del Diagnóstico (plan:18) lo verían. Tampoco cubren `lang/` ni los archivos de configuración sueltos de la raíz (`postcss.config.js`, `tsconfig.json`, `composer.json`). La lista de extensiones (plan:100, :132) excluye `.css`, así que un `@source '../../docs/…'` en `resources/css/*.css` cambiaría el bundle que mide la E2E sin que nadie lo detecte.
   **Corrección:** en `filtrosPorRutaCiCodigoDelE2eYLaApp()` el arreglo de directorios pasa a `['e2e', 'app', 'routes', 'config', 'bootstrap', 'resources', 'database', 'lang']`. Las dos regex de extensión (plan:100 y plan:132) quedan así: `/\.(php|ts|tsx|mts|cts|mjs|cjs|js|json|css)$/`. Los archivos sueltos pasan a `[...glob($raiz.'/vite*.config.*') ?: [], ...glob($raiz.'/postcss.config.*') ?: [], ...glob($raiz.'/tsconfig*.json') ?: [], $raiz.'/package.json', $raiz.'/composer.json']`. Antes de sellar, el arquitecto repite su grep del Diagnóstico con esos mismos directorios y extensiones, y anota el resultado.

2. **El Diagnóstico afirma algo incompleto: `docs/` sí entra al build.** `resources/css/app.css:1` es `@import 'tailwindcss';` sin `source(none)`, a diferencia de `publico.css:16`. Tailwind 4 detecta las fuentes solo desde la raíz del proyecto, así que también lee `docs/**/*.md`. Un cambio de documentación cambia el CSS que construye el job `e2e` (`npm run build`). Que nada «nombre `docs`» no basta para eximirlo.
   **Corrección:** agregar al Diagnóstico y al cuerpo del commit que `app.css` detecta fuentes automáticamente y por eso lee `docs/`. Dejar escrito por qué se acepta: solo agrega utilidades que ninguna vista usa y no altera la cascada de las clases usadas. Agregar a «Fuera de alcance»: «`source(none)` en `app.css`».

3. **El comando de verificación puede pasarle archivos que no son PHP a Pest** (plan:195 y :215). `grep -rlE "ci\.yml" tests/` devuelve cualquier archivo, también `tests/js/*.js`, `.sh` o fixtures. Pest incluiría un `.js` como si fuera un test PHP.
   **Corrección:** usar `$(grep -rlE --include='*Test.php' "ci\.yml" tests/ | sort -u | tr "\n" " ")` en los dos sitios.

4. **No dice qué hacer si falla un test de otro archivo que lee `ci.yml`.** La verificación final corre todos los tests que nombran `ci.yml` (`ReleaseSinRepetirLaSuiteTest`, `CiEnParaleloTest`, `RunnersPropiosDelCiTest` y otros). Si alguno fija el `paths-ignore` de `pull_request`, el constructor no tiene salida: el chequeo de alcance (plan:219) prohíbe tocar un cuarto archivo, y el plan no dice si arreglarlo o detenerse.
   **Corrección:** agregar en «Verificación de la tarea»: «Si falla un test que no sea `FiltrosPorRutaDelCiTest.php`, se escribe `bloqueo.md` con la salida y se detiene; no se edita ningún otro archivo». Además, el arquitecto debería listar antes de sellar qué tests leen `$workflow['on']['pull_request']`. Yo no pude correr grep en esta sesión.

5. **Un spec del CI podría leer `docs/` a través de un helper del manual sin que el candado lo vea.** Se eximen por prefijo `e2e/manual/` y `e2e/build-*.mjs` (plan:97). Si un spec de `e2e/tests/` importa un helper de `e2e/manual/` que lee `docs/`, el candado no lo detecta.
   **Corrección:** en `filtrosPorRutaCiCodigoQueNombraDocs`, para los archivos no eximidos, agregar un hallazgo cuando una línea calce `/from\s+['"][^'"]*(?:\/manual\/|build-(?:manual|video))/` o `/import\(\s*['"][^'"]*\/manual\//`. Sumar un control sintético `'e2e/tests/g.spec.ts' => "import { x } from '../manual/util';"` a la lista esperada.

6. **No justifica por qué excluye los `*.test.*` y `*.vitest.*` del escaneo** (plan:100). Solo es seguro si Vitest no corre en el job `e2e`, que es el que se salta con `e2e=false`. En los pasos de ese job que leí (`ci.yml:820-905`) no aparece Vitest, pero el plan no cita en qué job corre.
   **Corrección:** citar en el Diagnóstico el job y la línea de `ci.yml` donde corren `npm run test:js` y los `e2e/*.vitest.ts`, y confirmar que su `if:` no depende de `needs.cambios.outputs.e2e`.

No pude ejecutar comandos en esta sesión, así que los puntos 4 y 6 quedan sin verificar contra el árbol: piden comprobaciones que el plan no muestra.

CRITICA: OBJECIONES
