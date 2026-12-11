# Plan sellado — Carril `fix-frankenphp-cve`: base de FrankenPHP 1.13.5 fijada por digest en el Dockerfile raíz

- **Repo:** `hefesto-scaffold` (Hefesto / KraftDo SpA, cuenta `buguenocesar92`). Nada municipal.
- **Worktree:** `/tmp/ai-worktrees/hefesto-scaffold-claude-fix-frankenphp-cve` · **Rama:** `bugfix/claude-frankenphp-cve` · **Base:** `origin/develop` (`0169748`).
- **Constructor:** Claude Sonnet sin interfaz. **Revisión:** otra casa que el constructor: `ARQUITECTO_CADENA=codex,gemini`, con `confirmar`. **Zona sensible (Docker):** la aprobación queda provisional hasta la confirmación cruzada.

## Diagnóstico

1. `Dockerfile:151` es `FROM dunglas/frankenphp:1.13.4-php8.5-alpine`, sin `@sha256:`. Es la única línea del repo que nombra esa base (verificado con grep sobre todo el worktree, excluyendo `vendor/`, `node_modules/`, `.git/` y `.superpowers/`).
2. Un escaneo con Trivy hecho el 2026-11-13 sobre esa base encontró **CVE-2026-78661** (ALTO, con arreglo) en `golang.org/x/net`, dentro del binario de FrankenPHP. La 1.13.5 lo corrige.
3. El comentario de `Dockerfile:137-150` explica por qué la versión va completa y dice «Para subirla: se cambia el número acá a propósito, en su propio commit». No menciona el digest: hay que actualizarlo.
4. Las demás menciones de FrankenPHP en el repo son lógica que **no afirma una versión** y no cambia: `tools/auditar.sh:141-150` (su regex `dunglas/frankenphp:[0-9]+\.[0-9]+\.[0-9]+-php[0-9]+\.[0-9]+` sigue aceptando una etiqueta seguida de `@sha256:...`) y `tests/Feature/HigieneDeDespliegueTest.php:259-283` (su regex `^\d+\.\d+\.\d+-php\d+\.\d+` también acepta `@sha256:`; el test actual debe seguir en verde). `tests/Feature/CandadosDelEcosistemaTest.php:20` solo cita el nombre de la imagen en un docblock. No hay referencias en `docker-compose.yml`, `docker-compose.prod.yml`, `presets/**`, `docs/**`, `README*.md` ni `.github/workflows/**` (grep de `frankenphp:`, `1.13.` y `php8.5-alpine`).
5. Los presets no traen Dockerfile de FrankenPHP: el único Dockerfile de `presets/` es `presets/python-fastapi/archivos/services/automation/Dockerfile` (`python:3.12.9-slim`). Los proyectos generados heredan el `Dockerfile` raíz, así que **un solo archivo** corrige la base de todos. No hay nada más que cambiar a la vez para que el repo quede coherente, salvo el `CHANGELOG.md` (sección «Sin publicar»).
6. Referencia ya verificada en la rama aprobada `feature/codex-v6-base-images` (`docker/base/php-runtime/Dockerfile:4`): `dunglas/frankenphp:1.13.5-php8.5-alpine@sha256:a7a2edb7ae75b5be7c366ca2ab4bc23f3940bb5ac9f89f5d0e4296815f75f6de`. El 2026-11-13, `docker buildx imagetools inspect dunglas/frankenphp:1.13.5-php8.5-alpine` devolvió ese mismo `Digest`. **El constructor lo vuelve a obtener él mismo** y usa el que obtenga; si difiere del de este plan, usa el suyo y lo anota en el commit.
7. Por qué no lo detectó el CI: `.github/workflows/ci.yml:152-176` solo corre `trivy fs` sobre el código del repo, no `trivy image` sobre la imagen construida. Eso queda fuera de alcance (ver abajo).
8. Construir la imagen completa exige credenciales privadas: el stage `vendor` (`Dockerfile:61-69`) lee el secreto de BuildKit `composer_auth` (`required=false`) para bajar paquetes privados (`hefesto/laravel-ui`, `hefesto/laravel-shared`). Sin token, `composer install` falla. El stage final no tiene nombre (`Dockerfile:151`), así que tampoco sirve `--target`. Por eso la verificación de la Tarea 3 escanea la imagen base por digest (no necesita credenciales) y el build completo es opcional.
9. Trivy no está instalado en el host: se usa su imagen Docker fijada por digest, la misma de la rama de referencia (`tools/dev/base-images.sh:7` allí): `aquasec/trivy:0.76.2@sha256:8f6bb947dbc528902e11f2f5be52f7b519f6a39d5d148f41166f2040499768fb` (digest comprobado con `imagetools inspect` el 2026-11-13).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es el cambio de una línea de configuración y un test de una sola regla; no hay familias de objetos ni acoplamiento que abstraer.

## Reglas para el constructor (valen para todas las tareas)

- TDD: primero el test (rojo con `verificar.sh <slug> <N> --rojo '<cmd>'`), después el cambio mínimo, después el verde con `verificar.sh <slug> <N> '<cmd>'`.
- Un commit local por tarea con cambios: `git commit --only -- <rutas>`. Mensaje en español con el porqué, Conventional Commits. **Sin `Co-Authored-By` ni atribución a IA.** Nunca `--no-verify`. Sin `rebase`, `squash` ni `--amend`.
- No tocar nada fuera de los archivos listados. No tocar `.superpowers/` (salvo `bloqueo.md`), `~/.claude`, `~/.config-claude` ni el arnés de revisión. No `push`, PR, merge ni `docker push`. No instalar toolchains.
- El worktree nace sin `vendor/`: correr `composer install --no-interaction` antes de los tests PHP. Nunca `make test`.
- Tests PHP: `TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh frankenphp-cve <args de pest>`. Pint: `./vendor/bin/pint --test` en el host (no `test-aislado.sh --pint`).
- Docker: toda imagen es `nombre:etiqueta@sha256:<digest real>` obtenido con `docker buildx imagetools inspect`; nunca `:latest`, nunca un digest escrito de memoria.
- No se migra el Dockerfile raíz a `hefesto-php-runtime` ni se tocan otras imágenes (ver «Fuera de alcance»).
- No abrir archivos `.env`, llaves ni credenciales. Si el build completo pide credenciales, no buscarlas: registrar «omitido por credenciales» y seguir con el escaneo de la base.
- Los tests de este plan son el contrato: no se cambian, quitan ni debilitan casos. Si algo parece equivocado, escribir `bloqueo.md` con la evidencia.
- Comentarios y mensajes en español; identificadores en inglés.

## Tarea 1

**Test candado: la base de FrankenPHP del Dockerfile raíz lleva digest y no baja de 1.13.5 (se escribe primero y debe salir en rojo).**

Archivos: `tests/Feature/HigieneDeDespliegueTest.php` (agregar el test nuevo justo DESPUÉS del test existente `la imagen base de FrankenPHP está fijada a una versión concreta`, línea ~283, y ANTES de `la imagen sabe decir si está sana, y lo dice con una shell`).

Test completo, listo para pegar:

```php
it('la imagen base de FrankenPHP va fijada por digest y no baja de la 1.13.5', function () {
    // La 1.13.4 trae CVE-2026-78661 (ALTO, golang.org/x/net dentro del binario
    // de FrankenPHP); la 1.13.5 lo corrige. Una etiqueta con versión completa
    // sigue siendo mutable: el mantenedor puede republicarla. Solo el digest
    // garantiza que dos construcciones del mismo commit usan los mismos bytes,
    // y que subir la base es siempre un cambio visible en un commit.
    //
    // Para subirla: `docker buildx imagetools inspect dunglas/frankenphp:<tag>`
    // y se pega el `Digest` tras la etiqueta, en su propio commit.
    preg_match_all(
        '/^FROM\s+dunglas\/frankenphp:(\S+)/mi',
        (string) file_get_contents(base_path('Dockerfile')),
        $etapas
    );

    expect($etapas[1])->not->toBeEmpty('el Dockerfile ya no parte de una imagen de FrankenPHP');

    foreach ($etapas[1] as $referencia) {
        expect($referencia)->toMatch(
            '/@sha256:[a-f0-9]{64}$/',
            "«{$referencia}» no va fijada por digest: agrega @sha256:<digest> (docker buildx imagetools inspect)"
        );

        $version = [];
        expect(preg_match('/^(\d+)\.(\d+)\.(\d+)-php/', $referencia, $version))
            ->toBe(1, "«{$referencia}» no trae una versión completa de FrankenPHP");

        expect(version_compare("{$version[1]}.{$version[2]}.{$version[3]}", '1.13.5', '>='))
            ->toBeTrue("FrankenPHP {$version[1]}.{$version[2]}.{$version[3]} trae CVE-2026-78661: la base no puede ser menor que 1.13.5");
    }
});
```

(Comprobado fuera del repo con `php -r` sobre seis referencias: `1.13.4` sin digest falla; `1.13.4` con digest falla por versión; `1-php8.5…` con digest falla por no traer versión completa; `1.13.5`, `1.13.10` y `1.14.0` con digest pasan.)

Verificación:
- Rojo (el Dockerfile sigue en 1.13.4 sin digest): `bash $S/verificar.sh fix-frankenphp-cve 1 --rojo 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh frankenphp-cve tests/Feature/HigieneDeDespliegueTest.php --filter="fijada por digest"'`
- Salida esperada del rojo: 1 failed, con el mensaje «no va fijada por digest». Los demás tests del archivo siguen pasando.
- Commit de esta tarea: `git commit --only -- tests/Feature/HigieneDeDespliegueTest.php` con mensaje p. ej. `test(docker): candado que exige base de FrankenPHP por digest y >= 1.13.5`.

Criterios de aceptación: el test nuevo falla en rojo por el motivo correcto (digest ausente), no por error de sintaxis; el resto del archivo no se modifica.

## Tarea 2

**Subir la base del Dockerfile raíz a 1.13.5 con digest (deja el test en verde).**

Archivos: `Dockerfile`, `CHANGELOG.md`.

1. Obtener el digest: `docker buildx imagetools inspect dunglas/frankenphp:1.13.5-php8.5-alpine` y copiar la línea `Digest:` (esperado `sha256:a7a2edb7ae75b5be7c366ca2ab4bc23f3940bb5ac9f89f5d0e4296815f75f6de`; comprobar que coincide con la rama de referencia y, si no, usar el obtenido y decirlo en el commit).
2. `Dockerfile:151` pasa a exactamente (con el digest obtenido):

```dockerfile
FROM dunglas/frankenphp:1.13.5-php8.5-alpine@sha256:a7a2edb7ae75b5be7c366ca2ab4bc23f3940bb5ac9f89f5d0e4296815f75f6de
```

3. En el comentario `Dockerfile:137-150` ajustar solo lo necesario: decir que la etiqueta lleva además el digest (la etiqueta con versión completa sigue siendo mutable) y que para subirla se corre `docker buildx imagetools inspect dunglas/frankenphp:<etiqueta>` y se pega el `Digest`. Mencionar que 1.13.5 cierra CVE-2026-78661. No tocar nada más del Dockerfile (ni el `apk upgrade`, ni el HEALTHCHECK, ni los demás `FROM`).
4. `CHANGELOG.md`: en «Sin publicar», una entrada breve (estilo de las existentes) «FrankenPHP 1.13.5 fijado por digest»: sube de 1.13.4 por CVE-2026-78661 en `golang.org/x/net`, y el test candado exige digest y versión mínima.
5. Ningún otro archivo cambia: `tools/auditar.sh` y el test existente de etiqueta flotante siguen valiendo tal cual (Diagnóstico 4).

Verificación:
- Verde del test nuevo y de todo el archivo: `bash $S/verificar.sh fix-frankenphp-cve 2 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh frankenphp-cve tests/Feature/HigieneDeDespliegueTest.php'`
- Salida esperada: al menos los tests de `HigieneDeDespliegueTest.php` pasan, 0 failed, incluido `la imagen base de FrankenPHP va fijada por digest y no baja de la 1.13.5` y `la imagen base de FrankenPHP está fijada a una versión concreta`.
- Además: `bash $S/verificar.sh fix-frankenphp-cve 2 'bash tools/auditar.sh . | grep -E "FrankenPHP"'` debe mostrar «Imagen base de FrankenPHP fijada a una versión concreta» (si `auditar.sh` exige otros argumentos, el constructor lee su cabecera y los usa; es solo comprobación, no se edita).
- Commit: `git commit --only -- Dockerfile CHANGELOG.md`, p. ej. `fix(docker): sube FrankenPHP a 1.13.5 fijado por digest (CVE-2026-78661)`.

Criterios de aceptación: `git diff origin/develop -- Dockerfile` solo cambia la línea del `FROM` de FrankenPHP y su comentario; el digest sale de `imagetools inspect` ejecutado por el constructor; el test de la Tarea 1 pasa a verde.

## Tarea 3

**Verificación con Trivy (sin cambios de código; no hay commit).**

Trivy no está en el host: se usa su imagen Docker fijada por digest. Sea `T='aquasec/trivy:0.76.2@sha256:8f6bb947dbc528902e11f2f5be52f7b519f6a39d5d148f41166f2040499768fb'` (volver a comprobarlo con `docker buildx imagetools inspect aquasec/trivy:0.76.2`; si el digest difiere, usar el obtenido).

a) **Rojo de contraste** (demuestra que el escaneo detecta el problema en la base vieja):
`bash $S/verificar.sh fix-frankenphp-cve 3 --rojo 'docker run --rm -v /var/run/docker.sock:/var/run/docker.sock:ro -v hefesto-trivy-cache:/root/.cache '"$T"' image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 dunglas/frankenphp:1.13.4-php8.5-alpine'`
Esperado: salida 1 y `CVE-2026-78661` en el listado. Si la base de datos de Trivy de ese día ya no lo lista, anotarlo en la verificación y seguir (no es bloqueo).

b) **Verde sobre la base nueva, por digest**: la referencia exacta que quedó en `Dockerfile:151`:
`bash $S/verificar.sh fix-frankenphp-cve 3 'REF="$(grep -m1 -E "^FROM[[:space:]]+dunglas/frankenphp:" Dockerfile | awk "{print \$2}")" && docker pull "$REF" && docker run --rm -v /var/run/docker.sock:/var/run/docker.sock:ro -v hefesto-trivy-cache:/root/.cache '"$T"' image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 "$REF"'`
Esperado: salida 0, sin hallazgos CRITICAL/HIGH con arreglo. Si aparece otro hallazgo con arreglo en la 1.13.5, escribir `bloqueo.md` con la salida (no se silencia con un `.trivyignore`, no se baja de versión).

c) **Build completo, opcional**: `docker compose build app` solo si el entorno ya tiene el secreto de composer configurado (sin buscarlo ni leerlo). Si el build falla por credenciales del stage `vendor`, registrar «omitido por credenciales privadas; cubierto por el escaneo de la base» y continuar. Si el build termina, escanear la imagen resultante con el mismo comando de (b) cambiando `"$REF"` por la etiqueta local de la imagen (la que muestre `docker compose images`/`docker images`), y esperar salida 0.

Criterios de aceptación: (a) falla por CVE-2026-78661 o queda anotado por qué no; (b) sale 0; `verificacion.txt` guarda ambos códigos de salida reales.

## Verificación final (antes de `revisar`)

```bash
bash $S/verificar.sh fix-frankenphp-cve final 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh frankenphp-cve tests/Feature/HigieneDeDespliegueTest.php tests/Feature/CandadosDelEcosistemaTest.php && ./vendor/bin/pint --test && git diff --check origin/develop && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```

Salida esperada: Pest sin fallos, Pint sin diferencias, sin errores de espacios, y los dos escáneres con salida 0 (salida 1 = hallazgo alto: se corrige). Repetir el escaneo de la Tarea 3(b) sobre el estado final. `git status` limpio y `git diff origin/develop --stat` mostrando solo `Dockerfile`, `CHANGELOG.md` y `tests/Feature/HigieneDeDespliegueTest.php`. (No hay workflows tocados, así que `check-workflow-policy.sh` no aplica.)

## Fuera de alcance

- Migrar el Dockerfile raíz a `hefesto-php-runtime` (otro carril: `feature/codex-v6-base-images`).
- Otras imágenes del Dockerfile raíz sin digest, **sin arreglarlas**: `Dockerfile:8` `composer:2` (etiqueta flotante mayor) y `Dockerfile:99` `node:26-alpine`.
- Otras imágenes sin digest en el repo: `mariadb:11` y `redis:7-alpine` (`docker-compose.yml:104,139`, `docker-compose.prod.yml:118,142`, `.github/workflows/ci.yml`, `generador.yml`), `postgres:17-alpine` (`tools/aplicar-motor-db.php`), `tailscale/tailscale:stable` y `cloudflare/cloudflared:latest` en `presets/terreno/archivos/docker-compose.tunnel.yml:17,32` (esas dos son además `:stable`/`:latest`, contra la regla), y `python:3.12.9-slim` / `redis:7.4.2-alpine` en el preset `python-fastapi`.
- Hacer que `tools/auditar.sh` exija digest (hoy solo exige versión completa y se ejecuta sobre repos hermanos).
- Agregar `trivy image` de la imagen construida al CI (`.github/workflows/ci.yml:152-176` solo hace `trivy fs`) o a `docs/CI-CD-SUPPLY-CHAIN.md`.
- Regenerar o republicar sistemas ya generados: cada uno recibe la corrección al traerse el Dockerfile nuevo.

## Dudas para el arquitecto

1. ¿El test candado debe vivir en `HigieneDeDespliegueTest.php` (decisión tomada, es el hogar de los candados de Docker) o en un archivo aparte? Si el estilo de la rama prefiere archivos por tema, moverlo es trivial.
2. ¿Se quiere que `tools/auditar.sh` vigile también el digest en los repos hermanos? Lo dejé fuera por ser de ámbito distinto (se ejecuta sobre otros repos).
3. La salida de la Tarea 3(a) depende de que la base de datos de Trivy siga listando CVE-2026-78661 para la 1.13.4; lo dejé como evidencia no bloqueante.

PLAN_LISTO
