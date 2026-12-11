# Plan: cerrar las observaciones abiertas de la fase 1

Rama: `feature/endurecimiento-fase1`, creada desde `feature/integracion-fase1` (`2c22f04`). Tres cierres pequeños que
dejaron los revisores; ninguna funcionalidad nueva.

## Diagnóstico

- `tests/Feature/EsquemaDiagramaTest.php:10-12` — la constante `ESQUEMA` solo vigila `users`. La tabla `casos`
  (`database/migrations/2026_11_29_234934_create_casos_table.php:14-26`) puede desviarse sin que ninguna prueba lo
  note. `CLAVES_UNICAS` (línea 21) tampoco incluye `casos.slug`, que es único en la migración (línea 16).
- `app/Console/Commands/ContenidoGenerarClave.php:36-42` — el archivo de la clave privada se crea con `fopen($ruta, 'x')`
  y recién después se le aplica `chmod 0600`: durante un instante existe con los permisos por omisión del proceso.
  Aún está vacío en ese instante, pero el cierre correcto es crear ya con máscara restrictiva.
- `tests/Feature/Seguridad/IngresoConTotpTest.php:126` — `Artisan::call('panel:codigo-de-rescate', ...)` no comprueba
  el código de salida: si el comando falla, la prueba sigue y pasa por la marca puesta a mano en la línea siguiente.

## Patrones de diseño (Refactoring Guru)

No. Son tres correcciones puntuales sobre código existente; ningún patrón aporta.

## Tarea 1 — La prueba de esquema vigila la tabla `casos`

En `tests/Feature/EsquemaDiagramaTest.php`, solo añadir (sin tocar lo existente):

- En `ESQUEMA`, la entrada:
  `'casos' => ['id', 'slug', 'categoria', 'criticidad', 'titulo', 'resumen', 'cuerpo', 'stack', 'estado', 'publicado_en'],`
- En `CLAVES_UNICAS`, la entrada `['casos', 'slug'],`.

No hay rojo: la tabla ya existe con esas columnas. La prueba queda como candado.

Verde:
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/EsquemaDiagramaTest.php`
→ en verde, con el caso `casos` listado en el conjunto de datos.

## Tarea 2 — La clave privada nace con máscara restrictiva

En `ContenidoGenerarClave::handle()`: fijar `umask(0077)` antes de crear la carpeta y el archivo, y restaurar la
máscara anterior en un `finally`, de modo que se restaure también en los retornos por error. El `chmod($ruta, 0600)`
se conserva. Ningún otro cambio de comportamiento ni de mensajes.

Añadir al final de `tests/Feature/Contenido/ExportadorDeInstantaneaTest.php` (sin tocar lo existente):

```php
it('generar-clave deja carpeta y archivo cerrados aunque la máscara del proceso sea abierta, y la restaura', function () {
    $ruta = sys_get_temp_dir().'/claves-'.bin2hex(random_bytes(4)).'/sub/contenido.key';
    config(['contenido.clave_privada_archivo' => $ruta]);
    $previa = umask(0000);

    try {
        $this->artisan('contenido:generar-clave')->assertSuccessful();

        expect(umask())->toBe(0000)
            ->and(substr(sprintf('%o', fileperms($ruta)), -4))->toBe('0600')
            ->and(substr(sprintf('%o', fileperms(dirname($ruta))), -4))->toBe('0700')
            ->and(substr(sprintf('%o', fileperms(dirname($ruta, 2))), -4))->toBe('0700');
    } finally {
        umask($previa);
    }
});

it('generar-clave restaura la máscara también cuando falla porque la clave ya existe', function () {
    $ruta = sys_get_temp_dir().'/claves-'.bin2hex(random_bytes(4)).'/contenido.key';
    config(['contenido.clave_privada_archivo' => $ruta]);
    $this->artisan('contenido:generar-clave')->assertSuccessful();
    $previa = umask(0022);

    try {
        $this->artisan('contenido:generar-clave')->assertFailed();

        expect(umask())->toBe(0022);
    } finally {
        umask($previa);
    }
});
```

Estas pruebas pueden pasar ya antes del cambio (el `mkdir` actual pide `0700` y el `chmod` deja `0600`): son el candado
de que la máscara nueva no rompe nada y de que se restaura. Si alguna aserción resulta incumplible por el entorno, se
anota en el reporte con la salida literal; no se debilita.

Verde:
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Contenido/ExportadorDeInstantaneaTest.php`
→ en verde.

Comprobación del arquitecto (no del constructor): `grep -n 'umask' app/Console/Commands/ContenidoGenerarClave.php`
muestra la máscara fijada antes del `mkdir` y restaurada en `finally`.

## Tarea 3 — La prueba del rescate comprueba que el comando terminó bien

En `tests/Feature/Seguridad/IngresoConTotpTest.php:126`, envolver la llamada existente:
`expect(Artisan::call('panel:codigo-de-rescate', ['correo' => $usuario->email]))->toBe(0);`
Se añade una aserción; ninguna existente cambia. Si con ella la prueba falla, es un defecto real: se corrige el
código o se reporta con la salida literal, sin quitar la aserción.

Verde:
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Seguridad/IngresoConTotpTest.php`
→ en verde.

## Tarea final — Verificación completa

La registra el arquitecto con `verificar.sh endurecimiento-fase1 final '<comando>'`:

1. `~/bin/carga-segura pb-suite -- docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest`
   → suite completa en verde.
2. `~/bin/carga-segura pb-stan -- docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G` → 0 errores.
3. `docker compose exec -T app ./vendor/bin/pint --test` → sin diferencias.
4. `red-team-fuzzer --base develop .` y `universal-pattern-detector --base develop --with-semgrep .` → sin hallazgos altos.
5. `grep -n 'umask' app/Console/Commands/ContenidoGenerarClave.php` → muestra fijado y restauración.
6. `git status --porcelain` vacío.

## Reglas para el constructor

- Un commit por tarea, en español, sin atribución a IA: `PHPSTAN_HOOK_OMITIR=1 git commit --only -- <rutas>`. Sin push
  ni PR. No tocar `develop` ni las otras ramas.
- No leer ni modificar `.env` ni `auth.json`. No añadir dependencias.
- No correr la suite completa, PHPStan ni los escáneres. Las verificaciones van en primer plano con `verificar.sh`,
  con el comando literal de este plan.
- No borrar pruebas ni cambiar aserciones existentes. No tocar la skill, este plan ni `verificacion.txt`.
- No levantar, recrear ni borrar contenedores o volúmenes. No usar variables `CARGA_*`.
- Lo que no se pueda cumplir va a `.superpowers/minimax/endurecimiento-fase1/reporte.md` con evidencia.

## Fuera de alcance

- La prueba «riesgosa» `tests/Feature/MfaCodeNotificationSeEnviaTest.php:27` (heredada del scaffold; se corrige allá).
- Push, PR, fusión a `develop` o `main`.
- Cualquier funcionalidad nueva.

PLAN_LISTO
