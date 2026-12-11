# Plan veterinary-mvp-r3 (re-plan de r2 por bloqueo de la Tarea 1) — cerrar el módulo de privacidad (identificador anónimo), devolver el aislamiento de las pruebas y darle a la CI el token de Composer (sin exponerlo)

Entidad: **Hefesto** (repo `Hefesto-spa/hefesto-app-veterinaria`, privado; el remoto `origin`
`buguenocesar92/hefesto-app-veterinaria` redirige ahí). Checkout: `/home/cesar/Dev/personal/mvp/hefesto-app-veterinaria`,
rama `feature/veterinaria-transformacion-hefesto`. Base sellada: `HEAD` = `180db0c` (merge de `origin/develop`, sin cambios de archivos, hecho por el arquitecto antes
de sellar para que la verificación final corra sobre lo que se publica), con `c779fcd` paquetes compartidos y
`c379e19` módulo de privacidad encima de `develop`. **ZONA SENSIBLE**: datos personales (RUT del tutor,
anonimización de la Ley 21.719) y CI. Constructor: subagente `implementador-tdd`. Revisión: Claude
(`ARQUITECTO_CADENA=claude`), por orden expresa de César para esta tanda del 10-dic («solo Claude Opus + modelos
baratos»): ni Copilot, ni Codex, ni MiniMax. Por ser zona sensible, el APROBADO de Claude no basta para fusionar:
la PR queda abierta, **sin merge**, pendiente de confirmación de otra casa.

## Datos de cliente: no

Solo datos sintéticos de prueba (RUT y nombres inventados en las fábricas de test).

## Diagnóstico (medido el 2026-12-10)

### Novedad r3: por qué se re-planifica (bloqueo de r2, medido por el arquitecto)

- El constructor de r2 paró en la Tarea 1 (`.superpowers/minimax/veterinary-mvp-r2/bloqueo.md`): el verde
  `probar.sh suite --filtro=BaseLegalPorSistemaTest` salió 1 con «No tests executed!». **Causa:** `api/phpunit.xml:29-47`
  define las testsuites `Unit`, `Aislamiento`, `Permisos` y `Colas`; **ninguna recoge `tests/Feature/Privacidad/`**.
  `BaseLegalPorSistemaTest` (de `c379e19`) nunca se ha ejecutado, ni en la suite completa ni con `--filter`, y lo mismo
  le pasaría a `AnonimizacionDelTutorTest` (Tarea 2).
- **Medido por el arquitecto** (`probar.sh artisan test tests/Feature/Privacidad/`, que corre el directorio por ruta,
  sin pasar por las testsuites): `BaseLegalPorSistemaTest` tiene **2 defectos propios** que nunca se vieron porque no
  corría:
  - `BaseLegalPorSistemaTest.php:74`: `$this->assertNotBlank(...)` → `Call to undefined method ...::assertNotBlank()`
    (PHPUnit no tiene ese método).
  - `BaseLegalPorSistemaTest.php:105-107`: `$salida = $this->artisan('privacidad:rat')->run(); $salida->assertSuccessful();`
    → `Call to a member function assertSuccessful() on int` (`PendingCommand::run()` devuelve el código de salida,
    `api/vendor/laravel/framework/src/Illuminate/Testing/PendingCommand.php:448`). Además el nombre del caso promete
    «no avisa que faltan finalidades» y no lo comprueba: el aviso real es
    `El sistema «…» no declaró ninguna finalidad de tratamiento.`
    (`api/vendor/hefesto/laravel-shared/src/Privacidad/Console/ExportarRatCommand.php:129`).
  - Los otros 4 casos de `BaseLegalPorSistemaTest` pasan. Los fallos de `AnonimizacionDelTutorTest` en esa medición son
    los del archivo viejo sin commitear (`ArgumentCountError` en `TestCase.php:151`), que la Tarea 2 reescribe entero.
  - Las finalidades con base `ObligacionLegal` (`auditoria_accesos`, `FinalidadesPrivacidadSeeder.php:158-159`, y
    `seguridad_sesion`, `:171-172`) declaran `norma_habilitante`, así que el caso de `:66-78` arreglado pasa.
  - Confirmado por el arquitecto: el `anonimizar()` de `c379e19` ya entraba a la clínica
    (`git show c379e19:api/app/Models/Tutor.php`, `:203-215` llama a `enSuClinica`, `:264`), así que el Rojo B falla solo
    por el pseudónimo derivado del RUT.
- **El cambio de `api/tests/TestCase.php` de la Tarea 1 ya está aplicado sin commitear** (lo dejó el constructor de r2,
  y coincide con el texto del paso 2 de la Tarea 1: `use DatabaseMigrations;`, `runDatabaseMigrations()` sin rollback y
  el bloque «MIGRAR DESDE CERO EN CADA PRUEBA, SIN VOLVER ATRAS»). En r2 quedaron en `verificacion.txt` el rojo de
  aislamiento con `RefreshDatabase` (exit 1, 3 fallos) y los verdes de `AislamientoEntreClinicasTest` (exit 0),
  `BuscadorDePersonasTest` (exit 0) y G4 `--rojo` (exit 2, vuelve a fallar como conocido). r3 parte de ese estado: **no
  se rehace el cambio**, se vuelve a medir y se commitea.
- **Arreglo r3:** testsuite `Privacidad` en `api/phpunit.xml` (mismo patrón que `Colas`) y corrección de los dos
  defectos de `BaseLegalPorSistemaTest`, dentro de la Tarea 1 (parte B), antes de la Tarea 2 que la necesita. Al entrar
  `tests/Feature/Privacidad/` a la suite completa, el total de pruebas sube en **11** (6 de `BaseLegalPorSistemaTest` y 5
  de `AnonimizacionDelTutorTest`); la Tarea final los cuenta en el `junit.xml`.

### Diagnóstico heredado de r2

- Plan anterior `veterinary-mvp` (6 tareas, escrito y sellado por el propio constructor con `ARQ_CRITICA_PLAN=0`, sin
  revisión). Hechas y commiteadas: Tarea 2 (`c779fcd`) y la parte principal de la Tarea 3 (`c379e19`:
  `api/app/Privacidad/BuscadorDePersonas.php`, `Tutor implements TitularDeDatos`, `FinalidadesPrivacidadSeeder`,
  tests `tests/Unit/Privacidad/BuscadorDePersonasTest.php` y `tests/Feature/Privacidad/BaseLegalPorSistemaTest.php`).
  Tareas 1, 4, 5 y 6 sin hacer (ver «Fuera de alcance»).
- La última verificación registrada de la suite completa (`verificacion.txt:3381-3586`, tarea 3) salió con **exit 1**:
  `pruebas: 110 | pasan: 98 | no pasan: 12 | conocidos: 10`, con tres **FALLOS NUEVOS**:
  `AislamientoEntreClinicasTest::test_el_contexto_desaparece_al_terminar_la_transaccion` (`:192`),
  `::test_fijar_el_contexto_fuera_de_una_transaccion_es_error` (`:212`) y
  `::test_sin_contexto_la_consulta_falla_y_no_devuelve_filas` (`:141`), más «SOBRA EN LA LISTA (ya pasa)» de G4
  (`RolesYFichaClinicaTest::test_desactivar_un_usuario_se_guarda_y_el_ingreso_lo_rechaza`).
- **Causa (medida en el working tree sin commitear):** `api/tests/TestCase.php` pasó de `use DatabaseMigrations;` a
  `use RefreshDatabase;` (diff sin commitear, `TestCase.php:15` y `:55`). `RefreshDatabase` envuelve cada prueba en una
  transacción, así que las pruebas que comprueban lo que pasa **fuera** de una transacción (el contexto de clínica que
  se fija con `set_config(..., true)` y desaparece al terminar la transacción) ya no pueden observarlo. Es un falso
  arreglo: rompe justo las pruebas de aislamiento entre clínicas (RLS), que son las de seguridad.
- **Por qué se cambió (motivo real, del comentario sin commitear):** con `DatabaseMigrations`, Laravel corre
  `migrate:rollback` al terminar cada prueba
  (`api/vendor/laravel/framework/src/Illuminate/Foundation/Testing/DatabaseMigrations.php:23-27`), y el `down()` de la
  migración `2026_08_24_000001_admitir_titulares_con_clave_no_numerica` del paquete `hefesto/laravel-shared` falla en
  PostgreSQL (`Datatype mismatch: column "titular_id" cannot be cast automatically to type bigint`). Ese `down()` no se
  puede tocar (es `vendor/`).
- **Arreglo de causa:** seguir con `DatabaseMigrations` (cada prueba arranca con `migrate:fresh`, sin transacción
  envolvente) y **no** hacer el `migrate:rollback` final, que es lo único que falla: el `migrate:fresh` de la prueba
  siguiente ya deja la base limpia. `PostgresBuilder::dropAllTables` borra con `CASCADE` (cae la vista
  `vw_clinicas_publicas` y las políticas RLS), y las migraciones del app crean el resto con
  `CREATE OR REPLACE FUNCTION public.app_clinica_id()` / `CREATE OR REPLACE VIEW` (`2026_10_17_000018_activar_row_level_security.php:126,164`)
  y `CREATE EXTENSION IF NOT EXISTS btree_gist` (`2026_10_17_000007_crear_tabla_citas.php:104`): re-migrar es idempotente.
- **Trabajo sin commitear que SÍ se conserva** (revisado; correcto para la Ley 21.719):
  - `api/app/Privacidad/Pseudonimo.php` (nuevo, 68 líneas): identificador anónimo `ANON-` + 32 hex de
    `random_bytes(16)` (128 bits), **no derivado del RUT**. Sustituye al `rutPseudonimo()` de `c379e19`
    (`Tutor.php`, `'ANON-'.strtoupper(substr(hash('sha256', rut), 0, 12))`), que era reidentificable por enumeración
    del RUT (SHA-256 sin clave sobre un espacio de ~10^8): eso no es anonimizar.
  - `api/app/Models/Tutor.php` (diff): `anonimizar()` usa `rutPseudonimoLibre()`, que genera y comprueba unicidad
    dentro de la clínica (`UNIQUE (tenant_id, rut)`), con 5 intentos y `RuntimeException` si no hay libre.
  - `api/database/migrations/2026_12_08_000001_ampliar_el_rut_para_el_identificador_anonimo.php` (nuevo): `tutores.rut`
    de `varchar(20)` a `varchar(64)` (el identificador mide 37). **Defecto:** el comentario de `down()` dice «la vuelta
    atrás NO se automatiza» pero el código sí la hace; se corrige el comentario (ver Tarea 2).
  - Tests nuevos: `api/tests/Unit/Privacidad/PseudonimoTest.php` (4 casos) y
    `api/tests/Feature/Privacidad/AnonimizacionDelTutorTest.php` (4 casos).
  - `herramientas/probar.sh` (diff): modo focal `suite --filtro=<patrón>` (corre solo PHPUnit con `--filter`, sin
    comparar con la lista de conocidos).
- **Trabajo sin commitear que NO se conserva:** el cambio de `api/tests/TestCase.php` a `RefreshDatabase` (se
  reemplaza en la Tarea 1).
- **CI sin token:** `.github/workflows/ci.yml:45-49` corre `bash herramientas/probar.sh` y `bash herramientas/verificar_imagen.sh`,
  que salen con 1 si falta `COMPOSER_AUTH` (`probar.sh:107-111`, `verificar_imagen.sh:58-62`), porque los seis
  `hefesto/laravel-*` son repos **privados** de `Hefesto-spa`. El repo ve los secretos de organización
  `COMPOSER_GH_TOKEN` y `HEFESTO_READ_TOKEN` (`gh api repos/Hefesto-spa/hefesto-app-veterinaria/actions/organization-secrets`).
  **Se usa `COMPOSER_GH_TOKEN`**: es el que `hefesto-scaffold` usa para bajar estos mismos `hefesto/*` privados de
  `Hefesto-spa` (`Hefesto-spa/hefesto-scaffold` en `develop` `8b0321ca`, `.github/workflows/ci.yml:64-88` y `:205-229`,
  pasos «Instalar dependencias de Composer sin scripts ni plugins», medido en
  `/home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2`): `COMPOSER_GH_TOKEN` solo si la PR no viene de un fork y
  `COMPOSER_AUTH` armado con `jq -cn --arg t`. Ese diseño se copia aquí, con una diferencia (crítica ronda 5): el token
  se lee con `env.COMPOSER_GH_TOKEN` dentro de `jq` y no pasa por su argv. `HEFESTO_READ_TOKEN`, que nombra el comentario
  de `probar.sh:102-106`, no se usa: el comentario se corrige en la Tarea 3.
- **El alcance de `COMPOSER_GH_TOKEN` NO está medido**: la API de GitHub no muestra el tipo ni los permisos de un
  secreto, y su valor no se lee. Solo consta que el scaffold lo usa para Composer. Por eso los textos nuevos dicen
  «token de Composer» sin afirmar «solo lectura», y queda como pendiente de César confirmar que es fine-grained con
  `contents: read` sobre los `hefesto-laravel-*` (el paso «Verificacion de api/» corre `probar.sh` de la rama con el
  token en su entorno).
- **El repo es privado** (`gh repo view … --json visibility` → `PRIVATE`), pero `ci.yml:26-27` y
  `herramientas/test_politica_workflows.py:19-20` dicen «este repo es publico». Se corrigen en la Tarea 4.
- **Fuga menor en `probar.sh:90`:** `${COMPOSER_AUTH:+--env "COMPOSER_AUTH=$COMPOSER_AUTH"}` pone el token en el argv
  de `docker run` (visible en `ps` del host). Con `--env COMPOSER_AUTH` (sin valor) Docker lo toma del entorno del
  proceso y no aparece en el argv.
- **Verificación local sin token:** `probar.sh:97-101` acepta `PROBAR_SIN_RED=1` y usa el `api/vendor/` existente (está
  instalado). Así el constructor no necesita ningún token: **prohibido** usar `gh auth token` o leer credenciales.

- Crítica de Opus, ronda 3 (7 objeciones), resuelta: grep de
  «publico» en una línea (1); correo/dirección cargados, `nombres` y `NOT NULL` comprobados (2); rojos de T3/T4 con
  causa (3); el secreto confinado a dos pasos, con test (4); alcance del token no afirmado (5); G4 medido en la
  Tarea 1 (6); cita `:77-92` (7).
- Crítica de Opus, ronda 2 (9 objeciones), resuelta: comentario fuera del `docker run` partido y test que lo vigila (1);
  el token solo en el contenedor de `composer install`, con test (2); `--no-scripts --no-plugins` + `dump-autoload` sin
  token (3); comentario literal de `TestCase.php:32-46` (4); rojos con aserción de la causa (5); `table_schema` (6);
  `grep rutPseudonimoLibre` tras el `mv` (7); test del secreto de BuildKit (8); merge de `develop` antes de sellar (9).
- Crítica de Opus, ronda 1 (11 objeciones), resuelta: test de anonimización reescrito con el `TestCase` real y la
  columna medida en `information_schema` (1, 2); rojo B con el `Tutor.php` de `c379e19` (3); test de
  `pull_request_target` estructural (4); pasos ubicados por `name` exacto (5); cita del scaffold medida (6); un solo
  secreto, `COMPOSER_GH_TOKEN` (7); «repo público» corregido (8); `--base` citado (9); línea base de shellcheck (10);
  cadena de revisión justificada (11).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son un arreglo de causa en la base de pruebas, una función pura de
  generación de identificadores y configuración de CI; ninguna estructura repetida que lo justifique.

## Docker permitido

Alcance EXACTO, nada más: el Docker que levantan los scripts del repo `herramientas/probar.sh` (imagen
`veterinaria-pruebas:local` de `deploy/api/Dockerfile --target pruebas` y PostgreSQL
`docker.io/library/postgres:18.6@sha256:e3d24f69…`, contenedores `veterinaria-pruebas-<pid>` que el script borra al
salir). El constructor **solo** invoca `bash herramientas/probar.sh …` con `PROBAR_SIN_RED=1`; nunca `docker` directo,
nunca `docker inspect/exec/logs/ps` ni contenedores ajenos. `herramientas/verificar_imagen.sh` NO se corre en local
(necesita token): lo corre la CI.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`; `R=/home/cesar/Dev/personal/mvp/hefesto-app-veterinaria`.
  Cada verificación: `env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 <N|final> [--rojo] '<cmd>'`. Nada de `cd`.
- TDD: en cada tarea, primero el `--rojo` indicado, después el cambio, después los verdes, después el commit.
- Commit por tarea, en español, sin atribución a IA: `git -C "$R" add -- <rutas>` y
  `git -C "$R" -c core.fsmonitor=false commit --only -m "<mensaje literal>" -- <rutas>`. Nunca `--no-verify`, `*_OMITIR`,
  `git stash`, `git reset --hard`, `git checkout .`, push, ni subir `CARGA_MAX`.
- Para un rojo que exige «quitar» un archivo sin commitear: **moverlo** (`mv`) a
  `/tmp/claude-1000/s/077576683779/scratchpad/vet-r3-aparte/` y devolverlo con `mv` después del rojo. Nunca `rm`.
- Prohibido leer `.env`, `~/.config/*`, `~/.ssh`, tokens (`gh auth token`, `COMPOSER_AUTH` real) o entornos ajenos.
- `verificacion.txt` lo escribe solo `verificar.sh`. Si su último bloque es un `inicio` sin `fin`: `bloqueo.md` y PARAR.
- No se tocan `api/tests/fallos-conocidos.txt`, `vendor/`, ni otros archivos fuera de los listados. `api/phpunit.xml`
  solo se toca en la Tarea 1 (parte B), y solo con los tres cambios exactos del paso 2 (cabecera y testsuite `Privacidad`).
  Ningún comentario XML puede contener dos guiones seguidos (XML lo prohíbe; `api/phpunit.xml:18-19`).
- Si un test de aceptación es contradictorio (con el código, con otro test o consigo mismo), **parar y reportarlo** en
  `.superpowers/minimax/veterinary-mvp-r3/bloqueo.md`; no cambiar el test para que pase.
- La compuerta de entrega agrupa por par (tarea, comando) e ignora los bloques `--rojo`: un comando normal que falle en
  una tarea queda rojo para siempre en esa tarea. No registres sin `--rojo` un comando que esperas que falle.

## Tarea 1 — Pruebas aisladas sin `migrate:rollback` (A) y la testsuite `Privacidad` que nunca corría (B)

**Archivos:** `api/tests/TestCase.php` (parte A); `api/phpunit.xml` y
`api/tests/Feature/Privacidad/BaseLegalPorSistemaTest.php` (parte B). Ningún otro.

### Parte A — `TestCase.php` (el cambio ya está aplicado sin commitear)

**Pasos**
1. `mkdir -p /tmp/claude-1000/s/077576683779/scratchpad/vet-r3-aparte`.
2. Comprobar que el cambio sin commitear es el del plan: el comando de verificación A0 (abajo) sale 0. Si sale ≠ 0,
   `bloqueo.md` y PARAR (no se reescribe a mano).
3. Rojo A1 (sin el arreglo, con la versión commiteada que corre `migrate:rollback` al final de cada prueba): `mv`
   `api/tests/TestCase.php` a la carpeta aparte, escribir la versión de `HEAD` con
   `git -C "$R" show HEAD:api/tests/TestCase.php > "$R/api/tests/TestCase.php"`, correr el `--rojo` A1 y devolver con
   `mv` el `TestCase.php` sin commitear (sobrescribe la copia de `HEAD`). Repetir A0: tiene que salir 0.
   El rojo sale 1 solo si PHPUnit falla y la salida nombra la causa del Diagnóstico (el `down()` de
   `2026_08_24_000001_admitir_titulares_con_clave_no_numerica`: «cannot be cast automatically to type bigint» o
   `titular_id`). Si sale 0: `bloqueo.md` y PARAR.
4. Verdes A (abajo).

**Tests de aceptación (A)**
- A0: `TestCase.php` usa `DatabaseMigrations`, no `RefreshDatabase`, y define `runDatabaseMigrations()`.
- ROJO A1 (versión de `HEAD`, con rollback): `--filtro=AislamientoEntreClinicasTest` sale ≠ 0 por el `down()` de shared.
- Verde: `--filtro=AislamientoEntreClinicasTest` → exit 0 (todas pasan, también las 3 que dependen de no ir en
  transacción).
- G4 (`RolesYFichaClinicaTest::test_desactivar_un_usuario_se_guarda_y_el_ingreso_lo_rechaza`) se registra con `--rojo`
  (se espera que falle como conocido). Si sale 0, `bloqueo.md` y PARAR: la lista de conocidos tendría que cambiar.
- Verde: `--filtro=BuscadorDePersonasTest` → exit 0.
- Verde: `probar.sh` completo → exit 0 con `[comparar] sin fallos nuevos` y `conocidos: 10`. Si sale `FALLO NUEVO` o
  `SOBRA EN LA LISTA`: `bloqueo.md` con esas líneas y PARAR. (Aquí `tests/Feature/Privacidad/` todavía no está en
  ninguna testsuite, así que el `AnonimizacionDelTutorTest` viejo no corre.)

**Verificación (A)**
```
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 1 'bash -c "grep -q \"^    use DatabaseMigrations;\" api/tests/TestCase.php && grep -q \"public function runDatabaseMigrations(): void\" api/tests/TestCase.php && grep -q \"MIGRAR DESDE CERO EN CADA PRUEBA, SIN VOLVER ATRAS\" api/tests/TestCase.php && ! grep -qE \"^use Illuminate.Foundation.Testing.RefreshDatabase;|^    use RefreshDatabase;\" api/tests/TestCase.php"'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 1 --rojo 'out=$(PROBAR_SIN_RED=1 bash herramientas/probar.sh suite --filtro=AislamientoEntreClinicasTest 2>&1); rc=$?; echo "$out"; [ "$rc" -ne 0 ] && echo "$out" | grep -qE "cannot be cast automatically to type bigint|titular_id" && exit 1; exit 0'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 1 'PROBAR_SIN_RED=1 bash herramientas/probar.sh suite --filtro=AislamientoEntreClinicasTest'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 1 --rojo 'PROBAR_SIN_RED=1 bash herramientas/probar.sh suite --filtro=test_desactivar_un_usuario_se_guarda_y_el_ingreso_lo_rechaza'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 1 'PROBAR_SIN_RED=1 bash herramientas/probar.sh suite --filtro=BuscadorDePersonasTest'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 1 'PROBAR_SIN_RED=1 bash herramientas/probar.sh'
```
(A0 se corre dos veces: antes del rojo A1 y después de devolver el archivo con `mv`. El modo `--filtro` es el del
`probar.sh` sin commitear; se commitea en la Tarea 3.)

**Commit A**: `git -C "$R" -c core.fsmonitor=false commit --only -m "test: aislamiento sin transacción envolvente y sin migrate:rollback (el down de shared falla en PostgreSQL)" -- api/tests/TestCase.php`

### Parte B — testsuite `Privacidad` y los dos defectos de `BaseLegalPorSistemaTest`

**Pasos**
1. Rojo B1 (la suite no existe): correr el `--rojo` B1. Sale 1 solo si PHPUnit dice «No tests executed!».
2. En `api/phpunit.xml`:
   - En el comentario de cabecera, después de la línea
     `      - `Colas`: las tablas de la cola de Laravel (`jobs` y `failed_jobs`).` (`api/phpunit.xml:13`), agregar
     EXACTAMENTE la línea `      - `Privacidad`: la base legal (RAT) y la anonimizacion del tutor (Ley 21.719).`
   - Cambiar la línea `        Aislamiento, Permisos, Unit, Colas` (`api/phpunit.xml:16`) por
     `        Aislamiento, Permisos, Unit, Colas, Privacidad`.
   - Sangría del bloque nuevo: `<!--`, `-->`, `<testsuite …>` y `</testsuite>` llevan 8 espacios, igual que el bloque
     `Colas` (`api/phpunit.xml:39-46`); el texto del comentario y `<directory>` llevan 12. Los espacios extra que
     muestra el plan son solo por estar dentro de la lista.
   - Insertar justo DESPUÉS del bloque `<testsuite name="Colas">…</testsuite>` (antes de
   `</testsuites>`) EXACTAMENTE:
   ```xml
           <!--
               `Privacidad` (tests/Feature/Privacidad) tampoco cae en ninguna de
               las suites de arriba: sin esta entrada, BaseLegalPorSistemaTest y
               AnonimizacionDelTutorTest no corren nunca, ni con la opcion filter.
           -->
           <testsuite name="Privacidad">
               <directory>tests/Feature/Privacidad</directory>
           </testsuite>
   ```
3. Rojo B2 (la suite ya existe; ahora se ven los defectos del test): correr el `--rojo` B2. Sale 1 solo si fallan por
   nombre `test_las_bases_que_exigen_ley_dicen_en_cual` y `test_la_consulta_del_rat_no_avisa_que_faltan_finalidades`
   y NO fallan los otros 4 casos de `BaseLegalPorSistemaTest`.
4. En `api/tests/Feature/Privacidad/BaseLegalPorSistemaTest.php`, solo estos dos cambios:
   - En `test_las_bases_que_exigen_ley_dicen_en_cual`, reemplazar la llamada
     `$this->assertNotBlank(` `$finalidad->norma_habilitante,` por
     ```php
                 $this->assertNotSame(
                     '',
                     trim((string) $finalidad->norma_habilitante),
     ```
     (el mensaje `'La finalidad '.$finalidad->codigo.' se funda en la ley pero no dice en cual.'` y el cierre `);`
     quedan igual).
   - Reemplazar el cuerpo de `test_la_consulta_del_rat_no_avisa_que_faltan_finalidades` por EXACTAMENTE:
     ```php
             $this->seed(FinalidadesPrivacidadSeeder::class);

             $this->artisan('privacidad:rat')
                 ->doesntExpectOutputToContain('no declaró ninguna finalidad de tratamiento')
                 ->assertSuccessful();
     ```
5. Verdes B (abajo).

**Tests de aceptación (B)**
- ROJO B1 (sin la testsuite): `--filtro=BaseLegalPorSistemaTest` sale ≠ 0 con «No tests executed!».
- ROJO B2 (con la testsuite, test sin arreglar): fallan los 2 casos defectuosos y solo esos.
- Verde: `--filtro=BaseLegalPorSistemaTest` → exit 0 y la salida dice `OK (6 tests`.
- Verde: `--filtro=AislamientoEntreClinicasTest` y `--filtro=BuscadorDePersonasTest` siguen en exit 0.
- Verde: `phpunit.xml` tiene la suite, la cabecera la nombra, ningún comentario lleva doble guion y sigue siendo XML
  válido.
- NO se toca `AnonimizacionDelTutorTest.php` en esta tarea (se reescribe en la Tarea 2; hasta entonces falla, y por eso
  la Parte B no corre la suite completa; la Parte A sí, porque la suite `Privacidad` todavía no existe).

**Verificación (B)**
```
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 1 --rojo 'out=$(PROBAR_SIN_RED=1 bash herramientas/probar.sh suite --filtro=BaseLegalPorSistemaTest 2>&1); echo "$out"; echo "$out" | grep -q "No tests executed" && exit 1; exit 0'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 1 --rojo 'out=$(PROBAR_SIN_RED=1 bash herramientas/probar.sh suite --filtro=BaseLegalPorSistemaTest 2>&1); echo "$out"; echo "$out" | grep -q "::test_las_bases_que_exigen_ley_dicen_en_cual" && echo "$out" | grep -q "::test_la_consulta_del_rat_no_avisa_que_faltan_finalidades" && ! echo "$out" | grep -qE "::test_el_sistema_|::test_las_finalidades|::test_ninguna_finalidad|::test_lo_accesorio_se_funda_en_el_consentimiento" && exit 1; exit 0'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 1 'bash -c "out=\$(PROBAR_SIN_RED=1 bash herramientas/probar.sh suite --filtro=BaseLegalPorSistemaTest 2>&1); rc=\$?; echo \"\$out\"; [ \$rc -eq 0 ] && echo \"\$out\" | grep -q \"OK (6 tests\""'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 1 'python3 -c "import re,sys; t=open(\"api/phpunit.xml\",encoding=\"utf-8\").read(); malos=[c for c in re.findall(r\"<!--(.*?)-->\", t, re.S) if \"--\" in c]; assert not malos, malos; assert \"Aislamiento, Permisos, Unit, Colas, Privacidad\" in t; assert \": la base legal (RAT) y la anonimizacion del tutor (Ley 21.719).\" in t; print(\"ok\")"'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 1 'python3 -c "import xml.etree.ElementTree as E; r=E.parse(\"api/phpunit.xml\").getroot(); s=[d.text for t in r.iter(\"testsuite\") if t.get(\"name\")==\"Privacidad\" for d in t.iter(\"directory\")]; assert s==[\"tests/Feature/Privacidad\"], s"'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 1 'bash -c "PROBAR_SIN_RED=1 bash herramientas/probar.sh suite --filtro=AislamientoEntreClinicasTest && PROBAR_SIN_RED=1 bash herramientas/probar.sh suite --filtro=BuscadorDePersonasTest"'
```
(Los 4 casos que pasan, medidos en el archivo: `test_el_sistema_esta_declarado`,
`test_las_finalidades_quedan_sembradas_para_este_sistema`, `test_ninguna_finalidad_sin_base_de_licitud` y
`test_lo_accesorio_se_funda_en_el_consentimiento`. Si el rojo B2 sale 0, `bloqueo.md` y PARAR.)

**Commit B**: `git -C "$R" -c core.fsmonitor=false commit --only -m "test(privacidad): la suite Privacidad entra a phpunit.xml y BaseLegalPorSistemaTest corre por primera vez" -- api/phpunit.xml api/tests/Feature/Privacidad/BaseLegalPorSistemaTest.php`

## Tarea 2 — Identificador anónimo de 128 bits, no derivado del RUT

**Archivos:** `api/app/Privacidad/Pseudonimo.php`, `api/app/Models/Tutor.php`,
`api/database/migrations/2026_12_08_000001_ampliar_el_rut_para_el_identificador_anonimo.php`,
`api/tests/Unit/Privacidad/PseudonimoTest.php`, `api/tests/Feature/Privacidad/AnonimizacionDelTutorTest.php`
(todos ya existen sin commitear).

Medido: el `AnonimizacionDelTutorTest.php` sin commitear está ROTO contra el `TestCase` real. Llama a
`crearTutorYMascota()` sin el `Usuario|Clinica` obligatorio (`TestCase.php:139-143`), le pasa un `Tutor` a `dentroDe()`
(que solo acepta `Usuario|Clinica`, `TestCase.php:65`) y hace `refresh()` fuera del contexto de clínica, cosa que la RLS
rechaza. Además, su caso 4 solo mide `strlen()`, no la columna. Por eso **se reescribe entero** con el texto exacto del
paso 2. `Pseudonimo.php`, `PseudonimoTest.php` y el diff de `Tutor.php` se conservan tal cual: `anonimizar()` ya entra
sola a la clínica del tutor (`Tutor.php:209-211`, con `enSuClinica` en `:289-297`).

**Pasos**
1. `mkdir -p /tmp/claude-1000/s/077576683779/scratchpad/vet-r3-aparte`.
2. Reemplazar el contenido de `api/tests/Feature/Privacidad/AnonimizacionDelTutorTest.php` por EXACTAMENTE:
   ```php
   <?php

   declare(strict_types=1);

   namespace Tests\Feature\Privacidad;

   use App\Models\Tutor;
   use App\Privacidad\Pseudonimo;
   use Illuminate\Support\Facades\DB;
   use Tests\TestCase;

   /**
    * QUE HACE EL SISTEMA CUANDO HAY QUE ANONIMIZAR A UN TUTOR
    *
    * La ley pide supresion, no datos "anonimos" que se puedan volver a identificar: el dato
    * identificador desaparece y lo que queda no se puede volver a derivar del RUT borrado.
    */
   class AnonimizacionDelTutorTest extends TestCase
   {
       public function test_la_anonimizacion_borra_el_contacto_y_sustituye_el_rut(): void
       {
           [$usuario] = $this->crearClinicaConProfesional();
           [$tutor] = $this->crearTutorYMascota($usuario);
           $this->dentroDe($usuario, fn () => $tutor->forceFill([
               'correo' => 'maria@prueba.local',
               'direccion' => 'Calle Falsa 123',
           ])->save());
           $rutOriginal = (string) $tutor->rut;

           $tutor->anonimizar();
           $tutor = $this->dentroDe($usuario, fn (): ?Tutor => $tutor->fresh());

           $this->assertNotNull($tutor);
           $this->assertSame('Tutor', $tutor->nombres);
           $this->assertNotSame($rutOriginal, $tutor->rut);
           $this->assertTrue(Pseudonimo::esValido((string) $tutor->rut));
           $this->assertNull($tutor->telefono);
           $this->assertNull($tutor->correo);
           $this->assertNull($tutor->direccion);
           $this->assertSame('Anonimizado', $tutor->apellidos);
       }

       public function test_el_rut_anonimizado_no_se_puede_derivar_del_rut_original(): void
       {
           [$usuario] = $this->crearClinicaConProfesional();
           [$tutor] = $this->crearTutorYMascota($usuario);
           $rutOriginal = (string) $tutor->rut;

           $tutor->anonimizar();
           $tutor = $this->dentroDe($usuario, fn (): ?Tutor => $tutor->fresh());

           $this->assertNotNull($tutor);
           // Antes era un hash del RUT sin clave: con el RUT en la mano se recalculaba.
           $this->assertStringNotContainsString(
               strtoupper(substr(hash('sha256', $rutOriginal), 0, 12)),
               (string) $tutor->rut,
               'El identificador anonimo sale de un hash del RUT: es reidentificable.',
           );
       }

       public function test_anonimizar_dos_veces_el_mismo_rut_no_repite_el_identificador(): void
       {
           // Una funcion del RUT (hash, HMAC, md5...) daria el mismo identificador las dos veces.
           [$usuario] = $this->crearClinicaConProfesional();
           [$tutor] = $this->crearTutorYMascota($usuario);
           $rutOriginal = (string) $tutor->rut;

           $tutor->anonimizar();
           $primero = (string) $this->dentroDe($usuario, fn (): ?Tutor => $tutor->fresh())?->rut;
           $this->dentroDe($usuario, fn () => $tutor->forceFill(['rut' => $rutOriginal])->save());
           $tutor->anonimizar();
           $segundo = (string) $this->dentroDe($usuario, fn (): ?Tutor => $tutor->fresh())?->rut;

           $this->assertNotSame($primero, $segundo, 'El identificador anonimo es una funcion del RUT.');
       }

       public function test_dos_tutores_anonimizados_no_comparten_identificador(): void
       {
           // En la MISMA clinica: el indice es UNIQUE (tenant_id, rut).
           [$usuario] = $this->crearClinicaConProfesional();
           [$uno] = $this->crearTutorYMascota($usuario, 'Firulais', '11.111.111-1');
           [$otro] = $this->crearTutorYMascota($usuario, 'Michi', '22.222.222-2');

           $uno->anonimizar();
           $otro->anonimizar();
           $uno = $this->dentroDe($usuario, fn (): ?Tutor => $uno->fresh());
           $otro = $this->dentroDe($usuario, fn (): ?Tutor => $otro->fresh());

           $this->assertNotNull($uno);
           $this->assertNotNull($otro);
           $this->assertNotSame($uno->rut, $otro->rut, 'Dos tutores anonimizados comparten identificador.');
       }

       public function test_la_columna_rut_admite_el_identificador_anonimo(): void
       {
           // information_schema no tiene RLS: se lee sin contexto de clinica.
           $fila = DB::selectOne(
               "select character_maximum_length as largo, is_nullable as nulable from information_schema.columns where table_schema = current_schema() and table_name = 'tutores' and column_name = 'rut'"
           );

           $this->assertNotNull($fila);
           $this->assertSame(64, (int) $fila->largo);
           $this->assertSame('NO', $fila->nulable);
           $this->assertLessThanOrEqual(64, strlen(Pseudonimo::generar()));
       }
   }
   ```
3. Rojo A (falta la clase): hacer `mv` de `api/app/Privacidad/Pseudonimo.php` a la carpeta aparte, correr el primer
   `--rojo` y devolverlo con `mv`. Con `optimize-autoloader: true` (`api/composer.json:94`) el error puede ser
   `Class "App\Privacidad\Pseudonimo" not found` o, lo más probable, `include(…/app/Privacidad/Pseudonimo.php): Failed
   to open stream` (la clase está en el classmap optimizado, `api/vendor/composer/autoload_classmap.php:71`, y Composer
   la carga con `include`, `ClassLoader.php:575-577`; el `HandleExceptions` de Laravel lo vuelve `ErrorException`):
   todas son la causa esperada y el comando las acepta.
4. Rojo B (el defecto real, el pseudónimo derivado del RUT): hacer `mv` de `api/app/Models/Tutor.php` a la carpeta aparte,
   escribir la versión vieja con `git -C "$R" show c379e19:api/app/Models/Tutor.php > "$R/api/app/Models/Tutor.php"` y
   correr el segundo `--rojo`. Deben fallar `test_la_anonimizacion_borra_el_contacto_y_sustituye_el_rut` (por
   `esValido`), `test_el_rut_anonimizado_no_se_puede_derivar_del_rut_original` y
   `test_anonimizar_dos_veces_el_mismo_rut_no_repite_el_identificador` (la versión de `c379e19` calcula
   `'ANON-'.strtoupper(substr(hash('sha256', (string) $this->rut), 0, 12))`: el mismo RUT da el mismo identificador). Después, devolver con `mv` el
   `Tutor.php` sin commitear, que sobrescribe la copia de `c379e19`, y comprobar con
   `git -C "$R" diff --stat api/app/Models/Tutor.php` que vuelve a aparecer el diff de `rutPseudonimoLibre`.
5. En la migración `2026_12_08_000001_…`, reemplazar las TRES líneas de comentario de `down()` (`:35-37`, desde
   `// Volver a angosto…` hasta `…datos que no caben.`) por estas dos líneas:
   `// Vuelve a varchar(20). Si ya hay identificadores anonimos (37 caracteres), PostgreSQL rechaza el cambio y la`
   `// vuelta atras falla: es lo correcto, porque recortarlos perderia la anonimizacion. No se fuerza.`
   El código de `up()`/`down()` no cambia.
6. Verdes (abajo).

**Tests de aceptación**
- `PseudonimoTest`, sin cambios: `test_el_identificador_tiene_al_menos_128_bits`, `test_dos_llamadas_dan_identificadores_distintos`,
  `test_el_identificador_no_es_una_funcion_del_rut` y `test_el_identificador_se_reconoce_como_anonimo`.
- `AnonimizacionDelTutorTest` (texto del paso 2): los 5 casos.
- ROJO A hoy (sin `Pseudonimo.php`): `--filtro=PseudonimoTest` sale ≠ 0. Verde después: el mismo comando sale 0.
- ROJO B (con el `Tutor.php` de `c379e19`, donde el pseudónimo es un hash del RUT): `--filtro=AnonimizacionDelTutorTest`
  sale ≠ 0. Verde después (con el `Tutor.php` nuevo): el mismo comando sale 0.
- Verde: `Tutor.php` ya no contiene el hash del RUT y sí `rutPseudonimoLibre` (prueba que el `mv` de vuelta del Rojo B
  funcionó; si no, no se commitea la versión vieja).
- Los rojos salen 1 SOLO por la causa esperada: el A por la clase que falta; el B si fallan por nombre los tres casos del
  defecto y NO fallan `test_dos_tutores…` ni `test_la_columna_rut…` (la versión de `c379e19` deja `ANON-` + 12 hex de
  un SHA-256 del RUT, `c379e19:api/app/Models/Tutor.php:203-215,254`). Si un rojo sale 0: `bloqueo.md` y PARAR.

**Verificación**
```
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 2 --rojo 'out=$(PROBAR_SIN_RED=1 bash herramientas/probar.sh suite --filtro=PseudonimoTest 2>&1); echo "$out"; echo "$out" | grep -qE "Pseudonimo.*not found|Pseudonimo\.php.*Failed to open stream|Failed opening.*Pseudonimo" && exit 1; exit 0'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 2 --rojo 'out=$(PROBAR_SIN_RED=1 bash herramientas/probar.sh suite --filtro=AnonimizacionDelTutorTest 2>&1); echo "$out"; echo "$out" | grep -q "::test_la_anonimizacion_borra_el_contacto_y_sustituye_el_rut" && echo "$out" | grep -q "::test_el_rut_anonimizado_no_se_puede_derivar_del_rut_original" && echo "$out" | grep -q "::test_anonimizar_dos_veces_el_mismo_rut_no_repite_el_identificador" && ! echo "$out" | grep -qE "::test_dos_tutores_anonimizados_no_comparten_identificador|::test_la_columna_rut_admite_el_identificador_anonimo" && exit 1; exit 0'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 2 'PROBAR_SIN_RED=1 bash herramientas/probar.sh suite --filtro=PseudonimoTest'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 2 'PROBAR_SIN_RED=1 bash herramientas/probar.sh suite --filtro=AnonimizacionDelTutorTest'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 2 'bash -c "! grep -n \"hash(.sha256.\" api/app/Models/Tutor.php && grep -q rutPseudonimoLibre api/app/Models/Tutor.php"'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 2 'bash -c "f=api/database/migrations/2026_12_08_000001_ampliar_el_rut_para_el_identificador_anonimo.php; ! grep -q \"NO se automatiza\" \$f && ! grep -q \"datos que no caben\" \$f && grep -q \"vuelta atras falla: es lo correcto\" \$f && grep -q \"string(.rut., 20)->change()\" \$f"'
```
(Orden: el primer `--rojo` va en el paso 3, el segundo en el paso 4 y los verdes en el paso 6. Si ROJO B sale 0, los
tests no detectan el defecto: escribir `bloqueo.md` y PARAR.)

**Commit**: `git -C "$R" add -- api/app/Privacidad/Pseudonimo.php api/app/Models/Tutor.php api/database/migrations/2026_12_08_000001_ampliar_el_rut_para_el_identificador_anonimo.php api/tests/Unit/Privacidad/PseudonimoTest.php api/tests/Feature/Privacidad/AnonimizacionDelTutorTest.php && git -C "$R" -c core.fsmonitor=false commit --only -m "feat(privacidad): la anonimización del tutor deja un identificador aleatorio de 128 bits, no derivado del RUT" -- api/app/Privacidad/Pseudonimo.php api/app/Models/Tutor.php api/database/migrations/2026_12_08_000001_ampliar_el_rut_para_el_identificador_anonimo.php api/tests/Unit/Privacidad/PseudonimoTest.php api/tests/Feature/Privacidad/AnonimizacionDelTutorTest.php`

## Tarea 3 — `probar.sh`: modo focal y el token fuera del argv de `docker run`

**Archivos:** `herramientas/probar.sh`, `herramientas/test_probar.py` (nuevo).

**Pasos**
1. Escribir `herramientas/test_probar.py` (unittest, sin Docker: los casos solo ejercen el análisis de argumentos, que
   corre antes de cualquier `docker`), con estos seis casos exactos:
   ```python
   """Pruebas de herramientas/probar.sh que no necesitan Docker."""

   from __future__ import annotations

   import pathlib
   import subprocess
   import unittest

   RAIZ = pathlib.Path(__file__).resolve().parent.parent
   PROBAR = RAIZ / "herramientas" / "probar.sh"


   class ProbarTest(unittest.TestCase):
       def test_un_modo_desconocido_sale_con_64_y_muestra_el_filtro_en_el_uso(self) -> None:
           r = subprocess.run(["bash", str(PROBAR), "desconocido"], capture_output=True, text=True, timeout=30)
           self.assertEqual(r.returncode, 64)
           self.assertIn("--filtro=", r.stderr)

       def test_el_token_no_viaja_en_el_argv_de_docker(self) -> None:
           texto = PROBAR.read_text(encoding="utf-8")
           self.assertNotIn("COMPOSER_AUTH=$COMPOSER_AUTH", texto)
           self.assertEqual(texto.count("--env COMPOSER_AUTH"), 1)

       def test_solo_composer_install_recibe_el_token(self) -> None:
           texto = PROBAR.read_text(encoding="utf-8")
           inicio = texto.index("en_php() {")
           en_php = texto[inicio:texto.index("\n}\n", inicio)]
           self.assertNotIn("COMPOSER_AUTH", en_php)
           con_token = texto[texto.index("--env COMPOSER_AUTH"):]
           primera_orden = con_token[:con_token.index("\n", con_token.index('"$imagen_php"'))]
           self.assertIn("composer install --no-interaction --no-progress --no-scripts --no-plugins", primera_orden)
           self.assertIn("en_php bridge composer dump-autoload --no-interaction", texto)

       def test_ningun_comentario_corta_un_comando_partido(self) -> None:
           for nombre in ("probar.sh", "verificar_imagen.sh"):
               lineas = (RAIZ / "herramientas" / nombre).read_text(encoding="utf-8").splitlines()
               for previa, actual in zip(lineas, lineas[1:]):
                   if previa.rstrip().endswith("\\"):
                       self.assertFalse(actual.lstrip().startswith("#"), f"{nombre}: comentario tras '\\': {actual!r}")

       def test_la_imagen_recibe_el_token_como_secreto_de_buildkit(self) -> None:
           texto = (RAIZ / "herramientas" / "verificar_imagen.sh").read_text(encoding="utf-8")
           self.assertIn("--secret id=composer_auth,env=COMPOSER_AUTH", texto)
           self.assertNotIn("COMPOSER_AUTH=$", texto)
           self.assertNotIn("--build-arg COMPOSER_AUTH", texto)

       def test_el_modo_focal_no_compara_con_la_lista_de_conocidos(self) -> None:
           texto = PROBAR.read_text(encoding="utf-8")
           focal = texto[texto.index('if [ -n "$filtro" ]; then'):texto.index("printf '[probar] suite\\n'")]
           self.assertIn('--filter "$filtro"', focal)
           self.assertIn("exit $?", focal)


   if __name__ == "__main__":
       unittest.main()
   ```
2. Línea base de `shellcheck` ANTES de tocar `probar.sh` (verificado por el arquitecto el 2026-12-10: sale 0):
   correr el comando de línea base (primero de la lista), **sin `--rojo`**. Si sale ≠ 0, `bloqueo.md` y PARAR antes
   de registrar nada más.
   Rojo: correr ROJO3 (falla `test_el_token_no_viaja_en_el_argv_de_docker`, porque `probar.sh:90` todavía pone el
   valor en el argv).
3. En `herramientas/probar.sh`:
   - (Crítica r3) En los dos textos que dicen «token de SOLO LECTURA» (`probar.sh:103`, comentario partido en
     «sin un» / «token de SOLO LECTURA, …», y `probar.sh:109`, el `printf` «exporta COMPOSER_AUTH con un token de SOLO
     LECTURA de GitHub.»), cambiar solo la frase `token de SOLO LECTURA` por
     `token de Composer con acceso de lectura a los hefesto-laravel-*`. Nada más de esas líneas cambia salvo lo que
     indiquen las viñetas siguientes.
   - Sangría: el código que se pega dentro del `else` de `probar.sh` lleva 4 espacios, la misma de `probar.sh:113`, y
     las líneas de continuación 8; los 8 espacios que muestra este plan son solo por estar dentro de la lista.
   - En `en_php()` (`:77-92`), BORRAR la línea `${COMPOSER_AUTH:+--env "COMPOSER_AUTH=$COMPOSER_AUTH"} \`. Cambiar su
     primer comentario a `# $1: red del contenedor. El resto: el comando. NUNCA lleva el token de Composer.`. Así,
     migraciones, artisan y PHPUnit no ven el token.
   - Reemplazar la línea `    en_php bridge composer install --no-interaction --no-progress` (`:113`, la que sigue a
     `printf '[probar] composer install\n'`) por EXACTAMENTE:
     ```bash
         # El token solo entra a este contenedor. --env SIN valor: Docker lo toma del
         # entorno y no aparece en el argv (ps). Sin scripts ni plugins, como hefesto-scaffold.
         docker run --rm --network bridge \
             --user "$(id -u):$(id -g)" \
             --volume "$raiz:/repo" --workdir /repo/api \
             --env COMPOSER_AUTH \
             "$imagen_php" composer install --no-interaction --no-progress --no-scripts --no-plugins
         printf '[probar] composer dump-autoload (sin token)\n'
         en_php bridge composer dump-autoload --no-interaction
     ```
     (El `dump-autoload` corre los scripts `post-autoload-dump`, `package:discover` incluido, ya sin token.)
   - En el comentario de `probar.sh:102-106`, cambiar «en la CI, el secret HEFESTO_READ_TOKEN.» por «en la CI, el secret
     de organización COMPOSER_GH_TOKEN (el token de Composer que usa hefesto-scaffold).».
   - El resto del diff sin commitear de `probar.sh` (modo `--filtro`) se conserva tal cual.
   - Ningún comentario `#` va entre líneas de un comando partido con `\`.
4. Verdes (abajo).

**Tests de aceptación**
- ROJO hoy: `test_el_token_no_viaja_en_el_argv_de_docker` y `test_solo_composer_install_recibe_el_token` fallan.
  Verde después: los 6 casos pasan (`test_ningun_comentario_corta_un_comando_partido` y
  `test_la_imagen_recibe_el_token_como_secreto_de_buildkit` pasan hoy y después: son guardas de regresión; medido el
  2026-12-10 que hoy no hay comentarios tras `\` en los dos scripts).
- `bash -n herramientas/probar.sh` → exit 0 (sintaxis).
- Regresión: todas las pruebas de `herramientas/` (`python3 -m unittest discover -s herramientas -p 'test_*.py'`) → exit 0.
- Línea base y regresión: `command -v shellcheck && shellcheck herramientas/probar.sh` → exit 0 antes y después (el
  mismo comando, registrado dos veces).
- Verde: `grep -q COMPOSER_GH_TOKEN herramientas/probar.sh && ! grep -q HEFESTO_READ_TOKEN herramientas/probar.sh`.

**Verificación**
```
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 3 'bash -c "command -v shellcheck && shellcheck herramientas/probar.sh"'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 3 --rojo 'out=$(python3 -m unittest herramientas/test_probar.py -v 2>&1); echo "$out"; echo "$out" | grep -qE "^(FAIL|ERROR): test_el_token_no_viaja_en_el_argv_de_docker" && echo "$out" | grep -qE "^(FAIL|ERROR): test_solo_composer_install_recibe_el_token" && ! echo "$out" | grep -qE "^(FAIL|ERROR): test_(un_modo|ningun_comentario|la_imagen|el_modo_focal)" && exit 1; exit 0'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 3 'python3 -m unittest herramientas/test_probar.py -v'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 3 'bash -n herramientas/probar.sh'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 3 'python3 -m unittest discover -s herramientas -p "test_*.py"'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 3 'bash -c "command -v shellcheck && shellcheck herramientas/probar.sh"'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 3 'bash -c "grep -q COMPOSER_GH_TOKEN herramientas/probar.sh && ! grep -q HEFESTO_READ_TOKEN herramientas/probar.sh"'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 3 'bash -c "! grep -q \"SOLO LECTURA\" herramientas/probar.sh"'
```

**Commit**: `git -C "$R" add -- herramientas/probar.sh herramientas/test_probar.py && git -C "$R" -c core.fsmonitor=false commit --only -m "chore(herramientas): probar.sh con modo focal y el token de Composer fuera del argv de docker run" -- herramientas/probar.sh herramientas/test_probar.py`

## Tarea 4 — La CI recibe el token de Composer (sin exponerlo)

**Archivos:** `.github/workflows/ci.yml`, `herramientas/test_politica_workflows.py`.

**Pasos**
1. Agregar a `herramientas/test_politica_workflows.py`, en la clase de pruebas existente, usando los cargadores que ya
   tiene el archivo (`documento_de()` en `:52`, `jobs_de()` en `:65`; sin dependencias nuevas), estos dos casos:
   - `test_la_ci_pasa_el_token_de_composer_solo_si_no_es_un_fork`: `pasos = jobs_de(ci)["api"]["steps"]` con
     `ci = WORKFLOWS / "ci.yml"`; tomar el paso cuyo `name` es exactamente `Verificacion de api/` y el paso cuyo `name`
     es exactamente `Imagen de produccion` (los dos tienen que existir). Para cada uno: `paso["env"]["COMPOSER_GH_TOKEN"]`
     es EXACTAMENTE la cadena
     `${{ (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && secrets.COMPOSER_GH_TOKEN || '' }}`;
     `"env.COMPOSER_GH_TOKEN" in paso["run"]` y `"--arg t" not in paso["run"]` (el token no pasa por el argv de `jq`,
     igual que la Tarea 3 lo saca del argv de `docker run`); `"export COMPOSER_AUTH=" in paso["run"]`; y
     `paso["run"].rstrip().endswith("bash herramientas/probar.sh")` para el primero y
     `paso["run"].rstrip().endswith("bash herramientas/verificar_imagen.sh")` para el segundo. Además, en el mismo caso:
     `"env" not in documento_de(ci)`; `"env" not in jobs_de(ci)["api"]`; ningún otro paso de ningún job de `ci.yml`
     tiene un `env` cuyo texto (`str(paso.get("env", ""))`) contenga `secrets.`; `ci.read_text().count("secrets.") == 2`;
     y `jobs_de(ci)["api"].get("permissions", documento_de(ci).get("permissions")) == {"contents": "read"}`.
   - `test_ningun_workflow_usa_pull_request_target_ni_secrets_inherit`: para cada archivo de `workflows()`,
     `doc = documento_de(archivo)`; el disparador es `doc.get("on", doc.get(True))` (PyYAML lee `on:` como `True`); si es
     un `dict`, `"pull_request_target" not in disparador`; si es lista, no la contiene; si es cadena, no es igual. Y para
     cada job de `jobs_de(archivo)`: `job.get("secrets") != "inherit"`. (Estructural, no por texto: un comentario que
     mencione la palabra no lo hace fallar.)
   - Corregir el docstring del archivo: reemplazar las DOS líneas `test_politica_workflows.py:19-20`, que hoy son
     `El despachador del Xeon tampoco sirve repos publicos, y este repo es publico:` y
     `los runners de GitHub no cobran y dan los minutos de sobra.`, por EXACTAMENTE estas dos líneas:
     `Este repo es PRIVADO: los runners hospedados de GitHub gastan minutos de la` y
     `organizacion; por eso los jobs llevan timeout-minutes.`
2. Rojo: correr ROJO4 (falla el primer caso: hoy los pasos no tienen `env`).
3. En `.github/workflows/ci.yml`, job `api`:
   - Paso «Verificacion de api/»:
     ```yaml
           - name: Verificacion de api/
             # Las PR desde un fork no reciben el token: la expresion lo vacia.
             env:
               COMPOSER_GH_TOKEN: ${{ (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && secrets.COMPOSER_GH_TOKEN || '' }}
             run: |
               if [ -n "$COMPOSER_GH_TOKEN" ]; then
                   # shellcheck disable=SC2155
                   export COMPOSER_AUTH="$(jq -cn '{"github-oauth":{"github.com":env.COMPOSER_GH_TOKEN}}')"
               fi
               bash herramientas/probar.sh
     ```
   (`env.COMPOSER_GH_TOKEN` lee la variable del entorno dentro de `jq`, sin ponerla en su argv; probado por el
   arquitecto con jq 1.8.1: `COMPOSER_GH_TOKEN=prueba jq -cn '{"github-oauth":{"github.com":env.COMPOSER_GH_TOKEN}}'` →
   `{"github-oauth":{"github.com":"prueba"}}`; `env` existe en jq desde 1.5.)
   - Paso «Imagen de produccion»: el mismo bloque `env` y el mismo `if … export … fi`, terminando en
     `bash herramientas/verificar_imagen.sh`.
   - El comentario de cabecera «Solo lectura: ningun paso escribe en el repo ni usa secretos.» pasa a
     «Solo lectura: ningun paso escribe en el repo; el unico secreto es el token de Composer (COMPOSER_GH_TOKEN), que
     solo reciben los dos pasos que instalan paquetes y nunca una PR desde un fork.». `permissions: contents: read` no cambia.
   - Comentario del job `api`: reemplazar las DOS líneas `ci.yml:26-27`, que hoy son
     `    # el codigo de Hefesto no pasa nunca mas por esa maquina. Este repo es` y
     `    # publico, asi que ademas los runners de GitHub no cobran.`, por EXACTAMENTE:
     `    # el codigo de Hefesto no pasa nunca mas por esa maquina. Este repo es` y
     `    # privado: los runners hospedados gastan minutos de la organizacion.`
4. Verdes (abajo).

**Tests de aceptación**
- ROJO hoy: `test_la_ci_pasa_el_token_de_composer_solo_si_no_es_un_fork` → falla. Verde después → pasa.
- Verde: `test_ningun_workflow_usa_pull_request_target_ni_secrets_inherit` → pasa (hoy y después).
- Regresión: todas las pruebas de `herramientas/` → exit 0 (las de política de runner, sha de 40, `CI listo` siguen).
- Verde: `ci.yml` es YAML válido.
- Verde: ni `ci.yml` ni `test_politica_workflows.py` dicen que el repo es público.

**Verificación**
```
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 4 --rojo 'out=$(python3 -m unittest herramientas/test_politica_workflows.py -v 2>&1); echo "$out"; echo "$out" | grep -qE "^(FAIL|ERROR): test_la_ci_pasa_el_token_de_composer_solo_si_no_es_un_fork" && [ "$(echo "$out" | grep -cE "^(FAIL|ERROR): ")" = 1 ] && exit 1; exit 0'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 4 'python3 -m unittest herramientas/test_politica_workflows.py -v'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 4 'python3 -m unittest discover -s herramientas -p "test_*.py"'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 4 'python3 -c "import yaml; yaml.safe_load(open(\".github/workflows/ci.yml\"))"'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 4 'bash -c "! grep -niE \"publico\" .github/workflows/ci.yml && ! grep -niE \"repo es publico\" herramientas/test_politica_workflows.py"'
```

**Commit**: `git -C "$R" -c core.fsmonitor=false commit --only -m "ci: el job api recibe el token de Composer (nunca en PR de fork)" -- .github/workflows/ci.yml herramientas/test_politica_workflows.py`

## Tarea final

El constructor corre, en este orden:
```
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 final 'PROBAR_SIN_RED=1 bash herramientas/probar.sh'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 final 'bash -c "python3 herramientas/verificar_caracteres.py && python3 herramientas/verificar_estructura.py && python3 herramientas/verificar_php_basico.py && python3 herramientas/verificar_referencias.py"'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 final 'python3 -m unittest discover -s herramientas -p "test_*.py"'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 final 'bash -c "git diff --check faf87ec HEAD && test -z \"\$(git status --porcelain --untracked-files=no)\""'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 final 'red-team-fuzzer --base faf87ec .'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 final 'universal-pattern-detector --with-semgrep --base faf87ec .'
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 final 'python3 -c "import xml.etree.ElementTree as E,sys; ts=list(E.parse(\"api/storage/framework/testing/junit.xml\").iter(\"testcase\")); p=[t for t in ts if \"Feature\\\\Privacidad\" in t.get(\"class\",\"\")]; print(\"pruebas:\", len(ts), \"privacidad:\", len(p), \"privacidad_con_fallo:\", sum(1 for t in p if len(t))); sys.exit(0 if len(p)==11 and not any(len(t) for t in p) else 1)"'
```
(Este último comando lee el `junit.xml` que deja el `probar.sh` completo del primer comando: va justo después de él o
al final, sin otro `probar.sh` entre medio que lo borre. Imprime el total nuevo de pruebas; se espera `privacidad: 11`
y `privacidad_con_fallo: 0`.)

Los dos escáneres aceptan `--base <ref>` (medido el 2026-12-10 con `--help`: `red-team-fuzzer [--base BASE] [--todo]
[--json] [--informe] [ruta]` y `universal-pattern-detector [--base BASE] [--todo] [--json] [--with-semgrep] … [ruta]`,
«ref git contra la que se calcula el diff»).

Criterios:
- `probar.sh` completo → exit 0 con `[comparar] sin fallos nuevos` y `conocidos: 10` (el total de `pruebas:` sube en 11 respecto de r2 por la suite `Privacidad`; las nuevas pasan, no son «FALLO NUEVO») (G2-G7 tal cual; G4 vuelve a
  fallar como conocido porque las pruebas ya no van en transacción). Si sale «FALLO NUEVO» o «SOBRA EN LA LISTA»:
  `bloqueo.md` con esas líneas y PARAR (no se toca `fallos-conocidos.txt`).
- Base de los escáneres y del `diff --check`: `faf87ec` = `180db0c^2`, la punta de `develop` que ya contiene esta
  rama (crítica r3 ronda 2): así el diff cubre también `c779fcd` (paquetes compartidos) y `c379e19` (módulo de
  privacidad), que se sellaron sin revisión y viajan en la misma PR. Un hallazgo ALTO en archivos de esos commits
  también lleva a `bloqueo.md` y PARAR.
- `git diff --check faf87ec HEAD` medido por el arquitecto el 10-dic sobre `180db0c`: sale 0. Si en la Tarea final
  señala archivos fuera de los de este plan: `bloqueo.md` con la salida y PARAR (no se corrigen aquí).
- Escáneres en 0; si `universal-pattern-detector` imprime `Hallazgos: N ALTO` con N ≥ 1 (no la palabra suelta `ALTO`:
  la cabecera siempre dice `Hallazgos: 0 ALTO`), `bloqueo.md` y PARAR.
- PHPStan: el repo no lo tiene configurado (`api/composer.json` sin `phpstan`); no se agrega en este plan.

Después, el **ARQUITECTO** (no el constructor): la rama ya está al día con `origin/develop` (merge `180db0c`, previo al
sellado). Si `develop` avanzó otra vez, el arquitecto hace el merge, repite
`verificar.sh veterinary-mvp-r3 final 'PROBAR_SIN_RED=1 bash herramientas/probar.sh'` sobre el commit nuevo, y recién
entonces empuja a `hefesto` (`Hefesto-spa`), abre la PR a `develop` y registra:
```
env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-app-veterinaria'
```
Si sale ≠ 0, `bloqueo.md` con el job y el test que fallan y re-plan `-r3`. **Sin merge** (zona sensible).
El cuerpo de la PR que abre el arquitecto lleva, literal, la línea: «Pendiente de César: confirmar que
`COMPOSER_GH_TOKEN` es fine-grained con `contents: read` (solo los `hefesto-laravel-*`) antes del merge; el paso
«Verificacion de api/» corre `probar.sh` de la rama con ese token en su entorno.»

## Historial de crítica de r2: ronda 4 (Opus, 10-dic)

Aplicadas: (1) el Rojo A acepta el `include(…Pseudonimo.php): Failed to open stream` del classmap (verificado:
`autoload_classmap.php:71` y `ClassLoader.php:575-576` `include $file;`); (2) título, Tarea 4 y commit dicen «token
de Composer», sin «solo lectura», y el pendiente de César queda en el cuerpo de la PR.

## Historial de crítica de r2: ronda 5 (Opus, 10-dic) y su sellado forzado

Cinco rondas de crítica Opus. Las 3 objeciones de la ronda 5 se aplicaron: (1) caso nuevo que anonimiza dos veces el
mismo RUT y exige identificadores distintos (cualquier función del RUT lo falla; el Rojo B lo exige por nombre);
(2) el token ya no pasa por el argv de `jq` (`env.COMPOSER_GH_TOKEN`, probado), con su aserción en el test;
(3) la nota de la ronda 3 ya no dice «PENDIENTE de re-sellar». No queda ninguna objeción pendiente; se sella sin una
sexta ronda por la regla de César (máximo 5).

## Fuera de alcance

- Tareas 1, 4 (gitleaks/shellcheck/bats/Node 22), 5 (`desplegar.yml`) y 6 (portada Blade con marca y WCAG) del plan
  `veterinary-mvp`: van en un plan propio después de este.
- Arreglar los fallos conocidos G2-G7 y tocar `api/tests/fallos-conocidos.txt`.
- Cambiar las URLs `buguenocesar92/hefesto-laravel-*` de `api/composer.json` a `Hefesto-spa/*` (GitHub redirige; si la
  CI falla por eso, va en `-r3`).
- Retirar `web/` (Nuxt/Vue), el panel Filament, el despliegue y la isla.
- Comprobar que el RUT original no persiste en tablas de `hefesto/laravel-shared` (solicitudes ARCOP, auditoría) tras
  `anonimizar()`. Además `comuna` + `id` + `mascotas` conservados son pseudonimización, no anonimización en sentido
  estricto: la decisión es de César. El arquitecto lo deja escrito en el cuerpo de la PR, junto a la línea pendiente
  sobre `COMPOSER_GH_TOKEN`.
- `herramientas/verificar_imagen.sh:54,60` y `deploy/api/Dockerfile:140-141` también dicen «SOLO LECTURA»: se corrigen
  en otro plan (no se tocan aquí).
- Cifrar `tutores.rut` en reposo (otra decisión de la Ley 21.719, fuera de este cierre).

- Cambiar más pruebas de `tests/Feature/Privacidad/` que las dos líneas de `BaseLegalPorSistemaTest` citadas, o
  reorganizar las testsuites existentes.

## Crítica r3, ronda 1 (Opus, 10-dic)

Aplicadas las 5: (1) el comentario nuevo de `phpunit.xml` ya no lleva doble guion y hay un verde que lo vigila;
(2) la cabecera de `phpunit.xml` nombra `Privacidad`; (3) reemplazos de `ci.yml:26-27` y `test_politica_workflows.py:19-20`
línea por línea; (4) `probar.sh` deja de decir «SOLO LECTURA», con verde; `verificar_imagen.sh` fuera de alcance;
(5) la línea base de shellcheck se corre sin `--rojo`.

## Crítica r3, ronda 2 (Opus, 10-dic)

Aplicada: escáneres y `diff --check` con base `faf87ec` (`180db0c^2`, develop) en vez de `c379e19`, para cubrir
`c779fcd` y `c379e19`. Se usa `faf87ec` y no `c779fcd^` porque `180db0c` ya fusionó develop: con `c779fcd^` el diff
meteria los cambios de develop. PHPStan sigue fuera (no está configurado en el repo; va en el plan siguiente).

## Crítica r3, ronda 3 (Opus, 10-dic)

Aplicadas las 5: verde del comentario de la migración; `diff --check faf87ec` medido (0) y criterio si falla; `git add`
antes de cada commit con archivos nuevos; Dockerfile fuera de alcance; sangría explícita en `probar.sh`.

## Crítica r3, ronda 4 (Opus, 10-dic)

Aplicadas las 6: líneas de `phpunit.xml` corregidas (13 y 16); sangría del bloque XML; se reemplazan las 3 líneas del
comentario de `down()` con verde; hecho del seeder corregido (`seguridad_sesion` también); riesgo de pseudonimización
declarado fuera de alcance y en la PR; `anonimizar()` de `c379e19` confirmado con `enSuClinica`.

## Crítica r3, ronda 5 (Opus, 10-dic) y Sellado forzado (César, 10-dic)

La única objeción de la ronda 5 (correr la suite completa en la Parte A antes del Commit A) se aplicó tal cual. No queda
ninguna objeción pendiente; tras la 5.ª ronda se sella sin una 6.ª por la regla de César (`ARQ_CRITICA_PLAN=0`).

PLAN_LISTO
