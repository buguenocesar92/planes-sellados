# Plan (ronda 3): «publicación git Hefesto/Muni»: cerrar la revisión 2

## Diagnóstico

**Lo que ya está bien y no se toca** (`revision-2.md:3`):
- El código: `publicar-ramas/lib.sh:23-30` (regex del plan), `lib.sh:121-131` (`limpiar_remoto`), `empujar.sh:48-51` y `commitear.sh:356,373,378`.
- Los 55 tests: `$E:146-206` muestra `plan=1..55 ok=55 not_ok=0`, con shellcheck limpio.
- El punto 9: `$E:125-144`.

**Lo que falla y por qué** (leído del disco):

1. **`ev.bash` no existe.** Al leer `$D/ev.bash` responde "File does not exist". Por eso las secciones T7 (`$E:98-123`) y T8/T9 (`$D/verificacion.txt:82-111`) no tienen `--- comando:` ni `rc=`.
2. **Evidencia incompleta en `$E`.** Las secciones T2, T4 y T5 solo están en `$D/verificacion.txt:113+`. T10 y T11 no existen en ningún archivo.
3. **[REPETIDO] `$D/empuje.tsv:42-45` sigue teniendo la URL** `'github.com:<dueño>/infra-contabo.git'`.
   - MiniMax creó `empuje-limpio.tsv` en lugar de editar el original. Lo dice literalmente `$D/verificacion.txt:82-83`: "sin tocar el original".
   - Causa: la instrucción no decía explícitamente "en su sitio", y el `sed` venía con comillas anidadas dentro de `ev "…"`.
   - Solución: un heredoc sin escapes (`evf`), la orden explícita de modificar en su sitio y la comprobación de que las columnas 1-6 quedan intactas.
4. **`$D/empuje-limpio.tsv:47-53` tiene 7 filas `PUBLICADO` que no están en `empuje.tsv`.**
   - 6 de ellas son `RECHAZADO` por el pin en `empuje.tsv:1,37,42-45`.
   - La séptima es `personal/recordatorios-mvp`, que no está en la lista del inventario (`$D/verificacion.txt:44`).
   - No consta su procedencia.
5. **`$D/bloqueos.md:9-11` atribuye `6e1db00` a "otra sesión".** En realidad `verif-commits.tsv:57` lo muestra como publicado por la fase 3 de esta tarea (`commitear.sh`).
6. **[REPETIDO] La Tarea 10 (marcadores) no se hizo.** No existe `$D/marcadores-soltados.txt` y `bloqueos.md` no tiene el apartado.
   - Causa probable: eran pasos manuales con bucles interactivos.
   - Solución: un script único y autocontenido, que se lanza con un solo `ev`.
7. **[REPETIDO] La Tarea 11 (informes) no se hizo.** Mismo motivo: un bloque largo pegado a mano. Solución: un script con comprobación previa de entradas y con la limpieza final incluida.
8. **La puerta de la T7 no se registró como pide el plan.** Sin `ev`, y la línea `puerta fase 1: …` quedó en `bloqueos.md:2-4` en vez de en `$E`.

**Datos que se usan como referencia:**
- `empuje.tsv` tiene 46 filas: 39 `PUBLICADO`, 6 `RECHAZADO` y 1 `OMITIR_SESION`.
- `sesion:72-74,98-110`: `soltar` sin `--forzar` solo borra el marcador si `quien=` coincide.
- `lib.sh:17` fija `CLAUDE_SESSION_WHO=minimax-publicacion-20261026`.
- `verificar.sh:33-34` solo mira las filas `PUBLICADO` y lee la columna 4 como SHA. Por eso limpiar la columna 7 no altera la verificación.

**Variables:**
- `E=/home/cesar/Dev/scripts/.superpowers/minimax/publicaracion-git-hefesto-muni/verificacion.txt`
- `D=/home/cesar/Dev/scripts/.superpowers/minimax/publicacion-git-hefesto-muni`
- `P=/home/cesar/Dev/scripts/publicar-ramas`

**Reglas duras:**
- No se ejecuta `inventario.sh`, `empujar.sh` ni `commitear.sh` contra repos reales.
- Contra GitHub solo se permite `verificar.sh`, que hace `ls-remote`.
- No se modifica ningún test.
- Si una salida no coincide con la esperada: pega la salida (ya queda en `$E` por `ev`), anota el bloqueo en `$D/bloqueos.md` y **detente**.
- Todas las secciones de esta ronda se titulan exactamente `Ronda 3 - Tarea N: <título>`.

---

## Tarea 1: Crear `ev.bash` (con `evf`) y comprobarlo

**Archivo a crear:** `$D/ev.bash`.

**Paso 1.** Ejecuta tal cual:

```bash
cat > /home/cesar/Dev/scripts/.superpowers/minimax/publicacion-git-hefesto-muni/ev.bash <<'EOF'
# ev.bash: registra cada comando de verificacion con su salida literal y su rc en los dos verificacion.txt.
export E=/home/cesar/Dev/scripts/.superpowers/minimax/publicaracion-git-hefesto-muni/verificacion.txt
export D=/home/cesar/Dev/scripts/.superpowers/minimax/publicacion-git-hefesto-muni
export P=/home/cesar/Dev/scripts/publicar-ramas
ev() {
  local out rc
  out="$(cd /home/cesar/Dev/scripts && bash -c "$1" 2>&1)"; rc=$?
  printf -- '--- comando: %s\n%s\nrc=%s\n' "$1" "$out" "$rc" | tee -a "$E" "$D/verificacion.txt"
}
seccion() { printf '\n=== %s (%s) ===\n' "$1" "$(date -u +%FT%TZ)" | tee -a "$E" "$D/verificacion.txt"; }
# evf: igual que ev, pero lee el comando de stdin. Usar SIEMPRE con heredoc <<'CMD' (comillas = sin escapes).
evf() { local c; c="$(cat)"; ev "$c"; }
EOF
```

**Paso 2.** Desde aquí, en **cada** shell nueva lo primero es:

```bash
cd /home/cesar/Dev/scripts && source /home/cesar/Dev/scripts/.superpowers/minimax/publicacion-git-hefesto-muni/ev.bash
```

**Paso 3. Verificación:**

```bash
seccion "Ronda 3 - Tarea 1: ev.bash"
evf <<'CMD'
test -f "$D/ev.bash" && bash -n "$D/ev.bash" && grep -cE '^(ev|seccion|evf)\(\)' "$D/ev.bash"
CMD
```

**Salida esperada:** `3` y `rc=0`.

**Criterios de aceptación:**
- `$D/ev.bash` existe.
- `$E` contiene `--- comando: test -f` seguido de `3` y `rc=0`.

**Regla de uso:** en las tareas siguientes, todo comando de verificación se ejecuta con `evf <<'CMD' … CMD`, copiando el contenido **literal** entre las dos líneas. No se añaden barras invertidas.

---

## Tarea 2: `lib.sh` (CUMPLIDA: solo se vuelve a registrar la evidencia en `$E`)

No modifiques ningún archivo de `publicar-ramas/`.

```bash
seccion "Ronda 3 - Tarea 2: lib.sh"
evf <<'CMD'
bats --tap publicar-ramas/tests/lib.bats
CMD
evf <<'CMD'
grep -c github-graneros publicar-ramas/lib.sh || true
CMD
evf <<'CMD'
sed -n '/^dueno_de_url() {/,/^}/p' publicar-ramas/lib.sh | wc -l
CMD
evf <<'CMD'
shellcheck -x publicar-ramas/lib.sh publicar-ramas/tests/ayudante.bash
CMD
evf <<'CMD'
grep -c 'lib.sh IDENTICO' "$E" || true
CMD
evf <<'CMD'
grep -n 'rojo\|not ok 1[1345] ' "$D/verificacion.txt" | head -20
CMD
```

**Salida esperada:**
- `1..11` y 11 líneas `ok`, sin `not ok`, con `rc=0`.
- `0`, luego `8`, luego shellcheck vacío con `rc=0`, luego `0`.
- El último comando cita las fases rojas de la ronda 2. No se reproducen porque haría falta revertir código.

**Criterios de aceptación** (los originales): 11 tests en verde; regex del plan; `lib.sh IDENTICO` = 0; apartado del alias en `bloqueos.md` (ya está en `bloqueos.md:19-60`).

---

## Tarea 3: `inventario.sh` (CUMPLIDA: solo evidencia)

```bash
seccion "Ronda 3 - Tarea 3: inventario.sh"
evf <<'CMD'
chmod +x publicar-ramas/*.sh && ls -l publicar-ramas/*.sh
CMD
evf <<'CMD'
bats --tap publicar-ramas/tests/inventario.bats
CMD
evf <<'CMD'
grep -nE 'push|commit|--prune|--force' publicar-ramas/inventario.sh | wc -l
CMD
```

**Salida esperada:** los 5 `.sh` con `x`; `1..12` sin `not ok` y con `rc=0`; `0`.

**Criterios de aceptación:** 12 tests en verde y el grep da `0`.

---

## Tarea 4: `empujar.sh` (CUMPLIDA: solo evidencia)

```bash
seccion "Ronda 3 - Tarea 4: empujar.sh"
evf <<'CMD'
bats --tap publicar-ramas/tests/empujar.bats
CMD
evf <<'CMD'
grep -nE -- '--force|push -f|\+refs|\+\$|--no-verify|--prune|--delete' publicar-ramas/empujar.sh | wc -l
CMD
evf <<'CMD'
sed -n '/^detalle_push() {/,/^}/p' publicar-ramas/empujar.sh
CMD
```

**Salida esperada:**
- `1..13` sin `not ok` y con `rc=0`.
- `0`.
- `detalle_push` contiene `limpiar_remoto "$1" < "$2" | tr '\t\n' '  ' | tail -c 200`.

**Criterios de aceptación:** 13 tests en verde y `limpiar_remoto` va antes de `tail -c 200`.

---

## Tarea 5: `commitear.sh` (CUMPLIDA: solo evidencia)

```bash
seccion "Ronda 3 - Tarea 5: commitear.sh"
evf <<'CMD'
bats --tap publicar-ramas/tests/commitear.bats
CMD
evf <<'CMD'
grep -c limpiar_remoto publicar-ramas/commitear.sh
CMD
evf <<'CMD'
grep -cF '$rel-secretos' publicar-ramas/commitear.sh || true
CMD
evf <<'CMD'
grep -nE 'add -A|add \.|--force|--no-verify|checkout --|restore' publicar-ramas/commitear.sh | wc -l
CMD
```

**Salida esperada:** `1..15` sin `not ok` y con `rc=0`; `2`; `0`; `0`.

**Criterios de aceptación:** 15 tests en verde, `RECHAZADO` sin origin e informe nombrado con `basename`.

---

## Tarea 6: Puerta de calidad (CUMPLIDA en `$E:146-234`: se vuelve a registrar con `ev`)

```bash
seccion "Ronda 3 - Tarea 6: puerta de calidad"
evf <<'CMD'
chmod +x publicar-ramas/*.sh; bats --tap publicar-ramas/tests/ > /tmp/pr-bats.out 2>&1; echo "bats_rc=$?"; awk 'NR==1{p=$0} /^ok /{o++} /^not ok/{n++} END{printf "plan=%s ok=%d not_ok=%d\n", p, o, n}' /tmp/pr-bats.out
CMD
evf <<'CMD'
shellcheck -x publicar-ramas/*.sh publicar-ramas/lib.sh publicar-ramas/tests/ayudante.bash
CMD
evf <<'CMD'
grep -rn -- '--forzar' publicar-ramas/ | wc -l
CMD
evf <<'CMD'
git -C /home/cesar/Dev/scripts status --porcelain publicar-ramas
CMD
```

**Salida esperada:** `bats_rc=0` y `plan=1..55 ok=55 not_ok=0`; shellcheck vacío con `rc=0`; `0`; `?? publicar-ramas/`.

**Criterios de aceptación:** 55 tests en verde, shellcheck limpio y nada commiteado.

---

## Tarea 7: Puerta de la fase 1 registrada con `ev` (revisión, ítem 8)

No regeneres `inventario.tsv`. Ejecuta los 5 bloques en este orden:

```bash
seccion "Ronda 3 - Tarea 7: puerta fase 1"
evf <<'CMD'
cd "$D" && for f in inv-lote-*.err; do [ -e "$f" ] && printf "%s lineas=%s\n" "$f" "$(wc -l < "$f")"; done; true
CMD
evf <<'CMD'
cd "$D" && awk -F'\t' '$9=="PUBLICAR"||$9=="PUBLICAR_COMO_FEATURE"{n++; c+=$7; if(!($1 in r)){r[$1]=1; nr++}} $9=="PUBLICAR_RESPALDO"{p++} $9=="OMITIR_EQUIVALENTE"{o++} END{printf "ramas=%d repos=%d commits_nuevos=%d respaldo=%d equivalentes=%d\n", n, nr, c, p, o}' inventario.tsv
CMD
evf <<'CMD'
cd "$D" && cut -f9 inventario.tsv | sort | uniq -c
CMD
evf <<'CMD'
cd "$D" && awk -F'\t' 'NF!=10' inventario.tsv | wc -l
CMD
evf <<'CMD'
cd "$D" && comm -23 <(sed "s#^/home/cesar/Dev/##" repos-unicos.txt | sort -u) <(cut -f1 inventario.tsv | sort -u) | wc -l
CMD
```

**Salida esperada:**
- 10 líneas `inv-lote-0N.err lineas=0`.
- `ramas=30 repos=16 commits_nuevos=70 respaldo=16 equivalentes=21`.
- El recuento por decisión.
- `0` y `0`.

**Paso final.** Solo si el `awk` imprimió exactamente `ramas=30 repos=16 commits_nuevos=70 respaldo=16 equivalentes=21`:

```bash
printf '%s\n' 'puerta fase 1: dentro de los topes (ramas 30/65, repos 16/23, respaldo 16/18)' | tee -a "$E" "$D/verificacion.txt"
```

Si imprimió otros valores, no escribas esa línea. Anota los valores reales en `bloqueos.md` con el título `## Puerta fase 1: valores distintos en la ronda 3` y detente.

**Verificación:**

```bash
evf <<'CMD'
grep -c '^puerta fase 1: dentro de los topes (ramas 30/65, repos 16/23, respaldo 16/18)$' "$E"
CMD
```

Tiene que dar `1` o más.

**Criterios de aceptación** (los originales): formato `ramas= repos= commits_nuevos= respaldo= equivalentes=`; `NF!=10` = 0; `comm` = 0; se informa sobre `inv-lote-*.err`. Además, la línea de la puerta está en `$E`.

---

## Tarea 8: [REPETIDO] Limpiar `empuje.tsv` EN SU SITIO y verificarlo contra GitHub

**Instrucción nueva y explícita:**
- Esta tarea **MODIFICA `$D/empuje.tsv` en su sitio**, y es lo que se pide. Está prohibido crear otro `empuje-*.tsv`.
- **No borres** `empuje-limpio.tsv`: lo usan las Tareas 9 y 13 como evidencia.
- Solo cambia la columna 7. Las columnas 1-6 tienen que quedar idénticas, y el paso 3 lo comprueba.

**Paso 1. Huella de las columnas 1-6 antes de tocar nada:**

```bash
seccion "Ronda 3 - Tarea 8: empuje.tsv en su sitio"
evf <<'CMD'
cut -f1-6 "$D/empuje.tsv" | sha256sum | tee /tmp/empuje-c1-6.antes; wc -l < "$D/empuje.tsv"
CMD
```

Esperado: un hash seguido de `  -`, y `46`.

**Paso 2. Limpieza en su sitio.** Es la misma expresión que usa `lib.sh:130`:

```bash
evf <<'CMD'
sed -i -E "s#(https?://|ssh://|git@)[^[:space:]']+#<origin>#g; s#github\.com[:/][^[:space:]']+#<origin>#g" "$D/empuje.tsv"
CMD
```

Esperado: salida vacía y `rc=0`.

**Paso 3. Comprobaciones:**

```bash
evf <<'CMD'
awk '/github\.com|https?:\/\/|git@/{n++} END{print n+0}' "$D/empuje.tsv"
CMD
evf <<'CMD'
[ "$(cut -f1-6 "$D/empuje.tsv" | sha256sum)" = "$(cat /tmp/empuje-c1-6.antes)" ] && echo COLUMNAS_1_6_INTACTAS; wc -l < "$D/empuje.tsv"
CMD
evf <<'CMD'
awk -F'\t' 'NF!=7' "$D/empuje.tsv" | wc -l
CMD
evf <<'CMD'
ls "$D"/empuje*.tsv
CMD
```

**Esperado:**
- `0`.
- `COLUMNAS_1_6_INTACTAS` y `46`.
- `0`.
- Exactamente dos rutas: `…/empuje-limpio.tsv` y `…/empuje.tsv`.

**Paso 4. `verificar.sh` sobre `empuje.tsv`** (nunca sobre la copia):

```bash
evf <<'CMD'
: > "$D/verif-empuje.tsv"; "$P/verificar.sh" --tsv "$D/empuje.tsv" --salida "$D/verif-empuje.tsv"; echo "rc=$?"
CMD
evf <<'CMD'
awk -F'\t' '$5=="FALLA"{n++} $5=="OK"{o++} END{print "falla=" n+0, "ok=" o+0}' "$D/verif-empuje.tsv"
CMD
evf <<'CMD'
grep -cP '\t(main|master|develop)\t' <(cut -f3 "$D/empuje.tsv") || true
CMD
evf <<'CMD'
awk -F'\t' '$3 ~ /^(main|master|develop)$/{n++} END{print n+0}' "$D/empuje.tsv"
CMD
evf <<'CMD'
cut -f6 "$D/empuje.tsv" | sort | uniq -c
CMD
```

**Esperado:**
- `rc=0`.
- `falla=0 ok=39`.
- `0` y `0`.
- `1 OMITIR_SESION`, `39 PUBLICADO` y `6 RECHAZADO`.

Ahora la `FALLA` de infra-contabo desaparece, porque en `empuje.tsv` esa rama es `RECHAZADO` y `verificar.sh:34` la salta.

**Paso 5.**

```bash
printf '%s\n' 'Tarea 7 original: el dry-run previo (paso 1) y emp-lote-NN.tsv no se generaron en la ronda 1 y no se pueden reconstruir después del push.' | tee -a "$E" "$D/verificacion.txt"
```

Los `RECHAZADO` y `OMITIR_SESION` **no se reintentan**.

**Criterios de aceptación** (los originales):
- Cada fila `PUBLICADO` de `empuje.tsv` tiene `OK` en `verif-empuje.tsv` (39 de 39).
- Ningún destino es troncal.
- `empuje.tsv` ya no contiene URLs (`awk` = 0).
- Columnas 1-6 intactas.

---

## Tarea 9: Procedencia de las 7 filas `PUBLICADO` fuera de `empuje.tsv` (revisión, ítem 4)

Es de solo lectura sobre los repos. No publica, no revierte y no hace fetch.

**Paso 1. Crea el script:**

```bash
cat > "$D/t09-filas-extra.sh" <<'SCRIPT'
#!/usr/bin/env bash
# t09-filas-extra.sh: SOLO LECTURA de repos. Documenta en bloqueos.md las filas PUBLICADO de empuje-limpio.tsv ausentes de empuje.tsv.
D=/home/cesar/Dev/scripts/.superpowers/minimax/publicacion-git-hefesto-muni
B="$D/bloqueos.md"
if grep -qxF '## Filas PUBLICADO fuera de empuje.tsv' "$B"; then echo "apartado ya existe"; exit 0; fi
X="$(mktemp)"
awk -F'\t' 'NR==FNR { k[$1 "\t" $2 "\t" $6] = 1; next } $6 == "PUBLICADO" && !(($1 "\t" $2 "\t" $6) in k)' "$D/empuje.tsv" "$D/empuje-limpio.tsv" > "$X"
n="$(wc -l < "$X")"
{
  echo
  echo "## Filas PUBLICADO fuera de empuje.tsv"
  echo "Origen: $n filas PUBLICADO de empuje-limpio.tsv (copia creada por MiniMax en la ronda 2, Tarea 8) que no están en empuje.tsv (salida de empujar.sh de la ronda 1). verif-empuje.tsv de la ronda 2 encontró esos SHA en GitHub: los push ocurrieron."
  while IFS=$'\t' read -r rel rama dst sha _ov _est _det; do
    repo="/home/cesar/Dev/$rel"
    inv="$(awk -F'\t' -v r="$rel" -v b="$rama" '$1 == r && $2 == b { print $9; f = 1 } END { if (!f) print "SIN_FILA" }' "$D/inventario.tsv")"
    ref="$(git -C "$repo" reflog show --date=iso --format='%gd %gs' "refs/remotes/origin/$dst" 2>/dev/null </dev/null | head -n 1)"
    archivos="$(grep -lF -- "$rama" "$D"/*.tsv "$D"/*.txt 2>/dev/null | sed "s#^$D/##" | tr '\n' ' ')"
    pin="$(git -C "$repo" log -1 --format='%h %ci' "$sha" -- .githooks/strix-guard.sha256 2>/dev/null </dev/null)"
    echo "- $rel $rama (sha ${sha:0:12}): inventario=$inv; reflog_push=${ref:-sin reflog}; archivos_que_la_mencionan=${archivos:-ninguno}; ultimo_commit_del_pin_en_la_rama=${pin:-ninguno}"
    case "$inv" in
      PUBLICAR|PUBLICAR_COMO_FEATURE|PUBLICAR_RESPALDO) ;;
      *) echo "  PUSH FUERA DE INVENTARIO (inventario=$inv): se escala a César." ;;
    esac
  done < "$X"
  echo "Autorización: no consta en ningún archivo de \$D; se escala a César."
  echo "Gate V2 del pin: en empuje.tsv estas ramas figuran RECHAZADO por el pin (o no figuran); cómo se sorteó después no consta en la evidencia: ver reflog_push y ultimo_commit_del_pin_en_la_rama."
  echo "No se vuelve a publicar nada ni se revierte ningún push."
} | tee -a "$B"
rm -f "$X"
SCRIPT
```

**Paso 2. Ejecuta y registra:**

```bash
seccion "Ronda 3 - Tarea 9: filas PUBLICADO fuera de empuje.tsv"
evf <<'CMD'
bash "$D/t09-filas-extra.sh"
CMD
evf <<'CMD'
for b in feature/agy-chat-desplegar-ghp feature/catalogo-hefesto-catalogo-ssot bugfix/ci-lint-y-bats worktree-agent-a20f6698ccaf81f37 worktree-agent-a7c3057ecde8310b1 worktree-agent-abf6b6f69e5f87b06 bugfix/strix-recordatorios-mvp-2026-10-20; do printf '%s -> ' "$b"; awk -F'\t' -v b="$b" '$2==b {printf "%s:%s ", $1, $9; f=1} END{if(!f) printf "SIN_FILA"; print ""}' "$D/inventario.tsv"; done
CMD
evf <<'CMD'
grep -c '^## Filas PUBLICADO fuera de empuje.tsv$' "$D/bloqueos.md"; grep -c '^- personal/' "$D/bloqueos.md"
CMD
```

**Esperado:**
- El primer `ev` imprime `Origen: 7 filas …` y 7 líneas `- personal/…`.
- Si la de `recordatorios-mvp` no tiene `PUBLICAR*`, debajo aparece `PUSH FUERA DE INVENTARIO`.
- El tercero da `1` y luego `7`.

**Criterios de aceptación:**
- `bloqueos.md` tiene el apartado con las 7 filas.
- El grep contra `inventario.tsv` está en `$E` con `rc=`.
- No se publicó nada.

---

## Tarea 10: Corregir la explicación de la `FALLA` de infra-contabo (revisión, ítem 5)

**Paso 1. Pruebas, con `ev`:**

```bash
seccion "Ronda 3 - Tarea 10: FALLA infra-contabo"
evf <<'CMD'
git -C /home/cesar/Dev/personal/infra-contabo merge-base --is-ancestor b3ddad6d190ce5245fd4e3c9b8d8362fc1af2706 6e1db0080e41f75da7e62259c938724f58c2ac55; echo rc=$?
CMD
evf <<'CMD'
awk -F'\t' '$1=="personal/infra-contabo" && $4=="6e1db0080e41f75da7e62259c938724f58c2ac55" {print $1, $2, $3, $5, $6}' "$D/commits.tsv"
CMD
```

**Esperado:**
- `rc=0` impreso (`b3ddad6` es ancestro).
- Una línea que termina en `PUBLICADO`.

Si cualquiera de las dos no sale así, detente y anótalo en `bloqueos.md`.

**Paso 2. Crea el script y ejecútalo:**

```bash
cat > "$D/t10-falla.sh" <<'SCRIPT'
#!/usr/bin/env bash
# t10-falla.sh: reemplaza en bloqueos.md el apartado "## Diferencia 2: ..." por la explicación correcta.
D=/home/cesar/Dev/scripts/.superpowers/minimax/publicacion-git-hefesto-muni
B="$D/bloqueos.md"
awk 'BEGIN { s = 0 } /^## Diferencia 2: / { s = 1; next } s && /^## / { s = 0 } !s' "$B" > "$B.tmp" && mv "$B.tmp" "$B"
grep -qxF '## Diferencia 2 (corregida en la ronda 3): FALLA de infra-contabo bugfix/ci-lint-y-bats' "$B" || cat >> "$B" <<'EOF'

## Diferencia 2 (corregida en la ronda 3): FALLA de infra-contabo bugfix/ci-lint-y-bats
- La FALLA salió de verificar empuje-limpio.tsv, cuya fila 49 marca PUBLICADO esta rama con sha b3ddad6d190c. En empuje.tsv (ronda 1) la misma rama es RECHAZADO por el pin.
- El commit 6e1db0080e41 que está en GitHub lo creó y publicó la fase 3 de ESTA tarea (commitear.sh; fila PUBLICADO de commits.tsv y OK en verif-commits.tsv) encima de b3ddad6. No fue otra sesión.
- merge-base --is-ancestor b3ddad6 6e1db00 da rc=0 (registrado en verificacion.txt, ronda 3, Tarea 10).
- verificar.sh sobre empuje.tsv (ronda 3, Tarea 8) no verifica esa rama porque allí es RECHAZADO: falla=0.
EOF
SCRIPT
evf <<'CMD'
bash "$D/t10-falla.sh"; grep -c 'otra sesion anadio' "$D/bloqueos.md"; grep -c '^## Diferencia 2 (corregida en la ronda 3)' "$D/bloqueos.md"; grep -c '^## Diferencia 2: ' "$D/bloqueos.md"
CMD
```

**Esperado:** `0`, `1`, `0` y `rc=0`.

**Criterios de aceptación:**
- La explicación de "otra sesión" desaparece.
- El apartado nuevo existe.
- El `merge-base` y la fila de `commits.tsv` están en `$E`.

---

## Tarea 11: Fase 3 registrada con `ev` (antes Tarea 9)

Las operaciones son idempotentes: el `sed` ya aplicado no cambia nada y `commits.tsv` se regenera igual.

```bash
seccion "Ronda 3 - Tarea 11: fase 3"
evf <<'CMD'
cd "$D" && ls com-lote-*.tsv | wc -l; ls com-lote-*.tsv.rutas | wc -l
CMD
evf <<'CMD'
cd "$D" && sed -i -E "s#(https?://|ssh://|git@)[^[:space:]']+#<origin>#g; s#github\.com[:/][^[:space:]']+#<origin>#g; s#(strix-guard/20261026/)(muni|personal)/#\1#g" com-lote-*.tsv
CMD
evf <<'CMD'
cd "$D" && cat com-lote-*.tsv > commits.tsv && cat com-lote-*.tsv.rutas > commits.tsv.rutas && wc -l commits.tsv commits.tsv.rutas
CMD
evf <<'CMD'
cd "$D" && awk -F'\t' 'NF!=7' commits.tsv | wc -l
CMD
evf <<'CMD'
cd "$D" && awk '/github\.com|https?:\/\/|git@/{n++} END{print n+0}' commits.tsv
CMD
evf <<'CMD'
cd "$D" && awk -F'\t' '$6=="PUBLICADO"{n++} END{print "publicados=" n+0}' commits.tsv
CMD
evf <<'CMD'
: > "$D/verif-commits.tsv"; "$P/verificar.sh" --tsv "$D/commits.tsv" --salida "$D/verif-commits.tsv"; echo "rc=$?"
CMD
evf <<'CMD'
awk -F'\t' '$5=="FALLA"{n++} END{print n+0}' "$D/verif-commits.tsv"
CMD
evf <<'CMD'
awk -F'\t' '$6=="PUBLICADO"{print $1"\t"$3}' "$D/commits.tsv" | while IFS=$'\t' read -r rel dst; do git -C "/home/cesar/Dev/$rel" diff-tree --no-commit-id --name-only -r "refs/heads/$dst" </dev/null; done | grep -E '(^|/)(\.env$|\.worktrees/|vendor/|node_modules/|storage/|certs/)|^\.githooks/strix-guard\.sha256$' | wc -l
CMD
evf <<'CMD'
awk -F'\t' '$6=="SOLO_RUIDO"{n++} END{print "solo_ruido=" n+0}' "$D/commits.tsv"
CMD
evf <<'CMD'
ls -d /tmp/ai-worktrees/*-minimax-publicacion-20261026 2>/dev/null | wc -l
CMD
```

**Esperado:**
- `10` y `10`.
- Salida vacía.
- `127 commits.tsv` y `1130 commits.tsv.rutas`.
- `0` y `0`.
- `publicados=72`.
- `rc=0`, luego `0`, luego `0`.
- `solo_ruido=16`.
- `0`.

`solo_ruido=16` difiere de 17, pero eso ya está documentado en `bloqueos.md` ("Diferencia 1"). No lo dupliques.

**Criterios de aceptación** (los originales): `commits.tsv` y `verif-commits.tsv` existen, no hay ninguna `FALLA` ni ruido commiteado, y `solo_ruido` es 17 o la diferencia está documentada.

---

## Tarea 12: [REPETIDO] Marcadores de sesión: script único (antes Tarea 10)

**Instrucción nueva:** no hay pasos manuales. Crea un script y lánzalo con un solo `ev`. El script **no** usa `--forzar`: `sesion:103-108` se niega a soltar marcadores ajenos sin él, así que solo se sueltan los propios.

**Paso 1. Crea el script:**

```bash
cat > "$D/t12-marcadores.sh" <<'SCRIPT'
#!/usr/bin/env bash
# t12-marcadores.sh: deja constancia de los marcadores ajenos soltados en la ronda 1 y suelta SOLO los propios.
D=/home/cesar/Dev/scripts/.superpowers/minimax/publicacion-git-hefesto-muni
S=/home/cesar/Dev/scripts/sesion
YO=minimax-publicacion-20261026
printf '%s\n' muni/venta-puestos muni/discapacidad-graneros muni/control-acceso-graneros muni/atencionvecino muni/ferias-api-graneros muni/licencias-graneros personal/hefesto-portal > "$D/marcadores-soltados.txt"
echo "marcadores-soltados.txt: $(wc -l < "$D/marcadores-soltados.txt") lineas"
if ! grep -qxF '## Marcadores de otras sesiones soltados con --forzar en la ronda 1' "$D/bloqueos.md"; then
  cat >> "$D/bloqueos.md" <<'EOF'

## Marcadores de otras sesiones soltados con --forzar en la ronda 1
- Repos: ver marcadores-soltados.txt (7). La autorización de César solo consta en el texto que escribió MiniMax ("Liberar los 3 obsoletos y publicar"); no es verificable: se escala.
- Contradicción: muni/venta-puestos figura como soltado y luego como "sesión viva (20:10)": probablemente se soltó el marcador de una sesión activa. Avisar a esa sesión.
- No se recrean marcadores ajenos (su contenido original se perdió). Desde la ronda 2 nunca se usa la opción de forzar.
EOF
fi
propios() {
  while IFS= read -r r; do
    bash "$S" estado "$r" 2>&1 </dev/null | grep -qxF "quien=$YO" && echo "PROPIO $r"
  done < "$D/repos-unicos.txt"
}
echo "--- marcadores propios antes:"; propios
propios | while read -r _ r; do CLAUDE_SESSION_WHO="$YO" bash "$S" soltar "$r" </dev/null; done
echo "--- marcadores propios despues:"; propios
echo "propios_restantes=$(propios | wc -l)"
SCRIPT
```

**Paso 2. Ejecuta y verifica:**

```bash
seccion "Ronda 3 - Tarea 12: marcadores"
evf <<'CMD'
bash "$D/t12-marcadores.sh"
CMD
evf <<'CMD'
wc -l < "$D/marcadores-soltados.txt"; grep -c '^## Marcadores de otras sesiones soltados con --forzar en la ronda 1$' "$D/bloqueos.md"; grep -cE 'soltar.*--forzar|--forzar.*soltar' "$D/t12-marcadores.sh" || true; grep -rn -- '--forzar' publicar-ramas/ | wc -l
CMD
```

**Esperado:**
- El primer `ev` termina en `propios_restantes=0`, con `rc=0`.
- El segundo da `7`, `1`, `0` y `0`.

**Criterios de aceptación** (los originales):
- `marcadores-soltados.txt` tiene 7 líneas.
- `bloqueos.md` tiene el apartado.
- No queda ningún marcador propio.
- `--forzar` da 0 en `publicar-ramas/`.

---

## Tarea 13: [REPETIDO] Informes finales: script único (antes Tarea 11)

**Requisito:** las Tareas 8, 11 y 12 terminaron con su salida esperada.

**Paso 1. Crea el script.** Es el bloque del plan con tres añadidos:
- una comprobación previa de las entradas;
- la decisión 6, con las filas de la Tarea 9;
- una limpieza final de URLs sobre el propio informe.

```bash
cat > "$D/t13-informes.sh" <<'SCRIPT'
#!/usr/bin/env bash
# t13-informes.sh: genera los informes de publicación en ~/Dev/reports/{muni,personal}/.
D=/home/cesar/Dev/scripts/.superpowers/minimax/publicacion-git-hefesto-muni
for f in inventario.tsv inventario.tsv.equiv empuje.tsv empuje-limpio.tsv commits.tsv commits.tsv.rutas worktrees.txt verif-empuje.tsv verif-commits.tsv marcadores-soltados.txt; do
  [ -e "$D/$f" ] || { echo "FALTA $f"; exit 1; }
done
for ambito in muni personal; do
  out="/home/cesar/Dev/reports/$ambito/publicacion-git-20261026.md"; mkdir -p "$(dirname "$out")"
  {
    echo "# Publicación de commits locales — $ambito — 2026-10-26"; echo
    echo "Decisiones:"
    echo "1. Las troncales locales adelantadas se publicaron con el mismo SHA en feature/publicacion-<rama>-20261026: no se tocó main/master/develop remoto ni se disparó un despliegue."
    echo "2. El pin .githooks/strix-guard.sha256 del grupo C no se restauró: es el pin regenerado para el binario actual de strix-guard; restaurarlo bloquearía todos los push de esos repos."
    echo "3. En los repos publicados en modo WORKTREE el checkout principal conserva los cambios sin commitear a propósito: quedaron publicados en feature/publicacion-cambios-locales-20261026."
    echo "4. Pendientes de revisión humana:"
    awk -F'\t' -v a="$ambito/" 'index($1,a)==1 && $9 ~ /^(DIVERGE|FETCH_FALLIDO)$/ {print "   - " $1 " " $2 ": " $9 " (" $10 ")"}' "$D/inventario.tsv"
    awk -F'\t' -v a="$ambito/" 'index($1,a)==1 && $6 ~ /^(REVISION_MANUAL|RAMA_CON_PENDIENTES|RAMA_DETRAS|RECHAZADO|FETCH_FALLIDO)$/ {print "   - " $1 " " $2 ": " $6 " (" $7 ")"}' "$D/empuje.tsv" "$D/commits.tsv"
    echo "5. Marcadores de otras sesiones soltados con --forzar durante la publicación (esas sesiones deben revisarlo):"
    grep "^$ambito/" "$D/marcadores-soltados.txt" | sed 's/^/   - /'
    echo "6. Ramas que aparecen publicadas fuera de empuje.tsv (origen sin explicar; ver bloqueos.md, 'Filas PUBLICADO fuera de empuje.tsv'):"
    awk -F'\t' -v a="$ambito/" 'NR==FNR{k[$1"\t"$2"\t"$6]=1; next} index($1,a)==1 && $6=="PUBLICADO" && !(($1"\t"$2"\t"$6) in k){print "   - " $1 " " $2 " (" substr($4,1,12) ")"}' "$D/empuje.tsv" "$D/empuje-limpio.tsv"
    echo
    printf 'Commits nuevos publicados en ramas (fase a): '
    awk -F'\t' -v a="$ambito/" 'NR==FNR{if($6=="PUBLICADO")p[$1"\t"$2]=1;next} index($1,a)==1 && ($1"\t"$2) in p {n+=$7} END{print n+0}' "$D/empuje.tsv" "$D/inventario.tsv"
    echo; echo "## Ramas empujadas (fases a y c)"; echo '| repo | rama local | rama remota | sha | override | estado | detalle |'; echo '|---|---|---|---|---|---|---|'
    awk -F'\t' -v a="$ambito/" 'index($1,a)==1{printf "| %s | %s | %s | %s | %s | %s | %s |\n",$1,$2,$3,substr($4,1,12),$5,$6,$7}' "$D/empuje.tsv"
    echo; echo "## Ramas no empujadas según el inventario"; echo '| repo | rama | decisión | sin publicar | nuevos | equivalentes | detalle |'; echo '|---|---|---|---|---|---|---|'
    awk -F'\t' -v a="$ambito/" 'index($1,a)==1 && $9!~/^PUBLICAR/{printf "| %s | %s | %s | %s | %s | %s | %s |\n",$1,$2,$9,$6,$7,$8,$10}' "$D/inventario.tsv"
    echo; echo "## Commits omitidos por equivalencia (patch-id)"; echo '| repo | rama | sha local | patch-id |'; echo '|---|---|---|---|'
    awk -F'\t' -v a="$ambito/" 'index($1,a)==1{printf "| %s | %s | %s | %s |\n",$1,$2,substr($3,1,12),substr($4,1,12)}' "$D/inventario.tsv.equiv"
    echo; echo "## Trabajo sin commitear (fase b)"; echo '| repo | rama | rama remota | sha | modo | estado | detalle |'; echo '|---|---|---|---|---|---|---|'
    awk -F'\t' -v a="$ambito/" 'index($1,a)==1{printf "| %s | %s | %s | %s | %s | %s | %s |\n",$1,$2,$3,substr($4,1,12),$5,$6,$7}' "$D/commits.tsv"
    echo; echo "## Hallazgos de gitleaks (no se subió nada de estos repos/ramas)"
    awk -F'\t' -v a="$ambito/" 'index($1,a)==1 && $6=="SECRETOS"{print "- " $1 " " $3 ": " $7}' "$D/empuje.tsv" "$D/commits.tsv"
    echo; echo "## Cambios locales que quedan sin publicar (ruido, a propósito)"
    awk -F'\t' -v a="$ambito/" 'index($1,a)==1 && $3 ~ /^RUIDO/{c[$1" "$3]++} END{for(k in c) print "- " k ": " c[k]}' "$D/commits.tsv.rutas" | sort
    echo; echo "## Checkouts secundarios no tocados (worktrees)"; grep "/Dev/$ambito/" "$D/worktrees.txt" | sed 's/^/- /'
    echo; echo "## Verificación"; cat "$D/verif-empuje.tsv" "$D/verif-commits.tsv" | awk -F'\t' -v a="$ambito/" 'index($1,a)==1{print "- " $1 " " $2 ": " $5}'
  } > "$out"
  sed -i -E "s#(https?://|ssh://|git@)[^[:space:]'|]+#<origin>#g; s#github\.com[:/][^[:space:]'|]+#<origin>#g" "$out"
  echo "generado $out ($(wc -l < "$out") lineas)"
done
SCRIPT
```

**Paso 2. Ejecuta y verifica:**

```bash
seccion "Ronda 3 - Tarea 13: informes"
evf <<'CMD'
bash "$D/t13-informes.sh"
CMD
evf <<'CMD'
grep -c '^## ' /home/cesar/Dev/reports/muni/publicacion-git-20261026.md /home/cesar/Dev/reports/personal/publicacion-git-20261026.md
CMD
evf <<'CMD'
grep -riE 'ghp_|github_pat_|gho_|x-access-token' /home/cesar/Dev/reports/muni/publicacion-git-20261026.md /home/cesar/Dev/reports/personal/publicacion-git-20261026.md | wc -l
CMD
evf <<'CMD'
awk '/github\.com[:\/]|https?:\/\/|git@/{n++} END{print n+0}' /home/cesar/Dev/reports/muni/publicacion-git-20261026.md /home/cesar/Dev/reports/personal/publicacion-git-20261026.md
CMD
evf <<'CMD'
for n in 1 2 3 4 5 6 7 8 9 10 11 12 13; do printf 'T%s=%s\n' "$n" "$(grep -c "^=== Ronda 3 - Tarea $n: " "$E")"; done
CMD
```

**Esperado:**
- Dos líneas `generado …` y `rc=0`. Si sale `FALTA <archivo>`, detente y anótalo.
- `…muni/publicacion-git-20261026.md:8` y `…personal/publicacion-git-20261026.md:8`.
- `0` y `0`.
- `T1=` … `T13=`, todos con valor `1` o mayor.

**Criterios de aceptación** (los originales):
- Los dos informes existen, sin tokens ni URLs, con las decisiones en texto plano.
- `$E` contiene la salida y el `rc` de cada comando de las Tareas 1 a 13.

---

## Cambios al plan

- **Ítems [REPETIDO] reescritos con otro método:**
  - Ítem 3 (Tarea 8): ahora dice explícitamente "en su sitio, sin copias". El comando va en un heredoc sin escapes y se comprueban la huella de las columnas 1-6, `wc -l` y que no haya `empuje*.tsv` nuevos.
  - Ítem 6 (Tarea 12): un script único (`t12-marcadores.sh`), idempotente, que termina en `propios_restantes=0`.
  - Ítem 7 (Tarea 13): un script único (`t13-informes.sh`) con comprobación previa de entradas.
- **`ev.bash`:** se conserva el contenido literal del plan y se añade `evf`, el mismo `ev` pero leyendo el comando de un heredoc. Así se eliminan las comillas anidadas que hicieron fallar las rondas anteriores.
- **Renumeración**, porque hay dos tareas nuevas que exige la revisión (ítems 4 y 5):

  | Antes | Ahora |
  |---|---|
  | T1-T8 | T1-T8 |
  | — | T9 nueva (filas extra) |
  | — | T10 nueva (FALLA) |
  | T9 | T11 |
  | T10 | T12 |
  | T11 | T13 |

  Las T2-T6 están cumplidas: solo se vuelve a registrar su evidencia en `$E` (ítem 2). Sus fases rojas no se reproducen porque haría falta revertir código; se citan desde `$D/verificacion.txt`.
- **Tarea 8:** el criterio "cada `PUBLICADO` con `OK`" se concreta en `falla=0 ok=39` sobre `empuje.tsv`. `empuje-limpio.tsv` no se borra, porque es la única evidencia de las 7 filas extra.
- **Tarea 13:** se añade la decisión 6 (ramas publicadas fuera de `empuje.tsv`) y un `sed` final de limpieza de URLs sobre el informe. El conteo de secciones `## ` sigue en 8.
- **Tarea 11:** `solo_ruido=16` frente al criterio de 17. Se mantiene la regla original: la diferencia va documentada (ya lo está en "Diferencia 1").
- Ningún otro criterio cambia.

## Fuera de alcance

- Ejecutar `inventario.sh`, `empujar.sh` o `commitear.sh` contra repos reales. Cualquier push, commit, merge, tag, PR, fetch o revert de pushes ya hechos.
- Reintentar los `RECHAZADO`, `DIVERGE`, `RAMA_DETRAS`, `SECRETOS` u `OMITIR_SESION`.
- Modificar cualquier archivo de `publicar-ramas/` (código, tests, `excluidos.tsv`).
- Revertir o commitear `minimax-nocturno/*` o `strix-guard/*`. Regenerar pins.
- Borrar `empuje-limpio.tsv`, regenerar `inventario.tsv` o borrar worktrees de `/tmp/ai-worktrees`.
- `sesion soltar --forzar` y recrear marcadores ajenos.
- Editar líneas existentes de `$E`: solo se añaden al final.
- Leer o imprimir tokens (`gh auth token`), `.env`, llaves o URLs de remoto.
- `--force`, `+` en un refspec, `--no-verify`, `--prune`, `--delete`, `git add -A`/`.` y `set -x`.

PLAN_LISTO
