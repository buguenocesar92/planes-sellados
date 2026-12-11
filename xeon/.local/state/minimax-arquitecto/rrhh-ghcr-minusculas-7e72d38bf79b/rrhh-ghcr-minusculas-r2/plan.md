# rrhh-ghcr-minusculas-r2 — nombre de la imagen en minúsculas

## Por qué r2

El intento con el plan `rrhh-ghcr-minusculas` se detuvo en el paso 0c (`../rrhh-ghcr-minusculas/bloqueo.md`): el
`vendor/` del worktree no tiene `spatie/laravel-passkeys` (está en `composer.lock`) y el `php` local es 8.4 frente al
8.5 del proyecto. Todo test de `tests/Feature/` arranca la aplicación y muere con «Trait InteractsWithPasskeys not
found» (`app/Models/User.php:19`). `composer install` y Docker siguen prohibidos en el Xeon. Por eso r2 corre en local
solo los tests de `tests/Unit/` (que no arrancan la aplicación) y deja los dos tests de `tests/Feature/` para el CI de
GitHub del PR, que el arquitecto exige en verde con `gh pr checks`. El contenido de la tarea no cambia.

Estado heredado: `tests/Unit/ImagenEnMinusculasTest.php` (nuevo) y el caso reescrito de
`tests/Feature/WorkflowDeDespliegueTest.php` ya están escritos y sin commitear; `cd.yml` está sin tocar. El constructor
los revisa contra este plan. Orden: primero el paso 0 (punto de partida); después, las diferencias conocidas del
archivo heredado de abajo; después, 0a, 0b y 0c. Diferencias conocidas:
- (a) `tests/Unit/ImagenEnMinusculasTest.php`: renombrar `RUN_FIJADOR` (`:20`), `esFijadorDeImagen` (`:25`),
  `indiceDePasoConNombre` (`:33`), `indiceDelFijador` (`:47`) y `ejecutarFijador` (`:61`) a `IMAGEN_MINUSCULAS_RUN_FIJADOR`,
  `imagenMinusculasEsFijador`, `imagenMinusculasIndiceDePaso`, `imagenMinusculasIndiceDelFijador` e
  `imagenMinusculasEjecutarFijador`, con todas sus llamadas.
- (b) Mismo archivo, caso 1 (`:80-101`): agregar al final, antes de `});`,
  `expect(stripos($texto, 'ghcr.io/graneros-municipalidad/'))->toBeFalse('El nombre de la imagen no se escribe a mano.');`
  y la misma línea con `'ghcr.io/muni-graneros/'`.
- `tests/Feature/WorkflowDeDespliegueTest.php`: el caso ya está reescrito en `:113-133` (comentario en `:114-118`) con
  las cuatro aserciones pedidas. Se revisa contra la sección de abajo y no se vuelve a reescribir: las referencias
  `:113-122`/`:114-116` de abajo son de la base 11594e7.

Comprobado por el arquitecto sobre el árbol actual: ningún otro test (Unit o Feature) exige `github.repository` ni
`IMAGEN` en un `env:` de `cd.yml`; los únicos que mencionan `IMAGEN` son `CdEsperaAlCiYVuelveAtrasTest` y
`WorkflowRunRamaRealTest` (corren en local) y `VersionDeFrankenPhpTest` (un `Makefile` de prueba, ajeno). Tampoco
hay otra definición global de `RUN_FIJADOR`, `esFijadorDeImagen`, `indiceDePasoConNombre`, `indiceDelFijador` ni
`ejecutarFijador` en `tests/`; todos los nombres globales del test nuevo llevan prefijo: `IMAGEN_MINUSCULAS_RUN_FIJADOR`, `imagenMinusculasEsFijador`,
`imagenMinusculasIndiceDePaso`, `imagenMinusculasIndiceDelFijador` e `imagenMinusculasEjecutarFijador` (el intento r1
los dejó sin prefijo: se renombran), y ningún otro nombre global sin ese prefijo.

## Diagnóstico

Desde la transferencia a la organización `Graneros-Municipalidad`, `github.repository` trae mayúsculas.
`.github/workflows/cd.yml` arma el nombre de la imagen con esa variable:

- `cd.yml:49` (workflow, `env:`): `IMAGEN: ghcr.io/${{ github.repository }}`.
- `cd.yml:314` (job `desplegar`, `env:`): `IMAGEN: ghcr.io/${{ github.repository }}`.

El despliegue del 4-dic (run 47315147910, commit 791d5600, release #137) murió en el job `construir`, paso
«Construir la imagen»: `invalid tag "ghcr.io/Graneros-Municipalidad/rrhh-graneros:latest": repository name
must be lowercase`. No se publicó imagen y producción quedó en Laravel 13.42.0 (CVE-2026-142610).

atencionvecino ya lo corrigió (PR #193, commit de merge 6030625f en `Graneros-Municipalidad/atencionvecino`, `imagen.yml`; la copia local `~/Dev/muni/atencionvecino` está desactualizada): quitó `IMAGEN` del `env:` y la define en un paso con
`echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"`. Se replica ese patrón.

## Patrones de diseño (Refactoring Guru)

No amerita patrón: es un cambio de configuración de un workflow (quitar una clave de `env:` y agregar un paso de una
línea) más tests de contrato. No hay clases ni comportamiento de la aplicación que modelar; un patrón agregaría
estructura sin problema que resolver.

## Tarea 1 — IMAGEN en minúsculas en `construir` y `desplegar`

Cambios en `.github/workflows/cd.yml`, y nada más del workflow:

1. Borrar la línea `IMAGEN: ghcr.io/${{ github.repository }}` del `env:` del workflow (`:49`) y la del `env:` del
   job `desplegar` (`:314`). El resto de cada bloque `env:` queda intacto.
2. En el job `construir`, agregar como PRIMER paso (antes del `actions/checkout`):
   ```yaml
      # Docker rechaza mayúsculas en el nombre de una imagen. Desde el paso a la
      # organización Graneros-Municipalidad, `github.repository` las trae.
      - name: Nombre de la imagen en minúsculas
        shell: bash
        run: echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"
   ```
   (`shell: bash` porque `${VAR,,}` es de bash.)
3. En el job `desplegar`, agregar el mismo paso (mismo `name`, `shell` y `run`) inmediatamente DESPUÉS del paso
   «Aislar la sesión de Docker de este job» y antes de «Entrar al registro de GitHub».
4. Ningún otro job (`vigencia` u otros) usa `IMAGEN`; si el constructor encuentra otro uso de `env.IMAGEN` o
   `${IMAGEN}` en un job sin el paso, se detiene y escribe `bloqueo.md`.

### Test de aceptación — `tests/Unit/ImagenEnMinusculasTest.php` (nuevo)

Estilo de `tests/Unit/WorkflowRunRamaRealTest.php` (`declare(strict_types=1)`, `Symfony\Component\Yaml\Yaml`).
Descripciones literales de los `it()`: caso 1 `'ningún env arma la imagen con github.repository'`; caso 2
`'cada job que usa la imagen la fija en minúsculas antes de usarla'`; caso 2b `'candado consumidores de la imagen son construir y desplegar'`;
caso 3 `'en construir el fijador es el primer paso'`; caso 4 `'en desplegar el fijador va entre aislar docker y el login'`;
caso 5 `'el fijador produce un nombre de imagen válido'`; caso 5b `'candado fijador sin minusculas produce nombre invalido'` (2b y 5b empiezan con `candado` y van sin tildes, para filtrarlos).
Casos, todos sobre `Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/cd.yml')`:

1. **Ningún `env:` arma la imagen con `github.repository`:** forma exacta:
   `expect(array_key_exists('IMAGEN', $flujo['env'] ?? []))->toBeFalse('…')`; dentro de
   `foreach ($flujo['jobs'] as $nombre => $job)`, lo mismo con `$job['env'] ?? []`, y dentro de
   `foreach ($job['steps'] ?? [] as $paso)`, lo mismo con `$paso['env'] ?? []` (nada de `toHaveKey` sobre un valor
   que puede faltar). Además, recorriendo `explode("\n", $texto)`, ninguna línea que contenga `IMAGEN` contiene
   `github.repository`; y, sobre el texto crudo (sin distinguir mayúsculas, como el caso Feature que no corre en local),
   `expect(stripos($texto, 'ghcr.io/graneros-municipalidad/'))->toBeFalse('…')` y lo mismo con
   `'ghcr.io/muni-graneros/'` (ni en comentarios: el nombre se arma solo con `${GITHUB_REPOSITORY,,}`); además, sobre el texto crudo de `cd.yml`,
   `expect(str_contains($texto, 'ghcr.io/${{ github.repository'))->toBeFalse('…')` (comillas simples).
2. **Cada job que usa la imagen la fija en minúsculas antes de usarla:** recorrer `array_keys($flujo['jobs'])` en el
   orden del archivo. Un job «usa la imagen» si `str_contains(Yaml::dump($job, 20), 'IMAGEN')`; un paso la usa si
   `str_contains(Yaml::dump($paso, 20), 'IMAGEN')`. El paso fijador se busca con
   `($paso['run'] ?? '') === 'echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"'` (string PHP entre
   comillas simples, para que `$` no se interpole) y además `($paso['shell'] ?? null) === 'bash'`. En cada job que usa la imagen hay exactamente un fijador (`expect(count($fijadores))->toBe(1)`), con
   `expect(array_keys($fijador))->toBe(['name', 'shell', 'run'])` y
   `expect($fijador['name'])->toBe('Nombre de la imagen en minúsculas')` (sin `if`, `continue-on-error` ni `env`), y su índice es
   menor que el de todo otro paso que usa la imagen. La lista de jobs que usan la imagen es exactamente
   `toBe(['construir', 'desplegar'])`, en ese orden.
2b. **Los consumidores reales son los jobs con fijador:** la lista de jobs (en orden de archivo) donde
   `str_contains(Yaml::dump($job, 20), 'env.IMAGEN') || str_contains(Yaml::dump($job, 20), '${IMAGEN}')` es exactamente
   `toBe(['construir', 'desplegar'])`.
3. **En `construir` es el primer paso** (índice 0). Antes de comparar: `expect($indiceFijador)->toBeInt('construir no tiene el paso fijador')`; luego `toBe(0)`.
4. **En `desplegar` va justo después de «Aislar la sesión de Docker de este job»** (índice = el de ese paso + 1). Antes de comparar: `expect($indiceAislar)->toBeInt('desplegar no tiene el paso «Aislar la sesión de Docker de este job»')` y `expect($indiceFijador)->toBeInt('desplegar no tiene el paso fijador')`; luego `expect($indiceFijador)->toBe($indiceAislar + 1)`. Además el paso `name === 'Entrar al registro de GitHub'`
   sigue inmediatamente: `expect($indiceEntrar)->toBeInt('…')` y `expect($indiceEntrar)->toBe($indiceFijador + 1)`. Ningún `false`/`null` llega a una comparación numérica.
5. **El comando produce un nombre válido:** antes de ejecutar, `expect($run)->toBeString('construir no tiene el paso fijador')`. `$tmp = tempnam(sys_get_temp_dir(), 'genv')`; ejecutar
   `new Symfony\Component\Process\Process(['bash', '-c', $run], null, ['GITHUB_REPOSITORY' => 'Graneros-Municipalidad/rrhh-graneros', 'GITHUB_ENV' => $tmp, 'PATH' => getenv('PATH')])`
   (el array de entorno siempre fija `GITHUB_ENV => $tmp` y `GITHUB_REPOSITORY`; nunca se usa `$_ENV` ni `getenv('GITHUB_ENV')`),
   donde `$run` es el `run` LEÍDO DEL YAML del paso fijador de `construir`. Secuencia exacta: `$proceso = new Process([...]); $proceso->run(); expect($proceso->getExitCode())->toBe(0, $proceso->getErrorOutput());`. Exigir además que
   `file_get_contents($tmp)` sea exactamente `"IMAGEN=ghcr.io/graneros-municipalidad/rrhh-graneros\n"` y, con
   `$referencia = substr(rtrim($contenido, "\n"), strlen('IMAGEN='))`, que
   `expect(preg_match('/^[a-z0-9.\/_-]+$/', $referencia))->toBe(1)`. Borrar el temporal con `unlink` (en un `finally`). El test no se salta
   nunca: si falta `bash`, falla. La ejecución va en una función del archivo de test,
   `function imagenMinusculasEjecutarFijador(string $run): string` (crea el temporal, construye el `Process`, llama `->run()`, exige salida 0 con esa misma secuencia, devuelve el
   contenido y borra el temporal en `finally`), que usan los casos 5 y 5b.
5b. **El candado de minúsculas tiene dientes:** `imagenMinusculasEjecutarFijador('echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY}" >> "$GITHUB_ENV"')`
   (string PHP entre comillas simples, sin `,,`) devuelve `"IMAGEN=ghcr.io/Graneros-Municipalidad/rrhh-graneros\n"` y su
   referencia **no** cumple la expresión: `expect(preg_match('/^[a-z0-9.\/_-]+$/', $referencia))->toBe(0)`. Este caso
   pasa también sobre la base (prueba el verificador, no el workflow).

### Test existente que se modifica (el único) — `tests/Feature/WorkflowDeDespliegueTest.php:113-122`

El caso «la imagen se publica bajo el dueño del repositorio, sin nombres escritos a mano» exige hoy el texto
`ghcr.io/${{ github.repository }}`, que este cambio quita. Reescribir solo ese caso, con el mismo objetivo. Su comentario (`:114-116`), que cita `ghcr.io/${{ github.repository }}`
como lo correcto, se reemplaza por uno que explique `ghcr.io/${GITHUB_REPOSITORY,,}`: dueño del repo, en minúsculas porque
Docker las exige. Aserciones:
- `expect(str_contains($contenido, 'ghcr.io/${GITHUB_REPOSITORY,,}'))->toBeTrue('…')`;
- `expect(str_contains($contenido, 'ghcr.io/${{ github.repository'))->toBeFalse('…')`;
- `expect(stripos($contenido, 'ghcr.io/graneros-municipalidad/'))->toBeFalse('…')` y lo mismo con
  `'ghcr.io/muni-graneros/'`.
Siempre strings PHP entre comillas simples (`${…}` entre dobles es interpolación) y sin `toContain()` con mensaje:
la cabecera del archivo (`:7-13`) lo prohíbe.
Ningún otro test existente se toca.

Rojo esperado (local): los casos 1, 2, 3, 4 y 5 del test nuevo fallan sobre la base. El caso reescrito de
`WorkflowDeDespliegueTest` (Feature) no corre en local: también falla sobre la base
11594e7. Los casos 2b y 5b pasan sobre la base: son candados que no dependen del cambio. No se modifican para que fallen.

### Cierre de la tarea (en este orden)

Los pasos 0, 0a, 0b y 0c se ejecutan UNA sola vez. Es un reintento solo si `verificacion.txt` ya tiene un bloque
`--rojo` de la tarea 1 con el comando de 0b Y un bloque verde (exit=0) con el comando de 0c: entonces no se repiten 0 a
0c, se corrige lo que observó la revisión y se sigue desde el paso 1 (pint), con commit nuevo (no `--amend`). Si esos
bloques no existen pero `cd.yml` ya difiere de 11594e7 o hay commits después de 11594e7, se escribe `bloqueo.md` y se
detiene, sin revertir `cd.yml` por cuenta propia.

0. Punto de partida, antes de todo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-ghcr-minusculas-r2 1 'test "$(git rev-parse HEAD)" = 11594e73fa2b607be46efe936106f133712441ae && git diff --quiet -- .github/workflows/cd.yml'`.
   Si sale 1 (HEAD movido o `cd.yml` ya tocado), escribir `bloqueo.md` y detenerse; no se ajusta el test.
   Luego, escrito el test nuevo y reescrito el caso existente, y ANTES de editar `cd.yml`:
   a. Verde de los candados sobre la base (prueba también que el archivo carga):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-ghcr-minusculas-r2 1 './vendor/bin/pest tests/Unit/ImagenEnMinusculasTest.php --filter candado --fail-on-skipped --fail-on-empty-test-suite'`.
   `--fail-on-empty-test-suite` hace que un filtro sin coincidencias salga rojo.
   b. Registrar el rojo; en la salida deben fallar exactamente los casos 1 a 5 del test nuevo, por aserción y no por
   error de carga o de sintaxis:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-ghcr-minusculas-r2 1 --rojo './vendor/bin/pest tests/Unit/ImagenEnMinusculasTest.php --log-junit .superpowers/minimax/rrhh-ghcr-minusculas-r2/rojo-junit.xml'`.
   c. Comprobar que ese rojo es el correcto: sin errores y fallan exactamente, por nombre, los casos 1 a 5 (Pest
   antepone `it ` al nombre en el JUnit, comprobado por el arquitecto):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-ghcr-minusculas-r2 1 'php -r '"'"'$x = simplexml_load_file(".superpowers/minimax/rrhh-ghcr-minusculas-r2/rojo-junit.xml"); $f = []; foreach ($x->xpath("//testcase[failure]") as $t) { $f[] = (string) $t["name"]; } sort($f); echo implode(PHP_EOL, $f), PHP_EOL; $esperados = ["it cada job que usa la imagen la fija en minúsculas antes de usarla", "it el fijador produce un nombre de imagen válido", "it en construir el fijador es el primer paso", "it en desplegar el fijador va entre aislar docker y el login", "it ningún env arma la imagen con github.repository"]; sort($esperados); $ok = count($x->xpath("//testcase[error]")) === 0 && $f === $esperados; exit($ok ? 0 : 1);'"'"''`.
   Si sale 1, el test está mal (carga, sintaxis o excepción): se corrige el test, no el umbral.
   Luego editar `cd.yml`.
1. Formatear: `./vendor/bin/pint tests/Unit/ImagenEnMinusculasTest.php tests/Feature/WorkflowDeDespliegueTest.php` (rutas explícitas, sin `--dirty`).
2. Correr las cuatro líneas de «Verificación» (tarea `1`, `final` y los dos escáneres), tal cual.
3. Commit (ver «Reglas»).

### Verificación

Los dos tests de `tests/Feature/` que leen workflows (`WorkflowDeDespliegueTest`, `AccionesDeCiClavadasTest`) se
verifican en el CI de GitHub del PR, no en local. Líneas exactas (copiar tal cual; `verificar.sh` ya corre la cadena con `bash -c`):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-ghcr-minusculas-r2 1 'set -e; test -z "$(grep -nE "^(function|const) " tests/Unit/ImagenEnMinusculasTest.php | grep -vE "^[0-9]+:(function imagenMinusculas|const IMAGEN_MINUSCULAS_)")"; php -l tests/Feature/WorkflowDeDespliegueTest.php; php -l tests/Unit/ImagenEnMinusculasTest.php; ./vendor/bin/pest tests/Unit/CdEsperaAlCiYVuelveAtrasTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/CiSinTokenEnDiscoTest.php tests/Unit/ImagenEnMinusculasTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test tests/Unit/ImagenEnMinusculasTest.php tests/Feature/WorkflowDeDespliegueTest.php; "$HOME/.local/bin/actionlint" -ignore "label \"municipal\" is unknown" .github/workflows/cd.yml'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-ghcr-minusculas-r2 final 'set -e; test -z "$(grep -nE "^(function|const) " tests/Unit/ImagenEnMinusculasTest.php | grep -vE "^[0-9]+:(function imagenMinusculas|const IMAGEN_MINUSCULAS_)")"; php -l tests/Feature/WorkflowDeDespliegueTest.php; php -l tests/Unit/ImagenEnMinusculasTest.php; ./vendor/bin/pest tests/Unit/CdEsperaAlCiYVuelveAtrasTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/CiSinTokenEnDiscoTest.php tests/Unit/ImagenEnMinusculasTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test tests/Unit/ImagenEnMinusculasTest.php tests/Feature/WorkflowDeDespliegueTest.php; "$HOME/.local/bin/actionlint" -ignore "label \"municipal\" is unknown" .github/workflows/cd.yml'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-ghcr-minusculas-r2 final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-ghcr-minusculas-r2 final 'universal-pattern-detector --with-semgrep .'
```

Sobre el árbol de partida (11594e7 más los dos tests heredados), el arquitecto corrió los dos escáneres: `red-team-fuzzer .`
sale 0 («0 ALTO, 0 MEDIO») y `universal-pattern-detector --with-semgrep .` sale 0 («0 ALTO, 0 MEDIO, 0 BAJO»).
En los escáneres, salida 1 = hallazgo alto. Si el hallazgo está en uno de los tres archivos de esta tarea, se corrige;
si está en otro archivo (hallazgo previo, ajeno a la tarea), no se toca: se escribe `bloqueo.md` con el hallazgo y se
detiene. Nunca se reformula el comando.

Resultado de `actionlint` sobre la base 11594e7, comprobado por el arquitecto antes de sellar: con y sin shellcheck,
sale 1 con un único hallazgo, `cd.yml:280:28: label "municipal" is unknown [runner-label]` (runner self-hosted
propio). Por eso la verificación ignora solo ese mensaje; cualquier otro hallazgo de actionlint, incluido shellcheck,
es rojo. No se agrega `actionlint.yaml` al repo.

## Pendiente en GitHub (para el revisor)

Límite conocido y aceptado: que el caso Feature reescrito falle sobre la base no se demuestra en ningún lado (no corre
en local y en el CI solo se ve con el cambio). Sus cuatro aserciones son textuales sobre `cd.yml` y las cubre, con
rojo registrado, el caso 1 del test Unit nuevo (mismas cadenas: `ghcr.io/${{ github.repository`, y con `stripos`
`ghcr.io/graneros-municipalidad/` y `ghcr.io/muni-graneros/`), salvo la positiva `ghcr.io/${GITHUB_REPOSITORY,,}`, que
cubren los casos 2 y 5.

`tests/Feature/WorkflowDeDespliegueTest.php` (caso reescrito) y `tests/Feature/AccionesDeCiClavadasTest.php` NO se
verifican en local. Un APROBADO de `revisar` cubre el resto; esos dos quedan sin verificar hasta que el arquitecto
publique la rama y `gh pr checks` del PR dé todos los checks en pass/skipping con `headRefOid` = HEAD. Sin eso no
se fusiona.

## Reglas

- Sin Docker, sin `composer install`/`npm`, sin `carga-segura` anidado ni `CARGA_MAX_*`.
- No tocar otros workflows, ni `vendor/`, ni `.githooks`.
- `actionlint` está en `~/.local/bin/actionlint` (comprobado por el arquitecto con `command -v` antes de sellar).
- Commit local: primero `git add -- tests/Unit/ImagenEnMinusculasTest.php` (archivo nuevo; `commit --only` no acepta
  rutas que git no conoce) y luego `git -c core.fsmonitor=false commit --only -- .github/workflows/cd.yml tests/Unit/ImagenEnMinusculasTest.php tests/Feature/WorkflowDeDespliegueTest.php`,
  mensaje en español sin atribución a IA. Sin push.

## Fuera de alcance

- La regla de rama del environment `produccion` frente a `workflow_run` (otro carril).
- paginaweb, ferias-api y plataforma, que tienen el mismo defecto (carriles propios).
- Cualquier cambio de versión de dependencias.
- Riesgo conocido, a cargo del arquitecto: la primera vuelta atrás tras este cambio usaría
  `.ultimo-sha-desplegado`, que apunta a `ghcr.io/muni-graneros/rrhh-graneros:<sha>` (`cd.yml:571,613`), con
  `pull_policy: always`. Antes del despliegue, el arquitecto comprueba en el VPS si esa imagen se puede bajar; si
  no, lo deja anotado y vigila el despliegue. Los valores por defecto de `APP_IMAGE` en `docker-compose.prod.yml`
  no se usan en el despliegue (siempre se pasa `APP_IMAGE`) y quedan para otro carril.
- A cargo del arquitecto antes del merge a main: comprobar que la organización deja a los workflows publicar el
  paquete `ghcr.io/graneros-municipalidad/rrhh-graneros` (atencionvecino ya publicó y desplegó desde
  `ghcr.io/graneros-municipalidad/atencionvecino` el 4-dic, así que la política de la organización lo permite) y, tras la
  primera publicación, que el paquete quede enlazado al repo con acceso de Actions y que el VPS lo baje.
- `docs/DESPLIEGUE.md:42,206` (nombre literal viejo `ghcr.io/muni-graneros/rrhh-graneros`): carril de documentación.
- Acción concreta del arquitecto sobre la vuelta atrás, antes del despliegue: si en el VPS la imagen vieja
  `ghcr.io/muni-graneros/rrhh-graneros:<sha de .ultimo-sha-desplegado>` no se puede bajar pero está en caché local,
  reetiquetarla como `ghcr.io/graneros-municipalidad/rrhh-graneros:<sha>` y reescribir `.ultimo-sha-desplegado` con el
  nombre nuevo; si no está en caché, anotarlo como despliegue sin red de vuelta y vigilarlo.
- `limpieza-ghcr.yml` consulta `/users/$OWNER/packages/...`, ruta de cuenta de usuario y no de organización: otro carril.
- Cierre, a cargo del arquitecto y no del constructor: PR a develop, release a main y despliegue
  (`workflow_run` usa el `cd.yml` de main, así que el fix rige recién cuando llega a main).

PLAN_LISTO
