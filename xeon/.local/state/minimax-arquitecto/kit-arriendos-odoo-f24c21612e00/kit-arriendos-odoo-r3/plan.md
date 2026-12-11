# Plan — kit-arriendos-odoo-r3 (cierre local, solo evidencia)

> 6-dic-2026. Arquitecto: Claude Opus. Para ejecutar con MiniMax tras la pausa (orden de César vía dev-8e).
> Rama `feature/ci-kit`; worktree `~/ai-worktrees/kit-arriendos-odoo`.

## Diagnóstico

- En `kit-arriendos-odoo-r2`, las Tareas 1 a 5 quedaron verificadas con `exit=0` (ver
  `.superpowers/minimax/kit-arriendos-odoo-r2/verificacion.txt`). La Tarea 6 quedó interrumpida por la pausa (un
  bloque `inicio` sin `fin`) y `verificacion.txt` es de solo anexar, así que el cierre se rehace en este slug.
- Dos comandos de la Tarea 6 de r2 estaban mal:
  - el bucle `for d in …` dentro de `bash -c "…"` expandía `$d` vacío en el shell externo;
  - `git status` sin rutas fallaba por los archivos `.superpowers/` sin rastrear.
  Aquí van corregidos.
- **No se cambia código.** Si un comando falla, se reporta (`bloqueo.md`) y no se corrige en este slug.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: un addon Odoo sigue el patrón del framework (modelos + vistas + seguridad declarativa) y el importador
es un script idempotente por `external_id`. Introducir patrones GoF aquí agregaría capas sin beneficio.

## Reglas del carril

- **Especificación detallada:** `docs/superpowers/plans/2026-10-14-hefesto-arriendos-odoo.md` y `docs/SPEC.md`. Lo que este plan no dice, lo dicen ellos; si se
  contradicen, manda este plan y después `docs/SPEC.md`. El plan de octubre propone tests con `pytest` sobre Odoo:
  aquí los tests que necesitan Odoo van como `odoo.tests.TransactionCase` en `odoo/hefesto_arriendos/tests/` (los corre el
  job de GitHub de la Tarea 5) y los que no lo necesitan van en `tests/` con pytest normal.
- **Sin Docker, sin red, sin `gh`, sin push.** Odoo no está instalado aquí: los tests de Odoo no se pueden correr en
  local; escríbelos con el mismo cuidado (TDD lógico) y corre localmente todo lo demás. No instales Odoo.
- Todo lo pesado por `~/bin/carga-segura <nombre> -- <cmd>`. Prohibido `CARGA_MAX*`, `SKIP_PREPUSH*`, `--no-verify`.
- Commits: `git -c core.fsmonitor=false commit --only -m "<msg en español>" -- <rutas>` (para un archivo nuevo, antes
  `git add -- <ruta>` solo de esas rutas). Nunca `git add -A`, `.` ni `stash`. Sin atribución a IA.
- Nunca `.env` reales ni llaves: solo `compose/.env.example`, con todo secreto vacío o `REEMPLAZAR` (como reservas).
- `verificacion.txt` es de solo anexar (lo hace `verificar.sh`).
- Datos personales: el seed usa solo datos ficticios (RUT de prueba válidos, correos `@example.cl`).

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Tarea 1 — Cierre local (repite la Tarea 6 de r2 con los comandos corregidos)

```bash
bash $S/verificar.sh kit-arriendos-odoo-r3 1 '~/bin/carga-segura kit-arriendos-odoo-r3-fin -- python3 -m pytest -p no:cacheprovider tests'
bash $S/verificar.sh kit-arriendos-odoo-r3 1 '~/bin/carga-segura kit-arriendos-odoo-r3-node -- node --test legacy/tests/'
bash $S/verificar.sh kit-arriendos-odoo-r3 1 'python3 -c "import pathlib, sys; sys.exit(0 if all(any(p.is_file() for p in pathlib.Path(d).rglob(\"*\")) for d in [\"compose\", \"odoo\", \"mappings\", \"seed\", \"scripts\"]) and all(pathlib.Path(f).stat().st_size > 0 for f in [\"docs/SPEC.md\", \"docs/MAPPING.md\"]) else 1)"'
bash $S/verificar.sh kit-arriendos-odoo-r3 1 'bash -c "! grep -E \"CARGA_MAX|SKIP_PREPUSH|no-verify\" .superpowers/minimax/kit-arriendos-odoo-r3/verificacion.txt"'
bash $S/verificar.sh kit-arriendos-odoo-r3 1 'bash -c "! git log e3ff313..HEAD --format=%B%an%ae | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash $S/verificar.sh kit-arriendos-odoo-r3 1 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- compose odoo mappings seed scripts docs legacy tests .github README.md)\""'
```

Después: `revisar kit-arriendos-odoo-r3` (Copilot cuenta 2; construyó sonnet), push de `feature/ci-kit` y CI en GitHub
(el job `odoo` valida los tests de Odoo).

## Fuera de alcance

- Desplegar, crear la isla en Contabo, DNS o certificados. Push, PR o merge (los hace el arquitecto/coordinador).
- Tocar `docs/superpowers/plans/` o `docs/SPEC.md` (solo lectura), `.githooks`, la skill o los hooks.
- Datos reales de clientes. Dependencias Python externas en el addon (`external_dependencies`).

## Crítica del plan

Se sella con `ARQ_CRITICA_PLAN=0`: es solo evidencia del plan r2, ya criticado, con dos comandos corregidos.

## Datos de cliente: no

PLAN_LISTO
