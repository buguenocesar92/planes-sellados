# hefesto-laravel-acceso — hallazgos de seguridad (5-dic, cerrado el 6-dic-2026)

Repo: Hefesto-spa/hefesto-laravel-acceso
Estado inicial: `develop` 75aca41, **CI de develop en rojo** desde el merge de #17 (ReadmeTest: «el CHANGELOG no debe prometer una versión»); `main` e331835 = v0.3.0. Los PR abiertos (#18 ci/sin-xeon y #10 en borrador) no tocan estos hallazgos.
Qué hice: rama `bugfix/acceso-hallazgos-seguridad-5dic` (worktree `/home/cesar/Dev/ai-worktrees/acceso-seguridad-hallazgos-5dic`), TDD por hallazgo, PR → develop, release → main.
PR: #21 https://github.com/Hefesto-spa/hefesto-laravel-acceso/pull/21   Merge develop: fcdba04
Release: #22 https://github.com/Hefesto-spa/hefesto-laravel-acceso/pull/22   Release main: 7e796ad (`git merge-base --is-ancestor fcdba04 origin/main` ✔; contenido main == develop)
CI: #21 verde (Pint+PHPStan+Pest, MariaDB, PostgreSQL; run 47662030467). #22 verde (push y PR). Push a main 7e796ad: success (run 47662495880).
Producción: no despliega (es una librería Composer). Los sistemas adoptan con `composer update` cuando haya tag.

## Qué corregí (commits en develop/main)

| # | Hallazgo | Commit | Corrección |
|---|---|---|---|
| 1 | `SesionSso`: bypass de MFA por `amr` | 63dad53 | El `amr` acredita solo con `mfa`, o con conocimiento (`pwd`/`pin`) + posesión (`otp`/`hwk`/`swk`), los dos en `amr_aceptados`. Las combinaciones son constantes públicas (`AMR_CONOCIMIENTO`, `AMR_POSESION`). Quedan fuera `sms`/`tel` y la biometría. El `acr` va aparte, solo con niveles configurados explícitamente. **Rompe** para quien aceptaba métodos sueltos. |
| 2 | `src/Support/MfaStepUp.php` `requiresTwoChannels()` | — | **No aplica: no existe.** Ni el archivo ni el método existen en este paquete (ninguna rama ni commit: `git log --all -S requiresTwoChannels` vacío), ni en ningún repo de Hefesto en ~/Dev/personal. Aquí no hay step-up, dispositivo de confianza ni varios canales: el único canal es el correo y, sin código, la verificación no se cumple (falla cerrado). No inventé una clase para «arreglarla». Si el hallazgo viene de otro repo, hay que reubicarlo. |
| 3 | `Ingresar`: hash sin sal del correo en la auditoría | 21498ff | Intento denegado: `hash_hmac('sha256', Acceso::normalizarCorreo($correo), pepper)`, con el pepper dedicado `ACCESO_AUDITORIA_PEPPER` → `acceso.auditoria.pepper`. El pepper no se guarda en la base y no se usa APP_KEY. Sin pepper, el intento queda sin `cuenta` (nunca un hash reversible). Intento permitido: sin derivado del correo; lo identifica el id interno (causer). La normalización vive en un solo lugar y la comparte el limitador. |
| 4 | CI: `shivammathur/setup-php@v2` sin fijar | 390ffae | Fijado a `eb7c497e18156a6bbabfef1d3a82760b9eda3962` (2.40.0 = `v2` actual, el sha mayoritario en la organización; verificado con `git ls-remote`). `actions/checkout@v4` → `11d5960a…` (v4.4.0), por el mismo criterio. `permissions: contents: read` se mantiene, sin permisos por job. |
| + | activity_log en 0.3 | ec8694d | README «Actualizar desde 0.2» con el orden. CHANGELOG: **Rompe** (procedimiento de 0.3.x aclarado). |
| + | Rojo heredado de develop | d26040b | La entrada de tenancy de #17 pasa a `[Sin publicar]` (v0.3.0 no la contiene) y `ReadmeTest` acota el tramo hasta la primera versión publicada, no hasta `[0.2.0]`. |

### Precisión sobre activity_log (corrige la premisa del encargo)
El paquete **no trae** la migración de `activity_log` ni un comando de instalación. Sale de spatie (`vendor:publish --tag=activitylog-migrations`), y spatie llega con el propio `composer update` del paquete, así que no se puede migrar *antes* de actualizar. El orden correcto es: actualizar, publicar y commitear las migraciones, y correr `migrate --force` **antes de que el código nuevo atienda**. Modos de fallo comprobados:
- sin spatie instalado: el provider falla al arrancar (`RuntimeException`);
- sin la tabla: la app **arranca**, pero el primer intento de acceso lanza `QueryException: no such table: activity_log` (comprobado con un test temporal, no commiteado).

## Evidencia de los tests (rojo → verde)
- H1: `BYPASS: un amr con un solo método…` en rojo con «"pwd" solo es un único factor…» (`true` en vez de `false`). También estaban en rojo «combinaciones admitidas» y «los dos factores tienen que estar aceptados». `["mfa"]` y `["pwd","otp"]` pasan.
- H3: 4 rojos. Se esperaba el HMAC y llegaba `acceso-panel:cuenta:36324b2c…` (SHA-1 sin sal); sin pepper y en el permitido aparecía la clave `cuenta`.
- H4: rojo con «ci.yml › «test» usa «actions/checkout@v4» sin fijar a un sha».
- README: rojo con «el README no tiene la sección de actualización desde 0.2».
- Final local: **189 passed (641 aserciones)**; PHPStan nivel 8 `[OK] No errors`; Pint `passed`. Línea base de develop: 175 verdes + 1 rojo.

## Qué quedó a medias / pendiente
- **Tag no publicado.** El repo usa tags (v0.1.0…v0.3.0), pero su pre-push versionado rechaza el push de tags salvo `HUMAN_OVERRIDE=1`: «los tags los publica César a mano». No lo forcé. Sugerencia: **v0.4.0** (hay un cambio **Rompe**; en 0.x va en la minor), sobre `7e796ad`, renombrando antes `[Sin publicar]` en el CHANGELOG. Verificar con `git merge-base --is-ancestor 7e796ad v0.4.0`.
- **Hallazgo 2 sin corregir porque no existe en este repo** (ver arriba). Hay que confirmar de qué repo venía.
- **En cada sistema que adopte**: definir `ACCESO_AUDITORIA_PEPPER`, revisar `acceso.sso.amr_aceptados` si exime al SSO y seguir el orden de `activity_log`.
- La llave del **limitador** (cache) sigue siendo `sha1(correo_normalizado)`. Ya no se escribe en el log; si el store de cache se considera expuesto, conviene pasarla también a HMAC (fuera del alcance de este encargo).
- Incidencia: el guardián de secretos del host marcó una contraseña ficticia en un test (el repo excluye `tests/` en `.gitleaks.toml`, pero el guardián no). Cambié el test para usar la clave de la factory y rehíce el commit **antes** del primer push (sin force-push).
