# bloqueo comun-tenant-update-masivo-r2 (opción B)

Codex escribió bloqueo.md

```
# Bloqueo — Tarea 1 (comun-tenant-update-masivo-r2)

## Qué falló

Comando de verificación de la Tarea 1 (plan.md:212):

```
env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G presets/modulos/comun/src/Tenancy tests/Generador/Modulos/Comun/Fixtures presets/modulos/caja/src/Models
```

Única salida de error:

```
Ignored error pattern #(Inertia\\(Inertia|Response|Middleware)|Tighten\\Ziggy\\Ziggy)#
(class.notFound) in path .../presets/inertia-react/archivos/app/* was not matched in reported errors.
[ERROR] Found 1 error
```

## Diagnóstico

- No hay ningún error en el código de la tarea: PHPStan reporta 1 solo error y es un ignore
  sin usar, no un fallo de `TenantBuilder.php`, `PerteneceATenant.php` ni del test.
- La causa está en `phpstan.neon:149-152`: el ignore de `class.notFound` usa `path:` con
  comodín (`presets/inertia-react/archivos/app/*`). Cuando se analiza un subconjunto de rutas,
  PHPStan omite el aviso de "unmatched" para ignores con ruta concreta fuera del análisis
  (por eso el de `EventosController.php`, línea 163, no aparece), pero con un comodín no
  puede saber si la ruta quedó fuera y lo reporta igual (`reportUnmatchedIgnoredErrors`).
- Por lo tanto el comando del plan falla con **cualquier** código mientras se pasen rutas
  parciales. Lo mismo afectará a la Tarea 2 (plan.md:296) y a la Tarea 3 (plan.md:350).
  La Tarea 4 (phpstan sin rutas, plan.md:461) no debería tenerlo.

## Qué necesita el arquitecto (fuera de los archivos que puedo tocar)

Una de estas, a elegir en el re-plan:

1. Cambiar el comando de verificación de las Tareas 1–3 para que no falle por ignores
   ajenos, p. ej. un neon temporal o `phpstan analyse` completo (como la Tarea 4).
2. Permitir editar `phpstan.neon` para marcar ese ignore con `reportUnmatched: false`
   (PHPStan ≥ 1.11 lo admite por entrada de `ignoreErrors`).

No modifiqué código: los tres archivos permitidos no pueden corregir este fallo.

```
