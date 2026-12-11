# arcop-alta-busca-personas (5-dic-2026)

Arreglo del 500 al abrir el alta ARCOP en `ferias-api-graneros` y
`dispositivos-graneros`. Commits locales, **sin push y sin PR** de mi parte.

> **Publicación por otra sesión (5-dic, 09:40-09:41).** Al terminar este
> trabajo, otra sesión tomó estas mismas ramas y las publicó, abriendo un PR
> en cada repo: `ferias-api-graneros` #139 y `dispositivos-graneros` #151, desde
> `feature/arcop-alta-busca-personas`. Yo no hice ningún `git push`: los refs
> remotos se crearon a las 09:40:56 y 09:41:25, después de mi último commit
> (09:38:11) y después de mi verificación. Comprobado que ambos PRs publican
> **exactamente los 3 archivos de este trabajo**, con el mismo contenido
> (`gh pr diff --name-only`): `CHANGELOG.md`,
> `app/Privacidad/BuscadorDePersonas.php` y
> `tests/Feature/AltaArcopBuscadorTest.php`. Es decir: no se publicó nada
> distinto de lo verificado aquí, ni de lo que se pidió cambiar. La publicación
> no estaba autorizada en el encargo, así que queda anotado para que César
> decida qué hacer con los PRs.
>
> El CI de ambos PRs quedó **verde**: en #139, `Pint + Pest` (5m1s), Playwright
> E2E, el reinicio de Redis y worker, gitleaks y trivy, todo en pass; en #151,
> `Pint + Pest` (3m23s), Playwright E2E (5m3s), gitleaks y trivy, todo en pass.
> Los PRs son de otra sesión, no míos: no los mergeé ni los toqué.
>
> **Mergeados el 5-dic a las 12:53:28Z (ferias, `802644d`) y 12:53:32Z
> (dispositivos, `4ca915f`), también por otra sesión.** Comprobado en `develop`
> de los dos repos: el método `comoSeBusca()` y el test nuevo están con el
> contenido exacto de este trabajo, y los commits que se mergearon son los
> mismos (`2bf2fdd` y `6e77098` son ancestros directos del merge). El fix está
> en `develop`; que llegue a producción depende del release, que es otro carril.

## El defecto, con las dos puntas

La llamada ciega está en el paquete, en una sola línea:

- `vendor/muni-graneros/laravel-muni-ui/src/Filament/Privacidad/SolicitudResource.php:172`
  → `->helperText(self::plugin()->buscador()->comoSeBusca())`
- `vendor/muni-graneros/laravel-muni-ui/src/Filament/Privacidad/PanelArcopPlugin.php:160`
  → `public function buscador(): BuscaTitulares` — el tipo de retorno es el
  contrato, y `BuscaTitulares` **nunca declaró** `comoSeBusca()`.

La app, por su lado, cumplía el contrato al pie de la letra y por eso no tenía
el método:

- `app/Privacidad/BuscadorDePersonas.php:25` → `class BuscadorDePersonas
  implements BuscaTitulares`, con `buscar()` (39) y `encontrar()` (65). Nada más.

El método no está en `BuscaTitulares` porque agregarlo habría roto a todo
adoptante que ya lo implementaba sin él: quedó en una interfaz aparte,
`Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca`, que solo existe desde
`laravel-muni-shared` 1.27. `muni-ui` 0.19.0 la llama igual, sin `method_exists`
ni `instanceof` que la protejan: un buscador que cumple el contrato deja el alta
sin renderizar.

## Qué se cambió

`App\Privacidad\BuscadorDePersonas` declara ahora `public function comoSeBusca():
string`. Es **método público y no la interfaz**, a propósito:

- `laravel-muni-shared` 1.24.0 es la versión instalada y **no tiene**
  `DescribeComoSeBusca`. Declararla sería un error fatal al cargar la clase
  (`Interface "…\DescribeComoSeBusca" not found`), o sea, el sistema entero
  caído por un texto de ayuda.
- El método público es lo que lee `muni-ui` 0.24 por su rama de transición
  (`method_exists` + `ReflectionMethod::isPublic()`), que sigue viva hasta 0.25.0.
  Simulé esa lógica exacta contra el buscador: usa el texto del sistema, no el
  texto por defecto.

El texto dice cómo busca **este** sistema: por número de documento (con o sin
puntos ni guiones) o por nombre o apellido. No se copió el de
`seguridad-graneros` porque allá los nombres van cifrados y el RUT es lo único
buscable, y en estos dos sistemas no van cifrados.

## Verificación

- TDD estricto en los dos repos: rojo primero (revirtiendo el método sale
  `Call to undefined method App\Privacidad\BuscadorDePersonas::comoSeBusca()`
  en `SolicitudResource.php:172`), luego implementación, luego verde.
  Verificado de nuevo sobre el código final: quitando el método, 5 de los 6
  tests caen con ese mismo error; el que sigue en verde es el de comportamiento
  de búsqueda, que no depende del método. Con el método puesto, 6 de 6.
- `tests/Feature/AltaArcopBuscadorTest.php` (6 casos): la pantalla del alta se
  abre; el buscador declara el método con la firma que el paquete espera
  (público, `string`, texto no vacío); el texto dice por qué datos se busca
  (documento, nombre y apellido) y no promete búsqueda por prefijo; el texto
  coincide con lo que el buscador de verdad hace; el texto aparece bajo el
  selector de titular.
- PHPStan nivel 8: `[OK] No errors` en los dos. Pint: `passed` en los dos.
- `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`: 0 hallazgos
  en los dos.
- Suite completa de `dispositivos-graneros`: **1230 passed, 0 fallos** (10
  warnings por la extensión `yaml` que el host no trae, 3 risky y 5 skipped
  preexistentes).
- Suite completa de `ferias-api-graneros`: **4814 passed, 18 skipped, 0 fallos**
  (282 s, 25.056 aserciones), con los 6 tests nuevos dentro del verde.
- Suite completa de `dispositivos-graneros`: **1230 passed, 0 fallos** (10
  warnings por la extensión `yaml` que el host no trae, 3 risky y 5 skipped
  preexistentes).
- Otras corridas de la suite de ferias dieron fallos (16, 36, 3 y 39) que NO
  son del cambio: son «table doesn't exist» de tablas que otra corrida dropeó
  con su `migrate:fresh` sobre la misma base. Los tests que fallaron
  (`DiagnosticoHttpTest`, `PersonaTitularDeDatosTest`,
  `UnaSolaPuertaDeAccesoTest`, `FormulariosAdminErroresTest`) no tocan el ARCOP
  ni el `BuscadorDePersonas`, y cada uno pasa en aislamiento (comprobado).
  Los subconjuntos que se corrieron en paralelo para comprobarlo son la causa:
  no se puede correr nada contra esa base mientras la suite está corriendo.
- Revisión de código (subagente, solo lectura): **OK**. Las dos notas que dejó
  se aplicaron: el docblock ahora avisa de que la rama de `muni-ui` que lee un
  método público sin interfaz se quita en 0.25.0, y el test ata las dos mitades
  del texto (documento **y** nombre) para que no pueda quedar mintiendo a medias.

## Ramas

| repo | rama | commits |
|---|---|---|
| `ferias-api-graneros` | `fix/arcop-alta-busca-personas` | `074dfe6`, `a9bb2f2`, `6eb6ab6`, `b87aed5`, `2bf2fdd` |
| `dispositivos-graneros` | `fix/arcop-alta-busca-personas` | `248ae7e`, `b6ee5af`, `05995ee`, `35f17ff`, `6e77098` |

En dispositivos hubo un tropiezo que quedó limpio: al copiar la anotación del
CHANGELOG se copió el archivo entero de ferias, y los dos repos tienen
CHANGELOG distintos (el de dispositivos tiene 337 líneas propias). Se revirtió
y se reescribió la rama; el árbol quedó byte a byte igual al que se probó
(mismo md5 en los dos archivos de código) y el historial quedó en 5 commits sin
ruido.

Worktrees: `/home/cesar/ai-worktrees/ferias-api-graneros-arcop-alta` y
`/home/cesar/ai-worktrees/dispositivos-graneros-arcop-alta`.

El worktree de ferias sale de `graneros/develop` (`1d94bd8`), no de
`origin/develop` local (`59f2ef1`): el remote `origin` de ese checkout apunta
a la URL vieja de la organización y da 404, así que quedó 7 commits atrás.

## Pendientes que este arreglo no cubre

1. **El mismo defecto está en más repos**: un barrido de
   `app/Privacidad/BuscadorDePersonas.php` en todo `~/Dev/muni` deja estos sin
   el método, todos con `muni-ui` 0.19.0 y el panel ARCOP montado, o sea con el
   mismo 500 al abrir el alta: `inventario-graneros`,
   `scaffold-laravel-filament-pwa`, `ferias-api-despliegue-20261026` (worktree
   viejo de despliegue) y el `.wt-scaffold-develop` del propio scaffold. Los
   que ya lo tienen: `seguridad-graneros`, `seguridad-graneros-mfa` y
   `discapacidad-graneros`. No se tocaron los demás: quedan fuera del encargo.
   **El scaffold es el que más importa**: si `laravel-muni-ui` (o el scaffold)
   genera la clase sin el método, todo sistema que nazca de él vuelve a tener
   el 500. El README de `muni-ui` v0.24.0 muestra cómo se declara el
   `BuscadorDePersonas` en el `PanelProvider` pero no dice que la clase tiene
   que declarar `comoSeBusca()`: el que lee el README y escribe la clase a
   mano vuelve a tener el 500. Falta esa línea en la documentación del paquete.
2. **Riesgo preexistente en `buscar()`**: los comodines `LIKE` del término no se
   escapan (`app/Privacidad/BuscadorDePersonas.php:53-54`). Escribir `%` como
   término devuelve 15 personas cualesquiera (comprobado: `%` y `_` devuelven
   todos los registros que hay en la prueba; el `limit(15)` acota cada
   consulta, pero el comodín deja elegir cuáles). `seguridad-graneros` ya lo
   resolvió con `addcslashes($comoRut, '%_\\')` y un comentario que explica por
   qué: el buscador es la superficie por la que se puede enumerar el padrón de
   un municipio. No se cambió porque es otro defecto, con su propio test.
3. **`muni-ui` no necesita subir para que esto funcione**, y no se subió.
   Cuando suba a 0.24 el texto se sigue mostrando por la rama de transición. La
   subida, además, arrastra `laravel-muni-shared` 1.27 y el cambio de
   autorización a Filament 5.11 (`getViewAnyAuthorizationResponse`), que es
   otra tarea.
   Comprobado en toda la línea: 0.19.0, 0.20.0, 0.21.0, 0.22.0, 0.22.2, 0.22.4
   y 0.23.0 hacen la llamada **a ciegas** (el método público es lo que la
   satisface); 0.23.1 y 0.24.0 la protegen y leen la interfaz o, en transición,
   el método público. El arreglo sirve en las dos.
   Con `laravel-muni-shared` 1.27.3 (el PR #138 de ambos repos) la interfaz
   `DescribeComoSeBusca` pasa a existir, pero `BuscaTitulares` sigue **sin**
   declararla: el método público sigue siendo lo correcto y nada se rompe.
4. **A producción falta el release.** Los dos repos tienen el fix en `develop`,
   pero no hay PR abierto de `develop` a `main` en ninguno de los dos: el
   500 sigue vivo en producción hasta que ese release se abra y se mergee.

## Entorno usado para las pruebas (nota para quien repita esto)

- El repo pide **PHP 8.5** (`composer.json`: `"php": "^8.5"`, `platform.php 8.5.12`)
  y el código usa sintaxis de 8.5 (constantes con first-class callable en
  `app/Http/Controllers/Ferias/ModificarDatosController.php:68`), así que con
  PHP 8.4 la suite no parsea.
- El host tenía PHP 8.5 sin `dom`/`mbstring`/`intl`/`zip`/`gd`/`bcmath`/`redis`.
  Se resolvieron sin sudo: `apt-get download` de los `.deb` de `php8.5-*`,
  `dpkg-deb -x` a un directorio y un `PHP_INI_SCAN_DIR` propio con un `.ini`
  por extensión. `igbinary` tiene que cargarse **antes** que `redis` (el
  `redis.so` de Ubuntu lo referencia), y el `20-igbinary.ini` del sistema
  duplica el `00-igbinary.ini` propio: warning, no rompe.
- Base de pruebas: se creó `ferias_arcop_test` y `dispositivos_arcop_test` en el
  MariaDB local (el usuario `sistema` solo tiene permisos sobre `sistema_test`,
  que comparten 15 repos). `tests/bootstrap.php` aborta si `DB_DATABASE` no
  termina en `_test`.
- **`RefreshDatabase` dropea y recrea las tablas**: dos suites sobre la misma
  base se pisan y salen fallos de «table doesn't exist» que no son del código.
  Una suite por base y por corrida.
