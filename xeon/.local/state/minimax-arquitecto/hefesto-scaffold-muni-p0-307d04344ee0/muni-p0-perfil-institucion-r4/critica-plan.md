No tengo objeciones bloqueantes. Revisé las afirmaciones del plan contra el código del worktree y coinciden.

**Lo que comprobé:**

- **Segundo factor (diagnóstico 1):**
  - El middleware `mfa` va después de `Authenticate` (`app/Providers/Filament/AdminPanelProvider.php:261-271`).
  - Sin `auth.two_factor_verified` redirige a `mfa.verify` (`app/Http/Middleware/TwoFactorAuthentication.php:42-44`).
  - El patrón de develop es el que el plan cita (`tests/Feature/MuestrarioDeComponentesTest.php:23`).
  - `$this->actingAs($admin);` aparece una sola vez en ese caso (`tests/Feature/PerfilDeInstitucionTest.php:32`).
- **Último super_admin (diagnóstico 2):**
  - `antesDeQuitar` solo bloquea si ninguna otra cuenta tiene el rol (`app/Support/GuardaDeRolAdministrador.php:76-88`).
  - La cuenta nueva del paso 2 se crea antes de `actingAs`, así que `antesDeAsignar` sale sin bloquear (`:46-50`).
  - La línea 58 es la indicada; las 80 y 98 son iguales, como dice el plan.
- **Zona horaria (diagnóstico 3):**
  - Filament solo aplica los valores por defecto con `fill(null)` (`vendor/filament/schemas/src/Concerns/HasState.php:423-427`).
  - Los textos «antes» de `PerfilDeInstitucion.php` coinciden (`:57-72` y `:154-157`).
  - El evento `saving` está en `app/Models/PerfilInstitucion.php:113-115`. `textoDe()` es privado, pero el closure de `booted()` tiene acceso porque está definido dentro de la misma clase.
  - La fábrica no trae `zona_horaria` (`database/factories/PerfilInstitucionFactory.php:20-28`). Por eso el caso con `null` explícito falla con NOT NULL solo con el commit A y pasa con el B.
- **Cierre de `RefreshDatabase` (diagnóstico 4):** al cerrar, el rollback usa `config('database.default')` evaluado en ese momento (`vendor/.../Foundation/Testing/RefreshDatabase.php:183-197` y `:206-211`). Restaurar la conexión en un `finally` corrige el problema.
- **Pie mutilado (diagnóstico 5):**
  - `storeUncompiledBlocks` corre antes de `compileComments` (`vendor/.../View/Compilers/BladeCompiler.php:293-300`).
  - El `@php` del comentario está en `resources/views/components/sitio/pie.blade.php:6`, y la línea 29 tiene exactamente los 12 espacios de sangría que indica el plan.
  - Las cuentas de `--numstat` del verde de la Tarea 2 cuadran: 4/1, 6/0 y 6/3.
  - `toContain('<footer')` no da un falso verde con el pie mutilado, porque `</footer>` no contiene `<footer`.
- **Excepción de `SinNombresDeOtraEntidadTest` (diagnóstico 6):**
  - Hoy hay 13 excepciones y, al borrar la de la línea 47, quedan 12.
  - La línea 25 del documento ya no contiene la palabra (`docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md:25`).
  - El test exige que cada excepción siga haciendo falta (`tests/Generador/SinNombresDeOtraEntidadTest.php:126-127`).
- **PortadaTest:** los dos casos citados exigen `<footer` y `Ley 21.719` (`tests/Feature/Sitio/PortadaTest.php:162` y `:189`), y los dos pasan con el pie corregido.
- **Herramientas:**
  - `estatico-r4.py` en disco es igual al del plan.
  - `.superpowers/` está en `.gitignore` (`:54`), así que la evidencia no ensucia los `git diff --name-only HEAD`.
  - `ci-github.sh` acepta `--repo`.
  - Las marcas `--rojo` de `verificar.sh` funcionan como el plan supone.
- **Seguridad:** no se amplían permisos ni entra ningún secreto. Los cambios en la base de datos solo tocan los tests.

**Observación menor (no bloquea):** en la nota «Crítica r4 ronda 1» (línea 422) dice «los seis casos que deben fallar», pero el criterio vigente de la Tarea 3 (a) enumera siete y la nota de la ronda 2 explica el cambio. Manda la Tarea 3. No cambia nada para quien ejecuta el plan.

**No pude verificar:** el texto literal del aviso en `origin/develop`, porque solo tenía herramientas de lectura y no podía correr `git show`. Si no coincide, lo detectan las dos comprobaciones estáticas (t9 y c2) y PortadaTest en GitHub.

CRITICA: SIN_OBJECIONES
