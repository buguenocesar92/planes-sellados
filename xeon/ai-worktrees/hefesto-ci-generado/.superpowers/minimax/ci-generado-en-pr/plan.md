# ci-generado-en-pr: el job «Proyecto generado» prueba el proyecto también en los PR, sin secretos

## Diagnóstico

- `.github/workflows/generador.yml`, job `generado` (líneas 37-258). En `pull_request` solo genera el proyecto y revisa su estructura. Los cinco pasos funcionales están gateados con `if: github.event_name != 'pull_request'`:
  - «Instalar dependencias del proyecto generado (push/manual confiable)»
  - «Preparar entorno del proyecto generado»
  - «Análisis estático del proyecto generado (PHPStan nivel 8)»
  - «Migraciones del proyecto generado»
  - «Pest del proyecto generado»
  
  Consecuencia: las regresiones del proyecto generado aparecen recién después del merge a develop.
- El motivo es deliberado y se mantiene: los PR nunca reciben `COMPOSER_GH_TOKEN` (decisión de seguridad; dev-8a, 2-dic, opción B). El proyecto generado declara tres paquetes privados como repositorios `vcs` de GitHub (`hefesto/laravel-shared`, `hefesto/laravel-ui`, `hefesto/laravel-candados`). Sin token no los puede instalar. Por lo mismo, el paso de generación (líneas ~166-185) usa `--frontend=astro-react` en PR y `inertia-react` en push.
- La salida sin secretos ya existe en el generador. `scaffold new … --repos-locales=DIR` (`generador/Consola/ComandoNew.php:131`, `presets/paquete-compartido/Preset.php:41`, `tools/repos-locales.php`) reescribe los repositorios `hefesto/*` del proyecto como repositorios `path` a `DIR/hefesto-laravel-<nombre>` y sincroniza el lock. El valor solo viaja como argumento de la herramienta: `Proyecto.php:76` no lo escribe en `scaffold.json` ni en `.scaffold-meta.json`.
- En PR, el scaffold ya tiene esos tres paquetes en `vendor/hefesto/laravel-{shared,ui,candados}`: el paso «Instalar dependencias (PR sin secretos)» los restaura de la caché `vendor` que guardan los push (el scaffold los requiere en `composer.json:20,21,36`). Son la fuente de las copias locales.
- La matriz tiene dos combinaciones (mariadb y postgres) y se queda así en todos los eventos. En PR, las dos generan el proyecto y pasan los chequeos estructurales, como hoy. Los cinco pasos funcionales corren en PR solo en postgres; en push y workflow_dispatch, en las dos. Decisión de dev-8a (2-dic): en hefesto-scaffold manda Postgres, que es el motor por omisión de Hefesto desde el 28-nov (los sistemas municipales salen del scaffold municipal).

## Patrones de diseño (Refactoring Guru)

No aplica: es configuración de CI y un test de contrato sobre el YAML.

## Reglas duras para el constructor

- Sin Docker, sin suite completa, sin PHPStan de todo el repo, sin E2E, sin `npm run build`. Los comandos de verificación van por `~/bin/carga-segura <nombre> -- <comando>`; el constructor no se envuelve a sí mismo.
- Cada verificación va con `bash $S/verificar.sh ci-generado-en-pr <N> '<comando>'`. `verificacion.txt` solo se anexa.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Prohibido dar `COMPOSER_GH_TOKEN` o cualquier `secrets.*` a un paso que corra en `pull_request`. Prohibido usar `pull_request_target`. Prohibido tocar `ci.yml` y los demás workflows.
- No hagas push ni abras PR. Commits por tarea con `git commit --only -- <rutas>`, mensajes en español y sin atribución a IA.

## Tarea 1: test de contrato del workflow (rojo)

Crear `tests/Generador/GeneradoEnPullRequestTest.php`. Lee `.github/workflows/generador.yml` con `Symfony\Component\Yaml\Yaml::parseFile`. Casos, con estos nombres exactos:

1. `it('la matriz conserva mariadb y postgres en todos los eventos')`
   - `jobs.generado.strategy.matrix.include`, leído con `Yaml::parseFile`, es una lista literal (no una expresión), con exactamente estas dos entradas en este orden: `["db"=>"mariadb","conexion"=>"mariadb","puerto"=>3306,"otro_host"=>"PORTABILIDAD_PGSQL_HOST"]` y `["db"=>"postgres","conexion"=>"pgsql","puerto"=>5432,"otro_host"=>"PORTABILIDAD_MARIADB_HOST"]`.
   - El job `generado` no tiene `if` a nivel de job.
2. `it('los pasos funcionales del proyecto generado también corren en pull_request')`
   - Los pasos «Instalar dependencias del proyecto generado», «Preparar entorno del proyecto generado», «Análisis estático del proyecto generado (PHPStan nivel 8)», «Migraciones del proyecto generado» y «Pest del proyecto generado» existen, buscados por prefijo de `name`.
   - Los cinco tienen `if` exactamente igual a `matrix.db == 'postgres' || github.event_name != 'pull_request'`.
3. `it('ningún paso que corre en pull_request recibe un secreto')`
   - Toda aparición de `secrets.` en el archivo crudo tiene que cumplir una de dos: calzar completa con `/\$\{\{ github\.event_name != 'pull_request' && secrets\.[A-Z_]+ \|\| '' \}\}/`, o estar dentro de un paso cuyo `if` sea exactamente `github.event_name != 'pull_request'`. Para asignar cada aparición a su paso, se recorren los pasos parseados y se serializa cada uno con `json_encode`.
   - Esto cubre también el `env` global, el `env`, `services`, `container` y `runs-on` de cada job, y `secrets: inherit`: cualquier `secrets.` fuera de un paso gateado y fuera de esa expresión exacta es rojo.
   - Además, el texto crudo del archivo no contiene `pull_request_target`.
4. `it('en PR el proyecto se genera con repos locales armados desde vendor del scaffold')`
   - Existe un paso con `if: github.event_name == 'pull_request'` cuyo `run` copia (`cp -R` o `cp -a`, no `ln`) `vendor/hefesto/laravel-shared`, `vendor/hefesto/laravel-ui` y `vendor/hefesto/laravel-candados` a `"$RUNNER_TEMP/paquetes-hefesto/hefesto-laravel-<nombre>"`, y falla con `exit 1` si falta alguno.
   - El `run` del paso de generación contiene `--repos-locales="$RUNNER_TEMP/paquetes-hefesto"` dentro de la rama `pull_request` y usa `FRONTEND=inertia-react` en ambas ramas. Ya no aparece `astro-react` en ese paso.
5. `it('el núcleo no activa repos locales si nadie los pide')`
   - Sin red ni generación real.
   - Construye `new Proyecto(...)` con los mismos argumentos que usa `ComandoNew` para `--shared=hefesto --frontend=inertia-react --db=postgres`, sin `reposLocales`. Copia la construcción de los tests existentes en `tests/Generador/Nucleo/`.
   - Pide al planificador del generador la lista de operaciones, con el mismo punto de entrada que esos tests, y verifica que ninguna invoca `tools/repos-locales.php` con un directorio no vacío. Si la operación existe siempre, su argumento `{reposLocales}` resuelve a `''` y la herramienta no corre. El constructor busca la forma exacta en `presets/paquete-compartido/Preset.php:38-51`, `generador/Operaciones/Proyecto.php:76` y en cómo los tests de Nucleo inspeccionan el plan de operaciones.
   - Además, ni `composer.json` ni `composer.lock` del scaffold tienen un repositorio o un `dist.type` `path`.
   - Prohibido `markTestSkipped` en este archivo.
6. `it('generar con --repos-locales no deja la opción grabada en el proyecto')`
   - Sin generación real: escribe los metadatos del proyecto (`scaffold.json` y `.scaffold-meta.json`) con la misma operación que usa el generador (`Meta` o equivalente, buscarla en `generador/`) para un `Proyecto(reposLocales: '/x/paquetes-hefesto')`, en un directorio temporal que se borra en `finally`.
   - Ninguno de los dos archivos contiene `repos-locales`, `reposLocales` ni `paquetes-hefesto`.

Ojo: `tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php:50` exige que `bin/scaffold new` aparezca una sola vez en `generador.yml`. El paso nuevo de copias no debe contener ese texto, y ese test tiene que seguir verde (se agrega a la verificación de la Tarea 2).

Verificación (rojo esperado en 1-4, porque el workflow aún no cambió; 5 y 6 pueden pasar ya):

```bash
~/bin/carga-segura cigen-lint -- php -l tests/Generador/GeneradoEnPullRequestTest.php
bash $S/verificar.sh ci-generado-en-pr 1 --rojo '~/bin/carga-segura cigen-t1 -- ./vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php'
```

Commit del test.

## Tarea 2: el workflow

Cambios en `.github/workflows/generador.yml`, job `generado`, y solo ahí:

1. Matriz: no se toca (sigue la lista literal de dos entradas, con `fail-fast: false`).
2. Nuevo paso, justo antes de «Generar un proyecto hefesto…»: `name: Copias locales de hefesto/* desde vendor del scaffold (PR sin secretos)`, con `if: github.event_name == 'pull_request'` y `set -euo pipefail`. Por cada nombre en `shared ui candados`:
   - primero, una vez: `rm -rf "$RUNNER_TEMP/paquetes-hefesto"` y `mkdir -p "$RUNNER_TEMP/paquetes-hefesto"`;
   - si falta `vendor/hefesto/laravel-$n/composer.json`: `::error::caché de vendor ausente o desfasada para hefesto/*; lo cubre el push` y `exit 1`;
   - si no, `cp -R vendor/hefesto/laravel-$n "$RUNNER_TEMP/paquetes-hefesto/hefesto-laravel-$n"`.
   - El paso no contiene el texto `bin/scaffold new`.
3. Paso de generación:
   - `FRONTEND=inertia-react` en ambas ramas.
   - Se usa un arreglo: `EXTRA=()` antes del `if`; en la rama `pull_request`, `EXTRA+=(--repos-locales="$RUNNER_TEMP/paquetes-hefesto")`; y el comando `new` termina con `"${EXTRA[@]}"`. Nada de variable sin comillas (SC2086) ni de argumento vacío.
   - El comentario explica la opción B: sin token en PR, los paquetes vienen de la caché de vendor del scaffold. Esa caché es la de main, porque los push corren en main. Si un PR sube una versión de `hefesto/*`, el install del scaffold en PR falla igual que hoy. La resolución real contra GitHub la prueba el push.
   - `COMPOSER_GH_TOKEN` conserva su expresión gateada actual.
4. En los cinco pasos funcionales, `if: github.event_name != 'pull_request'` pasa a ser `if: matrix.db == 'postgres' || github.event_name != 'pull_request'`. En «Instalar dependencias del proyecto generado», el `env` pasa a `COMPOSER_GH_TOKEN: ${{ github.event_name != 'pull_request' && secrets.COMPOSER_GH_TOKEN || '' }}`, y el `name` pierde «(push/manual confiable)». El comentario de las líneas ~227-230 se reescribe: en PR, postgres instala desde las copias locales y prueba completo, sin secretos; mariadb solo genera y revisa la estructura; push prueba las dos completas.
5. Nuevo paso tras «Lo que el proyecto generado NO puede traer», con `if: github.event_name != 'pull_request'`: `name: En push el proyecto no usa repositorios path`. Falla con `::error::` si `jq -e '[.repositories[]? | select(.type=="path")] | length > 0' composer.json` da verdadero. Es el candado en CI de la condición (2) de dev-8a.

Verificación:

```bash
~/bin/carga-segura cigen-yaml -- php -r 'require "vendor/autoload.php"; Symfony\Component\Yaml\Yaml::parseFile(".github/workflows/generador.yml"); echo "yaml ok\n";'
~/bin/carga-segura cigen-actionlint -- bash -c 'command -v actionlint >/dev/null && actionlint .github/workflows/generador.yml || echo "actionlint no instalado: lo cubre el check Política de workflows"'
bash $S/verificar.sh ci-generado-en-pr 2 '~/bin/carga-segura cigen-t2 -- ./vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php'
```

Criterios de aceptación:
- Los 6 casos y `WorkflowGeneraUnProyectoTest` en verde, sin saltos.
- El diff toca solo `.github/workflows/generador.yml` y el test.
- No aparece ningún `secrets.` nuevo, y ninguno queda alcanzable desde `pull_request`.

Commit del workflow.

## Tarea 3: documentación

- `CHANGELOG.md`, «Sin publicar»: entrada «CI: el proyecto generado se prueba también en los PR». Explica que en el PR las dos combinaciones generan con inertia-react y pasan la estructura, que postgres (motor por omisión de Hefesto) además corre install, PHPStan, migraciones y Pest, usando repos locales armados desde la caché de vendor, sin secretos; que push y manual siguen con la matriz completa y el token; y que, si la caché de vendor (la de main) falta o está desfasada en `hefesto/*`, el PR falla igual que hoy el job del scaffold.
- Si `CLAUDE.md` describe el job «Proyecto generado» (`grep -n "Proyecto generado" CLAUDE.md`), alinear esa línea. Si no lo describe, no tocar.

Verificación:

```bash
grep -q 'el proyecto generado se prueba también en los PR' CHANGELOG.md
```

Commit.

## Evidencia final

La registra el carril cuando vuelva GitHub Actions: empuja la rama `fix/ci-generado-en-pr`, abre el PR a develop y anexa `verificar.sh ci-generado-en-pr final` con el comando literal acordado. Ese PR es la prueba de verdad: `Proyecto generado (postgres, stan + test)` tiene que correr los cinco pasos funcionales, y `Proyecto generado (mariadb, stan + test)` tiene que generar con repos locales, pasar la estructura y saltar los cinco funcionales.

Revisión: toca CI y el manejo de secretos; revisa Gemini y confirma Opus.

## Crítica Opus (solo lectura)

Ronda 1 (2-dic): CAMBIOS, ya incorporados.
- `mkdir`/`rm` del destino.
- Arreglo `EXTRA` en vez de una variable sin comillas.
- El caso 3 cubre todas las apariciones de `secrets.`, con la expresión exacta.
- Los casos 5 y 6 sin red ni `markTestSkipped`.
- El caso 1 trabaja sobre el YAML parseado, con JSON compacto.
- La caché de vendor viene de main y está documentada.
- `WorkflowGeneraUnProyectoTest:50` queda en la verificación.
- Checks requeridos de develop: ninguno, así que no aplica.

Re-sellado (2-dic, antes de construir, por decisión de dev-8a): la matriz se conserva, postgres vuelve al PR solo con generación y estructura, y los pasos funcionales quedan gateados a una sola combinación en PR. Segundo re-sellado (2-dic, antes de construir, dev-8a): esa combinación es postgres, el motor por omisión de Hefesto; mariadb queda en PR solo con generación y estructura. Se descarta la expresión `fromJSON` de la matriz, y con ella su riesgo.

Seguridad: sin exposición nueva, porque la expresión gateada da `''` en PR y la caché de un PR queda acotada a su ref.

Crítica del plan omitida al sellar (ARQ_CRITICA_PLAN=0): ya la hizo Opus en solo lectura, como queda anotado arriba.

## Fuera de alcance

- Dar cualquier secreto a los PR (opción A, descartada por dev-8a).
- `ci.yml`, `desplegar.yml` y los demás workflows; `tools/repos-locales.php` y el generador. Si el modo `--repos-locales` no alcanza para la generación inertia-react, se escribe bloqueo.md con la salida y se para, sin parchear el generador.
- Cambiar el runner (`runs-on`) o la política de RUNNER_CI.

PLAN_LISTO
