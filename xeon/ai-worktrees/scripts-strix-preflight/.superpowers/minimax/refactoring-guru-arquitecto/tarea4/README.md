# Tarea 4 — subcomando `patron` (evidencia)

La Tarea 4 del plan `refactoring-guru-arquitecto` toca un repo distinto al de
este plan: la skill del arquitecto vive en `~/.config-claude`, no en `scripts`.
Por eso acá hay **copias** de lo instalado y el diff de los commits reales.

## Qué hay en este directorio

| Archivo | Qué es | Procedencia |
|---|---|---|
| `claude-arquitecto.sh` | el script de la skill con el subcomando `patron` | **versión de la rama** (`feature/minimax-patron-arquitecto`): sin el trabajo ajeno de otra sesión |
| `SKILL.md` | el SKILL.md con la regla anti-*patternitis* y la documentación del subcomando | **versión de la rama** |
| `claude-arquitecto-patron.bats` | test bats del subcomando (23 casos) | **versión de la rama** |
| `diff-config-claude.patch` | diff del commit `bbdc212` (el subcomando) | commit real |
| `diff-config-claude-ronda1.patch` | diff del commit `34f033a` (ficha con Problema/Solución, fallback completo) | commit real |
| `diff-config-claude-ronda2.patch` | diff del commit `7fc80a0` (reglas de `state` y `decorator` del fallback) | commit real |
| `comun.sh`, `proveedores.sh`, `denegar-sensibles.json`, `zonas-sensibles.txt` | copias sin cambios, para que el script se pueda ejecutar desde acá | `main` |

**Ojo con la asimetría**: el archivo **instalado** en
`~/.config-claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh`
es la versión de la rama **más** el trabajo sin commitear de otra sesión (la
cadena de Copilot: 4 líneas de validación y el bloque `copilot)` del veredicto).
Por eso el instalado y la copia de acá NO son idénticos, y no deben serlo: la
diferencia es exactamente el trabajo ajeno que sigue pendiente.

## Commits

Rama `feature/minimax-patron-arquitecto` en `~/.config-claude`:
- `bbdc212` — el subcomando `patron` y la regla anti-*patternitis*.
- `34f033a` — las correcciones de la ronda 1 (ficha con Problema/Solución,
  fallback completo y alineado con los umbrales del detector).
- `7fc80a0` — las reglas de `state` y `decorator` del fallback, que ya no
  repiten las de `strategy` ni exigen la capa de entrada que el detector no
  exige.

Los tres commits contienen **solo** el delta de esta tarea: el trabajo sin
commitear de otra sesión (la cadena de Copilot en `claude-arquitecto.sh`,
`SKILL.md` y `proveedores.sh`) sigue intacto en el working tree de ese repo y
no se arrastró a los commits. Se comprueba con
`git -C ~/.config-claude diff feature/minimax-patron-arquitecto`.

## Verificación

- `bats claude-arquitecto-patron.bats` → 23/23 ok
- suite existente `tests/claude-arquitecto.bats` → 19/19 ok contra el script nuevo
- `bash -n` y `shellcheck -S error` limpios
- comando de aceptación del plan:
  `bash ~/.config-claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh patron strategy` → exit 0,
  con Problema, Solución, Propósito, Intención, regla de conveniencia, umbral, cuándo sí/no, pros/contras, ejemplos y URL oficial.
- medición: 0,10 s por consulta, desde un directorio sin repo git y sin red.
