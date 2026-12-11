# filament-layout — informe de construcción (Tarea 1 + Final 1 del plan v4)

Rama `bugfix/claude-laravel-13441-20261128`, worktree `/home/cesar/ai-worktrees/discapacidad-graneros-laravel`.
Base `6bb1cab` → commit `0189ab8`. **Solo local:** sin push, sin PR (los publica el arquitecto).

Evidencia completa en `verificacion.txt` (cada comando con su código de salida real). La compuerta de entrega
(`comprobar-entrega.sh`) da **0**: sin motivos.

## Qué se hizo

| Paso | Estado | Evidencia |
|---|---|---|
| Tarea 1 · Paso 0 (precondiciones) | 5/5 + línea base de PHPStan | `exit=0` |
| Tarea 1 · Paso 1 (pruebas) | 2 archivos, 9 pruebas en total | — |
| Tarea 1 · Paso 2 (rojo) | `Tests:    2 failed, 7 passed` | `rojo=1 exit=1` |
| Tarea 1 · Paso 3 (copia) | `cmp` idéntico, sha256 `fb1f134a…` | `exit=0` |
| Tarea 1 · Paso 4 (ruta en la documentación) | 2 líneas de comentario | `exit=0` |
| Tarea 1 · Paso 5 (mutación) | `Tests:    4 failed, 5 passed` | `rojo=1 exit=1` |
| Tarea 1 · Paso 6 (pint) | `passed`, sin tocar nada | `exit=0` |
| Tarea 1 · Paso 7 (commit) | `0189ab8`, 4 rutas | — |
| Tarea 1 · verificaciones 1–7 | todas `exit=0` | `exit=0` × 7 |
| Final 1 (plan v4) | F1.0, F1.b, F1.c.1–F1.c.4 | `exit=0` × 6 |
| Final 1 · F1.a (imposible por entorno) | el error de BD ausente | `rojo=1 exit=1` |
| Final 2–3 (escáneres) | 0 ALTO, 0 MEDIO | `exit=0` × 2 |

El override es ahora copia exacta de `vendor/filament/filament/resources/views/components/layout/base.blade.php`
de **5.12.1** (`fb1f134a6d4cc424eb81f6b421a5c55f36fc9c4479a4333c53f1f77eef73ef65`), y el candado
`SHA256_DEL_LAYOUT_DE_FILAMENT` apunta a esa huella.

## Desviaciones del plan (con el motivo exacto)

### 1. El código de las pruebas del plan no podía pasar — `toContain` de Pest 4

El plan escribe las pruebas «tal cual», con mensajes como
`expect($contenido)->toContain('$cspNonce = Vite::cspNonce();', 'El override ya no toma el nonce…')`.

En Pest 4 la firma es `toContain(mixed ...$needles)` (`vendor/pestphp/pest/src/Mixins/Expectation.php:184`):
**no acepta mensaje de fallo**; todo argumento extra se toma como *needle* más. Consecuencia medida:

- la prueba estática del override fallaba SIEMPRE, porque el mensaje se buscaba dentro del archivo;
- las aserciones negativas de las variables CSS pasaban en vacío: `not->toContain($viejo, $mensaje)`
  afirma «no contiene el nombre viejo **ni** el mensaje», y el mensaje nunca está en el HTML.

Es decir: con el código literal, una prueba no podía quedar verde y otra era verde falsa.
Los `toBe`, `toBeEmpty` y `toMatch` sí aceptan mensaje (`toBe($expected, $message)`), y ahí no se tocó nada.

Corrección (3 aserciones, mismo sentido y mismo mensaje):

```php
expect(str_contains($contenido, '$cspNonce = Vite::cspNonce();'))->toBeTrue('…');
expect(str_contains($etiqueta, 'nonce="{{ $cspNonce }}"'))->toBeTrue('…');
expect(str_contains($html, $variable))->toBeTrue("Falta {$variable}: …");
expect(str_contains($html, $viejo))->toBeFalse("Sigue {$viejo}, …");
```

Con esa corrección el rojo da **exactamente las dos pruebas** que el plan predice (la tabla del plan dice que
la estática nueva debe ser verde sobre el override viejo: es el candado de regresión), y la mutación del
Paso 5 la hace fallar. Sin la corrección el rojo daba 3.

### 2. Comillas del comando de precondición (Paso 0)

`grep -qF "\"version\": \"v5.12.1\,"` — dentro de comillas dobles bash deja la barra invertida literal, así que
el patrón quedaba `\"version\": \"v5.12.1\,` y nunca coincidía. El **hecho** que se comprobaba era cierto
(filament/filament v5.12.1 en `composer.lock`); lo que estaba mal era el quoting del comando. Se registra con
`\"version\": \"v5.12.1\",` → `exit=0`.

### 3. El entorno de pruebas: sin archivo de entorno, sin `APP_KEY`, y el aviso de Dotenv

El worktree no tiene archivo de entorno (sólo las plantillas) y la política de la sesión no permite leer ni
escribir esos archivos. Sin `APP_KEY`, **95** de las pruebas de `tests/Feature/Seguridad/` morían con
`MissingAppKeyException` antes de tocar nada.

La clave se pasó por el entorno al contenedor (`env APP_KEY=… docker run … -e APP_KEY`), que es el mecanismo
que esa política pide. Pero eso dejaba otro efecto: Dotenv lee un archivo que no existe, PHP avisa, y PHPUnit
cuenta cada prueba que pasa como «warning» en vez de «passed» — el resumen decía `9 warnings` donde el plan
pide `9 passed`.

**Se corrigió sin tocar el código**, con la caché de configuración:

```
php artisan config:cache      # con el entorno de pruebas
```

`LoadEnvironmentVariables::bootstrap()` sale temprano cuando la configuración está cacheada
(`if ($this->app->configurationIsCached()) return;`), así que Dotenv no intenta leer nada y no hay aviso:
el resumen pasa a **`Tests:    9 passed (38 assertions)`**, el criterio literal del plan. El archivo queda en
`bootstrap/cache/config.php`, que está ignorado por `bootstrap/cache/.gitignore` ✓ (no ensucia el estado del
árbol) y **se borra al terminar** con `php artisan config:clear`, para que ninguna sesión herede una
configuración cocida con la clave y el socket de esta corrida.

El aviso, con `--display-warnings`, era éste (no era «el contenedor no puede leer un archivo»: el archivo no
existía):

```
file_get_contents(/home/cesar/ai-worktrees/discapacidad-graneros-laravel/.env): Failed to open stream: No such file or directory
  at vendor/vlucas/phpdotenv/src/Store/File/Reader.php:73
```

Origen: `Illuminate\Foundation\Bootstrap\LoadEnvironmentVariables::createDotenv()->safeLoad()` pide el archivo
de entorno del worktree, que no está (sólo están las plantillas). PHPUnit 12 convierte ese `warning` de PHP en
un *warning* de prueba, y por eso las pruebas que pasaban se contaban como «warning» y no como «passed».
Con la configuración cacheada, ese camino no se ejecuta.

### 4. Final 1 según el plan v4 (F1.0, F1.a, F1.b, F1.c.1–F1.c.4)

El arquitecto reescribió el Final 1 (plan v4) después de la revisión 3. Los pasos se ejecutaron **en orden y
copiados literalmente**:

| Paso | Qué se registra | Resultado |
|---|---|---|
| F1.0 | árbol limpio y HEAD en `0189ab8` | `exit=0` |
| F1.a | el comando literal del plan (`$P85` sobre toda la carpeta), que tiene que fallar | `rojo=1 exit=1`; el error es `SQLSTATE[HY000] [2002] No such file or directory` (la BD ausente) |
| F1.b | `$P85` literal sobre los 18 archivos que no necesitan BD ni `bash` | `exit=0`, `Tests:    99 passed (505 assertions)` |
| F1.c.1 | la imagen sustituta: PHP y `bash` | `exit=0`, `PHP de seguridad-graneros-app:latest = 8.5.12` y `/bin/bash` |
| F1.c.2 | MariaDB 11 desechable, sin red, con la receta de `ci-cd.yml:65-79` | `exit=0`, `MariaDB lista tras 5 intentos` |
| F1.c.3 | toda la carpeta `Seguridad` | `exit=0`, `Tests:    185 passed (1047 assertions)` |
| F1.c.4 | apagar la BD y dejar el árbol igual | `exit=0` (contenedor parado, socket borrado, árbol vacío, HEAD `0189ab8`) |

Un paso más, que el plan no enumera pero que la BD desechable necesita para que F1.c.3 pueda dar 185: tras
F1.c.2 hay que **migrar, generar los permisos de Shield y sembrar** la base, que es lo que hace el CI con esa
misma base (`ci-cd.yml:191-205`). Está registrado en el log con su salida y su código (`exit=0`).

La nota obligatoria del plan v4, copiada tal cual:

> Final 1 no puede correrse con `$P85` sobre toda la carpeta. La imagen `php2shell-8.5.12` no trae `bash` y `$P85` no monta ninguna base de datos ni acepta variables (`php85:5`): falla con `SQLSTATE[HY000] [2002]`, registrado en F1.a. Lo vinculante con `$P85` literal es F1.b (99 pruebas, incluidos los dos archivos de la tarea y los dos que declaran funciones globales). F1.c corre los 185 en `seguridad-graneros-app:latest`, que F1.c.1 comprobó que es PHP 8.5 y trae `bash`. Va con `--network=none` y por `carga-segura`. El socket montado es el de una MariaDB 11 desechable, sin red, levantada en F1.c.2 con las credenciales efímeras de `ci-cd.yml:65-79`, y apagada en F1.c.4.

El resto de las verificaciones (Tarea 1 completa) usan **`$P85` tal como lo pide el plan**.

### 5. La mutación la detectan 4 pruebas, no 3

El plan esperaba 3 fallas al quitar el nonce del `<script>` de la línea 111. La cuarta es el candado que ya
existía, `el override etiqueta sus guiones en línea con el nonce`: también mira ese `<script>`. Es el mismo
defecto detectado por un candado más, no un problema. Queda anotado en el informe, como pide el Paso 5.

### 6. Log de verificaciones

El log se regeneró con el entorno ya corregido: 31 bloques, ninguno incompleto, 22 pares verdes (el último
bloque de cada comando con `exit=0`) y 3 rojos (el rojo del TDD, el de la mutación y F1.a), todos con
`exit≠0`. Las rondas anteriores quedaron en `/tmp/verificacion-ronda-1.txt` y `/tmp/verificacion-antes-limpieza.txt`.

## Detalle menor para que decida el arquitecto

El plan pidió cambiar las dos menciones de `v5.10.2` en la cabecera de `OverrideDeLayoutDeFilamentTest.php`
(«Filament v5.10.2 ya lo trae» → `v5.12.1`, y «del que se copió (v5.10.2)» → `v5.12.1`). Se hizo tal cual.
La segunda es la que importa: es la versión de la que se copió el archivo. La primera, leída como
«desde qué versión el paquete etiqueta los guiones», es un ancla histórica que ahora dice `v5.12.1`;
el dato histórico sigue en `PoliticaDeContenido.php:52` y `NonceParaVite.php:14`, que el plan deja intactos
a propósito. Si se prefiere que también ahí quede el ancla histórica, es un cambio de una línea.

## Hallazgo que NO se corrigió (y por qué)

`universal-pattern-detector` marca **1 BAJO** en `app/Support/Csp/PoliticaDeContenido.php:78`:
«Método Extenso — `configure` contiene 97 líneas (umbral 50)».

- Es **preexistente**: el método tenía 97 líneas en `6bb1cab` y tiene 97 líneas ahora (el cambio son dos
  líneas de comentario, misma cantidad de renglones). Se comprobó escaneando la versión de la base.
- El plan deja ese archivo explícitamente fuera de alcance salvo las dos rutas de comentario del Paso 4
  («En `app/Support/Csp/*`, todo salvo las dos rutas de comentario»), y extraer el método es justo lo que el
  plan veta.

Queda reportado para que lo decida el arquitecto. `red-team-fuzzer`: 0 ALTO, 0 MEDIO en las cuatro rutas.

## Comprobación extra (fuera del plan, por prudencia)

El plan deja la suite completa fuera de alcance, pero el override del layout se dibuja en **todas** las
pantallas del panel, así que se corrieron las nueve pruebas de panel más cercanas al cambio
(`AccesoPaneles`, `AccesoRecursos`, `AccesoRoles`, `AssetsDelPanelPublicados`, `ConvencionPermisosPanel`,
`IntentosDeAccesoAlPanel`, `LimiteLogin`, `PanelScriptDeEchoUnaVez`, `PermisosVisibilidadPanel`):
**33 pruebas, 0 fallas** con el layout de 5.12.1.

## Lo que quedó sin verificar (fuera de alcance, como manda el plan)

- Verificación visual en navegador: ancho real de la barra colapsada, fuentes mono/serif aplicadas, ausencia
  de violaciones CSP en la consola. Lo que sí quedó probado sin navegador: el HTML declara los nombres
  nuevos, el modo oscuro forzado se respeta y cada guion en línea lleva el nonce de su respuesta.
  La prueba vinculante en navegador sigue siendo `e2e/tests/csp-sin-violaciones.spec.ts`.
- La suite completa de Pest fuera de `tests/Feature/Seguridad/`.

## Estado final

- Rama con **un** commit local (`0189ab8`), sin atribución a IA, sin `Co-Authored-By`.
- `git status --short --untracked-files=all`: **vacío** (idéntico al estado inicial).
- PHPStan nivel 8: `No errors`. Pint: `passed`, sin modificar nada.
- Las 4 rutas del commit son exactamente las que el plan autoriza.
