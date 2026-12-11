# Plan: github-app-sin-muni-guia2

Rama `feature/github-app-tokens` (PR #25), worktree `/home/cesar/ai-worktrees/scripts-gh-app`, sobre `8671115`.
Ronda de CAMBIOS de una revisión completa de Codex (solo lectura, diff `b9cbd35..8671115`) sobre el carril
`github-app-sin-muni-guia`.

## Diagnóstico

1. `docs/github-app/PASOS-CESAR.md:131` (tabla de errores, fila `el token alcanza repositorios no pedidos`) dice que
   «la instalación incluye repos que no están en …». Es falso: `gha_pedir_token` pide un token acotado a la lista
   (`github-app/lib.sh:247-249`) y luego compara los repos **del token devuelto** con la lista
   (`lib.sh:279-283`); el error sale si sobran **o faltan** repos. El código nunca enumera la selección de la
   instalación.
2. `github-app/tests/pasos.bats:74-78` (test 9) es débil y frágil: solo prohíbe una redacción antigua exacta, no
   exige la ruta completa `github-app/paquetes-<entidad>.txt`, usa regex con puntos sin escapar y depende de que
   cada fragmento esté en una sola línea. Codex comprobó que un texto mutante («las dos herramientas validan
   paquetes.txt», `ruta-equivocada/paquetes-<entidad>.txt`) pasa las tres aserciones.

## Patrones de diseño (Refactoring Guru)

- No aplica: una fila de documentación y un test.

## Tarea 1: la fila de error describe lo que el código compara y el test 9 es literal y robusto

Archivos: `docs/github-app/PASOS-CESAR.md` (solo la fila de la tabla) y `github-app/tests/pasos.bats` (solo el
test 9). Ningún otro archivo.

### Paso 1 (rojo): reemplazar el test 9 entero por

```bash
@test "9 la guía atribuye la validación de paquetes.txt a gh-app-token y describe el error de alcance del token" {
  local t
  t="$(tr -s '[:space:]' ' ' < "$D")"
  grep -qF 'Las dos herramientas rechazan un `client-id` o una `clave.pem` así; `gh-app-token` además rechaza un `paquetes.txt` así (es la única que lo lee).' <<< "$t"
  run ! grep -qiE 'las dos herramientas (lo )?rechazan[^.]*paquetes\.txt' <<< "$t"
  grep -qF 'el token devuelto no alcanza exactamente los repos de la lista de la entidad (`github-app/paquetes-<entidad>.txt` o `~/.config/gh-app/<entidad>/paquetes.txt`, la que use la entidad): sobran o faltan repos.' <<< "$t"
  run ! grep -qF 'la instalación incluye repos que no están en' <<< "$t"
}
```

(`tr -s '[:space:]' ' '` normaliza saltos de línea y sangrías: un reflujo del Markdown no rompe el test. `grep -F`
es literal: los puntos no son comodines. La segunda aserción rechaza cualquier frase que atribuya a las dos
herramientas la validación de `paquetes.txt` antes del primer punto; el `.` de `clave.pem` corta la frase correcta
antes de llegar a `paquetes.txt`.)

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh github-app-sin-muni-guia2 1 --rojo 'bats -f "^9 " github-app/tests/pasos.bats'`

### Paso 2 (mínimo): la fila de la tabla

En `PASOS-CESAR.md`, la celda derecha de la fila `` `el token alcanza repositorios no pedidos` `` pasa a ser
exactamente:

``el token devuelto no alcanza exactamente los repos de la lista de la entidad (`github-app/paquetes-<entidad>.txt` o `~/.config/gh-app/<entidad>/paquetes.txt`, la que use la entidad): sobran o faltan repos. Revisar esa lista y la selección de repos de la instalación (**Only select repositories**) y dejarlas iguales.``

La fila conserva el formato de tabla (`| … | … |`). Nada más cambia en la guía.

### Verificación (verde)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh github-app-sin-muni-guia2 1 'bats github-app/tests/'
```

### Commit

`git commit --only -m "docs(github-app): el error de alcance describe la comparación con el token devuelto y el test 9 es literal" -- docs/github-app/PASOS-CESAR.md github-app/tests/pasos.bats`

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh github-app-sin-muni-guia2 final 'bats github-app/tests/ && ~/bin/carga-segura rtf-github-app-sin-muni-guia2 -- red-team-fuzzer . && ~/bin/carga-segura upd-github-app-sin-muni-guia2 -- universal-pattern-detector --with-semgrep .'
```

## Reglas de carga

- Todo lo pesado va por `~/bin/carga-segura` con sus topes. **Prohibido** definir o subir `CARGA_MAX_TRABAJOS`,
  `CARGA_MAX_HOLGADO` o cualquier `CARGA_*` en el entorno o en los comandos.

## Fuera de alcance

- Código (`lib.sh`, `gh-app-token`, `instalar-gh-app-secretos`) y los demás tests.
- Push, PR, merge, reescritura de historia; la skill y `~/.local/share/arquitecto-carriles`.

PLAN_LISTO
