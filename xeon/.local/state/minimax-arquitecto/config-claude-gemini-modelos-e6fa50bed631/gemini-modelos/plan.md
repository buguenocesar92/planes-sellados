# Plan gemini-modelos: modelos de Gemini vigentes y «modelo no reconocido» como error visible

Worktree: `/home/cesar/ai-worktrees/config-claude-gemini-modelos`, rama `feature/gemini-modelos`, sacada de
`feature/verificar-abiertos` en `8c48c30` (se instala junto con las compuertas).

Hallazgo del 2-dic: en la revisión de `critica-gemini-3`, agy rechazó los dos modelos por omisión de la skill:
`model gemini-4-argon-high is not recognized as a known model or custom model in settings` y lo mismo con
`gemini-3.8-flash-high`. La lista que imprime agy hoy: Gemini 4 Neon (High/XHigh/Medium/Low), Gemini 4 Carbon
(High/Medium/Low), Gemini 4 Hydrogen (High/XHigh/Medium/Low), Orchestrator, Claude Opus/Sonnet 5.5. Resultado: «revisa
Gemini» cae siempre a Claude sin que nadie lo note.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:80` y `scripts/proveedores.sh:895`: el valor por
  omisión es `gemini-4-argon-high,gemini-3.8-flash-high`; ninguno existe hoy en agy.
- `scripts/proveedores.sh:918-930`: un rechazo de modelo cae en la rama genérica de error (`hubo_error=1`) mezclado
  con cualquier otra falla; nada dice que el problema es la configuración. Si el texto llegara a casar con
  `es_error_cuota`, además quedaría en enfriamiento como si fuera cuota.
- `SKILL.md:258` documenta el valor viejo; `tests/respaldo.bats:808-810` y `:1095-1096` lo esperan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: un valor por omisión y una rama más en un `if`.

## Reglas para el constructor

- Solo este worktree. Archivos: `scripts/claude-arquitecto.sh` (solo `:80`), `scripts/proveedores.sh` (solo el eslabón
  `gemini` de la cadena), `tests/respaldo.bats` (solo las cinco líneas citadas y el test nuevo al final), `SKILL.md`
  (solo la fila de `GEMINI_ARQUITECTO_MODELOS` y una línea sobre el error). Todo bajo `skills/minimax-con-arquitecto-claude/`.
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar`; `agy` real; `gh` en
  cualquier forma; push; commitear algo bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`;
  docker; la suite completa de `tests/`; subir `CARGA_MAX_*`; `pkill -f`; `.env`; tocar `~/.config-claude` o sus hooks;
  inspeccionar procesos ajenos. Si una verificación se corta, no se corre encima: `bloqueo.md` y se termina.
- Toda verificación con `bash $S/verificar.sh gemini-modelos <N|final> [--rojo] '<comando exacto de este plan>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: valor por omisión y error visible

**Criterios de aceptación:**
1. Valor por omisión en `claude-arquitecto.sh:80` y `proveedores.sh:895`: `gemini-4-neon-high,gemini-4-carbon-high`.
2. En el eslabón `gemini`, **antes** de consultar `es_error_cuota`: si el error o la respuesta contienen
   `is not recognized as a known model`, no se marca enfriamiento, se registra
   `<fecha> <tipo> gemini-<modelo> modelo-desconocido` en `consultas.log`, se imprime a stderr
   `MODELO DESCONOCIDO: <modelo> (agy no lo reconoce; corrige GEMINI_ARQUITECTO_MODELOS)`, se marca `hubo_error=1` y se
   prueba el modelo siguiente.
3. En `tests/respaldo.bats`: en `:808`, `:810` y `:1095` se cambia `gemini-4-argon-high` por `gemini-4-neon-high`; en
   `:809` y `:1096`, `gemini-3.8-flash-high` por `gemini-4-carbon-high`. Nada más en tests existentes.
4. Test nuevo al final de `tests/respaldo.bats`, contenido exacto:

```bash
@test "un modelo que agy no reconoce es error visible, no cuota: sin enfriamiento y prueba el siguiente" {
  responder agy 1 'error: invalid model selection (--model "gemini-4-neon-high" --effort ""): model gemini-4-neon-high is not recognized as a known model or custom model in settings' 1
  mock_salida agy "$PLAN"
  ARQUITECTO_CADENA=gemini run bash "$ARQ" planificar demo "x"
  [ "$status" -eq 0 ]
  [ "$(llamadas agy)" -eq 2 ]
  [ "$(arg_tras agy 2 --model)" = gemini-4-carbon-high ]
  [ ! -e "$XDG_STATE_HOME/minimax-arquitecto/cuota/gemini-gemini-4-neon-high" ]
  grep -q 'gemini-gemini-4-neon-high modelo-desconocido' "$(estado)/consultas.log"
  [[ "$output" == *"MODELO DESCONOCIDO: gemini-4-neon-high"* ]]
  [[ "$output" == *"GEMINI_ARQUITECTO_MODELOS"* ]]
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh gemini-modelos 1 --rojo 'bats -f "agy no reconoce" skills/minimax-con-arquitecto-claude/tests/respaldo.bats'` ≠ 0
  (test nuevo commiteado antes del código).
- Verde: `bash $S/verificar.sh gemini-modelos 1 'bats skills/minimax-con-arquitecto-claude/tests/respaldo.bats && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/proveedores.sh skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh'` sale 0.

## Tarea 2: SKILL.md

La fila de `GEMINI_ARQUITECTO_MODELOS` dice `gemini-4-neon-high,gemini-4-carbon-high`, y una línea explica que un
modelo que agy no reconoce se registra como `modelo-desconocido` (error de configuración, no cuota).

**Verificación:**
- Verde: `bash $S/verificar.sh gemini-modelos 2 '! grep -n "gemini-4-argon-high\|gemini-3.8-flash-high" skills/minimax-con-arquitecto-claude/SKILL.md skills/minimax-con-arquitecto-claude/scripts/*.sh && grep -qF modelo-desconocido skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats'` sale 0.

## Verificación final

- `bash $S/verificar.sh gemini-modelos final 'red-team-fuzzer .'`
- `bash $S/verificar.sh gemini-modelos final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh gemini-modelos final 'test -z "$(git diff --name-only 8c48c30..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/claude-arquitecto\.sh|scripts/proveedores\.sh|tests/respaldo\.bats|SKILL\.md)")"'`

## Fuera de alcance

- Comprobar con agy real que `gemini-4-neon-high` y `gemini-4-carbon-high` son los identificadores aceptados: agy no
  tiene sesión iniciada en el Xeon (`agy models` pide iniciar sesión); lo confirma César al iniciarla.
- El crítico del plan de `feature/critica-gemini` (ya usa neon y carbon).
- Instalar en `~/.config-claude` (Brain, con aprobación de César).

PLAN_LISTO
