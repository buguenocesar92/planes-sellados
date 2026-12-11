# Plan r2: req-throws-autoload, verificación de la Tarea 2 con el comando corregido

## Diagnóstico

- El código del carril ya está en la rama `fix/req-throws-autoload` (PR #213):
  - 5c2fc1e1: `Arranque` con un `ClassLoader` propio antepuesto, más `AutoloadDelModuloTest.php`;
  - 42fa9349: los dos casos pasan a `expect(fn)->toThrow()`.
- El plan sellado `req-throws-autoload`, en su Tarea 2, verificaba con `! command grep -rn -e "->throws(" tests/Generador/Modulos/Requerimientos/`. Ese comando también encuentra dos COMENTARIOS que el mismo plan dicta:
  - `AutoloadDelModuloTest.php:9`;
  - `Arranque.php:31`.
  Por eso sale exit=1 aunque no queda ninguna llamada. Es un error del plan, no del código.
- La ronda 1 corrigió el comando con un `anexo-coordinador.md` sin sellar. Por la regla «error del plan → rN», el comando corregido se sella aquí y el constructor vuelve a registrar la evidencia.
- No se cambia código: este carril solo verifica.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es solo verificación.

## Tarea 1: verificación con el comando corregido

Sin editar ningún archivo del repo. Cada comando con `bash $S/verificar.sh req-throws-autoload-r2 1 '<cmd>'`:
- Ninguna llamada encadenada `})->throws(` en los tests del módulo (los comentarios no cuentan):
  `! command grep -rnE "^[[:space:]]*\}\)->throws\(" tests/Generador/Modulos/Requerimientos/` → exit 0.
- La base sí tenía las llamadas, lo que confirma que el comando las detecta:
  `test "$(git show c4830398:tests/Generador/Modulos/Requerimientos/ModelosYTenantTest.php c4830398:tests/Generador/Modulos/Requerimientos/ProbanzaTest.php | command grep -cE "^[[:space:]]*\}\)->throws\(")" = 2` → exit 0.
- Sintaxis:
  `php -l tests/Generador/Modulos/Requerimientos/ModelosYTenantTest.php && php -l tests/Generador/Modulos/Requerimientos/ProbanzaTest.php && php -l tests/Generador/Modulos/Requerimientos/Arranque.php && php -l tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php` → exit 0.
- El test sin base, con las dos banderas:
  `~/bin/carga-segura req-throws -- ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php --fail-on-incomplete --fail-on-skipped` → exit 0, con «(2 assertions)». El único aviso esperado es el de `.env` inexistente: el worktree no lo tiene y no se crea.

No hay commit: no cambia ningún archivo.

## Verificación final

- `bash $S/verificar.sh req-throws-autoload-r2 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh req-throws-autoload-r2 final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh req-throws-autoload-r2 final 'test -z "$(git status --short --untracked-files=no)"'`
- Evidencia remota del PR #213, que la registra el arquitecto cuando vuelva Actions:
  `bash $S/verificar.sh req-throws-autoload-r2 final 'gh pr checks 213 -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view 213 -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 213 -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar. No leas ni crees `.env`.

## Fuera de alcance

- Cualquier cambio de código o de tests.
- El slug `req-throws-autoload` y su evidencia: quedan tal cual.

Crítica: solo verificación, sin código; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
