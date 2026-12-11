No encontré objeciones que obliguen a cambiar el plan. Lo contrasté con el código real y con Shield 4.2.0 instalado en el worktree `feria-menores-sin-shield`. No encontré una copia local de Shield 4.3.1, así que esa parte no la pude comprobar yo; el plan la hace comprobar con greps en la Tarea 2, paso 5.

**Lo que confirmé en el código:**
- El closure actual está en `app/Providers/AppServiceProvider.php:95-102`. Declara `string $affix` y `string $case` y no usa `$case`, así que el diagnóstico es correcto.
- El comentario que se pide insertar va después de la línea 88, que existe con ese texto exacto.
- `config/filament-shield.php:52-60` tiene el comentario «IMPORTANTE…» y el bloque `permissions` con `_` y `snake`. Con `merge => true` (`:64`) y `manage` en `:87-95`, RoleResource da 12 métodos únicos, que es lo que exige `instantanea-ok.py`.
- En 4.2.0, `buildPermissionKey` llama al closure con inyección por nombre (`vendor/.../FilamentShield.php:140-149`). La firma nueva, con `?string $affix` y valores por omisión, es compatible.
- En 4.2.0, los permisos custom se formatean con `case` (`HasEntityTransformers.php:74-82`). Con `snake`, `acceso_panel_feria` no cambia, así que la instantánea será la de producción.
- `shield:generate` acepta `--all`, `--option=permissions` y `--panel`, y con `--all` también genera los custom (`Commands/GenerateCommand.php:33-43` y `:124-126`).
- El panel tiene id `feria` (`app/Providers/Filament/FeriaPanelProvider.php:43`) y no define `->authGuard(`, así que su guard es `web`. Eso cuadra con la aserción de `guard_name`.
- `tests/Pest.php:16-18` no pone `RefreshDatabase` global, así que `uses(DatabaseTransactions::class)` no choca con nada.
- En el CI, `migrate`, `shield:generate --all --option=permissions --panel=feria` y `db:seed` corren antes de Pest (`.github/workflows/ci.yml:172`, `:183`, `:186`). Eso es lo que supone el test con BD cuando vacía la tabla dentro de la transacción.
- `CHANGELOG.md:3-5` tiene `## Sin publicar` y `### 2026-12-05 · Dependencias`, donde el plan inserta la entrada nueva.
- `lock-solo-shield.sh` y `instantanea-ok.py` existen y hacen lo que el plan dice. `claves-shield.php` arma exactamente la misma estructura que `clavesPermisosShield()`.

**Observaciones menores (no piden cambios):**
1. El test «como hace Octane» no comprueba que `forgetScopedInstances()` haya creado una instancia nueva. Aun así detecta lo que importa: si el closure se pierde al volver a resolver Shield, las claves cambian y el test falla.
2. Con 4.2.0, `ClavesPermisosShieldTest` compara contra una instantánea que sacó el mismo código en el mismo paso, así que en esa versión pasa siempre. Lo que de verdad ancla los datos es `instantanea-ok.py`, que exige los nombres exactos; es suficiente como test de caracterización.
3. Lo que el plan afirma sobre 4.3.1 (`validateSeparatorCaseCompatibility`, `resolveCustomPermissionKey`, `format_custom_permission_keys`) solo lo verifica el constructor en la Tarea 2, paso 5, que corta con `bloqueo.md` si algo no calza. Eso basta.
4. No pude comprobar dos cosas: si algo en `app/` o `bootstrap/` llama a `prohibitDestructiveCommands`, y si algún test ya usa `forgetScopedInstances`. Si existiera la primera en el entorno de pruebas, `shield:generate` devolvería FAILURE y el test con BD fallaría en el CI de la Tarea 1, que es justo la compuerta que el plan pone antes de publicar la subida.

CRITICA: SIN_OBJECIONES
