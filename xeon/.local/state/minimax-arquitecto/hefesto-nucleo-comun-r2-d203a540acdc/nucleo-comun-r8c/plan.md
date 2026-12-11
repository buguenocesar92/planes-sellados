## Datos de cliente: no

# nucleo-comun-r8c: la evidencia de nucleo-comun-r8 se rehace con un rojo que no puede ser vacío y advertencias legibles

## Diagnóstico (léelo primero)

**Crítica de r8c (Codex, 4-dic; agy sin sesión, 4-dic).** Seis objeciones; su veredicto literal va en el anexo.
- **Corregidas:**
  - (1) el paso 0 exige `APP_KEY` en el entorno sin registrar su valor;
  - (2) el último comando exige que fallen los casos 1 y 3 por su nombre;
  - (3) el último comando valida el `exit=` de cada bloque;
  - (4) el último comando rechaza las advertencias de PHP con formato `Warning:`, `Deprecated:`, `Notice:` y `Fatal error:`.
- **Ya respondidas en r8b, sin cambio:**
  - (5) mutación en el sitio: `trap`, comprobación de árbol limpio antes y después, y el script como único proceso en el worktree;
  - (6) `use` agrupado: fuera de alcance, va a `modulos-throws-transversal`.

**Por qué r8c.** nucleo-comun-r8b corrió el 4-dic a las 03:28, y sus 11 primeras verificaciones salieron como se esperaba:
- el rojo dio `2 failed, 1 warning` con Pest corrido, y `Arranque.php` quedó restaurado;
- el verde y la suite pasaron, esta con 143 aserciones;
- throws tuvo 1 aserción y pint pasó;
- todas las advertencias fueron la del `.env` ausente.

Falló solo la última comprobación, por un error del plan: buscaba `Tests:` en todo `verificacion.txt`, y la línea `### VERIFICAR inicio … cmd=` de esa misma comprobación contiene ese texto, así que contó 5 líneas en vez de 4. r8c ancla el patrón a `^ *Tests:` y rehace toda la evidencia desde cero. Nada más cambia.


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
bash $S/verificar.sh nucleo-comun-r8c 1 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -n "${APP_KEY:-}" && test -z "$(git status --short)" && git merge-base --is-ancestor 8c5119a9 HEAD'
bash $S/verificar.sh nucleo-comun-r8c 1 --rojo 'F=tests/Generador/Modulos/Comun/Arranque.php; git diff --quiet HEAD -- $F || { echo "Arranque.php tiene cambios sin commitear: no se muta"; exit 0; }; trap "git checkout HEAD -- $F" EXIT; sed -i -E "s/[$]loader = new ClassLoader(\(\))?;/\$loader = new ClassLoader(base_path(\"vendor\"));/" $F; grep -qF "\$loader = new ClassLoader(base_path(\"vendor\"));" $F || { echo "la mutación no se aplicó: el rojo no vale"; exit 0; }; COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8c-rojo -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r8c 1 'git diff --quiet HEAD -- tests/Generador/Modulos/Comun/Arranque.php'
bash $S/verificar.sh nucleo-comun-r8c 1 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8c-verde -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r8c 1 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8c-suite -- ./vendor/bin/pest tests/Generador/Modulos/Comun/CantidadRangoTest.php tests/Generador/Modulos/Comun/DineroYCantidadTest.php tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php tests/Generador/Modulos/Comun/IdempotenciaTest.php tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php tests/Generador/Modulos/Comun/OutboxTest.php tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php tests/Generador/Modulos/Comun/TenantArquitecturaTest.php tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r8c 1 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8c-throws -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r8c 1 './vendor/bin/pint --test tests/Generador/Modulos/Comun/Arranque.php tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php'
bash $S/verificar.sh nucleo-comun-r8c 1 'sed "s/\x1b\[[0-9;]*m//g" .superpowers/minimax/nucleo-comun-r8c/verificacion.txt | grep -aE "^ *! " > /tmp/nc8c-adv.txt; test -s /tmp/nc8c-adv.txt && ! grep -avqE "file_get_contents\(.*/\.env\): Failed to open stream: No such file or directory" /tmp/nc8c-adv.txt'
bash $S/verificar.sh nucleo-comun-r8c 1 'sed "s/\x1b\[[0-9;]*m//g" .superpowers/minimax/nucleo-comun-r8c/verificacion.txt | grep -aE "^ *Tests:" > /tmp/nc8c-tests.txt; test "$(wc -l < /tmp/nc8c-tests.txt)" = 4 && sed -n 1p /tmp/nc8c-tests.txt | grep -qE "Tests: +2 failed, 1 warning" && sed -n 4p /tmp/nc8c-tests.txt | grep -qE "\([1-9][0-9]* assertions?\)"'
bash $S/verificar.sh nucleo-comun-r8c 1 'sed "s/\x1b\[[0-9;]*m//g" .superpowers/minimax/nucleo-comun-r8c/verificacion.txt > /tmp/nc8c-limpio.txt; grep -aqE "^ *⨯ it tras registrarAutoload, el cargador de vendor sigue siendo el de Composer" /tmp/nc8c-limpio.txt && grep -aqE "^ *⨯ it ningún archivo de tests crea un ClassLoader con vendorDir" /tmp/nc8c-limpio.txt && ! grep -aqE "^### VERIFICAR fin tarea=1 rojo=0 exit=[^0]" /tmp/nc8c-limpio.txt && test "$(grep -acE "^### VERIFICAR fin tarea=1 rojo=1 exit=[1-9]" /tmp/nc8c-limpio.txt)" = 1 && ! grep -aqE "^ *(PHP )?(Warning|Deprecated|Notice|Fatal error):" /tmp/nc8c-limpio.txt'
```

Criterios de aceptación:
- **Paso 0** (primer comando): sale con 0, y `8c5119a9` es ancestro de HEAD.
- **Rojo:** sale distinto de 0 con Pest corrido: fallan los casos 1 y 3, y el 2 pasa (`2 failed`). Si la mutación no se aplica, el comando sale con 0 y `verificar.sh --rojo` lo marca como fallo.
- **Tercer comando:** `Arranque.php` queda como en HEAD después del rojo.
- **Verde:** sale con 0; su línea `Tests:` suma 3 casos, sin `failed`, `skipped` ni `incomplete`. Pest marca como `warnings` los casos que pasan, por el `.env` ausente: es esperado.
- **Suite de comun:** sale con 0, sin `failed` ni `skipped`, con más de 125 aserciones.
- **Throws de r4 y pint:** salen con 0.
- **Advertencias (penúltimo comando):** sale con 0. Hay advertencias, y todas son `file_get_contents(…/.env): Failed to open stream: No such file or directory`.
- **Penúltimo comando:** sale con 0. Hay exactamente 4 líneas `Tests:` (rojo, verde, suite y throws). La del rojo dice `2 failed, 1 warning`, así que Pest corrió y falló por dos casos. La de throws tiene al menos una aserción, así que el caso no saltado corrió.

- **Último comando:** sale con 0, y comprueba cuatro cosas:
  - en el rojo fallaron por su nombre los casos 1 («tras registrarAutoload…») y 3 («ningún archivo de tests…»);
  - todo bloque no rojo cerró con `exit=0`;
  - hay exactamente un bloque rojo, y cerró con `exit` distinto de 0;
  - no hay ninguna línea `Warning:`, `Deprecated:`, `Notice:` ni `Fatal error:` de PHP, con o sin el prefijo `PHP`.

  Todos los patrones van anclados al inicio de línea, para que no coincidan con la línea `### VERIFICAR inicio … cmd=` de la propia comprobación.

## Verificación final

- `bash $S/verificar.sh nucleo-comun-r8c final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-comun-r8c final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh nucleo-comun-r8c final 'test -z "$(git status --short)"'`

## Final remoto (lo corre el arquitecto; el script no)

Va en el PR #212 de `Hefesto-spa/hefesto-scaffold`, con el mismo comando y los mismos jobs obligatorios que nucleo-comun-r8. «Pint + Pest» no puede quedar en `pass` hasta que develop traiga laravel/framework ^13.45, del carril de dev-9c `deps-laravel-13-45`. Develop se trae con `gh pr update-branch 212` o con un merge, nunca con rebase.

## Revisión

Zona sensible por arrastre de #212. Queda PROVISIONAL hasta la confirmación de otra casa.

## Fuera de alcance

- La evidencia de nucleo-comun-r8 (`8c5119a9`, rojo vacío): queda como está, solo se anexa. Este r8b la reemplaza como evidencia válida.
- `tests/Generador/Modulos/Caja/Arranque.php:46` lo corrige nucleo-caja-r5.
- El caso 3 de `ArranqueNoDesplazaAComposerTest.php` no reconoce un `use` agrupado con alias. Lo amplía `modulos-throws-transversal`.

## Anexo: veredicto literal de Codex (4-dic, agy sin sesión, 4-dic)

Archivo `critica-codex.txt`, sha256 `1522bdf5e23e96a14ccb47808f9bb34c2e13c47b5dd2a65370d2a5fe4ced7e49`. Las objeciones están incorporadas arriba, en «Crítica para sellar».

````text
El diagnóstico central es correcto: `tests/Generador/Modulos/Comun/Arranque.php:51` usa `new ClassLoader` sin `vendorDir`. Persisten estas objeciones:

1. APP_KEY no queda garantizada por los comandos.

   - Dónde: `.superpowers/minimax/nucleo-comun-r8c/plan.md:49-52,58-65`.
   - Por qué: la exportación aparece solo como comentario/regla externa. `verificar.sh:167-175` únicamente hereda el entorno; no genera `APP_KEY`. `HistorialDeTransicionesTest.php:27-35` ejercita cifrado y puede fallar sin clave.
   - Corrección: hacer explícito un `export APP_KEY="base64:..."` ejecutable antes de cada corrida, o encapsularlo en el script que ejecuta el plan, verificando que la variable exista sin registrarla.

2. El rojo puede fallar por otra causa y aun así sellarse.

   - Dónde: plan `:67,72`; `verificar.sh:181-184`.
   - Por qué: la comprobación solo exige `Tests: 2 failed, 1 warning`; no verifica que fallen los casos esperados en las líneas 25 y 62 de `ArranqueNoDesplazaAComposerTest.php`.
   - Corrección: exigir también los nombres/localizaciones de ambos fallos y la aserción esperada de cada uno.

3. La comprobación final ignora los códigos de salida de verde, suite, throws y Pint.

   - Dónde: plan `:67-78`.
   - Por qué: si el ejecutor continúa tras un fallo, puede haber cuatro líneas `Tests:` y coincidir el rojo/throws aunque verde o suite hayan terminado con error. Los `exit=` registrados por `verificar.sh` no se validan.
   - Corrección: comprobar los marcadores `VERIFICAR fin`: rojo con salida distinta de cero y cada comando verde con `exit=0`.

4. La auditoría de advertencias no detecta todas las advertencias posibles.

   - Dónde: plan `:66,77`.
   - Por qué: solo analiza líneas que empiezan por `! `. Una advertencia PHP (`PHP Warning:`), de runtime o emitida fuera del formato de Pest queda fuera del filtro y podría coexistir con un resultado aceptado.
   - Corrección: inspeccionar también `PHP Warning:`, `Warning:` y demás formatos de salida, rechazando cualquier advertencia cuyo origen no sea `.env`.

5. La mutación temporal puede perder cambios del usuario.

   - Dónde: plan `:35-41,60`.
   - Por qué: `sed -i` modifica directamente un archivo versionado y el `trap` ejecuta `git checkout HEAD -- $F`. Un `SIGKILL` deja el árbol mutado; además, una modificación concurrente posterior a la comprobación inicial puede ser sobrescrita.
   - Corrección: ejecutar el rojo en un worktree/copia temporal aislada y no restaurar mediante `git checkout` sobre el worktree del usuario.

6. La garantía del caso estático no cubre imports agrupados.

   - Dónde: `ArranqueNoDesplazaAComposerTest.php:44-55`; plan `:33,98`.
   - Por qué: el detector no reconoce `use Composer\Autoload\{ClassLoader as Cargador}; new Cargador($vendorDir)`. Por tanto, la afirmación amplia de que ningún test construye `ClassLoader` con `vendorDir` no queda demostrada.
   - Corrección: ampliar el analizador para imports agrupados o restringir explícitamente el nombre/criterio del test a las formas que realmente inspecciona.

CRITICA: OBJECIONES
````

PLAN_LISTO
