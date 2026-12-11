# Reporte — `propagacion-fix` (ronda de corrección)

Rama `feature/propagacion`, worktree `/home/cesar/ai-worktrees/hefesto-propagacion`. Base de la ronda: `9887789`.

## Qué pedía la revisión

`revision-1.md` salió con **CAMBIOS** por dos motivos: no había ningún cambio desde la base y faltaba
`verificacion.txt` con la salida real de los comandos. Esta ronda implementa el plan entero (que estaba sin
construir) y deja la evidencia registrada.

## Tarea 1 — el push usa el token de la cuenta de `--cuenta`

`generador/Propagacion/PublicadorGh.php`:

- El remoto `origin` se comprueba **antes** de pedir el token: `git remote get-url --push origin` con la misma
  configuración del push; si falla, sale vacío o no empieza por el origen permitido (con barra final, para que
  `https://github.com.malo.example/` no pase), se lanza `ErrorDePropagacion` con la palabra `origin` y no se pide
  ninguna credencial ni se empuja.
- La configuración es sólo de ese proceso (`-c`): el ssh de github.com se reescribe a https, se vacía la lista de
  ayudantes de credenciales (`credential.helper=`) y queda sólo el ayudante propio, que lee `GH_TOKEN` del entorno
  (`PublicadorGh::AYUDANTE`). Con eso, la credencial que tenga configurada el proyecto no gana.
- El push lleva el token en su entorno (`GH_TOKEN`), con `GIT_ASKPASS=false` y `SSH_ASKPASS=false` para que un
  rechazo de credenciales no deje a git esperando una ventana. El token no va en `argv`, ni en la URL del remoto, ni
  en `.git/config`, ni en un mensaje de error (`sinToken()` lo reemplaza por `[token]`).

Tests: `tests/Generador/Propagacion/PublicadorEmpujaConLaCuentaTest.php` (copia literal del adjunto) y las tres
construcciones de `RegeneradorYPublicadorTest.php` (su remoto es local: ahora hay que permitirlo explícitamente con
el tercer argumento del constructor).

## Tarea 2 — deshacer borra lo que la propagación creó, y nada más

`generador/Propagacion/RepositorioGit.php` y `generador/Consola/ComandoUpgrade.php`:

- `descartarCambios(array $creadas = [])` sigue con `reset --hard` + `clean -fdq` (**sin `-x`**: con `-x` se
  borrarían el `.env` y el `vendor/` del proyecto) y después borra una por una las rutas que la propagación creó.
- Cada ruta se borra sólo si es relativa y sin `..`, `.` ni segmentos vacíos, no entra en `.git`, no pasa por un
  enlace simbólico, existe como archivo o enlace, y **no está versionada** (`ls-files --error-unmatch` sale 1;
  con cualquier otro código no se borra). Después se quitan los directorios que quedaron vacíos, de adentro hacia
  afuera, sin llegar a la raíz del proyecto.
- `ComandoUpgrade::aplicar` le entrega a `deshacer` las rutas con `Accion::Crear` del plan (por construcción no
  existían en el proyecto).

Tests: `tests/Generador/Propagacion/DeshacerNoDejaRestosTest.php` (copia literal del adjunto).

## Verificación

Todo en `verificacion.txt`, con su código de salida real:

| Tarea | Comando | Resultado |
|---|---|---|
| 1 (rojo) | `pest PublicadorEmpujaConLaCuentaTest` | exit 1 — 10 fallan de 11 |
| 1 | `pest PublicadorEmpujaConLaCuentaTest RegeneradorYPublicadorTest` | exit 0 — 19 pruebas |
| 2 (rojo) | `pest DeshacerNoDejaRestosTest` | exit 1 — 3 fallan de 4 |
| 2 | `pest DeshacerNoDejaRestosTest ComandoUpgradePropagaTest ComandoUpgradeEnlacesTest` | exit 0 — 19 pruebas |
| final | `pest tests/Generador/Propagacion` | exit 0 — 57 pruebas |
| final | `pest tests/Generador` | exit 0 — 648 pruebas (suite entera del generador) |
| final | `phpstan analyse --memory-limit=2G` | exit 0 — sin errores (nivel 8) |
| final | `pint --test generador/Propagacion generador/Consola/ComandoUpgrade.php tests/Generador/Propagacion` | exit 0 |
| final | `red-team-fuzzer .` | exit 0 — 0 alto, 0 medio |
| final | `universal-pattern-detector --with-semgrep .` | exit 0 — 0 alto, 0 medio, 6 bajo |
| final | `cmp` de los dos adjuntos contra los tests | exit 0 — copias literales |

Los `!` que salen en las pruebas son avisos del entorno: este worktree no tiene `.env` (el `dotenv` lo pide al
arrancar la suite). No son fallos.

## Lo que decide el arquitecto y no se tocó

`universal-pattern-detector` deja 6 hallazgos **BAJO** (salida 0): cinco son preexistentes del carril
(`ComandoUpgrade` con 520 líneas, `propagar` con 60, `aplicar` con 6 parámetros, `Propagador::aplicar` con 3 ramas
del `match`, `Propagador::decidir` con 64) y el sexto es `PublicadorGh::publicar` con 57 líneas, que el plan
prescribe tal cual (el orden de los pasos dentro de `publicar` es parte del contrato). El plan decidió que la
solución **no amerita un patrón de diseño**: son dos arreglos de causa en dos métodos existentes. No se introduce
ninguno.

## Fuera de alcance (según el plan)

`git add` que rechaza una ruta ignorada sigue haciendo fallar la propagación (decisión de producto aparte);
`gh pr create` con alias ssh o GitHub Enterprise; `ComandoAdd.php:141`; los filtros `clean/smudge`; y cualquier
push, PR o merge de esta rama.
