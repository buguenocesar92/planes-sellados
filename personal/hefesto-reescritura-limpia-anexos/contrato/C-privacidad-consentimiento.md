# Contrato C — Privacidad: consentimiento, textos, finalidades, bitácora y titulares

Sala limpia. Fuente única: los consumidores, leídos con `git show`/`git grep` sobre estas refs:

| Repo | Ref | Commit |
|---|---|---|
| calify-fit-api | origin/develop | ef8de5f |
| hefesto-scaffold | origin/develop | b7a8dbe |
| hefesto-laravel-ui | origin/main | adf78ad |
| hefesto-laravel-arcop-panel | origin/develop | a4885fc |
| hefesto-laravel-mfa | origin/develop | 6ceadaf (**no usa nada de esta área**) |
| hefesto-cotizador | origin/develop | c854948 |
| cas-graneros | origin/develop | 7825dbb |

No se leyó el paquete, ningún `vendor/` ni `~/Dev/muni`. Lo que dice "según el spec de calify" sale de
`calify-fit-api:docs/superpowers/specs/2026-11-14-consentimiento-salud-design.md` (un documento del consumidor que
describe lo que el consumidor cree del paquete). Es evidencia más débil que un test.

Convenciones: **[INFERIDO]** = deducido, sin test que lo fije. **[DUDA]** = ambiguo o contradictorio, hay que
decidirlo. "Fijado por test" = hay un test del consumidor que falla si no se cumple.

`hefesto-scaffold`, `hefesto-cotizador` y `cas-graneros` tienen `app/Models/Persona.php`,
`app/Privacidad/BuscadorDePersonas.php`, `tests/Feature/ArcopListoTest.php` y `tests/Feature/PersonaTitularDeDatosTest.php`
**idénticos byte a byte** a los de calify (verificado con `diff`). Abajo cito calify y vale para los cuatro.

---

## 0. Restricción de versión (leer primero)

- calify, scaffold, cotizador, cas y arcop-panel piden `hefesto/laravel-shared: ^0.1`. El lock de calify y de scaffold
  fija `v0.1.0` (y `hefesto/laravel-ui v0.1.0`).
- `hefesto-laravel-ui@origin/main` pide `hefesto/laravel-shared: ^0.2` y **exige** que `BuscaTitulares` declare
  `comoSeBusca()` (ver §13).
- Los `BuscadorDePersonas` del scaffold **no** implementan `comoSeBusca()`. Si la interfaz de 0.1 lo declarara, esas
  clases darían error fatal. → **La reescritura tiene que mantener dos líneas de contrato (0.1 sin `comoSeBusca`,
  0.2 con él) o subir a la vez a los adoptantes del scaffold.** [DUDA de diseño, no de comportamiento].

---

## 1. Configuración `privacidad.*`

### Ubicaciones
- `calify-fit-api:config/privacidad.php:12-14` → `return ['sistema' => 'calify-fit-api'];`. Su docblock (`:5-11`) dice:
  "El resto de las claves `privacidad.*` las aporta el paquete (`mergeConfigFrom`)".
- `privacidad.sistema`: calify `app/Support/Calify/HealthConsent.php:40`, `database/migrations/2026_11_14_000001_register_calify_health_purpose.php:18-21`,
  `tests/Feature/Calify/HealthConsentServiceTest.php:31`; arcop `src/ArcopPanelServiceProvider.php:111`,
  `src/Bitacora/LineaDeTiempo.php:43,54`, `src/Http/Controllers/SolicitudesController.php:24`, `tests/TestCase.php:38`;
  ui `src/Filament/Privacidad/SolicitudResource.php:101`, `tests/TestCase.php:87`.
- `privacidad.disco_evidencia`: ui `SolicitudResource.php:241-268`, `tests/PanelArcopTest.php:358,366`, `tests/TestCase.php:88`;
  arcop `src/Http/Controllers/RecepcionController.php:259`, `src/AdoptanteIncompleto.php:39`, `tests/AcreditacionTest.php:39,93`.
- `privacidad.plazo_respuesta_dias`: arcop `tests/TestCase.php:39` (lo fija en `30`; es del área ARCOP).

### Superficie
| Clave | Tipo | Quién la pone | Qué hace el consumidor |
|---|---|---|---|
| `privacidad.sistema` | string | **el adoptante** | Filtra finalidades, solicitudes y bitácora por sistema; la migración de calify aborta si llega vacía. |
| `privacidad.disco_evidencia` | ?string | el paquete la fusiona como `env('PRIVACIDAD_DISCO_EVIDENCIA')` **sin default** (comentario `ui:SolicitudResource.php:245-247`) | `trim((string) …) === ''` ⇒ el consumidor lanza excepción. |
| `privacidad.plazo_respuesta_dias` | int | el paquete (default) o el test | Área ARCOP; aquí solo se registra que la clave existe. |

### Comportamiento esperado
- El paquete registra un `config/privacidad.php` propio con `mergeConfigFrom`, así que el `config/privacidad.php` del
  adoptante, que solo trae `sistema`, **no borra** las demás claves. [INFERIDO de calify `config/privacidad.php:7-8`]
- `privacidad.sistema` no tiene un default útil: el adoptante tiene que declararlo. [INFERIDO] [DUDA: no se sabe si
  el default es `null`, `''` o `config('app.name')`; calify trata `''` como error.]
- `privacidad.disco_evidencia` vale `null` si la variable de entorno no existe. Fijado por test en ui (`PanelArcopTest.php:358`),
  que asume que la clave existe con valor null.

### Casos de aceptación
1. App con `config/privacidad.php = ['sistema' => 'x']` → `config('privacidad.sistema') === 'x'` y `config('privacidad.plazo_respuesta_dias')` sigue con el valor del paquete (no null).
2. Sin `PRIVACIDAD_DISCO_EVIDENCIA` → `config('privacidad.disco_evidencia') === null`.
3. `PRIVACIDAD_DISCO_EVIDENCIA=evidencia` → `'evidencia'`.

---

## 2. Migraciones y tablas `privacidad_*` (lo que los consumidores tocan directo)

Los consumidores **escriben y leen estas tablas con el query builder**, así que nombres de tabla y de columna son
contrato público.

### Carga y orden
- El paquete carga sus migraciones solo (`loadMigrationsFrom`): los tests de calify (`RefreshDatabase`) y de arcop/ui
  (Testbench con `HefestoSharedServiceProvider`, `arcop:tests/TestCase.php:25`) encuentran las tablas sin publicar nada.
  Las migraciones fixture de arcop (`tests/Fixtures/migrations/0001_01_01_000000_crear_tablas_de_prueba.php`) solo crean tablas de prueba.
- **Orden:** `calify:database/migrations/2026_11_14_000001_…` hace `insertOrIgnore` en `privacidad_finalidades`, y
  `arcop:database/migrations/2026_09_03_000000_add_solicitud_ref_a_privacidad_bitacora.php` hace `ALTER` sobre
  `privacidad_bitacora`. → **las migraciones del paquete tienen que llevar un timestamp anterior a `2026_09_03_000000`.**
  [INFERIDO; si no se cumple, esas migraciones fallan en una base vacía]
- Tienen que correr en **SQLite** (suites de arcop y ui, `:memory:`, ui con `foreign_key_constraints => true`) y en **MariaDB 11** (calify).

### `privacidad_finalidades`
Columnas usadas (calify `…register_calify_health_purpose.php:24-37`, tests): `id`, `sistema`, `codigo`, `nombre`,
`descripcion`, `base_licitud` (string, valor del enum), `excepcion_dato_sensible` (string nullable), `es_accesoria`
(bool), `admite_nna` (bool), `categorias_datos` (JSON array de strings), `activa` (bool), `norma_habilitante`
(string nullable, arcop `tests/BandejaTest.php:20`), `created_at`, `updated_at`.
- Unicidad: calify usa `insertOrIgnore` y espera `count()==1` (`HealthConsentServiceTest.php:51`). → índice único al
  menos sobre `(sistema, codigo)`. [INFERIDO]
- calify lo actualiza a mano: `->update(['activa' => false])` (`HealthConsentServiceTest.php:70`). → **no** debe haber trigger de inmutabilidad en esta tabla.
- FK desde consentimientos con `cascadeOnDelete` (comentario calify migración `:40-43`). Por eso calify nunca borra la finalidad.

### `privacidad_textos`
Columnas usadas: `id`, `version` (int), `hash` (sha256 hex), `contenido`, `vigente_desde` (datetime). Calify cuenta
filas (`HealthConsentServiceTest.php:174,181,186`). Una fila por versión publicada. Inmutable (según el spec de calify:
"trigger en el motor", `InmutabilidadEnBaseDeDatos`). [INFERIDO: columnas `codigo` y probablemente `sistema`]

### `privacidad_consentimientos`
Columnas leídas por los tests de calify (`HealthConsentServiceTest.php:85-94`, `ConsentEndpointsTest.php:76-84`,
`ConsentAccountRightsTest.php:80-93`): `id`, `titular_type`, `titular_id`, `user_id`, `finalidad_id`, `texto_id`,
`medio` (string), `otorgado_por` (string), `otorgado_en`, `revocado_en` (nullable), `ip_hash` (nullable),
`vigente_clave` (nullable, **único**).
- Calify filtra por `titular_type`/`titular_id`/`finalidad_id` (`HealthConsent.php:151-154`) y por `texto_id` (`:67`).
- Nunca se borra una fila (retiro = `revocado_en`).

### `privacidad_bitacora`
Columnas usadas: `id` (autoincremental; calify ordena por `id`), `sistema`, `evento`, `datos` (JSON **en claro**),
`titular_type`, `titular_id` (**string**: "tiene que poder guardar un RUT", arcop `tests/RecepcionSinEnumeracionTest.php:91`),
`user_id` (nullable), `ocurrido_en` (datetime).
- arcop agrega `solicitud_ref` como columna generada `json_unquote(json_extract(datos,'$.solicitud_id'))` STORED + índice
  (solo mysql/mariadb). → `datos` tiene que ser una columna JSON/texto **sin cifrar**, con un nombre fijo. ui
  (`SolicitudResource.php:816`) lo dice: "`privacidad_bitacora.datos`, que no está cifrada".
- arcop consulta `->where('datos->solicitud_id', …)` (`LineaDeTiempo.php:55`). → el operador JSON de Eloquent tiene que funcionar sobre `datos`.
- arcop, en SQLite, agrega una columna plana, corre `DB::table('privacidad_bitacora')->update(['solicitud_ref' => …])`
  **y espera que no falle**, y después hace `dropColumn` (`tests/IndiceLineaDeTiempoTest.php:76-98`). → la protección
  contra UPDATE (si existe en SQLite) no puede bloquear un UPDATE que solo toque columnas ajenas a la evidencia, y no
  puede impedir `ALTER`/`dropColumn`. [DUDA: hay que elegir entre trigger por columna o ningún trigger en SQLite]
- Inmutabilidad: según el spec de calify, trigger `BEFORE UPDATE`; el trigger no cubre `DELETE` (es un límite que el
  propio paquete declara). Pero `Bitacora::desvincular` tiene que poder poner `titular_id`/`titular_type`/`user_id` en NULL (§11).
  → el trigger deja pasar el paso a NULL de esas columnas y bloquea cualquier cambio de `evento`, `datos`, `ocurrido_en` y `sistema`. [INFERIDO]

### `privacidad_solicitudes`
Del área ARCOP. Aquí solo consta que es "compartida por todo el ecosistema" y se filtra por `sistema` (ui `SolicitudResource.php:69,101`).

---

## 3. `Hefesto\Shared\Privacidad\Modelos\Finalidad` (modelo Eloquent)

### Ubicaciones
calify `app/Support/Calify/HealthConsent.php:12,37-44,149`; `tests/Feature/Calify/HealthConsentServiceTest.php:9,35-49`;
arcop `tests/BandejaTest.php:7,18-21`, `tests/CicloArcopTest.php:10,24-27`, `tests/IndiceLineaDeTiempoTest.php:7,35-38`.

### Superficie
- `Finalidad::query()` → Builder con **scope `delSistema(string $sistema)`** (`HealthConsent.php:40`), seguido de
  `->where('codigo', …)->where('activa', true)->first()` → `?Finalidad`.
- `Finalidad::create([...])` con `sistema`, `codigo`, `nombre`, `base_licitud` (instancia de `BaseLicitud`) y `norma_habilitante` (arcop).
  Las columnas que no se pasan (`activa`, `es_accesoria`, `admite_nna`, `categorias_datos`, `excepcion_dato_sensible`, `descripcion`)
  tienen default o son nullable. → mass assignment habilitado para esas claves.
- Atributos con cast (fijados en `HealthConsentServiceTest.php:38-45`):
  - `sistema`: string, `codigo`: string
  - `base_licitud` → `BaseLicitud` (enum backed)
  - `es_accesoria` → bool (`toBeTrue()`, estricto)
  - `categorias_datos` → `list<CategoriaDato>` (`toBe([CategoriaDato::Salud])`, comparación estricta: array de casos de enum, no de strings)
  - `excepcion_dato_sensible` → `?ExcepcionDatoSensible`
  - `admite_nna` → bool, `activa` → bool
- `$finalidad->getKey()`, `$finalidad->codigo` (calify `HealthConsent.php:111,154`).
- Método de instancia **`validarInvariantes(): void`** (`HealthConsentServiceTest.php:49`). Se llama sobre una fila
  insertada con el query builder y se espera que no lance.

### Comportamiento esperado
- `delSistema($s)` restringe a `sistema = $s`.
- `validarInvariantes()` lanza una excepción si la finalidad viola las reglas de la Ley 21.719 y no hace nada si las
  cumple. El comentario del test ("Las invariantes del módulo no se validan en un insert por query builder") indica que
  **también corren al guardar con Eloquent** (evento `saving`/`creating`). [INFERIDO]
- Invariantes que los datos del consumidor permiten deducir (todos [INFERIDO]; solo se fija el caso válido):
  - `base_licitud = FuncionLegal` exige `norma_habilitante` no vacía (arcop siempre la pasa junto).
  - Si `categorias_datos` trae una categoría sensible (salud), hace falta `excepcion_dato_sensible`.
  - `es_accesoria = true` corresponde a una finalidad "fundada en el consentimiento y revocable", y según el spec de
    calify (§4) es la condición para poder otorgar y revocar. → probablemente exige `base_licitud = Consentimiento`. [DUDA]
- Los valores en la base son los `->value` de los enums: `'consentimiento'`, `'consentimiento_expreso'`, `['salud']`.

### Casos de aceptación
1. Insertar con el query builder `{sistema:'s', codigo:'c', base_licitud:'consentimiento', excepcion_dato_sensible:'consentimiento_expreso', es_accesoria:true, admite_nna:false, categorias_datos:'["salud"]', activa:true}` → `Finalidad::query()->delSistema('s')->where('codigo','c')->first()` devuelve el modelo con `base_licitud === BaseLicitud::Consentimiento`, `categorias_datos === [CategoriaDato::Salud]`, `excepcion_dato_sensible === ExcepcionDatoSensible::ConsentimientoExpreso`, `es_accesoria === true`, `admite_nna === false`, `activa === true`; y `validarInvariantes()` no lanza.
2. `Finalidad::create(['sistema'=>'s','codigo'=>'r','nombre'=>'R','base_licitud'=>BaseLicitud::FuncionLegal,'norma_habilitante'=>'Ley 18.695'])` → se crea sin error.
3. `delSistema('otro')` no devuelve la finalidad de `'s'`.
4. Una segunda inserción `insertOrIgnore` con el mismo `(sistema, codigo)` no duplica la fila.
5. [INFERIDO] `FuncionLegal` sin `norma_habilitante` → `validarInvariantes()` lanza; `Finalidad::create(...)` también.
6. [INFERIDO] `categorias_datos=[Salud]` sin `excepcion_dato_sensible` → lanza.

---

## 4. Enums `BaseLicitud`, `CategoriaDato`, `ExcepcionDatoSensible`, `MedioDeConsentimiento`

Todos `Hefesto\Shared\Privacidad\*`, backed por string (los valores se comparan contra columnas crudas).

| Enum | Casos usados (consumidor) | Valor en la base | Ubicación |
|---|---|---|---|
| `BaseLicitud` | `Consentimiento` | `'consentimiento'` | calify migración `:29`, `HealthConsentServiceTest.php:40` |
| `BaseLicitud` | `FuncionLegal` | [DUDA: probablemente `'funcion_legal'`] | arcop `BandejaTest.php:20`, `CicloArcopTest.php:26`, `IndiceLineaDeTiempoTest.php:37` |
| `CategoriaDato` | `Salud` | `'salud'` | calify migración `:33`, test `:42` |
| `ExcepcionDatoSensible` | `ConsentimientoExpreso` | `'consentimiento_expreso'` | calify migración `:30`, test `:43` |
| `MedioDeConsentimiento` | `FirmaDigital` | `'firma_digital'` | calify `HealthConsent.php:108`, test `:90` |

- `MedioDeConsentimiento` trae además, según el spec de calify (§12.3), `firma_papel` y `verbal_registrada`
  (nombres de caso probables `FirmaPapel`, `VerbalRegistrada` [INFERIDO]). No tiene un caso de "aceptación electrónica en app"
  (decisión D4 de calify). [DUDA para el rediseño: agregarlo sería útil, pero hoy calify depende de `FirmaDigital`]
- Ningún consumidor usa `label()`, `cases()` ni otros métodos de estos enums.

### Casos de aceptación
1. `BaseLicitud::from('consentimiento') === BaseLicitud::Consentimiento`.
2. `CategoriaDato::Salud->value === 'salud'`; `ExcepcionDatoSensible::ConsentimientoExpreso->value === 'consentimiento_expreso'`; `MedioDeConsentimiento::FirmaDigital->value === 'firma_digital'`.
3. `BaseLicitud::FuncionLegal` existe.

---

## 5. `Hefesto\Shared\Privacidad\Textos` (servicio)

### Ubicaciones
calify `app/Support/Calify/HealthConsent.php:14,33,48`; `app/Console/Commands/PublishHealthConsentText.php:9,31,63`;
`tests/Pest.php:14,87-91`; `tests/Feature/Calify/HealthConsentServiceTest.php:111,130`;
`ConsentEndpointsTest.php:106`; `ConsentAccountRightsTest.php:32`; `HealthConsentGateTest.php:250`.

### Superficie
- Se resuelve del contenedor (constructor, inyección en `handle()`, `app(Textos::class)`). Instancia sin argumentos obligatorios.
- `vigente(string $codigo): ?TextoInformativo`
- `publicar(string $codigo, string $contenido): TextoInformativo`. El consumidor lee `->version`, `->hash` y `->getKey()` del retorno.

### Comportamiento esperado (fijado por tests salvo donde se marca)
- `vigente($c)` devuelve `null` si nunca se publicó nada con ese código; si hay publicaciones, devuelve **la última**.
- `publicar($c, $txt)`:
  - Crea una fila nueva. La primera versión de un código es `1` y cada publicación suma 1 (`HealthConsentServiceTest.php:167,173`; `historial[0]->texto->version === 2`).
  - `hash === hash('sha256', $contenido)` del contenido **tal como se recibe**, sin normalizar (calify recorta antes; el test publica `'Texto A'` directo y espera `hash('sha256','Texto A')`).
  - `contenido` se guarda tal cual (`$v1->contenido === 'Texto uno'`).
  - `vigente_desde = now()` (con `travelTo`, `publishedAt` sale igual a la hora congelada, `ConsentEndpointsTest.php:33`).
  - Publicar una versión nueva **no toca** los consentimientos existentes (los consentimientos sobre v1 siguen sin `revocado_en` hasta que alguien otorga sobre v2; calify decide "vigente" comparando `texto_id`). [INFERIDO: si `publicar` revocara, el historial seguiría pasando el test, pero el spec de calify dice que el paquete no lo hace y que lo resuelve calify]
- [DUDA] Si `publicar` rechaza contenido vacío o idéntico al vigente: calify lo comprueba **antes** de llamar, así que ningún test lo fija.
- [INFERIDO] Los textos se separan por `privacidad.sistema` además de por código (el docblock de calify `config/privacidad.php:10` dice que "las finalidades, los textos y la bitácora se filtran por él").
- Inmutabilidad: una vez publicada, la fila de texto no se puede editar (según el spec de calify, por trigger). Ningún test lo fija.

### Casos de aceptación
1. Base vacía → `vigente('c') === null`.
2. `publicar('c','A')` → `version 1`, `hash = sha256('A')`, `contenido 'A'`, `vigente_desde = now()`; `vigente('c')->getKey()` es ese id.
3. Después `publicar('c','B')` → `version 2`; `vigente('c')` devuelve v2; `privacidad_textos` tiene 2 filas.
4. `publicar('otro','X')` no cambia la versión de `'c'` (la numeración va por código). [INFERIDO]
5. `UPDATE privacidad_textos SET contenido='z'` en MariaDB → error del motor. [INFERIDO]

---

## 6. `Hefesto\Shared\Privacidad\Modelos\TextoInformativo` (modelo)

### Ubicaciones
calify `app/Support/Calify/HealthConsent.php:13,46,67,87,112-114`; `app/Data/Calify/ConsentTextData.php:7,26-35`;
`app/Data/Calify/ConsentRecordData.php:26-27` (vía relación); `PublishHealthConsentText.php:57-65`; `tests/Pest.php:13,87`.

### Superficie (atributos con cast)
- `getKey()` → int (calify hace `(int)`).
- `version` → **int** (Data class con tipo `int`, `strict_types`).
- `hash` → string (sha256 hex de 64 caracteres; calify usa `hash_equals` contra `hash('sha256', …)`).
- `contenido` → string.
- `vigente_desde` → Carbon (`->toIso8601String()`).

### Casos de aceptación
1. `TextoInformativo` que devuelve `publicar` → `is_int($t->version)`, `$t->vigente_desde instanceof CarbonInterface`, `strlen($t->hash) === 64`.

---

## 7. `Hefesto\Shared\Privacidad\Consentimientos` (servicio)

### Ubicaciones
calify `app/Support/Calify/HealthConsent.php:8,32,108,132`.

### Superficie
- Se resuelve del contenedor.
- `otorgar(Model $titular, Finalidad $finalidad, MedioDeConsentimiento $medio, array $opciones = []): Consentimiento`.
  Claves de `$opciones` que usa calify: `'texto' => TextoInformativo` (siempre la pasa) e `'ip' => string` (opcional).
  El titular es `App\Models\User`, que **no** implementa `TitularDeDatos`. → el tipo del parámetro es `Model` (o más amplio), no `TitularDeDatos`.
- `revocar(Model $titular, Finalidad $finalidad)`: calify ignora el retorno.
- Según el spec de calify (§2), existe también un método `vigente(...)`, que hoy no se usa. [DUDA de firma]
- Según el spec (§9), `exigirRegimenDeNna` solo se aplica si el titular implementa `TitularDeDatos`. Ningún consumidor lo llama.

### Comportamiento esperado
**otorgar** (fijado por `HealthConsentServiceTest.php:75-107,128-144` y `ConsentEndpointsTest.php:61-87,170-198`):
- Inserta una fila en `privacidad_consentimientos` con:
  - `titular_type = $titular->getMorphClass()`, `titular_id = $titular->getKey()`
  - `finalidad_id`, `texto_id = $opciones['texto']->getKey()`
  - `medio = $medio->value`
  - `otorgado_por = 'titular'` (default; calify no lo pasa) [DUDA: ¿hay una opción para `representante`?]
  - `otorgado_en = now()`, `revocado_en = null`
  - `ip_hash = hash('sha256', $opciones['ip'])` si viene `ip`; **null** si no viene. El paquete no agrega sal ni clave: calify antepone `APP_KEY.'|'` por su cuenta y el test lo comprueba con el valor exacto.
  - `user_id = auth()->id()` (con `actingAs($ana)`, `user_id = ana`, `ConsentEndpointsTest.php:80`). [INFERIDO: sin sesión, `null`]
  - `vigente_clave` no nulo y **único** mientras el consentimiento esté vigente.
- La IP en claro no aparece en ninguna columna (`json_encode($fila)` no contiene `127.0.0.1`).
- Escribe **antes** que el consumidor una entrada de bitácora `consentimiento.otorgado`: el orden por `id` es
  `['consentimiento.otorgado', 'calify.consentimiento.aceptado_en_app']`, y no hay más entradas (`ConsentEndpointsTest.php:131`:
  una aceptación produce exactamente 2 filas, una del paquete y una del consumidor).
- Si ya hay un consentimiento **vigente** para el mismo (titular, finalidad), aunque sea sobre otro texto, el anterior
  queda con `revocado_en` puesto y se crea la fila nueva (`HealthConsentServiceTest.php:128-143`: después de otorgar sobre v2, la fila de v1 tiene `revocado_en` no nulo).
  [DUDA: si ese reemplazo deja también `consentimiento.revocado` u otro evento en la bitácora; ningún test lo cuenta]
- Concurrencia: si dos llamadas compiten, la segunda tiene que fallar con
  `Illuminate\Database\UniqueConstraintViolationException` (el índice único `vigente_clave`); calify la atrapa (`HealthConsent.php:120`).
  → El paquete **no** debe tragarse esa excepción ni transformarla en otra.
- Funciona dentro de una transacción abierta por el consumidor (calify llama dentro de `DB::transaction`, a su vez dentro de otra transacción del middleware `FijarTitularEnLaBase`).
- Después de un retiro, volver a otorgar sobre el mismo texto crea una fila nueva (`ConsentEndpointsTest.php:189-197`: historial de 2).
- [INFERIDO, spec §4/§9] Rechaza si la finalidad no admite consentimiento (`es_accesoria=false` o base distinta de `Consentimiento`), y si el titular es `TitularDeDatos` menor de edad y `admite_nna=false`. No hay ningún test del consumidor. [DUDA: edad límite, y qué pasa si `fechaNacimientoTitular()` es null: el consumidor dice "null NO significa adulto" (`Persona.php:235-237`), así que lo prudente es tratarlo como no acreditado]

**revocar** (fijado por `HealthConsentServiceTest.php:146-161`, `ConsentEndpointsTest.php:170-207`):
- Pone `revocado_en = now()` en el consentimiento vigente de (titular, finalidad); **no borra** la fila.
- Escribe una entrada `consentimiento.revocado`.
- Es idempotente: una segunda llamada no cambia nada ni escribe otra entrada (`count === 1`).
- Sin consentimiento vigente no hace nada y **no deja rastro** (0 filas en consentimientos y 0 en bitácora).
- Solo toca al titular indicado: el consentimiento de otra persona sobre la misma finalidad sigue vigente.
- Deja libre la unicidad (`vigente_clave` en null) para que se pueda volver a otorgar. [INFERIDO de la re-otorgación]

### Invariantes legales que el consumidor hace cumplir (Ley 21.719)
- El consentimiento queda ligado a la **versión exacta** del texto mostrado (`texto_id`) y es inmutable: el retiro solo agrega `revocado_en`.
- La IP no se guarda en claro.
- La evidencia del otorgamiento y del retiro va a la bitácora.

### Casos de aceptación
1. `otorgar($u, $f, FirmaDigital, ['texto'=>$t, 'ip'=>'k|1.2.3.4'])` → 1 fila con `medio='firma_digital'`, `otorgado_por='titular'`, `ip_hash=sha256('k|1.2.3.4')`, `revocado_en=null`, `texto_id=$t->id`; bitácora = `['consentimiento.otorgado']`.
2. Igual que 1, pero sin `'ip'` → `ip_hash = null`.
3. Con `actingAs($u)` → `user_id = $u->id`.
4. `revocar($u,$f)` dos veces → `revocado_en` no nulo y una sola entrada `consentimiento.revocado`.
5. `revocar` sin consentimiento previo → 0 filas en las dos tablas.
6. `otorgar` sobre $t1, después `otorgar` sobre $t2 → 2 filas; la de $t1 con `revocado_en` no nulo y la de $t2 con null.
7. Dos INSERT con el mismo (titular, finalidad) vigente → el segundo lanza `UniqueConstraintViolationException`.
8. `otorgar` → `revocar` → `otorgar` (mismo texto) → 2 filas, la última vigente.
9. Consentimientos de A y de B; `revocar(A)` → el de B sigue vigente.

---

## 8. `Hefesto\Shared\Privacidad\Modelos\Consentimiento` (modelo)

### Ubicaciones
calify `app/Support/Calify/HealthConsent.php:11,56-69,145,151-154`; `app/Data/Calify/ConsentRecordData.php:7,23-31`;
`app/Data/Calify/ConsentStatusData.php:9,41-44`; `app/Http/Controllers/Api/V1/AccountController.php:36,101-102`.

### Superficie
- `Consentimiento::query()` + `where('titular_type'|'titular_id'|'finalidad_id'|'texto_id', …)`.
- **Scope `vigentes()`** (`HealthConsent.php:66`): sin argumentos, devuelve Builder.
- **Relación `texto`** (BelongsTo `TextoInformativo`), usada con eager loading (`->with('texto')`) y con nullsafe (`$record->texto?->version`).
  → puede ser null (tipo `?TextoInformativo`).
- `->orderByDesc('id')->get()` → `Collection<int, Consentimiento>`.
- `otorgado_en` → Carbon **no nulo**; `revocado_en` → `?Carbon`. Calify llama a `->toIso8601String()` y espera la zona de la app (`-03:00`).
- `getKey()` (comparación de ids en el test).

### Comportamiento esperado
- `vigentes()` devuelve los consentimientos con `revocado_en IS NULL`. Según el comentario de calify (`HealthConsent.php:24-26`), "vigente" en el
  paquete es menos estricto que en calify: el paquete **no** mira si el texto sigue siendo el publicado. [INFERIDO; puede usar `vigente_clave IS NOT NULL`, que en la práctica da lo mismo]
- Después de `Bitacora::desvincular`, las filas quedan con `titular_id=null`, `user_id=null`, `ip_hash=null` y `vigente_clave=null`,
  y conservan `texto_id`, `otorgado_en` y `medio`. Esas filas no deben aparecer en `vigentes()` de nadie. [INFERIDO]

### Casos de aceptación
1. Un consentimiento vigente y otro revocado del mismo titular → `vigentes()` devuelve solo el primero.
2. `Consentimiento::with('texto')->find($id)->texto->version === 1`.
3. `otorgado_en` es una instancia de `CarbonInterface` en la zona de `app.timezone`.

---

## 9. `Hefesto\Shared\Privacidad\Contratos\RegistroDeEvidencia` (interfaz + binding)

### Ubicaciones
calify `app/Support/Calify/HealthConsent.php:9,34,110-116`; arcop `src/Http/Controllers/ExpedienteController.php:6,25,49-51`,
`src/Http/Controllers/RecepcionController.php:9,68,86-89,101,111`.

### Superficie
- **Binding del contenedor**: el paquete la deja enlazada a una implementación que escribe en `privacidad_bitacora` (el spec de calify la llama `BitacoraEnBaseDeDatos`).
  Ningún consumidor la enlaza: todos la inyectan por tipo.
- `registrar(string $evento, array $datos = [], ?Model $titular = null)`: el retorno no se usa.
  - Tercer argumento: `App\Models\User` (calify), `Model&TitularDeDatos` (arcop), `?Model` (arcop `titularDe()`, que puede ser null) o ausente (arcop `RecepcionController.php:86`).
  - `$datos`: arrays de escalares (`finalidad`, `texto_id`, `version`, `hash`, `mecanismo`, `solicitud_id`, `termino_largo`, `resultados`); también `[]`.

### Comportamiento esperado (fijado por calify `HealthConsentServiceTest.php:96-106` y arcop `RecepcionSinEnumeracionTest.php:86-95`, `CicloArcopTest.php:73,233,353`)
- Inserta **una** fila en `privacidad_bitacora` con:
  - `evento = $evento`
  - `datos = $datos` guardado como JSON y leído de vuelta **igual, con el mismo orden de claves** (`json_decode(..., true)` `toBe([...])`, comparación estricta, el int sigue siendo int)
  - `titular_type`/`titular_id` = morph del `$titular`, o null
  - `user_id = auth()->id()` (arcop: `user_id` = el funcionario autenticado)
  - `sistema = config('privacidad.sistema')` (arcop filtra por esa columna)
  - `ocurrido_en = now()`
- **No copia** la clave del titular ni su documento dentro de `datos` (arcop `RecepcionSinEnumeracionTest.php:94-95`).
- Si el que llama lanza una excepción **antes** de `registrar`, no queda entrada (arcop `CicloArcopTest.php:353`; el paquete escribe en el momento, sin diferir). [INFERIDO]
- Dentro de una transacción que se revierte, la entrada también se revierte (calify registra dentro de `DB::transaction`). [INFERIDO: la implementación usa la conexión por defecto y no una conexión aparte]

### Casos de aceptación
1. `registrar('x.y', ['a'=>1,'b'=>'z'], $user)` con `actingAs($func)` → fila con `evento='x.y'`, `datos=={"a":1,"b":"z"}`, `titular_type=$user->getMorphClass()`, `titular_id=(string)$user->id`, `user_id=$func->id`, `sistema=config('privacidad.sistema')`.
2. `registrar('x', [])` sin titular → `titular_type`/`titular_id` null.
3. `app(RegistroDeEvidencia::class)` resuelve sin que el adoptante haya enlazado nada.
4. `EntradaBitacora::where('datos->a', 1)->count() === 1`.

---

## 10. `Hefesto\Shared\Privacidad\Modelos\EntradaBitacora` (modelo)

### Ubicaciones
arcop `src/Bitacora/LineaDeTiempo.php:5,42-57,68-75`; tests arcop `CicloArcopTest.php:9,73,233,287,353`,
`RecepcionSinEnumeracionTest.php:6,61,86-95`, `IndiceLineaDeTiempoTest.php:65`; ui `tests/PanelArcopTest.php:10,173,249`.

### Superficie
- `EntradaBitacora::query()` / `::where(...)` / `->count()` / `->sole()` / `->get()`.
- Atributos: `evento` (string), `datos` (cast a array: `json_encode($entrada->datos)` y `datos->solicitud_id`),
  `titular_id` (string), `user_id`, `ocurrido_en` (comparable, arcop ordena por `ocurrido_en` y después por `id`), `id`, `sistema`.
- Eventos que los consumidores esperan encontrar y que **emite el paquete** (no el consumidor):
  - de esta área: `consentimiento.otorgado`, `consentimiento.revocado`, `bitacora.desvinculada`
  - del área ARCOP (solo para coordinar): `solicitud.registrada`, `solicitud.<EstadoDeSolicitud::Acogida->value>`, `supresion.aplicada`.

### Comportamiento esperado
- Modelo de solo lectura para los consumidores: ninguno lo crea ni lo actualiza. [INFERIDO: el paquete puede prohibir `save()` sobre una fila existente; hoy no hay consumidor que lo ejercite]

### Casos de aceptación
1. Después de `registrar('e', ['solicitud_id'=>5])` → `EntradaBitacora::where('datos->solicitud_id', 5)->sole()->evento === 'e'`.
2. `titular_id` de un titular con clave entera 7 → `'7'` (string); `toEqual(7)` pasa.

---

## 11. `Hefesto\Shared\Privacidad\Bitacora` (servicio)

### Ubicaciones
calify `app/Http/Controllers/Api/V1/AccountController.php:35,136,171`. Mencionado en arcop `tests/RecepcionSinEnumeracionTest.php:88`
("`Bitacora::desvincular()` sabe soltar [el morph] al anonimizar") y en ui `SolicitudResource.php:250` (`Bitacora::resolverDisco()`, área ARCOP/supresión).

### Superficie
- Se resuelve del contenedor (inyección en un método de controlador).
- `desvincular(Model $titular): void`. El titular es `App\Models\User`, que **no** implementa `TitularDeDatos`. Se llama dentro de `DB::transaction` y **antes** de `$user->delete()`.

### Comportamiento esperado (fijado por `ConsentAccountRightsTest.php:64-110`)
- En `privacidad_consentimientos`, en las filas del titular: `titular_id → null`, `user_id → null`, `ip_hash → null`, `vigente_clave → null`.
  Conserva `texto_id`, `otorgado_en` (y `medio`, `finalidad_id`, según el spec de calify).
- En `privacidad_bitacora`, en las filas del titular: `titular_id → null` y `user_id → null`. `datos` y `evento` no cambian (inmutables).
- No toca las filas de otros titulares: los de Beto conservan `ip_hash`, `user_id` y `vigente_clave`, y su consentimiento sigue activo.
- Si había algo que desvincular, escribe **una** entrada `bitacora.desvinculada` con `titular_id` y `user_id` en null
  (en el test, el usuario ya cerró sesión). [INFERIDO: `datos` no debe identificar a la persona]
- Si el titular no tenía ninguna fila en esas tablas, **no escribe nada** (`count('bitacora.desvinculada') === 0`).
- [DUDA] Alcance de `user_id`: el test exige que no quede **ninguna** fila con `user_id = ana` en las dos tablas. En el
  test, esas filas coinciden con las que tienen a Ana como titular. No se sabe si `desvincular` también limpia filas
  donde Ana aparece como *actor* (`user_id`) de un titular distinto, ni si `user_id` se compara con `getKey()` solo
  cuando el titular es del modelo de `auth`. Hay que decidirlo; lo mínimo que exige el test es: filas del titular → `user_id` null.
- [DUDA] Si `titular_type` también pasa a null; el test solo mira `titular_id`.

### Invariantes legales
- Supresión con trazabilidad: queda el hecho (hubo un consentimiento, cuándo y sobre qué texto) sin ningún dato de la persona.

### Casos de aceptación
1. A y B con consentimiento y sus entradas; `desvincular(A)` → 0 filas con `titular_id=A` o `user_id=A` en las dos tablas; la fila huérfana tiene `ip_hash=null`, `vigente_clave=null`, `texto_id` y `otorgado_en` intactos; B sin cambios.
2. Igual que 1 → exactamente una entrada `bitacora.desvinculada`, con `titular_id` y `user_id` null.
3. `desvincular(C)` sin filas → 0 entradas `bitacora.desvinculada`.
4. Después de 1, B puede seguir revocando y otorgando con normalidad (no hay un índice único roto).

---

## 12. `Hefesto\Shared\Privacidad\Contratos\TitularDeDatos` (interfaz que implementan los consumidores)

### Ubicaciones (implementaciones)
- calify / scaffold / cotizador / cas: `app/Models/Persona.php:35` (`class Persona extends Model implements TitularDeDatos`).
- arcop `tests/Fixtures/VecinoDePrueba.php:12`; ui `tests/Fixtures/Vecino.php:20`.
- Usos como tipo: arcop `AccionesController.php:59,180`, `RecepcionController.php:204`; ui `SolicitudResource.php:300,563,643,934,973`; tests `ArcopListoTest.php:53`, `PersonaTitularDeDatosTest.php:38`.

### Métodos exactos tal como los implementan los consumidores
```php
public function titularNombre(): string;
public function titularDocumento(): string;
/** @return array<string, mixed> */
public function exportarDatosPersonales(): array;
public function purgarDatosSensibles(): void;
public function anonimizar(): void;
/** @return list<string> */   // en VecinoDePrueba: array<int, string>
public function camposRectificables(): array;
public function fechaNacimientoTitular(): ?\DateTimeInterface;
```
Son siete métodos, todos públicos y de instancia. **Ni uno más:** un método extra en la interfaz rompe a todos los adoptantes.
Lo implementan siempre modelos Eloquent (el paquete recibe `Model&TitularDeDatos`).

### Comportamiento que el contrato da por hecho (lo cumplen los consumidores y el paquete se apoya en ello)
- `fechaNacimientoTitular() === null` significa "edad no acreditada", **no** adulto. Lo dice explícitamente `Persona.php:233-238` y lo fija
  `PersonaTitularDeDatosTest.php:157-167`. → la regla NNA del paquete tiene que tratar null como no acreditado.
- `camposRectificables()` limita lo que la rectificación puede tocar (los paneles lo leen: arcop `AccionesController.php:59`, ui `:934`).
- `purgarDatosSensibles()` borra de verdad y conserva la fila; `anonimizar()` deja datos estadísticos.

### Casos de aceptación (para el paquete)
1. Una clase anónima `extends Model implements TitularDeDatos` con esos 7 métodos se carga sin error.
2. Un titular con `fechaNacimientoTitular()=null` no se clasifica como adulto en ninguna regla NNA. [INFERIDO]

---

## 13. `Hefesto\Shared\Privacidad\Contratos\BuscaTitulares` (interfaz + binding)

### Ubicaciones
- Implementaciones: calify / scaffold / cotizador / cas `app/Privacidad/BuscadorDePersonas.php:25`; arcop `tests/Fixtures/BuscadorDeVecinos.php:10`;
  ui `tests/Fixtures/BuscadorDeVecinos.php:14` (a través del alias deprecado `Hefesto\Ui\…\Contratos\BuscaTitulares`, que extiende a este).
- Bindings del adoptante: `calify:app/Providers/AppServiceProvider.php:82`, `hefesto-scaffold:…:63`, `cas-graneros:…:64`, `hefesto-cotizador:…:72`
  → `$this->app->bind(BuscaTitulares::class, BuscadorDePersonas::class)`.
- Llamadas: arcop `RecepcionController.php:76,208`, `ArcopPanelServiceProvider.php:29-30`; ui `PanelArcopPlugin.php:44,103,160`,
  `SolicitudResource.php:172,177,288`, `CreateSolicitud.php:54`.

### Métodos exactos (consumidor)
```php
/** @return array<int|string, string> */
public function buscar(string $termino): array;          // clave => etiqueta visible
public function encontrar(int|string $clave): (Model&TitularDeDatos)|null;
// solo en ^0.2 (hefesto-laravel-ui@main):
public function comoSeBusca(): string;                   // texto de ayuda no vacío
```
- ui `tests/SolicitudResourceTest.php:16-18`: `method_exists(Hefesto\Shared\Privacidad\Contratos\BuscaTitulares::class, 'comoSeBusca')` tiene que ser `true` (solo en la línea 0.2).
- arcop recorta `buscar()` con `array_slice(..., preserve_keys: true)`. → las claves son la referencia del titular y se conservan.

### Binding
- El paquete **no** debe registrar un binding por defecto de `BuscaTitulares`: arcop comprueba `! $this->app->bound(BuscaTitulares::class)`
  para mostrar su mensaje de "adoptante incompleto" (`ArcopPanelServiceProvider.php:29-30`). Si el paquete lo enlazara, ese aviso nunca saldría. [INFERIDO]

### Casos de aceptación
1. Una clase con `buscar` y `encontrar` (las firmas de arriba) implementa la interfaz en la línea 0.1.
2. Línea 0.2: `method_exists(BuscaTitulares::class, 'comoSeBusca') === true`.
3. App sin binding del adoptante → `app()->bound(BuscaTitulares::class) === false` después de cargar `HefestoSharedServiceProvider`.

---

## 14. Comandos, eventos y otros bindings

- **Comandos artisan del paquete en esta área:** ningún consumidor invoca uno. El único comando relacionado es de calify
  (`calify:publicar-consentimiento`, `PublishHealthConsentText.php:27`) y usa `Textos::publicar`.
- **Eventos de Laravel (dispatch/listen):** ningún consumidor escucha eventos del paquete en esta área. Los "eventos" son filas de bitácora (§10).
- **Bindings que los consumidores dan por hechos:** `RegistroDeEvidencia` (enlazado por el paquete), y `Textos`, `Consentimientos` y `Bitacora`
  resolubles por autowiring. `BuscaTitulares` lo enlaza el adoptante (el paquete no).
- **Publicación de migraciones:** arcop publica las suyas con el tag `arcop-panel-migrations`; nadie publica las del paquete (se cargan solas).

---

## 15. Dudas abiertas (resumen)

1. Versiones 0.1 y 0.2 de `BuscaTitulares` (`comoSeBusca`): los adoptantes del scaffold no lo implementan.
2. Inmutabilidad de `privacidad_bitacora` en SQLite: el test de arcop hace UPDATE de una columna ajena, ALTER y dropColumn, y espera que funcionen.
3. Alcance exacto de `desvincular` sobre `user_id` (¿solo filas del titular o también donde actuó como usuario?) y sobre `titular_type`.
4. Si el reemplazo implícito en `otorgar` (consentimiento vigente sobre otro texto) deja una entrada `consentimiento.revocado`.
5. Si `Textos::publicar` rechaza contenido vacío o repetido, y si los textos se filtran por `sistema`.
6. Las invariantes concretas de `Finalidad::validarInvariantes()` y cuándo corren (¿`saving`?).
7. El valor de `BaseLicitud::FuncionLegal` y los nombres de los otros casos de `MedioDeConsentimiento`.
8. La regla NNA en `otorgar` (edad límite y qué hacer si la fecha es null) y si `otorgar` exige `es_accesoria`. Ningún test lo fija.
9. `user_id` de `otorgar`/`registrar` sin sesión (se asume null) y si existe la opción `otorgado_por`.
10. Firma de `Consentimientos::vigente(...)`, que el spec de calify menciona pero ningún consumidor llama.
