VEREDICTO: CAMBIOS

# Crítica adversarial (Opus, solo lectura) — plan `auditoria-triggers-caja` (CA-1..CA-3)

Base comprobada: worktree en `ec7fa71` (commit del plan sobre `184d6f5`). Diagnóstico re-verificado contra el código:
`SentenciasPgsql.php:37,39,54` (sin esquema, sin `SET search_path`, INVOKER), `database/roles/pgsql.sql:3` (no quita
`TEMPORARY` de `PUBLIC`), `mariadb.sql:2-6` (sin `CREATE TEMPORARY TABLES`), `caja.sh:60,96-98,123`, `caja.bats:6`,
`comun.sh:142` y `minimax-construye.sh:21-40` (solo lee `STATE`; `verificar.sh` no escribe en `STATE`). Todo cierto.
No hay `core.hooksPath` global, de sistema ni de repo (comprobado), así que la nueva guarda no rompe la caja hoy.

## CA-1: lo que está bien (sin hallazgo)

- Calificar con `TG_TABLE_SCHEMA` + `SET search_path = pg_catalog, pg_temp` cierra el sombreado: las relaciones
  calificadas no pasan por `pg_temp`; `pg_temp` nunca se busca para funciones ni operadores, y queda al final para
  tipos (`boolean` resuelve a `pg_catalog`). Las funciones siguen siendo SECURITY INVOKER (correcto: DEFINER sin
  `search_path` sería peor) y el rol no es dueño (línea 1 de `pgsql.sql`), así que no puede `ALTER FUNCTION … SET`,
  `CREATE OR REPLACE` ni `DISABLE TRIGGER` (este último ya está en `operacionesProhibidas`).
- Un trigger propio sobre una tabla temporal que llame a `bitacora_*_fn()` solo afecta a las tablas temporales del
  atacante (TG_TABLE_SCHEMA = `pg_temp_N`): no toca datos reales.
- Los tests de la Tarea 1 fallan de verdad en la base (el trigger lee la temporal y el INSERT/UPDATE pasa) y pasan
  con el arreglo. El caso estructural no choca con «solo MariaDB lee la cabeza con LOCK IN SHARE MODE» ni con el
  `toHaveCount(16)` de `InmutabilidadEnBaseTest.php:195`.

## BLOQUEANTES

### B1 — Tarea 3 (CA-2): la detección posterior deja una ventana TOCTOU durante toda la ejecución de la caja
- Dónde: Tarea 3 punto 4 («lo que el montaje no puede impedir se detecta antes de que git corra en el anfitrión»);
  `caja.sh:123` reemplazado.
- Qué falla: `.git` sigue en lectura y escritura en la raíz (necesario para `index.lock`), así que adentro se puede
  crear `.git/commondir` o meter un gitlink en cualquier momento. La comprobación corre **solo al salir**. Mientras
  la caja corre (una construcción dura decenas de minutos), cualquier `git status`/`diff` del anfitrión sobre ese
  checkout ya lee la configuración del directorio falso (`core.fsmonitor`, o filtros `clean` definidos ahí más un
  `.gitattributes` del árbol) o entra al submódulo, y ejecuta código fuera de bwrap. En este ecosistema hay sesiones
  paralelas y hooks que corren git sobre el checkout principal todo el tiempo (`~/Dev/CLAUDE.md`), y `-c
  core.fsmonitor=false` en el arnés (fuera de alcance) tampoco alcanzaría: un `commondir` reemplaza **toda** la
  configuración (filtros incluidos).
- Además: si `caja.sh` muere por señal (timeout, `carga-segura`, Ctrl-C), bwrap muere por `--die-with-parent` pero
  la comprobación posterior no corre, y el `commondir` queda para el próximo git del anfitrión (la guarda previa solo
  protege la siguiente caja, no al anfitrión).
- Escenario: el constructor escribe `../falso` en `.git/commondir` y `falso/config` con `core.fsmonitor=…`; la sesión
  Claude del arquitecto corre `git status` en el checkout a mitad de la construcción → ejecución con `~/.ssh` y el
  token de `gh` a la vista.
- Corrección: o (a) la caja corre sobre un clon desechable bajo `~/Dev/caja-trabajo-*` (como hace ya la Tarea 2
  para las pruebas) y el anfitrión trae los commits con `git fetch` desde ese clon, de modo que el `.git` real nunca
  está montado; o (b), si se mantiene el diseño, el plan debe decir la verdad («detecta al salir; mientras corre, el
  anfitrión no debe correr git en ese checkout»), hacerlo cumplir con `sesion tomar` y un `trap … EXIT INT TERM`
  que ejecute la comprobación aunque el script muera, y agregar un test de muerte por señal.

### B2 — Bases de prueba y roles compartidos entre carriles (afecta Tarea 1 y la verificación final)
- Dónde: «Preparación» (base `cumplimiento_pruebas`), comandos de motor de la Tarea 1 y de la final.
- Qué falla: este carril usa la misma base que C1 (en construcción en el checkout principal) y que K2; las suites de
  `tests/Integracion` usan `DatabaseMigrations` (migrate:fresh por caso), así que dos carriles a la vez se borran
  las tablas mutuamente. Además `RolDeAplicacionTest` crea y borra `cumpl_app`, `cumpl_rol_previo` y
  `cumpl_otro_admin`, que son **globales del servidor** en Postgres y MariaDB: otra base no aísla. `carga-segura`
  admite 4 trabajos simultáneos (`~/.config/carga-segura.max` = 4) y los `--rojo` de la Tarea 1 ni siquiera pasan
  por ella.
- Escenario: K1 corre «aborta si el usuario es dueño de la base» (`ALTER DATABASE … OWNER TO cumpl_app`) mientras
  esta tarea ejecuta `limpiarRoles()` → `DROP ROLE cumpl_app` falla, o los nuevos casos «tabla temporal» ven un rol
  recreado a medias → rojo falso, `bloqueo.md` o, peor, un constructor que «arregla» un test que no estaba roto.
- Corrección: base propia (`CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_ca`, creada por el orquestador como en K1) y
  serializar **todas** las corridas de motor de los tres carriles y C1 con un candado común, por ejemplo
  `flock ~/.cache/cumplimiento-motores.lock` dentro del comando (también en los `--rojo`).

## MENORES

- M1 — Tarea 1, casos «tabla temporal homónima» (`RolDeAplicacionTest`): la tabla temporal queda viva en la sesión
  `pruebas_app`. `limpiarRoles()` hace `DB::purge` y enseguida `DROP OWNED BY`/`DROP ROLE`; el backend puede no
  haber terminado de cerrarse y `DROP ROLE` falla porque el rol todavía es dueño de `pg_temp_N.*` (flaky). Corrección:
  terminar cada caso con `DISCARD TEMP` (o `DROP TABLE pg_temp.…`) por `$app` antes del `afterEach`.
- M2 — Tarea 1: el test estructural solo mira el texto. Agregar en Postgres una comprobación del catálogo real,
  después de instalar: `pg_proc.proconfig` contiene `search_path=pg_catalog, pg_temp` y `prosecdef = false` para las
  ocho `bitacora_*_fn`. Así una futura migración que reinstale con otra cabecera falla aunque los literales coincidan.
- M3 — Elusión por un rol con más permisos: `SET session_replication_role = replica` apaga todos los triggers. Hoy
  exige superusuario (o `GRANT SET`), pero ningún test lo fija. Agregarlo a `operacionesProhibidas()` en Postgres
  (el archivo ya está en la lista de la Tarea 1).
- M4 — «Contrato y compatibilidad»: «instalaciones existentes toman el arreglo al volver a correr
  `TriggersDeBitacora::instalar`» es medio cierto: `instalar()` reemplaza las funciones y luego **falla** en
  `CREATE TRIGGER` (sin `IF NOT EXISTS`, `TriggersDeBitacora.php:14-15`). Como C1 no está publicado no hay
  instalaciones; corregir la frase («retirar + instalar») o callarla.

## NOTAS

- N1 — Con `.git` en lectura y escritura el constructor puede reescribir cualquier ref (`develop`, `main`,
  `packed-refs`) del checkout montado. No es ejecución de código, pero es integridad del repo; lo resuelve también la
  opción (a) de B1.
- N2 — Un filtro definido en `~/.gitconfig` (se monta `ro ~/.gitconfig`; p. ej. `filter.lfs`) se activa desde un
  `.gitattributes` del árbol que controla el constructor. Hoy no hay filtros globales que ejecuten nada peligroso;
  conviene dejarlo escrito.
- N3 — La suite de la caja depende de red (`getent hosts packagist.org`): un rojo de red no es de este plan.
- N4 — Conflictos de archivos con los otros carriles: ninguno (K1 y K2 no tocan `SentenciasPgsql.php`, `caja.*`,
  `InmutabilidadEnBaseTest.php` ni `RolDeAplicacionTest.php`). Con C1 en el checkout principal sí puede haber choque
  en esos dos tests al integrar.
- Reglas del flujo: 4 tareas, TDD con rojo por tarea, `carga-segura` sin `CARGA_*`, sin docker para el constructor,
  `## Fuera de alcance` y `PLAN_LISTO`: correcto.
