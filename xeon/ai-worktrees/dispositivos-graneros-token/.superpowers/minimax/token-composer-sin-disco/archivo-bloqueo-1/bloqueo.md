# Bloqueo: token-composer-sin-disco — Tarea 3, verificación 4

Fecha: 2026-11-27. Constructor detenido en la Tarea 3; la tarea final no se corrió.

## Qué no se puede cumplir

La verificación 4 de la Tarea 3 exige verde con este comando exacto:

```
/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/ComposerEnElBuildTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Unit
```

Sale con código 1: `Tests: 3 failed, 24 warnings, 40 skipped, 264 passed (2387 assertions)`.
Quedó registrada así en `verificacion.txt` (tarea=3, exit=1).

## Los tres fallos son ajenos al cambio y ya existían

| Test | Motivo |
|---|---|
| `tests/Unit/AclDeRedisDelDespliegueTest.php:109` «genera el ACL con la contraseña entre comillas…» | `sh: exec: line 0: bash: not found` (código 127): la imagen de `php85` es Alpine y no trae bash |
| `tests/Unit/AclDeRedisDelDespliegueTest.php:131` «no ejecuta líneas arbitrarias del .env» | el mismo `bash: not found` |
| `tests/Unit/VersionDeFrankenphpTest.php:1714` «ningún archivo declara una versión de FrankenPHP anterior…» | `docker-compose.prod.yml:32 — no se puede verificar la versión de la imagen: sale de una expresión que no se puede resolver («${APP_IMAGE:?APP_IMAGE sin definir}»)`. Archivo que este plan no toca; la causa de fondo no la investigué |

Comprobado: con `Dockerfile` y `ci.yml` devueltos al contenido de `9d07f98` y sin el test nuevo, el mismo comando da
los mismos 3 fallos (`3 failed, 24 warnings, 40 skipped, 255 passed`). La diferencia de 9 tests aprobados es
exactamente `TokenDeComposerSinDiscoTest.php`.

Las 24 advertencias son `file_get_contents(.env): No such file` de `tests/TestCase.php:11`: el worktree no tiene
`.env`. No hacen fallar nada.

## Estado en que queda el worktree

- Commit `fc9930b` — Tarea 1 (test candado; rojo registrado: 6 fallan, 3 pasan).
- Commit `16762a8` — Tarea 2 (Dockerfile; sus 3 verificaciones en verde).
- **Tarea 3 sin commitear**: `.github/workflows/ci.yml` está modificado en el árbol de trabajo (los dos `setup-php`
  con `GITHUB_TOKEN: ''`, los dos pasos de instalación con `COMPOSER_AUTH` y sin `composer config --global`).
  Verificaciones 1, 2 y 3 de la Tarea 3 en verde (`TokenDeComposerSinDiscoTest` 9/9, `actionlint` 0, `grep` 0);
  solo falla la 4, por lo de arriba.
- Tarea final (pint, phpstan, red-team-fuzzer, universal-pattern-detector): no corrida.

## Qué desbloquea

Decisión del arquitecto, cualquiera de estas:

1. Replantear la verificación 4 excluyendo esos dos archivos ajenos (o acotando `tests/Unit` al test nuevo).
2. Correrla con una imagen que traiga bash (queda por ver si eso arregla también el de FrankenPHP).
3. Aceptar los 3 fallos como previos, igual que el plan ya hace con `HigieneDeDespliegueTest`.

No edité el plan ni toqué esos tests: están fuera de alcance.
