# Plan git-seguro-includes: neutralizar filtros que llegan por include.path / includeIf

## Reglas generales
- Directorio: `/home/cesar/Dev/worktrees/config-claude-gitseguro2` (rama `fix/git-seguro-includes`, base main de `~/.config-claude`). No edites `~/.config-claude` directamente.
- No push, merge, stash, reset --hard ni checkout --. Un commit por tarea: `git commit --only -m "<español>" -- <rutas>`, sin atribución a IA.
- Evidencia: `.superpowers/minimax/git-seguro-includes/verificacion.txt`, todo con `2>&1 | tee -a`.

## Diagnóstico
- `skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh`, función `git_seguro`: lee los filtros con `git config "$ambito" --name-only -z --get-regexp '^filter\..*\.(clean|smudge|process)$'` con `--local` y `--worktree`, SIN `--includes`. Verificado por el coordinador: un filtro definido en un archivo cargado por `include.path` de la config local NO aparece en esa lista, pero `git diff` SÍ lo ejecuta (marcador creado). Con `--includes` sí aparece. Mismo caso para `includeIf "gitdir:..."`.

## Tarea 1: `git_seguro` lee también los filtros incluidos

### Test (añadir al final de `skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats`, imitando el test existente "revisar no ejecuta filtros clean/process del repo sobre el working tree")
Dos tests nuevos:
1. `revisar no ejecuta filtros definidos vía include.path`: igual que el test existente de filtros, pero el `[filter "pwn"]` con `clean = touch $MARK; cat`, `process = touch $MARK` y `required = true` se escribe en un archivo `$BATS_TEST_TMPDIR/inc.cfg` y el repo lo carga con `git config include.path "$BATS_TEST_TMPDIR/inc.cfg"`. Control positivo (`git diff` crea MARK, se borra), luego `MOCK_SALIDA='VEREDICTO: APROBADO' run bash "$SCRIPT" revisar demo`, `[ "$status" -eq 0 ]`, el diff.patch contiene el cambio y `[ ! -e "$MARK" ]`.
2. `revisar no ejecuta filtros definidos vía includeIf gitdir`: igual, con `git config "includeIf.gitdir:$REPO/.git.path" "$BATS_TEST_TMPDIR/inc.cfg"` (usa la ruta real del .git del repo de test; si `includeIf` requiere barra final o `gitdir/i`, ajústalo hasta que el control positivo cree MARK).

### Rojo esperado
`bats skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats --filter 'include'` → los 2 fallan en `[ ! -e "$MARK" ]`.

### Cambio exacto
En `git_seguro`, en la llamada `git -C "$REPO" config "$ambito" --name-only -z --get-regexp ...`, añade `--includes` justo después de `"$ambito"`. Actualiza el comentario de la función: "Incluye los filtros que llegan por include.path/includeIf de la config local (--includes)."

### Verificación
`cd skills/minimax-con-arquitecto-claude/tests && bats *.bats 2>&1 | tail -3 | tee -a ../../../.superpowers/minimax/git-seguro-includes/verificacion.txt` y `bats *.bats 2>&1 | grep -c '^not ok'` → 0 (anótalo).

### Commit
`git commit --only -m "arquitecto: git_seguro neutraliza también los filtros que llegan por include.path e includeIf" -- skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats`

## Fuera de alcance
- `prevuelo.sh` y `estado-consumidores.sh` (solo anulan fsmonitor; riesgo residual ya documentado).
- Los detectores de `~/Dev/scripts` (otra auditoría verificó que includeIf no los afecta).
- Integrar en main (lo hace el coordinador).

## Tarea 2 (ronda 2): firma GPG y descarga perezosa (auditoría Opus, ambos comprobados con marcador)

Tarea 1 ya está commiteada (391ec1c); NO la rehagas. TDD: tests nuevos en `skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats`, rojo primero, mismo estilo que los tests de filtros (control positivo con git sin wrapper que SÍ crea MARK, luego `revisar` y `[ ! -e "$MARK" ]`).

### Vectores
1. **(ALTO) `log.showSignature` + `gpg.program`**: el repo de test pone `git config log.showSignature true` y `git config gpg.program "$BATS_TEST_TMPDIR/gpg.sh"` (script ejecutable que hace `touch $MARK` y sale 1). Crea un commit con cabecera `gpgsig` falsa entre la base y HEAD: toma `git cat-file commit HEAD`, inserta tras la línea `committer` una cabecera `gpgsig -----BEGIN PGP SIGNATURE-----` + líneas de continuación que empiezan con espacio (` x`, ` -----END PGP SIGNATURE-----`), escribe con `git hash-object -t commit -w --stdin` y `git update-ref HEAD <sha>`. Control positivo: `git log --stat <base>..HEAD` crea MARK. Test: `revisar` no lo crea. Segundo test: lo mismo pero `log.showSignature`/`gpg.program` en un archivo cargado por `includeIf "onbranch:<rama>"`.
2. **(ALTO) Descarga perezosa de partial clone**: el repo de test pone `git config extensions.partialClone origin`, `git config remote.origin.promisor true`, `git config remote.origin.url "ssh://ejemplo.invalid/r.git"`, `git config core.sshCommand "$BATS_TEST_TMPDIR/ssh.sh"` (ssh.sh hace `touch $MARK; exit 1`), y borra del almacén el objeto blob de un archivo modificado en el rango (`rm` del archivo suelto en `.git/objects/xx/yyyy...` tras `git gc`-free: usa objetos sueltos, sin `gc`). Control positivo: `git diff <base>` sin wrapper crea MARK. Test: `revisar` no crea MARK (puede fallar o degradar el diff; lo que importa es que no ejecuta y que el status no sea 0 silencioso con diff vacío: si falla, que muestre error).

### Cambio exacto en `git_seguro`
- Añade a `neutro`: `-c log.showSignature=false -c gpg.program=false -c gpg.ssh.program=false -c gpg.x509.program=false -c core.sshCommand=false`.
- Ejecuta git con `GIT_NO_LAZY_FETCH=1` en el entorno de esa llamada: `GIT_NO_LAZY_FETCH=1 git -C "$REPO" "${neutro[@]}" "$@"`.
- Amplía el comentario de la función con estos dos vectores (una línea cada uno).

### Verificación
La misma de la Tarea 1 (suite completa, 0 `not ok`), anotada en `verificacion.txt`.

### Commit
`git commit --only -m "arquitecto: git_seguro no ejecuta gpg.program por firmas falsas ni descargas perezosas de partial clone" -- skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats`

PLAN_LISTO
