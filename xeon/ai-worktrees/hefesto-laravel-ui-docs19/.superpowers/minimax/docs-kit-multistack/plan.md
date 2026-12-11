# docs-kit-multistack: revisión retroactiva del PR ui #19 (solo documentación)

Repo `hefesto-laravel-ui`, rama `feature/docs-claude-kit-multistack-spec` → `develop` (PR #19). **Base: `3a36de6`**, el
merge-base con develop. El PR ya está construido: este plan fija qué tiene que cumplir para que lo revise MiniMax
meticuloso (reparto del 6-dic). Zona no sensible: solo documentación.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Datos de cliente: no

## Diagnóstico

- El PR agrega dos archivos y no toca ningún otro:
  - `docs/superpowers/specs/2026-12-01-kit-multistack-design.md` (368 líneas): el diseño del kit en todos los stacks
    (Blade, Livewire + Alpine, React/Inertia, Astro y el tema de Filament), con un archivo CSS por componente.
  - `docs/THIRD_PARTY_NOTICES.md` (16 líneas): la procedencia del código base y la declaración de titularidad del autor.
- **La redacción de THIRD_PARTY_NOTICES es texto del autor.** La revisión comprueba que no tenga errores de hecho
  contra el repo (rutas, nombres de paquetes, licencias que cita), pero no reescribe la declaración. César la lee antes
  de fusionar.

## Patrones de diseño (Refactoring Guru)

No aplica: solo documentación.

## Tarea 1: el PR cumple lo que dice

Criterios que la revisión comprueba:
1. Solo cambian los dos archivos de arriba.
2. La spec es coherente con el kit real: los componentes y tokens que nombra existen en `resources/` o en
   `DESIGN.md`, o están marcados como propuesta. Cuando ya existen, no contradice su API (props y nombres de tokens).
3. La spec respeta las reglas del ecosistema:
   - no propone Vue, Svelte ni jQuery;
   - no mezcla React dentro de una página Livewire o Filament;
   - Alpine va dentro de Livewire;
   - accesibilidad WCAG 2.2 AA.
4. THIRD_PARTY_NOTICES no contiene secretos, correos personales ni datos de terceros más allá de lo que exige un aviso
   de procedencia, y las licencias que cita coinciden con `composer.json` y `package.json` o con los archivos de licencia
   del repo.

### Verificación

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh docs-kit-multistack 1 'test "$(git diff --name-only 3a36de6 HEAD | tr "\n" " ")" = "docs/THIRD_PARTY_NOTICES.md docs/superpowers/specs/2026-12-01-kit-multistack-design.md "'` → exit 0.

## Verificación final

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh docs-kit-multistack final 'git diff --quiet HEAD && ! git diff 3a36de6 HEAD | grep -nE "(api[_-]?key|secret|password|token)\s*[:=]"'` → exit 0.
- **Remota:** CI de GitHub en verde sobre la cabeza del PR (`ci-github.sh`, rc=0). La corre el arquitecto.

## Fuera de alcance

- Implementar la spec.
- Cambiar la redacción de la declaración de titularidad: la decide el autor.

PLAN_LISTO
