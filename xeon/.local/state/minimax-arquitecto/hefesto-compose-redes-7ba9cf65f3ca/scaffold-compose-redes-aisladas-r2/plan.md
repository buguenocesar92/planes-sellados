# Plan `scaffold-compose-redes-aisladas-r2`: `api` alcanza al `backoffice` en el compose endurecido (zona sensible)

**r2** reemplaza al plan sellado `scaffold-compose-redes-aisladas` (no construido). Único cambio: la Tarea 3 corrige
además el README sobre `AWS_ENDPOINT` (el backoffice también usa S3 y ya no está en `net-data-vault`) y retira
«séptima red», con dos aserciones nuevas en el test de documentación. Tareas 1 y 2, sus parches y sus rojos son
idénticos a r1. Ver «Crítica para sellar». Misma rama y worktree; slug de verificación
`scaffold-compose-redes-aisladas-r2`.

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`/home/cesar/ai-worktrees/hefesto-compose-redes`, rama `fix/compose-redes-aisladas`, nueva desde `origin/develop`
`8b0321ca`. Origen: hallazgo de dev-71, encargo de dev-8e; **bloquea la release del scaffold**. **Zona sensible**:
aislamiento de red y proxies de confianza (falsear `X-Forwarded-For` contra el panel). El mismo diseño lo aplica dev-71
en calify y en el cotizador: los nombres de redes y variables de este plan son el contrato común.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`). `PLAN=.superpowers/minimax/scaffold-compose-redes-aisladas-r2/plan.md`. Todos los comandos se corren desde
la raíz del worktree. Este plan no se versiona (`.superpowers/` está en `.gitignore:54`).

## Datos de cliente: no

Ningún dato de cliente. Las IP de los tests son de documentación o privadas inventadas (`203.0.113.7`, `10.77.0.9`,
`172.30.77.x`).

## Diagnóstico

Verificado sobre `8b0321ca` (líneas del árbol base):

1. `docker-compose.endurecido.yml:197-200`: `api` está en `net-api-core`, `net-data-vault` y `net-observability`.
   `:217-220`: `backoffice` está en `net-private-admin`, `net-data-vault` y `net-observability`. Comparten dos redes:
   desde una `api` comprometida, `http://backoffice:8000/` responde (lo admite el propio README,
   `README-despliegue.md:303-308`, «`api` y `backoffice` se ven entre sí»).
2. `docker-compose.endurecido.yml:79`: `TRUSTED_PROXIES: ${TRUSTED_PROXIES:?…}` está en el ancla común
   `x-laravel-entorno`, que heredan `api`, `backoffice`, `worker`, `scheduler` (y `worker-rescate`,
   `tools/aplicar-rescate-compose.php:87`). En la isla vale `ISLA_SUBRED` (`README-despliegue.md:26`,
   `config/proxies.php:27-32`): el backoffice cree el `X-Forwarded-For` de cualquier contenedor de la isla, la API
   incluida. Con eso una API comprometida evade el límite de intentos por IP del panel y escribe la IP que quiera en la
   auditoría.
3. `docker-compose.endurecido.yml:345-378`: ninguna red fija subred; las reparte el dockerd de la isla. En infra-contabo
   (`roles/islas/templates/daemon-isla.json.j2:4-5`) ese dockerd tiene `bip` `10.210.N.129/25` y
   `default-address-pools` `10.210.N.0/25` con `size: 28`: **ocho** redes como máximo (`roles/islas/tasks/validar.yml:25`
   fija `ISLA_SUBRED` = `10.210.N.0/24`). El archivo usa hoy siete (ocho con el opcional rescate) y el diseño nuevo
   usa nueve (diez con rescate): sin subredes fijas el despliegue ya no cabe en el pool. Docker: sin `ipam`, la subred
   sale de `default-address-pools`; con `ipam.config[].subnet` se fija (docs de Docker vía context7:
   `content/manuals/engine/network/_index.md`, «Automatic subnet allocation», y
   `content/reference/compose-file/networks.md`, «ipam»). Una subred pedida que se solapa con una ya asignada se
   rechaza al crear la red, así que una fija **dentro** del pool choca con las que reparte.
4. `app/Support/Seguridad/ProxiesDeConfianza.php:33-34,90-113`: en producción acepta IP exactas o subredes de prefijo
   ≥ /16 (IPv4) y rechaza basura; `config/proxies.php:36` falla cerrado (lista vacía si la variable falta). Una `/28`
   pasa; un prefijo mal escrito (`foo.32/28`) no arranca: falla cerrado.
5. `gateway-go/internal/proxy/proxy.go:70-87`: el gateway borra el `X-Forwarded-For` entrante y escribe solo la IP que
   resolvió. La `api` solo necesita confiar en el gateway, que le habla por `net-api-core`; para acotarlo a esa red
   hay que fijar la subred de `net-api-core` (sin `ipam` no se conoce al escribir el compose).
6. `tools/aplicar-motor-db.php:238-239`: la variante PostgreSQL reescribe el servicio `db` entero (bloque
   `BD-SERVICIO-*`) con `networks: [net-data-vault]`; si no se cambia, la base PostgreSQL pierde `net-data-admin` y el
   backoffice se queda sin base. `tests/Generador/MotorPostgresTest.php:213` fija esas redes.
7. `tests/Feature/DespliegueEndurecidoTest.php:82-96` (lista de redes) y `:105-127` (mapa servicio→redes) codifican la
   topología actual. Ese archivo y `tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php` son «candados que
   viajan»: `tests/Generador/ComposeExtractIrGeneracionTest.php:237-247` los corre en un subproceso sobre el compose
   generado con MariaDB y con PostgreSQL más el opcional rescate. Así la variante PostgreSQL de
   `tools/aplicar-motor-db.php` pasa por las mismas aserciones nuevas sin escribirlas dos veces.
8. `tests/Generador/ComposeExtractIrGeneracionTest.php:93-105`: el compose base no puede contener los textos
   `extract-ir` ni `rescate-ir` (ni en comentarios). `tools/compose-extract-ir/ValidadorComposeExtractIr.php:168-169`
   extrae la forma canónica de la red `rescate-ir` (la compara infra-contabo con sus fixtures): **no** se le agrega
   `ipam`, y `tools/aplicar-rescate-compose.php` no cambia.
9. `docker-compose.prod.yml:72-142`: un solo servicio HTTP (`app`) más `worker`, `scheduler`, `db` y `redis` en la red
   por omisión. No hay dos servicios HTTP que aislar: **no comparte el problema** y queda fuera (ver «Fuera de alcance»).
10. Calify (`/home/cesar/ai-worktrees/calify-foto-ia-api/docker-compose.endurecido.yml:533-554`) ya fija
    `net-public-edge` = `172.30.77.0/28` y `net-api-core` = `172.30.77.16/28`, fuera de `ISLA_SUBRED`. Este plan
    conserva esos dos huecos y el mismo `/24`.

Medido (rojos, con `vendor` copiado de `hefesto-rls-tenant`, `composer.lock` idéntico por `cmp`): ver el rojo de cada
tarea. Implementación completa probada en una copia: suites focales en verde (113 tests, 0 fallos), PHPStan sin
errores y `docker compose -f docker-compose.endurecido.yml config` interpola `subnet: 172.30.77.N/28` en las nueve
redes, `TRUSTED_PROXIES` solo en `api` (`.16/28`) y `backoffice` (`.32/28`). Ese `docker compose config` lo corrió
el arquitecto; el constructor **no** usa Docker.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita patrón? **No.** Es configuración declarativa (redes de Compose y variables) más aserciones sobre el YAML;
  no hay comportamiento que encapsular ni variantes que despachar. Un patrón agregaría indirección a un archivo que
  tiene que leerse de un vistazo.

## Decisiones

1. **Topología** (acordada con dev-71, nombres idénticos en los tres repos): red nueva `net-data-admin` (interna) con
   `backoffice`, `db` y `redis`; `backoffice` sale de `net-data-vault`; `db` y `redis` quedan en las dos.
   `net-observability` se reemplaza por `net-obs-api` (`api`) y `net-obs-admin` (`backoffice`), internas; el colector
   (no se despliega acá) se une a las dos. No `icc=false`: cortaría también backoffice→colector.
2. **Subredes fijas en las nueve redes del archivo**, no solo en dos. Fijar solo `net-api-core` y `net-private-admin`
   (fuera del pool) dejaría siete redes del pool, ocho con rescate: exactamente el tope del pool `/25` en `/28`, sin
   margen (una red más en ese dockerd, p. ej. la `_default` de `docker-compose.prod.yml` durante el corte, y el
   despliegue falla con «could not find an available, non-overlapping IPv4 address pool»). Fijando las nueve, el
   archivo deja de depender del tamaño del pool; solo `rescate-ir` sale de él (Diagnóstico 8).
3. **Parametrización**: `ISLA_REDES_PREFIJO`, tres octetos, opcional, **por omisión `172.30.77`** (el `/24` de calify),
   con huecos `/28` fijos: `net-public-edge` `.0`, `net-api-core` `.16`, `net-private-admin` `.32`, `net-data-vault`
   `.48`, `net-data-admin` `.64`, `net-workers` `.80`, `net-obs-api` `.96`, `net-obs-admin` `.112`, `net-egress`
   `.128` (quedan `.144`-`.240` libres). Por omisión y no obligatoria: cada isla tiene su dockerd rootless propio
   (espacio de direcciones propio), así que el mismo prefijo sirve en todas; el valor cae fuera de `10.210.0.0/16` y
   no choca con el pool. Derivarlo de `ISLA_SUBRED` no se puede (Compose no hace aritmética) y además ese `/24` ya está
   entero en uso (`/25` del pool + `/25` del `bip`). Un prefijo mal escrito falla cerrado: Docker no crea la red y
   `ProxiesDeConfianza::comprobar()` no arranca la app.
4. **`TRUSTED_PROXIES` por servicio**, escrito con el mismo `${ISLA_REDES_PREFIJO:-172.30.77}` que la subred: `api` =
   `….16/28` (`net-api-core`, Diagnóstico 5), `backoffice` = `….32/28` (`net-private-admin`). Sale del ancla común:
   `worker`, `scheduler` y `worker-rescate` no sirven HTTP y quedan sin lista (falla cerrado). El compose endurecido ya
   no lee `TRUSTED_PROXIES` del `.env` de la isla; `.env.example` y `config/proxies.php` no cambian (los usa el resto).
5. Se fija con `ipam.config[0].subnet` solamente (sin `gateway` ni `ip_range`): el gateway de cada `/28` lo elige
   Docker dentro de la subred, y queda cubierto por la misma `/28` de confianza.
6. `HEFESTO_GW_TRUSTED_PROXIES` del gateway no cambia (sigue vacío por omisión): ver «Fuera de alcance».

## Reglas del constructor (sin excepción)

- **Sin Docker**: este plan no tiene sección `## Docker permitido`. Prohibido docker, podman, nerdctl, `gh`,
  `git push` y red. Prohibido leer `.env`, credenciales o el entorno.
- Prohibido `--no-verify`, `SKIP_PREPUSH`, `CARGA_MAX*`, `core.hooksPath`. Nada de `ignoreErrors`, `@phpstan-ignore`
  ni `treatPhpDocTypesAsCertain: false`. No crear `.env` para silenciar los avisos `file_get_contents(.env)`.
- `~/bin/carga-segura` se usa tal cual y **nunca anidado** (un `carga-segura` no corre dentro de otro).
- `verificacion.txt` lo escribe solo `verificar.sh`: prohibido editarlo, moverlo, copiarlo o regenerarlo. Si tiene un
  bloque `### VERIFICAR inicio` sin su fin, no lo toques: escribe `bloqueo.md` con la línea y PARA.
- Los cambios se aplican **solo** con los parches de este plan (extraídos del propio `plan.md`, con su sha256
  comprobado). Si un `git apply --check` falla, escribe `bloqueo.md` con la salida y PARA; no edites a mano.
- Solo se tocan las rutas de cada tarea. En particular no se tocan `docker-compose.prod.yml`,
  `tools/aplicar-rescate-compose.php`, `tools/compose-extract-ir/**`, `tests/Generador/ComposeExtractIrGeneracionTest.php`,
  `config/proxies.php`, `.env.example`, `app/**`, `gateway-go/**` ni `.github/**`.
- Commit por tarea con `git -c core.fsmonitor=false commit -m "<mensaje en español>" --only -- <rutas>`, sin ninguna
  atribución a IA (ni `Co-Authored-By`, ni «Claude», ni «Generated with»).
- Si un rojo no falla exactamente como dice el plan, o un verde no pasa: `bloqueo.md` y PARAR.

## Hooks omitidos

Ninguno.

## Paso 0

1. `test "$(git rev-parse --short=8 HEAD)" = 8b0321ca && test "$(git rev-parse --abbrev-ref HEAD)" = fix/compose-redes-aisladas && test -z "$(git status --porcelain)"`
   Si falla: `bloqueo.md` y PARAR (otra sesión movió el HEAD o dejó cambios).
2. `/home/cesar/Dev/scripts/sesion estado .` y luego `/home/cesar/Dev/scripts/sesion tomar . "scaffold-compose-redes-aisladas-r2: construir"`.
   Si hay marcador ajeno, `git log --oneline -5` y `git status` antes de seguir; nunca `reset` ni `checkout`.
3. `test -x vendor/bin/pest && test -x vendor/bin/phpstan` (el `vendor` ya está, ignorado por git; si falta,
   `bloqueo.md` y PARAR: no correr `composer install`).
4. Extraer y comprobar los parches embebidos en este plan (tienen que dar exactamente estos sha256):

```
PLAN=.superpowers/minimax/scaffold-compose-redes-aisladas-r2/plan.md; P=$(mktemp -d); for p in t1_tests t1_code t2_tests t2_code t3_tests t3_code; do awk -v m="\`\`\`diff $p" '$0==m{f=1;next} f&&$0=="```"{exit} f' "$PLAN" > "$P/$p.diff"; done; env -C "$P" sha256sum -c - <<'SUMAS'
890eb000325c2b3a4d9a77579e72fe5ae61d353e748f6ba22b82e3a5d4840ea3  t1_tests.diff
972ff3069e34946293120a7cf14b1375545db74b8c75dee6405156a44a2e4874  t1_code.diff
afeffd6849012ef5af3f08ca1dbfdbbac66a14d4979c4fd518f0b8b9ecaacdce  t2_tests.diff
37ec6242f6f45f0136ccab0cf9bc833baea693f9b5d0168a70c8aea2e747237b  t2_code.diff
a184a5e0eb526a87702e62385d729ddbb811cde8d104815440d4c88a01e97f69  t3_tests.diff
21b3737e7ef43c0990c7b7c156eb98cc8e63de23d480b8ffe488ccf29b359496  t3_code.diff
SUMAS
echo "P=$P"
```

   Anota el directorio que imprime (`P=...`) y antepón esa asignación a cada `git apply` de las tareas (el shell no
   la conserva entre comandos). Si algún `sha256sum -c` no da `OK`, `bloqueo.md` y PARAR.

## Tarea 1 — `api` y `backoffice` sin redes en común (topología)

Rutas: `tests/Feature/DespliegueEndurecidoTest.php`, `tests/Generador/MotorPostgresTest.php`,
`docker-compose.endurecido.yml`, `tools/aplicar-motor-db.php`, `README-despliegue.md`.

1. **Tests primero** — `git apply --check "$P/t1_tests.diff" && git apply "$P/t1_tests.diff"`. Cambia la lista de
   redes y el mapa servicio→redes esperados, y agrega tres tests (sin red común entre `api` y `backoffice`;
   `net-data-admin` interna con exactamente `backoffice`, `db` y `redis`; ninguna `net-obs-*` con dos servicios de
   aplicación). En `MotorPostgresTest`, la base PostgreSQL en `net-data-vault` y `net-data-admin`, más un test de la
   variante PostgreSQL:

```diff t1_tests
diff --git a/tests/Feature/DespliegueEndurecidoTest.php b/tests/Feature/DespliegueEndurecidoTest.php
index 0df8d97..5d3388c 100644
--- a/tests/Feature/DespliegueEndurecidoTest.php
+++ b/tests/Feature/DespliegueEndurecidoTest.php
@@ -74,13 +74,13 @@ function serviciosDeAplicacion(): array
     return hayRescate() ? [...SERVICIOS_DE_APLICACION, ValidadorComposeExtractIr::CONSUMIDOR] : SERVICIOS_DE_APLICACION;
 }
 
-it('declara las seis islas de la especificación y solo dos redes con salida', function (): void {
+it('declara las islas de red y solo dos redes con salida', function (): void {
     $redes = composeEndurecido()['networks'];
     $nombres = array_keys($redes);
     sort($nombres);
 
     $esperado = [
-        'net-api-core', 'net-data-vault', 'net-egress', 'net-observability',
+        'net-api-core', 'net-data-admin', 'net-data-vault', 'net-egress', 'net-obs-admin', 'net-obs-api',
         'net-private-admin', 'net-public-edge', 'net-workers',
         ...(hayRescate() ? [ValidadorComposeExtractIr::RED] : []),
     ];
@@ -89,7 +89,7 @@ it('declara las seis islas de la especificación y solo dos redes con salida', f
     expect($nombres)->toBe($esperado);
 
     foreach ([
-        'net-api-core', 'net-private-admin', 'net-data-vault', 'net-workers', 'net-observability',
+        'net-api-core', 'net-private-admin', 'net-data-vault', 'net-data-admin', 'net-workers', 'net-obs-api', 'net-obs-admin',
         ...(hayRescate() ? [ValidadorComposeExtractIr::RED] : []),
     ] as $interna) {
         expect($redes[$interna]['internal'] ?? false)->toBeTrue("{$interna} tiene que ser internal: true");
@@ -106,13 +106,13 @@ it('cada servicio está exactamente en las redes que le tocan', function (): voi
     $esperado = [
         'cloudflared' => ['net-public-edge'],
         'gateway' => ['net-api-core', 'net-public-edge'],
-        'api' => ['net-api-core', 'net-data-vault', 'net-observability'],
-        'backoffice' => ['net-data-vault', 'net-observability', 'net-private-admin'],
+        'api' => ['net-api-core', 'net-data-vault', 'net-obs-api'],
+        'backoffice' => ['net-data-admin', 'net-obs-admin', 'net-private-admin'],
         'cloudflared-admin' => ['net-egress', 'net-private-admin'],
         'worker' => ['net-data-vault', 'net-egress', 'net-workers'],
         'scheduler' => ['net-data-vault', 'net-workers'],
-        'db' => ['net-data-vault'],
-        'redis' => ['net-data-vault'],
+        'db' => ['net-data-admin', 'net-data-vault'],
+        'redis' => ['net-data-admin', 'net-data-vault'],
     ];
 
     if (hayRescate()) {
@@ -133,6 +133,50 @@ it('el gateway y los túneles no alcanzan la bóveda de datos', function (): voi
     }
 });
 
+it('api y backoffice no comparten ninguna red', function (): void {
+    // Con una red en común, una API comprometida llega a backoffice:8000 y le
+    // manda el X-Forwarded-For que quiera. Criterio en la isla: desde `api`,
+    // `curl http://backoffice:8000/` no resuelve el nombre.
+    $servicios = serviciosEndurecidos();
+    $comunes = array_values(array_intersect(redesDe($servicios['api']), redesDe($servicios['backoffice'])));
+
+    expect($comunes)->toBe([], 'api y backoffice comparten '.implode(', ', $comunes));
+});
+
+it('el backoffice llega a la base y a Redis solo por net-data-admin, que es interna', function (): void {
+    $servicios = serviciosEndurecidos();
+    $miembros = array_keys(array_filter($servicios, fn (array $servicio): bool => in_array('net-data-admin', redesDe($servicio), true)));
+    sort($miembros);
+
+    expect(in_array('net-data-vault', redesDe($servicios['backoffice']), true))->toBeFalse('backoffice no puede estar en net-data-vault')
+        ->and(composeEndurecido()['networks']['net-data-admin']['internal'] ?? false)->toBeTrue('net-data-admin tiene que ser internal: true')
+        ->and($miembros)->toBe(['backoffice', 'db', 'redis']);
+
+    foreach (['db', 'redis'] as $dato) {
+        expect(in_array('net-data-vault', redesDe($servicios[$dato]), true))->toBeTrue("{$dato} dejó net-data-vault: api, worker y scheduler la necesitan");
+    }
+});
+
+it('ninguna red de observabilidad la comparten dos servicios de aplicación', function (): void {
+    $servicios = serviciosEndurecidos();
+    $redes = array_keys(composeEndurecido()['networks']);
+
+    expect(in_array('net-observability', $redes, true))->toBeFalse('net-observability compartida volvió');
+
+    foreach ($redes as $red) {
+        if (! str_starts_with((string) $red, 'net-obs-')) {
+            continue;
+        }
+
+        $deAplicacion = array_values(array_filter(
+            serviciosDeAplicacion(),
+            fn (string $nombre): bool => in_array($red, redesDe($servicios[$nombre]), true),
+        ));
+
+        expect(count($deAplicacion))->toBe(1, "{$red} tiene que tener un solo servicio de aplicación y tiene: ".implode(', ', $deAplicacion));
+    }
+});
+
 it('la base y Redis no tienen salida a internet', function (): void {
     $redes = composeEndurecido()['networks'];
 
diff --git a/tests/Generador/MotorPostgresTest.php b/tests/Generador/MotorPostgresTest.php
index 7e1ea9c..7f6aee2 100644
--- a/tests/Generador/MotorPostgresTest.php
+++ b/tests/Generador/MotorPostgresTest.php
@@ -210,7 +210,7 @@ it('con postgres cambia la base del compose endurecido sin aflojar nada', functi
         ->and($db['cap_drop'])->toBe(['ALL'])
         ->and($db['security_opt'])->toBe(['no-new-privileges:true'])
         ->and($db['container_name'])->toBe('${ISLA_SLUG}-db')
-        ->and($db['networks'])->toBe(['net-data-vault'])
+        ->and($db['networks'])->toBe(['net-data-vault', 'net-data-admin'])
         ->and($db['volumes'])->toBe(['${ISLA_DATOS}/postgres:/var/lib/postgresql/data'])
         ->and($db['environment'])->toBe([
             'POSTGRES_DB' => '${DB_DATABASE:-sistema}',
@@ -259,3 +259,18 @@ it('con mariadb el compose endurecido no cambia', function () {
     expect(aplicarMotor($dir, 'mariadb')->isSuccessful())->toBeTrue()
         ->and((string) file_get_contents($dir.'/docker-compose.endurecido.yml'))->toBe($antes);
 });
+
+it('con postgres la base sigue en las dos bóvedas y api y backoffice no comparten redes', function () {
+    $dir = copiaParaElMotor();
+
+    expect(aplicarMotor($dir, 'postgres')->isSuccessful())->toBeTrue();
+
+    $compose = Yaml::parseFile($dir.'/docker-compose.endurecido.yml');
+    $servicios = $compose['services'];
+
+    expect(array_values(array_intersect($servicios['api']['networks'], $servicios['backoffice']['networks'])))->toBe([])
+        ->and($servicios['backoffice']['networks'])->not->toContain('net-data-vault')
+        ->and($servicios['db']['networks'])->toBe(['net-data-vault', 'net-data-admin'])
+        ->and($servicios['redis']['networks'])->toBe(['net-data-vault', 'net-data-admin'])
+        ->and($compose['networks']['net-data-admin']['internal'] ?? false)->toBeTrue();
+});
```

2. **Rojo** (medido: 10 fallos = 5 de `DespliegueEndurecidoTest`, 2 de `MotorPostgresTest` y 3 de
   `ComposeExtractIrGeneracionTest`, cuyos subprocesos corren los candados nuevos sobre el compose viejo):

   `bash "$S/verificar.sh" scaffold-compose-redes-aisladas-r2 1 --rojo 'o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura redes-t1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Generador/MotorPostgresTest.php tests/Generador/ComposeExtractIrGeneracionTest.php > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && test "$(grep -cE "^ *Tests: +10 failed, [0-9]+ (passed|warnings?)" "$o.l")" = 1 && grep -qF "api y backoffice no comparten ninguna red" "$o.l" && ! grep -qE "(ParseError|SQLSTATE|MissingAppKey|Fatal error|Call to undefined)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'`

   → sale 1 solo con exactamente 10 fallos y sin error de arranque; `verificar.sh --rojo` devuelve 0.

3. **Código** — `git apply --check "$P/t1_code.diff" && git apply "$P/t1_code.diff"`:

```diff t1_code
diff --git a/README-despliegue.md b/README-despliegue.md
index 250a506..b4ed4f4 100644
--- a/README-despliegue.md
+++ b/README-despliegue.md
@@ -181,13 +181,13 @@ Exige el gateway (`gateway-go/`): el proyecto tiene que haberse generado con
 |---|---|---|---|---|
 | `cloudflared` | Túnel saliente de las API (Cloudflare → gateway) | 65532 | `net-public-edge` | sí |
 | `gateway` | Gateway Go delante de `/api/v1/*` | 65532 | `net-public-edge`, `net-api-core` | sí |
-| `api` | Laravel con `HEFESTO_ROL=api`: solo `/api/v1/*` y las sondas | 82 | `net-api-core`, `net-data-vault`, `net-observability` | no |
-| `backoffice` | Laravel con `HEFESTO_ROL=backoffice`: Filament y Livewire | 82 | `net-private-admin`, `net-data-vault`, `net-observability` | no |
+| `api` | Laravel con `HEFESTO_ROL=api`: solo `/api/v1/*` y las sondas | 82 | `net-api-core`, `net-data-vault`, `net-obs-api` | no |
+| `backoffice` | Laravel con `HEFESTO_ROL=backoffice`: Filament y Livewire | 82 | `net-private-admin`, `net-data-admin`, `net-obs-admin` | no |
 | `cloudflared-admin` | Túnel saliente del backoffice, detrás de Cloudflare Access | 65532 | `net-private-admin`, `net-egress` | sí |
 | `worker` | `queue:work` (colas `default` y `cf-pages-webhooks`) | 82 | `net-workers`, `net-data-vault`, `net-egress` | sí |
 | `scheduler` | `schedule:work` | 82 | `net-workers`, `net-data-vault` | no |
-| `db` | MariaDB o PostgreSQL | 999 o 70 | `net-data-vault` | no |
-| `redis` | Redis | 999:1000 | `net-data-vault` | no |
+| `db` | MariaDB o PostgreSQL | 999 o 70 | `net-data-vault`, `net-data-admin` | no |
+| `redis` | Redis | 999:1000 | `net-data-vault`, `net-data-admin` | no |
 
 **Ningún servicio publica puertos al host.** `api`, `backoffice`, `worker` y `scheduler`
 son la misma imagen (`<slug>-app:<sha>`) y el mismo código: la mitad que sirve cada uno la
diff --git a/docker-compose.endurecido.yml b/docker-compose.endurecido.yml
index c388fe5..ed64d40 100644
--- a/docker-compose.endurecido.yml
+++ b/docker-compose.endurecido.yml
@@ -7,8 +7,10 @@
 #   docker compose --env-file "$ISLA_ENV_FILE" -f docker-compose.endurecido.yml up -d --wait --no-build
 #
 # Qué garantiza (lo vigila tests/Feature/DespliegueEndurecidoTest.php):
-#   - Las seis islas de red de la especificación más `net-egress`. NINGÚN
-#     servicio publica puertos al host: las API entran por un túnel saliente de
+#   - Las islas de red de la especificación más `net-egress`, con `api` y
+#     `backoffice` sin ninguna red en común (ni de datos ni de observabilidad):
+#     una API comprometida no alcanza el panel. NINGÚN servicio publica puertos
+#     al host: las API entran por un túnel saliente de
 #     Cloudflare (`cloudflared` → gateway) y el backoffice por otro, detrás de
 #     Cloudflare Access (`cloudflared-admin`). Solo tienen salida a internet
 #     `net-public-edge` (cloudflared y gateway) y `net-egress`
@@ -197,7 +199,7 @@ services:
     networks:
       - net-api-core
       - net-data-vault
-      - net-observability
+      - net-obs-api
     healthcheck:
       test: ["CMD-SHELL", "curl -fsS http://localhost:8000/healthz -o /dev/null || exit 1"]
       interval: 15s
@@ -216,8 +218,10 @@ services:
       HEFESTO_ROL: backoffice
     networks:
       - net-private-admin
-      - net-data-vault
-      - net-observability
+      # Su propia red hacia la base y Redis: con net-data-vault compartiría red
+      # con la API.
+      - net-data-admin
+      - net-obs-admin
     healthcheck:
       test: ["CMD-SHELL", "curl -fsS http://localhost:8000/healthz -o /dev/null || exit 1"]
       interval: 15s
@@ -297,6 +301,7 @@ services:
       - ${ISLA_DATOS}/mariadb:/var/lib/mysql
     networks:
       - net-data-vault
+      - net-data-admin
     healthcheck:
       test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
       interval: 10s
@@ -331,6 +336,7 @@ services:
       - ${ISLA_DATOS}/redis:/data
     networks:
       - net-data-vault
+      - net-data-admin
     healthcheck:
       test: ["CMD-SHELL", "REDISCLI_AUTH=\"$$(cat /run/secrets/redis_password)\" redis-cli ping | grep -q PONG"]
       interval: 10s
@@ -354,19 +360,27 @@ networks:
   net-private-admin:
     driver: bridge
     internal: true
-  # Base y Redis ↔ api, backoffice, worker y scheduler.
+  # Base y Redis ↔ api, worker y scheduler.
   net-data-vault:
     driver: bridge
     internal: true
+  # Base y Redis ↔ backoffice. Aparte de net-data-vault para que api y
+  # backoffice no compartan ninguna red.
+  net-data-admin:
+    driver: bridge
+    internal: true
   # Workers de cola y scheduler.
   net-workers:
     driver: bridge
     internal: true
-  # Contrato con la observabilidad: acá se conectan los servicios que exponen
-  # sondas y métricas (api y backoffice: /healthz, /readyz y
-  # /api/observability/metrics). Prometheus, Loki y Grafana NO se despliegan
-  # desde este archivo: se unirán a esta red.
-  net-observability:
+  # Contrato con la observabilidad: una red por servicio que expone sondas y
+  # métricas (/healthz, /readyz y /api/observability/metrics), para que api y
+  # backoffice no se vean por acá. El colector (Prometheus, Loki, Grafana) NO
+  # se despliega desde este archivo: se une a las dos.
+  net-obs-api:
+    driver: bridge
+    internal: true
+  net-obs-admin:
     driver: bridge
     internal: true
   # Fuera de la especificación, y a propósito: una red `internal: true` no
diff --git a/tools/aplicar-motor-db.php b/tools/aplicar-motor-db.php
index 2e5dd0a..8603acd 100644
--- a/tools/aplicar-motor-db.php
+++ b/tools/aplicar-motor-db.php
@@ -237,6 +237,7 @@ YAML);
       - ${ISLA_DATOS}/postgres:/var/lib/postgresql/data
     networks:
       - net-data-vault
+      - net-data-admin
     healthcheck:
       test: ["CMD-SHELL", "pg_isready -U \"$${POSTGRES_USER}\" -d \"$${POSTGRES_DB}\""]
       interval: 10s
```

4. **Verde**:

   `bash "$S/verificar.sh" scaffold-compose-redes-aisladas-r2 1 'o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura redes-t1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Generador/MotorPostgresTest.php tests/Generador/ComposeExtractIrGeneracionTest.php > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -eq 0 && grep -qE "^ *Tests: +[0-9]+ (passed|warnings?)" "$o.l" && ! grep -qE "^ *Tests: .*failed" "$o.l"'`

   `bash "$S/verificar.sh" scaffold-compose-redes-aisladas-r2 1 'env -u APP_KEY ~/bin/carga-segura redes-stan-1 -- ./vendor/bin/phpstan analyse --memory-limit=2G'`

5. **Commit**: `git -c core.fsmonitor=false commit -m "Aísla api y backoffice en el compose endurecido: el panel llega a la base por net-data-admin y cada servicio tiene su red de observabilidad" --only -- tests/Feature/DespliegueEndurecidoTest.php tests/Generador/MotorPostgresTest.php docker-compose.endurecido.yml tools/aplicar-motor-db.php README-despliegue.md`

## Tarea 2 — subredes fijas y `TRUSTED_PROXIES` por servicio

Rutas: `tests/Feature/DespliegueEndurecidoTest.php`, `tests/Generador/MotorPostgresTest.php`,
`tests/Feature/ProxiesDeConfianzaTest.php`, `docker-compose.endurecido.yml`.

1. **Tests primero** — `git apply --check "$P/t2_tests.diff" && git apply "$P/t2_tests.diff"`. Cinco tests nuevos en
   `DespliegueEndurecidoTest` (una `/28` distinta y alineada por red bajo `${ISLA_REDES_PREFIJO:-172.30.77}`; un solo
   valor por omisión, RFC1918 y fuera de `10.210.`; `backoffice` = subred de `net-private-admin` y `api` = subred de
   `net-api-core`, sin `TRUSTED_PROXIES` ni `ISLA_SUBRED`; el ancla común sin `TRUSTED_PROXIES` y los procesos sin
   HTTP sin lista; con el prefijo por omisión, `ProxiesDeConfianza::comprobar()` en producción acepta las dos listas),
   uno en `MotorPostgresTest` (la variante PostgreSQL conserva subredes y listas) y uno en `ProxiesDeConfianzaTest` (el
   backoffice cree el `X-Forwarded-For` solo desde `net-private-admin`; **ya pasa** hoy porque prueba la lista, no el
   compose: es la regresión del comportamiento y no cuenta en el rojo):

```diff t2_tests
diff --git a/tests/Feature/DespliegueEndurecidoTest.php b/tests/Feature/DespliegueEndurecidoTest.php
index 5d3388c..1bff5c0 100644
--- a/tests/Feature/DespliegueEndurecidoTest.php
+++ b/tests/Feature/DespliegueEndurecidoTest.php
@@ -2,6 +2,7 @@
 
 declare(strict_types=1);
 
+use App\Support\Seguridad\ProxiesDeConfianza;
 use Herramientas\ComposeExtractIr\ValidadorComposeExtractIr;
 use Symfony\Component\Yaml\Yaml;
 
@@ -61,6 +62,25 @@ function entornoDe(array $servicio): array
 
 const SERVICIOS_DE_APLICACION = ['api', 'backoffice', 'worker', 'scheduler'];
 
+/** Cómo se escribe el prefijo de las subredes fijas en el compose (sin interpolar). */
+const PREFIJO_DE_REDES = '${ISLA_REDES_PREFIJO:-172.30.77}';
+
+/** La subred fija (ipam) de una red tal como la declara el compose, o null si no fija una sola. */
+function subredDe(string $red): ?string
+{
+    $config = composeEndurecido()['networks'][$red]['ipam']['config'] ?? [];
+
+    return is_array($config) && count($config) === 1 && is_string($config[0]['subnet'] ?? null) ? $config[0]['subnet'] : null;
+}
+
+/** @return list<string> Los valores por omisión de ISLA_REDES_PREFIJO escritos en el compose. */
+function prefijosPorOmision(): array
+{
+    preg_match_all('/\$\{ISLA_REDES_PREFIJO:-([^}]*)\}/', (string) file_get_contents(rutaDelComposeEndurecido()), $coincidencias);
+
+    return array_values(array_unique($coincidencias[1]));
+}
+
 function hayRescate(): bool
 {
     return array_key_exists(ValidadorComposeExtractIr::CONSUMIDOR, serviciosEndurecidos())
@@ -446,3 +466,84 @@ it('solo worker-rescate consume las colas del rescate', function (): void {
         expect(preg_match('/\brescate-(pago|gratis)\b/', $texto))->toBe(0, "{$nombre} consume una cola del rescate");
     }
 });
+
+it('cada red propia fija una /28 distinta bajo ISLA_REDES_PREFIJO', function (): void {
+    $vistas = [];
+
+    foreach (array_keys(composeEndurecido()['networks']) as $red) {
+        // rescate-ir la reparte el dockerd de la isla: su forma la fija el
+        // candado de extract-ir (ValidadorComposeExtractIr) y el de infra-contabo.
+        if ($red === ValidadorComposeExtractIr::RED) {
+            continue;
+        }
+
+        $subred = subredDe((string) $red);
+        expect($subred)->not->toBeNull("{$red} no fija su subred con ipam");
+        expect(preg_match('/^'.preg_quote(PREFIJO_DE_REDES, '/').'\.(\d{1,3})\/28$/', (string) $subred, $partes))
+            ->toBe(1, "{$red}: «{$subred}» no es ".PREFIJO_DE_REDES.'.N/28');
+        expect((int) $partes[1] % 16)->toBe(0, "{$red}: .{$partes[1]} no está alineado a /28")
+            ->and((int) $partes[1])->toBeLessThanOrEqual(240)
+            ->and(in_array($subred, $vistas, true))->toBeFalse("{$red} repite la subred {$subred}");
+
+        $vistas[] = $subred;
+    }
+});
+
+it('el prefijo de las redes tiene un solo valor por omisión, privado y fuera de ISLA_SUBRED', function (): void {
+    $texto = (string) file_get_contents(rutaDelComposeEndurecido());
+
+    // Siempre la misma forma: con otro valor por omisión en un solo lugar, el
+    // TRUSTED_PROXIES y la subred de su red dejarían de coincidir.
+    expect(substr_count($texto, '${ISLA_REDES_PREFIJO'))->toBe(substr_count($texto, PREFIJO_DE_REDES))
+        ->and(prefijosPorOmision())->toBe(['172.30.77']);
+
+    $red = prefijosPorOmision()[0].'.0';
+
+    // infra-contabo (roles/islas): ISLA_SUBRED = 10.210.N.0/24 y el
+    // default-address-pools del dockerd de la isla sale de 10.210.N.0/25. Una
+    // subred fija dentro de ese pool choca con las que reparte el dockerd.
+    expect(filter_var($red, FILTER_VALIDATE_IP, FILTER_FLAG_IPV4))->toBe($red)
+        ->and(filter_var($red, FILTER_VALIDATE_IP, FILTER_FLAG_IPV4 | FILTER_FLAG_NO_PRIV_RANGE))->toBeFalse('el prefijo tiene que ser RFC1918')
+        ->and(str_starts_with($red, '10.210.'))->toBeFalse('el prefijo cae en ISLA_SUBRED');
+});
+
+it('el backoffice confía solo en net-private-admin y la API solo en net-api-core', function (): void {
+    $servicios = serviciosEndurecidos();
+    $backoffice = entornoDe($servicios['backoffice'])['TRUSTED_PROXIES'] ?? '';
+    $api = entornoDe($servicios['api'])['TRUSTED_PROXIES'] ?? '';
+
+    expect($backoffice)->toBe(subredDe('net-private-admin'))
+        ->and($api)->toBe(subredDe('net-api-core'))
+        ->and($backoffice)->not->toBe($api);
+
+    // Ni la variable global ni la subred de la isla: con ISLA_SUBRED cualquier
+    // contenedor de la isla (la API incluida) le dictaba el origen al panel.
+    foreach (['api' => $api, 'backoffice' => $backoffice] as $nombre => $valor) {
+        expect(str_contains($valor, 'TRUSTED_PROXIES'))->toBeFalse("{$nombre} sigue leyendo el TRUSTED_PROXIES global")
+            ->and(str_contains($valor, 'ISLA_SUBRED'))->toBeFalse("{$nombre} confía en toda la isla")
+            ->and(str_contains($valor, ','))->toBeFalse("{$nombre} confía en más de una subred");
+    }
+});
+
+it('TRUSTED_PROXIES no es global: el ancla común no lo trae y los procesos sin HTTP no confían en nadie', function (): void {
+    expect(array_key_exists('TRUSTED_PROXIES', composeEndurecido()['x-laravel-entorno']))->toBeFalse()
+        ->and(str_contains((string) file_get_contents(rutaDelComposeEndurecido()), '${TRUSTED_PROXIES'))->toBeFalse();
+
+    foreach (array_diff(serviciosDeAplicacion(), ['api', 'backoffice']) as $nombre) {
+        expect(array_key_exists('TRUSTED_PROXIES', entornoDe(serviciosEndurecidos()[$nombre])))
+            ->toBeFalse("{$nombre} no sirve HTTP y trae TRUSTED_PROXIES");
+    }
+});
+
+it('con el prefijo por omisión, el arranque de producción acepta el TRUSTED_PROXIES de api y backoffice', function (): void {
+    $this->app->detectEnvironment(fn (): string => 'production');
+    $prefijo = prefijosPorOmision()[0] ?? 'sin-prefijo';
+
+    foreach (['api', 'backoffice'] as $nombre) {
+        $valor = str_replace(PREFIJO_DE_REDES, $prefijo, entornoDe(serviciosEndurecidos()[$nombre])['TRUSTED_PROXIES'] ?? '');
+        config(['proxies.confiables' => ProxiesDeConfianza::desde($valor)]);
+
+        expect(config('proxies.confiables'))->toHaveCount(1)
+            ->and(fn () => ProxiesDeConfianza::comprobar())->not->toThrow(RuntimeException::class);
+    }
+});
diff --git a/tests/Feature/ProxiesDeConfianzaTest.php b/tests/Feature/ProxiesDeConfianzaTest.php
index 8894cdd..2f0f0f6 100644
--- a/tests/Feature/ProxiesDeConfianzaTest.php
+++ b/tests/Feature/ProxiesDeConfianzaTest.php
@@ -110,3 +110,20 @@ it('la comprobación y el cierre de caídas están enganchados al arranque', fun
     expect($proveedor)->toContain('ProxiesDeConfianza::comprobar();')
         ->and($proveedor)->toContain("ProxiesDeConfianza::cerrarCaidas(config('proxies.confiables'));");
 });
+
+it('el backoffice del compose endurecido cree el X-Forwarded-For solo si llega desde net-private-admin', function () {
+    // TRUSTED_PROXIES del backoffice = la /28 fija de net-private-admin
+    // (docker-compose.endurecido.yml, prefijo por omisión 172.30.77).
+    confiarEn(['172.30.77.32/28']);
+    Route::get('/__origen-del-panel', fn (): string => (string) request()->ip());
+
+    $desdeElTunel = $this->withServerVariables(['REMOTE_ADDR' => '172.30.77.34'])
+        ->withHeaders(['X-Forwarded-For' => '203.0.113.7'])
+        ->get('/__origen-del-panel');
+    $desdeOtraRed = $this->withServerVariables(['REMOTE_ADDR' => '172.30.77.50'])
+        ->withHeaders(['X-Forwarded-For' => '10.77.0.9'])
+        ->get('/__origen-del-panel');
+
+    expect($desdeElTunel->getContent())->toBe('203.0.113.7')
+        ->and($desdeOtraRed->getContent())->toBe('172.30.77.50');
+});
diff --git a/tests/Generador/MotorPostgresTest.php b/tests/Generador/MotorPostgresTest.php
index 7f6aee2..6f8cf74 100644
--- a/tests/Generador/MotorPostgresTest.php
+++ b/tests/Generador/MotorPostgresTest.php
@@ -274,3 +274,18 @@ it('con postgres la base sigue en las dos bóvedas y api y backoffice no compart
         ->and($servicios['redis']['networks'])->toBe(['net-data-vault', 'net-data-admin'])
         ->and($compose['networks']['net-data-admin']['internal'] ?? false)->toBeTrue();
 });
+
+it('con postgres las subredes fijas y el TRUSTED_PROXIES de api y backoffice no cambian', function () {
+    $dir = copiaParaElMotor();
+
+    expect(aplicarMotor($dir, 'postgres')->isSuccessful())->toBeTrue();
+
+    $compose = Yaml::parseFile($dir.'/docker-compose.endurecido.yml');
+    $subred = fn (string $red): ?string => $compose['networks'][$red]['ipam']['config'][0]['subnet'] ?? null;
+
+    expect($compose['services']['backoffice']['environment']['TRUSTED_PROXIES'] ?? null)->toBe($subred('net-private-admin'))
+        ->and($compose['services']['api']['environment']['TRUSTED_PROXIES'] ?? null)->toBe($subred('net-api-core'))
+        ->and($subred('net-private-admin'))->toBe('${ISLA_REDES_PREFIJO:-172.30.77}.32/28')
+        ->and($subred('net-data-admin'))->toBe('${ISLA_REDES_PREFIJO:-172.30.77}.64/28')
+        ->and(array_key_exists('TRUSTED_PROXIES', $compose['services']['worker']['environment']))->toBeFalse();
+});
```

2. **Rojo** (medido: 9 fallos = 5 de `DespliegueEndurecidoTest`, 1 de `MotorPostgresTest` y 3 de
   `ComposeExtractIrGeneracionTest`; el de `ProxiesDeConfianzaTest` pasa):

   `bash "$S/verificar.sh" scaffold-compose-redes-aisladas-r2 2 --rojo 'o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura redes-t2 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Generador/MotorPostgresTest.php tests/Generador/ComposeExtractIrGeneracionTest.php tests/Feature/ProxiesDeConfianzaTest.php > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && test "$(grep -cE "^ *Tests: +9 failed, [0-9]+ (passed|warnings?)" "$o.l")" = 1 && grep -qF "el backoffice confía solo en net-private-admin" "$o.l" && ! grep -qE "(ParseError|SQLSTATE|MissingAppKey|Fatal error|Call to undefined)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'`

3. **Código** — `git apply --check "$P/t2_code.diff" && git apply "$P/t2_code.diff"`:

```diff t2_code
diff --git a/docker-compose.endurecido.yml b/docker-compose.endurecido.yml
index ed64d40..5b8d8e4 100644
--- a/docker-compose.endurecido.yml
+++ b/docker-compose.endurecido.yml
@@ -26,7 +26,7 @@
 #   - Secretos SOLO como archivos montados en /run/secrets (0400 en el host);
 #     ninguna clave viaja como variable de entorno ni hay `env_file`.
 #
-# El `--env-file` solo interpola ESTE archivo (ISLA_SLUG, ISLA_DATOS, ISLA_SECRETOS, APP_URL, TRUSTED_PROXIES, AWS_*…): no entra
+# El `--env-file` solo interpola ESTE archivo (ISLA_SLUG, ISLA_DATOS, ISLA_SECRETOS, APP_URL, ISLA_REDES_PREFIJO, AWS_*…): no entra
 # a ningún contenedor. Lo que exige del host está en README-despliegue.md,
 # «Despliegue endurecido».
 # ──────────────────────────────────────────────────────────────────────────────
@@ -78,7 +78,9 @@ x-laravel-entorno: &laravel-entorno
   APP_ENV: production
   APP_DEBUG: "false"
   APP_URL: ${APP_URL:?APP_URL sin definir}
-  TRUSTED_PROXIES: ${TRUSTED_PROXIES:?TRUSTED_PROXIES sin definir}
+  # Sin TRUSTED_PROXIES acá: cada servicio HTTP confía solo en la subred fija
+  # de quien le habla (api y backoffice, abajo). Worker y scheduler no sirven
+  # HTTP y no confían en nadie (config/proxies.php, falla cerrado).
   # Secretos: SOLO la ruta. App\Support\Despliegue\SecretosDeArchivo los carga.
   APP_KEY_FILE: /run/secrets/app_key
   DB_PASSWORD_FILE: /run/secrets/db_password
@@ -196,6 +198,8 @@ services:
     environment:
       <<: *laravel-entorno
       HEFESTO_ROL: api
+      # Solo el gateway le declara el origen, y le habla por net-api-core.
+      TRUSTED_PROXIES: ${ISLA_REDES_PREFIJO:-172.30.77}.16/28
     networks:
       - net-api-core
       - net-data-vault
@@ -216,6 +220,9 @@ services:
     environment:
       <<: *laravel-entorno
       HEFESTO_ROL: backoffice
+      # Solo cloudflared-admin le declara el origen, y le habla por
+      # net-private-admin. Nunca ISLA_SUBRED: incluiría a la API.
+      TRUSTED_PROXIES: ${ISLA_REDES_PREFIJO:-172.30.77}.32/28
     networks:
       - net-private-admin
       # Su propia red hacia la base y Redis: con net-data-vault compartiría red
@@ -348,31 +355,56 @@ services:
     pids_limit: 128
   # RESCATE-IR-SERVICIOS (tools/aplicar-rescate-compose.php lo completa solo con el opcional rescate)
 
+# Subredes FIJAS, una /28 por red, todas bajo ISLA_REDES_PREFIJO (por omisión
+# 172.30.77, fuera de ISLA_SUBRED). Fijas porque el TRUSTED_PROXIES de api y
+# backoffice tiene que ser exactamente la subred de su proxy; todas, porque una
+# subred fija dentro del pool del dockerd de la isla (10.210.N.0/25 en /28,
+# solo ocho redes) choca con las que reparte y porque este archivo ya pasa de
+# ocho redes. La red del opcional rescate no se fija: la reparte el pool (su
+# forma la vigila su propio candado, ValidadorComposeExtractIr).
 networks:
   # Borde público: túnel saliente de las API y gateway. Sin puertos publicados.
   net-public-edge:
     driver: bridge
+    ipam:
+      config:
+        - subnet: ${ISLA_REDES_PREFIJO:-172.30.77}.0/28
   # Gateway ↔ API Laravel.
   net-api-core:
     driver: bridge
     internal: true
+    ipam:
+      config:
+        - subnet: ${ISLA_REDES_PREFIJO:-172.30.77}.16/28
   # Backoffice ↔ cloudflared-admin (Cloudflare Access).
   net-private-admin:
     driver: bridge
     internal: true
+    ipam:
+      config:
+        - subnet: ${ISLA_REDES_PREFIJO:-172.30.77}.32/28
   # Base y Redis ↔ api, worker y scheduler.
   net-data-vault:
     driver: bridge
     internal: true
+    ipam:
+      config:
+        - subnet: ${ISLA_REDES_PREFIJO:-172.30.77}.48/28
   # Base y Redis ↔ backoffice. Aparte de net-data-vault para que api y
   # backoffice no compartan ninguna red.
   net-data-admin:
     driver: bridge
     internal: true
+    ipam:
+      config:
+        - subnet: ${ISLA_REDES_PREFIJO:-172.30.77}.64/28
   # Workers de cola y scheduler.
   net-workers:
     driver: bridge
     internal: true
+    ipam:
+      config:
+        - subnet: ${ISLA_REDES_PREFIJO:-172.30.77}.80/28
   # Contrato con la observabilidad: una red por servicio que expone sondas y
   # métricas (/healthz, /readyz y /api/observability/metrics), para que api y
   # backoffice no se vean por acá. El colector (Prometheus, Loki, Grafana) NO
@@ -380,9 +412,15 @@ networks:
   net-obs-api:
     driver: bridge
     internal: true
+    ipam:
+      config:
+        - subnet: ${ISLA_REDES_PREFIJO:-172.30.77}.96/28
   net-obs-admin:
     driver: bridge
     internal: true
+    ipam:
+      config:
+        - subnet: ${ISLA_REDES_PREFIJO:-172.30.77}.112/28
   # Fuera de la especificación, y a propósito: una red `internal: true` no
   # tiene salida, y cloudflared-admin (túnel saliente) y el worker (Deploy Hook
   # de Cloudflare Pages, correo) la necesitan. Solo ellos dos se conectan acá.
@@ -390,6 +428,9 @@ networks:
   # necesario» es trabajo del cortafuegos del host (README-despliegue.md).
   net-egress:
     driver: bridge
+    ipam:
+      config:
+        - subnet: ${ISLA_REDES_PREFIJO:-172.30.77}.128/28
   # RESCATE-IR-RED (tools/aplicar-rescate-compose.php lo completa solo con el opcional rescate)
 
 secrets:
```

4. **Verde**:

   `bash "$S/verificar.sh" scaffold-compose-redes-aisladas-r2 2 'o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura redes-t2 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Generador/MotorPostgresTest.php tests/Generador/ComposeExtractIrGeneracionTest.php tests/Feature/ProxiesDeConfianzaTest.php > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -eq 0 && grep -qE "^ *Tests: +[0-9]+ (passed|warnings?)" "$o.l" && ! grep -qE "^ *Tests: .*failed" "$o.l"'`

   `bash "$S/verificar.sh" scaffold-compose-redes-aisladas-r2 2 'env -u APP_KEY ~/bin/carga-segura redes-stan-2 -- ./vendor/bin/phpstan analyse --memory-limit=2G'`

5. **Commit**: `git -c core.fsmonitor=false commit -m "Fija las subredes del compose endurecido bajo ISLA_REDES_PREFIJO y da a api y backoffice su propio TRUSTED_PROXIES, para que el panel no crea el X-Forwarded-For de la API" --only -- tests/Feature/DespliegueEndurecidoTest.php tests/Generador/MotorPostgresTest.php tests/Feature/ProxiesDeConfianzaTest.php docker-compose.endurecido.yml`

## Tarea 3 — README y CHANGELOG

Rutas: `tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php`, `README-despliegue.md`, `CHANGELOG.md`.

1. **Test primero** — `git apply --check "$P/t3_tests.diff" && git apply "$P/t3_tests.diff"` (la tabla del README
   trae cada red fija con su sufijo; menciona `ISLA_REDES_PREFIJO`, `172.30.77`, el colector en `net-obs-api` y
   `net-obs-admin`, `X-Forwarded-For` y la comprobación `http://backoffice:8000/`; dice que S3 tiene que ser
   «alcanzable desde `net-data-vault` y `net-data-admin`»; ya no dice «se ven entre sí», «Siete redes por isla» ni
   «séptima red»):

```diff t3_tests
diff --git a/tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php b/tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php
index 56c6967..990a7fc 100644
--- a/tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php
+++ b/tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php
@@ -91,3 +91,30 @@ it('el README documenta el bloque opcional del rescate', function (): void {
         expect(str_contains($seccion, $termino))->toBeTrue("el README no menciona {$termino}");
     }
 });
+
+it('el README documenta las subredes fijas, el TRUSTED_PROXIES de cada servicio HTTP y el colector', function (): void {
+    $seccion = seccionDelDespliegueEndurecido();
+    $compose = Yaml::parseFile(composeDeLaDocumentacion());
+
+    // Cada red con subred fija aparece en la tabla con su sufijo («| `net-x` | `.N/28` |»).
+    foreach ($compose['networks'] as $red => $definicion) {
+        $subred = $definicion['ipam']['config'][0]['subnet'] ?? null;
+        if (! is_string($subred)) {
+            continue;
+        }
+
+        $sufijo = (string) preg_replace('/^\$\{ISLA_REDES_PREFIJO:-[^}]*\}/', '', $subred);
+        expect(preg_match('/^\|\s*`'.preg_quote((string) $red, '/').'`\s*\|\s*`'.preg_quote($sufijo, '/').'`/m', $seccion))
+            ->toBe(1, "el README no documenta la subred {$sufijo} de {$red}");
+    }
+
+    foreach (['`ISLA_REDES_PREFIJO`', '`172.30.77`', 'colector', '`net-obs-api` y `net-obs-admin`', 'X-Forwarded-For', 'http://backoffice:8000/'] as $termino) {
+        expect(str_contains($seccion, $termino))->toBeTrue("la sección no menciona {$termino}");
+    }
+
+    expect(str_contains($seccion, 'se ven entre sí'))->toBeFalse('la sección todavía dice que api y backoffice se ven entre sí')
+        ->and(str_contains($seccion, 'Siete redes por isla'))->toBeFalse('la sección todavía pide siete redes del pool de la isla')
+        ->and(str_contains($seccion, 'séptima red'))->toBeFalse('la sección todavía cuenta siete redes')
+        // El backoffice también usa el disco s3: sin punto de acceso en net-data-admin se queda sin archivos.
+        ->and(str_contains($seccion, 'alcanzable desde `net-data-vault` y `net-data-admin`'))->toBeTrue('el README no dice que S3 tiene que alcanzarse desde las dos redes de datos');
+});
```

2. **Rojo** (medido: 4 fallos = 1 de `DocumentacionDelDespliegueEndurecidoTest` y 3 de
   `ComposeExtractIrGeneracionTest`):

   `bash "$S/verificar.sh" scaffold-compose-redes-aisladas-r2 3 --rojo 'o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura redes-t3 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Generador/ComposeExtractIrGeneracionTest.php > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && test "$(grep -cE "^ *Tests: +4 failed, [0-9]+ (passed|warnings?)" "$o.l")" = 1 && grep -qF "el README documenta las subredes fijas" "$o.l" && ! grep -qE "(ParseError|SQLSTATE|MissingAppKey|Fatal error|Call to undefined)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'`

3. **Documentación** — `git apply --check "$P/t3_code.diff" && git apply "$P/t3_code.diff"`:

```diff t3_code
diff --git a/CHANGELOG.md b/CHANGELOG.md
index d766adf..244fbba 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -5,6 +5,21 @@ sistema (`.scaffold-meta.json`) y decidir si conviene traerse algo a un sistema
 
 ## Sin publicar
 
+### Seguridad: la API ya no alcanza el backoffice en el compose endurecido
+
+- `docker-compose.endurecido.yml` ponía `api` y `backoffice` en dos redes comunes (`net-data-vault` y
+  `net-observability`), y `TRUSTED_PROXIES` (= `ISLA_SUBRED`) era el mismo para los dos: una API comprometida llegaba a
+  `backoffice:8000` y le dictaba el origen con `X-Forwarded-For`.
+- Ahora no comparten ninguna red: el backoffice llega a la base y a Redis por la red nueva `net-data-admin` (interna;
+  `db` y `redis` están en las dos), y `net-observability` se reemplaza por `net-obs-api` y `net-obs-admin` (el colector
+  se une a las dos). `tools/aplicar-motor-db.php` deja la base PostgreSQL en las mismas dos redes.
+- Cada red fija su `/28` bajo `ISLA_REDES_PREFIJO` (opcional, por omisión `172.30.77`, fuera de `ISLA_SUBRED` y del pool
+  del dockerd de la isla, que da solo ocho redes). `api` confía solo en `net-api-core` y `backoffice` solo en
+  `net-private-admin`; `worker` y `scheduler` no confían en nadie. El compose endurecido ya no lee `TRUSTED_PROXIES` del
+  `.env` de la isla. `docker-compose.prod.yml` no cambia: tiene un solo servicio HTTP.
+- Sistemas ya generados: traer el compose, la herramienta del motor y el README; quien despliega comprueba desde `api`
+  que `curl http://backoffice:8000/` imprime `000`.
+
 ### Corregido: la auditoría se leía entera para filtrarla y para ordenarla por fecha
 
 - `activity_log` es la tabla que más crece del sistema y sólo tenía índice por `log_name` (y los de los morphs). El
diff --git a/README-despliegue.md b/README-despliegue.md
index b4ed4f4..397dea5 100644
--- a/README-despliegue.md
+++ b/README-despliegue.md
@@ -201,6 +201,47 @@ caché y las colas van a Redis, los archivos al disco `s3` (`AWS_ENDPOINT`, `AWS
 los logs salen en JSON por stderr. Destruir un contenedor no pierde nada. Lo único en
 disco son los datos de `db` y `redis`, bajo `${ISLA_DATOS}`.
 
+### Redes con subred fija y proxies de confianza
+
+`api` y `backoffice` no comparten **ninguna** red: la API llega a la base y a Redis por
+`net-data-vault` y el backoffice por `net-data-admin` (las dos internas; `db` y `redis` están
+en ambas), y cada uno tiene su propia red de observabilidad. Cada red fija su subred `/28`
+bajo `ISLA_REDES_PREFIJO` (variable opcional del `.env` de la isla; por omisión `172.30.77`,
+fuera de `ISLA_SUBRED`):
+
+| Red | Subred | Miembros | Quién confía en ella (`TRUSTED_PROXIES`) |
+|---|---|---|---|
+| `net-public-edge` | `.0/28` | `cloudflared`, `gateway` | — |
+| `net-api-core` | `.16/28` | `gateway`, `api` | `api` (su único proxy es el gateway) |
+| `net-private-admin` | `.32/28` | `cloudflared-admin`, `backoffice` | `backoffice` (su único proxy es `cloudflared-admin`) |
+| `net-data-vault` | `.48/28` | `api`, `worker`, `scheduler`, `db`, `redis` | — |
+| `net-data-admin` | `.64/28` | `backoffice`, `db`, `redis` | — |
+| `net-workers` | `.80/28` | `worker`, `scheduler` | — |
+| `net-obs-api` | `.96/28` | `api` y el colector | — |
+| `net-obs-admin` | `.112/28` | `backoffice` y el colector | — |
+| `net-egress` | `.128/28` | `cloudflared-admin`, `worker` | — |
+
+- **`TRUSTED_PROXIES` ya no es global.** `api` confía solo en `net-api-core` y `backoffice`
+  solo en `net-private-admin`; los dos valores salen del mismo `ISLA_REDES_PREFIJO` que las
+  subredes, así que no pueden desalinearse. `worker` y `scheduler` no sirven HTTP y no
+  confían en nadie. El `.env` de la isla ya no necesita `TRUSTED_PROXIES` para este archivo:
+  con la subred de la isla, cualquier contenedor (la API incluida) le dictaba al panel el
+  origen de una petición con `X-Forwarded-For`.
+- **Por qué fijas, y todas.** El `TRUSTED_PROXIES` de cada servicio tiene que ser
+  exactamente la subred de su proxy, y una subred que reparte el dockerd no se conoce al
+  escribir el compose. El pool del dockerd de la isla (`default-address-pools`,
+  `10.210.N.0/25` en `/28`) da solo ocho redes y este archivo usa nueve; una subred fija
+  dentro de ese pool, además, choca con las que reparte. Por eso el prefijo por omisión cae
+  fuera de `ISLA_SUBRED`. La isla tiene su propio dockerd rootless, así que todas las islas
+  pueden usar el mismo prefijo; en un dockerd compartido (desarrollo) dos proyectos
+  necesitan prefijos distintos.
+- **El colector** (Prometheus, Loki, Grafana; no se despliega desde este archivo) se une a
+  `net-obs-api` y `net-obs-admin`, las dos internas. Es el único que ve a los dos servicios:
+  hay que tratarlo como parte del perímetro del panel.
+- **Comprobación en la isla** (fuera del CI, la hace quien despliega): desde `api`,
+  `curl -sS -o /dev/null -w '%{http_code}' -H 'X-Forwarded-For: <ip de la VPN>' http://backoffice:8000/`
+  tiene que imprimir `000` (el nombre no resuelve).
+
 ### Opcional rescate: `worker-rescate` y `extract-ir` en la red `rescate-ir`
 
 Este bloque solo existe con el opcional `rescate`. `worker-rescate` (la misma imagen,
@@ -226,8 +267,10 @@ Las variables son `RESCATE_EXTRACT_IR_URL`, `RESCATE_EXTRACT_IR_TOKEN_FILE`,
 1. **Demonio rootless** (ya es así: una isla por sistema, sin `/var/run/docker.sock`).
    Los topes `cpus`, `mem_limit` y `pids_limit` necesitan cgroup v2 con delegación al
    usuario de la isla; sin eso el demonio rootless los ignora.
-2. **Siete redes por isla** en vez de una: el `default-address-pools` del dockerd de la
-   isla tiene que alcanzar para siete subredes dentro de `ISLA_SUBRED`.
+2. **Subredes fijas fuera de `ISLA_SUBRED`**: las nueve redes del archivo usan
+   `ISLA_REDES_PREFIJO` (por omisión `172.30.77`) y no consumen el `default-address-pools`
+   del dockerd de la isla; solo `rescate-ir` (opcional) sale de ese pool. El prefijo no
+   puede solapar `ISLA_SUBRED` ni una red a la que el `worker` tenga que llegar.
 3. **Recursos**: la suma de los nueve servicios es 4,5 CPU y unos 4 GB; el tope `recursos`
    de la isla tiene que cubrirla.
 4. **Secretos como archivos**, uno por secreto y por consumidor, en `${ISLA_SECRETOS}`
@@ -255,8 +298,9 @@ Las variables son `RESCATE_EXTRACT_IR_URL`, `RESCATE_EXTRACT_IR_TOKEN_FILE`,
    `${ISLA_DATOS}/storage`.
 6. **El `.env` de la isla** (`$ISLA_ENV_FILE`) solo interpola el compose; no entra a
    ningún contenedor. Trae `ISLA_SLUG`, `ISLA_DATOS`, `ISLA_SECRETOS`, `APP_URL`,
-   `TRUSTED_PROXIES`, `AWS_ENDPOINT`, `AWS_BUCKET` y `COMPOSER_GH_TOKEN` (solo para el
-   build). Ya no trae `DB_PASSWORD`, `DB_ROOT_PASSWORD`, `REDIS_PASSWORD` ni `APP_KEY`.
+   `AWS_ENDPOINT`, `AWS_BUCKET`, `COMPOSER_GH_TOKEN` (solo para el build) y, opcional,
+   `ISLA_REDES_PREFIJO`. Ya no trae `DB_PASSWORD`, `DB_ROOT_PASSWORD`, `REDIS_PASSWORD`,
+   `APP_KEY` ni `TRUSTED_PROXIES` (este archivo no la lee: ver «Redes con subred fija»).
    Una variable nueva no secreta se agrega al bloque `x-laravel-entorno`; un secreto
    nuevo, como archivo más su `X_FILE: /run/secrets/x`
    (`App\Support\Despliegue\SecretosDeArchivo`).
@@ -290,22 +334,28 @@ primera línea (un `*_FILE` ilegible, o `ArranqueDeProduccion`).
 
 - **`net-egress` no está en la especificación.** Una red `internal: true` no tiene salida,
   y `cloudflared-admin` y el `worker` (Deploy Hook de Cloudflare Pages, correo en cola) la
-  necesitan. Es una séptima red, sin puertos, con esos dos miembros y nadie más.
+  necesitan. Es una red más, sin puertos, con esos dos miembros y nadie más.
 - **El bloque opcional de rescate tiene tres diferencias deliberadas.** `rescate-ir` no
   lleva el prefijo `net-*`, `worker-rescate` monta una carpeta y `extract-ir` no recibe
   secretos de compose; las tres cosas son a propósito, por nombre exacto y vigiladas por
   el validador.
-- **`api` y `backoffice` no tienen salida a internet.** El almacenamiento de objetos
-  (`AWS_ENDPOINT`) tiene que ser alcanzable desde `net-data-vault`; si es un servicio
-  externo hace falta un punto de acceso dentro de esa red, que este compose no despliega.
+- **`api` y `backoffice` no tienen salida a internet.** Los dos usan el disco `s3`
+  (`FILESYSTEM_DISK` y `AWS_ENDPOINT` vienen de `x-laravel-entorno`), así que el
+  almacenamiento de objetos tiene que ser alcanzable desde `net-data-vault` y `net-data-admin`;
+  si es un servicio externo hace falta un punto de acceso en las dos redes (o uno por red),
+  que este compose no despliega. Un punto de acceso único en ambas redes es un recurso
+  compartido entre los dos planos, como `db`, `redis` y el colector.
   Lo mismo vale para cualquier llamada HTTP saliente hecha en línea desde el panel: va por
   cola (el `worker` sí sale) o no funciona.
-- **`api` y `backoffice` se ven entre sí** porque comparten `net-data-vault` y
-  `net-observability` (comprobado: desde `api`, `backoffice:8000` responde). Las redes de
-  la especificación separan el borde de los datos, no un backend de otro. Lo que impide
-  que una API comprometida use el panel es Cloudflare Access más la sesión con segundo
-  factor, no la red. Separarlos del todo exige una bóveda por consumidor o reglas en el
-  host.
+- **`api` y `backoffice` están separados en la red, no en los datos.** No comparten ninguna
+  red (`net-data-admin` y una red de observabilidad por servicio), pero los dos usan la
+  misma base y el mismo Redis con las mismas credenciales (`app/db_password`,
+  `app/redis_password`): una API comprometida no llega al panel por HTTP, pero sí puede
+  escribir lo que el panel lee (sesiones y caché en Redis, filas en la base). Cerrar eso
+  exige credenciales y bases (o prefijos de Redis con ACL) por consumidor; queda fuera de
+  este archivo. El colector, que está en las dos redes de observabilidad, y el punto de
+  acceso a S3 (`AWS_ENDPOINT`), si es uno solo para las dos redes, son los otros puntos
+  donde se tocan.
 - **tmpfs solo en `/tmp` y `/run`**: la base necesita además su socket, que vive en
   `/run/mysqld` (o `/run/postgresql`); un tmpfs sobre `/run` entero tapa ese directorio
   y MariaDB aborta.
```

4. **Verde**:

   `bash "$S/verificar.sh" scaffold-compose-redes-aisladas-r2 3 'o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura redes-t3 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Generador/ComposeExtractIrGeneracionTest.php > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -eq 0 && grep -qE "^ *Tests: +[0-9]+ (passed|warnings?)" "$o.l" && ! grep -qE "^ *Tests: .*failed" "$o.l"'`

5. **Commit**: `git -c core.fsmonitor=false commit -m "Documenta las redes aisladas del compose endurecido: subredes fijas, TRUSTED_PROXIES por servicio, el colector en las dos redes de observabilidad y la comprobación en la isla" --only -- tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php README-despliegue.md CHANGELOG.md`

## Verificación final

Cada línea con `bash "$S/verificar.sh" scaffold-compose-redes-aisladas-r2 final '<comando>'`, todas con salida 0:

- `test "$(git rev-list --count 8b0321ca..HEAD)" = 3`
- `test "$(git diff --name-only 8b0321ca HEAD | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md README-despliegue.md docker-compose.endurecido.yml tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/ProxiesDeConfianzaTest.php tests/Generador/MotorPostgresTest.php tools/aplicar-motor-db.php "`
- `test "$(sha256sum CHANGELOG.md README-despliegue.md docker-compose.endurecido.yml tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/ProxiesDeConfianzaTest.php tests/Generador/MotorPostgresTest.php tools/aplicar-motor-db.php | sha256sum | cut -c1-64)" = 2a789fa6ddd377728edc464426f6f9b9206bd254d45e96fc2c6c6fbebe6add3b`
  (el árbol final es byte a byte el que el arquitecto probó en verde; los sha256 por archivo, si hace falta
  diagnosticar, están en «Hashes del árbol final»).
- `! git log 8b0321ca..HEAD --format=%B | grep -iqE "co-authored-by|claude|anthropic|generated with|openai|minimax|copilot"`
- `! git diff 8b0321ca HEAD | grep -E "^\+.*(phpstan-ignore|ignoreErrors|treatPhpDocTypesAsCertain)"`
- `o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura redes-final -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Generador/MotorPostgresTest.php tests/Generador/ComposeExtractIrGeneracionTest.php tests/Feature/ProxiesDeConfianzaTest.php tests/Feature/HigieneDeDespliegueTest.php > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -eq 0 && grep -qE "^ *Tests: +[0-9]+ (passed|warnings?)" "$o.l" && ! grep -qE "^ *Tests: .*failed" "$o.l"`
- `env -u APP_KEY ~/bin/carga-segura redes-stan-final -- ./vendor/bin/phpstan analyse --memory-limit=2G`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`
- `test -z "$(git status --porcelain)"`

Al terminar: `/home/cesar/Dev/scripts/sesion soltar .`.

### Hashes del árbol final

```
80f77e812fef3698d03738f392aff79ae0107c112256ed154ae9f4da5fe5b636  CHANGELOG.md
2ec2da83cd829d55eb2639531357c6924ab778c6126ab13de588605e62bd70a8  README-despliegue.md
23ebf5c0988b186adb5232f11350f7ceccfd780a6ae1c25cccf8b03163b8d308  docker-compose.endurecido.yml
139b9d1670c0081810193b0f92a9c575bc3ff0a4b5cd8c2e35049f0eaad33d85  tests/Feature/DespliegueEndurecidoTest.php
7fa525affcdab3ecc118efda272eb735b85dfb130f994d47a5364704b15da4ae  tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php
cc35c8f074ad73aa18753fe4097e0010b159635bfbda23c15dafe6a4bd017b60  tests/Feature/ProxiesDeConfianzaTest.php
5aba53e338241c6d4e8651c595b16382eb229cd86df5b1ea75b6b371f2e2b6a7  tests/Generador/MotorPostgresTest.php
ca477686ec10fd36e28e75d4705f72cfdedadc5dc1aa76346867da457ad287d3  tools/aplicar-motor-db.php
```

## Final remoto (arquitecto)

Tras empujar `fix/compose-redes-aisladas` y abrir su PR a develop, en una sola línea:

    export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash $S/verificar.sh scaffold-compose-redes-aisladas-r2 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --intervalo 120'

Tiene que salir con 0 (suite completa de Pest, PHPStan nivel 8 y demás checks en GitHub; firma y provenance no corren
en PR).

## Criterio posterior al despliegue (arquitecto, fuera del CI)

En una isla que levante `docker-compose.endurecido.yml`, desde el contenedor `api`:

    curl -sS -o /dev/null -w '%{http_code}' -H 'X-Forwarded-For: <ip de la VPN>' http://backoffice:8000/

tiene que imprimir `000` (el nombre `backoffice` no resuelve desde `api`). Además, `docker network inspect` de
`<slug>_net-private-admin` muestra `172.30.77.32/28` (o el prefijo de la isla) y `docker compose exec backoffice
printenv TRUSTED_PROXIES` imprime esa misma subred. Hoy ningún workflow usa este archivo
(`README-despliegue.md`, «Despliegue endurecido»): el criterio aplica en el corte.

## Fuera de alcance

- **calify y el cotizador**: los cambia dev-71 con estos mismos nombres (`net-data-admin`, `net-obs-api`,
  `net-obs-admin`, `ISLA_REDES_PREFIJO`, huecos `/28`).
- `docker-compose.prod.yml`: un solo servicio HTTP, no hay API y panel que separar (Diagnóstico 9).
- Separar los **datos** entre `api` y `backoffice` (credenciales de base y Redis por consumidor, ACL de Redis): hoy
  comparten base, Redis y secretos `app/*`; una API comprometida no llega al panel por HTTP pero sí escribe lo que el
  panel lee. Lo mismo vale para el punto de acceso a S3 (`AWS_ENDPOINT`) si es uno solo en las dos redes de datos.
  Queda documentado como tensión en el README; es otro cambio, más grande.
- `HEFESTO_GW_TRUSTED_PROXIES` del gateway (vacío por omisión: el gateway ve a `cloudflared` como cliente y todos
  comparten cubeta de límite). Con `net-public-edge` ya fija se podría apuntar a `….0/28` como en calify; es un cambio
  de comportamiento del gateway, aparte.
- `rescate-ir`, `tools/aplicar-rescate-compose.php` y `ValidadorComposeExtractIr` (Diagnóstico 8).
- infra-contabo (escribir `ISLA_REDES_PREFIJO` en el `.env` de la isla si una isla quiere otro prefijo; quitar
  `TRUSTED_PROXIES` del `.env` cuando el corte use este archivo) y el corte de los workflows.
- `.ai/rules/proxies-y-limites-por-ip.md` (todavía dice «rangos privados por omisión»; desactualizado antes de este
  cambio, no lo introduce).
- Push, PR a develop y final remoto: los hace el arquitecto; el merge, dev-8e.

## Crítica para sellar

### agy (otra casa, Google/Gemini) sobre r1 — 1 objeción, incorporada en r2

Crítica completa: `.superpowers/minimax/scaffold-compose-redes-aisladas/critica-otra-casa.md`.

1. **README contradictorio sobre `AWS_ENDPOINT`.** `README-despliegue.md` (tensiones) seguía diciendo que `api` y
   `backoffice` llegan a S3 desde `net-data-vault` y llamaba a `net-egress` «séptima red». El backoffice hereda
   `FILESYSTEM_DISK: s3` y `AWS_ENDPOINT` de `x-laravel-entorno` (`docker-compose.endurecido.yml:110-111`): con
   r1, quien pusiera el punto de acceso solo en `net-data-vault` dejaba al panel sin archivos.
   **Incorporación:** `t3_code` reescribe esa tensión (S3 alcanzable desde `net-data-vault` y `net-data-admin`,
   un punto de acceso en las dos redes o uno por red; si es uno solo, es un recurso compartido entre planos como
   `db`, `redis` y el colector), agrega el punto S3 al bullet de límites «separados en la red, no en los datos» y
   cambia «séptima red» por «una red más». `t3_tests` suma dos aserciones (sin «séptima red»; con «alcanzable desde
   `net-data-vault` y `net-data-admin`»); comprobado que fallan con el README de r1. Rojo de la Tarea 3 sigue en 4
   (el test de documentación ya fallaba por las otras aserciones); verde focal completo: 113 tests, 0 fallos.
   Regenerados los sha256 de `t3_tests.diff`, `t3_code.diff`, de los dos archivos y del árbol final.

Verificado sin objeciones por agy: aislamiento de red, `TRUSTED_PROXIES` y falla cerrada, subredes `/28`,
`rescate-ir` intacto, citas `archivo:línea`, diffs, rojos y comandos.

PLAN_LISTO
