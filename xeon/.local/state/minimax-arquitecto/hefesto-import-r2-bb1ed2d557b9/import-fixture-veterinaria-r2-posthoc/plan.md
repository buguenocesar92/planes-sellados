## Datos de cliente: no

> Copia del plan sellado del r2 (fa9d1650) solo para la crítica post hoc que pidió dev-8e el 3-dic. No se sella ni se construye.

# Plan `import-fixture-veterinaria-r2` — re-verificación desde cero del fixture veterinaria (#141)

Entidad: Hefesto. Repo: `hefesto-scaffold`. Worktree: `~/ai-worktrees/hefesto-import-r2`, rama
`feature/scaffold-import-fixture-r2`, base 61c0f551 (la misma de #141). Dueño: dev-cf.

**Por qué hay r2 (2-dic):** en el slug original, el arquitecto editó la evidencia a mano. Primero retiró un token de
sesión que el constructor volcó al invocar mal `carga-segura`; quitar un secreto es la única edición aceptable. Después
apartó el `verificacion.txt` completo al volver a sellar el plan, y eso no vale como evidencia. Por decisión del
coordinador (dev-8a), el código ya construido y revisado se vuelve a aplicar acá y **toda la evidencia se registra
desde cero**. Revisa otra casa.

Crítica del plan: se sella con `ARQ_CRITICA_PLAN=0`. No es zona sensible (fixture de tests, sin auth, datos ni infra)
y el contenido es el plan ya criticado y revisado en cinco rondas del slug original.

## Diagnóstico

Igual que en el slug original: `presets/modulos/veterinaria/` (26 archivos) es la salida commiteada de
`scaffold import`, no un módulo de producto, y ocupa el slug del módulo real que escribe dev-3b. Se mueve tal cual a
`tests/Generador/fixtures/modulos/veterinaria/` y los tests apuntan ahí con `SCAFFOLD_MODULOS_DIR`
(`generador/Importador/DirectorioDeModulos.php:16-21`). Los cambios ya existen como dos commits de la rama
`feature/scaffold-import`, sobre esta misma base:
- `9ddf80e7` Mover el módulo de muestra veterinaria a fixtures de test (26 renombres al 100 %, 3 tests editados,
  test nuevo `tests/Generador/PresetsModulosSinFixturesTest.php` y `<exclude>tests/Generador/fixtures</exclude>`
  en el testsuite `Generador` de `phpunit.xml`).
- `9b927c66` El test del módulo de muestra no lleva la ruta vieja escrita (línea 8 del test nuevo:
  `base_path('presets').'/modulos/veterinaria'`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es mover un fixture y apuntar tres tests; no hay lógica nueva.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar `docker`, `podman` o `nerdctl`, inspeccionar contenedores o procesos ajenos y leer el entorno, los
  `.env` o las credenciales de otros servicios o sesiones.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Prohibido invocar `~/bin/carga-segura` sin la forma `carga-segura <nombre> -- <comando>`: con cualquier otra forma
  imprime el entorno completo, tokens incluidos. Preferible no usarlo, porque nada de este plan es pesado.
- Regla del 2-dic: en el Xeon no hay carga. Nada de suites completas, E2E, builds ni docker. Solo los tests puntuales
  de abajo; la suite completa la corre el CI del PR en GitHub.
- Motor de pruebas fijo: SQLite en memoria (`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:` delante de cada `pest`).
- No definir `CARGA_MAX*` ni tocar `.env`, `.githooks/` ni la skill del arquitecto.

## Tarea 1 — Volver a aplicar el cambio y registrar la evidencia desde cero

**Pasos**
1. Rojo, antes de aplicar nada: `bash $S/verificar.sh import-fixture-veterinaria-r2 1 --rojo 'test ! -d presets/modulos/veterinaria'`
   → debe salir 1, porque la carpeta sigue en `presets/`.
2. `git cherry-pick 9ddf80e7 9b927c66` (los commits existen en este repo: la rama `feature/scaffold-import` está en el
   mismo `.git`). No se edita ningún archivo a mano. Si el cherry-pick da conflicto, se escribe `bloqueo.md` y se para.
3. Verificación, cada comando con `bash $S/verificar.sh import-fixture-veterinaria-r2 1 '<comando>'` y después con
   `final` en vez de `1`:
   - `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/PresetsModulosSinFixturesTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/ModulosPortablesTest.php tests/Generador/PhpstanExcluyeLoEmitidoDeModulosTest.php` → verde (los de portabilidad pueden salir `skipped`).
   - `test "$(DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --testsuite=Generador --list-tests | grep -c '^ - ')" -eq 1026` → salida 0. Solo lista, no ejecuta: la base 61c0f551 tiene 1023 y se suman los 3 tests nuevos.
   - `git ls-files 'tests/Generador/fixtures/**Test.php' | grep -v '^tests/Generador/fixtures/modulos/veterinaria/tests/' | wc -l | grep -qx 0` → salida 0.
   - `test "$(git diff -M --name-status 61c0f551 HEAD -- presets/modulos/veterinaria tests/Generador/fixtures/modulos/veterinaria | grep -c '^R100')" -eq 26 && test -z "$(git ls-tree -r --name-only HEAD -- presets/modulos/veterinaria)"` → salida 0.
   - `! grep -A8 '^ *paths:' phpstan.neon | grep -q -- '- *tests'` → salida 0 (PHPStan no analiza `tests/`, así que no hace falta `excludePaths`).
   - `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors`.
   - `./vendor/bin/pint --test` → sin diferencias.
   - `--rojo 'git grep -n "presets/modulos/veterinaria" -- . ":!docs" ":!.superpowers"'` → sin coincidencias (salida 1).
   - `red-team-fuzzer .` → salida 0.
   - `universal-pattern-detector --with-semgrep .` → salida 0.

**Criterios de aceptación**
- El diff contra 61c0f551 es exactamente el de `9ddf80e7` + `9b927c66`: los commits del cherry-pick, sin otros.
- 26 renombres al 100 %; `presets/modulos/veterinaria` no existe; ningún dorado ni el IR del corpus cambian.
- `verificacion.txt` lo escribió solo `verificar.sh` y contiene todos los comandos de arriba, con `1` y con `final`.

## Fuera de alcance

- Volver a diseñar el cambio: es el mismo código ya revisado en el slug original.
- Push, CI de GitHub y merge de #141. La evidencia remota (`gh pr checks` con `headRefOid = HEAD`) se registra al
  publicar, con el comando literal del coordinador.
- Traer develop, `composer audit` y el 404 de `COMPOSER_GH_TOKEN`.

PLAN_LISTO
