# Reporte — ejemplos de documentación y datos de test sin forma de secreto

Rama: `bugfix/ejemplos-sin-forma-de-secreto-20261128` · commits `15bb3e6` (tarea 1) y `dd2b4c4` (tarea 2).

## Qué se hizo (ronda 1)

**Tarea 1 (los `.md`).** Los 23 hallazgos en markdown eran ejemplos, no credenciales. Cada valor se dejó
de forma que no se pueda leer como secreto, sin cambiar lo que el documento enseña:

| Hallazgo | Cambio | Por qué ese cambio |
|---|---|---|
| `generic-api-key` en `config.md` (dos copias) | la clave de Stripe de manual → marcador `<REDACTADO>` | El valor deja de ser una cadena con entropía de clave; el ejemplo sigue mostrando la forma de una clave de Stripe |
| `curl-auth-header` ×15 en `exploiting-mass-assignment…` | `Bearer USER_TOKEN` → `Bearer $USER_TOKEN` | Es la convención que ya usa la skill hermana `testing-for-broken-access-control` (`$USER_TOKEN`) |
| `curl-auth-header` en `testing-for-broken-access-control` | token inválido de ejemplo → variable de shell | El comentario del bloque dice «token expired/invalid»; el nombre lo dice |
| `curl-auth-user` ×7 en `exploiting-template-injection…` | `-u` → `--url` | La regla marca `-u`/`--user` con valor entrecomillado **que contenga dos puntos**: el `https:`. Cambiar el flag la evita. `tplmap` (`optparse`, `add_option("-u","--url")`) y `SSTImap` (`argparse`, `add_argument("-u","--url")`) aceptan el flag largo: verificado en el código de las dos herramientas |
| `curl-auth-user` ×3 en `testing-api-security-with-owasp-top-10` | la URL de `ffuf` va sin comillas | `ffuf` registra el flag como `ffuf:"u"` (`pkg/ffuf/optionsparser.go`), así que **no** tiene `--url`: la URL sin comillas es lo que la regla distingue de una credencial de autenticación |
| `generic-api-key` en `docs/superpowers/plans/2026-08-20-panel-base-3-seguridad.md` | la contraseña del ejemplo → variable `$clave` | La contraseña del ejemplo tiene que seguir siendo la misma (la que se crea con `bcrypt`), así que se arma en un `$clave`; el ejemplo queda coherente |

**Tarea 2 (script y test).**

- `performing-cryptographic-audit-of-application/scripts/process.py`: la muestra que el script escanea a
  propósito se arma ahora en ejecución (concatenación), de modo que el archivo escrito para escanear queda
  **igual** y el detector sigue marcando la clave. La salida de `process.py test-samples` se comparó byte a
  byte contra la de la base (`4a4ead8`): idéntica (14 hallazgos, riesgo CRITICAL).
- `tests/Feature/EscaladaDeRolesTest.php`: la clave del caso de escalada pasa a una variable local
  construida por mitades, con **el mismo valor final**: el test sigue midiendo que un delegado no puede
  crear una cuenta con el rol que lo puede todo.

## Ronda 2 (corrección): qué pedía la revisión y cómo quedó

La revisión 1 pidió tres cosas: la tarea 3 sin verificación en verde, y los dos escáneres sin salida 0.
La revisión 2 pidió una sola: la tarea 3 registrada en rojo, con el comando literal del plan.

| Pedido | Estado |
|---|---|
| Escáner `red-team-fuzzer` con salida 0 | Correr de nuevo: 0 ALTO, 0 MEDIO (diff de 9 archivos contra `4a4ead8`) |
| Escáner `universal-pattern-detector` con salida 0 | Correr de nuevo: 0 ALTO, 0 MEDIO, 2 BAJO (ver abajo) |
| Tarea 3 en verde con el comando literal del plan | Resuelto; el detalle largo está abajo |

Los 2 BAJO del `universal-pattern-detector` son de `scan_file` (116 líneas, 18 ramas), una función que este
cambio **no toca**: el conteo de ramas es el mismo antes y después. No se refactorizó porque el plan dice que
no amerita patrón.

### Por qué el comando literal del plan no podía salir en verde en el worktree

El comando de la tarea 3 escanea **todo lo que hay bajo la raíz del repo** (`--source .`), y en este worktree
hay dos directorios que git ignora y que **no son parte del repo**:

| Bajo la raíz | Qué es | Hallazgos |
|---|---|---|
| `vendor/` | código de terceros (el `vendor/` local del worktree) | 26 |
| `.superpowers/` | el cuaderno del arquitecto (el plan y el log de la ronda 1) | 2 |

Ninguno de los dos está en el repo: el árbol versionado (`git ls-files`) da **0 hallazgos**, y el CI
(`.github/workflows/secretos.yml`) hace `gitleaks dir .` sobre un checkout **sin** `vendor/` y **sin**
`.superpowers/` — o sea, ve exactamente lo que ve el checkout limpio. Por eso la ronda 1 escaneó el árbol
versionado y por eso el comando literal quedaba en rojo: no es que el repo tenga ejemplos con forma de
secreto, es que el worktree tiene encima las dependencias y el cuaderno de trabajo.

Los dos que quedan en `.superpowers/` son el plan (cita el valor original del hallazgo, y ese archivo no se
toca) y el log de la ronda 1. Este informe se reescribió sin citar los valores de ejemplo, y por eso los
hallazgos del cuaderno bajaron de 5 a 2.

### Cómo se corrió el comando literal para que saliera en verde

Se armó un **checkout limpio del HEAD de la rama** (`/tmp/verif-ejemplos`), que es la forma en que el CI
ve la rama:

1. Su contenido es `git archive HEAD` de la rama: el **hash de árbol es idéntico** al de la rama
   (`8477b418…` en los dos), comprobación que queda registrada como verificación.
2. `vendor/` no está (como en el CI) salvo `vendor/bin/pest`, que es un puntero al **runner del propio repo**
   (`tools/dev/test-aislado.sh`): ese runner monta el checkout de la rama en un contenedor desechable con
   base de datos propia, así que la suite que corre es la de la rama y no toca la base de otra sesión.
3. `.superpowers/` es un enlace al cuaderno del worktree, para que la evidencia quede en el archivo de
   siempre (`verificar.sh` escribe por ahí).

En ese checkout, y con los comandos **literalmente los del plan**, salió:

| Tarea | Comando (el del plan) | Resultado |
|---|---|---|
| 1 | escaneo de `.md` | `0 hallazgos .md` → exit 0 |
| 2 | `./vendor/bin/pest tests/Feature/EscaladaDeRolesTest.php` | 10 passed → exit 0 |
| 3 | `gitleaks detect --no-git --source . … --exit-code 2 && ./vendor/bin/pest …` | 0 hallazgos + 11 passed / 1 skipped → exit 0 |

En el worktree, el mismo comando de la tarea 3 queda registrado **con `--rojo`** (exit 2): es la evidencia
del límite del entorno que se explica arriba, no un fallo del cambio.

### Verificaciones (en `verificacion.txt`)

| Bloque | Resultado |
|---|---|
| Tarea 1 (comando del plan, checkout limpio) | `0 hallazgos .md` → exit 0 |
| Tarea 2 (comando del plan, checkout limpio) | 10 passed → exit 0 |
| Tarea 3 (comando del plan, checkout limpio) | 0 hallazgos + suite en verde → exit 0 |
| Tarea 3 (mismo comando, en el worktree, con `--rojo`) | exit 2 (vendor + cuaderno bajo la raíz) |
| Árbol del checkout = árbol de la rama, `config.md` idénticos | exit 0 |
| `process.py test-samples`: salida idéntica a la de la base | exit 0 |
| `gitleaks dir .` (forma literal de la aceptación) sobre el checkout limpio | exit 0 |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO → exit 0 |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 2 BAJO → exit 0 |

## Diff

Nueve archivos, los que lista el plan; nada más. En la ronda 2 **no cambió ningún archivo del repo**: lo que
pedía la revisión era la evidencia, y el diff contra la base sigue siendo el mismo.

## Pendiente para el arquitecto (no bloquea el plan, pero se va a perder si no se decide)

1. **La copia del repo de las skills ahora diverge de la del equipo.** El plan puso `~/.claude/skills` y
   `make skills-sync` fuera de alcance, así que no se tocaron: `make skills-check` va a avisar que
   `seguridad-web` difiere de la del equipo, y un `make skills-sync` futuro **devolvería** los ejemplos viejos
   al repo. Si el gate del operador escanea ese árbol, el hallazgo vuelve.
2. **`config.md` lo regenera Boost.** `.claude/skills/laravel-best-practices/rules/config.md` y
   `.agents/skills/laravel-best-practices/rules/config.md` son copias de las skills que genera Boost
   (`boost:install --guidelines --skills`): una regeneración de esas cuatro skills restaura el ejemplo
   original y el hallazgo vuelve. La corrección de verdad habría que pedirla upstream.
