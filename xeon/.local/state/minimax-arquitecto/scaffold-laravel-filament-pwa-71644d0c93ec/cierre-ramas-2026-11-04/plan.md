## Diagnóstico

- `sesion` no está instalado; la comprobación equivalente sí se ejecutó con `git status`, `git branch --show-current` y `git worktree list`.
- La rama actual es `bugfix/claude-correo-en-log-2026-10-29`, no una rama troncal. El árbol está limpio.
- `HEAD` es `a4b177d`, merge de `origin/develop` (`27aa4dc`), con integración ya comprometida. No hay código pendiente que volver a implementar.
- El endurecimiento de recuperación ya está versionado:
  - `app/Filament/Pages/Auth/SolicitarRecuperacion.php:32-74, 134-225`
  - `app/Notifications/Auth/RestablecerContrasenaNotification.php:22-44`
  - `app/Notifications/Canales/CorreoSaneado.php:17-31`
  - `app/Listeners/RegistrarAcceso.php:27-87`
  - `app/Support/Seguridad/HuellaDeCuenta.php:11-71`
  - pruebas en `tests/Feature/CorreoDeRecuperacionVaPorColaTest.php`, `FalloDeEnvioDeRecuperacionSinCorreoTest.php`, `TopeDeRecuperacionConcurrenteTest.php`, `TopeDeRecuperacionPorCuentaTest.php` y `SeudonimizarCorreosDeIngresosFallidosTest.php`.
- `CHANGELOG.md:10,17-44` ya documenta el endurecimiento de recuperación y la seudonimización; falta dejar explícita la integración de `origin/develop`.
- El repo real usa `sistema_test` en `Makefile:66-67`, `docker/mariadb-init/01-bd-de-pruebas.sql:4-21` y `tools/dev/test-aislado.sh:23-28`. No existe `graneros_test` en el código versionado. Por tanto, no usar `make test` para la corrida del stack `feria-cierre-hmac`; usar exactamente la vía directa indicada por la sesión.
- `phpstan.neon:4-5` fija nivel 8.
- `docker-compose.yml:1-3,61-62,109-110,160-161,199-200` fija nombres de contenedor; no levantar otro stack con esos nombres ni tocar contenedores ajenos.
- `docker-compose.yml:284-296` exige `REDIS_ACL_FILE`; no leer ni modificar archivos de credenciales.
- `git diff --name-only origin/develop...HEAD` no incluye `AccesoRecursosTest`, `AuditoriaFeriaTest`, `BuscarPuestoYFiscalizacionesUsanIndicesTest`, `PersonaResolverTest`, `RedisEndurecidoTest`, `DesenlaceTest.php`, `DesenlaceAlResolverTest.php` ni `PlantillasDeCierreTest.php`.

## Patrones de diseño (Refactoring Guru)

**No**. Es una tarea de cierre operativo, verificación y documentación; no introduce una colaboración estructural entre objetos ni una nueva abstracción de comportamiento.

## Tarea 1: Auditar el estado y fijar el alcance

**Archivos:** ninguno.

**Qué hacer:**

Ejecutar desde el worktree actual:

```bash
sesion estado . || true
git status --short --untracked-files=all
git branch --show-current
git worktree list
git diff --check
git diff --name-only origin/develop...HEAD
```

No hacer `checkout`, `switch`, `reset`, `stash`, `clean`, `merge`, `push` ni borrar worktrees.

El resultado esperado es:

- rama `bugfix/claude-correo-en-log-2026-10-29`;
- árbol de trabajo limpio;
- ningún archivo de credenciales, `.env*`, `.superpowers/` o informe sin autorización;
- ninguna modificación de código pendiente.

**Prueba completa:**

```bash
set -euo pipefail
test "$(git branch --show-current)" = "bugfix/claude-correo-en-log-2026-10-29"
test -z "$(git status --porcelain=v1 --untracked-files=all)"
git diff --check
git diff --name-only origin/develop...HEAD | rg -q 'AccesoRecursosTest|AuditoriaFeriaTest|BuscarPuestoYFiscalizacionesUsanIndicesTest|PersonaResolverTest|RedisEndurecidoTest|DesenlaceTest|DesenlaceAlResolverTest|PlantillasDeCierreTest' && exit 1 || true
```

**Verificación registrada:**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh correo-log-cierre 1 'git status --short --untracked-files=all && git branch --show-current && git diff --check && git diff --name-only origin/develop...HEAD'
```

Salida esperada: código `0`; estado vacío y sin los archivos de fallos preexistentes en el diff.

**Criterios de aceptación:**

- No se reimplementa ni se modifica código ya comprometido.
- No se crea un commit vacío.
- Se conserva la rama y el worktree actuales.

## Tarea 2: Verificar Pest completo y PHPStan 8

**Archivos:** ninguno.

**Qué hacer:**

Usar el stack ya levantado de este worktree:

- `feria-cierre-hmac-app-1`
- `feria-cierre-hmac-db-1`
- `feria-cierre-hmac-redis-1`

Comprobar primero que existen y están activos:

```bash
docker inspect feria-cierre-hmac-app-1 feria-cierre-hmac-db-1 feria-cierre-hmac-redis-1 >/dev/null
```

No ejecutar `make test`, porque en este checkout apunta a `sistema_test`; no sobrescribir credenciales del contenedor desde el host.

Preparar la base de pruebas:

```bash
docker exec feria-cierre-hmac-app-1 sh -lc 'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'
```

Ejecutar la suite:

```bash
docker exec feria-cierre-hmac-app-1 sh -lc 'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'
```

Ejecutar PHPStan nivel 8:

```bash
docker exec feria-cierre-hmac-app-1 sh -lc 'php -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
```

Si el stack no existe, no crear contenedores con los nombres fijos del compose. Usar un `COMPOSE_PROJECT_NAME` exclusivo y archivos ACL/variables efímeros fuera del repo; nunca imprimir sus valores. Si tampoco es posible, registrar el fallo literal y no declarar verde la verificación.

**Prueba completa:**

```bash
set -euo pipefail
docker inspect feria-cierre-hmac-app-1 feria-cierre-hmac-db-1 feria-cierre-hmac-redis-1 >/dev/null
docker exec feria-cierre-hmac-app-1 sh -lc 'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'
docker exec feria-cierre-hmac-app-1 sh -lc 'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'
docker exec feria-cierre-hmac-app-1 sh -lc 'php -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
```

**Verificaciones registradas:**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh correo-log-cierre 2 "docker exec feria-cierre-hmac-app-1 sh -lc 'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'"
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh correo-log-cierre 3 "docker exec feria-cierre-hmac-app-1 sh -lc 'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'"
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh correo-log-cierre 4 "docker exec feria-cierre-hmac-app-1 sh -lc 'php -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'"
```

Salidas esperadas:

- migración: código `0`, sin errores de acceso;
- Pest: `823 passed, 13 skipped, 4497 assertions, 0 failures`;
- PHPStan: código `0` y `[OK] No errors`.

En `reporte.md` deben constar también los fallos preexistentes conocidos, sin corregirlos:

- 15 fallos de `AccesoRecursosTest`, `AuditoriaFeriaTest`, `BuscarPuestoYFiscalizacionesUsanIndicesTest`, `PersonaResolverTest` y `RedisEndurecidoTest`;
- fallos de `DesenlaceTest.php`, `DesenlaceAlResolverTest.php` y `PlantillasDeCierreTest.php`.

Debe incluirse la salida literal disponible de cada corrida y el recuento real. No inventar salidas ni copiar valores secretos.

**Criterios de aceptación:**

- Suite y PHPStan se declaran verdes solo con código de salida `0`.
- No se arreglan tests fuera del diff de la rama.
- No se levantan contenedores que colisionen con otro worktree.
- No cambia ningún archivo de entorno o credencial.

## Tarea 3: Actualizar changelog y dejar el reporte de cierre

**Archivos:**

- Modificar `CHANGELOG.md`.
- Crear `reporte.md` en la raíz del repo.

**Qué cambiar:**

En `CHANGELOG.md`, bajo `## Sin publicar`, añadir una sección breve que documente la integración ya realizada:

```markdown
### Integración

- **Integración de `origin/develop` en la rama del correo del log**: incorpora la revisión vigente del hook de pre-push, el pin de Strix Guard, el ajuste del build y el `composer.lock` sincronizado.
```

Conservar los apartados existentes de seguridad, especialmente el endurecimiento de recuperación de contraseña en `CHANGELOG.md:19-44`; no duplicarlo ni modificar su comportamiento.

`reporte.md` debe contener:

1. rama, `HEAD` y estado inicial;
2. confirmación de que `sesion` no estaba instalado;
3. lista de cambios ya comprometidos y confirmación de que no había pendientes;
4. comandos exactos de migración, Pest y PHPStan;
5. código de salida real y salida literal no sensible;
6. evidencia de que los tests preexistentes no aparecen en `git diff --name-only origin/develop...HEAD`;
7. confirmación de que no se tocaron `.env*`, credenciales, `.superpowers/` ni archivos ajenos;
8. estado final limpio.

**Prueba completa antes del commit:**

```bash
set -euo pipefail
grep -Fq '## Sin publicar' CHANGELOG.md
grep -Fq 'Integración de `origin/develop` en la rama del correo del log' CHANGELOG.md
grep -Fq 'Tope por cuenta en la solicitud de recuperación de contraseña' CHANGELOG.md
test -s reporte.md
git diff --check
```

**Commit exacto:**

```bash
git add -- CHANGELOG.md reporte.md
git commit --only -m "docs: documenta la integración y verificación de la rama" -- CHANGELOG.md reporte.md
```

**Criterios de aceptación:**

- Un único commit documental para esta tarea.
- El mensaje está en español y no atribuye trabajo a ninguna IA.
- El reporte no contiene secretos ni valores de credenciales.
- No se modifica ningún archivo de aplicación, test, compose o plantilla de entorno.

## Tarea 4: Auditoría final y cierre limpio

**Archivos:** ninguno adicional.

**Prueba completa:**

```bash
set -euo pipefail
test -z "$(git status --porcelain=v1 --untracked-files=all)"
test -z "$(git diff --cached --name-only)"
git diff --check
git diff --name-only HEAD^ HEAD | sort
git diff --name-only HEAD^ HEAD | rg -q '^CHANGELOG\.md$'
git diff --name-only HEAD^ HEAD | rg -q '^reporte\.md$'
git diff --name-only HEAD^ HEAD | rg -q '(^|/)(\.env|\.env\.[^/]+|.*\.pem|auth\.json|\.superpowers/)' && exit 1 || true
```

**Verificación registrada:**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh correo-log-cierre final 'git status --short --untracked-files=all && git diff --check && git diff --name-only HEAD^ HEAD'
```

Salida esperada: código `0`, estado vacío y únicamente `CHANGELOG.md` y `reporte.md` en el commit documental.

No hacer push, abrir PR, mergear ni eliminar worktrees.

**Criterios de aceptación:**

- `git status` queda limpio.
- No quedan informes temporales, `.superpowers/`, plantillas de entorno modificadas ni archivos ajenos.
- La rama queda lista para que una persona autorizada abra el PR hacia `develop`.

## Fuera de alcance

- Cambiar el comportamiento de recuperación, login, correo, Redis, desenlace, cierre o panel.
- Corregir los fallos preexistentes de feria, Redis o desenlace.
- Modificar `Makefile`, `tools/dev/test-aislado.sh`, `docker-compose.yml`, `docker-compose.prod.yml`, `.env.example` o cualquier `.env`.
- Leer, crear, imprimir o versionar secretos, ACL reales, tokens, certificados o archivos de credenciales.
- Cambiar de rama o worktree.
- Hacer push, abrir PR, mergear o eliminar contenedores/worktrees ajenos.
- Crear nuevos patrones de diseño o refactorizaciones.
- Añadir más de la documentación mínima de cierre.

PLAN_LISTO
## Diagnóstico

- `sesion` no está instalado; la comprobación equivalente sí se ejecutó con `git status`, `git branch --show-current` y `git worktree list`.
- La rama actual es `bugfix/claude-correo-en-log-2026-10-29`, no una rama troncal. El árbol está limpio.
- `HEAD` es `a4b177d`, merge de `origin/develop` (`27aa4dc`), con integración ya comprometida. No hay código pendiente que volver a implementar.
- El endurecimiento de recuperación ya está versionado:
  - `app/Filament/Pages/Auth/SolicitarRecuperacion.php:32-74, 134-225`
  - `app/Notifications/Auth/RestablecerContrasenaNotification.php:22-44`
  - `app/Notifications/Canales/CorreoSaneado.php:17-31`
  - `app/Listeners/RegistrarAcceso.php:27-87`
  - `app/Support/Seguridad/HuellaDeCuenta.php:11-71`
  - pruebas en `tests/Feature/CorreoDeRecuperacionVaPorColaTest.php`, `FalloDeEnvioDeRecuperacionSinCorreoTest.php`, `TopeDeRecuperacionConcurrenteTest.php`, `TopeDeRecuperacionPorCuentaTest.php` y `SeudonimizarCorreosDeIngresosFallidosTest.php`.
- `CHANGELOG.md:10,17-44` ya documenta el endurecimiento de recuperación y la seudonimización; falta dejar explícita la integración de `origin/develop`.
- El repo real usa `sistema_test` en `Makefile:66-67`, `docker/mariadb-init/01-bd-de-pruebas.sql:4-21` y `tools/dev/test-aislado.sh:23-28`. No existe `graneros_test` en el código versionado. Por tanto, no usar `make test` para la corrida del stack `feria-cierre-hmac`; usar exactamente la vía directa indicada por la sesión.
- `phpstan.neon:4-5` fija nivel 8.
- `docker-compose.yml:1-3,61-62,109-110,160-161,199-200` fija nombres de contenedor; no levantar otro stack con esos nombres ni tocar contenedores ajenos.
- `docker-compose.yml:284-296` exige `REDIS_ACL_FILE`; no leer ni modificar archivos de credenciales.
- `git diff --name-only origin/develop...HEAD` no incluye `AccesoRecursosTest`, `AuditoriaFeriaTest`, `BuscarPuestoYFiscalizacionesUsanIndicesTest`, `PersonaResolverTest`, `RedisEndurecidoTest`, `DesenlaceTest.php`, `DesenlaceAlResolverTest.php` ni `PlantillasDeCierreTest.php`.

## Patrones de diseño (Refactoring Guru)

**No**. Es una tarea de cierre operativo, verificación y documentación; no introduce una colaboración estructural entre objetos ni una nueva abstracción de comportamiento.

## Tarea 1: Auditar el estado y fijar el alcance

**Archivos:** ninguno.

**Qué hacer:**

Ejecutar desde el worktree actual:

```bash
sesion estado . || true
git status --short --untracked-files=all
git branch --show-current
git worktree list
git diff --check
git diff --name-only origin/develop...HEAD
```

No hacer `checkout`, `switch`, `reset`, `stash`, `clean`, `merge`, `push` ni borrar worktrees.

El resultado esperado es:

- rama `bugfix/claude-correo-en-log-2026-10-29`;
- árbol de trabajo limpio;
- ningún archivo de credenciales, `.env*`, `.superpowers/` o informe sin autorización;
- ninguna modificación de código pendiente.

**Prueba completa:**

```bash
set -euo pipefail
test "$(git branch --show-current)" = "bugfix/claude-correo-en-log-2026-10-29"
test -z "$(git status --porcelain=v1 --untracked-files=all)"
git diff --check
git diff --name-only origin/develop...HEAD | rg -q 'AccesoRecursosTest|AuditoriaFeriaTest|BuscarPuestoYFiscalizacionesUsanIndicesTest|PersonaResolverTest|RedisEndurecidoTest|DesenlaceTest|DesenlaceAlResolverTest|PlantillasDeCierreTest' && exit 1 || true
```

**Verificación registrada:**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh correo-log-cierre 1 'git status --short --untracked-files=all && git branch --show-current && git diff --check && git diff --name-only origin/develop...HEAD'
```

Salida esperada: código `0`; estado vacío y sin los archivos de fallos preexistentes en el diff.

**Criterios de aceptación:**

- No se reimplementa ni se modifica código ya comprometido.
- No se crea un commit vacío.
- Se conserva la rama y el worktree actuales.

## Tarea 2: Verificar Pest completo y PHPStan 8

**Archivos:** ninguno.

**Qué hacer:**

Usar el stack ya levantado de este worktree:

- `feria-cierre-hmac-app-1`
- `feria-cierre-hmac-db-1`
- `feria-cierre-hmac-redis-1`

Comprobar primero que existen y están activos:

```bash
docker inspect feria-cierre-hmac-app-1 feria-cierre-hmac-db-1 feria-cierre-hmac-redis-1 >/dev/null
```

No ejecutar `make test`, porque en este checkout apunta a `sistema_test`; no sobrescribir credenciales del contenedor desde el host.

Preparar la base de pruebas:

```bash
docker exec feria-cierre-hmac-app-1 sh -lc 'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'
```

Ejecutar la suite:

```bash
docker exec feria-cierre-hmac-app-1 sh -lc 'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'
```

Ejecutar PHPStan nivel 8:

```bash
docker exec feria-cierre-hmac-app-1 sh -lc 'php -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
```

Si el stack no existe, no crear contenedores con los nombres fijos del compose. Usar un `COMPOSE_PROJECT_NAME` exclusivo y archivos ACL/variables efímeros fuera del repo; nunca imprimir sus valores. Si tampoco es posible, registrar el fallo literal y no declarar verde la verificación.

**Prueba completa:**

```bash
set -euo pipefail
docker inspect feria-cierre-hmac-app-1 feria-cierre-hmac-db-1 feria-cierre-hmac-redis-1 >/dev/null
docker exec feria-cierre-hmac-app-1 sh -lc 'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'
docker exec feria-cierre-hmac-app-1 sh -lc 'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'
docker exec feria-cierre-hmac-app-1 sh -lc 'php -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
```

**Verificaciones registradas:**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh correo-log-cierre 2 "docker exec feria-cierre-hmac-app-1 sh -lc 'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'"
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh correo-log-cierre 3 "docker exec feria-cierre-hmac-app-1 sh -lc 'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'"
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh correo-log-cierre 4 "docker exec feria-cierre-hmac-app-1 sh -lc 'php -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'"
```

Salidas esperadas:

- migración: código `0`, sin errores de acceso;
- Pest: `823 passed, 13 skipped, 4497 assertions, 0 failures`;
- PHPStan: código `0` y `[OK] No errors`.

En `reporte.md` deben constar también los fallos preexistentes conocidos, sin corregirlos:

- 15 fallos de `AccesoRecursosTest`, `AuditoriaFeriaTest`, `BuscarPuestoYFiscalizacionesUsanIndicesTest`, `PersonaResolverTest` y `RedisEndurecidoTest`;
- fallos de `DesenlaceTest.php`, `DesenlaceAlResolverTest.php` y `PlantillasDeCierreTest.php`.

Debe incluirse la salida literal disponible de cada corrida y el recuento real. No inventar salidas ni copiar valores secretos.

**Criterios de aceptación:**

- Suite y PHPStan se declaran verdes solo con código de salida `0`.
- No se arreglan tests fuera del diff de la rama.
- No se levantan contenedores que colisionen con otro worktree.
- No cambia ningún archivo de entorno o credencial.

## Tarea 3: Actualizar changelog y dejar el reporte de cierre

**Archivos:**

- Modificar `CHANGELOG.md`.
- Crear `reporte.md` en la raíz del repo.

**Qué cambiar:**

En `CHANGELOG.md`, bajo `## Sin publicar`, añadir una sección breve que documente la integración ya realizada:

```markdown
### Integración

- **Integración de `origin/develop` en la rama del correo del log**: incorpora la revisión vigente del hook de pre-push, el pin de Strix Guard, el ajuste del build y el `composer.lock` sincronizado.
```

Conservar los apartados existentes de seguridad, especialmente el endurecimiento de recuperación de contraseña en `CHANGELOG.md:19-44`; no duplicarlo ni modificar su comportamiento.

`reporte.md` debe contener:

1. rama, `HEAD` y estado inicial;
2. confirmación de que `sesion` no estaba instalado;
3. lista de cambios ya comprometidos y confirmación de que no había pendientes;
4. comandos exactos de migración, Pest y PHPStan;
5. código de salida real y salida literal no sensible;
6. evidencia de que los tests preexistentes no aparecen en `git diff --name-only origin/develop...HEAD`;
7. confirmación de que no se tocaron `.env*`, credenciales, `.superpowers/` ni archivos ajenos;
8. estado final limpio.

**Prueba completa antes del commit:**

```bash
set -euo pipefail
grep -Fq '## Sin publicar' CHANGELOG.md
grep -Fq 'Integración de `origin/develop` en la rama del correo del log' CHANGELOG.md
grep -Fq 'Tope por cuenta en la solicitud de recuperación de contraseña' CHANGELOG.md
test -s reporte.md
git diff --check
```

**Commit exacto:**

```bash
git add -- CHANGELOG.md reporte.md
git commit --only -m "docs: documenta la integración y verificación de la rama" -- CHANGELOG.md reporte.md
```

**Criterios de aceptación:**

- Un único commit documental para esta tarea.
- El mensaje está en español y no atribuye trabajo a ninguna IA.
- El reporte no contiene secretos ni valores de credenciales.
- No se modifica ningún archivo de aplicación, test, compose o plantilla de entorno.

## Tarea 4: Auditoría final y cierre limpio

**Archivos:** ninguno adicional.

**Prueba completa:**

```bash
set -euo pipefail
test -z "$(git status --porcelain=v1 --untracked-files=all)"
test -z "$(git diff --cached --name-only)"
git diff --check
git diff --name-only HEAD^ HEAD | sort
git diff --name-only HEAD^ HEAD | rg -q '^CHANGELOG\.md$'
git diff --name-only HEAD^ HEAD | rg -q '^reporte\.md$'
git diff --name-only HEAD^ HEAD | rg -q '(^|/)(\.env|\.env\.[^/]+|.*\.pem|auth\.json|\.superpowers/)' && exit 1 || true
```

**Verificación registrada:**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh correo-log-cierre final 'git status --short --untracked-files=all && git diff --check && git diff --name-only HEAD^ HEAD'
```

Salida esperada: código `0`, estado vacío y únicamente `CHANGELOG.md` y `reporte.md` en el commit documental.

No hacer push, abrir PR, mergear ni eliminar worktrees.

**Criterios de aceptación:**

- `git status` queda limpio.
- No quedan informes temporales, `.superpowers/`, plantillas de entorno modificadas ni archivos ajenos.
- La rama queda lista para que una persona autorizada abra el PR hacia `develop`.

## Fuera de alcance

- Cambiar el comportamiento de recuperación, login, correo, Redis, desenlace, cierre o panel.
- Corregir los fallos preexistentes de feria, Redis o desenlace.
- Modificar `Makefile`, `tools/dev/test-aislado.sh`, `docker-compose.yml`, `docker-compose.prod.yml`, `.env.example` o cualquier `.env`.
- Leer, crear, imprimir o versionar secretos, ACL reales, tokens, certificados o archivos de credenciales.
- Cambiar de rama o worktree.
- Hacer push, abrir PR, mergear o eliminar contenedores/worktrees ajenos.
- Crear nuevos patrones de diseño o refactorizaciones.
- Añadir más de la documentación mínima de cierre.

PLAN_LISTO
