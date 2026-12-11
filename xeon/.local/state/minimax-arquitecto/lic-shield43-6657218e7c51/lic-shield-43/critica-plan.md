## Crítica del plan `lic-shield-43` (tercera ronda)

Contrasté las afirmaciones del plan contra el código del worktree y no encontré nada que bloquee:

- **Closure de Shield:** en `app/Providers/AppServiceProvider.php:84-91` declara `string $affix` y no usa `$case`. El reemplazo de `:87-89` deja intacto el `)` de `:90` y el `alias` de `:97`. La línea 75 es la que el plan cita para insertar el comentario.
- **Config de Shield:** en `config/filament-shield.php`, el bloque de `:53-61` es el comentario más `permissions` (`_` + `snake`), y `custom_permissions` contiene solo `access_panel_admin` (`:122-124`). Las exclusiones de páginas están en `:105-110`, `resources.manage` en `:88-96` y `merge => true` en `:65`. Todo coincide.
- **Comando `shield:generate`:** en `GenerateCommand.php` admite `--option=permissions`, `--panel` y `--all`. Con `--all` llama a `generateCustomPermissions()` (`:124-126`), así que el test con BD también exige el permiso custom. `Prohibitable` (`:73`) no bloquea en tests: `PermisosRolesSeeder.php:32-37` ya lo invoca con los mismos argumentos y los tests que siembran pasan.
- **Archivos de evidencia:** `.gitignore:20` y `:51` ignoran `/.superpowers/`. Por eso `reporte.md`, `bloqueo.md` y los archivos del arquitecto no ensucian el `git status` exacto de los pasos 7b y 12.
- **Pest:** `tests/Pest.php:17-19` no aplica `RefreshDatabase` a `Feature`, así que `ClavesPermisosShieldTest` corre sin BD como dice el plan.
- **CHANGELOG:** la línea en blanco 4 y la viñeta «Seguridad (2026-12-01)» de la línea 5 coinciden con el punto de inserción.
- **CI:** `ci.yml:7-9` (solo `workflow_dispatch` y push a main/develop) confirma que hace falta despachar el run a mano para el commit de la Tarea 1.
- **Seeder:** los permisos propios de `PermisosRolesSeeder.php:53-59` están todos entre las 119 claves medidas.
- **Calidad de los tests:** la instantánea no depende solo del generador. Se valida contra `medida-420.json` con `diff` y contra nombres literales con `instantanea-ok.py`. El 4.º caso aísla la rama `custom` del closure y el plan reconoce que con 4.2.0 pasa por trivialidad. El rojo exige el texto exacto del error. El conteo de commits y del fixture impide regenerar la instantánea en silencio.
- **Seguridad:** el cambio no abre vectores de inyección, IDOR, SSRF ni de secretos. Sin `affix` y fuera de `custom`, el closure lanza una excepción en vez de inventar una clave. El riesgo del `|| true` en el arranque de producción queda documentado y fuera de alcance.

Una observación menor, que no cambia el resultado: el paso 12 de la Tarea 2 dice «si algo cambió en `public/`: `git checkout -- public/`», mientras que el paso 2 ya obliga a detenerse si `public/` no queda limpio tras `filament:assets`. El paso 12 solo se alcanza con `public/` limpio, así que la contradicción no tiene efecto práctico. Además, `git checkout` no quitaría archivos sin seguimiento, y esos los atrapa igual la regla «cualquier otro archivo: `bloqueo.md`».

CRITICA: SIN_OBJECIONES
