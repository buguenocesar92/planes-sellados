# Bloqueo calidad-sin-herencia-muni-r3 — Tarea 0, verificación 3 (10-dic)

Comando del plan (literal):
`test "$(git diff --name-only f61ce626… HEAD | sort | paste -sd" ")" = ".claude/skills/blade-livewire-design/SKILL.md .claude/skills/inertia-react-design/SKILL.md CHANGELOG.md tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php"`
→ `### VERIFICAR fin tarea=0 rojo=0 exit=1`

Causa: el orden de `sort` depende del locale, no el contenido. Entorno: `LANG=es_ES.UTF-8`.
- `... | sort | paste -sd" "` (es_ES.UTF-8) →
  `CHANGELOG.md .claude/skills/blade-livewire-design/SKILL.md .claude/skills/inertia-react-design/SKILL.md tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php`
- `... | LC_ALL=C sort | paste -sd" "` →
  `.claude/skills/blade-livewire-design/SKILL.md .claude/skills/inertia-react-design/SKILL.md CHANGELOG.md tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php` (igual al esperado)

El conjunto de archivos es exactamente los 4 del PR; falla solo el orden. Arreglo propuesto para el plan: `LC_ALL=C sort`.
Las otras tres verificaciones de la Tarea 0 salieron 0 (base.txt, ancestro, origin/develop = f61ce626).
Tarea 1 y final no se corrieron (el plan manda parar ante un fallo). Sin commits ni cambios de código.
