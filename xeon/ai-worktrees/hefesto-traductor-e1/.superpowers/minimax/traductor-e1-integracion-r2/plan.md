# traductor-e1-integracion-r2 — el candado de develop rechaza tres `->not->toContain($aguja, $mensaje)` de la rama

Repo: `Hefesto-spa/hefesto-scaffold` · worktree: `/home/cesar/ai-worktrees/hefesto-traductor-e1` · rama: `feature/traductor-e1`
Ronda nueva (rN) sobre `traductor-e1-integracion` (fusión de develop 8b0321ca, commit `2c524de6b0f01b9f2d3f0d83fd3400042a01a443`, ya publicado).

## Datos de cliente: no

## Diagnóstico (medido el 2026-12-10)

- El CI de la PR #182 sobre `2c524de6` (run 48640244041, job «Pint + Pest») falla en un solo test:
  `tests/Generador/NingunCandadoUsaToContainConMensajeTest.php:185` («ningún ->not->toContain() del repositorio lleva
  un segundo argumento»). Reporta `Generador/Traductor/Acciones/PuertosTest.php:117`, `:118` y `:119`. Resto: 5689
  passed, 1 risky, 12 skipped.
- `tests/Generador/Traductor/Acciones/PuertosTest.php:117-119` (test «ninguna acción, consulta ni runtime llama a un
  puerto: el original no emite ni cobra»):
  ```php
  expect($contenido)->not->toContain('Puertos', $ruta)
      ->and($contenido)->not->toContain('CobroPresencial', $ruta)
      ->and($contenido)->not->toContain('DocumentoTributario', $ruta);
  ```
  `toContain(mixed ...$needles)` es variádico: `$ruta` es una SEGUNDA aguja y, como nunca aparece en el contenido,
  `not` pasa siempre. El test de la rama no prueba nada; el candado de develop lo detecta (es un defecto real de la rama,
  no del merge). Las búsquedas locales de las tareas anteriores no corrían ese candado.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es el cambio de tres aserciones de un test; no hay código de
  producción ni acoplamiento que resolver.

## Reglas para el constructor

- Trabaja SOLO en `/home/cesar/ai-worktrees/hefesto-traductor-e1`. Nunca `cd`: usa `git -C <ruta>` y `env -C <ruta>`.
  `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación va con
  `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r2 <1|final> [--rojo] '<cmd>'`.
- Toda llamada a `verificar.sh` va en serie, una tras otra, nunca en paralelo ni en segundo plano (por ejemplo, encadenadas con `&&` o `;` en un solo comando de shell): dos simultáneas mezclan sus marcas y la compuerta rechaza la entrega.
- Prohibido: `git reset --hard`, `git rebase`, `git push` (lo hace el arquitecto), `--force`, borrar ramas o worktrees,
  `--no-verify`, `*_OMITIR=1`, `SKIP_PREPUSH`, Docker, subir `CARGA_MAX`, editar `verificacion.txt` a mano, tocar
  `~/.claude/**`, tocar otros worktrees. `data-py/.venv` es de este worktree: no moverlo.
- Commit con `git -C /home/cesar/ai-worktrees/hefesto-traductor-e1 commit -m '<mensaje>' --only -- tests/Generador/Traductor/Acciones/PuertosTest.php` (el `-m` va antes de `--`), en
  español, sin atribución a IA. La carpeta `.superpowers/` no se versiona.
- Si un test de este plan es contradictorio con el código, parar y reportarlo en `bloqueo.md`; no cambiar el test para
  que pase.

## Tarea 1 — reescribir las tres aserciones para que de verdad comprueben la ausencia

Todo `verificar.sh` de este plan se llama con la forma completa `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r2 <1|final> [--rojo] '<cmd>'` (cwd = worktree).

Pasos:
1. Rojo (antes de tocar nada):
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r2 1 --rojo '~/bin/carga-segura e1i2-candado -- php -d memory_limit=1G vendor/bin/pest tests/Generador/NingunCandadoUsaToContainConMensajeTest.php'`
2. En `tests/Generador/Traductor/Acciones/PuertosTest.php:117-119` reemplazar las tres líneas por estas tres, con la
   misma sangría que tienen hoy: `expect(` con **8 espacios** y cada `->and(` con **12 espacios**:

```php
        expect(str_contains($contenido, 'Puertos'))->toBeFalse($ruta)
            ->and(str_contains($contenido, 'CobroPresencial'))->toBeFalse($ruta)
            ->and(str_contains($contenido, 'DocumentoTributario'))->toBeFalse($ruta);
```

   (forma que recomienda el propio candado, `:191`; `toBeFalse(string $message)` sí acepta mensaje). Nada más cambia
   en el archivo ni en otro archivo.
3. Verde del archivo con la aserción nueva:
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r2 1 '~/bin/carga-segura e1i2-puertos -- php -d memory_limit=1G vendor/bin/pest --fail-on-skipped tests/Generador/Traductor/Acciones/PuertosTest.php'`.
   Si el test «ninguna acción, consulta ni runtime llama a un puerto» FALLA, es que el código emitido sí menciona un
   puerto y el test viejo lo escondía: anotar la salida literal en
   `/home/cesar/ai-worktrees/hefesto-traductor-e1/.superpowers/minimax/traductor-e1-integracion-r2/bloqueo.md` y PARAR (es rediseño, no se arregla aquí).
4. Rojo de mutación (la aserción nueva detecta lo que debe), en este orden:
   - 4a. `git -C /home/cesar/ai-worktrees/hefesto-traductor-e1 diff -- tests/Generador/Traductor/Acciones/PuertosTest.php > /home/cesar/ai-worktrees/hefesto-traductor-e1/.superpowers/minimax/traductor-e1-integracion-r2/puertos-antes.diff`
   - 4b. Cambiar solo `'Puertos'` de la primera línea nueva por `'<?php'` (texto que todo archivo PHP emitido contiene).
   - 4c. `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r2 1 --rojo '~/bin/carga-segura e1i2-puertos-mut -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Acciones/PuertosTest.php'`
     (archivo entero, sin `--filter`). Resultado esperado: **1 failed, 5 passed**, con el fallo en «ninguna acción,
     consulta ni runtime llama a un puerto» y como mensaje la ruta de un archivo emitido (hoy
     `app/Modulos/TiendaAcciones/Acciones/AccionAddItem.php`). Si sale otra cuenta, `No tests found` o un error de
     carga o sintaxis, anotarlo en `bloqueo.md` y PARAR.
   - 4d. Restaurar `'Puertos'`.
   - 4e. `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r2 1 'git diff -- tests/Generador/Traductor/Acciones/PuertosTest.php | diff - .superpowers/minimax/traductor-e1-integracion-r2/puertos-antes.diff && echo restaurado'`
5. Commit con el mensaje literal:
   `git -C /home/cesar/ai-worktrees/hefesto-traductor-e1 commit -m 'test(traductor): PuertosTest comprueba de verdad que el código emitido no llama a puertos (el mensaje de toContain era una segunda aguja)' --only -- tests/Generador/Traductor/Acciones/PuertosTest.php`

(`tres-lineas.sh` lo escribió el arquitecto: comprueba en `HEAD` cada una de las tres líneas nuevas, literal y una
sola vez; no se edita.)

Toda llamada a `verificar.sh` va en serie, una tras otra, nunca en paralelo ni en segundo plano (por ejemplo, encadenadas con `&&` o `;` en un solo comando de shell): dos simultáneas mezclan sus marcas y la compuerta rechaza la entrega.

**Verificación** (cada línea con `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r2 1 '<cmd>'`, tras el commit):
```
~/bin/carga-segura e1i2-candado -- php -d memory_limit=1G vendor/bin/pest tests/Generador/NingunCandadoUsaToContainConMensajeTest.php
~/bin/carga-segura e1i2-puertos -- php -d memory_limit=1G vendor/bin/pest --fail-on-skipped tests/Generador/Traductor/Acciones/PuertosTest.php
~/bin/carga-segura e1i2-traductor -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor
~/bin/carga-segura e1i2-pint -- ./vendor/bin/pint --test tests/Generador/Traductor/Acciones/PuertosTest.php
test "$(git diff --name-only HEAD~1 HEAD)" = "tests/Generador/Traductor/Acciones/PuertosTest.php" && echo solo-puertos
test "$(git diff HEAD~1 HEAD --numstat | cut -f1,2)" = "$(printf '3\t3')" && echo tres-lineas
bash .superpowers/minimax/traductor-e1-integracion-r2/tres-lineas.sh
```

## Tarea final

Toda llamada a `verificar.sh` va en serie, una tras otra, nunca en paralelo ni en segundo plano (por ejemplo, encadenadas con `&&` o `;` en un solo comando de shell): dos simultáneas mezclan sus marcas y la compuerta rechaza la entrega.

Cada línea con `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r2 final '<cmd>'`:
```
~/bin/carga-segura e1i2-f-phpstan -- ./vendor/bin/phpstan analyse -c .superpowers/minimax/traductor-e1-integracion-r2/phpstan-carril.neon --memory-limit=1G --no-progress generador/Traductor
test "$(git log --format=%B -1 | grep -ciE 'co-authored|generated with')" = 0 && echo sin-atribucion
test -z "$(git status --porcelain --untracked-files=no -- . ':!.superpowers')" && echo limpio
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```
- PHPStan no cubre `tests/` (`phpstan.neon:30-39`): esa línea solo confirma que el carril sigue en verde, no es evidencia
  sobre el test modificado. `phpstan-carril.neon` es copia literal del de `traductor-acciones-r2` (incluye
  `phpstan.neon` y apaga solo `reportUnmatchedIgnoredErrors`, ver `traductor-e1-integracion/compuerta-apagada-20261210.md`).
- Los dos escáneres los exige la compuerta de entrega para cualquier `.php`; el detector excluye `tests/` y puede informar
  0 archivos analizados: eso no prueba nada del diff, pero es su salida legítima. Una salida 1 de cualquiera de los dos
  se anota en `bloqueo.md` y se PARA.

**Verificación en GitHub (la corre el arquitecto):** tras `git push origin feature/traductor-e1` (sin force),
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha <HEAD>`
registrado con `verificar.sh ... final`, y `gh pr view 182 -R Hefesto-spa/hefesto-scaffold --json mergeable` = `MERGEABLE`.

## Fuera de alcance

- Traer el develop posterior a 8b0321ca (`origin/develop` ya va en f61ce626): otra rN si la PR vuelve a quedar atrasada.
- Otros `toContain` del repo: el candado de develop ya cubre todo el árbol y solo reportó estos tres.
- Merge de la PR #182: toca `.github/workflows` (zona sensible); queda abierta.

## Sellado forzado (César, 10-dic, ronda extra)

Tres rondas de crítica Opus: la 1 (5 objeciones) y la 2 (6) se aplicaron completas; la 3 dejó una sola objeción
menor (correr `verificar.sh` en serie), aplicada en las reglas y al inicio de cada bloque de verificación. Ninguna
objeción abierta.

PLAN_LISTO
