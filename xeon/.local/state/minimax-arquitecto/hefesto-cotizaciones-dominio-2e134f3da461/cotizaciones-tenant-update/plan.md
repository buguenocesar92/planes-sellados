# Plan: cotizaciones prueba que el tenant de una fila existente no se puede cambiar

## Diagnóstico

- `presets/modulos/comun/src/Tenancy/PerteneceATenant.php:25-39` solo protege el `tenant_id` en `creating`. En una fila ya guardada, `forceFill(['tenant_id' => 'B'])->save()` la mueve de tenant sin error (IDOR, informado por dev-8a). La corrección es de dev-da, en `feature/nucleo-comun-r2`.
- Los cinco modelos de cotizaciones (`presets/modulos/cotizaciones/src/Models/`: Cotizacion, Aceptacion, Seguimiento, Nota, AjustesDeCotizaciones) usan ese trait. Hoy solo hay test del caso al crear (`tests/Generador/Modulos/Cotizaciones/EsquemaYTenantTest.php:68-75`) y de lectura cruzada de Cotizacion (`:53-66`). Falta probar desde el módulo:
  - que una fila existente no cambia de tenant por update;
  - que el tenant A no lee las filas hijas de B.
- Ayudantes disponibles en `tests/Generador/Modulos/Cotizaciones/Arranque.php`: `preparar()`, `conTenant(?string)` y `cotizacion(string $tenant, ...)`. Los hijos se crean como en `EsquemaYTenantTest.php:140-145`. `AjustesDeCotizaciones::delTenant()` crea la fila del tenant resuelto.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Son solo tests y no cambian código de producción.

## Tarea 1: tests nuevos y rojo real contra el núcleo de hoy

Esta corrida hace SOLO la Tarea 1 y para. La Tarea 2 se lanza después de que el arquitecto traiga con un merge el `nucleo-comun-r2` corregido.

Archivo nuevo: `tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php`, con `beforeEach(fn () => Arranque::preparar());` y estos casos (Pest, `it(...)`):

1. `el tenant de una fila existente no cambia por update`, con dataset de los cinco modelos: `cotizacion`, `aceptacion`, `seguimiento`, `nota` y `ajustes`.
   - Crea la fila con el tenant A:
     - cotizacion: `Arranque::cotizacion('A')`;
     - aceptacion, seguimiento y nota: hijos de una cotización de A, construidos como en `EsquemaYTenantTest.php:140-145`;
     - ajustes: `Arranque::conTenant('A'); AjustesDeCotizaciones::delTenant()`.
   - Con el tenant A todavía resuelto: `expect(fn () => $fila->forceFill(['tenant_id' => 'B'])->save())->toThrow(TenantNoResuelto::class)`.
   - Después: `DB::table(<tabla>)->where('id', $fila->id)->value('tenant_id')` sigue siendo `'A'`.
2. `el tenant A no lee las filas hijas del tenant B`, con dataset de `cot_aceptaciones`, `cot_seguimientos` y `cot_notas`.
   - Crea una cotización de B y un hijo suyo.
   - `Arranque::conTenant('A')`, y entonces `<Modelo>::query()->count()` es 0 y `<Modelo>::query()->find($hijo->id)` es null.
   - Control: con `conTenant('B')` el count es 1.

Contrato: el rechazo es `TenantNoResuelto`, la misma excepción que usa el trait al crear. Si la corrección de dev-da elige otra, el caso 1 se ajusta en la Tarea 2 sin aflojar la comprobación de la base.

Verificaciones, cada una con `bash $S/verificar.sh cotizaciones-tenant-update 1 ...`:
- Rojo real, que hoy falla porque el update pasa: `bash $S/verificar.sh cotizaciones-tenant-update 1 --rojo '~/bin/carga-segura cot-tenant -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php --filter="no cambia por update"'` → exit ≠ 0.
- Los casos de lectura cruzada ya pasan hoy: `bash $S/verificar.sh cotizaciones-tenant-update 1 '~/bin/carga-segura cot-tenant -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php --filter="no lee las filas hijas"'` → exit 0.
- `bash $S/verificar.sh cotizaciones-tenant-update 1 'php -l tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php'` → exit 0.
- Commit con `git commit --only -- tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php`, en español y sin atribución a IA. Este plan NO se commitea.
- Después escribe `bloqueo.md` con «Tarea 1 lista; Tarea 2 espera el merge de nucleo-comun-r2 corregido» y PARA.

## Tarea 2: verde después del merge del núcleo corregido (otra corrida)

Precondición: el arquitecto ya trajo `origin/feature/nucleo-comun-r2` corregido con un merge.
- `bash $S/verificar.sh cotizaciones-tenant-update 2 '~/bin/carga-segura cot-tenant -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php tests/Generador/Modulos/Cotizaciones/EsquemaYTenantTest.php'` → exit 0.
- `bash $S/verificar.sh cotizaciones-tenant-update 2 '~/bin/carga-segura cot-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php'` → exit 0.
- Si el caso 1 falla solo porque el tipo de excepción no coincide, ajústalo a la excepción de la corrección, sin quitar la comprobación de la base, y commitea solo ese archivo.

## Verificación final

- `bash $S/verificar.sh cotizaciones-tenant-update final 'red-team-fuzzer .'`
- `bash $S/verificar.sh cotizaciones-tenant-update final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh cotizaciones-tenant-update final 'test -z "$(git status --short --untracked-files=no)"'`
- Evidencia remota (la registra el arquitecto cuando vuelva Actions y #211 apunte al HEAD):
  `bash $S/verificar.sh cotizaciones-tenant-update final 'gh pr checks 211 -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view 211 -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 211 -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar.

## Fuera de alcance

- Corregir `PerteneceATenant` u otro archivo de `presets/modulos/comun/`: es de dev-da.
- Cambiar código de producción de cotizaciones.
- Tocar `EsquemaYTenantTest.php`.

Crítica: tests de aislamiento de tenant (zona sensible); se sella con crítica.

PLAN_LISTO
