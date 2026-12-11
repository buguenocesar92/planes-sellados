Contrasté el plan con el código: `n8n/test/workflows.test.mjs:285-315`, `.github/workflows/ci.yml` y los scripts `verificar.sh` y `ci-github.sh`. No encontré objeciones que bloqueen el plan.

**Lo que confirmé en el código:**
- **Líneas del test.** Las líneas citadas existen con el texto literal: `:285` es el título del test, `:295` es `const setup = i(/uses:\s*actions\/setup-node@v4\b/);`, `:300` y `:301` son los mensajes con `@v4`. El orden de edición de abajo hacia arriba es correcto.
- **Línea de `ci.yml`.** `ci.yml:21` tiene 6 espacios de sangría y `ci.yml:117` es `      - uses: actions/checkout@v4` del job `trivy`, que es donde se insertan las mutaciones (d) y (e).
- **Regex nueva.** El template literal produce `\s`, y la línea con `# v4.4.0` no se descarta: `sinComentarios` (`:288`) solo quita las líneas que empiezan por `#`, y esta empieza por `-`.
- **Resto del test.** Tras el cambio siguen valiendo la comprobación del bloque `with:` en `setup + 1` (`:300`), la de `node-version` (`:302-303`) y la de sangría (`:310`).
- **Aserción contra etiquetas móviles.** `(?![0-9a-f]{40}\b)` rechaza `@v4`, `@v4.4.0` y `@main`, y con `['"]?` también detecta (e), la versión entre comillas.
- **Mutaciones.** Cada una de las cinco falla por una aserción distinta:
  - (a) y (c) dejan `setup` en -1.
  - (b) no coincide con el SHA literal.
  - (d) y (e) pasan la primera aserción y fallan en la nueva.
- **Comprobación de la causa del rojo.** `# pass 25` / `# fail 1` sirve porque, dentro de `$(...)`, `node --test` no tiene TTY y usa el formato TAP.
- **Scripts.**
  - `ci-github.sh` acepta `--repo dueño/repo` y, sin `--sha`, toma `HEAD` (`ci-github.sh:20-24`, `:58-59`).
  - `verificar.sh` ejecuta el comando con `bash -c` desde la raíz del repo (`verificar.sh:14`).
- **Alcance.** El de los archivos queda acotado por `git diff --name-only 0581325`. La restauración después de cada mutación se comprueba con `git status --porcelain -- .github n8n`, que no incluye `verificacion.txt`.

**Puntos menores (no bloquean):**
- **SHA del log de CI.** Que el log de la CI muestre el SHA (línea 161) no queda registrado en `verificacion.txt`, solo lo revisa a mano el arquitecto. No importa en la práctica: el commit verificado ya contiene el SHA y `ci-github.sh` exige que la CI pase en verde sobre ese commit.
- **`git show --name-only --format= HEAD` (línea 108).** Suele listar solo los archivos, sin línea en blanco inicial, así que el control funciona. Una alternativa más robusta, si se quisiera, es `git diff-tree --no-commit-id --name-only -r HEAD`.

CRITICA: SIN_OBJECIONES
