**Revisión a11y-publica, ronda 1: hay dos cambios que pedir, ambos son huecos por donde la puerta deja pasar páginas públicas sin auditar.**

La compuerta de `verificacion.txt` está bien y el resto del diff cumple el plan; el detalle va después de la lista.

## Cambios pedidos

1. **`config/accesibilidad-publica.txt:13-23` — la lista no cubre las fuentes de dos de las tres páginas auditadas.**
   - **Qué está mal:** `e2e/rutas-publicas.json` audita `/admin/login` y `/admin/password-reset/request`, pero ningún patrón cubre sus fuentes. Un PR que solo toque `app/Filament/Pages/Auth/Ingresar.php` da `publico=false`, la auditoría queda `skipped` y la puerta pasa en verde. La Tarea 2 pedía ajustar los patrones al árbol real: quedó `resources/views/auth/`, que no existe, y faltan las rutas reales.
   - **Corrección:** agregar, cada uno con su comentario:
     - `app/Filament/Pages/Auth/`
     - `app/Providers/Filament/`
     - `public/css/panel.css`
     - `public/css/filament/`
   - **Tests:**
     - En `tests/Shell/toca-publico.bats`, caso de la configuración real: `app/Filament/Pages/Auth/Ingresar.php` ⇒ `true` y `app/Providers/Filament/AdminPanelProvider.php` ⇒ `true`.
     - El mismo caso en `tests/Feature/TocaPublicoShellTest.php` (`la configuración real reconoce…`).
   - **Verificación a registrar** (rojo antes, verde después): `bats tests/Shell/toca-publico.bats && ./vendor/bin/pest --filter=TocaPublicoShell && shellcheck tools/toca-publico.sh`.

2. **`app/Console/Commands/RutasPublicas.php:167-171` — una ruta pública sin nombre se descarta en silencio.**
   - **Qué está mal:** `if ($nombre === null) { continue; }` saca de la lista cualquier página GET pública sin `->name()`, por ejemplo un `Route::view('/privacidad', …)`. El contrato no pone el nombre como condición, y el docblock de la clase advierte justo contra dejar fuera una página pública. Hoy no cambia la salida de este repo, pero el comando viaja a cada sistema generado.
   - **Corrección:** no descartar; usar la ruta como nombre de respaldo: `$nombre = $ruta->getName() ?? '/'.ltrim($ruta->uri(), '/');`.
   - **Test:** en `tests/Feature/RutasPublicasTest.php`, registrar `Route::middleware('web')->get('/a11y-sin-nombre', fn () => 'x');` y exigir que `/a11y-sin-nombre` aparezca en la columna `ruta`.
   - **Sincronía:** `e2e/rutas-publicas.json` debe seguir idéntico al comando; si cambia, regenerarlo con el propio comando.
   - **Verificación a registrar** (rojo antes, verde después): `./vendor/bin/pest --filter=RutasPublicas && ./vendor/bin/phpstan analyse --memory-limit=2G app/Console/Commands/RutasPublicas.php && ./vendor/bin/pint --test app/Console/Commands/RutasPublicas.php tests/Feature/RutasPublicasTest.php`.

Tras ambos cambios, repetir la verificación final respetando el orden de cierre del plan: base y servidor arriba hasta el final, y como última entrada `docker ps … | grep -c a11y-publica-mariadb; git status --short`.

## Lo que está bien

- **Los dos comandos que frenaban la compuerta ya salen 0**, con el texto idéntico al del plan:
  - Tarea 3 (`pest && pint && phpstan` sobre `AccesibilidadPublicaE2eTest.php`): 15 tests en verde y PHPStan sin errores.
  - Tarea final (`typecheck && playwright` público con `BASE_URL` en 8155): 27 passed, dos veces.
- **Ningún par (tarea, comando) sin `--rojo` termina en rojo.** La suite completa da 1557 passed y 5 skipped; los dos escáneres, 0 hallazgos.
- **El orden de cierre se respetó:** la última entrada devuelve `0` y nada sin commitear, y `sin-commit.txt` está vacío.
- **El arreglo del test es legítimo:** sin `@phpstan-ignore`, sin `@var`, sin tocar `phpstan.neon`, y las aserciones no se debilitaron (`toHaveKey` con dos argumentos pasó a `Assert::assertArrayHasKey` con mensaje).
- **Seguridad:**
  - el detector y su configuración salen del checkout de la base, no del PR;
  - los SHA van por `env:`, sin `${{ }}` dentro del script;
  - `cambios` solo usa `actions/checkout` con el SHA fijado;
  - no hay secretos en el diff ni cambios fuera de alcance (`--with-deps` y el resto del job `e2e` quedaron intactos).

## Observaciones que no bloquean

- **`verificacion.txt:1423`** tiene un `fin … exit=1` sin su `inicio`: es el rastro del recorte que `hallazgos.md` admite en la segunda ronda. Las corridas posteriores del mismo comando lo superan, pero el plan prohíbe volver a recortar el archivo.
- **`hayNode()`** en `AccesibilidadPublicaE2eTest.php` solo comprueba que exista `node`, no su versión. El job de Pest usa Node 26 y no hay problema; con un Node que no importe `.ts` directamente, esas pruebas fallarían en vez de saltarse.

VEREDICTO: CAMBIOS
