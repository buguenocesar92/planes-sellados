# req-final-cruzada: los 4 cambios de la revisión final cruzada de #197 (Opus)

Hefesto, zona sensible (portal del solicitante y scripts con token). Construye Codex y revisa Opus, por la excepción de César hasta el 8-dic, que también está en el cuerpo de #197. Codex no tiene cuota hasta las 10:48 del 4-dic: este plan no tiene crítica previa de Codex ni de agy. Lo critica Opus como revisor al final, y queda anotado.

## Datos de cliente: no

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

La revisión final cruzada de Opus (`~/ai-worktrees/hefesto-197-segunda/.superpowers/minimax/x197-final-cruzada/revision-1.md`), sobre 0b4d9cd7, pidió estos cambios:

1. **`tests/Generador/ScriptsHumoAnonimizadorTest.php:148-149`.** Los casos `'tests/../etc/passwd'` y `'tests/Generador/OtroTest.php'` no existen. Por eso el script sale con 2 en la guarda de existencia (`humo-anonimizador.sh:12-15`) y nunca prueba la guarda de directorio (`:16`) ni la de nombre (`:20`).
2. **`presets/modulos/requerimientos/scripts/humo-anonimizador.sh:5,12`.** Una ruta de test relativa se resuelve con `realpath` contra el directorio actual, no contra `$W`. Por eso `humo-anonimizador-trozos.sh`, que pasa una ruta relativa, falla si se corre fuera de la raíz del repo.
3. **`presets/modulos/requerimientos/portal/src/components/Asistente.tsx:99,118`.** `responder` y `aprobar` no limpian el error antes de reintentar: el `role="alert"` anterior queda en pantalla junto al aviso de éxito.
4. **`presets/modulos/requerimientos/portal/src/components/pasos/PasoClarificar.tsx:186-194` y `:65-71`.** El foco se pierde con teclado (WCAG 2.4.3). Al pulsar «Cambiar», el botón se desmonta y el foco cae al `body`. Pasa lo mismo al guardar con éxito, porque se desmonta el formulario.

## Patrones de diseño (Refactoring Guru)

No amerita un patrón. Son guardas de ruta, una línea de estado y el manejo de foco con `ref` y `useEffect`, el mecanismo estándar de React.

## Tarea 1 (TDD)

### Comportamiento

- **`humo-anonimizador.sh`:** si `TEST` no empieza por `/`, se antepone `$W/` antes de las guardas: `case "$TEST" in /*) ;; *) TEST="$W/$TEST" ;; esac`. Las guardas no cambian. `humo-anonimizador-trozos.sh` no cambia.
- **`Asistente.tsx`:** `setError(null);` es la primera línea dentro del `try` de `responder` y de `aprobar`, como ya hace `enviar` (`:77`).
- **`PasoClarificar.tsx`:**
  - al entrar en edición de una clarificación, el foco va a su `textarea` (`texto-${id}`) o, si es de tipo opción, al radio marcado, o al primero (`opcion-${id}-0`);
  - después de un guardado con éxito, el foco va al botón «Cambiar» de esa clarificación;
  - si el guardado falla, el foco no se mueve;
  - se implementa con `ref` y `useEffect` sobre el estado de edición. Nada de `autoFocus` en el JSX: se usa una ref.

### Tests

1. **`tests/Generador/ScriptsHumoAnonimizadorTest.php`:**
   - en el dataset de rutas inválidas se reemplazan dos casos por archivos que existen:
     - `'fuera del directorio' => 'tests/Generador/ScriptsHumoAnonimizadorTest.php'`;
     - `'nombre no permitido' => 'tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php'`;
   - además se afirma el mensaje de stderr de cada caso:
     - «fuera del directorio permitido» y «el nombre del test no está permitido»;
     - para `inexistente`, «no existe»; para `symlink`, «symlink».

     Eso es aparte del exit 2 y de que no exista `docker.log`.
   - **Caso nuevo:** `humo-anonimizador-trozos.sh` corrido con `cwd` = `sys_get_temp_dir()`, con docker, curl y php falsos, sale con 0 y el `php` falso recibe `AnonimizadorHumoTrozosTest.php`.
2. **`portal/tests/asistente.test.tsx`:** un `responder` rechazado, después uno resuelto (con `api.detalle` resuelto) y, al final, `screen.queryByRole('alert')` es `null` y se ve «Respuesta guardada.».
   - Lo mismo para `aprobar`: primero falla y después pasa. Si armar `aprobar` en este archivo exige más de lo razonable, se cubre en `paso-aprobar-copia.test.tsx` y se anota en reporte.md.
3. **`portal/tests/paso-clarificar.test.tsx`:**
   - después de `click` en «Cambiar» de una clarificación de texto, `document.activeElement` es su `textarea`;
   - con una de opción, es su radio;
   - después de un guardado con `alResponder` que resuelve `true` y los props nuevos, `document.activeElement` es el botón «Cambiar» de esa clarificación;
   - con `false`, el foco sigue en el campo.

### Verificación de la Tarea 1

`S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo se registra con `bash $S/verificar.sh req-final-cruzada 1 '<cmd>'` desde la raíz del worktree `~/ai-worktrees/hefesto-req-final`. `P=presets/modulos/requerimientos/portal`.

- **Rojo:**

  ```
  --rojo 'out1="$(~/bin/carga-segura final -- ./vendor/bin/pest tests/Generador/ScriptsHumoAnonimizadorTest.php 2>&1)"; r1=$?; echo "$out1"; cd presets/modulos/requerimientos/portal && out2="$(~/bin/carga-segura final -- npx vitest run tests/asistente.test.tsx tests/paso-clarificar.test.tsx 2>&1)"; r2=$?; echo "$out2"; test "$r1" != 0 && test "$r2" != 0 && exit 1; exit 0'
  ```

  Tiene que dar `rojo=1 exit=1`: fallan las dos suites. Si una de ellas pasa antes del arreglo, se escribe bloqueo.md y se PARA.
- **Verde:**
  - `~/bin/carga-segura final -- ./vendor/bin/pest tests/Generador/ScriptsHumoAnonimizadorTest.php` → exit 0;
  - `cd presets/modulos/requerimientos/portal && ~/bin/carga-segura final -- npx vitest run tests/asistente.test.tsx tests/paso-clarificar.test.tsx` → exit 0.
- `cd presets/modulos/requerimientos/portal && ~/bin/carga-segura final -- npm run check` → exit 0.
- `cd presets/modulos/requerimientos/portal && ~/bin/carga-segura final -- npm test` → exit 0.
- `shellcheck presets/modulos/requerimientos/scripts/humo-anonimizador.sh presets/modulos/requerimientos/scripts/humo-anonimizador-trozos.sh` → exit 0.
- `./vendor/bin/pint --dirty --format agent` → exit 0.

Commit único:

```
git -c core.fsmonitor=false commit --only -m "fix(requerimientos): guardas del humo probadas, rutas relativas al repo, error que se limpia al reintentar y foco al editar" -- <rutas>
```

Sin atribución a IA. Va ANTES de la verificación de árbol limpio.

Rutas permitidas:
- `presets/modulos/requerimientos/scripts/humo-anonimizador.sh`;
- `tests/Generador/ScriptsHumoAnonimizadorTest.php`;
- `presets/modulos/requerimientos/portal/src/components/Asistente.tsx`;
- `presets/modulos/requerimientos/portal/src/components/pasos/PasoClarificar.tsx`;
- `presets/modulos/requerimientos/portal/tests/asistente.test.tsx`;
- `presets/modulos/requerimientos/portal/tests/paso-clarificar.test.tsx`;
- `presets/modulos/requerimientos/portal/tests/paso-aprobar-copia.test.tsx`, solo si se usa como se dice arriba.

## Verificación final

- `bash $S/verificar.sh req-final-cruzada final 'red-team-fuzzer --base 0b4d9cd7 .'`
- `bash $S/verificar.sh req-final-cruzada final 'universal-pattern-detector --with-semgrep --base 0b4d9cd7 .'`
- `bash $S/verificar.sh req-final-cruzada final 'test -z "$(git status --short --untracked-files=all)" && test -z "$(git diff --name-only 0b4d9cd7 HEAD | grep -vE "^(presets/modulos/requerimientos/scripts/humo-anonimizador\.sh|tests/Generador/ScriptsHumoAnonimizadorTest\.php|presets/modulos/requerimientos/portal/(src/components/Asistente\.tsx|src/components/pasos/PasoClarificar\.tsx|tests/(asistente|paso-clarificar|paso-aprobar-copia)\.test\.tsx))$")"'`

## Prohibido

- docker, push, PR, red, `npm install`/`npm ci`, `--no-verify` o `core.hooksPath`;
- editar `.env`, `.githooks`, workflows, `package*.json` o `composer.*`;
- subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO;
- editar o borrar verificacion.txt.

Si un resultado difiere del plan, escribe bloqueo.md y PARA.

## Fuera de alcance

- El e2e del portal.
- El intermitente ObsidianSync T5.
- Los BAJO de diseño del detector.

## Solo arquitecto

- **Paso 0:**
  - `composer install`, con COMPOSER_AUTH desde `gh auth token -u buguenocesar92`, sin imprimirlo;
  - `npm ci` del portal bajo carga-segura.
- **Construye Codex** a partir de las 10:48 del 4-dic. **Revisa Opus.**

PLAN_LISTO
