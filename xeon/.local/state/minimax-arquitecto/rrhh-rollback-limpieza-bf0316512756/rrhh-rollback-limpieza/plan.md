# rrhh-rollback-limpieza — vuelta atrás con la imagen local y limpieza de GHCR en la organización

Rama `bugfix/rollback-y-limpieza-ghcr`, base develop f83e1e40981dcfe7def17030cd9bf09d3274bf50.

## Diagnóstico

### A. La vuelta atrás pide la imagen anterior al registro aunque esté en disco

`docker-compose.prod.yml:33,73,118` fija `pull_policy: always` en los tres servicios con `APP_IMAGE`. La vuelta
atrás de `.github/workflows/cd.yml:581` (`volver_atras`) levanta la imagen anterior con:

```
APP_IMAGE="${SHA_ANTERIOR}" $COMPOSE up -d --wait --wait-timeout 300
```

y hereda ese `pull_policy: always`. Si el registro no entrega la imagen anterior (GHCR caído, token rechazado,
versión borrada por `limpieza-ghcr.yml`, que conserva solo 3), el `up` falla aunque la imagen siga en el disco del VPS,
y la vuelta atrás deja el sistema con la versión nueva, que es la que falló.

atencionvecino ya lo resolvió en producción (`imagen.yml:562`, `up -d --pull missing`, con el test
`tests/Unit/DespliegueVuelveAtrasTest.php::test_recupera_la_imagen_local_aunque_su_etiqueta_ya_no_exista_en_el_registro`).
`--pull missing` en la línea de comandos pisa el `pull_policy` del compose: usa la imagen local si está y la baja
si no. En el VPS corre Docker Compose v5.8.0, cuyo `up --help` ofrece `--pull "always"|"missing"|"never"`
(comprobado por el arquitecto).

### B. La limpieza de GHCR consulta la ruta de usuario y la organización no la responde

Desde la transferencia, el dueño es la organización `Graneros-Municipalidad`. `.github/workflows/limpieza-ghcr.yml`
lista y borra con `/users/$OWNER/packages/...` (`:65` y `:176`). Para una organización la ruta es `/orgs/...`: con la
equivocada, la lista falla, el paso emite un `::warning` y sigue, y la limpieza no borra nada sin fallar. atencionvecino ya
lo corrigió (`limpieza-ghcr.yml:58-80` en su develop): consulta `users/$OWNER` con `--jq .type` y elige `orgs` o
`users`; si no puede consultar o el tipo es otro, falla sin borrar.

## Patrones de diseño (Refactoring Guru)

No amerita patrón: dos cambios de configuración en workflows (un argumento de `docker compose` y un `case` de shell)
más tests de contrato con dobles. No hay modelo de dominio.

## Tarea 1 — vuelta atrás con `--pull missing`

### Cambio

En `.github/workflows/cd.yml:581`, reemplazar la línea por (misma sangría):

```
              APP_IMAGE="${SHA_ANTERIOR}" $COMPOSE up -d --pull missing --wait --wait-timeout 300
```

con este comentario justo encima (misma sangría):

```
              # La imagen anterior puede seguir en el disco aunque el registro no la entregue (GHCR caído, token
              # rechazado o versión ya borrada por limpieza-ghcr.yml). Con el pull_policy: always del compose la
              # vuelta atrás fallaría justo cuando hace falta: --pull missing usa la local si está.
```

Ninguna otra línea de `cd.yml` cambia. El `up` de la imagen nueva (`APP_IMAGE="${IMAGEN}:${SHA}" … up -d --wait …`)
sigue sin `--pull`: la imagen nueva SÍ se baja siempre.

### Test — `tests/Unit/CdEsperaAlCiYVuelveAtrasTest.php` (extender el arnés existente)

1. En el doble de `docker` de `desplegarConFalsos` (`:287-298`), agregar ANTES de la línea `if [ -n "${FALLA_SI:-}" ] …`:
   ```bash
   if [ "${IMAGEN_ANTERIOR_SOLO_LOCAL:-0}" = 1 ] && [ "${APP_IMAGE:-}" = "${IMAGEN_ANTERIOR:-}" ] \
      && [[ "$*" == *" up -d"* ]] && [[ "$*" != *"--pull missing"* && "$*" != *"--pull never"* ]]; then
     echo "pull access denied for ${APP_IMAGE}" >&2
     touch "$BITACORA.sin-subir"
     exit 1
   fi
   ```
   y el doble de `curl` (`:311`) queda exactamente así (string PHP entre comillas dobles, `$` escapados; sale 7 si el
   sistema no quedó arriba):
   ```php
   file_put_contents("$bin/curl", "#!/bin/bash\necho curl >> \"\$BITACORA\"\n[ -e \"\$BITACORA.sin-subir\" ] && exit 7\n[ -n \"\${SALUD_FALLA:-}\" ] && exit 7\nexit 0\n");
   ```
   El doble de `docker` es un heredoc nowdoc (`<<<'SH'`), ahí las líneas van tal cual.
2. En el arreglo de entorno del `Process` de `desplegarConFalsos` (`:316-326`), agregar
   `'IMAGEN_ANTERIOR' => self::IMAGEN.':'.self::SHA_VIEJO` (por defecto; `IMAGEN_ANTERIOR_SOLO_LOCAL` no se fija ahí, va
   por `$entorno`). Documentar `IMAGEN_ANTERIOR_SOLO_LOCAL` en el docblock de `:267-268`.
3. Test nuevo, nombre literal
   `test_la_vuelta_atras_usa_la_imagen_local_aunque_el_registro_no_la_entregue`:
   `$r = $this->desplegarConFalsos(['FALLA_SI' => 'APP_IMAGE=\S+:a{40} .* up -d --wait', 'IMAGEN_ANTERIOR_SOLO_LOCAL' => '1']);`
   y exigir:
   - `assertNotSame(0, $r['codigo'])` (el despliegue falla igual);
   - `assertStringContainsString('volvió a '.self::IMAGEN.':'.self::SHA_VIEJO.' y responde', $r['salida'])`;
   - `assertStringNotContainsString('TAMPOCO responde', $r['salida'])`;
   - y este código literal (patrón de `:366`; la regex exige imagen vieja y `--pull missing` en la misma línea):
     ```php
     $despuesDeVolver = substr($r['bitacora'], (int) strpos($r['bitacora'], 'git reset --hard '.self::SHA_VIEJO));
     $this->assertStringContainsString('git reset --hard '.self::SHA_VIEJO, $r['bitacora'], $r['salida']);
     $this->assertMatchesRegularExpression('/^docker APP_IMAGE='.preg_quote(self::IMAGEN.':'.self::SHA_VIEJO, '/').' compose .* up -d --pull missing --wait/m', $despuesDeVolver);
     $this->assertStringNotContainsString('pull access denied', $r['salida']);
     ```
   (Sin aserción sobre la marca: se siembra con el SHA viejo y la vuelta atrás no la reescribe, no probaría nada.)
4. Ajuste de una aserción existente (autorizado, más estricta que la original): en `:371`, dentro de
   `test_cualquier_fallo_tras_el_cambio_vuelve_a_la_version_anterior_y_la_verifica`, cambiar
   `$this->assertStringContainsString('up -d --wait', $despuesDeVolver);` por
   `$this->assertStringContainsString('up -d --pull missing --wait', $despuesDeVolver);`. Después del `git reset` al SHA
   viejo, el único `up` es el de la vuelta atrás, así que sin este ajuste los tres casos de `fallosTrasElCambio` quedan
   en rojo con el cambio de `cd.yml`. Este ajuste se hace en el paso 1 del cierre, junto con el cambio de `cd.yml`
   (no antes del rojo).
5. Test nuevo, nombre literal `test_la_imagen_nueva_se_baja_siempre_del_registro`: con `desplegarConFalsos()` (sano),
   exactamente:
   ```php
   $this->assertSame(1, preg_match_all('/^docker APP_IMAGE=\S+:a{40} .* up -d .*$/m', $r['bitacora'], $m), $r['bitacora']);
   $this->assertStringContainsString('up -d --wait', $m[0][0]);
   $this->assertStringNotContainsString('--pull', $m[0][0]);
   ```
   (el `… compose … pull` de la imagen nueva, `cd.yml:506`, no contiene `up -d`: sobre la base hay exactamente 1 línea).

Rojo esperado sobre la base: el test 3 falla (la vuelta atrás sin `--pull missing` cae en el doble, el sitio «TAMPOCO
responde»); el 5 pasa (candado). Los tests existentes pasan sobre la base; tras el cambio pasan con el ajuste del punto 4.

### Cierre de la tarea 1 (en este orden)

0. Punto de partida (una sola vez; ver «Reintentos»):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-rollback-limpieza 1 'test "$(git rev-parse HEAD)" = f83e1e40981dcfe7def17030cd9bf09d3274bf50 && git diff --quiet -- .github/workflows/cd.yml .github/workflows/limpieza-ghcr.yml'`
   a. Con el test escrito y antes de tocar `cd.yml`, rojo:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-rollback-limpieza 1 --rojo './vendor/bin/pest tests/Unit/CdEsperaAlCiYVuelveAtrasTest.php --filter "imagen_local_aunque"'`
   b. Candado en verde sobre la base:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-rollback-limpieza 1 './vendor/bin/pest tests/Unit/CdEsperaAlCiYVuelveAtrasTest.php --exclude-filter "imagen_local_aunque" --fail-on-empty-test-suite'`
   (todo el archivo menos el test en rojo: comprueba que el arnés modificado deja verdes los casos existentes y el candado
   antes de tocar `cd.yml`; el arquitecto comprobó que `--exclude-filter` existe en este Pest)
1. Cambiar `cd.yml` y aplicar el ajuste del punto 4 (`:371`).
2. Verificación de la tarea 1:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-rollback-limpieza 1 'set -e; ./vendor/bin/pest tests/Unit/CdEsperaAlCiYVuelveAtrasTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/CiSinTokenEnDiscoTest.php tests/Unit/ImagenEnMinusculasTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test tests/Unit/CdEsperaAlCiYVuelveAtrasTest.php; timeout 120 "$HOME/.local/bin/actionlint" -shellcheck= -pyflakes= -ignore "label \"municipal\" is unknown" .github/workflows/cd.yml'`
3. Commit: `git -c core.fsmonitor=false commit --only -- .github/workflows/cd.yml tests/Unit/CdEsperaAlCiYVuelveAtrasTest.php`
   (mensaje en español, sin atribución a IA).

## Tarea 2 — limpieza de GHCR con `/orgs` o `/users` según el dueño

### Cambio

En `.github/workflows/limpieza-ghcr.yml`, justo después de la línea `mb() { … }` (`:61`) y antes de `for PKG in $PAQUETES; do`,
insertar este bloque (basado en el de atencionvecino, con el comentario corregido y el error de `gh` en el mensaje;
misma sangría que las líneas vecinas):

```bash

          # El dueño puede ser una organización (Graneros-Municipalidad) o una
          # cuenta de usuario (muni-graneros), y la API de paquetes usa un
          # prefijo distinto para cada caso: con el equivocado la lista falla,
          # el paso solo avisa con ::warning y la limpieza no borra NADA con el
          # job en verde. Por eso el tipo se
          # consulta antes y, si no se puede, se falla en vez de adivinar.
          if ! TIPO="$(gh api "users/$OWNER" --jq .type 2>err.txt)"; then
              echo "::error::No se pudo consultar el tipo de $OWNER ($(head -c 200 err.txt)): la API de paquetes necesita /orgs o /users. No se borró nada."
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

y en `:65` y `:176` cambiar `"/users/$OWNER/packages/…"` por `"/$PREFIJO/$OWNER/packages/…"` (el resto de cada línea
igual). Forma literal exacta, sin llaves: `"/$PREFIJO/$OWNER/packages/container/$PKG/versions?per_page=100"` y
`"/$PREFIJO/$OWNER/packages/container/$PKG/versions/$ID"`. Nada más.

### Test — `tests/Unit/LimpiezaGhcrTest.php` (agregar casos al archivo existente, estilo Pest del archivo)

Agregar `use Symfony\Component\Process\Process;` junto al `use … Yaml` del archivo. Ayudante en el archivo, con prefijo
para no chocar con otros globales y el docblock `/** @return array{codigo: int, bitacora: string, salida: string} */`
(como `CdEsperaAlCiYVuelveAtrasTest.php:269`):
`function limpiezaGhcrCorrerConDobles(string $script, string $tipo, int $falloTipo = 0): array` que:
- crea un directorio temporal `$dir` (patrón de `CdEsperaAlCiYVuelveAtrasTest.php:277-317`) con el doble `"$dir/bin/gh"`
  (nowdoc `<<<'SH'`, `chmod("$dir/bin/gh", 0755)`) que primero hace `echo "gh $*" >> "$BITACORA"` y:
  - si los argumentos contienen `api users/graneros-municipalidad` y `--jq .type`: si `$FALLO_TIPO` ≠ 0 sale con ese
    código; si no, imprime `$TIPO_DUENO` y sale 0;
  - en cualquier otro caso imprime `error` en stderr y sale 1 (la lista falla: el script avisa y sigue sin borrar);
- corre `$script` (el `run` del paso; cada `it(...)` lo pasa con `function () use ($scriptLimpieza) { $r =
  limpiezaGhcrCorrerConDobles($scriptLimpieza(), 'Organization'); … }`, porque la closure `$scriptLimpieza` del archivo no es
  global y una función no la ve) con `Symfony\Component\Process\Process(['bash', '-c', $script])`,
  entorno `'PATH' => "$dir/bin:".getenv('PATH')`, `'BITACORA' => "$dir/bitacora"`, `GITHUB_REPOSITORY_OWNER=Graneros-Municipalidad`, `PAQUETES=rrhh-graneros`,
  `KEEP=3`, `SIMULAR=true`, `GH_TOKEN=x`, `TIPO_DUENO=$tipo`, `'FALLO_TIPO' => (string) $falloTipo`, directorio de trabajo `$dir` (ahí el script escribe `err.txt`);
- devuelve `['codigo' => …, 'bitacora' => …, 'salida' => stdout+stderr]` y borra el temporal en `finally`.

Casos, con estas descripciones literales:
1. `it('la limpieza de una organización usa la ruta /orgs de la API de paquetes')`: `limpiezaGhcrCorrerConDobles($scriptLimpieza(), 'Organization')`
   → código 0 y `expect($r['bitacora'])->toContain('gh api users/graneros-municipalidad --jq .type')
   ->toContain('/orgs/graneros-municipalidad/packages/container/rrhh-graneros/versions')` y
   `expect(str_contains($r['bitacora'], '/users/'))->toBeFalse()` (la
   consulta del tipo es `api users/…`, sin barra inicial, así que no choca).
2. `it('la limpieza de una cuenta de usuario usa la ruta /users')`: con `$scriptLimpieza(), 'User'` → contiene
   `/users/graneros-municipalidad/packages/container/rrhh-graneros/versions` y `expect(str_contains($r['bitacora'], '/orgs/'))->toBeFalse()`; código 0.
3. `it('si no puede saber el tipo de dueño falla sin borrar nada')`: `limpiezaGhcrCorrerConDobles($scriptLimpieza(), 'Organization', 1)` →
   código 1, salida contiene `No se pudo consultar el tipo de graneros-municipalidad` y `No se borró nada`, NO contiene
   `Tipo de dueño inesperado`, y la bitácora no contiene `packages/container`.
4. `it('un tipo de dueño desconocido falla sin borrar nada')`: con `$scriptLimpieza(), 'Bot'` → código 1, salida contiene
   `Tipo de dueño inesperado`, NO contiene `No se pudo consultar el tipo`, bitácora sin `packages/container`.
5. `it('ningún llamado a la API de paquetes escribe la ruta de usuario a mano', function () use ($scriptLimpieza): void {
   $script = $scriptLimpieza(); … })`,
   `expect(str_contains($script, '/users/$OWNER/packages'))->toBeFalse()`, `expect(substr_count($script, '/$PREFIJO/$OWNER/packages'))->toBe(2)` y `expect($script)->toContain('gh api -X DELETE "/$PREFIJO/$OWNER/packages/container/$PKG/versions/$ID"')`
   (strings PHP entre comillas simples). Límite aceptado: la línea de borrado real no se ejecuta en ningún test (todos
   simulan y la lista falla en el doble); la cubre solo este contrato textual.

Forma de las negaciones en toda la tarea 2: siempre `expect(str_contains($x, '…'))->toBeFalse()`. Prohibido
`->not->toContain(...)` con más de un argumento (en Pest el segundo argumento es otro patrón, no un mensaje: ver
`tests/Feature/WorkflowDeDespliegueTest.php:8-12`).

Rojo esperado sobre la base: 1, 3, 4 y 5 fallan; 2 pasa (con la base, la ruta ya es `/users` y no hay `/orgs/`).

### Cierre de la tarea 2 (en este orden)

0. Con los tests escritos y antes de tocar `limpieza-ghcr.yml`, rojo:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-rollback-limpieza 2 --rojo './vendor/bin/pest tests/Unit/LimpiezaGhcrTest.php'`
1. Cambiar `limpieza-ghcr.yml`.
2. Verificación de la tarea 2:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-rollback-limpieza 2 'set -e; ./vendor/bin/pest tests/Unit/LimpiezaGhcrTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test tests/Unit/LimpiezaGhcrTest.php; timeout 120 "$HOME/.local/bin/actionlint" .github/workflows/limpieza-ghcr.yml'`
3. Commit: `git -c core.fsmonitor=false commit --only -- .github/workflows/limpieza-ghcr.yml tests/Unit/LimpiezaGhcrTest.php`.

## Tarea 3 — documentación (sin test)

`docs/DESPLIEGUE.md:42`: `ghcr.io/muni-graneros/rrhh-graneros` → `ghcr.io/graneros-municipalidad/rrhh-graneros`.
`docs/DESPLIEGUE.md:206`: `APP_IMAGE=ghcr.io/muni-graneros/rrhh-graneros:<sha anterior> $COMPOSE up -d --wait` →
`APP_IMAGE=ghcr.io/graneros-municipalidad/rrhh-graneros:<sha anterior> $COMPOSE up -d --pull missing --wait`.
Nada más del archivo. Verificación:
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-rollback-limpieza 3 'grep -qF "APP_IMAGE=ghcr.io/graneros-municipalidad/rrhh-graneros:<sha anterior> \$COMPOSE up -d --pull missing --wait" docs/DESPLIEGUE.md && grep -qF "ghcr.io/graneros-municipalidad/rrhh-graneros" docs/DESPLIEGUE.md && ! grep -qF "ghcr.io/muni-graneros" docs/DESPLIEGUE.md'`
Commit: `git -c core.fsmonitor=false commit --only -- docs/DESPLIEGUE.md`.

## Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-rollback-limpieza final 'set -e; ./vendor/bin/pest tests/Unit/CdEsperaAlCiYVuelveAtrasTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/CiSinTokenEnDiscoTest.php tests/Unit/ImagenEnMinusculasTest.php --fail-on-skipped --fail-on-incomplete; ! grep -nE "ghcr\.io/(muni-graneros|graneros-municipalidad)/" .github/workflows/cd.yml; ./vendor/bin/pint --test tests/Unit/CdEsperaAlCiYVuelveAtrasTest.php tests/Unit/LimpiezaGhcrTest.php; timeout 120 "$HOME/.local/bin/actionlint" -shellcheck= -pyflakes= -ignore "label \"municipal\" is unknown" .github/workflows/cd.yml; timeout 120 "$HOME/.local/bin/actionlint" .github/workflows/limpieza-ghcr.yml'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-rollback-limpieza final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-rollback-limpieza final 'universal-pattern-detector --with-semgrep .'
```

En los escáneres, salida 1 = hallazgo alto: si está en un archivo de esta tarea se corrige; si es ajeno, `bloqueo.md`.

## Entorno local (lecciones del carril rrhh-ghcr-minusculas)

- El `vendor/` del worktree no tiene `spatie/laravel-passkeys` y el `php` local es 8.4: los tests de `tests/Feature/`
  no arrancan en local. Todo lo de este plan es `tests/Unit/` (no arranca la aplicación). Los Feature corren en el CI del PR.
- `actionlint` está en `$HOME/.local/bin/actionlint`. Sobre `cd.yml` con shellcheck se cuelga en este host (0 % de
  CPU, comprobado por el arquitecto el 4-dic: 4 min sin salida); por eso en `cd.yml` va con `-shellcheck= -pyflakes=` y
  `timeout`: valida sintaxis y expresiones del workflow, no el shell. Sobre la base sale 0 ignorando solo la etiqueta
  `municipal` del runner propio. `limpieza-ghcr.yml` sí va con shellcheck (sobre la base, 0 hallazgos, 0 s).
- Sobre la base, los cinco archivos Unit del plan pasan: 48 tests, 430 aserciones (comprobado por el arquitecto).

## Reintentos

Los pasos 0, 0a y 0b de la tarea 1 y el paso 0 de la tarea 2 se ejecutan una sola vez. Si ya hay un bloque `--rojo`
verde-registrado de esa tarea en `verificacion.txt` (y el commit de la tarea existe o el archivo ya cambió), es un
reintento: no se repiten, se corrige lo que observó la revisión y se sigue con la verificación y un commit nuevo (no
`--amend`). Si el archivo ya cambió y no hay rojo registrado, `bloqueo.md` y detenerse.

## Reglas

- Sin Docker, sin `composer install`/`npm`, sin `carga-segura` anidado ni `CARGA_MAX_*`.
- No tocar `.githooks`, `vendor/`, otros workflows ni otros archivos que los nombrados. No editar `verificacion.txt`.
- No relajar aserciones de tests existentes. Commits locales, en español, sin atribución a IA. Sin push.

## Fuera de alcance

- Los valores por defecto `ghcr.io/muni-graneros/rrhh-graneros:latest` de `APP_IMAGE` en `docker-compose.prod.yml`
  (el despliegue siempre pasa `APP_IMAGE`): otro carril.
- Los otros repos (atencionvecino ya lo tiene; paginaweb, ferias y plataforma van en sus carriles).
- PR, merge a develop: a cargo del arquitecto. Sin release a main ni despliegue.
- El paquete anterior a la transferencia (`ghcr.io/muni-graneros/rrhh-graneros`, en la cuenta de usuario) sigue gastando
  cuota y la limpieza nueva ya no lo toca: se limpia a mano o en otro carril.
- Tras el merge a main (no en este carril): lanzar `limpieza-ghcr.yml` por `workflow_dispatch` con `simular=true` y
  comprobar en el log `rrhh-graneros:` con versiones conservadas y ningún `::warning::No se pudo listar` (permiso del
  `GITHUB_TOKEN`/`GHCR_LIMPIEZA_TOKEN` sobre el paquete de la organización) antes de la primera ejecución programada.

## Por qué se selló con ARQ_CRITICA_PLAN=0

Cuatro rondas de crítica de Opus: cada una aceptó el diagnóstico y planteó puntos nuevos y menores (forma de
aserciones, comentarios, docblocks), sin objeciones repetidas. Todas las objeciones de las cuatro rondas se aplicaron a
este plan. La crítica de la ronda 4 no pudo comprobar dos cosas que el arquitecto sí verificó con Bash: `--exclude-filter`
en este Pest (sale 0 sobre la base) y `docker compose up --help` en el VPS (v5.8.0, `--pull always|missing|never`;
atencionvecino usa `--pull missing` en producción sobre un compose con `pull_policy: always`).

PLAN_LISTO
