# Insumo: defectos A, B y C del arnés minimax-con-arquitecto-claude (2026-12-01)

Base: `/home/cesar/ai-worktrees/config-claude-arnes/skills/minimax-con-arquitecto-claude/`
(rutas abreviadas `S=scripts/`, `T=tests/`). Solo lectura; no se corrió ningún bats ni se llamó a modelos.

## A) `sellar` reinicia el contador de rondas

### Causa raíz
- `S/claude-arquitecto.sh:707` (dentro de `sellar_plan`, 681-712) hace, en cada sellado:
  `rm -f "$STATE"/revision-*.md "$STATE/ronda.txt" "$WORK"/revision-*.md`
  y en 708-711 borra `plan-version.txt`, `plan-v*.md`, `revisor-*.txt`, `revisado-head.txt`,
  `revisado-version.txt` y `critica-abierta.md`. El comentario de 682-685 dice que es intencional
  («reinicia las rondas»): un plan nuevo = presupuesto nuevo. El defecto es el efecto lateral.
- `leer_ronda` (`S/comun.sh:154-159`) devuelve 0 si no existe `ronda.txt`.
- `hacer_revision` (`S/claude-arquitecto.sh:1065`) hace `ronda=$(( $(leer_ronda) + 1 ))`. Tras un
  re-sellado la primera revisión vuelve a ser la ronda 1 y escribe de nuevo `revision-1.md`
  (`escribir_revision`, 991-998; también 1205-1206), sobre un archivo que `sellar` ya borró.
- `S/minimax-construye.sh:25` usa `ronda="$(leer_ronda)"`. Con 0, la condición de 35
  (`(( ronda > 0 )) && [[ -f revision-$ronda.md ]]`) es falsa y `correcciones` queda vacío.
  El log también se rebautiza: `construccion-$((ronda+1)).log` (línea 87), así que los logs de
  construcción de planes distintos se pisan (`construccion-1.log`).

### Impacto
1. Tope de rondas ineficaz entre sellados: el chequeo de 1068-1074 (`ronda - compuertas > MAX_RONDAS`
   y `compuertas >= MAX_COMPUERTAS`) trabaja con un contador que cada `sellar` pone a cero. Un ciclo
   revisar → CAMBIOS → sellar → construir → revisar puede girar sin fin y nunca llega a salida 3.
2. Se pierde el historial: `revision-N.md` se borra y se reescribe con el mismo nombre. Lo que
   Copilot/Codex dijeron en el ciclo anterior desaparece del estado y de `$WORK`.
3. `contar_compuertas` (1018-1027) y `ultima_ronda_modelo` (1031-1042) leen `revisor-*.txt`, que
   también se borra: el conteo de rechazos mecánicos se reinicia y la revisión siguiente se
   considera «primera» (Opus completo, sin «Revisión anterior»).
4. Las métricas (`registrar_metrica`) vuelven a contar «primera revisión de modelo» para el mismo slug.
5. El constructor arranca sin las correcciones del arquitecto (ver B, causa 1).

### Arreglo mínimo propuesto (conservar numeración, reiniciar solo el presupuesto)
En `sellar_plan`, en lugar de borrar la numeración:
```bash
local prev; prev="$(leer_ronda)"
mkdir -p "$STATE/historial"
# numeración monótona: no se borran revision-N.md, revisor-N.txt ni ronda.txt
printf '%s\n' "$prev" > "$STATE/ronda-sellado.txt"      # ronda en la que se selló este plan
rm -f "$WORK"/revision-*.md                               # la copia del repo se regenera desde STATE
```
- `hacer_revision` (1068): usar `base_sellado="$(cat ronda-sellado.txt 2>/dev/null || echo 0)"` (validado con
  regex como `leer_ronda`) y comparar `ronda - base_sellado - compuertas_desde_sellado > MAX_RONDAS`;
  `contar_compuertas` debe contar solo `revisor-k.txt` con `k > base_sellado`.
- `ultima_ronda_modelo` puede seguir mirando hacia atrás sin cruzar el sellado (devuelve vacío
  si `k <= base_sellado`) para que la primera revisión del plan nuevo sea completa pero SIN perder
  el archivo anterior.
- `minimax-construye.sh:35-41`: si `ronda > 0` y la última revisión es de antes del sellado y dice
  CAMBIOS, seguir pasándola como «hallazgos pendientes del ciclo anterior». Cuidado con 36-39: una
  última revisión APROBADA anterior al sellado no debe cortar la construcción (hoy lo cortaría);
  comparar `ronda > base_sellado`.
- Alternativa más simple si se prefiere borrar: mover (`mv`) `revision-*.md`/`revisor-*.txt` a
  `$STATE/historial/sellado-$(date +%s)/` y guardar el offset igual. El offset es lo que hace falta;
  lo demás es archivo.
- Ojo: `hacer_replan` (915-960) no llama a `sellar_plan` y ya conserva rondas; no cambiar.

### Test bats propuesto
Archivo: `T/claude-arquitecto.bats` (usa el mock `claude`, `MOCK_SALIDA`, `estado`, `entrega_verde`,
`con_trabajo`; ver el test de 494-528 como modelo).
```bash
@test "re-sellar conserva la numeración de rondas y las revisiones previas" {
  export ARQ_COMPUERTA_ENTREGA=1
  run bash "$SCRIPT" planificar demo "x"
  entrega_verde
  export MOCK_SALIDA=$'1. a.php:1 mal\nVEREDICTO: CAMBIOS'
  run bash "$SCRIPT" revisar demo
  [ "$status" -eq 2 ]
  s="$(estado)"; [ "$(cat "$s/ronda.txt")" = 1 ]
  cp "$s/revision-1.md" "$BATS_TEST_TMPDIR/rev1.antes"
  printf '## Diagnóstico\nx\n%s## Tarea 1\nhacer\nPLAN_LISTO\n' "$SECCION" > "$WORK/plan.md"
  run bash "$SCRIPT" sellar demo
  [ "$status" -eq 0 ]
  [ "$(cat "$s/ronda.txt")" = 1 ]                       # hoy: el archivo no existe (0)
  cmp -s "$s/revision-1.md" "$BATS_TEST_TMPDIR/rev1.antes"
  run bash "$SCRIPT" revisar demo
  [ "$(cat "$s/ronda.txt")" = 2 ]                       # hoy: 1 (pisa revision-1.md)
  [ -f "$s/revision-1.md" ] && [ -f "$s/revision-2.md" ]
}
```
Más: en `T/minimax-construye.bats` (patrón de 103-110) un test que selle tras una revisión CAMBIOS y exija
que `args | grep -q revision-1.md` (hoy falla).

## B) El constructor no recibe la revisión de Copilot

### Hallazgos (qué se descartó y qué sí pasa)
- Copilot NO se trata distinto: `consultar` (`S/proveedores.sh:972-1000`) escribe la respuesta en
  `$STATE/respuesta.tmp` (línea 988) igual que cualquier proveedor; `hacer_revision` la persiste con
  `escribir_revision "$ronda" "$salida"` (`S/claude-arquitecto.sh:1203-1204`), que escribe
  `$STATE/revision-N.md` y copia a `$WORK/revision-N.md` (996-997). No hay filtro por proveedor ni nombre
  de archivo distinto. El prompt del constructor (`S/minimax-construye.sh:35-41`) solo da la RUTA
  `$WORK/revision-$ronda.md`; no inserta el contenido, MiniMax debe leerla.
- Por tanto la revisión de Copilot solo se pierde en estos casos (la primera es la dominante):
  1. Re-sellado (defecto A): `sellar_plan` (707) borra `revision-*.md` de STATE y WORK y `ronda.txt`;
     `minimax-construye.sh:35` ve ronda 0 y no menciona ninguna revisión. Flujo típico: revisa Copilot →
     CAMBIOS → la sesión re-sella el plan «corregido» → construye sin ver el texto de Copilot.
  2. La «última» revisión no es la del modelo: `construye.sh:25,35` solo mira `revision-$ronda.md`
     (la mayor). Si la última ronda fue un rechazo mecánico (`revisor-N.txt = compuertas`, 1127-1128),
     el constructor recibe solo ese texto y no los hallazgos de Copilot de la ronda anterior
     (`ultima_ronda_modelo`, 1031, existe pero construye.sh no la usa).
  3. Copilot sin línea `VEREDICTO:` → `die` en 1262 después de escribir la revisión; salida 1, no 2,
     y el flujo «salida 2 → volver a construir» no se dispara (la revisión sí queda en disco).
  4. La respuesta de Copilot es el «final del modelo» (`copilot_lectura`, 733-755): si el worker
     devuelve solo el último mensaje, un resumen sin la lista numerada llega vacío de contenido.
     No verificable acá (no se leyó `/usr/local/bin/copilot-worker`).
- Para reproducir la causa 1 basta el test de A. Para la 2, un test en `T/minimax-construye.bats`.

### Arreglo propuesto
- Tras corregir A, en `minimax-construye.sh` armar `correcciones` con la última revisión de MODELO
  (no solo la última): reutilizar la lógica de `ultima_ronda_modelo` (moverla a `comun.sh`) y
  adjuntar ambas rutas (la mecánica y la de modelo) cuando difieran. Copiarlas a `$WORK` como ya se hace.
- Opcional: incluir en el prompt el texto de la revisión entre marcas `<revision>…</revision>` (dato, no
  instrucción) para que no dependa de que MiniMax abra el archivo.

### Test bats propuesto
`T/minimax-construye.bats` (usa el mock `claude-switch`, `estado`, `args`, `nuevo_repo`):
```bash
@test "tras un rechazo mecánico el constructor sigue recibiendo la revisión de modelo previa" {
  s="$(estado)"
  printf '1. falta test\nVEREDICTO: CAMBIOS\n' > "$s/revision-1.md"; echo copilot > "$s/revisor-1.txt"
  printf '1. falta verificacion\nVEREDICTO: CAMBIOS\n' > "$s/revision-2.md"; echo compuertas > "$s/revisor-2.txt"
  echo 2 > "$s/ronda.txt"
  run bash "$SCRIPT" demo
  [ "$status" -eq 0 ]
  args | grep -q "$WORK/revision-2.md"
  args | grep -q "$WORK/revision-1.md"      # hoy falla: solo se menciona la 2
}

@test "re-sellar tras CAMBIOS no deja al constructor sin la revisión" {
  s="$(estado)"
  printf '1. falta test\nVEREDICTO: CAMBIOS\n' > "$s/revision-1.md"; echo copilot > "$s/revisor-1.txt"; echo 1 > "$s/ronda.txt"
  run bash "$ARQ" sellar demo
  run bash "$SCRIPT" demo
  args | grep -q 'revision-1.md'            # hoy falla
}
```

## C) El filtro de PII de Copilot omite archivos enteros

### Causa raíz (todo en `S/proveedores.sh`)
1. Lista blanca `_copilot_permitido` (531-546): rutas con `*/seeders/*|*/seeds/*|*/seed/*|*/fixtures/*|
   */factories/*|*/database/data/*` devuelven 1 (línea 538). Un test en `tests/fixtures/` o
   `database/factories/` queda fuera entero por la ruta, sin mirar el contenido (cubierto por el test
   `T/copilot-contexto.bats:222` «seeders, fixtures, factories… quedan fuera»). Tampoco hay regla para
   extensiones como `.json`, `.sql`, `.csv`, `.txt`, `.blade.php` sí (acaba en `.php`).
2. Detección de PII por archivo completo: `_copilot_tiene_pii` (580-582) = `grep -aqiE` de
   `_COPILOT_RE_RUT` (553), `_COPILOT_RE_RUT_CLAVE` (559) y `_COPILOT_RE_EMAIL` (554). En
   `copilot_context` (675-677) basta UNA coincidencia para `OMITIDO contiene-pii` y no copiar el archivo.
   Los tests casi siempre traen un RUT o un correo de ejemplo (`test@example.cl`), de modo que los archivos
   de test son los más omitidos. El correo es especialmente agresivo: cualquier `@dominio.tld`
   (también `@param` + `.php`? no; sí `usuario@ejemplo.cl`, decoradores `@Component.ts`-style no, pero
   `foo@bar.baz` en código sí).
3. Mismo criterio en el diff: `_copilot_filtrar_diff` (588-627), líneas 619-621: si la sección del
   diff de un archivo permitido contiene PII se reemplaza ENTERA por
   `# Copilot: contenido omitido (contiene-pii): <ruta>` (621). Un test modificado con un RUT en cualquier
   línea de contexto desaparece del diff.
4. Cómo llega al revisor: el manifiesto (`copilot-manifiesto.tsv`, OMITIDO líneas 650-676, 701-702)
   viaja en `.architect-state/`, pero el prompt (`copilot_lectura`, 751) dice «lo omitido está listado en
   .architect-state/copilot-manifiesto.tsv (no lo pidas ni lo busques)», y `archivos.txt` /
   `cambiados.txt` (698-703 vía `_copilot_redactar`) SÍ listan el test. Resultado: aparece en
   `cambiados.txt`, pero su contenido no está en `copilot-context` y no hay aviso en el lugar donde el
   revisor mira (el diff trae un comentario de una línea; el código rastreado no trae nada). Copilot
   concluye «el test no existe» o «la tarea no tiene tests».
   El orden también influye: el nombre con PII (`nombre-con-pii`, 653-655) se omite sin dejar rastro en el
   contexto del código.

### Arreglo propuesto
a) Redactar líneas, no archivos, para el código permitido: en `copilot_context` reemplazar el bloque de
   675-677 por una copia redactada:
```bash
_copilot_redactar < "$REPO/$ruta" > "$contexto/$ruta"   # tras mkdir -p
printf 'ENVIADO\t%s\t%s\n' "$bytes" "$(_copilot_q "$ruta")" >> "$manifiesto"
# si cambió algo: contar y anotar
if ! cmp -s "$REPO/$ruta" "$contexto/$ruta"; then
  printf 'REDACTADO\tlineas\t%s\n' "$(_copilot_q "$ruta")" >> "$manifiesto"; fi
```
   `_copilot_redactar` (565-569) ya produce `[RUT]` y `[EMAIL]`; el riesgo de fuga queda igual o menor
   que el actual (la detección y la redacción usan la misma definición única, 549-560). Mantener el
   «falla cerrado» solo para NUL/no-texto/tope de tamaño.
b) Diff: en 620-621 aplicar `_copilot_redactar` a la sección en vez de sustituirla (quitar la rama
   `elif _copilot_tiene_pii`). Para los archivos de datos puros (`*.json`, `*.csv`, `*.sql`) se mantiene
   la omisión por lista blanca.
c) Cuando un archivo SÍ se omite (lista blanca, tamaño, no-texto, nombre con PII, no-regular),
   dejar un marcador DENTRO del contexto para que no se juzgue inexistente: crear
   `$contexto/<ruta>` NO (rompería el nombre con PII); en cambio anexar a
   `.architect-state/omitidos.txt` las líneas `archivo omitido por privacidad: <ruta redactada>` y
   referenciarlo en el prompt (751) en lugar de «no lo pidas ni lo busques»: «Los archivos omitidos
   existen; NO los juzgues ausentes: figuran en `.architect-state/omitidos.txt` como "archivo omitido
   por privacidad: <ruta>"». En el diff, cambiar la línea 621/618 a
   `# archivo omitido por privacidad: <ruta> (contiene-pii)`, y actualizar los `sed` de 701-702
   (que parsean ese texto) y el test `t5.1` (`T/copilot-contexto.bats:288-297`) que busca la línea
   antigua.
d) Las rutas con `tests/fixtures/` se pueden permitir con redacción de líneas (a): son las que más
   necesita ver el revisor. Si se prefiere conservar la exclusión, el aviso de (c) basta.

### Tests bats propuestos
Archivo: `T/copilot-contexto.bats` (carga `copilot_context` con el repo temporal de `setup`, 14-61; el
manifiesto es `$STATE/copilot-manifiesto.tsv`, el contexto `$CTX`).
```bash
@test "pii: un test con RUT se envía con la línea redactada, no se omite" {
  printf '<?php test("busca", function () {\n  $rut = "12.345.678-5";\n  expect(1)->toBe(1);\n});\n' > "$REPO/tests/RutTest.php"
  git -C "$REPO" add tests/RutTest.php
  copilot_context >/dev/null
  [ -f "$CTX/tests/RutTest.php" ]                       # hoy: no existe (OMITIDO contiene-pii)
  run -1 grep -F '12.345.678-5' "$CTX/tests/RutTest.php"
  grep -qF 'expect(1)->toBe(1);' "$CTX/tests/RutTest.php"
  grep -qF '[RUT]' "$CTX/tests/RutTest.php"
}

@test "omitido: lo omitido se anuncia como 'archivo omitido por privacidad' en el estado y en el diff" {
  echo '<?php return [];' > "$REPO/tests/fixtures_caso.php"; mkdir -p "$REPO/tests/fixtures"
  echo '<?php return [];' > "$REPO/tests/fixtures/caso.php"; git -C "$REPO" add tests
  copilot_context >/dev/null
  grep -qF 'archivo omitido por privacidad: tests/fixtures/caso.php' "$CTX/.architect-state/omitidos.txt"
}

@test "diff: la sección de un archivo con RUT va redactada, no sustituida entera" {
  echo '<?php // base' > "$REPO/app/A.php"; git -C "$REPO" add app/A.php; git -C "$REPO" commit -qm a
  echo '$x = "14.141.414-1"; // ana@ejemplo.cl' >> "$REPO/app/A.php"
  git -C "$REPO" diff --no-ext-diff > "$STATE/diff.patch"
  copilot_context >/dev/null
  run -1 grep -rE '14\.141\.414-1|ana@ejemplo\.cl' "$CTX"
  grep -q '^diff --git a/app/A.php b/app/A.php$' "$CTX/.architect-state/diff.patch"
}
```
Los tests existentes que fijan el comportamiento actual y habrá que invertir: `T/copilot-contexto.bats:210`
(«código con RUT o correo no se envía»), `:288` (t5.1), y la rama equivalente de `:322` (t5.3).

## Notas
- Zona sensible: tocar `S/proveedores.sh` (redacción hacia un tercero, Ley 21.719) exige revisión humana
  cruzada; el arreglo (a) mantiene la misma definición de PII, pero cambia de «omitir» a «redactar».
- No se ejecutó ningún bats: las citas son de lectura. Antes de implementar, correr una vez
  `bats tests/copilot-contexto.bats` y `tests/minimax-construye.bats` para fijar la línea base.
