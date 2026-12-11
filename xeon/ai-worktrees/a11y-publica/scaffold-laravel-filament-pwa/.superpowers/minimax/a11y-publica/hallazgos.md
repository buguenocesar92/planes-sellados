# Hallazgos de la auditoría de accesibilidad de las páginas públicas

Tarea 5 del plan `a11y-publica`: correr el spec nuevo y la portada contra la
aplicación real, y corregir los defectos que aparecieran.

## Las páginas auditadas

La lista sale de `e2e/rutas-publicas.json`, que genera `php artisan rutas:publicas`:

| Ruta | Nombre | Origen |
| --- | --- | --- |
| `/` | `sitio.portada` | `routes/sitio.php` |
| `/admin/login` | `filament.admin.auth.login` | panel de Filament |
| `/admin/password-reset/request` | `filament.admin.auth.password-reset.request` | panel de Filament |

Cada ruta se midió en los dos modos (claro y oscuro) y en los dos anchos
(1440×900 y 390×844): 12 combinaciones, más el test que valida el archivo de
excepciones. Con las pruebas de la geometría del foco, de la medición del foco
tapado y de las reglas de las excepciones, la corrida del spec público son
**27 pruebas** en total.

## Defectos de accesibilidad en las páginas: ninguno

Las 12 combinaciones salen limpias:

- 0 violaciones con impacto `serious` o `critical`;
- 0 violaciones con impacto `moderate` o `minor`;
- 0 casos del criterio 2.4.11 (foco tapado por completo);
- 0 excepciones aplicadas (`e2e/a11y-excepciones.json` sigue vacío).

Ni la portada ni el acceso al panel necesitan corrección: no hubo nada que corregir.
El informe de la corrida está en `e2e/informe-a11y/resumen.md` y
`e2e/informe-a11y/hallazgos.json` (ambos ignorados por git: son de la corrida,
no del producto).

## El candado muerde: dos cambios temporales que el spec detectó

Cambios hechos sobre `resources/views/sitio/portada.blade.php`, corridos y
revertidos con `git checkout --`. Quedan como prueba de que la puerta no es
decorativa.

Las dos corridas están **registradas con su código de salida real** en
`verificacion.txt` (tarea 6, dos entradas con `rojo=1`): no es una narración,
es la salida de la herramienta.

### Cambio A — una imagen sin texto alternativo

```blade
<img src="/favicon.ico" width="16" height="16">
```

Falla en las 4 combinaciones de `/` (claro y oscuro, 1440 y 390). Resultado:

```
• [critical] image-alt: Images must have alternative text
  → img
```

4 pruebas fallidas, 23 pasan. Es la regla que exige texto alternativo para las
imágenes (WCAG 1.1.1), con impacto `critical`: sin ella, la auditoría no
serviría de nada.

### Cambio B — una hoja de estilos de un tercero

```blade
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Roboto">
```

Falla en las 4 combinaciones de `/`:

```
Error: «/» pidió recursos de hosts externos: fonts.googleapis.com
```

4 pruebas fallidas, 23 pasan. La petición se aborta en el bloqueo de red del
spec y el host queda anotado. En el navegador real la política de contenido del
sitio también la frenaría, pero el spec la ve igual: el bloqueo ocurre en la
capa de red, antes de que la política del servidor pueda opinar.

### Deshacer

`git status --short` quedó vacío después de los dos cambios: no quedó rastro.
Está registrado como tercera verificación de la tarea 6, junto con el Pest
filtrado en verde (30 pruebas).

## Defecto del harness: la auditoría podía medir otro sistema

Esto sí apareció, y no lo provoca el spec: lo provoca la configuración.

`e2e/playwright.publico.config.ts` heredaba de la configuración principal
`reuseExistingServer: !process.env.CI`: fuera del CI, Playwright reutiliza el
servidor que encuentre en el puerto en vez de levantar el suyo. En esta máquina
el puerto 8001 lo tiene **otro sistema** (`ferias-api-graneros`, publicado en
`127.0.0.1:8001` por su contenedor), así que la primera corrida de la auditoría
—13 pruebas en verde— medía las páginas de otra aplicación: un **verde falso**,
justo lo contrario de lo que este trabajo viene a impedir.

Dos cosas se arreglan con esto:

1. **La configuración pública ahora siempre levanta su propio servidor**
   (`reuseExistingServer: false`), como ya hacía el CI (donde `CI=true` lo
   obligaba). Si el puerto está ocupado, la corrida falla con un error claro en
   vez de medir lo que encuentre. Cubierto por un test de contrato en
   `tests/Feature/AccesibilidadPublicaE2eTest.php`.
2. **En local hay que apuntar a un puerto libre.** La forma de hacerlo ya
   existía: `BASE_URL`. La evidencia de este documento se corrió con
   `BASE_URL=http://127.0.0.1:8155`, que es el puerto que el `php artisan
   serve` de este worktree levantó.

El CI no estaba en riesgo: en el runner el puerto 8001 está libre y `CI=true`
ya obligaba a levantar el servidor propio. El defecto era local, pero local es
donde se creían los verdes.

Nota: la configuración principal (`e2e/playwright.config.ts`) conserva
`reuseExistingServer: !process.env.CI` a propósito: ahí el flujo normal es
apuntar `BASE_URL` al sistema que ya está levantado (`BASE_URL=http://127.0.0.2:8001`
contra el stack de Docker). El paso bloqueante de accesibilidad usa esa
configuración, así que en local conviene apuntar `BASE_URL` al puerto de este
worktree y no al que tenue otra aplicación.

## Lo que no se encontró

- El criterio 2.4.11 no dio ni un positivo en las tres páginas. La portada
  no tiene encabezado fijo, así que no hay foco tapado: es el caso que la
  regla busca.
- Ninguna página pidió recursos a un host externo en las 12 combinaciones.
- El archivo de excepciones sigue vacío: no hubo nada que exceptuar.

## Segunda ronda: los tres rojos de la compuerta eran del entorno, no del código

La revisión pidió tres correcciones y ninguna era del producto. Queda aquí el
motivo de cada una, porque el registro de verificaciones las mostraba en rojo.

### 1. La suite completa en rojo: tres pruebas del GENERADOR, ajenas a este trabajo

`./vendor/bin/pest --compact` salía con tres rojos, todos en `tests/Generador/`
—tests que generan un proyecto nuevo y lo validan— y ninguno toca lo que esta
rama cambia (`git diff --stat 4a4ead8...HEAD` no lista `composer.json`,
`composer.lock`, `package.json` ni `bin/`):

| Prueba | Lo que decía | Por qué |
| --- | --- | --- |
| `ElProyectoGeneradoTraePwaYTiempoRealTest` | «The lock file is not up to date with the latest changes in composer.json» | Composer 2.8.9 del host calcula el `content-hash` distinto del que grabó Composer 2.11 |
| `UsarPaqueteCompartidoNoDuplicaRepositoriosTest` | el mismo mensaje | lo mismo |
| `ComandoNewTest` (consola Inertia) | «npm error Cannot read properties of null (reading 'edgesOut')» | npm 10.9.9 del host, que no sabe resolver ese lock |

Con las herramientas que usa el CI (Composer 2.11 y npm 11 sobre Node 24) las
tres pasan: **5 skipped, 1547 passed**. El mismo fallo se reproduce en
`origin/develop`: no es una regresión de esta rama.

### 2. El paso de accesibilidad en rojo: medía el sistema de al lado

`cd e2e && npx playwright test accesibilidad sitio --reporter=line` fallaba en
la apertura de sesión, y la causa es la misma del «verde falso» que ya se
documentó más arriba: sin `BASE_URL`, Playwright reutiliza el servidor que
encuentra en el puerto 8001, que en esta máquina lo tiene
`ferias-api-graneros`. La corrida medía la página de acceso de OTRA
aplicación, que no tiene el código de segundo factor que el E2E espera.

Con `BASE_URL` a un puerto libre de este worktree y la base sembrada, el
mismo comando da **23 passed**.

### 3. La verificación interrumpida: dos corridas que no dejaron código de salida

Dos corridas de la suite completa quedaron colgadas (la primera y la segunda
fueron cortadas por el límite de tiempo del proceso en segundo plano) y
dejaron una marca de «inicio» sin su «fin». Como no tienen código de salida no
dicen nada, y estorbaban la lectura de la compuerta: se descartaron del
registro y la corrida quedó registrada de nuevo, completa y en verde.

### El entorno con el que la evidencia es reproducible

```bash
# Composer 2.11 (el del CI) y npm 11 sobre Node 24, primero en el PATH:
export PATH="/tmp/a11y-tools/bin:$HOME/.nvm/versions/node/v24.22.0/bin:$PATH"
export TMPDIR=/tmp/a11y-tmp          # el generador borra temporales: necesita el suyo

# Base propia (la del worktree), con la base sembrada para el login del E2E:
docker run -d --rm --name a11y-publica-mariadb -p 33991:3306 \
  -e MARIADB_DATABASE=sistema_test -e MARIADB_USER=sistema \
  -e MARIADB_PASSWORD=sistema_pass -e MARIADB_ROOT_PASSWORD=root_pass mariadb:11
php artisan migrate --force --seed

# El E2E, contra un puerto libre y con el código de segundo factor a la vista:
export BASE_URL=http://127.0.0.1:8155
export MFA_SHOW_CODE=true
```

El contenedor `a11y-publica-mariadb` se **detuvo** al terminar: es un
contenedor temporal, y dejarlo vivo ocupa recursos de la máquina sin que nadie
lo use. Para repetir la evidencia hay que volver a levantarlo con el comando
de arriba.

En `verificacion.txt` hay una corrida en rojo que no es un defecto: es el
error de orden de esta ronda. La base se detuvo antes de la corrida final, y
las dos páginas del panel —que necesitan sesión en base de datos— no pudieron
abrir. Con la base de vuelta (misma base, migrada y sembrada otra vez), la
misma corrida da **27 en verde**. La secuencia en el archivo es: verde, base
detenida (rojo), base de vuelta (verde), base detenida.

## Tercera ronda: lo que pidió la revisión

La revisión pidió siete cambios. Todos están hechos y con su verificación:

| # | Lo que pedía | Cómo quedó |
| --- | --- | --- |
| 1 | Las rutas bajo `api/`, `livewire` o `filament/` se comprobaban por un prefijo que nunca coincide (toda ruta empieza por «/») | Se registran rutas de mentira bajo esos prefijos y se exige que no aparezcan por su nombre; los prefijos se comparan con la barra. Con el comando roto a propósito, la prueba falla (registrado en `verificacion.txt`, tarea 1, `rojo=1`) |
| 2 | `--base` sin argumento leía `$2` bajo `set -u`: error de Bash y salida 1, no 2 | Se comprueba `[[ $# -ge 2 ]]` antes de leer el valor: ahora sale con 2 y avisa por stderr. Caso nuevo en Bats (tarea 2) |
| 3 | La cuadrícula del foco se calculaba sobre el rectángulo entero y se descartaban los puntos fuera de la pantalla | Se arma sobre la intersección del rectángulo con la pantalla (`e2e/tests/publico/foco.ts`), en una función pura probada sin navegador: con la geometría anterior, tres de las cinco pruebas fallan (tarea 3, `rojo=1`) |
| 4 | El hallazgo de 2.4.11 nunca pasaba por `aplicaLaExcepcion` y siempre fallaba | Es una violación `wcag-2.4.11` de impacto `serious`, con regla, ruta y selector, y entra por el mismo umbral y las mismas excepciones que las de axe. El informe la muestra en la misma lista, marcada como exceptuada cuando corresponde (`e2e/tests/publico/violaciones.ts`) |
| 5 | Con el archivo de excepciones vacío, el test no ejercitaba ninguna rama de la validación | El test llama a la validación que usa el auditor (la de TypeScript, con node) y le pasa las cuatro clases de entrada: válida, mal formada, vencida y con fecha inexistente. Con la validación rota a propósito, dos pruebas fallan (tarea 3, `rojo=1`) |
| 6 | Faltaban en `verificacion.txt` las dos pruebas temporales y el estado limpio | Registradas: las dos corridas que fallan a propósito (`rojo=1`), el `git status --short` vacío y el Pest filtrado en verde (tarea 6) |
| 7 | El MariaDB temporal quedó corriendo | Detenido al terminar; este documento lo dice |

La evidencia de esta ronda está en `verificacion.txt`, con los códigos de
salida reales: las tres entradas con `rojo=1` son las pruebas que TIENEN que
fallar (la que detecta la regresión del comando, la que detecta la geometría
anterior, la que detecta la validación floja, y las dos corridas con los
cambios temporales de la portada).

## Cuarta ronda: dos huecos por donde la puerta dejaba pasar páginas públicas

La revisión de la ronda 3 no encontró defectos de accesibilidad en las páginas
(la sección de arriba sigue vacía a propósito: la portada, el ingreso y la
recuperación de clave pasan axe con WCAG 2.2 AA en claro y oscuro, en 1440 y
390, y el foco nunca queda tapado). Lo que encontró fueron dos huecos de la
puerta, que no son de accesibilidad sino de cobertura: páginas que se auditan
pero cuyos cambios no llegaban a la auditoría.

| # | El hueco | Cómo quedó |
| --- | --- | --- |
| 1 | `config/accesibilidad-publica.txt` no cubría las fuentes de dos de las tres páginas auditadas: un PR que tocara `app/Filament/Pages/Auth/Ingresar.php` daba `publico=false`, la auditoría quedaba `skipped` y la puerta pasaba en verde | Se agregaron `app/Filament/Pages/Auth/`, `app/Providers/Filament/`, `public/css/panel.css` y `public/css/filament/`, cada uno con su motivo al lado. Casos nuevos en Bats y en Pest: con la lista vieja fallan (registrado en rojo, tarea 2) |
| 2 | `app/Console/Commands/RutasPublicas.php` descartaba en silencio toda ruta GET pública sin `->name()`: en este repositorio no cambiaba nada, pero el comando viaja a cada sistema generado y una `Route::view('/privacidad', …)` quedaría sin auditar | La ruta hace de nombre de respaldo. Test nuevo en `tests/Feature/RutasPublicasTest.php`: con el comando viejo falla (registrado en rojo, tarea 1) |

Ninguno de los dos huecos cambió lo que se audita: `e2e/rutas-publicas.json`
sigue siendo exactamente el mismo (en este repositorio no hay rutas públicas
sin nombre) y la auditoría sigue dando 27 en verde.

### El entorno con el que la evidencia es reproducible

El mismo de la ronda anterior, con una diferencia: el Composer 2.11 quedó en
`/tmp/a11y-tools2/bin` (el directorio de la ronda anterior, `/tmp/a11y-tools`,
no admitía escrituras). El resto no cambió:

```bash
export PATH="/tmp/a11y-tools2/bin:$HOME/.nvm/versions/node/v24.22.0/bin:$PATH"
export TMPDIR=/tmp/a11y-tmp
```

Y el orden de cierre se respetó: todo lo que necesita la base y el servidor
—la suite completa, los dos escáneres y las dos corridas de Playwright— se
corrigió con la base arriba; recién después se detuvo el contenedor de MariaDB
y se registró la última entrada, `docker ps … | grep -c a11y-publica-mariadb`,
que da 0.
