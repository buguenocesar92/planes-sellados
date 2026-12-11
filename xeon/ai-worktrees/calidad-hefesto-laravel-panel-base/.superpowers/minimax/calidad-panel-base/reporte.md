# Informe de construcción — calidad-panel-base

Repo `hefesto-laravel-panel-base` (entidad Hefesto). Rama `feature/claude-calidad-mundial`, base `origin/main` @ `2f3ab92`.
Plan: `.superpowers/minimax/calidad-panel-base/plan.md`. Evidencia de comandos: `verificacion.txt` (solo la escribe `verificar.sh`).

## Versiones resueltas (las que pide el plan, literales)

`composer install` en este worktree, con los rangos de `composer.json` (sin `composer.lock` versionado):

| Paquete | Versión resuelta |
|---|---|
| laravel/framework | v13.45.0 |
| filament/filament | v5.12.4 |
| livewire/livewire | v4.4.10 |
| bezhansalleh/filament-shield | 4.2.0 |
| spatie/laravel-activitylog | 4.12.3 |
| pestphp/pest | v4.7.8 |
| phpstan/phpstan | 2.3.7 |

`filament/filament` resolvió en **5.12.4**, por encima del piso de 5.12.2: no aplica el bloqueo de la Preparación.
Ojo con el aviso del plan: el `vendor/` del checkout principal está atrasado (5.10.2); el de ESTE worktree está al día
y es contra él que se re-verificó cada API citada (`RateLimiter::tooManyAttempts()`/`hit()`, `Query\Builder::$limit`/`$offset`,
`reorder()`, `Resource::getEloquentQuery()`, `Filament::getCurrentPanel()`).

## Qué quedó hecho

| Tarea | Qué arregla | Commit |
|---|---|---|
| 1 | `.pb-detalle`, `.pb-cifra` y `.pb-pie` legibles en oscuro (`--gray-400`, 6,74:1) | `57a86cd` |
| 2 | Palabras «bien» y «lento» a 4,5:1 en claro (`--success-700`, `--warning-700`) | `6523111` |
| 3 | Un aviso urgente lo dice con la palabra «Urgente», visible y fuera de todo `aria-hidden` | `0dffe46` |
| 4 | Los títulos se parten en líneas en vez de recortarse con elipsis | `0462301` |
| 5 | El alcance del feed se filtra en SQL; `canView()` queda como segunda llave | `56212d1` |
| 6 | «Reintentar» con tope de 3 por 30 s por persona, panel y tarjeta | `65248b2` + `abb3782` |

`abb3782` es la corrección que el arquitecto pidió tras la ronda 1: el test 7 de `tests/ReintentoConTopeTest.php` deja
`database.default` en una conexión que no existe y el `afterEach` resolvía el facade `DB` con ella, así que el test
fallaba en su propio cierre aunque el cuerpo pasara. El `beforeEach` guarda ahora la conexión original y el `afterEach`
la restaura antes de `DB::disableQueryLog()`. **El test no se tocó**; lo que se corrigió fue su limpieza.

## Verificaciones

- Por tarea: el test puntual (`pest tests/…`), el rojo antes del código (`--rojo`) y el verde después.
- Final: `composer test` (suite completa), `composer stan` (PHPStan nivel 8 sobre `src`), `vendor/bin/pint --test`,
  `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.
- Los códigos de salida reales están en `verificacion.txt`.
- Los dos escáneres estáticos no dan hallazgos ALTO ni MEDIO. Quedan 3 BAJO sobre `MovimientoReciente::cambios()`
  (método extenso y dos `match` con 5–6 ramas): el plan dice explícitamente que la solución NO amerita patrón de
  diseño, así que no se introduce ninguno y no se tocan.

## Lo que NO quedó verificado (declarado, no ejecutado)

- **Comprobación en navegador** (claro y oscuro, 320 px, zoom 200 %): el plan la deja fuera de alcance. Los contrastes
  se garantizan por cálculo sobre la paleta por omisión de Filament y los tokens del kit; un panel con otra paleta
  (`->colors([...])`) o con tema propio tiene que recalcularlos.
- **CI de GitHub**: la suite completa y PHPStan los corre el CI del PR, no este Xeon.

## Notas de la construcción

- Sin Docker ni contenedores: los comandos del plan se corrieron con `~/bin/carga-segura`, sin definir `CARGA_MAX*`.
- No se tocó `phpstan.neon`, `composer.json` ni el workflow del CI (fuera de alcance).
- No se hizo push ni PR: el plan los deja fuera de alcance. La rama queda local con 7 commits sobre `origin/main`.
