Revisé el plan contra el estado real del worktree, la CI y los scripts de la skill. Lo que verifiqué: el worktree está hoy en **HEAD separado en `8b0321ca`**. Lo muestran `.git/worktrees/hefesto-pu-contratos-r2/HEAD` y el gitStatus inicial (`Current branch: HEAD`), y `packages/hefesto-php/src/Core/Entitlements/*.php` no existe en el árbol. `red-team-fuzzer` y `universal-pattern-detector` sí aceptan `--base` (`/usr/local/bin/red-team-fuzzer:11`, `/usr/local/bin/universal-pattern-detector:7`). `schemas/package.json:6` define `npm test` igual que la CI (`esquemas-ui.yml:43`), y el candado de deriva está en `esquemas-ui.yml:49`. `packages/hefesto-php/.gitignore` ignora `vendor/` y `composer.lock`. `verificar.sh` corre el comando en la raíz del repo (`verificar.sh:14`).

## Objeciones

1. **Nada impide que el merge se haga en HEAD separado.** La sección «Base de la revisión» encarga al arquitecto `git switch feature/pu-contratos-r2` después de sellar. Hoy el worktree sigue separado en `$DEV` y el constructor no comprueba la rama. Si arranca así, `git merge --no-ff "$DEV"` dice «Already up to date» y A2 falla sin que se entienda por qué. Y si el constructor «arregla» con `git switch` sin evidencia, nada queda registrado.
   **Corrección:** antes del paso 2 de la Tarea 1, agregar como paso 1b:
   `bash $S/verificar.sh pu-contratos-r3 1 'test "$(git branch --show-current)" = feature/pu-contratos-r2 && test "$(git rev-parse HEAD)" = "$(git rev-parse 7a3431ba^{commit})"'` → 0.
   Si sale distinto de 0: `bloqueo.md` y parar. El constructor no hace `git switch`; eso le toca al arquitecto antes de delegar, y el plan debe decirlo como prerrequisito explícito de `minimax-construye.sh`.

2. **No está comprobado que exista la rama `feature/pu-contratos-r2`.** No aparece como ref suelta (`.git/refs/heads/feature/pu-contratos-r2` no existe; puede estar en `packed-refs`), y el diagnóstico tampoco lo confirma. Si la rama no existe o no apunta a `7a3431ba`, el plan se cae entero.
   **Corrección:** añadir al Diagnóstico la salida literal de `git rev-parse feature/pu-contratos-r2` = `7a3431ba…`, medida al sellar.

3. **La comprobación de árbol limpio previa al merge puede fallar por el `.gitignore` viejo.** El paso 2 corre con el `.gitignore` de la base `a62d497a`, no con el de develop. El diagnóstico 6 cita solo `.gitignore:54` de develop. Si `a62d497a` no ignora `.superpowers/`, el árbol sale sucio por `.superpowers/` (incluido el propio plan) y el plan se bloquea solo.
   **Corrección:** medir `git show a62d497a:.gitignore | grep -n '^\.superpowers/'` (o `.git/info/exclude`) y citarlo en el Diagnóstico. Si no está, cambiar la comprobación previa a `test -z "$(git status --short -- . ':!.superpowers')"`.

4. **Las citas a `ci.yml` son falsas.** `ci.yml:153-154` son variables `DB_*` y `ci.yml:196-209` es el cache y el `composer install` de la raíz. El Pint de la raíz está en `ci.yml:98-99` (`./vendor/bin/pint --test`, sobre todo el árbol y sin `pint.json`). No vi ningún paso que corra `vendor/bin/pest` dentro de `packages/hefesto-php`, así que la afirmación «la CI corre … pest en `packages/hefesto-php`» no está demostrada.
   **Corrección:** citar el workflow y la línea reales que corren la suite del paquete. Si no hay ninguno, decirlo: la suite PHP del paquete solo queda probada en local, y `ci-github.sh` no la cubre.

5. **El Pint de la raíz no se puede contrastar en local.** El worktree no tiene `vendor/` en la raíz (no existen `vendor/bin/pint` ni `vendor/bin/phpstan`). La CI raíz (`ci.yml:99`) pasará Pint sobre los 7 archivos PHP nuevos con otra versión de `laravel/pint`, y el plan no garantiza que coincida con la del paquete.
   **Corrección:** declararlo como limitación explícita en la Tarea 3 y dejar el job `estatico` de `ci-github.sh` como verificación vinculante de ese punto. Hay que nombrar el job en la última orden del orquestador.

6. **Las preparaciones dejan el shell del constructor en un subdirectorio.** La Tarea 2 paso 1 y la Tarea 3 paso 1 usan `cd schemas && …` y `cd packages/hefesto-php && …` sin subshell. `verificar.sh` resuelve la raíz por su cuenta, pero cualquier comando posterior que no sea `verificar.sh` (por ejemplo `git status`, o escribir `bloqueo.md` con ruta relativa) corre en el directorio equivocado.
   **Corrección:** escribirlas como `( cd schemas && timeout … npm ci )` y `( cd packages/hefesto-php && timeout … composer update … )`.

7. **A3 no asegura que el merge cuelgue de `7a3431ba`.** Con `--no-merges` y `--not "$DEV"` no detecta un merge extra, ni un merge cuyo primer padre no sea `7a3431ba`.
   **Corrección:** agregar a la verificación de la Tarea 1:
   `test "$(git rev-parse HEAD^1)" = "$(git rev-parse 7a3431ba^{commit})" && test "$(git rev-parse HEAD^2)" = "$DEV" && test "$(git rev-list --count 7a3431ba..HEAD --not "$DEV")" = 1`.

8. **`timeout` sobre `carga-segura` puede no matar el trabajo.** `carga-segura` lanza el trabajo en un scope de systemd (`carga-segura:35`, `SYSTEMD_RUN`). Si vence el `timeout`, matar al padre no garantiza que el scope muera, y un `pest` o `composer` huérfano puede seguir compitiendo con la verificación siguiente.
   **Corrección:** el texto de la regla debe pedir que, tras un 124, el constructor no siga con más verificaciones. Debe anotar en `bloqueo.md` el resultado de `systemctl --user list-units --type=scope | grep pu-contratos` y parar.

9. **La orden de `ci-github.sh` es ambigua.** «Después de `revisar`» añade un bloque `final` a `verificacion.txt` una vez cerrada la revisión, y el plan no dice si después hay que volver a correr `revisar` o `confirmar`. Tampoco indica sobre qué ref o PR corre `ci-github.sh`; solo pasa `--repo`.
   **Corrección:** concretar los argumentos de `ci-github.sh` (rama o SHA publicado, según su `--help`) y decir explícitamente que ese bloque no reabre la revisión.

CRITICA: OBJECIONES
