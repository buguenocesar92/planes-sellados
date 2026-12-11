## Datos de cliente: no

# nucleo-comun-r8b: la evidencia de nucleo-comun-r8 se rehace con un rojo que no puede ser vacío y advertencias legibles

## Diagnóstico (léelo primero)

- nucleo-comun-r8 dejó el código hecho y commiteado en `8c5119a9`: `tests/Generador/Modulos/Comun/Arranque.php:51` crea el cargador sin `vendorDir`, y `ArranqueNoDesplazaAComposerTest.php` tiene 3 casos. Este r8b **no cambia código**: solo rehace la evidencia, porque la de r8 tiene dos errores del plan, no del código.
- **Rojo vacío.** El rojo en el sitio de r8 anclaba el `sed` a `$loader = new ClassLoader();`. Pint normalizó la línea a `$loader = new ClassLoader;` (`Arranque.php:51`), así que el `sed` no cambió nada y el `grep` posterior salió con 1: el rojo «falló» sin correr Pest. Este r8b:
  - acepta las dos formas;
  - sale con 0 si la mutación no se aplica, o si el archivo tiene cambios sin commitear; así `verificar.sh --rojo` lo rechaza.

  El arquitecto lo probó el 4-dic sobre `8c5119a9`. Fallaron los casos 1 y 3 («lo reemplazó el del módulo» y «Failed asserting that two arrays are identical»), el caso 2 pasó y `Arranque.php` volvió a quedar como en HEAD.
- **Advertencias truncadas.** Sin terminal, Pest corta cada línea al ancho por omisión, así que el motivo de la advertencia (el `.env` ausente) no siempre queda escrito. La comprobación de r8 no podía distinguirlas. Con `COLUMNS=400` cada línea queda completa; el arquitecto lo probó.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Crítica para sellar (agy sin sesión, 4-dic)

Brain autorizó sellar con una crítica de Codex registrada y `ARQ_CRITICA_PLAN=0` mientras dure esto. La salida va en `critica-codex.txt`, y su veredicto literal en el anexo del final. Las 7 objeciones quedan así:

1. **`$S` solo en prosa.** Corregida: el bloque empieza con `export S=…`. Lo ejecuta un script del arquitecto que también la exporta.
2. **`APP_KEY`.** Corregida: el bloque dice que el script la exporta nueva antes de cada comando. `verificar.sh` registra el comando, no el entorno, así que el valor no queda en `verificacion.txt`.
3. **Rojo aceptado sin Pest.** Corregida: el último comando exige que la línea `Tests:` del rojo diga `2 failed, 1 warning`.
4. **Advertencias de otro archivo ausente.** Corregida: el patrón exige `file_get_contents(…/.env)`.
5. **`use` agrupado (`use Composer\Autoload\{ClassLoader as X}`).** Fuera de alcance, porque r8b no cambia código. El límite queda declarado en «Fuera de alcance» y lo cubre `modulos-throws-transversal`. La garantía de conducta sigue en los casos 1 y 2.
6. **Throws con su caso saltado.** Corregida: el último comando exige al menos una aserción en la línea `Tests:` de throws.
7. **Mutación en el sitio.** Respondida sin cambio:
   - el script del arquitecto es el único proceso que trabaja en este worktree mientras corre;
   - el rojo aborta si el archivo tiene cambios;
   - el `trap` restaura el archivo;
   - el tercer comando comprueba que quedó como en HEAD, y el paso 0 y la verificación final exigen el árbol limpio.

   Un SIGKILL justo en la ventana dejaría el árbol sucio, y la verificación final lo detectaría.

## Patrones de diseño (Refactoring Guru)

No aplica: no hay código, solo verificación.

## Reglas duras para quien ejecute

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Los comandos los corre el script determinista del arquitecto, no un modelo.
- Cada comando con Pest corre con `APP_KEY="base64:$(head -c32 /dev/urandom | base64)"` en el entorno, nueva en cada corrida. No se crea ni se lee `.env`.
- No se modifica ningún archivo versionado. Si `git status --short` muestra algo al final, es un bloqueo.
- `verificacion.txt` solo se anexa. Sin Docker, sin composer. Pest por `~/bin/carga-segura`, sin subir `CARGA_MAX_*`.

## Tarea 1: evidencia de nucleo-comun-r8 sobre 8c5119a9

```bash
export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
# APP_KEY: el script la exporta nueva antes de CADA comando: APP_KEY="base64:$(head -c32 /dev/urandom | base64)"
bash $S/verificar.sh nucleo-comun-r8b 1 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -z "$(git status --short)" && git merge-base --is-ancestor 8c5119a9 HEAD'
bash $S/verificar.sh nucleo-comun-r8b 1 --rojo 'F=tests/Generador/Modulos/Comun/Arranque.php; git diff --quiet HEAD -- $F || { echo "Arranque.php tiene cambios sin commitear: no se muta"; exit 0; }; trap "git checkout HEAD -- $F" EXIT; sed -i -E "s/[$]loader = new ClassLoader(\(\))?;/\$loader = new ClassLoader(base_path(\"vendor\"));/" $F; grep -qF "\$loader = new ClassLoader(base_path(\"vendor\"));" $F || { echo "la mutación no se aplicó: el rojo no vale"; exit 0; }; COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8b-rojo -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r8b 1 'git diff --quiet HEAD -- tests/Generador/Modulos/Comun/Arranque.php'
bash $S/verificar.sh nucleo-comun-r8b 1 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8b-verde -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r8b 1 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8b-suite -- ./vendor/bin/pest tests/Generador/Modulos/Comun/CantidadRangoTest.php tests/Generador/Modulos/Comun/DineroYCantidadTest.php tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php tests/Generador/Modulos/Comun/IdempotenciaTest.php tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php tests/Generador/Modulos/Comun/OutboxTest.php tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php tests/Generador/Modulos/Comun/TenantArquitecturaTest.php tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r8b 1 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8b-throws -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r8b 1 './vendor/bin/pint --test tests/Generador/Modulos/Comun/Arranque.php tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php'
bash $S/verificar.sh nucleo-comun-r8b 1 'sed "s/\x1b\[[0-9;]*m//g" .superpowers/minimax/nucleo-comun-r8b/verificacion.txt | grep -aE "^ *! " > /tmp/nc8b-adv.txt; test -s /tmp/nc8b-adv.txt && ! grep -avqE "file_get_contents\(.*/\.env\): Failed to open stream: No such file or directory" /tmp/nc8b-adv.txt'
bash $S/verificar.sh nucleo-comun-r8b 1 'sed "s/\x1b\[[0-9;]*m//g" .superpowers/minimax/nucleo-comun-r8b/verificacion.txt | grep -a "Tests:" > /tmp/nc8b-tests.txt; test "$(wc -l < /tmp/nc8b-tests.txt)" = 4 && sed -n 1p /tmp/nc8b-tests.txt | grep -qE "Tests: +2 failed, 1 warning" && sed -n 4p /tmp/nc8b-tests.txt | grep -qE "\([1-9][0-9]* assertions?\)"'
```

Criterios de aceptación:
- **Paso 0** (primer comando): sale con 0, y `8c5119a9` es ancestro de HEAD.
- **Rojo:** sale distinto de 0 con Pest corrido: fallan los casos 1 y 3, y el 2 pasa (`2 failed`). Si la mutación no se aplica, el comando sale con 0 y `verificar.sh --rojo` lo marca como fallo.
- **Tercer comando:** `Arranque.php` queda como en HEAD después del rojo.
- **Verde:** sale con 0; su línea `Tests:` suma 3 casos, sin `failed`, `skipped` ni `incomplete`. Pest marca como `warnings` los casos que pasan, por el `.env` ausente: es esperado.
- **Suite de comun:** sale con 0, sin `failed` ni `skipped`, con más de 125 aserciones.
- **Throws de r4 y pint:** salen con 0.
- **Advertencias (penúltimo comando):** sale con 0. Hay advertencias, y todas son `file_get_contents(…/.env): Failed to open stream: No such file or directory`.
- **Último comando:** sale con 0. Hay exactamente 4 líneas `Tests:` (rojo, verde, suite y throws). La del rojo dice `2 failed, 1 warning`, así que Pest corrió y falló por dos casos. La de throws tiene al menos una aserción, así que el caso no saltado corrió.

## Verificación final

- `bash $S/verificar.sh nucleo-comun-r8b final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-comun-r8b final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh nucleo-comun-r8b final 'test -z "$(git status --short)"'`

## Final remoto (lo corre el arquitecto; el script no)

Va en el PR #212 de `Hefesto-spa/hefesto-scaffold`, con el mismo comando y los mismos jobs obligatorios que nucleo-comun-r8. «Pint + Pest» no puede quedar en `pass` hasta que develop traiga laravel/framework ^13.45, del carril de dev-9c `deps-laravel-13-45`. Develop se trae con `gh pr update-branch 212` o con un merge, nunca con rebase.

## Revisión

Zona sensible por arrastre de #212. Queda PROVISIONAL hasta la confirmación de otra casa.

## Fuera de alcance

- La evidencia de nucleo-comun-r8 (`8c5119a9`, rojo vacío): queda como está, solo se anexa. Este r8b la reemplaza como evidencia válida.
- `tests/Generador/Modulos/Caja/Arranque.php:46` lo corrige nucleo-caja-r5.
- El caso 3 de `ArranqueNoDesplazaAComposerTest.php` no reconoce un `use` agrupado con alias. Lo amplía `modulos-throws-transversal`.

## Anexo: veredicto literal de Codex (4-dic, agy sin sesión, 4-dic)

Archivo `critica-codex.txt`, sha256 `a7c72eab3daf01c5360510b0c331117c726e4a041111f25bac44921e9e0ae194`. Las objeciones están incorporadas arriba, en «Crítica para sellar».

````text
El diagnóstico central es correcto: `Arranque.php:51` ya usa `new ClassLoader` sin `vendorDir`. Encontré estas objeciones reales:

1. `$S` no está definido en los comandos.

   Dónde: plan.md:26, 34–41.

   Por qué: la asignación aparece solo en prosa; cada comando usa `bash $S/verificar.sh`. Con `S` no exportada, se expande a `/verificar.sh` y no corre.

   Corrección: definir `S=...` en un comando previo ejecutado en la misma shell o usar la ruta absoluta en cada invocación.

2. `APP_KEY` no se genera realmente.

   Dónde: plan.md:27 y comandos Pest de plan.md:35, 37–39.

   Por qué: ni `verificar.sh` ni `carga-segura` crean esa variable; solo heredan el entorno. La suite incluye cifrado en `HistorialDeTransicionesTest.php:27–32`, que depende de `CifradoCast.php:84–86`. Sin una exportación previa, la ejecución no es reproducible.

   Corrección: añadir un preflight/export explícito de `APP_KEY` sin escribir el valor generado en `verificacion.txt`.

3. El rojo puede aceptarse aunque Pest no haya corrido.

   Dónde: plan.md:35, 46; `verificar.sh:181–184`.

   Por qué: `--rojo` considera válido cualquier código distinto de cero. Un fallo de `systemd-run`, del wrapper, de PHP o una interrupción antes de Pest produce el mismo resultado que los dos tests fallidos. El historial de r8 documenta precisamente una ejecución cortada en la cola (`.superpowers/minimax/nucleo-comun-r8/reporte.md:50–54`).

   Corrección: validar además que la salida contiene `Tests:` y exactamente `2 failed`, con el caso 2 pasado.

4. La comprobación de advertencias acepta advertencias de archivos distintos de `.env`.

   Dónde: plan.md:41 y criterio de plan.md:51.

   Por qué: el `grep` solo exige `Failed to open stream: No such file or directory`; no exige que la ruta sea `.env`. Una advertencia por otro archivo ausente pasaría como válida.

   Corrección: exigir también `file_get_contents(.../.env): Failed to open stream: No such file or directory` y rechazar cualquier otra advertencia.

5. El candado textual no detecta imports agrupados.

   Dónde: `ArranqueNoDesplazaAComposerTest.php:50–55`; garantía declarada en plan.md:115.

   Por qué: no detecta, por ejemplo, `use Composer\Autoload\{ClassLoader as Cargador}; new Cargador($v);`. Los casos conductuales solo ejercitan `Arranque`, por lo que otro test podría reintroducir el defecto y obtener falso verde.

   Corrección: resolver imports con tokenizer/AST, incluyendo `use` agrupados, o añadir explícitamente ese caso al candado.

6. El comando de `Throws` permite falso verde por el test omitido.

   Dónde: plan.md:39, 50; `ThrowsResuelveClasesDelModuloTest.php:19–24, 29–34`.

   Por qué: el primer caso está intencionalmente `skip()` y el comando no usa `--fail-on-skipped`. Si el segundo caso desaparece o deja de descubrirse, Pest todavía podría salir 0.

   Corrección: comprobar en la salida `Tests: 2` y que el segundo caso ejecutó una aserción.

7. La mutación temporal contradice la garantía de no modificar archivos versionados y tiene riesgo de pérdida concurrente.

   Dónde: plan.md:28, 35.

   Por qué: `sed -i` modifica directamente `Arranque.php` y la restauración usa `git checkout HEAD -- $F`. Si el proceso muere con `SIGKILL`, o si otro proceso modifica el archivo entre la comprobación y el `checkout`, pueden quedar cambios o sobrescribirse cambios ajenos.

   Corrección: ejecutar el rojo en una copia/worktree temporal y reservar el checkout restaurador como último recurso.

CRITICA: OBJECIONES
````

PLAN_LISTO
