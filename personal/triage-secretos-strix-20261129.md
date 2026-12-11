# Triage de secretos del preflight de strix-revisor — 2026-11-29

Solo lectura. No se editó ningún repo. Este informe no contiene valores ni fragmentos de valores: solo repo, ruta,
línea, regla y clasificación. Fuente: `/home/cesar/Dev/informes/strix-guard/2026-11-29/.<repo>-secretos-preflight.txt`.

## Resultado en una línea

119 hallazgos en 15 repos: **45 falsos positivos (A)**, **73 artefacto local (B)**, **1 credencial real versionada (C)**,
0 dudosos (D). El único que exige acción de seguridad es `rescate-admin-muni`.

## Patrón común (explica 118 de 119)

1. **El preflight ignora a propósito el `.gitleaks.toml` del repo.** `strix-guard` invoca
   `gitleaks detect --no-git --source <copia> --redact --config <cfg>` (líneas 878-880), donde `<cfg>` es la allowlist
   del operador `/home/cesar/Dev/scripts/strix-guard/allowlist/<repo>.toml` o, si no existe,
   `lib/gitleaks-defaults.toml` (solo `useDefault = true`). `--config` tiene precedencia sobre el `.gitleaks.toml`
   del repo: es la decisión «auto-exclusión prohibida» (líneas 579-581). Por eso las allowlists que ya tienen los
   repos (`(^|/)tests/`, `(^|/)docs/`, `\.env\.example$`, `src/Candados/`) no aplican. **No es un defecto: es diseño.**
   Lo que falta es la allowlist del operador.
   - 8 de los 15 repos no tienen archivo del operador (corrieron con «defaults internos»).
   - Los 7 que sí lo tienen listan otros valores o rutas, no estos.
2. **`.gitleaksignore` tampoco sirve aquí.** Las huellas existentes son `commit:ruta:regla:línea`; en modo `--no-git`
   la huella no lleva commit y la ruta es la de la copia en `/tmp/strixwork/...`. Además ninguna de las huellas
   existentes corresponde a estos hallazgos. Añadir entradas a `.gitleaksignore` del repo no desbloquea el barrido.
3. **Un solo archivo aporta 73 hallazgos:** `graphify-out/cache/stat-index.json` del scaffold municipal (índice de
   rutas → hashes de contenido; no versionado, ignorado por `.gitignore:69`). `copiar_aislado` no lo excluye.
4. Casi todo lo demás es la regla `generic-api-key` disparándose con: URLs falsas de `Http::fake`/`assertSent`
   hacia hosts internos (`personas-api:8000`, `firma-api:8000`...), contraseñas de fixture en tests, y asignaciones
   vacías `VAR=` seguidas del nombre de la variable siguiente.

## Tabla por repo

| Repo | Entidad | N | A | B | C | D | Archivos implicados | `.gitleaks.toml` del repo ya lo cubría | Allowlist operador |
|---|---|---|---|---|---|---|---|---|---|
| seguridad-graneros | muni | 2 | 2 | 0 | 0 | 0 | 1 test, 1 plan en docs | sí (`tests/`, `docs/`) | existe, sin estas rutas |
| inventario-graneros | muni | 1 | 1 | 0 | 0 | 0 | 1 test | sí (`tests/`) | existe, sin esta ruta |
| atencionvecino | muni | 6 | 6 | 0 | 0 | 0 | 5 tests, 1 doc | sí (`tests/`, `docs/`) | existe, solo valores |
| discapacidad-graneros | muni | 2 | 2 | 0 | 0 | 0 | `.env.testing.example`, 1 test | sí (ambas rutas, exactas) | existe, solo valores |
| laravel-muni-shared | muni | 2 | 2 | 0 | 0 | 0 | 1 test | no (solo un regex de valor) | no existe |
| paginaweb-graneros | muni | 8 | 8 | 0 | 0 | 0 | 5 tests | sí (`^tests/`) | no existe |
| plataforma-graneros | muni | 3 | 3 | 0 | 0 | 0 | 3 planes en docs | sí (`docs/`) | existe, regex que no calza |
| rescate-admin-muni | muni | 9 | 8 | 0 | **1** | 0 | 4 `.mjs`, 5 bundles rescatados | no tiene config | no existe |
| scaffold-laravel-filament-pwa | muni | 73 | 0 | 73 | 0 | 0 | `graphify-out/cache/stat-index.json` | n/a (no versionado) | existe, sin esta ruta |
| hefesto-laravel-acceso | personal | 1 | 1 | 0 | 0 | 0 | `src/Candados/CandadosDeAcceso.php` | sí (`src/Candados/`) | no existe |
| hefesto-signudoc | personal | 6 | 6 | 0 | 0 | 0 | 3 tests, 1 doc | no tiene config | no existe |
| hefesto-pos | personal | 1 | 1 | 0 | 0 | 0 | 1 test | no tiene config | existe, solo valores |
| hefesto-registro | personal | 3 | 3 | 0 | 0 | 0 | 1 bats | no tiene config | no existe |
| infra-contabo | personal | 1 | 1 | 0 | 0 | 0 | 1 script | no (solo regex de valor) | no existe |
| recordatorios | personal | 1 | 1 | 0 | 0 | 0 | 1 test | sí (`tests/`) | no existe |
| **Total** | | **119** | **45** | **73** | **1** | **0** | | | |

Los 46 archivos fuera del scaffold están versionados. El del scaffold no lo está.

## Hallazgos clase C y D (lista completa)

### C — rescate-admin-muni · `site/_astro/Dashboard.BVwCyD7k.js` · línea 1 (col. 13670) · `generic-api-key`

- Es un bundle minificado del panel municipal heredado (el sitio rescatado), versionado en el único commit del repo
  (`47f90b6`, 2026-08-21). Repo privado en `muni-graneros`.
- La coincidencia es un campo `secretAccessKey` literal dentro de un objeto de configuración que también trae
  `accountId` (32 hex), `accessKeyId` (32 hex), `bucketName` y una `publicUrl` bajo `*.r2.dev`. La forma es la de
  credenciales S3 de **Cloudflare R2** (clave de 64 hex). No es fixture ni placeholder.
- El mismo valor está también en `raw/Dashboard.beauty.js` (versionado), que gitleaks **no** reportó.
- Agravante: es código de cliente. Si el panel heredado sigue publicado, la credencial es descargable por cualquiera
  que abra el sitio, con independencia de este repo. **No verifiqué si el sitio sigue en línea ni si el token sigue
  vigente** (no hice ninguna petición externa).
- Acción: revocar/rotar el token de API de R2 en Cloudflare, revisar el alcance que tenía (lectura/escritura, qué
  buckets) y los registros de acceso del bucket. Limpiar el historial es secundario (repo privado, un commit); lo
  urgente es la revocación.

### D — ninguno

Nota sobre los 8 `gcp-api-key` de `rescate-admin-muni` (clasificados A): son claves web de Firebase (`apiKey` del
`firebaseConfig`), 2 valores distintos (dos proyectos), presentes en `exportar-admin.mjs:9`,
`exportar-administrativo-gp.mjs:8`, `exportar-anonimo.mjs:12`, `exportar-admin-autenticado.mjs:15`,
`site-hr/_astro/firebase.CSERulib.js:3215`, `prod-bundles/firebase.CSERulib.js:3215`,
`site/_astro/rutValidator.XrkG6HDQ.js:3193`, `raw/rutValidator.beauty.js:21647`. Son identificadores públicos por
diseño (viajan en el bundle del sitio; el propio código los comenta como públicos). No se rotan; lo que protege los
datos son las reglas de Firestore y las restricciones de la clave en GCP. Conviene confirmar ambas, porque el repo
incluye un script de exportación anónima por REST.

## Detalle de los A (por qué son falsos positivos)

| Repo | Ruta:línea | Regla | Motivo |
|---|---|---|---|
| seguridad-graneros | `tests/Feature/SincronizacionMaestroEsquemaSeguroTest.php:77` | generic-api-key | URL falsa a `personas-api:8000` en `Http::assertSent` |
| seguridad-graneros | `docs/superpowers/plans/2026-09-20-terreno-en-react.md:14749` | generic-api-key | nombre de variable de entorno `=` número de minutos, en prosa |
| inventario-graneros | `tests/Feature/EscaladaDeRolesTest.php:120` | generic-api-key | contraseña de fixture en `fillForm` |
| atencionvecino | `docs/variables-env-pendientes.md:66` | generic-api-key | `PERSONAS_API_TOKEN=` vacío; captura el nombre de la variable siguiente |
| atencionvecino | `tests/Feature/Escaneo/AdjuntosPasanPorElAntivirusTest.php:38` | generic-api-key | URL falsa a `escaneo-api:8000` |
| atencionvecino | `tests/Feature/Accesos/EnviarAccesoAlRegistroTest.php:68` | generic-api-key | patrón `Http::fake` host:puerto/ruta |
| atencionvecino | `tests/Feature/Firma/ApiSelloDeFirmaTest.php:40` | generic-api-key | patrón `Http::fake` a `firma-api:8000` |
| atencionvecino | `tests/Feature/Escaneo/ApiEscanerDeArchivosTest.php:24` | generic-api-key | URL falsa a `escaneo-api:8000` |
| atencionvecino | `tests/Feature/Whatsapp/ApiWhatsappGatewayTest.php:60` | generic-api-key | patrón `Http::fake` a `mensajeria-api` |
| discapacidad-graneros | `.env.testing.example:87` | generic-api-key | `SEED_DEMO_PASSWORD=` vacío; captura la variable siguiente |
| discapacidad-graneros | `tests/Feature/Privacidad/Panel/SolicitudSupresionTest.php:194` | generic-api-key | URL falsa a `personas-api:8000` |
| laravel-muni-shared | `tests/ApiPersonaResolverTest.php:69`, `:125` | generic-api-key | mensaje de excepción y URL falsa con RUT de prueba |
| paginaweb-graneros | `tests/Feature/EscaladaAlCrearCuentaTest.php:59`, `:79`, `:97` | generic-api-key | contraseña de fixture |
| paginaweb-graneros | `tests/Feature/IntentosDeAccesoAlPanelTest.php:118` | generic-api-key | contraseña de fixture |
| paginaweb-graneros | `tests/Feature/RestablecerContrasenaReglaTest.php:39`, `:40` | generic-api-key | contraseña de prueba de la regla |
| paginaweb-graneros | `tests/Feature/ReporteDeErroresSinDatosPersonalesTest.php:30` | generic-api-key | constante `KEY_DE_PRUEBA` para probar el filtrado |
| paginaweb-graneros | `tests/Feature/PersonaMaestroTest.php:88` | generic-api-key | URL falsa a `personas-api:8000` |
| plataforma-graneros | `docs/superpowers/plans/2026-09-05-firma-graneros-plan.md:1968` | generic-api-key | snippet de test dentro del plan (mismo de atencionvecino) |
| plataforma-graneros | `docs/superpowers/plans/2026-09-05-registro-accesos-graneros-plan.md:2694` | generic-api-key | ídem |
| plataforma-graneros | `docs/superpowers/plans/2026-09-05-mensajeria-graneros-plan.md:2977` | generic-api-key | ídem |
| hefesto-laravel-acceso | `src/Candados/CandadosDeAcceso.php:319` | generic-api-key | contraseña de fixture del contrato de pruebas que el paquete distribuye en `src/` |
| hefesto-signudoc | `docs/hefesto/api-puente.md:58` | generic-api-key | cabecera `Idempotency-Key` de ejemplo en un `curl` |
| hefesto-signudoc | `src/lib/backup.test.ts:30`, `:34`, `:44` | generic-api-key | tokens de prueba (caso correcto e incorrecto) |
| hefesto-signudoc | `src/lib/pdf-preview-error.test.ts:13` | generic-api-key | PDF de prueba en base64 (1632 caracteres) |
| hefesto-signudoc | `src/lib/signer-national-id.test.ts:27` | generic-api-key | secreto de prueba en `env` del test |
| hefesto-pos | `tests/auditoria.test.mjs:46` | generic-api-key | valor esperado de 12 hex en un `assert` |
| hefesto-registro | `tests/isla/20_arranque.bats:36` | curl-auth-header | `curl` del helper + cabeceras de prueba de la línea 41 |
| hefesto-registro | `tests/isla/20_arranque.bats:41`, `:271` | generic-api-key | `X-Idempotency-Key` de prueba; el test dice que la firma no es válida |
| infra-contabo | `scripts/guardar-discord-y-desplegar.sh:73` | generic-api-key | lista de **nombres** de claves requeridas en el YAML de sops, sin valores |
| recordatorios | `tests/Feature/EscaladaDeRolesTest.php:120` | generic-api-key | contraseña de fixture (mismo archivo que el scaffold) |

## Recomendación por repo

En todos los casos «allowlist» significa el archivo del operador
`/home/cesar/Dev/scripts/strix-guard/allowlist/<repo>.toml` (no versionado, checkout principal de las herramientas).
Añadir a `.gitleaksignore` o al `.gitleaks.toml` del repo no cambia el resultado del preflight. Cada archivo usa
`[allowlist]` **o** `[[allowlists]]`, nunca ambos (`validar_allowlist` lo rechaza); respetar el formato que ya tenga.
Recomiendo rutas exactas, no `tests/` completo, para que un secreto real nuevo en tests siga bloqueando.

- **scaffold-laravel-filament-pwa** — cambio en la herramienta: excluir `/graphify-out/` en `copiar_aislado` cuando no
  esté versionado (misma política que `artefactos_build`, línea 312: añadir `graphify-out` a esa lista). Alternativa
  menor: ruta `graphify-out/cache/stat-index.json` en su allowlist. Solo este repo tiene `graphify-out/` hoy.
- **rescate-admin-muni** — **rotar credencial** (R2, ver sección C). Después, crear allowlist con las 8 rutas de
  claves web de Firebase y, una vez revocado el token, las 2 de `Dashboard` (`site/_astro/Dashboard.BVwCyD7k.js`,
  `raw/Dashboard.beauty.js`). No allowlistar `Dashboard` antes de revocar.
- **seguridad-graneros** — añadir rutas: `tests/Feature/SincronizacionMaestroEsquemaSeguroTest.php`,
  `docs/superpowers/plans/2026-09-20-terreno-en-react.md` (regla generic-api-key).
- **inventario-graneros** — añadir ruta `tests/Feature/EscaladaDeRolesTest.php` (bloque `[[allowlists]]`).
- **atencionvecino** — añadir rutas: `docs/variables-env-pendientes.md` y los 5 tests listados arriba.
- **discapacidad-graneros** — añadir rutas `.env.testing.example` y
  `tests/Feature/Privacidad/Panel/SolicitudSupresionTest.php`.
- **laravel-muni-shared** — crear allowlist con ruta `tests/ApiPersonaResolverTest.php`.
- **paginaweb-graneros** — crear allowlist con los 5 tests listados arriba.
- **plataforma-graneros** — añadir las 3 rutas de `docs/superpowers/plans/2026-09-05-*-plan.md` listadas arriba.
- **hefesto-laravel-acceso** — crear allowlist con ruta `src/Candados/CandadosDeAcceso.php`.
- **hefesto-signudoc** — crear allowlist con `docs/hefesto/api-puente.md`, `src/lib/backup.test.ts`,
  `src/lib/pdf-preview-error.test.ts`, `src/lib/signer-national-id.test.ts`.
- **hefesto-pos** — añadir ruta `tests/auditoria.test.mjs`.
- **hefesto-registro** — crear allowlist con ruta `tests/isla/20_arranque.bats` (cubre las dos reglas).
- **infra-contabo** — crear allowlist con ruta `scripts/guardar-discord-y-desplegar.sh`.
- **recordatorios** — crear allowlist con ruta `tests/Feature/EscaladaDeRolesTest.php`.

Mejora opcional de la herramienta para reducir la recurrencia: el falso positivo «`VAR=` vacío + nombre de la
variable siguiente» ya tiene un regex en la allowlist de `plataforma-graneros`; moverlo a
`lib/gitleaks-defaults.toml` lo resolvería para todos los repos (hoy afecta a atencionvecino y discapacidad).

## Método y límites

- Estructura de los informes revisada sin volcar valores (ya vienen redactados por la herramienta).
- Versionado: `git -c core.fsmonitor=false ls-files --error-unmatch` por archivo.
- Contexto: script propio que sustituye todo literal y token largo por un descriptor (longitud, clase de caracteres,
  entropía, palabras pista) y solo deja ver nombres de variables, hosts y nombres de cabeceras.
- La coincidencia del bundle minificado se localizó re-ejecutando gitleaks con `--redact` sobre ese único archivo.
- Las líneas corresponden al árbol de trabajo actual de cada checkout (varios están en ramas de trabajo, no en
  `develop`/`main`); si una rama cambió desde el barrido, la línea puede haberse movido.
- No se comprobó la vigencia de ninguna credencial ni el estado del sitio heredado.
- Al listar las allowlists del operador, la salida de mi terminal mostró los valores de fixture que el operador ya
  había aceptado ahí; no se copiaron a este informe.
