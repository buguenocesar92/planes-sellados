# Plan: github-app-sin-muni-guia

Rama `feature/github-app-tokens` (PR #25), worktree `/home/cesar/ai-worktrees/scripts-gh-app`. Sigue al carril
`github-app-sin-muni` (aprobado). Una revisión completa de Codex sobre ese carril dejó dos errores reales en la guía.

## Diagnóstico

- `docs/github-app/PASOS-CESAR.md:105-106`: «Las dos herramientas lo rechazan si no es así» ahora cubre también
  `paquetes.txt`, pero solo `gh-app-token` lee la lista (`github-app/gh-app-token:103` → `gha_paquetes`,
  `github-app/lib.sh:136-151`); `instalar-gh-app-secretos` no la lee. La afirmación es falsa para `paquetes.txt`.
- `docs/github-app/PASOS-CESAR.md:130` (tabla de errores, fila `el token alcanza repositorios no pedidos`) remite
  solo a `paquetes-<entidad>.txt`; para una entidad sin lista versionada el origen es
  `~/.config/gh-app/<entidad>/paquetes.txt` (`lib.sh:146`).

## Patrones de diseño (Refactoring Guru)

- No aplica: dos frases de documentación.

## Tarea 1: la guía dice qué herramienta valida la lista y dónde está

Archivos: `docs/github-app/PASOS-CESAR.md` y `github-app/tests/pasos.bats` (test nuevo al final).

### Paso 1 (rojo): test nuevo al final de `pasos.bats`

```bash
@test "9 la guía atribuye la validación de paquetes.txt a gh-app-token y nombra los dos orígenes de la lista" {
  grep -q 'gh-app-token` además rechaza un `paquetes.txt`' "$D"
  run ! grep -q 'Las dos herramientas lo rechazan si no es así' "$D"
  grep -q 'paquetes-<entidad>.txt` o en `~/.config/gh-app/<entidad>/paquetes.txt`' "$D"
}
```

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh github-app-sin-muni-guia 1 --rojo 'bats -f "^9 " github-app/tests/pasos.bats'`

### Paso 2 (mínimo): `PASOS-CESAR.md`

1. En la viñeta de las líneas 105-106, reemplazar `Las dos herramientas lo rechazan si no es así.` por
   ``Las dos herramientas rechazan un `client-id` o una `clave.pem` así; `gh-app-token` además rechaza un `paquetes.txt` así (es la única que lo lee).``
2. En la fila de la tabla `el token alcanza repositorios no pedidos`, reemplazar
   ``que no están en `paquetes-<entidad>.txt`.`` por
   ``que no están en `github-app/paquetes-<entidad>.txt` o en `~/.config/gh-app/<entidad>/paquetes.txt` (la que use la entidad).``

Nada más cambia en la guía; los títulos `## …` se conservan.

### Verificación (verde)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh github-app-sin-muni-guia 1 'bats github-app/tests/'
```

### Commit

`git commit --only -m "docs(github-app): la guía dice que solo gh-app-token valida paquetes.txt y nombra sus dos orígenes" -- docs/github-app/PASOS-CESAR.md github-app/tests/pasos.bats`

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh github-app-sin-muni-guia final 'bats github-app/tests/ && git diff --stat HEAD~1 -- . ":!.superpowers" | tail -1'
```

## Fuera de alcance

- Código (`lib.sh`, `gh-app-token`, `instalar-gh-app-secretos`) y los demás tests.
- Reforzar `entidades.bats` más allá de su heurística de nombres (hallazgo medio de Codex: es una guarda de
  regresión por nombres, no una prueba de ausencia; se reporta, no se cambia aquí).
- Push, PR, merge, reescritura de historia; la skill y `~/.local/share/arquitecto-carriles`.

PLAN_LISTO
