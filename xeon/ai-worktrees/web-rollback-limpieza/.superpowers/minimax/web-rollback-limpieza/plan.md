# Plan: web-rollback-limpieza (paginaweb-graneros)

Worktree `/home/cesar/ai-worktrees/web-rollback-limpieza`, rama `bugfix/rollback-sin-pull-y-limpieza-orgs`, base
`d86d0647c3c194caaaba2ddb92befc9163dcc10c` (origin/develop). Dos tareas independientes, una por archivo de workflow.

## Diagnóstico

**(A) Vuelta atrás del despliegue.** `.github/workflows/desplegar.yml`, función `volver_atras` (`:577-672`):
- `:605-631` arma un archivo temporal `rollback-pull-policy-$$.yml` con `pull_policy: never` para los servicios
  cuya `image:` usa `APP_IMAGE` (awk sobre `docker-compose.prod.yml`) y lo suma a `$COMPOSE` con `-f`.
- `:646` levanta `APP_IMAGE="${IMAGEN}:${SHA_ANTERIOR}" $COMPOSE up -d $SERVICIOS_VUELTA`.
- Defecto: con `never` forzado, si la imagen anterior NO está en el servidor (no había contenedor en pie al empezar,
  `:455-469` no pudo copiarla), la vuelta atrás falla aunque el registro sí la tenga; y si el awk no encuentra
  servicios, cae a `pull_policy: always` y depende del registro. Lo correcto es: usar la imagen local si existe y
  bajarla solo si falta. Eso es exactamente `docker compose up --pull missing`, que pisa el `pull_policy: always` de
  `docker-compose.prod.yml`. Patrón ya en producción en atencionvecino (`.github/workflows/imagen.yml:562` en develop:
  `APP_IMAGE="${IMAGEN}:${SHA_ANTERIOR}" $COMPOSE up -d --pull missing`). El VPS usa Docker Compose v5.8.0
  (comprobado con `docker compose version` como root y como `app-web`), que soporta `up --pull`.
- La copia local previa (`:442-469`, `docker tag` de la imagen en pie bajo `${IMAGEN}:${SHA_ANTERIOR}`) se conserva
  tal cual: es la que hace que `--pull missing` encuentre la imagen aunque el registro ya no la tenga.

**(B) Limpieza de GHCR.** `.github/workflows/limpieza-ghcr.yml` usa `/users/$OWNER/packages/...` en `:65` (listar) y
`:176` (borrar). El dueño ahora es la organización `Graneros-Municipalidad`: con `/users` la API responde error o
lista vacía y la limpieza no borra nada (o avisa y sigue en silencio). atencionvecino (`limpieza-ghcr.yml:58-80` en
develop) consulta el tipo con `gh api "users/$OWNER" --jq .type`, usa `orgs` o `users` según `Organization`/`User`, y
falla con error explícito si no puede consultarlo o el tipo es otro.

Tests existentes que fijan este comportamiento: `tests/Feature/DespliegueSinDependenciaDelRegistroTest.php`
(doble de `docker`), `tests/Feature/DespliegueVuelveAtrasTest.php`, `tests/Unit/LimpiezaGhcrTest.php`.

**Entorno local.** El `vendor/` del worktree es copia del checkout principal y su `laravel-muni-mfa` está desfasado:
los tests Feature no arrancan la app (`VariableDeEntorno::enteroConCeroComoUno` no existe) y en `tests/Unit` fallan 7
casos de MFA (`ConfigEnvVaciaTest` y «instala laravel-muni-mfa 1.26.2 o superior`), ajenos a esta tarea. Los dos
Feature de despliegue solo usan `base_path()` para leer el YAML: se corren en local con
`.superpowers/minimax/web-rollback-limpieza/feature-sin-app.sh <junit> <archivos…> [-- <flags pest>]`, que los copia a
`tests/Unit/ZzSinApp*.php` cambiando `base_path('x')` por `dirname(__DIR__, 2).'/x'`, corre Pest y borra las copias.
Con eso, en la base: 41 pasan, 0 fallan. La suite completa y PHPStan corren en el CI de GitHub (prohibido en el Xeon:
`composer install`, docker, suites completas). `junit-rojo.py <junit> <nombre>…` sale 0 solo si cada caso nombrado
(sin el prefijo `it `) existe y falló.

Línea base de escáneres (árbol d86d064, medido por el arquitecto): `red-team-fuzzer .` sale 0 (sin hallazgos) y
`universal-pattern-detector --with-semgrep .` sale 0 (sin hallazgos). `actionlint` sobre `limpieza-ghcr.yml` sale 0; sobre `desplegar.yml` solo reporta la etiqueta `municipal` (`:247`).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**: ninguno nuevo. (A) es eliminar código (el override temporal) a favor de una opción nativa de Compose: «Replace
Algorithm». (B) es una decisión por tipo resuelta con un `case` de dos ramas; Strategy sobra.

## Reintento 2 (estado heredado tras el bloqueo 1)

La primera pasada (Codex) escribió los tests sin commitear (`DespliegueSinDependenciaDelRegistroTest.php`,
`DespliegueVuelveAtrasTest.php`, `LimpiezaGhcrTest.php`, `VueltaAtrasPullMissingTest.php` nuevo) y se detuvo en
`bloqueo-1-resuelto.md`: los comandos rojos del plan salían 0 y `verificar.sh --rojo` exige que el comando falle. Era
un error del plan: ahora llevan `! python3 … junit-rojo.py`. Los bloques `--rojo` ya anotados en `verificacion.txt`
con el comando viejo no cuentan; no se tocan (el archivo es de solo anexar). Se sigue así, sin borrar los tests:

1. Corregir en el doble de `docker` de `DespliegueSinDependenciaDelRegistroTest.php` dos defectos de la primera pasada
   (por eso los casos «sin copia local …» pasaban sobre la base y la corrida daba 22 warnings de PHP):
   - el heredoc es `<<<SH` (interpola PHP): `$nunca` va escrito `\$nunca` en el `if [ "\$nunca" = "1" ]`, igual que
     `\$linea` y `\$arg`; y `nunca=1` también debe quedar como variable de bash, no de PHP;
   - la detección del `tag` NO va en el `case "\$arg"` del bucle (un argumento solo nunca contiene «tag … …»): va en el
     `case "\$*" in` de después del bucle, como `*"tag $idImagen $refViejo"*) touch '$dir/copia-local' ;;`.
   - la rama `--pull missing` se elige con `case "\$linea" in *"--pull missing"*) …` (sección «Detección de flags»),
     no con `grep -q ' --pull missing'`.
2. Revisar el resto de los tests escritos contra este plan (comillas simples, auxiliares, skips) y corregir lo que
   no calce.
3. Correr el rojo de la Tarea 1 (comando nuevo) y seguir el plan normal: implementación, verde, commit; luego la
   Tarea 2 igual (rojo nuevo, implementación, verde, commit); luego el Final.

## Reglas para el constructor

- Prohibido Docker, `composer install/update`, `npm`, suites completas y PHPStan en este equipo. No tocar `.githooks`,
  `vendor/`, `composer.*`, ni nada fuera de los archivos listados en cada tarea. Prohibido subir `CARGA_MAX_*`.
- Todo comando de verificación va por
  `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-rollback-limpieza <N|final> [--rojo] '<comando>'`
  exactamente como está escrito acá (la compuerta compara el texto literal). `verificacion.txt` es de solo anexar.
- Commit local por tarea: `git add <archivos nuevos>` y `git commit --only -- <rutas>`, mensaje en español, sin
  atribución a IA (sin `Co-Authored-By`). Sin push.
- Para el estado actual manda «Reintento 2» (arriba): los tests ya escritos sin commitear son esperados. Para
  reintentos posteriores: es reintento solo si `verificacion.txt` ya tiene el bloque `--rojo` de esa tarea con su comando y el
  bloque verde (exit=0) de esa tarea. Entonces no se repite el rojo: se corrige lo observado y commit nuevo. Si esos
  bloques no existen pero el archivo ya difiere de d86d064, escribir `bloqueo.md` y detenerse.
- Escáneres: salida 1 = hallazgo alto. Si está en un archivo de esta tarea, se corrige; si está en otro archivo, no se
  toca: `bloqueo.md` y detenerse. Nunca se reformula un comando.
- No editar `feature-sin-app.sh`, `junit-rojo.py`, `estado-limpio.sh` ni este plan.
- `public/uploads`, `public/assets` y `public/docs/docs` (enlaces simbólicos versionados hacia `/app/...`) los quitó el arquitecto del árbol de
  trabajo para que la revisión no siga enlaces fuera del repo. Aparecen como borrados en `git status`: no restaurarlos,
  no commitearlos (por eso `git commit --only`).

## Tarea 1 — La vuelta atrás usa la imagen local y la baja solo si falta (`--pull missing`)

Archivos: `.github/workflows/desplegar.yml`, `tests/Feature/DespliegueSinDependenciaDelRegistroTest.php`,
`tests/Feature/DespliegueVuelveAtrasTest.php`, nuevo `tests/Unit/VueltaAtrasPullMissingTest.php`.

### Tests primero (rojo)

1. Nuevo `tests/Unit/VueltaAtrasPullMissingTest.php` (`declare(strict_types=1);`, `use Symfony\Component\Yaml\Yaml;`,
   lee SOLO el `run` del paso `name: Desplegar y verificar` del job `desplegar` de
   `dirname(__DIR__, 2).'/.github/workflows/desplegar.yml'` (`:297`), con un auxiliar `vueltaAtrasPullMissingGuion()`
   que lanza `RuntimeException` si no encuentra el paso; funciones auxiliares con prefijo `vueltaAtrasPullMissing` para no chocar con otros archivos).
   Todas las cadenas esperadas van entre comillas simples de PHP (o nowdoc), copiadas byte a byte del YAML: entre
   comillas dobles PHP interpolaría `$COMPOSE`, `${IMAGEN}`, etc. Cada caso empieza con el control
   `expect($codigo)->toContain('volver_atras()')`, para que un `not->toContain` no pase con el código vacío:
   - `it('la vuelta atrás levanta la imagen anterior con --pull missing')`: el código contiene exactamente
     `APP_IMAGE="${IMAGEN}:${SHA_ANTERIOR}" $COMPOSE up -d --pull missing $SERVICIOS_VUELTA`.
   - `it('la vuelta atrás ya no escribe un override con pull_policy: never')`: el código no contiene
     `ARCHIVO_PULL_ROLLBACK`, ni `rollback-pull-policy`, ni `echo "    pull_policy: never"`.
   - `it('la copia local de la imagen en pie se conserva antes de tocar nada')`: el código sigue conteniendo
     `docker tag "$ID_IMAGEN_ANTERIOR" "${IMAGEN}:${SHA_ANTERIOR}"`, y su posición es anterior a la de la LÍNEA DE
     CÓDIGO de la trampa, no a la del comentario de `desplegar.yml:430` que también la menciona: ubicarla con
     `preg_match('/^\s*trap volver_atras EXIT\s*$/m', $codigo, $m, PREG_OFFSET_CAPTURE)`, exigir que haya coincidencia
     (`toBe(1)`) y comparar `$m[0][1]` contra la posición del `docker tag`. Además, ubicar con
     `preg_match('/^\s*git reset --hard "\$SHA"\s*$/m', $codigo, $r, PREG_OFFSET_CAPTURE)` (exigir `toBe(1)`) el
     primer cambio real del servidor (`desplegar.yml:472`), y exigir que el `docker tag` esté antes que esa línea y que
     la trampa.
2. `tests/Feature/DespliegueSinDependenciaDelRegistroTest.php`:
   - Nuevo parámetro de `desplegarSinRegistroConFalsos`: `bool $hayContenedorEnPie = true` (documentarlo en el
     docblock). Si es `false`, el doble responde vacío a `ps -q app` (no hay imagen que copiar): declarar
     `$hayContenedorSh = $hayContenedorEnPie ? '1' : '0';` y en el heredoc
     `*"ps -q app"*) if [ '$hayContenedorSh' = 1 ]; then echo "$idContenedor"; fi ;;`.
   - El doble de `docker` lleva el estado de la copia local: cuando la línea es el `tag <ID_IMAGEN_ANTERIOR> <refViejo>`,
     hace `touch "$dir/copia-local"`: en el `case "\$*" in` de `:152` se agrega
     `*"tag $idImagen $refViejo"*) touch '$dir/copia-local' ;;`. Antes del bucle de argumentos (`:144`) se agrega
     `nunca=0`; en el bucle, la rama queda
     `*pull-policy*.yml) echo "override: \$(tr '\n' ' ' < "\$arg")" >> '$bitacora'; grep -q 'pull_policy: never' "\$arg" && nunca=1 ;;`
     (los `\$` escapados dentro del heredoc, igual que hoy en `:164`). En resumen, un `*pull-policy*.yml` cuyo contenido contenga
     `pull_policy: never` marca `nunca=1` (así se sigue modelando la versión anterior del script) y se anota
     `override: …` como hoy.
   - Reemplazar las líneas 167-175 completas (desde `if echo "\$linea" | grep -q "APP_IMAGE=$refViejo"; then` hasta su
     `fi`; el `fi` de `:166` es del chequeo de `fallaLaVuelta` y se queda) por un bloque que solo actúa si la línea
     contiene a la vez `APP_IMAGE=$refViejo` y ` up -d` (para `restart app worker` u otras no se anota nada), con esta
     semántica de Compose:
     - con `nunca=1` (override de la versión anterior; el doble no modela `--pull never`, nadie lo usa): si existe `copia-local` → anotar `imagen-anterior-restaurada`; si no → imprimir
       a stderr `No such image: $refViejo` y salir 1.
     - con `--pull missing`: si existe `copia-local` → anotar `imagen-anterior-restaurada`; si no → anotar
       `pull-del-registro` y, si `$registroSinImagen`, imprimir `failed to resolve reference` y salir 1; si no, anotar
       `imagen-anterior-restaurada`.
     - sin ninguna (es el `pull_policy: always` del compose): anotar `pull-del-registro`; si `$registroSinImagen`,
       error y salir 1; si no, `imagen-anterior-restaurada`.
   - La expresión de `fallaLaVuelta` (`:164`) pasa a `' up -d( --pull missing)?( --no-deps db app worker)?\$'`.
   - Caso existente `it('la vuelta atrás no baja la imagen anterior del registro: usa la copia local del servidor')`
     (`:228`): cambiar `->toContain('pull_policy: never')` por `->toContain('up -d --pull missing')` y agregar
     `->and($r['bitacora'])->not->toContain('pull-del-registro')`. El resto igual.
   - Caso nuevo, justo después:
     `it('sin copia local, la vuelta atrás toma el camino normal y baja la imagen anterior del registro')`:
     `desplegarSinRegistroConFalsos(fallaSi: 'APP_IMAGE='.IMAGEN_SIN_REGISTRO.':'.SHA_NUEVO_SIN_REGISTRO.' .* up -d$', registroSinImagen: false, hayContenedorEnPie: false)`;
     espera código ≠ 0, la bitácora NO contiene `'tag '.ID_IMAGEN_ANTERIOR`, SÍ contiene `pull-del-registro` y
     `imagen-anterior-restaurada`, y la salida contiene `'El sitio volvió a '.SHA_VIEJO_SIN_REGISTRO`. Con el
     mismo `->skip(...)` que los demás.
   - Caso nuevo:
     `it('sin copia local ni imagen en el registro, la vuelta atrás lo dice y no se pinta de verde')`: igual pero
     `registroSinImagen: true`; espera código ≠ 0, la bitácora contiene `pull-del-registro` (intentó el registro),
     la salida contiene `NO se pudo volver a` y no contiene `El sitio volvió a`.
   - Actualizar el contrato 2 del encabezado (`:23-25`) a: «levanta esa copia sin ir al registro; solo si la copia no
     existe (no había contenedor en pie) la baja, con `--pull missing`».
   - Actualizar el comentario del docblock (`:80-97`) y del doble (`:146-148` y el del bloque reemplazado): la vuelta atrás pide
     `--pull missing`.
3. `tests/Feature/DespliegueVuelveAtrasTest.php`: en `:317` y `:329` el esperado pasa de
   `'up -d --no-deps db app worker'` a `'up -d --pull missing --no-deps db app worker'`. Nada más.

Rojo (sobre el workflow sin cambiar):

```
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-rollback-limpieza 1 --rojo 'bash .superpowers/minimax/web-rollback-limpieza/feature-sin-app.sh /tmp/web-rl-t1-rojo.xml tests/Unit/VueltaAtrasPullMissingTest.php tests/Feature/DespliegueSinDependenciaDelRegistroTest.php tests/Feature/DespliegueVuelveAtrasTest.php; ! python3 -I .superpowers/minimax/web-rollback-limpieza/junit-rojo.py /tmp/web-rl-t1-rojo.xml "la vuelta atrás levanta la imagen anterior con --pull missing" "la vuelta atrás ya no escribe un override con pull_policy: never" "la vuelta atrás no baja la imagen anterior del registro: usa la copia local del servidor" "sin copia local, la vuelta atrás toma el camino normal y baja la imagen anterior del registro" "sin copia local ni imagen en el registro, la vuelta atrás lo dice y no se pinta de verde"'
```

`junit-rojo.py` sale 0 si los cinco casos existen y fallan; el `!` lo invierte, así que el comando completo sale 1 y
`verificar.sh --rojo` lo acepta como rojo válido (sale 0). Si algún caso no falla, el comando sale 0 y `--rojo` lo
rechaza: se corrige el test, no el comando. El caso «la
copia local … se conserva» pasa ya sobre la base: es de regresión.

### Implementación (mínima)

En `volver_atras` de `desplegar.yml`:
- Borrar `:605-632` (comentario, `ARCHIVO_PULL_ROLLBACK`, awk de `SERVICIOS_APP`, el `if` que escribe el override,
  el `::warning::` del `else` y el `fi` de `:632`, inclusive). La línea en blanco de `:633` se conserva.
- En su lugar, un comentario corto: la vuelta atrás levanta la imagen anterior con `--pull missing`, que pisa el
  `pull_policy: always` del compose: usa la copia local que se guardó antes de tocar nada y solo va al registro si esa
  copia no existe (no había contenedor en pie). Mismo patrón que atencionvecino.
- `:646` queda `if APP_IMAGE="${IMAGEN}:${SHA_ANTERIOR}" $COMPOSE up -d --pull missing $SERVICIOS_VUELTA; then`
  (se conserva el `# shellcheck disable=SC2086` de la línea anterior).
- `restart app worker` (`:650`) no se toca: `restart` no baja imágenes.
- No tocar nada más del archivo.

### Verde

```
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-rollback-limpieza 1 'bash .superpowers/minimax/web-rollback-limpieza/feature-sin-app.sh /tmp/web-rl-t1-verde.xml tests/Unit/VueltaAtrasPullMissingTest.php tests/Feature/DespliegueSinDependenciaDelRegistroTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Unit/MigracionesNuncaSolasTest.php tests/Unit/HealthcheckDeArranqueTest.php -- --fail-on-empty-test-suite && ./vendor/bin/pint --test tests/Unit/VueltaAtrasPullMissingTest.php tests/Feature/DespliegueSinDependenciaDelRegistroTest.php tests/Feature/DespliegueVuelveAtrasTest.php'
```

Debe salir 0. Antes del primer verde, correr `./vendor/bin/pint` (sin `--test`) sobre esos tres archivos PHP para que
el verde no falle por formato. Commit: `fix(despliegue): la vuelta atrás usa la imagen local y la baja solo si falta`.

## Tarea 2 — La limpieza de GHCR usa /orgs o /users según el dueño

Archivos: `.github/workflows/limpieza-ghcr.yml`, `tests/Unit/LimpiezaGhcrTest.php`.

### Tests primero (rojo)

En `tests/Unit/LimpiezaGhcrTest.php`, conservando los tres casos actuales, agregar (funciones auxiliares nuevas con
prefijo `limpiezaGhcrDueno`):

- Auxiliar `limpiezaGhcrDuenoCorrer(string $script, string $tipo): array{codigo:int, bitacora:string, salida:string}`
  (recibe el script: una función con nombre no ve el closure `$scriptLimpieza` del archivo; cada `it(...)` usa
  `function () use ($scriptLimpieza)` y le pasa `$scriptLimpieza()`): crea un
  directorio temporal con `bin/gh` falso (bash, escrito con nowdoc `<<<'SH'` para que PHP no interpole nada; la ruta
  de la bitácora le llega por la variable de entorno `BITACORA_FALSA`) que anota `gh $*` en esa bitácora y responde:
  - si `$*` contiene `packages`: no imprime nada y sale 0 (paquete sin versiones);
  - si no, y `$*` contiene `users/graneros-municipalidad`: si `$FALSO_TIPO` es `falla` sale 1; si no, imprime
    `$FALSO_TIPO` y sale 0;
  - cualquier otra cosa: sale 0.
  Corre `$script` con `new Symfony\Component\Process\Process(['bash', '-c', $script], $dirTemporal, [...entorno])`,
  con el directorio temporal como directorio de trabajo (el script escribe `err.txt` relativo y no debe quedar en el
  repo)
  y entorno `PATH="$bin:".getenv('PATH')`, `GITHUB_REPOSITORY_OWNER=Graneros-Municipalidad`,
  `PAQUETES=paginaweb-graneros`, `KEEP=3`, `SIMULAR=true`, `GH_TOKEN=x`, `GITHUB_ACTOR=x`, `FALSO_TIPO=$tipo`,
  `BITACORA_FALSA=<dir temporal>/bitacora`, timeout 30 s; devuelve `'salida' => $proceso->getOutput().$proceso->getErrorOutput()`
  (el `::error::` sale por stdout) y borra el temporal al final. Todas las cadenas esperadas de esta tarea van entre
  comillas simples de PHP o en nowdoc (`'/$PREFIJO/$OWNER/...'` entre dobles interpolaría y el rojo saldría por un
  error de PHP, no por el comportamiento).
- `it('con dueño organización lista los paquetes por /orgs')`: `Organization` → código 0; la bitácora contiene
  `/orgs/graneros-municipalidad/packages/container/paginaweb-graneros/versions?per_page=100` y no contiene
  `/users/graneros-municipalidad/packages`.
- `it('con dueño usuario lista los paquetes por /users')`: `User` → código 0; la bitácora contiene
  `/users/graneros-municipalidad/packages/container/paginaweb-graneros/versions?per_page=100`.
- `it('si no puede consultar el tipo de dueño falla sin borrar nada')`: `falla` → código ≠ 0; la salida contiene
  `No se pudo consultar el tipo de graneros-municipalidad` y `No se borró nada`; la bitácora no contiene `packages`.
- `it('con un tipo de dueño inesperado falla sin borrar nada')`: `Bot` → código ≠ 0; la salida contiene
  `Tipo de dueño inesperado para graneros-municipalidad: Bot`; la bitácora no contiene `packages`.
- `it('borrar usa el mismo prefijo que listar')`: el texto del script no contiene `/users/$OWNER/` y contiene
  `gh api -X DELETE "/$PREFIJO/$OWNER/packages/container/$PKG/versions/$ID"`.
- Todos los casos que ejecutan el script llevan
  `->skip(fn (): bool => trim((string) shell_exec('command -v bash')) === '' || trim((string) shell_exec('command -v jq')) === '', 'sin bash o jq')`
  (el script usa `jq` aunque la lista venga vacía).

Rojo:

```
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-rollback-limpieza 2 --rojo './vendor/bin/pest --log-junit /tmp/web-rl-t2-rojo.xml tests/Unit/LimpiezaGhcrTest.php; ! python3 -I .superpowers/minimax/web-rollback-limpieza/junit-rojo.py /tmp/web-rl-t2-rojo.xml "con dueño organización lista los paquetes por /orgs" "si no puede consultar el tipo de dueño falla sin borrar nada" "con un tipo de dueño inesperado falla sin borrar nada" "borrar usa el mismo prefijo que listar"'
```

Igual que en la Tarea 1: con los cuatro casos en rojo el comando sale 1 y `verificar.sh --rojo` sale 0. («con dueño
usuario …» pasa ya sobre la base: regresión.)

### Implementación (mínima)

En el `run` de `limpieza-ghcr.yml`, justo después de la definición de `mb()` y antes de `for PKG in $PAQUETES`,
copiar el bloque de atencionvecino (comentario incluido, adaptado):

```bash
          # El dueño puede ser una organización (Graneros-Municipalidad) o una
          # cuenta de usuario (muni-graneros), y la API de paquetes usa un
          # prefijo distinto para cada caso: con el equivocado la lista sale
          # vacía y la limpieza no borra NADA, en silencio. Por eso el tipo se
          # consulta antes y, si no se puede, se falla en vez de adivinar.
          if ! TIPO="$(gh api "users/$OWNER" --jq .type 2>/dev/null)"; then
              echo "::error::No se pudo consultar el tipo de $OWNER: la API de paquetes necesita /orgs o /users. No se borró nada."
              exit 1
          fi
          case "$TIPO" in
              Organization) PREFIJO='orgs' ;;
              User) PREFIJO='users' ;;
              *)
                  echo "::error::Tipo de dueño inesperado para $OWNER: ${TIPO}. No se borró nada."
                  exit 1
                  ;;
          esac
```

Y en `:65` y `:176` cambiar `/users/$OWNER/` por `/$PREFIJO/$OWNER/`. Nada más.

### Verde

```
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-rollback-limpieza 2 './vendor/bin/pest --fail-on-empty-test-suite tests/Unit/LimpiezaGhcrTest.php && timeout 90 "$HOME/.local/bin/actionlint" .github/workflows/limpieza-ghcr.yml && ./vendor/bin/pint --test tests/Unit/LimpiezaGhcrTest.php'
```

Debe salir 0. Antes del primer verde, correr `./vendor/bin/pint tests/Unit/LimpiezaGhcrTest.php`. Commit: `fix(ghcr): la limpieza usa /orgs o /users según el tipo de dueño`.

## Final

```
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-rollback-limpieza final 'bash .superpowers/minimax/web-rollback-limpieza/feature-sin-app.sh /tmp/web-rl-final.xml tests/Unit/VueltaAtrasPullMissingTest.php tests/Unit/LimpiezaGhcrTest.php tests/Feature/DespliegueSinDependenciaDelRegistroTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Unit/MigracionesNuncaSolasTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/ComposeProduccionTest.php tests/Unit/ImagenEnMinusculasTest.php -- --fail-on-empty-test-suite && timeout 90 "$HOME/.local/bin/actionlint" -ignore "label .municipal. is unknown" .github/workflows/desplegar.yml .github/workflows/limpieza-ghcr.yml && /usr/local/bin/red-team-fuzzer . && /usr/local/bin/universal-pattern-detector --with-semgrep . && bash .superpowers/minimax/web-rollback-limpieza/estado-limpio.sh'
```

Debe salir 0. `actionlint` sin `timeout` se ha colgado (futex) en este equipo; con `timeout 90` termina en menos de
un segundo. Si sale 124, repetir el mismo comando una vez; si vuelve a dar 124, `bloqueo.md`. `-ignore` es solo para la
etiqueta del runner propio `municipal` (`desplegar.yml:247`), que actionlint no conoce. `estado-limpio.sh` (se corre después de los dos commits) sale ≠0 si `git status --short --untracked-files=all`
muestra algo distinto de los tres ` D public/...` (por ejemplo `tests/Unit/ZzSinApp*` o `err.txt`). Los escáneres
están en `/usr/local/bin`; si alguno sale 127, `bloqueo.md`.

## Pendiente en GitHub (para el revisor)

PHPStan nivel 8 y la suite completa (incluidos los Feature con la app arrancada y el vendor del lock) corren en el CI
del PR. No se puede probar en local el `docker compose up --pull missing` real; la versión de Compose del VPS (v5.8.0)
lo soporta y atencionvecino lo usa en producción.

## Fuera de alcance

- Release a main y despliegue. `docs/`, otros workflows, `docker-compose.prod.yml` (su `pull_policy: always` se
  queda: el despliegue normal debe bajar siempre la imagen nueva).
- Los 7 fallos locales de MFA por el vendor desfasado.
- `docs/` y los `README*.md`: el arquitecto buscó `pull_policy: never|rollback-pull-policy|ARCHIVO_PULL_ROLLBACK` y no
  hay coincidencias; no hay documentación que actualizar.

## Detección de flags en el doble (obligatorio)

La rama del doble se elige con `case "\$linea" in *"--pull missing"*) … ;; *) … ;; esac` (con `nunca=1` evaluado
antes), nunca con `grep` de un patrón que empiece por `-` sin `--` (`grep -q '--pull missing'` sale 2 y se lee como
«no coincide»).

## Cierre de la crítica

Sellado con `ARQ_CRITICA_PLAN=0` tras cuatro rondas de Opus: todas sus objeciones se incorporaron (las de la cuarta,
en las dos secciones de arriba y en la rama `nunca=1`); lo que quedaba eran precisiones de redacción, sin defectos de
diseño ni de seguridad (Opus: «No encontré riesgos de inyección, SSRF ni secretos»).

PLAN_LISTO
