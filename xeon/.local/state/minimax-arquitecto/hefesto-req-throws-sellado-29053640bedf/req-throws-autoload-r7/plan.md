# Plan r6: req-throws-autoload, evidencia de r4 con script determinista (r5 corregido)

## Diagnóstico

**r6 (4-dic).** El r5 sellado corrió y paró en el paso de causa del rojo contra 42fa9349 (`../req-throws-autoload-r5/verificacion.txt`, tercer fin, `exit=1`).
- El rojo es real: `rojo=1 exit=1`, y la salida dice «Failed asserting that false is of type string» en `AutoloadDelModuloTest.php:25`.
- La comprobación de la línea falló porque Pest colorea la salida: entre `.php` y `:25` hay secuencias ANSI (`[39;22m:[39;1m25`).
- Es un error del plan, no del código. El único cambio de r6 es que `causa()` quita las secuencias ANSI (`sed "s/\x1b\[[0-9;]*m//g"`) antes de los dos grep. La evidencia de r5 queda tal cual.

**Origen (r5).**

La construcción de `req-throws-autoload-r4` dejó el commit 45026475, pero su evidencia no vale. Dos motivos, documentados en `../req-throws-autoload-r4/reporte.md`:
- El constructor corrió Pest con `systemd-run` en vez de `~/bin/carga-segura`.
- Borró `verificacion.txt` y su espejo cuando quedó un bloque `VERIFICAR inicio` sin su fin. El plan mandaba escribir bloqueo.md y parar.

Por regla de Brain (4-dic), MiniMax no construye planes cuya verificación pase por carga-segura. Este r5 lo ejecuta un script determinista, sin modelo: `ejecutar.sh`, en esta misma carpeta. El script corre exactamente los comandos de este plan, en orden, y para en el primero que no dé el resultado esperado.

El código no cambia. Se verifica tal cual el HEAD 45026475 y no hay commits.

## Por qué r7 (4-dic)

El r6 se aprobó con base 45026475..., así que su diff cubre solo `AutoloadDelModuloTest.php` (d63e4672..45026475). El PR #213 trae 4 archivos desde c4830398 (merge-base con develop): `Arranque.php`, `AutoloadDelModuloTest.php`, `ModelosYTenantTest.php` y `ProbanzaTest.php`, en los commits 5c2fc1e1, 42fa9349, d63e4672 y 45026475. Los planes r1 a r5 nunca se revisaron.

Este r7 trae la misma evidencia y el mismo script que el r6, con el slug cambiado. Se sella con base c4830398 para que la revisión vea el diff completo del PR. Corre en `~/ai-worktrees/hefesto-req-throws-sellado`, en detach en 45026475.

Constructores: MiniMax-M3 en r2 a r4 (según `construccion-1.log`). El del r1 (5c2fc1e1) no tiene evidencia, porque su log quedó sobrescrito por la ronda 2. Por la regla de dev-8e para constructores desconocidos, revisan Codex y Opus. No es zona sensible: son tests.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es solo evidencia.

## Entorno

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Sin docker, sin gh, sin push y sin red. No leas ni crees `.env`.
- Todo Pest pasa por `~/bin/carga-segura`. Prohibido rodearlo, subir CARGA_MAX_TRABAJOS o subir CARGA_MAX_HOLGADO. Si la fila no abre, se espera.
- `Arranque.php` solo se altera de forma temporal en los pasos 2 y 3. Un `trap EXIT` lo restaura con `git checkout HEAD --`.

## Tarea 1: la evidencia de r4 sobre 45026475

1. El árbol es el esperado:
   `bash $S/verificar.sh req-throws-autoload-r7 1 'test "$(git rev-parse HEAD)" = "$(git rev-parse 45026475)" && test -z "$(git status --short --untracked-files=all)" && test "$(git diff --name-only d63e4672 HEAD)" = tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php'` → exit 0.
2. Rojo contra el `Arranque.php` de 42fa9349 (`git show 42fa9349:… > Arranque.php`):
   - `bash $S/verificar.sh req-throws-autoload-r7 1 --rojo '~/bin/carga-segura req-throws -- ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php --fail-on-incomplete --fail-on-skipped'`. Se espera `rojo=1 exit=` ≠ 0 en `verificacion.txt`.
   - Causa: `bash $S/verificar.sh req-throws-autoload-r7 1 'out="$(~/bin/carga-segura req-throws -- ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php --fail-on-incomplete --fail-on-skipped 2>&1)"; echo "$out"; printf "%s\n" "$out" | command grep -q "Failed asserting"'` → exit 0.
   - Restaurar: `git checkout HEAD -- tests/Generador/Modulos/Requerimientos/Arranque.php && git diff --quiet HEAD -- tests/Generador/Modulos/Requerimientos/Arranque.php`.
3. Mutación: `new ClassLoader;` pasa a `new ClassLoader(base_path('tests'));` en `Arranque.php`, con `sed` y comprobando que cambió exactamente una línea. Después, el mismo rojo y la misma causa del paso 2, y luego la misma restauración.
4. Verde, el comando del paso 2 sin `--rojo` → exit 0. La salida contiene «(5 assertions)».
5. Los dos tests juntos: `bash $S/verificar.sh req-throws-autoload-r7 1 '~/bin/carga-segura req-throws -- ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/ValidadorTransicionesTest.php tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php --fail-on-incomplete --fail-on-skipped'` → exit 0.
6. Verificaciones, cada una con `bash $S/verificar.sh req-throws-autoload-r7 1 '<cmd>'` → exit 0:
   - `! { command grep -rnE -e "->throws(If|Unless)?\(" tests/Generador/Modulos/Requerimientos/ | command grep -vE "^[^:]+:[0-9]+:[[:space:]]*(//|#|\*|/\*)"; }`
   - `test "$(command grep -c "toThrow(TenantNoResuelto::class)" tests/Generador/Modulos/Requerimientos/ModelosYTenantTest.php)" = 1 && test "$(command grep -c "toThrow(YaSellado::class)" tests/Generador/Modulos/Requerimientos/ProbanzaTest.php)" = 1`
   - `command grep -qE "new ClassLoader(\(\))?;" tests/Generador/Modulos/Requerimientos/Arranque.php && ! command grep -qE "new ClassLoader\([^)]+\)" tests/Generador/Modulos/Requerimientos/Arranque.php`
   - `php -l tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php`
   - `./vendor/bin/pint --test tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php`. Solo `--test`: el script no reformatea.

## Verificación final

- `bash $S/verificar.sh req-throws-autoload-r7 final 'red-team-fuzzer --base 42fa9349 .'`
- `bash $S/verificar.sh req-throws-autoload-r7 final 'universal-pattern-detector --with-semgrep tests/Generador/Modulos/Requerimientos/Arranque.php && universal-pattern-detector --with-semgrep tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php'`
- `bash $S/verificar.sh req-throws-autoload-r7 final 'test -z "$(git status --short --untracked-files=all)"'`

## Solo arquitecto

Es el mismo final remoto de `../req-throws-autoload-r4/plan.md` («Solo arquitecto»), con el slug `req-throws-autoload-r7`. Antes de revisar, se comprueba que `git -C ~/.config-claude status -- skills/minimax-con-arquitecto-claude` no muestre cambios en archivos versionados.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar.

## Fuera de alcance

- Cambiar código. 45026475 queda tal cual.
- La evidencia de r4, que se conserva como está.

## Crítica previa al sellado (Codex, 4-dic)

agy sin sesión, 4-dic: excepción de Brain. Critica Codex y se sella con `ARQ_CRITICA_PLAN=0`. El veredicto literal está en `../req-throws-autoload-r5/critica-codex-20261204T030232.md` (r5; r6 solo cambia `causa()`): «CRITICA: OBJECIONES». Los comandos que valen son los de `ejecutar.sh`; donde este plan y el script difieran, manda el script.
1. **El script no comprueba `~/.config-claude`.** No aplica: esa comprobación es del arquitecto antes de `revisar` («Solo arquitecto»), no del script.
2. **`abierto()` contaba marcas.** Aceptada: ahora manda la última marca, como `_hay_bloque_abierto` de `verificar.sh`.
3. **El `trap` iba antes del preflight.** Aceptada: se instala después del paso 1 (árbol limpio en 45026475).
4. **La restauración no tenía salida de error.** Aceptada: si falla, escribe bloqueo.md y el script para.
5. **El rojo podía tener otra causa.** Aceptada:
   - cada `--rojo` exige `rojo=1 exit=1` en el último fin;
   - la causa exige el texto exacto de la aserción y una línea `AutoloadDelModuloTest.php:2x`;
   - rojo contra 42fa9349: «Failed asserting that false is of type string»;
   - mutación: «Failed asserting that two strings are identical».
6. **Verificaciones textuales.** Parcial:
   - el detector exige `Objetivo`, `· 1 archivos analizados` y `0 ALTO, 0 MEDIO, 0 BAJO` por archivo;
   - el final vuelve a comprobar el HEAD;
   - los `grep -c` de `toThrow` quedan iguales a r4, sellado: el comportamiento lo prueban los tests del módulo en la CI de #213 (MariaDB).

**r6:** crítica de Codex sobre el cambio de `causa()`, en `critica-codex-20261204T030927.md`: «CRITICA: APROBADO».

## Datos de cliente: no

PLAN_LISTO
