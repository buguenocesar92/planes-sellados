# inv-shared-1273: inventario a laravel-muni-shared 1.27.3

## Diagnóstico
Ronda de Brain (`/home/cesar/ai-worktrees/_planes/ronda-1273.txt`): las islas pasan a shared v1.27.3 (tag `74015fc`),
saltando 1.27.2. Entre 1.24 y 1.27.3 no hay migraciones ni configuración nueva; la bitácora rechaza un RUN
(`RunEnLaBitacora`). Revisado en `graneros/develop` (`445b4ab`): las llamadas a `Auditoria::registrar` solo mandan
`motivo`; `numero_documento` aparece solo en `Persona::exportarDatosPersonales()` (`app/Models/Persona.php:156`), la
exportación ARCO, que no pasa por la bitácora.

El arquitecto ya hizo el bump mecánico, commiteado antes de sellar:
- `composer.json:27`: `^1.27` → `^1.27.3`.
- `composer.lock`: solo `laravel-muni-shared` v1.27.1 → v1.27.3 (referencia `74015fca8046e44b7b98382aa74bef1d9560f146`).
- `composer audit --locked --no-dev`: sin avisos.

Falta lo que el constructor hace: `tests/Feature/RepositoriosDeComposerTest.php:55` fija la referencia de shared en
`31e24dc8b33207633db6e71a267867f19de90c30` (1.27.1). Con el lock nuevo, «composer.lock baja los cuatro paquetes de la
organización nueva con las mismas referencias» falla.

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: bump de dependencia.

## Reglas del constructor
- Worktree `/home/cesar/ai-worktrees/inv-shared-1273`, rama `bugfix/claude-shared-1273-20261204`.
- Solo se modifica la línea 55 de `tests/Feature/RepositoriosDeComposerTest.php`. Prohibido tocar composer, Docker,
  `CARGA_MAX*`, push, `verificacion.txt` y el plan. No leer `.env`.
- Commit: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- tests/Feature/RepositoriosDeComposerTest.php`, sin atribución a una IA.

## Tarea 1: referencia de shared 1.27.3 en el test de repositorios
En `tests/Feature/RepositoriosDeComposerTest.php:55`, cambia `31e24dc8b33207633db6e71a267867f19de90c30` por
`74015fca8046e44b7b98382aa74bef1d9560f146`. Nada más.

Verificación, primero `--rojo` (antes del cambio) y después verde, mismo comando:
`bash $S/verificar.sh inv-shared-1273 1 [--rojo] './vendor/bin/pest tests/Feature/RepositoriosDeComposerTest.php --fail-on-skipped --fail-on-incomplete'`

## Verificación final
`git diff --stat graneros/develop -- . ':(exclude).superpowers'` muestra solo `composer.json`, `composer.lock` y el test;
escáneres con salida 0; CI de GitHub con `ci-github.sh`.

## Fuera de alcance
laravel-muni-ui 0.24 (depende de publicar mfa); cualquier otro paquete.

## Crítica
ARQ_CRITICA_PLAN=0: bump mecánico con instrucciones de Brain; DeepSeek vetado en muni.

PLAN_LISTO
