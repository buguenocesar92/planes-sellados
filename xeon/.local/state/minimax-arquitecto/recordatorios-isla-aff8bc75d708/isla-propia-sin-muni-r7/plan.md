# isla-propia-sin-muni-r7: rojo válido (exit=1) de los tests de la Tarea 1, medido de nuevo, y PR sin merge

Hefesto, **zona sensible** (despliegue, secretos, CI). Repo `Hefesto-spa/recordatorios`, rama `ci/isla-propia-sin-muni`,
worktree `/home/cesar/ai-worktrees/recordatorios-isla` (en adelante `$W`). Reemplaza a `isla-propia-sin-muni-r6`, que no
convergió en 8 rondas. Decisión de César (10-dic): rN corto; el rojo de la Tarea 1 de la r1 salió con `exit=2` y no sirve
como evidencia, así que el r7 lo vuelve a medir; las 3 acciones de Docker quedan fijadas por SHA y verificadas contra su
etiqueta con `gh api`. El PR va a `develop` **sin merge**.

## Datos de cliente: no

## Diagnóstico (medido hoy, 10-dic, HEAD `7ee75609f00736167998ce53fbef18dafff61210`, árbol limpio)

- La rama trae `aa37b38` (Tarea 1: isla propia), `8a94c75` (Tarea 2), `d77718c` (Tarea 3) y el merge `7ee7560` de
  develop (`b0604fa`, solo `composer.lock`). `git rev-list --left-right --count HEAD...hefesto/develop` → `4 0`.
- **Por qué el rojo de la r1 no sirve:** `../isla-propia-sin-muni/verificacion.txt:1-803`, bloque `tarea=1 rojo=1`, cerró
  con `exit=2`. Pest/PHPUnit sale con 2 cuando algún test termina en **error** (excepción) y no en fallo de aserción. El
  arquitecto lo reprodujo hoy en un worktree de medición (abajo): `36 failed`, `exit=2`, y 15 de esos «fallos» son
  excepciones, no aserciones:
  - 9 `ParseException` en `tests/Feature/ComposeDeIslaTest.php:17` (`composeDeIsla()`): `Yaml::parseFile` revienta con
    el compose anterior, que usa etiquetas `!override` (`docker-compose.prod.yml:20,22,44` de `aa37b38^`);
  - 3 `ErrorException` en `tests/Feature/WorkflowDeDespliegueTest.php:35` (`textoDeImagenYml()`: `file_get_contents` de
    `imagen.yml`, que no existía);
  - 1 `ErrorException` en `tests/Feature/HigieneDeDespliegueTest.php:66` y 1 en `tests/Feature/ComposerEnElBuildTest.php:48`
    (mismo `file_get_contents` de `imagen.yml`);
  - 1 `ErrorException` en `tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php:20` (`lineasEjecutables()`
    lee un archivo que no existe; el `expect(...)->not->toBeFalse` de `:21` llega tarde).
  Un test que revienta no prueba lo que dice: con el archivo ausente o con el formato viejo debe **fallar por aserción**.
- **Ensayo del arquitecto (10-dic):** con esos cinco helpers endurecidos (los cambios exactos de la Tarea 1) y los 13
  archivos de test de HEAD copiados al worktree de medición, Pest sale con **`exit=1`, `40 failed, 3 passed`** y ningún
  fallo es una excepción (todos `AssertionFailedError` o `expect`). En `$W` (código de HEAD) los mismos 13 archivos siguen
  en verde.
- **Worktree de medición** `/home/cesar/ai-worktrees/isla-rojo-r7` (lo creó el arquitecto, no se versiona, no se borra):
  - `HEAD` suelto en `aa37b3815297c5707beb22244578784112a1cc68` (Tarea 1);
  - todo archivo **no** de `tests/` que cambió en `aa37b38` está como en `aa37b38^`: los 26 modificados y los 9 borrados
    restaurados desde `aa37b38^`, y los 2 agregados (`.github/workflows/imagen.yml`,
    `app/Http/Controllers/ReadyzController.php`) quitados. `composer.json` y `composer.lock` no cambiaron en `aa37b38`;
  - `vendor/` copiado de `$W` (mismo `composer.lock` salvo el bump de laravel/guzzle de develop, que no toca estos tests);
  - `tests/` tal como en `aa37b38` (el constructor copia encima los 13 archivos de `$W`, Paso 3).
  Es decir: el código de producción **anterior** a la isla con los tests **actuales**. Si esos tests fallan ahí por
  aserción, prueban la isla.
- **Candado en el repo:** `tests/Feature/WorkflowDeDespliegueTest.php:160-166` («toda acción de imagen.yml está fijada
  por commit») exige `@[0-9a-f]{40}` en cada `uses:`, y `:175` fija el SHA de `actions/checkout`. Está entre los 13
  archivos del rojo y del verde.
- **Acciones de Docker** (`.github/workflows/imagen.yml:47,50,61`), fijadas por commit y verificadas hoy por el arquitecto
  con `gh api repos/docker/<acción>/git/ref/tags/<etiqueta>` (tipo `commit`, etiquetas livianas):
  - `docker/setup-buildx-action` `v4.3.0` → `37fe631027851001ddb9b187196cc803df7f5f0e` (= `:47`);
  - `docker/login-action` `v4.6.0` → `dbcb813823bdd20940b903addbd779551569679f` (= `:50`);
  - `docker/build-push-action` `v7.3.0` → `53b7df96c91f9c12dcc8a07bcb9ccacbed38856a` (= `:61`).
  `actions/checkout` (`:38`) = `3d3c42e5aac5ba805825da76410c181273ba90b1`, etiqueta `v7.0.1`/`v7` (medido en la r6).
- Las Tareas 2 y 3 ya tienen rojo válido: `../isla-propia-sin-muni-r3/verificacion.txt` (`tarea=2 rojo=1 … exit=1`) y
  `../isla-propia-sin-muni-r4/verificacion.txt` (`tarea=3 rojo=1 … exit=1`).
- Sin `.env` en `$W` (escribirlo está bloqueado y no se rodea): Pest marca con `!` los casos que arrancan la app; salen 0.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? **No**: son cinco guardas de test.

## Reglas para el constructor

- `W=/home/cesar/ai-worktrees/recordatorios-isla`, `M=/home/cesar/ai-worktrees/isla-rojo-r7`,
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (definir las tres antes de cada comando). Nunca `cd`.
- Cada verificación: `env -C $W bash $S/verificar.sh isla-propia-sin-muni-r7 <N|final> [--rojo] '<cmd>'`, literal.
- El rojo solo vale con **exit=1**. Un exit 2 (algún test terminó en excepción) o cualquier otro no es rojo: `bloqueo.md`
  con la salida y PARA.
- En `$M` solo `cp` de los 13 archivos (Paso 3) y lecturas de git (`rev-parse`, `diff`, `show`, `cat-file`). Nada que
  escriba: ni `checkout`, `reset`, `add`, `restore` ni `composer`.
- Si `verificar.sh` sale distinto de lo esperado en cualquier paso: `bloqueo.md` con la salida y PARA. Nunca se toca un
  test para que pase.
- Commit: `git -C $W commit --only -m "<mensaje literal>" -- <rutas>`. Sin atribución a IA, sin `--no-verify`, sin
  `core.hooksPath`, sin `*_OMITIR`. Prohibido: docker, push, PR, red, editar `.env`/`.githooks`/`composer.*`, subir
  `CARGA_MAX_*`, editar `verificacion.txt` (de este u otro slug), `git reset`/`checkout --`/`stash`, borrar `$M`.

## Tarea 1: los tests de la isla fallan por aserción, no por excepción, y su rojo se mide de nuevo

**Archivos** (solo estos cinco): `tests/Feature/ComposeDeIslaTest.php`, `tests/Feature/WorkflowDeDespliegueTest.php`,
`tests/Feature/HigieneDeDespliegueTest.php`, `tests/Feature/ComposerEnElBuildTest.php`,
`tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php`.

**Paso 1 — precondición del worktree de medición** (sin `--rojo`), literal:
`env -C $W bash $S/verificar.sh isla-propia-sin-muni-r7 1 'M=/home/cesar/ai-worktrees/isla-rojo-r7; test "$(git -C $M rev-parse HEAD)" = aa37b3815297c5707beb22244578784112a1cc68 || exit 1; for f in $(git -C $M diff --no-renames --name-only aa37b38^ aa37b38 -- . ":!tests"); do if git -C $M cat-file -e "aa37b38^:$f" 2>/dev/null; then git -C $M show "aa37b38^:$f" | cmp -s - "$M/$f" || { echo "DIFIERE $f"; exit 1; }; else test ! -e "$M/$f" || { echo "SOBRA $f"; exit 1; }; fi; done; test -x $M/vendor/bin/pest'` → exit 0.

**Paso 2 — cambios exactos** (nada más en esos archivos):
1. `ComposeDeIslaTest.php`: reemplazar la línea `use Symfony\Component\Yaml\Yaml;` por estas tres, en este orden
   (alfabético, como exige Pint), dejando la línea en blanco que ya sigue antes del docblock:
   ```php
   use PHPUnit\Framework\Assert;
   use Symfony\Component\Yaml\Exception\ParseException;
   use Symfony\Component\Yaml\Yaml;
   ```
   y, dentro de `function composeDeIsla(): array`, reemplazar la línea
   `$compose = Yaml::parseFile(base_path('docker-compose.prod.yml'));` por:
   ```php
       try {
           $compose = Yaml::parseFile(base_path('docker-compose.prod.yml'));
       } catch (ParseException $e) {
           Assert::fail('docker-compose.prod.yml no es el compose autónomo de la isla: '.$e->getMessage());
       }
   ```
2. `WorkflowDeDespliegueTest.php`, `textoDeImagenYml()` (`:33-36`), cuerpo nuevo:
   ```php
       $ruta = base_path('.github/workflows/imagen.yml');
       expect(is_file($ruta))->toBeTrue('Falta el workflow de la imagen');

       return (string) file_get_contents($ruta);
   ```
3. Agregar la línea `expect(is_file(base_path('.github/workflows/imagen.yml')))->toBeTrue('Falta el workflow de la imagen');`
   en dos lugares: en `HigieneDeDespliegueTest.php`, entre `:65` (el comentario) y `:66` (`$contenido = …`); en
   `ComposerEnElBuildTest.php`, como primera línea del cuerpo del test de `:47`, antes de `$workflow = …` (`:48`).
4. `MigracionesNoSeAplicanSolasEnProduccionTest.php`, `lineasEjecutables()` (`:18-26`): antes de
   `$contenido = file_get_contents(base_path($ruta));` agregar `expect(is_file(base_path($ruta)))->toBeTrue("Falta {$ruta}");`

**Paso 2a — formato** (sin `verificar.sh`), literal: `env -C $W ./vendor/bin/pint tests/Feature/ComposeDeIslaTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/ComposerEnElBuildTest.php tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php`

**Paso 2b — constancia de los cambios** (sin `--rojo`), literal → exit 0:
`env -C $W bash $S/verificar.sh isla-propia-sin-muni-r7 1 'grep -q "catch (ParseException" tests/Feature/ComposeDeIslaTest.php && test "$(grep -c "Falta el workflow de la imagen" tests/Feature/WorkflowDeDespliegueTest.php)" -eq 2 && grep -q "return (string) file_get_contents(\$ruta);" tests/Feature/WorkflowDeDespliegueTest.php && test "$(grep -c "Falta el workflow de la imagen" tests/Feature/HigieneDeDespliegueTest.php)" -eq 1 && test "$(grep -c "Falta el workflow de la imagen" tests/Feature/ComposerEnElBuildTest.php)" -eq 1 && grep -q "is_file(base_path(\$ruta))" tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php && test "$(git diff --name-only -- tests | sort | tr "\n" " ")" = "tests/Feature/ComposeDeIslaTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php "'`
(Antes del cambio esos conteos son 1, 0 y 0: medido por el arquitecto en HEAD.)

**Paso 3 — copiar los tests al worktree de medición y comprobar la copia** (sin `--rojo`), literal → exit 0:
`env -C $W bash $S/verificar.sh isla-propia-sin-muni-r7 1 'W=/home/cesar/ai-worktrees/recordatorios-isla; M=/home/cesar/ai-worktrees/isla-rojo-r7; for f in tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/ComposeDeIslaTest.php tests/Feature/ReadyzTest.php tests/Guardrails/SinInfraestructuraMunicipalTest.php tests/Guardrails/SinRestosDelGeneradorTest.php tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/RedisDeProduccionTest.php tests/Feature/PuertosDeProduccionTest.php tests/Feature/EspacioDeNombresDockerTest.php tests/Feature/GeneradorRenombraIdentidadDockerTest.php tests/Unit/OctaneServerConfigTest.php; do cp "$W/$f" "$M/$f" || exit 1; done; for f in tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/ComposeDeIslaTest.php tests/Feature/ReadyzTest.php tests/Guardrails/SinInfraestructuraMunicipalTest.php tests/Guardrails/SinRestosDelGeneradorTest.php tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/RedisDeProduccionTest.php tests/Feature/PuertosDeProduccionTest.php tests/Feature/EspacioDeNombresDockerTest.php tests/Feature/GeneradorRenombraIdentidadDockerTest.php tests/Unit/OctaneServerConfigTest.php; do cmp -s "$W/$f" "$M/$f" || { echo "DIFIERE $f"; exit 1; }; done'`
(son los 13 archivos del rojo de la r1, `../isla-propia-sin-muni/verificacion.txt:1`).

**Paso 4 — rojo** (tests de HEAD endurecidos contra el código anterior a la isla), literal:
`env -C $W bash $S/verificar.sh isla-propia-sin-muni-r7 1 --rojo 'o=$(mktemp); env -C /home/cesar/ai-worktrees/isla-rojo-r7 env COLUMNS=1000 APP_KEY="base64:$(openssl rand -base64 32)" /home/cesar/bin/carga-segura isla-rojo-r7 -- ./vendor/bin/pest --colors=never tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/ComposeDeIslaTest.php tests/Feature/ReadyzTest.php tests/Guardrails/SinInfraestructuraMunicipalTest.php tests/Guardrails/SinRestosDelGeneradorTest.php tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/RedisDeProduccionTest.php tests/Feature/PuertosDeProduccionTest.php tests/Feature/EspacioDeNombresDockerTest.php tests/Feature/GeneradorRenombraIdentidadDockerTest.php tests/Unit/OctaneServerConfigTest.php > "$o" 2>&1; rc=$?; cat "$o"; echo "pest_exit=$rc"; [ "$rc" -eq 1 ] && grep -Eq "Tests:.*[0-9]+ failed" "$o" && ! grep -Eq "FAILED.*(ParseException|ErrorException|TypeError)" "$o" && exit 1; exit 0'`
Esperado: `verificar.sh` sale 0 y el bloque registra `exit=1` y `pest_exit=1` (en el ensayo: `40 failed, 3 passed`). Como PHPUnit devuelve 2 si cualquier test termina en
excepción, el rojo exige tres cosas: `pest_exit=1`, un resumen `Tests: … N failed` y ningún encabezado `FAILED …` con
`ParseException`, `ErrorException` o `TypeError` (el arquitecto comprobó el filtro: da 15 en la salida de la r1 y 0 en el
ensayo de hoy; las líneas de código fuente con `catch (ParseException` no cuentan porque no empiezan por `FAILED`). Así
un 1 de `carga-segura` o de `systemd-run` sin Pest no pasa. Si Pest sale con cualquier código distinto de 1 (2, 0,
255…) o falta alguna de las tres condiciones, el comando sale 0, `verificar.sh --rojo` sale 1 y el constructor escribe
`bloqueo.md` y PARA.

**Paso 5 — verde en `$W`** (código de HEAD), literal:
`env -C $W bash $S/verificar.sh isla-propia-sin-muni-r7 1 'set -o pipefail; env COLUMNS=1000 APP_KEY="base64:$(openssl rand -base64 32)" /home/cesar/bin/carga-segura recordatorios-isla -- ./vendor/bin/pest --colors=never tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/ComposeDeIslaTest.php tests/Feature/ReadyzTest.php tests/Guardrails/SinInfraestructuraMunicipalTest.php tests/Guardrails/SinRestosDelGeneradorTest.php tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/RedisDeProduccionTest.php tests/Feature/PuertosDeProduccionTest.php tests/Feature/EspacioDeNombresDockerTest.php tests/Feature/GeneradorRenombraIdentidadDockerTest.php tests/Unit/OctaneServerConfigTest.php tests/Unit/DockerComposeDesarrolloTest.php && ./vendor/bin/pint --test tests/Feature/ComposeDeIslaTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/ComposerEnElBuildTest.php tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php'` → exit=0.
Cualquier fallo del Paso 5 (Pest o `pint --test`): `bloqueo.md` y PARA; no se toca ningún test para que pase.

**Commit**: `git -C $W commit --only -m "test(despliegue): los tests de la isla fallan por aserción, no por excepción, si falta un archivo o el compose es el viejo" -- tests/Feature/ComposeDeIslaTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/ComposerEnElBuildTest.php tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php`.

## Tarea final

Constructor, literal y en orden:
0. `env -C $W bash $S/verificar.sh isla-propia-sin-muni-r7 final 'command -v red-team-fuzzer && command -v universal-pattern-detector'` → exit 0
   (están en `/usr/local/bin`).
1. `env -C $W bash $S/verificar.sh isla-propia-sin-muni-r7 final 'red-team-fuzzer --base b0604fa .'` → exit 0.
2. `env -C $W bash $S/verificar.sh isla-propia-sin-muni-r7 final 'universal-pattern-detector --with-semgrep --base b0604fa .'` → exit 0.
3. `env -C $W bash $S/verificar.sh isla-propia-sin-muni-r7 final 'test -z "$(git status --short --untracked-files=all)"'` → exit 0.
Un escáner con salida 1 es un hallazgo; cualquier otra salida distinta de 0 es un error de entorno. Los dos van a `bloqueo.md`.
La opción `--base` existe en los dos escáneres: el arquitecto los corrió hoy con `--base` en `shlink-kit-r3` y
`n8n-changedetection-r6` (exit 0, «Alcance: diff contra …»).
PHPStan nivel 8 y la suite completa corren en la CI del PR.

Arquitecto (no el constructor), después de `revisar` con APROBADO:
- Repetir la comprobación de las 4 acciones fijadas (`gh api repos/<dueño>/<acción>/git/ref/tags/<etiqueta>`; si
  `.object.type` es `tag`, resolver con `gh api repos/<dueño>/<acción>/git/tags/<sha> --jq .object.sha`) contra el SHA
  de `imagen.yml`; si alguna no coincide, sin push. Medido hoy: `actions/checkout` `v7.0.1` es liviana (`commit`
  `3d3c42e5…`).
- `git -C $W push hefesto ci/isla-propia-sin-muni` (la rama no existe en el remoto: medido hoy), PR a `develop` con
  `gh pr create -R Hefesto-spa/recordatorios --base develop --head ci/isla-propia-sin-muni`, CI con `gh pr checks --watch`.
  **Sin merge** (zona sensible).

## Base de la revisión

El arquitecto fija `base.txt` del slug en `b0604faeefb3b219b119b4ff63d99fdedf989b94` (merge-base con `hefesto/develop`)
después de sellar, para que la revisión vea el diff completo que publica el PR (Tareas 1-3 de la isla y este r7).

## Fuera de alcance

- Cambiar código de producción, workflows o el compose: la r7 solo endurece tests.
- Rehacer los rojos de las Tareas 2 y 3 (ya válidos, `exit=1`).
- Crear `.env` o rodear el bloqueo que lo impide.
- Merge del PR, release a `main`, despliegue en la isla, entrada en infra-contabo: slug `isla-despliegue-primero`.
- La línea obsoleta del `CLAUDE.md` del repo «Repo solo local» (`CLAUDE.md:38`): slug `recordatorios-claude-md`.

PLAN_LISTO
