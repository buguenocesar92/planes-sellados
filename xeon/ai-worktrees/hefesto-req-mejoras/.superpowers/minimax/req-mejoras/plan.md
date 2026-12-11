# Plan req-mejoras: mensajes legibles en la consola y portabilidad que mira solo su base

Rama `feature/req-mejoras` (sale de `feature/req-contrato`, fa01586). Worktree `/home/cesar/ai-worktrees/hefesto-req-mejoras`.
Solo local: sin push, sin PR y sin lanzar CI (orden de César del 27-nov).

## Diagnóstico

1. **Errores escapados como HTML.** `generador/Consola/ComandoSchemaBase.php:143` y
   `generador/Consola/ComandoArquitecto.php:181` escriben `'<error>✘ '.htmlspecialchars($mensaje, …).'</error>'`.
   El formateador de Symfony Console no decodifica entidades HTML, así que el usuario ve `&lt;`/`&amp;`. Reproducido:
   - `./scaffold schema:verify --modulos "/nope<a&b>"` → `✘ --modulos /nope&lt;a&amp;b&gt;: no es un directorio`
   - `./scaffold architect --nombre demo --tipo landing --guardar "<dir>/ya<a&b>.json"` (archivo existente) →
     `✘ No sobrescribo …/ya&lt;a&amp;b&gt;.json; elegí otra ruta.`
   El escape correcto para un texto dentro de una etiqueta de formato es
   `Symfony\Component\Console\Formatter\OutputFormatter::escape()` (antepone `\` a `<`; `&` no se toca).
2. **Error de `modulos.mjs` invisible sin `--json`.** Cuando el script falla con una excepción, escribe
   `{ok:false, command, error, modulos:[]}` (`schemas/typespec/scripts/modulos.mjs:121-124`; por ejemplo, un dorado que no
   es JSON hace fallar `JSON.parse` en la línea 106). `ComandoSchemaBase::execute` (líneas 64-75) pasa esos datos a
   `imprimirLegible`, que imprime «No hay contratos en …» y «0 módulo(s): hay contratos con problemas», y el campo
   `error` nunca se muestra. Reproducido con un dorado `{no-json <&>`: salida 1 sin el motivo; con `--json` sí trae
   `"error": "Expected property name or '}' in JSON at position 1 …"`.
3. **`tablasDe()` mira todo el servidor.** `tests/Feature/MigracionesPortablesTest.php:69-75` llama
   `getTableListing()` sin esquema. En Laravel 13 eso lista las tablas de **todas** las bases no-sistema del servidor
   MariaDB y de todos los esquemas de PostgreSQL (`vendor/laravel/framework/src/Illuminate/Database/Schema/Builder.php:229`;
   `MySqlBuilder::getCurrentSchemaListing()` en `MySqlBuilder.php:54` y `PostgresBuilder::getCurrentSchemaListing()` en
   `PostgresBuilder.php:89` dan el esquema de la conexión). El `toContain('users')` de la línea 90 puede pasar viendo
   la tabla de otra base, y el `migrate:reset` de la línea 100 puede fallar por tablas ajenas. Es el mismo defecto que
   bloqueó la Tarea 1 de `req-nucleo`. El test fantasma (Tarea 3) lo reproduce en los dos motores: rojo
   «Expecting […] not to contain 'fantasma_…'», verde con el arreglo (comprobado antes de sellar).
4. **Warnings de Pest (8 en ComandoSchemaTest, 16 con ArquitectoTest).** No son defectos del código:
   `file_get_contents(<worktree>/.env): Failed to open stream` desde `vlucas/phpdotenv` al arrancar Laravel en
   `tests/TestCase.php:11`, porque el worktree no tiene `.env`. El CI copia el archivo de ejemplo antes de la suite
   (`.github/workflows/ci.yml:144` y `:285`), así que allí no aparecen. Crear ese archivo en el worktree está
   bloqueado por una regla de permisos del entorno, y las dos soluciones de código (`<source restrictWarnings="true">`
   en `phpunit.xml`, que también silenciaría warnings legítimos fuera de `app/`, o reescribir
   `TestCase::createApplication()` copiando el de Laravel para cargar el archivo de ejemplo) tienen costo. Queda como
   diagnóstico para que César elija: **fuera de alcance de este plan**.

Herramientas comprobadas antes de sellar: PHP del host sin `pdo_pgsql` (solo `pdo_mysql`), por eso
`portabilidad.sh` corre PostgreSQL con el PHP de la imagen `hefesto-scaffold-app:release-20261122` (PHP 8.5.13 con
`pdo_pgsql`); node v22.23.4 y `schemas/typespec/node_modules` presentes.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son tres arreglos de causa puntuales (un escape mal elegido, un
  campo no leído y un argumento faltante); no hay tres casos ni acoplamiento que justifiquen un patrón.

## Archivos de apoyo del plan (ya commiteados, no se editan)

- `.superpowers/minimax/req-mejoras/tests/MensajesDeConsolaLegiblesTest.php`: test de aceptación de las Tareas 1 y 2.
- `.superpowers/minimax/req-mejoras/tests/tablasDe-fantasma.php.txt`: test de aceptación de la Tarea 3.
- `.superpowers/minimax/req-mejoras/portabilidad.sh`: levanta UN motor efímero (MariaDB 11 o PostgreSQL 17) en un
  puerto aleatorio de 127.0.0.1, corre el test de portabilidad y borra el contenedor al salir. Un motor a la vez.
- `.superpowers/minimax/req-mejoras/phpstan-carril.neon`: PHPStan nivel del repo acotado a `generador/Consola`
  (el análisis completo tarda más de 10 minutos en este equipo).

## Tarea 1: errores legibles en schema:* y architect

Archivos:
- `tests/Generador/Nucleo/MensajesDeConsolaLegiblesTest.php`: **copia byte a byte** de
  `.superpowers/minimax/req-mejoras/tests/MensajesDeConsolaLegiblesTest.php` (primero, en rojo).
- `generador/Consola/ComandoSchemaBase.php` (método `fallar`, línea 143).
- `generador/Consola/ComandoArquitecto.php` (bloque `catch`, línea 181).

Contrato: en las dos líneas, reemplazar `htmlspecialchars($x, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')` por
`OutputFormatter::escape($x)` (con `use Symfony\Component\Console\Formatter\OutputFormatter;`). Se conserva la etiqueta
`<error>` y el prefijo `✘ `. Ningún otro cambio de comportamiento.

Test primero (rojo antes del código):
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras 1 --rojo './vendor/bin/pest tests/Generador/Nucleo/MensajesDeConsolaLegiblesTest.php --filter="muestra literal"'`

Verificación (verde después):
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras 1 './vendor/bin/pest tests/Generador/Nucleo/MensajesDeConsolaLegiblesTest.php --filter="muestra literal"'` → 2 pasan.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras 1 './vendor/bin/pest tests/Generador/Nucleo/ComandoSchemaTest.php tests/Generador/Nucleo/ArquitectoTest.php'` → 0 fallos.

Criterios de aceptación: los dos tests «muestra literal» pasan; en la terminal se ve `<a&b>` tal cual; los tests
existentes de schema y architect siguen en verde.

## Tarea 2: el error de modulos.mjs se muestra sin --json

Archivos: `generador/Consola/ComandoSchemaBase.php` (`execute` y `decodificar`).

Contrato:
- `decodificar` conserva el campo opcional `error` en el tipo devuelto (`error?: mixed`) y en la anotación PHPStan.
- En `execute`, si el modo no es JSON y `$datos['error']` es un string no vacío, se llama
  `$this->fallar($output, false, $datos['error'])` (que ya sale con `Command::FAILURE`) en vez de `imprimirLegible`.
- El modo `--json` no cambia: sigue imprimiendo el JSON del script tal cual.

Test: el tercer caso de `tests/Generador/Nucleo/MensajesDeConsolaLegiblesTest.php` («sin --json, un error de
modulos.mjs se muestra…»), ya copiado en la Tarea 1; antes de esta tarea está en rojo.

Verificación:
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras 2 --rojo './vendor/bin/pest tests/Generador/Nucleo/MensajesDeConsolaLegiblesTest.php --filter="sin --json"'` (antes del código).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras 2 './vendor/bin/pest tests/Generador/Nucleo/MensajesDeConsolaLegiblesTest.php tests/Generador/Nucleo/ComandoSchemaTest.php'` → 0 fallos (los 3 nuevos pasan).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress -c .superpowers/minimax/req-mejoras/phpstan-carril.neon generador/Consola'` → `[OK] No errors`.

Criterios de aceptación: sin `--json` se ve `✘ <motivo del script>` y sale 1; nunca «No hay contratos» cuando el
script falló; `--json` idéntico a hoy; PHPStan limpio.

## Tarea 3: tablasDe solo ve la base de su conexión

Archivos: `tests/Feature/MigracionesPortablesTest.php`.

Contrato:
- Agregar `use Illuminate\Database\QueryException;` a los imports.
- Agregar **al final del archivo, tal cual**, el bloque de
  `.superpowers/minimax/req-mejoras/tests/tablasDe-fantasma.php.txt` (incluidas sus dos líneas de comentario `// ---`).
  Correrlo primero en rojo.
- Reemplazar el cuerpo de `tablasDe()` por exactamente:

```php
    $esquema = DB::connection($conexion)->getSchemaBuilder();

    return array_values($esquema->getTableListing($esquema->getCurrentSchemaListing(), false));
```

  y conservar el docblock (`@return list<string> tablas de la conexión, sin esquema`). No se toca nada más del archivo.

Verificación (un motor a la vez; el script borra su contenedor al salir):
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras 3 --rojo 'bash .superpowers/minimax/req-mejoras/portabilidad.sh mariadb'` (con el bloque nuevo y antes de cambiar `tablasDe`).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras 3 'bash .superpowers/minimax/req-mejoras/portabilidad.sh mariadb'` → 0 fallos.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras 3 'bash .superpowers/minimax/req-mejoras/portabilidad.sh pgsql'` → 0 fallos.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras 3 'test -z "$(docker ps -q --filter name=req-mejoras-)"'` → sale 0 (no quedan contenedores).

Criterios de aceptación: el test fantasma falla con el `tablasDe` viejo y pasa con el nuevo en MariaDB y en
PostgreSQL; el test de migraciones existente sigue pasando en los dos; no quedan contenedores de prueba.

## Verificación final

- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras final './vendor/bin/pest tests/Generador --exclude-group=lento'` → sin fallos.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras final './vendor/bin/pint --test generador/Consola tests/Generador/Nucleo/MensajesDeConsolaLegiblesTest.php tests/Feature/MigracionesPortablesTest.php'` → `"result":"passed"`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'` → salida 0.

Commits locales, uno por tarea, con `git commit --only -- <rutas>` y mensajes en español con Conventional Commits
(`fix(consola): …`, `test(portabilidad): …`). Sin `Co-Authored-By` ni atribución a la IA.

## Fuera de alcance

- Los warnings de Pest por falta de `.env` en worktrees (diagnóstico 4): decisión de César.
- Las otras salidas de `ComandoArquitecto` que escriben texto sin `OUTPUT_RAW` (líneas 67, 104-127, 163, 175): un
  motivo o un JSON con `<etiqueta>` se interpretaría como formato. Se anota como pendiente; no se toca aquí.
- La copia del test de portabilidad dentro del módulo de `req-nucleo` (la corrige ese carril).
- Push, PR y CI.

PLAN_LISTO
