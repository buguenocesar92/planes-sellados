# nucleo-comun-r6: la UDF REGEXP_REPLACE de SQLite da lo mismo que MariaDB y Postgres

## Por qué existe este r6 (léelo primero)

- r5 registra `REGEXP_REPLACE` como función PHP en SQLite para que el esquema raíz completo migre en los tests.
- dev-8a (3-dic) lo acepta con una condición: un test que compare la UDF con MariaDB o Postgres para los patrones que usa el esquema. Si la semántica difiriera, el verde de SQLite mentiría de otra forma.
- El test usa **una sola tabla de valores esperados**, escrita según la semántica de MariaDB, y corre igual en los tres motores. En SQLite prueba la UDF; en el CI del PR (MariaDB, y Postgres si la matriz lo trae) prueba la función nativa contra la misma tabla. Si ambos pasan, la semántica coincide.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

- El único uso de `REGEXP_REPLACE` en `database/migrations` es `telefono_norm` de `personas` (`2026_08_18_120000_create_personas_table.php:85-89`). MariaDB usa `NULLIF(REGEXP_REPLACE(telefono,'[^0-9]',''),'')` y Postgres lo mismo con la bandera `'g'`.
- La prueba pasa por la columna generada real (insertar en `personas` y leer `telefono_norm`), no por un `select` suelto: así se prueba exactamente la expresión del esquema en cada motor.
- `nombre_completo` es la única columna obligatoria sin valor por omisión (`:64`).

## Patrones de diseño (Refactoring Guru)

No aplica: es un test.

## Reglas duras para el constructor

- Sin Docker, sin suite completa y sin PHPStan completo. Comandos por `~/bin/carga-segura`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo.
- `verificacion.txt` solo se anexa. Commits con `git commit --only -- <rutas>`, en español y sin atribución a IA. Sin push y sin PR. Los `plan.md` no se commitean.
- El worktree no tiene `.env` y no lo crees. Exporta antes de cada `verificar.sh` una APP_KEY efímera **en el entorno del proceso**: `export APP_KEY="base64:$(head -c32 /dev/urandom | base64)"`. No la escribas en el comando ni en ningún archivo (así lo resolvió el arquitecto en r5 T2). Los warnings de phpdotenv son cosméticos: lo que vale es la salida con `--fail-on-skipped`.
- Solo agregas el archivo de test. Si un caso falla en SQLite, **no cambies el valor esperado ni la UDF**: escribe bloqueo.md con la salida y PARA. Una diferencia es justo lo que este test busca, y la decide el arquitecto.

## Tarea 1: tabla de paridad de telefono_norm

Archivo nuevo `tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Comun\Arranque;

beforeEach(function () {
    Arranque::preparar();
});

// Valores esperados según MariaDB: REGEXP_REPLACE reemplaza todas las coincidencias, y NULLIF('') da null.
it('telefono_norm normaliza igual en todos los motores', function (?string $telefono, ?string $esperado) {
    $id = DB::table('personas')->insertGetId([
        'nombre_completo' => 'Paridad', 'telefono' => $telefono,
        'created_at' => now(), 'updated_at' => now(),
    ]);
    expect(DB::table('personas')->where('id', $id)->value('telefono_norm'))->toBe($esperado);
})->with([
    'móvil con +56 y espacios' => ['+56 9 1111 2222', '56911112222'],
    'con guiones' => ['9-1111-2222', '911112222'],
    'con paréntesis y punto' => ['(2) 2345.6789', '223456789'],
    'con letras y anexo' => ['+56 2 2345 6789 anexo 12', '5622345678912'],
    'solo letras' => ['sin teléfono', null],
    'vacío' => ['', null],
    'nulo' => [null, null],
    'ya normalizado' => ['56911112222', '56911112222'],
    'dígitos no ASCII se descartan' => ['٣٤٥ 12', '12'],
    'tabulador y salto de línea' => ["9\t1111\n2222", '911112222'],
]);
```

Verificación (no hay rojo posible sin quitar la UDF de r5: el caso es de paridad, no de comportamiento nuevo). El constructor corre el verde, y además un rojo de control que prueba que el test detecta una UDF incorrecta: en un worktree temporal que comparte `vendor/`, cambia en `Arranque.php` el `preg_replace` por uno con límite 1 (solo la primera coincidencia) y corre el test; debe fallar.

```bash
bash $S/verificar.sh nucleo-comun-r6 1 --rojo 'bash -c '"'"'d=$(mktemp -d) && git worktree add -q --detach "$d" HEAD && ln -s "$PWD/vendor" "$d/vendor" && cp tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php "$d/tests/Generador/Modulos/Comun/" && sed -i "s/\$reemplazo, \$texto);/\$reemplazo, \$texto, 1);/" "$d/tests/Generador/Modulos/Comun/Arranque.php" && grep -q ", 1)" "$d/tests/Generador/Modulos/Comun/Arranque.php" && (cd "$d" && DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc6-rojo -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php --fail-on-skipped --fail-on-incomplete); r=$?; git worktree remove --force "$d"; exit $r'"'"''
bash $S/verificar.sh nucleo-comun-r6 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc6-verde -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r6 1 './vendor/bin/pint --test tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php'
```

La llamada de r5 es `preg_replace(..., $reemplazo, $texto)` (`Arranque.php:118`). Si el `sed` del rojo no encaja (el `grep -q` falla y el rojo sale por eso), ajusta **solo** la expresión del `sed` para que la UDF del worktree temporal quede con límite 1, y explica el ajuste en el commit. El rojo válido es el que muestra casos fallidos de la tabla.

Criterios de aceptación:
- El rojo de control sale distinto de 0 por casos de la tabla (por ejemplo «con guiones»), no por un error de arranque.
- El verde sale con 0: 10 casos pasados, aserciones mayores que 0 y ninguno saltado.

Commit: `test(comun): paridad de REGEXP_REPLACE entre SQLite y MariaDB/Postgres en telefono_norm`.

## Verificación final

- `bash $S/verificar.sh nucleo-comun-r6 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-comun-r6 final 'universal-pattern-detector --with-semgrep .'`
- El mismo test en MariaDB/Postgres lo corre el CI del PR #212 cuando vuelva Actions; esa corrida es la que prueba la paridad.

## Revisión

Va con nucleo-comun-r2, en zona sensible: queda PROVISIONAL hasta la confirmación de Opus.

## Fuera de alcance

- Cambiar la UDF, el Arranque o la migración de `personas`.
- Otros usos de expresiones regulares fuera del esquema raíz.

PLAN_LISTO
