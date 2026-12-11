# Plan compuerta-espejo-tardio: aceptar un espejo que es la cola exacta de verificacion.txt, contando solo esa parte como evidencia

Zona sensible: la skill (compuerta de entrega). Construye Codex; confirma Brain.

Worktree: `/home/cesar/ai-worktrees/config-claude-espejo-tardio`, rama `fix/compuerta-espejo-tardio`, sobre `93a3ab7` (main instalado).

## Sellado sin crítica (4-dic)

Gemini, Copilot y DeepSeek sin cuota/saldo (rc=1); no se critica con Opus por la orden de ahorrar Claude. Brain confirma el diff como revisión de zona sensible antes de instalar.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:226-245` (regla 9): si existe el espejo
  (`$STATE/verificacion.espejo`, lo pasa `claude-arquitecto.sh:1113-1115`) y `cmp` difiere, rechaza siempre. Un
  carril que empezó a verificar ANTES de que `verificar.sh` escribiera el espejo tiene un espejo que es solo la cola
  de su `verificacion.txt` (caso de Brain: infra-contabo desplegar-smoke-argv-r2, espejo de 42 líneas = cola exacta de
  441; 9 carriles de dev-71), y la compuerta lo rechaza como «editado a mano».
- Las reglas 1–5 leen `$VERIFICACION` completo (`:72`, `:108`): si se aceptara la cola sin más, la evidencia
  previa al espejo (no contrastable) seguiría contando.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: elegir qué archivo leen las reglas antes de evaluarlas.

## Reglas para el constructor

- Solo este worktree. Archivos permitidos: `skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh`,
  `skills/minimax-con-arquitecto-claude/tests/comprobar-entrega.bats`, `skills/minimax-con-arquitecto-claude/SKILL.md`.
  Nada bajo `.superpowers/` se commitea.
- Prohibido: red, docker, gh, push, `.env`, `carga-segura`, subir `CARGA_MAX_*`, `pkill -f`, `verificar.sh`, commits.

## Tarea 1: espejo tardío

**Criterios de aceptación (`comprobar-entrega.sh`):**

1. ANTES de la regla 1 se decide la fuente de evidencia `EVIDENCIA`. Por defecto `EVIDENCIA=$VERIFICACION`.
2. Espejo tardío válido: existe el espejo, no es idéntico a `verificacion.txt`, no está vacío, es más corto, sus bytes
   son EXACTAMENTE los últimos bytes de `verificacion.txt` (comparación byte a byte, p. ej. `tail -c <tamaño>` + `cmp`),
   el byte de `verificacion.txt` inmediatamente anterior a esa cola es `\n` (empieza en inicio de línea) y la
   primera línea del espejo empieza con `### VERIFICAR inicio ` (límite de entrada). Solo entonces `EVIDENCIA=$ESPEJO`
   y se avisa por stderr (función `error`): `espejo tardío: las primeras <K> líneas de verificacion.txt son previas al espejo y no cuentan como evidencia`.
3. Las reglas 1, 2, 3, 4 y 5 leen `$EVIDENCIA` (no `$VERIFICACION`). La regla 7 sigue leyendo `$VERIFICACION`
   completo (las marcas falsas cuentan en todo el archivo). La regla 8 no cambia.
4. Regla 9: idéntico → nada; espejo tardío válido (criterio 2) → nada más (ya se avisó); cualquier otra diferencia →
   el motivo de hoy, literal. Sin espejo: igual que hoy (aviso u obligatorio).
5. Comentario de cabecera (reglas, `:32-41`) actualizado con el espejo tardío.

**Tests: agregar tal cual al final de `tests/comprobar-entrega.bats`:**

```bash
@test "espejo tardío: cola exacta desde un límite de entrada pasa y solo cuenta la parte cubierta" {
  bloque 1 0 'viejo' 0
  tam=$(wc -c < v.txt)
  bloque 1 0 'pest' 0; bloque 2 0 'pest' 0
  tail -c +$((tam + 1)) v.txt > espejo.txt
  run bash "$SCRIPT" plan.md v.txt cam.txt sin.txt espejo.txt
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"espejo tardío: las primeras 3 líneas de verificacion.txt son previas al espejo y no cuentan como evidencia"* ]]
}

@test "espejo tardío: una cola que empieza a mitad de una entrada se rechaza" {
  bloque 1 0 'pest' 0; bloque 2 0 'pest' 0
  tail -n 5 v.txt > espejo.txt
  run bash "$SCRIPT" plan.md v.txt cam.txt sin.txt espejo.txt
  [ "$status" -eq 1 ]
  [[ "$output" == *"no coincide con el registro de verificar.sh (editado, recortado, reemplazado o anexado a mano): rehaz con un slug r2 y evidencia desde cero."* ]]
}

@test "espejo tardío: la evidencia que solo está en la parte previa no cuenta" {
  bloque 1 0 'pest' 0
  tam=$(wc -c < v.txt)
  bloque 2 0 'pest' 0
  tail -c +$((tam + 1)) v.txt > espejo.txt
  run bash "$SCRIPT" plan.md v.txt cam.txt sin.txt espejo.txt
  [ "$status" -eq 1 ]
  [[ "$output" == *"Tarea 1 sin verificación en verde."* ]]
  [[ "$output" != *"no coincide con el registro"* ]]
}

@test "espejo tardío: un rojo final en la parte cubierta manda aunque la previa estuviera en verde" {
  bloque 1 0 'pest' 0; bloque 2 0 'pest' 0
  tam=$(wc -c < v.txt)
  bloque 1 0 'pest' 2; bloque 2 0 'pest' 0
  tail -c +$((tam + 1)) v.txt > espejo.txt
  run bash "$SCRIPT" plan.md v.txt cam.txt sin.txt espejo.txt
  [ "$status" -eq 1 ]
  [[ "$output" == *"Verificación en rojo (tarea 1, exit 2): pest"* ]]
}

@test "espejo tardío: un espejo vacío no es una cola válida" {
  bloque 1 0 'pest' 0; bloque 2 0 'pest' 0
  : > espejo.txt
  run bash "$SCRIPT" plan.md v.txt cam.txt sin.txt espejo.txt
  [ "$status" -eq 1 ]
  [[ "$output" == *"no coincide con el registro de verificar.sh"* ]]
}

@test "espejo tardío: la regla 7 sigue mirando todo el archivo, también la parte previa" {
  echo '### VERIFICAR fin tarea=1 rojo=0 exit=0 trucho' >> v.txt
  tam=$(wc -c < v.txt)
  bloque 1 0 'pest' 0; bloque 2 0 'pest' 0
  tail -c +$((tam + 1)) v.txt > espejo.txt
  run bash "$SCRIPT" plan.md v.txt cam.txt sin.txt espejo.txt
  [ "$status" -eq 1 ]
}
```

Los 5 tests de espejo existentes (`comprobar-entrega.bats:173-210`) siguen pasando sin cambios.

**Verificación:**
- Rojo: `bash $S/verificar.sh compuerta-espejo-tardio 1 --rojo 'bats -f "espejo tardío" skills/minimax-con-arquitecto-claude/tests/comprobar-entrega.bats'` ≠ 0.
- Verde: `bash $S/verificar.sh compuerta-espejo-tardio 1 'env -u ARQUITECTO_CADENA -u CLAUDE_REVISOR_MODEL -u CLAUDE_ARQUITECTO_MODEL carga-segura compuerta-espejo-tardio -- bats skills/minimax-con-arquitecto-claude/tests/'` = 0.

## Tarea 2: SKILL.md

**Criterio:** al final de la viñeta «`verificacion.txt` es de solo anexar…» (hoy `SKILL.md:243`), antes de «**Límite:**», agregar:
`Espejo tardío: si el carril empezó antes del espejo, la compuerta acepta un espejo que sea la cola exacta de verificacion.txt desde una marca de inicio, y solo esa parte cuenta como evidencia; lo previo queda «previo al espejo».`

**Verificación:** `bash $S/verificar.sh compuerta-espejo-tardio 2 'grep -qF "Espejo tardío: si el carril empezó antes del espejo" skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats'` = 0.

## Verificación final

- `bash $S/verificar.sh compuerta-espejo-tardio final 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh'`
- `bash $S/verificar.sh compuerta-espejo-tardio final 'red-team-fuzzer .'`
- `bash $S/verificar.sh compuerta-espejo-tardio final 'universal-pattern-detector --with-semgrep .'` (exigido por la compuerta; sobre bash analiza 0 archivos: no es evidencia)
- `bash $S/verificar.sh compuerta-espejo-tardio final 'test -z "$(git diff --name-only 93a3ab7..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/comprobar-entrega\.sh|tests/comprobar-entrega\.bats|SKILL\.md)")"'`

## Fuera de alcance

- Cambiar `verificar.sh` o cómo se escribe el espejo; re-evidenciar los carriles de dev-71 (lo hacen ellos con un rN
  o tras instalar esto).

PLAN_LISTO
