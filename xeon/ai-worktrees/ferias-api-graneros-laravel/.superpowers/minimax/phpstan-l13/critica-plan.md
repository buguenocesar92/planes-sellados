<!-- crítica: claude (claude-opus-5-5), 2026-11-29T15:46:37-03:00 -->
Encontré 6 objeciones al plan; tres de ellas hacen que la compuerta o el constructor fallen tal como está escrito. El diagnóstico y el cambio 1b sí están bien. Las líneas `:252-289` de `app/Ferias/NormalizadorInscripcion.php` coinciden con el plan. Las claves `bloquePagoId`/`fechaPagoProgramada` solo se escriben en `:259`, `:262`, `:267`, `:270` y `:281`. El `isset` de `:273` equivale a «falló `:266`/`:269`», y la corrección con booleanos no cambia el comportamiento. El test de caracterización usa los mismos datos que `tests/Unit/Ferias/NormalizadorInscripcionTest.php:8-13`, que sí pasan la validación. `tests/Pest.php:19-21` no extiende `TestCase` en Unit, igual que el test existente.

1. **Los escáneres del paso Final 4 y 5 salen con 2, y el plan B no salva la compuerta.**
   - `red-team-fuzzer` y `universal-pattern-detector` aceptan una sola ruta posicional (`nargs='?'`, `/usr/local/bin/red-team-fuzzer:568`, `universal-pattern-detector:1769`). Con dos archivos, argparse sale con 2.
   - La compuerta toma el último resultado de cada par (tarea, comando exacto) (`comprobar-entrega.sh:112-130`). El intento fallido queda registrado con salida 2 y bloquea la entrega aunque después se corra la variante por directorio.
   - **Corrección:** cambiar Final 4 y 5 por cuatro llamadas, una por archivo, desde el principio:
     - `$V final 'red-team-fuzzer app/Ferias/NormalizadorInscripcion.php'`
     - `$V final 'red-team-fuzzer tests/Unit/Ferias/NormalizadorAgendaPagoTest.php'`
     - lo mismo con `universal-pattern-detector --with-semgrep`.
   - Borrar la frase «si alguno no acepta archivos sueltos…».
   - Añadir: si `universal-pattern-detector` sale con 2 por `HOME=/tmp` (pasa en el sandbox, según la memoria del proyecto), se para y se reporta. No se cambia el comando.

2. **Los criterios de Final 6 y 7 no se pueden verificar: siempre salen con 0.** `git status --short` y `git log --oneline` nunca fallan, así que lo «esperado» no se comprueba. **Corrección:**
   - 6: `$V final 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all | grep -vxE "\?\? sistema_test")"'`. `.superpowers/` ya está en `.gitignore:60`.
   - 7: `$V final 'test "$(git rev-list --count 67641e2..HEAD)" = 1'`.

3. **El comando de commit no trae mensaje y el `add -N` es ambiguo.**
   - Sin `-m`, git abre un editor y un constructor no interactivo se cuelga. Si pone el `-m` después del `--`, git toma el texto como rutas.
   - **Corrección:** prescribir los dos comandos exactos:
     - `git -c core.fsmonitor= add -- tests/Unit/Ferias/NormalizadorAgendaPagoTest.php`
     - `git -c core.fsmonitor= commit -m "<asunto>" -m "<cuerpo>" --only -- app/Ferias/NormalizadorInscripcion.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php`
   - Quitar la alternativa `add -N`.
   - Añadir: si el hook pre-commit falla por entorno (extensiones de PHP), se para y se reporta. Nunca `--no-verify`. NO VERIFICADO: qué corre el hook en este worktree.

4. **La verificación 4 puede fallar por entorno y no queda una base para distinguirlo.**
   - `tests/Feature/Ferias/InscripcionesApiTest.php:26` usa `RefreshDatabase`.
   - `/home/cesar/ai-worktrees/dev26/php85` corre en Docker con `--network=none`, así que no llega a MariaDB. Con SQLite, la memoria del proyecto registra fallos de `REGEXP_REPLACE`. NO VERIFICADO: qué conexión fija `phpunit.xml` y si este archivo pasa ahí.
   - Si falla, la regla 3 deja la tarea en rojo sin que haya un error de código.
   - **Corrección:** correr la verificación 4 también **antes** de 1b, como paso 2b, con un nombre de `carga-segura` distinto (`ferias-rel-antes`). Si falla antes de 1b, se para y se reporta sin aplicar 1b. Si no, sacar `InscripcionesApiTest.php` de la lista. Los otros dos archivos de Feature usan el repositorio en memoria y no tocan la base.

5. **El test de caracterización no detecta un error de límite en `mb_strlen`.**
   - Si 1b se transcribe con `< 100` en vez de `<= 100`, ningún caso falla: solo se prueba 101.
   - **Corrección:** añadir al dataset de «no corresponde» (`:166-169`) el caso `'id de 100 caracteres bien formado' => [str_repeat('b', 100), '2026-12-08']`.
   - Con el código actual ese id pasa `:266`. Después `AgendaPagos::seleccionar` lo rechaza por `MAX_ID = 80` (`app/Ferias/AgendaPagos.php:20,70`), así que el resultado esperado es `['bloquePagoId' => 'El bloque de pago no corresponde a esta feria o a esa fecha.']`.
   - Con `< 100` daría «no es válido para esta feria». El test lo detectaría.

6. **No dice qué hacer si la verificación 1 no sale en rojo, y hay una afirmación falsa sobre el CI.**
   - Si PHPStan se cae (contenedor de 2g con `--memory-limit=2G`) o ya no muestra el error, `! grep` sale con 0 y `--rojo` informa «pasó». El plan no dice qué hacer en ese caso. **Corrección:** añadir «si la verificación 1 no da rojo, se para y se reporta la salida de `/tmp/phpstan-l13-rojo.txt`».
   - El plan llama a la verificación 5 «el mismo comando del CI», pero el CI usa `--memory-limit=1G` (`.github/workflows/ci.yml:155`). **Corrección:** cambiar la frase por «el comando del CI con la memoria de la regla global (2G en lugar de 1G)».

CRITICA: OBJECIONES
