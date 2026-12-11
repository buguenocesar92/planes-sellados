# Plan: cotizaciones-tenant-update-r2. El test del cotizador espera TenantInmutable del núcleo corregido

Hefesto, zona sensible (tenancy). Es la rN de cotizaciones-tenant-update: la r1 quedó con un registro de verificacion.txt que no cuadra (lo detectó la compuerta mecánica, revision-1) y con un rojo de la Tarea 2 sin cerrar, porque Codex se cortó por cuota.

En esta ronda el ejecutor es MiniMax (la sesión que asignó el carril) y la revisión sale por la cadena de la skill, que empieza en Codex. Ver «Nota de la crítica» abajo.

## Datos de cliente: no

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

- **El núcleo corregido (#212, merge a95c434f) ya está en esta rama** (merge bcf20cf7). Cambiar el `tenant_id` de una fila existente lanza `TenantInmutable` (`presets/modulos/comun/src/Tenancy/PerteneceATenant.php:18`, `:54`). `TenantAjeno` queda para filas de otro tenant en updating o deleting.
- **El test de la r1** (`tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php:45`, commit bb7d5a64) espera `TenantNoResuelto`. El plan r1 previó ajustarlo a la excepción de la corrección sin aflojar la comprobación de la base.
- **Alcance:** solo los modelos del cotizador. Las escrituras masivas del builder las cubre el carril de dev-da, comun-tenant-update-masivo, y no entran aquí.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es un test.

## Tarea 1: el caso 1 espera TenantInmutable

- **Cambio:** en `tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php`, el `use` de `:5` y el `toThrow(TenantNoResuelto::class)` de `:45` pasan a `TenantInmutable` (`Hefesto\Modulos\Comun\Tenancy\TenantInmutable`). La comprobación posterior en `:46` (`DB::table($tabla)->where('id', $fila->id)->value('tenant_id')` -> `toBe('A')`) se queda igual. No se toca ningún otro archivo.
- **Rojo**, antes del cambio: `bash $S/verificar.sh cotizaciones-tenant-update-r2 1 --rojo '~/bin/carga-segura cot-tenant -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php --filter="no cambia por update"'` → rojo=1 exit≠0, porque llega TenantInmutable y el test espera TenantNoResuelto.
- **Verde:**
  - `bash $S/verificar.sh cotizaciones-tenant-update-r2 1 '~/bin/carga-segura cot-tenant -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php tests/Generador/Modulos/Cotizaciones/EsquemaYTenantTest.php'` → exit 0;
  - `bash $S/verificar.sh cotizaciones-tenant-update-r2 1 '~/bin/carga-segura cot-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → exit 0. **Sin ruta:** en este repo `tests/` está fuera de la cobertura de PHPStan a propósito (`phpstan.neon`, `paths:` = `app`, `tools`, `presets/inertia-react/archivos/app`, `generador`, `presets`, `tests/Generador/Modulos/Comun/Fixtures`; el hook `pre-commit` también omite los archivos fuera de `paths:`), y pasar el test como argumento cambia el alcance de PHPStan y lo deja en rojo por tipos que el repo decidió no vigilar. El comando es el mismo que corre la CI (`.github/workflows/ci.yml`), que es el análisis estático que este carril tiene que dejar en verde;
  - `bash $S/verificar.sh cotizaciones-tenant-update-r2 1 './vendor/bin/pint --test tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php'` → exit 0.
- **Commit:** `git -c core.fsmonitor=false commit --only -m "test(cotizaciones): el cambio de tenant falla con TenantInmutable del núcleo" -- tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php`, sin atribución a IA, ANTES de la verificación de árbol limpio.

## Verificación final

- `bash $S/verificar.sh cotizaciones-tenant-update-r2 final 'red-team-fuzzer --base bcf20cf750120593e4e0b5aff64e20ec3c8fe503 .'`
- `bash $S/verificar.sh cotizaciones-tenant-update-r2 final 'universal-pattern-detector --with-semgrep --base bcf20cf750120593e4e0b5aff64e20ec3c8fe503 .'`
- `bash $S/verificar.sh cotizaciones-tenant-update-r2 final 'test -z "$(git status --short --untracked-files=no)" && test "$(git diff --name-only bcf20cf750120593e4e0b5aff64e20ec3c8fe503 HEAD)" = "tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php"'`
- **Evidencia remota (el ejecutor NO ejecuta este comando; la registra el arquitecto después del push):** `bash $S/verificar.sh cotizaciones-tenant-update-r2 final 'gh pr checks 211 -R Hefesto-spa/hefesto-scaffold --watch --interval 300; test "$(gh pr view 211 -R Hefesto-spa/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 211 -R Hefesto-spa/hefesto-scaffold --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`

## Prohibido

- docker, push, red, `--no-verify`, `core.hooksPath`, *_OMITIR;
- subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO;
- editar o borrar verificacion.txt;
- tocar `presets/modulos/comun/`.

Si algo difiere: bloqueo.md y PARA.

## Nota de la crítica (11-dic-2026)

La cadena de críticos de la skill no respondió en esta corrida, y por eso el plan se sella con `ARQ_CRITICA_PLAN=0` (César lo autorizó para esta tarea) después de una crítica hecha fuera del arnés:

- `copilot`: HTTP 402 «You have exceeded your monthly quota» (cuenta personal `buguenocesar92`; la primera vuelta además falló por ruta, porque `_copilot_cuenta` clasifica la entidad por `realpath` y este carril vive en `~/ai-worktrees`).
- `deepseek`: HTTP 402, sin saldo.
- `opus`: no se llama desde una sesión MiniMax.
- `gemini` por el arnés: vetado (la copia efímera rota el refresh token).

La crítica la dio **Antigravity directo** (cuenta 2, `gemini-4-neon-high`, dentro del turno `~/.cache/agy1.turno`, bwrap de solo lectura): está en `.superpowers/minimax/cotizaciones-tenant-update-r2/critica-otra-casa.md`. Salió `CRITICA: OBJECIONES` con una [FONDO] y dos [FORMA], y las tres se aplicaron a este plan:

1. [FONDO] El comando de PHPStan con la ruta del test fallaría (exit 1) — comprobado contra el código real: PHPStan cambia el alcance y reporta tipos que el repo excluye de la cobertura. Corregido: el comando es el de la CI, sin ruta, y el plan dice por qué.
2. [FORMA] Referencias de línea del cambio corregidas (`:5`, `:45`, `:46`, con `toBe('A')`).
3. [FORMA] La evidencia remota queda marcada como «el ejecutor NO ejecuta este comando».

## Fuera de alcance

- Escrituras masivas del builder (comun-tenant-update-masivo, de dev-da).
- Cualquier cambio de producción.

PLAN_LISTO
