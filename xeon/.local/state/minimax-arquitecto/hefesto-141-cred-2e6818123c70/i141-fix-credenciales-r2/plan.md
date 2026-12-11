# Plan `i141-fix-credenciales-r2`: el importador publica contraseñas, tokens y claves de API como campos públicos

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-141-cred`, rama `fix/import-credenciales`, creada desde `origin/develop`. Base: el `HEAD`
de ese worktree al sellar (`0b4644e4`; el PR #141 y los planes `i141-fix-arcop` e `i141-fix-medios` ya están
fusionados en él: ver «Reanclaje a develop (6-dic)»). Este plan es el TERCERO de la secuencia `i141-fix-arcop` → `i141-fix-medios` → **`i141-fix-credenciales`** →
`i141-fix-emisores-datos` → `i141-fix-stepup-mfa` → `i141-fix-llm-privacidad`: sus comprobaciones son relativas
(`HEAD~k`), nunca un hash.
**Zona sensible** (credenciales; el defecto se copia a cada app generada). Constructor: sonnet (Claude headless), que ejecuta el
plan paso a paso, en el orden en que están escritos en cada tarea (incluido poner y quitar el stub del paso 2 bis de
la Tarea 2), edita solo las rutas permitidas de cada tarea, corre los `verificar.sh` literales y commitea. Hallazgo 2 de la
revisión de Codex (`~/Dev/reports/personal/hefesto-141-revision-otra-casa/import-semantica-py.md`). Este plan no se
versiona.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`).

## Datos de cliente: no

## Crítica del plan

Sellado con crítica externa: `.superpowers/minimax/i141-fix-credenciales-r2/critica-externa-sellado.md` (agy cuenta 1 directo, casa Google, 7-dic; veredicto SOLO FORMA, sin objeciones de fondo), sobre esta misma versión del plan (sha256 b250c3cfb8fb4dfa…, antes de agregar esta línea). Mecánica temporal autorizada por dev-8e (6-dic); se sella con ARQ_CRITICA_PLAN=0.

r2 (6-dic noche): es el mismo plan que `i141-fix-credenciales`, con el slug cambiado. La r1 se detuvo por la pausa con un
bloque VERIFICAR abierto, y esa evidencia no vale. Antes de empezar, el constructor borra el archivo sin seguimiento
`tests/Generador/Importador/CredencialesIrTest.php` que dejó la r1 (lo vuelve a escribir literal en la Tarea 1). Se sella
con ARQ_CRITICA_PLAN=0: el plan pasó tres rondas de crítica de Opus y no cambió.

agy sin sesión, 4-dic: Gemini, Copilot y DeepSeek no disponibles. Crítica de Codex registrada en
`critica-codex.txt` (veredicto literal: `CRITICA: OBJECIONES`). Objeciones incorporadas:

1. El validador exige la forma completa de una credencial: además de `storage`, `searchable_hash` y
   `arcop_exportable`, `nullable: true`, sin `default` y sin `length` (tests negativos por cada uno, en PHP,
   en Python y en el corpus).
2. Corregida la afirmación sobre `hashed`: NO falla cerrado al leer (devuelve el valor crudo). Lo que protege es
   que el password nunca se lee para compararlo (`Hash::check`); un test fija que un password escrito en claro
   por fuera del modelo no autentica, y `$hidden` impide que salga en JSON.
3. La detección por nombre cubre `token_value`, `secret_value`, `jwt`, `signing_key`, `encryption_key` y, en
   general, `<calificador> key`; `token_count`, `tokens_used` y `token_limit` siguen como negativos.
4. `tag_ir()` endurece siempre una credencial ya clasificada pero debilitada (test con `clave` + `plain`).
5. Las pruebas de la Tarea 3 que ya pasan hoy (FastAPI, migración, TypeSpec) se declaran pruebas de
   caracterización (guardas), no rojos; el rojo viene de lo que sí falla hoy.
6. `ValidadorIr` (PHP y Python) exige `expose_headless: false` en toda entidad con una credencial, con test
   negativo (IR manual) y fixture de corpus.
7. Base relativa (`HEAD~k`) en lugar de un hash fijo; asuntos de commit exactos en la verificación final; la
   dependencia con `i141-fix-emisores-datos` se invierte (este plan va antes y parte del código actual).
8. Pint corrector (`vendor/bin/pint --dirty --format agent`) antes de cada commit PHP, y `--test` como verde.

Se sella con `ARQ_CRITICA_PLAN=0` por la excepción.

Crítica de Opus del 6-dic (`critica-plan.md`, veredicto `CRITICA: OBJECIONES`, seis objeciones), todas incorporadas:
(1) vendor y .venv: sección «Entorno» (lo prepara el arquitecto) y bloqueo si faltan; (2) tests con la ruta exacta del
corpus, en PHP y en Python (`CredencialesIrTest.php`, `test_importer_credenciales.py`); (3) el test Python de la
credencial débil exige exactamente `[("esquema", ruta)]`, como el PHP; (4) los dos docstrings de `security_tagger.py`
(módulo y `harden()`) declaran la excepción de la credencial en el diff de la Tarea 2; (5) el diagnóstico de `verify`
ya no afirma ningún valor (el test tolera los dos) y «Fuera de alcance» recoge el riesgo de `hashed` con un hash de
otro algoritmo (Argon2id de `rust-wasm`); (6) `passcode`, `ssh key`, `session key`, `token hash` y `token digest`,
cada una con su fila en `VARIANTES`.

Segunda ronda de Opus, 6-dic (`sellar2.out`, cinco objeciones), todas incorporadas y comprobadas con el vendor y el
`.venv` locales sobre una copia fuera del worktree: (1) E501: los docstrings de `security_tagger.py` (módulo y
`harden()`) quedan en 100 columnas o menos y `ruff check .` y `ruff format --check .` pasan sobre la copia con las
cinco tareas aplicadas; (2) el diff de `security_tagger.py` se regeneró con `git diff` sobre la copia (cabeceras de
hunk correctas) y los seis diffs del plan pasan `git apply --check` en orden; (3) el `modulo.tsp` emitido para un
IR con la credencial `api_tokens` json (`@secret` sobre `unknown | null`) compila con el `tsp` 1.18.0 y
`--warn-as-error`, así que no hace falta tocar `TypeSpecModuloEmitter.php`; se agrega el test de compilación a
`CredencialesModeloTest.php`; (4) `esPasswordDeAutenticable()` reconoce también `passwd`, `pwd`, `contrasena` y
`contrasenia` (con filas en el dataset de la Tarea 4 y un caso en la Tarea 5), y `clave_secreta` y otras variantes
quedan declaradas en «Fuera de alcance»; (5) segundo rojo de la Tarea 2 con un stub de `is_credential`
(al menos 41 fallos, y los 21 negativos pasan).

Tercera ronda de Opus, 6-dic (`sellar3.out`, cuatro objeciones), incorporadas: (1) el constructor es sonnet, sin script intermedio:
paso a paso, incluido el stub del paso 2 bis, y el verde `-k falsos_positivos` se repite en el paso 7; (2) los
escáneres corren con `--base HEAD~5 .` (aceptan `--base`; comprobado en el worktree, salida 0 y archivos analizados
mayor que 0); (3) el test del password en claro se declara caracterización y el criterio ya no lo presenta como
garantía; (4) se quitó la aserción vacía sobre `router.py`. Tercera ronda incorporada; se sella con ARQ_CRITICA_PLAN=0 para cortar el ciclo de crítica (objeciones menores, todas incorporadas).

Ronda 4, 6-dic noche (Copilot cuenta 2, otra casa; `critica-otra-casa.md`, veredicto `CRITICA: OBJECIONES`, tres de fondo y
dos de forma), incorporada así: (fondo 1) el cifrado reversible de una credencial que no es el password de un autenticable
queda escrito en el diagnóstico como decisión de dev-8e (4-dic) con su porqué, y el riesgo residual, con el carril que lo
cubriría, en «Fuera de alcance»; (fondo 2) nueva Tarea 6: `ValidadorIr` (PHP, clase `NombreDeCredencial`) e
`ir_validation.py` (con `is_credential`) rechazan con el código `credencial_sin_clasificar` un campo con nombre de
credencial que no sea `credential`, con un inválido en el corpus, tests en los dos lenguajes y un dataset compartido
de 64 filas que fija la paridad de la regla; (fondo 3) la forma estricta exige `arcop_erasable: purge` (esquema,
validador PHP) con tests negativos `retain_legal` y `anonymize` en PHP y en Python; (forma) el criterio de la Tarea 1
atribuye cada caso a su test real y el test de migración ya no dice que verifica el cifrado.

Ronda 5, 6-dic noche (agy cuenta 1, otra casa; `critica-otra-casa.md`, `CRITICA: OBJECIONES`, una de fondo y cuatro de
forma), incorporada así: (fondo) la fábrica del test emitido ya no omite una credencial terminada en `_hash`
(`password_hash`, `api_token_hash`): `valoresDeFabrica()` salta solo el `_hash` que no es credencial, con un test que
fija ambos casos en la Tarea 5; (forma) tres anclas corregidas (`modulo-ir.tsp:40-49`, `NombresYEsquemaTest.php:207`,
`TestModuloEmitter.php:127`), `tag_ir()` conserva el tipo de una credencial ya clasificada aunque el nombre pida otro (con
test), la compuerta de «Entorno» exige también `tsp`, y la Tarea 6 trae su rojo de Python.

Reanclado a develop 0b4644e4 el 6-dic; la crítica de Codex del 4-dic sigue incorporada; la nueva crítica la hacen Copilot (cuenta 2) y Opus en el sellado.

## Reanclaje a develop (6-dic)

Reanclado sin cambiar la intención: base `HEAD` = develop `0b4644e4` (worktree `~/ai-worktrees/hefesto-141-cred`,
rama `fix/import-credenciales`). Comprobado con `git show HEAD:<archivo>` y `grep -n`.

- Anclas movidas (solo el número; el contenido es el mismo): `FastApiModuleEmitter.php` `camposPublicos()` pasó de
  `:255-261` a `:257-263` (develop importa `Guardia`); en `ValidadorIr.php`, docblock `:16-20`, condicionales
  `:454-489`, `$tienePii` `:547-572`, `headless_pii` `:571-573`, `problemaDeExpresion` `:670-726`; en
  `ir_validation.py`, `_validator` `:78-95`, `has_pii` y `headless_pii` `:289-322`. El resto de anclas cita archivos
  que no cambiaron desde `884a65ec` (`git diff 884a65ec HEAD`) y siguen exactas.
- Bloques «antes» de los diffs de las Tareas 1 a 6 (la 6 se comprobó el 6-dic noche sobre las cinco anteriores aplicadas): cada hunk se buscó literal en `HEAD:<archivo>` con un script
  de Python y todos aparecen tal cual. La única excepción es esperada, no un cambio: el hunk de `ReglasUi.php` de la
  Tarea 4 usa como contexto `esCredencial()`, que añade la Tarea 3. Los números `@@` de los diffs pueden diferir de
  develop en unas líneas (se aplican por contexto).
- Nada de este plan está ya arreglado en develop: `git grep -il credential HEAD` en `generador/`, `schemas/`,
  `data-py/src` y `tests/Generador/Importador` no trae ningún soporte de la clase (solo hits ajenos de
  `Propagacion/`); el enum de clasificación sigue sin `credential` en el JSON Schema, el TypeSpec y `Esquema.php`.
- `i141-fix-arcop` e `i141-fix-medios` ya están en develop: `ValidadorIr.php`, `ir_validation.py`,
  `Guardia.php`, `VerificadorDeModulo.php` y `esperados.json` (seis `regla_expresion_*` nuevos) cambiaron. Los
  bloques de este plan no se solapan con ellos. El script del corpus (Tarea 1, paso 4) carga y reordena
  `esperados.json`, así que sigue siendo válido. El «Hallazgo 1» (expresiones) de «Fuera de alcance» queda a cargo de
  lo ya fusionado.
- Tests y comandos: existen `ApoyoEmisores.php` (`emisoresEntidad`, `emisoresCampo`, `emisoresIrBase`,
  `emisoresIrDe`), `importer_resumenes.py` (`col`, `tabla`, `resumen`), `ValidadorIr::delScaffold`,
  `Esquema::desdeModulo`, `RANK`, `harden`, `fixtures/ir/validos/{veterinaria,minimo}.json`,
  `ModuloVeterinariaVersionadoTest.php`, `EmisoresDeDatosTest.php`, `ModeloEloquentEmitterTest.php`,
  `FilamentResourceEmitterTest.php` y los tests de `data-py/tests/importer`. Este plan no regenera ningún
  fixture de veterinaria: ninguna tarea corre un comando de regeneración (los dorados no deben cambiar).
- `composer.lock` de develop sigue en `laravel/framework` v13.45.0 y `hefesto/laravel-shared` v0.1.0, así que las
  anclas de `vendor/` valen (comprobadas en un vendor 13.45.0 de otro worktree; el de este se instala en «Entorno»).

## Diagnóstico

- `data-py/src/hefesto_data/importer/security_tagger.py:56-110` (`RULES`) solo conoce salud, finanzas, RUT/DNI,
  nombres, teléfono, correo y dirección. `match_rule()` (`:141-150`) no encuentra nada para `password`, `api_key`,
  `access_token` o `client_secret`, y `tag_ir()` (`:186-213`) deja la seguridad que puso el sintetizador
  (`synthesizer.py:394-395`: `public`, o `internal` solo para FK y tenant). Resultado: una credencial sale del
  importador como `public`/`plain`.
- No existe una clase para credenciales: el enum del contrato es
  `public, internal, pii_identifier, pii_contact, pii_sensitive, financial, health`
  (`schemas/ir/modulo-ir-v1.schema.json:166-168`, `schemas/ir/modulo-ir.tsp:40-49`,
  `generador/Importador/Emisor/Datos/Esquema.php:23`, `tests/Generador/Importador/EsquemasIrTest.php:30`). Reutilizar
  `internal` + `encrypted_seguro` no alcanza: ningún emisor podría distinguir una credencial de otro dato interno
  cifrado (Filament la mostraría descifrada en el formulario).
- Emisores que publican campos y cómo tratan hoy un campo `public`:
  - FastAPI (`generador/Importador/Emisor/FastApiModuleEmitter.php:257-263`): `camposPublicos()` filtra con
    `ReglasUi::esPersonal()` (`ReglasUi.php:62-66`: cifrado **o** clase fuera de `public`/`internal`) y `esHash()`.
    Una credencial `public` sale en `models.py` y `schema_polars.py`. Con una clase nueva fuera de
    `public`/`internal` la exclusión es automática.
  - Filament (`FilamentResourceEmitter.php:245` formulario, `:346` tabla): solo salta primaria, tenant, campo de
    estado y `_hash`; un cifrado sale en la tabla con toggle (`:354-355`) y en el formulario como `TextInput`. Una
    credencial aparecería descifrada en ambos.
  - Eloquent (`ModeloEloquentEmitter.php:158-160`): `$hidden` lleva solo los `<campo>_hash`; `casts()`
    (`:280-290`) aplica `EncryptedSeguro` a todo campo cifrado (`:98` arma `$cifrados`, `:119-121` agrega el `use`).
    Una credencial cifrada saldría en `toArray()`, y con `EncryptedSeguro`, que **falla abierto**: ante un valor que
    no descifra devuelve el crudo (`vendor/hefesto/laravel-shared/src/Casts/EncryptedSeguro.php:44-52`, `catch
    (DecryptException) { return $value; }`). Una fila escrita en claro por otra ruta se leería como si fuera el
    secreto.
  - Migración (`MigracionPortableEmitter.php:132-143`): un campo cifrado es `text` (+ `char(64)` si lleva hash).
  - TypeSpec (`TypeSpecModuloEmitter.php:144-169`): describe el campo con su clasificación y `@secret` si es cifrado.
    Es la vista declarativa del IR (docblock `:13-20`), no un artefacto que publique datos.
  - Tests emitidos (`TestModuloEmitter.php:337-378`): el test «ningún dato personal en texto plano» cubre todo campo
    cifrado de texto (salta `uuid`, `boolean` y `json`, `:15`) y comprueba `Crypt::decryptString(fila) === plano`
    (`:372`). Sirve para una credencial con `encrypted`, pero **no** para un password con `hashed`: el bcrypt no se
    descifra y el test emitido fallaría en cada proyecto generado (por eso la Tarea 5).
  - Esquema (`Esquema.php:346-350`, «restricciones de emisión»): un campo cifrado `json` o `boolean` lanza
    `ErrorDeEmision` («EncryptedSeguro cifra solo texto»). La Tarea 2 clasifica como credencial `secrets`,
    `credentials`, `api_tokens` y `oauth_credentials` de tipo `json`: sin cambio, ese módulo no se podría emitir.
- `format: password` de OpenAPI se pierde: `parsers/openapi.py:49,262-267` lo convierte en `raw_type` `string`, y el
  IR no tiene propiedad `format` (`additionalProperties: false`, `modulo-ir-v1.schema.json:84-86`). El único lugar
  para conservarlo es el `raw_type` del resumen (texto libre, `resumen-estructural-v1.schema.json:73`).
- Paridad: `ValidadorIr` (PHP) lee enums del JSON Schema pero escribe a mano las reglas `allOf/if/then`
  (`ValidadorIr.php:16-20, 454-489`); el Python usa `jsonschema` sobre el mismo archivo (`ir_validation.py:78-95`).
  La forma segura de una credencial (`nullable: true`, sin `default` ni `length`) va en el esquema con
  `{ "not": {} }` (no con `false`: `jsonschema` 4.26 pierde el nombre de la propiedad en la ruta de un esquema
  `false`, y `{ "not": {} }` conserva `/fields/N/default`). `expose_headless: false` es una regla semántica
  (código `headless_pii`, `ValidadorIr.php:571-573` y `ir_validation.py:289-322`), no de esquema.
  El corpus `tests/Generador/fixtures/ir/{invalidos,esperados.json}` lo corren los dos
  (`ValidadorIrTest.php:30`, `test_importer_ir_validation.py:44-55`). `ContratoIrTspTest.php:105-109` exige que
  `modulo-ir.tsp` declare los mismos valores que el JSON Schema, y `NombresYEsquemaTest.php:207` que
  `Esquema::CLASIFICACIONES` sea **idéntico y en el mismo orden** que el enum.
- Secuencia y estabilidad de bloques. `i141-fix-arcop` toca `VerificadorDeModulo.php` y `Compilador.php` (ninguno de
  este plan). `i141-fix-medios` toca `ValidadorIr.php` (`problemaDeExpresion`, `:670-726` en develop), `ir_validation.py` (la
  gramática de expresiones) y `tests/Generador/fixtures/ir/esperados.json`: los bloques «antes» de este plan en esos
  archivos (docblock `:19-20`, regla de seguridad `:469`, `$tienePii` `:547-572`; en Python `has_pii`) no se
  solapan con los de medios, y el script del corpus carga y reordena `esperados.json`, así que es estable frente a
  sus líneas nuevas. Aun así: si un bloque «antes» no aparece literal, bloqueo.md y PARA.
  `i141-fix-emisores-datos` y `i141-fix-stepup-mfa` (que edita `FilamentResourceEmitter.php`) van DESPUÉS: parten
  del código que este plan deja.
- Ningún dorado ni fixture actual trae nombres de credencial (`git grep` sobre `data-py/tests` y
  `tests/Generador/fixtures`): no cambia ningún dorado de bytes (veterinaria, `module verify`, esperados de data-py).
  Lo comprobé con la implementación de referencia: `pytest` completo de data-py, todo `tests/Generador/Importador`,
  `ModuloVeterinariaVersionadoTest`, PHPStan completo, ruff, mypy y bandit en verde.

### Casts de la credencial en Eloquent (decisión del coordinador dev-8e, 4-dic)

- **Credencial: cast nativo `encrypted`, no `EncryptedSeguro`** (que falla abierto hasta shared 0.4.0). En la versión
  instalada (`composer.lock`: `laravel/framework` v13.45.0) los casts `encrypted`, `encrypted:array` y `hashed` están
  en la lista de casts primitivos (`vendor/laravel/framework/src/Illuminate/Database/Eloquent/Concerns/HasAttributes.php:118-124`).
  `encrypted` escribe con `encrypt($value, false)` (`:1471-1474`, el mismo formato que `Crypt::encryptString`) y lee
  con `decrypt($value, false)` (`:1459-1462`), que lanza `DecryptException` ante un valor sin cifrar: **falla
  cerrado**. Una credencial `json` usa `encrypted:array` (`:1806`, `isEncryptedCastable`).
- **Password de un modelo autenticable: cast `hashed`, nunca cifrado.** `hashed` (`:1132-1134`, `:1506-1522`)
  aplica `Hash::make` salvo que el valor ya sea un hash con la configuración vigente. Así lo declara la app del
  scaffold (`app/Models/User.php:122`). **`hashed` NO falla cerrado al leer**: al leer devuelve el valor crudo (no
  hay caso `hashed` en `castAttribute`, `HasAttributes.php:870-915`; un `DB::table('usuarios')->update(['password' =>
  'texto'])` se lee sin excepción). Lo que protege es que el password nunca se lee para compararlo: la
  autenticación usa `Hash::check`, que ante un valor que no es un hash no autentica: devuelve `false` o lanza
  `RuntimeException`, según `hashing.bcrypt.verify`. El plan no afirma cuál de los dos es el valor por defecto
  (depende del `config/hashing.php` del framework y del proyecto): el test de la Tarea 4 tolera los dos casos. Un test lo fija (Tarea 4) y `$hidden` impide
  que salga en JSON.
- **Cómo se reconoce el autenticable.** El IR no lo marca: `grep -i "auth\|users\|login"` sobre
  `schemas/ir/modulo-ir-v1.schema.json` y `modulo-ir.tsp` no devuelve nada, y el modelo emitido extiende siempre
  `Model` (`ModeloEloquentEmitter.php:196`). Criterio (convención de Laravel): la columna se llama `password`
  (`Illuminate/Auth/Authenticatable.php:12`, `$authPasswordName = 'password'`) o es una variante de un sistema
  heredado en castellano (`passwd`, `pwd`, `contrasena`, `contrasenia`: sin ellas, el password de un sistema
  municipal heredado quedaría cifrado de forma reversible, descifrable con la `APP_KEY`), está clasificada
  `credential`, y la
  tabla es `users` o `usuarios`, sola o como último segmento tras `_` (`app_users`, `sis_usuarios`; no `superusers`
  ni `users_log`). Va en `ReglasUi::esPasswordDeAutenticable()` porque lo usan dos emisores (Eloquent con `Campo`
  tipado y el de tests con arrays). Cualquier otra credencial de esa tabla (`remember_token`, `two_factor_secret`)
  se cifra: Laravel la lee por el modelo, que la descifra.
- **Decisión (dev-8e, 4-dic): el cifrado reversible de una credencial que no es el password de un autenticable es
  deliberado.** La credencial de un servicio externo (`api_key`, el password de SMTP, un `client_secret`) tiene que
  poder descifrarse para usarse contra ese servicio: hashearla la inutilizaría. Solo el password del modelo
  autenticable se hashea, porque solo se compara (`Hash::check`) y nunca se necesita en claro. El cifrado de este
  plan protege en reposo y falla cerrado ante un valor sin cifrar; no la convierte en un hash. El riesgo residual
  (un password de login fuera de `users`/`usuarios` o con otro nombre queda cifrado y se descifra con la `APP_KEY`)
  está en «Fuera de alcance».
- **Siempre en `$hidden`**, fuera de Filament (Tarea 3) y fuera de `toArray()`/`toJson()`.
- El `use Hefesto\Shared\Casts\EncryptedSeguro;` se emite solo si queda algún cifrado que no es credencial: un
  modelo con solo credenciales no lo importa.

### Decisión por emisor (exclusión por defecto)

| Artefacto | Tratamiento | Por qué |
|---|---|---|
| IR (etiquetador) | clase `credential`, `encrypted_seguro`, sin hash, no exportable, `purge`; `nullable: true`, sin `default`, sin `unique`/`length`; entidad con `expose_headless: false`. `ValidadorIr` exige todo eso |  rango máximo (6): nada la baja. El hash de búsqueda de un secreto es un oráculo de diccionario y una credencial no se entrega en un acceso ARCOP. Como el CRUD no la gestiona, no puede ser obligatoria; un `default` de credencial es un secreto escrito en una migración. |
| FastAPI `models.py`, `schema_polars.py` | excluida | ya la excluye `esPersonal()`; se fija con test. `router.py` nunca nombra campos, así que no hay nada que excluir ni que probar. |
| Filament formulario y tabla | excluida | un panel CRUD no muestra ni edita secretos; se rotan por un flujo propio. |
| Eloquent | cast nativo `encrypted` (`encrypted:array` si es `json`), `hashed` si es el `password` de un autenticable; siempre en `$hidden` | la columna existe y hay que protegerla en reposo y al serializar; `EncryptedSeguro` falla abierto. |
| Migración | columna `text`, nullable (sin cambio de código) | es solo la columna: cabe el valor cifrado o hasheado que escribe el modelo; la migración no cifra (eso lo prueba la Tarea 4). |
| TypeSpec `modulo.tsp` | se mantiene con `@secret` y `classification=credential` | es la descripción del IR, no publica valores; quitarla rompería la correspondencia IR↔TSP. |
| Tests emitidos | el password hasheado se verifica con `Hash::check`; las demás credenciales, con `Crypt::decryptString` como hoy; una credencial `*_hash` entra en la fábrica | `decryptString` sobre un bcrypt lanza. |

Regla exacta de reconocimiento (`is_credential(nombre, tipo)`), sobre `tokens()` (camelCase → `_`, sin tildes,
minúsculas, palabras completas):
1. Solo si el tipo IR es `string`, `text`, `uuid` o `json` (`password_changed_at` datetime y `has_password`
   boolean no son credenciales).
2. Es credencial si el **último** token es `token`, `tokens`, `secret`, `secrets`, `jwt` o `jwts` (`access_token`,
   `client_secret`; no `token_count`, `tokenizer`, `tokenable_type`, `secret_question`, `secretaria`), **o** si
   contiene, como secuencia contigua de palabras completas en cualquier posición, alguna de: `password`, `passwd`,
   `pwd`, `passphrase`, `contrasena`, `contrasenia`, `credential`, `credentials`, `apikey`, `<calificador> key`
   con calificador en {`api`, `private`, `secret`, `signing`, `encryption`, `decryption`, `master`, `hmac`, `auth`,
   `access`} (cubre `api_key`, `private_key`, `secret_key`, `secret_access_key`, `signing_key`, `encryption_key`),
   `token value`, `secret value`, `recovery codes`, `clave secreta`, `passcode`, `ssh key`, `session key`, `token hash`,
   `token digest` (cubre `api_token_hash`, `remember_token_digest`; no `passport`, `keyword`, `clave`,
   `palabra_clave`, `primary_key_name`, `public_key`, `sort_key`, `token_count`, `tokens_used`, `token_limit`).
3. Además, `raw_type` `password` (de `format: password`) se sintetiza como credencial aunque el nombre no lo diga.
4. Un campo ya clasificado `credential` se endurece siempre (`encrypted_seguro`, sin hash, no exportable, `nullable`,
   sin `default` ni `length`, entidad sin headless), aunque su nombre no coincida con ninguna regla.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es una regla más del diccionario del etiquetador (una función
  pura y una constante) y una condición más en dos filtros existentes de los emisores. Un Strategy o un
  Chain of Responsibility para «reglas de seguridad» agregaría indirección sin un segundo consumidor. El cast de la
  credencial es un `match` de tres ramas en `casts()`; el criterio de autenticable es una función pura en `ReglasUi`
  porque la usan dos emisores, no un patrón.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. Prohibido leer el entorno, los `.env` o
  credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.githooks/`,
  `.github/` ni la skill.
- No se agrega `ignoreErrors`, ni `@phpstan-ignore`, ni `treatPhpDocTypesAsCertain: false`, ni `# noqa`,
  `# type: ignore` o `# nosec`.
- Solo se editan las rutas permitidas de cada tarea. Ningún dorado (`tests/Generador/fixtures/emisores/**`,
  `tests/Generador/fixtures/modulos/**`, `data-py/tests/importer/esperados/**`) se regenera: si un dorado cambia, es
  un defecto; escribe bloqueo.md y PARA.
- Los tests de aceptación se copian tal cual y no se ajustan. Si un bloque «antes» de un paso no aparece literal en
  el archivo, escribe bloqueo.md con el archivo y el bloque, y PARA.

## Hooks omitidos

Ninguno.

## Entorno (lo prepara el arquitecto antes de construir)

El worktree no trae `vendor/`, `data-py/.venv` ni `schemas/typespec/node_modules`, y el constructor no tiene red. El
arquitecto los prepara antes de `minimax-construye.sh`:

- `~/bin/carga-segura cred-composer -- composer install --no-interaction --no-progress`
- `~/bin/carga-segura cred-uv -- env -C data-py uv sync --locked --extra importer`
- `npm ci --ignore-scripts --prefix schemas/typespec`

Compuerta: `test -f vendor/autoload.php && test -x data-py/.venv/bin/pytest && test -x schemas/typespec/node_modules/.bin/tsp`
(sin `tsp`, el test de compilación de la Tarea 4 se omitiría y `--fail-on-skipped` lo convertiría en rojo). Después, el arquitecto vuelve a
comprobar las anclas de `vendor/` citadas en el diagnóstico (`HasAttributes.php`, `EncryptedSeguro.php`,
`Authenticatable.php`) y el valor de `hashing.bcrypt.verify` por defecto.

Si falta vendor/ o data-py/.venv, el constructor escribe bloqueo.md y PARA.

## Tarea 1 — Contrato del IR: clase `credential` en el esquema, el TypeSpec, el validador PHP y `Esquema`

Rutas permitidas (exactamente estas):
`schemas/ir/modulo-ir-v1.schema.json`, `schemas/ir/modulo-ir.tsp`,
`generador/Importador/Emisor/Datos/Esquema.php`, `generador/Importador/Ir/ValidadorIr.php`,
`data-py/src/hefesto_data/importer/ir_validation.py`, `tests/Generador/fixtures/ir/esperados.json`,
`tests/Generador/fixtures/ir/invalidos/credencial_plana.json`, `credencial_con_hash.json`,
`credencial_exportable.json`, `credencial_obligatoria.json`, `credencial_con_default.json`,
`credencial_con_length.json` y `credencial_headless.json` (los siete, nuevos),
`tests/Generador/Importador/EsquemasIrTest.php`, `tests/Generador/Importador/CredencialesIrTest.php` (nuevo).

**Pasos**
1. Crear `tests/Generador/Importador/CredencialesIrTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Emisores/ApoyoEmisores.php';

use Generador\Importador\Emisor\Datos\Esquema;
use Generador\Importador\Ir\ValidadorIr;

/**
 * IR mínimo con una credencial `api_key`: $cambio se combina con su seguridad, $campo con el campo y
 * $headless decide si la entidad se expone.
 *
 * @param  array<string, mixed>  $cambio
 * @param  array<string, mixed>  $campo
 * @return array<string, mixed>
 */
function credencialesIr(array $cambio = [], array $campo = [], bool $headless = false): array
{
    $seguridad = array_merge([
        'classification' => 'credential',
        'storage' => 'encrypted_seguro',
        'searchable_hash' => false,
        'arcop_exportable' => false,
        'arcop_erasable' => 'purge',
    ], $cambio);
    $entidad = emisoresEntidad('Cuenta', 'cuentas', [
        emisoresCampo('id', 'bigint', ['primary' => true]),
        emisoresCampo('api_key', 'string', array_merge(['nullable' => true, 'security' => $seguridad], $campo)),
    ]);
    $entidad['expose_headless'] = $headless;

    return emisoresIrBase([$entidad]);
}

it('el contrato del IR declara la clasificación credential al final del enum', function () {
    $esquema = json_decode((string) file_get_contents(base_path('schemas/ir/modulo-ir-v1.schema.json')), true, flags: JSON_THROW_ON_ERROR);

    expect($esquema['$defs']['security']['properties']['classification']['enum'])
        ->toBe(['public', 'internal', 'pii_identifier', 'pii_contact', 'pii_sensitive', 'financial', 'health', 'credential'])
        ->and(Esquema::CLASIFICACIONES)->toBe($esquema['$defs']['security']['properties']['classification']['enum']);
});

it('el validador acepta una credencial cifrada, sin hash y no exportable', function () {
    expect(ValidadorIr::delScaffold(base_path())->errores(credencialesIr()))->toBe([]);
});

it('el validador rechaza una credencial debilitada con un solo error de esquema', function (array $cambio, array $campo, string $ruta) {
    $errores = ValidadorIr::delScaffold(base_path())->errores(credencialesIr($cambio, $campo));

    expect(array_column($errores, 'codigo'))->toBe(['esquema'])
        ->and(array_column($errores, 'ruta'))->toBe([$ruta]);
})->with([
    'en claro' => [['storage' => 'plain'], [], '/entities/0/fields/1/security/storage'],
    'con hash de búsqueda' => [['searchable_hash' => true], [], '/entities/0/fields/1/security/searchable_hash'],
    'exportable por ARCOP' => [['arcop_exportable' => true], [], '/entities/0/fields/1/security/arcop_exportable'],
    'retenida por ley' => [['arcop_erasable' => 'retain_legal'], [], '/entities/0/fields/1/security/arcop_erasable'],
    'anonimizada en vez de borrada' => [['arcop_erasable' => 'anonymize'], [], '/entities/0/fields/1/security/arcop_erasable'],
    'obligatoria' => [[], ['nullable' => false], '/entities/0/fields/1/nullable'],
    'con default' => [[], ['default' => 'cambiar'], '/entities/0/fields/1/default'],
    'con length' => [[], ['length' => 255], '/entities/0/fields/1/length'],
]);

it('el corpus rechaza cada credencial debilitada con un solo error de esquema en la ruta exacta', function (string $archivo, string $ruta) {
    $ir = json_decode((string) file_get_contents(base_path('tests/Generador/fixtures/ir/invalidos/'.$archivo)), true, flags: JSON_THROW_ON_ERROR);
    $errores = ValidadorIr::delScaffold(base_path())->errores($ir);

    expect(array_column($errores, 'codigo'))->toBe(['esquema'])
        ->and(array_column($errores, 'ruta'))->toBe([$ruta]);
})->with([
    'credencial_plana' => ['credencial_plana.json', '/entities/0/fields/6/security/storage'],
    'credencial_con_hash' => ['credencial_con_hash.json', '/entities/0/fields/6/security/searchable_hash'],
    'credencial_exportable' => ['credencial_exportable.json', '/entities/0/fields/6/security/arcop_exportable'],
    'credencial_obligatoria' => ['credencial_obligatoria.json', '/entities/0/fields/6/nullable'],
    'credencial_con_default' => ['credencial_con_default.json', '/entities/0/fields/6/default'],
    'credencial_con_length' => ['credencial_con_length.json', '/entities/0/fields/6/length'],
]);

it('el validador rechaza exponer en headless una entidad con una credencial', function () {
    $errores = ValidadorIr::delScaffold(base_path())->errores(credencialesIr(headless: true));

    expect(array_column($errores, 'codigo'))->toBe(['headless_pii'])
        ->and(array_column($errores, 'ruta'))->toBe(['/entities/0/expose_headless']);
});

it('Esquema lee la clasificación credential y el campo queda cifrado', function () {
    $campo = Esquema::desdeModulo(emisoresIrDe(credencialesIr()))->entidad('Cuenta')->campo('api_key');

    expect($campo?->clasificacion)->toBe('credential')
        ->and($campo?->cifrado)->toBeTrue()
        ->and($campo?->hashBusqueda)->toBeFalse()
        ->and($campo?->arcopExportable)->toBeFalse();
});
```

2. Rojo (sale distinto de 0: el enum del esquema no admite `credential`, y los de validador fallan con
   `classification: debe ser uno de: "public", … "health" [esquema]`):
   `bash "$S/verificar.sh" i141-fix-credenciales-r2 1 --rojo '~/bin/carga-segura cred-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/CredencialesIrTest.php'`
3. Aplicar estos cambios (diff unificado; se aplican por contexto, no por número de línea: pueden correrse unas
   líneas por lo que hagan `arcop` y `medios` antes; el resultado de `git diff` de estos archivos debe ser este):

```diff
--- a/schemas/ir/modulo-ir-v1.schema.json
+++ b/schemas/ir/modulo-ir-v1.schema.json
@@ -155,6 +155,27 @@
           "then": {
             "properties": { "security": { "properties": { "storage": { "const": "encrypted_seguro" } } } }
           }
+        },
+        {
+          "if": {
+            "required": ["security"],
+            "properties": { "security": { "required": ["classification"], "properties": { "classification": { "const": "credential" } } } }
+          },
+          "then": {
+            "properties": {
+              "nullable": { "const": true },
+              "default": { "not": {} },
+              "length": { "not": {} },
+              "security": {
+                "properties": {
+                  "storage": { "const": "encrypted_seguro" },
+                  "searchable_hash": { "const": false },
+                  "arcop_exportable": { "const": false },
+                  "arcop_erasable": { "const": "purge" }
+                }
+              }
+            }
+          }
         }
       ]
     },
@@ -164,7 +185,7 @@
       "required": ["classification", "storage", "searchable_hash", "arcop_exportable", "arcop_erasable"],
       "properties": {
         "classification": {
-          "enum": ["public", "internal", "pii_identifier", "pii_contact", "pii_sensitive", "financial", "health"]
+          "enum": ["public", "internal", "pii_identifier", "pii_contact", "pii_sensitive", "financial", "health", "credential"]
         },
         "storage": { "enum": ["plain", "encrypted_seguro"] },
         "searchable_hash": { "type": "boolean" },
--- a/schemas/ir/modulo-ir.tsp
+++ b/schemas/ir/modulo-ir.tsp
@@ -46,6 +46,7 @@ enum Classification {
   pii_sensitive,
   financial,
   health,
+  credential,
 }
 
 /** Cómo se guarda el valor. */
--- a/generador/Importador/Emisor/Datos/Esquema.php
+++ b/generador/Importador/Emisor/Datos/Esquema.php
@@ -20,7 +20,7 @@ final class Esquema
     public const TIPOS = ['uuid', 'string', 'text', 'int', 'bigint', 'decimal', 'boolean', 'date', 'datetime', 'enum', 'json', 'rut_cl', 'phone_cl', 'email', 'lat_lng'];
 
     /** @var list<string> */
-    public const CLASIFICACIONES = ['public', 'internal', 'pii_identifier', 'pii_contact', 'pii_sensitive', 'financial', 'health'];
+    public const CLASIFICACIONES = ['public', 'internal', 'pii_identifier', 'pii_contact', 'pii_sensitive', 'financial', 'health', 'credential'];
 
     /** @var list<string> */
     public const FUNCIONES = ['round', 'min', 'max', 'abs'];
--- a/generador/Importador/Ir/ValidadorIr.php
+++ b/generador/Importador/Ir/ValidadorIr.php
@@ -16,7 +16,7 @@ use UnexpectedValueException;
  *
  * 1. **Esquema** (código `esquema`). La estructura —tipos, requeridos, `additionalProperties`,
  *    patrones, enums y rangos— se LEE de `schemas/ir/modulo-ir-v1.schema.json`: un cambio del
- *    esquema llega solo al validador. Las cinco reglas condicionales (`allOf` + `if/then` del
+ *    esquema llega solo al validador. Las seis reglas condicionales (`allOf` + `if/then` del
  *    esquema) van en código, en {@see self::condicionales()}.
  * 2. **Semántica** (códigos de la tabla de la sección 3 del diseño). Solo corre si la fase 1 no
  *    encontró nada: con un IR mal formado, los chequeos semánticos solo producirían cascadas.
@@ -476,6 +476,28 @@ final class ValidadorIr
                 $this->error('esquema', "{$ruta}/security/arcop_erasable", 'un dato personal, financiero o de salud no puede ser not_applicable');
             }
         }
+        if (($seguridad['classification'] ?? null) === 'credential') {
+            if (array_key_exists('storage', $seguridad) && $seguridad['storage'] !== 'encrypted_seguro') {
+                $this->error('esquema', "{$ruta}/security/storage", 'una credencial debe guardarse encrypted_seguro');
+            }
+            if (array_key_exists('searchable_hash', $seguridad) && $seguridad['searchable_hash'] !== false) {
+                $this->error('esquema', "{$ruta}/security/searchable_hash", 'una credencial no lleva hash de búsqueda');
+            }
+            if (array_key_exists('arcop_exportable', $seguridad) && $seguridad['arcop_exportable'] !== false) {
+                $this->error('esquema', "{$ruta}/security/arcop_exportable", 'una credencial nunca es exportable (ARCOP)');
+            }
+            if (array_key_exists('arcop_erasable', $seguridad) && $seguridad['arcop_erasable'] !== 'purge') {
+                $this->error('esquema', "{$ruta}/security/arcop_erasable", 'una credencial se borra siempre (arcop_erasable purge)');
+            }
+            if (array_key_exists('nullable', $campo) && $campo['nullable'] !== true) {
+                $this->error('esquema', "{$ruta}/nullable", 'una credencial es opcional (nullable): el CRUD generado no la gestiona');
+            }
+            foreach (['default', 'length'] as $prohibida) {
+                if (array_key_exists($prohibida, $campo)) {
+                    $this->error('esquema', "{$ruta}/{$prohibida}", 'una credencial no lleva default ni length');
+                }
+            }
+        }
         if (($seguridad['storage'] ?? null) === 'encrypted_seguro') {
             foreach (['primary', 'unique'] as $prohibida) {
                 if (array_key_exists($prohibida, $campo) && $campo[$prohibida] !== false) {
@@ -545,6 +567,7 @@ final class ValidadorIr
         $nombres = [];
         $primarias = 0;
         $tienePii = false;
+        $tieneCredencial = false;
         foreach ($campos as $f => $campo) {
             /** @var string $nombre */
             $nombre = $campo['name'];
@@ -561,6 +584,7 @@ final class ValidadorIr
             /** @var array{classification: string} $seguridad */
             $seguridad = $campo['security'];
             $tienePii = $tienePii || in_array($seguridad['classification'], self::CLASIFICACIONES_PII, true);
+            $tieneCredencial = $tieneCredencial || $seguridad['classification'] === 'credential';
         }
         if ($primarias !== 1) {
             $this->error('primaria', "{$ruta}/fields", "la entidad debe tener exactamente un campo primary (tiene {$primarias})");
@@ -570,6 +594,8 @@ final class ValidadorIr
         }
         if ($entidad['expose_headless'] === true && $tienePii) {
             $this->error('headless_pii', "{$ruta}/expose_headless", 'una entidad con datos personales no puede exponerse en headless');
+        } elseif ($entidad['expose_headless'] === true && $tieneCredencial) {
+            $this->error('headless_pii', "{$ruta}/expose_headless", 'una entidad con credenciales no puede exponerse en headless');
         }
 
         /** @var list<array<string, string>> $relaciones */
--- a/data-py/src/hefesto_data/importer/ir_validation.py
+++ b/data-py/src/hefesto_data/importer/ir_validation.py
@@ -288,6 +288,7 @@ def _semantic(ir: dict[str, Any]) -> list[ValidationIssue]:
         own: dict[str, dict[str, Any]] = {}
         primaries = 0
         has_pii = False
+        has_credential = False
         for j, field in enumerate(entity["fields"]):
             if field["name"] in own:
                 add(
@@ -304,6 +305,7 @@ def _semantic(ir: dict[str, Any]) -> list[ValidationIssue]:
                     "scale no puede ser mayor que precision",
                 )
             has_pii = has_pii or field["security"]["classification"] in PII_CLASSES
+            has_credential = has_credential or field["security"]["classification"] == "credential"
         if primaries != 1:
             add(
                 "primaria",
@@ -320,6 +322,12 @@ def _semantic(ir: dict[str, Any]) -> list[ValidationIssue]:
                 f"{path}/expose_headless",
                 "entidad con datos personales expuesta en headless",
             )
+        elif entity["expose_headless"] is True and has_credential:
+            add(
+                "headless_pii",
+                f"{path}/expose_headless",
+                "entidad con credenciales expuesta en headless",
+            )
         for k, rel in enumerate(entity["relations"]):
             rpath = f"{path}/relations/{k}"
             if rel["target"] not in fields_by_entity:
--- a/tests/Generador/Importador/EsquemasIrTest.php
+++ b/tests/Generador/Importador/EsquemasIrTest.php
@@ -27,7 +27,7 @@ it('el IR declara exactamente las propiedades del diseño', function () {
         ->and(array_keys($d['field']['properties']))->toEqualCanonicalizing(['name', 'type', 'nullable', 'security', 'primary', 'unique', 'length', 'precision', 'scale', 'values', 'default'])
         ->and(array_keys($d['security']['properties']))->toEqualCanonicalizing(['classification', 'storage', 'searchable_hash', 'arcop_exportable', 'arcop_erasable'])
         ->and($d['field']['properties']['type']['enum'])->toEqualCanonicalizing(['uuid', 'string', 'text', 'int', 'bigint', 'decimal', 'boolean', 'date', 'datetime', 'enum', 'json', 'rut_cl', 'phone_cl', 'email', 'lat_lng'])
-        ->and($d['security']['properties']['classification']['enum'])->toEqualCanonicalizing(['public', 'internal', 'pii_identifier', 'pii_contact', 'pii_sensitive', 'financial', 'health'])
+        ->and($d['security']['properties']['classification']['enum'])->toEqualCanonicalizing(['public', 'internal', 'pii_identifier', 'pii_contact', 'pii_sensitive', 'financial', 'health', 'credential'])
         ->and($d['security']['properties']['arcop_erasable']['enum'])->toEqualCanonicalizing(['purge', 'anonymize', 'retain_legal', 'not_applicable']);
 });
 
```

4. Generar los siete inválidos del corpus y sus esperados con este script, sin editar a mano (reproduce el formato
   de los demás: `indent=2`, `ensure_ascii=False`, salto final, claves de `esperados.json` ordenadas; los únicos
   cambios en `esperados.json` son siete líneas `credencial_*.json`: seis `esquema` y `credencial_headless.json`
   con `headless_pii`):

```bash
python3 -I - tests/Generador/fixtures/ir <<'EOF'
import copy, json, sys
base = sys.argv[1]
SEGURIDAD = {
    "classification": "credential",
    "storage": "encrypted_seguro",
    "searchable_hash": False,
    "arcop_exportable": False,
    "arcop_erasable": "purge",
}


def credencial(**cambio):
    campo = {"name": "api_key", "type": "string", "nullable": True, "security": dict(SEGURIDAD)}
    for clave, valor in cambio.items():
        if clave in SEGURIDAD:
            campo["security"][clave] = valor
        else:
            campo[clave] = valor
    return campo


# (archivo, IR de partida, campo, expose_headless, código esperado)
CASOS = [
    ("credencial_plana.json", "veterinaria", credencial(storage="plain"), None, "esquema"),
    ("credencial_con_hash.json", "veterinaria", credencial(searchable_hash=True), None, "esquema"),
    ("credencial_exportable.json", "veterinaria", credencial(arcop_exportable=True), None, "esquema"),
    ("credencial_obligatoria.json", "veterinaria", credencial(nullable=False), None, "esquema"),
    ("credencial_con_default.json", "veterinaria", credencial(default="cambiar"), None, "esquema"),
    ("credencial_con_length.json", "veterinaria", credencial(length=255), None, "esquema"),
    ("credencial_headless.json", "minimo", credencial(), True, "headless_pii"),
]
esperados = json.load(open(f"{base}/esperados.json"))
for archivo, origen, campo, headless, codigo in CASOS:
    ir = copy.deepcopy(json.load(open(f"{base}/validos/{origen}.json")))
    ir["entities"][0]["fields"].append(campo)
    if headless is not None:
        ir["entities"][0]["expose_headless"] = headless
    open(f"{base}/invalidos/{archivo}", "w").write(json.dumps(ir, indent=2, ensure_ascii=False) + "\n")
    esperados[archivo] = codigo
open(f"{base}/esperados.json", "w").write(json.dumps(dict(sorted(esperados.items())), indent=2, ensure_ascii=False) + "\n")
EOF
```

5. Formato: `vendor/bin/pint --dirty --format agent` (corrige en sitio).
6. Commit (los archivos nuevos se agregan antes, porque `--only` no acepta rutas sin seguimiento):
   `git add -- tests/Generador/Importador/CredencialesIrTest.php tests/Generador/fixtures/ir/invalidos/credencial_con_default.json tests/Generador/fixtures/ir/invalidos/credencial_con_hash.json tests/Generador/fixtures/ir/invalidos/credencial_con_length.json tests/Generador/fixtures/ir/invalidos/credencial_exportable.json tests/Generador/fixtures/ir/invalidos/credencial_headless.json tests/Generador/fixtures/ir/invalidos/credencial_obligatoria.json tests/Generador/fixtures/ir/invalidos/credencial_plana.json && git -c core.fsmonitor=false commit -m "feat(import): clase credential en el contrato del IR (cifrada, opcional, sin hash de búsqueda, nunca exportable ni expuesta en headless), con su regla en ValidadorIr y en el corpus" --only -- data-py/src/hefesto_data/importer/ir_validation.py generador/Importador/Emisor/Datos/Esquema.php generador/Importador/Ir/ValidadorIr.php schemas/ir/modulo-ir-v1.schema.json schemas/ir/modulo-ir.tsp tests/Generador/Importador/CredencialesIrTest.php tests/Generador/Importador/EsquemasIrTest.php tests/Generador/fixtures/ir/esperados.json tests/Generador/fixtures/ir/invalidos/credencial_con_default.json tests/Generador/fixtures/ir/invalidos/credencial_con_hash.json tests/Generador/fixtures/ir/invalidos/credencial_con_length.json tests/Generador/fixtures/ir/invalidos/credencial_exportable.json tests/Generador/fixtures/ir/invalidos/credencial_headless.json tests/Generador/fixtures/ir/invalidos/credencial_obligatoria.json tests/Generador/fixtures/ir/invalidos/credencial_plana.json`
7. Verdes, cada uno con `1`, en este orden:
   - `~/bin/carga-segura cred-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/CredencialesIrTest.php tests/Generador/Importador/EsquemasIrTest.php tests/Generador/Importador/ValidadorIrTest.php tests/Generador/Importador/ContratoIrTspTest.php tests/Generador/Importador/Emisores/NombresYEsquemaTest.php`
   - `~/bin/carga-segura cred-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_ir_validation.py`
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/ir_validation.py generador/Importador/Emisor/Datos/Esquema.php generador/Importador/Ir/ValidadorIr.php schemas/ir/modulo-ir-v1.schema.json schemas/ir/modulo-ir.tsp tests/Generador/Importador/CredencialesIrTest.php tests/Generador/Importador/EsquemasIrTest.php tests/Generador/fixtures/ir/esperados.json tests/Generador/fixtures/ir/invalidos/credencial_con_default.json tests/Generador/fixtures/ir/invalidos/credencial_con_hash.json tests/Generador/fixtures/ir/invalidos/credencial_con_length.json tests/Generador/fixtures/ir/invalidos/credencial_exportable.json tests/Generador/fixtures/ir/invalidos/credencial_headless.json tests/Generador/fixtures/ir/invalidos/credencial_obligatoria.json tests/Generador/fixtures/ir/invalidos/credencial_plana.json "`
   - `env -C data-py uv run --no-sync ruff check src/hefesto_data/importer/ir_validation.py`
   - `env -C data-py uv run --no-sync ruff format --check src/hefesto_data/importer/ir_validation.py`
   - `vendor/bin/pint --test generador/Importador/Emisor/Datos/Esquema.php generador/Importador/Ir/ValidadorIr.php tests/Generador/Importador/CredencialesIrTest.php tests/Generador/Importador/EsquemasIrTest.php`

**Criterios de aceptación**
- Un commit que toca exactamente los 15 archivos. El enum termina en `"credential"` en los tres lugares (JSON Schema,
  TypeSpec, `Esquema::CLASIFICACIONES`), en ese orden.
- PHP (`CredencialesIrTest.php`) y Python (`test_importer_credenciales.py`) rechazan con código `esquema`, y en la
  ruta exacta, una credencial en claro, con hash de búsqueda, exportable, con `arcop_erasable` `retain_legal` o
  `anonymize`, obligatoria, con `default` o con `length`. Con `headless_pii` rechaza `CredencialesIrTest.php` una entidad
  con credencial expuesta en headless (en Python lo cubre el corpus: `credencial_headless.json` en
  `test_importer_ir_validation.py`, que comprueba el código). En el corpus, los seis inválidos de esquema fijan la
  ruta exacta en `CredencialesIrTest.php` y en `test_importer_credenciales.py`; `ValidadorIrTest.php` y
  `test_importer_ir_validation.py` solo exigen el código, que el enum sin la regla nueva ya produce.

## Tarea 2 — Etiquetador: reconoce credenciales (nombre y `format: password`) y las endurece

Depende de la Tarea 1 (el esquema debe aceptar `credential`).

Rutas permitidas: `data-py/src/hefesto_data/importer/security_tagger.py`,
`data-py/src/hefesto_data/importer/synthesizer.py`, `data-py/src/hefesto_data/importer/parsers/openapi.py`,
`data-py/tests/importer/test_importer_credenciales.py` (nuevo),
`data-py/tests/importer/test_importer_security_tagger.py`, `data-py/tests/importer/test_importer_openapi.py`.

**Pasos**
1. Crear `data-py/tests/importer/test_importer_credenciales.py` con este contenido exacto (un caso por variante:
   41 positivas sobre el IR, 7 sin normalizar —camelCase y `ñ`, que el IR no admite como identificador— y 21
   negativas; ya formateado con `ruff format`):

```python
"""Campos de credenciales: clasificación `credential`, cifrada, nunca exportable ni con hash."""

import json
from pathlib import Path, PurePosixPath
from typing import Any

import pytest
from importer_resumenes import col, resumen, tabla

from hefesto_data.importer.ir_validation import ir_errors
from hefesto_data.importer.parsers.openapi import OPENAPI
from hefesto_data.importer.security_tagger import RANK, harden, is_credential, tag_ir
from hefesto_data.importer.synthesizer import synthesize

PUBLICO = {
    "classification": "public",
    "storage": "plain",
    "searchable_hash": False,
    "arcop_exportable": False,
    "arcop_erasable": "not_applicable",
}
CREDENCIAL = {
    "classification": "credential",
    "storage": "encrypted_seguro",
    "searchable_hash": False,
    "arcop_exportable": False,
    "arcop_erasable": "purge",
}


def _campo(nombre: str, tipo: str = "string", **extra: Any) -> dict[str, Any]:
    return {"name": nombre, "type": tipo, "nullable": False, "security": dict(PUBLICO), **extra}


def _ir(tabla_: str, *campos: dict[str, Any], expone: bool = False) -> dict[str, Any]:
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
                "table": tabla_,
                "soft_deletes": False,
                "auditable": True,
                "rls_isolated": False,
                "expose_headless": expone,
                "fields": [_campo("id", "bigint", primary=True), *campos],
                "relations": [],
                "state_machine": None,
            }
        ],
        "business_rules": [],
    }


def _campo_de(ir: dict[str, Any], nombre: str) -> dict[str, Any]:
    return next(f for f in ir["entities"][0]["fields"] if f["name"] == nombre)


# Una fila por variante exigida: nombre del campo y tipo IR.
VARIANTES = [
    ("password", "string"),
    ("user_password", "string"),
    ("password_hash", "string"),
    ("passwd", "string"),
    ("pwd", "string"),
    ("contrasenia", "string"),
    ("passphrase", "text"),
    ("token", "string"),
    ("access_token", "text"),
    ("refresh_token", "text"),
    ("remember_token", "string"),
    ("auth_token", "string"),
    ("api_token", "uuid"),
    ("api_tokens", "json"),
    ("secret", "string"),
    ("secrets", "json"),
    ("client_secret", "string"),
    ("webhook_secret", "string"),
    ("two_factor_secret", "text"),
    ("secret_key", "string"),
    ("secret_access_key", "string"),
    ("api_key", "string"),
    ("apikey", "string"),
    ("private_key", "text"),
    ("credential", "string"),
    ("credentials", "json"),
    ("oauth_credentials", "json"),
    ("two_factor_recovery_codes", "text"),
    ("clave_secreta", "string"),
    ("token_value", "string"),
    ("secret_value", "string"),
    ("jwt", "text"),
    ("signing_key", "text"),
    ("encryption_key", "string"),
    ("master_key", "string"),
    ("access_key", "string"),
    ("passcode", "string"),
    ("ssh_key", "text"),
    ("session_key", "string"),
    ("api_token_hash", "string"),
    ("remember_token_digest", "string"),
]


@pytest.mark.parametrize("nombre,tipo", VARIANTES, ids=[v[0] for v in VARIANTES])
def test_cada_variante_de_credencial_queda_clasificada(nombre: str, tipo: str) -> None:
    extra: dict[str, Any] = {"unique": True}
    if tipo == "string":
        extra["length"] = 255
        extra["default"] = "cambiar"
    ir, avisos = tag_ir(_ir("integraciones", _campo(nombre, tipo, **extra)))
    campo = _campo_de(ir, nombre)
    assert campo["security"] == CREDENCIAL
    assert campo["type"] == tipo  # una credencial no cambia de tipo
    assert campo["nullable"] is True  # el CRUD generado no la gestiona: no puede ser obligatoria
    assert "default" not in campo  # un default de credencial es un secreto escrito en el código
    assert "length" not in campo and "unique" not in campo
    assert any("credencial" in a and f"integraciones.{nombre}" in a for a in avisos)
    assert ir_errors(ir) == []


# Nombres del código origen antes de pasar a snake_case (el IR solo admite [a-z0-9_]).
SIN_NORMALIZAR = [
    "contraseña",
    "accessToken",
    "clientSecret",
    "apiKey",
    "APIKey",
    "tokenValue",
    "signingKey",
]


@pytest.mark.parametrize("nombre", SIN_NORMALIZAR)
def test_variantes_camel_y_con_tilde_se_reconocen(nombre: str) -> None:
    assert is_credential(nombre, "string") is True


NEGATIVOS = [
    ("token_count", "string"),
    ("tokenizer", "string"),
    ("tokenable_type", "string"),
    ("token_expires_at", "datetime"),
    ("max_tokens", "int"),
    ("secretaria", "string"),
    ("secretaria_general", "string"),
    ("secret_question", "string"),
    ("is_secret", "boolean"),
    ("has_password", "boolean"),
    ("password_changed_at", "datetime"),
    ("passport", "string"),
    ("keyword", "string"),
    ("clave", "string"),
    ("palabra_clave", "string"),
    ("primary_key_name", "string"),
    ("tokens_used", "string"),
    ("token_limit", "string"),
    ("public_key", "text"),
    ("foreign_key", "string"),
    ("sort_key", "string"),
]


@pytest.mark.parametrize("nombre,tipo", NEGATIVOS, ids=[v[0] for v in NEGATIVOS])
def test_falsos_positivos_quedan_publicos(nombre: str, tipo: str) -> None:
    ir, avisos = tag_ir(_ir("integraciones", _campo(nombre, tipo), expone=True))
    campo = _campo_de(ir, nombre)
    assert campo["security"] == PUBLICO
    assert campo["nullable"] is False
    assert ir["entities"][0]["expose_headless"] is True
    assert avisos == []


def test_is_credential_mira_el_ultimo_token_y_el_tipo() -> None:
    assert is_credential("access_token", "string") is True
    assert is_credential("token_count", "string") is False
    assert is_credential("password", "boolean") is False
    assert is_credential("password", "email") is False


def test_credencial_es_el_rango_mas_alto() -> None:
    assert RANK["credential"] > max(v for k, v in RANK.items() if k != "credential")


def test_credencial_gana_a_pii_y_le_quita_hash_y_exportacion() -> None:
    # `rut_token`: la regla de RUT propone hash de búsqueda; la credencial lo anula.
    ir, _ = tag_ir(_ir("clientes", _campo("rut_token", "string")))
    campo = _campo_de(ir, "rut_token")
    assert campo["security"] == CREDENCIAL
    assert campo["type"] == "string"  # no pasa a rut_cl
    assert ir_errors(ir) == []


def test_harden_con_credencial_fija_la_forma_segura() -> None:
    salud = {
        "classification": "health",
        "storage": "encrypted_seguro",
        "searchable_hash": True,
        "arcop_exportable": True,
        "arcop_erasable": "anonymize",
    }
    assert harden(salud, dict(CREDENCIAL)) == CREDENCIAL
    assert harden(dict(CREDENCIAL), salud) == CREDENCIAL


def test_credencial_apaga_headless() -> None:
    ir, _ = tag_ir(_ir("integraciones", _campo("api_key"), expone=True))
    assert ir["entities"][0]["expose_headless"] is False


def test_credencial_ya_clasificada_pero_debilitada_se_endurece_aunque_el_nombre_no_coincida() -> (
    None
):
    debil = {
        **CREDENCIAL,
        "storage": "plain",
        "searchable_hash": True,
        "arcop_exportable": True,
        "arcop_erasable": "retain_legal",
    }
    entrada = _campo("clave", "string", security=debil, nullable=False, default="x", length=20)
    ir, avisos = tag_ir(_ir("integraciones", entrada, expone=True))
    campo = _campo_de(ir, "clave")
    assert campo["security"] == CREDENCIAL
    assert campo["nullable"] is True
    assert "default" not in campo and "length" not in campo
    assert ir["entities"][0]["expose_headless"] is False
    assert any("integraciones.clave" in a for a in avisos)
    assert ir_errors(ir) == []


def test_credencial_ya_clasificada_conserva_su_tipo_aunque_el_nombre_pida_otro() -> None:
    # `email` propondría el tipo `email`; una credencial (`format: password`) sigue en `string`.
    entrada = _campo("email", "string", security=dict(CREDENCIAL), nullable=True)
    ir, _ = tag_ir(_ir("integraciones", entrada))
    assert _campo_de(ir, "email")["type"] == "string"
    assert _campo_de(ir, "email")["security"] == CREDENCIAL


def test_credencial_ya_clasificada_se_conserva_y_es_idempotente() -> None:
    entrada = _campo("clave", "string", security=dict(CREDENCIAL), nullable=True)
    ir, _ = tag_ir(_ir("integraciones", entrada))
    assert _campo_de(ir, "clave")["security"] == CREDENCIAL
    otra_vez, avisos = tag_ir(ir)
    assert otra_vez == ir
    assert avisos == []


@pytest.mark.parametrize(
    "seguridad,campo,ruta",
    [
        ({"storage": "plain"}, {}, "/entities/0/fields/1/security/storage"),
        ({"searchable_hash": True}, {}, "/entities/0/fields/1/security/searchable_hash"),
        ({"arcop_exportable": True}, {}, "/entities/0/fields/1/security/arcop_exportable"),
        ({"arcop_erasable": "retain_legal"}, {}, "/entities/0/fields/1/security/arcop_erasable"),
        ({"arcop_erasable": "anonymize"}, {}, "/entities/0/fields/1/security/arcop_erasable"),
        ({}, {"nullable": False}, "/entities/0/fields/1/nullable"),
        ({}, {"default": "cambiar"}, "/entities/0/fields/1/default"),
        ({}, {"length": 255}, "/entities/0/fields/1/length"),
    ],
    ids=[
        "en_claro",
        "con_hash",
        "exportable",
        "retain_legal",
        "anonymize",
        "obligatoria",
        "con_default",
        "con_length",
    ],
)
def test_el_esquema_rechaza_una_credencial_debil(
    seguridad: dict[str, Any], campo: dict[str, Any], ruta: str
) -> None:
    base = {"security": {**CREDENCIAL, **seguridad}, "nullable": True}
    ir = _ir("integraciones", _campo("clave", **{**base, **campo}))
    errores = ir_errors(ir)
    assert [(e["codigo"], e["ruta"]) for e in errores] == [("esquema", ruta)]


# Los seis inválidos del corpus (veterinaria + `api_key` en la posición 6) fallan solo por su regla,
# en su ruta exacta: el código `esquema` a secas no prueba nada (`credential` ya falla el enum).
RAIZ = Path(__file__).resolve().parents[3]
INVALIDOS = RAIZ / "tests" / "Generador" / "fixtures" / "ir" / "invalidos"


@pytest.mark.skipif(not INVALIDOS.is_dir(), reason="el corpus de paridad no viaja")
@pytest.mark.parametrize(
    "archivo,ruta",
    [
        ("credencial_plana.json", "/entities/0/fields/6/security/storage"),
        ("credencial_con_hash.json", "/entities/0/fields/6/security/searchable_hash"),
        ("credencial_exportable.json", "/entities/0/fields/6/security/arcop_exportable"),
        ("credencial_obligatoria.json", "/entities/0/fields/6/nullable"),
        ("credencial_con_default.json", "/entities/0/fields/6/default"),
        ("credencial_con_length.json", "/entities/0/fields/6/length"),
    ],
)
def test_el_corpus_rechaza_cada_credencial_debil_en_su_ruta_exacta(archivo: str, ruta: str) -> None:
    documento = json.loads((INVALIDOS / archivo).read_text(encoding="utf-8"))
    assert [(e["codigo"], e["ruta"]) for e in ir_errors(documento)] == [("esquema", ruta)]


def test_format_password_de_openapi_llega_como_raw_type_password() -> None:
    spec = (
        '{"openapi": "3.0.3", "components": {"schemas": {"Cuenta": {"type": "object",'
        ' "properties": {"id": {"type": "integer"},'
        ' "clave": {"type": "string", "format": "password", "maxLength": 64}}}}}}'
    )
    resultado = OPENAPI.parse(PurePosixPath("openapi.json"), spec)
    columnas = {c["name"]: c for c in resultado.tables[0]["columns"]}
    assert columnas["clave"]["raw_type"] == "password"
    assert columnas["clave"]["length"] is None


def test_raw_type_password_se_sintetiza_como_credencial_aunque_el_nombre_no_lo_diga() -> None:
    ir, avisos = synthesize(
        resumen(tabla("cuentas", col("id", "bigint", primary=True), col("clave", "password"))),
        slug="cuentas",
    )
    campo = _campo_de(ir, "clave")
    assert campo["type"] == "string"
    assert campo["security"] == CREDENCIAL
    assert campo["nullable"] is True
    assert any("cuentas.clave" in a and "credencial" in a for a in avisos)
```

2. Rojo (probado: `ImportError: cannot import name 'is_credential'` al recolectar, salida distinta de 0):
   `bash "$S/verificar.sh" i141-fix-credenciales-r2 2 --rojo '~/bin/carga-segura cred-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_credenciales.py'`
   2 bis. Segundo rojo, caso por caso. Agrega al final de `data-py/src/hefesto_data/importer/security_tagger.py`
   exactamente estas dos líneas (un stub provisional, precedido de dos líneas en blanco):
   `def is_credential(field_name: str, field_type: str) -> bool:` y `    return False`. Con él los parametrizados fallan
   como aserciones, no por el `ImportError`: corre el rojo (la evidencia debe mostrar al menos 41 fallos) y, aparte,
   los 21 negativos, que deben pasar:
   `bash "$S/verificar.sh" i141-fix-credenciales-r2 2 --rojo '~/bin/carga-segura cred-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_credenciales.py'`
   `bash "$S/verificar.sh" i141-fix-credenciales-r2 2 '~/bin/carga-segura cred-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_credenciales.py -k falsos_positivos'`
   El conteo de «al menos 41 fallos» es evidencia para quien revisa `verificacion.txt`, no un criterio que se
   verifique solo. El comando `-k falsos_positivos` se repite literal en los verdes del paso 7, ya sin el stub, para
   que su último resultado en `verificacion.txt` sea verde.
   Después BORRA el stub (el archivo vuelve a su estado de `HEAD`: `git diff --quiet -- data-py/src/hefesto_data/importer/security_tagger.py`
   sale 0) antes del paso 3, porque el diff del paso 3 añade la función real.
3. Aplicar exactamente estos cambios en el código:

```diff
--- a/data-py/src/hefesto_data/importer/parsers/openapi.py
+++ b/data-py/src/hefesto_data/importer/parsers/openapi.py
@@ -47,6 +47,8 @@ _VERSION_KEY = re.compile(r"""(?:^|[{,\s])["']?(?:openapi|swagger)["']?\s*:""")
 # 40 caracteres: en snake_case (un `_` por joroba) nunca pasa de los 63 del identificador del IR.
 _NAME = re.compile(r"^[A-Za-z][A-Za-z0-9_]{0,39}$", re.ASCII)
 _STRING_FORMATS = {"uuid": "uuid", "email": "email", "date": "date", "date-time": "datetime"}
+# `format: password` sale como raw_type propio: el sintetizador lo clasifica como credencial.
+_CREDENTIAL_FORMATS = frozenset({"password"})
 _ID_TYPES = frozenset({"uuid", "int", "bigint", "string"})
 _COMPOSERS = ("allOf", "anyOf", "oneOf")
 
@@ -261,7 +263,9 @@ class _Extractor:
             kind = kinds[0] if len(kinds) == 1 and len(kind) <= 8 else None
         fmt = schema.get("format")
         result = _Scalar("json", nullable)
-        if kind == "string":
+        if kind == "string" and isinstance(fmt, str) and fmt in _CREDENTIAL_FORMATS:
+            result.raw_type = fmt
+        elif kind == "string":
             result.raw_type = (
                 _STRING_FORMATS.get(fmt, "string") if isinstance(fmt, str) else "string"
             )
--- a/data-py/src/hefesto_data/importer/security_tagger.py
+++ b/data-py/src/hefesto_data/importer/security_tagger.py
@@ -1,8 +1,9 @@
 """Etiquetador de seguridad: determinista por diccionario y monótono (solo endurece).
 
 Corre antes y después del overlay. Nunca baja una clasificación, nunca pasa de
-`encrypted_seguro` a `plain` ni `searchable_hash` de true a false, y deja
-`expose_headless=false` en toda entidad con un campo PII.
+`encrypted_seguro` a `plain` ni `searchable_hash` de true a false (única excepción:
+una credencial pierde el hash de búsqueda y la exportación ARCOP), y deja
+`expose_headless=false` en toda entidad con un campo PII o credencial.
 """
 
 import copy
@@ -22,6 +23,7 @@ RANK: dict[str, int] = {
     "pii_sensitive": 4,
     "financial": 5,
     "health": 5,
+    "credential": 6,
 }
 TEXT_TYPES = frozenset({"string", "text"})
 PERSON_TABLES = frozenset(
@@ -110,6 +112,55 @@ RULES: tuple[Rule, ...] = (
 )
 
 
+# Credenciales (contraseñas, tokens, claves de API, secretos). Solo en tipos que pueden guardar
+# un secreto: `password_changed_at` (datetime) o `has_password` (boolean) no son credenciales.
+CREDENTIAL_TYPES = frozenset({"string", "text", "uuid", "json"})
+# Último token del nombre: `access_token`, `client_secret`; no `token_count` ni `secret_question`.
+CREDENTIAL_SUFFIXES = frozenset({"token", "tokens", "secret", "secrets", "jwt", "jwts"})
+# `<calificador> key`: claves que firman, cifran o autentican (no `public_key` ni `sort_key`).
+CREDENTIAL_KEY_QUALIFIERS = (
+    "api",
+    "private",
+    "secret",
+    "signing",
+    "encryption",
+    "decryption",
+    "master",
+    "hmac",
+    "auth",
+    "access",
+)
+# Secuencia contigua de palabras completas en cualquier posición (`secretaria` no es `secret`).
+CREDENTIAL_SEQUENCES: tuple[tuple[str, ...], ...] = (
+    ("password",),
+    ("passwd",),
+    ("pwd",),
+    ("passphrase",),
+    ("contrasena",),
+    ("contrasenia",),
+    ("credential",),
+    ("credentials",),
+    ("apikey",),
+    *((qualifier, "key") for qualifier in CREDENTIAL_KEY_QUALIFIERS),
+    ("token", "value"),
+    ("secret", "value"),
+    ("recovery", "codes"),
+    ("clave", "secreta"),
+    ("passcode",),
+    ("ssh", "key"),
+    ("session", "key"),
+    ("token", "hash"),
+    ("token", "digest"),
+)
+CREDENTIAL: dict[str, Any] = {
+    "classification": "credential",
+    "storage": "encrypted_seguro",
+    "searchable_hash": False,
+    "arcop_exportable": False,
+    "arcop_erasable": "purge",
+}
+
+
 def tokens(name: str) -> tuple[str, ...]:
     """camelCase → `_`, sin tildes, minúsculas; separa por todo lo que no es [a-z0-9]."""
     spaced = re.sub(r"(?<=[a-z0-9])(?=[A-Z])", "_", name)
@@ -150,11 +201,28 @@ def match_rule(field_name: str, table: str) -> Rule | None:
     return best
 
 
+def is_credential(field_name: str, field_type: str) -> bool:
+    if field_type not in CREDENTIAL_TYPES:
+        return False
+    found = tokens(field_name)
+    return bool(found) and (
+        found[-1] in CREDENTIAL_SUFFIXES or any(_contains(found, s) for s in CREDENTIAL_SEQUENCES)
+    )
+
+
 def harden(current: dict[str, Any], proposed: dict[str, Any]) -> dict[str, Any]:
-    """Une dos etiquetas sin bajar nunca la seguridad (ante empate de rango gana la actual)."""
+    """Une dos etiquetas sin bajar nunca la seguridad (ante empate de rango gana la actual).
+
+    Excepción: si gana `credential`, el resultado es la forma fija `CREDENTIAL`, que
+    quita el hash de búsqueda y la exportación ARCOP que traían las etiquetas de entrada.
+    """
     wins = RANK[proposed["classification"]] > RANK[current["classification"]]
     winner, other = (proposed, current) if wins else (current, proposed)
     classification = winner["classification"]
+    if classification == "credential":
+        # Única excepción a la suma: el hash de búsqueda de un secreto es un oráculo y una
+        # credencial nunca sale en una exportación ARCOP.
+        return dict(CREDENTIAL)
     pii = classification in PII_CLASSES
     erasable = winner["arcop_erasable"]
     if erasable == "not_applicable":
@@ -183,17 +251,42 @@ def _proposal(rule: Rule) -> dict[str, Any]:
     }
 
 
+def _credential_shape(table: str, field: dict[str, Any], warnings: list[str]) -> None:
+    """El CRUD generado no gestiona credenciales: columna opcional y sin default."""
+    changed = field["nullable"] is not True or "default" in field
+    field["nullable"] = True
+    field.pop("default", None)
+    if changed:
+        warnings.append(
+            f"{table}.{field['name']}: credencial cifrada y fuera de los emisores; "
+            "queda nullable y sin default"
+        )
+
+
 def tag_ir(ir: dict[str, Any]) -> tuple[dict[str, Any], list[str]]:
     """Copia endurecida del IR y avisos. No muta la entrada."""
     result = copy.deepcopy(ir)
     warnings: list[str] = []
     for entity in result["entities"]:
         for field in entity["fields"]:
+            # También cuenta la ya clasificada (p. ej. `format: password`): conserva su tipo.
+            credential = (
+                is_credential(field["name"], field["type"])
+                or field["security"]["classification"] == "credential"
+            )
             rule = match_rule(field["name"], entity["table"])
             if rule is not None:
                 field["security"] = harden(field["security"], _proposal(rule))
-                if rule.semantic_type is not None and field["type"] in TEXT_TYPES:
+                if (
+                    rule.semantic_type is not None
+                    and field["type"] in TEXT_TYPES
+                    and not credential
+                ):
                     field["type"] = rule.semantic_type
+            if credential:
+                # Endurece también una credencial ya clasificada pero debilitada (plain, hash…).
+                field["security"] = harden(field["security"], dict(CREDENTIAL))
+                _credential_shape(entity["table"], field, warnings)
             if field["security"]["storage"] != "encrypted_seguro":
                 continue
             if field.get("primary") is True:
@@ -208,6 +301,10 @@ def tag_ir(ir: dict[str, Any]) -> tuple[dict[str, Any], list[str]]:
                     "(la búsqueda exacta va por el hash)"
                 )
             field.pop("length", None)
-        if any(f["security"]["classification"] in PII_CLASSES for f in entity["fields"]):
+        if any(
+            f["security"]["classification"] in PII_CLASSES
+            or f["security"]["classification"] == "credential"
+            for f in entity["fields"]
+        ):
             entity["expose_headless"] = False
     return result, warnings
--- a/data-py/src/hefesto_data/importer/synthesizer.py
+++ b/data-py/src/hefesto_data/importer/synthesizer.py
@@ -15,7 +15,7 @@ from hefesto_data.importer.ir_validation import (
     schema_errors,
     validate_ir,
 )
-from hefesto_data.importer.security_tagger import singular, tag_ir
+from hefesto_data.importer.security_tagger import CREDENTIAL, singular, tag_ir
 
 SLUG = re.compile(r"^[a-z][a-z0-9_]{1,39}$", re.ASCII)
 VERSION = re.compile(r"^\d+\.\d+\.\d+$", re.ASCII)
@@ -38,6 +38,7 @@ TYPE_MAP: dict[str, str] = {
             "charfield",
             "slugfield",
             "urlfield",
+            "password",
         ),
         "string",
     ),
@@ -393,6 +394,9 @@ class _Synth:
             field["default"] = default
         internal = column["name"] in fk_columns or column["name"] == tenant
         field["security"] = {**PUBLIC, "classification": "internal" if internal else "public"}
+        # `format: password` de OpenAPI: credencial aunque el nombre no lo diga.
+        if raw == "password":
+            field["security"] = dict(CREDENTIAL)
         return field
 
     def _default(self, where: str, value: Any, field: dict[str, Any]) -> Any:
```

   Ojo con bandit: **no** agregar `"password": "password"` a `_STRING_FORMATS` (bandit B105 lo marca como contraseña
   escrita en el código y el job falla); por eso va en el `frozenset` `_CREDENTIAL_FORMATS`.
4. Ajustar dos tests existentes, exactamente así (el de OpenAPI fijaba el comportamiento viejo; el de monotonía
   generaba credenciales con hash o exportables, que el esquema ahora rechaza):

```diff
--- a/data-py/tests/importer/test_importer_openapi.py
+++ b/data-py/tests/importer/test_importer_openapi.py
@@ -32,7 +32,7 @@
         ({"type": "string", "format": "email", "maxLength": 80}, "email", {"length": None}),
         ({"type": "string", "format": "date"}, "date", {}),
         ({"type": "string", "format": "date-time"}, "datetime", {}),
-        ({"type": "string", "format": "password"}, "string", {}),
+        ({"type": "string", "format": "password"}, "password", {}),
         ({"type": "integer"}, "int", {}),
         ({"type": "integer", "format": "int32"}, "int", {}),
         ({"type": "integer", "format": "int64"}, "bigint", {}),
--- a/data-py/tests/importer/test_importer_security_tagger.py
+++ b/data-py/tests/importer/test_importer_security_tagger.py
@@ -147,12 +147,23 @@
 
 
 CLASES = list(RANK)
+CREDENCIAL = {
+    "classification": "credential",
+    "storage": "encrypted_seguro",
+    "searchable_hash": False,
+    "arcop_exportable": False,
+    "arcop_erasable": "purge",
+}
 NOMBRES = ["rut", "email", "nombre", "diagnostico", "sueldo", "texto", "telefono", "direccion"]
 
 
 def _seguridades() -> list[dict[str, Any]]:
     salida = []
     for clase, cifrado, hash_ in itertools.product(CLASES, (False, True), (False, True)):
+        if clase == "credential":
+            if not hash_:  # el esquema exige una sola forma para una credencial
+                salida.append(dict(CREDENCIAL))
+            continue
         pii = clase not in ("public", "internal")
         salida.append(
             {
```

5. Formato: `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer tests/importer` (no debe cambiar
   nada si se copió tal cual).
6. Commit:
   `git add -- data-py/tests/importer/test_importer_credenciales.py && git -c core.fsmonitor=false commit -m "fix(import): el etiquetador clasifica contraseñas, tokens, claves y secretos como credential y endurece la que llegue debilitada (cifrada, opcional, sin default, fuera de headless), también por format: password" --only -- data-py/src/hefesto_data/importer/security_tagger.py data-py/src/hefesto_data/importer/synthesizer.py data-py/src/hefesto_data/importer/parsers/openapi.py data-py/tests/importer/test_importer_credenciales.py data-py/tests/importer/test_importer_security_tagger.py data-py/tests/importer/test_importer_openapi.py`
7. Verdes, cada uno con `2`, en este orden:
   - `~/bin/carga-segura cred-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_credenciales.py`
   - `~/bin/carga-segura cred-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_credenciales.py -k falsos_positivos`
   - `~/bin/carga-segura cred-py-todo -- env -C data-py uv run --no-sync pytest -q`
   - `env -C data-py uv run --no-sync ruff check .`
   - `env -C data-py uv run --no-sync ruff format --check .`
   - `~/bin/carga-segura cred-mypy -- env -C data-py uv run --no-sync mypy`
   - `env -C data-py uv run --no-sync bandit -q -r src`
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/parsers/openapi.py data-py/src/hefesto_data/importer/security_tagger.py data-py/src/hefesto_data/importer/synthesizer.py data-py/tests/importer/test_importer_credenciales.py data-py/tests/importer/test_importer_openapi.py data-py/tests/importer/test_importer_security_tagger.py "`
   - `! git diff HEAD~1 HEAD | grep -E "^\+.*(# noqa|# type: ignore|# nosec)"`

**Criterios de aceptación**
- Un commit con los 6 archivos. Cada variante pedida (password, token, api_key, secret, client_secret, private_key,
  credential(s), `*_token`, passwd/pwd/apikey/secret_key, token_value, jwt, signing_key, encryption_key y las demás
  de la tabla) tiene su caso y queda `credential`; los 21 negativos quedan `public`; una credencial ya clasificada
  pero debilitada se endurece aunque el nombre no coincida.
- La suite completa de data-py, ruff, mypy y bandit en verde.

## Tarea 3 — Emisores de UI y API: Filament excluye la credencial; FastAPI, migración y TypeSpec quedan fijados por test

Depende de la Tarea 1.

Rutas permitidas: `generador/Importador/Emisor/ReglasUi.php`, `generador/Importador/Emisor/FilamentResourceEmitter.php`,
`tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php` (nuevo).

**Pasos**
1. Crear `tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ayuda-emisores-ui.php';

use Generador\Importador\Emisor\FastApiModuleEmitter;
use Generador\Importador\Emisor\FilamentResourceEmitter;
use Generador\Importador\Emisor\MigracionPortableEmitter;
use Generador\Importador\Emisor\ReglasUi;
use Generador\Importador\Emisor\TypeSpecModuloEmitter;
use Generador\Importador\Ir\ModuloIr;

/** Veterinaria con una credencial `api_key` en Paciente, tal como la deja el etiquetador. */
function credencialesVeterinaria(): ModuloIr
{
    return uiIr(function (array $ir): array {
        $ir['entities'][0]['fields'][] = uiCampo('api_key', 'string', ['security' => [
            'classification' => 'credential',
            'storage' => 'encrypted_seguro',
            'searchable_hash' => false,
            'arcop_exportable' => false,
            'arcop_erasable' => 'purge',
        ]]);

        return $ir;
    });
}

it('ReglasUi::esCredencial distingue la credencial de un dato personal', function () {
    $ir = credencialesVeterinaria()->aArray();
    $porNombre = array_column($ir['entities'][0]['fields'], null, 'name');

    expect(ReglasUi::esCredencial($porNombre['api_key']))->toBeTrue()
        ->and(ReglasUi::esCredencial($porNombre['tutor_rut']))->toBeFalse()
        ->and(ReglasUi::esCredencial($porNombre['especie']))->toBeFalse();
});

it('FastAPI no publica la credencial en models.py ni en schema_polars.py', function () {
    $archivos = uiPorRuta((new FastApiModuleEmitter)->emitir(credencialesVeterinaria()));

    expect($archivos['data-py/veterinaria/models.py'])->not->toContain('api_key')
        ->and($archivos['data-py/veterinaria/schema_polars.py'])->not->toContain('api_key');
});

it('Filament no muestra la credencial ni en el formulario ni en la tabla', function () {
    $recurso = uiPorRuta((new FilamentResourceEmitter)->emitir(credencialesVeterinaria()))['app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php'];

    expect(uiMetodo($recurso, 'form'))->not->toContain("'api_key'")
        ->and(uiMetodo($recurso, 'table'))->not->toContain("'api_key'")
        ->and($recurso)->not->toContain('api_key')
        ->and(uiMetodo($recurso, 'form'))->toContain("'tutor_rut'");
});

it('la migración declara la credencial como columna text nullable y sin hash de búsqueda', function () {
    $migraciones = implode("\n", uiPorRuta((new MigracionPortableEmitter)->emitir(credencialesVeterinaria())));

    expect($migraciones)->toContain("\$table->text('api_key')->nullable();")
        ->and($migraciones)->not->toContain('api_key_hash');
});

it('el TypeSpec describe la credencial como @secret con su clasificación', function () {
    $tsp = uiPorRuta((new TypeSpecModuloEmitter)->emitir(credencialesVeterinaria()))[TypeSpecModuloEmitter::RUTA];

    expect($tsp)->toContain('security: classification=credential storage=encrypted_seguro searchable_hash=false arcop_exportable=false arcop_erasable=purge')
        ->and($tsp)->toContain("  @secret\n  `api_key`: string | null;");
});
```

2. Rojo (probado: 2 fallan —`Call to undefined method ReglasUi::esCredencial()` y
   `Expecting 'function form(Schema $schema)…' not to contain ''api_key''`—). Los 3 de FastAPI, migración y TypeSpec
   ya pasan desde la Tarea 1: son **pruebas de caracterización (guardas)**, no rojos; no cuentan para el rojo, que
   viene de `esCredencial` y del recurso Filament:
   `bash "$S/verificar.sh" i141-fix-credenciales-r2 3 --rojo '~/bin/carga-segura cred-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php'`
3. Aplicar exactamente estos cambios:

```diff
--- a/generador/Importador/Emisor/ReglasUi.php
+++ b/generador/Importador/Emisor/ReglasUi.php
@@ -65,6 +65,16 @@
             || ! in_array(self::seguridad($campo, 'classification'), ['public', 'internal'], true);
     }
 
+    /**
+     * Contraseña, token, clave de API o secreto: ningún emisor de UI ni de API lo publica.
+     *
+     * @param  array<string, mixed>  $campo
+     */
+    public static function esCredencial(array $campo): bool
+    {
+        return self::seguridad($campo, 'classification') === 'credential';
+    }
+
     /** @param  array<string, mixed>  $campo */
     public static function esHash(array $campo): bool
     {
--- a/generador/Importador/Emisor/FilamentResourceEmitter.php
+++ b/generador/Importador/Emisor/FilamentResourceEmitter.php
@@ -242,7 +242,7 @@
 
         foreach (ReglasUi::campos($entidad) as $campo) {
             $nombre = ReglasUi::identificador(ReglasUi::texto($campo, 'name'));
-            if ($nombre === $primaria || $nombre === $tenant || $nombre === $campoMaquina || ReglasUi::esHash($campo)) {
+            if ($nombre === $primaria || $nombre === $tenant || $nombre === $campoMaquina || ReglasUi::esHash($campo) || ReglasUi::esCredencial($campo)) {
                 continue;
             }
 
@@ -343,7 +343,7 @@
         foreach (ReglasUi::campos($entidad) as $campo) {
             $nombre = ReglasUi::identificador(ReglasUi::texto($campo, 'name'));
             $tipo = ReglasUi::texto($campo, 'type');
-            if ($nombre === $primaria || $nombre === $tenant || ReglasUi::esHash($campo) || $tipo === 'json') {
+            if ($nombre === $primaria || $nombre === $tenant || ReglasUi::esHash($campo) || ReglasUi::esCredencial($campo) || $tipo === 'json') {
                 continue;
             }
 
```

4. Formato: `vendor/bin/pint --dirty --format agent`.
5. Commit:
   `git add -- tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php && git -c core.fsmonitor=false commit -m "fix(import): el recurso Filament emitido nunca muestra ni edita una credencial, y tests que fijan su exclusión de FastAPI y su forma en la migración y el TypeSpec" --only -- generador/Importador/Emisor/ReglasUi.php generador/Importador/Emisor/FilamentResourceEmitter.php tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php`
6. Verdes, cada uno con `3`, en este orden:
   - `~/bin/carga-segura cred-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php tests/Generador/Importador/Emisores/FastApiModuleEmitterTest.php tests/Generador/Importador/Emisores/ReglasUiTest.php`
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/FilamentResourceEmitter.php generador/Importador/Emisor/ReglasUi.php tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php "`
   - `vendor/bin/pint --test generador/Importador/Emisor/ReglasUi.php generador/Importador/Emisor/FilamentResourceEmitter.php tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php`

**Criterios de aceptación**
- Un commit con los 3 archivos. El dorado de Filament de veterinaria no cambia (`FilamentResourceEmitterTest` verde).

## Tarea 4 — Eloquent: la credencial va en `$hidden`, con `encrypted` nativo o, si es el password de un autenticable, `hashed`

Depende de las Tareas 1 y 3 (`credential` en `Esquema::CLASIFICACIONES` y `ReglasUi::esCredencial()`).
**Orden con el plan `i141-fix-emisores-datos`**, que también edita
`generador/Importador/Emisor/ModeloEloquentEmitter.php`: va DESPUÉS de este plan, así que este plan parte del código
actual de ese archivo. Este cambio toca tres bloques de él (la línea de `$cifrados`, el bloque de `$hidden` y el
comienzo del `foreach` de `casts()`), un bloque de `Esquema.php` (`comprobarCampoEmitible`) y agrega un método a
`ReglasUi.php`. Si algún bloque «antes» del diff no aparece literal, escribe bloqueo.md con el archivo y el texto
actual de esas líneas y PARA: no resuelvas el conflicto.

Rutas permitidas: `generador/Importador/Emisor/ModeloEloquentEmitter.php`,
`generador/Importador/Emisor/Datos/Esquema.php`, `generador/Importador/Emisor/ReglasUi.php`,
`tests/Generador/Importador/Emisores/CredencialesModeloTest.php` (nuevo).

**Pasos**
1. Crear `tests/Generador/Importador/Emisores/CredencialesModeloTest.php` con este contenido exacto (datos de prueba
   sintéticos; la base es SQLite en memoria, como `EmisoresDeDatosTest.php:35-48`):

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ayuda-emisores-ui.php';

use App\Modulos\Credenciales\Models\Integracion;
use App\Modulos\Credenciales\Models\Usuario;
use Generador\Importador\Emisor\EmisoresDeDatos;
use Generador\Importador\Emisor\ModeloEloquentEmitter;
use Generador\Importador\Emisor\ReglasUi;
use Generador\Importador\Emisor\TypeSpecModuloEmitter;
use Generador\Importador\Ir\ModuloIr;
use Illuminate\Contracts\Encryption\DecryptException;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\Process;

/** @return array<string, mixed> la seguridad que el etiquetador pone a toda credencial */
function credModeloSeguridad(): array
{
    return [
        'classification' => 'credential',
        'storage' => 'encrypted_seguro',
        'searchable_hash' => false,
        'arcop_exportable' => false,
        'arcop_erasable' => 'purge',
    ];
}

/** Módulo `credenciales`: un autenticable (`usuarios`) y una entidad que guarda secretos recuperables. */
function credModeloIr(): ModuloIr
{
    $credencial = fn (string $nombre, string $tipo): array => emisoresCampo($nombre, $tipo, ['nullable' => true, 'security' => credModeloSeguridad()]);
    $ir = emisoresIrBase([
        emisoresEntidad('Usuario', 'usuarios', [
            emisoresCampo('id', 'bigint', ['primary' => true]),
            emisoresCampo('email', 'string'),
            $credencial('password', 'string'),
            $credencial('remember_token', 'string'),
            $credencial('api_tokens', 'json'),
        ]),
        emisoresEntidad('Integracion', 'integraciones', [
            emisoresCampo('id', 'bigint', ['primary' => true]),
            emisoresCampo('nombre', 'string'),
            $credencial('api_key', 'string'),
            $credencial('password', 'string'),
        ]),
    ]);
    $ir['module']['slug'] = 'credenciales';
    $ir['module']['name'] = 'Credenciales';

    return emisoresIrDe($ir);
}

/** Emite el módulo una vez por proceso, carga sus modelos y sube sus migraciones en la base del test. */
function credModeloInstalar(): void
{
    static $dir = null;
    if ($dir === null) {
        $nuevo = sys_get_temp_dir().'/credenciales-modelo-'.bin2hex(random_bytes(6));
        foreach (EmisoresDeDatos::predeterminados()->emitir(credModeloIr()) as $archivo) {
            $destino = "{$nuevo}/{$archivo->ruta}";
            is_dir(dirname($destino)) || mkdir(dirname($destino), 0755, true);
            file_put_contents($destino, $archivo->contenido);
        }
        foreach (glob("{$nuevo}/app/Modulos/Credenciales/Models/*.php") ?: [] as $php) {
            require_once $php;
        }
        $dir = $nuevo;
    }
    $migraciones = glob("{$dir}/database/migrations/*.php") ?: [];
    sort($migraciones);
    foreach ($migraciones as $migracion) {
        (require $migracion)->up();
    }
}

beforeEach(function () {
    config(['app.key' => 'base64:'.base64_encode(str_repeat('k', 32))]);
    app()->forgetInstance('encrypter');
    Crypt::clearResolvedInstance('encrypter');
    config([
        'database.connections.credenciales_sqlite' => ['driver' => 'sqlite', 'database' => ':memory:', 'prefix' => '', 'foreign_key_constraints' => true],
        'database.default' => 'credenciales_sqlite',
    ]);
});

afterEach(function () {
    DB::purge('credenciales_sqlite');
});

it('ReglasUi::esPasswordDeAutenticable reconoce solo las columnas de password de una tabla de usuarios', function (string $tabla, string $campo, bool $esperado) {
    expect(ReglasUi::esPasswordDeAutenticable($tabla, $campo))->toBe($esperado);
})->with([
    'users' => ['users', 'password', true],
    'usuarios' => ['usuarios', 'password', true],
    'con prefijo' => ['app_users', 'password', true],
    'con prefijo en castellano' => ['sis_usuarios', 'password', true],
    'passwd' => ['usuarios', 'passwd', true],
    'pwd' => ['users', 'pwd', true],
    'contrasena' => ['usuarios', 'contrasena', true],
    'contrasenia con prefijo' => ['sis_usuarios', 'contrasenia', true],
    'clave_secreta queda cifrada' => ['usuarios', 'clave_secreta', false],
    'contrasena fuera de usuarios' => ['integraciones', 'contrasena', false],
    'otra tabla' => ['integraciones', 'password', false],
    'tabla que solo termina en users' => ['superusers', 'password', false],
    'tabla derivada de users' => ['users_log', 'password', false],
    'otro campo del autenticable' => ['users', 'remember_token', false],
    'password_hash heredado' => ['users', 'password_hash', false],
]);

it('el modelo emitido hashea el password del autenticable y cifra las demás credenciales con el cast nativo', function () {
    $modelos = uiPorRuta((new ModeloEloquentEmitter)->emitir(credModeloIr()));
    $usuario = $modelos['app/Modulos/Credenciales/Models/Usuario.php'];
    $integracion = $modelos['app/Modulos/Credenciales/Models/Integracion.php'];

    expect($usuario)->toContain("            'password' => 'hashed',\n")
        ->and($usuario)->toContain("            'remember_token' => 'encrypted',\n")
        ->and($usuario)->toContain("            'api_tokens' => 'encrypted:array',\n")
        ->and($usuario)->toContain("    protected \$hidden = [\n        'password',\n        'remember_token',\n        'api_tokens',\n    ];")
        ->and($usuario)->not->toContain('EncryptedSeguro')
        ->and($integracion)->toContain("            'api_key' => 'encrypted',\n")
        ->and($integracion)->toContain("            'password' => 'encrypted',\n")
        ->and($integracion)->toContain("    protected \$hidden = [\n        'api_key',\n        'password',\n    ];")
        ->and($integracion)->not->toContain('EncryptedSeguro');
});

it('junto a datos personales, la credencial usa encrypted y los datos personales siguen con EncryptedSeguro', function () {
    $ir = uiIr(function (array $ir): array {
        $ir['entities'][0]['fields'][] = uiCampo('api_key', 'string', ['security' => credModeloSeguridad()]);

        return $ir;
    });
    $modelo = uiPorRuta((new ModeloEloquentEmitter)->emitir($ir))['app/Modulos/Veterinaria/Models/Paciente.php'];

    expect($modelo)->toContain("    protected \$hidden = [\n        'tutor_rut_hash',\n        'tutor_telefono_hash',\n        'api_key',\n    ];")
        ->and($modelo)->toContain("            'api_key' => 'encrypted',\n")
        ->and($modelo)->toContain("            'tutor_rut' => EncryptedSeguro::class,\n")
        ->and($modelo)->toContain("use Hefesto\\Shared\\Casts\\EncryptedSeguro;\n");
});

it('sin credenciales ni hashes el modelo no declara $hidden', function () {
    $modelo = uiPorRuta((new ModeloEloquentEmitter)->emitir(uiIr(null, 'minimo.json')));

    expect(implode("\n", $modelo))->not->toContain('$hidden');
});

it('en una base real la credencial se recupera, no se serializa y falla cerrado ante un valor sin cifrar', function () {
    credModeloInstalar();
    $integracion = new Integracion;
    $integracion->forceFill(['nombre' => 'pasarela', 'api_key' => 'clave-sintetica-123', 'password' => 'otra-sintetica-456'])->save();
    $fila = (array) DB::table('integraciones')->first();

    expect($fila['api_key'])->toBeString()->not->toBe('clave-sintetica-123')
        ->and(Crypt::decryptString((string) $fila['api_key']))->toBe('clave-sintetica-123')
        ->and(Crypt::decryptString((string) $fila['password']))->toBe('otra-sintetica-456')
        ->and($integracion->fresh()?->getAttribute('api_key'))->toBe('clave-sintetica-123')
        ->and($integracion->toArray())->not->toHaveKey('api_key')
        ->and($integracion->toArray())->not->toHaveKey('password')
        ->and($integracion->toJson())->not->toContain('sintetica');

    DB::table('integraciones')->update(['api_key' => 'texto plano heredado']);

    expect(fn () => $integracion->fresh()?->getAttribute('api_key'))->toThrow(DecryptException::class);
});

it('en una base real el password del autenticable queda hasheado e irrecuperable', function () {
    credModeloInstalar();
    $usuario = new Usuario;
    $usuario->forceFill([
        'email' => 'persona@example.test',
        'password' => 'secreto-sintetico',
        'remember_token' => 'recordar-sintetico',
        'api_tokens' => ['principal' => 'token-sintetico'],
    ])->save();
    $fila = (array) DB::table('usuarios')->first();

    expect(Hash::check('secreto-sintetico', (string) $fila['password']))->toBeTrue()
        ->and(fn () => Crypt::decryptString((string) $fila['password']))->toThrow(DecryptException::class)
        ->and(Crypt::decryptString((string) $fila['remember_token']))->toBe('recordar-sintetico')
        ->and((string) $fila['api_tokens'])->not->toContain('token-sintetico')
        ->and($usuario->fresh()?->getAttribute('api_tokens'))->toBe(['principal' => 'token-sintetico'])
        ->and($usuario->toJson())->not->toContain('sintetico')
        ->and($usuario->toArray())->not->toHaveKey('password');
});

it('caracterización: un password escrito en claro por fuera del modelo no autentica y no sale en JSON', function () {
    credModeloInstalar();
    $usuario = new Usuario;
    $usuario->forceFill(['email' => 'otra@example.test', 'password' => 'secreto-sintetico'])->save();

    DB::table('usuarios')->where('email', 'otra@example.test')->update(['password' => 'secreto-sintetico']);
    $fila = (array) DB::table('usuarios')->where('email', 'otra@example.test')->first();

    // `hashed` no valida al leer: el modelo devuelve el valor crudo. Lo que cierra el acceso es que el
    // password solo se compara con Hash::check, y un valor que no es un hash no autentica (según
    // `hashing.bcrypt.verify`, Hash::check lanza o devuelve false: ninguna de las dos acepta).
    try {
        $autentica = Hash::check('secreto-sintetico', (string) $fila['password']);
    } catch (RuntimeException) {
        $autentica = false;
    }

    expect($autentica)->toBeFalse()
        ->and($usuario->fresh()?->toJson())->not->toContain('sintetico');
});

it('el modulo.tsp con una credencial json (@secret sobre unknown) compila con el compilador fijado', function () {
    $tsp = (new TypeSpecModuloEmitter)->emitir(credModeloIr())[0]->contenido;
    $dir = sys_get_temp_dir().'/credenciales-tsp-'.bin2hex(random_bytes(6));
    mkdir($dir, 0o700);
    file_put_contents("{$dir}/modulo.tsp", $tsp);
    $proceso = new Process(['npx', '--no-install', 'tsp', 'compile', "{$dir}/modulo.tsp", '--no-emit', '--warn-as-error'], base_path('schemas/typespec'));
    $proceso->setTimeout(120);
    $proceso->run();
    (new Filesystem)->remove($dir);

    expect($tsp)->toContain("  @secret\n  `api_tokens`: unknown | null;")
        ->and($proceso->getExitCode())->toBe(0, $proceso->getOutput().$proceso->getErrorOutput());
})->skip(fn (): bool => seOmitePorHerramientaAusente(is_file(base_path('schemas/typespec/node_modules/.bin/tsp')) ? null : '@typespec/compiler (npm ci --ignore-scripts en schemas/typespec)'), 'compilar TypeSpec necesita el compilador instalado en schemas/typespec; en CI no se omite');
```

2. Rojo (los conteos son del 4-dic y no incluyen los casos del 6-dic —filas en castellano y compilación de
   TypeSpec—, que fallan por las mismas causas; probado sobre una copia con las Tareas 1–3 aplicadas, antes de agregar el test del password en
   claro: 13 fallan y 1 pasa —«sin credenciales ni hashes»—; el test nuevo también falla porque `credModeloInstalar()`
   lanza `ErrorDeEmision` al no poder emitir `api_tokens` json; 9 por `Call to undefined method ReglasUi::esPasswordDeAutenticable()`, 3 por
   `El campo cifrado api_tokens no puede ser json` y 1 porque el modelo trae `'api_key' => EncryptedSeguro::class`):
   `bash "$S/verificar.sh" i141-fix-credenciales-r2 4 --rojo '~/bin/carga-segura cred-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/CredencialesModeloTest.php'`
3. Aplicar exactamente estos cambios (el `git diff` de estos tres archivos debe ser este):

```diff
--- a/generador/Importador/Emisor/Datos/Esquema.php
+++ b/generador/Importador/Emisor/Datos/Esquema.php
@@ -345,7 +345,9 @@
 
     private function comprobarCampoEmitible(Campo $campo): void
     {
-        if ($campo->cifrado && in_array($campo->tipo, ['json', 'boolean'], true)) {
+        // Una credencial json se cifra con el cast nativo `encrypted:array`; EncryptedSeguro cifra solo texto.
+        $sinCifrado = $campo->clasificacion === 'credential' ? ['boolean'] : ['json', 'boolean'];
+        if ($campo->cifrado && in_array($campo->tipo, $sinCifrado, true)) {
             throw new ErrorDeEmision("El campo cifrado {$campo->nombre} no puede ser {$campo->tipo}: EncryptedSeguro cifra solo texto.");
         }
         if ($campo->hashBusqueda) {
--- a/generador/Importador/Emisor/ModeloEloquentEmitter.php
+++ b/generador/Importador/Emisor/ModeloEloquentEmitter.php
@@ -95,7 +95,9 @@
         $primaria = $entidad->primaria();
         $conHash = array_values(array_filter($entidad->campos, fn ($c) => $c->hashBusqueda));
         $enums = array_values(array_filter($entidad->campos, fn ($c) => $c->tipo === 'enum'));
-        $cifrados = array_filter($entidad->campos, fn ($c) => $c->cifrado);
+        // Una credencial no usa EncryptedSeguro (falla abierto ante texto plano): va con un cast nativo.
+        $cifrados = array_filter($entidad->campos, fn ($c) => $c->cifrado && $c->clasificacion !== 'credential');
+        $credenciales = array_values(array_filter($entidad->campos, fn ($c) => $c->clasificacion === 'credential'));
         $maquina = $entidad->maquina;
         $reglas = array_values(array_filter($esquema->reglas, fn ($r) => $r->entidad === $entidad->nombre));
 
@@ -155,8 +157,13 @@
             $bloques[] = '    protected $primaryKey = '.self::q($primaria->nombre).';';
         }
         $bloques[] = $this->propiedadLista('fillable', $this->rellenables($esquema, $entidad));
-        if ($conHash !== []) {
-            $bloques[] = $this->propiedadLista('hidden', array_map(fn ($c) => $c->nombre.'_hash', $conHash));
+        // Un hash de búsqueda y una credencial nunca salen en toArray()/toJson().
+        $ocultos = [
+            ...array_map(fn ($c) => $c->nombre.'_hash', $conHash),
+            ...array_map(fn ($c) => $c->nombre, $credenciales),
+        ];
+        if ($ocultos !== []) {
+            $bloques[] = $this->propiedadLista('hidden', $ocultos);
         }
         $casts = $this->casts($entidad);
         if ($casts !== []) {
@@ -282,6 +289,18 @@
         $casts = [];
         foreach ($entidad->campos as $campo) {
             $n = self::q($campo->nombre);
+            if ($campo->clasificacion === 'credential') {
+                // `encrypted` falla cerrado (un valor sin cifrar lanza al leerlo); `hashed` no valida al leer: el
+                // password se compara solo con Hash::check, que no acepta un valor que no es un hash.
+                $cast = match (true) {
+                    ReglasUi::esPasswordDeAutenticable($entidad->tabla, $campo->nombre) => 'hashed',
+                    $campo->tipo === 'json' => 'encrypted:array',
+                    default => 'encrypted',
+                };
+                $casts[] = "{$n} => ".self::q($cast);
+
+                continue;
+            }
             if ($campo->cifrado) {
                 $casts[] = "{$n} => EncryptedSeguro::class";
 
--- a/generador/Importador/Emisor/ReglasUi.php
+++ b/generador/Importador/Emisor/ReglasUi.php
@@ -75,6 +75,17 @@
         return self::seguridad($campo, 'classification') === 'credential';
     }
 
+    /**
+     * El IR no marca qué entidad es autenticable y el modelo emitido extiende siempre Model: se toma la
+     * convención de Laravel (tabla `users` o `usuarios`, con o sin prefijo; columna `password`) más las
+     * variantes de un sistema heredado en castellano (`passwd`, `pwd`, `contrasena`, `contrasenia`).
+     * Si además es credencial, se hashea; toda otra credencial se cifra.
+     */
+    public static function esPasswordDeAutenticable(string $tabla, string $campo): bool
+    {
+        return in_array($campo, ['password', 'passwd', 'pwd', 'contrasena', 'contrasenia'], true) && preg_match('/(?:^|_)(?:users|usuarios)$/D', $tabla) === 1;
+    }
+
     /** @param  array<string, mixed>  $campo */
     public static function esHash(array $campo): bool
     {
```

4. Formato: `vendor/bin/pint --dirty --format agent`.
5. Commit:
   `git add -- tests/Generador/Importador/Emisores/CredencialesModeloTest.php && git -c core.fsmonitor=false commit -m "fix(import): el modelo Eloquent emitido cifra las credenciales con el cast nativo encrypted (falla cerrado, a diferencia de EncryptedSeguro), hashea el password de un autenticable y las oculta al serializar" --only -- generador/Importador/Emisor/ModeloEloquentEmitter.php generador/Importador/Emisor/Datos/Esquema.php generador/Importador/Emisor/ReglasUi.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php`
6. Verdes, cada uno con `4`, en este orden:
   - `~/bin/carga-segura cred-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php tests/Generador/Importador/Emisores/NombresYEsquemaTest.php`
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/Datos/Esquema.php generador/Importador/Emisor/ModeloEloquentEmitter.php generador/Importador/Emisor/ReglasUi.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php "`
   - `vendor/bin/pint --test generador/Importador/Emisor/ModeloEloquentEmitter.php generador/Importador/Emisor/Datos/Esquema.php generador/Importador/Emisor/ReglasUi.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php`

**Criterios de aceptación**
- Un commit con los 4 archivos; el dorado `Paciente.php` de veterinaria no cambia (no tiene credenciales).
- En una base real: la credencial se lee igual a lo escrito, en la columna hay un texto cifrado que
  `Crypt::decryptString` recupera, no sale en `toArray()`/`toJson()`, y un valor escrito en claro por fuera del
  modelo lanza `DecryptException` al leerlo. El `password` de `usuarios` queda como hash que `Hash::check` valida y
  que no se descifra; no sale en JSON (la aserción de `toJson()` es la que depende del código emitido);
  el test «un password escrito en claro por fuera del modelo no autentica» es una prueba de caracterización del
  framework (`Hash::check` da `false` o lanza, según `hashing.bcrypt.verify`; `hashed` no valida al leer), no una
  garantía del cambio: la garantía es el test que fija el cast `hashed` y `$hidden` en el modelo emitido; una credencial `json` se
  guarda cifrada y vuelve como array.

## Tarea 5 — Tests emitidos: el password hasheado se verifica con `Hash::check`

Depende de la Tarea 4 (`ReglasUi::esPasswordDeAutenticable()`).

Rutas permitidas: `generador/Importador/Emisor/TestModuloEmitter.php`,
`tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php` (nuevo).

**Pasos**
1. Crear `tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ayuda-emisores-ui.php';

use Generador\Importador\Emisor\ArchivoEmitido;
use Generador\Importador\Emisor\TestModuloEmitter;
use Generador\Importador\Ir\ModuloIr;

/**
 * Entidad `Cuenta` en la tabla dada, con las credenciales pedidas tal como las deja el etiquetador.
 *
 * @param  list<string>  $credenciales
 */
function credTestModuloIr(string $tabla, array $credenciales): ModuloIr
{
    $campos = [emisoresCampo('id', 'bigint', ['primary' => true]), emisoresCampo('email', 'string')];
    foreach ($credenciales as $nombre) {
        $campos[] = emisoresCampo($nombre, 'string', ['nullable' => true, 'security' => [
            'classification' => 'credential',
            'storage' => 'encrypted_seguro',
            'searchable_hash' => false,
            'arcop_exportable' => false,
            'arcop_erasable' => 'purge',
        ]]);
    }

    return emisoresIrDe(emisoresIrBase([emisoresEntidad('Cuenta', $tabla, $campos)]));
}

function credTestModuloEmitido(ModuloIr $ir): string
{
    return uiPorRuta((new TestModuloEmitter)->emitir($ir))['tests/Feature/Modulos/Pruebas/ModuloTest.php'];
}

it('el test emitido verifica el password del autenticable con Hash::check y descifra las demás credenciales', function () {
    $test = credTestModuloEmitido(credTestModuloIr('usuarios', ['password', 'remember_token']));

    expect($test)->toContain("    foreach (['remember_token' => 'texto de prueba'] as \$campo => \$plano) {\n        expect(\$fila[\$campo])->toBeString()->not->toBe(\$plano)\n            ->and(Crypt::decryptString((string) \$fila[\$campo]))->toBe(\$plano);\n    }\n")
        ->and($test)->toContain("    foreach (['password' => 'texto de prueba'] as \$campo => \$plano) {\n        expect(\$fila[\$campo])->toBeString()->not->toBe(\$plano)\n            ->and(Hash::check(\$plano, (string) \$fila[\$campo]))->toBeTrue();\n    }\n")
        ->and($test)->toContain("use Illuminate\\Support\\Facades\\Crypt;\n")
        ->and($test)->toContain("use Illuminate\\Support\\Facades\\Hash;\n")
        ->and(emisoresSintaxisValida(new ArchivoEmitido('ModuloTest.php', $test)))->toBeTrue();
});

it('el test emitido verifica con Hash::check el password en castellano de una tabla de usuarios', function (string $campo) {
    $test = credTestModuloEmitido(credTestModuloIr('usuarios', [$campo]));

    expect($test)->toContain('Hash::check($plano, (string) $fila[$campo])')
        ->and($test)->toContain("foreach (['{$campo}' => 'texto de prueba'] as \$campo => \$plano)")
        ->and($test)->not->toContain('Crypt')
        ->and(emisoresSintaxisValida(new ArchivoEmitido('ModuloTest.php', $test)))->toBeTrue();
})->with(['passwd', 'pwd', 'contrasena', 'contrasenia']);

it('una credencial terminada en _hash entra en la fábrica y el test la descifra', function (string $campo) {
    $test = credTestModuloEmitido(credTestModuloIr('integraciones', [$campo]));

    // `password_hash` y `api_token_hash` son credenciales reales (columna cifrada), no el hash de búsqueda de otro
    // campo: si la fábrica los omitiera, quedarían NULL y el test de la columna cruda fallaría en el proyecto generado.
    expect($test)->toContain("'{$campo}' => 'texto de prueba',")
        ->and($test)->toContain("foreach (['{$campo}' => 'texto de prueba'] as \$campo => \$plano)")
        ->and($test)->toContain('Crypt::decryptString((string) $fila[$campo])')
        ->and(emisoresSintaxisValida(new ArchivoEmitido('ModuloTest.php', $test)))->toBeTrue();
})->with(['password_hash', 'api_token_hash']);

it('un campo _hash que no es credencial sigue fuera de la fábrica', function () {
    $ir = emisoresIrDe(emisoresIrBase([emisoresEntidad('Cuenta', 'cuentas', [
        emisoresCampo('id', 'bigint', ['primary' => true]),
        emisoresCampo('rut', 'rut_cl', ['security' => [
            'classification' => 'pii_identifier', 'storage' => 'encrypted_seguro', 'searchable_hash' => true,
            'arcop_exportable' => true, 'arcop_erasable' => 'purge',
        ]]),
        emisoresCampo('rut_hash', 'string', ['nullable' => true]),
    ])]));
    $test = credTestModuloEmitido($ir);

    expect($test)->not->toContain("'rut_hash' =>");
});

it('con solo el password del autenticable el test emitido no importa Crypt', function () {
    $test = credTestModuloEmitido(credTestModuloIr('users', ['password']));

    expect($test)->toContain('Hash::check($plano, (string) $fila[$campo])')
        ->and($test)->toContain("use Illuminate\\Support\\Facades\\Hash;\n")
        ->and($test)->not->toContain('Crypt')
        ->and(emisoresSintaxisValida(new ArchivoEmitido('ModuloTest.php', $test)))->toBeTrue();
});

it('fuera de una tabla de usuarios el password credencial se descifra como cualquier credencial', function () {
    $test = credTestModuloEmitido(credTestModuloIr('integraciones', ['password']));

    expect($test)->toContain("    foreach (['password' => 'texto de prueba'] as \$campo => \$plano) {\n        expect(\$fila[\$campo])->toBeString()->not->toBe(\$plano)\n            ->and(Crypt::decryptString((string) \$fila[\$campo]))->toBe(\$plano);\n    }\n")
        ->and($test)->not->toContain('Hash::')
        ->and($test)->not->toContain('Facades\\Hash');
});
```

2. Rojo (probado el 4-dic: 2 fallan —el test emitido descifra `password` con `Crypt::decryptString`—; el 6-dic se
   suma el dataset en castellano, que falla igual (cuatro casos más); el tercero, «fuera de
   una tabla de usuarios», ya pasa: es una prueba de caracterización (guarda), no un rojo):
   `bash "$S/verificar.sh" i141-fix-credenciales-r2 5 --rojo '~/bin/carga-segura cred-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php'`
3. Aplicar exactamente estos cambios:

```diff
--- a/generador/Importador/Emisor/TestModuloEmitter.php
+++ b/generador/Importador/Emisor/TestModuloEmitter.php
@@ -129,7 +129,12 @@ final class TestModuloEmitter implements Emisor
             $testPii = $this->testPii($camel, $entidad);
             if ($testPii !== null) {
                 $pii[] = $testPii;
-                array_push($usos, 'Illuminate\\Support\\Facades\\Crypt', 'Illuminate\\Support\\Facades\\DB');
+                $usos[] = 'Illuminate\\Support\\Facades\\DB';
+                foreach (['Crypt', 'Hash'] as $fachada) {
+                    if (str_contains($testPii, "{$fachada}::")) {
+                        $usos[] = "Illuminate\\Support\\Facades\\{$fachada}";
+                    }
+                }
             }
 
             if ($tenant !== null && ($entidad['rls_isolated'] ?? false) === true) {
@@ -262,7 +267,8 @@ final class TestModuloEmitter implements Emisor
             $tipo = ReglasUi::texto($campo, 'type');
             $relacion = ReglasUi::belongsToDe($entidad, $nombre);
 
-            if (ReglasUi::esHash($campo) || ($nombre === $primaria && in_array($tipo, ['int', 'bigint'], true))) {
+            // `password_hash` y `api_token_hash` son credenciales reales, no un hash de búsqueda: entran en la fábrica.
+            if ((ReglasUi::esHash($campo) && ! ReglasUi::esCredencial($campo)) || ($nombre === $primaria && in_array($tipo, ['int', 'bigint'], true))) {
                 continue;
             }
 
@@ -337,7 +343,9 @@ final class TestModuloEmitter implements Emisor
     private function testPii(string $camel, array $entidad): ?string
     {
         $nombre = ReglasUi::texto($entidad, 'name');
+        $tablaIr = ReglasUi::identificador(ReglasUi::texto($entidad, 'table'));
         $planos = [];
+        $hasheados = [];
         $hashes = [];
 
         foreach (ReglasUi::campos($entidad) as $campo) {
@@ -348,7 +356,14 @@ final class TestModuloEmitter implements Emisor
 
             $campoNombre = ReglasUi::identificador(ReglasUi::texto($campo, 'name'));
             $ejemplo = $this->ejemplo($campo, $tipo);
-            $planos[] = ReglasUi::literalPhp($campoNombre).' => '.ReglasUi::literalPhp(is_array($ejemplo) ? '' : (is_bool($ejemplo) ? '1' : (string) $ejemplo));
+            $par = ReglasUi::literalPhp($campoNombre).' => '.ReglasUi::literalPhp(is_array($ejemplo) ? '' : (is_bool($ejemplo) ? '1' : (string) $ejemplo));
+            // El password de un autenticable lleva el cast `hashed`: no se descifra, se verifica.
+            if (ReglasUi::esCredencial($campo) && ReglasUi::esPasswordDeAutenticable($tablaIr, $campoNombre)) {
+                $hasheados[] = $par;
+
+                continue;
+            }
+            $planos[] = $par;
 
             $seguridad = is_array($campo['security'] ?? null) ? $campo['security'] : [];
             if (($seguridad['searchable_hash'] ?? false) === true) {
@@ -356,22 +371,36 @@ final class TestModuloEmitter implements Emisor
             }
         }
 
-        if ($planos === []) {
+        if ($planos === [] && $hasheados === []) {
             return null;
         }
 
-        $tabla = ReglasUi::literalPhp(ReglasUi::identificador(ReglasUi::texto($entidad, 'table')));
+        $tabla = ReglasUi::literalPhp($tablaIr);
         $primaria = ReglasUi::literalPhp(ReglasUi::identificador(ReglasUi::texto(ReglasUi::primaria($entidad), 'name')));
         $lineas = [
             "it('{$nombre}: ningún dato personal queda en texto plano en la columna cruda', function () {",
             "    \$registro = {$camel}Crear{$nombre}((string) Str::uuid());",
             "    \$fila = (array) DB::table({$tabla})->where({$primaria}, \$registro->getKey())->first();",
             '',
-            '    foreach (['.implode(', ', $planos).'] as $campo => $plano) {',
-            '        expect($fila[$campo])->toBeString()->not->toBe($plano)',
-            '            ->and(Crypt::decryptString((string) $fila[$campo]))->toBe($plano);',
-            '    }',
         ];
+        if ($planos !== []) {
+            array_push(
+                $lineas,
+                '    foreach (['.implode(', ', $planos).'] as $campo => $plano) {',
+                '        expect($fila[$campo])->toBeString()->not->toBe($plano)',
+                '            ->and(Crypt::decryptString((string) $fila[$campo]))->toBe($plano);',
+                '    }',
+            );
+        }
+        if ($hasheados !== []) {
+            array_push(
+                $lineas,
+                '    foreach (['.implode(', ', $hasheados).'] as $campo => $plano) {',
+                '        expect($fila[$campo])->toBeString()->not->toBe($plano)',
+                '            ->and(Hash::check($plano, (string) $fila[$campo]))->toBeTrue();',
+                '    }',
+            );
+        }
 
         if ($hashes !== []) {
             array_push(
```

4. Formato: `vendor/bin/pint --dirty --format agent`.
5. Commit:
   `git add -- tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php && git -c core.fsmonitor=false commit -m "fix(import): el test emitido verifica con Hash::check el password hasheado de un autenticable en vez de intentar descifrarlo" --only -- generador/Importador/Emisor/TestModuloEmitter.php tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php`
6. Verdes, cada uno con `5`, en este orden:
   - `~/bin/carga-segura cred-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores`
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/TestModuloEmitter.php tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php "`
   - `vendor/bin/pint --test generador/Importador/Emisor/TestModuloEmitter.php tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php`

**Criterios de aceptación**
- Un commit con los 2 archivos; los dorados de tests emitidos de veterinaria no cambian (la carpeta `Emisores`
  completa en verde).
- Una credencial cuyo nombre termina en `_hash` (`password_hash`, `api_token_hash`) entra en la fábrica emitida y su test
  la descifra; un campo `_hash` que no es credencial sigue fuera de la fábrica.
- El test emitido para `usuarios.password` usa `Hash::check` e importa `Hash`; si no queda ningún campo para
  `Crypt`, no importa `Crypt`.

## Tarea 6 — Cierra la vía por nombre: el validador rechaza un campo con nombre de credencial que no está clasificado `credential`

Depende de las Tareas 1 y 2 (`credential` en el esquema y `is_credential()` en `security_tagger.py`). Sin esta tarea, un IR
escrito a mano (o un overlay) que marque `password` como `public` esquiva el etiquetador y conserva la fuga original.

Rutas permitidas (exactamente estas):
`generador/Importador/Ir/NombreDeCredencial.php` (nuevo), `generador/Importador/Ir/ValidadorIr.php`,
`data-py/src/hefesto_data/importer/ir_validation.py`, `tests/Generador/fixtures/ir/esperados.json`,
`tests/Generador/fixtures/ir/invalidos/credencial_sin_clasificar.json` (nuevo),
`tests/Generador/fixtures/ir/credenciales-nombres.json` (nuevo, dataset compartido por PHP y Python),
`tests/Generador/Importador/NombreDeCredencialTest.php` (nuevo),
`data-py/tests/importer/test_importer_credenciales_nombres.py` (nuevo).

**Pasos**
1. Crear `tests/Generador/fixtures/ir/credenciales-nombres.json` con este contenido exacto (filas `[nombre, tipo,
   es_credencial]`; los 41 positivos y los 21 negativos de `test_importer_credenciales.py` más dos de tipo):

```json
[
  ["password", "string", true],
  ["user_password", "string", true],
  ["password_hash", "string", true],
  ["passwd", "string", true],
  ["pwd", "string", true],
  ["contrasenia", "string", true],
  ["passphrase", "text", true],
  ["token", "string", true],
  ["access_token", "text", true],
  ["refresh_token", "text", true],
  ["remember_token", "string", true],
  ["auth_token", "string", true],
  ["api_token", "uuid", true],
  ["api_tokens", "json", true],
  ["secret", "string", true],
  ["secrets", "json", true],
  ["client_secret", "string", true],
  ["webhook_secret", "string", true],
  ["two_factor_secret", "text", true],
  ["secret_key", "string", true],
  ["secret_access_key", "string", true],
  ["api_key", "string", true],
  ["apikey", "string", true],
  ["private_key", "text", true],
  ["credential", "string", true],
  ["credentials", "json", true],
  ["oauth_credentials", "json", true],
  ["two_factor_recovery_codes", "text", true],
  ["clave_secreta", "string", true],
  ["token_value", "string", true],
  ["secret_value", "string", true],
  ["jwt", "text", true],
  ["signing_key", "text", true],
  ["encryption_key", "string", true],
  ["master_key", "string", true],
  ["access_key", "string", true],
  ["passcode", "string", true],
  ["ssh_key", "text", true],
  ["session_key", "string", true],
  ["api_token_hash", "string", true],
  ["remember_token_digest", "string", true],
  ["token_count", "string", false],
  ["tokenizer", "string", false],
  ["tokenable_type", "string", false],
  ["token_expires_at", "datetime", false],
  ["max_tokens", "int", false],
  ["secretaria", "string", false],
  ["secretaria_general", "string", false],
  ["secret_question", "string", false],
  ["is_secret", "boolean", false],
  ["has_password", "boolean", false],
  ["password_changed_at", "datetime", false],
  ["passport", "string", false],
  ["keyword", "string", false],
  ["clave", "string", false],
  ["palabra_clave", "string", false],
  ["primary_key_name", "string", false],
  ["tokens_used", "string", false],
  ["token_limit", "string", false],
  ["public_key", "text", false],
  ["foreign_key", "string", false],
  ["sort_key", "string", false],
  ["password", "boolean", false],
  ["password", "int", false]
]
```

2. Crear `tests/Generador/Importador/NombreDeCredencialTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Emisores/ApoyoEmisores.php';

use Generador\Importador\Ir\NombreDeCredencial;
use Generador\Importador\Ir\ValidadorIr;

/**
 * IR mínimo con un campo `$nombre` de tipo string clasificado como `$clasificacion` (sin endurecer: el validador
 * decide si el nombre y la clasificación son compatibles).
 *
 * @return array<string, mixed>
 */
function nombreCredencialIr(string $nombre, string $clasificacion): array
{
    $seguridad = ['classification' => $clasificacion, 'storage' => 'plain', 'searchable_hash' => false, 'arcop_exportable' => false, 'arcop_erasable' => 'not_applicable'];
    if ($clasificacion === 'credential') {
        $seguridad = ['classification' => 'credential', 'storage' => 'encrypted_seguro', 'searchable_hash' => false, 'arcop_exportable' => false, 'arcop_erasable' => 'purge'];
    }

    return emisoresIrBase([emisoresEntidad('Cuenta', 'cuentas', [
        emisoresCampo('id', 'bigint', ['primary' => true]),
        emisoresCampo($nombre, 'string', ['nullable' => true, 'security' => $seguridad]),
    ])]);
}

it('NombreDeCredencial decide igual que el etiquetador de data-py (dataset compartido)', function (string $nombre, string $tipo, bool $esperado) {
    expect(NombreDeCredencial::coincide($nombre, $tipo))->toBe($esperado);
})->with(function () {
    $filas = json_decode((string) file_get_contents(dirname(__DIR__, 3).'/tests/Generador/fixtures/ir/credenciales-nombres.json'), true, flags: JSON_THROW_ON_ERROR);
    foreach ($filas as [$nombre, $tipo, $esperado]) {
        yield "{$nombre} ({$tipo})" => [$nombre, $tipo, $esperado];
    }
});

it('el validador rechaza un campo con nombre de credencial que no está clasificado credential', function (string $nombre, string $clasificacion) {
    $errores = ValidadorIr::delScaffold(base_path())->errores(nombreCredencialIr($nombre, $clasificacion));

    expect(array_column($errores, 'codigo'))->toBe(['credencial_sin_clasificar'])
        ->and(array_column($errores, 'ruta'))->toBe(['/entities/0/fields/1/security/classification']);
})->with([
    'api_key pública' => ['api_key', 'public'],
    'password interno' => ['password', 'internal'],
    'access_token público' => ['access_token', 'public'],
    'contrasena interna' => ['contrasena', 'internal'],
]);

it('el validador acepta una credencial clasificada y un nombre que solo se parece', function (string $nombre, string $clasificacion) {
    expect(ValidadorIr::delScaffold(base_path())->errores(nombreCredencialIr($nombre, $clasificacion)))->toBe([]);
})->with([
    'api_key credential' => ['api_key', 'credential'],
    'token_count público' => ['token_count', 'public'],
    'secretaria pública' => ['secretaria', 'public'],
    'public_key pública' => ['public_key', 'public'],
]);
```

3. Crear `data-py/tests/importer/test_importer_credenciales_nombres.py` con este contenido exacto:

```python
"""Paridad de la regla de nombre de credencial con PHP y rechazo de un campo sin clasificar."""

import json
from pathlib import Path
from typing import Any

import pytest

from hefesto_data.importer.ir_validation import ir_errors
from hefesto_data.importer.security_tagger import is_credential

RAIZ = Path(__file__).resolve().parents[3]
CORPUS = RAIZ / "tests" / "Generador" / "fixtures" / "ir"
DATASET = CORPUS / "credenciales-nombres.json"

# data-py viaja a los proyectos generados sin tests/Generador: allí el dataset no existe y se salta.
if not DATASET.is_file():
    if (RAIZ / "generador").is_dir():
        raise RuntimeError("falta el dataset compartido credenciales-nombres.json")
    pytest.skip("proyecto generado: el dataset compartido no viaja", allow_module_level=True)

FILAS = [tuple(fila) for fila in json.loads(DATASET.read_text(encoding="utf-8"))]


@pytest.mark.parametrize("nombre,tipo,esperado", FILAS, ids=[f"{f[0]}-{f[1]}" for f in FILAS])
def test_is_credential_coincide_con_el_dataset_compartido(
    nombre: str, tipo: str, esperado: bool
) -> None:
    assert is_credential(nombre, tipo) is esperado


def _ir(nombre: str, seguridad: dict[str, Any]) -> dict[str, Any]:
    ir: dict[str, Any] = json.loads(
        (CORPUS / "validos" / "minimo.json").read_text(encoding="utf-8")
    )
    ir["entities"][0]["fields"].append(
        {"name": nombre, "type": "string", "nullable": True, "security": seguridad}
    )
    return ir


PUBLICA = {
    "classification": "public",
    "storage": "plain",
    "searchable_hash": False,
    "arcop_exportable": False,
    "arcop_erasable": "not_applicable",
}
CREDENCIAL = {
    "classification": "credential",
    "storage": "encrypted_seguro",
    "searchable_hash": False,
    "arcop_exportable": False,
    "arcop_erasable": "purge",
}


@pytest.mark.parametrize("nombre", ["api_key", "password", "access_token", "contrasena"])
def test_un_campo_con_nombre_de_credencial_sin_clasificar_se_rechaza(nombre: str) -> None:
    errores = ir_errors(_ir(nombre, dict(PUBLICA)))
    assert [(e["codigo"], e["ruta"]) for e in errores] == [
        ("credencial_sin_clasificar", "/entities/0/fields/2/security/classification")
    ]


@pytest.mark.parametrize(
    "nombre,seguridad",
    [
        ("api_key", CREDENCIAL),
        ("token_count", PUBLICA),
        ("secretaria", PUBLICA),
        ("public_key", PUBLICA),
    ],
)
def test_una_credencial_clasificada_y_un_nombre_parecido_se_aceptan(
    nombre: str, seguridad: dict[str, Any]
) -> None:
    assert ir_errors(_ir(nombre, dict(seguridad))) == []


def test_el_corpus_rechaza_credencial_sin_clasificar_con_su_codigo_y_ruta() -> None:
    documento = json.loads(
        (CORPUS / "invalidos" / "credencial_sin_clasificar.json").read_text(encoding="utf-8")
    )
    assert [(e["codigo"], e["ruta"]) for e in ir_errors(documento)] == [
        ("credencial_sin_clasificar", "/entities/0/fields/2/security/classification")
    ]
```

4. Rojo (salida distinta de 0: no existe `NombreDeCredencial` y el validador no conoce el código):
   `bash "$S/verificar.sh" i141-fix-credenciales-r2 6 --rojo '~/bin/carga-segura cred-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/NombreDeCredencialTest.php'`
   Rojo de Python (salida distinta de 0: el validador aún no conoce `credencial_sin_clasificar`; los tests de rechazo y el del corpus
   fallan):
   `bash "$S/verificar.sh" i141-fix-credenciales-r2 6 --rojo '~/bin/carga-segura cred-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_credenciales_nombres.py'`
5. Crear `generador/Importador/Ir/NombreDeCredencial.php` con este contenido exacto y aplicar el diff de `ValidadorIr.php` e
   `ir_validation.py` (por contexto):

```php
<?php

declare(strict_types=1);

namespace Generador\Importador\Ir;

/**
 * Regla de nombre de una credencial (contraseña, token, clave de API, secreto): la MISMA que aplica el etiquetador de
 * data-py (`is_credential` en `security_tagger.py`). El dataset `tests/Generador/fixtures/ir/credenciales-nombres.json`
 * la fija en los dos lenguajes. Los nombres del IR ya son `[a-z0-9_]` (lo exige el esquema), así que basta separar por
 * todo lo que no sea `[a-z0-9]`.
 */
final class NombreDeCredencial
{
    /** @var list<string> */
    private const TIPOS = ['string', 'text', 'uuid', 'json'];

    /** @var list<string> */
    private const ULTIMA_PALABRA = ['token', 'tokens', 'secret', 'secrets', 'jwt', 'jwts'];

    /** @var list<string> */
    private const CALIFICADORES_DE_CLAVE = ['api', 'private', 'secret', 'signing', 'encryption', 'decryption', 'master', 'hmac', 'auth', 'access'];

    /** @var list<list<string>> */
    private const SECUENCIAS = [
        ['password'], ['passwd'], ['pwd'], ['passphrase'], ['contrasena'], ['contrasenia'],
        ['credential'], ['credentials'], ['apikey'],
        ['token', 'value'], ['secret', 'value'], ['recovery', 'codes'], ['clave', 'secreta'],
        ['passcode'], ['ssh', 'key'], ['session', 'key'], ['token', 'hash'], ['token', 'digest'],
    ];

    public static function coincide(string $nombre, string $tipo): bool
    {
        if (! in_array($tipo, self::TIPOS, true)) {
            return false;
        }
        $palabras = preg_split('/[^a-z0-9]+/', strtolower($nombre), -1, PREG_SPLIT_NO_EMPTY);
        if ($palabras === false || $palabras === []) {
            return false;
        }
        if (in_array($palabras[count($palabras) - 1], self::ULTIMA_PALABRA, true)) {
            return true;
        }
        $secuencias = self::SECUENCIAS;
        foreach (self::CALIFICADORES_DE_CLAVE as $calificador) {
            $secuencias[] = [$calificador, 'key'];
        }
        foreach ($secuencias as $secuencia) {
            if (self::contiene($palabras, $secuencia)) {
                return true;
            }
        }

        return false;
    }

    /**
     * @param  list<string>  $palabras
     * @param  list<string>  $secuencia
     */
    private static function contiene(array $palabras, array $secuencia): bool
    {
        $largo = count($secuencia);
        for ($i = 0; $i + $largo <= count($palabras); $i++) {
            if (array_slice($palabras, $i, $largo) === $secuencia) {
                return true;
            }
        }

        return false;
    }
}
```

```diff
--- a/generador/Importador/Ir/ValidadorIr.php
+++ b/generador/Importador/Ir/ValidadorIr.php
@@ -585,6 +585,9 @@ final class ValidadorIr
             $seguridad = $campo['security'];
             $tienePii = $tienePii || in_array($seguridad['classification'], self::CLASIFICACIONES_PII, true);
             $tieneCredencial = $tieneCredencial || $seguridad['classification'] === 'credential';
+            if ($seguridad['classification'] !== 'credential' && NombreDeCredencial::coincide($nombre, (string) $campo['type'])) {
+                $this->error('credencial_sin_clasificar', "{$ruta}/fields/{$f}/security/classification", 'el nombre del campo es el de una credencial: debe clasificarse credential');
+            }
         }
         if ($primarias !== 1) {
             $this->error('primaria', "{$ruta}/fields", "la entidad debe tener exactamente un campo primary (tiene {$primarias})");
--- a/data-py/src/hefesto_data/importer/ir_validation.py
+++ b/data-py/src/hefesto_data/importer/ir_validation.py
@@ -259,6 +259,9 @@ def expression_problem(expression: str, inputs: list[str]) -> str | None:
 
 
 def _semantic(ir: dict[str, Any]) -> list[ValidationIssue]:
+    # Import diferido: security_tagger importa este módulo.
+    from hefesto_data.importer.security_tagger import is_credential
+
     errors: list[ValidationIssue] = []
 
     def add(code: str, path: str, message: str) -> None:
@@ -306,6 +309,14 @@ def _semantic(ir: dict[str, Any]) -> list[ValidationIssue]:
                 )
             has_pii = has_pii or field["security"]["classification"] in PII_CLASSES
             has_credential = has_credential or field["security"]["classification"] == "credential"
+            if field["security"]["classification"] != "credential" and is_credential(
+                field["name"], field["type"]
+            ):
+                add(
+                    "credencial_sin_clasificar",
+                    f"{path}/fields/{j}/security/classification",
+                    "el nombre del campo es el de una credencial: debe clasificarse credential",
+                )
         if primaries != 1:
             add(
                 "primaria",
```

6. Generar el inválido del corpus y su esperado con este script (mismo formato que el de la Tarea 1; el único cambio en
   `esperados.json` es una línea `credencial_sin_clasificar.json`: `credencial_sin_clasificar`):

```bash
python3 -I - tests/Generador/fixtures/ir <<'EOF'
import copy, json, sys
base = sys.argv[1]
ir = copy.deepcopy(json.load(open(f"{base}/validos/minimo.json")))
ir["entities"][0]["fields"].append(
    {
        "name": "api_key",
        "type": "string",
        "nullable": True,
        "security": {
            "classification": "public",
            "storage": "plain",
            "searchable_hash": False,
            "arcop_exportable": False,
            "arcop_erasable": "not_applicable",
        },
    }
)
esperados = json.load(open(f"{base}/esperados.json"))
open(f"{base}/invalidos/credencial_sin_clasificar.json", "w").write(json.dumps(ir, indent=2, ensure_ascii=False) + "\n")
esperados["credencial_sin_clasificar.json"] = "credencial_sin_clasificar"
open(f"{base}/esperados.json", "w").write(json.dumps(dict(sorted(esperados.items())), indent=2, ensure_ascii=False) + "\n")
EOF
```

7. Formato: `vendor/bin/pint --dirty --format agent` (corrige en sitio) y `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer/ir_validation.py tests/importer/test_importer_credenciales_nombres.py`.
8. Commit (los archivos nuevos se agregan antes):
   `git add -- generador/Importador/Ir/NombreDeCredencial.php tests/Generador/Importador/NombreDeCredencialTest.php data-py/tests/importer/test_importer_credenciales_nombres.py tests/Generador/fixtures/ir/credenciales-nombres.json tests/Generador/fixtures/ir/invalidos/credencial_sin_clasificar.json && git -c core.fsmonitor=false commit -m "fix(import): el validador rechaza un campo con nombre de credencial que no esté clasificado credential (misma regla en PHP y Python, con dataset compartido)" --only -- data-py/src/hefesto_data/importer/ir_validation.py data-py/tests/importer/test_importer_credenciales_nombres.py generador/Importador/Ir/NombreDeCredencial.php generador/Importador/Ir/ValidadorIr.php tests/Generador/Importador/NombreDeCredencialTest.php tests/Generador/fixtures/ir/credenciales-nombres.json tests/Generador/fixtures/ir/esperados.json tests/Generador/fixtures/ir/invalidos/credencial_sin_clasificar.json`
9. Verdes, cada uno con `6`, en este orden:
   - `~/bin/carga-segura cred-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/NombreDeCredencialTest.php tests/Generador/Importador/CredencialesIrTest.php tests/Generador/Importador/ValidadorIrTest.php`
   - `~/bin/carga-segura cred-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_credenciales_nombres.py tests/importer/test_importer_ir_validation.py tests/importer/test_importer_credenciales.py`
   - `~/bin/carga-segura cred-py-todo -- env -C data-py uv run --no-sync pytest -q`
   - `env -C data-py uv run --no-sync ruff check .`
   - `env -C data-py uv run --no-sync ruff format --check .`
   - `~/bin/carga-segura cred-mypy -- env -C data-py uv run --no-sync mypy`
   - `vendor/bin/pint --test generador/Importador/Ir/NombreDeCredencial.php generador/Importador/Ir/ValidadorIr.php tests/Generador/Importador/NombreDeCredencialTest.php`
   - `~/bin/carga-segura cred-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/ir_validation.py data-py/tests/importer/test_importer_credenciales_nombres.py generador/Importador/Ir/NombreDeCredencial.php generador/Importador/Ir/ValidadorIr.php tests/Generador/Importador/NombreDeCredencialTest.php tests/Generador/fixtures/ir/credenciales-nombres.json tests/Generador/fixtures/ir/esperados.json tests/Generador/fixtures/ir/invalidos/credencial_sin_clasificar.json "`

**Criterios de aceptación**
- Un commit con los 8 archivos. PHP y Python rechazan con `credencial_sin_clasificar`, en la ruta exacta, un campo cuyo nombre
  es el de una credencial y cuya clasificación no es `credential`, y aceptan una credencial clasificada y nombres que solo
  se parecen (`token_count`, `secretaria`, `public_key`).
- Las dos implementaciones de la regla de nombre dan lo mismo para las 64 filas del dataset compartido.

## Verificación final (cada uno con `final`, en este orden, después de la Tarea 6)

- `~/bin/carga-segura cred-pest-final -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador tests/Generador/ModuloVeterinariaVersionadoTest.php`
- `~/bin/carga-segura cred-py-final -- env -C data-py uv run --no-sync pytest -q`
- `env -C data-py uv run --no-sync ruff check .`
- `env -C data-py uv run --no-sync ruff format --check .`
- `~/bin/carga-segura cred-mypy -- env -C data-py uv run --no-sync mypy`
- `env -C data-py uv run --no-sync bandit -q -r src`
- `~/bin/carga-segura cred-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
- `vendor/bin/pint --test generador/Importador/Emisor/Datos/Esquema.php generador/Importador/Ir/ValidadorIr.php generador/Importador/Emisor/ReglasUi.php generador/Importador/Emisor/FilamentResourceEmitter.php generador/Importador/Emisor/ModeloEloquentEmitter.php generador/Importador/Emisor/TestModuloEmitter.php generador/Importador/Ir/NombreDeCredencial.php tests/Generador/Importador/NombreDeCredencialTest.php tests/Generador/Importador/CredencialesIrTest.php tests/Generador/Importador/EsquemasIrTest.php tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php`
- `test "$(git log --reverse --format=%s HEAD~6..HEAD)" = "$(printf "%s\n" "feat(import): clase credential en el contrato del IR (cifrada, opcional, sin hash de búsqueda, nunca exportable ni expuesta en headless), con su regla en ValidadorIr y en el corpus" "fix(import): el etiquetador clasifica contraseñas, tokens, claves y secretos como credential y endurece la que llegue debilitada (cifrada, opcional, sin default, fuera de headless), también por format: password" "fix(import): el recurso Filament emitido nunca muestra ni edita una credencial, y tests que fijan su exclusión de FastAPI y su forma en la migración y el TypeSpec" "fix(import): el modelo Eloquent emitido cifra las credenciales con el cast nativo encrypted (falla cerrado, a diferencia de EncryptedSeguro), hashea el password de un autenticable y las oculta al serializar" "fix(import): el test emitido verifica con Hash::check el password hasheado de un autenticable en vez de intentar descifrarlo" "fix(import): el validador rechaza un campo con nombre de credencial que no esté clasificado credential (misma regla en PHP y Python, con dataset compartido)")"`
- `test "$(git diff --name-only HEAD~6 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/ir_validation.py data-py/src/hefesto_data/importer/parsers/openapi.py data-py/src/hefesto_data/importer/security_tagger.py data-py/src/hefesto_data/importer/synthesizer.py data-py/tests/importer/test_importer_credenciales.py data-py/tests/importer/test_importer_credenciales_nombres.py data-py/tests/importer/test_importer_openapi.py data-py/tests/importer/test_importer_security_tagger.py generador/Importador/Emisor/Datos/Esquema.php generador/Importador/Emisor/FilamentResourceEmitter.php generador/Importador/Emisor/ModeloEloquentEmitter.php generador/Importador/Emisor/ReglasUi.php generador/Importador/Emisor/TestModuloEmitter.php generador/Importador/Ir/NombreDeCredencial.php generador/Importador/Ir/ValidadorIr.php schemas/ir/modulo-ir-v1.schema.json schemas/ir/modulo-ir.tsp tests/Generador/Importador/CredencialesIrTest.php tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php tests/Generador/Importador/EsquemasIrTest.php tests/Generador/Importador/NombreDeCredencialTest.php tests/Generador/fixtures/ir/credenciales-nombres.json tests/Generador/fixtures/ir/esperados.json tests/Generador/fixtures/ir/invalidos/credencial_con_default.json tests/Generador/fixtures/ir/invalidos/credencial_con_hash.json tests/Generador/fixtures/ir/invalidos/credencial_con_length.json tests/Generador/fixtures/ir/invalidos/credencial_exportable.json tests/Generador/fixtures/ir/invalidos/credencial_headless.json tests/Generador/fixtures/ir/invalidos/credencial_obligatoria.json tests/Generador/fixtures/ir/invalidos/credencial_plana.json tests/Generador/fixtures/ir/invalidos/credencial_sin_clasificar.json "`
- `! git diff HEAD~6 HEAD | grep -E "^\+.*(phpstan-ignore|ignoreErrors|treatPhpDocTypesAsCertain|# noqa|# type: ignore|# nosec)"`
- `red-team-fuzzer --base HEAD~6 .`
- `universal-pattern-detector --with-semgrep --base HEAD~6 .`

Los dos escáneres aceptan `--base <ref>`: por defecto analizan solo el diff contra esa referencia (la línea
«Alcance: diff contra … N archivos analizados» de la salida debe traer N mayor que 0; el detector no mira `tests/`).
Salida 1 = hallazgo alto en una línea del diff: se corrige. Si el hallazgo no está en una línea que añade
`git diff HEAD~6 HEAD`, se anota en `reporte.md` y no se corrige.

## Criterios de aceptación

- Seis commits consecutivos (`HEAD~6..HEAD`), uno por tarea, con exactamente las rutas de cada una y los asuntos
  literales de la verificación final.
- `verificacion.txt` tiene los rojos de cada tarea con salida distinta de 0 (la Tarea 2 trae dos: el `ImportError` y el del stub) y todos los verdes de cada tarea y de `final`
  con `exit=0`.
- Ningún dorado de bytes cambió (veterinaria, emisores, esperados de data-py).
- Una tabla `users(password)` o `accounts(api_key)` importada queda `credential` y no aparece en `models.py`,
  `schema_polars.py` ni en el recurso Filament; en la migración es `text` nullable; en el modelo va en
  `$hidden`, con `hashed` (`users.password`) o `encrypted` (`accounts.api_key`), nunca con `EncryptedSeguro`; en el
  TypeSpec, con `@secret`; el test emitido verifica el hash con `Hash::check` y descifra el resto.

## Final remoto (lo corre el arquitecto después del push a `fix/import-credenciales` y de abrir su PR a develop)

`gh pr checks <PR de fix/import-credenciales>` con salida 0, `headRefOid` igual al `HEAD` local, y estos 9 jobs comprobados por nombre en
`pass` (no basta el código de salida: un cancelado también sale 0): "Pint + Pest", "Tests, tipos y seguridad del
motor de datos", "Secretos (gitleaks)", "Proyecto generado (mariadb, stan + test)", "Proyecto generado (postgres,
stan + test)", "Proyecto generado con los tres flags, de punta a punta", "Paridad Rust/Wasm, Python y PHP",
"Política de workflows", "Trivy (vulnerabilidades)".

## Fuera de alcance

- Hallazgo 1 del mismo informe (gramática y aridad de las expresiones en `ir_validation.py`/`overlay.py`).
- Lo que edita el plan posterior `i141-fix-emisores-datos` en `ModeloEloquentEmitter.php` y
  `MigracionPortableEmitter.php` (este plan no toca la migración).
- Un `$fillable` sin credenciales, un campo de formulario de solo escritura (`->password()`) para rotarlas desde
  el panel, y un mecanismo para que el overlay baje una credencial (el etiquetador es monótono: nada baja de
  `credential`).
- La detección por nombre YA NO queda fuera: la Tarea 6 hace que `ValidadorIr` (PHP) y `ir_validation.py` rechacen un
  campo cuyo nombre sea el de una credencial y cuya `classification` no sea `credential`. Sigue fuera que PHP
  *clasifique* o endurezca: un IR a mano debe traer la forma segura completa; el validador solo la exige.
- Actualizar `docs/superpowers/specs/2026-11-26-scaffold-import-design.md` y el README de data-py.
- Cambiar `EncryptedSeguro` por un cast que falle cerrado en los datos personales no credenciales (llega con shared
  0.4.0).
- Una marca explícita de «autenticable» en el IR (hoy se infiere por `users`/`usuarios` + `password`), y un
  `password` heredado con hash que no es bcrypt/argon (md5, sha1): `hashed` lo trataría como texto y lo volvería a
  hashear; migrarlo es un flujo de reseteo, no del emisor.
- Variantes del password en castellano que el criterio no cubre (`usuarios.clave`, `clave_secreta`, `clave_acceso`,
  `secreto`...) y una tabla de usuarios con otro nombre (`funcionarios`, `cuentas`): esa credencial queda cifrada con
  `encrypted`, que se descifra con la `APP_KEY` en reposo, no hasheada. Lo cubriría el carril de la marca explícita de
  «autenticable» en el IR: va al carril de bajos posterior a #141 (`~/Dev/reports/personal/hefesto-scaffold-141-cobertura.md`,
  § Carril de bajos), junto al caso md5/sha1 heredado. `clave` sola no es una credencial para el etiquetador (`palabra_clave`, `clave_foranea`). Se reconocen solo `password`, `passwd`, `pwd`,
  `contrasena` y `contrasenia` en `users`/`usuarios` (con o sin prefijo).
- `hashed` con un hash de otro algoritmo: al escribir, el cast lanza `RuntimeException` si el valor ya es un hash que
  `Hash::verifyConfiguration()` no acepta con la configuración vigente. Ejemplo: importar hashes bcrypt a un proyecto
  con el preset `rust-wasm`, que usa Argon2id (`presets/rust-wasm/archivos/config/hashing.php`); guardar el usuario
  importado fallaría. Migrar esos hashes es un flujo de reseteo o de rehash, no del emisor.
- Una entidad llamada `User` (tabla `users`): el test emitido importa `App\Models\User` y
  `App\Modulos\<Modulo>\Models\User` a la vez (`TestModuloEmitter.php:100` y `:127`), y la migración del módulo
  choca con la tabla `users` de la app. Es anterior a este plan; los tests de este plan usan `usuarios`.

PLAN_LISTO
