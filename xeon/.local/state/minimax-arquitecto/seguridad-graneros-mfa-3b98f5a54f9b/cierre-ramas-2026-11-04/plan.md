## Diagnóstico

- `sesion` no está instalado. Se ejecutaron las comprobaciones Git requeridas.
- El árbol está limpio; no hay cambios sin commitear ni archivos no rastreados. Rama actual: `bugfix/minimax-cve-2026-10-27`.
- `HEAD` (`d24e5a5a`) integra `origin/develop`, pero la integración descartó el endurecimiento de recuperación. La evidencia es verificable: `TopeDeRecuperacion.php` existe en `497db9d8`, pero no en `HEAD` ni en `origin/develop`.
- La recuperación actual llama directamente a `Password::sendResetLink()` en [routes/web.php:111](/home/cesar/Dev/muni/seguridad-graneros-mfa/routes/web.php:111), sin tope por cuenta ni `Timebox` común.
- [config/seguridad.php:32](/home/cesar/Dev/muni/seguridad-graneros-mfa/config/seguridad.php:32) no declara `recuperaciones_por_hora`.
- Los limitadores aún usan el correo normalizado directamente en [AppServiceProvider.php:487](/home/cesar/Dev/muni/seguridad-graneros-mfa/app/Providers/AppServiceProvider.php:487) y SHA-1 en [Ingresar.php:280](/home/cesar/Dev/muni/seguridad-graneros-mfa/app/Filament/Pages/Auth/Ingresar.php:280).
- La notificación actual no implementa `ShouldQueue` ni `ShouldBeEncrypted` en [RestablecerContrasenaNotification.php:12](/home/cesar/Dev/muni/seguridad-graneros-mfa/app/Notifications/Auth/RestablecerContrasenaNotification.php:12).
- El endurecimiento completo que falta representa 22 archivos, aproximadamente 2100 inserciones y 65 eliminaciones. Supera la unidad revisable de menos de 20 KB y contradice “no cambiar comportamiento”.
- El repositorio documenta `sistema_test`, no `graneros_test`: [Makefile:93-122](/home/cesar/Dev/muni/seguridad-graneros-mfa/Makefile:93) y [phpunit.xml:22](/home/cesar/Dev/muni/seguridad-graneros-mfa/phpunit.xml:22). La vía aislada recomendada es [tools/dev/test-aislado.sh:1](/home/cesar/Dev/muni/seguridad-graneros-mfa/tools/dev/test-aislado.sh:1).
- No se encontró un archivo versionado de crítica/revisión anterior. No se tocará ningún `bloqueo.md`.

## Patrones de diseño (Refactoring Guru)

**No.** Esta primera parte es una auditoría de integridad y cierre Git; no introduce un diseño nuevo. El canal saneado existente podrá conservar su implementación actual, pero no debe rediseñarse en esta tarea.

## Tarea 1: Bloqueo de integridad antes del cierre

**Archivos a crear/modificar:** ninguno.

Ejecutar como prueba completa de la precondición:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-ramas-2026-11-04 1 --rojo 'set -e; test -z "$(git status --porcelain=v1 --untracked-files=all)"; test -f app/Support/Seguridad/TopeDeRecuperacion.php; grep -Fq "TopeDeRecuperacion::solicitar" routes/web.php; grep -Fq "recuperaciones_por_hora" config/seguridad.php; grep -Fq "ShouldBeEncrypted, ShouldQueue" app/Notifications/Auth/RestablecerContrasenaNotification.php'
```

Salida esperada sobre el HEAD actual:

```text
el comando real termina con exit=1 en la primera comprobación de endurecimiento ausente
verificar.sh termina con exit=0 porque se usó --rojo
```

Criterios de aceptación:

- Confirmar que el árbol está limpio.
- Confirmar que la integración de `develop` sí está presente.
- Confirmar y documentar que el endurecimiento no está presente en el árbol actual.
- Detener el cierre: no declarar verde, no actualizar el changelog afirmando que el endurecimiento está integrado y no crear un commit cosmético.

## Tarea 2: Verificación condicionada del árbol corregido

**Archivos a crear/modificar:** ninguno.

Solo después de resolver la discrepancia de la Tarea 1, ejecutar la vía documentada del repo, sin usar `make test` contra otro worktree:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-ramas-2026-11-04 2 'tools/dev/test-aislado.sh cierre20261104'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-ramas-2026-11-04 2 'docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -v "$PWD/vendor:/app/vendor:ro" -w /app -e HOME=/tmp seguridad-graneros-app php -d memory_limit=1G ./vendor/bin/phpstan analyse --no-progress'
```

Salida esperada:

```text
Pest termina con exit=0, sin fallos; se conserva la cuenta literal emitida por Pest
PHPStan termina con:
[OK] No errors
Cada registro de verificar.sh conserva el código real exit=0
```

Criterios de aceptación:

- No usar `graneros_test`: este checkout declara `sistema_test`.
- No generar ni imprimir valores de `DB_ROOT_PASSWORD`, `DB_PASSWORD`, `REDIS_PASSWORD` o `REDIS_ACL_FILE`.
- No arrancar un Compose con nombres fijos si ya están ocupados.
- No declarar verde una corrida no ejecutada.

## Tarea 3: Documentación y cierre autorizado

**Archivos exactos:**

- Modificar `CHANGELOG.md`, solo después de que el código realmente contenga ambos cambios.
- Crear únicamente el informe local `.superpowers/minimax/cierre-ramas-2026-11-04/reporte.md`; no crear un `reporte.md` rastreable en la raíz.

En `CHANGELOG.md`, bajo `## [Sin publicar]` y `### Cambiado`, documentar:

```markdown
- La rama conserva la integración de `origin/develop` realizada en `d24e5a5a`.
  El endurecimiento de recuperación de contraseña queda integrado: tope por cuenta,
  respuesta neutra, cola cifrada, espera común y saneamiento de fallos del transporte.
```

El informe debe registrar:

- estado Git inicial y final;
- commits revisados;
- comandos exactos de Pest y PHPStan;
- salida literal y códigos de salida;
- fallos preexistentes de feria y desenlace, con evidencia de que no pertenecen al diff de esta rama;
- ausencia de cambios en plantillas de entorno;
- ausencia de secretos.

Verificación:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-ramas-2026-11-04 3 'git diff --check && git status --short --untracked-files=all'
```

Salida esperada:

```text
sin salida de git diff --check
git status sin líneas
exit=0
```

Si hay cambios autorizados únicamente en `CHANGELOG.md`:

```bash
git commit --only -- CHANGELOG.md -m "docs(changelog): documenta integración y recuperación endurecida"
```

## Fuera de alcance

- Reimplementar o fusionar los 22 archivos del endurecimiento en esta unidad de menos de 20 KB; requiere una tarea separada y autorización explícita.
- Cambiar comportamiento de recuperación, MFA, desenlace, cierre o panel.
- Reparar los fallos preexistentes de feria o desenlace.
- Tocar `.env`, `.env.example`, `docker-compose*.yml`, ACL de Redis, `auth.json`, llaves o certificados.
- Borrar, renombrar o detener contenedores de otros worktrees.
- Editar o borrar `bloqueo.md`.
- Añadir informes, `.superpowers/` o archivos temporales al diff Git.
- Hacer push, abrir PR o hacer merge.

PLAN_LISTO
## Diagnóstico

- `sesion` no está instalado. Se ejecutaron las comprobaciones Git requeridas.
- El árbol está limpio; no hay cambios sin commitear ni archivos no rastreados. Rama actual: `bugfix/minimax-cve-2026-10-27`.
- `HEAD` (`d24e5a5a`) integra `origin/develop`, pero la integración descartó el endurecimiento de recuperación. La evidencia es verificable: `TopeDeRecuperacion.php` existe en `497db9d8`, pero no en `HEAD` ni en `origin/develop`.
- La recuperación actual llama directamente a `Password::sendResetLink()` en [routes/web.php:111](/home/cesar/Dev/muni/seguridad-graneros-mfa/routes/web.php:111), sin tope por cuenta ni `Timebox` común.
- [config/seguridad.php:32](/home/cesar/Dev/muni/seguridad-graneros-mfa/config/seguridad.php:32) no declara `recuperaciones_por_hora`.
- Los limitadores aún usan el correo normalizado directamente en [AppServiceProvider.php:487](/home/cesar/Dev/muni/seguridad-graneros-mfa/app/Providers/AppServiceProvider.php:487) y SHA-1 en [Ingresar.php:280](/home/cesar/Dev/muni/seguridad-graneros-mfa/app/Filament/Pages/Auth/Ingresar.php:280).
- La notificación actual no implementa `ShouldQueue` ni `ShouldBeEncrypted` en [RestablecerContrasenaNotification.php:12](/home/cesar/Dev/muni/seguridad-graneros-mfa/app/Notifications/Auth/RestablecerContrasenaNotification.php:12).
- El endurecimiento completo que falta representa 22 archivos, aproximadamente 2100 inserciones y 65 eliminaciones. Supera la unidad revisable de menos de 20 KB y contradice “no cambiar comportamiento”.
- El repositorio documenta `sistema_test`, no `graneros_test`: [Makefile:93-122](/home/cesar/Dev/muni/seguridad-graneros-mfa/Makefile:93) y [phpunit.xml:22](/home/cesar/Dev/muni/seguridad-graneros-mfa/phpunit.xml:22). La vía aislada recomendada es [tools/dev/test-aislado.sh:1](/home/cesar/Dev/muni/seguridad-graneros-mfa/tools/dev/test-aislado.sh:1).
- No se encontró un archivo versionado de crítica/revisión anterior. No se tocará ningún `bloqueo.md`.

## Patrones de diseño (Refactoring Guru)

**No.** Esta primera parte es una auditoría de integridad y cierre Git; no introduce un diseño nuevo. El canal saneado existente podrá conservar su implementación actual, pero no debe rediseñarse en esta tarea.

## Tarea 1: Bloqueo de integridad antes del cierre

**Archivos a crear/modificar:** ninguno.

Ejecutar como prueba completa de la precondición:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-ramas-2026-11-04 1 --rojo 'set -e; test -z "$(git status --porcelain=v1 --untracked-files=all)"; test -f app/Support/Seguridad/TopeDeRecuperacion.php; grep -Fq "TopeDeRecuperacion::solicitar" routes/web.php; grep -Fq "recuperaciones_por_hora" config/seguridad.php; grep -Fq "ShouldBeEncrypted, ShouldQueue" app/Notifications/Auth/RestablecerContrasenaNotification.php'
```

Salida esperada sobre el HEAD actual:

```text
el comando real termina con exit=1 en la primera comprobación de endurecimiento ausente
verificar.sh termina con exit=0 porque se usó --rojo
```

Criterios de aceptación:

- Confirmar que el árbol está limpio.
- Confirmar que la integración de `develop` sí está presente.
- Confirmar y documentar que el endurecimiento no está presente en el árbol actual.
- Detener el cierre: no declarar verde, no actualizar el changelog afirmando que el endurecimiento está integrado y no crear un commit cosmético.

## Tarea 2: Verificación condicionada del árbol corregido

**Archivos a crear/modificar:** ninguno.

Solo después de resolver la discrepancia de la Tarea 1, ejecutar la vía documentada del repo, sin usar `make test` contra otro worktree:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-ramas-2026-11-04 2 'tools/dev/test-aislado.sh cierre20261104'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-ramas-2026-11-04 2 'docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -v "$PWD/vendor:/app/vendor:ro" -w /app -e HOME=/tmp seguridad-graneros-app php -d memory_limit=1G ./vendor/bin/phpstan analyse --no-progress'
```

Salida esperada:

```text
Pest termina con exit=0, sin fallos; se conserva la cuenta literal emitida por Pest
PHPStan termina con:
[OK] No errors
Cada registro de verificar.sh conserva el código real exit=0
```

Criterios de aceptación:

- No usar `graneros_test`: este checkout declara `sistema_test`.
- No generar ni imprimir valores de `DB_ROOT_PASSWORD`, `DB_PASSWORD`, `REDIS_PASSWORD` o `REDIS_ACL_FILE`.
- No arrancar un Compose con nombres fijos si ya están ocupados.
- No declarar verde una corrida no ejecutada.

## Tarea 3: Documentación y cierre autorizado

**Archivos exactos:**

- Modificar `CHANGELOG.md`, solo después de que el código realmente contenga ambos cambios.
- Crear únicamente el informe local `.superpowers/minimax/cierre-ramas-2026-11-04/reporte.md`; no crear un `reporte.md` rastreable en la raíz.

En `CHANGELOG.md`, bajo `## [Sin publicar]` y `### Cambiado`, documentar:

```markdown
- La rama conserva la integración de `origin/develop` realizada en `d24e5a5a`.
  El endurecimiento de recuperación de contraseña queda integrado: tope por cuenta,
  respuesta neutra, cola cifrada, espera común y saneamiento de fallos del transporte.
```

El informe debe registrar:

- estado Git inicial y final;
- commits revisados;
- comandos exactos de Pest y PHPStan;
- salida literal y códigos de salida;
- fallos preexistentes de feria y desenlace, con evidencia de que no pertenecen al diff de esta rama;
- ausencia de cambios en plantillas de entorno;
- ausencia de secretos.

Verificación:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-ramas-2026-11-04 3 'git diff --check && git status --short --untracked-files=all'
```

Salida esperada:

```text
sin salida de git diff --check
git status sin líneas
exit=0
```

Si hay cambios autorizados únicamente en `CHANGELOG.md`:

```bash
git commit --only -- CHANGELOG.md -m "docs(changelog): documenta integración y recuperación endurecida"
```

## Fuera de alcance

- Reimplementar o fusionar los 22 archivos del endurecimiento en esta unidad de menos de 20 KB; requiere una tarea separada y autorización explícita.
- Cambiar comportamiento de recuperación, MFA, desenlace, cierre o panel.
- Reparar los fallos preexistentes de feria o desenlace.
- Tocar `.env`, `.env.example`, `docker-compose*.yml`, ACL de Redis, `auth.json`, llaves o certificados.
- Borrar, renombrar o detener contenedores de otros worktrees.
- Editar o borrar `bloqueo.md`.
- Añadir informes, `.superpowers/` o archivos temporales al diff Git.
- Hacer push, abrir PR o hacer merge.

PLAN_LISTO
