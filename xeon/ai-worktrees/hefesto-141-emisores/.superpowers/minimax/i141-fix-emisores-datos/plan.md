# Plan `i141-fix-emisores-datos`: los modelos emitidos no serializan PII cifrada, el scope de tenant falla cerrado y las claves foráneas y los pivotes no cruzan tenants (PR #141, emisores de datos)

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree
`~/ai-worktrees/hefesto-141-emisores`, rama `fix/import-emisores-datos`, creada desde `origin/develop` en `8b0321ca`
(6-dic; frente a `0b4644e4` solo cambia `docs/`, así que todas las anclas de código del plan anterior siguen exactas:
ver «Reanclaje a 8b0321ca»). **Este plan se construye sobre un `develop` que ya contiene dos cambios ajenos**
(«Dependencias» y Tarea 0): el RLS que falla cerrado y las FK compuestas de dev-da (sin pivotes) e
`i141-fix-credenciales-r2`. La columna de tenant del pivote y su relleno NO van aquí: son del plan
`scaffold-rls-pivotes-tenant` de dev-da, que sale en el mismo PR (ver «Entrega»). Los bloques «Antes» que dependen de esta última están escritos contra su estado futuro y
llevan la marca «ESTADO FUTURO».

**Zona sensible: sí (multitenant, datos personales). Construye sonnet o Codex; revisa otra casa.** Datos personales:
Ley 21.719 (RUT, teléfono, diagnóstico); el defecto se copia a cada módulo importado. El constructor ejecuta el plan sin
el arquitecto presente: edita solo las rutas permitidas de cada tarea y corre los `verificar.sh` literales; ante
cualquier duda escribe `bloqueo.md` y PARA. Origen: revisión de otra casa,
`~/Dev/reports/personal/hefesto-141-revision-otra-casa/TRIAJE.md`, filas F06, F04 y F08 y sección N1. Este plan no se
versiona.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`). Todos los comandos se corren desde la raíz del worktree.

## Dependencias y orden con otros planes

Este plan NO se construye hasta que `origin/develop` contenga las dos primeras (la Tarea 0 lo comprueba):

1. **dev-da, `scaffold-rls-falla-cerrado-fk-tenant`** (rN r4; `~/ai-worktrees/hefesto-rls-tenant/.superpowers/minimax/scaffold-rls-falla-cerrado-fk-tenant/plan.md`),
   **sin la parte de pivotes**. Toca `MigracionPortableEmitter.php`, el docblock del middleware (constante `MIDDLEWARE` de
   `AlcanceDeTenantEmitter.php`) y los fixtures de migraciones, del middleware y del manifiesto: función
   `hefesto_tenant_actual()` que falla cerrado, `WITH CHECK` y FK compuestas `{tabla}_{campo}_tenant_foreign`. Este plan
   no toca `MigracionPortableEmitter.php` ni la constante `MIDDLEWARE`: solo la constante `SCOPE` y la nueva `PIVOTE` de
   `AlcanceDeTenantEmitter.php`. **Los pivotes en la base** (columna de tenant NOT NULL, FK compuestas y RLS del pivote) y
   **el relleno de esa columna** son del plan `scaffold-rls-pivotes-tenant` de dev-da, que se construye sobre la cabeza
   de esta rama, después de las tareas de este plan, y sale en el MISMO PR (ver «Entrega»). Aquí `PivoteDeTenant` valida
   los extremos en `creating` y `updating`; dev-da le agrega el relleno. Para que ese plan no tenga que cambiar el
   criterio, el pivote de tenant se usa cuando al menos un extremo es aislado (el criterio acordado para la columna), y
   un extremo sin scope de tenant (catálogo compartido) no se comprueba.
2. **`i141-fix-credenciales-r2`** (`~/ai-worktrees/hefesto-141-cred/.superpowers/minimax/i141-fix-credenciales-r2/plan.md`).
   Edita `ModeloEloquentEmitter.php` (línea de `$cifrados`, bloque `$hidden` y `casts()`), `FilamentResourceEmitter.php`
   (`formulario()` y la tabla saltan `ReglasUi::esCredencial($campo)`), `ReglasUi.php` y `Esquema.php`, y crea
   `CredencialesModeloTest.php`. Con ese cambio el `$hidden` ya lleva las credenciales
   (`$ocultos = [...hashes, ...credenciales]`) y su test `junto a datos personales...` fija un `$hidden` que este plan
   cambia: la Edición 1.6 lo actualiza. La Edición 1.1 reemplaza ese bloque por `ocultos()`, que es el superconjunto
   (todo campo cifrado, credencial incluida, y su hash), y `camposCifradosDelFormulario()` salta además las credenciales
   porque el formulario ya no las muestra.
3. `i141-fix-stepup-mfa` edita el bloque `BLOQUE_MAQUINA` de `FilamentResourceEmitter.php` (`:21-46` y `:62`) y
   `CargaRealRecursoTest.php`. Este plan no toca ese bloque ni ese test; puede entrar antes o después.

**Regla de bloqueo.** Si con las dependencias ya fusionadas algún bloque «Antes» no aparece literal (y una sola vez) en
el archivo, `bloqueo.md` con el archivo y el bloque, y PARA: el plan se re-sella como `-r2`. No se «adapta» el bloque.

### Reanclaje a 8b0321ca

- Entre `0b4644e4` y `8b0321ca` solo cambian archivos de `docs/` (`git diff --stat 0b4644e4 8b0321ca -- generador tests
  schemas data-py presets` vacío): cada `archivo:línea` del diagnóstico se revalidó contra `git show 8b0321ca:<archivo>`
  con un script y cada bloque «Antes» contra el mismo árbol (literal y una sola vez).
- Los bloques marcados «ESTADO FUTURO» (Edición 1.1, nueva 1.1 bis y 1.6) se validaron contra una copia de
  `8b0321ca` con los diffs de las Tareas 1, 3, 4 y 5 de `i141-fix-credenciales-r2` aplicados y los tests de esa
  tarea escritos. Si al construir el texto real de credenciales difiere, rige la regla de bloqueo.
- Los tests de la Tarea 3 se corrieron sin ninguna columna de tenant en el pivote (la migración emitida de `8b0321ca`
  no la tiene): ya no se emula nada de dev-da.

## Cuándo se sella

Este plan NO se sella ahora. Se re-sella como `i141-fix-emisores-datos-r2` en un worktree nuevo creado desde
`origin/develop`, cuando ya estén fusionadas sus dependencias: el RLS r4 de dev-da (sin pivotes) e
`i141-fix-credenciales-r2`. Al re-sellar, el arquitecto vuelve a comprobar cada bloque «Antes» (los «ESTADO FUTURO»
contra el `develop` real), actualiza worktree, rama y hash de base del encabezado y regenera las cifras de fixtures
(`numstat` y listas de archivos) con el comando de la Tarea 3. La Tarea 0 corre en el constructor como seguro adicional.

## Entrega

Entrega atómica en la misma rama (acuerdo con dev-da y dev-8e): el PR de `fix/import-emisores-datos` lleva, además de
las tareas de este plan, las del plan `scaffold-rls-pivotes-tenant` de dev-da, que se construye sobre la cabeza de esta
rama, después de la Tarea 3. **El PR no se fusiona sin ellas.** Motivo: sin el relleno de la columna de tenant del
pivote, el NOT NULL y el `WITH CHECK` que agrega dev-da rompen `attach()` en las apps generadas. Este plan, solo, deja
un `PivoteDeTenant` que valida los extremos pero no rellena nada: es correcto contra la migración actual y no debe
publicarse por separado.

## Datos de cliente: no

Los datos de prueba son sintéticos (RUT, teléfonos y diagnósticos inventados, tenants `t-a`, `t-b`).

## Crítica del plan

Sellado con crítica externa: `.superpowers/minimax/i141-fix-emisores-datos/critica-externa-sellado.md` (agy cuenta 1 directo, casa Google, 7-dic; veredicto SOLO FORMA, sin objeciones de fondo), sobre esta misma versión del plan (sha256 58ec72fb08fa0a10…, antes de agregar esta línea). Mecánica temporal autorizada por dev-8e (6-dic); se sella con ARQ_CRITICA_PLAN=0.

Pendiente: Copilot cuenta 2 y Opus en el sellado (ARQ_CRITICOS=copilot,opus). Re-sellado del 6-dic: se agregó la
Tarea 0 (compuerta de dependencias), la entrega atómica con `scaffold-rls-pivotes-tenant` (dev-da), el estado futuro de
credenciales y los escáneres con base relativa.

Ronda de agy cuenta 1 (otra casa, Gemini; `critica-otra-casa.md`, 6-dic): veredicto `CRITICA: OBJECIONES`. DE FONDO,
incorporadas: (1) `CredencialesModeloTest.php` salía de las listas, el commit, el `pint` y los `diff --name-only` de la
Tarea 3 (solo lo toca la Tarea 1); (2) los dos escáneres de la verificación final van envueltos en
`~/bin/carga-segura`, uno por nombre (`i141-emd-redteam`, `i141-emd-patrones`). DE FORMA, incorporadas: citas de
`ModuloVeterinariaVersionadoTest`, `ModeloEloquentEmitterTest` y `HashYTenantEmitterTest`; la Tarea 0 comprueba también
`CredencialesEmisoresTest.php`; se quitó el «más commits de `.superpowers/`» que contradecía el conteo de 3 commits.
No incorporada: el caso inverso del catálogo compartido (`$compartida->articulosM()->attach(...)`), que exige
validarlo en una copia con `vendor`; queda como mejora opcional al re-sellar.

## Diagnóstico

### F06 — la PII cifrada se serializa descifrada (media, datos personales)

- `generador/Importador/Emisor/ModeloEloquentEmitter.php:158-160` (en `8b0321ca`): `$hidden` solo lleva `<campo>_hash` de
  los campos con `hashBusqueda` (`$conHash`, `:96`). Con `i141-fix-credenciales-r2` ya fusionado (ESTADO FUTURO) ese
  bloque pasa a ser `$ocultos = [...hashes, ...credenciales]`; la Edición 1.1 lo reemplaza por `ocultos()`. Todo campo cifrado (`$cifrados`, `:98`; cast `EncryptedSeguro` en `casts()`,
  `:285-288`) se descifra al leerse, así que `toArray()`, `toJson()`, las colecciones y cualquier respuesta Inertia o API
  que serialice el modelo devuelven RUT, teléfono y diagnóstico en claro. Lo muestran los dorados:
  `tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/Paciente.php` (`$hidden` solo con
  `tutor_rut_hash` y `tutor_telefono_hash`), `AtencionClinica.php` (sin `$hidden`: `diagnostico` de salud queda
  expuesto) y `tests/Generador/fixtures/emisores/academia/app/Modulos/Academia/Models/Alumno.php` (`email`).
- «Cifrado» es `Campo::cifrado` (storage `encrypted_seguro`), que el etiquetador asigna a datos personales, de salud y
  financieros; `ModuloVeterinariaVersionadoTest.php:15-21` (`module verify`) y su segundo caso (`:23-41`) lo exigen para toda clasificación PII.
- **Efecto colateral que este plan cierra en la misma tarea.** Filament 5.12.4 rellena el formulario de edición con
  `$record->attributesToArray()` (`vendor/filament/filament/src/Resources/Pages/EditRecord.php:133-136` y `:150`) y
  `attributesToArray()` respeta `$hidden`. Con solo ocultar los cifrados, editar un paciente mostraría vacíos RUT,
  teléfono y diagnóstico y, al guardar, los pisaría (el teléfono y el diagnóstico son `nullable`: se borrarían sin
  aviso). Por eso la página de edición emitida pasa a sobrescribir `mutateFormDataBeforeFill()` y devolver
  `$data + $this->getRecord()->only([...campos cifrados del formulario])`. Es una exposición deliberada y acotada: solo
  hacia quien ya abrió la edición del registro (la policy del recurso), nunca en `toArray()` ni JSON. Las columnas de la
  tabla leen con `getAttribute`, no con `toArray`, y no cambian. La lista replica el criterio de exclusión de
  `formulario()` (`FilamentResourceEmitter.php:245`: primaria, clave de tenant, campo de estado, hashes y, tras credenciales, las
  credenciales); el test fija que cada campo listado existe como componente del formulario y que una credencial no se
  rellena.
- Orden del `$hidden` emitido: por campo, en el orden del IR, primero el nombre cifrado (credencial incluida) y después
  su `_hash`.
  Un modelo sin campos cifrados sigue sin declarar `$hidden`.

### N1 / F04 — el scope de tenant emitido deja crear filas sin tenant (media, multitenant)

- `generador/Importador/Emisor/AlcanceDeTenantEmitter.php:66-72` (dentro de `SCOPE`, `alCrear`): si
  `tenantActual()` es `null` (sin usuario autenticado o usuario sin tenant), solo lanza cuando la fila tampoco trae
  `tenant_id`; si el `tenant_id` viene explícito, hace `return` y la fila entra en cualquier tenant. Es asimétrico: el
  `apply()` del mismo scope sí falla cerrado (`:51-55`, `whereRaw('1 = 0')`). Sin RLS (MariaDB, SQLite) nada más lo
  frena. Seeders y colas legítimos dependen hoy de ese camino: el arreglo les da una vía explícita.
- **Qué hay en `develop` y qué se reutiliza.** `presets/modulos/comun/src/Tenancy/PerteneceATenant.php:43-57` ya falla
  cerrado en `creating` (sin tenant resuelto lanza `TenantNoResuelto`; un `tenant_id` explícito distinto del resuelto,
  también) y `TenantBuilder.php:34-36` fija la regla: «sin tenant resuelto, toda escritura lanza ... un comando que deba
  recorrer todos los tenants tiene que resolver cada tenant (por ejemplo con `TenantFijo`)». Los commits `7119fede` y
  `fdf64080` (escrituras masivas) siguen esa regla. No existe en `develop` un `sinTenant()` ni un bypass: la vía es
  **nombrar el tenant**. Este plan replica esa decisión, no el código: el módulo emitido es autocontenido (no depende de
  `presets/modulos/comun`; su scope usa `Auth::user()`), así que no puede importar `ResolutorDeTenant`.
- **Decisión de la vía de sistema: `AlcanceDeTenant::comoTenant(string $tenant, Closure $hacer)`.** Corre `$hacer` con el
  tenant dado y restaura el contexto anterior en `finally`, aunque lance; admite anidamiento; rechaza un tenant vacío.
  No es un bypass: `apply()`, `alCrear()` y el middleware de PostgreSQL leen `tenantActual()`, que devuelve el tenant del
  contexto, así que el scope sigue filtrando y `alCrear` sigue rechazando un `tenant_id` explícito distinto. Se descarta
  `sinTenant()`: «ningún tenant» como contexto crearía filas sin decir en cuál, que es justo el defecto. Es auditable:
  el único camino sin usuario es la llamada nominal `AlcanceDeTenant::comoTenant('<tenant>', ...)`, que se encuentra con
  grep. Solo código del servidor la llama, nunca con un valor que venga de la petición.
- Riesgo conocido: el contexto es una pila estática por proceso. Es correcto con FrankenPHP/Octane en modo worker (una
  petición a la vez por worker; el `finally` lo deja limpio) y no se debe usar con corrutinas (Swoole). Queda dicho en
  el docblock emitido.
- Compatibilidad: un seeder o job que hoy crea con `tenant_id` explícito y sin usuario empezará a lanzar
  `AuthorizationException('No hay tenant para la fila nueva.')` y debe envolverse en `comoTenant`. Los tests emitidos
  por `TestModuloEmitter` ya crean dentro de un usuario del tenant (`veterinariaComoTenant`,
  `TestModuloEmitter.php:173-203`), así que no cambian. Los módulos ya instalados en proyectos no cambian hasta que se
  reinstalen.
- Bloque de tenant del test existente: `tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php:118-136` (el caso
  «sin usuario no ve nada ... y no se escribe en otro tenant») sigue valiendo: cubre la creación sin `tenant_id` y el
  tenant ajeno con usuario; el caso nuevo cubre el que faltaba.

### F08 (solo el modelo) — una FK simple deja referenciar el id de otro tenant (media, multitenant)

- La FK de la migración es simple sobre `id` (`MigracionPortableEmitter.php:96-112`, ya citado por el plan de RLS) y
  ningún hook del modelo valida el tenant del destino: un usuario del tenant B puede crear una `AtencionClinica` con el
  `paciente_id` de un paciente del tenant A (`ModeloEloquentEmitter.php:313-333`, `booted()`, solo llama a
  `alCrear`/`alActualizar`). La FK compuesta de la migración es del otro plan; aquí va el control en el modelo.
- Qué FK se validan: las mismas que emite la migración. `OrdenTopologico::restricciones()`
  (`generador/Importador/Emisor/Datos/OrdenTopologico.php:71-97`, ya usado por `MigracionPortableEmitter.php:26`) da,
  por entidad, `columna => destino`; se conservan solo las de una entidad aislada (`Esquema::esAislada`, `Esquema.php:117`)
  hacia otra entidad aislada y que no son la clave de tenant. En veterinaria: `AtencionClinica.paciente_id -> Paciente`.
  Las relaciones `belongsToMany` no pasan por aquí (su tabla pivote no es un modelo de la entidad): van en la sección
  siguiente.
- Cómo queda el código emitido: constante `DESTINOS_DE_TENANT = ['paciente_id' => Paciente::class]` y una llamada
  `AlcanceDeTenant::exigirDestinosDelTenant($modelo, self::DESTINOS_DE_TENANT)` dentro de los hooks `creating` y
  `updating`, después de `alCrear`/`alActualizar` (que fijan o validan el tenant de la fila). El método consulta el
  destino con `withoutGlobalScopes()` y `where(<clave de tenant>, <tenant de la fila>)`; al actualizar, solo si la
  columna cambió. Un valor nulo no apunta a nada. Un destino inexistente se rechaza igual que uno ajeno (antes lanzaba
  una `QueryException` por la FK de la base). Un destino borrado con soft delete del mismo tenant NO se rechaza por este
  control: el control es de tenant, no de ciclo de vida.
- El tenant se compara contra el `tenant_id` ya asignado a la fila, no contra el usuario: así el control vale igual con
  la vía explícita de N1.

### F08 (pivotes) — un `attach` o un `sync` en un `belongsToMany` con un extremo aislado enlaza filas de otro tenant (media, multitenant)

- **El emisor sí genera `belongsToMany`.** `ModeloEloquentEmitter.php:352` (método `relaciones()`, `:338`) emite
  `belongsToMany(<Destino>::class, '<pivote>', '<fk>', '<fk del destino>')`; `Esquema.php:177-180` la acepta en el IR (exige
  `pivot_table`); `MigracionPortableEmitter.php:39-41` y `:208-250` emiten la tabla pivote. El corpus la usa solo en
  `tests/Generador/fixtures/emisores/academia/app/Modulos/Academia/Models/Alumno.php:51` y `Curso.php:37`, donde ninguna
  entidad es aislada; veterinaria no tiene ninguna.
- **Estado del esquema.** En `8b0321ca` (y con el RLS r4 de dev-da, que no toca pivotes) el pivote se emite con tenant
  `null` (`MigracionPortableEmitter.php:39-41`) y solo tiene las dos claves foráneas y la primaria compuesta. La columna
  de tenant del pivote, sus FK compuestas y su RLS son de `scaffold-rls-pivotes-tenant` (dev-da), después de este plan.
- **El hueco en el modelo.** La relación no usa un modelo de pivote: Eloquent inserta con el query builder, sin hooks ni
  scopes. En MariaDB y SQLite no hay FK compuesta ni RLS, así que `$articulo->etiquetas()->attach($idDeOtroTenant)`
  enlazaría una fila ajena (la FK simple solo mira el id). `DESTINOS_DE_TENANT` no lo cubre: el pivote no es una entidad
  del IR.
- **Cómo queda.** Cuando al menos uno de los dos extremos es aislado (`Esquema::esPivoteDeTenant`, método nuevo), la
  relación emitida agrega `->using(PivoteDeTenant::class)` y el módulo emite `Scopes/PivoteDeTenant.php`: una subclase de
  `Illuminate\Database\Eloquent\Relations\Pivot` con un hook `creating` (y un `updating` si cambia alguna de las dos
  claves) que exige que cada extremo aislado exista con el `tenant_id` del tenant actual (`AlcanceDeTenant::tenantActual()`,
  que incluye la vía `comoTenant` de N1); sin tenant, falla cerrada. Un extremo sin scope de tenant (catálogo
  compartido) no se comprueba. Con `using()`, `attach`, `sync`, `syncWithoutDetaching`, `toggle` y `updateExistingPivot`
  guardan el pivote como modelo y disparan los hooks (comprobado con los tests de la Tarea 3). Si ningún extremo es
  aislado no se usa el pivote ni se emite el archivo: veterinaria y academia no cambian. **El relleno de la columna de
  tenant del pivote lo agrega dev-da a este mismo `PivoteDeTenant`.**
- **Límite que queda dicho.** Solo cubre lo que pasa por Eloquent: un insert directo con el query builder sobre la tabla
  pivote no dispara el hook. La defensa en la base (columna, FK compuesta y RLS) es de dev-da, `scaffold-rls-pivotes-tenant`.

### Fixtures: qué se regenera

El módulo `veterinaria` y el IR `multitenant_sin_rls` se regeneran con `scaffold import --desde-ir` (existe, no usa
Python ni red). Comprobado sobre `develop` `0b4644e4` (mismo código que `8b0321ca`) en una copia aparte: la salida es **idéntica** (`diff -r` = 0) al
fixture versionado de `modulos/veterinaria` y a los archivos de `emisores/academia`, así que el pipeline es determinista
y regenerar solo cambia lo que cambia el emisor. Hay cuatro familias de fixtures que dependen de lo que tocan estas
tareas:

- `tests/Generador/fixtures/modulos/veterinaria/**` y su `manifest.json` (hash sha256 de cada archivo; lo verifica
  `module verify`, `ModuloVeterinariaVersionadoTest.php:15-21`).
- `tests/Generador/fixtures/emisores/veterinaria/**` (dorados de `ModeloEloquentEmitterTest.php:12-14` y
  `HashYTenantEmitterTest.php:10-23`), idénticos byte a byte a sus copias de `modulos/` donde coinciden.
- `tests/Generador/fixtures/emisores/academia/**` (dorado de modelos con `email` cifrado y `email_hash`).
- `tests/Generador/fixtures/emisores-ui/veterinaria/**/*.golden` (dorados de `FilamentResourceEmitterTest.php:12-27`).

### Comprobado antes de planificar (copia aparte, 6-dic)

Primera ronda, sobre una copia de `0b4644e4` con el `vendor` de un worktree del mismo commit y sin dependencias:
rojo previo de cada tarea, verde posterior de los tests focales y de la suite amplia, `phpstan` nivel 8 completo en
`[OK] No errors`, `pint --test` en `passed`, `diff -r` de la regeneración contra los fixtures en 0.

Re-sellado, sobre `8b0321ca` con credenciales-r2 aplicado en una copia (ver «Reanclaje a 8b0321ca»): los conteos de rojo y de
verde de cada tarea y las listas de archivos de esta versión salen de esa copia (los números figuran en cada tarea).
El código emitido (`app/Modulos/Veterinaria/**`) también pasa PHPStan nivel 8.

Los avisos `file_get_contents(<worktree>/.env)` de las suites son del entorno (el worktree no tiene ese archivo); no se
crea. Los tests `ModuloTspCompilaTest.php` se saltan sin `node_modules`, por eso la suite amplia lista archivos y
carpetas concretos en vez de `tests/Generador/Importador` entero (con `--fail-on-skipped` esa carpeta sale 1 en un
worktree sin `node_modules`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** F06 es una función pura (`ocultos()`) y un método de página;
  `comoTenant()` es el idioma «ejecutar alrededor» (`try`/`finally`) en un método estático; la validación de la FK es
  otro método estático y la del pivote es una subclase de `Pivot` con dos hooks de modelo, el mecanismo estándar de Eloquent
  (`->using()`). El Strategy que ya existe en `comun` (`ResolutorDeTenant`) no se importa: el módulo emitido es
  autocontenido y un resolutor inyectable sería un contrato más que cada módulo tendría que cablear, sin un segundo
  consumidor.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. Prohibido leer el entorno, los archivos de entorno o
  credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar archivos de entorno, `.github/`,
  `.githooks/` ni la skill (`/home/cesar/.claude/skills/**`).
- No se agrega `ignoreErrors`, ni `@phpstan-ignore`, ni `treatPhpDocTypesAsCertain: false`.
- No crear archivos de entorno para silenciar los avisos de `file_get_contents`.
- La Tarea 0 es una comprobación previa, no se registra con `verificar.sh` (si falla, `verificacion.txt` quedaría con un
  `exit=1` ajeno al trabajo). Ningún comando fuera de `~/bin/carga-segura` corre tests, PHPStan ni escáneres: nada de
  `nice`, `systemd-run` ni lanzarlos por otra vía.
- Solo se editan las rutas permitidas de cada tarea. En particular no se tocan `MigracionPortableEmitter.php`,
  `ReglasUi.php`, `TestModuloEmitter.php`, `FastApiModuleEmitter.php`, `data-py/**`,
  `schemas/**`, `presets/**` ni `docs/**` (los cambian otros planes o quedan fuera de alcance). La única excepción es
  `tests/Generador/Importador/Emisores/CredencialesModeloTest.php` (de `i141-fix-credenciales-r2`), solo en la Tarea 1
  y solo con la Edición 1.6.
- Los tests de aceptación se copian tal cual y no se ajustan. Si un bloque «Antes» de una edición no aparece literal
  (y una sola vez) en el archivo, escribe bloqueo.md con el archivo y el bloque, y PARA. No «adaptes» el bloque.
- Los fixtures solo se regeneran con el comando de cada tarea (nunca a mano, nunca con `pint`). Si al regenerar cambia
  algún archivo fuera de los declarados en la tarea, es un defecto: escribe bloqueo.md con la salida de
  `git status --short` y PARA.
- No relajar ninguna regla: sin tenant no se crea, y nada que no sea una fila del mismo tenant es destino válido de una
  clave foránea. No se agrega ningún camino sin tenant distinto de `comoTenant`.
- Commits: `git -c core.fsmonitor=false commit --only -- <rutas>`, en español, sin atribución a IA. Pruebas por
  `~/bin/carga-segura`, sin subir su cupo.

## Hooks omitidos

Ninguno.


## Tarea 0 — Compuerta de dependencias (sin commit y sin `verificar.sh`)

No edita nada. Comprueba que `HEAD` ya contiene lo que este plan da por hecho: el RLS r4 de dev-da (falla cerrado
y FK compuestas, sin pivotes) y `i141-fix-credenciales-r2`. Se corre UNA vez, antes de la Tarea 1, como un comando simple; no se registra en
`verificacion.txt` (un `exit=1` ahí contaminaría la compuerta de la revisión). Cada señal es un símbolo que solo existe
si el cambio está fusionado, no una palabra suelta:

```bash
M=generador/Importador/Emisor; test -z "$(git status --short)" && git merge-base --is-ancestor 8b0321ca HEAD && git grep -qF "function esPasswordDeAutenticable" HEAD -- "$M/ReglasUi.php" && git grep -qF "function esCredencial" HEAD -- "$M/ReglasUi.php" && git grep -qF "una credencial nunca salen en toArray" HEAD -- "$M/ModeloEloquentEmitter.php" && git grep -qF "encrypted:array" HEAD -- "$M/ModeloEloquentEmitter.php" && test -f tests/Generador/Importador/Emisores/CredencialesModeloTest.php && test -f tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php && git grep -qF "hefesto_tenant_actual" HEAD -- "$M/MigracionPortableEmitter.php" && git grep -qF "_tenant_foreign" HEAD -- "$M/MigracionPortableEmitter.php" && echo DEPENDENCIAS_OK || echo DEPENDENCIAS_AUSENTES
```

- `DEPENDENCIAS_OK`: sigue con la Tarea 1.
- `DEPENDENCIAS_AUSENTES`, o cualquier otra salida: escribe `bloqueo.md` con la salida literal y PARA. No construyas, no
  «adaptes» el plan ni lo que falte. Si lo que falla es una señal de dev-da cuyo nombre cambió, dilo en `bloqueo.md` con
  el nombre real: el arquitecto ajusta la señal. La Tarea 0 NO exige la columna de tenant del pivote: esa llega con
  `scaffold-rls-pivotes-tenant`, después de este plan y en el mismo PR.
- Las señales de dev-da son `hefesto_tenant_actual` (la función con falla cerrado) y `_tenant_foreign` (las FK
  compuestas), ambas en `MigracionPortableEmitter.php`. Las de credenciales
  son `esPasswordDeAutenticable`, `esCredencial`, el comentario del bloque `$ocultos` y el cast `encrypted:array`.
- Después, y antes de la Tarea 1, aplica la regla de bloqueo: cada bloque «Antes» de las Ediciones 1.x, 2.x y 3.x debe
  aparecer literal y una sola vez en su archivo (búscalo con `grep -c` por una línea característica). Si con las
  dependencias ya fusionadas alguno no aparece, `bloqueo.md` y PARA: el plan se re-sella como `-r2`.

## Tarea 1 — F06: todo campo cifrado va en `$hidden` y la edición de Filament los sigue rellenando

Cubre F06. Deja de serializar los campos cifrados y mantiene la edición de Filament funcionando (ver el diagnóstico:
sin la Edición 1.3 a 1.5 el cambio borraría datos al editar). Los tests nuevos son dos archivos: uno del modelo y otro
de la página de edición.

**Rutas permitidas:** `generador/Importador/Emisor/FilamentResourceEmitter.php`, `generador/Importador/Emisor/ModeloEloquentEmitter.php`, `tests/Generador/Importador/Emisores/CredencialesModeloTest.php`, `tests/Generador/Importador/Emisores/EdicionConCifradosTest.php`, `tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php`, `tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource/Pages/EditAtencionClinica.php.golden`, `tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource/Pages/EditPaciente.php.golden`, `tests/Generador/fixtures/emisores/academia/app/Modulos/Academia/Models/Alumno.php`, `tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php`, `tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/Paciente.php`, `tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource/Pages/EditAtencionClinica.php`, `tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource/Pages/EditPaciente.php`, `tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php`, `tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/Paciente.php`, `tests/Generador/fixtures/modulos/veterinaria/manifest.json`.

**Pasos**

1. Estado de partida (solo en esta tarea; la Tarea 0 ya dio `DEPENDENCIAS_OK`). Si falla, `bloqueo.md` con la salida y PARA:

```bash
bash "$S/verificar.sh" i141-fix-emisores-datos 1 'test -z "$(git status --short)" && git merge-base --is-ancestor 8b0321ca HEAD'
```

2. Crear los tests de aceptación (se copian tal cual y no se ajustan después):

Crear `tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ApoyoEmisores.php';

use App\Modulos\Veterinaria\Models\AtencionClinica;
use App\Modulos\Veterinaria\Models\Paciente;
use Generador\Importador\Emisor\ModeloEloquentEmitter;
use Illuminate\Foundation\Auth\User;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;

function ocultosUsuario(string $tenant): User
{
    return (new class extends User
    {
        protected $guarded = [];
    })->forceFill(['id' => crc32($tenant), 'tenant_id' => $tenant]);
}

beforeEach(function () {
    config(['app.key' => 'base64:'.base64_encode(str_repeat('k', 32))]);
    app()->forgetInstance('encrypter');
    Crypt::clearResolvedInstance('encrypter');
    config([
        'database.connections.emisores_sqlite' => ['driver' => 'sqlite', 'database' => ':memory:', 'prefix' => '', 'foreign_key_constraints' => true],
        'database.default' => 'emisores_sqlite',
    ]);
});

afterEach(function () {
    Auth::forgetUser();
    DB::purge('emisores_sqlite');
});

it('el modelo emitido oculta todo campo cifrado y su hash, y deja visibles los campos en claro', function () {
    $ir = emisoresIrModificado('veterinaria', function (array $ir): array {
        $ir['entities'][0]['fields'][] = [
            'name' => 'saldo_pendiente', 'type' => 'text', 'nullable' => true,
            'security' => ['classification' => 'financial', 'storage' => 'encrypted_seguro', 'searchable_hash' => false, 'arcop_exportable' => true, 'arcop_erasable' => 'retain_legal'],
        ];

        return $ir;
    });
    $modelos = emisoresMapa((new ModeloEloquentEmitter)->emitir($ir));
    $paciente = $modelos['app/Modulos/Veterinaria/Models/Paciente.php'];
    $atencion = $modelos['app/Modulos/Veterinaria/Models/AtencionClinica.php'];

    expect($paciente)->toContain("    protected \$hidden = [\n        'tutor_rut',\n        'tutor_rut_hash',\n        'tutor_telefono',\n        'tutor_telefono_hash',\n        'saldo_pendiente',\n    ];")
        ->and($atencion)->toContain("    protected \$hidden = [\n        'diagnostico',\n    ];");
});

it('una credencial va en $hidden junto con los datos personales y sus hashes, en el orden del IR', function () {
    $ir = emisoresIrModificado('veterinaria', function (array $ir): array {
        $ir['entities'][0]['fields'][] = [
            'name' => 'api_key', 'type' => 'string', 'nullable' => true,
            'security' => ['classification' => 'credential', 'storage' => 'encrypted_seguro', 'searchable_hash' => false, 'arcop_exportable' => false, 'arcop_erasable' => 'purge'],
        ];

        return $ir;
    });
    $paciente = emisoresMapa((new ModeloEloquentEmitter)->emitir($ir))['app/Modulos/Veterinaria/Models/Paciente.php'];

    expect($paciente)->toContain("    protected \$hidden = [\n        'tutor_rut',\n        'tutor_rut_hash',\n        'tutor_telefono',\n        'tutor_telefono_hash',\n        'api_key',\n    ];");
});

it('un modelo sin campos cifrados no declara $hidden', function () {
    $modelos = emisoresMapa((new ModeloEloquentEmitter)->emitir(emisoresIr('minimo')));

    expect(implode("\n", $modelos))->not->toContain('$hidden');
});

it('toArray y toJson no exponen ningún campo cifrado ni su hash, pero el modelo los sigue leyendo', function () {
    foreach (emisoresInstalar('veterinaria') as $migracion) {
        $migracion->up();
    }
    $this->actingAs(ocultosUsuario('t-a'));
    $paciente = Paciente::create(['tutor_rut' => '12.345.678-5', 'tutor_telefono' => '+56 9 1234 5678', 'especie' => 'canino']);
    $atencion = AtencionClinica::create(['paciente_id' => $paciente->getKey(), 'peso_kg' => 12.5, 'dosis_mg_por_kg' => 0.75, 'diagnostico' => 'diagnostico-sintetico']);

    $pacienteFresco = Paciente::query()->findOrFail($paciente->getKey());
    $atencionFresca = AtencionClinica::query()->findOrFail($atencion->getKey());
    $prohibidosDePaciente = ['tutor_rut', 'tutor_rut_hash', 'tutor_telefono', 'tutor_telefono_hash'];

    expect(array_intersect(array_keys($pacienteFresco->toArray()), $prohibidosDePaciente))->toBe([])
        ->and(array_intersect(array_keys($paciente->toArray()), $prohibidosDePaciente))->toBe([])
        ->and(array_intersect(array_keys(Paciente::query()->get()->toArray()[0]), $prohibidosDePaciente))->toBe([])
        ->and($pacienteFresco->toArray())->toHaveKey('especie')
        ->and($pacienteFresco->toJson())->not->toContain('tutor_')
        ->and($pacienteFresco->toJson())->not->toContain('12.345.678-5')
        ->and(array_key_exists('diagnostico', $atencionFresca->toArray()))->toBeFalse()
        ->and($atencionFresca->toJson())->not->toContain('diagnostico-sintetico')
        ->and($pacienteFresco->getAttribute('tutor_rut'))->toBe('12.345.678-5')
        ->and($atencionFresca->getAttribute('diagnostico'))->toBe('diagnostico-sintetico')
        ->and($pacienteFresco->makeVisible('tutor_rut')->toArray()['tutor_rut'])->toBe('12.345.678-5');
});
```

Crear `tests/Generador/Importador/Emisores/EdicionConCifradosTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ApoyoEmisores.php';
require_once __DIR__.'/ayuda-emisores-ui.php';

use App\Filament\Resources\Modulos\Veterinaria\AtencionClinicaResource\Pages\EditAtencionClinica;
use App\Filament\Resources\Modulos\Veterinaria\PacienteResource\Pages\EditPaciente;
use App\Modulos\Veterinaria\Models\AtencionClinica;
use App\Modulos\Veterinaria\Models\Paciente;
use Generador\Importador\Emisor\FilamentResourceEmitter;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\Crypt;

const EDICION_BASE = 'app/Filament/Resources/Modulos/Veterinaria/';

beforeEach(function () {
    config(['app.key' => 'base64:'.base64_encode(str_repeat('k', 32))]);
    app()->forgetInstance('encrypter');
    Crypt::clearResolvedInstance('encrypter');
});

it('solo la página de edición rellena los campos cifrados que el formulario muestra', function () {
    $archivos = uiPorRuta((new FilamentResourceEmitter)->emitir(uiIr()));
    $paciente = $archivos[EDICION_BASE.'PacienteResource/Pages/EditPaciente.php'];
    $atencion = $archivos[EDICION_BASE.'AtencionClinicaResource/Pages/EditAtencionClinica.php'];

    expect($paciente)->toContain('protected function mutateFormDataBeforeFill(array $data): array')
        ->and($paciente)->toContain("return \$data + \$this->getRecord()->only(['tutor_rut', 'tutor_telefono']);")
        ->and($atencion)->toContain("return \$data + \$this->getRecord()->only(['diagnostico']);")
        ->and($archivos[EDICION_BASE.'PacienteResource/Pages/CreatePaciente.php'])->not->toContain('mutateFormDataBeforeFill')
        ->and($archivos[EDICION_BASE.'PacienteResource/Pages/ListPaciente.php'])->not->toContain('mutateFormDataBeforeFill')
        ->and($archivos[EDICION_BASE.'PacienteResource.php'])->toContain("TextInput::make('tutor_rut')")
        ->and($archivos[EDICION_BASE.'PacienteResource.php'])->toContain("TextInput::make('tutor_telefono')")
        ->and($archivos[EDICION_BASE.'AtencionClinicaResource.php'])->toContain("Textarea::make('diagnostico')");
});

it('la página de edición no rellena una credencial: el formulario no la muestra', function () {
    $ir = uiIr(function (array $ir): array {
        $ir['entities'][0]['fields'][] = uiCampo('api_key', 'string', ['security' => [
            'classification' => 'credential',
            'storage' => 'encrypted_seguro',
            'searchable_hash' => false,
            'arcop_exportable' => false,
            'arcop_erasable' => 'purge',
        ]]);

        return $ir;
    });
    $paciente = uiPorRuta((new FilamentResourceEmitter)->emitir($ir))[EDICION_BASE.'PacienteResource/Pages/EditPaciente.php'];

    expect($paciente)->toContain("return \$data + \$this->getRecord()->only(['tutor_rut', 'tutor_telefono']);")
        ->and($paciente)->not->toContain('api_key');
});

it('una entidad sin campos cifrados no emite el relleno de la edición', function () {
    $archivos = uiPorRuta((new FilamentResourceEmitter)->emitir(uiIr(null, 'minimo.json')));
    $edicion = array_filter($archivos, fn (string $ruta) => str_contains($ruta, '/Pages/Edit'), ARRAY_FILTER_USE_KEY);

    expect($edicion)->toHaveCount(1)
        ->and(implode("\n", $edicion))->not->toContain('mutateFormDataBeforeFill');
});

it('el relleno de la edición devuelve los campos cifrados descifrados aunque el modelo los oculte', function () {
    uiCargarVeterinaria();
    $paciente = (new Paciente)->forceFill(['tutor_rut' => '12.345.678-5', 'tutor_telefono' => '+56 9 1234 5678', 'especie' => 'canino']);
    $atencion = (new AtencionClinica)->forceFill(['diagnostico' => 'diagnostico-sintetico', 'peso_kg' => 12.5]);

    $rellenar = function (object $pagina, Model $registro): array {
        $pagina->record = $registro;
        $metodo = new ReflectionMethod($pagina, 'mutateFormDataBeforeFill');

        return $metodo->invoke($pagina, $registro->attributesToArray());
    };
    $datosPaciente = $rellenar(new EditPaciente, $paciente);
    $datosAtencion = $rellenar(new EditAtencionClinica, $atencion);

    expect($paciente->attributesToArray())->not->toHaveKey('tutor_rut')
        ->and($datosPaciente)->toHaveKey('tutor_rut', '12.345.678-5')
        ->and($datosPaciente)->toHaveKey('tutor_telefono', '+56 9 1234 5678')
        ->and($datosPaciente)->toHaveKey('especie', 'canino')
        ->and(array_key_exists('tutor_rut_hash', $datosPaciente))->toBeFalse()
        ->and($datosAtencion)->toHaveKey('diagnostico', 'diagnostico-sintetico');
});
```

3. Rojo (tests creados, emisores sin tocar):

```bash
bash "$S/verificar.sh" i141-fix-emisores-datos 1 --rojo '~/bin/carga-segura i141-emd-rojo-1 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php tests/Generador/Importador/Emisores/EdicionConCifradosTest.php'
```
   → sale distinto de 0: fallan 6 de los 8 casos (`el modelo emitido oculta todo campo cifrado y su hash...`, `una credencial va en $hidden...`, `toArray y toJson no exponen...`, `solo la página de edición rellena...`, `la página de edición no rellena una credencial...` y `el relleno de la edición devuelve...`); pasan los 2 de «sin campos cifrados» (Pest los marca con un aviso por `file_get_contents(.env)`, que es del entorno y no cuenta como fallo).

4. Editar los emisores. Cada bloque «Antes» es texto de `develop` y debe aparecer literal y una sola vez; si no, `bloqueo.md` con el archivo y el bloque, y PARA (no lo «adaptes»).

Edición 1.1 — `generador/Importador/Emisor/ModeloEloquentEmitter.php` (bloque `$hidden` del modelo). **ESTADO FUTURO**: es el bloque que deja `i141-fix-credenciales-r2` (su Tarea 4), no el de `8b0321ca`.

Antes (ESTADO FUTURO; debe aparecer literal y una sola vez):

```php
        // Un hash de búsqueda y una credencial nunca salen en toArray()/toJson().
        $ocultos = [
            ...array_map(fn ($c) => $c->nombre.'_hash', $conHash),
            ...array_map(fn ($c) => $c->nombre, $credenciales),
        ];
        if ($ocultos !== []) {
            $bloques[] = $this->propiedadLista('hidden', $ocultos);
        }
```

Después:

```php
        $ocultos = $this->ocultos($entidad);
        if ($ocultos !== []) {
            $bloques[] = $this->propiedadLista('hidden', $ocultos);
        }
```

Edición 1.1 bis — `generador/Importador/Emisor/ModeloEloquentEmitter.php` (`$credenciales` queda sin uso). **ESTADO FUTURO**.

Antes (ESTADO FUTURO; debe aparecer literal y una sola vez):

```php
        $cifrados = array_filter($entidad->campos, fn ($c) => $c->cifrado && $c->clasificacion !== 'credential');
        $credenciales = array_values(array_filter($entidad->campos, fn ($c) => $c->clasificacion === 'credential'));
```

Después:

```php
        $cifrados = array_filter($entidad->campos, fn ($c) => $c->cifrado && $c->clasificacion !== 'credential');
```

Edición 1.2 — `generador/Importador/Emisor/ModeloEloquentEmitter.php` (método nuevo `ocultos()`, antes de `casts()`)

Antes (debe aparecer literal y una sola vez):

```php
    /**
     * @return list<string>
     */
    private function casts(Entidad $entidad): array
```

Después:

```php
    /**
     * Lo que nunca sale en toArray() ni en JSON: todo campo cifrado (datos personales, de salud, financieros o una
     * credencial: el cast los descifra al leer) y el hash de búsqueda de los que lo tienen.
     *
     * @return list<string>
     */
    private function ocultos(Entidad $entidad): array
    {
        $ocultos = [];
        foreach ($entidad->campos as $campo) {
            if ($campo->cifrado || $campo->clasificacion === 'credential') {
                $ocultos[] = $campo->nombre;
            }
            if ($campo->hashBusqueda) {
                $ocultos[] = $campo->nombre.'_hash';
            }
        }

        return $ocultos;
    }

    /**
     * @return list<string>
     */
    private function casts(Entidad $entidad): array
```

Edición 1.3 — `generador/Importador/Emisor/FilamentResourceEmitter.php` (llamada que emite la página de edición)

Antes (debe aparecer literal y una sola vez):

```php
            $archivos[] = new ArchivoEmitido("{$base}/{$nombre}Resource/Pages/Edit{$nombre}.php", $this->pagina($modulo, $espacio, $nombre, 'Edit', 'EditRecord', 'DeleteAction'));
```

Después:

```php
            $archivos[] = new ArchivoEmitido("{$base}/{$nombre}Resource/Pages/Edit{$nombre}.php", $this->pagina($modulo, $espacio, $nombre, 'Edit', 'EditRecord', 'DeleteAction', $this->camposCifradosDelFormulario($ir, $entidad)));
```

Edición 1.4 — `generador/Importador/Emisor/FilamentResourceEmitter.php` (firma de `pagina()` y método nuevo `camposCifradosDelFormulario()`)

Antes (debe aparecer literal y una sola vez):

```php
    private function pagina(string $modulo, string $espacio, string $entidad, string $prefijo, string $base, ?string $accion): string
```

Después:

```php
    /**
     * Campos cifrados que el formulario de edición muestra. El modelo los oculta de toArray() y de JSON
     * ($hidden) y Filament rellena el formulario con attributesToArray(): sin rellenarlos aparte, editar un
     * registro mostraría vacío un dato que existe y, al guardar, lo borraría. Mismo criterio de exclusión
     * que formulario(), credenciales incluidas (el formulario no las muestra: no se rellenan).
     *
     * @param  array<string, mixed>  $entidad
     * @return list<string>
     */
    private function camposCifradosDelFormulario(ModuloIr $ir, array $entidad): array
    {
        $primaria = ReglasUi::texto(ReglasUi::primaria($entidad), 'name');
        $tenant = ReglasUi::claveTenant($ir);
        $maquina = is_array($entidad['state_machine'] ?? null) ? $entidad['state_machine'] : null;
        $campoMaquina = $maquina === null ? null : ReglasUi::identificador(ReglasUi::texto($maquina, 'field'));

        $nombres = [];
        foreach (ReglasUi::campos($entidad) as $campo) {
            $nombre = ReglasUi::identificador(ReglasUi::texto($campo, 'name'));
            if ($nombre === $primaria || $nombre === $tenant || $nombre === $campoMaquina || ReglasUi::esHash($campo) || ReglasUi::esCredencial($campo)) {
                continue;
            }
            if (ReglasUi::esCifrado($campo)) {
                $nombres[] = $nombre;
            }
        }

        return $nombres;
    }

    /** @param  list<string>  $camposCifrados  solo la página de edición los rellena */
    private function pagina(string $modulo, string $espacio, string $entidad, string $prefijo, string $base, ?string $accion, array $camposCifrados = []): string
```

Edición 1.5 — `generador/Importador/Emisor/FilamentResourceEmitter.php` (cuerpo de `pagina()`: `mutateFormDataBeforeFill` de la edición)

Antes (debe aparecer literal y una sola vez):

```php
                '        ];',
                '    }',
            ]);
        }

        return implode("\n", [
            '<?php',
```

Después:

```php
                '        ];',
                '    }',
            ]);
        }

        if ($camposCifrados !== []) {
            $lista = implode(', ', array_map(fn (string $campo) => ReglasUi::literalPhp($campo), $camposCifrados));
            $cuerpo .= implode("\n", [
                '',
                '',
                '    /**',
                '     * Los campos cifrados no salen en toArray() ni en JSON ($hidden del modelo), pero el formulario de',
                '     * edición los necesita: se rellenan aquí, solo para quien edita el registro.',
                '     *',
                '     * @param  array<string, mixed>  $data',
                '     * @return array<string, mixed>',
                '     */',
                '    protected function mutateFormDataBeforeFill(array $data): array',
                '    {',
                "        return \$data + \$this->getRecord()->only([{$lista}]);",
                '    }',
            ]);
        }

        return implode("\n", [
            '<?php',
```


Edición 1.6 — `tests/Generador/Importador/Emisores/CredencialesModeloTest.php` (el `$hidden` de un modelo con datos personales y una credencial). **ESTADO FUTURO**: el test lo crea `i141-fix-credenciales-r2` y fija el orden anterior de `$hidden`, sin los campos cifrados que este plan agrega.

Antes (ESTADO FUTURO; debe aparecer literal y una sola vez):

```php
    expect($modelo)->toContain("    protected \$hidden = [\n        'tutor_rut_hash',\n        'tutor_telefono_hash',\n        'api_key',\n    ];")
```

Después:

```php
    expect($modelo)->toContain("    protected \$hidden = [\n        'tutor_rut',\n        'tutor_rut_hash',\n        'tutor_telefono',\n        'tutor_telefono_hash',\n        'api_key',\n    ];")
```

5. `vendor/bin/pint --dirty --format agent` ANTES de regenerar (los fixtures son salida del emisor y `module verify` los compara por bytes: nunca se formatean ni se editan a mano).

6. Regenerar los fixtures con el comando real, en una sola línea (no usa Python ni red; escribe solo en directorios temporales y copia sobre los fixtures; termina con `diff -r` = 0 y borra los temporales):

```bash
T="$(mktemp -d)" && U="$(mktemp -d)" && trap 'rm -rf "$T" "$U"' EXIT && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && SCAFFOLD_MODULOS_DIR="$U" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/multitenant_sin_rls.json --reemplazar --json >/dev/null && F=tests/Generador/fixtures && cp -r "$T/veterinaria/." "$F/modulos/veterinaria/" && (cd "$F/emisores/veterinaria" && find . -type f | while read -r f; do cp "$T/veterinaria/$f" "$f"; done) && (cd "$F/emisores/academia" && find . -type f | while read -r f; do cp "$U/academia/$f" "$f"; done) && (cd "$F/emisores-ui/veterinaria" && find . -type f -name "*.golden" | while read -r g; do cp "$T/veterinaria/${g%.golden}" "$g"; done) && diff -r "$T/veterinaria" "$F/modulos/veterinaria" && echo regenerado
```

7. Comprobar que el árbol cambió exactamente en los 15 archivos declarados y que el manifiesto cambió 4 línea(s) (los hashes de los archivos regenerados):

```bash
git add -- tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php tests/Generador/Importador/Emisores/EdicionConCifradosTest.php
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/FilamentResourceEmitter.php generador/Importador/Emisor/ModeloEloquentEmitter.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/EdicionConCifradosTest.php tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource/Pages/EditAtencionClinica.php.golden tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource/Pages/EditPaciente.php.golden tests/Generador/fixtures/emisores/academia/app/Modulos/Academia/Models/Alumno.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/Paciente.php tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource/Pages/EditAtencionClinica.php tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource/Pages/EditPaciente.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/Paciente.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "
test "$(git diff --numstat HEAD -- tests/Generador/fixtures/modulos/veterinaria/manifest.json | cut -f1-2 | tr "\t" " ")" = "4 4"
```
   Si algo no se cumple, `bloqueo.md` con la salida de `git status --short` y PARA.

8. Commit:

```bash
git -c core.fsmonitor=false commit -m "fix(importador): el modelo emitido oculta de toArray y JSON todo campo cifrado y la edición de Filament los sigue rellenando" --only -- generador/Importador/Emisor/FilamentResourceEmitter.php generador/Importador/Emisor/ModeloEloquentEmitter.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/EdicionConCifradosTest.php tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource/Pages/EditAtencionClinica.php.golden tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource/Pages/EditPaciente.php.golden tests/Generador/fixtures/emisores/academia/app/Modulos/Academia/Models/Alumno.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/Paciente.php tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource/Pages/EditAtencionClinica.php tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource/Pages/EditPaciente.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/Paciente.php tests/Generador/fixtures/modulos/veterinaria/manifest.json
```

9. Verdes, cada uno con `1`, en este orden:

   - `bash "$S/verificar.sh" i141-fix-emisores-datos 1 '~/bin/carga-segura i141-emd-pest-1 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php tests/Generador/Importador/Emisores/EdicionConCifradosTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php tests/Generador/Importador/Emisores/HashYTenantEmitterTest.php'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 1 '~/bin/carga-segura i141-emd-amplio -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores tests/Generador/Importador/ComandoImportTest.php tests/Generador/Importador/ComandoModuleTest.php tests/Generador/Importador/ModuleAddTest.php tests/Generador/Importador/CompiladorTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/ImportadorUniversalTest.php'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 1 '~/bin/carga-segura i141-emd-phpstan -- env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 1 'vendor/bin/pint --test generador/Importador/Emisor/FilamentResourceEmitter.php generador/Importador/Emisor/ModeloEloquentEmitter.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/EdicionConCifradosTest.php tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 1 'T="$(mktemp -d)" && trap "rm -rf $T" EXIT && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 1 'for f in $(cd tests/Generador/fixtures/emisores/veterinaria && find . -type f); do cmp "tests/Generador/fixtures/emisores/veterinaria/$f" "tests/Generador/fixtures/modulos/veterinaria/$f" || exit 1; done && for g in $(cd tests/Generador/fixtures/emisores-ui/veterinaria && find . -type f -name "*.golden"); do cmp "tests/Generador/fixtures/emisores-ui/veterinaria/$g" "tests/Generador/fixtures/modulos/veterinaria/${g%.golden}" || exit 1; done'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 1 'U="$(mktemp -d)" && trap "rm -rf $U" EXIT && SCAFFOLD_MODULOS_DIR="$U" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/multitenant_sin_rls.json --reemplazar --json >/dev/null && for f in $(cd tests/Generador/fixtures/emisores/academia && find . -type f); do cmp "$U/academia/$f" "tests/Generador/fixtures/emisores/academia/$f" || exit 1; done'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 1 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/FilamentResourceEmitter.php generador/Importador/Emisor/ModeloEloquentEmitter.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/EdicionConCifradosTest.php tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource/Pages/EditAtencionClinica.php.golden tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource/Pages/EditPaciente.php.golden tests/Generador/fixtures/emisores/academia/app/Modulos/Academia/Models/Alumno.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/Paciente.php tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource/Pages/EditAtencionClinica.php tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource/Pages/EditPaciente.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/Paciente.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 1 'test "$(git diff --numstat HEAD~1 HEAD -- tests/Generador/fixtures/modulos/veterinaria/manifest.json | cut -f1-2 | tr "\t" " ")" = "4 4"'`

## Tarea 2 — N1 / F04: el scope de tenant emitido falla cerrado al crear sin tenant y da `comoTenant` a seeders y colas

Cubre N1 / F04. Depende de la Tarea 1 solo por el orden de los commits (cada tarea regenera los fixtures sobre el
estado anterior). Las cuatro ediciones tocan únicamente la constante `SCOPE` de `AlcanceDeTenantEmitter.php`
(`:17-104`); la constante `MIDDLEWARE` queda para el plan de RLS.

**Rutas permitidas:** `generador/Importador/Emisor/AlcanceDeTenantEmitter.php`, `tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php`, `tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php`, `tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php`, `tests/Generador/fixtures/modulos/veterinaria/manifest.json`.

**Pasos**

1. Crear los tests de aceptación (se copian tal cual y no se ajustan después):

Crear `tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ApoyoEmisores.php';

use App\Modulos\Veterinaria\Models\Paciente;
use App\Modulos\Veterinaria\Scopes\AlcanceDeTenant;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Foundation\Auth\User;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;

function tenantUsuario(string $tenant): User
{
    return (new class extends User
    {
        protected $guarded = [];
    })->forceFill(['id' => crc32($tenant), 'tenant_id' => $tenant]);
}

/** @return array<string, mixed> */
function tenantPaciente(string $rut): array
{
    return ['tutor_rut' => $rut, 'tutor_telefono' => '+56 9 0000 0000', 'especie' => 'canino'];
}

beforeEach(function () {
    config(['app.key' => 'base64:'.base64_encode(str_repeat('k', 32))]);
    app()->forgetInstance('encrypter');
    Crypt::clearResolvedInstance('encrypter');
    config([
        'database.connections.emisores_sqlite' => ['driver' => 'sqlite', 'database' => ':memory:', 'prefix' => '', 'foreign_key_constraints' => true],
        'database.default' => 'emisores_sqlite',
    ]);
    foreach (emisoresInstalar('veterinaria') as $migracion) {
        $migracion->up();
    }
});

afterEach(function () {
    Auth::forgetUser();
    DB::purge('emisores_sqlite');
});

it('sin usuario y con tenant_id explícito la creación falla cerrada y no escribe nada', function () {
    Auth::forgetUser();

    $crear = fn () => (new Paciente)->forceFill(tenantPaciente('11.111.111-1') + ['tenant_id' => 't-a'])->save();

    expect($crear)->toThrow(AuthorizationException::class, 'No hay tenant para la fila nueva.');
    expect(DB::table('vet_pacientes')->count())->toBe(0);
});

it('con un usuario sin tenant y con tenant_id explícito la creación también falla cerrada', function () {
    $this->actingAs(tenantUsuario('t-a')->forceFill(['tenant_id' => null]));

    $crear = fn () => (new Paciente)->forceFill(tenantPaciente('22.222.222-2') + ['tenant_id' => 't-b'])->save();

    expect($crear)->toThrow(AuthorizationException::class, 'No hay tenant para la fila nueva.');
    expect(DB::table('vet_pacientes')->count())->toBe(0);
});

it('comoTenant es la vía explícita sin usuario: crea y ve solo las filas de ese tenant', function () {
    Auth::forgetUser();

    $creado = AlcanceDeTenant::comoTenant('t-a', fn () => Paciente::create(tenantPaciente('33.333.333-3')));

    expect($creado->getAttribute('tenant_id'))->toBe('t-a')
        ->and(DB::table('vet_pacientes')->value('tenant_id'))->toBe('t-a')
        ->and(Paciente::count())->toBe(0)
        ->and(AlcanceDeTenant::comoTenant('t-a', fn () => Paciente::count()))->toBe(1)
        ->and(AlcanceDeTenant::comoTenant('t-b', fn () => Paciente::count()))->toBe(0)
        ->and(AlcanceDeTenant::tenantActual())->toBeNull();
});

it('dentro de comoTenant sigue sin poderse escribir en otro tenant', function () {
    Auth::forgetUser();

    $crear = fn () => AlcanceDeTenant::comoTenant('t-a', fn () => (new Paciente)->forceFill(tenantPaciente('44.444.444-4') + ['tenant_id' => 't-b'])->save());
    $propio = AlcanceDeTenant::comoTenant('t-a', fn () => (new Paciente)->forceFill(tenantPaciente('55.555.555-5') + ['tenant_id' => 't-a'])->save());

    expect($crear)->toThrow(AuthorizationException::class, 'No se puede crear una fila en otro tenant.');
    expect($propio)->toBeTrue();
    expect(DB::table('vet_pacientes')->pluck('tenant_id')->all())->toBe(['t-a']);
});

it('comoTenant anida, restaura el contexto al salir aunque falle y rechaza un tenant vacío', function () {
    $this->actingAs(tenantUsuario('u-a'));
    $vistos = [];

    AlcanceDeTenant::comoTenant('t-a', function () use (&$vistos) {
        $vistos[] = AlcanceDeTenant::tenantActual();
        AlcanceDeTenant::comoTenant('t-b', function () use (&$vistos) {
            $vistos[] = AlcanceDeTenant::tenantActual();
        });
        $vistos[] = AlcanceDeTenant::tenantActual();
    });

    expect($vistos)->toBe(['t-a', 't-b', 't-a'])
        ->and(AlcanceDeTenant::tenantActual())->toBe('u-a');

    $falla = fn () => AlcanceDeTenant::comoTenant('t-a', fn () => throw new RuntimeException('falla del seeder'));

    expect($falla)->toThrow(RuntimeException::class, 'falla del seeder');
    expect(AlcanceDeTenant::tenantActual())->toBe('u-a');
    expect(fn () => AlcanceDeTenant::comoTenant('', fn () => 1))->toThrow(AuthorizationException::class);
    expect(AlcanceDeTenant::tenantActual())->toBe('u-a');
});

it('el scope emitido lleva la vía explícita y ya no deja crear sin tenant', function () {
    $scope = (string) file_get_contents(base_path('tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php'));

    expect($scope)->toContain('public static function comoTenant(string $tenant, Closure $hacer): mixed')
        ->and($scope)->toContain("        if (\$tenant === null) {\n            throw new AuthorizationException('No hay tenant para la fila nueva.');\n        }\n");
});
```

2. Rojo (tests creados, emisores sin tocar):

```bash
bash "$S/verificar.sh" i141-fix-emisores-datos 2 --rojo '~/bin/carga-segura i141-emd-rojo-2 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php'
```
   → sale distinto de 0: fallan los 6 casos (el seis es el que lee el scope dorado: no tiene `comoTenant`); ninguno falla por sintaxis ni por emisión.

3. Editar los emisores. Cada bloque «Antes» es texto de `develop` y debe aparecer literal y una sola vez; si no, `bloqueo.md` con el archivo y el bloque, y PARA (no lo «adaptes»).

Edición 2.1 — `generador/Importador/Emisor/AlcanceDeTenantEmitter.php` (importación `Closure` del scope emitido)

Antes (debe aparecer literal y una sola vez):

```php
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Scope;
use Illuminate\Support\Facades\Auth;

/**
 * Aísla las filas por __CLAVE__: cada consulta ve solo las del tenant del usuario autenticado.
 *
 * Sin usuario, o con un usuario sin __CLAVE__, no ve ninguna fila (falla cerrada). Al crear asigna el
 * tenant del usuario; nunca deja escribir en otro tenant ni mover una fila de tenant.
 *
```

Después:

```php
use Closure;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Scope;
use Illuminate\Support\Facades\Auth;

/**
 * Aísla las filas por __CLAVE__: cada consulta ve solo las del tenant del usuario autenticado.
 *
 * Sin usuario, o con un usuario sin __CLAVE__, no ve ninguna fila y no se puede crear ninguna (falla cerrada,
 * aunque la fila traiga su __CLAVE__). Al crear asigna el tenant del usuario; nunca deja escribir en otro
 * tenant ni mover una fila de tenant. Un seeder, un job o un comando, que no tienen usuario, nombran el tenant
 * con comoTenant(): es la única vía sin usuario y queda a la vista en el código.
 *
```

Edición 2.2 — `generador/Importador/Emisor/AlcanceDeTenantEmitter.php` (propiedad `$contexto` del scope emitido)

Antes (debe aparecer literal y una sola vez):

```php
    public const CLAVE = '__CLAVE__';

```

Después:

```php
    public const CLAVE = '__CLAVE__';

    /** @var list<string> tenants fijados por comoTenant(): el último manda y cada uno se quita al salir */
    private static array $contexto = [];

```

Edición 2.3 — `generador/Importador/Emisor/AlcanceDeTenantEmitter.php` (`alCrear` del scope emitido: sin tenant nunca crea)

Antes (debe aparecer literal y una sola vez):

```php
        if ($tenant === null) {
            if ($vacio) {
                throw new AuthorizationException('No hay tenant para la fila nueva.');
            }

            return;
        }
```

Después:

```php
        if ($tenant === null) {
            throw new AuthorizationException('No hay tenant para la fila nueva.');
        }
```

Edición 2.4 — `generador/Importador/Emisor/AlcanceDeTenantEmitter.php` (`comoTenant()` y `tenantActual()` del scope emitido)

Antes (debe aparecer literal y una sola vez):

```php
    public static function tenantActual(): ?string
    {
        $usuario = Auth::user();
```

Después:

```php
    /**
     * Corre $hacer como el tenant dado: la vía explícita para quien no tiene usuario (seeder, job, comando).
     * Solo código del servidor la llama, nunca con un valor que venga de la petición. No es un bypass: el scope
     * y la creación siguen aplicando para ese tenant, y al salir se restaura el contexto anterior aunque
     * $hacer lance.
     *
     * @template T
     *
     * @param  Closure(): T  $hacer
     * @return T
     */
    public static function comoTenant(string $tenant, Closure $hacer): mixed
    {
        if ($tenant === '') {
            throw new AuthorizationException('El tenant del contexto no puede estar vacío.');
        }

        self::$contexto[] = $tenant;

        try {
            return $hacer();
        } finally {
            array_pop(self::$contexto);
        }
    }

    public static function tenantActual(): ?string
    {
        if (self::$contexto !== []) {
            return self::$contexto[array_key_last(self::$contexto)];
        }

        $usuario = Auth::user();
```

4. `vendor/bin/pint --dirty --format agent` ANTES de regenerar (los fixtures son salida del emisor y `module verify` los compara por bytes: nunca se formatean ni se editan a mano).

5. Regenerar los fixtures con el comando real, en una sola línea (no usa Python ni red; escribe solo en directorios temporales y copia sobre los fixtures; termina con `diff -r` = 0 y borra los temporales):

```bash
T="$(mktemp -d)" && U="$(mktemp -d)" && trap 'rm -rf "$T" "$U"' EXIT && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && SCAFFOLD_MODULOS_DIR="$U" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/multitenant_sin_rls.json --reemplazar --json >/dev/null && F=tests/Generador/fixtures && cp -r "$T/veterinaria/." "$F/modulos/veterinaria/" && (cd "$F/emisores/veterinaria" && find . -type f | while read -r f; do cp "$T/veterinaria/$f" "$f"; done) && (cd "$F/emisores/academia" && find . -type f | while read -r f; do cp "$U/academia/$f" "$f"; done) && (cd "$F/emisores-ui/veterinaria" && find . -type f -name "*.golden" | while read -r g; do cp "$T/veterinaria/${g%.golden}" "$g"; done) && diff -r "$T/veterinaria" "$F/modulos/veterinaria" && echo regenerado
```

6. Comprobar que el árbol cambió exactamente en los 5 archivos declarados y que el manifiesto cambió 1 línea(s) (los hashes de los archivos regenerados):

```bash
git add -- tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "
test "$(git diff --numstat HEAD -- tests/Generador/fixtures/modulos/veterinaria/manifest.json | cut -f1-2 | tr "\t" " ")" = "1 1"
```
   Si algo no se cumple, `bloqueo.md` con la salida de `git status --short` y PARA.

7. Commit:

```bash
git -c core.fsmonitor=false commit -m "fix(importador): el scope de tenant emitido falla cerrado al crear sin tenant y ofrece comoTenant para seeders y colas" --only -- generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/manifest.json
```

8. Verdes, cada uno con `2`, en este orden:

   - `bash "$S/verificar.sh" i141-fix-emisores-datos 2 '~/bin/carga-segura i141-emd-pest-2 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php tests/Generador/Importador/Emisores/HashYTenantEmitterTest.php tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 2 '~/bin/carga-segura i141-emd-amplio -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores tests/Generador/Importador/ComandoImportTest.php tests/Generador/Importador/ComandoModuleTest.php tests/Generador/Importador/ModuleAddTest.php tests/Generador/Importador/CompiladorTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/ImportadorUniversalTest.php'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 2 '~/bin/carga-segura i141-emd-phpstan -- env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 2 'vendor/bin/pint --test generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 2 'T="$(mktemp -d)" && trap "rm -rf $T" EXIT && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 2 'for f in $(cd tests/Generador/fixtures/emisores/veterinaria && find . -type f); do cmp "tests/Generador/fixtures/emisores/veterinaria/$f" "tests/Generador/fixtures/modulos/veterinaria/$f" || exit 1; done && for g in $(cd tests/Generador/fixtures/emisores-ui/veterinaria && find . -type f -name "*.golden"); do cmp "tests/Generador/fixtures/emisores-ui/veterinaria/$g" "tests/Generador/fixtures/modulos/veterinaria/${g%.golden}" || exit 1; done'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 2 'U="$(mktemp -d)" && trap "rm -rf $U" EXIT && SCAFFOLD_MODULOS_DIR="$U" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/multitenant_sin_rls.json --reemplazar --json >/dev/null && for f in $(cd tests/Generador/fixtures/emisores/academia && find . -type f); do cmp "$U/academia/$f" "tests/Generador/fixtures/emisores/academia/$f" || exit 1; done'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 2 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 2 'test "$(git diff --numstat HEAD~1 HEAD -- tests/Generador/fixtures/modulos/veterinaria/manifest.json | cut -f1-2 | tr "\t" " ")" = "1 1"'`

## Tarea 3 — F08 (solo el modelo): la clave foránea y los dos extremos de un pivote deben ser del mismo tenant

Cubre F08, solo la parte del modelo: la clave foránea simple (`DESTINOS_DE_TENANT`) y los dos extremos de las relaciones
`belongsToMany` con al menos un extremo aislado (`PivoteDeTenant`, que valida los extremos; el relleno de la columna de tenant del pivote lo
agrega dev-da después). No toca `MigracionPortableEmitter.php`: la FK compuesta y la RLS de la migración son del plan
`scaffold-rls-falla-cerrado-fk-tenant`, que ya está en `develop` (Tarea 0), y la columna del pivote es de
`scaffold-rls-pivotes-tenant`. Todos los bloques «Antes»
de esta tarea son texto de `develop`: ninguno depende de lo que agregan las Tareas 1 y 2 ni de lo que cambió dev-da
(se aplican en el mismo orden, sobre sus commits).

**Rutas permitidas:** `generador/Importador/Emisor/AlcanceDeTenantEmitter.php`, `generador/Importador/Emisor/Datos/Esquema.php`, `generador/Importador/Emisor/ModeloEloquentEmitter.php`, `tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php`, `tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php`, `tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php`, `tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php`, `tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php`, `tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php`, `tests/Generador/fixtures/modulos/veterinaria/manifest.json`.

**Pasos**

1. Crear los tests de aceptación (se copian tal cual y no se ajustan después):

Crear `tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ApoyoEmisores.php';

use App\Modulos\Veterinaria\Models\AtencionClinica;
use App\Modulos\Veterinaria\Models\Paciente;
use App\Modulos\Veterinaria\Scopes\AlcanceDeTenant;
use Generador\Importador\Emisor\ModeloEloquentEmitter;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Foundation\Auth\User;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;

function destinoUsuario(string $tenant): User
{
    return (new class extends User
    {
        protected $guarded = [];
    })->forceFill(['id' => crc32($tenant), 'tenant_id' => $tenant]);
}

function destinoPaciente(string $rut): Paciente
{
    return Paciente::create(['tutor_rut' => $rut, 'tutor_telefono' => '+56 9 0000 0000', 'especie' => 'canino']);
}

/** @return array<string, mixed> */
function destinoAtencion(Paciente $paciente): array
{
    return ['paciente_id' => $paciente->getKey(), 'peso_kg' => 12.5, 'dosis_mg_por_kg' => 0.75, 'diagnostico' => 'diagnostico-sintetico'];
}

beforeEach(function () {
    config(['app.key' => 'base64:'.base64_encode(str_repeat('k', 32))]);
    app()->forgetInstance('encrypter');
    Crypt::clearResolvedInstance('encrypter');
    config([
        'database.connections.emisores_sqlite' => ['driver' => 'sqlite', 'database' => ':memory:', 'prefix' => '', 'foreign_key_constraints' => true],
        'database.default' => 'emisores_sqlite',
    ]);
    foreach (emisoresInstalar('veterinaria') as $migracion) {
        $migracion->up();
    }
});

afterEach(function () {
    Auth::forgetUser();
    DB::purge('emisores_sqlite');
});

it('una atención no puede apuntar al paciente de otro tenant, ni al crearla ni al moverla', function () {
    $this->actingAs(destinoUsuario('t-a'));
    $pacienteDeA = destinoPaciente('11.111.111-1');
    $this->actingAs(destinoUsuario('t-b'));
    $pacienteDeB = destinoPaciente('22.222.222-2');

    $cruzada = fn () => AtencionClinica::create(destinoAtencion($pacienteDeA));

    expect($cruzada)->toThrow(AuthorizationException::class, 'El destino de paciente_id no pertenece al tenant de la fila.');
    expect(DB::table('vet_atenciones')->count())->toBe(0);

    $propia = AtencionClinica::create(destinoAtencion($pacienteDeB));
    $mover = fn () => $propia->forceFill(['paciente_id' => $pacienteDeA->getKey()])->save();

    expect($mover)->toThrow(AuthorizationException::class, 'El destino de paciente_id no pertenece al tenant de la fila.');
    expect(DB::table('vet_atenciones')->value('paciente_id'))->toBe($pacienteDeB->getKey());
});

it('una atención con un paciente del mismo tenant se crea y se actualiza sin consultar el destino de nuevo', function () {
    $this->actingAs(destinoUsuario('t-a'));
    $paciente = destinoPaciente('33.333.333-3');
    $atencion = AtencionClinica::create(destinoAtencion($paciente));

    DB::enableQueryLog();
    $atencion->forceFill(['peso_kg' => 13.5])->save();
    $consultas = array_filter(DB::getQueryLog(), fn (array $q) => str_contains((string) $q['query'], 'vet_pacientes'));

    expect($consultas)->toBe([])
        ->and(DB::table('vet_atenciones')->count())->toBe(1)
        ->and((float) DB::table('vet_atenciones')->value('peso_kg'))->toBe(13.5);
});

it('un paciente inexistente se rechaza igual que uno ajeno', function () {
    $this->actingAs(destinoUsuario('t-a'));
    $paciente = destinoPaciente('44.444.444-4');
    $atencion = destinoAtencion($paciente);
    $atencion['paciente_id'] = '00000000-0000-4000-8000-000000000000';

    expect(fn () => AtencionClinica::create($atencion))->toThrow(AuthorizationException::class, 'El destino de paciente_id no pertenece al tenant de la fila.');
    expect(DB::table('vet_atenciones')->count())->toBe(0);
});

it('un paciente borrado con soft delete del mismo tenant sigue siendo destino válido para este control', function () {
    $this->actingAs(destinoUsuario('t-a'));
    $paciente = destinoPaciente('55.555.555-5');
    $paciente->delete();

    $atencion = AtencionClinica::create(destinoAtencion($paciente));

    expect($atencion->exists)->toBeTrue()
        ->and(DB::table('vet_atenciones')->count())->toBe(1);
});

it('con la vía explícita comoTenant el destino también debe ser del tenant del contexto', function () {
    Auth::forgetUser();
    $deA = AlcanceDeTenant::comoTenant('t-a', fn () => destinoPaciente('66.666.666-6'));

    $propia = AlcanceDeTenant::comoTenant('t-a', fn () => AtencionClinica::create(destinoAtencion($deA)));
    $ajena = fn () => AlcanceDeTenant::comoTenant('t-b', fn () => AtencionClinica::create(destinoAtencion($deA)));

    expect($propia->exists)->toBeTrue();
    expect($ajena)->toThrow(AuthorizationException::class, 'El destino de paciente_id no pertenece al tenant de la fila.');
    expect(DB::table('vet_atenciones')->count())->toBe(1);
});

it('solo la entidad con clave foránea hacia otra aislada declara destinos y los valida en creating y updating', function () {
    $modelos = emisoresMapa((new ModeloEloquentEmitter)->emitir(emisoresIr('veterinaria')));
    $atencion = $modelos['app/Modulos/Veterinaria/Models/AtencionClinica.php'];
    $paciente = $modelos['app/Modulos/Veterinaria/Models/Paciente.php'];

    expect($atencion)->toContain("    public const DESTINOS_DE_TENANT = [\n        'paciente_id' => Paciente::class,\n    ];")
        ->and($atencion)->toContain("            AlcanceDeTenant::alCrear(\$modelo);\n            AlcanceDeTenant::exigirDestinosDelTenant(\$modelo, self::DESTINOS_DE_TENANT);\n")
        ->and($atencion)->toContain("            AlcanceDeTenant::alActualizar(\$modelo);\n            AlcanceDeTenant::exigirDestinosDelTenant(\$modelo, self::DESTINOS_DE_TENANT);\n")
        ->and($paciente)->not->toContain('DESTINOS_DE_TENANT')
        ->and($paciente)->toContain("            AlcanceDeTenant::alCrear(\$modelo);\n        });\n");
});

it('una entidad aislada con clave foránea hacia una no aislada no declara destinos', function () {
    $ir = emisoresIrModificado('veterinaria', function (array $ir): array {
        $ir['entities'][0]['rls_isolated'] = false;

        return $ir;
    });
    $atencion = emisoresMapa((new ModeloEloquentEmitter)->emitir($ir))['app/Modulos/Veterinaria/Models/AtencionClinica.php'];

    expect($atencion)->not->toContain('DESTINOS_DE_TENANT')
        ->and($atencion)->not->toContain('exigirDestinosDelTenant');
});
```

Crear `tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ApoyoEmisores.php';

use App\Modulos\Mixto\Models\Articulo as ArticuloMixto;
use App\Modulos\Mixto\Models\Etiqueta as EtiquetaMixta;
use App\Modulos\Pivotes\Models\Articulo;
use App\Modulos\Pivotes\Models\Etiqueta;
use App\Modulos\Pivotes\Scopes\AlcanceDeTenant;
use Generador\Importador\Emisor\EmisoresDeDatos;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Foundation\Auth\User;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\DB;

/** @return array<string, mixed> */
function pivoteEntidad(string $nombre, string $tabla, string $claveForanea, string $destino, string $pivote, bool $aislada): array
{
    $campos = [emisoresCampo('id', 'uuid', ['primary' => true])];
    if ($aislada) {
        $campos[] = emisoresCampo('tenant_id', 'uuid');
    }
    $campos[] = emisoresCampo('nombre', 'string', ['length' => 60]);
    $entidad = emisoresEntidad($nombre, $tabla, $campos, [['type' => 'belongsToMany', 'target' => $destino, 'foreign_key' => $claveForanea, 'pivot_table' => $pivote]]);
    $entidad['rls_isolated'] = $aislada;

    return $entidad;
}

/** @return array<string, mixed> */
function pivoteIr(bool $articuloAislado = true, bool $etiquetaAislada = true, string $slug = 'pivotes', string $sufijo = ''): array
{
    $pivote = 'articulo_etiqueta'.$sufijo;
    $ir = emisoresIrBase([
        pivoteEntidad('Articulo', 'articulos'.$sufijo, 'articulo_id', 'Etiqueta', $pivote, $articuloAislado),
        pivoteEntidad('Etiqueta', 'etiquetas'.$sufijo, 'etiqueta_id', 'Articulo', $pivote, $etiquetaAislada),
    ]);
    $ir['module']['slug'] = $slug;
    $ir['module']['multi_tenant_key'] = 'tenant_id';

    return $ir;
}

/**
 * Emite el módulo de ese IR una vez por proceso (uno por slug: los espacios de nombres no chocan) y devuelve
 * sus migraciones.
 *
 * @param  array<string, mixed>  $ir
 * @return list<object>
 */
function pivoteInstalar(array $ir): array
{
    static $dirs = [];
    $slug = (string) $ir['module']['slug'];
    if (! isset($dirs[$slug])) {
        $dir = sys_get_temp_dir().'/emisores-pivotes-'.bin2hex(random_bytes(6));
        foreach (EmisoresDeDatos::predeterminados()->emitir(emisoresIrDe($ir)) as $archivo) {
            $destino = "{$dir}/{$archivo->ruta}";
            is_dir(dirname($destino)) || mkdir(dirname($destino), 0755, true);
            file_put_contents($destino, $archivo->contenido);
        }
        foreach (['Concerns', 'Scopes', 'Http/Middleware', 'Models'] as $carpeta) {
            foreach (glob("{$dir}/app/Modulos/*/{$carpeta}/*.php") ?: [] as $php) {
                require_once $php;
            }
        }
        $dirs[$slug] = $dir;
    }
    $migraciones = glob("{$dirs[$slug]}/database/migrations/*.php") ?: [];
    sort($migraciones);

    return array_map(fn (string $m) => require $m, $migraciones);
}

function pivoteUsuario(string $tenant): User
{
    return (new class extends User
    {
        protected $guarded = [];
    })->forceFill(['id' => crc32($tenant), 'tenant_id' => $tenant]);
}

beforeEach(function () {
    config([
        'database.connections.emisores_sqlite' => ['driver' => 'sqlite', 'database' => ':memory:', 'prefix' => '', 'foreign_key_constraints' => true],
        'database.default' => 'emisores_sqlite',
    ]);
    foreach (pivoteInstalar(pivoteIr()) as $migracion) {
        $migracion->up();
    }
    $this->actingAs(pivoteUsuario('t-a'));
    $this->articuloDeA = Articulo::create(['nombre' => 'articulo-a']);
    $this->etiquetaDeA = Etiqueta::create(['nombre' => 'etiqueta-a']);
    $this->actingAs(pivoteUsuario('t-b'));
    $this->articuloDeB = Articulo::create(['nombre' => 'articulo-b']);
    $this->etiquetaDeB = Etiqueta::create(['nombre' => 'etiqueta-b']);
});

afterEach(function () {
    Auth::forgetUser();
    DB::purge('emisores_sqlite');
});

it('un attach hacia una etiqueta de otro tenant se rechaza y no deja fila en el pivote', function () {
    $cruzado = fn () => $this->articuloDeB->etiquetas()->attach($this->etiquetaDeA->getKey());

    expect($cruzado)->toThrow(AuthorizationException::class, 'Los dos extremos del vínculo deben ser del tenant actual.');
    expect(DB::table('articulo_etiqueta')->count())->toBe(0);
});

it('un attach desde un artículo de otro tenant también se rechaza', function () {
    $cruzado = fn () => $this->articuloDeA->etiquetas()->attach($this->etiquetaDeB->getKey());

    expect($cruzado)->toThrow(AuthorizationException::class, 'Los dos extremos del vínculo deben ser del tenant actual.');
    expect(DB::table('articulo_etiqueta')->count())->toBe(0);
});

it('un sync que mezcla una etiqueta propia con una ajena se rechaza', function () {
    $mezcla = fn () => $this->articuloDeB->etiquetas()->sync([$this->etiquetaDeB->getKey(), $this->etiquetaDeA->getKey()]);

    expect($mezcla)->toThrow(AuthorizationException::class, 'Los dos extremos del vínculo deben ser del tenant actual.');
    expect(DB::table('articulo_etiqueta')->where('etiqueta_id', $this->etiquetaDeA->getKey())->count())->toBe(0);
});

it('una etiqueta inexistente se rechaza igual que una ajena', function () {
    $fantasma = fn () => $this->articuloDeB->etiquetas()->attach('00000000-0000-4000-8000-000000000000');

    expect($fantasma)->toThrow(AuthorizationException::class, 'Los dos extremos del vínculo deben ser del tenant actual.');
    expect(DB::table('articulo_etiqueta')->count())->toBe(0);
});

it('attach, sync y detach dentro del mismo tenant funcionan', function () {
    $otra = Etiqueta::create(['nombre' => 'otra-b']);

    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());
    $this->articuloDeB->etiquetas()->sync([$this->etiquetaDeB->getKey(), $otra->getKey()]);

    expect(DB::table('articulo_etiqueta')->count())->toBe(2);

    $this->articuloDeB->etiquetas()->detach($otra->getKey());

    expect(DB::table('articulo_etiqueta')->count())->toBe(1)
        ->and($this->articuloDeB->etiquetas()->count())->toBe(1);
});

it('sin tenant no se puede enlazar nada', function () {
    Auth::forgetUser();

    $sinTenant = fn () => $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());

    expect($sinTenant)->toThrow(AuthorizationException::class, 'No hay tenant para el vínculo.');
    expect(DB::table('articulo_etiqueta')->count())->toBe(0);
});

it('con la vía explícita comoTenant los dos extremos deben ser del tenant del contexto', function () {
    Auth::forgetUser();

    AlcanceDeTenant::comoTenant('t-b', fn () => $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey()));
    $ajeno = fn () => AlcanceDeTenant::comoTenant('t-b', fn () => $this->articuloDeB->etiquetas()->attach($this->etiquetaDeA->getKey()));

    expect($ajeno)->toThrow(AuthorizationException::class, 'Los dos extremos del vínculo deben ser del tenant actual.');
    expect(DB::table('articulo_etiqueta')->count())->toBe(1);
});

it('un vínculo existente no se puede reapuntar a una etiqueta de otro tenant', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());

    $reapuntar = fn () => $this->articuloDeB->etiquetas()->updateExistingPivot($this->etiquetaDeB->getKey(), ['etiqueta_id' => $this->etiquetaDeA->getKey()]);

    expect($reapuntar)->toThrow(AuthorizationException::class, 'Los dos extremos del vínculo deben ser del tenant actual.');
    expect(DB::table('articulo_etiqueta')->value('etiqueta_id'))->toBe($this->etiquetaDeB->getKey());
});

it('con un catálogo compartido en un extremo solo se comprueba el extremo aislado', function () {
    foreach (pivoteInstalar(pivoteIr(true, false, 'mixto', '_m')) as $migracion) {
        $migracion->up();
    }
    $this->actingAs(pivoteUsuario('t-a'));
    $articuloDeA = ArticuloMixto::create(['nombre' => 'articulo-a']);
    $this->actingAs(pivoteUsuario('t-b'));
    $articuloDeB = ArticuloMixto::create(['nombre' => 'articulo-b']);
    $compartida = EtiquetaMixta::create(['nombre' => 'compartida']);

    $articuloDeB->etiquetasM()->attach($compartida->getKey());
    $ajeno = fn () => $articuloDeA->etiquetasM()->attach($compartida->getKey());

    expect($ajeno)->toThrow(AuthorizationException::class, 'Los dos extremos del vínculo deben ser del tenant actual.');
    expect(DB::table('articulo_etiqueta_m')->count())->toBe(1);
});

it('la relación con un extremo aislado usa el pivote de tenant y se emite el archivo', function () {
    $mapa = emisoresMapa(EmisoresDeDatos::predeterminados()->emitir(emisoresIrDe(pivoteIr())));
    $articulo = $mapa['app/Modulos/Pivotes/Models/Articulo.php'];
    $pivote = $mapa['app/Modulos/Pivotes/Scopes/PivoteDeTenant.php'];

    expect($articulo)->toContain('use App\Modulos\Pivotes\Scopes\PivoteDeTenant;')
        ->and($articulo)->toContain("belongsToMany(Etiqueta::class, 'articulo_etiqueta', 'articulo_id', 'etiqueta_id')->using(PivoteDeTenant::class)")
        ->and($articulo)->toContain("@return BelongsToMany<Etiqueta, \$this, PivoteDeTenant, 'pivot'>")
        ->and($pivote)->toContain('final class PivoteDeTenant extends Pivot')
        ->and($pivote)->toContain('AlcanceDeTenant::CLAVE');
});

it('con un solo extremo aislado también se usa el pivote de tenant y se emite su archivo', function () {
    foreach ([pivoteIr(true, false), pivoteIr(false, true)] as $ir) {
        $mapa = emisoresMapa(EmisoresDeDatos::predeterminados()->emitir(emisoresIrDe($ir)));

        expect($mapa)->toHaveKey('app/Modulos/Pivotes/Scopes/PivoteDeTenant.php')
            ->and($mapa['app/Modulos/Pivotes/Models/Articulo.php'])->toContain('->using(PivoteDeTenant::class)')
            ->and($mapa['app/Modulos/Pivotes/Models/Etiqueta.php'])->toContain('->using(PivoteDeTenant::class)');
    }
});

it('si ningún extremo está aislado no se usa el pivote de tenant ni se emite su archivo', function () {
    $mapa = emisoresMapa(EmisoresDeDatos::predeterminados()->emitir(emisoresIrDe(pivoteIr(false, false))));

    expect($mapa['app/Modulos/Pivotes/Models/Articulo.php'])->not->toContain('PivoteDeTenant')
        ->and($mapa)->not->toHaveKey('app/Modulos/Pivotes/Scopes/PivoteDeTenant.php');
});

it('los módulos del corpus sin pivotes con extremo aislado no emiten el pivote de tenant', function () {
    foreach (['veterinaria', 'multitenant_sin_rls'] as $nombre) {
        $rutas = array_keys(emisoresMapa(EmisoresDeDatos::predeterminados()->emitir(emisoresIr($nombre))));

        expect(array_filter($rutas, fn (string $r) => str_contains($r, 'PivoteDeTenant')))->toBe([]);
    }
});
```

2. Rojo (tests creados, emisores sin tocar):

```bash
bash "$S/verificar.sh" i141-fix-emisores-datos 3 --rojo '~/bin/carga-segura i141-emd-rojo-3 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'
```
   → sale distinto de 0: fallan 14 de los 20 casos. En `DestinoDelMismoTenantTest`, 4 de 7 (`una atención no puede apuntar al paciente de otro tenant...`, `un paciente inexistente...`, `con la vía explícita comoTenant...` y `solo la entidad con clave foránea...`); pasan el del soft delete, el del mismo tenant y el de la entidad no aislada. En `PivoteDelMismoTenantTest`, 10 de 13 (los attach y el sync cruzados, la etiqueta inexistente, el intento sin tenant, la vía `comoTenant`, el reapuntado, el del catálogo compartido y los dos de emisión de `PivoteDeTenant`); pasan `attach, sync y detach dentro del mismo tenant`, `si ningún extremo está aislado...` y `los módulos del corpus sin pivotes...`, que describen lo que no debe cambiar. Medido sobre `8b0321ca` sin ninguna columna de tenant en el pivote.

3. Editar los emisores. Cada bloque «Antes» es texto de `develop` y debe aparecer literal y una sola vez; si no, `bloqueo.md` con el archivo y el bloque, y PARA (no lo «adaptes»).

Edición 3.1 — `generador/Importador/Emisor/ModeloEloquentEmitter.php` (importación de `OrdenTopologico`)

Antes (debe aparecer literal y una sola vez):

```php
use Generador\Importador\Emisor\Datos\Esquema;
use Generador\Importador\Emisor\Datos\Relacion;
```

Después:

```php
use Generador\Importador\Emisor\Datos\Esquema;
use Generador\Importador\Emisor\Datos\OrdenTopologico;
use Generador\Importador\Emisor\Datos\Relacion;
```

Edición 3.2 — `generador/Importador/Emisor/ModeloEloquentEmitter.php` (`modelo()`: calcula los destinos con tenant)

Antes (debe aparecer literal y una sola vez):

```php
        $reglas = array_values(array_filter($esquema->reglas, fn ($r) => $r->entidad === $entidad->nombre));
```

Después:

```php
        $reglas = array_values(array_filter($esquema->reglas, fn ($r) => $r->entidad === $entidad->nombre));
        $destinos = $this->destinosDeTenant($esquema, $entidad);
```

Edición 3.3 — `generador/Importador/Emisor/ModeloEloquentEmitter.php` (`modelo()`: constante `DESTINOS_DE_TENANT`)

Antes (debe aparecer literal y una sola vez):

```php
            $bloques[] = "    /** Transiciones permitidas: origen => [destino => exige step-up MFA]. */\n".$this->constanteTransiciones($maquina->transiciones);
        }
```

Después:

```php
            $bloques[] = "    /** Transiciones permitidas: origen => [destino => exige step-up MFA]. */\n".$this->constanteTransiciones($maquina->transiciones);
        }
        if ($destinos !== []) {
            $bloques[] = "    /** Claves foráneas hacia entidades aisladas por tenant: el destino debe ser del mismo tenant que la fila. */\n"
                .$this->constante('DESTINOS_DE_TENANT', array_map(fn (string $columna, string $destino) => self::q($columna)." => {$destino}::class", array_keys($destinos), $destinos));
        }
```

Edición 3.4 — `generador/Importador/Emisor/ModeloEloquentEmitter.php` (`modelo()`: llamada a `booted()`)

Antes (debe aparecer literal y una sola vez):

```php
        $booted = $this->booted($aislada, $enums !== [], $maquina !== null);
```

Después:

```php
        $booted = $this->booted($aislada, $enums !== [], $maquina !== null, $destinos !== []);
```

Edición 3.5 — `generador/Importador/Emisor/ModeloEloquentEmitter.php` (`booted()` y método nuevo `destinosDeTenant()`)

Antes (debe aparecer literal y una sola vez):

```php
    private function booted(bool $aislada, bool $conValores, bool $conMaquina): ?string
    {
        if (! $aislada && ! $conValores && ! $conMaquina) {
            return null;
        }

        $cuerpo = '';
        if ($aislada) {
            $cuerpo .= "        static::addGlobalScope(new AlcanceDeTenant);\n"
                ."        static::creating(function (self \$modelo): void {\n            AlcanceDeTenant::alCrear(\$modelo);\n        });\n"
                ."        static::updating(function (self \$modelo): void {\n            AlcanceDeTenant::alActualizar(\$modelo);\n        });\n";
        }
```

Después:

```php
    /**
     * Columna foránea => entidad destino, solo cuando la entidad y el destino están aislados por tenant. Son las
     * mismas claves foráneas que emite la migración (OrdenTopologico::restricciones), sin la clave de tenant.
     *
     * @return array<string, string>
     */
    private function destinosDeTenant(Esquema $esquema, Entidad $entidad): array
    {
        if (! $esquema->esAislada($entidad)) {
            return [];
        }

        $destinos = [];
        foreach (OrdenTopologico::restricciones($esquema)[$entidad->nombre] ?? [] as $columna => $restriccion) {
            if ((string) $columna !== $esquema->claveTenant && $esquema->esAislada($restriccion['destino'])) {
                $destinos[(string) $columna] = $restriccion['destino']->nombre;
            }
        }

        return $destinos;
    }

    private function booted(bool $aislada, bool $conValores, bool $conMaquina, bool $conDestinos): ?string
    {
        if (! $aislada && ! $conValores && ! $conMaquina) {
            return null;
        }

        $cuerpo = '';
        if ($aislada) {
            $destinos = $conDestinos ? "            AlcanceDeTenant::exigirDestinosDelTenant(\$modelo, self::DESTINOS_DE_TENANT);\n" : '';
            $cuerpo .= "        static::addGlobalScope(new AlcanceDeTenant);\n"
                ."        static::creating(function (self \$modelo): void {\n            AlcanceDeTenant::alCrear(\$modelo);\n{$destinos}        });\n"
                ."        static::updating(function (self \$modelo): void {\n            AlcanceDeTenant::alActualizar(\$modelo);\n{$destinos}        });\n";
        }
```

Edición 3.6 — `generador/Importador/Emisor/AlcanceDeTenantEmitter.php` (`exigirDestinosDelTenant()` del scope emitido)

Antes (debe aparecer literal y una sola vez):

```php
    public static function alActualizar(Model $modelo): void
    {
        if ($modelo->isDirty(self::CLAVE)) {
            throw new AuthorizationException('No se puede mover una fila a otro tenant.');
        }
    }
```

Después:

```php
    public static function alActualizar(Model $modelo): void
    {
        if ($modelo->isDirty(self::CLAVE)) {
            throw new AuthorizationException('No se puede mover una fila a otro tenant.');
        }
    }

    /**
     * Cada clave foránea hacia otra entidad aislada debe apuntar a una fila del mismo tenant que esta. La FK de
     * la base no lo comprueba (solo mira el id): sin esto, un usuario del tenant B podría referenciar por id una
     * fila del tenant A. Se evalúa al crear y, al actualizar, solo si la columna cambió. Un valor nulo no
     * apunta a nada. Una fila borrada con soft delete del mismo tenant sigue siendo un destino válido.
     *
     * @param  array<string, class-string<Model>>  $destinos  columna => modelo destino
     */
    public static function exigirDestinosDelTenant(Model $modelo, array $destinos): void
    {
        $tenant = $modelo->getAttribute(self::CLAVE);
        if (! is_scalar($tenant) || (string) $tenant === '') {
            throw new AuthorizationException('La fila no tiene tenant.');
        }

        foreach ($destinos as $columna => $clase) {
            if ($modelo->exists && ! $modelo->isDirty($columna)) {
                continue;
            }

            $valor = $modelo->getAttribute($columna);
            if ($valor === null || $valor === '') {
                continue;
            }

            $pertenece = is_scalar($valor)
                && $clase::withoutGlobalScopes()->whereKey($valor)->where(self::CLAVE, (string) $tenant)->exists();
            if (! $pertenece) {
                throw new AuthorizationException("El destino de {$columna} no pertenece al tenant de la fila.");
            }
        }
    }
```

Edición 3.7 — `generador/Importador/Emisor/Datos/Esquema.php` (`esPivoteDeTenant()` y `tienePivotesDeTenant()` en `Esquema`)

Antes (debe aparecer literal y una sola vez):

```php
    /** ¿La entidad lleva scope de tenant, política RLS y clave de tenant protegida? */
    public function esAislada(Entidad $entidad): bool
    {
        return $this->claveTenant !== null && $entidad->rlsIsolated;
    }
```

Después:

```php
    /** ¿La entidad lleva scope de tenant, política RLS y clave de tenant protegida? */
    public function esAislada(Entidad $entidad): bool
    {
        return $this->claveTenant !== null && $entidad->rlsIsolated;
    }

    /** ¿La relación belongsToMany tiene al menos un extremo aislado por tenant? Entonces el pivote necesita validar el tenant de los extremos aislados. */
    public function esPivoteDeTenant(Entidad $entidad, Relacion $relacion): bool
    {
        return $relacion->tipo === 'belongsToMany'
            && ($this->esAislada($entidad) || $this->esAislada($this->entidad($relacion->destino)));
    }

    public function tienePivotesDeTenant(): bool
    {
        foreach ($this->entidades as $entidad) {
            foreach ($entidad->relaciones as $relacion) {
                if ($this->esPivoteDeTenant($entidad, $relacion)) {
                    return true;
                }
            }
        }

        return false;
    }
```

Edición 3.8 — `generador/Importador/Emisor/ModeloEloquentEmitter.php` (`modelo()`: importa `PivoteDeTenant` cuando la relación es un pivote de tenant)

Antes (debe aparecer literal y una sola vez):

```php
        foreach ($entidad->relaciones as $relacion) {
            $usos[] = 'Illuminate\Database\Eloquent\Relations\\'.ucfirst($relacion->tipo);
        }
```

Después:

```php
        foreach ($entidad->relaciones as $relacion) {
            $usos[] = 'Illuminate\Database\Eloquent\Relations\\'.ucfirst($relacion->tipo);
            if ($esquema->esPivoteDeTenant($entidad, $relacion)) {
                $usos[] = $esquema->espacio().'\Scopes\PivoteDeTenant';
            }
        }
```

Edición 3.9 — `generador/Importador/Emisor/ModeloEloquentEmitter.php` (`relaciones()`: el belongsToMany con un extremo aislado usa `PivoteDeTenant`)

Antes (debe aparecer literal y una sola vez):

```php
                default => "belongsToMany({$destino->nombre}::class, ".self::q((string) $relacion->pivote).', '
                    .self::q($relacion->claveForanea).', '.self::q(Nombres::snake($destino->nombre).'_id').')',
```

Después:

```php
                default => "belongsToMany({$destino->nombre}::class, ".self::q((string) $relacion->pivote).', '
                    .self::q($relacion->claveForanea).', '.self::q(Nombres::snake($destino->nombre).'_id').')'
                    .($esquema->esPivoteDeTenant($entidad, $relacion) ? '->using(PivoteDeTenant::class)' : ''),
```

Edición 3.10 — `generador/Importador/Emisor/AlcanceDeTenantEmitter.php` (plantilla `PIVOTE` del pivote de tenant)

Antes (debe aparecer literal y una sola vez):

```php
PHP;

    /** @return list<ArchivoEmitido> */
    public function emitir(ModuloIr $ir): array
```

Después:

```php
PHP;

    private const PIVOTE = <<<'PHP'
<?php

declare(strict_types=1);

namespace __ESPACIO__\Scopes;

use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Eloquent\Relations\Pivot;

/**
 * Pivote de las relaciones belongsToMany con al menos un extremo aislado por tenant. La clave foránea de cada extremo
 * solo mira el id, así que sin esto un attach o un sync podría enlazar una fila del tenant A con una del tenant B.
 * Al crear el vínculo (attach, sync, toggle, save) y al cambiar uno de sus dos extremos, cada extremo aislado debe ser
 * del tenant actual; si no hay tenant, falla cerrada. Un extremo sin scope de tenant (un catálogo compartido) no se
 * comprueba. Solo cubre lo que pasa por Eloquent: un insert directo con el query builder no dispara el hook.
 *
 * Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
 */
final class PivoteDeTenant extends Pivot
{
    protected static function booted(): void
    {
        static::creating(function (self $pivote): void {
            $pivote->exigirExtremosDelTenant();
        });
        static::updating(function (self $pivote): void {
            if ($pivote->isDirty([$pivote->getForeignKey(), $pivote->getRelatedKey()])) {
                $pivote->exigirExtremosDelTenant();
            }
        });
    }

    /** Eloquent fija pivotParent y pivotRelated al crear el pivote desde la relación; sin ellos no hay a qué comparar y falla antes de escribir. */
    private function exigirExtremosDelTenant(): void
    {
        $tenant = AlcanceDeTenant::tenantActual();
        if ($tenant === null) {
            throw new AuthorizationException('No hay tenant para el vínculo.');
        }

        $extremos = [
            [$this->pivotParent, $this->getAttribute($this->getForeignKey())],
            [$this->pivotRelated, $this->getAttribute($this->getRelatedKey())],
        ];
        foreach ($extremos as [$modelo, $clave]) {
            if (! $modelo->hasGlobalScope(AlcanceDeTenant::class)) {
                continue;
            }
            $pertenece = is_scalar($clave)
                && $modelo->newQueryWithoutScopes()->whereKey($clave)->where(AlcanceDeTenant::CLAVE, $tenant)->exists();
            if (! $pertenece) {
                throw new AuthorizationException('Los dos extremos del vínculo deben ser del tenant actual.');
            }
        }
    }
}
PHP;

    /** @return list<ArchivoEmitido> */
    public function emitir(ModuloIr $ir): array
```

Edición 3.11 — `generador/Importador/Emisor/ModeloEloquentEmitter.php` (`relaciones()`: el `@return` de la relación nombra el pivote propio para PHPStan)

Antes (debe aparecer literal y una sola vez):

```php
            $bloques[] = "    /** @return {$tipo}<{$destino->nombre}, \$this> */\n"
```

Después:

```php
            $genericos = $esquema->esPivoteDeTenant($entidad, $relacion) ? ", PivoteDeTenant, 'pivot'" : '';
            $bloques[] = "    /** @return {$tipo}<{$destino->nombre}, \$this{$genericos}> */\n"
```

Edición 3.12 — `generador/Importador/Emisor/AlcanceDeTenantEmitter.php` (`emitir()`: emite `Scopes/PivoteDeTenant.php` solo si hay un pivote de tenant)

Antes (debe aparecer literal y una sola vez):

```php
        return [
            new ArchivoEmitido("{$raiz}/Http/Middleware/FijarTenantEnPostgres.php", strtr(self::MIDDLEWARE, $sustituciones)."\n"),
            new ArchivoEmitido("{$raiz}/Scopes/AlcanceDeTenant.php", strtr(self::SCOPE, $sustituciones)."\n"),
        ];
```

Después:

```php
        $archivos = [
            new ArchivoEmitido("{$raiz}/Http/Middleware/FijarTenantEnPostgres.php", strtr(self::MIDDLEWARE, $sustituciones)."\n"),
            new ArchivoEmitido("{$raiz}/Scopes/AlcanceDeTenant.php", strtr(self::SCOPE, $sustituciones)."\n"),
        ];
        if ($esquema->tienePivotesDeTenant()) {
            $archivos[] = new ArchivoEmitido("{$raiz}/Scopes/PivoteDeTenant.php", strtr(self::PIVOTE, $sustituciones)."\n");
        }

        return $archivos;
```

4. `vendor/bin/pint --dirty --format agent` ANTES de regenerar (los fixtures son salida del emisor y `module verify` los compara por bytes: nunca se formatean ni se editan a mano).

5. Regenerar los fixtures con el comando real, en una sola línea (no usa Python ni red; escribe solo en directorios temporales y copia sobre los fixtures; termina con `diff -r` = 0 y borra los temporales):

```bash
T="$(mktemp -d)" && U="$(mktemp -d)" && trap 'rm -rf "$T" "$U"' EXIT && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && SCAFFOLD_MODULOS_DIR="$U" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/multitenant_sin_rls.json --reemplazar --json >/dev/null && F=tests/Generador/fixtures && cp -r "$T/veterinaria/." "$F/modulos/veterinaria/" && (cd "$F/emisores/veterinaria" && find . -type f | while read -r f; do cp "$T/veterinaria/$f" "$f"; done) && (cd "$F/emisores/academia" && find . -type f | while read -r f; do cp "$U/academia/$f" "$f"; done) && (cd "$F/emisores-ui/veterinaria" && find . -type f -name "*.golden" | while read -r g; do cp "$T/veterinaria/${g%.golden}" "$g"; done) && diff -r "$T/veterinaria" "$F/modulos/veterinaria" && echo regenerado
```

6. Comprobar que el árbol cambió exactamente en los 10 archivos declarados y que el manifiesto cambió 2 línea(s) (los hashes de los archivos regenerados):

```bash
git add -- tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/Datos/Esquema.php generador/Importador/Emisor/ModeloEloquentEmitter.php tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "
test "$(git diff --numstat HEAD -- tests/Generador/fixtures/modulos/veterinaria/manifest.json | cut -f1-2 | tr "\t" " ")" = "2 2"
```
   Si algo no se cumple, `bloqueo.md` con la salida de `git status --short` y PARA.

7. Commit:

```bash
git -c core.fsmonitor=false commit -m "fix(importador): el modelo emitido valida que el destino de cada clave foránea y los dos extremos de cada pivote pertenezcan al mismo tenant" --only -- generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/Datos/Esquema.php generador/Importador/Emisor/ModeloEloquentEmitter.php tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/manifest.json
```

8. Verdes, cada uno con `3`, en este orden:

   - `bash "$S/verificar.sh" i141-fix-emisores-datos 3 '~/bin/carga-segura i141-emd-pest-3 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php tests/Generador/Importador/Emisores/HashYTenantEmitterTest.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 3 '~/bin/carga-segura i141-emd-amplio -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores tests/Generador/Importador/ComandoImportTest.php tests/Generador/Importador/ComandoModuleTest.php tests/Generador/Importador/ModuleAddTest.php tests/Generador/Importador/CompiladorTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/ImportadorUniversalTest.php'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 3 '~/bin/carga-segura i141-emd-phpstan -- env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 3 'vendor/bin/pint --test generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/Datos/Esquema.php generador/Importador/Emisor/ModeloEloquentEmitter.php tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 3 'T="$(mktemp -d)" && trap "rm -rf $T" EXIT && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 3 'for f in $(cd tests/Generador/fixtures/emisores/veterinaria && find . -type f); do cmp "tests/Generador/fixtures/emisores/veterinaria/$f" "tests/Generador/fixtures/modulos/veterinaria/$f" || exit 1; done && for g in $(cd tests/Generador/fixtures/emisores-ui/veterinaria && find . -type f -name "*.golden"); do cmp "tests/Generador/fixtures/emisores-ui/veterinaria/$g" "tests/Generador/fixtures/modulos/veterinaria/${g%.golden}" || exit 1; done'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 3 'U="$(mktemp -d)" && trap "rm -rf $U" EXIT && SCAFFOLD_MODULOS_DIR="$U" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/multitenant_sin_rls.json --reemplazar --json >/dev/null && for f in $(cd tests/Generador/fixtures/emisores/academia && find . -type f); do cmp "$U/academia/$f" "tests/Generador/fixtures/emisores/academia/$f" || exit 1; done'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 3 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/Datos/Esquema.php generador/Importador/Emisor/ModeloEloquentEmitter.php tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos 3 'test "$(git diff --numstat HEAD~1 HEAD -- tests/Generador/fixtures/modulos/veterinaria/manifest.json | cut -f1-2 | tr "\t" " ")" = "2 2"'`

## Verificación final (cada uno con `final`, en este orden, después de la Tarea 3)

Con exactamente tres commits nuevos sobre el punto de partida de la rama:

   - `bash "$S/verificar.sh" i141-fix-emisores-datos final '~/bin/carga-segura i141-emd-amplio -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores tests/Generador/Importador/ComandoImportTest.php tests/Generador/Importador/ComandoModuleTest.php tests/Generador/Importador/ModuleAddTest.php tests/Generador/Importador/CompiladorTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/ImportadorUniversalTest.php'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos final '~/bin/carga-segura i141-emd-phpstan -- env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos final 'T="$(mktemp -d)" && trap "rm -rf $T" EXIT && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos final 'for f in $(cd tests/Generador/fixtures/emisores/veterinaria && find . -type f); do cmp "tests/Generador/fixtures/emisores/veterinaria/$f" "tests/Generador/fixtures/modulos/veterinaria/$f" || exit 1; done && for g in $(cd tests/Generador/fixtures/emisores-ui/veterinaria && find . -type f -name "*.golden"); do cmp "tests/Generador/fixtures/emisores-ui/veterinaria/$g" "tests/Generador/fixtures/modulos/veterinaria/${g%.golden}" || exit 1; done'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos final 'U="$(mktemp -d)" && trap "rm -rf $U" EXIT && SCAFFOLD_MODULOS_DIR="$U" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/multitenant_sin_rls.json --reemplazar --json >/dev/null && for f in $(cd tests/Generador/fixtures/emisores/academia && find . -type f); do cmp "$U/academia/$f" "tests/Generador/fixtures/emisores/academia/$f" || exit 1; done'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos final 'B="$(git merge-base HEAD origin/develop)" && test "$(git diff --name-only "$B" HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/Datos/Esquema.php generador/Importador/Emisor/FilamentResourceEmitter.php generador/Importador/Emisor/ModeloEloquentEmitter.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php tests/Generador/Importador/Emisores/EdicionConCifradosTest.php tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource/Pages/EditAtencionClinica.php.golden tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource/Pages/EditPaciente.php.golden tests/Generador/fixtures/emisores/academia/app/Modulos/Academia/Models/Alumno.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/Paciente.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource/Pages/EditAtencionClinica.php tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource/Pages/EditPaciente.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/Paciente.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos final 'B="$(git merge-base HEAD origin/develop)" && ! git diff "$B" HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)"'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos final 'B="$(git merge-base HEAD origin/develop)" && test "$(git rev-list --count "$B"..HEAD)" = 3'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos final 'B="$(git merge-base HEAD origin/develop)" && ~/bin/carga-segura i141-emd-redteam -- red-team-fuzzer --base "$B" .'`
   - `bash "$S/verificar.sh" i141-fix-emisores-datos final 'B="$(git merge-base HEAD origin/develop)" && ~/bin/carga-segura i141-emd-patrones -- universal-pattern-detector --with-semgrep --base "$B" .'`

Los dos escáneres aceptan `--base <ref>`: por defecto analizan solo el diff contra esa referencia, aquí el punto de
partida de la rama (`git merge-base HEAD origin/develop`, una variable del propio comando, sin hash ni `HEAD~N`
fijos). La línea «Alcance: diff contra … N archivos analizados» de la salida debe traer N mayor que 0 (el detector no
mira `tests/`). Salida 1 = hallazgo alto en una línea del diff: se corrige. Si el hallazgo no está en una línea que
añade `git diff "$B" HEAD`, se anota en `reporte.md` y no se corrige. Todo temporal de los comandos se borra con `trap`
en el mismo comando.

## Criterios de aceptación

- Tres commits nuevos sobre el HEAD de partida: Tarea 1 con 15 archivos, Tarea 2 con 5 y Tarea 3 con 10 (22 distintos
  en total, listados en la verificación final). No cambian `MigracionPortableEmitter.php`, `ReglasUi.php`,
  `TestModuloEmitter.php`, `schemas/**`, `data-py/**`, `presets/**`, `.github/**` ni los fixtures de migraciones.
- F06: el modelo emitido declara `$hidden` con todo campo cifrado y su `_hash` (veterinaria: `Paciente` oculta
  `tutor_rut`, `tutor_rut_hash`, `tutor_telefono` y `tutor_telefono_hash`; `AtencionClinica` oculta `diagnostico`; `Alumno`
  de academia oculta `email` y `email_hash`). `toArray()`, `toJson()` y las colecciones no los traen; `getAttribute()` y
  `makeVisible()` siguen devolviéndolos descifrados. La página de edición emitida rellena exactamente esos campos con
  `mutateFormDataBeforeFill()`; las páginas de listado y creación no cambian.
- N1: sin usuario (o con usuario sin tenant) `alCrear` lanza `AuthorizationException('No hay tenant para la fila nueva.')`
  aunque la fila traiga `tenant_id`, y no se escribe nada. `AlcanceDeTenant::comoTenant('<tenant>', fn)` es la única vía
  sin usuario: crea y ve solo ese tenant, rechaza un `tenant_id` explícito distinto, anida, restaura el contexto aunque
  falle y rechaza un tenant vacío.
- F08 (modelo): `AtencionClinica` declara `DESTINOS_DE_TENANT = ['paciente_id' => Paciente::class]` y rechaza con
  `AuthorizationException` crear o mover una atención hacia un paciente de otro tenant o inexistente; `Paciente` y las
  entidades sin FK hacia otra entidad aislada no declaran la constante.
- F08 (pivotes): en un módulo con una `belongsToMany` con al menos un extremo aislado, la relación emitida usa
  `->using(PivoteDeTenant::class)`; `attach`, `sync` y `updateExistingPivot` hacia o desde una fila de otro tenant, un id
  inexistente o sin tenant lanzan `AuthorizationException` y no dejan fila en el pivote; dentro del mismo tenant (o con
  `comoTenant`) funcionan y `detach` no cambia. Con un extremo compartido solo se comprueba el extremo aislado. Con
  ningún extremo aislado, o en veterinaria y academia, no se emite `Scopes/PivoteDeTenant.php`. La columna de tenant del
  pivote y su relleno son de `scaffold-rls-pivotes-tenant`, que sale en el mismo PR.
- F06 con credenciales: una credencial va en `$hidden` en el orden del IR junto con los datos personales y sus hashes, y
  la página de edición no la rellena.
- Los fixtures coinciden con lo que emite `scaffold import --desde-ir` (`diff -r` = 0) y `module verify veterinaria`
  sale 0 (lo cubre `ModuloVeterinariaVersionadoTest`).
- El archivo `verificacion.txt` tiene los rojos de las Tareas 1, 2 y 3 (marcados como rojo), los verdes de cada tarea
  con su número y los de cierre con `final`, todos con `exit=0` (los rojos, con la salida distinta de 0 que el script
  invierte).

## Final remoto (lo corre el arquitecto después del push a la rama del PR)

`gh pr checks <PR>` con su código de salida, `headRefOid` igual al HEAD local, y estos 9 jobs comprobados por nombre,
todos en bucket `pass` (un `cancelled` o `skipping` no cuenta como verde): "Pint + Pest", "Tests, tipos y seguridad
del motor de datos", "Secretos (gitleaks)", "Proyecto generado (mariadb, stan + test)", "Proyecto generado (postgres,
stan + test)", "Proyecto generado con los tres flags, de punta a punta", "Paridad Rust/Wasm, Python y PHP", "Política
de workflows", "Trivy (vulnerabilidades)".

## Fuera de alcance

- La FK compuesta `(tenant_id, id)`, el `UNIQUE` de destino, la RLS que falla cerrado y la columna del pivote en la
  migración: plan `scaffold-rls-falla-cerrado-fk-tenant` y su ampliación (`MigracionPortableEmitter.php`), que entran
  antes. Este plan no lo repite ni lo toca.
- Que `comoTenant()` fije también `app.tenant_id` en PostgreSQL. Con la RLS que falla cerrado de ese otro plan, un
  seeder o job sobre PostgreSQL necesitará además fijar el contexto de la sesión (hoy lo hace solo el middleware de
  petición). Es seguimiento de ese plan, no de este.
- `alActualizar` sin tenant: una instancia ya cargada puede actualizarse aunque no haya usuario. No es la rama de
  creación que reporta F04 y el cambio afectaría a otros flujos; queda anotado.
- La defensa en la base de los pivotes (columna de tenant NOT NULL en la tabla pivote, FK compuesta y RLS con
  `WITH CHECK`) y el relleno de esa columna en `PivoteDeTenant`: plan `scaffold-rls-pivotes-tenant` de dev-da (ver
  «Entrega»). Aquí solo va el control en el modelo; un insert directo con el query builder no lo dispara.
- Otras vías por las que un modelo se serializa con PII (el emisor de FastAPI, TypeSpec y los esquemas Polars, que
  tienen sus propios planes) y las columnas de tabla de Filament, que muestran el dato descifrado a quien ya puede
  ver el recurso (decisión de producto, no de este plan).
- Ampliar `TestModuloEmitter` para que los tests emitidos ejerciten `comoTenant`, el `$hidden` o la validación de FK:
  es otro archivo y otro carril; el comportamiento queda cubierto por los tests de este plan sobre el módulo emitido.
- Reinstalar los módulos ya instalados en proyectos generados: este plan cambia lo que se emite, no lo ya emitido.
- Las credenciales como clase propia (cast `encrypted`/`hashed`, exclusión del formulario): plan `i141-fix-credenciales-r2`,
  ya fusionado. Este plan solo ajusta el orden del `$hidden` de su test (Edición 1.6).
- Un test en PostgreSQL real de `attach` contra la política con `WITH CHECK` del pivote: es del carril de dev-da.
- Los avisos `file_get_contents` de las suites en un worktree sin archivo de entorno.
- Push, final remoto y merge: los hace el arquitecto.

PLAN_LISTO
