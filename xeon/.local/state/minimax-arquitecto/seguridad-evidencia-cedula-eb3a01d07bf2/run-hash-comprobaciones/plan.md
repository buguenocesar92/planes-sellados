# Plan run-hash-comprobaciones — comprobaciones previa y posterior de la migración que quita `run_hash` (PR #396)

- **Worktree y rama:** `~/ai-worktrees/seguridad-evidencia-cedula`, rama local `dev28/evidencia-cedula-sin-hash`. Al
  publicar va a `refs/heads/bugfix/evidencia-cedula-sin-hash`.
- **Base:** la punta de la PR más el merge de `origin/develop`, ya hecho y sin conflictos. Es el HEAD al sellar.
- **Pedido de dev-8b para el release 3:**
  - una comprobación previa y otra posterior que corran en el despliegue;
  - sus tests;
  - el orden en `docs/DESPLIEGUE.md`.

## Diagnóstico

- La migración `database/migrations/2026_11_30_120000_minimizar_evidencia_de_cedula_presencial.php:27-62` trabaja así:
  - recorre `Solicitud::query()->chunkById(200)` dentro de `DB::transaction`;
  - en las filas con `metodo === 'cedula_presencial'` y `evidencia.run_hash`, deja la evidencia mínima y guarda por
    Eloquent;
  - escribe una entrada `privacidad.evidencia_minimizada` en la bitácora.
- `verificacion_identidad`, `detalle` y `fundamento_resolucion` usan `CifradoCast`
  (`laravel-muni-shared` v1.26.0, `src/Privacidad/Modelos/Solicitud.php:66-68`).
  - `CifradoCast::descifrar()` (`src/Privacidad/CifradoCast.php:95-106`) lanza `DecryptException('The MAC is invalid.')`
    cuando el payload tiene la forma de un cifrado y no valida.
  - El texto plano anterior al cifrado se devuelve tal cual.
  - Usa `Model::currentEncrypter()`, que acepta la `APP_KEY` y también las `APP_PREVIOUS_KEYS`.
- **Riesgo 1.** Hoy, una fila que no descifra hace fallar la migración a mitad del recorrido, sin decir cuántas filas
  hay en esa situación.
- **Riesgo 2.** No hay ninguna prueba de que, al terminar, no quede `run_hash` ni de que el número de filas siga igual.
- **Riesgo 3 (corte).** `migrate --force` corre antes de recrear la app (`docs/DESPLIEGUE.md:804-824`).
  - Mientras tanto, la versión anterior sigue sirviendo y su `app/Privacidad/VerificacionPresencialCedula.php` todavía
    escribe `run_hash`.
  - Una acreditación hecha en esa ventana queda con `run_hash` y entra después de la migración.
  - Además, siguen entrando solicitudes, así que el total crece.
- **Cómo despliega `imagen.yml`.** Consulta `migrate:status --pending` sobre la imagen nueva sin levantarla, con
  `$COMPOSE run --rm --no-deps app …` (`imagen.yml:807,831`). Sin `APLICAR_MIGRACIONES=true` se detiene antes de migrar
  (`:849-852`). La guarda que corre SIEMPRE va dentro de la migración; el comando artisan es para el runbook.
- **`run_hash` nunca fue una columna.** Es una clave dentro del JSON cifrado. La comprobación posterior revisa las dos
  cosas.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. No hay algoritmos intercambiables ni variantes en tiempo de ejecución. La regla se comparte
con dos clases de servicio corrientes:
- `App\Privacidad\ComprobacionDeEvidenciaDeCedula` mide;
- `App\Privacidad\MinimizadorDeEvidenciaDeCedula` limpia.

Las usan la migración y el comando, así que la regla no se duplica. Ninguna es `final`, para que los tests puedan
sustituirlas en el contenedor. Llamarlo Strategy o Template Method sería forzarlo.

## Tarea 1 — Medición, limpieza compartida y guardas dentro de la migración

### Tests (rojo primero)

Archivo nuevo: `tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php`, con `RefreshDatabase`.
- Las funciones auxiliares van **copiadas con prefijo propio** (`rhc…`) y con una constante propia. No se pueden
  reutilizar las globales de `MinimizarEvidenciaDeCedulaTest.php`, porque se redeclaran.
- Nunca se usa un RUN real de ejemplo. El hash de prueba es `hash('sha256', 'valor-de-prueba')`.
- Las comparaciones de valores crudos van con `expect($a === $b)->toBeTrue()`, para que un fallo no imprima el payload.

Pruebas:
- **c1: medición.** Se crean cuatro solicitudes:
  - dos `cedula_presencial` con `run_hash`;
  - una `cedula_presencial` sin `run_hash`;
  - una `presencial` sin `run_hash`.

  `app(ComprobacionDeEvidenciaDeCedula::class)->medir()` devuelve un `MedicionDeEvidenciaDeCedula` con:
  `total=4`, `maxId` igual al id mayor, `conRunHash=2`, `noDescifran=0` y `columnaRunHash=false`.
  - `resumen()` produce `total=4 max_id=<n> con_run_hash=2 no_descifran=0 columna_run_hash=no`.
  - `resumen()` no contiene el hash.
- **c2: una fila que no descifra se cuenta.**
  - Se reescribe en la base el `verificacion_identidad` de una fila, con
    `DB::table('privacidad_solicitudes')->where('id', …)->update(...)`.
  - El valor nuevo se cifra con una clave distinta:
    `(new Encrypter(Encrypter::generateKey(config('app.cipher')), config('app.cipher')))->encrypt('{"metodo":"cedula_presencial"}', false)`.
  - `medir()` no lanza y da `noDescifran=1`.
  - También cuenta un `detalle` cifrado con esa otra clave. La previa mide las tres columnas cifradas de `Solicitud`:
    `verificacion_identidad`, `detalle` y `fundamento_resolucion`. Una fila cuenta una sola vez aunque fallen varias.
- **c3: la migración aborta sin tocar nada.**
  - Datos: una fila válida con `run_hash` y una fila como la de c2.
  - `migracionMinimizarCedula()->up()` lanza `RuntimeException`. El mensaje contiene `no_descifran=1`, sin
    `getPrevious()` y sin el texto «MAC».
  - El valor crudo de la fila válida no cambia y la bitácora sigue con 0 entradas.
- **c4: las guardas del resultado.** Se prueba directo el método estático
  `MinimizadorDeEvidenciaDeCedula::exigirResultado(MedicionDeEvidenciaDeCedula $antes, MedicionDeEvidenciaDeCedula $despues): void`:
  - con totales distintos, lanza con `total_antes=… total_despues=…`;
  - con `conRunHash > 0` en `$despues`, lanza;
  - con `columnaRunHash` verdadera, lanza;
  - con todo correcto, no lanza.
- **c4b: la reversión, en integración.**
  - Con `$this->instance(ComprobacionDeEvidenciaDeCedula::class, …)` se enlaza una subclase anónima. La primera
    medición delega en la real y la segunda devuelve `total + 1`.
  - `up()` lanza, las filas conservan su `run_hash` (comparando los valores crudos) y la bitácora queda en 0.
- **c5: mismo criterio que la limpieza.**
  - Una fila `presencial` con `run_hash` no cuenta en `conRunHash`, porque solo cuenta `cedula_presencial`, que es lo
    que la migración limpia.
  - Esa fila se informa aparte, en `runHashOtrosMetodos=1`. No bloquea la migración.

### Implementación

- **`app/Privacidad/MedicionDeEvidenciaDeCedula.php`**, `final readonly`.
  - Campos: `total`, `maxId`, `conRunHash`, `runHashOtrosMetodos`, `noDescifran` y `columnaRunHash`.
  - Métodos:
    - `resumen()`: solo números y `sí`/`no`;
    - `totalHasta(int $id)`: ver la Tarea 2.
- **`app/Privacidad/ComprobacionDeEvidenciaDeCedula.php`**, con `medir(?int $hastaId = null): MedicionDeEvidenciaDeCedula`.
  - Lee con `DB::table('privacidad_solicitudes')->select('id', 'verificacion_identidad', 'detalle', 'fundamento_resolucion')->chunkById(500, …)`,
    sin `orderBy`.
  - Descifra cada columna con `CifradoCast::descifrar()`.
  - Hace `catch (DecryptException)`, sin `report()`, sin log y sin `getMessage()`.
  - Cuenta `conRunHash` solo si `metodo === 'cedula_presencial'` y `evidencia` es un array con la clave `run_hash`.
  - `columnaRunHash` sale de `Schema::hasColumn`.
  - Con `$hastaId`, `total` cuenta solo los `id <= $hastaId`. `conRunHash` y `noDescifran` siempre miran toda la tabla.
- **`app/Privacidad/MinimizadorDeEvidenciaDeCedula.php`**.
  - Contiene la limpieza que hoy está dentro de la migración, la misma, fila por fila y por Eloquent con
    `timestamps = false`.
  - `minimizar(): int` devuelve cuántas filas limpió y registra la entrada de bitácora si limpió más de 0.
  - Incluye el estático `exigirResultado(...)`.
- **La migración**, dentro de `DB::transaction`:
  - primero, `$antes = app(ComprobacionDeEvidenciaDeCedula::class)->medir()`. Si `noDescifran > 0`, lanza
    `RuntimeException('Minimización de cédula abortada antes de tocar filas: '.$antes->resumen().'. Revisa APP_KEY/APP_PREVIOUS_KEYS.')`,
    sin `previous`;
  - luego, `app(MinimizadorDeEvidenciaDeCedula::class)->minimizar()`;
  - al final, `$despues = …->medir()` y `MinimizadorDeEvidenciaDeCedula::exigirResultado($antes, $despues)`.

  Medir dentro de la transacción le da a las dos mediciones la misma foto, por REPEATABLE READ. Hay que agregar una
  línea al docblock sobre las guardas. m1 a m6 de `MinimizarEvidenciaDeCedulaTest.php` tienen que seguir pasando sin
  tocarlos.
- **PHPStan** nivel 8 limpio sobre `app/` (phpstan no analiza `database/`) y **Pint** también sobre la migración.

### Verificación
```bash
bash $S/verificar.sh run-hash-comprobaciones 1 --rojo '$HOME/bin/carga-segura seg-rhc -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seguridad-evidencia-cedula tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php'
bash $S/verificar.sh run-hash-comprobaciones 1 '$HOME/bin/carga-segura seg-rhc -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seguridad-evidencia-cedula tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php'
```

## Tarea 2 — Comando del runbook: `privacidad:comprobar-evidencia-cedula {fase}`

### Tests (rojo primero)

Van en el mismo archivo de la Tarea 1.
- **k1, `previa`.**
  - Sale con `SUCCESS` e imprime `total=… max_id=… … no_descifran=0`.
  - Con una fila como la de c2, sale con `FAILURE` e imprime `no_descifran=1`.
  - El payload cifrado de esa fila no aparece en la salida (`doesntExpectOutputToContain`).
- **k2, `posterior --hasta-id=<max_id de la previa> --total=<total de la previa>`.**
  - Después de `up()` sale con `SUCCESS`, aunque se cree una solicitud nueva sin `run_hash` (id mayor que el de la
    previa) después de la previa.
  - Con `--total` distinto, sale con `FAILURE` y dice `total_esperado=… total=…`.
  - Sale con `FAILURE` y `con_run_hash=1` si después de `up()` se crea una fila `cedula_presencial` con `run_hash`. Así
    se simula la acreditación hecha por la versión anterior durante el corte.
- **k3, `limpiar`.** Sobre el caso de k2 con `run_hash`:
  - `privacidad:comprobar-evidencia-cedula limpiar` sale con `SUCCESS` e imprime `limpiadas=1` y el resumen;
  - la `posterior` siguiente sale con `SUCCESS`;
  - `limpiar` usa la misma guarda y aborta si hay filas que no descifran.
- **k4, argumentos inválidos.** Sale con `INVALID` (2) y un mensaje de uso cuando:
  - la fase no existe;
  - `posterior` no trae `--hasta-id` y `--total`;
  - `--total` o `--hasta-id` no son enteros ≥ 0.

### Implementación

- `app/Console/Commands/ComprobarEvidenciaDeCedula.php` tiene la firma:
  `privacidad:comprobar-evidencia-cedula {fase : previa|posterior|limpiar} {--total=} {--hasta-id=}`.
  - La descripción va en español.
  - Usa `self::SUCCESS`, `self::FAILURE` y `self::INVALID`.
  - Lo descubre `withCommands()`; no hay que registrarlo.
- **`posterior`** usa `medir($hastaId)` y falla si se cumple cualquiera de estas condiciones:
  - `noDescifran > 0`;
  - `conRunHash > 0`;
  - `columnaRunHash`;
  - `total` (hasta `--hasta-id`) distinto de `--total`.
- **`limpiar`** corre `DB::transaction` con la misma secuencia que la migración: medir, abortar si algo no descifra,
  `minimizar()` y `exigirResultado`.
- Solo imprime resúmenes numéricos.

### Verificación
```bash
bash $S/verificar.sh run-hash-comprobaciones 2 --rojo '$HOME/bin/carga-segura seg-rhc -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seguridad-evidencia-cedula tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php'
bash $S/verificar.sh run-hash-comprobaciones 2 '$HOME/bin/carga-segura seg-rhc -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seguridad-evidencia-cedula tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php'
```

## Tarea 3 — `docs/DESPLIEGUE.md` y CHANGELOG

En `docs/DESPLIEGUE.md`, justo después de la sección «### Migraciones: nunca solas» (que termina hacia la línea 824) y
antes de «### Paso puntual: release de integración 10», va una sección nueva:
**«### Paso puntual: minimización de la evidencia de cédula (#396)»**. Su contenido, en este orden:

1. Contexto, en dos líneas: la migración quita el hash reversible del RUN y no se revierte. El respaldo de la base lo
   hace `imagen.yml`.
2. **Previa, a mano, antes de encender `APLICAR_MIGRACIONES`.** Va sobre la imagen nueva, sin levantarla, igual que
   `imagen.yml:807,831`:
   ```bash
   cd /srv/app-seguridad/repo
   COMPOSE="docker compose --env-file .env -f docker-compose.yml -f docker-compose.prod.yml"
   APP_IMAGE=ghcr.io/muni-graneros/seguridad-graneros:<sha> $COMPOSE pull app
   APP_IMAGE=ghcr.io/muni-graneros/seguridad-graneros:<sha> $COMPOSE run --rm --no-deps app php artisan privacidad:comprobar-evidencia-cedula previa
   ```
   - El `pull` necesita la sesión de ghcr. Si no está, se usa una primera corrida del despliegue SIN
     `APLICAR_MIGRACIONES`: baja la imagen y se detiene en la compuerta.
   - Se anotan `total` y `max_id`.
   - Con salida 1 el proceso se detiene: hay N filas que no descifran con `APP_KEY` ni con `APP_PREVIOUS_KEYS`, y eso
     se resuelve antes de migrar.
3. **Migración.** Se enciende `APLICAR_MIGRACIONES=true` y se despliega.
   - La migración repite la previa dentro de su transacción y aborta sin tocar filas si algo no descifra.
   - Al final exige el mismo total, sin `run_hash` ni columna. Si falla, revierte.
4. **Posterior**, con la app nueva arriba:
   ```bash
   $COMPOSE exec -T --user www-data app php artisan privacidad:comprobar-evidencia-cedula posterior --hasta-id=<max_id> --total=<total>
   ```
   Tiene que salir en 0.
   - Si sale en 1 con `con_run_hash>0`, es una acreditación hecha por la versión anterior durante el corte. Se corre
     `… privacidad:comprobar-evidencia-cedula limpiar` y se repite la posterior.
5. Se apaga `APLICAR_MIGRACIONES`.
6. La salida trae solo números, así que se puede pegar en el acta sin datos personales.

No hay variable nueva: se usa `APLICAR_MIGRACIONES`.

**CHANGELOG.** Bajo la entrada de esta PR, hacia `CHANGELOG.md:646`, va una línea sobre las guardas, el comando y sus
tres fases.

Verificación:
```bash
bash $S/verificar.sh run-hash-comprobaciones 3 'grep -q "Paso puntual: minimización de la evidencia de cédula" docs/DESPLIEGUE.md && grep -q "privacidad:comprobar-evidencia-cedula previa" docs/DESPLIEGUE.md && grep -q "posterior --hasta-id=" docs/DESPLIEGUE.md && $HOME/bin/carga-segura seg-rhc -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seguridad-evidencia-cedula tests/Feature/DocumentacionAlDiaTest.php'
```

## Verificación final
```bash
bash $S/verificar.sh run-hash-comprobaciones final '$HOME/bin/carga-segura seg-rhc -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seguridad-evidencia-cedula tests/Feature/Privacidad tests/Feature/CeseDeTratamientoTest.php tests/Feature/DocumentacionAlDiaTest.php'
bash $S/verificar.sh run-hash-comprobaciones final '$HOME/bin/carga-segura seg-rhc -- ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh run-hash-comprobaciones final './vendor/bin/pint --test'
bash $S/verificar.sh run-hash-comprobaciones final 'test -z "$(git status --porcelain --untracked-files=no)"'
bash $S/verificar.sh run-hash-comprobaciones final 'red-team-fuzzer --base origin/develop .'
bash $S/verificar.sh run-hash-comprobaciones final 'universal-pattern-detector --base origin/develop --with-semgrep .'
```

## Reglas para el constructor
- **Antes de la Tarea 1**, instalar `vendor/`, que no existe:
  `COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}" $HOME/bin/carga-segura seg-rhc -- composer install --no-interaction --no-scripts`.
- **Commits:** TDD, uno por tarea, con `git commit --only -m '<español, con el porqué>' -- <rutas>`, sin atribución a IA.
- **Prohibido:**
  - variables `CARGA_*`;
  - leer o tocar `.env`;
  - tocar `vendor/` salvo `composer install`;
  - push, merge, stash, rebase o cambiar de rama;
  - usar baseline o `@phpstan-ignore`;
  - tocar `.github/workflows/`;
  - correr algo contra servidores;
  - editar el plan o la skill.
- Ningún test, mensaje ni log puede imprimir un RUN, un hash ni un payload cifrado.

## Fuera de alcance
- `imagen.yml` no cambia.
- `privacidad_bitacora` queda igual, salvo la entrada nueva. Si alguna vez guardó `run_hash`, se anota en
  `nota-constructor.md` sin cambiarlo.
- No se recuperan filas con otra `APP_KEY`: solo se detectan y se aborta.
- Las filas con `run_hash` en otros métodos se informan, pero no se limpian. Hoy ningún código las produce.

PLAN_LISTO
