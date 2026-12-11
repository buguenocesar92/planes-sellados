# fix-secretos-redirect-fifo — cerrar REDIRECT_HTTP_* y tapar huecos de test en SecretosDeArchivo

Repo: hefesto-scaffold, rama `fix/secretos-tainted-filename` (PR #148), worktree actual. Solo commits locales.

## Diagnóstico (auditoría previa al CI)
- `app/Support/Despliegue/SecretosDeArchivo.php:47` descarta solo `HTTP_*`. Con Apache + mod_rewrite una cabecera del
  cliente llega como `REDIRECT_HTTP_X_FILE` (o `REDIRECT_REDIRECT_HTTP_…`), cumple la regex de `:48` y el cliente puede
  apuntar a un secreto bajo `/run/secrets` y copiarlo a `$_SERVER['REDIRECT_HTTP_X']`, o forzar un 500.
- `tests/Feature/SecretosDeArchivoTest.php:189` («no es un archivo regular») usa una carpeta: sin `is_file` (`:59`) igual
  falla por «vacío», así que no prueba la defensa. Lo que `is_file` protege es una FIFO, cuya lectura bloquea el arranque.
- El separador de `:58` (`rtrim($raiz).DIRECTORY_SEPARATOR`) no tiene test: un enlace a un directorio hermano
  `<dir>-x/` pasaría sin él.
- `:254` duplica `:117`.

## Patrones de diseño (Refactoring Guru)
No amerita patrón: es un cambio de configuración o un endurecimiento puntual (un paso de CI, una condición de filtro y tests).
Introducir una abstracción (Strategy para filtros, Template Method para workflows) agregaría indirección sin un segundo caso
que la justifique. Se sigue el estilo existente del archivo.

## Tarea 1 — ignorar también las claves `REDIRECT_*`
En `SecretosDeArchivo::cargar`, junto a `str_starts_with($nombre, 'HTTP_')`, descartar también
`str_starts_with($nombre, 'REDIRECT_')`. Actualizar el comentario o docblock que explica el filtro de cabeceras para
mencionar `REDIRECT_*` (Apache/mod_rewrite). Nada más cambia en la clase.

Test de aceptación (agregar en `tests/Feature/SecretosDeArchivoTest.php`, tras el de `:117`; debe fallar antes del fix):
```php
it('ignora las cabeceras que Apache reenvía como REDIRECT_*', function (): void {
    // mod_rewrite reenvía cada cabecera HTTP_* como REDIRECT_HTTP_* (y REDIRECT_REDIRECT_… en cada salto interno).
    file_put_contents($this->directorio.'clave', 'secreto-que-no-se-refleja');
    ($this->declarar)('REDIRECT_HTTP_X_PRUEBA_FILE', $this->directorio.'clave');
    ($this->declarar)('REDIRECT_REDIRECT_HTTP_X_OTRA_FILE', $this->directorio.'clave');
    ($this->declarar)('REDIRECT_HTTP_X_AUSENTE_FILE', $this->directorio.'no-existe');

    $cargadas = SecretosDeArchivo::cargar($this->directorio);

    expect($cargadas)->toBe([])
        ->and($_SERVER)->not->toHaveKey('REDIRECT_HTTP_X_PRUEBA')
        ->and($_SERVER)->not->toHaveKey('REDIRECT_REDIRECT_HTTP_X_OTRA');
});
```
Verificación: rojo antes del fix con
`bash $S/verificar.sh fix-secretos-redirect-fifo 1 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Feature/SecretosDeArchivoTest.php --filter=REDIRECT'`
y verde después con `bash $S/verificar.sh fix-secretos-redirect-fifo 1 'php -d memory_limit=1G vendor/bin/pest tests/Feature/SecretosDeArchivoTest.php'`.

## Tarea 2 — test de FIFO (defensa `is_file`)
Solo test, sin tocar la clase. Agregar después del test de `:189`:
```php
it('rechaza una FIFO sin bloquear el arranque', function (): void {
    if (! function_exists('posix_mkfifo')) {
        $this->markTestSkipped('posix_mkfifo no disponible');
    }
    posix_mkfifo($this->directorio.'tubo', 0600);
    ($this->declarar)('HEFESTO_PRUEBA_TUBO_FILE', $this->directorio.'tubo');

    expect(fn () => SecretosDeArchivo::cargar($this->directorio))
        ->toThrow(RuntimeException::class, 'HEFESTO_PRUEBA_TUBO_FILE');
});
```
(El `afterEach` ya hace `unlink` de todo lo que hay en el directorio, FIFO incluida.)
Verificación: `bash $S/verificar.sh fix-secretos-redirect-fifo 2 'php -d memory_limit=1G vendor/bin/pest tests/Feature/SecretosDeArchivoTest.php'`.

## Tarea 3 — test del separador (directorio hermano)
Solo test. Agregar junto a los tests de enlaces simbólicos:
```php
it('rechaza un enlace a un directorio hermano con el mismo prefijo', function (): void {
    $hermano = rtrim($this->directorio, '/').'-x/';
    mkdir($hermano, 0700);
    file_put_contents($hermano.'f', 'secreto-del-hermano');
    symlink($hermano.'f', $this->directorio.'enlace');
    ($this->declarar)('HEFESTO_PRUEBA_HERMANO_FILE', $this->directorio.'enlace');

    try {
        expect(fn () => SecretosDeArchivo::cargar($this->directorio))
            ->toThrow(RuntimeException::class, 'HEFESTO_PRUEBA_HERMANO_FILE')
            ->and($_SERVER)->not->toHaveKey('HEFESTO_PRUEBA_HERMANO');
    } finally {
        unlink($hermano.'f');
        rmdir($hermano);
    }
});
```
Verificación: `bash $S/verificar.sh fix-secretos-redirect-fifo 3 'php -d memory_limit=1G vendor/bin/pest tests/Feature/SecretosDeArchivoTest.php'`.

## Tarea 4 — quitar el test duplicado y cierre
Borrar el test «ignora las cabeceras HTTP aunque terminen en _FILE» (`:254`), que duplica el de `:117`; conservar `:117`.
Entrada en `CHANGELOG.md` (sección existente de esta rama): «`SecretosDeArchivo` ignora también `REDIRECT_*` (Apache)».
Verificación (todas salida 0), cada una con `bash $S/verificar.sh fix-secretos-redirect-fifo 4 '<cmd>'` y luego `final`:
- `php -d memory_limit=1G vendor/bin/pest tests/Feature/SecretosDeArchivoTest.php`
- `./vendor/bin/phpstan analyse --memory-limit=2G`
- `php vendor/bin/pint --test app tests`

## Fuera de alcance
- Test del tope de lectura (`maxlen`): no se puede medir cuánto se lee sin instrumentar; queda como está.
- TOCTOU `is_file`→lectura: exige escribir en `/run/secrets` (root, ro).
- Cualquier otro archivo fuera de `SecretosDeArchivo.php`, su test y `CHANGELOG.md`. Nunca push, PR ni CI.

## Regla de evidencia (dev-8a, 2-dic)

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
