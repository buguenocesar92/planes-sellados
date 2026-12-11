Ya tengo el lado de HEAD leído (paquete, config, middleware, rutas, tests). Falta la evidencia de git (simulación del merge, contenido de develop de los dos archivos borrados, referencias semánticas en develop), que está recopilando el agente de investigación. En cuanto llegue, armo el plan.

## Diagnóstico

### Lo que pude verificar y lo que no

Esta sesión no tiene shell ni acceso al directorio `.git` (el worktree apunta a `/home/cesar/Dev/muni/seguridad-graneros/.git/worktrees/…`, fuera del confinamiento de lectura). Por eso **no ejecuté `git fetch origin`, ni `merge-tree`, ni leí el contenido de `origin/develop`**; el agente auxiliar tampoco pudo. Todo lo que sigue sobre develop viene del enunciado (336 commits detrás; conflictos previstos; 85b50383 restauró los dos archivos; 6ab23b92 los eliminó) y debe **confirmarse en la Tarea 0** con las órdenes exactas que doy. Lo que sí leí es el árbol real de HEAD, el paquete instalado en `vendor/` y los tests. No existe archivo de crítica ni revisión previa en el directorio de estado (solo `archivos.txt` y un `error.tmp` vacío), así que no hay puntos que corregir.

### Qué hay hoy en la rama (HEAD)

- **El MFA es el del paquete.** `composer.json:30` exige `muni-graneros/laravel-muni-mfa: dev-feature/paquete-mfa` y `composer.json:31` fija `laravel-muni-shared` a `dev-feature/segundo-factor-muni-mfa as 1.22.0` (el paquete pide `^1.22`, `vendor/muni-graneros/laravel-muni-mfa/composer.json:23`). El proveedor del paquete registra la ruta `mfa.verify`, el alias `mfa`, el middleware persistente de Livewire y el comando de rescate: `vendor/muni-graneros/laravel-muni-mfa/src/MuniMfaServiceProvider.php:27-44,53`.
- **No existen en HEAD** `app/Console/Commands/CodigoDeRescate.php`, `app/Livewire/VerificarMfa.php`, `app/Http/Middleware/ExigirSegundoFactor.php`, `config/mfa.php` ni `resources/views/livewire/` (ausentes en `archivos.txt`; `app/Console/Commands/` va de `AnonimizarDenunciantes` a `SimuladorDeTurno`, líneas 129-154). La configuración propia es `config/muni-mfa.php`.
- **Lo que este sistema conserva de propio** y que el merge no puede perder: `config/muni-mfa.php:141` (destino `DestinoTrasIngresar`), `:162` (`eximir_tokens_personales`), `:180` (`ruta_de_salida` = `salir`), `:196-201` (middleware de la pantalla con `sesion.no.recordada` y la CSP del panel); `bootstrap/app.php:131` (`mfa` en `/broadcasting/auth`), `:272` (comentario: el alias `mfa` ya no se registra acá), `:279` (`sesion.pendiente`); `app/Providers/Filament/AdminPanelProvider.php:458-465` (`authMiddleware` con `'mfa'`); `routes/web.php:24-34` (la ruta `/verificar-mfa` ya no vive acá), `:70` y `app/Filament/Pages/Auth/Ingresar.php:134` (borran `MarcaDeVerificacion::CLAVE` al ingresar); `app/Http/Middleware/CerrarSesionPendienteDeSegundoFactor.php:59-67`.
- **Candados existentes del montaje:** `tests/Feature/MfaDelPaqueteTest.php` (ruta, alias, persistente, token de terreno, destino, comando de rescate hasheado), `tests/Feature/MfaTopesDeIntentosTest.php:16-24` (declara que el endurecimiento que develop hizo en la copia propia, commit `aaef81ef`, está portado al paquete), `tests/Feature/Auditoria/C24bMfaApagadoNoMarcaTest.php`, `tests/Feature/Auditoria/AMfaAtadaAlUsuarioTest.php`, `tests/Feature/MfaCodigoEnPantallaTest.php`, `tests/Feature/GateMfaLivewireTest.php`, `tests/Feature/TwoFactorCodeSeguroTest.php`.
- **Commits propios de la rama** (de `git status` inicial): `2d70b246` conserva Gradle 9.7.1 en `android/gradle/wrapper/gradle-wrapper.properties:4`; `466ba649`, `5b29215f`, `2e3bdefa` tocan `composer.lock`, `package.json:36-37,62-69` (overrides `follow-redirects 1.16.2`, `undici 7.30.1`, `vite ^7.3.7`, `vitest ^4.1.12`) y `package-lock.json`; `ef79bdc0` agrega `CHANGELOG.md:10-17`.

### Decisión sobre `CodigoDeRescate.php` y `VerificarMfa.php`

Con la evidencia del paquete instalado, **el paquete cubre toda la función de la copia propia, códigos de rescate incluidos**. Tabla función → dónde vive en el paquete:

| Función de la copia propia | En el paquete (archivo:línea) |
|---|---|
| Comando `panel:codigo-de-rescate {correo}` que imprime un código de 6 dígitos y guarda solo su hash | `src/Console/CodigoDeRescate.php:34,64-74`; `src/Support/CodigoPendiente.php:56-71` |
| Auditoría `mfa.rescate_emitido` con `ejecutado_por`/`sudo_por`, sin IP | `src/Console/CodigoDeRescate.php:67`; `src/Support/Auditoria.php:67-89` |
| Pantalla `/verificar-mfa` (envío, reutilización del código vigente, «Enviar otro código») | `src/Livewire/VerificarMfa.php:104-159,169-221`; `routes/web.php:15-17` |
| Topes: por minuto, diario (no se limpia al acertar), fallos por código, reenvíos, envíos por ventana | `src/Livewire/VerificarMfa.php:236-316,569-583` |
| Marca atada al id de la cuenta; `session()->regenerate()` antes de marcar | `src/Support/MarcaDeVerificacion.php:19-37`; `src/Livewire/VerificarMfa.php:328-330` |
| Apagado que NO marca (C24b) | `src/Livewire/VerificarMfa.php:117-123` |
| `show_code` solo en `local`/`testing`, código en caché por usuario | `src/Livewire/VerificarMfa.php:460-466,608-612` |
| Destino tras verificar por clase del sistema (`DestinoTrasIngresar`) | `src/Livewire/VerificarMfa.php:490-528`; `config/muni-mfa.php:141` |
| Salida para cuentas sin panel | `src/Livewire/VerificarMfa.php:357-366`; `config/muni-mfa.php:180` |
| Middleware `mfa` persistente en Livewire, subidas y previsualizaciones protegidas | `src/MuniMfaServiceProvider.php:34-40,88-103`; `src/Http/Middleware/ExigirSegundoFactor.php` |
| Cola caída: el código anterior se restaura, no hay 500 | `src/Livewire/VerificarMfa.php:398-469` |

**Decisión:** se mantiene la eliminación (`git rm` en el conflicto modify/delete) **a condición** de que la Tarea 1 confirme que lo que develop cambió en esos archivos entre la base del merge y `origin/develop` ya está en esta tabla. Si develop añadió una función que no aparece arriba (por ejemplo una nueva columna, otro canal de envío, otro argumento del comando), el paquete es código de `vendor/` y no se parcha desde este repo: eso es incompatibilidad y se escribe `bloqueo.md`.

### Riesgos semánticos que git no marca como conflicto

1. `config('mfa.enabled')` o `config()->set('mfa.enabled', true)` en código o tests de develop: con `config/muni-mfa.php` la clave vieja devuelve `null` sin error. En un test deja el MFA apagado (`phpunit.xml:54` fuerza `MFA_ENABLED=false`) y el test mide otra cosa: verde falso.
2. `session(['auth.two_factor_verified' => true])` en tests de develop: la marca del paquete es el id como texto (`MarcaDeVerificacion.php:29,36`); `true` ya no cuenta como verificada.
3. `use App\Livewire\VerificarMfa`, `App\Console\Commands\CodigoDeRescate`, `App\Http\Middleware\ExigirSegundoFactor`, la notificación propia del código, la vista `livewire.verificar-mfa`: clase o vista inexistente, error fatal al cargar el archivo (visible, pero tumba la suite completa).
4. Una segunda `Route::get('/verificar-mfa', …)` en `routes/web.php` o un segundo alias `'mfa' =>` en `bootstrap/app.php` pisarían los del paquete en silencio. `MfaDelPaqueteTest.php:47-61` lo cobra.
5. `composer.json`: si develop subió `laravel-muni-shared` por encima de `^1.22`, el alias `as 1.22.0` de `composer.json:31` deja de satisfacer la restricción.
6. Tras tomar el `composer.lock`/`package-lock.json` de develop, los parches por advisory de la rama se pierden salvo que se vuelvan a aplicar y se verifique con `composer audit` y `npm audit`.

### Infraestructura de verificación

`Makefile:106-119` corre Pest dentro del contenedor contra `sistema_test`; `tests/bootstrap.php:22-27` aborta si `DB_DATABASE` no termina en `_test` y `:12-20` si existe `bootstrap/cache/config.php`; `phpunit.xml` fija `CACHE_STORE=array`, `SESSION_DRIVER=array`, `QUEUE_CONNECTION=sync`. CI (`.github/workflows/ci.yml:254-283,327-349`) usa `mariadb:11` y `redis:7-alpine` y corre `pint --test`, `phpstan analyse --memory-limit=1G --no-progress` (`phpstan.neon`: nivel 8, solo `app/`), `composer audit --no-dev --format=plain` y `pest` completo. Los hooks: `.githooks/commit-msg:16` rechaza atribución a IA; `.githooks/pre-commit` bloquea commits en develop/main y archivos sensibles.

Variables usadas en todas las tareas (definirlas al comienzo de cada sesión de shell):

```bash
cd /home/cesar/Dev/muni/seguridad-graneros-mfa
ESTADO=/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-develop-2026-10-31
EVID="$ESTADO/evidencia"; mkdir -p "$EVID"
```

Regla transversal: **nunca** `git add -A`, `git add .` ni `git add public`; siempre rutas explícitas. Nunca `git stash`, `rebase`, `reset --hard`, `push`, `gh pr`. Mensajes de commit en español, formato `tipo(ámbito): descripción`, sin `Co-Authored-By` ni menciones a IA.

---

## Tarea 0: Traer develop y levantar la evidencia

**Archivos:** solo escribe en `$EVID/` (fuera del repo). No modifica el árbol.

**Órdenes y salidas esperadas:**

```bash
git branch --show-current                      # bugfix/minimax-cve-2026-10-27
git status --short | grep -v '^??' | wc -l     # 0  (los rastreados están limpios)
git status --short | grep '^??' > "$EVID/sin-seguimiento-antes.txt"; wc -l < "$EVID/sin-seguimiento-antes.txt"   # 11
git fetch origin --prune                       # termina sin error
BASE=$(git merge-base HEAD origin/develop); echo "$BASE" > "$EVID/base.txt"
git rev-list --count HEAD..origin/develop      # ≈336
git rev-list --count origin/develop..HEAD      # > 0 (los commits propios)
git log --oneline origin/develop..HEAD > "$EVID/commits-propios.txt"
```

Simulación del merge (git ≥ 2.38; sin tocar el árbol):

```bash
git merge-tree --write-tree --name-only HEAD origin/develop > "$EVID/merge-tree.txt"; echo "código=$?"
```

Salida esperada: `código=1` (hay conflictos). El archivo trae en la primera línea el OID del árbol, luego una ruta por línea de cada archivo en conflicto y, tras una línea en blanco, mensajes `CONFLICT (modify/delete): …`, `CONFLICT (content): …`. Si `código=0`, no hay conflictos: las Tareas 2 y 3 se hacen igual (los riesgos semánticos no son conflictos).

Inventario de la copia propia eliminada y de lo que develop restauró:

```bash
git show --name-status --format= 6ab23b92 | grep -P '^D\t' | cut -f2 > "$EVID/eliminados-6ab23b92.txt"
git show --name-status --format= 85b50383 | grep -P '^[AM]\t' | cut -f2 > "$EVID/restaurados-85b50383.txt"
git diff "$BASE" origin/develop -- $(sed 's#^#"#; s#$#"#' "$EVID/eliminados-6ab23b92.txt" | tr '\n' ' ' | sed 's/"//g') > "$EVID/diff-copia-propia-develop.txt"
wc -l < "$EVID/diff-copia-propia-develop.txt"
```

Patrón de clases viejas, derivado mecánicamente del inventario (no se escriben a mano):

```bash
PATRON_VIEJO=$( { sed -nE 's#^app/(.*)\.php$#App/\1#p' "$EVID/eliminados-6ab23b92.txt" | sed 's#/#\\\\#g'; } | paste -sd'|' )
echo "$PATRON_VIEJO" > "$EVID/patron-viejo.txt"
git grep -n -P "($PATRON_VIEJO)|['\"]mfa\.(?!verify['\"])[a-z_]+['\"]|['\"]auth\.two_factor_verified['\"]|livewire\.verificar-mfa" \
  origin/develop -- . ':!vendor' ':!node_modules' ':!public' ':!*.lock' ':!docs' ':!CHANGELOG.md' > "$EVID/refs-develop.txt" || true
git grep -n -P "($PATRON_VIEJO)|['\"]mfa\.(?!verify['\"])[a-z_]+['\"]|['\"]auth\.two_factor_verified['\"]|livewire\.verificar-mfa" \
  "$BASE" -- . ':!vendor' ':!node_modules' ':!public' ':!*.lock' ':!docs' ':!CHANGELOG.md' > "$EVID/refs-base.txt" || true
cut -d: -f2- "$EVID/refs-develop.txt" | sort -u > /tmp/rd.$$; cut -d: -f2- "$EVID/refs-base.txt" | sort -u > /tmp/rb.$$
comm -23 /tmp/rd.$$ /tmp/rb.$$ > "$EVID/refs-nuevas-en-develop.txt"; wc -l < "$EVID/refs-nuevas-en-develop.txt"
```

(`refs-nuevas-en-develop.txt` es la lista de referencias que develop añadió después de la base: es el trabajo real de la Tarea 3.)

Dependencias y wrapper:

```bash
git diff "$BASE" origin/develop -- composer.json package.json > "$EVID/diff-deps-develop.txt"
git show origin/develop:composer.json | grep -n 'muni-graneros/' > "$EVID/muni-en-develop.txt"
git show origin/develop:android/gradle/wrapper/gradle-wrapper.properties | grep distributionUrl   # anotar la versión X de develop
git log --oneline -3 origin/develop -- android/gradle/wrapper/gradle-wrapper.properties
```

Colisión con los archivos sin seguimiento (no se pueden tocar):

```bash
git ls-tree -r --name-only origin/develop -- public/fonts public/js/filament | grep -F -x -f <(cut -c4- "$EVID/sin-seguimiento-antes.txt" | sed 's#/$##') ; echo "código=$?"
```

Esperado: sin líneas y `código=1`. Si imprime alguna ruta, develop versiona un archivo que acá está sin seguimiento: el merge los sobrescribiría. **No continuar**: escribir `$ESTADO/bloqueo.md` con la lista exacta y el texto «develop versiona archivos que en este worktree están sin seguimiento y no se pueden tocar».

**Criterios de aceptación:** existen `base.txt`, `merge-tree.txt`, `eliminados-6ab23b92.txt`, `diff-copia-propia-develop.txt`, `refs-nuevas-en-develop.txt`, `diff-deps-develop.txt`; `git status --short | grep -v '^??'` sigue vacío.

---

## Tarea 1: Decidir sobre `CodigoDeRescate.php` y `VerificarMfa.php` con evidencia

**Archivos:** solo `$EVID/decision-mfa.md` (y `$ESTADO/bloqueo.md` si procede).

**Qué hacer:** leer `$EVID/diff-copia-propia-develop.txt` hunk por hunk. Para cada hunk que **añade** comportamiento (no comentarios, no formato, no textos de pantalla), buscar la fila de la tabla del Diagnóstico que lo cubre y anotar `archivo:línea` del paquete. Comprobaciones mecánicas que ayudan:

```bash
# Comportamientos que suelen aparecer: tope diario, fallos por código, reenvío, cola caída, regenerate, show_code
for p in 'mfa-dia' 'claveDeFallos\|fallos_por_codigo' 'reenviar\|mfa-reenvio' 'mfa-envio\|envios_por_ventana' 'session()->regenerate' 'rescate_emitido' 'causedByAnonymous' 'ejecutado_por'; do
  printf '%-40s develop:%s paquete:%s\n' "$p" "$(grep -c -- "$p" "$EVID/diff-copia-propia-develop.txt")" "$(grep -rl -- "$p" vendor/muni-graneros/laravel-muni-mfa/src | wc -l)"
done
```

Regla de decisión (escribirla en `decision-mfa.md`):

- **Mantener la eliminación** si `diff-copia-propia-develop.txt` está vacío, o si todo hunk que añade comportamiento tiene fila en la tabla (anotar la correspondencia).
- **Bloqueo** si algún hunk añade algo sin fila: nueva columna en `users`, otro canal de envío (SMS/WhatsApp), otro argumento u opción del comando, otra política de topes no configurable por `config/muni-mfa.php`. Entonces: `git merge --abort` no es necesario todavía (no se ha hecho merge); escribir `$ESTADO/bloqueo.md` con: el hunk exacto (archivo, líneas, contenido), por qué el paquete no lo cubre, y la frase «la integración requiere cambiar laravel-muni-mfa, fuera de este repositorio». Terminar.

**Test:** no aplica (es una decisión documentada); la cobertura funcional se prueba en la Tarea 3.

**Criterio de aceptación:** `decision-mfa.md` contiene una de las dos palabras `MANTENER_ELIMINACION` o `BLOQUEO`, y por cada hunk de comportamiento una línea `hunk → vendor/...:línea`.

---

## Tarea 2: El merge y la resolución de conflictos

**Archivos a modificar:** los que git marque en conflicto; previstos `CHANGELOG.md`, `README.md`, `android/gradle/wrapper/gradle-wrapper.properties`, `app/Console/Commands/CodigoDeRescate.php`, `app/Livewire/VerificarMfa.php`, probables `composer.json`, `composer.lock`, `package.json`, `package-lock.json`, `routes/web.php`, `bootstrap/app.php`, `app/Providers/AppServiceProvider.php`, `app/Providers/Filament/AdminPanelProvider.php`, `app/Models/User.php`, tests bajo `tests/Feature/`.

**Orden:**

```bash
git merge --no-ff --no-commit origin/develop
```

Salida esperada: líneas `CONFLICT (...)` y al final `Automatic merge failed; fix conflicts and then commit the result.` (`--no-commit` también vale si no hubiera conflictos: no se concluye el merge hasta la Tarea 5).

```bash
git status --short | grep -E '^(DU|UD|UU|AA|AU|UA)' > "$EVID/conflictos.txt"; cat "$EVID/conflictos.txt"
```

**Resolución por tipo, en este orden:**

1. **`DU` (borrado por nosotros, modificado por develop)** — `app/Console/Commands/CodigoDeRescate.php`, `app/Livewire/VerificarMfa.php`, y cualquier otro que esté en `eliminados-6ab23b92.txt`:
   - Si `decision-mfa.md` dice `MANTENER_ELIMINACION`: `git rm --quiet -- <ruta>` para cada uno que **no** sea un test.
   - Si es un test (`tests/…`) que HEAD borró y develop modificó: `git checkout --theirs -- <ruta>`, aplicar el mapa de renombres de la Tarea 3 sobre ese archivo, y decidir en la Tarea 3 (apartado «tests portados»).
2. **`UD` (modificado por nosotros, borrado por develop):** tomar el borrado (`git rm --quiet -- <ruta>`) **salvo** que la ruta sea una de estas, que se conservan con `git checkout --ours -- <ruta>; git add <ruta>`: `config/muni-mfa.php`, `app/Support/DestinoTrasIngresar.php`, `app/Http/Responses/RespuestaDeIngreso.php`, `app/Http/Middleware/CerrarSesionPendienteDeSegundoFactor.php`, `tests/Feature/Mfa*.php`, `tests/Feature/Auditoria/*Mfa*.php`, `tests/Feature/GateMfa*.php`, `tests/Feature/EstiloDeVerificarMfaTest.php`. Anotar cada `UD` en `$EVID/resoluciones.md`.
3. **`android/gradle/wrapper/gradle-wrapper.properties`:** `git checkout --theirs -- android/gradle/wrapper/gradle-wrapper.properties && git add android/gradle/wrapper/gradle-wrapper.properties`. Anotar en `resoluciones.md`: «versión de develop (X); 2d70b246 queda superado». Única excepción documentable: si develop trae una versión **menor** y `android/build.gradle` de develop exige una AGP que no la soporta (`grep -n 'com.android.tools.build:gradle\|agp' android/build.gradle android/variables.gradle`), conservar la nuestra y escribir el motivo con esa línea. Si no hay tal evidencia, va la de develop.
4. **`CHANGELOG.md`:** abrir, y por cada bloque `<<<<<<< HEAD … ======= … >>>>>>> origin/develop`: dejar el texto de develop en su lugar y reinsertar las viñetas de HEAD (hoy `CHANGELOG.md:10-17`, más cualquier viñeta de HEAD sobre `laravel-muni-mfa`) como **primeras viñetas** bajo `## [Sin publicar]` → `### Cambiado` (si develop renombró esa sección a una versión publicada, crear `## [Sin publicar]` + `### Cambiado` arriba del todo). No se borra ninguna viñeta de ningún lado.
5. **`README.md`:** mismo criterio: texto de develop y, dentro del mismo apartado, las frases de HEAD que no estén ya (por ejemplo la mención a `laravel-muni-mfa` si la hay). Sin viñetas duplicadas.
6. **`composer.json`:** partir de develop (`git checkout --theirs -- composer.json`) y volver a poner a mano, en `require`: `"muni-graneros/laravel-muni-mfa": "dev-feature/paquete-mfa",` y la línea de `laravel-muni-shared` así:
   - Si en `muni-en-develop.txt` la restricción de `laravel-muni-shared` es `^1.22` o menor: `"muni-graneros/laravel-muni-shared": "dev-feature/segundo-factor-muni-mfa as 1.22.0",`.
   - Si es mayor (`^1.23`, `^1.24`, …): ejecutar `composer show -a muni-graneros/laravel-muni-shared 2>/dev/null | grep -n versions` y, para la versión etiquetada más alta `T` que satisfaga la restricción de develop, comprobar `git -C /tmp/mshared-$$ … ` **no**: no hay clon disponible; en su lugar `composer require --dry-run --no-update "muni-graneros/laravel-muni-shared:^1.<x>"` y luego, tras el `composer update` de la Tarea 4, verificar `grep -rn "muni-mfa.enabled" vendor/muni-graneros/laravel-muni-shared/src/Seguridad/SegundoFactorEnProduccion.php` devuelve una línea. Si ninguna versión etiquetada contiene esa clase leyendo `muni-mfa.enabled`, es **bloqueo** (`bloqueo.md`: «develop exige laravel-muni-shared ^1.<x> y ninguna versión etiquetada trae `SegundoFactorEnProduccion` para `muni-mfa.enabled`; la rama `dev-feature/segundo-factor-muni-mfa` de muni-shared debe publicarse como ≥ 1.<x>»), y `git merge --abort`.
   - Mantener el bloque `repositories` con las cuatro entradas (`composer.json:109-126`) y `config.policy.advisories.block: false` (`:101-105`), más cualquier repositorio nuevo de develop.
   - `composer validate --no-check-all --no-check-publish --no-check-lock` → `./composer.json is valid`.
7. **`package.json`:** partir de develop; en `devDependencies.vitest` y `dependencies.vite` dejar la versión mayor de los dos lados (hoy `^4.1.12` y `^7.3.7`); conservar en `overrides` `"follow-redirects": "1.16.2"` y `"undici": "7.30.1"` además de lo que traiga develop. `node -e 'JSON.parse(require("fs").readFileSync("package.json"))'` sin error.
8. **`composer.lock` y `package-lock.json`:** `git checkout --theirs -- composer.lock package-lock.json` (se regeneran en la Tarea 4; no se añaden todavía).
9. **`routes/web.php`, `bootstrap/app.php`, `app/Providers/AppServiceProvider.php`, `app/Providers/Filament/AdminPanelProvider.php`, `app/Filament/Pages/Auth/Ingresar.php`, `app/Models/User.php`, `config/*`:** resolver a mano conservando TODO lo nuevo de develop y aplicando estas tres reglas fijas: (a) no vuelve `Route::get('/verificar-mfa', …)` a `routes/web.php` (el paquete la registra; si develop le añadió middleware a esa ruta, ese middleware se añade a `config/muni-mfa.php` clave `middleware`, `config/muni-mfa.php:196-201`); (b) no vuelve `'mfa' => …` al `alias([...])` de `bootstrap/app.php` ni `App\Http\Middleware\ExigirSegundoFactor::class` a `Livewire::addPersistentMiddleware` (si develop añadió otros persistentes, se conservan); (c) toda importación de una clase de `patron-viejo.txt` se cambia por la del paquete según el mapa de la Tarea 3. Tras cada archivo: `php -l <archivo>` → `No syntax errors detected`.
10. **Cualquier otro conflicto no previsto:** intención de develop + cambios de la rama (CVE y paquete). Si en un archivo no se puede decidir sin inventar, no adivinar: `git merge --abort`, `bloqueo.md` con el archivo y el bloque exacto.

Cierre de la tarea:

```bash
git diff --name-only --diff-filter=U | wc -l          # 0
grep -rnE '^(<{7}|={7}|>{7})' --include='*.php' --include='*.md' --include='*.json' --include='*.properties' --include='*.yml' . --exclude-dir=vendor --exclude-dir=node_modules --exclude-dir=public | wc -l   # 0
git add CHANGELOG.md README.md composer.json package.json   # y cada archivo resuelto a mano, por nombre
```

**Test:** los de la Tarea 3 (se escriben antes de limpiar referencias y se corren después). **Criterios de aceptación:** cero rutas `U`; cero marcadores; `resoluciones.md` tiene una línea por conflicto con la regla aplicada; `git diff --cached --name-only | grep -E '^public/(fonts|js/filament)/' | wc -l` → `0`.

---

## Tarea 3: Referencias semánticas al MFA viejo y los candados (TDD)

**Archivos a crear:** `tests/Feature/MfaSinCopiaPropiaTest.php`, `tests/Feature/RescateDelSegundoFactorTest.php`. **A modificar:** los que liste el grep de abajo (código y tests que develop trajo).

**Paso 1 — escribir los dos tests, completos:**

`tests/Feature/MfaSinCopiaPropiaTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Route;
use Muni\Mfa\Console\CodigoDeRescate;
use Muni\Mfa\Http\Middleware\ExigirSegundoFactor;
use Muni\Mfa\Livewire\VerificarMfa;
use Symfony\Component\Finder\Finder;
use Symfony\Component\Finder\SplFileInfo;

/**
 * Candado de la integración de develop sobre feature/mfa-unificado: 6ab23b92
 * borró la copia propia del segundo factor y develop la restauró (85b50383) y
 * siguió tocándola. El MFA de este sistema es el de laravel-muni-mfa y no
 * puede quedar ninguna referencia a la copia vieja, porque no todas revientan:
 * `config('mfa.enabled')` devuelve null sin error y deja el segundo factor
 * apagado en silencio; `session(['auth.two_factor_verified' => true])` en un
 * test ya no cuenta como verificada (la marca es el id de la cuenta) y el test
 * mide otra cosa de la que cree.
 */

/** @return array<string, string> qué se busca => regex PCRE */
function mfaPatronesDeLaCopiaVieja(): array
{
    return [
        'la pantalla propia App\Livewire\VerificarMfa' => '/App\\\\Livewire\\\\VerificarMfa\b/',
        'el comando propio App\Console\Commands\CodigoDeRescate' => '/App\\\\Console\\\\Commands\\\\CodigoDeRescate\b/',
        'el middleware propio App\Http\Middleware\ExigirSegundoFactor' => '/App\\\\Http\\\\Middleware\\\\ExigirSegundoFactor\b/',
        'una marca propia App\Support\MarcaDeVerificacion' => '/App\\\\Support\\\\MarcaDeVerificacion\b/',
        'una notificación propia del código' => '/App\\\\Notifications\\\\\w*(TwoFactor|Mfa|SegundoFactor|CodigoDeAcceso)\w*/',
        'la configuración vieja config(\'mfa.*\')' => '/[\'"]mfa\.(?!verify[\'"])[a-z_]+[\'"]/',
        'la marca de sesión escrita como literal' => '/[\'"]auth\.two_factor_verified[\'"]/',
        'la vista propia livewire.verificar-mfa' => '/livewire\.verificar-mfa/',
    ];
}

it('ningún archivo del sistema referencia la copia propia del segundo factor', function (): void {
    $archivos = Finder::create()
        ->files()
        ->in(array_map(fn (string $d): string => base_path($d), ['app', 'bootstrap', 'config', 'routes', 'resources/views', 'tests', 'database']))
        ->name('*.php')
        ->notPath('cache')
        ->filter(fn (SplFileInfo $f): bool => $f->getRealPath() !== realpath(__FILE__));

    $hallazgos = [];

    foreach ($archivos as $archivo) {
        $contenido = (string) file_get_contents((string) $archivo->getRealPath());

        foreach (mfaPatronesDeLaCopiaVieja() as $que => $regex) {
            if (preg_match($regex, $contenido, $m, PREG_OFFSET_CAPTURE) === 1) {
                $linea = substr_count(substr($contenido, 0, $m[0][1]), "\n") + 1;
                $relativa = str_replace(base_path().'/', '', (string) $archivo->getRealPath());
                $hallazgos[] = "{$relativa}:{$linea} usa {$que}: {$m[0][0]}";
            }
        }
    }

    expect($hallazgos)->toBe([], "Referencias al MFA viejo (portar a laravel-muni-mfa):\n".implode("\n", $hallazgos));
});

it('los archivos de la copia propia no volvieron con el merge', function (): void {
    foreach ([
        app_path('Livewire/VerificarMfa.php'),
        app_path('Console/Commands/CodigoDeRescate.php'),
        app_path('Http/Middleware/ExigirSegundoFactor.php'),
        config_path('mfa.php'),
        resource_path('views/livewire/verificar-mfa.blade.php'),
    ] as $ruta) {
        expect(File::exists($ruta))->toBeFalse("volvió {$ruta}: el segundo factor es el de laravel-muni-mfa");
    }
});

it('la pantalla, el middleware y el rescate que corren son los del paquete', function (): void {
    expect(config('mfa'))->toBeNull()
        ->and(config('muni-mfa.enabled'))->toBeBool()
        ->and(app('router')->getMiddleware()['mfa'] ?? null)->toBe(ExigirSegundoFactor::class)
        ->and(Artisan::all()['panel:codigo-de-rescate'] ?? null)->toBeInstanceOf(CodigoDeRescate::class)
        ->and((string) Route::getRoutes()->getByName('mfa.verify')?->getAction('uses'))->toContain(VerificarMfa::class);
});
```

`tests/Feature/RescateDelSegundoFactorTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Notification;
use Livewire\Livewire;
use Muni\Mfa\Livewire\VerificarMfa;
use Muni\Mfa\Notifications\CodigoDeAcceso;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Role;

/**
 * Lo que la integración de develop no puede romper: con el correo caído, la
 * salida de emergencia sigue siendo `panel:codigo-de-rescate` (ahora del
 * paquete), el código que imprime abre el panel, queda constancia, y sin el
 * código nadie entra. Ningún camino deja a una cuenta sin segundo factor ni
 * sin recuperación.
 */
uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('muni-mfa.enabled', true);
    config()->set('muni-mfa.show_code', false);
    config()->set('seguridad.limitar_intentos', false);
    Notification::fake();

    $rol = config('filament-shield.super_admin.name', 'super_admin');
    Role::findOrCreate($rol, 'web');

    $this->cuenta = User::factory()->create();
    $this->cuenta->assignRole($rol);
});

/** El código de seis dígitos que imprimió el comando de rescate. */
function rescateCodigoImpreso(string $correo): string
{
    expect(Artisan::call('panel:codigo-de-rescate', ['correo' => $correo]))->toBe(0);
    expect(preg_match('/\b(\d{6})\b/', Artisan::output(), $coincidencia))->toBe(1, 'el comando no imprimió un código de seis dígitos');

    return $coincidencia[1];
}

it('con el correo sin salir, el código de rescate de la consola abre el panel y deja constancia', function (): void {
    // La pantalla intentó mandar un código que «no llega» (Notification::fake).
    $this->actingAs($this->cuenta)->get('/admin')->assertRedirect(route('mfa.verify'));
    $this->get(route('mfa.verify'))->assertOk();
    Notification::assertSentTo($this->cuenta, CodigoDeAcceso::class);

    $codigo = rescateCodigoImpreso($this->cuenta->email);

    // En la base vive solo el hash del código impreso.
    $hash = (string) $this->cuenta->fresh()->two_factor_code;
    expect($hash)->not->toBe($codigo)
        ->and(Hash::check($codigo, $hash))->toBeTrue();

    expect(Activity::query()
        ->where('log_name', config('muni-mfa.auditoria.canal'))
        ->where('description', 'mfa.rescate_emitido')
        ->where('subject_id', $this->cuenta->getKey())
        ->exists())->toBeTrue();

    Livewire::actingAs($this->cuenta)->test(VerificarMfa::class)
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors()
        ->assertRedirect();

    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue()
        ->and($this->cuenta->fresh()->two_factor_code)->toBeNull();

    $this->get('/admin')->assertOk();
});

it('el rescate no abre nada por sí solo: sin escribir el código correcto, el panel sigue cerrado', function (): void {
    $codigo = rescateCodigoImpreso($this->cuenta->email);
    $otro = str_pad((string) (((int) $codigo + 1) % 1000000), 6, '0', STR_PAD_LEFT);

    $this->actingAs($this->cuenta)->get('/admin')->assertRedirect(route('mfa.verify'));

    Livewire::actingAs($this->cuenta)->test(VerificarMfa::class)
        ->set('code', $otro)
        ->call('verificar')
        ->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
    $this->get('/admin')->assertRedirect(route('mfa.verify'));
});
```

**Paso 2 — correr los dos tests ANTES de limpiar** (con la base desechable de la Tarea 6, script `pest-con-mariadb.sh`, que se crea ahí; crearlo primero):

```bash
bash "$ESTADO/pest-con-mariadb.sh" "$PWD" "$EVID/pest-candados-rojo.txt" tests/Feature/MfaSinCopiaPropiaTest.php tests/Feature/RescateDelSegundoFactorTest.php
```

Esperado: si develop trajo referencias, el primer test falla listando `archivo:línea usa …` (rojo útil); los demás deben pasar. Si `RescateDelSegundoFactorTest` falla acá, el merge rompió el rescate o el gate: ir a Tarea 7 antes de seguir.

**Paso 3 — grep operativo sobre el árbol ya mezclado** (misma lógica que el test, para ver todo junto):

```bash
grep -rnP --include='*.php' "($(cat "$EVID/patron-viejo.txt"))|['\"]mfa\.(?!verify['\"])[a-z_]+['\"]|['\"]auth\.two_factor_verified['\"]|livewire\.verificar-mfa" \
  app bootstrap config routes resources/views tests database | grep -v 'tests/Feature/MfaSinCopiaPropiaTest.php' | tee "$EVID/refs-arbol-mezclado.txt"
```

**Paso 4 — mapa de renombres** (aplicar en cada archivo listado; con `sed` solo para los dos primeros, el resto a mano porque cambia la semántica):

| Viejo | Nuevo |
|---|---|
| `App\Livewire\VerificarMfa` | `Muni\Mfa\Livewire\VerificarMfa` |
| `App\Console\Commands\CodigoDeRescate` | `Muni\Mfa\Console\CodigoDeRescate` |
| `App\Http\Middleware\ExigirSegundoFactor` | `Muni\Mfa\Http\Middleware\ExigirSegundoFactor` |
| `App\Support\MarcaDeVerificacion` (si existía) | `Muni\Mfa\Support\MarcaDeVerificacion` |
| la notificación propia del código (nombre en `patron-viejo.txt`, bajo `App\Notifications\`) | `Muni\Mfa\Notifications\CodigoDeAcceso` |
| `config('mfa.X')`, `config()->set('mfa.X', …)`, `config(['mfa.X' => …])` | `muni-mfa.X` **solo** si `X` existe en `config/muni-mfa.php` (`enabled`, `show_code`, `vigencia_minutos`, `intentos_por_minuto`, `intentos_por_dia`, `fallos_por_codigo`, `reenvios`, `envios_por_ventana`, `auditoria`, `titulo`, `subtitulo`, `exentas`, `destino`, `eximir_tokens_personales`, `ruta_de_salida`, `middleware`). Una clave sin equivalente se anota en `resoluciones.md` y, si un test depende de ella, el test se adapta al tope equivalente del paquete o es bloqueo |
| `session(['auth.two_factor_verified' => true])`, `session()->put('auth.two_factor_verified', …)`, `->withSession(['auth.two_factor_verified' => true])` | tras `actingAs($u)`: `MarcaDeVerificacion::marcar()`; o `->withSession([MarcaDeVerificacion::CLAVE => (string) $u->getKey()])` |
| `session('auth.two_factor_verified')` (lectura) | `MarcaDeVerificacion::estaVerificada()` o `session(MarcaDeVerificacion::CLAVE)` |
| vista `livewire.verificar-mfa` | `muni-mfa::verificar-mfa` |
| nombre de componente `verificar-mfa` en `Livewire::test('verificar-mfa')` | `Muni\Mfa\Livewire\VerificarMfa::class` |
| `Schedule::command(CodigoDeRescate::class …)` o referencias en `routes/console.php` | la cadena `'panel:codigo-de-rescate'` (misma firma, `vendor/…/CodigoDeRescate.php:34`) |

```bash
# Solo estos dos son seguros por sed (en los archivos de refs-arbol-mezclado.txt, no en todo el repo):
cut -d: -f1 "$EVID/refs-arbol-mezclado.txt" | sort -u | xargs -r sed -i \
  -e 's/App\\Livewire\\VerificarMfa/Muni\\Mfa\\Livewire\\VerificarMfa/g' \
  -e 's/App\\Console\\Commands\\CodigoDeRescate/Muni\\Mfa\\Console\\CodigoDeRescate/g'
```

**Tests portados** (los `DU` de tests de la Tarea 2 y los tests nuevos de develop que referencien la copia vieja): aplicar el mapa y correr solo ese archivo. Si queda verde, se conserva. Si falla porque usa internos que el paquete no expone (un método o propiedad inexistente en `vendor/…/VerificarMfa.php`, un texto literal de la pantalla vieja), se comprueba que el comportamiento que medía lo cubre un test existente (`MfaDelPaqueteTest`, `MfaTopesDeIntentosTest`, `Auditoria/*Mfa*`, `GateMfa*`, o los dos nuevos); si lo cubre, `git rm` y anotar en `resoluciones.md` «cubierto por <test>»; si no lo cubre, se reescribe el test contra la API del paquete. Un texto literal de pantalla se actualiza al del paquete solo si lo que se afirma es el mismo hecho (p. ej. «Demasiados intentos»).

**Paso 5 — verde:**

```bash
bash "$ESTADO/pest-con-mariadb.sh" "$PWD" "$EVID/pest-candados-verde.txt" tests/Feature/MfaSinCopiaPropiaTest.php tests/Feature/RescateDelSegundoFactorTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/MfaTopesDeIntentosTest.php tests/Feature/Auditoria tests/Feature/GateMfaLivewireTest.php tests/Feature/GateMfaBroadcastingTest.php tests/Feature/ApiExigeSegundoFactorTest.php
```

Esperado: `Tests:  N passed` sin `failed`; el grep del Paso 3 no imprime nada (`echo $?` → `1`).

```bash
git add tests/Feature/MfaSinCopiaPropiaTest.php tests/Feature/RescateDelSegundoFactorTest.php   # y cada archivo tocado, por nombre
```

**Criterios de aceptación:** los dos tests nuevos existen y pasan; el grep del Paso 3 devuelve vacío; ningún archivo de `eliminados-6ab23b92.txt` existe en el árbol (`for f in $(cat "$EVID/eliminados-6ab23b92.txt"); do [ -e "$f" ] && echo "VOLVIÓ $f"; done` no imprime nada); `routes/console.php` no referencia una clase de `patron-viejo.txt`.

---

## Tarea 4: Dependencias (Composer y npm) sin perder los parches por advisory

**Archivos:** `composer.lock`, `package-lock.json` (regenerados), `vendor/` y `node_modules/` (no versionados).

```bash
composer update muni-graneros/laravel-muni-mfa muni-graneros/laravel-muni-shared symfony/yaml livewire/livewire --with-dependencies --no-interaction --no-progress
composer validate --strict --no-check-all --no-check-publish      # ./composer.json is valid
composer show --locked symfony/yaml | grep -E '^versions'            # ≥ 8.1.9
composer show --locked livewire/livewire | grep -E '^versions'       # ≥ 4.4.8
composer show --locked muni-graneros/laravel-muni-mfa | grep -E '^versions'   # dev-feature/paquete-mfa
composer audit --no-dev --format=plain                               # No security vulnerability advisories found.
grep -n "muni-mfa.enabled" vendor/muni-graneros/laravel-muni-shared/src/Seguridad/SegundoFactorEnProduccion.php | head -1   # una línea
npm install --package-lock-only --ignore-scripts --no-audit --no-fund
npm audit --audit-level=high                                          # found 0 vulnerabilities (o ninguna high/critical)
npm ci --ignore-scripts --no-audit --no-fund
git add composer.lock package-lock.json
git diff --cached --stat -- composer.lock package-lock.json
```

Si `composer update` no resuelve (`Your requirements could not be resolved`), aplicar el apartado 6 de la Tarea 2 (restricción de muni-shared); si tampoco, `bloqueo.md` con la salida completa de Composer y `git merge --abort`.

**Test:** los comandos de arriba son la prueba (audit en cero). **Criterios de aceptación:** las cinco salidas esperadas; `git diff --cached --name-only | grep -c '^public/'` → `0`.

---

## Tarea 5: Concluir el merge con un commit de merge

**Archivos:** ninguno nuevo; `$ESTADO/mensaje-merge.txt` fuera del repo.

Comprobaciones previas:

```bash
git diff --cached --name-only | grep -E '^public/(fonts|js/filament)/' | wc -l    # 0
diff <(git status --short | grep '^??') "$EVID/sin-seguimiento-antes.txt" && echo IGUAL   # IGUAL
git diff --cached | grep -nE '^\+(<{7}|={7}|>{7})' | wc -l                        # 0
git status --short | grep -E '^(DU|UD|UU|AA|AU|UA)' | wc -l                         # 0
git status --short | grep -E '^( M| D)' | wc -l                                     # 0 (nada resuelto sin añadir)
```

Mensaje (rellenar X, Y y la lista con lo anotado en `resoluciones.md`; sin ninguna línea de atribución):

```
merge: integra origin/develop en bugfix/minimax-cve-2026-10-27

- CHANGELOG.md y README.md: se conservan los dos lados.
- android/gradle/wrapper/gradle-wrapper.properties: versión de develop (Gradle X);
  la actualización local a 9.7.1 (2d70b246) queda superada.
- app/Console/Commands/CodigoDeRescate.php y app/Livewire/VerificarMfa.php: se
  mantiene la eliminación de 6ab23b92. laravel-muni-mfa cubre la pantalla, los
  topes, la auditoría y el rescate (panel:codigo-de-rescate, misma firma); lo que
  develop les cambió desde la base está en el paquete (ver evidencia/decision-mfa.md).
- Referencias de develop al MFA propio portadas al paquete: Y archivos
  (lista en evidencia/resoluciones.md). Candados nuevos:
  tests/Feature/MfaSinCopiaPropiaTest.php y tests/Feature/RescateDelSegundoFactorTest.php.
- composer.lock y package-lock.json: los de develop más los parches por advisory
  de la rama (symfony/yaml ≥ 8.1.9, livewire ≥ 4.4.8, vite, vitest,
  follow-redirects 1.16.2, undici 7.30.1). composer audit y npm audit en cero.
```

```bash
git commit -F "$ESTADO/mensaje-merge.txt"
git log --oneline -1 --merges            # <hash> merge: integra origin/develop en bugfix/minimax-cve-2026-10-27
test "$(git rev-parse HEAD^2)" = "$(git rev-parse origin/develop)" && echo PADRE2_OK   # PADRE2_OK
git log --format='%B' -1 | grep -ciE 'co-authored-by|anthropic|claude'               # 0
```

**Criterios de aceptación:** el commit tiene dos padres, el segundo es `origin/develop`; `git status --short` muestra únicamente las 11 líneas `??` originales.

---

## Tarea 6: Verificación completa (Pint, PHPStan, Pest con MariaDB desechable) y comparación con develop

**Archivo a crear (fuera del repo):** `$ESTADO/pest-con-mariadb.sh`, contenido exacto:

```bash
#!/usr/bin/env bash
# Uso: pest-con-mariadb.sh <árbol> <salida.txt> [argumentos de pest…]
# Levanta una MariaDB y un Redis desechables (nombre con el PID, puerto libre
# único), corre Pest contra ellos y los detiene al terminar, pase lo que pase.
set -Eeuo pipefail
ARBOL="$1"; SALIDA="$2"; shift 2
puerto_libre() { python3 -I -c 'import socket; s=socket.socket(); s.bind(("127.0.0.1",0)); print(s.getsockname()[1]); s.close()'; }
PUERTO_DB=$(puerto_libre); PUERTO_REDIS=$(puerto_libre)
DB="sg-mfa-mariadb-$$"; RD="sg-mfa-redis-$$"
trap 'docker stop "$DB" "$RD" >/dev/null 2>&1 || true' EXIT
docker run -d --rm --name "$DB" -p "127.0.0.1:${PUERTO_DB}:3306" \
  -e MARIADB_DATABASE=sistema_test -e MARIADB_USER=sistema \
  -e MARIADB_PASSWORD=sistema_pass -e MARIADB_ROOT_PASSWORD=root_pass mariadb:11 >/dev/null
docker run -d --rm --name "$RD" -p "127.0.0.1:${PUERTO_REDIS}:6379" redis:7-alpine >/dev/null
for i in $(seq 1 90); do
  docker exec "$DB" healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1 && break
  [ "$i" -eq 90 ] && { echo "MariaDB $DB no levantó en 90 s"; exit 1; }
  sleep 1
done
echo "MariaDB $DB en 127.0.0.1:$PUERTO_DB · Redis $RD en 127.0.0.1:$PUERTO_REDIS"
cd "$ARBOL"
rm -f bootstrap/cache/config.php
if command -v php >/dev/null && php -r 'exit(PHP_VERSION_ID >= 80400 ? 0 : 1);'; then
  PHP=(php)
else
  IMG=$(docker compose images -q app | head -1)
  [ -n "$IMG" ] || { echo "No hay php ≥ 8.4 en el host ni imagen app construida (docker compose build app)"; exit 1; }
  PHP=(docker run --rm --network host --user 1000:1000 -v "$ARBOL:/app" -w /app -e HOME=/tmp --entrypoint php "$IMG")
fi
set +e
APP_ENV=testing DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT="$PUERTO_DB" DB_DATABASE=sistema_test \
DB_USERNAME=sistema DB_PASSWORD=sistema_pass REDIS_HOST=127.0.0.1 REDIS_PORT="$PUERTO_REDIS" \
CACHE_STORE=array SESSION_DRIVER=array QUEUE_CONNECTION=sync \
PRIVACIDAD_SISTEMA=seguridad PRIVACIDAD_DISCO_EVIDENCIA=privado \
"${PHP[@]}" -d memory_limit=1G ./vendor/bin/pest --colors=never "$@" 2>&1 | tee "$SALIDA"
CODIGO=${PIPESTATUS[0]}
set -e
grep -E '^\s*(FAILED|ERROR)\s' "$SALIDA" | sed -E 's/^\s+//' | sort -u > "${SALIDA%.txt}.fallos.txt" || true
echo "Pest terminó con código $CODIGO; fallos únicos: $(wc -l < "${SALIDA%.txt}.fallos.txt") en ${SALIDA%.txt}.fallos.txt"
exit "$CODIGO"
```

(Las credenciales son las de muestra de `.env.example:49-54` y `ci.yml:258-261`, no secretos. Para la variante Docker, `php` dentro de la imagen debe tener `pdo_mysql`; si la imagen no existe, `docker compose build app` primero.)

**Pint y PHPStan (en el árbol mezclado):**

```bash
./vendor/bin/pint --test 2>&1 | tail -3        # PASS … files
./vendor/bin/phpstan analyse --memory-limit=1G --no-progress 2>&1 | tail -3   # [OK] No errors
```

Si Pint falla: `./vendor/bin/pint` y commit `chore: formato de Pint tras integrar develop` (solo los archivos que Pint cambió, por nombre). Si PHPStan falla en un archivo que develop trajo y que no toca MFA ni CVE, comparar con develop (abajo): si falla igual en develop, se anota; si es nuevo, se arregla (Tarea 7).

**Pest completo en el merge:**

```bash
bash "$ESTADO/pest-con-mariadb.sh" "$PWD" "$EVID/pest-merge.txt"
```

**Pest completo en origin/develop, para comparar:**

```bash
WT_DEV="/tmp/sg-develop-$$"
git worktree add --detach "$WT_DEV" origin/develop
( cd "$WT_DEV" && cp .env.example .env && composer install --no-interaction --prefer-dist --no-progress --no-scripts && composer run-script post-autoload-dump && php artisan key:generate --force )
bash "$ESTADO/pest-con-mariadb.sh" "$WT_DEV" "$EVID/pest-develop.txt"
git worktree remove --force "$WT_DEV"; git worktree prune
comm -23 "$EVID/pest-merge.fallos.txt" "$EVID/pest-develop.fallos.txt" > "$EVID/fallos-nuevos.txt"
wc -l < "$EVID/fallos-nuevos.txt"       # 0 es la meta
```

(Si `composer`/`php` no existen en el host, usar la imagen como en el script, con `--entrypoint composer`; si la imagen tampoco trae Composer, usar `docker run --rm -v "$WT_DEV:/app" -w /app --user 1000:1000 -e COMPOSER_HOME=/tmp/c composer:2 install --ignore-platform-req=php --no-scripts` y anotarlo en `informe.md`.)

**Criterios de aceptación:** Pint `PASS`; PHPStan `[OK] No errors`; `fallos-nuevos.txt` vacío; al terminar `docker ps --format '{{.Names}}' | grep -c '^sg-mfa-'` → `0` (ninguna base desechable viva); `git worktree list` no muestra `/tmp/sg-develop-*`; `git status --short` sigue con solo las 11 líneas `??`.

---

## Tarea 7: Fallos nuevos, commits de ajuste e informe

**Archivos:** los que señale `fallos-nuevos.txt`; `$EVID/informe.md`.

Para cada test de `fallos-nuevos.txt`, clasificar y actuar:

| Síntoma | Causa típica | Acción |
|---|---|---|
| `Class "App\Livewire\VerificarMfa" not found` o similar | referencia vieja que el grep no vio (p. ej. en un `.blade.php` o en `database/`) | mapa de la Tarea 3; ampliar el grep y el test `MfaSinCopiaPropiaTest` con la extensión que faltó |
| 302 a `/verificar-mfa` donde se esperaba 200/403 | el test marcaba la sesión con `true` o encendía `mfa.enabled` | `MarcaDeVerificacion::marcar()` / `muni-mfa.enabled` |
| 200 donde se esperaba 302 a `/verificar-mfa` | el test no enciende `muni-mfa.enabled` (`phpunit.xml:54` lo apaga) | `config()->set('muni-mfa.enabled', true)` en `beforeEach` |
| texto de pantalla distinto | literal de la copia vieja | usar el texto del paquete solo si afirma el mismo hecho |
| error de esquema/migración | develop añadió migraciones; `RefreshDatabase` las corre | mirar si la migración referencia `two_factor_*`: si la vuelve a texto plano, es bloqueo (`CodigoPendiente.php:122-138` exige hash) |
| 500 por `Hash::check` con código en claro | datos de prueba con `two_factor_code` sin hash | `Hash::make(...)` como en `MfaDelPaqueteTest.php:140-143` |

Cada arreglo en su commit: `fix(mfa): <qué se portó>` o `fix(tests): <qué se adaptó>`, solo archivos por nombre. Tras los arreglos, repetir la Tarea 6 completa. Si un fallo nuevo no cabe en la tabla ni se puede corregir sin cambiar el paquete, se documenta en `bloqueo.md` (el merge ya está hecho localmente: **no** se deshace; se deja constancia de que no se debe empujar hasta resolverlo).

`$EVID/informe.md` con: hashes (base, HEAD antes, HEAD después, `origin/develop`), decisión de la Tarea 1, lista de conflictos y regla aplicada, archivos portados, versiones finales de Gradle, symfony/yaml, livewire, vite, vitest, resultados de Pint/PHPStan/Pest (merge y develop, conteos de fallos), y lo que no se pudo ejecutar con su motivo.

**Criterios de aceptación:** `fallos-nuevos.txt` vacío tras la última corrida; `informe.md` existe; `git log --oneline origin/develop..HEAD` muestra el merge y los `fix:` posteriores; no hay push (`git status -sb | head -1` muestra `ahead`, nunca `behind` respecto de `origin/bugfix/minimax-cve-2026-10-27`).

---

## Fuera de alcance

- No se hace `push`, no se abre PR, no se toca `develop` ni `main`, no se crean ramas nuevas (salvo el worktree temporal `--detach` de la Tarea 6, que se elimina).
- No se tocan, añaden ni borran los 11 archivos sin seguimiento bajo `public/fonts/` y `public/js/filament/`.
- No se modifica `vendor/muni-graneros/laravel-muni-mfa` ni ningún otro paquete; si hace falta, es `bloqueo.md`.
- No se rebasea, no se reescribe historia, no se usa `git stash`, `reset --hard`, `checkout` de rama ni `--force` sobre nada ajeno.
- No se cambian versiones de dependencias fuera de las necesarias para resolver el lock y conservar los parches por advisory ya presentes en la rama.
- No se edita `.env`, ni se leen archivos de credenciales; `.env` solo se crea en el worktree temporal copiando `.env.example`.
- No se reescriben tests de develop que pasan; solo los que referencian la copia vieja del MFA o fallan por el cambio al paquete.
- No se agregan entradas nuevas al `CHANGELOG.md` más allá de conservar las de ambos lados.
- No se corren las E2E de Playwright, el emulador Android ni las suites de `transcriptor/` y `vision/`.

PLAN_LISTO
