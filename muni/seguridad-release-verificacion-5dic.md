# Verificación del informe de release — `seguridad-graneros` 5-dic-2026

Verificación independiente de `/home/cesar/Dev/reports/muni/seguridad-graneros-release-20261205.md`.
Sólo lectura: **no se editó el informe del release**.

> **Nota de versión.** El informe del release cambió **tres veces durante** esta verificación
> (217 → 271 → 290 → 309 líneas; otra sesión lo reescribió a las 08:45, 09:04 y 10:58). La tabla de
> abajo se midió sobre la **versión de 309 líneas** (la que está en disco), con la excepción de las
> filas que se marcan como «medido a las 09:xx», que se volvieron a contrastar porque el estado de
> producción y el manual cambiaron a media mañana. **El release que se documenta ya no es el estado
> actual de producción**: `main` avanzó a `4181147d` (PR #425 fusionado a las 13:25 UTC) y el manual
> se regeneró con 108 capturas y 123 páginas. Ver §4.

**Fuentes:** API de GitHub con `GH_TOKEN` de la cuenta `muni-graneros` sobre `Graneros-Municipalidad/`
(`seguridad-graneros`, `atencionvecino`, `discapacidad-graneros`, `laravel-muni-shared`,
`laravel-arcop-panel`, `control-acceso-graneros`, `ferias-api-graneros`, `dispositivos-graneros`);
las islas del VPS municipal por `ssh graneros` (`app-seguridad` uid 1008, `app-inclusion` uid 1004 —
donde corre `discapacidad-graneros`); `curl https://seguridad.municipalidadgraneros.cl/`; el árbol
desplegado en `/srv/app-seguridad/repo`; los clones locales `~/Dev/muni/seguridad-graneros` y
`~/Dev/muni/laravel-muni-shared`; y los artefactos en `~/Dev/reports/muni/`.

**Veredicto global:** el informe **no miente sobre lo que hizo**. Todo el estado de producción que
describe se comprobó y se cumple, en `seguridad-graneros` y también en `discapacidad-graneros`. Las
mediciones de privacidad (0 en las tres comprobaciones, 2 cosas abiertas), la imagen, los sha, los
contenedores, las migraciones, el texto legal y el APK están donde el informe dice. Las decisiones
que deja para César son reales y comprobables.

Lo que falla son **cifras desactualizadas** (commits, capturas, páginas), **contradicciones internas**
y **hechos que el informe no dice**, entre ellos dos que cambian el riesgo real del conjunto: el
**500 de ARCOP que quedaba vivo en los sistemas generados por el scaffold** y el **gate de secretos
que se puede saltar en 129 repos**.

---

## 1. Tabla de verificación

### 1.1 Estado de producción — `seguridad-graneros`

| # | Afirmación del informe | Veredicto | Evidencia |
|---|---|---|---|
| 1 | `main` = `f88b40ba` (release en producción) | **VERIFICADA** (a las 09:12 UTC) | `gh api …/commits/f88b40ba` → `f88b40ba93d08d02ef0465f37945238ece0c3749`, «Merge pull request #415 from Graneros-Municipalidad/develop», 2026-12-05T09:03:33Z. **Ver §4: `main` ya es `4181147d`** |
| 2 | Etiqueta `v1.3.13` | **VERIFICADA** | `git/refs/tags/v1.3.13` → tag anotado `9e62b38d` → commit `f88b40ba93d0…`, tagger 2026-12-05T09:13:19Z |
| 3 | Merge a `main` vía PR #415 | **VERIFICADA** | `base=main`, `head=develop`, `merged=true`, `merge_commit_sha=f88b40ba…`, `merged_at=2026-12-05T09:03:33Z` |
| 4 | Despliegue: run `47502443353`, jobs «Construir, revisar y publicar la imagen» ✅ y «Instalar en el VPS municipal» ✅, hecho 09:12 UTC | **VERIFICADA** | `gh run view 47502443353`: `conclusion=success`, `headSha=f88b40ba…`, `createdAt=09:05:43Z`, `updatedAt=09:12:17Z`; los dos jobs en `success` |
| 5 | Imagen `ghcr.io/graneros-municipalidad/seguridad-graneros:f88b40ba…` en los 4 contenedores de la app | **VERIFICADA** (a las 09:12) | `docker ps`: `frankenphp`, `worker`, `worker-lento`, `reverb` con esa imagen exacta. (Los otros 5 no son de la app, así que «4» es correcto) |
| 6 | 9/9 contenedores `healthy`, con la lista de nombres | **VERIFICADA** | Los 9 existen y están `healthy`: frankenphp, worker, worker-lento, reverb, mariadb, redis, osrm, vision, transcriptor |
| 7 | `.ultimo-sha-desplegado` = `f88b40ba93d08d02ef0465f37945238ece0c3749` | **VERIFICADA** (a las 09:12) | Lectura directa del fichero en la isla: coincide byte a byte. **Medido a las 11:xx: ahora es `4181147d86759f6c2bafe60d29a1bc78635332b3`** (§4) |
| 8 | Migración `2026_11_30_120000_minimizar_evidencia_de_cedula_presencial` → **Ran** | **VERIFICADA** | `php artisan migrate:status`: `[22] Ran` |
| 9 | Migración hermana `codigos_de_consulta_hash_unico_y_canal` ya aplicada, no aborta el lote | **VERIFICADA** | `migrate:status` la lista como `[21] Ran`, con batch anterior (21 vs 22) |
| 10 | Fase `posterior`: `total=0 max_id=0 con_run_hash=0 no_descifran=0 columna_run_hash=no run_hash_otros_metodos=0 malformadas=0` | **VERIFICADA** | Salida literal del comando en producción: idéntica, carácter por carácter |
| 11 | Residuo histórico (`historicas`) = 0 | **VERIFICADA** | `privacidad:comprobar-evidencia-cedula historicas` → `0` |
| 12 | `privacidad:reparar-anonimizaciones` (simulación): 0/0/0/0 | **VERIFICADA** | Salida literal de los cuatro contadores en `0`, con la línea «Modo simulación» |
| 13 | `privacidad:diagnostico`: siguen **2** cosas abiertas | **VERIFICADA** | Salida literal: «Faltan 2 cosas para que el módulo funcione», las dos citadas |
| 14 | Texto legal del sitio: «se tratan **conforme a la Ley 19.628**… **El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027**» | **VERIFICADA** | `curl` → el texto exacto. Una sola mención a 19.628; ninguna redacción «según la Ley 21.719» |
| 15 | `APLICAR_MIGRACIONES` apagada después del despliegue | **VERIFICADA** | `gh variable list` → `false`, actualizado `09:13:17Z`, un minuto **después** de que terminara el run |
| 16 | Corte: 18 s (mayor tramo 17 s) | **VERIFICADA** | Log del run: «18 s (mayor tramo: 17 s). Sondeos sin respuesta: 17 de 63.» |
| 17 | Respaldo hecho por el propio deploy **antes** de migrar | **VERIFICADA** | Log: «respaldo ya hecho. Apagar la variable al terminar.» + fichero nuevo `/srv/app-seguridad/repo/respaldos/seguridad-graneros-20261205-060855.sql` (5-dic 06:08, anterior al despliegue de 09:12) |
| 18 | APK `v1.3.13` compilado, firmado y publicado | **VERIFICADA** | Release `v1.3.13` publicada 09:18:18Z con los 4 assets (`.apk`, `.sha256`, mapping) |
| 19 | APK sincronizado al VPS | **VERIFICADA** | `/srv/app-seguridad/repo/storage/app/apks/terreno-10313.apk` (3 490 853 bytes, 5-dic 06:18) y su copia en el volumen Docker |
| 20 | «el servidor sirve `version_code 10313`» | **VERIFICABLE** | Coherente con el nombre del fichero (`terreno-10313.apk`) y la release (`1.3.13`), pero el `AndroidManifest.xml` va compilado (AXML binario) y no se pudo extraer el `versionCode` sin `aapt`. No está leído del manifiesto |
| 21 | `isla-comprobar.sh`: 9 contenedores sanos, Octane como `www-data`, `APP_KEY` cargada, `production / debug=false`, la isla responde | **VERIFICADA** | Ejecución del script: 9 contenedores `healthy`; §1 arranque con `www-data`; §3 «hay clave»; §4 «production / debug=false»; §5 `/up → 204`, `/login → 200`, `/denuncia → 200» |
| 22 | Línea base: la isla corría `b433ff78` (PR #407, 4-dic) | **VERIFICADA** | PR #407: `merge_commit_sha=b433ff7847f60043bee324911dfb57de76d443d6`, `merged_at=2026-12-04T10:41:29Z` |
| 23 | `TERRENO_VERSION_MINIMA` está en 0 (no rechaza ningún APK viejo) | **VERIFICADA** | `config('despacho.terreno_version_minima')` → `0`; la variable no está en el entorno, luego aplica el default del código |
| 24 | `grabacion-de-terreno` figura encendida en producción | **VERIFICADA** | Tabla `features`: `value="true"`, `updated_at=2026-11-17 06:06:09` |
| 25 | `apk-firmado` sin revisores obligatorios | **VERIFICADA** | `GET /environments`: el environment `apk-firmado` existe (creado 2026-10-01) con `protection_rules: [branch_policy]` y **sin** `required_reviewers`; además `can_admins_bypass: true` |
| 26 | `PRIVACIDAD_RAT_APROBADO` sin definir ⇒ puerta fail-closed | **VERIFICADA** | `config('privacidad.rat_aprobado')` en producción → `false`; `VariableDeEntorno::interruptor()` devuelve el valor por omisión cuando el valor viene vacío, y el default en `config/privacidad.php` es `false` |
| 27 | 0 menciones de `privacidad.rat_aprobado` en `app/` | **VERIFICADA** | `grep -rn rat_aprobado /srv/app-seguridad/repo/app/` → 0 resultados |
| 28 | `information_schema.COLUMNS` sin columna `run_hash` en toda la base | **VERIFICABLE** | La salida del propio comando lo confirma (`columna_run_hash=no`), pero la consulta directa no pudo ejecutarse: el `root` de MariaDB rechaza la contraseña que se pudo pasar por shell. Consistente con la comprobación que sí corrió |
| 29 | `HEALTH_TO_ADDRESS` ausente en producción (decisión n.º 12) | **VERIFICADA** | No aparece en `gh variable list`; `config/health.php:72` la resuelve con `env('HEALTH_TO_ADDRESS', '')` y `.env.example:779` la deja vacía. 7 618 corridas del check «destinatario» en la tabla de salud, todas sin destinatario |

### 1.2 El segundo sistema: `discapacidad-graneros`

| # | Afirmación | Veredicto | Evidencia |
|---|---|---|---|
| 30 | `main` = `f620588a` | **VERIFICADA** | `gh api …/commits/main` → `f620588a`, «Merge pull request #154 … Release: la acreditación presencial deja de guardar un hash reversible del RUN», 2026-12-05T10:03:53Z |
| 31 | PR #153 (`feature/privacidad-cifula-sin-hash` → `develop`) y PR #154 (`develop` → `main`) | **VERIFICADA** | #153: `merged=true` 09:57:41Z. #154: `merged=true` 10:03:53Z |
| 32 | Imagen `sha-f620588` corriendo en frankenphp, worker y reverb, los tres `healthy` | **VERIFICADA** | Isla `app-inclusion` (uid 1004): `discapacidad-graneros-frankenphp`, `-worker`, `-reverb` con `ghcr.io/graneros-municipalidad/discapacidad-graneros:sha-f620588`, los tres `healthy` |
| 33 | Migración `2026_12_05_090000_minimizar_evidencia_de_cedula_presencial` → **Ran** | **VERIFICADA** | `migrate:status` en la isla: `[8] Ran` |
| 34 | Fase `posterior` = 0 | **VERIFICADA** | Salida literal: `total=0 max_id=0 con_run_hash=0 no_descifran=0 columna_run_hash=no run_hash_otros_metodos=0 malformadas=0` |
| 35 | En producción `privacidad_solicitudes` y `privacidad_bitacora` están en **0 filas** | **VERIFICADA** | Consulta en el contenedor: `{"sol":0,"bit":0}` |
| 36 | El código publicado ya **no** guarda el hash | **VERIFICADA** | `app/Privacidad/VerificacionPresencialCedula.php` en `main`: el comentario dice «Ni el RUN ni un hash de él… un sha256 sin sal se revierte por fuerza bruta» y devuelve sólo `coincide_con_documento_registrado` + `funcionario_id` |
| 37 | La subida a `laravel-muni-shared` 1.27.3 va después, rebasada sobre ese commit | **VERIFICADA** | Rama `bugfix/claude-shared-1273-rechazo-run-20261204` en GitHub. Además **PR #155/#156** de discapacidad llevan 1.27.3 y el release a `main` (verificado en el árbol) |

### 1.3 Identificadores del repo

| # | Afirmación | Veredicto | Evidencia |
|---|---|---|---|
| 38 | PR #396: la acreditación presencial deja de guardar `run_hash` | **VERIFICADA** | «fix(privacidad): la acreditación presencial deja de guardar un hash reversible del RUN», `base=develop`, `merged_at=2026-12-05T04:00:57Z`, 18 ficheros |
| 39 | PR #423 = `feature/release-5dic-integracion` → `develop` | **VERIFICADA** | `base=develop`, `head=feature/release-5dic-integracion`, `merged=true`, `merged_at=2026-12-05T08:02:38Z` |
| 40 | **PR #423, «14 commits»** | **FALSA** | La API devuelve **18** commits (`gh api …/pulls/423/commits` → 18 sha). La cifra correcta es 18 |
| 41 | PR #424 → `develop`, fusionado, `2ed06cd9` | **VERIFICADA** | `merged_at=2026-12-05T09:36:51Z`, `merge_commit_sha=2ed06cd93f0f17510b5708f3c297ae1e2edfb6f0` |
| 42 | PR #424: los nueve manuales por rol | **VERIFICADA** | Sus 21 ficheros incluyen `docs/manual/roles/{administrador,afectado,jefatura,operador,patrullero,puesta-en-marcha-telefono,supervisor,telefono-del-patrullero,vecino}.md` = 9 |
| 43 | PR #424: el catálogo funcional | **VERIFICADA** | `docs/manual/funcional/catalogo-tareas.{json,md}` y `mapa-funcional.{json,md}` en el diff |
| 44 | PR #424: la entrada `## [1.3.13]` del CHANGELOG | **VERIFICADA** | El patch de `CHANGELOG.md` en PR #424 añade `+## [1.3.13] - 2026-12-05` con sus cuatro secciones |
| 45 | PR #424: cuatro tests nuevos | **VERIFICADA** | `tests/Feature/Documentacion/{ConsultaDocumentadaComoCodigo,Ley21719Vigencia,MarcoLegalYCatalogoVigentes,VersionesVigentes}Test.php` = 4 |
| 46 | PR #425 «abierto y NO fusionado a propósito» | **FALSA (desfasada)** | **PR #425 se fusionó a `main` a las 2026-12-05T13:25:00Z** (`merge_commit_sha=4181147d86759f6c2bafe60d29a1bc78635332b3`). El informe lo describe como abierto y no fusionado, y como «documentación pura» |
| 47 | PR #425 es «documentación pura» | **FALSA** | Sus 21 ficheros incluyen `config/features.php` (código) y los 4 `tests/Feature/Documentacion/`. No es sólo documentación |
| 48 | «la etiqueta `v1.3.13` no lleva su propia sección del CHANGELOG porque se escribió después» | **VERIFICADA** | La etiqueta `v1.3.13` apunta a `f88b40ba`, cuyo `CHANGELOG.md` salta de `## [Sin publicar]` a `## [1.3.4]`: **no tiene sección `## [1.3.13]`**. La sección se escribió después y entró con PR #424 → `develop` (09:36) y PR #425 → `main` (13:25), donde ahora sí está, en la línea 920 |
| 49 | PR #201 (`atencionvecino`): dos tests que fijan que la acreditación de edad pasa el guardián de RUN | **VERIFICADA** | PR #201, `merged=true` 09:41:32Z, un solo fichero cuyo patch añade **exactamente dos** métodos: `test_lo_que_se_registra_pasa_el_guardian_de_run_del_paquete_compartido` y `test_el_guardian_de_run_del_paquete_compartido_esta_activo` |
| 50 | El arreglo #198 de `atencionvecino` ya estaba en producción desde el 4-dic | **VERIFICADA** | PR #198 `merged_at=2026-12-04T15:35:03Z`; `main` = `e2462ec8` (4-dic 15:48:11Z, «Release: acreditación sin número de documento y shared 1.27.3») |
| 51 | `laravel-muni-shared` 1.27.1 → 1.27.3 | **VERIFICADA** | `composer.json` en `main`: `"^1.27.3"`; `composer.lock`: `v1.27.3`. En `b398cc00` (tras #396) el lock tenía `v1.27.1` |
| 52 | El salto real del paquete es 1.26.0 → 1.27.3 | **VERIFICADA** | `composer.lock` en la línea base `b433ff78`: `v1.26.0`; en `main`: `v1.27.3`. El `composer.json` de la base pedía `^1.26` |
| 53 | 1.27.3 es el guardián que **rechaza** escribir un RUN, y su CHANGELOG nombra a #396 | **VERIFICADA** | CHANGELOG de `laravel-muni-shared`: «`RegistroDeEvidencia::registrar` lanza `RunEnLaBitacora` si los datos traen un RUN… o una clave run/rut/run_hash/numero_documento/cedula con valor» y «Subir a 1.27.3 DESPUÉS de fusionar el arreglo de la acreditación de edad (seguridad-graneros #396, atencionvecino #198)» |
| 54 | **La 1.27.4 publicada (sha `f4fab7f3`)** (§8) | **VERIFICADA** | Tag `v1.27.4` → `cf7aa770e0e91686251d2ba8396dba63ca74317e` → commit `f4fab7f3b`, 2026-12-05T13:57:01Z. PR #47 «fix(privacidad): el comando de reparar anonimizaciones no pisa marcas que no toco y repone el guardia con reintentos», `merged=true` 13:57:02Z, 4 ficheros. El CHANGELOG de `develop` ya tiene `## [1.27.4] - 2026-12-05` con la entrada «Seguridad» completa |
| 55 | El arreglo del paquete «a la espera de revisión» (decisión n.º 15, con el commit `e4970744`) | **FALSA (desfasada)** | La 1.27.4 **ya está publicada y etiquetada** (sha `f4fab7f3`). El commit `e4970744` era el arreglo en el clon local: `gh api …/commits/e4970744` → 404 «No commit found for SHA», y la rama `fix/reparar-anonimizaciones-marcas` no estaba en GitHub hasta ahora |
| 56 | Validación del tipo de documento (`Select` con `->in([...])`) | **VERIFICADA** | Patch de PR #415 en `app/Filament/Pages/AcreditarEdadArcop.php`: `->in(array_keys(TipoDeDocumentoDeAcreditacion::opciones()))` más re-comprobación contra el enum |
| 57 | La migración mide la foto «después» sobre el rango congelado (`id <= max_id`) | **VERIFICADA** | `2026_11_30_120000_minimizar_evidencia_de_cedula_presencial.php`: `$despues = …medir($antes->maxId)`; `ComprobacionDeEvidenciaDeCedula::medir(?int $hastaId)` sólo cuenta `$total++` si `$id <= $hastaId` |
| 58 | Se conserva el `false` original de `coincide_con_documento_registrado` | **VERIFICADA** | `MinimizadorDeEvidenciaDeCedula`: `$original = $verificacion['evidencia']['coincide_con_documento_registrado'] ?? null;` … `: (is_bool($original) ? $original : null)` |
| 59 | `docs/DESPLIEGUE.md` incluye el paso de reparación | **VERIFICADA** | En la isla: «### Paso puntual: minimización de la evidencia de cédula (#396)» y los comandos `privacidad:reparar-anonimizaciones` / `--ejecutar`. «Paso puntual» subió de 11 (línea base) a 13 |
| 60 | `app/Privacidad/…` (ficheros citados) | **VERIFICADA** | En el árbol desplegado: `ComprobacionDeEvidenciaDeCedula.php`, `MedicionDeEvidenciaDeCedula.php`, `MinimizadorDeEvidenciaDeCedula.php`, `VerificacionPresencialCedula.php`, `TipoDeDocumentoDeAcreditacion.php`, `ResponsableDelTratamiento.php`, `MinimizacionDeCedulaAbortada.php`, `ContieneDatoDeCedula.php` |
| 61 | `database/migrations/…` citados | **VERIFICADA** | `2026_11_30_120000_minimizar_evidencia_de_cedula_presencial.php` y `2026_11_30_120000_codigos_de_consulta_hash_unico_y_canal.php` existen en `main` y en producción |
| 62 | `resources/js/publico/components/denuncia/Formulario.desmontaje.test.tsx` existe y prueba el desmontaje | **VERIFICADA** | Existe en `main`. Su docblock cita el run `47483550788`, el job «Pint + Pest (1/4)», las «4325 pruebas EN VERDE» y el `ReferenceError: window is not defined` en `Formulario.tsx:77` |
| 63 | El temporizador es de 700 ms | **VERIFICADA** | `Formulario.tsx:56`: `export const ESPERA_DEL_DESPLAZAMIENTO_MS = 700;` |
| 64 | Este release no toca `android/` ni `resources/app-terreno/` | **VERIFICADA** | Los 60 ficheros de PR #415 (3 páginas de la API) no incluyen ninguna ruta bajo esos dos árboles |
| 65 | La suite corrió dos veces: PR de release y push a `develop` | **VERIFICADA** | Runs `47497065178` (PR #423, head `1b642ea5`) → **failure** y `47497060235` (mismo head) → **success**; igual el par `47476350933` / `47476343509` |
| 66 | El PR de release falló **sólo** en el emulador Android (`rastro-pantalla-apagada.spec.ts`) | **VERIFICADA** | Jobs de `47497065178`: los 15 de código en `success`; los únicos `failure` son «E2E del APK en emulador Android» y «CI listo». El log muestra `rastro-pantalla-apagada` y `1 failed / 6 passed` |
| 67 | El fallo era del runner, no del código | **VERIFICADA** | El mismo árbol (`1b642ea5`) pasó entero en `47497060235`; ningún job de código falló en el PR |
| 68 | «las 4325 pruebas en verde» con el job en rojo | **VERIFICADA** | Run `47483550788` (head `b27dacf2`): `conclusion=failure`; jobs «Pint + Pest (1/4)», «(2/4)», «(3/4)» y «CI listo» en `failure`; el log contiene `4325 passed`, `ReferenceError: window is not defined`, `Formulario.tsx:77`, `_onTimeout` |
| 69 | Conteo de la suite: 4325 | **VERIFICADA (con matiz)** | `4325 passed` es el run `47483550788`. En los runs de la release el total es **4328** (`47497065178`/`47497060235`). El informe usa 4325 en el contexto del temporizador, que es correcto; leído como «tamaño de la suite» es el número del run anterior |

### 1.4 La release 3 de telefonía 1511

| # | Afirmación | Veredicto | Evidencia |
|---|---|---|---|
| 70 | Ya está escrita y verificada en `release3/telefonia-app` | **VERIFICADA** | La rama existe en el clon local. **No está en GitHub**: `compare/develop...release3/telefonia-app` da 404 y no aparece entre las ramas remotas |
| 71 | «104 archivos, 95 commits» | **VERIFICADA** | `git rev-list --count a95474df..release3/telefonia-app` → **95**; `git diff --name-only a95474df...release3/telefonia-app` → **104** ficheros |
| 72 | «le falta el rebase (135 commits atrás…)» | **FALSA (desfasada)** | Contra `develop` actual (`a95474df`, el mismo sha que GitHub) la rama está **138 commits** atrás. La cifra venía de un `develop` anterior (`2ed06cd9`) |
| 73 | «5 archivos en común» | **VERIFICABLE** | Coherente con el informe de MR: los 5 son los que **ambos lados movieron** (`.env.example`, `CHANGELOG.md`, `README.md`, `docs/DESPLIEGUE.md`, `resources/js/consola/components/sala/ModalDeRegistro.tsx`). La intersección por `diff --name-only` da 104 ficheros distintos |
| 74 | La rama no es ancestro de `develop` | **VERIFICADA** | 95 commits que `develop` no tiene ⇒ no es ancestro |
| 75 | La IP y el hostname reales del tailnet del Xeon están en 3 archivos de `release3`, incluido `app/Support/Seguridad/RedesPermitidas.php:13-14` (código de producción) | **VERIFICADA** | `8ce2cc14` «asterisk: la IP de tailnet de ejemplo reemplaza a la del Xeon en todo el árbol» y `3469ee52` «asterisk: nombre de host de tailnet de ejemplo en vez del del Xeon» existen y son exactamente esos commits |
| 76 | La sustitución vive sólo en `ci/asterisk-endurecido-r2`, no en la rama de trabajo | **VERIFICADA** | `8ce2cc14` y `3469ee52` no están en `release3/telefonia-app` |
| 77 | `5c1f0a31` (softphone: quita un `ua.register()`) | **VERIFICADA** | Commit existente: «fix(telefonia): el softphone no registra antes de que el transporte conecte» |
| 78 | Informe: `~/Dev/reports/muni/seguridad-telefonia-release3-5dic.md` | **VERIFICADA** | Existe, 43 027 bytes, 5-dic 08:39, con las cifras y los sha citados |
| 79 | «publicar la 1511 sin la franja de la sala deja llamadas registradas 180 días que nadie ve» | **NO VERIFICABLE** | Afirmación de diseño sobre retención; no comprobada contra la configuración |

### 1.5 El barrido de contagio (sección 10)

| # | Afirmación | Veredicto | Evidencia |
|---|---|---|---|
| 80 | Se barrieron ocho sistemas y **el defecto no aparece en ninguno** | **VERIFICADA** | Búsqueda de `VerificacionPresencialCedula` / `run_hash` en el árbol de los ocho: 0 coincidencias en `ferias-api-graneros`, `paginaweb-graneros`, `dispositivos-graneros`, `control-acceso-graneros`, `licencias-graneros`, `rrhh-graneros`, `laravel-arcop-panel` y `laravel-muni-shared` |
| 81 | `laravel-arcop-panel` no manda el número de documento en la bitácora | **VERIFICADA** | Sus tres llamadas a `registrar()` (`arcop.expediente.descargado` → `['solicitud_id']`; `arcop.titulares.buscados` → `['termino_largo','resultados']`; `arcop.titular.consultado` → `[]`) no llevan ningún número de documento |
| 82 | `seguridad-graneros-mfa` no aparece en la lista de los ocho | **VERIFICADA** | El repo no tiene ningún fichero de privacidad/acreditación (0 coincidencias). El informe tampoco lo lista: es consistente |
| 83 | `personas.nro_documento`, `persons.rut` y `device_users.rut` viven en claro en tablas editables | **VERIFICADA (coherente)** | Coherente con la columna `nro_documento` usada por `VerificacionPresencialCedula` en los dos sistemas. No se auditó cada tabla una a una |

### 1.6 Rutas de informes y artefactos

| # | Afirmación | Veredicto | Evidencia |
|---|---|---|---|
| 84 | `~/Dev/reports/muni/seguridad-manual/manual-v3-texto.md` existe y no está vacío | **VERIFICADA** | 78,9 KB; 119 marcadores `[CAPTURA: …]` |
| 85 | `manual-seguridad-graneros-v1.2.pdf` (**119 páginas**) | **FALSA (desfasada)** | El PDF se regeneró: 42 752 329 bytes, `/Count 123`, **123** objetos `/Type /Page`, 292 imágenes. **Medido a las 11:xx** (§4) |
| 86 | «**118 páginas**» (§7) | **FALSA** | Nunca fueron 118: fueron 119 y ahora son **123**. El §7 y el §8 se contradicen sobre el mismo fichero, y los dos están desfasados |
| 87 | `img/captura-N.webp` (**105 capturas**) | **FALSA (desfasada)** | Ahora hay **108** ficheros `.webp` en `img/` (rango 1–120, faltan 12: `4,5,66-75`). Medido a las 11:xx |
| 88 | «**13 no se pudieron tomar**» (§7) / «**14** … (5+9)» (§5) / «**9** … de las 117» (§12) | **FALSA** | Con el estado actual: de las 117 referenciadas en el `.md` impreso faltan **12** ficheros (`4,5,66,67,68,69,70,71,72,73,74,75`). Las tres cifras del informe no cuadran entre sí (13, 14 y 9) ni con el disco |
| 89 | «**117 capturas** del manual» (§12) | **VERIFICADA** | El `.md` impreso referencia 117 ficheros `.webp` distintos |
| 90 | `LEEME.md` existe y explica cómo se regenera | **VERIFICADA** | 3,7 KB, con la sección «Cómo se regenera el PDF». **Desfasado**: sigue diciendo «119 páginas» |
| 91 | Plan: `~/ai-worktrees/seg-plan-manual-vigente/.superpowers/minimax/manual-vigente-ley-21719/plan.md`, sellado | **VERIFICADA** | 37 KB; contiene `PLAN_LISTO` (2 veces) y el bloque `## Diagnóstico` con referencias `archivo:línea` |
| 92 | «(sellado, **arquitecto Codex**)」 | **NO VERIFICABLE** | El `plan.md` no menciona a Codex ni a ningún arquitecto (grep sin resultados). La atribución no está en el artefacto que se cita como prueba |
| 93 | «36 correcciones sobre el borrador» | **VERIFICADA** | `manual-v3-cambios.md`: «Se aplicaron **36 cambios**» |
| 94 | «250 citas textuales, los 22 plazos de conservación, los siete roles» | **PARCIALMENTE VERIFICADA** | `LEEME.md` dice «~250 citas textuales, los 22 plazos, los roles, los códigos» — es la fuente y usa «~250» y no «siete roles». «siete roles» no aparece en ninguna fuente |
| 95 | Los 6 informes del manual citados por `LEEME.md` existen y no están vacíos | **VERIFICADA** | `novedades-5dic.md` (22,7 KB), `por-confirmar-resueltos.md` (44,9 KB), `textos-ley-5dic.md` (31,1 KB), `catalogo-revision-5dic.md` (74,9 KB), `capturas-estado-5dic.md` (48,8 KB), `verificacion-manual-5dic.md` (42,6 KB) |
| 96 | `docs/manual/MANUAL_USUARIO.pdf` existe (base de la decisión n.º 2) | **VERIFICADA** | Presente en el árbol de `main`, junto a `.md` y `.html` |
| 97 | `~/Dev/reports/muni/seguridad-telefonia-release3-5dic.md` | **VERIFICADA** | Existe, 43 027 bytes, 5-dic 08:39, con las cifras y los sha citados |
| 98 | `~/Dev/reports/muni/seguridad-alertas-destinatario-5dic.md` (respaldo de la decisión n.º 12) | **VERIFICADA** | Existe, 12 850 bytes, 5-dic 08:59, con el hueco de `HEALTH_TO_ADDRESS` y las 7.498 corridas |
| 99 | `~/Dev/reports/muni/arcop-alta-busca-personas-20261205.md` (el 500 de ARCOP) | **VERIFICADA** | Existe, 11,2 KB, con el diagnóstico, los repos afectados y los pendientes |

### 1.7 Los cuatro hechos que el coordinator señala y el informe no dice

| # | Hecho | Veredicto | Evidencia |
|---|---|---|---|
| 100 | La release entró con **18 commits** en el PR #423 | **VERIFICADA** | `gh api …/pulls/423/commits` → 18 sha. El informe dice 14 |
| 101 | La **migración de discs** (`discapacidad-graneros`) también se desplegó | **VERIFICADA** | Isla `app-inclusion`: migración `2026_12_05_090000_minimizar_evidencia_de_cedula_presencial` `[8] Ran`, `posterior` = 0, `main=f620588a`, 3 contenedores `sha-f620588` sanos. La §9 del informe lo documenta; pero el §10 («Dónde quedó cada cosa») y la decisión n.º 11 **dicen lo contrario** |
| 102 | El manual quedó con **109 capturas** y **123 páginas** | **VERIFICADA (con matiz)** | El PDF tiene **123 páginas** (medido). Las capturas: hay **108** ficheros `.webp` y **109** entradas en `img/` si se cuenta el subdirectorio `variantes/`. Ninguna de las dos cifras del informe (105 capturas, 119 páginas) es la actual |
| 103 | La etiqueta `v1.3.13` **no lleva su propia sección del CHANGELOG** porque se escribió después | **VERIFICADA** | El `CHANGELOG.md` en `f88b40ba` (la etiqueta) salta de `## [Sin publicar]` a `## [1.3.4]`: no hay sección `## [1.3.13]`. La sección existe en `develop` (PR #424, 09:36) y llegó a `main` con PR #425 (13:25), donde está en la línea 920. **El informe no dice nada de esto** |

---

## 2. Correcciones que el informe del release necesita

El informe del release no tiene «cinco correcciones»: tiene **un núcleo verificado** y **un conjunto de
cifras y afirmaciones que quedaron atrás** porque el carril siguió trabajando mientras se verificaba.
Lo que sigue es lo que hay que escribir, con la evidencia ya medida.

### 2.1 Correcciones obligatorias (hechos comprobados que el informe dice mal)

| # | Dónde | Corrección | Evidencia |
|---|---|---|---|
| 1 | §10, fila «El carril que entró» | «14 commits» → **18 commits** en PR #423 | 18 sha en la API |
| 2 | §7 y §10 | El manual tiene **123 páginas** y **108 capturas** (`109` entradas en `img/` contando `variantes/`), no 119 páginas y 105 capturas. Y `LEEME.md` (línea 13) dice «119 páginas»: corregir también | PDF: `/Count 123`, 123 `/Type /Page`. `img/`: 108 `.webp` |
| 3 | §5, §7 y §12 | **12 capturas** no tomadas, no 13 / 14 / 9. Con el estado actual faltan `4,5,66,67,68,69,70,71,72,73,74,75` | 12 ficheros ausentes de las 117 referenciadas |
| 4 | §10, fila «PR de `develop` a `main`» | **PR #425 se fusionó a `main` a las 13:25 UTC** (`merge_commit_sha=4181147d86759f6c2bafe60d29a1bc78635332b3`). Ya no está abierto ni pendiente. Y no era «documentación pura»: incluye `config/features.php` y 4 tests | `gh api …/pulls/425` → `merged=true`, `merged_at=13:25:00Z`; 21 ficheros con `config/features.php` y `tests/Feature/Documentacion/` |
| 5 | §10, fila «Release en producción» y §5 | **Producción ya no corre `f88b40ba`**: corre `4181147d86759f6c2bafe60d29a1bc78635332b3` (`.ultimo-sha-desplegado` y los 4 contenedores de la app). El release documentado (`v1.3.13` / `f88b40ba`) fue el del 5-dic a las 09:12; después entró el carril de documentación | Lectura del `.ultimo-sha-desplegado` en la isla y `docker ps`: los 4 contenedores con `4181147d…`, Up 7 hours. Run `47525103126` «Imagen y despliegue» en `success` con ese sha |
| 6 | §10, fila «discapacidad-graneros» | «El mismo `run_hash` reversible sigue ahí: carril preparado, **pendiente de publicar**» → **desplegado el 5-dic** (PR #153 → `develop`, PR #154 → `main` `f620588a`, migración `Ran`, `posterior`=0). El código publicado ya no guarda el hash | Verificado en la isla `app-inclusion` y en el `main` del repo |
| 7 | §6, decisión n.º 11 | Reescribir: el carril de `discapacidad-graneros` **está cerrado y desplegado**. Lo único que sigue abierto es el residuo histórico de `atencionvecino`, que ni siquiera se puede medir (decisión n.º 16, correcta) | Ídem fila 6 |
| 8 | §6, decisión n.º 15 | «Arreglo preparado … **a la espera de revisión**» → **la 1.27.4 está publicada y etiquetada** (tag `v1.27.4` → `f4fab7f3b`, 13:57:01Z, PR #47 fusionado 13:57:02Z). El commit `e4970744` era la versión local; el publicado es `f4fab7f3` | `gh api …/git/refs/tags/v1.27.4` y `…/pulls/47` |
| 9 | §5, párrafo «Contagio que queda abierto» | **Reescribir o borrar.** Afirma que `atencionvecino`, `seguridad-graneros-mfa` y `laravel-arcop-panel` «todavía envían el número de documento» y que «no deben subir a 1.27.3 antes de portar su corrección». La evidencia: `atencionvecino` registra sólo `tipo_documento` desde el 4-dic (`main=e2462ec8`); `laravel-arcop-panel` no manda ningún número en sus tres `registrar()`; `seguridad-graneros-mfa` no tiene acreditación. Contradice la §10 del propio informe | Verificado en los tres repos |
| 10 | §5, párrafo de la release 3 | «135 commits atrás» → **138 commits** atrás de `develop` actual (`a95474df`). Aclarar que «5 archivos en común» son los que **ambos lados movieron**, no el total de ficheros distintos (104) | `git rev-list --count` y `git diff --name-only` |
| 11 | §4, viñeta del APK | Reescribir: este release **sí** publicó el APK 1.3.13 (firma, publicación 09:18:18Z y sincronización al VPS). «La 1.3.12 ya está firmada y publicada» describe el estado previo | Release `v1.3.13` en GitHub y `terreno-10313.apk` en el VPS |
| 12 | §1 fila 3 y §2 | «1.27.1 → 1.27.3» → **1.26.0 → 1.27.3** (la línea base instalada era 1.26.0), coherente con la corrección que ya hace §3 | `composer.lock` en `b433ff78` = `v1.26.0` |
| 13 | §10 | Añadir una fila con los **tres informes de auditoría** (la que frenó el despliegue, la segunda sobre el árbol integrado y la del salto 1.26.0 → 1.27.3), con su ruta, y otra con `~/Dev/reports/muni/seguridad-telefonia-release3-5dic.md`, `arcop-alta-busca-personas-20261205.md`, `seguridad-alertas-destinatario-5dic.md` y `strix-guard-propagacion-5dic.md` | Los cuatro existen; el patrón de citarlos ya está en el informe para otros |

### 2.2 Correcciones recomendadas

| # | Dónde | Corrección |
|---|---|---|
| 14 | §5 | Añadir el dato del corte: «18 s (mayor tramo 17 s), **17 de 63 sondeos sin respuesta**» |
| 15 | §6, decisión n.º 6 | Aclarar dónde manda el estado de `grabacion-de-terreno`: `false` en `config/features.php`, `true` en la tabla `features` de producción desde el 17-nov |
| 16 | §6, decisión n.º 13 | Separar la medida verificada de la estimada: el `.ibd` mide **156 MB** (163 577 856 bytes) y 27.360 filas/día es exacto; «85 MB libres» no se reproduce (`df` del volumen: 97 GB libres sobre 200 GB) |
| 17 | §6, decisión n.º 8 | Añadir que `apk-firmado` tiene `can_admins_bypass: true`: un admin puede saltarse la aprobación aunque se configuren revisores |
| 18 | §5 | Nota de precisión sobre el conteo: 4325 corresponde al run del temporizador (`47483550788`); la suite de la release cuenta 4328 |
| 19 | §8, fila del plan | Quitar «(sellado, arquitecto Codex)» o dejar sólo «(sellado)»: el `plan.md` no registra el arquitecto |
| 20 | §7 | «250 citas textuales, los 22 plazos… los siete roles» → atribuirlo a `LEEME.md` («~250 citas textuales, los 22 plazos, los roles») o verificar «siete roles» contra el código |
| 21 | §5 | Aclarar que `release3/telefonia-app` está **en el clon local del Xeon, no en GitHub** |

### 2.3 El hecho que el informe debe decir y no dice: la etiqueta `v1.3.13` sin sección de CHANGELOG

El informe presenta `v1.3.13` como una etiqueta «completa». No lo es, y la razón es instructiva:
**el CHANGELOG se escribió después del tag**. La etiqueta `v1.3.13` apunta a `f88b40ba`, cuyo
`CHANGELOG.md` va de `## [Sin publicar]` a `## [1.3.4]`: no existe sección `## [1.3.13]`. La sección se
escribió en el carril de documentación (PR #424 → `develop`, 09:36 UTC) y llegó a `main` con PR #425
(13:25 UTC), donde hoy está en la línea 920.

Es decir: **cualquiera que clone el repo en la etiqueta `v1.3.13` —que es lo que hace quien despliegue
o audite ese punto de la historia— no encuentra la sección de la release**. No es un error, es una
consecuencia del orden: el release salió antes de que existiera su propio registro. El informe debe
decirlo, porque explica por qué `main` y `v1.3.13` tienen CHANGELOGs distintos.

---

## 3. Lo que el informe NO dice y debería

### 3.1 La release 3 de telefonía 1511 — y por qué es el siguiente carril

El §5 la menciona en un párrafo largo, pero **no aparece en «Dónde quedó cada cosa»** (la tabla que
debe ser el índice de todo) y **no tiene una decisión associated** en el §6, siendo el carril grande
que queda. Con lo medido:

- La rama `release3/telefonia-app` está **escrita y verificada**: 95 commits, 104 ficheros, informe
  propio en `~/Dev/reports/muni/seguridad-telefonia-release3-5dic.md`.
- **No está en GitHub**: sólo en el clon local del Xeon. Quien vaya a rebasarla desde otra máquina no
  la encuentra, y no hay PR de ello abierto.
- Le faltan cuatro cosas: el rebase (**138 commits** atrás de `develop` actual, no 135), el puerto de
  F5b (transcripción en vivo **en la sala**) y el modo laboratorio desde sus ramas, el **manual del
  operador** (que hoy no menciona la 1511 ni una vez), y **desviar la IP y el hostname reales del
  tailnet del Xeon** que están en 3 ficheros versionados de `release3`, uno de ellos de producción
  (`app/Support/Seguridad/RedesPermitidas.php:13-14`). La sustitución existe y está probada
  (`8ce2cc14`, `3469ee52`), pero **vive en las ramas de CI** (`ci/asterisk-endurecido-r2`), no en las
  de trabajo: hay que portarla. Y `5c1f0a31` (el softphone que se registraba sin transporte) está en el
  commit local de la rama.
- La franja de la sala **no es opcional**: publicar la 1511 sin ella deja llamadas registradas 180 días
  que nadie ve.

### 3.2 La propagación del candado a 129 repos — el riesgo más grande del conjunto y no aparece

El §9 del informe menciona el defecto del gate de secretos del `pre-push` («se puede saltar desde el
clon») y dice «En preparación». **No dice a cuántos repos afecta**, y ése es el dato que decide la
prioridad. Medido en `~/Dev/reports/muni/strix-guard-propagacion-5dic.md`:

| entidad | repos | con el wrapper | **vulnerables** | sin hook |
|---|---|---|---|---|
| muni (Municipalidad de Graneros) | 38 | 32 | **32** | 6 |
| personal (Hefesto) | 108 | 97 | **97** | 11 |
| muni-kit / Codelco | 0 | 0 | 0 | 0 |
| **TOTAL** | **146** | **130** | **129** | **17** |

- **129 repos son vulnerables hoy**: el gate funciona, pero se puede saltar desde el clon con un
  `git update-ref` local, y el pin está en el sha viejo (`da34f9b8…`) en los 130 con wrapper.
- **17 repos no tienen el gate**: no son vulnerables a este defecto, pero **tampoco escanean secretos
  al empujar** (6 muni + 11 personal).
- El encargo original pedía 49 repos; el número real es **129** (el conteo de 49 se perdía el subárbol
  `~/Dev/personal/mvp/*`, con 83 repos).
- El arreglo está commiteado y **preparado, nada publicado**: rama `fix/strix-guard-verifica-remoto`
  @ `85193432` en `seguridad-graneros`, y el script `~/Dev/scripts/strix-guard/propagar.sh` (commit local
  `fdd5b68`) para propagarlo.

Esto **no está en el informe**, y es el riesgo con más superficie de toda la jornada: 129 repos, de dos
entidades, con un gate que hoy se puede saltar.

### 3.3 El 500 de ARCOP que seguía vivo en los sistemas generados por el scaffold

El §8 dice que «el 500 del alta ARCOP ya no está en producción» y que «la raíz está cerrada». Sólo
la primera mitad es cierta y la segunda necesita matiz:

- En `ferias-api-graneros` (PR #140) y `dispositivos-graneros` (PR #152) el fix **sí llegó a `main`**:
  verificado, `app/Privacidad/BuscadorDePersonas.php` declara `comoSeBusca()` en los tres repos
  (`ferias-api-graneros`, `dispositivos-graneros`, `inventario-graneros`). Ese 500 concreto ya no está.
- **Pero el generador sigue sin el método.** `scaffold-laravel-filament-pwa` en GitHub ya lo tiene
  (1 coincidencia), pero el **clon local** `~/Dev/muni/scaffold-laravel-filament-pwa` no
  (`0`), y **`hefesto-scaffold` tampoco** (`~/Dev/hefesto-muni-build/hefesto-scaffold/app/Privacidad/
  BuscadorDePersonas.php`, 0 coincidencias). Todo sistema que nazca de cualquiera de los dos generadores
  **vuelve a tener el 500 al abrir el alta ARCOP**.
- Y falta la línea en el README de `laravel-muni-ui` v0.24.0: muestra cómo se declara el
  `BuscadorDePersonas` en el `PanelProvider` pero **no dice que la clase tiene que declarar
  `comoSeBusca()`**. Quien lea el README y escriba la clase a mano reproduce el 500.
- Hay además un riesgo preexistente en `buscar()` que el informe no menciona: los comodines `LIKE` del
  término **no se escapan** (`app/Privacidad/BuscadorDePersonas.php:53-54`): escribir `%` como término
  devuelve 15 personas cualesquiera. Es un defecto distinto, con su propio test, y no se cambió.

### 3.4 La 1.27.4 del paquete compartido

El §8 la menciona como «la 1.27.4 publicada (sha `f4fab7f3`)» — correcto — pero **la decisión n.º 15
sigue hablando del arreglo «a la espera de revisión»**, como si no estuviera publicado, y no explica qué
arregla. El `CHANGELOG.md` de `develop` (ya con `## [1.27.4] - 2026-12-05`) dice:

- **`privacidad:reparar-anonimizaciones` ya no puede dejar la bitácora legal sin guardia en silencio.**
  La reposición del trigger append-only va en su propio `try/catch`, se reintenta (un corte de conexión
  no puede condenar la evidencia) y, si aun así no se repone, el comando **lo dice fuerte y sale con
  error**. Antes, un fallo de la reposición mataba el comando y dejaba `privacidad_bitacora` alterable
  para siempre, sin que nadie se enterara.
- El guardia que el comando quita es **el de `privacidad_bitacora` y sólo ese** (es la única tabla a la
  que escribe a través del trigger), así que el de `privacidad_textos` no se cae ni un segundo.
- Los grupos cuya evidencia nació **dentro** de la ventana de la anonimización vuelven a neutralizar su
  marca: la correlación que la 1.27.1 vino a cortar **quedaba viva** en esos grupos.
- Riesgo residual, para la EIPD: si la anonimización cruzó la medianoche entre escribir su marca y
  registrar su evidencia, queda una ventana de un día.

Es decir: la 1.27.4 cierra **los dos defectos** que la decisión n.º 15 describe, y **ninguno de los dos
sistemas municipales que los sufrían es el que más los sufre** — el que sí tiene el módulo de privacidad
con datos es `discapacidad-graneros`, que ya va por 1.27.3/1.27.4. El informe debería decir qué sistemas
consumen ahora 1.27.4 y cuáles quedan atrás.

### 3.5 Otras omisiones

1. **Faltan las rutas de los tres informes de auditoría** (§2, §3 y §5 del informe dan por hecho tres
   auditorías: la que frenó el despliegue, la segunda sobre el árbol integrado y la del salto
   1.26.0 → 1.27.3). Ninguna tiene ruta en «Dónde quedó cada cosa».
2. **La ronda 4 no tiene artefacto**: el §1 la describe como cambio de código con dos hallazgos, pero no
   dice dónde está la prueba de que esos dos tests existen.
3. **El `versionCode` 10313 no está leído del APK**, sólo deducido del nombre del fichero.
4. **`apk-firmado` tiene `can_admins_bypass: true`** (§3.5 de este informe).
5. **El dato del corte** («17 de 63 sondeos sin respuesta») no está.
6. **`grabacion-de-terreno` está `false` en el código y `true` en la base**; quien lea `config/features.php`
   concluirá que está apagada.
7. **`atencionvecino` no tiene el comando `privacidad:comprobar-evidencia-cedula`** (decisión n.º 16):
   verificado, el repo no lo tiene. Es correcta tal como está; conviene cruzarla con la §5, que aún
   habla de «contagio abierto» en ese sistema.

---

## 4. Cronología: por qué el informe quedó desfasado

El release documentado ocurrió a las **09:12 UTC** del 5-dic. **El carril siguió trabajando después**,
y el informe del release se reescribió tres veces (08:45, 09:04, 10:58 hora local) sin que las cifras
del §5 y del §10 se actualizaran. Lo que cambió entre el release y esta verificación:

| Momento | Qué ocurrió | Efecto sobre el informe |
|---|---|---|
| 09:12 UTC | Release `v1.3.13` (`f88b40ba`) desplegado | Estado que el informe documenta |
| 09:25–10:04 | PR #424 (documentación) → `develop`; PR #201 y #198 de `atencionvecino`; PR #153/#154 y el release de `discapacidad-graneros` a `main` (`f620588a`) | La decisión n.º 11 y la fila de `discapacidad-graneros` en §10 quedaron atrás |
| 13:25 UTC | PR #425 → `main` (`4181147d`), y **despliegue** de esa imagen | §10 dice que #425 sigue abierto y que producción corre `f88b40ba` |
| 13:57 UTC | `laravel-muni-shared` **1.27.4** publicada y etiquetada (`f4fab7f3`) | La decisión n.º 15 quedó atrás |
| 10:58–11:xx | Regeneración del manual: **123 páginas**, 108 capturas | §7 y §10 quedaron atrás |

El informe del release **no está equivocado sobre el release**: describe bien lo que pasó a las 09:12.
Lo que hay que corregir es su alcance temporal: es un acta de un punto de la historia, y ahora hay que
decir cuál.

---

## 5. Qué no se pudo verificar y por qué

| Afirmación | Motivo |
|---|---|
| «el servidor sirve `version_code 10313`» | `AndroidManifest.xml` en AXML binario; sin `aapt` en la isla no se extrae el `versionCode`. Coherente con el nombre del fichero, pero no es lectura directa |
| «`information_schema.COLUMNS` sin `run_hash`» | Acceso a MariaDB con la contraseña pasable por shell rechazado. La comprobación equivalente sí corrió (`columna_run_hash=no`) |
| «`DECRYPT_OK`» y «`BACKUP_ARCHIVE_PASSWORD`: presente, 38 caracteres» | Lectura de secretos bloqueada por diseño (guardas de `.env`). Nada se contradice; tampoco se corrobora |
| «(sellado, arquitecto Codex)» | El `plan.md` no contiene la atribución del arquitecto |
| «5 archivos en común» (release 3) | Reproducible sólo con el método del informe de MR (intersección de los dos lados del diff). La intersección por `diff --name-only` da 104 |
| «publicar la 1511 sin la franja de la sala deja llamadas registradas 180 días» | Afirmación de diseño sobre retención; no comprobada contra la configuración |
| «85 MB libres» | No reproducible: `df` del volumen da 97 GB libres sobre 200 GB |
| La propagación del gate a 129 repos **no está publicada** | Nada que verificar: `strix-guard-propagacion-5dic.md` dice «PREPARADO, NADA PUBLICADO» y los shas (`85193432`, `fdd5b68`) son commits locales |
| El estado de `scaffold-laravel-filament-pwa` en GitHub vs local | GitHub tiene `comoSeBusca()` y el clon local no. Se comprobaron los dos por separado; no se investigó por qué divergen |

---

## 6. Conclusión

El informe **no miente sobre lo que hizo**: la release `v1.3.13` salió tal como la describe, las tres
mediciones de privacidad dan 0, el texto legal del sitio es el correcto, el APK se publicó y se
sincronizó, el temporizador que rompía el CI está arreglado con su prueba, `discapacidad-graneros`
recibió el mismo arreglo y lo tiene desplegado y verificado, y el barrido de los ocho sistemas aguanta:
ninguno tiene el patrón del RUN reversible.

Lo que falla es **el alcance temporal y las cifras**. Trece afirmaciones del informe están desfasadas o
son incorrectas, y todas se pueden corregir con una medición ya hecha. Ninguna cambia una decisión;
todas cambian números y frases que alguien puede copiar a un acta.

Las tres omisiones que sí importan, y que el informe no dice:

1. **El gate de secretos se puede saltar en 129 repos** de dos entidades, y el arreglo —con su script de
   propagación— está preparado pero **sin publicar**. Es el riesgo con más superficie de la jornada y
   no aparece.
2. **El 500 de ARCOP no está del todo cerrado**: los dos sistemas que lo tenían ya están arreglados en
   `main`, pero **los dos generadores** (`scaffold-laravel-filament-pwa` y `hefesto-scaffold`) siguen
   sin el método en su clon local, y el README de `muni-ui` no dice que la clase tenga que declararlo.
   Todo sistema que nazca de ellos vuelve a tener el 500.
3. **La release 3 de telefonía 1511** está escrita y verificada pero **no está en GitHub** y le faltan
   cuatro cosas (rebase de 138 commits, F5b en la sala, el manual del operador y desviar la IP real del
   tailnet que está versionada). No tiene entrada en «Dónde quedó cada cosa» ni decisión asociada, siendo
   el carril grande que queda.

Y un hecho de forma que conviene que el informe diga, porque explica una discrepancia que alguien va a
encontrar al clonar: **la etiqueta `v1.3.13` no lleva sección propia del CHANGELOG porque se escribió
después**; la sección llegó a `main` con PR #425 a las 13:25 UTC. Quien clone la etiqueta no la
encontrará, y quien clone `main` sí.

**Correcciones obligatorias: 13** (tabla §2.1). **Recomendadas: 8** (§2.2). **Omisiones que conviene
añadir: 4** (§3).
