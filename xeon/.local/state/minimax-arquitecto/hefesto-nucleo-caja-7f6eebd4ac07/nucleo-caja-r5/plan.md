## Datos de cliente: no

# nucleo-caja-r5: el Arranque de los tests de caja no desplaza al cargador de Composer

## Diagnóstico (léelo primero)

- `tests/Generador/Modulos/Caja/Arranque.php:46` crea `new ClassLoader(base_path('vendor'))` y lo registra antepuesto (`register(true)`). Con `vendorDir`, ese cargador reemplaza al de Composer en `ClassLoader::getRegisteredLoaders()`, que se indexa por `vendorDir`: desaparecen `Illuminate\` y `App\` del cargador de vendor.
- Es el mismo defecto que `8c5119a9` corrigió en `tests/Generador/Modulos/Comun/Arranque.php` (nucleo-comun-r8, revisado y aprobado por Codex en solo lectura el 4-dic). Ese commit trajo la guarda `tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php`.
- La rama `feature/nucleo-caja` integró la cabeza de #212 (`b21a7c28`) el 4-dic, y con ella la guarda. El CI del PR #226 (cabeza `2a268629`, run 47316015490, job «Pint + Pest») falló con exactamente 3 casos:
  - `ArranqueNoDesplazaAComposerTest` › «tras registrarAutoload, el cargador de vendor sigue siendo el de Composer»: `findFile(Application::class)` da `false`, porque el Arranque de caja corrió antes en el mismo proceso;
  - `ArranqueNoDesplazaAComposerTest` › «ningún archivo de tests crea un ClassLoader con vendorDir»: `$ofensores` = `['Generador/Modulos/Caja/Arranque.php']`;
  - `Requerimientos/AutoloadDelModuloTest` › «las clases del modulo cargan…»: «Failed asserting that false is of type string» en `findFile(Application::class)`, por la misma causa.
- La corrección es la de comun: `new ClassLoader;` sin `vendorDir`, con el comentario que explica por qué.
- Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe `bloqueo.md` con la línea y PARA.

## Crítica para sellar: Codex, 4-dic (agy sin sesión, 4-dic)

Brain autorizó el 4-dic, mientras agy siga sin sesión y Copilot sin cuota, sellar con una crítica de Codex registrada y `ARQ_CRITICA_PLAN=0`. La salida completa está en `critica-codex.txt`, junto a este plan, y su veredicto literal en el anexo del final. Las 5 objeciones quedan así:

1. **La salida de Pest puede no nombrar `Caja/Arranque.php`.** No aplica. El caso estático de la guarda imprime el arreglo `$ofensores` en el diff de la aserción. El CI de #226 (run 47316015490) lo mostró literal: `+    0 => 'Generador/Modulos/Caja/Arranque.php'`. El arquitecto probó la comprobación del rojo contra ese log: encuentra `Tests:    3 failed…` y el ofensor.
2. **El rojo depende del orden de los archivos.** Respondida sin cambio. El rojo exige el caso **estático** («ningún archivo de tests crea un ClassLoader con vendorDir»), que lee los archivos y no depende del orden. Los dos casos de conducta pueden fallar o no según el orden, y por eso el rojo acepta entre 1 y 3 fallos. En el verde no cambia nada: la guarda estática sigue cubriendo el Arranque de caja en cualquier orden.
3. **El contador de skips no ve el formato real de Pest.** Corregida: el verde vuelve a `--fail-on-skipped` sin contar a mano. En este worktree ese caso no se salta (ver el criterio del verde).
4. **`$S` no se expande en el final remoto.** Corregida: el bloque hace `export S=…`. Los `verificar.sh` de las tareas los corre el script del arquitecto, que exporta `S`.
5. **Los escáneres finales no están en el PATH.** No aplica: están en `/usr/local/bin/red-team-fuzzer` y `/usr/local/bin/universal-pattern-detector`. El crítico corrió en el sandbox de solo lectura, y los corre el script del arquitecto, como en nucleo-caja-r6c (rc=0).

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Es quitar un argumento del constructor en un archivo de arranque de tests.

## Reglas duras para el constructor (zona sensible: caja; toca el ClassLoader de ejecución, así que construye Codex con `codex exec -s workspace-write`, opción B)

- Tocas solo `tests/Generador/Modulos/Caja/Arranque.php`.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (ruta absoluta; no la cambies).
- Sin Docker y sin composer. Pest por `~/bin/carga-segura`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo. No crees ni leas `.env`.
- `verificacion.txt` y su espejo **solo se anexan**. Si un comando no da el resultado esperado, escribe bloqueo.md con la salida y PARA.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español y sin atribución a IA. El pre-commit del repo corre. Nada de `core.hooksPath=/dev/null`, `--no-verify` ni `SKIP=`. Sin push y sin PR.

## Paso 0 (antes de escribir nada)

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh nucleo-caja-r5 1 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -z "$(git status --short)"'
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
bash $S/verificar.sh nucleo-caja-r5 1 --rojo 'git diff --quiet HEAD -- tests/Generador/Modulos/Caja/Arranque.php || { echo "Arranque.php tiene cambios sin commitear: el rojo no vale"; exit 0; }; grep -qF "new ClassLoader(base_path(" tests/Generador/Modulos/Caja/Arranque.php || { echo "el defecto no está en HEAD: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r5-rojo1 -- ./vendor/bin/pest tests/Generador/Modulos/Caja tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +[1-3] failed" "$o.l" && grep -qF "Generador/Modulos/Caja/Arranque.php" "$o.l" && ! grep -qE "CajaDesconocida|Unknown named parameter|Call to undefined" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh nucleo-caja-r5 1 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r5-verde1 -- ./vendor/bin/pest tests/Generador/Modulos --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r5 1 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh nucleo-caja-r5 1 './vendor/bin/pint --test tests/Generador/Modulos/Caja'
```

Criterios de aceptación:
- **Rojo** (sobre HEAD, antes de tocar nada): sale distinto de 0 con entre 1 y 3 casos fallidos, y la salida nombra `Generador/Modulos/Caja/Arranque.php` como ofensor. El propio comando lo comprueba.
- **Verde:** todos los módulos (`tests/Generador/Modulos`: caja, comun, requerimientos y los demás) salen con 0, sin `failed`, `skipped` ni `incomplete`. En este worktree, sin `.env`, el caso de `Comun/ThrowsResuelveClasesDelModuloTest` que en el CI sale como skipped corre y pasa como warning («73 warnings», sin skipped, en `nucleo-caja-r2/verificacion.txt:1039-1043`), así que `--fail-on-skipped` vale.
- **PHPStan y pint:** salen con 0.

Commit: `fix(caja): el arranque de los tests no desplaza al cargador de Composer (ClassLoader sin vendorDir)`.

## Verificación final

- `bash $S/verificar.sh nucleo-caja-r5 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-caja-r5 final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh nucleo-caja-r5 final 'test -z "$(git status --short)"'`

## Final remoto (lo corre el arquitecto; el constructor no)

Tras empujar `feature/nucleo-caja` (PR #226):

```bash
export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh nucleo-caja-r5 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'
```

Tiene que salir con 0: todos los checks en verde, salvo «Firma Cosign keyless» y «Provenance y attestation SBOM», que no corren en los PR.

## Revisión

Zona sensible (caja). Construye Codex, así que no revisan Codex ni Copilot. Revisa Claude, bajo la excepción de César del 4-dic para caja: Copilot da 402 de cuota mensual y Gemini no tiene sesión (agy sin sesión, 4-dic); la confirmación queda pendiente con Gemini cuando vuelva.

## Fuera de alcance

- Cualquier otro cambio en los Arranque de los módulos. Si otro Arranque usara `vendorDir`, la guarda de comun lo nombra y va en su propio carril.

## Anexo: veredicto literal de Codex sobre r5 (4-dic, agy sin sesión, 4-dic)

Archivo `critica-codex.txt`, sha256 `c3ae6cec0b5850c53be41f2a5eddf721a34a076f74f7ca07d94c4f3f709aaa86`. Las objeciones están incorporadas arriba, en «Crítica para sellar».

````text
Encontré objeciones reales; el diagnóstico de `Caja/Arranque.php:46` sí es correcto.

1. **El rojo puede rechazar el fallo esperado.**  
   **Dónde:** plan `62` y criterio `69`; defecto en `tests/Generador/Modulos/Caja/Arranque.php:46`.  
   **Por qué:** los fallos esperados ocurren en las aserciones de `ArranqueNoDesplazaAComposerTest.php:19-26` y `AutoloadDelModuloTest.php:16-28`; no hay garantía de que la salida de Pest contenga `Generador/Modulos/Caja/Arranque.php`. El `grep` puede hacer que un rojo válido sea considerado inválido.  
   **Corrección:** comprobar los nombres exactos de los tests fallidos y sus mensajes, o añadir una guarda que invoque directamente `Tests\Generador\Modulos\Caja\Arranque::registrarAutoload()`.

2. **El rojo depende del orden de ejecución de archivos.**  
   **Dónde:** plan `39` y comando `62`; `tests/Generador/Modulos/Caja/Arranque.php:37-48`, `tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php:19-20`.  
   **Por qué:** la guarda ejecuta `Comun::registrarAutoload()`, no el `Arranque` de caja. Solo detecta el defecto si algún test de caja ya registró antes el cargador defectuoso. Si Pest cambia el orden, la guarda comun puede pasar en verde con el defecto presente.  
   **Corrección:** probar directamente el `Arranque` de caja en un proceso/test aislado, sin depender del orden entre suites.

3. **El contador de skips del verde no cuenta el formato real de Pest.**  
   **Dónde:** plan `63` y criterio `70`.  
   **Por qué:** Pest 4.7.8 muestra los skips como `! it ...` y los resume como `warnings`, no como `- it`. Hay evidencia en `.superpowers/minimax/nucleo-caja-r2/verificacion.txt:1039-1043` y `nucleo-caja-r6c/verificacion.txt:473-499`. Por tanto, un skip adicional puede pasar desapercibido.  
   **Corrección:** separar la prueba deliberadamente omitida de las demás y usar `--fail-on-skipped` para el resto, o validar explícitamente el nombre exacto del único skip permitido.

4. **El comando remoto no expande `$S`.**  
   **Dónde:** plan `86-87`; `verificar.sh:175`.  
   **Por qué:** `S=...` no se exporta y el comando se entrega entre comillas simples a `verificar.sh`, que luego lo ejecuta en otro `bash -c`. Allí `$S` queda vacío y se intenta ejecutar `/ci-github.sh`.  
   **Corrección:** usar la ruta absoluta dentro del comando, exportar `S`, o expandirla antes de pasarlo a `verificar.sh`.

5. **Los escáneres finales no están disponibles en este entorno.**  
   **Dónde:** plan `77-78`.  
   **Por qué:** `red-team-fuzzer` y `universal-pattern-detector` no están en `PATH`, ni existen bajo la ruta `S` indicada. Esos pasos no pueden ejecutarse tal como están escritos.  
   **Corrección:** indicar sus rutas reales o añadir una precondición explícita que bloquee antes de iniciar la verificación final.

CRITICA: OBJECIONES
````

PLAN_LISTO
