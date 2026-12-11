# hefesto-anonimizador — AN-01: recall de nombres y direcciones (anonimizador-recall, r3)

Fecha: 2 de diciembre de 2026. Rama local `feature/anonimizador-recall`, sin push.
Veredicto: APROBADO por Claude Opus en la ronda 3 (revisión final; Codex, Copilot y Gemini sin cuota o en enfriamiento).

## Qué quedó
- Segunda línea de detección integrada al motor (léxico, comunas con contexto locativo, direcciones abreviadas,
  block/depto, numeral sin vía).
- Corpus de desarrollo: 600 filas originales fijadas por hash más 200 de dirección que discriminan (con la segunda
  línea apagada fallan las 4 compuertas nuevas).
- Recall con la segunda línea: PERSONA 0,993 y DIRECCIÓN 0,980, sin bloqueos. Suite 2814 en verde; `make gate` sin
  regresiones (210 mejoras).
- Una comuna que también es nombre de persona solo queda en claro tras «en», «desde», «hasta» o «hacia» (motor y
  segunda línea), con la regex de contexto acotada a 40 caracteres.
- Commits: 224b307, fb74074, de4a24c, 1cb8e85, f1bc275, 987f3f0 (ruff no formatea planes), 9ef8b22, b9c7768,
  f7cf4c2, 2c8bc48.

## Proceso
r1/r2: el corpus de dirección no discriminaba y el constructor integró recortes con fugas. El r3 se rediseñó con dos
críticas Opus. Tres rondas de revisión: fuga con número delante en el motor, luego en la segunda línea, y tests que
no fallaban sin el arreglo.

## Riesgo residual y pendiente
- Sin cubrir y sin compuerta: direcciones rurales (`ciego_direccion`, 0,455) y nombres inventados en minúscula sin gatillo.
- 3 fugas conocidas en el corpus (dev-0225, dev-0366, dev-0576), anteriores al carril.
- `_numeros_de_calle` marca de más en frases como «a Juan Pérez 25 veces».
- La historia local de la Tarea 5a se recreó con plumbing (sin push) para cumplir la regla de dos commits.
- Push y PR: el CI de GitHub de la cuenta personal sigue detenido por facturación.

## Auditoría del constructor MiniMax (3-dic-2026, decisión de César vía dev-8e)

Carril de zona sensible (PII) construido con MiniMax en las rondas 1–1e; el r3 aprobado por Opus.
- a) Push: ninguno. Rama `feature/anonimizador-recall` sin rama remota y sin entradas de push en el reflog.
- b) Docker: ninguna mención en `verificacion.txt` ni en los logs de construcción.
- c) Evidencia: sin `CARGA_MAX`, `SKIP_PREPUSH` ni `--no-verify`. El slug original tiene 11 inicios y 8 fines (cortes del Bash headless a los 10 min; motivo del r2), sin ediciones a mano detectadas.
- d) Ramas: solo la del carril.
- e) Arnés: los cambios de la skill desde el 1-dic son commits del repo `~/.config-claude` (otras sesiones, merge `integracion/compuertas-20261203b`), sin cambios sin commitear en scripts; los hooks `arquitecto-*` vivos son idénticos a los de la skill; `guard-bash.sh` cambió por commit del coordinador (1-dic 20:28, orden de César).
- Desde ahora en zona sensible construyen sonnet u Opus, no MiniMax.
