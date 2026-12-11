# Plan `i141-fix-importer-py-r5`: reanudación de la r4 (que nunca se selló) — cuatro hallazgos del importador Python (data-py) de la revisión de Codex sobre el PR #141, más las objeciones de las críticas r2 y r3

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-i141-importer-py`, rama `fix/i141-importer-py` sobre `origin/develop` `0b4644e4` (PR a develop).
Nota histórica: el plan se escribió contra la rama vieja de #141 y se re-ancló a develop el 6-dic.
**Zona sensible** (hallazgo de PII y de credenciales en `modulo.ir.json`, DoS de la API autenticada). Constructor:
subagente Claude Sonnet (`implementador-tdd`), **nunca MiniMax ni Codex**; solo edita las rutas permitidas de cada
tarea; el constructor corre los `verificar.sh` literales en el orden del plan y commitea según «Reglas para el
constructor». Revisión: `ARQUITECTO_CADENA=claude`; nunca Codex ni Copilot. Este plan no se versiona.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`). Todos los comandos corren desde la raíz del worktree.

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
```

Informes de origen: `~/Dev/reports/personal/hefesto-141-revision-otra-casa/import-endurecimiento.md` (ítem 1, E1) e
`import-openapi.md` (ítems 1 a 3: O1, O2, O3). Críticas de otra casa: `i141-fix-importer-py-r2/critica-otra-casa.md`
(incorporada en la r3) e `i141-fix-importer-py-r3/critica-otra-casa.md` (incorporada en esta r4).

**Convención de citas.** Salvo que diga otra cosa, toda cita `archivo:línea` es del commit `a1d8e040` (HEAD de la rama,
con la Tarea 1 ya aplicada). Las que dicen «(histórico, `0b4644e4`)» describen el código anterior a la Tarea 1 y solo se
conservan para explicar el hallazgo E1; su equivalente en `a1d8e040` va al lado. Los archivos que la Tarea 1 no toca
(`parsers/openapi.py`, `scanner.py`, `security_tagger.py`, `api.py`, `overlay.py`, PHP y esquemas) tienen las mismas
líneas en los dos commits.

## Reanudación r5 (arquitecto Opus, carril c13, 10-dic)

Medido hoy en el worktree (`git -C ~/ai-worktrees/hefesto-i141-importer-py …`):
- `git rev-parse HEAD HEAD~1` → `a1d8e040bbed…` y `0b4644e4bcb7…`: la rama sigue exactamente donde la dejó la r1
  (Tarea 1 commiteada, ninguna otra). `git merge-base --is-ancestor 0b4644e4 HEAD` → 0.
- `git status --porcelain --untracked-files=no` → vacío. Sin rastrear: `data-py/tests/importer/test_importer_defaults_pii.py`
  (148 líneas) y `data-py/tests/importer/test_importer_openapi_endurecimiento.py` (129 líneas). **Decisión:** son restos
  del constructor de la r1 (la r4 ya lo decía: el de `defaults_pii` es el de la r1, distinto del de este plan). No son de
  confianza y NO se borran a mano: el constructor los **sobrescribe** con el contenido exacto de las Tareas 2 y 3 antes
  de sus rojos (punto 3 de «Reanudación r4», que sigue vigente). Así quedan incorporados con el contenido sellado.
- `origin/develop` avanzó 6 commits desde `0b4644e4`; `git diff --stat HEAD...origin/develop -- data-py` → vacío:
  develop no tocó `data-py`, así que todas las citas `archivo:línea` contra `a1d8e040` siguen válidas y el plan no se
  re-ancla (la verificación final sigue midiendo contra `0b4644e4`). El PR a develop se abre igual; si GitHub lo marca
  BEHIND, el arquitecto actualiza la rama con un merge de develop después de la revisión (nunca rebase).
- No hay PR ni rama remota `fix/i141-importer-py` (`gh pr list --head fix/i141-importer-py --state all` → `[]`;
  `git ls-remote origin fix/i141-importer-py` → vacío).
- La r4 **nunca se selló** en el estado de este worktree (solo hay estado de r1, r2 y r3; la r4 se midió en una copia
  aparte). Por eso no hay `revision-*.md` ni objeciones de revisión que resolver: las únicas objeciones vigentes son las
  de las críticas r2 y r3, ya incorporadas (ver «Crítica para sellar»).
- Qué cambia respecto de la r4: solo el slug (`i141-fix-importer-py-r5` en todos los `verificar.sh`, en `sesion tomar`
  y en el final remoto) y esta sección. El contenido técnico de las cinco tareas es el de la r4. Donde el texto dice
  «la r4» o «esta r4» en una sección histórica, se refiere a la ronda en que se escribió esa parte; toda instrucción
  ejecutable usa el slug `i141-fix-importer-py-r5` y su `verificacion.txt`.
- Crítica Opus sobre la r5 (`critica-plan.md`, 10-dic, `CRITICA: OBJECIONES`), las tres incorporadas:
  1. FK y primaria con nombre de credencial: B3 de la Tarea 3 excluye `primary` y las `belongsTo` cuyo `foreign_key` es
     el campo; test de caracterización nuevo en `test_importer_defaults_pii.py` (pasa hoy; el rojo sigue en 19).
  2. Suite PHP solo en el final: el comando Pest del final es también verde de las Tareas 3 y 5.
  3. Textos «de la r4» que el constructor leería como instrucción: corregidos al slug r5.
- Segunda crítica Opus sobre la r5 (10-dic, `CRITICA: OBJECIONES`), las tres incorporadas:
  1. Credencial por nombre solo en `TEXT_TYPES` (B3 de la Tarea 3) y test de caracterización de campos no texto.
  2. B6 de la Tarea 5 no asigna `CREDENTIAL` a una primaria, FK ni clave de tenant (`not column["primary"] and not internal`).
  3. Si falla un verde Pest de las Tareas 3 o 5: `bloqueo.md` y PARA, sin tocar la política ni los tests.
- Tercera crítica Opus sobre la r5 (10-dic, `CRITICA: OBJECIONES`), las dos incorporadas:
  1. El test de FK/primaria usa tipo `string` (si no, `TEXT_TYPES` lo dejaba vacuo).
  2. Test nuevo en A1 de la Tarea 5 para la guarda de B6 (primaria y FK con `raw_type: "password"`).
- Cuarta crítica Opus sobre la r5 (10-dic, `CRITICA: OBJECIONES`), las cinco incorporadas:
  1. Línea base Pest como último verde de la Tarea 1 (con HEAD en `a1d8e040`); si falla, `bloqueo.md` y PARA antes de la Tarea 2.
  2. «Fuera de alcance»: los defaults personales o de credencial por nombre siguen en el resumen de `scan()`; riesgo aceptado y por qué.
  3. Cabecera de roles alineada con esta sección (constructor Sonnet que commitea; revisión `ARQUITECTO_CADENA=claude`).
  4. «Fuera de alcance»: FK con nombre de credencial cuya relación descarta `_belongs_to` se cifra por nombre; se acepta.
  5. B6 con guarda `kind != "enum"` (un `enum` no se cifra con `values` en claro) y criterio de aceptación; colisión por POST /extract-ir documentada.
- Crítica y revisión: solo Claude (crítica Opus vía `sellar`, `ARQ_CRITICOS=opus`; revisión con
  `ARQUITECTO_CADENA=claude`). Constructor: subagente Claude Sonnet (`implementador-tdd`), nunca MiniMax.

## Reglas para el constructor

- TDD: por cada tarea, primero el test exacto del plan, luego `bash "$S/verificar.sh" i141-fix-importer-py-r5 <N> --rojo '<comando literal>'`
  (debe registrar `exit` distinto de 0), luego el código mínimo, luego el mismo comando sin `--rojo` (exit=0). Cada
  tarea registra su verde con su número N (no como `final`): la compuerta exige `tarea=N` por cada `## Tarea N`.
  La Tarea 1 ya está commiteada: solo se registran sus verdes con N=1.
- Un commit por tarea con `git -c core.fsmonitor=false commit -m "<mensaje literal del plan>" --only -- <rutas>`.
- Todo `bash "$S/verificar.sh" …` se lanza con la herramienta Bash con `timeout: 600000`. Los que llevan
  `vendor/bin/pest` o `pytest -q tests/importer`/`pytest -q` completo se lanzan con `run_in_background: true` y se
  espera su notificación de fin. Nunca se interrumpe un `verificar.sh` en curso (la r1 murió por un
  `### VERIFICAR inicio` sin `fin`). Si un `verificar.sh` sale con 65 (bloque abierto, `verificar.sh:148-154`),
  `bloqueo.md` con la salida y PARA.
- Prohibido: `--no-verify`, `*_OMITIR`, `SKIP_PREPUSH`, Docker, `gh`, push, subir `CARGA_MAX*`, `git reset`, `git stash`,
  editar `verificacion.txt` a mano, atribución a IA en commits.
- Si un test del plan es contradictorio o un bloque «antes» no aparece literal, escribir `bloqueo.md` con la evidencia,
  PARAR y reportar. No ajustar tests para que pasen.

## Secuencia y dependencias (arquitecto, 6-dic; actualizado el 9-dic para la r4)

Este plan va directo sobre develop `0b4644e4`, sin predecesores de la serie.
- Todo el trabajo es Python (`data-py`).
- Ni el esquema del IR (`schemas/ir/modulo-ir-v1.schema.json:166-168`, `modulo-ir.tsp`) ni PHP
  (`Esquema::CLASIFICACIONES`, `generador/Importador/Emisor/Datos/Esquema.php:23`; `ValidadorIr`, que lee el mismo
  esquema, `generador/Importador/Ir/ValidadorIr.php:69-72`) tienen una clase `credential`: las Tareas 3 y 5 usan la más
  cercana que existe (`internal` cifrado, ver Diagnóstico O3b).
- La Tarea 5 depende de la Tarea 3 (usa `CREDENTIAL` de `security_tagger.py` y el filtro de defaults de `tag_ir`) y
  edita `parsers/openapi.py` y `synthesizer.py` después de las Tareas 2 y 4: va última.
- Comprobado el 9-dic en una copia aparte de `a1d8e040` (`git archive` en el scratchpad, `git init` propio, `.venv` del
  worktree con `PYTHONPATH` al `src` de la copia): con las Tareas 2, 3 y 4 aplicadas desde este plan, los rojos y los
  verdes focales de esas tareas dan lo que dice cada una; los bloques «antes» de la Tarea 5 aparecen una vez cada uno
  sobre ese estado. Lo que NO se pudo medir de la Tarea 5 está dicho en su sección.
- Si un bloque «antes» no aparece literal en el archivo, escribe `bloqueo.md` con el archivo y el bloque, y PARA.

## Datos de cliente: no

## Crítica del plan

agy sin sesión, 4-dic: Gemini, Copilot y DeepSeek no disponibles. Crítica de Codex registrada en
`critica-codex.txt` (veredicto literal: `CRITICA: OBJECIONES`). Objeciones incorporadas:
- E1: el test ahora prueba que el presupuesto corta ANTES de expandir: con `monkeypatch`, `_Synth`, `_enum_values` y
  `enum_value` fallan con `AssertionError` si se llaman, así que una implementación que sintetice o copie y recién
  después cuente no pasa.
- E1: el test HTTP recorre los 300 valores sintéticos y exige que ninguno aparezca en la respuesta (no solo `v1`).
- O3: los casos de clase ya asignada se prueban con `storage: "encrypted_seguro"` y con `storage: "plain"` (las cinco
  clases personales), para que quitar el default dentro de la rama cifrada no pase.
- Referencia corregida: la lógica de archivos prohibidos está en `scanner.py:41-48`.
- `$S`: la asignación ejecutable va al principio de la sección de comandos y en el Paso 0.

(Histórico, r1: aquella ronda se selló con `ARQ_CRITICA_PLAN=0` por la excepción del 4-dic. La r4 no usa esa
excepción: se sella con la crítica activa.)

## Diagnóstico

E1, O1, O2, O3, O3b y E1b los verifiqué el 6-dic en copias aparte (`data-py` con `uv sync --locked --offline --extra
requerimientos --extra importer`, Python 3.12.15); O3c, el 9-dic sobre una copia de `a1d8e040` con las Tareas 2, 3 y 4
aplicadas. Las citas se re-verificaron el 9-dic contra `a1d8e040` (ver «Convención de citas»).

**E1 (media, DoS): el presupuesto de enums solo existe en el escáner.**
- (histórico, `0b4644e4`) `data-py/src/hefesto_data/importer/summary.py:43-57` (`_presupuesto_enums`, tope
  `MAX_ENUM_VALUES_TOTAL = 100_000` en `:17`) se llama solo desde `build_resumen` (`:97`), es decir, desde `scan()`.
  En `a1d8e040`: `_presupuesto_enums` en `summary.py:46-60`, la llamada en `:100` y la constante en
  `ir_validation.py:22` (importada en `summary.py:14`). `POST /importer/v1/extract-ir`
  (`api.py:59`) acepta un resumen de hasta 2 MiB (`api.py:23`, el esquema `resumen-estructural-v1.schema.json` no tiene
  `maxItems`) y lo manda por `extract_ir` (`overlay.py:258-267`) a `synthesize()` (histórico, `0b4644e4`:
  `synthesizer.py:417`, valida el esquema en `:425`; en `a1d8e040`: `:442`, `:450`, y ya llama a `check_enum_budget` en
  `:455`), que en `0b4644e4` sintetizaba sin contar nada.
- Amplificación (histórico, `0b4644e4`): `_enum_values` (`synthesizer.py:141-146`) hace `list(raw)` de la lista del
  enum por CADA columna que lo referencia (por tipo, `resumen["enums"]`, o en línea, `enum_values`), y `_field` (`:351`,
  `:361`, `:370`) lo normaliza otra vez con `enum_value`. En `a1d8e040`: `_enum_ref` `:142-147`, `_enum_values`
  `:150-152`, `_field` `:376-421` (copia en `:386`, normalización en `:395`). Un enum de 300 valores en 800 columnas (un cuerpo de unos 200 KB) son 240.000 valores
  copiados y normalizados, y el IR de respuesta los repite; con enums mayores, memoria y CPU del worker autenticado.
- Dónde falla `_presupuesto_enums` si se reutiliza tal cual: indexa los enums por clave en MINÚSCULA
  (`por_clave = {clave.lower(): ...}`), mientras que `_enum_values` resuelve primero la clave EXACTA del tipo y
  después la minúscula. Con `enums = {"Estado": 300 valores, "estado": ["a"]}` y columnas de tipo `Estado`, el conteo
  por minúscula ve 1 valor por columna y el sintetizador copia 300. Por eso la cuenta nueva usa la MISMA resolución
  que `_enum_values` (`_enum_ref`, sin copiar) y un test lo fija (`claves_con_mayusculas`).
- Decisión: la cuenta vive en el sintetizador (`check_enum_budget`), después de validar el esquema (así cada columna
  tiene los campos que se leen) y antes de crear `_Synth`; lanza `PipelineError("resumen_excesivo", …)`, el mismo
  código que ya usa el escáner. La API ya mapea todo `PipelineError` que no empiece por `llm_` a 422
  (`api.py:110-114`), así que POST /extract-ir responde 422 sin cambios en `api.py`. El mensaje no lleva valores
  del origen.
- La constante se mueve a `ir_validation.py` (`MAX_ENUM_VALUES_TOTAL`, junto a `SUMMARY_SCHEMA`) y `summary.py` la
  importa de ahí: `synthesizer.py` NO puede importar `summary.py`, que importa `jsonschema` al cargarse
  (`summary.py:10`, igual en los dos commits); el test `test_el_importador_se_importa_sin_el_extra_y_la_cli_lo_dice`
  (`tests/importer/test_cli_import_ir.py:164`) exige que el sintetizador cargue sin el extra (lo comprobé: la primera
  versión con ese import lo rompió).

**O1 (media): `nullable`/`x-nullable` junto a un `$ref` se pierde.**
- `parsers/openapi.py:221-253` (`_resolve`): en la rama `"$ref" in schema` (`:229`) solo se mira `schema["$ref"]`; el
  `nullable` del propio objeto que lleva el `$ref` nunca se lee (la acumulación existe solo para los compositores,
  `:239-252`, y para el destino, `_scalar`). `{"$ref": "#/components/schemas/Estado", "nullable": true}` sale como
  columna NOT NULL si es requerida, y para un `$ref` a otra tabla (`_TableRef(name, nullable)`, `:231-232`) la FK
  `<prop>_id` sale NOT NULL. La API acepta `null`; la migración generada lo rechaza.
- Arreglo: acumular `nullable`/`x-nullable` del objeto antes de resolver el `$ref`, en cada eslabón de la cadena
  (un `$ref` que apunta a un esquema que a su vez es `{"$ref", "nullable"}` también cuenta). Un `$ref` sin la bandera
  no cambia. El eslabón de compositor (`openapi.py:242`) solo leía `nullable`: el patrón Swagger 2
  `{"allOf": [{"$ref": …}], "x-nullable": true}` seguía saliendo NOT NULL, así que también lee `x-nullable`.

**O2 (media): el scanner no abre `OpenAPI.YAML`.**
- `scanner.py:101-104`: `sufijo = PurePosixPath(entry.name).suffix` se compara con `extensiones` y con `p.extensions`
  (minúsculas). El parser de OpenAPI ya acepta el nombre sin distinguir mayúsculas (`openapi.py:45`,
  `re.IGNORECASE`; `_load` usa `rel.suffix.lower()`, `:130`), pero el scanner nunca llega a ofrecérselo: el origen
  termina en `sin_esquemas`. Arreglo: `.suffix.lower()`. Efecto colateral aceptado: los demás parsers también ven
  `Models.PY` o `Esquema.SQL`; no hay otro cambio (los archivos prohibidos ya se comparan en minúsculas,
  `scanner.py:41-48`). Un `PACKAGE.JSON` ajeno sigue sin abrirse (lo fija un test de caracterización).

**O3 (media, PII): los defaults de campos personales quedan en claro en `modulo.ir.json`.**
- `synthesizer.py:416-418` copia el default del origen (histórico, `0b4644e4`: `:391-393`; `_default` en `:423-439`,
  histórico `:398-414`; solo filtra tipos sin default portable y literales no seguros; `SAFE_DEFAULT` deja pasar `11111111-1` y `Juan Perez`). Después `tag_ir`
  (`security_tagger.py:186-213`) clasifica el campo y lo cifra (`storage = encrypted_seguro`) pero no toca `default`:
  el artefacto generado conserva el dato personal en texto claro (y, con `format: password`, también cualquier
  default de una credencial).
- Decisión: se quita en el etiquetador, después de clasificar, porque es el único punto que ve juntas las dos
  fuentes (nombre del campo y clasificación que ya traía el IR, por ejemplo la del overlay del LLM, que corre
  `tag_ir` otra vez en `overlay.py`): todo campo cuya clasificación NO sea `public` ni `internal` (`pii_identifier`,
  `pii_contact`, `pii_sensitive`, `financial`, `health`) o cuyo almacenamiento sea `encrypted_seguro` pierde
  `default`, con un aviso que nombra tabla y campo pero nunca el valor.
- Cambio respecto de la r2: el default de un campo `internal` + `encrypted_seguro` ahora también se quita. Es la forma
  en que van las credenciales (O3b) y, además, un default en claro de una columna cifrada no tiene sentido:
  `Esquema.php:146-165` lee el `default` del IR y lo copia al objeto `Campo` (`tieneDefault`, `valorDefault`), y
  `MigracionPortableEmitter.php:168-169` lo emite como `->default(...)` de base de datos en una columna que guarda texto
  cifrado (corrección de la objeción 2 de la crítica r3: la r3 citaba `Esquema.php` como emisor).

**O3b (objeción 2 de la crítica r2, media): las credenciales no se detectan y su default queda en claro.**
- El sintetizador clasifica `public` todo campo que no sea FK ni tenant (`synthesizer.py:419-420`), el etiquetador no
  tiene regla para contraseñas, secretos ni tokens (`security_tagger.py:56-110`) y OpenAPI descarta `format: password`
  al normalizar a `string` (`parsers/openapi.py:49` y `:262-267`; ver O3c). Un `password` con default `Abc123` pasa el filtro de O3 de la
  r2 (que solo mira la clasificación) y queda en `modulo.ir.json`.
- Clase: el enum `classification` del IR (`modulo-ir-v1.schema.json:166-168`) es `public`, `internal`, las tres `pii_*`,
  `financial` y `health`; no hay `credential`, y agregarla es un cambio de contrato del IR (esquema, `modulo-ir.tsp`,
  `Esquema::CLASIFICACIONES`, emisores PHP), fuera de alcance. La más cercana es **`internal` con
  `storage: encrypted_seguro`, `arcop_exportable: false`, `arcop_erasable: purge`, `searchable_hash: false`**:
  - una credencial no es un dato personal del titular, así que no va a `PII_CLASSES`; y una clase PII obligaría a
    `arcop_exportable: true` (`modulo-ir-v1.schema.json:116-136`), con lo que la exportación ARCOP entregaría el hash
    de la contraseña o el token;
  - `encrypted_seguro` hace que los emisores la traten como dato protegido (`ReglasUi::esPersonal` es verdadero para
    todo campo cifrado, `generador/Importador/Emisor/ReglasUi.php:62-66`; la API headless la excluye,
    `FastApiModuleEmitter.php:261`; Filament la trata como cifrada, `FilamentResourceEmitter.php:354`), y aplica la
    regla que ya existe de quitar `unique`/`length` y prohibirla como clave primaria (`security_tagger.py:197-210`);
  - es válida de punta a punta: el test exige `ir_errors(...) == []` (mismo esquema), y lo comprobé además con
    `ValidadorIr::delScaffold(...)->erroresDeJson(...)` de PHP sobre el IR de `synthesize()` con `password` y `api_key`:
    `array ()`, sin errores.
- Detección por nombre, con los mismos tokens del etiquetador (`tokens`, `_contains`): `password`, `passwd`,
  `contrasena` (`contraseña` sin tilde), `secret`, `secreto`, `token`, `api`+`key`, `apikey`. Se endurece con `harden`,
  así que nunca baja una clase mayor (un `rut_token` sigue `pii_identifier`) y es idempotente. No se incluye `clave`
  (en el corpus municipal es también «código»: `clave_producto`) ni `pin`.
- El filtro de defaults corre después de esa detección, en el mismo bucle, y quita el default si la clase no es
  `public`/`internal` o si el campo está cifrado; el aviso dice `de un campo cifrado` para las credenciales.

**O3c (objeción 1 de la crítica r3, media): una credencial que solo se reconoce por `format: password` sale `public`
con su default en claro.**
- Reproducido el 9-dic en la copia (con las Tareas 1 a 4 aplicadas): un OpenAPI con `auth: {type: string, format:
  password, default: Abc123}` da, en el resumen de `scan()`, `raw_type: "string"` y `default: "Abc123"` (y `Abc123`
  aparece en `dumps_resumen`, la salida de `import-scan`); en el IR de `synthesize()`, `security.classification:
  "public"`, `storage: "plain"` y `default: "Abc123"`. La detección por nombre de la Tarea 3 no ve `auth`.
- Dónde se pierde: `parsers/openapi.py:49` (`_STRING_FORMATS` no tiene `password`), `:262-267` (todo formato que no está
  en ese mapa sale `raw_type: "string"`), `:277-287` (un `enum` convierte la columna en `enum`) y `:288-294` (el default
  se copia a la columna). Después, `synthesizer.py:416-418` copia el default y `:419-420` asigna `public`.
- Mecanismo existente: el resumen ya transporta los formatos de OpenAPI en `raw_type` (`format: email` → `"email"`,
  `uuid`, `date`, `date-time` → `"datetime"`, `parsers/openapi.py:49`), y el esquema del resumen acepta cualquier
  `raw_type` no vacío (`resumen-estructural-v1.schema.json:73`; `additionalProperties: false` en la columna, `:69`, impide
  agregar un campo nuevo sin cambiar el contrato). Así que `format: password` viaja como `raw_type: "password"`, sin
  cambio de contrato ni de PHP (PHP no lee el resumen: lo guarda en un temporal y se lo pasa a `import-ir`,
  `generador/Consola/ComandoImport.php:165-175`). `llm_view` (`overlay.py:116-146`) solo verá el nombre del tipo, nunca
  el default.
- Decisión, en dos capas:
  1. Parser OpenAPI: `password` entra a `_STRING_FORMATS`; una columna `password` nunca copia su default (ni al resumen
     ni, por lo tanto, a la salida de `import-scan`) y no se convierte en `enum` (los valores serían contraseñas
     admitidas).
  2. Sintetizador: `TYPE_MAP` mapea `password` a `string` (sin el aviso de «tipo desconocido») y `_field` le asigna
     `CREDENTIAL` (la constante de la Tarea 3: `internal`, `encrypted_seguro`, `searchable_hash=false`,
     `arcop_exportable=false`, `arcop_erasable=purge`). Esto cubre también un resumen que llega directo a POST
     /extract-ir con `raw_type: "password"` y un default: `tag_ir`, que corre dentro de `synthesize()`
     (`synthesizer.py:465`), le quita el default (aviso `de un campo cifrado`), `unique` y `length` con la misma regla
     que a las credenciales por nombre. La política es una sola: la de la Tarea 3.
- Otras fuentes del importador, revisadas el 9-dic: ninguna tiene un formato equivalente que el parser lea. SQL DDL,
  Prisma, TypeORM/Drizzle, Django/SQLAlchemy y las migraciones de Laravel no tienen un tipo de columna «contraseña»; el
  único caso de Laravel, `rememberToken()`, ya sale como `remember_token` (`parsers/php_laravel.py:285-286`) y lo
  detecta el nombre (`token`). Las pistas de modelo (`$hidden` o el cast `'hashed'` de Eloquent, `select: false` de
  TypeORM) y `writeOnly: true` de OpenAPI quedan fuera de alcance (ver «Fuera de alcance»).
- Va como Tarea 5 (commit propio, última): depende de `CREDENTIAL` y del filtro de la Tarea 3, toca archivos de las
  Tareas 2 y 4 y así tiene un rojo propio medible sin mezclarlo con los 19 de la Tarea 3.

**E1b (objeción 1 de la crítica r2, media, DoS): el presupuesto de la Tarea 1 cuenta valores, no caracteres.**
- `check_enum_budget` (`synthesizer.py:155-170`) suma `len(raw)` por columna. El esquema del resumen
  no acota la longitud de un valor (`resumen-estructural-v1.schema.json:19-25` y `:78-83`, `items: {type: string}`) y
  la API solo limita el cuerpo a 2 MiB (`api.py:23`). Un valor de 1.000.000 de caracteres referenciado por 1.000
  columnas son 1.000 valores (pasa el tope) y 10⁹ caracteres que `enum_value` (`synthesizer.py:137-139`: NFKD,
  `encode`, `lower`, `re.sub`) recorre una vez por columna (`synthesizer.py:395`).
- Decisión: un segundo tope, `MAX_ENUM_CHARS_TOTAL = 2_000_000` caracteres expandidos (del orden del cuerpo máximo:
  100.000 valores de 20 caracteres), contado en el mismo recorrido de `check_enum_budget`, con la misma resolución de
  claves (`_enum_ref`), antes de construir `_Synth`, y con el mismo error `resumen_excesivo` (422 en la API). Medir
  `len(value)` es O(1) por valor y el recorrido ya está acotado por el tope de 100.000 valores (se comprueba antes),
  así que la cuenta misma no amplifica. No se pone un tope por valor: el total ya cubre el caso de la crítica y no
  rechaza enums legítimos con algún valor largo.
- Va como Tarea 4 (commit nuevo) porque cambia código ya commiteado en la Tarea 1; no se enmienda `a1d8e040`.

## Patrones de diseño (Refactoring Guru)

- E1 y E1b (presupuesto de enums): **No.** Son validaciones previas (guard clause) en una sola función que comparte la
  resolución de enums con el copiado (`_enum_ref`); un patrón no quita duplicación que no existe.
- O1 (`nullable` junto a `$ref`): **No.** Acumula una bandera en un bucle que ya existe.
- O2 (extensiones en mayúsculas): **No.** Normaliza un valor de comparación (`.lower()`).
- O3 y O3b (defaults personales y credenciales por nombre): **No.** Es una regla más del etiquetador monótono (una
  tabla de secuencias y una propuesta que se une con `harden`, igual que `RULES`); un Strategy o un Chain of
  Responsibility para dos reglas sería indirección sin beneficio.
- O3c (credencial por `format: password`): **No.** Reutiliza el mapeo de formatos que ya existe (`_STRING_FORMATS`,
  `TYPE_MAP`) y la constante `CREDENTIAL` de la Tarea 3; una entrada más en dos diccionarios y una condición no
  justifican un Adapter ni un Strategy.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red (el `uv sync` del paso 0 es `--offline`). Prohibido
  leer el entorno, los `.env` o credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.github/`, `.githooks/`
  ni la skill.
- No se agrega `# type: ignore`, ni `# noqa`, ni `# nosec`.
- Solo se editan las rutas permitidas de cada tarea. En particular NO se tocan `api.py`, `overlay.py`, `llm.py`,
  `sql_ddl.py`, `parsers/base.py`, el esquema `schemas/ir/*` ni nada de `generador/` o `tests/Generador/`: fuera de
  alcance de este plan.
- Los tests de aceptación se copian tal cual; no se ajustan para que pasen. Los datos de prueba son sintéticos
  (`11111111-1`, `Juan Perez`): no se reemplazan por datos reales.
- Nunca se imprime ni se escribe en un aviso el valor de un default ni de un valor de enum.
- Ningún trailer ni mención a la IA en los mensajes de commit (sin `Co-Authored-By` ni «Generated with»).

## Hooks omitidos

Ninguno.

## Reanudación r4 (arquitecto, 6-dic; actualizado el 9-dic)

Historia: la r1 (`i141-fix-importer-py`) paró con `bloqueo.md` (el lanzador no exportaba `BASH_MAX_TIMEOUT_MS`; quedó
un `### VERIFICAR inicio` sin `fin` en la serie de verdes de la Tarea 1). La r2 no llegó a construirse: la crítica de
otra casa (Copilot-2) trajo dos objeciones que la r3 incorporó (Tarea 3 ampliada y Tarea 4 nueva). La r3 tampoco se
construyó: la crítica de otra casa sobre la r3 (Copilot-2, 9-dic) trajo dos objeciones más que esta r4 incorpora
(Tarea 5 nueva y citas corregidas). Estado heredado:
- El commit de la Tarea 1 ya existe: `a1d8e040` («fix(import): synthesize() y POST /extract-ir acotan los valores de
  enum expandidos…»), con `HEAD~1` igual a `0b4644e4`.
- El rojo de la Tarea 1 está en la evidencia de la r1 (`rojo=1 exit=1`, 5 fallos, como pide el plan). No se rehace: el
  código ya está commiteado.
- Hay dos archivos sin seguimiento: `data-py/tests/importer/test_importer_openapi_endurecimiento.py` y
  `data-py/tests/importer/test_importer_defaults_pii.py`. No son de confianza (el de `defaults_pii` además es el de la
  r1, distinto del de esta r4).
- No existe `verificacion.txt` de la r2 ni de la r3 (ninguna llegó a correr `verificar.sh`).

Qué hace el constructor (vale para este plan, slug `i141-fix-importer-py-r5`):
1. El Paso 0 exige `HEAD` igual a `a1d8e040` (no `0b4644e4`).
2. Tarea 1: **no** repitas los pasos de test, rojo, código ni commit. Corre solo sus verdes, en el orden del plan, con
   el slug `i141-fix-importer-py-r5`. Si alguno falla, escribe bloqueo.md y PARA.
3. Antes del rojo de la Tarea 2 y de la Tarea 3, **sobrescribe** el archivo de test de esa tarea con el contenido
   exacto del plan. No vale la copia que dejó la r1. La Tarea 4 crea un archivo nuevo.
4. Tareas 2, 3, 4 y 5 y la verificación final, tal como están escritas. Al final hay cinco commits en
   `0b4644e4..HEAD`: `a1d8e040` es el primero.
5. Nunca edites ni borres la `verificacion.txt` de la r1 (ni la de otra revisión si apareciera).

## Paso 0 (antes de la Tarea 1)

0. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (ejecútalo en la shell antes de cualquier
   `bash "$S/verificar.sh" …`).
1. `git log --oneline -1` y `git rev-parse HEAD`: anota ese hash en tu respuesta: es el primero de los cinco commits
   (`HEAD~5` = `0b4644e4` al final). Comprueba `git merge-base --is-ancestor 0b4644e4 HEAD` (debe salir con 0) y que
   `git status --porcelain --untracked-files=no` esté vacío (árbol limpio; lo untracked bajo `.superpowers/` no cuenta),
   y que `test "$(git rev-parse HEAD)" = "$(git rev-parse a1d8e040)"` (ningún commit previo); si no, bloqueo.md y PARA. La rama `fix/i141-importer-py` ya existe y está checkouteada: no hay `git switch -c`.
   `bash /home/cesar/Dev/scripts/sesion estado .` y luego
   `bash /home/cesar/Dev/scripts/sesion tomar . "i141-fix-importer-py-r5"`.
2. `~/bin/carga-segura i141-uv -- env -C data-py uv sync --locked --offline --extra requerimientos --extra importer`
   (el CI usa el mismo `uv sync --locked`).
3. `test "${BASH_MAX_TIMEOUT_MS:-0}" -ge 1800000`: si sale distinto de 0, `bloqueo.md` («el lanzador no exportó
   `BASH_MAX_TIMEOUT_MS` ≥ 1800000») y PARA antes de cualquier `verificar.sh`.

## Tarea 1: `synthesize()` y POST /extract-ir aplican el presupuesto de enums (E1)

**Rutas permitidas (y solo estas):**
- `data-py/src/hefesto_data/importer/ir_validation.py`
- `data-py/src/hefesto_data/importer/summary.py`
- `data-py/src/hefesto_data/importer/synthesizer.py`
- `data-py/tests/importer/test_importer_enums_presupuesto.py` (nuevo)

**Fase A: tests.** Crear `data-py/tests/importer/test_importer_enums_presupuesto.py` con exactamente esto:

```python
"""synthesize() y POST /importer/v1/extract-ir acotan los valores de enum expandidos.

Un resumen válido de hasta 2 MiB puede referenciar un mismo enum grande desde muchas columnas:
sin presupuesto, el sintetizador lo copia y lo normaliza una vez por columna.
"""

import json
from typing import Any

import pytest
from fastapi.testclient import TestClient
from importer_resumenes import col, resumen, tabla

from hefesto_data.errors import PipelineError
from hefesto_data.importer import synthesizer as sintetizador
from hefesto_data.importer.api import create_app
from hefesto_data.importer.synthesizer import synthesize

# Literal a propósito: el rojo falla por el comportamiento, no por un import que aún no existe.
TOPE = 100_000
TOKEN = "token-de-prueba-123"
URL = "/importer/v1/extract-ir"


def _compartido(valores: int, columnas: int) -> dict[str, Any]:
    """Un enum con `valores` valores, referenciado por tipo desde `columnas` columnas."""
    enums = {"estado": [f"v{i}" for i in range(valores)]}
    campos = [col(f"c{i}", "estado") for i in range(columnas)]
    return resumen(tabla("cosas", col("id", "int", primary=True), *campos), enums=enums)


def _en_linea(valores: int, columnas: int) -> dict[str, Any]:
    """El mismo enum escrito dentro de cada columna (`enum_values`)."""
    lista = [f"v{i}" for i in range(valores)]
    campos = [col(f"c{i}", "enum", enum_values=list(lista)) for i in range(columnas)]
    return resumen(tabla("cosas", col("id", "int", primary=True), *campos))


def _claves_con_mayusculas(valores: int, columnas: int) -> dict[str, Any]:
    """`Estado` (enorme) y `estado` (diminuto): el sintetizador resuelve la clave exacta primero."""
    enums = {"Estado": [f"v{i}" for i in range(valores)], "estado": ["a"]}
    campos = [col(f"c{i}", "Estado") for i in range(columnas)]
    return resumen(tabla("cosas", col("id", "int", primary=True), *campos), enums=enums)


@pytest.mark.parametrize(
    "construir",
    [_compartido, _en_linea, _claves_con_mayusculas],
    ids=["compartido", "en_linea", "claves_con_mayusculas"],
)
def test_synthesize_rechaza_un_enum_amplificado_antes_de_copiarlo(
    construir: Any, monkeypatch: pytest.MonkeyPatch
) -> None:
    def no_debe_llamarse(*args: Any, **kwargs: Any) -> Any:
        raise AssertionError("el presupuesto tenía que cortar antes de copiar o sintetizar")

    # Ni se construye el sintetizador ni se copia o normaliza un solo enum antes de rechazar.
    monkeypatch.setattr(sintetizador, "_Synth", no_debe_llamarse)
    monkeypatch.setattr(sintetizador, "_enum_values", no_debe_llamarse)
    monkeypatch.setattr(sintetizador, "enum_value", no_debe_llamarse)
    with pytest.raises(PipelineError) as error:
        synthesize(construir(300, 800), slug="cosas")
    assert error.value.code == "resumen_excesivo"
    assert str(TOPE) in error.value.message
    assert "v1" not in error.value.message


def test_synthesize_acepta_el_tope_exacto_y_rechaza_un_valor_mas() -> None:
    ir, _ = synthesize(_compartido(100, 1000), slug="cosas")  # 100 000 = el tope
    assert len([c for c in ir["entities"][0]["fields"] if c["type"] == "enum"]) == 1000
    with pytest.raises(PipelineError) as error:
        synthesize(_compartido(100, 1000) | {"enums": {"estado": ["a"] * 101}}, slug="cosas")
    assert error.value.code == "resumen_excesivo"


def _cliente(monkeypatch: pytest.MonkeyPatch) -> TestClient:
    monkeypatch.setenv("HEFESTO_IMPORTER_TOKEN", TOKEN)
    monkeypatch.delenv("HEFESTO_IMPORTER_LLM", raising=False)
    return TestClient(create_app())


def test_extract_ir_responde_422_ante_un_enum_amplificado(monkeypatch: pytest.MonkeyPatch) -> None:
    valores = [f"v{i}" for i in range(300)]
    cuerpo = {"resumen": _compartido(300, 800), "slug": "cosas"}
    assert len(json.dumps(cuerpo)) < 2 * 1024 * 1024
    respuesta = _cliente(monkeypatch).post(
        URL, json=cuerpo, headers={"Authorization": f"Bearer {TOKEN}"}
    )
    assert respuesta.status_code == 422
    assert respuesta.json()["error"]["code"] == "resumen_excesivo"
    assert not [v for v in valores if v in respuesta.text]  # ningún valor del enum


def test_extract_ir_acepta_el_enum_compartido_dentro_del_presupuesto(
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    respuesta = _cliente(monkeypatch).post(
        URL,
        json={"resumen": _compartido(5, 20), "slug": "cosas"},
        headers={"Authorization": f"Bearer {TOKEN}"},
    )
    assert respuesta.status_code == 200, respuesta.text
```

**Rojo (NO se corre en este plan; ya está en la evidencia de la r1, ver «Reanudación r4»):**
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 1 --rojo '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_enums_presupuesto.py'`

(Medido el 6-dic: el archivo se recolecta (el test no importa la constante nueva) y sobre el código actual fallan 5
tests —los 3 de rechazo con `AssertionError` del `monkeypatch`, el del tope exacto con `DID NOT RAISE` al pasar de
100.000, y el HTTP, que responde 200 en vez de 422—; el de aceptación dentro del presupuesto pasa y queda como
caracterización.)

**Fase B: código.** Aplicar exactamente estas ediciones (si algún bloque «antes» no aparece literal, `bloqueo.md` y PARA):

B1. En `data-py/src/hefesto_data/importer/ir_validation.py`:

Antes (debe aparecer literal, una sola vez):

```python
SUMMARY_SCHEMA = "resumen-estructural-v1.schema.json"
```

Después:

```python
SUMMARY_SCHEMA = "resumen-estructural-v1.schema.json"
# Valores de enum que un resumen puede expandir (una vez por columna que los referencia).
MAX_ENUM_VALUES_TOTAL = 100_000
```

B2. En `data-py/src/hefesto_data/importer/summary.py`:

Antes (debe aparecer literal, una sola vez):

```python
from hefesto_data.importer.ir_validation import declared_names, safe_pointer
```

Después:

```python
from hefesto_data.importer.ir_validation import (
    MAX_ENUM_VALUES_TOTAL,
    declared_names,
    safe_pointer,
)
```

B3. En `data-py/src/hefesto_data/importer/summary.py`:

Antes (debe aparecer literal, una sola vez):

```python
SCHEMA_FILE = "resumen-estructural-v1.schema.json"
MAX_ENUM_VALUES_TOTAL = 100_000
```

Después:

```python
SCHEMA_FILE = "resumen-estructural-v1.schema.json"
```

B4. En `data-py/src/hefesto_data/importer/synthesizer.py`:

Antes (debe aparecer literal, una sola vez):

```python
from hefesto_data.importer.ir_validation import (
    SUMMARY_SCHEMA,
```

Después:

```python
from hefesto_data.importer.ir_validation import (
    MAX_ENUM_VALUES_TOTAL,
    SUMMARY_SCHEMA,
```

B5. En `data-py/src/hefesto_data/importer/synthesizer.py`:

Antes (debe aparecer literal, una sola vez):

```python
def _enum_values(column: dict[str, Any], enums: dict[str, list[str]]) -> list[str] | None:
    raw = column["enum_values"]
    if raw is None:
        raw = enums.get(column["raw_type"]) or enums.get(column["raw_type"].lower())
    return None if raw is None else list(raw)
```

Después:

```python
def _enum_ref(column: dict[str, Any], enums: dict[str, list[str]]) -> list[str] | None:
    """Valores de enum de la columna sin copiarlos: clave exacta del tipo y luego en minúscula."""
    raw: list[str] | None = column["enum_values"]
    if raw is None:
        raw = enums.get(column["raw_type"]) or enums.get(column["raw_type"].lower())
    return raw


def _enum_values(column: dict[str, Any], enums: dict[str, list[str]]) -> list[str] | None:
    raw = _enum_ref(column, enums)
    return None if raw is None else list(raw)


def check_enum_budget(resumen: dict[str, Any]) -> None:
    """Valores de enum que se copiarán, contando una vez por columna que los referencia.

    Un enum grande usado por muchas columnas es cuadrático: se cuenta con la misma resolución
    que `_enum_values` y antes de copiar nada.
    """
    total = 0
    for table in resumen["tables"]:
        for column in table["columns"]:
            raw = _enum_ref(column, resumen["enums"])
            total += 0 if raw is None else len(raw)
            if total > MAX_ENUM_VALUES_TOTAL:
                raise PipelineError(
                    "resumen_excesivo",
                    f"el resumen expande más de {MAX_ENUM_VALUES_TOTAL} valores de enum",
                )
```

B6. En `data-py/src/hefesto_data/importer/synthesizer.py`:

Antes (debe aparecer literal, una sola vez):

```python
            "resumen_invalido", "el resumen estructural no cumple su esquema", errors
        )
    if SLUG.fullmatch(slug) is None:
```

Después:

```python
            "resumen_invalido", "el resumen estructural no cumple su esquema", errors
        )
    check_enum_budget(resumen)
    if SLUG.fullmatch(slug) is None:
```

Después: `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer tests/importer` (con el código de arriba
no debe cambiar nada).

**Commit:**
`git -c core.fsmonitor=false add -- data-py/tests/importer/test_importer_enums_presupuesto.py`
y después
`git -c core.fsmonitor=false commit -m "fix(import): synthesize() y POST /extract-ir acotan los valores de enum expandidos antes de copiarlos (422 resumen_excesivo)" --only -- data-py/src/hefesto_data/importer/ir_validation.py data-py/src/hefesto_data/importer/summary.py data-py/src/hefesto_data/importer/synthesizer.py data-py/tests/importer/test_importer_enums_presupuesto.py`
(`--only` no acepta archivos que git no conoce: por eso el `add` del test nuevo va antes).

**Verdes (después del commit):**
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 1 '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_enums_presupuesto.py tests/importer/test_importer_endurecimiento_enums.py tests/importer/test_importer_synthesizer.py tests/importer/test_importer_api.py tests/importer/test_importer_summary.py tests/importer/test_cli_import_ir.py'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 1 '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q tests/importer'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 1 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 1 '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 1 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 1 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/ir_validation.py data-py/src/hefesto_data/importer/summary.py data-py/src/hefesto_data/importer/synthesizer.py data-py/tests/importer/test_importer_enums_presupuesto.py "'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 1 '! git diff HEAD~1 HEAD | grep -E "^\+.*(type: ignore|noqa|nosec)"'`
- **Línea base PHP (crítica r5, ronda 4, objeción 1), último verde de la Tarea 1, con HEAD todavía en `a1d8e040`:**
  `bash "$S/verificar.sh" i141-fix-importer-py-r5 1 '~/bin/carga-segura i141-pest-todo -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: UV_OFFLINE=1 vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ImportadorUniversalTest.php tests/Generador/Importador'`
  Es el mismo comando que los verdes Pest de las Tareas 3 y 5 y del final. Mide que la suite PHP del importador pasa
  ANTES de tocar el etiquetador, para que un fallo posterior sea atribuible a la tarea y no al entorno
  (`ImportadorUniversalTest.php` lanza `bin/scaffold` con `uv` y `git` y tope de 900 s). Si este verde da exit distinto
  de 0: escribir `bloqueo.md` con la nota «falla de entorno previa», la salida completa y `git rev-parse HEAD`, y
  PARAR antes de la Tarea 2. No se toca código, configuración ni tests para que pase.

**Criterios de aceptación**
- `synthesize()` rechaza con `PipelineError` código `resumen_excesivo` un resumen que referencie, sumando por columna,
  más de 100.000 valores de enum (por tipo compartido, en línea, o con claves que solo difieren en mayúsculas), sin
  copiar ninguna lista antes de rechazar; exactamente 100.000 se acepta.
- `POST /importer/v1/extract-ir` responde 422 con `error.code == "resumen_excesivo"` y sin ningún valor del enum en la
  respuesta; un resumen normal sigue dando 200.
- El rechazo ocurre antes de construir el sintetizador o copiar un enum (test con `monkeypatch`). La respuesta HTTP no
  trae ningún valor del enum. El mensaje de rechazo nombra el tope, no los valores. `tests/importer` completo (incluido el test sin el extra
  `jsonschema`) sigue en verde y `scan()` conserva su propio presupuesto.

## Tarea 2: OpenAPI conserva `nullable` junto a un `$ref` y el scanner abre extensiones en mayúsculas (O1 + O2)

Se agrupan: los dos son del parser/scanner de OpenAPI, de dos líneas cada uno, y comparten el archivo de tests.

**Rutas permitidas (y solo estas):**
- `data-py/src/hefesto_data/importer/parsers/openapi.py`
- `data-py/src/hefesto_data/importer/scanner.py`
- `data-py/tests/importer/test_importer_openapi_endurecimiento.py` (nuevo)

**Fase A: tests.** Crear `data-py/tests/importer/test_importer_openapi_endurecimiento.py` con exactamente esto:

```python
"""OpenAPI: `nullable` junto a un `$ref` y nombres de archivo con mayúsculas."""

import json
from pathlib import Path, PurePosixPath
from typing import Any

import pytest

from hefesto_data.errors import PipelineError
from hefesto_data.importer.parsers.openapi import OPENAPI
from hefesto_data.importer.scanner import scan

ID = {"type": "string", "format": "uuid"}
REF = "#/components/schemas/"
SPEC = json.dumps(
    {
        "openapi": "3.0.3",
        "components": {
            "schemas": {
                "Nota": {
                    "type": "object",
                    "properties": {"id": {"type": "integer"}, "texto": {"type": "string"}},
                }
            }
        },
    }
)


def _parse(schemas: dict[str, Any]) -> dict[str, dict[str, Any]]:
    texto = json.dumps({"openapi": "3.0.3", "components": {"schemas": schemas}})
    resultado = OPENAPI.parse(PurePosixPath("openapi.json"), texto)
    return {t["name"]: {c["name"]: c for c in t["columns"]} for t in resultado.tables}


@pytest.mark.parametrize("bandera", ["nullable", "x-nullable"])
def test_nullable_junto_a_un_ref_a_un_escalar_se_conserva(bandera: str) -> None:
    columnas = _parse(
        {
            "Estado": {"type": "string", "maxLength": 20},
            "Cosa": {
                "type": "object",
                "required": ["id", "estado", "otro"],
                "properties": {
                    "id": ID,
                    "estado": {"$ref": REF + "Estado", bandera: True},
                    "otro": {"$ref": REF + "Estado"},
                },
            },
        }
    )["Cosa"]
    assert columnas["estado"]["nullable"] is True
    assert columnas["estado"]["length"] == 20
    assert columnas["otro"]["nullable"] is False  # sin la bandera, requerido sigue siendo NOT NULL


@pytest.mark.parametrize("bandera", ["nullable", "x-nullable"])
def test_nullable_junto_a_un_ref_a_una_tabla_hace_nullable_la_fk(bandera: str) -> None:
    columnas = _parse(
        {
            "Dueno": {"type": "object", "properties": {"id": ID}},
            "Cosa": {
                "type": "object",
                "required": ["id", "dueno", "tutor"],
                "properties": {
                    "id": ID,
                    "dueno": {"$ref": REF + "Dueno", bandera: True},
                    "tutor": {"$ref": REF + "Dueno"},
                },
            },
        }
    )["Cosa"]
    assert columnas["dueno_id"]["nullable"] is True
    assert columnas["tutor_id"]["nullable"] is False


@pytest.mark.parametrize("bandera", ["nullable", "x-nullable"])
def test_nullable_en_un_eslabon_de_una_cadena_de_refs_se_acumula(bandera: str) -> None:
    columnas = _parse(
        {
            "Final": {"type": "string"},
            "Medio": {"$ref": REF + "Final", bandera: True},
            "Cosa": {
                "type": "object",
                "required": ["id", "campo"],
                "properties": {"id": ID, "campo": {"$ref": REF + "Medio"}},
            },
        }
    )["Cosa"]
    assert columnas["campo"]["nullable"] is True


@pytest.mark.parametrize("bandera", ["nullable", "x-nullable"])
def test_nullable_junto_a_un_allof_con_un_ref_se_conserva(bandera: str) -> None:
    columnas = _parse(
        {
            "Estado": {"type": "string"},
            "Cosa": {
                "type": "object",
                "required": ["id", "estado"],
                "properties": {
                    "id": ID,
                    "estado": {"allOf": [{"$ref": REF + "Estado"}], bandera: True},
                },
            },
        }
    )["Cosa"]
    assert columnas["estado"]["nullable"] is True


@pytest.mark.parametrize(
    "nombre", ["OpenAPI.YAML", "OPENAPI.JSON", "Swagger.Yml", "api/OpenApi.Json"]
)
def test_el_scanner_abre_un_openapi_con_extension_en_mayusculas(
    tmp_path: Path, nombre: str
) -> None:
    ruta = tmp_path / nombre
    ruta.parent.mkdir(parents=True, exist_ok=True)
    ruta.write_text(SPEC, encoding="utf-8")
    resumen = scan(tmp_path)
    assert resumen["source_stack"] == "openapi"
    assert [t["name"] for t in resumen["tables"]] == ["Nota"]


def test_un_json_ajeno_con_extension_en_mayusculas_sigue_sin_abrirse(tmp_path: Path) -> None:
    (tmp_path / "PACKAGE.JSON").write_text(SPEC, encoding="utf-8")
    with pytest.raises(PipelineError) as error:
        scan(tmp_path)
    assert error.value.code == "sin_esquemas"
```

**Rojo:**
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 2 --rojo '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_openapi_endurecimiento.py'`

(Medido el 6-dic sobre `a1d8e040` y re-medido el 9-dic para la r4 con `verificar.sh` en la copia: fallan 11 tests —7 de `nullable` (la cadena y el `allOf` con `x-nullable` incluidos), 4 de
extensión en mayúsculas—; el de `PACKAGE.JSON` y el de `allOf` con `nullable` pasan y quedan como caracterización: el
arreglo no debe abrir JSON ajenos ni cambiar el `nullable` de un compositor.)

**Fase B: código.** Aplicar exactamente estas ediciones (si algún bloque «antes» no aparece literal, `bloqueo.md` y PARA):

B1. En `data-py/src/hefesto_data/importer/parsers/openapi.py`:

Antes (debe aparecer literal, una sola vez):

```python
            if "$ref" in schema:
                name = self._target(schema["$ref"])
```

Después:

```python
            if "$ref" in schema:
                # `nullable` / `x-nullable` junto al `$ref` se acumula antes de seguirlo.
                nullable = (
                    nullable or schema.get("nullable") is True or schema.get("x-nullable") is True
                )
                name = self._target(schema["$ref"])
```

B2. En `data-py/src/hefesto_data/importer/scanner.py`:

Antes (debe aparecer literal, una sola vez):

```python
        sufijo = PurePosixPath(entry.name).suffix
```

Después:

```python
        sufijo = PurePosixPath(entry.name).suffix.lower()
```

B3. En `data-py/src/hefesto_data/importer/parsers/openapi.py`:

Antes (debe aparecer literal, una sola vez):

```python
            nullable = nullable or schema.get("nullable") is True
```

Después:

```python
            nullable = (
                nullable or schema.get("nullable") is True or schema.get("x-nullable") is True
            )
```

Después: `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer tests/importer` (con el código de arriba
no debe cambiar nada).

**Commit:**
`git -c core.fsmonitor=false add -- data-py/tests/importer/test_importer_openapi_endurecimiento.py`
y después
`git -c core.fsmonitor=false commit -m "fix(import): un nullable junto a un ref de OpenAPI se conserva y el scanner abre OpenAPI.YAML y demás extensiones en mayúsculas" --only -- data-py/src/hefesto_data/importer/parsers/openapi.py data-py/src/hefesto_data/importer/scanner.py data-py/tests/importer/test_importer_openapi_endurecimiento.py`
(`--only` no acepta archivos que git no conoce: por eso el `add` del test nuevo va antes).

**Verdes (después del commit):**
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 2 '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_openapi_endurecimiento.py tests/importer/test_importer_openapi.py tests/importer/test_importer_openapi_carga.py tests/importer/test_importer_openapi_seguridad.py tests/importer/test_importer_scanner_openapi.py tests/importer/test_importer_scanner.py tests/importer/test_importer_endurecimiento_scanner.py'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 2 '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q tests/importer'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 2 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 2 '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 2 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 2 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/parsers/openapi.py data-py/src/hefesto_data/importer/scanner.py data-py/tests/importer/test_importer_openapi_endurecimiento.py "'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 2 '! git diff HEAD~1 HEAD | grep -E "^\+.*(type: ignore|noqa|nosec)"'`

**Criterios de aceptación**
- `{"$ref": …, "nullable": true}` y `{"$ref": …, "x-nullable": true}` producen una columna nullable (escalar) o una FK
  `<prop>_id` nullable (tabla), también cuando la bandera está en un eslabón intermedio de la cadena de `$ref` o junto
  a un `allOf` con un `$ref` (`nullable` y `x-nullable`); sin la bandera, una propiedad requerida sigue siendo NOT NULL.
- `OpenAPI.YAML`, `OPENAPI.JSON`, `Swagger.Yml` y `api/OpenApi.Json` se leen y dan `source_stack == "openapi"`; un
  `PACKAGE.JSON` con contenido OpenAPI sigue sin abrirse (`sin_esquemas`).
- Los dorados (`tests/importer/esperados`, fixture `openapi` incluido) no cambian.

## Tarea 3: el etiquetador trata las credenciales como internas cifradas y quita el default de los campos personales, cifrados o credenciales (O3 + objeción 2 de la crítica r2)

**Rutas permitidas (y solo estas):**
- `data-py/src/hefesto_data/importer/security_tagger.py`
- `data-py/tests/importer/test_importer_defaults_pii.py` (nuevo; la copia sin seguimiento que dejó la r1 se SOBRESCRIBE con el contenido de abajo)

**Fase A: tests.** Escribir `data-py/tests/importer/test_importer_defaults_pii.py` con exactamente esto (sobrescribe lo que haya):

```python
"""Un default de un campo personal, cifrado o credencial no se escribe en `modulo.ir.json`."""

import json
from typing import Any

import pytest
from importer_resumenes import col, resumen, tabla

from hefesto_data.importer.ir_validation import ir_errors
from hefesto_data.importer.security_tagger import tag_ir
from hefesto_data.importer.synthesizer import synthesize

PUBLICO = {
    "classification": "public",
    "storage": "plain",
    "searchable_hash": False,
    "arcop_exportable": False,
    "arcop_erasable": "not_applicable",
}
# El IR v1 no tiene clase `credential`: una credencial va como `internal` cifrada y sin ARCOP.
CREDENCIAL = {
    "classification": "internal",
    "storage": "encrypted_seguro",
    "searchable_hash": False,
    "arcop_exportable": False,
    "arcop_erasable": "purge",
}


def _campos(ir: dict[str, Any]) -> dict[str, dict[str, Any]]:
    return {f["name"]: f for f in ir["entities"][0]["fields"]}


def test_el_sintetizador_no_deja_defaults_de_campos_personales_ni_credenciales_en_el_ir() -> None:
    entrada = resumen(
        tabla(
            "tutores",
            col("id", "uuid", primary=True),
            col("rut", "varchar", default="11111111-1"),
            col("nombre", "varchar", default="Juan Perez"),
            col("sueldo", "int", default=1000),
            col("diagnostico", "text", default="Sin diagnostico"),
            col("password", "varchar", default="Abc123"),
            col("estado", "varchar", default="activo"),
            col("cupos", "int", default=3),
        )
    )
    ir, avisos = synthesize(entrada, slug="tutores")
    campos = _campos(ir)
    for nombre in ("rut", "nombre", "sueldo", "diagnostico"):
        assert "default" not in campos[nombre], nombre
        assert campos[nombre]["security"]["classification"] != "public", nombre
    assert "default" not in campos["password"]
    assert campos["password"]["security"] == CREDENCIAL
    assert campos["estado"]["default"] == "activo"
    assert campos["cupos"]["default"] == 3
    texto = json.dumps(ir, ensure_ascii=False)
    for valor in ("11111111-1", "Juan Perez", "Abc123"):
        assert valor not in texto, valor
    quitados = [a for a in avisos if "se quitó el default" in a]
    assert sorted(quitados) == [
        "tutores.diagnostico: se quitó el default de un campo health",
        "tutores.nombre: se quitó el default de un campo pii_identifier",
        "tutores.password: se quitó el default de un campo cifrado",
        "tutores.rut: se quitó el default de un campo pii_identifier",
        "tutores.sueldo: se quitó el default de un campo financial",
    ]
    assert not [a for a in avisos if "11111111-1" in a or "Juan Perez" in a or "Abc123" in a]


def _ir(*campos: dict[str, Any]) -> dict[str, Any]:
    return {
        "ir_version": "1",
        "module": {
            "slug": "prueba",
            "name": "Prueba",
            "version": "1.0.0",
            "source_stack": "sql",
            "requires_presets": [],
            "multi_tenant_key": None,
        },
        "entities": [
            {
                "name": "Cosa",
                "table": "cosas",
                "soft_deletes": False,
                "auditable": True,
                "rls_isolated": False,
                "expose_headless": False,
                "fields": [
                    {
                        "name": "id",
                        "type": "bigint",
                        "nullable": False,
                        "primary": True,
                        "security": dict(PUBLICO),
                    },
                    *campos,
                ],
                "relations": [],
                "state_machine": None,
            }
        ],
        "business_rules": [],
    }


def _campo(nombre: str, tipo: str = "string", **extra: Any) -> dict[str, Any]:
    return {"name": nombre, "type": tipo, "nullable": True, "security": dict(PUBLICO), **extra}


def test_tag_ir_quita_el_default_de_un_campo_clasificado_por_nombre() -> None:
    ir = _ir(_campo("rut", default="11111111-1"), _campo("nota", default="hola"))
    etiquetado, avisos = tag_ir(ir)
    campos = _campos(etiquetado)
    assert [a for a in avisos if "se quitó el default" in a] == [
        "cosas.rut: se quitó el default de un campo pii_identifier"
    ]
    assert "default" not in campos["rut"]
    assert campos["nota"]["default"] == "hola"
    assert ir["entities"][0]["fields"][1]["default"] == "11111111-1"  # no muta la entrada
    assert not [a for a in avisos if "11111111-1" in a]
    assert ir_errors(etiquetado) == []
    otra_vez, avisos2 = tag_ir(etiquetado)  # el overlay vuelve a etiquetar un IR ya etiquetado
    assert otra_vez == etiquetado
    assert not [a for a in avisos2 if "se quitó el default" in a]


@pytest.mark.parametrize("almacenamiento", ["encrypted_seguro", "plain"])
@pytest.mark.parametrize(
    "clase", ["pii_identifier", "pii_contact", "pii_sensitive", "financial", "health"]
)
def test_tag_ir_quita_el_default_de_un_campo_ya_clasificado_aunque_el_nombre_no_lo_diga(
    clase: str, almacenamiento: str
) -> None:
    # `plain` es una combinación inconsistente que el IR de entrada puede traer: se quita igual.
    seguridad = {
        "classification": clase,
        "storage": almacenamiento,
        "searchable_hash": False,
        "arcop_exportable": True,
        "arcop_erasable": "purge",
    }
    etiquetado, avisos = tag_ir(_ir(_campo("xyz", security=seguridad, default="secreto-sintetico")))
    assert [a for a in avisos if "se quitó el default" in a] == [
        f"cosas.xyz: se quitó el default de un campo {clase}"
    ]
    assert "default" not in _campos(etiquetado)["xyz"]
    assert "secreto-sintetico" not in json.dumps(etiquetado)
    assert not [a for a in avisos if "secreto-sintetico" in a]


@pytest.mark.parametrize(
    "nombre",
    ["password", "password_hash", "contrasena", "client_secret", "remember_token", "api_key"],
)
def test_tag_ir_trata_una_credencial_como_interna_cifrada_y_le_quita_el_default(
    nombre: str,
) -> None:
    ir = _ir(_campo(nombre, length=255, unique=True, default="Abc123"))
    etiquetado, avisos = tag_ir(ir)
    campo = _campos(etiquetado)[nombre]
    assert campo["security"] == CREDENCIAL
    assert "default" not in campo
    assert "length" not in campo
    assert "unique" not in campo
    assert f"cosas.{nombre}: se quitó el default de un campo cifrado" in avisos
    assert "Abc123" not in json.dumps(etiquetado)
    assert not [a for a in avisos if "Abc123" in a]
    assert ir_errors(etiquetado) == []
    otra_vez, avisos2 = tag_ir(etiquetado)
    assert otra_vez == etiquetado
    assert avisos2 == []


def test_tag_ir_quita_el_default_de_un_campo_interno_cifrado_aunque_el_nombre_no_lo_diga() -> None:
    cifrado = {**PUBLICO, "classification": "internal", "storage": "encrypted_seguro"}
    etiquetado, avisos = tag_ir(_ir(_campo("xyz", security=cifrado, default="secreto-sintetico")))
    assert "default" not in _campos(etiquetado)["xyz"]
    assert [a for a in avisos if "se quitó el default" in a] == [
        "cosas.xyz: se quitó el default de un campo cifrado"
    ]


def test_tag_ir_deja_el_default_de_un_campo_publico_o_interno_en_claro() -> None:
    interno = {**PUBLICO, "classification": "internal"}
    etiquetado, avisos = tag_ir(
        _ir(
            _campo("canal", default="web"),
            _campo("codigo", security=interno, default="a1"),
            _campo("tokenizador", default="simple"),  # `token` dentro de otra palabra no cuenta
        )
    )
    campos = _campos(etiquetado)
    assert (campos["canal"]["default"], campos["codigo"]["default"]) == ("web", "a1")
    assert campos["tokenizador"]["default"] == "simple"
    assert campos["tokenizador"]["security"] == PUBLICO
    assert not [a for a in avisos if "se quitó el default" in a]


def test_tag_ir_no_cifra_una_fk_ni_una_primaria_con_nombre_de_credencial() -> None:
    interno = {**PUBLICO, "classification": "internal"}
    ir = _ir(_campo("api_key_id", "string", security=interno))
    ir["entities"][0]["relations"] = [
        {"type": "belongsTo", "target": "ApiKey", "foreign_key": "api_key_id"}
    ]
    etiquetado, _ = tag_ir(ir)
    assert _campos(etiquetado)["api_key_id"]["security"]["storage"] == "plain"
    primaria = _ir()
    primaria["entities"][0]["fields"][0]["name"] = "token"
    primaria["entities"][0]["fields"][0]["type"] = "string"
    etiquetado2, _ = tag_ir(primaria)  # no lanza pii_en_primaria
    assert _campos(etiquetado2)["token"]["security"]["storage"] == "plain"


def test_tag_ir_no_cifra_por_nombre_un_campo_que_no_es_texto() -> None:
    etiquetado, avisos = tag_ir(
        _ir(
            _campo("password_changed_at", "datetime"),
            _campo("api_key_enabled", "boolean", default=False),
            _campo("token_count", "int", default=0),
        )
    )
    campos = _campos(etiquetado)
    for nombre in ("password_changed_at", "api_key_enabled", "token_count"):
        assert campos[nombre]["security"] == PUBLICO, nombre
    assert campos["api_key_enabled"]["default"] is False
    assert campos["token_count"]["default"] == 0
    assert not [a for a in avisos if "se quitó el default" in a]
```

(r5, objeción 1 de las críticas Opus 1 y 2: estos dos tests de caracterización **pasan hoy** —sin el cambio de B3 no se
cifra nada por nombre— y deben seguir pasando después de B3. El rojo de la Tarea 3 sigue en 19 fallos; pasan 3: el de
campo público/interno en claro y estos dos.)

**Rojo:**
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 3 --rojo '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_defaults_pii.py'`

(Medido el 6-dic y re-medido el 9-dic para la r4, con `verificar.sh`, en una copia aparte de `a1d8e040` con la Tarea 2
aplicada: fallan 19 tests —el del sintetizador, el de
`tag_ir` por nombre, los 10 de clase ya clasificada (cifrada y `plain`), los 6 de credencial por nombre y el de campo
`internal` cifrado—; el de campo público/interno en claro (con `tokenizador`) pasa y queda como caracterización: no se
quitan defaults de datos no personales y `token` dentro de otra palabra no cuenta.)

**Fase B: código.** Aplicar exactamente estas ediciones (si algún bloque «antes» no aparece literal, `bloqueo.md` y
PARA; son estables en `a1d8e040`, que no toca este archivo):

B1. En `data-py/src/hefesto_data/importer/security_tagger.py`:

Antes (debe aparecer literal, una sola vez):

```python
    Rule((("direccion",), ("domicilio",), ("address",), ("calle",)), "pii_contact", False, "purge"),
)
```

Después:

```python
    Rule((("direccion",), ("domicilio",), ("address",), ("calle",)), "pii_contact", False, "purge"),
)
# Credenciales. El IR v1 no tiene clase `credential` (`schemas/ir/modulo-ir-v1.schema.json`):
# van como `internal` cifrado, fuera de la exportación ARCOP y sin default.
CREDENTIAL_SEQUENCES: tuple[tuple[str, ...], ...] = (
    ("password",),
    ("passwd",),
    ("contrasena",),
    ("secret",),
    ("secreto",),
    ("token",),
    ("api", "key"),
    ("apikey",),
)
CREDENTIAL: dict[str, Any] = {
    "classification": "internal",
    "storage": "encrypted_seguro",
    "searchable_hash": False,
    "arcop_exportable": False,
    "arcop_erasable": "purge",
}
```

B2. En `data-py/src/hefesto_data/importer/security_tagger.py`:

Antes (debe aparecer literal, una sola vez):

```python
def harden(current: dict[str, Any], proposed: dict[str, Any]) -> dict[str, Any]:
```

Después:

```python
def is_credential(field_name: str) -> bool:
    found = tokens(field_name)
    return any(_contains(found, seq) for seq in CREDENTIAL_SEQUENCES)


def harden(current: dict[str, Any], proposed: dict[str, Any]) -> dict[str, Any]:
```

B3. En `data-py/src/hefesto_data/importer/security_tagger.py`:

Antes (debe aparecer literal, una sola vez):

```python
            if field["security"]["storage"] != "encrypted_seguro":
                continue
```

Después:

```python
            # Solo texto: `password_changed_at` (datetime) o `api_key_enabled` (boolean) no
            # son credenciales. Una FK o una primaria con nombre de credencial tampoco se
            # cifra: la relación se apoya en esa columna y una primaria cifrada abortaría la
            # importación.
            if (
                is_credential(field["name"])
                and field["type"] in TEXT_TYPES
                and field.get("primary") is not True
                and not any(
                    r["type"] == "belongsTo" and r["foreign_key"] == field["name"]
                    for r in entity.get("relations", [])
                )
            ):
                field["security"] = harden(field["security"], CREDENTIAL)
            security = field["security"]
            sensitive = security["classification"] not in ("public", "internal")
            # Un default de un dato personal o cifrado es un dato real: no se escribe en el IR.
            if "default" in field and (sensitive or security["storage"] == "encrypted_seguro"):
                del field["default"]
                kind = security["classification"] if sensitive else "cifrado"
                warnings.append(
                    f"{entity['table']}.{field['name']}: se quitó el default de un campo {kind}"
                )
            if security["storage"] != "encrypted_seguro":
                continue
```

Después: `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer tests/importer` (con el código de arriba
no debe cambiar nada).

**Commit:**
`git -c core.fsmonitor=false add -- data-py/tests/importer/test_importer_defaults_pii.py`
y después
`git -c core.fsmonitor=false commit -m "fix(import): el etiquetador trata las credenciales como internas cifradas y quita el default de los campos personales, cifrados o credenciales" --only -- data-py/src/hefesto_data/importer/security_tagger.py data-py/tests/importer/test_importer_defaults_pii.py`
(`--only` no acepta archivos que git no conoce: por eso el `add` del test nuevo va antes).

**Verdes (después del commit):**
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 3 '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_defaults_pii.py tests/importer/test_importer_security_tagger.py tests/importer/test_importer_synthesizer.py tests/importer/test_importer_overlay.py tests/importer/test_importer_scanner_openapi.py tests/importer/test_importer_ir_validation.py'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 3 '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q tests/importer'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 3 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 3 '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 3 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 3 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/security_tagger.py data-py/tests/importer/test_importer_defaults_pii.py "'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 3 '! git diff HEAD~1 HEAD | grep -E "^\+.*(type: ignore|noqa|nosec)"'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 3 '~/bin/carga-segura i141-pest-todo -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: UV_OFFLINE=1 vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ImportadorUniversalTest.php tests/Generador/Importador'` (r5, objeción 2: la suite PHP corre
  mientras este commit es HEAD; si falla, NO se modifica la política del etiquetador ni los tests para que pase:
  `bloqueo.md` con la salida y PARA; la corrección la decide el arquitecto).

**Criterios de aceptación**
- Con `rut.default = "11111111-1"`, `nombre.default = "Juan Perez"` y `password.default = "Abc123"` (datos sintéticos)
  el IR de `synthesize()` no trae `default` en esos campos ni esas cadenas en ningún lugar del JSON serializado;
  tampoco en `sueldo` (financiero) ni `diagnostico` (salud). Un default de un campo público (`estado = "activo"`,
  `cupos = 3`) se conserva.
- Un campo cuyo nombre contiene el token `password`, `passwd`, `contrasena`, `secret`, `secreto`, `token`, `apikey` o la
  secuencia `api` + `key` queda con `security` = `internal` / `encrypted_seguro` / `searchable_hash=false` /
  `arcop_exportable=false` / `arcop_erasable=purge`, sin `default`, sin `unique` ni `length` (regla de cifrado que ya
  existe), y el IR pasa `ir_errors` (mismo esquema que lee `ValidadorIr` de PHP). `tokenizador` no es credencial.
- `tag_ir` quita el default de todo campo clasificado fuera de `public`/`internal` aunque el nombre no lo delate (las
  cinco clases personales, cifradas y también `plain`) y de todo campo cifrado (`internal` + `encrypted_seguro`); no
  muta la entrada y es idempotente; el aviso nombra `tabla.campo` y la clase (o `cifrado`), nunca el valor.
- Una FK (`belongsTo` con `foreign_key` igual al campo) o una clave primaria con tipo `string` y nombre de credencial
  (`api_key_id`, `token`) NO se cifra por nombre: queda `storage: plain` y `tag_ir` no lanza `pii_en_primaria`
  (`test_tag_ir_no_cifra_una_fk_ni_una_primaria_con_nombre_de_credencial`).
- Solo los campos `string`/`text` (`TEXT_TYPES`) se tratan como credencial por nombre: `password_changed_at`
  (datetime), `api_key_enabled` (boolean, default `False`) y `token_count` (int, default `0`) quedan `public` con su
  default (`test_tag_ir_no_cifra_por_nombre_un_campo_que_no_es_texto`).
- El IR resultante sigue pasando `ir_errors` y los dorados no cambian.
- La suite PHP del importador (`tests/Generador/ImportadorUniversalTest.php tests/Generador/Importador`) queda verde
  con el commit de esta tarea como HEAD.

## Tarea 4: el presupuesto de enums cuenta también los caracteres expandidos (objeción 1 de la crítica r2)

Tarea nueva y commit propio porque cambia `check_enum_budget`, que ya está commiteado en la Tarea 1 (`a1d8e040`): no se
reescribe ese commit.

**Rutas permitidas (y solo estas):**
- `data-py/src/hefesto_data/importer/ir_validation.py`
- `data-py/src/hefesto_data/importer/synthesizer.py`
- `data-py/tests/importer/test_importer_enums_caracteres.py` (nuevo)

**Fase A: tests.** Crear `data-py/tests/importer/test_importer_enums_caracteres.py` con exactamente esto:

```python
"""synthesize() y POST /importer/v1/extract-ir acotan los caracteres de enum expandidos.

El tope de 100 000 valores no basta: un solo valor muy largo, referenciado por muchas columnas,
se normaliza una vez por columna. Se cuentan también los caracteres, antes de copiar nada.
"""

import json
from typing import Any

import pytest
from fastapi.testclient import TestClient
from importer_resumenes import col, resumen, tabla

from hefesto_data.errors import PipelineError
from hefesto_data.importer import synthesizer as sintetizador
from hefesto_data.importer.api import create_app
from hefesto_data.importer.synthesizer import synthesize

# Literal a propósito: el rojo falla por el comportamiento, no por un import que aún no existe.
TOPE_CARACTERES = 2_000_000
TOKEN = "token-de-prueba-123"
URL = "/importer/v1/extract-ir"


def _compartido(valor: str, columnas: int) -> dict[str, Any]:
    """Un enum de un solo valor, referenciado por tipo desde `columnas` columnas."""
    campos = [col(f"c{i}", "estado") for i in range(columnas)]
    return resumen(
        tabla("cosas", col("id", "int", primary=True), *campos), enums={"estado": [valor]}
    )


def _en_linea(valor: str, columnas: int) -> dict[str, Any]:
    """El mismo valor escrito dentro de cada columna (`enum_values`)."""
    campos = [col(f"c{i}", "enum", enum_values=[valor]) for i in range(columnas)]
    return resumen(tabla("cosas", col("id", "int", primary=True), *campos))


def _claves_con_mayusculas(valor: str, columnas: int) -> dict[str, Any]:
    """`Estado` (largo) y `estado` (corto): el sintetizador resuelve la clave exacta primero."""
    campos = [col(f"c{i}", "Estado") for i in range(columnas)]
    enums = {"Estado": [valor], "estado": ["a"]}
    return resumen(tabla("cosas", col("id", "int", primary=True), *campos), enums=enums)


@pytest.mark.parametrize(
    "construir",
    [_compartido, _en_linea, _claves_con_mayusculas],
    ids=["compartido", "en_linea", "claves_con_mayusculas"],
)
def test_synthesize_rechaza_un_valor_de_enum_largo_amplificado_antes_de_normalizarlo(
    construir: Any, monkeypatch: pytest.MonkeyPatch
) -> None:
    def no_debe_llamarse(*args: Any, **kwargs: Any) -> Any:
        raise AssertionError("el presupuesto tenía que cortar antes de copiar o normalizar")

    monkeypatch.setattr(sintetizador, "_Synth", no_debe_llamarse)
    monkeypatch.setattr(sintetizador, "_enum_values", no_debe_llamarse)
    monkeypatch.setattr(sintetizador, "enum_value", no_debe_llamarse)
    # 25 valores en total (muy por debajo del tope de valores) y 2 500 000 caracteres.
    with pytest.raises(PipelineError) as error:
        synthesize(construir("x" * 100_000, 25), slug="cosas")
    assert error.value.code == "resumen_excesivo"
    assert str(TOPE_CARACTERES) in error.value.message
    assert "xxxx" not in error.value.message


def test_synthesize_acepta_el_tope_exacto_de_caracteres_y_rechaza_uno_mas() -> None:
    ir, _ = synthesize(_compartido("x" * 20_000, 100), slug="cosas")  # 2 000 000 = el tope
    assert len([c for c in ir["entities"][0]["fields"] if c["type"] == "enum"]) == 100
    with pytest.raises(PipelineError) as error:
        synthesize(_compartido("x" * 20_001, 100), slug="cosas")
    assert error.value.code == "resumen_excesivo"


def _cliente(monkeypatch: pytest.MonkeyPatch) -> TestClient:
    monkeypatch.setenv("HEFESTO_IMPORTER_TOKEN", TOKEN)
    monkeypatch.delenv("HEFESTO_IMPORTER_LLM", raising=False)
    return TestClient(create_app())


def test_extract_ir_responde_422_ante_un_valor_de_enum_largo_amplificado(
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    cuerpo = {"resumen": _compartido("x" * 1_000_000, 3), "slug": "cosas"}
    assert len(json.dumps(cuerpo)) < 2 * 1024 * 1024
    respuesta = _cliente(monkeypatch).post(
        URL, json=cuerpo, headers={"Authorization": f"Bearer {TOKEN}"}
    )
    assert respuesta.status_code == 422
    assert respuesta.json()["error"]["code"] == "resumen_excesivo"
    assert "xxxx" not in respuesta.text
```

**Rojo:**
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 4 --rojo '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_enums_caracteres.py'`

(Medido el 6-dic y re-medido el 9-dic para la r4, con `verificar.sh`, en una copia aparte de `a1d8e040` con las
Tareas 2 y 3 aplicadas: el archivo se recolecta (no importa
la constante nueva) y fallan los 5 tests —los 3 de rechazo con el `AssertionError` del `monkeypatch` (el sintetizador
llega a construirse porque 25 valores pasan el tope de valores), el del tope exacto con `DID NOT RAISE` al pasar de
2.000.000 caracteres, y el HTTP, que responde 200 en vez de 422—.)

**Fase B: código.** Aplicar exactamente estas ediciones (si algún bloque «antes» no aparece literal, `bloqueo.md` y PARA;
los bloques son los que dejó el commit de la Tarea 1):

B1. En `data-py/src/hefesto_data/importer/ir_validation.py`:

Antes (debe aparecer literal, una sola vez):

```python
# Valores de enum que un resumen puede expandir (una vez por columna que los referencia).
MAX_ENUM_VALUES_TOTAL = 100_000
```

Después:

```python
# Valores de enum que un resumen puede expandir (una vez por columna que los referencia).
MAX_ENUM_VALUES_TOTAL = 100_000
# Caracteres de esos valores expandidos: un solo valor muy largo también se normaliza por columna.
MAX_ENUM_CHARS_TOTAL = 2_000_000
```

B2. En `data-py/src/hefesto_data/importer/synthesizer.py`:

Antes (debe aparecer literal, una sola vez):

```python
from hefesto_data.importer.ir_validation import (
    MAX_ENUM_VALUES_TOTAL,
```

Después:

```python
from hefesto_data.importer.ir_validation import (
    MAX_ENUM_CHARS_TOTAL,
    MAX_ENUM_VALUES_TOTAL,
```

B3. En `data-py/src/hefesto_data/importer/synthesizer.py`:

Antes (debe aparecer literal, una sola vez):

```python
    total = 0
    for table in resumen["tables"]:
        for column in table["columns"]:
            raw = _enum_ref(column, resumen["enums"])
            total += 0 if raw is None else len(raw)
            if total > MAX_ENUM_VALUES_TOTAL:
                raise PipelineError(
                    "resumen_excesivo",
                    f"el resumen expande más de {MAX_ENUM_VALUES_TOTAL} valores de enum",
                )
```

Después:

```python
    total = 0
    chars = 0
    for table in resumen["tables"]:
        for column in table["columns"]:
            raw = _enum_ref(column, resumen["enums"])
            if raw is None:
                continue
            total += len(raw)
            if total > MAX_ENUM_VALUES_TOTAL:
                raise PipelineError(
                    "resumen_excesivo",
                    f"el resumen expande más de {MAX_ENUM_VALUES_TOTAL} valores de enum",
                )
            # Acotado por el tope de valores: se mide la longitud, no se normaliza nada.
            chars += sum(len(value) for value in raw)
            if chars > MAX_ENUM_CHARS_TOTAL:
                raise PipelineError(
                    "resumen_excesivo",
                    f"el resumen expande más de {MAX_ENUM_CHARS_TOTAL} caracteres de enum",
                )
```

Después: `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer tests/importer` (con el código de arriba
no debe cambiar nada).

**Commit:**
`git -c core.fsmonitor=false add -- data-py/tests/importer/test_importer_enums_caracteres.py`
y después
`git -c core.fsmonitor=false commit -m "fix(import): synthesize() y POST /extract-ir acotan también los caracteres de enum expandidos (422 resumen_excesivo)" --only -- data-py/src/hefesto_data/importer/ir_validation.py data-py/src/hefesto_data/importer/synthesizer.py data-py/tests/importer/test_importer_enums_caracteres.py`
(`--only` no acepta archivos que git no conoce: por eso el `add` del test nuevo va antes).

**Verdes (después del commit):**
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 4 '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_enums_caracteres.py tests/importer/test_importer_enums_presupuesto.py tests/importer/test_importer_endurecimiento_enums.py tests/importer/test_importer_synthesizer.py tests/importer/test_importer_api.py tests/importer/test_cli_import_ir.py'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 4 '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q tests/importer'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 4 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 4 '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 4 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 4 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/ir_validation.py data-py/src/hefesto_data/importer/synthesizer.py data-py/tests/importer/test_importer_enums_caracteres.py "'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 4 '! git diff HEAD~1 HEAD | grep -E "^\+.*(type: ignore|noqa|nosec)"'`

**Criterios de aceptación**
- `synthesize()` rechaza con `PipelineError` código `resumen_excesivo` un resumen cuyos valores de enum, sumados por
  columna que los referencia, superan 2.000.000 caracteres aunque tenga pocos valores (por tipo compartido, en línea o
  con claves que solo difieren en mayúsculas), antes de construir el sintetizador, copiar una lista o llamar a
  `enum_value` (test con `monkeypatch`); exactamente 2.000.000 se acepta.
- `POST /importer/v1/extract-ir` con un cuerpo menor a 2 MiB (un valor de 1.000.000 de caracteres en 3 columnas)
  responde 422 `resumen_excesivo` sin el valor en la respuesta.
- El tope de 100.000 valores de la Tarea 1 sigue igual (`test_importer_enums_presupuesto.py` en verde) y el mensaje
  nombra el tope, nunca los valores.

## Tarea 5: un campo OpenAPI con `format: password` es una credencial aunque su nombre no lo diga (objeción 1 de la crítica r3)

Tarea nueva y commit propio (Diagnóstico O3c): depende de `CREDENTIAL` y del filtro de defaults de la Tarea 3, y edita
`parsers/openapi.py` y `synthesizer.py` después de las Tareas 2 y 4.

**Rutas permitidas (y solo estas):**
- `data-py/src/hefesto_data/importer/parsers/openapi.py`
- `data-py/src/hefesto_data/importer/synthesizer.py`
- `data-py/tests/importer/test_importer_openapi.py` (una sola línea, la de A2: fija el comportamiento viejo que esta
  tarea cambia a propósito)
- `data-py/tests/importer/test_importer_credencial_formato.py` (nuevo)

**Fase A: tests.**

A1. Crear `data-py/tests/importer/test_importer_credencial_formato.py` con exactamente esto:

```python
"""Un campo OpenAPI con `format: password` es una credencial aunque su nombre no lo diga.

El parser lo marca en el resumen con `raw_type: "password"` (el mismo mecanismo que ya lleva
`email` o `uuid`) y nunca copia su default; el sintetizador le aplica la política de credencial
(`internal` cifrado, sin ARCOP) y `tag_ir` le quita default, `unique` y `length`.
"""

import json
from pathlib import Path, PurePosixPath
from typing import Any

import pytest
from importer_resumenes import col, fk, resumen, tabla

from hefesto_data.importer.ir_validation import ir_errors
from hefesto_data.importer.parsers.openapi import OPENAPI
from hefesto_data.importer.scanner import scan
from hefesto_data.importer.summary import dumps_resumen
from hefesto_data.importer.synthesizer import synthesize

# El IR v1 no tiene clase `credential`: una credencial va como `internal` cifrada y sin ARCOP.
CREDENCIAL = {
    "classification": "internal",
    "storage": "encrypted_seguro",
    "searchable_hash": False,
    "arcop_exportable": False,
    "arcop_erasable": "purge",
}
SECRETO = "Abc123"  # dato sintético

OPENAPI_3 = json.dumps(
    {
        "openapi": "3.0.3",
        "components": {
            "schemas": {
                "Cuenta": {
                    "type": "object",
                    "required": ["id", "auth"],
                    "properties": {
                        "id": {"type": "string", "format": "uuid"},
                        "auth": {"type": "string", "format": "password", "default": SECRETO},
                        "canal": {"type": "string", "default": "web"},
                    },
                }
            }
        },
    }
)
SWAGGER_2 = f"""swagger: "2.0"
definitions:
  Cuenta:
    type: object
    required: [id, auth]
    properties:
      id: {{type: string, format: uuid}}
      auth: {{type: string, format: password, default: {SECRETO}}}
      canal: {{type: string, default: web}}
"""


def _campos(ir: dict[str, Any]) -> dict[str, dict[str, Any]]:
    return {f["name"]: f for f in ir["entities"][0]["fields"]}


@pytest.mark.parametrize(
    ("archivo", "texto"),
    [("openapi.json", OPENAPI_3), ("swagger.yaml", SWAGGER_2)],
    ids=["openapi3_json", "swagger2_yaml"],
)
def test_un_campo_format_password_sale_como_credencial_sin_default_de_punta_a_punta(
    tmp_path: Path, archivo: str, texto: str
) -> None:
    (tmp_path / archivo).write_text(texto, encoding="utf-8")
    resumen_escaneado = scan(tmp_path)
    columnas = {c["name"]: c for c in resumen_escaneado["tables"][0]["columns"]}
    assert columnas["auth"]["raw_type"] == "password"
    assert columnas["auth"]["default"] is None
    ir, avisos = synthesize(resumen_escaneado, slug="cuentas")
    campos = _campos(ir)
    assert campos["auth"]["type"] == "string"
    assert campos["auth"]["security"] == CREDENCIAL
    assert "default" not in campos["auth"]
    assert campos["canal"]["default"] == "web"  # un default público se conserva
    assert ir_errors(ir) == []
    # Ningún artefacto emitido lleva el secreto: ni el resumen de `import-scan`, ni el IR de
    # `import-ir` (`modulo.ir.json`), ni los avisos.
    assert SECRETO not in dumps_resumen(resumen_escaneado)
    assert SECRETO not in json.dumps(ir, ensure_ascii=False)
    assert not [a for a in avisos if SECRETO in a]


def test_un_resumen_con_raw_type_password_y_default_no_lo_deja_en_el_ir() -> None:
    # POST /importer/v1/extract-ir recibe el resumen del cliente: el default puede venir igual.
    entrada = resumen(
        tabla(
            "cuentas",
            col("id", "uuid", primary=True),
            col("auth", "password", default=SECRETO, unique=True, length=255),
        )
    )
    ir, avisos = synthesize(entrada, slug="cuentas")
    auth = _campos(ir)["auth"]
    assert auth["type"] == "string"
    assert auth["security"] == CREDENCIAL
    assert "default" not in auth
    assert "unique" not in auth
    assert "length" not in auth
    assert "cuentas.auth: se quitó el default de un campo cifrado" in avisos
    assert not [a for a in avisos if "tipo desconocido" in a]
    assert SECRETO not in json.dumps(ir, ensure_ascii=False)
    assert not [a for a in avisos if SECRETO in a]
    assert ir_errors(ir) == []


def test_el_parser_no_convierte_en_enum_un_campo_format_password() -> None:
    texto = json.dumps(
        {
            "openapi": "3.0.3",
            "components": {
                "schemas": {
                    "Cuenta": {
                        "type": "object",
                        "properties": {
                            "id": {"type": "integer"},
                            "pin": {"type": "string", "format": "password", "enum": ["1234"]},
                        },
                    }
                }
            },
        }
    )
    resultado = OPENAPI.parse(PurePosixPath("openapi.json"), texto)
    pin = {c["name"]: c for c in resultado.tables[0]["columns"]}["pin"]
    assert (pin["raw_type"], pin["enum_values"], pin["default"]) == ("password", None, None)
    assert resultado.enums == {}


def test_una_primaria_o_fk_con_raw_type_password_no_se_cifra() -> None:
    entrada = resumen(
        tabla("duenos", col("id", "password", primary=True)),
        tabla(
            "cuentas",
            col("id", "uuid", primary=True),
            col("dueno_id", "password"),
            fks=[fk("dueno_id", "duenos")],
        ),
    )
    ir, _ = synthesize(entrada, slug="cuentas")  # no lanza pii_en_primaria
    por_tabla = {e["table"]: {f["name"]: f for f in e["fields"]} for e in ir["entities"]}
    assert por_tabla["duenos"]["id"]["security"]["storage"] == "plain"
    assert por_tabla["cuentas"]["dueno_id"]["security"]["storage"] == "plain"
    assert ir_errors(ir) == []


def test_un_id_format_password_sigue_siendo_tabla_y_no_se_cifra(tmp_path: Path) -> None:
    llave = {"type": "object", "properties": {"id": {"type": "string", "format": "password"}}}
    uso = {
        "type": "object",
        "required": ["id", "llave"],
        "properties": {
            "id": {"type": "integer"},
            "llave": {"$ref": "#/components/schemas/Llave"},
        },
    }
    esquemas = {"Llave": llave, "Uso": uso}
    texto = json.dumps({"openapi": "3.0.3", "components": {"schemas": esquemas}})
    (tmp_path / "openapi.json").write_text(texto, encoding="utf-8")
    ir, _ = synthesize(scan(tmp_path), slug="llaves")
    assert len(ir["entities"]) == 2  # `Llave` sigue siendo tabla
    primarias = [f for e in ir["entities"] for f in e["fields"] if f.get("primary") is True]
    assert len(primarias) == 2
    assert all(f["security"]["storage"] == "plain" for f in primarias)
    fks = [f for e in ir["entities"] for f in e["fields"] if f["name"] == "llave_id"]
    assert len(fks) == 1
    assert fks[0]["security"]["storage"] == "plain"
    assert ir_errors(ir) == []
```

A2. En `data-py/tests/importer/test_importer_openapi.py` (la única línea que se toca de ese archivo):

Antes (debe aparecer literal, una sola vez):

```python
        ({"type": "string", "format": "password"}, "string", {}),
```

Después:

```python
        ({"type": "string", "format": "password"}, "password", {}),
```

**Rojo:**
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 5 --rojo '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_credencial_formato.py tests/importer/test_importer_openapi.py'`

(Esperado: fallan exactamente 5 tests y el resto de `test_importer_openapi.py` pasa; pasan los demás tests de
`test_importer_credencial_formato.py`, incluidos `test_una_primaria_o_fk_con_raw_type_password_no_se_cifra`, que es
caracterización y debe fallar si se quita la guarda de B6, y `test_un_id_format_password_sigue_siendo_tabla_y_no_se_cifra`,
que pasa hoy porque `format: password` todavía sale `raw_type: "string"` (`openapi.py:49`) y debe fallar si se aplica
B1 sin B1b. El conteo de rojos sigue en 5. Los dos de punta a punta
(`openapi3_json`, `swagger2_yaml`) en `raw_type == "password"`, porque hoy sale `"string"`; el de resumen directo en
`type == "string"`, porque hoy `password` es un tipo desconocido y sale `text`, público y con el default; el del parser
con `enum` en la tupla, porque hoy sale `("enum", ["1234"], None)`; y el parámetro `esquema7-password-extra7` de
`test_tipos_normalizados`, que esperaba `"string"`. Las causas de los cuatro primeros están reproducidas el 9-dic en la
copia con las Tareas 1 a 4 (Diagnóstico O3c). El conteo NO se midió con `verificar.sh`: el hook del arquitecto
(`ARQUITECTO_ESTRICTO`) bloqueó la escritura de este archivo de test en la copia. Si el conteo real es otro, el
constructor escribe `bloqueo.md` y PARA.)

**Fase B: código.** Aplicar exactamente estas ediciones (si algún bloque «antes» no aparece literal, `bloqueo.md` y PARA;
comprobado el 9-dic que cada uno aparece una vez sobre `a1d8e040` con las Tareas 2, 3 y 4 aplicadas):

B1. En `data-py/src/hefesto_data/importer/parsers/openapi.py`:

Antes (debe aparecer literal, una sola vez):

```python
_STRING_FORMATS = {"uuid": "uuid", "email": "email", "date": "date", "date-time": "datetime"}
```

Después:

```python
# `format: password` viaja como `raw_type: "password"`: el sintetizador lo trata como credencial.
_STRING_FORMATS = {
    "uuid": "uuid",
    "email": "email",
    "date": "date",
    "date-time": "datetime",
    "password": "password",
}
```

B1b. En `data-py/src/hefesto_data/importer/parsers/openapi.py` (crítica r5, ronda 5, objeción 3: sin esto, un
esquema cuyo `id` tiene `format: password` deja de ser tabla tras B1, porque `:320` descarta todo `id` cuyo
`raw_type` no esté en `_ID_TYPES`, y se pierden la entidad y las FK que apuntan a ella):

Antes (debe aparecer literal, una sola vez):

```python
_ID_TYPES = frozenset({"uuid", "int", "bigint", "string"})
```

Después:

```python
_ID_TYPES = frozenset({"uuid", "int", "bigint", "string", "password"})
```

B2. En `data-py/src/hefesto_data/importer/parsers/openapi.py`:

Antes (debe aparecer literal, una sola vez):

```python
        if (
            kind == "string"
            and isinstance(values, list)
```

Después:

```python
        if (
            kind == "string"
            and result.raw_type != "password"  # los valores serían contraseñas admitidas
            and isinstance(values, list)
```

B3. En `data-py/src/hefesto_data/importer/parsers/openapi.py`:

Antes (debe aparecer literal, una sola vez):

```python
        if result.raw_type != "json" and (
```

Después:

```python
        # El default de una credencial no entra al resumen (ni a la salida de `import-scan`).
        if result.raw_type not in ("json", "password") and (
```

B4. En `data-py/src/hefesto_data/importer/synthesizer.py`:

Antes (debe aparecer literal, una sola vez):

```python
from hefesto_data.importer.security_tagger import singular, tag_ir
```

Después:

```python
from hefesto_data.importer.security_tagger import CREDENTIAL, singular, tag_ir
```

B5. En `data-py/src/hefesto_data/importer/synthesizer.py`:

Antes (debe aparecer literal, una sola vez):

```python
    "enum": "enum",
}
```

Después:

```python
    "enum": "enum",
    "password": "string",  # `format: password` de OpenAPI: credencial (ver `_field`)
}
```

B6. En `data-py/src/hefesto_data/importer/synthesizer.py`:

Antes (debe aparecer literal, una sola vez):

```python
        internal = column["name"] in fk_columns or column["name"] == tenant
        field["security"] = {**PUBLIC, "classification": "internal" if internal else "public"}
        return field
```

Después:

```python
        internal = column["name"] in fk_columns or column["name"] == tenant
        field["security"] = {**PUBLIC, "classification": "internal" if internal else "public"}
        if raw == "password" and kind != "enum" and not column["primary"] and not internal:
            # Credencial por formato aunque el nombre no la delate: la misma política que por
            # nombre; `tag_ir` le quita el default, `unique` y `length` al verla cifrada.
            field["security"] = dict(CREDENTIAL)
        return field
```

Después: `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer tests/importer` (con el código de arriba
no debe cambiar nada).

**Commit:**
`git -c core.fsmonitor=false add -- data-py/tests/importer/test_importer_credencial_formato.py`
y después
`git -c core.fsmonitor=false commit -m "fix(import): un campo OpenAPI con format: password sale como credencial cifrada y sin default aunque su nombre no lo diga" --only -- data-py/src/hefesto_data/importer/parsers/openapi.py data-py/src/hefesto_data/importer/synthesizer.py data-py/tests/importer/test_importer_credencial_formato.py data-py/tests/importer/test_importer_openapi.py`
(`--only` no acepta archivos que git no conoce: por eso el `add` del test nuevo va antes).

**Verdes (después del commit):**
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 5 '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_credencial_formato.py tests/importer/test_importer_openapi.py tests/importer/test_importer_openapi_endurecimiento.py tests/importer/test_importer_scanner_openapi.py tests/importer/test_importer_defaults_pii.py tests/importer/test_importer_security_tagger.py tests/importer/test_importer_synthesizer.py tests/importer/test_importer_api.py tests/importer/test_cli_import_ir.py'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 5 '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q tests/importer'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 5 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 5 '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 5 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 5 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/parsers/openapi.py data-py/src/hefesto_data/importer/synthesizer.py data-py/tests/importer/test_importer_credencial_formato.py data-py/tests/importer/test_importer_openapi.py "'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 5 'test "$(git diff HEAD~1 HEAD -- data-py/tests/importer/test_importer_openapi.py | grep -cE "^[-+][^-+]")" = 2'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 5 '! git diff HEAD~1 HEAD | grep -E "^\+.*(type: ignore|noqa|nosec)"'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 5 '~/bin/carga-segura i141-pest-todo -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: UV_OFFLINE=1 vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ImportadorUniversalTest.php tests/Generador/Importador'` (r5, objeción 2: misma razón que en la
  Tarea 3; si falla, NO se modifica la política ni los tests para que pase: `bloqueo.md` con la salida y PARA).

(El verde focal y el de `tests/importer` NO se midieron con `verificar.sh` por el mismo bloqueo del hook: ver el Rojo.)

**Criterios de aceptación**
- Un OpenAPI 3 (JSON) o Swagger 2 (YAML) con `auth: {type: string, format: password, default: Abc123}`: el resumen de
  `scan()` trae `raw_type: "password"` y `default: null`; el IR de `synthesize()` trae `auth` como `string` con
  `security` = `internal` / `encrypted_seguro` / `searchable_hash=false` / `arcop_exportable=false` /
  `arcop_erasable=purge` y sin `default`; `Abc123` no aparece en `dumps_resumen` (salida de `import-scan`), en el JSON
  del IR (`modulo.ir.json`) ni en los avisos; el IR pasa `ir_errors`. Un default público del mismo esquema (`canal`)
  se conserva.
- Un resumen que llega directo (POST /extract-ir) con `raw_type: "password"`, default, `unique` y `length` sale con la
  misma política, sin default, `unique` ni `length`, con el aviso `cuentas.auth: se quitó el default de un campo
  cifrado` y sin el aviso de tipo desconocido.
- `format: password` con `enum` no se convierte en `enum` ni registra el enum.
- Una columna primaria, FK o clave de tenant con `format: password` no recibe `CREDENTIAL` en el sintetizador (B6).
- Una columna `raw_type: "password"` que el sintetizador resuelve como `enum` (POST /extract-ir con un enum llamado
  `password`; `_enum_values` corre antes que `TYPE_MAP`, `synthesizer.py:386-387`) no recibe `CREDENTIAL` (guarda
  `kind != "enum"` de B6): un campo cifrado con `values` en claro sería incoherente. Queda `enum` público (ver
  «Fuera de alcance», colisión de nombres).
- Los dorados (`tests/importer/esperados`) no cambian; de `test_importer_openapi.py` cambia solo la línea de A2.

## Verificación final (después de las cinco tareas)

- `bash "$S/verificar.sh" i141-fix-importer-py-r5 final 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 final '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 final 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 final '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 final '~/bin/carga-segura i141-pest-todo -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: UV_OFFLINE=1 vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ImportadorUniversalTest.php tests/Generador/Importador'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 final 'red-team-fuzzer .'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 final 'universal-pattern-detector --with-semgrep .'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 final '! git log --format=%B 0b4644e4..HEAD | grep -iE "co-authored-by|generated with"'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 final 'test "$(git rev-list --count 0b4644e4..HEAD)" = 5 && test "$(git rev-parse HEAD~5)" = "$(git rev-parse 0b4644e4)" && test "$(git rev-parse HEAD~4)" = "$(git rev-parse a1d8e040)" && test "$(git log --format=%s -1 HEAD~4)" = "fix(import): synthesize() y POST /extract-ir acotan los valores de enum expandidos antes de copiarlos (422 resumen_excesivo)" && test "$(git log --format=%s -1 HEAD~3)" = "fix(import): un nullable junto a un ref de OpenAPI se conserva y el scanner abre OpenAPI.YAML y demás extensiones en mayúsculas" && test "$(git log --format=%s -1 HEAD~2)" = "fix(import): el etiquetador trata las credenciales como internas cifradas y quita el default de los campos personales, cifrados o credenciales" && test "$(git log --format=%s -1 HEAD~1)" = "fix(import): synthesize() y POST /extract-ir acotan también los caracteres de enum expandidos (422 resumen_excesivo)" && test "$(git log --format=%s -1 HEAD)" = "fix(import): un campo OpenAPI con format: password sale como credencial cifrada y sin default aunque su nombre no lo diga"'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r5 final 'test "$(git diff --name-only 0b4644e4 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/ir_validation.py data-py/src/hefesto_data/importer/parsers/openapi.py data-py/src/hefesto_data/importer/scanner.py data-py/src/hefesto_data/importer/security_tagger.py data-py/src/hefesto_data/importer/summary.py data-py/src/hefesto_data/importer/synthesizer.py data-py/tests/importer/test_importer_credencial_formato.py data-py/tests/importer/test_importer_defaults_pii.py data-py/tests/importer/test_importer_enums_caracteres.py data-py/tests/importer/test_importer_enums_presupuesto.py data-py/tests/importer/test_importer_openapi.py data-py/tests/importer/test_importer_openapi_endurecimiento.py "'`

Si un verde falla, se corrige dentro de las rutas permitidas de esa tarea y se ENMIENDA el commit de esa tarea
(`git -c core.fsmonitor=false commit --amend --no-edit --only -- <las rutas de la tarea>`, solo mientras ese commit sea
HEAD y no esté publicado; nunca `reset`; `a1d8e040` nunca se enmienda), de modo que al final haya exactamente
cinco commits. Si el commit con el fallo
ya no es HEAD, bloqueo.md y PARA. Después se repite su verde y la verificación final. Al terminar,
`bash /home/cesar/Dev/scripts/sesion soltar .`.

**Criterios de aceptación globales**
- Exactamente cinco commits (uno por tarea) sobre la base `0b4644e4` (`HEAD~5` al final y `HEAD~4` = `a1d8e040`,
  comprobado con `rev-list 0b4644e4..HEAD`), con los asuntos
  y la unión de rutas fijados por las dos últimas verificaciones finales, y cada uno con exactamente las rutas de su
  tarea (verde de rutas de cada tarea).
- La `verificacion.txt` del slug `i141-fix-importer-py-r5` tiene los rojos de las Tareas 2, 3, 4 y 5 con `exit` distinto de 0 (el de la Tarea 1
  está en la de la r1) y todos los verdes, de tarea (1 a 5) y `final`, con `exit=0`.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` salen con 0 (salida 1 = hallazgo alto, se
  corrige). No prueban ausencia de vulnerabilidades: son escáneres estáticos sobre el diff.

## Final remoto (lo corre el arquitecto después del push de `fix/i141-importer-py` y del PR a develop)

`export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash $S/verificar.sh i141-fix-importer-py-r5 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --intervalo 120'`
tiene que salir con 0.

## Sellado forzado (César, 10-dic)

El slug r5 lleva cinco rondas de crítica Opus (`i141-sellar1.log` a `i141-sellar5.log` en el scratchpad del
orquestador; la decisión de César del 10-dic permite hasta 5). Las cuatro objeciones de la quinta ronda se
**aplicaron todas** en esta pasada, así que no queda ninguna objeción abierta; se sella con `ARQ_CRITICA_PLAN=0`
solo porque no quedan rondas. El revisor Opus debe comprobarlas en el código construido:
1. E501 en el comentario de B3 (Tarea 3): reescrito en cuatro líneas ≤ 100 columnas; lo mide el verde
   `ruff check . && ruff format --check .` de la Tarea 3.
2. Corte de `verificar.sh` por timeout (lo que mató a la r1): regla de `timeout: 600000`, `run_in_background` para
   Pest y pytest completo, salida 65 → `bloqueo.md`, y Paso 0.3 que exige `BASH_MAX_TIMEOUT_MS` ≥ 1800000.
3. Tabla perdida con `id` `format: password`: B1b añade `"password"` a `_ID_TYPES` (`openapi.py:50`) y el test
   `test_un_id_format_password_sigue_siendo_tabla_y_no_se_cifra` lo fija (caracterización: pasa hoy, falla con B1 sin
   B1b). Corrección sobre la crítica: el rojo de la Tarea 5 sigue en 5, no 6, porque hoy `format: password` todavía
   no llega como `raw_type: "password"` (`openapi.py:49`) y el esquema ya es tabla.
4. Credencial por nombre no texto (`reset_token uuid`): declarada en «Fuera de alcance» como riesgo aceptado.
Riesgo residual (menor, no bloquea): el test nuevo de la objeción 3 no se ejecutó antes de sellar (lo arma el
constructor); si falla por la forma del IR y no por la guarda, la regla general («si un test del plan es
contradictorio… `bloqueo.md` y PARAR») lo detiene sin ajustar el test.

## Fuera de alcance

- **E2** (`validate_resumen()` y `dumps_resumen()` aceptan números no finitos, `summary.py:133-` y `:152-`; histórico,
  `0b4644e4`: `:130-` y `:149-`) y **O4** (el test
  «ajenos ni se abren ni cuentan» no prueba el límite de archivos, `test_importer_scanner_openapi.py:148`): son de
  severidad baja y van al carril de bajos.
- Cambiar `api.py` (el 422 sale del mapeo de `PipelineError` que ya existe), `overlay.py`, el esquema del resumen
  (añadir `maxItems` es un cambio de contrato) o el límite de 2 MiB.
- Reemplazar el presupuesto del escáner (`_presupuesto_enums` en `summary.py`) por la cuenta nueva: se queda como está
  (mismo tope, otra resolución de claves, probada con su propio test en `test_importer_endurecimiento_enums.py`).
- Redactar (en vez de quitar) los defaults personales o de credenciales.
- Agregar la clase `credential` al IR (esquema, `modulo-ir.tsp`, `Esquema::CLASIFICACIONES`, emisores): cambio de
  contrato; mientras tanto las credenciales van como `internal` cifrado (Diagnóstico O3b).
- (Sale de esta lista en la r4: `format: password` de OpenAPI ya se detecta, Tarea 5.) Lo que sigue fuera, con su
  motivo y como riesgo aceptado: las credenciales quedan protegidas cuando se reconocen por **nombre** (Tarea 3) o por
  **`format: password` de OpenAPI** (Tarea 5), no en general. Una credencial que no se delata por ninguna de las dos
  vías sale `public`:
  - pistas de modelo que los parsers no leen hoy: `$hidden` o el cast `'hashed'` de Eloquent (el parser de Laravel solo
    lee migraciones), `select: false` de TypeORM. Leerlas es un parser nuevo de modelos, no una línea;
  - `writeOnly: true` de OpenAPI: no es exclusivo de credenciales (también lo llevan campos de entrada comunes) y
    tratarlo como credencial cifraría y sacaría de ARCOP campos que no lo son;
  - un `format` con otra grafía (`Password`, `x-password`): los formatos de OpenAPI son sensibles a mayúsculas en todo
    el parser (`_STRING_FORMATS`), y la Tarea 5 sigue esa regla;
  - colisión de nombres: si el origen declara un enum con nombre `password`, `summary.py:63-71` (`_resolver_enums`, el escáner) convierte la
    columna `raw_type: "password"` en `enum` y pierde la marca. El default ya no llega (lo descarta el parser), pero el
    campo saldría `public`. Requiere un enum de componente llamado así; se acepta. Lo mismo por POST /extract-ir: un
    resumen con `enums: {"password": [...]}` y una columna `raw_type: "password"` sale `enum` público con sus valores
    (B6 no le da `CREDENTIAL` a un `enum`, guarda `kind != "enum"`); se acepta por la misma razón.
- Defaults de campos personales o de credenciales reconocidos por **nombre** siguen en el resumen de
  `scan()`/`import-scan` (solo se quitan del IR, en `tag_ir`, Tarea 3; el parser OpenAPI ya descarta el de
  `format: password`, Tarea 5). Riesgo aceptado: el resumen es un temporal que PHP escribe y pasa a `import-ir`
  (`generador/Consola/ComandoImport.php:165-174`, lo borra en el `finally`), su salida por `import-scan` la ve solo
  el operador que ya tiene el origen, y `llm_view` no envía defaults al LLM (`overlay.py:116-117`).
- Una credencial por nombre con tipo no texto (`uuid`, `json`; por ejemplo `reset_token uuid`) queda `public`/`plain`:
  la guarda `TEXT_TYPES` de B3 (Tarea 3) existe para no cifrar `password_changed_at` ni `api_key_enabled`. Riesgo
  aceptado: un `uuid` no lleva default portable (`TYPES_WITHOUT_DEFAULT`), así que no hay valor en claro en el IR, pero
  la columna no queda cifrada en la base generada.
- Una columna de FK con nombre de credencial (`api_key_id`) cuya relación el sintetizador descarta (`_belongs_to` →
  `None`: FK compuesta, a una tabla que no es entidad o a una columna que no es la primaria, `synthesizer.py:344-353`)
  queda `internal` sin `belongsTo` y la Tarea 3 (B3) la cifra por nombre. Se acepta: sin relación nada la usa como
  clave de unión, y `tag_ir` no lanza (no es primaria).
- Un tope de caracteres de enum en `scan()` (`_presupuesto_enums` de `summary.py`): el escáner lee archivos del origen
  con sus propios límites de tamaño; la objeción 1 es sobre `synthesize()`/POST /extract-ir.
- Push, PR a develop y final remoto: los hace el arquitecto; el merge, dev-8e.

## Crítica para sellar

Rondas anteriores (historia: sus conteos de commits y de rojos son los de entonces; los vigentes son los de
la r4, al final de esta sección).

Crítica de Opus sobre el plan re-anclado (`critica-plan.md`, veredicto `CRITICA: OBJECIONES`); las cinco incorporadas:
- 1 (conteo de commits vacuo): la verificación final usa `rev-list --count 0b4644e4..HEAD`, exige `HEAD~3` igual a `0b4644e4` y el `git diff --name-only` parte de `0b4644e4`.
- 2 (idempotencia de `tag_ir`): el test «por nombre» vuelve a etiquetar el resultado y exige igualdad y cero avisos; no cambia el conteo de rojos (12).
- 3 (`x-nullable` con compositor): B3 en `openapi.py:242` y test `allOf` con ambas banderas; el rojo pasa de 9 a 10 (el `allOf` con `nullable` pasa hoy).
- 4 (atribución a la IA): verificación final `! git log … | grep -iE "co-authored-by|generated with"` y prohibición del constructor.
- 5 (commits previos): el Paso 0 exige `HEAD` igual a `0b4644e4`, si no `bloqueo.md` y PARA.
- Copilot-2 (copilot2.sh, cuenta cbuguenom3lla), 3 objeciones incorporadas:
  - 1 (rojo de E1 por un import): el test usa `TOPE = 100_000` literal y ya no importa `MAX_ENUM_VALUES_TOTAL`; el archivo se recolecta y el rojo son 5 fallos de comportamiento (la aceptación dentro del presupuesto pasa).
  - 2 (aviso sin clase): los tests de `defaults_pii` comparan el aviso completo `tabla.campo: se quitó el default de un campo <clase>` (`pii_identifier`, `financial`, `health` y las cinco clases parametrizadas) y que no lleve el valor; el conteo de rojos sigue en 12.
  - 3 (cadena de `$ref` solo con `nullable`): la prueba de cadena se parametriza con `nullable` y `x-nullable`; el rojo de OpenAPI pasa de 10 a 11.
- Copilot-2 sobre la r2 (`critica-otra-casa.md`, cuenta cbuguenom3lla, veredicto `CRITICA: OBJECIONES`), las dos
  incorporadas en la r3:
  - 1 (amplificación de CPU por valores de enum de longitud ilimitada): Tarea 4 nueva (commit propio, porque
    `check_enum_budget` ya está commiteado en `a1d8e040`): tope `MAX_ENUM_CHARS_TOTAL = 2_000_000` de caracteres
    expandidos, contado con la misma resolución de claves y antes de construir `_Synth`, copiar o normalizar; tests con
    `monkeypatch` (compartido, en línea, claves con mayúsculas), tope exacto y POST /extract-ir 422 con un cuerpo menor a
    2 MiB. Rojo: 5 fallos.
  - 2 (defaults de credenciales que quedan en claro porque el campo sale `public`): Tarea 3 ampliada: detección de
    credenciales por nombre antes del filtro; como el IR v1 no tiene clase `credential` (esquema y `ValidadorIr`
    comprobados), se usa la más cercana, `internal` + `encrypted_seguro` + `arcop_exportable=false`, justificada en
    O3b; el filtro quita además el default de todo campo cifrado. Tests con `password` (default `Abc123`) en
    `synthesize()` y seis nombres de credencial en `tag_ir`, con `ir_errors == []`; IR validado también con
    `ValidadorIr` de PHP. Rojo: 19 fallos (antes 12).
  - Los conteos de commits y rutas de la verificación final pasan a cuatro commits (`HEAD~4` = `0b4644e4`,
    `HEAD~3` = `a1d8e040`) e incluyen `test_importer_enums_caracteres.py`.
- Copilot-2 sobre la r3 (`i141-fix-importer-py-r3/critica-otra-casa.md`, cuenta cbuguenom3lla, 9-dic, veredicto
  `CRITICA: OBJECIONES`), las dos incorporadas en esta r4:
  - 1 [FONDO] (un campo con nombre no reconocido, p. ej. `auth`, y `format: password` conserva su default y queda
    `public`): Tarea 5 nueva (Diagnóstico O3c, reproducido en la copia). El formato viaja por el mecanismo que ya
    existe, `raw_type` (`format: password` → `raw_type: "password"`, como `email` o `uuid`), sin cambio de contrato;
    el parser no copia el default ni convierte el campo en `enum`; el sintetizador lo mapea a `string` y le asigna
    `CREDENTIAL`, y `tag_ir` le aplica la política de la Tarea 3 (sin default, `unique` ni `length`). Test de punta a
    punta (OpenAPI 3 JSON y Swagger 2 YAML) con `auth`, `format: password` y default `Abc123`: `scan()` →
    `dumps_resumen` → `synthesize()`, con la política de credencial en el IR y `Abc123` ausente del resumen, del IR y
    de los avisos; más un resumen directo (POST /extract-ir) y el caso con `enum`. Otras fuentes revisadas: ninguna
    tiene un formato equivalente (`rememberToken()` de Laravel ya lo cubre el nombre); el resto queda en «Fuera de
    alcance» como riesgo aceptado, ya no como «credenciales protegidas». Rojo esperado: 5 fallos (no medido con
    `verificar.sh`: hook del arquitecto; ver Tarea 5).
  - 2 [FORMA] (emisor citado mal y líneas de `0b4644e4`): O3 cita ahora `Esquema.php:146-165` como lector del default
    del IR y `MigracionPortableEmitter.php:168-169` como emisor del `->default(...)`; todas las citas se re-verificaron
    contra `a1d8e040` y las del código anterior a la Tarea 1 van marcadas «(histórico, `0b4644e4`)» con su equivalente
    (`_enum_values` en `synthesizer.py:150`, el default en `:416-418`, `synthesize()` en `:442`, `_presupuesto_enums`
    en `summary.py:46-60`, entre otras). Ver «Convención de citas» al principio.
  - Los conteos pasan a cinco commits (`HEAD~5` = `0b4644e4`, `HEAD~4` = `a1d8e040`), con el asunto de la Tarea 5 y
    las rutas `test_importer_credencial_formato.py` y `test_importer_openapi.py` en la unión.
  - Rojos re-medidos el 9-dic con `verificar.sh` (slug r4) en la copia: Tarea 2, 11; Tarea 3, 19; Tarea 4, 5 (los mismos
    de la r3). Verdes focales de las Tareas 2, 3 y 4 en `exit=0`.

PLAN_LISTO
