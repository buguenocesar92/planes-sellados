revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-06T19:17:14-03:00 contexto: git archive HEAD 86f6a587 + .superpowers/minimax/scaffold-rls-falla-cerrado-fk-tenant-r4/plan.md .superpowers/minimax/scaffold-rls-falla-cerrado-fk-tenant/plan.md
---
Revisión de [.superpowers/minimax/scaffold-rls-falla-cerrado-fk-tenant-r4/plan.md](file:///home/cesar/.cache/agy1.jBUbkG/.superpowers/minimax/scaffold-rls-falla-cerrado-fk-tenant-r4/plan.md) (y la base heredada de [.superpowers/minimax/scaffold-rls-falla-cerrado-fk-tenant/plan.md](file:///home/cesar/.cache/agy1.jBUbkG/.superpowers/minimax/scaffold-rls-falla-cerrado-fk-tenant/plan.md)) contra el árbol en `HEAD 86f6a587`.

En el plano de aislamiento PostgreSQL (función `hefesto_tenant_actual()`, `WITH CHECK`, `UNIQUE (tenant_id, primaria)`, FK compuestas con `ON DELETE SET NULL ("campo")` y `CHECK` cuando la primaria del padre es la clave de tenant, dejando fuera los pivotes `belongsToMany`) y en los tests de [ModulosPortablesTest.php](file:///home/cesar/.cache/agy1.jBUbkG/tests/Generador/ModulosPortablesTest.php) no encontré huecos de cruce entre tenants ni falsos positivos. Sí hay **3 objeciones reales** de comandos y verificación:

### 1. Comando de commit con marcador no ejecutable
- **Qué:** El comando de commit contiene el marcador literal `<las 11 rutas del Paso 0>`.
- **Dónde:** [plan.md (r4), línea 60](file:///home/cesar/.cache/agy1.jBUbkG/.superpowers/minimax/scaffold-rls-falla-cerrado-fk-tenant-r4/plan.md#L60), en conflicto con la regla dura de [plan.md (r4), línea 28](file:///home/cesar/.cache/agy1.jBUbkG/.superpowers/minimax/scaffold-rls-falla-cerrado-fk-tenant-r4/plan.md#L28).
- **Por qué:** Tal como está escrito no corre en bash (`<las` intenta redirigir stdin desde un archivo inexistente), y la regla dura de la línea 28 exige detenerse y escribir `bloqueo.md` si un comando no corre tal como está escrito.
- **Corrección:** Expandir `<las 11 rutas del Paso 0>` con las 11 rutas literales de [plan.md (r4), línea 33](file:///home/cesar/.cache/agy1.jBUbkG/.superpowers/minimax/scaffold-rls-falla-cerrado-fk-tenant-r4/plan.md#L33).

### 2. Punto ciego con Pint y `.githooks/pre-commit` sobre los 6 dorados y `ModulosPortablesTest.php`
- **Qué:** El plan omite [ModulosPortablesTest.php](file:///home/cesar/.cache/agy1.jBUbkG/tests/Generador/ModulosPortablesTest.php) del comando Pint y asume que Pint no tocará los 6 dorados porque no se les pasa manualmente.
- **Dónde:** [plan.md (r4), líneas 56 y 64](file:///home/cesar/.cache/agy1.jBUbkG/.superpowers/minimax/scaffold-rls-falla-cerrado-fk-tenant-r4/plan.md#L56-L64), frente a [.githooks/pre-commit, líneas 35-53](file:///home/cesar/.cache/agy1.jBUbkG/.githooks/pre-commit#L35-L53) y [.github/workflows/ci.yml, líneas 98-99](file:///home/cesar/.cache/agy1.jBUbkG/.github/workflows/ci.yml#L98-L99).
- **Por qué:**
  1. El repo no tiene `pint.json` que excluya `tests/Generador/fixtures/`. Al hacer commit con `--only -- <11 rutas>`, [.githooks/pre-commit](file:///home/cesar/.cache/agy1.jBUbkG/.githooks/pre-commit#L35-L53) ejecuta `./vendor/bin/pint --quiet` sobre **todos** los `.php` staged —incluidos los 6 dorados— y hace `git add` de cualquier reformateo dentro del mismo commit. Si el bloque `DB::unprepared(<<<'SQL' ... SQL);` emitido no coincide byte a byte con Pint, el hook altera los dorados en silencio, deja desactualizados los `sha256` de [manifest.json](file:///home/cesar/.cache/agy1.jBUbkG/tests/Generador/fixtures/modulos/veterinaria/manifest.json#L37-L48) y rompe `emite las migraciones doradas` / `ModuloVeterinariaVersionadoTest`, mientras el chequeo post-commit de la línea 64 (`git diff --exit-code -- generador tests`) pasa en falso porque el hook ya integró los cambios al commit. Además, el job `estatico` en CI ([ci.yml:99](file:///home/cesar/.cache/agy1.jBUbkG/.github/workflows/ci.yml#L99)) corre `./vendor/bin/pint --test` sobre todo el árbol, incluidos los dorados.
  2. [ModulosPortablesTest.php](file:///home/cesar/.cache/agy1.jBUbkG/tests/Generador/ModulosPortablesTest.php) sí se edita en esta r4 ([líneas 38-43](file:///home/cesar/.cache/agy1.jBUbkG/.superpowers/minimax/scaffold-rls-falla-cerrado-fk-tenant-r4/plan.md#L38-L43)), pero no figura en el Pint de las líneas 56 y 64.
- **Corrección:** Incluir `tests/Generador/ModulosPortablesTest.php` en el Pint de las líneas 56 y 64, y añadir antes del commit un chequeo de solo lectura `./vendor/bin/pint --test` sobre los 6 dorados `.php` (o re-ejecutar `MigracionPortableEmitterTest` y `ModuloVeterinariaVersionadoTest` después del commit) para verificar que ni `pre-commit` ni CI modifican o rechazan la salida del emisor.

### 3. El rojo remoto en «una rama temporal» sin PR no dispara `ci.yml`
- **Qué:** La instrucción del rojo remoto de la Tarea 1 permite hacer «Push de `86f6a587` sola a una rama temporal o al PR en borrador».
- **Dónde:** [plan.md (r4), línea 77](file:///home/cesar/.cache/agy1.jBUbkG/.superpowers/minimax/scaffold-rls-falla-cerrado-fk-tenant-r4/plan.md#L77), frente a [.github/workflows/ci.yml, líneas 15-18](file:///home/cesar/.cache/agy1.jBUbkG/.github/workflows/ci.yml#L15-L18).
- **Por qué:** El workflow [ci.yml](file:///home/cesar/.cache/agy1.jBUbkG/.github/workflows/ci.yml#L15-L18) solo se dispara en `push` a `main` y en `pull_request` hacia `main` o `develop` (además de `workflow_dispatch`). Un `push` a una rama temporal sin abrir PR en borrador hacia `develop` no lanza el job «Pint + Pest».
- **Corrección:** Indicar explícitamente que el push de `86f6a587` debe hacerse con PR en borrador hacia `develop` (eliminando la alternativa de push solo a rama temporal sin PR).

CRITICA: OBJECIONES
--- rc=0
