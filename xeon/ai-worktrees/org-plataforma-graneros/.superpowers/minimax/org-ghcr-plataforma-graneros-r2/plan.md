# org-ghcr-plataforma-graneros-r2: el CI del PR #142 en verde

## Diagnóstico
La rama `bugfix/ghcr-organizacion` (PR #142 a `develop` en `Graneros-Municipalidad/plataforma-graneros`) ya tiene la imagen en
minúsculas, `environment: produccion` y Dependabot fuera del Xeon. Su CI cae en tres jobs (run 46829…, 2-dic 07:17):

1. **«escaneo-archivos-graneros — Pint + Pest»**: `escaneo-archivos-graneros/tests/Unit/LimpiezaGhcrTest.php:265` falla en dos casos
   («no borra la imagen desplegada…» y «informa de los MB que libera…») con «el script del workflow falló». Causa: este mismo PR
   cambió `limpieza-ghcr.yml` para consultar el tipo de dueño (`gh api users/$OWNER --jq .type`) y elegir `/orgs` o `/users`, y el
   `gh` falso del test no responde esa consulta, así que el script sale con `::error::`. Es un defecto de este PR.
   Revisar también si otros subproyectos (`firma`, `mensajeria`, `personas`, `registro-accesos`) tienen un `LimpiezaGhcrTest` igual.
2. **«personas — Pint + PHPStan + Pest»**: `composer audit` bloquea porque `personas-graneros/composer.lock` fija
   `filament/*` en **v3.3.56**, afectada por GHSA-f8rw-5vfc-g5x5, GHSA-55rq-957v-cqc2 y GHSA-qv43-q4qj-j3gv (arreglados en **3.3.59**).
   `composer.json` pide `filament/filament: ^3.2`, así que basta con actualizar el lock dentro de la rama 3.
   No se migra a Filament 4/5: sería un salto mayor fuera de alcance.
3. **«Construir, compuerta de Trivy y prueba de humo»**: la imagen propia de Uptime Kuma
   (`deploy/monitoreo/imagen`, `2.5.11-graneros.1`) no pasa su compuerta (`trivy image --severity HIGH,CRITICAL --ignore-unfixed
   --exit-code 1`): «Total: 5 (HIGH: 4, CRITICAL: 1)». En el log del job: `cross-spawn` 7.0.6 (CVE-2026-137199, arreglo 7.1.0),
   `engine.io` 6.6.11 (CVE-2026-137200, arreglo 6.6.12), `tar` 7.5.23 (CVE-2026-140252, arreglo 8.0.0), `ws` 7.5.13
   (CVE-2026-140009, arreglo 7.5.14 / 8.23.0) y un quinto hallazgo HIGH que hay que leer en el log del job
   (`gh run view … --log` del job 143288416966 en ese repo). Son CVE nuevos de diciembre, no de este PR, pero el PR no se fusiona
   con el CI rojo. El repo ya tiene el procedimiento en `deploy/monitoreo/imagen/PARCHES.md`: subir en `package.json` (con
   `overrides` si es transitiva), resolver el lock con `npm install --package-lock-only --omit=dev --ignore-scripts`, y anotar
   cada paquete en la tabla «Dependencias subidas» con CVE, salto y cómo se verifica. Sin `.trivyignore` ni supresiones.

## Patrones de diseño (Refactoring Guru)
No amerita patrón: son un doble de prueba, un lockfile y overrides de dependencias.

## Tarea 1: el `gh` falso de LimpiezaGhcrTest responde el tipo de dueño
- En `escaneo-archivos-graneros/tests/Unit/LimpiezaGhcrTest.php` (y en cada `LimpiezaGhcrTest.php` de otro subproyecto que use el
  mismo `limpieza-ghcr.yml`), el `gh` falso responde a `api users/<dueño> --jq .type` con `Organization` (configurable con una
  variable como `FAKE_TIPO`), registra cada llamada, y un caso nuevo exige que listado y borrado vayan a `/orgs/<dueño>/packages/`.
  Otro caso hace fallar la consulta del tipo y exige salida ≠ 0, `::error::` y ningún borrado.
  Referencia ya aprobada del mismo arreglo: `~/ai-worktrees/org-licencias-graneros/tests/Unit/LimpiezaGhcrTest.php` (commit fddc10a).
- No cambiar `limpieza-ghcr.yml`.
Comando de verificación (sin vendor): `bash -c 'for f in $(git ls-files "*LimpiezaGhcrTest.php"); do php -l "$f" || exit 1; grep -q "FAKE_TIPO\|\.type" "$f" || exit 1; done'`, primero con `--rojo`.

## Tarea 2: Filament 3.3.59 o superior en personas
- En `personas-graneros/`: `composer update "filament/*" --with-all-dependencies --no-install --no-scripts --no-interaction`
  (solo resuelve el lock; no instala vendor ni corre scripts). Si `bezhansalleh/filament-shield` u otro bloquea la resolución, incluirlo
  explícitamente y anotarlo en el commit. No tocar `composer.json` salvo que la resolución lo exija dentro de la rama 3.
Comando de verificación: `bash -c 'cd personas-graneros && python3 -c "import json,sys;v=[p[\"version\"] for p in json.load(open(\"composer.lock\"))[\"packages\"] if p[\"name\"]==\"filament/filament\"][0].lstrip(\"v\").split(\".\");sys.exit(0 if (int(v[0]),int(v[1]),int(v[2]))>=(3,3,59) else 1)"'`, primero con `--rojo`.

## Tarea 3: la imagen de Uptime Kuma vuelve a pasar su compuerta
- En `deploy/monitoreo/imagen/`: subir los cinco paquetes a su versión con arreglo siguiendo `PARCHES.md` (directas en `dependencies`
  con `~`, transitivas con `overrides`), resolver el lock con `npm install --package-lock-only --omit=dev --ignore-scripts`
  (npm 10.x; nada de `npm ci` ni build local), y agregar o actualizar sus filas en la tabla «Dependencias subidas». `tar` 8 es salto
  mayor: anótalo como tal, igual que el 6→7 existente.
- No agregar `.trivyignore` ni ninguna supresión; no tocar `Dockerfile`, `compuerta-trivy.sh` ni el workflow.
Comando de verificación: `bash -c 'cd deploy/monitoreo/imagen && node -e "const l=require(\"./package-lock.json\").packages;const v=(n)=>Object.entries(l).filter(([k])=>k.endsWith(\"node_modules/\"+n)).map(([,x])=>x.version);const lt=(a,b)=>{a=a.split(\".\").map(Number);b=b.split(\".\").map(Number);for(let i=0;i<3;i++){if(a[i]!==b[i])return a[i]<b[i]}return false};const malos=[...v(\"cross-spawn\").filter(x=>lt(x,\"7.1.0\")&&!(x.startsWith(\"6.\")&&!lt(x,\"6.0.7\"))),...v(\"engine.io\").filter(x=>lt(x,\"6.6.12\")),...v(\"tar\").filter(x=>lt(x,\"8.0.0\")),...v(\"ws\").filter(x=>lt(x,\"7.5.14\")||(x.startsWith(\"8.\")&&lt(x,\"8.23.0\")))];if(malos.length){console.log(malos);process.exit(1)}"'`,
primero con `--rojo`. Para el quinto paquete, agrega su propio comando de verificación con el mismo formato.

## Verificación final
- Local, sin carga: `php -l` de los tests tocados, `python3 -c 'import json;json.load(open("personas-graneros/composer.lock"))'`,
  `node -e 'require("./deploy/monitoreo/imagen/package-lock.json")'`, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.
- El arquitecto empuja al PR #142 y registra `gh pr checks 142 --watch --fail-fast -R Graneros-Municipalidad/plataforma-graneros`
  (todo pass/skipping, headRefOid = HEAD). Ahí corren Pest, PHPStan, composer audit, el build de la imagen, Trivy y la prueba de humo.

## Fuera de alcance
- Sin docker, sin composer install, sin npm ci, sin Pest/PHPStan/suites locales, sin `~/bin/carga-segura`; verificacion.txt solo se anexa.
- No migrar Filament de versión mayor; no tocar `.githooks`, workflows ni la lógica de despliegue.
- El constructor no hace push: push y PR los hace el arquitecto.

PLAN_LISTO
