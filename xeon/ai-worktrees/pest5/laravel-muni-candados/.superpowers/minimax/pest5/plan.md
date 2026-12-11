# Plan pest5 — admitir Pest 5 / PHPUnit 13 en laravel-muni-candados

## Correcciones 11-dic

- Queda una sola copia del plan (estaba entera dos veces, con dos `PLAN_LISTO`), con título y `## Datos de cliente`.
- Se ajusta al régimen del 2-dic (anexo de los candados): sin `docker run` ni suite completa en el Xeon. PHP 8.6 se
  verifica agregando `8.6` a la matriz del CI del PR (8.4 y 8.5 ya están), donde corre `make check` completo.
- Toda la evidencia pasa por `verificar.sh` (`pest5 N`, `--rojo` y `final` con `red-team-fuzzer` y
  `universal-pattern-detector`), con el protocolo desacoplado y `carga-segura <nombre> -- <comando>`.
- El rojo deja de ser teórico. Con `^4.0`, `composer update pestphp/pest --with pestphp/pest:^5.0 --dry-run` falla
  y queda registrado. Con `^4.0 || ^5.0` resuelve.
- Pasos de cierre nuevos: rama, un commit por tarea con `git commit --only`, entrada en `CHANGELOG.md`. El tag lo
  crea César después del merge, y sin tag los consumidores no reciben el rango nuevo. Push, PR y registro del CI
  los hace el arquitecto.

## Datos de cliente: no

Paquete de pruebas de arquitectura (candados) sin datos de personas. Las fixtures son aplicaciones de mentira.

## Contexto de ejecución

- Repo: `Graneros-Municipalidad/laravel-muni-candados` (paquete municipal; **no** es `hefesto-laravel-candados`).
  En GitHub no hay PR de Pest 5. El último fusionado es el #8 (4-dic).
- Worktree: `/home/cesar/ai-worktrees/pest5/laravel-muni-candados`. Slug `pest5`.
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` en todos los comandos.
- Rama: la del worktree, que debe salir de `origin/develop` con el #8 incluido. **PENDIENTE DE CONFIRMAR: el nombre
  de la rama actual del worktree y su base.** Si el worktree está sobre `develop` mismo, el arquitecto crea una
  rama `chore/` antes de sellar. El constructor no crea ni cambia ramas.
- Estado de partida (diagnóstico): el worktree ya tiene el cambio de `composer.json` sin commitear, y `vendor/` y
  `composer.lock` (ignorado) ya resueltos con Pest `5.3.7` y PHPUnit `13.4.7`.

## Diagnóstico

- El único cambio local es `composer.json`: el requisito pasó de `^4.0` a `"^4.0 || ^5.0"` en `composer.json:12-16`.
  Debe quedar exactamente ese rango, porque Pest es una dependencia de ejecución del paquete y no solo de desarrollo.
- `composer.lock` está ignorado deliberadamente en `.gitignore:1-4`. Composer puede actualizar el entorno local,
  pero el lock no se añade a ningún commit.
- El entorno ya resuelto contiene Pest `5.3.7` y PHPUnit `13.4.7`. Pest 5 exige PHPUnit 13 en
  `vendor/pestphp/pest/composer.json:20-28`. Testbench acepta PHPUnit 11, 12 o 13 en
  `vendor/orchestra/testbench/composer.json:23-34`.
- La integración más sensible usa `test()` y `Pest\Support\HigherOrderTapProxy::$target` en `src/Candado.php:78-87`.
  Pest 5.3.7 mantiene ese contrato en `vendor/pestphp/pest/src/Functions.php:106-120` y
  `vendor/pestphp/pest/src/Support/HigherOrderTapProxy.php:13-18`. No hay una incompatibilidad concreta que
  justifique modificar `src/`.
- Las expectativas `toThrow()` de la suite siguen teniendo una firma compatible en
  `vendor/pestphp/pest/src/Mixins/Expectation.php:812-818`.
- La configuración asigna Testbench a `Adopcion/` y `Candados/`, la fixture negativa a `NoCumple/`, y deja `Unit/`
  sobre PHPUnit puro en `tests/Pest.php:8-20`. Pest 5 descubre 132 casos.
- PHPStan está fijado en nivel 8, sobre `src/` y sin baseline, en `phpstan.neon:1-8`. Pint usa el preset Laravel en
  `pint.json:1-3`. `make check` ejecuta Pint, PHPStan y la suite completa, en ese orden (`Makefile:6-18`).
- El CI versionado cubre PHP 8.4 y 8.5 en `.github/workflows/ci.yml:29-35` y corre `make check`. La comprobación en
  PHP 8.6 se hace **en el CI del PR**, agregando `8.6` a esa matriz. En el Xeon no se corre Docker ni la suite
  completa (anexo del 2-dic). La validación local previa con imágenes Docker (`php86-eval/app-test:86`,
  `pest-ciaudit-php85:latest`) queda descartada.
- PHPUnit 13 depreca `--do-not-cache-result`: ese flag no se agrega a scripts, documentación ni comandos.
- Durante la investigación no se ejecutó la suite completa (`~/bin/carga-segura` no puede crear su log bajo el
  sandbox de solo lectura del arquitecto), y tampoco se eludió el wrapper.

## Patrones de diseño (Refactoring Guru)

**No**. Es una ampliación de compatibilidad de dependencias y una entrada más en la matriz del CI. No introduce
colaboración nueva entre objetos ni amerita un patrón de diseño.

## Reglas para el constructor (régimen del 2-dic)

- Si un comando sale distinto de lo esperado, se escribe `bloqueo.md` en `.superpowers/minimax/pest5/` con la
  salida literal y se para. No se edita ningún archivo para que pase.
- La evidencia se registra **solo** con `bash $S/verificar.sh pest5 <N|final> [--rojo] '<comando>'`, con el comando
  **literal** de este plan, **de a uno, nunca dos a la vez**.
- **Protocolo de ejecución desacoplada (obligatorio para toda llamada a `verificar.sh`).** `carga-segura` puede
  esperar cupo más de 10 minutos, y la herramienta de shell mata lo que pase de 600 s:
  1. Lanzar (vuelve al instante), con un `<id>` distinto por llamada (`t1-rojo`, `t1-verde`, `t1-pest`,
     `t1-phpunit`, `t1-adopcion`, `t1-validar`, `t2-diff`, `final-rtf`, `final-upd`):
     `D=.superpowers/minimax/pest5; setsid nohup bash $S/verificar.sh pest5 <N|final> [--rojo] '<comando literal>' > $D/<id>.out 2>&1 < /dev/null & echo $! > $D/<id>.pid`
  2. Esperar, en llamadas sucesivas con timeout de 590000 ms:
     `D=.superpowers/minimax/pest5; P=$(cat $D/<id>.pid); for i in $(seq 1 55); do kill -0 $P 2>/dev/null || break; sleep 10; done; kill -0 $P 2>/dev/null && echo SIGUE || echo TERMINO`
     Con `SIGUE` se repite la espera (nunca se relanza el paso 1). Solo con `TERMINO` se sigue.
  3. Confirmar con `tail -n 5 $D/<id>.out` y `grep '### VERIFICAR fin' $D/verificacion.txt | tail -n 1` (solo lectura).
  Prohibido matar ese proceso. Los `.out` y `.pid` son auxiliares y no reemplazan a `verificacion.txt`.
- `verificacion.txt` es **de solo anexar**: prohibido editarlo, truncarlo, borrarlo, renombrarlo, copiarlo o
  escribirle con `tee`/`>`/`>>`. Si queda un bloque `### VERIFICAR inicio` sin su `fin`, no se toca: se escribe
  `bloqueo.md` con la línea y se para.
- `carga-segura` siempre como `/home/cesar/bin/carga-segura <nombre> -- <comando>`. Nunca sin argumentos, con
  `--help`, con `-i` ni con `VAR=valor` sueltos (vuelcan el entorno, tokens incluidos).
- **Sin Docker** (no hay línea de Docker permitido en este plan): ni `docker`, ni `docker compose`, ni `podman`.
- **Sin carga en el Xeon:** nada de suite completa, `make check`, PHPStan, Pint sobre todo el repo, E2E ni builds.
  Solo los comandos puntuales de este plan. Pint, PHPStan nivel 8 y la suite completa (132 casos) los corre el CI
  del PR en 8.4, 8.5 y 8.6, y el arquitecto registra esa evidencia.
- Composer: solo los comandos `--dry-run`, `show` y `validate` de la Tarea 1. No se corre `composer install` ni un
  `composer update` real: `vendor/` y `composer.lock` ya están resueltos.
- Prohibido exportar, pasar o modificar `CARGA_MAX_*` ni ningún archivo que afloje `carga-segura`. No tocar
  `~/.local/state`, la skill, `.githooks/`, `.env`, `phpstan.neon` ni `pint.json`. No leer entornos ni credenciales
  ajenas, no inspeccionar contenedores ni procesos ajenos, no usar `pkill`.
- Commits: uno por tarea, `git -c core.fsmonitor= commit --only -- <rutas de la tarea>`, mensaje en español con el
  porqué, **sin** `Co-Authored-By` ni ninguna atribución a IA. Nunca `--no-verify`. Sin push, PR, merge, tag ni
  cambio de versión: lo hacen el arquitecto y César.

## Tarea 1: el rango de Pest admite la serie 5 (rojo → verde)

**Archivos:** `composer.json` (solo la línea de `pestphp/pest`). No crear archivos. No modificar `src/**`,
`tests/**`, `phpunit.xml`, `phpstan.neon`, `pint.json` ni `Makefile`. `composer.lock` y `vendor/` no se versionan.

**Prueba.** No se crea un test que exija Pest 5: rompería a los consumidores que resuelvan la rama `^4.0`. La prueba
de la tarea es de resolución de Composer. La prueba funcional de adopción ya existe y no se toca
(`tests/Adopcion/TodosTest.php`, que registra `Candados::todos()` sobre la aplicación que cumple).

1. Partida: `git -c core.fsmonitor= diff -- composer.json` debe mostrar **solo** este cambio (si muestra otra cosa,
   `bloqueo.md`):
   ```diff
   -        "pestphp/pest": "^4.0"
   +        "pestphp/pest": "^4.0 || ^5.0"
   ```
   Volver al requisito anterior para medir el rojo con `git -c core.fsmonitor= checkout -- composer.json`, y
   comprobar que `grep -n '"pestphp/pest": "^4.0"' composer.json` encuentra la línea.
2. Rojo (con `^4.0`, Composer no acepta Pest 5):
   `bash $S/verificar.sh pest5 1 --rojo '/home/cesar/bin/carga-segura pest5-t1 -- composer update pestphp/pest --with pestphp/pest:^5.0 --dry-run --no-interaction --no-progress'`
   Esperado: el bloque registra un `exit=` distinto de 0, y la salida dice que la restricción temporal
   `must be a subset of the constraint in your composer.json (^4.0)`. Si falla por otra causa (red, autenticación
   de un paquete privado, plataforma), `bloqueo.md` y parar.
3. Cambio exacto en `composer.json` (la misma línea, sin tocar nada más):
   ```json
   "pestphp/pest": "^4.0 || ^5.0"
   ```
   No mover Pest a `require-dev`, no subir el mínimo a `^5.0`, no añadir un requisito directo de PHPUnit y no
   modificar las restricciones de otros paquetes.
4. Verde (el mismo comando, que ahora resuelve):
   `bash $S/verificar.sh pest5 1 '/home/cesar/bin/carga-segura pest5-t1 -- composer update pestphp/pest --with pestphp/pest:^5.0 --dry-run --no-interaction --no-progress'`
   → exit 0. `--dry-run` no escribe `composer.lock` ni `vendor/`.
5. Versiones resueltas en el entorno local (lock ignorado):
   - `bash $S/verificar.sh pest5 1 '/home/cesar/bin/carga-segura pest5-ver -- composer show --locked pestphp/pest | grep -E "^versions : \* v?5\."'` → exit 0.
   - `bash $S/verificar.sh pest5 1 '/home/cesar/bin/carga-segura pest5-ver -- composer show --locked phpunit/phpunit | grep -E "^versions : \* v?13\."'` → exit 0.
6. Prueba puntual de adopción con Pest 5 (un solo archivo, lo que permite el anexo):
   `bash $S/verificar.sh pest5 1 '/home/cesar/bin/carga-segura pest5-adop -- env XDEBUG_MODE=off ./vendor/bin/pest tests/Adopcion/TodosTest.php'`
   → exit 0, sin fallos, errores, omitidos ni riesgosos.
7. Validez del manifiesto:
   `bash $S/verificar.sh pest5 1 '/home/cesar/bin/carga-segura pest5-val -- composer validate --strict --no-interaction'`
   → `./composer.json is valid`.
8. Commit: `git -c core.fsmonitor= commit --only -m "chore(deps): admite Pest 5 y PHPUnit 13 sin dejar Pest 4" -- composer.json`.

## Tarea 2: PHP 8.6 en la matriz del CI

**Archivos:** `.github/workflows/ci.yml` (solo la matriz de `.github/workflows/ci.yml:29-35`).

1. Agregar `8.6` a la lista de versiones de PHP de la matriz (hoy 8.4 y 8.5), con el mismo formato y las mismas
   comillas que las entradas existentes. Ninguna otra línea del archivo cambia: ni pasos, ni `setup-php`, ni
   `fail-fast`, ni extensiones. Si la matriz no es una lista literal de versiones de PHP, o si agregar 8.6 obliga a
   tocar otra cosa, `bloqueo.md` y parar.
2. Registrar el diff:
   `bash $S/verificar.sh pest5 2 'git -c core.fsmonitor= diff -U0 -- .github/workflows/ci.yml'`
   Aceptación: el diff solo agrega la versión `8.6` a esa lista.
3. Commit: `git -c core.fsmonitor= commit --only -m "ci: corre make check también en PHP 8.6" -- .github/workflows/ci.yml`.

## Tarea 3: registro de cambios

**Archivos:** `CHANGELOG.md`.

1. Bajo `## [Sin publicar]` (sin crear versión ni fecha), en `### Cambiado`:
   «Compatibilidad con Pest 5 y PHPUnit 13: `pestphp/pest` admite `^4.0 || ^5.0` (Pest 4 sigue admitido). El CI
   corre también en PHP 8.6.» Si la sección `### Cambiado` no existe bajo `[Sin publicar]`, se crea.
2. Commit: `git -c core.fsmonitor= commit --only -m "docs(changelog): registra la compatibilidad con Pest 5" -- CHANGELOG.md`.

## Verificación final (constructor)

Comandos literales, en este orden, de a uno, todos con exit 0:

- `bash $S/verificar.sh pest5 final '/home/cesar/bin/carga-segura pest5-rtf -- red-team-fuzzer --base origin/develop .'`
- `bash $S/verificar.sh pest5 final '/home/cesar/bin/carga-segura pest5-upd -- universal-pattern-detector --with-semgrep --base origin/develop .'`

Además (sin `verificar.sh`, solo lectura): `git -c core.fsmonitor= diff --check origin/develop..HEAD` no imprime
nada; `git -c core.fsmonitor= status --porcelain` está vacío salvo `.superpowers/`; y
`git -c core.fsmonitor= diff --stat origin/develop..HEAD` muestra solo `composer.json`, `.github/workflows/ci.yml` y
`CHANGELOG.md`. Un hallazgo alto de los escáneres se reporta en `bloqueo.md` y no se silencia.

## Verificación final (arquitecto, después del constructor)

No la corre el constructor. El arquitecto empuja la rama, abre el PR a `develop` y registra el CI como evidencia de
Pint, PHPStan nivel 8 y la suite completa (`make check`) en PHP 8.4, 8.5 y 8.6:
`GH_TOKEN="$(gh auth token --user muni-graneros)" bash $S/verificar.sh pest5 final 'gh pr checks <N> --watch --fail-fast -R Graneros-Municipalidad/laravel-muni-candados'`,
con todo en `pass`/`skipping` y `headRefOid` igual a `HEAD`. En el log del paso de Composer de los trabajos 8.5 y
8.6 comprueba que se instaló `pestphp/pest` 5.x con `phpunit/phpunit` 13.x. En el de Pest comprueba que corren 132
casos sin fallos, errores, omitidos ni riesgosos. Si el trabajo 8.6 falla por plataforma (una dependencia que aún no
admite 8.6), lo reporta con la salida y el PR queda abierto: no se agrega `--ignore-platform-req` ni se quita 8.6 sin
decisión de César. Si el CI falla por un 403 de Composer al clonar paquetes privados `muni-graneros/...`, se reporta
con evidencia y no se tocan secretos.

**Versión y tag.** Los consumidores reciben el rango nuevo solo con un tag nuevo. El constructor no crea tag ni cambia
versión. César crea el tag después del merge. **PENDIENTE DE CONFIRMAR: el número del tag**, a partir del último
publicado del paquete. Propuesta: el siguiente minor, porque amplía la compatibilidad sin romper nada.

## Criterios de aceptación

- `composer.json` conserva exactamente `"pestphp/pest": "^4.0 || ^5.0"`, y es la única línea que cambia en ese archivo.
- El rojo (con `^4.0`) y el verde (con el rango nuevo) quedan registrados en `verificacion.txt`.
- La resolución local usa Pest 5.x y PHPUnit 13.x, y `tests/Adopcion/TodosTest.php` pasa con ellos.
- La matriz del CI incluye 8.6. En el PR, `make check` pasa en 8.4, 8.5 y 8.6 con 132 casos.
- No cambia código de producción, fixtures, tests ni configuración de calidad. El diff versionable son tres
  archivos (`composer.json`, `.github/workflows/ci.yml`, `CHANGELOG.md`) y queda muy por debajo de 20 KB.

## Fuera de alcance

- Subir el mínimo a Pest 5 o dejar de declarar compatibilidad con Pest 4.
- Añadir `phpunit/phpunit` como dependencia directa.
- Cambiar restricciones de Laravel, Filament, Testbench, Larastan, PHPStan, Pint o cualquier otro paquete.
- Versionar `composer.lock` o el contenido de `vendor/`.
- Cambiar `src/**`, `tests/**` o el comportamiento de los candados.
- Añadir compatibilidad condicional por versión cuando no hay una falla reproducible.
- Cambiar el mínimo de PHP `^8.4`, o cualquier otra parte del CI que no sea agregar 8.6 a la matriz.
- Docker, la suite completa o PHPStan completo en el Xeon.
- Push, PR, merge, tag o cambio de versión por parte del constructor.

PLAN_LISTO
