# Reporte — registro-21719 · Registro de Actividades de Tratamiento (Ley 21.719)

Rama `feature/registro-21719` (desde `origin/develop` a62d497). Entidad: Hefesto. Nada municipal.

## Qué hay en el repo

| Archivo | Qué es |
|---|---|
| `app/Privacidad/Registro/Tratamiento.php` | El atributo `#[Tratamiento]`: qué se le hace a un grupo de columnas personales |
| `app/Privacidad/Registro/BaseDeLicitud.php` | Enum de bases de licitud (6 casos, conjunto cerrado) |
| `app/Privacidad/Registro/FormatoDeDato.php` | Enum de formatos (6 casos). Opcional: nunca se deduce, no es faltante |
| `app/Privacidad/Registro/GeneradorDeRegistro.php` | Lee los modelos por reflexión y arma el registro. No toca la base |
| `app/Privacidad/Registro/RegistroEnMarkdown.php` | El documento que se lee: tabla de actividades y lista de faltantes |
| `app/Console/Commands/RegistroTratamiento.php` | `php artisan registro:tratamiento [--estricto] [--formato=json\|md\|ambos]` |
| `app/Models/Persona.php`, `app/Models/User.php` | Declaran sus columnas personales de fábrica (sólo `use` + atributos + comentario) |
| `tests/Feature/RegistroTratamientoTest.php` | Adjunto de copia literal (16 casos) |
| `tests/Feature/RegistroTratamientoDeFabricaTest.php` | Adjunto de copia literal (3 casos) |
| `tests/Feature/RegistroTratamientoSalidaSeguraTest.php` | Prueba propia: la salida no puede salirse del proyecto por enlace simbólico |
| `tests/Fixtures/RegistroTratamiento*/` | Seis fixtures de copia literal (sólo metadata ficticia, ningún dato real) |

**Sin patrón de diseño**, como decidió el arquitecto: es un lector por reflexión y dos serializadores
(JSON y Markdown) sin tres variantes reales ni acoplamiento probado. Un Strategy/Builder sería patternitis.

## Esta ronda: re-registro de la evidencia

El plan se re-selló (commit `2afc42b`) después del hallazgo de la revisión 1: el comando **acotado** de
PHPStan de la Tarea 1 no puede salir en verde con `phpstan.neon` intacto, porque al recibir un directorio
PHPStan reporta como error el silencio no casado del preset `inertia-react` (`phpstan.neon:117-120`), que no
tiene relación con esta tarea. El plan ahora manda el **análisis completo** y deja `phpstan.neon` sin tocar.

El código ya existía (rounds anteriores) y el paso `--rojo` ya no aplica: su evidencia quedó archivada en
`verificacion-ronda1.txt` (histórico, no se edita). Esta ronda **volvió a registrar con `verificar.sh` todas
las verificaciones de las Tareas 1, 2 y final sobre el estado actual**. No se cambió código.

## Verificaciones (todas con `verificar.sh`, código de salida real en `verificacion.txt`)

| Tarea | Comando | Exit |
|---|---|---|
| 1 | `pest tests/Feature/RegistroTratamientoTest.php` | 0 (16 passed) |
| 1 | `pest tests/Feature/RegistroTratamientoTest.php tests/Feature/EncryptedSeguroTest.php` | 0 (31 passed) |
| 1 | `phpstan analyse --memory-limit=2G --no-progress` (completo) | 0 (`[OK] No errors`) |
| 1 | `pint --test app/Privacidad/Registro app/Console/Commands/RegistroTratamiento.php` | 0 (passed) |
| 2 | `pest tests/Feature/RegistroTratamientoDeFabricaTest.php` | 0 (3 passed) |
| 2 | `pest ...DeFabricaTest ...PersonaTest ...PersonaTitularDeDatosTest` | 0 (21 passed) |
| 2 | `phpstan analyse ... app/Models/Persona.php app/Models/User.php` | 0 (`[OK] No errors`) |
| 2 | `pint --test app/Models/Persona.php app/Models/User.php` | 0 (passed) |
| 2 | `pest ...RegistroTratamientoTest ...SalidaSeguraTest ...DeFabricaTest` | 0 (21 passed) |
| final | `pest ...RegistroTratamientoTest ...DeFabricaTest ...EncryptedSeguroTest` | 0 (34 passed) |
| final | `pest tests/Feature/RegistroTratamientoSalidaSeguraTest.php` | 0 (2 passed) |
| final | `phpstan analyse --memory-limit=2G --no-progress` (completo) | 0 (`[OK] No errors`) |
| final | `pint --test app tests/Feature/... tests/Fixtures` | 0 (passed) |
| final | 8 × `cmp` contra los adjuntos | 0 en los ocho |
| final | `red-team-fuzzer .` | 0 (0 ALTO, 0 MEDIO) |
| final | `universal-pattern-detector --with-semgrep .` | 0 (0 ALTO, 0 MEDIO, 1 BAJO) |
| final | `pest --compact` (suite completa, control de regresión) | 0 (1497 passed, 2 risky, 8 skipped) |

`comprobar-entrega.sh` sobre este plan: **salida 0, sin motivos**.

## El único hallazgo que queda, y por qué no se toca

`universal-pattern-detector` marca un **BAJO**: «Lista Larga de Parámetros» en el constructor de
`#[Tratamiento]` (8 parámetros; el umbral del escáner es 5). No se puede cambiar:

- El constructor es el **contrato exacto** que fija el plan, con esos ocho parámetros y esos nombres.
- Los fixtures que lo llaman con argumentos con nombre (`categoria:`, `finalidad:`, `formato:`) son
  adjuntos de copia literal que el plan compara con `cmp`: un DTO o un Builder los rompería.
- El plan ya lo anticipa y decidió que la solución **no amerita patrón**; un Builder sería patternitis.

Un hallazgo BAJO con `ajuste: SÍ conviene` pero con el contrato ya decidido por el arquitecto queda anotado
y no se sigue.

## Comprobación funcional con los modelos reales

`php artisan registro:tratamiento --salida=storage/framework/testing/registro-demo` (escritura temporal,
borrada después):

- 15 actividades (12 de `Persona`, 3 de `User`), 15 sin declarar por completo — cada columna con
  `categoria` y el resto en `FALTA`, como manda la spec §4.
- Sin `--estricto`: salida **0** con el aviso de las 15 columnas.
- Con `--estricto`: salida **1** — la compuerta funcionando, no un defecto: la finalidad y la base de
  licitud dependen de cada sistema y las declara quien integra.
- El JSON sale con las claves en el orden del contrato (`version`, `generado_en`, `actividades`,
  `faltantes`) y cada actividad con las diez claves en su orden; el Markdown con la tabla y la lista de
  faltantes. Sólo metadata: ningún valor de dato.

## Nota de entorno

El `.env` de este worktree está **vacío** (0 bytes) y así queda: los ficheros de entorno no se tocan con
herramientas de fichero ni desde el shell (hook `guard-env-archivos.sh`). La suite que cifra
(`tests/Feature/EncryptedSeguroTest.php`) necesita `APP_KEY`, así que los comandos de `pest` que la incluyen
se corrieron con la clave efímera exportada en el entorno:

```
APP_KEY="$(cat /tmp/reg21719-appkey)" php -d memory_limit=1G ./vendor/bin/pest ...
```

La clave vive en `/tmp`, **fuera del repositorio**, y no aparece en ningún archivo del proyecto. El `.env`
queda vacío y ningún secreto quedó escrito.

La base de las pruebas es el contenedor aislado de esta tarea (`reg21719db`, MariaDB 11, puerto 3306 del
host) con la base `sistema_test`; no se tocó ninguna base de otra sesión.

### Un fallo de la suite completa que NO era del cambio

La primera corrida de la suite completa dio **1496 passed, 1 failed**: `tests/Feature/SaludDelSistemaTest.php:100`
—«no expone contraseñas ni claves en la pantalla». El diagnóstico:

- La aserción es `->not->toContain((string) config('database.connections.mysql.password'))`. Con el `.env`
  vacío, esa contraseña es `''`, y `str_contains($texto, '')` es **siempre** cierto: la aserción es
  imposible de cumplir, diga lo que diga el contenido.
- El test y `app/Support/SaludDelSistema.php` **no están en el diff** de esta tarea (17 archivos, ninguno
  de ellos ésos), y el `.env` quedó vacío como estaba.
- Comprobación: con las credenciales reales del contenedor (usuario `sistema`, contraseña no vacía) ese mismo
  test pasa. La suite completa con esas credenciales queda **1497 passed, 0 failed** (2 risky, 8 skipped),
  registrado en `verificacion.txt` como verificación `final`.

O sea: el fallo era del entorno (una contraseña vacía hace vacuo un test que busca una contraseña), no del
código de esta tarea.

## Fuera de alcance, respetado

CI del proyecto generado, integración con `graduar`, `./scaffold` (generador/), `bootstrap/app.php`,
`CHANGELOG.md`, README y catálogo de presets; los carriles paralelos (observabilidad, wcag-ci,
propagación); llenar finalidad o base de licitud de `Persona`/`User`; PDF; panel Filament para editar el
registro; lectura del motor declarativo. Push, PR y merge: **no ejecutados** (el plan los deja fuera).

## Tarea 3 (ronda 3)

`--salida` acepta una ruta `.json` y escribe solo ese archivo (con `--formato=md` es `INVALID`). Mismas
validaciones que la carpeta. Test sellado idéntico (`cmp` 0): 10 casos en verde; PHPStan, Pint, escáneres en 0.
`EncryptedSeguroTest` necesita base: se corrió con `tools/dev/test-aislado.sh` (34 pasan). `reporte.md` y
`verificacion.txt` quedan fuera del índice; `git commit --only` los re-agregó dos veces y se retiraron con commit de índice.

## Ronda 4 (revisión 1)

La revisión 1 rechazó por la última marca roja (exit 2) del comando literal de la verificación final: `EncryptedSeguroTest` necesita `APP_KEY` y base, y el `.env` del worktree está vacío. No había cambio de código que corregir. Se repitió el mismo comando, sin alterarlo, con `APP_KEY` y `DB_*` efímeros por entorno (nada escrito en el repo): 34 pasan, exit 0.
