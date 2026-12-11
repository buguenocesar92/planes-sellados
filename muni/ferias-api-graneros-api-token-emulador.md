# ferias-api-graneros — api-token-emulador (tokens del emulador de Auth y pila de demostración)

Rama `hotfix/claude-token-emulador-20261109` · worktree `~/Dev/muni/.worktrees/api-token-emulador-20261109` ·
base `c2be429` (`origin/main`) · plan `.superpowers/minimax/api-token-emulador/plan.md` (sellado).

**Revisión del arquitecto: APROBADO** (Codex, ronda 4, sobre el árbol final). Queda **provisional**:
el diff cae en zona sensible (`docker-compose.demo.yml`, `IdTokenDeEmulador.php` y
`FIREBASE_CREDENTIALS` en `.env.example`), así que la segunda opinión la da otro arquitecto.
Sin push ni merge: el plan los deja fuera de alcance.

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | `IdTokenDeEmulador`: otra implementación del verificador inyectado por contenedor, sólo en local | `74d0b88` |
| 1 | Los claims salen de la cuenta que devuelve el emulador, no del cuerpo sin firma | `3d74c47` |
| 2 | Pila de demostración: emuladores, API, worker con cola en Redis, MariaDB, Mailpit | `85c3880` |
| 2 | Los archivos de la demo con permisos fijos y explicados | `51102f4` |
| 2 | La configuración entra por variable de entorno: el `.env.demo` puede quedar en 600 | `48bd975` |
| 1 (ronda 3) | El intercambio de token con el emulador, de punta a punta | `1c4e597` |
| 2 (ronda 3) | Con un proyecto propio, la API y el emulador hablan del mismo | `2b5044f` |
| 2 (ronda 3) | El comentario del `env_file` no se come al generar el archivo | `8696b30` |

## La ronda 3 (corrección de la revisión 3)

La revisión 3 no encontró fallos: encontró dos **carencias de cobertura**, y las dos están
resueltas con pruebas que se comprobaron detectando la regresión (revirtiendo el producto y
viendo que la prueba nueva se ponía en rojo).

| Hallazgo | Cómo quedó |
| --- | --- |
| La prueba del compose sólo miraba el proyecto de demostración y su ausencia: nunca se probaba un `FIREBASE_PROJECT_ID` propio | La prueba genera la configuración con `demo-mi-caso`, levanta el compose en un directorio propio y comprueba que la API, el worker y el emulador reciben ese proyecto. Con el proyecto escrito a mano en el compose, la prueba nueva falla |
| El test del emulador sólo verificaba el tipo del binding, no que la API aceptara el token | Ahora el token sin firma se intercambia contra `/api/v1/auth/exchange` con los dos emuladores configurados y el lookup falsificado: respuesta 200, usuario y token Sanctum que sirve para trabajar. Con la puerta cerrada (sin emulador de Firestore) la sesión no abre, y con el segundo factor exigido tampoco |

Dos cosas que salieron de paso y que quedan anotadas:

- **El token del emulador no puede demostrar un segundo factor** (va sin firma), así que el
  intercambio con la exigencia de MFA encendida responde 403 `mfa_requerida`. La pila de
  demostración apaga esa exigencia (`FERIAS_EXIGIR_MFA_API=false`); el sistema real la deja
  encendida. El test nuevo deja las dos cosas escritas, para que nadie lea el 200 como si el
  emulador probara el segundo factor.
- **El heredoc del `.env.demo` no va entre comillas**, así que los acentos graves del comentario
  se leían como sustitución de comandos: bash buscaba un comando llamado `env_file` y el archivo
  generado quedaba con el comentario cortado (con un error en stderr en cada corrida). Se
  escapan.

## El diagnóstico

`app/Ferias/Firebase/IdTokenJwks.php` rechaza los ID tokens del emulador de Firebase Auth (el
emulador los firma con «alg none»): la API no se podía probar de punta a punta contra emuladores, y
la e2e del panel usaba una API simulada (`venta-puestos/app/e2e/apiSimulada.mjs`).

## Las decisiones

- **Sin patrón de diseño.** El plan lo evaluó y decidió que no: es otra implementación del
  verificador que ya se inyecta por contenedor. No se introdujo ninguno.
- **La puerta del emulador es angosta.** `IdTokenDeEmulador` sólo se usa si `APP_ENV=local`, si hay
  `FIREBASE_AUTH_EMULATOR_HOST` y `FIRESTORE_EMULATOR_HOST`, y si los dos hosts son locales
  (`127.0.0.1`, `localhost` o `firebase`). En cualquier otro caso manda `IdTokenJwks`.
  `ArranqueDeProduccion` corta el arranque si la configuración del emulador aparece fuera del
  desarrollo.
- **El cuerpo del token no decide nada.** Con el emulador activo, el token se le pregunta al propio
  emulador con `accounts:lookup`: los claims (uid, proveedor, hora de ingreso) salen de su
  respuesta. Del cuerpo sólo se lee lo que aprieta: que sea de este proyecto y que no esté vencido.
  El claim del segundo factor no se propaga: con un token sin firma no se puede dar esa prueba, y el
  intercambio de token del panel sigue pidiéndola.
- **La configuración de la demo entra por variable.** El `.env.demo` se montaba en los contenedores
  y, como un archivo montado conserva el dueño del host, tenía que quedar con permisos abiertos
  para todo el que esté en la máquina. Ahora el compose lo lee en la máquina de quien lo levanta y
  se lo pasa a los contenedores como variables (`env_file`), así que el archivo puede quedar en 600.
  La clave de la base viaja por `MARIADB_PASSWORD`, en el mismo archivo, para que la app y la base
  hablen con la misma y el compose no lleve ninguna clave escrita.

## Verificación

| Comando | Resultado |
| --- | --- |
| `./vendor/bin/pest tests/Feature/Ferias/IdTokenEmuladorTest.php` (rojo, antes del código) | 25 tests fallan: la clase no existe |
| `./vendor/bin/pest tests/Feature/Ferias tests/Unit` | verde |
| `bash tests/despliegue/demo-compose.sh` | 29 comprobaciones en verde (antes eran 28) |
| `./vendor/bin/pest` (suite completa) | 311 pasan, 2.803 avisos, 1 omitido |
| `./vendor/bin/phpstan analyse --memory-limit=2G` | sin errores |
| `./vendor/bin/pint --test` | `{"tool":"pint","result":"passed"}` |
| `red-team-fuzzer .` | 0 ALTO (con avisos MEDIOS preexistentes, que no cambian el código de salida) |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO (BAJOS heurísticos, que no bloquean) |

Los dos escáneres se corrieron dos veces: con `--base c2be429` (la base del plan, para escanear
exactamente el diff del plan) y sin `--base` (el comando tal cual lo pide el plan, que además alcanza
el desfase entre `develop` y `main`). Los dos con salida 0. En la ronda 3 se volvieron a correr
sobre el árbol final, después de los commits.

## El entorno, para que la próxima corrida no tropiece

- **PHP 8.5 con extensiones.** El `php` del PATH es 8.4 y el proyecto exige 8.5 (el platform_check de
  Composer corta). El 8.5 del host no trae `dom`/`xml`/`mbstring`/`zip`: se usan con
  `PHP_INI_SCAN_DIR=/etc/php/8.5/cli/conf.d:/tmp/php85-ext/conf.d` (las extensiones ya están
  descomprimidas en `/tmp/php85-ext`). Sin DOM, PHPUnit no puede ni leer su XML.
- **Base de datos.** Sin archivo de configuración en el worktree, la suite cae en SQLite y las
  migraciones usan funciones de MySQL (`REGEXP_REPLACE`): hay que correrla contra MariaDB. Se usó el
  contenedor `pest-token-emulador-db` (el de la ronda anterior, publicado en `127.0.0.1:3313`), con
  `DB_CONNECTION=mariadb`, `DB_DATABASE=sistema_test` y `APP_ENV=testing` (sin `APP_ENV=testing`, el
  arranque de Laravel corta porque la contraseña de la base sigue siendo la del ejemplo y PHPStan
  tampoco puede arrancar).
- **Otra sesión corriendo la misma suite.** El `afterEach` de `HookPreCommitConPhpExcluidoTest`
  borra `/tmp/hook-pre-commit-*`: si otra sesión corre ese test a la vez, borra el directorio
  temporal del test en curso y salen 4 fallos que no son del código. Con `TMPDIR` privado, la suite
  completa pasa.

## Lo que no se hizo

- Push, PR, merge y despliegue: fuera de alcance en el plan.
- La segunda opinión (`confirmar`): se volvió a pedir y no se pudo obtener. Copilot está sin cuota
  (`copilot-gpt-6.1-sol`, con 30 min de enfriamiento) y Gemini no ve repos municipales (veto de la
  skill), así que en esta sesión no queda nadie en la cadena. Es una limitación de cuota, no del
  plan: la aprobación de Codex (ronda 4) queda en la cola, pendiente de que la dé otro arquitecto.
