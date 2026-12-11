# deps-mfa-livewire — el arnés del test de MFA firma el snapshot como Livewire 4.4.11

Zona sensible (autenticación). Construye Codex (opción B: sin red, sin docker, sin gh; el script commitea). Revisa Claude (opus). Confirma Copilot. Constructor y confirmador son ambos GPT: queda declarado.

## Diagnóstico (cerrado por la crítica de opus, comprobado en el vendor)

- Rama `bugfix/deps-composer-audit` (PR #37), commit de8078c: solo cambia `composer.lock` (cierra 40 avisos de `composer audit`). Las versiones exactas antes/después están en `git diff de8078c~1 de8078c -- composer.lock`; entre ellas `livewire/livewire` sube de 4.4.8 a 4.4.11.
- `vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php:96-111` (4.4.11) exige `memo.origin` y `memo.route` en el snapshot. `:115` responde 404 si `memo.origin` no coincide con el host de la petición. `:195` responde 404 si `memo.route` no es `{uri, domain}` de la ruta que resuelve `memo.path`.
- `tests/Feature/MfaProtegeAccionesTest.php:137-141`: `actualizacionLivewireDesde()` reescribe solo `memo.path` y `memo.method`; `memo.route` queda con el valor del snapshot de `livewire(VerificarMfa::class)`, generado sin ruta (`PersistentMiddleware.php:44`). Livewire responde 404 ANTES de aplicar ningún middleware.
- Conclusión: el arnés quedó desfasado por un endurecimiento de Livewire. La protección del segundo factor no se perdió. Los 3 casos rojos del CI (los que usan el arnés) fallan por eso.

## Patrones de diseño (Refactoring Guru)
¿Amerita un patrón? No: es adaptar un arnés de test a la API de Livewire 4.4.11; el patrón (middleware persistente probado contra el endpoint real) ya existe en este archivo.

## Tarea 1 — el arnés firma `memo.route` y `memo.origin`; candados nuevos probados

En `tests/Feature/MfaProtegeAccionesTest.php`, y en ningún otro archivo:

1. Firma nueva: `actualizacionLivewireDesde(array $snapshotBase, string $path, array $memoForzado = []): TestResponse`. Dentro del `try` de las líneas ~127-135, escribir literal `$ruta = app('router')->getRoutes()->match(Request::create($path, 'GET'));` sin otros cambios al `catch`. Después de fijar `path` y `method`:
   - `$snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()];`
   - NO reescribir `memo.origin`: el snapshot base ya lo trae (`PersistentMiddleware.php:43`).
   - `$snapshot['memo'] = array_replace($snapshot['memo'], $memoForzado);`
   - quitar y regenerar el checksum como hoy (`unset` + `Checksum::generate`).
   Si la forma exacta de `route` en el vendor difiere, usar la del vendor y citar la línea en `.superpowers/minimax/deps-mfa-livewire/notas.md`.
2. Agregar 3 casos nuevos. En los tres, `session()->put('auth.two_factor_verified', true)` antes de la petición, así un 404 solo puede venir del candado de Livewire:
   - «el update llega de verdad al componente»: `actualizacionLivewireDesde($snapshot, '/admin/usuarios')` → `assertOk()`; `$json = json_decode($respuesta->json('components.0.snapshot'), true)`; `expect($json['memo']['name'])->toBe($snapshot['memo']['name'])`; `expect($json['memo']['path'])->toBe('admin/usuarios')`; `expect($json['memo']['route'])->toBe(['uri' => 'admin/usuarios', 'domain' => null])` (si el panel usa dominio, el de la ruta); `expect($json['checksum'])->toBeString()`.
   - «un snapshot con memo.route desalineado se rechaza con 404»: `actualizacionLivewireDesde($snapshot, '/admin/usuarios', ['route' => ['uri' => 'verificar-mfa', 'domain' => null]])` → `assertNotFound()`. Comentario: candado de binding de ruta de Livewire 4.4.11 (`PersistentMiddleware.php:195`), la causa del 404 que rompió el arnés.
   - «un snapshot con memo.origin ajeno se rechaza con 404»: `actualizacionLivewireDesde($snapshot, '/admin/usuarios', ['origin' => 'http://otro.example'])` → `assertNotFound()`. Comentario: defensa contra reutilizar snapshots entre hosts (`PersistentMiddleware.php:115`).
3. Prohibido: cambiar o aflojar las aserciones existentes (`assertRedirect(route('mfa.verify'))`, `assertOk()`), `skip`/`markTestSkipped`, borrar casos, tocar `app/`, `vendor/`, `composer.json`, `composer.lock`, `.env*`, `.githooks`, `.github/`, `phpunit.xml`, y commitear `sistema_test`.
4. Si al leer el vendor resulta que la protección SÍ se perdió (caso b): detenerse, escribirlo en `.superpowers/minimax/deps-mfa-livewire/notas.md` con archivo:línea y NO tocar nada más.

Casos que deben existir al final (10), por nombre:
1. el segundo factor está declarado como persistente en Livewire
2. una sesión sin verificar el segundo factor no llega al panel
3. sin verificar el segundo factor no se obtiene el snapshot para operar
4. verificado el segundo factor, el panel sigue funcionando
5. sin el segundo factor, una acción real del panel no llega a ejecutarse
6. verificado el segundo factor, la acción real del panel sí pasa
7. la propia pantalla de verificación nunca queda bloqueada
8. el update llega de verdad al componente
9. un snapshot con memo.route desalineado se rechaza con 404
10. un snapshot con memo.origin ajeno se rechaza con 404

Commit: `git -c core.fsmonitor=false commit --only -- tests/Feature/MfaProtegeAccionesTest.php` (lo hace el script determinista).

Verificación local (el constructor no tiene base de datos: `phpunit.xml:26` fuerza `sistema_test` compartida y el aislamiento exige Docker, que este plan no permite; Pest de este archivo y la suite completa los ejecuta el CI del PR #37, y el coordinador exige «Pint + Pest» en pass por nombre antes de fusionar):
- `php -l tests/Feature/MfaProtegeAccionesTest.php`
- `./vendor/bin/pint --test tests/Feature/MfaProtegeAccionesTest.php`
- `test "$(grep -cE "^it\('" tests/Feature/MfaProtegeAccionesTest.php)" = 10`
- `grep -q "memo'\]\['route'\]" tests/Feature/MfaProtegeAccionesTest.php && grep -q 'memoForzado' tests/Feature/MfaProtegeAccionesTest.php`
- `! git diff --name-only de8078c -- app vendor composer.json composer.lock phpunit.xml .github .githooks '.env*' | grep -q . && ! git ls-files --error-unmatch sistema_test 2>/dev/null`

`composer audit` lo corre el arquitecto y el CI, no el constructor (necesita red).

## Fuera de alcance
- Otras subidas o bajadas de dependencias; el lock no se toca.
- Código de la app, workflows, desplegar.yml.
- Rediseñar el MFA.

## Crítica
Ronda 2 (opus, OBJECIONES, 8 puntos): incorporados 1 (PHPStan fuera: phpstan.neon:18-21 excluye tests/), 2 (origin no se reescribe), 3 (firma con $memoForzado), 4 (sesión verificada en los casos nuevos), 6 (candado de rutas completo), 7 (aserción de memo.route), 8 (asignación literal). El 5 (Pest antes de aprobar) no se puede cumplir en el Xeon: tools/dev/test-aislado.sh necesita la imagen del stack recordatorios-app-frankenphp, que no existe localmente (4-dic, «No pude deducir la imagen del stack»), y levantar el stack no está en alcance. Pest de este archivo lo ejecuta el CI del PR #37 y el coordinador exige «Pint + Pest» en pass por nombre, con estos 10 casos en el log, antes de fusionar. Por eso se sella con ARQ_CRITICA_PLAN=0.

Crítica de opus (critica-plan.md, OBJECIONES, 12 puntos) incorporada completa en esta versión: diagnóstico cerrado (1), sin downgrade (2), audit fuera del constructor (3), aserciones exactas (4), candados de route y origin (5, 6), 10 casos por nombre (7), sin suite completa ni DB compartida (8), ruta de notas (9), versiones desde el lock (10), PHPStan acotado (11), commit explícito (12).

PLAN_LISTO
