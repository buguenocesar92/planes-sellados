# Plan r4: req-throws-autoload, aserción exacta del registro y verificaciones sin huecos

## Diagnóstico

Gemini hizo una crítica post hoc de `req-throws-autoload-r3` (`../req-throws-autoload-r3/critica-plan.md`) sobre el código ya commiteado en d63e4672. Se aplican sus 5 objeciones:

1. **Escaneo vacío.** `universal-pattern-detector --with-semgrep .` analiza 0 archivos cuando el diff solo toca `tests/`. Aquí se escanean los dos archivos de forma explícita.
2. **La aserción de r3 es débil.** `contains(findFile(Application))` pasa aunque un cargador propio quede registrado con otra clave. En ese caso:
   - `Application::inferBasePath()` lee `array_keys(ClassLoader::getRegisteredLoaders())[0]` (`vendor/laravel/framework/src/Illuminate/Foundation/Application.php:266-269`);
   - Filament busca la clave exacta del vendor (`vendor/filament/support/src/helpers.php:462-463`).

   Ahora se comprueban tres cosas:
   - el cargador con la clave `realpath(base_path('vendor'))` resuelve `Application`;
   - esa clave es la primera del registro;
   - ningún cargador registrado resuelve clases del módulo.

   Antes de sellar, el arquitecto comprobó que la clave de Composer en este worktree es `/home/cesar/ai-worktrees/hefesto-req-throws/vendor`, igual a `realpath` del vendor.
3. **El grep negativo era estrecho.** Ahora se bloquea cualquier `->throws(`, `->throwsIf(` o `->throwsUnless(` que no esté en una línea de comentario.
4. **El grep de `Arranque.php` era estrecho.** Ahora se exige `new ClassLoader` sin argumentos y se niega cualquier argumento.
5. **El final remoto no exigía jobs por nombre.** Ahora exige `pass` en cada job obligatorio. Solo se declaran no aplicables en un PR la firma Cosign y el Provenance/attestation SBOM, que corren al publicar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es una aserción de test y verificaciones.

## Entorno

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Sin docker, sin gh, sin push y sin red: el final remoto es solo del arquitecto.
- El vendor del worktree es propio: no lo copies ni lo enlaces. No leas ni crees `.env`.

## Tarea 1: la aserción del registro es exacta

1. En `tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php`, el cuerpo del `it(...)` queda así. Conserva los `use` existentes; `use Composer\Autoload\ClassLoader;` y `use Illuminate\Foundation\Application;` ya están desde d63e4672 (líneas 5 y 8). Si faltaran, agrégalos:
   ```php
       Arranque::registrarAutoload();

       $registrados = ClassLoader::getRegisteredLoaders();
       $vendor = realpath(base_path('vendor'));

       expect(class_exists(TenantNoResuelto::class))->toBeTrue()
           ->and(class_exists(YaSellado::class))->toBeTrue()
           ->and(array_key_first($registrados))->toBe($vendor)
           ->and(($registrados[$vendor] ?? null)?->findFile(Application::class))->toBeString()
           ->and(collect($registrados)->contains(
               fn (ClassLoader $loader): bool => $loader->findFile(TenantNoResuelto::class) !== false
           ))->toBeFalse();
   ```
2. Rojo contra el `Arranque.php` anterior al arreglo:
   - `git show 42fa9349:tests/Generador/Modulos/Requerimientos/Arranque.php > tests/Generador/Modulos/Requerimientos/Arranque.php`;
   - `bash $S/verificar.sh req-throws-autoload-r4 1 --rojo '~/bin/carga-segura req-throws -- ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php --fail-on-incomplete --fail-on-skipped'`. Pest debe fallar: `verificacion.txt` registra `rojo=1 exit=` ≠ 0, y `verificar.sh` sale 0 en ese caso (`verificar.sh:181-184`).
   - La causa del rojo es la aserción, con el `Arranque.php` anterior todavía puesto:
     `bash $S/verificar.sh req-throws-autoload-r4 1 'out="$(~/bin/carga-segura req-throws -- ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php --fail-on-incomplete --fail-on-skipped 2>&1)"; echo "$out"; printf "%s\n" "$out" | command grep -q "Failed asserting"'` → exit 0.
   - Si alguno de los dos no sale como se espera, restaura (paso 3), escribe bloqueo.md y PARA.
3. Restaura: `git checkout HEAD -- tests/Generador/Modulos/Requerimientos/Arranque.php && git diff --quiet HEAD -- tests/Generador/Modulos/Requerimientos/Arranque.php`.
4. Mutación: el cargador propio se registra con OTRA clave.
   - En `Arranque.php`, cambia temporalmente `new ClassLoader;` por `new ClassLoader(base_path('tests'));`.
   - Corre `bash $S/verificar.sh req-throws-autoload-r4 1 --rojo '~/bin/carga-segura req-throws -- ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php --fail-on-incomplete --fail-on-skipped'`. Pest debe fallar: `rojo=1 exit=` ≠ 0.
   - Corre el mismo comando de causa del paso 2 → exit 0. Si no, restaura, escribe bloqueo.md y PARA.
   - Restaura con el mismo comando del paso 3.
5. Verde, el mismo comando sin `--rojo` → exit 0, con «(5 assertions)». El único aviso esperado es el del `.env` que falta.
6. También en el mismo proceso, sin `--rojo`:
   `bash $S/verificar.sh req-throws-autoload-r4 1 '~/bin/carga-segura req-throws -- ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/ValidadorTransicionesTest.php tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php --fail-on-incomplete --fail-on-skipped'` → exit 0.
   Los tests del módulo que llaman a `preparar()` necesitan MariaDB y los cubre la CI del PR #213.
7. Verificaciones, cada una con `bash $S/verificar.sh req-throws-autoload-r4 1 '<cmd>'`:
   - `! { command grep -rnE -e "->throws(If|Unless)?\(" tests/Generador/Modulos/Requerimientos/ | command grep -vE "^[^:]+:[0-9]+:[[:space:]]*(//|#|\*|/\*)"; }` → exit 0.
   - `test "$(command grep -c "toThrow(TenantNoResuelto::class)" tests/Generador/Modulos/Requerimientos/ModelosYTenantTest.php)" = 1 && test "$(command grep -c "toThrow(YaSellado::class)" tests/Generador/Modulos/Requerimientos/ProbanzaTest.php)" = 1` → exit 0.
   - `command grep -qE "new ClassLoader(\(\))?;" tests/Generador/Modulos/Requerimientos/Arranque.php && ! command grep -qE "new ClassLoader\([^)]+\)" tests/Generador/Modulos/Requerimientos/Arranque.php` → exit 0.
   - `php -l tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php` → exit 0.
   - `./vendor/bin/pint tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php && ./vendor/bin/pint --test tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php` → exit 0. Si Pint cambia algo, vuelve a correr los pasos 5 y 6.
8. Commit, con `-m` para que no abra un editor: `git -c core.fsmonitor=false commit --only -m "test(requerimientos): el registro de cargadores conserva a Composer como primera clave" -- tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php`. Sin atribución a IA. No uses hooksPath, --no-verify ni SKIP. Este plan NO se commitea.

## Verificación final

- `bash $S/verificar.sh req-throws-autoload-r4 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh req-throws-autoload-r4 final 'universal-pattern-detector --with-semgrep tests/Generador/Modulos/Requerimientos/Arranque.php && universal-pattern-detector --with-semgrep tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php'`
- `bash $S/verificar.sh req-throws-autoload-r4 final 'test -z "$(git status --short --untracked-files=all)"'`. El arquitecto comprobó que hoy sale vacío, porque `.superpowers/` está ignorado.

## Solo arquitecto (el constructor NO corre esto)

Sobre el PR #213 en la org Hefesto-spa, después de `git push origin fix/req-throws-autoload` (sin --force):
`bash $S/verificar.sh req-throws-autoload-r4 final 'test "$(gh pr view 213 -R Hefesto-spa/hefesto-scaffold --json headRefName -q .headRefName)" = fix/req-throws-autoload && gh pr checks 213 -R Hefesto-spa/hefesto-scaffold --watch --interval 300 && test "$(gh pr view 213 -R Hefesto-spa/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 213 -R Hefesto-spa/hefesto-scaffold --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pint + Pest" "Proyecto generado (mariadb, stan + test)" "Proyecto generado (postgres, stan + test)" "Política de workflows" "Secretos (gitleaks)" "Trivy (vulnerabilidades)" "SBOM CycloneDX" "Playwright E2E" "Construir preview segura"; do test "$(gh pr checks 213 -R Hefesto-spa/hefesto-scaffold --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && ! gh pr checks 213 -R Hefesto-spa/hefesto-scaffold --json name,bucket -q ".[] | select(.bucket==\"skipping\") | .name" | grep -vqxE "Firma Cosign keyless|Provenance y attestation SBOM"'`

No aplicables en un PR, que solo pueden quedar en skipping: «Firma Cosign keyless» y «Provenance y attestation SBOM». Solo corren al publicar la imagen.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar.

## Fuera de alcance

- `Arranque.php`: no cambia (solo se altera de forma temporal en los pasos 2 y 4, y se restaura).
- `tests/Generador/Modulos/Soporte/Arranque.php`.
- Los slugs anteriores y su evidencia.

## Crítica previa al sellado (Codex, 4-dic)

agy sin sesión, 4-dic: excepción de Brain. Critica Codex y se sella con `ARQ_CRITICA_PLAN=0`. El veredicto literal está en `critica-codex-20261204T005809.md`: «CRITICA: OBJECIONES».
1. **Faltan los `use`.** No aplica: ya están en `AutoloadDelModuloTest.php:5,8` desde d63e4672. El paso 1 lo dice explícito.
2. **`--rojo` sale 0 y no prueba la causa.** Aceptada: se corrige la redacción y se agrega un paso de causa sin `--rojo` que exige «Failed asserting», tanto en el rojo como en la mutación.
3. **El grep no excluye los comentarios con `#`.** Aceptada.
4. **Un `skipping` cualquiera pasa.** Aceptada: solo pueden quedar en skipping Cosign y Provenance.
5. **Faltan los archivos no rastreados.** Aceptada: se usa `--untracked-files=all`.
6. **El commit sin `-m`.** Aceptada: se agrega el mensaje.

## Datos de cliente: no

PLAN_LISTO
