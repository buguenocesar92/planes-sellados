# Plan: los `->throws(...)` de requerimientos dejan de pasar en falso por «Class not found»

## Diagnóstico

- `vendor/pestphp/pest/src/PendingCalls/TestCall.php:122-132`: `->throws(X::class)` llama a `class_exists(X)` al REGISTRAR el test, que ocurre al cargar el archivo y antes de cualquier `beforeEach`.
  - Si la clase no existe todavía, Pest la convierte en `expectExceptionMessage('X')`, o sea que compara solo el mensaje.
  - Con solo el autoload de Composer, `class_exists('Hefesto\Modulos\Requerimientos\Tenancy\TenantNoResuelto')` y `class_exists('…\Probanza\YaSellado')` dan `false`; está comprobado con `vendor/autoload.php` en este lock.
- `tests/Generador/Modulos/Requerimientos/Arranque.php:26-35` agrega el PSR-4 del módulo al cargador de Composer (`require vendor/autoload.php` + `addPsr4`). Composer ya recordó esas clases como inexistentes (`missingClasses`) y no las vuelve a buscar.
  - Cuando el código hace `throw new TenantNoResuelto(...)` o `throw new YaSellado(...)`, sale un `Error` «Class "…" not found».
  - Ese mensaje contiene el nombre esperado, así que el test pasa en verde sin que la excepción de dominio exista.
- Casos afectados:
  - `tests/Generador/Modulos/Requerimientos/ModelosYTenantTest.php:83-86` (`->throws(TenantNoResuelto::class)`);
  - `tests/Generador/Modulos/Requerimientos/ProbanzaTest.php:54-57` (`->throws(YaSellado::class)`).
- Arreglo de referencia ya aplicado en comun: commit 374228d3, en `tests/Generador/Modulos/Comun/Arranque.php`. Usa un `ClassLoader` propio (`new ClassLoader(base_path('vendor'))`) con el PSR-4 del módulo y `register(true)` antepuesto, y pasa los casos a `expect(fn)->toThrow()` dentro del cuerpo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es un ajuste del arranque de tests y de dos aserciones.

## Tarea 1: el autoload del módulo funciona aunque la clase se haya consultado antes

- Archivo nuevo: `tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php`. No toca la base: no llama a `Arranque::preparar()`.
  ```php
  <?php

  declare(strict_types=1);

  use Hefesto\Modulos\Requerimientos\Probanza\YaSellado;
  use Hefesto\Modulos\Requerimientos\Tenancy\TenantNoResuelto;
  use Tests\Generador\Modulos\Requerimientos\Arranque;

  // Lo mismo que hace `->throws(X::class)` de Pest al registrar un test:
  // consultar la clase antes de que Arranque registre el PSR-4 del módulo.
  class_exists(TenantNoResuelto::class);
  class_exists(YaSellado::class);

  it('las clases del modulo cargan aunque se hayan consultado antes de registrar el autoload', function () {
      Arranque::registrarAutoload();

      expect(class_exists(TenantNoResuelto::class))->toBeTrue()
          ->and(class_exists(YaSellado::class))->toBeTrue();
  });
  ```
- Rojo, antes de tocar Arranque: `bash $S/verificar.sh req-throws-autoload 1 --rojo '~/bin/carga-segura req-throws -- ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php'` → exit ≠ 0. La salida debe ser un «Failed asserting that false is true», no un error de clase o de base.
- Arreglo en `tests/Generador/Modulos/Requerimientos/Arranque.php`, en `registrarAutoload()`, igual que 374228d3:
  - `$loader = new ClassLoader(base_path('vendor'));`
  - `$loader->addPsr4('Hefesto\\Modulos\\Requerimientos\\', base_path(self::RUTA_MODULO.'/src/'));`
  - `$loader->register(true);`
  - Un comentario corto de por qué: Pest consulta la clase con `class_exists` antes, y Composer la recuerda como inexistente.
  - Se elimina el `require base_path('vendor/autoload.php')` de esa función.
- Verde: `bash $S/verificar.sh req-throws-autoload 1 '~/bin/carga-segura req-throws -- ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php'` → exit 0.
- `bash $S/verificar.sh req-throws-autoload 1 'php -l tests/Generador/Modulos/Requerimientos/Arranque.php && php -l tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php'` → exit 0. PHPStan no se corre: `phpstan.neon:30-36` no incluye `tests/`, y con rutas explícitas los archivos Pest ya dan 69 errores previos.
- Commit con `git commit --only -- tests/Generador/Modulos/Requerimientos/Arranque.php tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php`.

## Tarea 2: los dos casos comprueban el tipo dentro del cuerpo

- `ModelosYTenantTest.php:83-86` pasa a:
  ```php
  it('sin tenant no se puede crear un requerimiento', function () {
      tenantDePrueba(null);

      expect(fn () => nuevoRequerimiento($this->usuario))->toThrow(TenantNoResuelto::class);
  });
  ```
- `ProbanzaTest.php:54-57` pasa a:
  ```php
  it('no se sella dos veces', function () {
      $this->probanza->sellar($this->req, $this->usuario->id);

      expect(fn () => $this->probanza->sellar($this->req->fresh(), $this->usuario->id))->toThrow(YaSellado::class);
  });
  ```
- Los dos tests necesitan MariaDB o Postgres (las migraciones usan `REGEXP_REPLACE`) y en este equipo no hay base ni docker: su verde lo da el CI del PR. En local:
  - `bash $S/verificar.sh req-throws-autoload 2 'php -l tests/Generador/Modulos/Requerimientos/ModelosYTenantTest.php && php -l tests/Generador/Modulos/Requerimientos/ProbanzaTest.php'` → exit 0.
  - `bash $S/verificar.sh req-throws-autoload 2 '! command grep -rn -e "->throws(" tests/Generador/Modulos/Requerimientos/'` → exit 0.
- Commit con `git commit --only -- <los dos archivos>`.

Commits en español y sin atribución a IA. Este plan NO se commitea.

## Verificación final

- `bash $S/verificar.sh req-throws-autoload final 'red-team-fuzzer .'`
- `bash $S/verificar.sh req-throws-autoload final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh req-throws-autoload final 'test -z "$(git status --short --untracked-files=no)"'`
- Evidencia remota, que registra el arquitecto cuando vuelva Actions (P = número del PR):
  `bash $S/verificar.sh req-throws-autoload final 'gh pr checks P -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks P -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar.

## Fuera de alcance

- El código de producción del módulo (`presets/modulos/requerimientos/src/`).
- Los Arranque de otros módulos (comun ya está arreglado en 374228d3; cotizaciones va en su carril).
- Correr suites completas o tests con base en local.

Crítica: solo tests, sin zona sensible de producción; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
