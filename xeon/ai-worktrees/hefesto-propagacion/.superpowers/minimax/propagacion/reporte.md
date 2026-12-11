# Reporte — carril `propagacion` (ronda de corrección de la revisión 4)

Rama `feature/propagacion` en `/home/cesar/ai-worktrees/hefesto-propagacion`. Todo commiteado, sin push.

## Qué pedía la revisión 4

`revision-4.md` pidió un solo cambio, sobre el rollback:

> El rollback no restaura siempre el estado original: si falla la escritura después de crear directorios ignorados,
> la ausencia del archivo hace que se salga sin limpiarlos; si el archivo sí se escribió, `quitarDirectoriosVacios()`
> puede borrar directorios vacíos que ya existían antes de la propagación. Registra qué directorios creó esta
> operación y elimina únicamente esos, incluso si el archivo nunca llegó a existir. Añade pruebas que comprueben ambos
> casos y que se preserven los directorios ignorados preexistentes.

Al verificar el cierre salió un segundo problema, que no estaba en la revisión pero es un criterio de aceptación del
plan: el `cmp` de los tests de aceptación estaba en rojo (ver «El test de aceptación volvió a ser copia literal»).

## Qué se cambió en esta ronda

### 1. El rollback borra sólo lo que la propagación creó (lo que pedía la revisión)

| Archivo | Cambio |
|---|---|
| `generador/Propagacion/Propagador.php` | Anota los directorios que creó (los que no existían) y los archivos que el proyecto no tenía. Los directorios se crean nivel por nivel para saber exactamente cuáles son nuevos. |
| `generador/Propagacion/RepositorioGit.php` | `descartarCambios()` recibe los directorios creados y quita sólo ésos, de adentro hacia afuera y sólo si quedaron vacíos. `quitarDirectoriosVacios()` (que borraba cualquier directorio vacío que encontrara de camino, aunque fuera del proyecto) desapareció. |
| `generador/Consola/ComandoUpgrade.php` | El `Propagador` que aplica el plan se conserva para saber qué creó; `deshacer()` usa su registro en vez de derivarlo del plan. Se borró `rutasCreadas()`. |

Con esto:
- Un directorio ignorado del proyecto que estaba vacío **se conserva** (antes `quitarDirectoriosVacios()` lo borraba).
- Un directorio que creó la propagación **se borra aunque el archivo nunca llegara a existir** (antes `borrarCreada()`
  salía con la ausencia del archivo y no limpiaba nada).
- El error de `unlink()` ya no interrumpe la limpieza: la comprobación del resultado se quitó porque ya no había nada
  detrás.

### 2. El test de aceptación volvió a ser copia literal (criterio del plan)

El carril anterior (`propagacion-fix`) añadió la regla «el `origin` tiene que ser de github.com» y, para que pasara su
test, **editó el test de aceptación** `RegeneradorYPublicadorTest.php`: le pasó el origen permitido a mano. El plan dice
en tres lugares que los tests de aceptación son copia literal de los adjuntos (`cmp` en la verificación final, «no se
editan») y que en el test de aceptación «`origin` es un bare local». Con la edición, el `cmp` quedó en rojo y el
criterio de aceptación se incumplía.

La resolución no fue relajar el plan, sino la regla: **un remoto local (una ruta del disco) también vale**, pero sin
credencial. Los remotos de red siguen sin valer si no son de github.com. Con eso el test de aceptación vuelve a ser la
copia literal del adjunto y pasa sin modificarse.

Se actualizó el test del carril anterior (`PublicadorEmpujaConLaCuentaTest`, que no es de aceptación): el caso «ruta
local» sale de la lista de rechazados y se vuelve un caso positivo («un remoto local vale, pero sin credencial»), y se
agrega el caso «`file://` con host» a los rechazados.

### 3. El remoto local no recibe ninguna credencial (hallazgo del escáner de seguridad)

La revisión de seguridad del hook marcó como MEDIUM el haber ampliado los orígenes permitidos: un repositorio bare
local puede tener hooks (`pre-receive`, `update`, `post-receive`) que **se ejecutan con el entorno del push**, así que
el token de la cuenta podía filtrarse a un remoto local controlado por otro usuario del equipo. La objeción es
correcta: «el push no sale a la red» no basta, porque los hooks del remoto hacen de puente.

Lo que quedó:

- El push a un remoto local corre con un **entorno sin credenciales**: se vacían las variables cuyo nombre parece una
  credencial (token, secret, password, key, auth) y los ayudantes `GIT_ASKPASS`/`SSH_ASKPASS`. La cuenta tampoco
  entra: el token de `--cuenta` queda sólo para el `gh pr create`, que sí habla con github.com.
- El push a un remoto local no lleva el ayudante de credenciales en su configuración.
- `file://` con host (`file://servidor/ruta`) se rechaza: no es local.

Tests: el caso local comprueba que el push **no** lleva el token (`PUSH_GH_TOKEN=` vacío y el log del git sin el token)
y que la rama llega al remoto; el caso «`file://` con host» comprueba que se rechaza.

**Límite conocido y anotado**: un hook de un remoto local corre con los permisos de quien empuja, así que puede leer
los archivos de ese usuario (por ejemplo el almacén de credenciales de `gh`). Eso no lo arregla este código: es
inherente a que git empuje a una ruta. La alternativa —rechazar todo origen que no sea github.com— es incompatible
con el test de aceptación del plan, cuyo `origin` es un bare local; si el arquitecto prefiere esa regla, el cambio es
una línea en `comprobarOrigen()` y una adaptación del adjunto.

## Verificaciones (todas con código de salida 0 en `verificacion.txt`)

| Tarea | Comando | Resultado |
|---|---|---|
| 4 (rojo) | `pest …/DeshacerNoDejaRestosTest.php` | 4 tests en rojo: los directorios no se limpian y el preexistente se borra |
| 4 | `pest …/DeshacerNoDejaRestosTest.php` | 8 tests |
| 5 | `pest tests/Generador/Propagacion` | 61 tests |
| final | `pest tests/Generador --exclude-group lento` (por `carga-segura`) | 650 warnings, 1 risky, 6084 aserciones |
| final | `phpstan analyse --memory-limit=2G` | sin errores (nivel 8) |
| final | `pint --test …` | pasa |
| final | `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| final | `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 7 BAJO |
| final | `cmp` de los tres tests contra los adjuntos | idénticos |

La compuerta de entrega (`comprobar-entrega.sh`) sale con 0.

## Tests nuevos (no tocan los de aceptación, que son copia literal)

En `tests/Generador/Propagacion/DeshacerNoDejaRestosTest.php`:

1. «borra los directorios que creó la propagación aunque el archivo nunca llegara a existir».
2. «conserva los directorios ignorados que ya existían antes de la propagación».
3. «el propagador apunta los directorios que creó y los archivos que no existían».
4. «si la propagación falla, los directorios ignorados que ya existían quedan como estaban» (a nivel de comando).

## Lo que queda anotado (no bloquea)

- Los 7 BAJO del escáner de patrones: 5 son los de antes y 2 son nuevos — el `Propagador` pasó los 350 líneas (410) y
  el escáner lo marca como «Clase Diosa», y el `PublicadorGh::publicar` pasó los 50 líneas (57) cuando el carril
  anterior le añadió la comprobación del `origin`. Los dos chocan con la decisión del arquitecto («no amerita
  patrón») y no se tocan.
- El `risky` de la suite final es anterior a esta ronda (ya estaba en las corridas de la ronda 1) y no está en la
  carpeta de propagación.
- La suite final es **flaky** en un test que no es de este carril: `UsarPaqueteCompartidoOrdenaImportsTest` («ordena
  como Pint cuando un nombre lleva un dígito…») falla si otra corrida borra su directorio temporal mientras el test
  corre. El `afterEach` de ese archivo borra con un glob `/tmp/scaffold-imports-*`, así que cualquier otra sesión que
  pase por el mismo `/tmp` (en la corrida de esta vuelta había otra sesión con su suite en un worktree hermano) se lo
  lleva. Falló una vez y pasó en las corridas siguientes; el archivo no lo toca este carril.
- Los `warnings` (651) son del entorno de este worktree, no del cambio: el worktree no tiene `.env` y Laravel avisa al
  leerlo. En el contenedor de `make test` no aparecen.
- **Un hueco del rollback que el plan no cubría y esta ronda no arregla**: si la propagación actualiza un archivo que el
  proyecto tiene pero git no versiona (por ejemplo, un archivo del scaffold que el proyecto ignoró), `git reset --hard`
  no puede devolver el contenido anterior. Es el mismo caso que el de los directorios, pero del contenido del archivo.
  No se tocó porque el plan no lo pide y el arreglo (guardar una copia del original) cambiaría el contrato de `aplicar()`.
- No se ejecutó nada contra GitHub: el código de `--pr` existe y está probado con dobles, pero no se abrió ningún PR.

## Preguntas para César (siguen abiertas)

Las cinco de la spec (`docs/superpowers/specs/2026-11-28-propagacion-design.md`) no se respondieron: la más urgente es
la 4, «¿prefieres quedar parado en `scaffold/upgrade-*`?». El plan dejó al usuario en su rama original.
