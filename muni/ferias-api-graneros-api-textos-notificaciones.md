# ferias-api-graneros — api-textos-notificaciones (corrección, 6-nov-2026)

Rama `feature/claude-api-textos-notificaciones-20261106`, base `feature/claude-api-integracion-20261106` (8c89dad).
Textos del formulario público y plantillas de correo configurables por feria, versionados en MariaDB, con lista
blanca de variables y respaldo a la plantilla institucional.

## Lo que resuelve

- **Textos del formulario por feria** (descripción, requisitos y fechas del evento) y **plantillas de los cuatro
  correos** (confirmación, comprobante, puesto y recordatorio), versionados: la vigente es la de número mayor y las
  anteriores no se editan.
- **Lista blanca de variables por correo** (`{feria}`, `{enlace}`, `{nombre}`, `{fecha}`, `{sector}`, `{puesto}`,
  `{monto}`); el RUT se rechaza con su propio mensaje y no viaja por correo.
- **Respaldo institucional**: sin plantilla, o si la base no responde, el correo sale con la plantilla de siempre.
  Lo que no se edita (botón, puestos, total, pago, adjuntos, folio y avisos legales) lo sigue poniendo el sistema.
- **Ability `ferias:configurar`** (`FERIAS_ROLES_CONFIGURAR`): cuatro rutas Sanctum y dos comandos de consola que
  comparten servicio y validación. El rol se re-lee del directorio en cada petición; la ability sola no basta.
- El texto del consentimiento **no tiene ruta**: lo fija la versión del aviso de privacidad, que vive en el código.

## Qué cambió en esta ronda (revisión 1 pidió CAMBIOS)

1. **Regresión de la tarea 3 en rojo (exit 1).** El comando exacto del plan fallaba con 7 filas en `voucher_envios`
   donde esperaba 2. La causa no era el cambio: cinco archivos de `Feature/Ferias` avisan una asignación **sin**
   `RefreshDatabase`, así que sus renglones quedaban comprometidos y el test que cuenta los renglones de una
   inscripción los contaba como suyos —el resultado dependía del orden de los archivos, no del código. Se corrigió
   la aislación en `tests/Pest.php`: la tabla se vacía **después** de cada test de la carpeta, y solo para los que
   no usan `RefreshDatabase` (los que sí la usan ya están aislados). Ningún test del plan se modificó y el comando
   exacto del plan ahora sale en verde (89 tests).
2. **Tarea 4 sin verde.** Implementadas las cuatro rutas, el controlador, la ability, el catálogo con los textos
   vigentes y la lista de rutas.
3. **Tarea 5 sin verde.** Implementados los comandos `ferias:textos-formulario` y `ferias:plantilla-correo`.
4. **Tarea 6 sin verde.** Verificación final completa (suite, PHPStan 8, Pint, los dos escáneres, el diff --stat) y
   entrada en el `CHANGELOG.md`.
5. **Escáneres.** `red-team-fuzzer` 0 ALTO / 0 MEDIO; `universal-pattern-detector --with-semgrep` 0 ALTO, 0 MEDIO,
   50 BAJO (43 en archivos preexistentes). Los BAJO de código nuevo son «método extenso» y «clase grande», y el
   plan sellado decidió explícitamente **no** introducir un patrón de diseño: no se reestructuró por un umbral
   heurístico.

## Revisión 2 (Codex) — los cuatro hallazgos, resueltos

1. **`plantillaVigente()` prometía no lanzar y el `try` no cubría todo.** Ahora el `try` envuelve la lectura **y** la
   construcción de la plantilla: la promesa es literal.
2. **Faltaban dos pruebas del catálogo y de la traza.** Agregadas al archivo de la tarea 4: el catálogo sigue
   respondiendo 200 con `textos: null` cuando la base de textos no responde, y la traza dice qué se guardó sin
   decir qué se escribió (el contenido no aparece en el log).
3. **Faltaba registrar el `git diff --stat` que pide el plan.** Registrado con `verificar.sh` y adjunto arriba.
4. **La limpieza de `voucher_envios` era global.** Resuelto en dos rondas más, hasta llegar al plan v3 (abajo).

## Revisiones 3 y 4 (Codex) y plan v3 — el aislamiento, local y medido

El arquitecto re-seIló el plan (v3): las tareas 1–5 quedan «cumplida» y la **tarea 6** es ahora la única pendiente:
eliminar la limpieza centralizada de `voucher_envios` y dar aislamiento local a los archivos que la escriben.

Lo que se hizo, tal como lo pide el plan v3:

- **`tests/Pest.php`**: sin `use Illuminate\Support\Facades\DB;` y sin ningún `afterEach`. El `beforeEach` de proxies
  queda como estaba.
- **Nueve archivos** (los que de verdad alcanzan escrituras de `voucher_envios`, medidos uno por uno):
  `ColaCifradaTest`, `ConfirmacionControllerTest`, `DobleOptInTest`, `MontoNoNegativoTest`,
  `NotificacionSinDatosPersonalesTest`, `RegistroDelAvisoTest`, `RutasEstrictasTest`, `VoucherCorreoTest` y
  `VoucherNormasIncompletasTest` llevan `use Illuminate\Foundation\Testing\RefreshDatabase;` y
  `uses(RefreshDatabase::class);` (uno cada uno).
- **Test estructural** (el del plan): `Aislamiento local correcto`, código 0.
- **Prueba funcional en los dos órdenes** (normal e inverso): 61 tests, 300 aserciones, código 0 en ambos.
- **El diff de la tarea**: 10 archivos, +27/−36 (muy por debajo de 20 KB). No cambia producción.

Cómo se midió la lista de los nueve: se corrió cada archivo de `Feature/Ferias` por separado contra la base de
pruebas y se contó lo que dejaba cada uno. Los que no aparecen en la lista no escriben esa tabla.


## Dos archivos fuera de la lista del plan original (consecuencia, no alcance nuevo)

- `tests/Feature/ApiExigeSegundoFactorTest.php`: el candado de MFA exige que toda ruta de `api/` esté en su
  excepción por nombre y método. Las cuatro rutas nuevas usan Sanctum (como `auth.me` y `auth.logout`), así que se
  agregaron a esa excepción con la misma justificación.
- `tests/Pest.php` y los nueve archivos de tests: el plan v3 los nombra de forma expresa (tarea 6).

## Evidencia

- Suite completa: **2039 passed, 51 skipped, 0 failed** (8265 aserciones) sobre el HEAD final.
- Los nueve archivos de la tarea 6, en orden normal e inverso: 61 passed / 300 aserciones en ambos.
- Test estructural del plan v3: `Aislamiento local correcto` (código 0).
- PHPStan nivel 8: `[OK] No errors` (199 archivos).
- Pint: `PASS` 545 archivos, sin cambios.
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep .`: 0 ALTO, 0 MEDIO, 50 BAJO.
- `git diff --check`: sin errores. `git diff --stat`: 10 archivos (los de la tarea 6), +27/−36.
- `git diff --stat feature/claude-api-integracion-20261106...HEAD`: 33 archivos, +2875/−40.
- Compuerta de entrega (`comprobar-entrega.sh`): sin motivos (exit 0).

**Una corrida de la suite salió en rojo por el entorno, no por el código**: 142 tests con
`SQLSTATE[HY000] [2002] Connection refused` — otra sesión reinició el contenedor de MariaDB en mitad de la corrida
(el contenedor tiene «Up 7 minutes» y la carga de la máquina estaba en 15). Al repetirla sobre el mismo HEAD salió
completa en verde.

## Hallazgo de seguridad: el tenant de la feria y el del operador

La revisión de seguridad automatizada y la auditoría independiente apuntaron lo mismo: el filtro de tenant
comparaba la feria con el tenant **del despliegue**, pero no con el del **operador**.

**Corregido** (commit `f70351e`): ahora el tenant de la feria tiene que coincidir con el del despliegue (si está
configurado) **y con el del operador**. Con dos municipios en el mismo proyecto de Firebase, el administrador de uno
ya no configura las ferias del otro. Hay una prueba que lo demuestra: un operador con rol `admin` y
`tenantId: 'otro-municipio'` recibe 404 —«no encontramos esa feria»— sobre una feria de `graneros`, tanto para leer
como para escribir. En un despliegue de un solo municipio el comportamiento no cambia: los dos tenants coinciden.

**Lo que queda, y por qué no se cambia en el código**: el caso residual es cuando **nadie** declara tenant —el
despliegue sin `FERIAS_TENANT_ID`, el documento del operador sin tenant y la feria sin tenant—: sin tenant declarado
no hay nada contra qué comparar. Cerrarlo en falso (rechazar cuando falta el tenant) rompe los tests del plan
sellado, que fijan `ferias.tenant_id = null` y esperan que la feria se alcance: es una decisión de plan, no de
implementación, y la corresponde al arquitecto.

Cómo queda cerrado en la práctica:

- `UsuarioOperativo::desdeFirebase` ya rechaza a un operador de otro tenant cuando el despliegue declara el suyo
  (`UsuarioOperativo.php:81`, el adaptador real pasa `config('ferias.tenant_id')`), y ese caso responde **403**.
- Con `FERIAS_TENANT_ID` puesto, la feria que no declare ese tenant responde **404**.
- Con `FERIAS_TENANT_ID` **sin** poner, el vínculo operador↔fairia es el que impide el cruce entre municipios.

**Por eso `FERIAS_TENANT_ID` tiene que estar puesto y verificado en el despliegue**: es el requisito que cierra el
caso residual, y por eso está en la lista de «antes de desplegar».

## Estado de la revisión

- **`revisar` ronda 7 (Codex): VEREDICTO APROBADO** → salida 4, **APROBADO-PROVISIONAL** (`revision-7.md`). El
  arquitecto revisó el diff final, incluida la corrección de tenant: «la corrección de aislamiento por tenant
  devuelve 404 para lectura y escritura entre municipios. No detecté inyección, IDOR residual demostrable dentro
  del contrato, SSRF ni secretos versionados».
- La ronda 6 (antes de la corrección de tenant) también fue APROBADO.
- **`confirmar` (segunda opinión) NO se pudo completar desde esta sesión**: la cadena de confirmación es la defecto
  menos MiniMax y menos el proveedor que ya aprobó (codex), o sea `gemini,copilot`. Gemini sale `sin-entidad`
  (vetado para los repos de `~/Dev/muni`; se abre con `ARQ_GEMINI_MUNI=1`, decisión de César) y Copilot está sin
  cuota —la cuenta `muni-graneros` no tiene Copilot, así que esperar no lo arregla. Evidencia en `consultas.log`.
- **El slug queda en la cola**: `claude-arquitecto.sh confirmar api-textos-notificaciones` desde una sesión Claude.
- **Sin push, PR, merge ni despliegue**: el plan los deja fuera de alcance.

## Commits de la rama (base `feature/claude-api-integracion-20261106`)

```
cb0eed7 fix(tests): cada archivo que escribe registros de envíos se aísla solo
fa824af fix(tests): la limpieza de voucher_envios va solo en los archivos que la ensucian
d2a7094 fix(ferias): los cuatro hallazgos de la revisión del arquitecto
bfad942 docs(env): el orden de los roles de configuración sigue al del plan
2731952 test(ferias): las rutas de configuración quedan en la excepción del candado de MFA
631199f docs(changelog): textos del formulario y plantillas de correo por feria
24f5f28 fix(tests): los tests de ferias empiezan con el registro de envíos vacío
948301e feat(ferias): comandos de consola para los textos y las plantillas de una feria
30b022a feat(ferias): endpoints para configurar los textos y las plantillas de una feria
2cce7f1 feat(ferias): los cuatro correos usan la plantilla vigente de su feria
8a17f12 feat(ferias): versiones del contenido de una feria en MariaDB
ee529c3 feat(ferias): núcleo de plantillas de correo y textos del formulario
```


## Diff contra la base del plan

```
 .env.example                                       |   2 +
 CHANGELOG.md                                       |  17 +
 app/Console/Commands/PlantillaDeCorreoFeria.php    | 196 +++++++++++
 app/Console/Commands/TextosDeFormularioFeria.php   | 171 ++++++++++
 app/Ferias/Contenido/ContenidoDeFeria.php          | 277 ++++++++++++++++
 app/Ferias/Contenido/EventoDeCorreo.php            |  82 +++++
 app/Ferias/Contenido/PlantillaDeCorreo.php         | 283 ++++++++++++++++
 app/Ferias/Contenido/TextosDeFormulario.php         | 118 ++++++++++
 app/Ferias/Contratos/RepositorioFerias.php         |  18 +
 app/Ferias/Firebase/FirestoreRest.php              |  46 ++-
 app/Http/Controllers/Auth/ApiAuthenticationController.php |   6 +
 app/Http/Controllers/Ferias/CatalogoController.php |  46 ++-
 app/Http/Controllers/Ferias/ConfiguracionFeriaController.php | 368 +++++++++++++++++
 app/Http/Controllers/Ferias/InscripcionController.php |   1 +
 app/Models/PlantillaDeCorreoVersion.php            |  63 ++++
 app/Models/TextoDeFormularioVersion.php            |  63 ++++
 app/Notifications/ConfirmarInscripcion.php         |  79 ++++-
 app/Notifications/InscripcionRecibida.php          |  70 ++++-
 app/Notifications/PuestoAsignado.php               |  45 +++-
 app/Notifications/RecordatorioFeria.php            |  34 +--
 config/ferias.php                                  |   8 +
 database/migrations/2026_11_06_130000_create_contenido_de_feria_tables.php |  60 ++++
 routes/ferias.php                                  |  39 +++
 tests/Fakes/RepositorioFeriasEnMemoria.php         |  22 +
 tests/Feature/ApiExigeSegundoFactorTest.php        |   9 +
 tests/Feature/Ferias/ComandosDeContenidoTest.php   |  80 +++++
 tests/Feature/Ferias/ConfiguracionFeriaApiTest.php | 159 +++++++++
 tests/Feature/Ferias/ContenidoDeFeriaTest.php      | 103 ++++++++
 tests/Feature/Ferias/PlantillasEnLosCorreosTest.php | 169 ++++++++++
 tests/Feature/Ferias/RutasEstrictasTest.php        |  10 +-
 tests/Pest.php                                     |  27 ++
 tests/Unit/Ferias/FirestoreRestTextosFormularioTest.php |  52 ++
 tests/Unit/Ferias/PlantillaDeCorreoTest.php        | 135 ++++++++
 33 files changed, 2818 insertions(+), 40 deletions(-)
```

## Auditoría de seguridad del diff (independiente, 6-nov-2026)

Sin hallazgos de **ALTO**. La lista blanca de variables bloquea el RUT, `TextoSeguro` + `allow_unsafe_links=false`
anulan HTML y enlaces en el correo, el asunto no admite CRLF, la ability no basta (el rol se re-lee), los logs solo
llevan feria/tipo/versión/uid y la cola solo suma el `feriaId`.

Dos cosas para que el arquitecto decida (no se tocaron porque son el diseño sellado del plan):

- **MEDIO — el filtro de tenant falla abierto si `FERIAS_TENANT_ID` no está puesto.**
  `ConfiguracionFeriaController.php:301-309` solo compara el tenant cuando la variable tiene valor: con
  `ferias.tenant_id = null`, un `admin`/`devs` de cualquier despliegue que apunte al mismo proyecto Firebase
  pasa el filtro y escribe la configuración de una feria ajena (y la publica en Firestore, que es lo que lee el
  formulario público). Es lo que dice el plan al pie de la letra («`config('ferias.tenant_id')` no vacío y …»),
  y su propio test de la tarea 4 depende de que con el tenant en `null` la feria se alcance. **Por eso
  `FERIAS_TENANT_ID` tiene que estar PUESTO y verificado en el despliegue**; si se quiere cerrar en falso,
  es un cambio de plan (y del test), no un detalle de implementación.
- **BAJO — los endpoints aceptan query string.** `guardarTextos` lee `$request->all()` y `guardarPlantilla` lee
  `input('asunto')` / `input('cuerpo')`, así que el texto puede quedar escrito en los registros de Caddy y
  Cloudflare. Los endpoints del panel rechazan cualquier query no vacía (`AutorizacionDeFeria:57`); estos no.
  Sin datos personales (es texto municipal), pero es la convención que el propio sistema se dio.

## Fuera de alcance (del plan)

Front `venta-puestos` (pantalla de administración, uso de los textos en el formulario público, regla de Firestore
`allow get` para `inscripciones_publicas_textos/{feriaId}` y el `setDoc` sin `merge` de `Inscritos.jsx`), permiso
granular «Gestión de Ferias», historial de versiones por endpoint, registro de qué versión salió en cada envío,
edición del consentimiento, la puerta legal del recordatorio, despliegue, migraciones en producción, push y PR.

**Antes de desplegar**:

1. la migración `2026_11_06_130000_create_contenido_de_feria_tables` crea dos tablas;
2. `FERIAS_TENANT_ID` **puesto** (ver el MEDIO de la auditoría): con la variable vacía el filtro de tenant no
   filtra;
3. `FERIAS_ROLES_CONFIGURAR` es opcional (valor por omisión `devs,admin`).
