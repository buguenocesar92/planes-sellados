Contrasté el plan con `Shard.php`, `ci.yml`, `ci-listo.sh`, `package.json`, `vitest.config.ts`, `tests/Pest.php`, los candados afectados y uno de los logs. Lo central se sostiene:
- El reparto por tiempo de Pest existe tal como lo describe el plan (`vendor/pestphp/pest/src/Plugins/Shard.php:119-136`, `:371-404`, `:413-443`).
- `test:js` es `vitest run` (`package.json:12`).
- Sacar Pint, PHPStan y `composer audit` deja exactamente 16 pasos (hoy son 19).
- Los mensajes de `ci-listo.sh` (`:47`, `:106`) coinciden con los casos nuevos que propone el plan.
- `.superpowers/` está en `.gitignore:45`, así que los logs no se commitean.

Objeciones:

1. **`TiemposDePestTest` va en `tests/Unit`, donde no hay app de Laravel.** `tests/Pest.php:46-48` aplica `TestCase` solo a `Feature`. Si el constructor usa `base_path()` para el candado (e) o para ubicar el script, el test revienta por el entorno y no por una aserción.
   - **Corrección:** fijar en el plan que la raíz es `dirname(__DIR__, 2)` (como en `tests/Unit/QueuePreforkSinZmqEnElCiTest.php:19`) y que el script corre con `new Process([PHP_BINARY, 'tools/ci/tiempos-de-pest.php', ...], dirname(__DIR__, 2))`.

2. **El orden de `PARES_DE_SALTO` decide si el test pasa, y el plan no lo fija.** `tests/Unit/FiltrosPorRutaDelCiTest.php:526-531` compara el JSON decodificado con `toBe`, que es `===` en PHP y exige el mismo orden de claves. El plan pone `estaticos` primero en `ci-listo.sh`, pero en el test solo dice «se agrega `estaticos => pest`». Si el constructor lo agrega al final, queda en rojo sin causa real o «ajusta» el candado a ciegas.
   - **Corrección:** escribir el arreglo literal esperado en `:526`: `['estaticos' => 'pest', 'tests' => 'pest', 'e2e' => 'e2e', 'vision' => 'vision', 'transcriptor' => 'transcriptor']`.
   - En `:278` y `:495`, poner `'estaticos' => 'pest'` también primero, por consistencia.

3. **El candado (e) «cada clave resuelve a un archivo, deben faltar 0» frena cambios normales.** Pest ignora las claves obsoletas: solo considera las clases que lista (`Shard.php:122`). Con este candado, cualquier PR que borre o renombre una clase de test queda en rojo. El plan prohíbe editar `shards.json` a mano, y para regenerarlo hacen falta los logs de una corrida completa verde. El candado no protege nada y bloquea cambios legítimos.
   - **Corrección:** quitar «deben faltar 0». En su lugar, exigir que al menos el 95 % de las claves resuelvan a un archivo existente y que se mantengan las otras aserciones (JSON válido, más de 900 clases, sin negativos, sin `HorizonPreforkProcesaJobsTest`, con `VersionAceptableDelApkTest`).
   - Dejar escrito en el comentario de `ci.yml` que una clave obsoleta es inocua.

4. **No está definido qué pasa con una clase cuyos tests no imprimen duración.** En el log real hay muchos tests sin tiempo impreso (`logs/145126921797.log:1504-1508`). La regla «suma la duración a la clase actual, si existe» no dice si una cabecera sin ninguna duración registra la clase con `0.0` u la omite. Eso cambia la cobertura que el plan da como medida (1041/1041) y cómo reparte Pest: las clases ausentes van en ronda (`Shard.php:127-129`), no por LPT.
   - **Corrección:** especificar que la cabecera registra la clase con `0.0` aunque no sume nada.
   - Agregar al fixture (a) una clase `Tests\Unit\C` con una sola línea sin duración, y esperar `"Tests\\Unit\\C": 0` (comparado decodificado como float).

5. **Ningún paso busca las otras referencias a los nombres viejos de los jobs.** Puede haber menciones a `Pint + Pest (k/4)` fuera de los archivos del plan (`docs/`, `imagen.yml`, `apk.yml`, `docs/CI-RUNNERS-XEON.md`). No pude cubrirlas: esta sesión no tiene grep y el hook bloqueó el Glob de `docs/` y de `.github/workflows/*`. La lista cerrada de la verificación final rechazaría corregirlas y obligaría a un `bloqueo.md` tardío.
   - **Corrección:** agregar a la Tarea 2 una verificación `git grep -n 'Pint + Pest (' -- . ':!tests/Feature/ReleaseSinRepetirLaSuiteTest.php'` que debe salir vacía (escrita para que una salida vacía cuente como éxito; `grep` sale con 1 sin coincidencias).
   - Si el arquitecto encuentra coincidencias antes de sellar, incluir esos archivos en el plan y en la lista de la verificación final.

6. **Nada prueba en local que Vitest acepte `--shard` a través de `npm run test:js --`.** `actionlint` solo valida el YAML y los tests de Pest solo miran el texto del paso. Un error de sintaxis o de reparto saldría recién en GitHub.
   - **Corrección:** agregar en la Tarea 2 `verificar.sh … 2 'npx vitest run --shard=1/8'`, que dura alrededor de 1 min.
   - Agregar también una comprobación de que `1/8` y `8/8` juntos no repiten archivos, por ejemplo con `npx vitest list --shard=k/8 --filesOnly` si esa versión lo soporta. Si no lo soporta, decirlo y quedarse solo con la corrida 1/8.

7. **A la lista de verificación de la Tarea 2 y de la final le falta un candado que recorre todos los jobs.** `tests/Unit/QueuePreforkSinZmqEnElCiTest.php:22-28` itera todos los jobs de `ci.yml` y no está en la lista.
   - **Corrección:** agregar `tests/Unit/QueuePreforkSinZmqEnElCiTest.php` a los dos comandos de Pest de la Tarea 2 y de la verificación final.

8. **El caso (c) de `PestEnFragmentosTest` no fija el orden de los pasos.** Un `ci.yml` con «Pruebas del cliente (Vitest)» antes de «Instalar dependencias de Node» pasaría los tests y fallaría en el CI.
   - **Corrección:** agregar al caso (c) que el índice de «Setup Node.js» sea menor que el de «Instalar dependencias de Node», y este menor que el de «Pruebas del cliente (Vitest)».

CRITICA: OBJECIONES
