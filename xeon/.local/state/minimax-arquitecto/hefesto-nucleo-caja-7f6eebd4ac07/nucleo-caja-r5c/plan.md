## Datos de cliente: no

# nucleo-caja-r5c: el Arranque de los tests de caja no desplaza al cargador de Composer

## Diagnóstico (léelo primero)

**Por qué r5c.** nucleo-caja-r5b corrió el 4-dic a las 07:52. El rojo falló como se esperaba: los 3 casos por nombre y el ofensor en la salida. Pero el comando lo rechazó por un error del plan: el arquitecto escribió las comillas simples del ofensor (`'...'`) dentro del argumento entre comillas simples de `verificar.sh`, y al parsearse quedaron fuera. El comando registrado buscaba `0 => Generador/Modulos/Caja/Arranque.php,` sin comillas y no lo encontraba. r5c usa `grep -qE "0 => .Generador/Modulos/Caja/Arranque[.]php.,"`, sin comillas simples dentro del argumento. El arquitecto probó la línea del plan, parseada por bash como la corre el script, contra la salida real del rojo de r5b. Nada más cambia.

**Por qué r5b.** nucleo-caja-r5 corrió el 4-dic entre las 07:42 y las 07:46. El rojo fue válido (3 fallos, con el ofensor `Generador/Modulos/Caja/Arranque.php`), y el arreglo de Codex era el correcto: con él pasaron la guarda de comun y `AutoloadDelModuloTest`. El verde, en cambio, estaba mal acotado: corría todo `tests/Generador/Modulos` sobre SQLite, y 38 casos de `Requerimientos` (30: «no such function: REGEXP_REPLACE») y de `Soporte` (8: «migrarModulo exige una base de pruebas (sistema_test…)») necesitan MariaDB o Postgres. Esos módulos corren en el CI con base real; localmente no aplican. r5b acota el verde a lo que este cambio afecta (caja, comun y `Requerimientos/AutoloadDelModuloTest`) y deja la suite completa al final remoto (`ci-github.sh`). El arreglo sin commitear de r5 quedó guardado en `~/ai-worktrees/_planes/apartado-caja-r5/` como referencia: el constructor lo vuelve a escribir.


- `tests/Generador/Modulos/Caja/Arranque.php:46` crea `new ClassLoader(base_path('vendor'))` y lo registra antepuesto (`register(true)`). Con `vendorDir`, ese cargador reemplaza al de Composer en `ClassLoader::getRegisteredLoaders()`, que se indexa por `vendorDir`: desaparecen `Illuminate\` y `App\` del cargador de vendor.
- Es el mismo defecto que `8c5119a9` corrigió en `tests/Generador/Modulos/Comun/Arranque.php` (nucleo-comun-r8, revisado y aprobado por Codex en solo lectura el 4-dic). Ese commit trajo la guarda `tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php`.
- La rama `feature/nucleo-caja` integró la cabeza de #212 (`b21a7c28`) el 4-dic, y con ella la guarda. El CI del PR #226 (cabeza `2a268629`, run 47316015490, job «Pint + Pest») falló con exactamente 3 casos:
  - `ArranqueNoDesplazaAComposerTest` › «tras registrarAutoload, el cargador de vendor sigue siendo el de Composer»: `findFile(Application::class)` da `false`, porque el Arranque de caja corrió antes en el mismo proceso;
  - `ArranqueNoDesplazaAComposerTest` › «ningún archivo de tests crea un ClassLoader con vendorDir»: `$ofensores` = `['Generador/Modulos/Caja/Arranque.php']`;
  - `Requerimientos/AutoloadDelModuloTest` › «las clases del modulo cargan…»: «Failed asserting that false is of type string» en `findFile(Application::class)`, por la misma causa.
- La corrección es la de comun: `new ClassLoader;` sin `vendorDir`, con el comentario que explica por qué.
- Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe `bloqueo.md` con la línea y PARA.

## Crítica para sellar: Codex, 4-dic (agy sin sesión, 4-dic)

Brain autorizó el 4-dic, mientras agy siga sin sesión y Copilot sin cuota, sellar con una crítica de Codex registrada y `ARQ_CRITICA_PLAN=0`. La salida completa está en `critica-codex.txt`, junto a este plan, y su veredicto literal en el anexo del final. **Sellado de r5c (dev-8e, 4-dic): con la crítica de Codex de r5b y `ARQ_CRITICA_PLAN=0`.** Codex agotó la cuota a las 07:55 (hasta las 10:48), a mitad de la crítica de r5c, sin veredicto (`critica-codex.txt` de r5c, «You've hit your usage limit»). Motivo: r5c es el mismo plan que r5b salvo la comprobación del ofensor en el rojo. El arquitecto probó esa comprobación contra la salida real del rojo de r5b, parseando la línea del plan como la corre el script: acepta esa salida y rechaza una incompleta. El anexo del final lleva el veredicto literal de la crítica de r5b (`../nucleo-caja-r5b/critica-codex.txt`), que queda así:

1. **El verde falla siempre por el `->skip(...)` de `Comun/ThrowsResuelveClasesDelModuloTest`.** Corregida, aunque en este worktree no pasaba: sin `.env`, ese caso sale como warning y no como skipped (`nucleo-caja-r5/verificacion.txt`, líneas 411, 1614 y 2817; resumen «38 failed, 332 warnings», sin skipped). Igual, el verde ya no corre todo comun: corre solo la guarda `ArranqueNoDesplazaAComposerTest.php`.
2. **El rojo podía pasar por otra causa.** Corregida: exige exactamente 3 fallos, los tres por nombre, y el ofensor literal del diff. Se comprobó contra la salida real del rojo de r5.
3. **Pint no corre y no sigue `--dirty --format agent`.** No aplica. El fallo del phar es del sandbox de solo lectura del crítico: el script del arquitecto corre pint en este worktree (nucleo-caja-r6c, rc=0). El script formatea el archivo tocado con pint, y la verificación es `pint --test`, que falla si queda algo sin formatear.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Es quitar un argumento del constructor en un archivo de arranque de tests.

## Reglas duras para el constructor (zona sensible: caja; toca el ClassLoader de ejecución. Codex sin cuota hasta las 10:48: construye **Sonnet** por la opción B, declarado (dev-8e, 4-dic). Revisa Codex después de las 10:48, no Opus, que es la misma casa que Sonnet)

- Tocas solo `tests/Generador/Modulos/Caja/Arranque.php`.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (ruta absoluta; no la cambies).
- Sin Docker y sin composer. Pest por `~/bin/carga-segura`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo. No crees ni leas `.env`.
- `verificacion.txt` y su espejo **solo se anexan**. Si un comando no da el resultado esperado, escribe bloqueo.md con la salida y PARA.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español y sin atribución a IA. El pre-commit del repo corre. Nada de `core.hooksPath=/dev/null`, `--no-verify` ni `SKIP=`. Sin push y sin PR.

## Paso 0 (antes de escribir nada)

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh nucleo-caja-r5c 1 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -z "$(git status --short)"'
```

Tiene que salir con 0. Si no, bloqueo.md y PARA.

## Tarea 1: el Arranque de caja crea su ClassLoader sin vendorDir

No hay test nuevo: la guarda ya existe (`ArranqueNoDesplazaAComposerTest.php`, de 8c5119a9) y hoy falla por este archivo. El rojo es esa guarda más `AutoloadDelModuloTest`, corridos con los tests de caja en el mismo proceso, **antes** de tocar `Arranque.php`.

**Implementación.** En `tests/Generador/Modulos/Caja/Arranque.php`, la línea 46 pasa a ser exactamente:

```php
        $loader = new ClassLoader;
```

Justo encima, después del comentario actual, agrega estas tres líneas (las mismas que tiene el Arranque de comun):

```php
        // Sin `vendorDir`: con él, `register(true)` reemplaza al cargador de
        // Composer en `getRegisteredLoaders()` y de ahí desaparecen `Illuminate`
        // y `App\`.
```

Nada más cambia. Corre `./vendor/bin/pint tests/Generador/Modulos/Caja/Arranque.php` (pint deja `new ClassLoader;` tal cual).

Verificación:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
export APP_KEY="base64:$(head -c32 /dev/urandom | base64)"
bash $S/verificar.sh nucleo-caja-r5c 1 --rojo 'git diff --quiet HEAD -- tests/Generador/Modulos/Caja/Arranque.php || { echo "Arranque.php tiene cambios sin commitear: el rojo no vale"; exit 0; }; grep -qF "new ClassLoader(base_path(" tests/Generador/Modulos/Caja/Arranque.php || { echo "el defecto no está en HEAD: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r5c-rojo1 -- ./vendor/bin/pest tests/Generador/Modulos/Caja tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +3 failed[ ,(]" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Comun.ArranqueNoDesplazaAComposerTest > it ningún archivo de tests crea un ClassLoader con vendorDir" "$o.l" && grep -qE "0 => .Generador/Modulos/Caja/Arranque[.]php.," "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Comun.ArranqueNoDesplazaAComposerTest > it tras registrarAutoload, el cargador de vendor sigue siendo el de Composer" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Requerimientos.AutoloadDelModuloTest > it las clases del modulo cargan" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh nucleo-caja-r5c 1 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r5c-verde1 -- ./vendor/bin/pest tests/Generador/Modulos/Caja tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r5c 1 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh nucleo-caja-r5c 1 './vendor/bin/pint --test tests/Generador/Modulos/Caja'
```

Criterios de aceptación:
- **Rojo** (sobre HEAD, antes de tocar nada): sale distinto de 0 con exactamente 3 casos fallidos, los tres por nombre: los dos de la guarda de comun («ningún archivo de tests crea un ClassLoader con vendorDir», con el ofensor `0 => 'Generador/Modulos/Caja/Arranque.php'`, y «tras registrarAutoload, el cargador de vendor sigue siendo el de Composer») y «las clases del modulo cargan…» de `AutoloadDelModuloTest`. El propio comando lo comprueba. Con los mismos archivos y el mismo orden, r5 dio exactamente esos 3 (`nucleo-caja-r5/verificacion.txt`).
- **Verde:** caja, la guarda `Comun/ArranqueNoDesplazaAComposerTest` y `Requerimientos/AutoloadDelModuloTest` en un mismo proceso (los mismos archivos y el mismo orden que el rojo) salen con 0, sin `failed`, `skipped` ni `incomplete`. Ahí corren la guarda de comun (los tres casos) y el test de requerimientos después de los de caja, que es lo que rompía. El resto de `Requerimientos` y `Soporte` necesita MariaDB o Postgres: lo cubre el final remoto.
- **PHPStan y pint:** salen con 0.

Commit: `fix(caja): el arranque de los tests no desplaza al cargador de Composer (ClassLoader sin vendorDir)`.

## Verificación final

- `bash $S/verificar.sh nucleo-caja-r5c final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-caja-r5c final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh nucleo-caja-r5c final 'test -z "$(git status --short)"'`

## Final remoto (lo corre el arquitecto; el constructor no)

Tras empujar `feature/nucleo-caja` (PR #226):

```bash
export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh nucleo-caja-r5c final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'
```

Tiene que salir con 0: todos los checks en verde, salvo «Firma Cosign keyless» y «Provenance y attestation SBOM», que no corren en los PR.

## Revisión

Zona sensible (caja). Construye Sonnet (opción B, declarado), así que no revisa Opus (misma casa). Revisa Codex después de las 10:48. Copilot no tiene cuota mensual (402) y Gemini no tiene sesión (agy sin sesión, 4-dic). Rige la excepción de César del 4-dic para caja: la confirmación de una tercera casa queda pendiente con Gemini cuando vuelva.

## Fuera de alcance

- Cualquier otro cambio en los Arranque de los módulos. Si otro Arranque usara `vendorDir`, la guarda de comun lo nombra y va en su propio carril.

## Anexo: veredicto literal de Codex de r5b, usado para sellar r5c (4-dic, agy sin sesión, 4-dic)

Archivo `../nucleo-caja-r5b/critica-codex.txt`, sha256 `2d25315113a89068d4f28c0dff126986350898226d4649bda1229a4abbdb3664`. Las objeciones están incorporadas arriba, en «Crítica para sellar».

````text
Encontré estas objeciones reales:

1. **El verde falla siempre por un `skip` esperado.**  
   **Dónde:** plan.md:66, 73; `tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php:15-19`.  
   **Por qué:** el comando incluye todo `tests/Generador/Modulos/Comun` y usa `--fail-on-skipped`, pero ese test está explícitamente marcado con `->skip(...)`. Tras el arreglo seguirá terminando distinto de cero.  
   **Corrección:** excluir ese archivo/test del comando o ejecutar únicamente los tests de Comun relevantes para este cambio.

2. **El “rojo” puede pasar por una causa distinta.**  
   **Dónde:** plan.md:65 y criterio de aceptación en :72.  
   **Por qué:** solo exige entre 1 y 3 fallos, que aparezca `Caja/Arranque.php` y que no aparezcan tres textos concretos. Cualquier fallo de un test de Caja que pase por `Arranque::preparar()` puede incluir ese archivo en el stack y satisfacer el detector.  
   **Corrección:** comprobar los nombres exactos de los tres tests esperados y sus mensajes/aserciones (`findFile(Application::class)`, el ofensor detectado y el `toBeString`), no solo el archivo del stack.

3. **Las verificaciones de Pint no son ejecutables tal como están en este entorno y no siguen la verificación obligatoria del repositorio.**  
   **Dónde:** plan.md:58 y :68.  
   **Por qué:** `./vendor/bin/pint --help` falla antes de procesar argumentos porque el PHAR no puede usar el directorio temporal; además, las reglas del proyecto exigen `vendor/bin/pint --dirty --format agent` para PHP modificado, mientras el plan usa una ejecución normal y luego `--test`.  
   **Corrección:** garantizar un `TMPDIR` escribible para todas las verificaciones y ejecutar `vendor/bin/pint --dirty --format agent`; dejar `--test` como comprobación adicional si se desea.

CRITICA: OBJECIONES
````

PLAN_LISTO
