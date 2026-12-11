# Plan: inventario despliega desde la organización (GHCR en minúsculas y red fija del compose)

Slug `inv-ghcr-org` · Rama `bugfix/dev-68-ghcr-org`, apilada sobre `bugfix/dev-68-endurecer-predespliegue` (PR #15,
`83b000f`), porque las dos tocan `.github/workflows/desplegar.yml`. Repo `Graneros-Municipalidad/inventario-graneros`.
Zona sensible: CI/CD. Decisiones de Brain y César del 3-dic. Versión 11: incorpora las objeciones de
las cuatro críticas de `critica-plan.md`.

## Diagnóstico

1. **El nombre de la imagen tiene mayúsculas.**
   - `.github/workflows/desplegar.yml:38` (`env:` global) y `:403` (`env:` del paso «Desplegar y verificar», `:400-404`)
     arman `IMAGEN: ghcr.io/${{ github.repository }}`, lo que da `ghcr.io/Graneros-Municipalidad/…`.
   - Docker rechaza las mayúsculas en el nombre de repositorio: `construir` falla al etiquetar y `desplegar` falla en
     `pull`.
   - Patrón del repo `seguridad-graneros` (otro repo, su `origin/develop`): un paso
     `echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"`.
   - `README-despliegue.md:306-307` exporta `APP_IMAGE`/`OCR_IMAGE` con `ghcr.io/muni-graneros/inventario-graneros…`,
     el dueño viejo.
2. **La limpieza de GHCR supone un dueño de tipo usuario.**
   - `.github/workflows/limpieza-ghcr.yml:79` y `:186` usan `/users/$OWNER/packages/…`. Una organización usa
     `/orgs/$OWNER/packages/…`.
   - seguridad detecta el tipo de dueño con `gh api "/users/$OWNER" --jq .type`.
3. **Las redes del compose no tienen subred fija.**
   - `docker-compose.yml:292-300` declara `inventario-graneros_network` (bridge, por donde llega Caddy) e
     `inventario-graneros_interna` (`internal: true`). Todos los servicios se unen a ellas de forma explícita.
   - `docker-compose.prod.yml` es un override que se combina con el base, y **no** se usa la red `default`.
   - `TRUSTED_PROXIES` tiene que ser la puerta de enlace de `inventario-graneros_network` (`README-despliegue.md:253-296`).
     Sin subred fija, esa puerta cambia si la red se recrea.
   - Decisión de Brain: `172.18.0.0/16` con puerta `172.18.0.1` para la red pública. La interna necesita un rango
     distinto (`172.19.0.0/16`) para que no choquen en el mismo daemon.

## Datos de cliente: no

El carril toca workflows, compose, README y tests. No lee ni envía datos de vecinos, funcionarios ni del inventario.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No.** Son tres correcciones de configuración, sin comportamiento intercambiable.

## Tarea 1: imagen en minúsculas en `desplegar.yml`

- Borra la clave `IMAGEN` del `env:` global (`:38`) y del `env:` del paso «Desplegar y verificar» (`:403`), **sin
  reemplazo**: un `env:` de paso tiene prioridad sobre `$GITHUB_ENV`, y el `$IMAGEN` del `run` tiene que salir de
  `$GITHUB_ENV`.
- Agrega este paso:
  ```yaml
      - name: Nombrar la imagen en minúsculas
        shell: bash
        run: echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"
  ```
  `shell: bash` es obligatorio: `${VAR,,}` no existe en `sh`, y un runner self-hosted sin bash en el PATH caería a `sh`.
  - en el job `construir`, después del checkout (`:92`) y antes del primer paso que lee `env.IMAGEN` (`:126`);
  - en el job `desplegar` (no tiene checkout), justo **después** de «Entrar al registro de GitHub»
    (`desplegar.yml:254-260`) y antes de «Materializar los secretos de producción». No cambia la posición de los pasos
    0 («Aislar la sesión de Docker de este job») y 1 («Entrar al registro de GitHub») que exige
    `DespliegueEntraAlRegistroTest.php:57-58`, ni la del último paso.
  - Los usos `${{ env.IMAGEN }}` en `with:`/`env:` de pasos posteriores leen el valor de `$GITHUB_ENV`: no cambian.
- `README-despliegue.md:66` (`./config.sh --url …`): `https://github.com/Graneros-Municipalidad/inventario-graneros`
  (el runner exige HTTPS). Con la URL vieja el runner queda registrado contra el repo viejo y `desplegar` queda en cola.
- `README-despliegue.md:168`: el repo es privado y `desplegar.yml:211-212` hace el `git fetch` con «la llave de solo
  lectura del checkout», así que el clone va por SSH:
  `sudo -u app-inventario git clone github-inventario:Graneros-Municipalidad/inventario-graneros.git /srv/app-inventario/repo`.
  Justo antes, un bloque corto que documente la llave:
  - `ssh-keygen -t ed25519 -N '' -f ~/.ssh/inventario_deploy -C app-inventario@isla` como `app-inventario`;
  - la pública se registra en el repo como **Deploy key de solo lectura** (sin «Allow write access»);
  - `~/.ssh/config` con `Host github-inventario`, `HostName github.com`, `User git`,
    `IdentityFile ~/.ssh/inventario_deploy` e `IdentitiesOnly yes`;
  - `ssh -o StrictHostKeyChecking=ask -T github-inventario`, aceptando solo si la huella coincide con la publicada por
    GitHub en sus «SSH key fingerprints».
  El test exige los literales `Deploy key`, `IdentitiesOnly yes` y `StrictHostKeyChecking=ask`.
- `README-despliegue.md:306-307`: las dos líneas quedan
  `export APP_IMAGE=ghcr.io/graneros-municipalidad/inventario-graneros:<SHA-publicado>` y
  `export OCR_IMAGE=ghcr.io/graneros-municipalidad/inventario-graneros-ocr:<SHA-publicado>`. El OCR se publica solo con
  `:${SHA}` (`desplegar.yml:163`, `:176`), así que `-ocr:latest` no existe. Una línea antes, di literalmente:
  «`<SHA-publicado>` es el SHA completo (40 caracteres, `git rev-parse <commit>`) del commit de `main` cuyo job
  `construir` terminó en verde; no el SHA corto» (`desplegar.yml:39` etiqueta con el SHA completo). El test exige el
  literal `SHA completo (40 caracteres`.
- Tests de aceptación (primero, en rojo):
  - En `tests/Feature/WorkflowDeDespliegueTest.php`, parseando con `Symfony\Component\Yaml\Yaml`:
    - `$flujo['env']` no tiene la clave `IMAGEN`;
    - ningún `env:` de job ni de paso tiene la clave `IMAGEN`;
    - el archivo completo no contiene `ghcr.io/${{ github.repository }}`;
    - para cada job, una «referencia» es un paso cuyo `json_encode($paso)` contiene `IMAGEN`, salvo el paso que la
      define (su `run` contiene `IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}` **y** `>> "$GITHUB_ENV"`, y
      `($paso['shell'] ?? null) === 'bash'`; en PHP esos literales van entre comillas simples). Los jobs con referencias son
      **exactamente** `['construir', 'desplegar']`. En cada uno:
      - junta en `$definiciones` los índices de **todos** los pasos que definen y exige
        `expect($definiciones)->toHaveCount(1)`; ese paso no tiene clave `if`;
      - recién después compara `$definiciones[0]` con el índice de la primera referencia: tiene que ser menor.
  - En `tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php`: el README no contiene
    `muni-graneros/inventario-graneros` (hoy solo en `:66`, `:168`, `:306-307`), con la aserción exacta
    `expect(str_contains(strtolower($guia), 'muni-graneros/inventario-graneros'))->toBeFalse()`, ni
    `-ocr:latest`;
    - contiene literalmente
      `export APP_IMAGE=ghcr.io/graneros-municipalidad/inventario-graneros:<SHA-publicado>`,
      `export OCR_IMAGE=ghcr.io/graneros-municipalidad/inventario-graneros-ocr:<SHA-publicado>`,
      `https://github.com/Graneros-Municipalidad/inventario-graneros` y
      `github-inventario:Graneros-Municipalidad/inventario-graneros.git`;
    - `expect(preg_match('/ghcr\.io\/[^\s:@]*[A-Z]/', $guia))->toBe(0)`: Docker rechaza mayúsculas en la imagen.

Commit de la Tarea 1, solo estas rutas: `.github/workflows/desplegar.yml README-despliegue.md tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php`.
No edites el README con el texto de la Tarea 3 antes de commitear la Tarea 1.

## Tarea 2: la limpieza de GHCR funciona con un dueño organización

- En `.github/workflows/limpieza-ghcr.yml`, antes del primer `gh api` de versiones:
  ```bash
  if ! TIPO_DUENO=$(gh api "/users/$OWNER" --jq .type 2>/dev/null); then
      echo "::error::No pude leer el tipo de dueño de $OWNER."; exit 1
  fi
  case "$TIPO_DUENO" in
      Organization) BASE="/orgs/$OWNER" ;;
      User) BASE="/users/$OWNER" ;;
      *) echo "::error::Tipo de dueño desconocido: $TIPO_DUENO"; exit 1 ;;
  esac
  ```
  Ubicación: después de `ACCEPT=` (`:71`) y **antes** de `for PKG in $PAQUETES` (`:77`), no dentro del bucle. Usa
  `$BASE/packages/container/$PKG/versions…` en `:79` y `:186`.
- Actualiza el comentario de cabecera de `limpieza-ghcr.yml:44-46`. En `:45` reemplaza **solo la subcadena**
  `(ghcr.io/${{ github.repository }}).` por `(ghcr.io/<dueño en minúsculas>/<repo>, el nombre que publica desplegar.yml).` y
  conserva el resto de la línea («Este archivo viaja a cada sistema generado y»).
- `.github/workflows/ci.yml:168-172`: el paso que instala `age` en el job de Pest instala también `jq`
  (`sudo apt-get install -y --no-install-recommends age jq` y `jq --version`); el paso se renombra a
  `Instalar age y jq (los usan DespliegueVuelveAtrasTest y LimpiezaGhcrTest)`, con un comentario: los casos nuevos de
  `LimpiezaGhcrTest` lo exigen y fallan sin él. Antes del `--rojo`, comprueba `command -v jq`; si falta en tu
  entorno, detente y repórtalo en vez de cambiar el test.
- `tests/Unit/LimpiezaGhcrTest.php`:
  - Actualiza el comentario de `:11`: el dueño ya no es una cuenta de usuario.
  - En el `gh` falso (`:152-162`):
    - registra **cada** invocación (`"$*"`) en `$FAKE_LLAMADAS`;
    - si los argumentos son exactamente `api /users/<owner> --jq .type`, imprime `$FAKE_TIPO_DUENO` en crudo (el falso
      no aplica jq); si `FAKE_TIPO_DUENO` vale `__falla__`, registra la llamada, no imprime nada y sale con 1;
    - el resto queda como está.
  - Firma: `correrLimpiezaGhcr(..., string $tipoDueno = 'User')` como último parámetro. Devuelve una clave nueva
    `llamadas` (`list<string>`) leída de `$FAKE_LLAMADAS`.
  - El falso `gh` corre con `set -u` (`:156`): crea `"$dir/llamadas.txt"` vacío y pasa en el entorno de `Process`
    (`:193-206`) `FAKE_LLAMADAS => "$dir/llamadas.txt"` y `FAKE_TIPO_DUENO => $tipoDueno`.
  - Docblock `@return` (`:137`):
    `array{salida: string, error: string, codigo: int, borrados: list<string>, llamadas: list<string>}`. Los casos actuales (`:255`, `:281`) siguen pasando sin
    cambiar sus aserciones.
  - Casos nuevos con `SIMULAR=false`, con los mismos datos que los casos existentes (`:263`):
    `$keep = (string) ($flujo()['env']['KEEP'] ?? '')`, `$muestra = paqueteDeMuestraLimpieza((int) $keep)` y
    `correrLimpiezaGhcr($scriptDeLimpieza(), $muestra['versiones'], $muestra['indices'], $keep, 'false', '<tipo>')`
    con `<tipo>` en `'Organization'`, `'User'`, `'__falla__'`, `'Bot'` y `''`.
    - Con `Organization` y `User`: `$r['codigo'] === 0` y `$r['borrados']` trae una entrada por cada versión que el caso
      simulado existente (`:263-275`) lista para borrar, y **solo** esas. Cada línea de `borrados` es
      `api -X DELETE …/versions/<ID> --silent`: quita el sufijo ` --silent` antes de cortar el ID tras la última `/`, y
      exige `expect($ids)->toEqualCanonicalizing([101, 102, 900, 1101, 1102])` y `expect($r['borrados'])->toHaveCount(5)`.
    - `Organization` y `User`, cada uno con:
      - el paquete es `prueba`, no `paquete-de-prueba`: `limpieza-ghcr.yml:70` lo toma de `${REPO,,}` con
        `GITHUB_REPOSITORY=muni-graneros/prueba`;
      - al menos 1 llamada que empiece por `api --paginate /orgs/muni-graneros/packages/container/prueba/versions?per_page=100`
        (o `/users/…` con `User`);
      - al menos 1 que empiece por `api -X DELETE /orgs/muni-graneros/packages/container/prueba/versions/` (o `/users/…`);
      - por igualdad exacta de línea:
        `expect(array_values(array_filter($r['llamadas'], fn (string $l): bool => $l === 'api /users/muni-graneros --jq .type')))->toHaveCount(1)`;
      - con `Organization`, todas las llamadas de versiones y de DELETE usan `/orgs/muni-graneros/packages/` y ninguna
        `/users/muni-graneros/packages`; con `User`, lo inverso.
    - El `gh` falso sale con código 1 al leer el tipo de dueño (`FAKE_TIPO_DUENO=__falla__` lo activa): el script
      termina con código distinto de 0, `borrados === []`, ninguna llamada contiene `packages/container` y
      `expect($r['salida'].$r['error'])->toContain('::error::No pude leer el tipo de dueño de muni-graneros.')`.
    - Tipo `Bot` o vacío: código de salida distinto de 0, `borrados === []`, `llamadas` sin ninguna que contenga
      `packages/container`, y la salida contiene `::error::Tipo de dueño desconocido: Bot` (con `Bot`) o
      `::error::Tipo de dueño desconocido: ` (vacío).
  - `hayJqParaLimpieza()` (`:228-233`) deja de saltar: pasa a lanzar `RuntimeException` si falta `jq`, y los casos
    existentes (`:255-257`, `:281-283`) dejan de llamar a `markTestSkipped`; actualiza su docblock (`:223-227`): el CI
    instala `jq`. Los casos **nuevos** tampoco usan un salto: si falta `jq`, fallan con `RuntimeException`, como `exigirAge()`
    en `DespliegueVuelveAtrasTest.php:42-49`. Un test saltado no cuenta como verde.
  - Nuevo caso: `limpieza-ghcr.yml` no contiene `ghcr.io/${{ github.repository }}` (se movió acá desde la Tarea 1) y
    contiene `ghcr.io/<dueño en minúsculas>/<repo>, el nombre que publica desplegar.yml` y
    `Este archivo viaja a cada sistema generado`.

Commit de la Tarea 2, solo estas rutas: `.github/workflows/limpieza-ghcr.yml .github/workflows/ci.yml tests/Unit/LimpiezaGhcrTest.php`.

## Tarea 3: redes fijas del compose de producción

- En `docker-compose.prod.yml`, agrega:
  ```yaml
  networks:
    inventario-graneros_network:
      ipam:
        config:
          - subnet: 172.18.0.0/16
            gateway: 172.18.0.1
    inventario-graneros_interna:
      ipam:
        config:
          - subnet: 172.19.0.0/16
            gateway: 172.19.0.1
  ```
  Comenta por qué: `TRUSTED_PROXIES` es la puerta de la red pública, y la interna va en otro rango para no solaparse.
  No toques `driver` ni `internal`: vienen del base.
- `README-despliegue.md`, en la sección «### Proxies de confianza» (`:253-296`), tras el bloque de `docker network inspect` (`:274-278`):
  - Redáctalo así: «carga `TRUSTED_PROXIES=172.18.0.1` (valor esperado, lo fija el compose) antes del primer `up`,
    porque sin ella producción no arranca (`:295-296`). Después del primer arranque, confírmalo con la dirección de
    origen que registra el contenedor de la app ante una petición a `/up` hecha por Caddy; si no coincide, corrígela en
    `secretos-graneros` y vuelve a desplegar». No lo des como un hecho. El README contiene el literal
    `valor esperado`.
  - **Antes del primer `up` de la isla**, que en inventario es nueva y sin redes previas, comprueba que ninguna red del
    daemon del usuario de la isla ocupe esos rangos:
    como el usuario de la isla y contra su daemon rootless: `sudo -u app-inventario -H bash`, luego
    `export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock`, y luego
    `for n in $(docker network ls -q); do docker network inspect "$n" --format '{{.Name}} {{range .IPAM.Config}}{{.Subnet}}{{end}}'; done`.
    Además, en el servidor, `ip -4 route` e `ip -4 addr`. Regla: ninguna subred de otra red, ruta o interfaz puede
    **solaparse** con `172.18.0.0/15` (cualquier `172.18.x.x` o `172.19.x.x`, o un rango que las contenga, como
    `172.16.0.0/12`); si alguna se solapa, detenerse. El README contiene los literales `172.18.0.0/15`, `ip -4 route` e
    `ip -4 addr`.
  - **Isla que ya tenía las redes sin subred fija** (no es el caso de inventario hoy, pero la guía sirve para el
    scaffold): antes del despliegue con este cambio, `docker compose --env-file .env.host -f docker-compose.yml -f docker-compose.prod.yml down`
    (sin `-v`) es el paso obligatorio. Si después las redes siguen existiendo, con los contenedores ya detenidos por ese
    `down`: `docker network rm $(docker network ls -q --filter name=inventario-graneros_network) $(docker network ls -q --filter name=inventario-graneros_interna)`. Volver a un SHA anterior a este cambio exige ese mismo paso.
  - **Vuelta atrás del primer despliegue:** no hay versión anterior ni imagen publicada con el dueño nuevo, así que el
    primer despliegue no tiene vuelta atrás automática. Escríbelo con el literal exacto
    `el primer despliegue no tiene vuelta atrás automática`.
  - Conserva los textos que exige `ReadmeDeDespliegueDeLaIslaTest.php:105-107`: el comando
    `docker network ls -q --filter name=inventario-graneros_network` y `docker network inspect`, y nunca el nombre de
    red con el prefijo escrito entero.
- Tests de aceptación:
  - Nuevo caso en `tests/Feature/ComposeDeProduccionSinHerenciaTest.php`. Parsea el override con
    `Yaml::parseFile(..., Yaml::PARSE_CUSTOM_TAGS)` y lee `networks`:
    - `inventario-graneros_network` tiene subred `172.18.0.0/16` y puerta `172.18.0.1`;
    - `inventario-graneros_interna` tiene subred `172.19.0.0/16`;
    - las dos subredes no se solapan (compáralo con `ip2long` y la máscara);
    - no existe la clave `default`.
  - En `ReadmeDeDespliegueDeLaIslaTest.php`, el README contiene:
    - `TRUSTED_PROXIES=172.18.0.1`;
    - `172.18.0.0/16` y `172.19.0.0/16` (el README dice que el compose fija esas dos subredes);
    - `for n in $(docker network ls -q)`;
    - `DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock` al menos dos veces (instalación `:57` y chequeo de redes);
    - `-f docker-compose.yml -f docker-compose.prod.yml down`;
    - `docker network rm $(docker network ls -q --filter name=inventario-graneros_network) $(docker network ls -q --filter name=inventario-graneros_interna)`;
    - ``'sin `-v`'`` (comillas simples de PHP, sin barras invertidas);
    - `'el primer despliegue no tiene vuelta atrás automática'` (literal exacto, también en el README).
  - En el mismo caso de Pest: ninguna de las dos redes del override es un `TaggedValue` (sin `!override`/`!reset`) y
    ninguna declara `internal` ni `driver`, para que la fusión conserve `internal: true` de `docker-compose.yml:292-300`.
  - En `tests/scripts/compose-produccion.bats`, un `@test` nuevo con el ayudante `q` existente que exige:
    - `.networks["inventario-graneros_interna"].internal == true`;
    - `.networks["inventario-graneros_network"].ipam.config[0].subnet == "172.18.0.0/16"`;
    - `.networks["inventario-graneros_interna"].ipam.config[0].subnet == "172.19.0.0/16"`.
    Ese bats necesita `docker compose`: **no lo corras** (sin Docker). Ningún workflow lo corre hoy
    (`grep -rn bats .github/workflows` vacío): la fusión real queda cubierta solo por la guarda de Pest, y el bats se
    corre en el servidor antes del primer `up`: es **requisito bloqueante del arquitecto**, registrado en el runbook de
    la isla, y su salida se anexa al informe de cierre.

Commit de la Tarea 3, solo estas rutas: `docker-compose.prod.yml README-despliegue.md tests/Feature/ComposeDeProduccionSinHerenciaTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php tests/scripts/compose-produccion.bats`.

## Verificación (sin Docker, solo los tests puntuales)

Antes del primer `verificar.sh`: `command -v age age-keygen jq`. Si falta alguno, detente y repórtalo; no toques los
tests.

```bash
bash $S/verificar.sh inv-ghcr-org 1 --rojo '~/bin/carga-segura inv-ghcr -- /home/cesar/ai-worktrees/.herramientas/inv-ghcr-pest.sh tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php'
bash $S/verificar.sh inv-ghcr-org 1 '~/bin/carga-segura inv-ghcr -- /home/cesar/ai-worktrees/.herramientas/inv-ghcr-pest.sh tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/DespliegueEntraAlRegistroTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DespliegueMaterializaSecretosTest.php tests/Feature/RespaldoPrevioAlDespliegueTest.php'
bash $S/verificar.sh inv-ghcr-org 2 --rojo '~/bin/carga-segura inv-ghcr -- /home/cesar/ai-worktrees/.herramientas/inv-ghcr-pest.sh tests/Unit/LimpiezaGhcrTest.php'
bash $S/verificar.sh inv-ghcr-org 2 '~/bin/carga-segura inv-ghcr -- /home/cesar/ai-worktrees/.herramientas/inv-ghcr-pest.sh tests/Unit/LimpiezaGhcrTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Unit/VersionDeFrankenPHPTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/ImagenBaseTest.php tests/Feature/AssetsDeFilamentEnLaImagenTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/DespliegueEsperaAlCiTest.php'
# Los siete últimos leen `workflows/ci.yml` (grep -rln del arquitecto); ninguno fija el nombre «Instalar age».
bash $S/verificar.sh inv-ghcr-org 3 --rojo '~/bin/carga-segura inv-ghcr -- /home/cesar/ai-worktrees/.herramientas/inv-ghcr-pest.sh tests/Feature/ComposeDeProduccionSinHerenciaTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php'
bash $S/verificar.sh inv-ghcr-org 3 '~/bin/carga-segura inv-ghcr -- /home/cesar/ai-worktrees/.herramientas/inv-ghcr-pest.sh tests/Feature/ComposeDeProduccionSinHerenciaTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php tests/Feature/PuertosDeProduccionTest.php tests/Feature/ProxiesDeConfianzaTest.php'
```

Cierre del constructor. Primero `./vendor/bin/pint tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php tests/Unit/LimpiezaGhcrTest.php tests/Feature/ComposeDeProduccionSinHerenciaTest.php --format agent` (corrige), commit si cambió algo, y después
la evidencia. PHPStan va con la configuración del repo (`phpstan.neon`: nivel 8 sobre `app` y `tools`; los tests no
están en sus rutas y no se analizan aparte). Este carril no toca `app` ni `tools`, así que tiene que quedar igual que
en la base.

```bash
bash $S/verificar.sh inv-ghcr-org final '~/bin/carga-segura inv-ghcr -- bash -c "./vendor/bin/pint --test tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php tests/Unit/LimpiezaGhcrTest.php tests/Feature/ComposeDeProduccionSinHerenciaTest.php && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"'
```

Verificación del PR (la corre el arquitecto): `gh pr checks <N> --watch --fail-fast -R Graneros-Municipalidad/inventario-graneros`.
**Después del primer despliegue** (en el servidor, lo hace Brain o el arquitecto con el runbook):
- confirmar la dirección de origen real que ve la app (`REMOTE_ADDR`, con la verificación de proxy de la guía);
- si no es `172.18.0.1`, porque el port driver de rootlesskit conserva el origen, `TRUSTED_PROXIES` no se deja en ese
  valor y se corrige en el archivo cifrado.

Reglas: sin Docker (no hay `## Docker permitido`), sin suites completas, sin PHPStan completo (solo el de cierre de
arriba), sin push. Sin `skip`: la salida de Pest de cada tarea no puede reportar tests saltados.
`verificacion.txt` es de solo anexar. Un commit por tarea con `git commit --only -- <rutas>`, mensaje en español con el
porqué y sin atribución a IA. `vendor/` y `node_modules/` están enlazados con enlaces duros: no edites nada dentro. La
base de test se comparte con el endurecimiento: no corras Pest en paralelo con otro carril.

## Fuera de alcance

- Limpiar `inventario-graneros-ocr`: por defecto la limpieza solo toca `${REPO,,}` (`limpieza-ghcr.yml:70`). Acción
  fuera del código: definir la variable de repo `PAQUETES_GHCR="inventario-graneros inventario-graneros-ocr"` (la
  carga el arquitecto al cerrar el carril, con evidencia de `gh variable list`). No tiene test porque es configuración
  del repositorio, no código.
- **Prerrequisito del arquitecto antes del merge:** la imagen base `ghcr.io/muni-graneros/muni-php-runtime` tiene que
  poder bajarse desde el repo nuevo. Hoy (3-dic) `ghcr.io/token?scope=repository:muni-graneros/muni-php-runtime:pull`
  anónimo responde 200; la prueba real es el job `construir` del primer CI en verde. Si falla, se da acceso `Read` al
  repo nuevo desde «Manage Actions access» del paquete.

- La imagen base:
  - el `FROM ghcr.io/muni-graneros/muni-php-runtime…@sha256:` del `Dockerfile`;
  - `docker/base/docker-bake.hcl:11`;
  - `imagen-base.yml:140` (el texto del `echo` sigue al destino real del bake, así que no se toca);
  - `tools/dev/imagen-base.sh:35`.

  Mover la imagen base de organización es otra tarea, de muni-php-runtime. seguridad usa el mismo `FROM` en su `main`.
- Los `url` de `composer.json` y el token de Composer: es el 404 del CI, que resuelve César.
- El dominio se queda en `inventario.municipalidadgraneros.cl`.

## Crítica de Codex (3-dic, otra casa)

`agy` (Gemini) sin sesión: «Authentication required … authentication timed out». Codex criticó en solo lectura
(`codex exec -s read-only`). Veredicto literal: `CRITICA: OBJECIONES`, 9 puntos; texto completo en `critica-codex.md`. Incorporados: 2, 3, 4, 5, 6, 7 y 9.
Rechazados con motivo:
- **1 («`$GITHUB_ENV` no alimenta `${{ env.IMAGEN }}`»):** falso. La documentación de GitHub Actions («Setting an
  environment variable») muestra justo `echo "x=y" >> "$GITHUB_ENV"` y luego `${{ env.x }}` en un paso posterior, y
  seguridad-graneros publica en producción con ese patrón.
- **8 (test de `PAQUETES_GHCR`):** es una variable del repositorio, no código; queda como acción de cierre con
  evidencia (ver «Fuera de alcance»).
Se sella con `ARQ_CRITICA_PLAN=0` por la regla de Brain del 3-dic: «agy sin sesión, crítica de Codex registrada». Cuando
Gemini vuelva y el carril siga abierto, se repite la crítica con Gemini.

PLAN_LISTO
