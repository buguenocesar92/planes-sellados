# Triaje de la revisión de Codex al PR #141 (hefesto-scaffold, `scaffold import`)

Código comprobado en `/home/cesar/ai-worktrees/hefesto-import-r2`, HEAD `884a65ec`. Fecha: 2026-12-04.

## Cobertura de la revisión

- 8 de 12 informes tienen contenido: `import-cli-e2e`, `import-e2e-modulo`, `import-emisores-datos`, `import-emisores-ui`,
  `import-fix-tests-emisores` (APROBADO, sin hallazgos), `import-ir-contrato`, `import-parsers-py`, `import-semantica-py`.
- **4 informes NO son revisión**: `import-cierre`, `import-endurecimiento`, `import-modulo-tsp`, `import-openapi`
  terminaron con `You've hit your usage limit` de Codex (reintento posible desde las 10:48). No tienen veredicto: esos
  carriles quedan **sin revisar por otra casa**. Hay que relanzarlos antes de dar el PR por revisado.
- `entidad User`, `md5/sha1 heredado` y `test de migraciones sin FK/RLS` vienen de la decisión del coordinador; solo el
  último aparece en los informes (F10). Los dos primeros no están en ninguno de los 12 informes.

## Resumen

18 hallazgos únicos (21 apariciones; F03, F06 y F09 salen en dos informes cada uno). Ninguno alto.
Los 18 son REAL en HEAD. Una sola duda de severidad (F12, falla cerrado).
(a) ya cubiertos: 9 · (b) nuevos antes del merge: 4 · (c) bajos: 5.

## Tabla de hallazgos

Severidad "(asig.)" = la asigné yo; el resto, la que da el informe.

| # | Carril (informe) | Sev. | Resumen | Archivo:línea (HEAD) | Comprobación en código | Clase |
|---|---|---|---|---|---|---|
| F01 | cli-e2e | media | `--llm` envía a Anthropic valores de enum (`enum_values`, `enums`), pese a que el aviso promete «SOLO nombres y tipos» | `data-py/.../importer/overlay.py:116-146`; aviso en `generador/Consola/ComandoImport.php:31,56` | REAL. `llm_view` copia `c["enum_values"]` y `resumen["enums"]`; el docstring dice «enums», el aviso al usuario dice lo contrario. Un enum puede llevar categorías sensibles (salud). | (b) |
| F02 | cli-e2e | media | `module add` no es transaccional: copia archivos y luego parchea/registra; un fallo posterior deja instalación parcial. `ParchearPorAncla::aplicar` ignora el retorno de `file_put_contents` | `generador/Consola/ComandoModule.php:294-318`; `generador/Operaciones/ParchearPorAncla.php:44` | REAL. Paso 6 escribe todo en bucle sin rollback; los `file_put_contents` de `:308` y `ParchearPorAncla:44` no comprueban `=== false`. Solo `verificar()` detecta tarde, tras haber escrito. | (b) |
| F03 | cli-e2e, ir-contrato | media | `module verify` valida `arcop` solo como objeto superficial y `manifest.json` queda fuera de la comparación determinista: se falsea el ARCOP sin tocar hashes | `generador/Importador/VerificadorDeModulo.php:162-164`; `Compilador.php:181-203` | REAL. `:162` solo comprueba `is_array` y que no sea lista; nada valida enums/campos ni compara con el derivado del IR. | (a) `i141-fix-arcop` (T1 esquema estricto, T2 idéntico al derivado) |
| F04 | e2e-modulo | media | Aislamiento multitenant fail-open: sin usuario autenticado y con `tenant_id` explícito, `alCrear` retorna sin lanzar y la fila se inserta en cualquier tenant | `generador/Importador/Emisor/AlcanceDeTenantEmitter.php:66-71` (emitido en `AlcanceDeTenant.php:49-54` del fixture veterinaria) | REAL. Rama `$tenant === null`: lanza solo si `$vacio`; si no, `return`. Sin RLS en MariaDB, nada más lo frena. Matiz: seeders/colas legítimos hoy dependen de esto; el fix debe darles una vía explícita (`sinTenant()`/contexto de sistema). | (b) |
| F05 | e2e-modulo | media | Defaults de esquema pueden transportar secretos: `api_key varchar DEFAULT 'prod-secret'` pasa `SAFE_DEFAULT` y se escribe en la migración | `data-py/.../synthesizer.py:23,405-414`; `MigracionPortableEmitter.php:168-169` | REAL. `SAFE_DEFAULT = ^[A-Za-z0-9 _.,:-]{0,64}$` acepta `prod-secret`. | (a) `i141-fix-credenciales` T2 (credencial: sin `default`). Cubre nombres reconocidos; un secreto en un campo no reconocido sigue pasando (aceptable, se declara). |
| F06 | e2e-modulo, emisores-datos | media | PII cifrada se serializa descifrada: `$hidden` solo lleva `<campo>_hash`; `toArray()`/JSON de `Paciente`/`AtencionClinica` exponen RUT, teléfono, diagnóstico | `ModeloEloquentEmitter.php:157-160` | REAL. `:158-160` solo mapea `conHash`. `i141-fix-credenciales` T4 mete en `$hidden` solo las credenciales, no los PII cifrados. | (a) `i141-fix-emisores-datos` (en redacción: debe incluir los PII cifrados/health/financial y el test `toArray()`/JSON) |
| F07 | e2e-modulo | baja | Carrera TOCTOU de symlink en el escáner: se valida `resolve()` y luego se abre `entry.path` | `data-py/.../importer/scanner.py:77-88,114-119` | REAL (teórico). Requiere un proceso concurrente con escritura sobre el origen local. | (c) |
| F08 | emisores-datos | media | FK simple `paciente_id -> id` entre entidades aisladas: un usuario del tenant B referencia un UUID de tenant A | `MigracionPortableEmitter.php:96-112`; `ModeloEloquentEmitter.php:157` | REAL. `claveForanea()` emite `constrained(destino)` sin `tenant_id`; ningún hook valida el tenant del destino. | (a) `i141-fix-emisores-datos` (FK compuesta `(tenant_id,id)` + validación de destino) |
| F09 | emisores-datos, emisores-ui | media | Entidad con palabra reservada PHP (`Class`, `Trait`, `Match`) pasa el IR y genera PHP inválido | `Datos/Guardia.php:25-27`; `Emisor/Nombres.php:13-17`; `ModeloEloquentEmitter.php:196` | REAL. Regex `^[A-Z][A-Za-z0-9]{0,63}$` sin lista de reservadas. | (a) `i141-fix-medios` T3 |
| F10 | emisores-datos | baja | El test «migraciones corren y se revierten» solo mira `hasTable`; no prueba columnas, FK, índices ni RLS | `tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php:78-90` | REAL. Solo `Schema::hasTable`. | (c) (decisión previa) |
| F11 | emisores-ui | media | Campo o entidad con palabra reservada de Python (`class`, `from`) genera `models.py` inválido | `FastApiModuleEmitter.php:58` (y `:45-48`) | REAL. Solo valida identificador genérico (reproducido por el plan de medios el 4-dic). | (a) `i141-fix-medios` T3 |
| F12 | emisores-ui | media (informe); yo la bajaría a baja-media | El callback `step-up-mfa` solo se acepta con `=== true`; un gate Laravel que devuelve `Response::allow()` se rechaza siempre | `FilamentResourceEmitter.php:41-44` | REAL, pero **falla cerrado**: es un defecto funcional (nadie con step-up legítimo vía `Response` puede transicionar), no una brecha. El fix debe normalizar con `Response::allowed()` sin abrir un fail-open. | (b) por la regla «medio antes del merge»; zona sensible (auth/MFA) |
| F13 | emisores-ui | baja | El test de transición con step-up completado solo comprueba «el motivo no es el de MFA», no `toBeNull()` ni el estado persistido | `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php:140-145` | REAL. `->not->toBe(...)` pasa aunque falle por policy o por la máquina de estados. | (c) (conviene hacerlo junto con F12) |
| F14 | emisores-ui | baja | El test emitido de «sin PII en texto plano» omite `uuid`, `boolean`, `json` | `TestModuloEmitter.php:15,345` | REAL. `TIPOS_SIN_TEST_DE_PII = ['uuid','boolean','json']`. | (c) |
| F15 | ir-contrato | baja | `source.file` acepta rutas absolutas o con `..` | `schemas/ir/modulo-ir-v1.schema.json:240` | REAL. Solo `minLength: 1`. | (c) (decisión previa: es metadato; el plan arcop lo deja fuera) |
| F16 | parsers-py | media | El tokenizador procesa todo el `.sql` antes de descartar `INSERT/UPDATE/...`: un INSERT con comilla sin cerrar aborta el archivo y se pierde el DDL válido siguiente | `data-py/.../parsers/sql_ddl.py:324` | REAL. `tokenize(texto)` sobre el texto completo; `TokenError` → `ParseFailure`; `_blank_copy_data` solo neutraliza `COPY`. | (a) `i141-fix-medios` T2 |
| F17 | semantica-py | media | El validador de fórmulas solo balancea paréntesis: acepta `peso_kg +`, `+ peso_kg`, `round(peso_kg,1,2)`; el compilador PHP falla después | `ir_validation.py:142-171`; `overlay.py:230-239` | REAL. `expression_problem` no revisa gramática ni aridad. | (a) `i141-fix-medios` T1 |
| F18 | semantica-py | media | Credenciales (`password`, `token`, `api_key`, `secret`) quedan como `public` y salen en `models.py`/`schema_polars.py` | `security_tagger.py:56-110,141-150,186-213`; `FastApiModuleEmitter.php:255-260` | REAL (el propio plan de credenciales lo reproduce). | (a) `i141-fix-credenciales` |

Resumen por clase: (a) F03 F05 F06 F08 F09 F11 F16 F17 F18 · (b) F01 F02 F04 F12 · (c) F07 F10 F13 F14 F15.

Notas de dependencia sobre los (a):
- F06 y F08 solo quedan realmente cubiertos si `i141-fix-emisores-datos` (aún no existe) los incluye con test.
  Exigirle: `$hidden` para PII cifrada/health/financial con test `toArray()`/`json_encode`, FK compuesta
  `(tenant_id, <fk>) -> (tenant_id, id)` (requiere `unique(tenant_id,id)` en el padre) y validación del tenant destino.
- F05 queda cubierto solo para campos que el etiquetador reconoce como credencial.

## Propuestas de plan para los (b)

Todas parten de la rama del PR tras integrar los planes existentes. Las fixtures doradas (`tests/Generador/fixtures/modulos/veterinaria`)
se regeneran con cualquier cambio de emisor: **ejecutar los planes en serie, no en paralelo**, y regenerar al final de cada uno.

### N1 — `i141-fix-tenant-fail-open` (**ZONA SENSIBLE: multi-tenant**). Cubre F04
- Archivos: `generador/Importador/Emisor/AlcanceDeTenantEmitter.php`, fixture `.../veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php`,
  `tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php` (bloque de tenant `:118-136`).
- Cambio: con `$tenant === null` lanzar siempre `AuthorizationException`; contexto explícito de sistema para seeders y colas
  (p. ej. `AlcanceDeTenant::sinTenant(fn)`), documentado. Tests: sin usuario + `tenant_id` explícito falla; seeder con contexto pasa.
- Colisión: `EmisoresDeDatosTest.php` y la fixture los toca también `i141-fix-emisores-datos`. Recomiendo **agregarlo como Tarea
  extra de `i141-fix-emisores-datos`** (misma zona sensible, mismo test) en vez de plan separado; si se separa, va después.

### N2 — `i141-fix-llm-privacidad` (**ZONA SENSIBLE: datos personales hacia servicio externo, Ley 21.719**). Cubre F01
- Archivos: `data-py/src/hefesto_data/importer/overlay.py` (`llm_view`), su test (`data-py/tests/importer/test_importer_overlay.py`,
  hoy fija que los enums se envían), `generador/Consola/ComandoImport.php` (aviso).
- Cambio: allowlist estricta de nombres y tipos (sin `enum_values` ni `enums`); o, si el enum es necesario para la calidad del
  overlay, decidirlo explícitamente y corregir el aviso. Recomiendo quitar los valores. Test: un enum con valor sensible no sale en el
  payload.
- Sin colisión con los planes existentes (ninguno toca `overlay.py:116-146`; `i141-fix-medios` T1 toca `overlay.py:230-239`, otra
  región del mismo archivo: ejecutar tras medios o rebasar).

### N3 — `i141-fix-module-add-atomico` (no sensible; integridad). Cubre F02
- Archivos: `generador/Consola/ComandoModule.php` (`:294-318`), `generador/Operaciones/ParchearPorAncla.php` (`:44`),
  `tests/Generador/.../ModuleAddTest.php` (`:127-167`).
- Cambio: comprobar `file_put_contents === false` en todas las escrituras (incluida `providers.php:308`); registrar lo escrito y
  revertir (borrar copias nuevas, restaurar contenido original de los parchados) ante cualquier excepción antes de `Meta::agregarModulo`.
  Tests: fallo en el parche de `bootstrap/app.php` (archivo no escribible) deja el proyecto idéntico al inicial.
- Sin colisión con los demás planes.

### N4 — `i141-fix-stepup-mfa` (**ZONA SENSIBLE: autenticación/MFA**). Cubre F12 (+ F13 como cierre de test)
- Archivos: `generador/Importador/Emisor/FilamentResourceEmitter.php` (`:41-44`), fixture de `PacienteResource` regenerada,
  `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php` (`:140-145`).
- Cambio: normalizar el resultado del gate (`bool` o `Illuminate\Auth\Access\Response::allowed()`); cualquier otro valor = denegado.
  Tests: `true`, `Response::allow()`, `false`, `Response::deny()`, `null` y objeto raro; en el caso feliz, `toBeNull()` y estado persistido.
- Colisión: `FilamentResourceEmitter.php` lo toca `i141-fix-credenciales` T3 → **ejecutar después de credenciales**.

### Orden sugerido
1. `i141-fix-arcop`, `i141-fix-medios` (independientes de emisores de datos; medios toca `overlay.py` y `sql_ddl.py`).
2. `i141-fix-credenciales` (toca `ModeloEloquentEmitter`, `FilamentResourceEmitter`, tagger, fixtures).
3. `i141-fix-emisores-datos` (+ N1 como tarea; toca `ModeloEloquentEmitter`, `MigracionPortableEmitter`).
4. N4 (tras credenciales), N2 (tras medios), N3 (libre).
5. Relanzar los 4 carriles sin revisión (cierre, endurecimiento, modulo-tsp, openapi) cuando Codex tenga cuota.

## (c) Bajos para carril posterior

F07 (symlink TOCTOU: abrir con `O_NOFOLLOW`/fd o rechazar symlinks), F10 (test de migraciones con columnas/FK/RLS),
F13 (si no entra en N4), F14 (cubrir `uuid`/`boolean`/`json` o acotar la afirmación), F15 (patrón de ruta relativa en `source.file`),
más lo decidido antes: entidad `User` vs `App\Models\User`, md5/sha1 heredado.

## Adenda 4-dic tarde: los 4 carriles relanzados

- import-cierre: APROBADO. import-modulo-tsp: APROBADO.
- import-endurecimiento: CAMBIOS.
  - E1 (media): amplificación de enums en `synthesize()`/API (`synthesizer.py:425`, `:145`, `:370`).
  - E2 (baja): `validate_resumen()` acepta NaN/Infinity (`summary.py:138`).
- import-openapi: CAMBIOS.
  - O1 (media): `nullable`/`x-nullable` junto a `$ref` se ignora (`openapi.py:229`).
  - O2 (media): sufijo `.YAML` no se normaliza (`scanner.py:101`).
  - O3 (media, PII): defaults con datos personales en claro en el IR (`synthesizer.py:391`).
  - O4 (baja): el test de límite de archivos no prueba lo que dice (`test_importer_scanner_openapi.py:147`).
- Nuevo plan N5 `i141-fix-importer-py` (sensible: PII y DoS): E1, O1, O2, O3. Bajos E2 y O4 al carril de bajos.
