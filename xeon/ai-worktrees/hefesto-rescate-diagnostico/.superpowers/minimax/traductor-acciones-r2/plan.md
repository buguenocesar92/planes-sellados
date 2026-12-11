> **R2 (2 de diciembre de 2026).** El r1 construyó todo (commits 7b7793b5…1c06c277), pero tres comandos del plan no podían salir 0 por defectos del plan, no del código: (1) PHPStan incluía `tests/Generador/Traductor/Acciones`, que `phpstan.neon` no analiza (228 errores de símbolos sin resolver), y sin `tests/` salía 1 solo por el aviso de un patrón ignorado de `presets/inertia-react` que no casa en un análisis parcial; (2) el chequeo del origen del POS esperaba un árbol limpio y ese repo tiene tres cambios ajenos (` M .gitignore`, `?? middleware.js`, `?? tests/middleware.test.mjs`); (3) la skill no es un repo git. **Correcciones del arquitecto:** PHPStan corre con `-c .superpowers/minimax/traductor-acciones-r2/phpstan-carril.neon` (la config del repo más `reportUnmatchedIgnoredErrors: false`; archivo del arquitecto, no se edita) sobre las rutas de código, sin `tests/` (los tests los cubre Pest); el chequeo del POS tolera solo esos tres cambios ajenos; el de la skill usa `find -newer`. El código ya está commiteado: el r2 NO cambia código, rehace la evidencia de las seis tareas desde cero, en serie y en primer plano, y para. Para cada rojo, el código de producción de la tarea vuelve a su estado anterior solo mientras corre el comando y se restaura enseguida; el árbol queda igual a HEAD. `base-carril.txt` ya existe en `.superpowers/minimax/traductor-acciones/` y no se reescribe. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA. La base del sello se ajusta a `abbfa555` (plan del r1, previo al código) justo después de sellar. Se sella con `ARQ_CRITICA_PLAN=0`: mismo plan técnico, solo cambian tres comandos de verificación.

# Plan: una Action por operación sobre las tablas, puertos nulos de boleta y cobro, y tests de dorados (traductor E1, carril 4c)

Worktree `/home/cesar/ai-worktrees/hefesto-traductor-e1`, rama `feature/traductor-e1`. El constructor **no hace push**:
el arquitecto empuja la rama y abre o actualiza el PR hacia `develop` en `buguenocesar92/hefesto-scaffold` antes de la
sección «Evidencia de CI», que registra el arquitecto.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` · `SLUG=traductor-acciones-r2` · `D=.superpowers/minimax/traductor-acciones-r2`
`POS=/home/cesar/Dev/personal/mvp/hefesto-pos-source` (solo lectura).

**Requisito de entrada:** los carriles 4b (`traductor-estado`), 4c-0 (`traductor-precondiciones`) y 3c-1
(`traductor-programa`) están construidos y commiteados en esta rama. El carril 3c-2 (`traductor-lector-programa`)
**puede no estarlo**: este plan se construye igual con los programas escritos a mano de 3c-1
(`tests/Generador/fixtures/traductor/programa/pos/programas.json`). La Tarea 1 decide la variante y la anota.

Otra sesión puede estar commiteando en este mismo worktree: commits **solo** con `git commit --only -m "…" -- <rutas>`,
nunca `git add` de algo ajeno, nunca `reset`/`checkout` de archivos que este plan no nombra. Nunca `cd … &&`.

## Diagnóstico

- **Hoy todo se ejecuta en memoria.** `Programas\Runtime\Ejecutor::operacion` (`generador/Traductor/Programas/Runtime/Ejecutor.php:49`)
  recibe el estado completo como `stdClass`, lo clona y devuelve `{aceptada, estado, error, ids_consumidos}`; no toca
  la base. Los ids son **una lista** (`:30`, `:49`, `nuevoId()` en `:378`): en producción no se sabe cuántos hará falta.
  `Ejecutor::consulta` en `:88`.
- **Las tablas existen aparte.** `Estado\Runtime\Cargador::cargar` (`generador/Traductor/Estado/Runtime/Cargador.php:32`)
  valida y, en una transacción (`:45`), **vacía todas las tablas del esquema** (`:47`) y las llena;
  `Proyector::proyectar` (`Estado/Runtime/Proyector.php:28`) reconstruye el estado ordenando cada colección por su
  clave (`:32`); `Canon::de` (`Estado/Runtime/Canon.php:24`) compara sin depender de ese orden. Ninguna pieza une
  proyector → ejecutor → cargador: eso es este carril.
- **La comparación en memoria no sirve sobre tablas.** `Programas\Runtime\Medidor` compara con `Ejecutor::canon`
  (listas en su orden, `Programas/Runtime/Medidor.php:138`); las tablas no guardan el orden de las colecciones
  (pérdida declarada en `docs/traductor/estado.md`). A través de tablas se compara con `Canon::de`.
- **Emisores existentes y su patrón.** `ProgramasEmitter::emitir($slug, $operaciones, $consultas)`
  (`generador/Traductor/Emisor/ProgramasEmitter.php:49`) copia runtimes cambiando espacios de nombres con `strtr` y
  genera `Programas.php` con `var_export`; `analizar()` (`:85`) dice `compilado`/`sin_programa`/código de error y un
  programa con errores se emite `null`. `EstadoEmitter::emitir(FormaDeEstado)` (`Emisor/EstadoEmitter.php:28`).
  Ninguno está en `Compilador::EMISORES` (`generador/Importador/Compilador.php:33`): integrarlos es del carril 6.
  Rutas emitidas: `ArchivoEmitido` solo admite `[A-Za-z0-9_./-]` (`generador/Importador/Emisor/ArchivoEmitido.php:14`).
  `Nombres::studly` valida `^[a-z][a-z0-9_]*$` (`generador/Importador/Emisor/Nombres.php:11`): `a_b` y `a__b` dan la misma clase `AB`.
- **Módulo generado hoy** (`scaffold import`): migraciones, modelos, scope de tenant, recursos Filament, policies y
  tests (`TestModuloEmitter.php:17`, `tests/Feature/Modulos/<Studly>/…`, corren en el proyecto generado, aquí solo se
  comparan contra golden y se pasan por `php -l`: `tests/Generador/Importador/Emisores/TestModuloEmitterTest.php:22`).
  **No hay Actions ni Data classes**: `spatie/laravel-data` no está en `composer.json` del scaffold (solo lo añade el
  preset `inertia-react`, `phpstan.neon` lo excluye). Versiones reales: PHP `^8.4` (8.4.28 instalado), Laravel
  13.42, Filament `^5.10.1`, Pest `^4.7`.
- **Step-up MFA y permisos en lo emitido.** El recurso Filament emitido comprueba el callback del gate `step-up-mfa`
  con `Gate::abilities()['step-up-mfa']` (`generador/Importador/Emisor/FilamentResourceEmitter.php:41`). El scaffold
  registra dos `Gate::before`: el de Shield llama `$user->hasRole(…)` y el de Spatie exige `Authorizable`
  (`vendor/bezhansalleh/filament-shield/src/FilamentShieldServiceProvider.php:56`,
  `vendor/spatie/laravel-permission/src/PermissionRegistrar.php:116`): un `GenericUser` rompe ambos.
  `sistema-ir-v1` trae `actor` (`schemas/traductor/sistema-ir-v1.schema.json:135`) y `requiere_step_up_mfa` (`:137`,
  `SistemaIr::requiereStepUpMfa`, `generador/Traductor/Contratos/SistemaIr.php:47`).
- **POS.** 19 operaciones y 7 consultas en el IR; todas con `actor: ninguno` y sin `requiere_step_up_mfa`;
  `module.multi_tenant_key` nulo; 14 entidades (13 colecciones u objetos más `Raiz` con `processed`), listas anidadas
  como columnas `json`. El origen (`$POS/lib/pos.ts:11`) valida el `requestId`, sale por idempotencia
  (`if(s.processed.includes(a.requestId))return s`) **antes** de cualquier otra validación y registra
  `action: a.type` en la auditoría: el programa necesita `entrada.type`. `patron.campo_operacion = "type"` y
  `patron.lista_idempotencia = "processed"` están en `informe-observar.json`.
- **Dorados.** 190 (`traducciones/pos/oraculo/salida/dorados.jsonl`, ignorado por git): 170 de operación (62
  aceptados, 108 rechazados, todos con `error_nombre: Error`) y 20 de consulta; reloj siempre `….000Z`; `actor`
  nulo; `tenders` (1) y `line_refund` (2) llegan con estado `{}`, que el cargador no admite (`Raiz.processed` es
  obligatorio): ahí se vacían las tablas en vez de cargar.
- **Lo que se puede versionar.** `traducciones/pos/observar/salida/` está ignorado. El cargador necesita el módulo
  **de observar** (tipos refinados) y su informe; hoy solo están versionados el IR y el módulo **del lector**
  (`tests/Generador/fixtures/traductor/programa/pos/`). Este carril versiona una copia de los tres archivos de
  observar. Sha256 de hoy (sin programas, antes de 3c-2): `sistema.ir.json` `a0076ec2…c309`, `modulo.ir.json`
  `1f00579a…436b`, `informe-observar.json` `e69c0ec6…7b43` (completos en `apoyo-pos.php`).
- **Verificado por el arquitecto antes de escribir este plan** (script de solo lectura en el scratchpad, sqlite en
  memoria con `Illuminate\Database\Capsule`, emitiendo con `EmisoresDeDatos`, `EstadoEmitter` y `ProgramasEmitter` de
  hoy y repitiendo a mano el flujo de la decisión 3: preparar tablas → `Proyector` → `Ejecutor` → `Cargador` →
  `Proyector` → `Canon`):
  - POS, IR y módulo de observar con los programas de 3c-1: **36 de 36** (`open` 11, `close` 7, `cash` 6,
    `settings` 2, `expected` 9, `tenders` 1). `FormaDeEstado` con el slug cambiado a `pos_acciones`: 14 entidades,
    `sinOriginal()` vacío.
  - Tienda (fixture `estado/tienda`) con los programas de `apoyo.php` de este plan: 6 programas compilan; 7 dorados
    coinciden, `d.cancel.feliz` no se puede cargar (`clave_no_declarada`, trae `extras` a propósito) y `label` queda
    sin programa. Son las cifras que fijan los tests.
  - `Lock::block(0)` lanza `LockTimeoutException` al primer intento (`throw` en `vendor/laravel/framework/src/Illuminate/Cache/Lock.php:124`);
    `ArrayStore` es `LockProvider`; Pest tiene `->todo()` (`vendor/pestphp/pest/src/PendingCalls/TestCall.php:432`).
  - **No verificado:** el `Motor`, la autorización, el candado y el test Pest emitido (no existen aún); nada sobre
    MariaDB ni PostgreSQL; las 144 + 10 unidades que dependen de 3c-2.

## Decisiones de diseño (cerradas)

1. **Qué se emite y dónde.** Emisor nuevo `Generador\Traductor\Emisor\AccionesEmitter` (no entra en
   `Compilador::EMISORES`), que **se suma** a lo que ya emiten `EmisoresDeDatos`, `EstadoEmitter` y `ProgramasEmitter`
   para el mismo módulo (no repite sus archivos). Para un módulo `<slug>` (`<S>` = studly):

   | Ruta | Origen |
   |---|---|
   | `app/Modulos/<S>/Acciones/Accion<Studly(id)>.php` | generado, uno por operación del IR |
   | `app/Modulos/<S>/Consultas/Consulta<Studly(id)>.php` | generado, uno por consulta del IR |
   | `app/Modulos/<S>/Traduccion/Acciones/{Accion,Consulta,Entorno,GeneradorDeIds,IdsDeLista,IdsUuid,Motor,NoTraducida,Reloj,RelojDelSistema,RelojFijo,ResultadoDeOperacion}.php` | copia de `generador/Traductor/Acciones/Runtime/` |
   | `app/Modulos/<S>/Traduccion/Acciones/Catalogo.php` | generado |
   | `app/Modulos/<S>/Puertos/…` (opción `puertos`) | copia de `generador/Traductor/Acciones/Puertos/` |
   | `tests/Feature/Modulos/<S>/Traduccion/VerificadorDeDorados.php` (opción `dorados`) | copia de `generador/Traductor/Acciones/Pruebas/` |
   | `tests/Feature/Modulos/<S>/Traduccion/DoradosTest.php` (opción `dorados`) | generado |
   | `tests/Feature/Modulos/<S>/Traduccion/dorados/{operacion,consulta}-<id>.jsonl` (opción `dorados`) | las líneas del oráculo, tal cual |

   Motivo de la ubicación: `Acciones/` es la del spec (§6.5); el runtime va con los demás en `Traduccion/`; el prefijo
   `Accion`/`Consulta` existe porque `return` y `void` son operaciones del POS y **no pueden ser nombres de clase**.
   Firma: `emitir(ModuloIr $modulo, array $operaciones, array $consultas, array $opciones = []): list<ArchivoEmitido>`,
   **ordenada por ruta** (`strcmp`), con `$operaciones`/`$consultas` como `SistemaIr::operaciones()`/`consultas()`.
   Opciones: `campo_operacion` (`string|null`), `puertos` (`list` de `documento_tributario`, `cobro_presencial`),
   `dorados` (`list<string>`, líneas `dorado-v1`; clave ausente = no se emite nada bajo `tests/`).
   `AccionesEmitter::analizar($operaciones, $consultas): array<string, string>`: `operaciones/<id>/accion` y
   `consultas/<id>/consulta` ⇒ `traducida` (su programa es `compilado` según `ProgramasEmitter::analizar`) o
   `no_traducida`, en el orden del IR (primero operaciones).
   Copia de runtimes con `strtr`, como `ProgramasEmitter`: `Generador\Traductor\Acciones\Runtime` →
   `App\Modulos\<S>\Traduccion\Acciones`; `…\Acciones\Puertos` → `App\Modulos\<S>\Puertos`; `…\Acciones\Pruebas` →
   `Tests\Feature\Modulos\<S>\Traduccion`; `…\Programas\Runtime` → `…\Traduccion\Programas`; `…\Estado\Runtime` →
   `…\Traduccion\Estado`; `…\Operaciones\Runtime` → `…\Traduccion\Operaciones`; `…\Expresiones\Runtime` →
   `…\Traduccion\Expresiones`. Si tras copiar queda `Generador\`, `ErrorDeEmision`.
2. **Una Action por operación (clase delgada) y un motor.** Cada Action es `final class Accion<X> implements Accion`
   con `public const string OPERACION = '<id>'`, constructor `(private readonly Motor $motor)` y
   `ejecutar(array|\stdClass $entrada, Entorno $entorno): ResultadoDeOperacion` que solo llama
   `$this->motor->operar(self::OPERACION, $entrada, $entorno)`. Cada consulta: `final class Consulta<X> implements Consulta`,
   `public const string CONSULTA`, `ejecutar(array $args, Entorno $entorno): mixed` →
   `$this->motor->consultar(self::CONSULTA, $args, $entorno)`.
   **Hueco** (nodo `no_traducida`): la clase no tiene constructor ni menciona `Motor`; su `ejecutar` es
   `throw new NoTraducida('operacion', self::OPERACION);` (o `'consulta'`, `self::CONSULTA`), con el docblock
   «Sin traducción demostrada: el IR no trae un programa válido para esta operación.» Nunca un cuerpo inventado.
   El motor repite la defensa (programa `null` ⇒ `NoTraducida`).
3. **Motor** (`Generador\Traductor\Acciones\Runtime\Motor`, genérico; todo lo del módulo entra por el constructor para
   que PHPStan lo analice en `generador/`):
   `__construct(ConnectionInterface $bd, LockProvider $candados, array $esquema, \Closure $operaciones, \Closure $consultas, array $catalogo, int $esperaDelCandado = self::ESPERA_DEL_CANDADO, bool $soloPruebas = false, ?\Closure $cronometro = null)`;
   constantes `ESPERA_DEL_CANDADO = 10`, `DURACION_DEL_CANDADO = 30`, `MARGEN_DEL_CANDADO = 5`, `MAX_BYTES_DE_ENTRADA = 262144`.
   En el constructor, antes de nada más:
   - `$candados instanceof \Illuminate\Cache\NullStore` ⇒ `\InvalidArgumentException('Un almacén nulo no bloquea: el motor necesita candados reales.')`
     (siempre, también con `$soloPruebas`: `NoLock` siempre adquiere y no serializaría nada).
   - `$candados instanceof \Illuminate\Cache\ArrayStore && ! $soloPruebas` ⇒
     `\InvalidArgumentException('Un candado en memoria no serializa entre procesos: solo para pruebas.')`. El
     `ArrayStore` vive en un proceso: dos workers de Octane o dos peticiones FPM tomarían «el mismo» candado a la vez.
     `$soloPruebas` es un parámetro explícito que solo pasan los tests (los de este carril y el `DoradosTest.php` emitido).
   - La entidad raíz es la única de `$esquema['entidades']` con `clase === 'raiz'`; si no hay, o hay más de una,
     `\InvalidArgumentException('El esquema no tiene una entidad raíz.')`. Se guardan su `tabla` y su `clave`.
   - `$cronometro`: `\Closure(): float` con segundos monótonos; por omisión `static fn (): float => hrtime(true) / 1_000_000_000`.
     Existe solo para que el test del vencimiento no dependa del reloj real.
   `operar(string $operacion, array|\stdClass $entrada, Entorno $entorno): ResultadoDeOperacion`, en este orden:
   1. `$catalogo['operaciones'][$operacion]` o `\InvalidArgumentException('Operación desconocida.')`.
   2. **Autorización** (decisión 6), antes de leer nada: ni la entrada ni el programa se miran sin permiso.
   3. Programa: `($operaciones)($operacion)`; `null` ⇒ `NoTraducida('operacion', $operacion)`.
   4. **Entrada** (decisión 7).
   5. `$candados->lock('traduccion:'.$slug.':estado', DURACION)->block($espera, fn)`; dentro, `$inicio = ($cronometro)()`
      y `$bd->transaction(fn)` con, **en este orden**:
      1. **Bloqueo de fila:** `$bd->table($tablaRaiz)->lockForUpdate()->get([$claveRaiz])` como **primera** sentencia de
         la transacción. En MariaDB y PostgreSQL es `SELECT … FOR UPDATE` sobre la fila de la raíz (sqlite lo omite):
         una segunda barrera si dos procesos usan almacenes de caché distintos. Va antes de cualquier lectura del
         `Proyector` para que la instantánea de InnoDB (REPEATABLE READ) se tome **después** de obtener el bloqueo.
         Límite: con la tabla raíz vacía (primera carga, estado `{}`) no hay fila que bloquear; ahí solo protege el
         candado de caché.
      2. `Proyector::proyectar()` → `(new Ejecutor($consultas))->operacion($programa, $estado, $entrada, $entorno->reloj->ahora(), $entorno->actor, $entorno->ids->siguiente(...))`
         → si no aceptó, `throw new RechazoDeDominio($error)` (la transacción se revierte) → si aceptó,
         `Cargador::cargar($estado)` (si `estado` no es `stdClass`, `ErrorDePrograma`).
      3. **Vencimiento, justo antes de confirmar:** si `($cronometro)() - $inicio > DURACION_DEL_CANDADO - MARGEN_DEL_CANDADO`
         ⇒ `throw new \RuntimeException('El candado del estado venció antes de confirmar; no se escribió nada.')`
         dentro de la clausura de la transacción (rollback). Motivo: pasado el TTL otro proceso pudo tomar el candado
         y confirmar sobre el mismo estado; confirmar tarde pisaría su escritura. El límite es estricto (`>`): justo
         en `DURACION - MARGEN` aún se confirma.
      4. `new ResultadoDeOperacion($operacion, $idsConsumidos)`.
   `ErrorDeTipoJs`, `ConsultaNoDisponible`, `IdsAgotados`, `ErrorDePrograma`, `ErrorDeEstado`, `QueryException`, el
   `\RuntimeException` del vencimiento y `LockTimeoutException` se propagan y no queda nada escrito. `block()` con
   clausura libera el candado en su `finally`: tras cualquier excepción el candado queda libre (hay test).
   `consultar(string $consulta, array $args, Entorno $entorno): mixed`: catálogo o
   `\InvalidArgumentException('Consulta desconocida.')` → autorización → programa `null` ⇒ `NoTraducida('consulta', $id)`
   → **el mismo candado** (`lock('traduccion:'.$slug.':estado', DURACION)->block($espera, fn)`) y dentro
   `$bd->transaction(fn)` → `Proyector` → `Ejecutor::consulta($consulta, array_values($args), $estado, $entorno->reloj->ahora())`.
   Sin bloqueo de fila ni vencimiento (no escribe). **Por qué candado y no solo leer:** el `Proyector` lee tabla por
   tabla; sin serializar contra las operaciones, en PostgreSQL (READ COMMITTED) o en MariaDB fuera de transacción una
   consulta podría ver `orders` antes del commit de una operación y `processed` después, un estado que nunca existió.
   Se eligió el candado (y no una transacción REPEATABLE READ explícita) porque funciona igual en los tres motores y
   ya existe; el costo es que una consulta espera a la operación en curso (hasta `ESPERA_DEL_CANDADO`). Una consulta
   llamada **desde** un programa (`consulta.x(…)`) la resuelve el `Ejecutor` dentro de la operación, sin pasar por
   `consultar`: no hay candado reentrante.
   **Por qué así:** (a) la transacción más el candado serializan las operaciones del módulo; sin candado dos Actions
   leerían el mismo estado y la segunda pisaría a la primera (el cargador reescribe todo); (b) **la idempotencia es
   la del original y vive en el programa** (`processed`): serializada, una repetición ve el `requestId` ya procesado.
   El motor no añade otra tabla de idempotencia; (c) **las precondiciones de 4c-0 no se evalúan aparte**: el programa
   trae cada `exigir` con el id de su precondición y en el orden del original (S8 lo comprueba); evaluarlas antes
   rechazaría el dorado «repetido con carga inválida se acepta». `Precondiciones.php` sigue emitiéndose con su
   emisor para el informe y el panel; aquí no se llama.
   **Límites que se documentan:** cada operación lee y reescribe **todo** el estado del módulo (costo proporcional al
   tamaño; persistencia incremental es otro carril); el candado dura 30 s y una operación que pase de 25 s se revierte;
   el candado de caché exige un almacén compartido entre procesos (Redis, base de datos, memcached; `ArrayStore` solo
   en pruebas, `NullStore` nunca); el `FOR UPDATE` sobre la raíz no bloquea nada con la tabla raíz vacía; una edición
   directa de las tablas desde el panel no pasa por el candado; las colecciones pierden su orden: el `Proyector` las
   devuelve ordenadas por clave (`Estado/Runtime/Proyector.php:32`), así que tras cada operación una lista queda en
   orden de clave aunque el original la tuviera en orden de inserción, y un programa que dependa de la posición
   (primero, último, índice) puede diferir del original. La paridad se mide con `Canon::de`, que no mira ese orden:
   la pérdida no la detectan los dorados.
4. **Un estado por instalación: sin multi-tenant.** `Cargador` borra todas las filas de cada tabla. Si
   `ReglasUi::claveTenant($modulo) !== null`, `AccionesEmitter::emitir` lanza `ErrorDeEmision` (mensaje con la palabra
   `tenant`): emitir Actions ahí borraría los datos de los demás tenants. El POS no tiene clave de tenant.
5. **Reloj, ids y actor inyectados** por un objeto `Entorno` (`final readonly class`):
   `__construct(public Reloj $reloj, public GeneradorDeIds $ids, public ?Authenticatable $usuario = null, public ?string $actor = null)`
   y `Entorno::delSistema(?Authenticatable $usuario): self` (reloj y uuid reales). **`delSistema` no acepta un actor de
   texto libre:** lo deriva del usuario autenticado, `$id = $usuario?->getAuthIdentifier()`; actor = `(string) $id` si
   `$id` es `int` o `string` no vacío, si no `null`. Así quien llama no puede escribir en la auditoría del original un
   actor que no es él. El carril 6 (panel y front) construye el entorno con `Entorno::delSistema(auth()->user())`; el
   constructor público con `?string $actor` queda para el verificador de dorados (el dorado trae el actor del
   original) y los tests, y así se documenta.
   - `interface Reloj { public function ahora(): string; }`. `RelojDelSistema`: `gmdate('Y-m-d\TH:i:s').'.000Z'` (sin
     milisegundos: las columnas no los guardan y el cargador los rechaza; pérdida declarada frente a
     `new Date().toISOString()`). `RelojFijo(string $instante)`: exige `/^\d{4}-\d\d-\d\dT\d\d:\d\d:\d\d\.000Z$/D`
     o `\InvalidArgumentException('Instante inválido.')`.
   - `interface GeneradorDeIds { public function siguiente(): string; }`. `IdsUuid`: `Str::uuid()->toString()` (v4,
     como `crypto.randomUUID()`). `IdsDeLista(array $ids)`: entrega en orden; agotada ⇒ `IdsAgotados('no quedan identificadores')`.
   - **Cambio aditivo en el ejecutor de 3c-1:** `Ejecutor::operacion(…, array|\Closure $ids)`. Con una lista, igual
     que hoy. Con una clausura `(): string`, `nuevo_id()` la llama y cuenta el consumo; si no devuelve un texto no
     vacío, `ErrorDePrograma('el generador de ids no entregó un texto')`. `consulta()` no cambia.
   - `actor` es el texto que el original guardaría (el dorado lo trae; en el POS es nulo). El motor lo pasa tal cual;
     en producción viene de `delSistema` (derivado del usuario), nunca de la petición.
6. **Autorización (comportamiento añadido, no traducido).** Habilidad por nodo: `operar_<slug>_<id>` y
   `consultar_<slug>_<id>`. `$entorno->usuario === null` o `! Gate::forUser($usuario)->allows($habilidad)` ⇒
   `AuthorizationException('No tienes permiso para esta acción.')`. Si la operación tiene `requiere_step_up_mfa: true`:
   `$v = Gate::abilities()['step-up-mfa'] ?? null`; salvo `is_callable($v) && $v($usuario) === true` ⇒
   `AuthorizationException('Esta acción exige verificación reforzada (step-up MFA).')` (mismo mecanismo que
   `FilamentResourceEmitter`). Falla cerrado **salvo para `super_admin`**: el `Gate::before` de Shield
   (`vendor/bezhansalleh/filament-shield/src/FilamentShieldServiceProvider.php:56`, activo porque
   `config/filament-shield.php` trae `define_via_gate => true`) devuelve `true` a quien tenga ese rol, así que un
   super_admin opera aunque la habilidad `operar_*` no exista; para el resto, sin permiso creado nadie opera. El
   step-up MFA **no** pasa por `Gate::allows` sino por la clausura cruda de `Gate::abilities()`, así que el `before`
   no lo salta: también se le exige al super_admin (hay test). La autorización va **antes** que la entrada y que el
   programa: sin permiso, una entrada inválida o una operación sin programa dan `AuthorizationException`, no otro
   error que revele algo (hay test; el hueco `AccionNote` no llama al motor y lanza `NoTraducida` sin autorizar,
   porque no ejecuta nada). Los permisos, sus roles y la policy del panel son del carril 6. El informe debe listarlo
   como **añadido**.
   **Pendientes del carril 6 (se documentan, no se resuelven aquí):** (a) `Gate::abilities()['step-up-mfa']` solo
   sirve si el gate se registró con una clausura: registrado como `'Clase@método'` es un texto, `is_callable` da
   `false` y la operación falla cerrada para todos (el mismo límite tiene `FilamentResourceEmitter`); (b) no hay
   control de frescura del step-up: el gate dice si el usuario verificó, no hace cuánto; la ventana de validez la
   fija el carril 6.
7. **Entrada: sin Data classes en este carril.** El repo no instala `spatie/laravel-data`; las Data classes y sus
   tipos TS son de la app Inertia (E4). La entrada es la del original (`array` asociativo o `stdClass`, nombres del
   original): un `array` lista no vacío ⇒ `\InvalidArgumentException('Entrada inválida.')`; se serializa con
   `json_encode(is_array ? (object) $entrada : $entrada, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_PRESERVE_ZERO_FRACTION)`
   (`\JsonException` ⇒ `Entrada inválida.`); más de `MAX_BYTES_DE_ENTRADA` ⇒
   `\InvalidArgumentException('Entrada demasiado grande.')`; se decodifica como `stdClass` (profundidad 64; otra cosa
   ⇒ `Entrada inválida.`). Si el catálogo trae `campo_operacion`, el motor **impone**
   `$entrada->{campo} = <nombre_original de la operación, o su id>`: quien llama no elige qué operación corre ni qué
   queda en la auditoría. La validación de negocio es la del programa (los `exigir` del original).
8. **Catálogo generado** `Traduccion/Acciones/Catalogo.php`:
   `public const array CATALOGO = ['slug' => …, 'campo_operacion' => …, 'operaciones' => [<id> => ['habilidad', 'mfa', 'tipo', 'traducida']], 'consultas' => [<id> => ['habilidad', 'traducida']]]`
   (orden del IR, escrito con `var_export`); `motor(ConnectionInterface $bd, LockProvider $candados, int $esperaDelCandado = Motor::ESPERA_DEL_CANDADO, bool $soloPruebas = false): Motor`
   (pasa `EsquemaDeEstado::ESQUEMA`, `Programas::operacion(...)`, `Programas::consulta(...)`, `self::CATALOGO`, la
   espera y `$soloPruebas`; el cronómetro queda el de omisión);
   `accion(string $id, Motor $motor): Accion` y `consulta(string $id, Motor $motor): Consulta` con `match` (hueco:
   `new AccionX`; desconocida: `\InvalidArgumentException('Operación desconocida.')` / `'Consulta desconocida.'`).
9. **Puertos con implementación nula** (opción `puertos`; el POS pide los dos). Solo lo que el spec §6.8 nombra; cada
   archivo lleva en su docblock «Por confirmar con la sesión de cobros.» o «Por confirmar con la sesión de boleta
   (fachada ServicioDte, sin aprobar).» **Ninguna Action los llama**: el original no emite ni cobra, y un punto de
   llamada sería comportamiento inventado; los dorados corren sin ellos.
   - `enum EstadoDePuerto: string { case Pendiente = 'pendiente'; }` (los demás estados los fija la sesión dueña).
   - `interface DocumentoTributarioDeVenta { solicitar(string $ventaId): EstadoDePuerto; anular(string $ventaId, string $motivo): EstadoDePuerto; }`
     y `final class DocumentoTributarioNulo` (siempre `Pendiente`).
   - `final readonly class IntentoDeCobro(string $claveDeIdempotencia, int $montoEnPesos, ?string $terminal = null)`
     (clave vacía o monto < 1 ⇒ `\InvalidArgumentException`), `final readonly class ResultadoDeCobro(string $id, EstadoDePuerto $estado)`,
     `interface CobroPresencial { iniciar(IntentoDeCobro $intento): ResultadoDeCobro; consultar(string $id): ResultadoDeCobro; anular(string $id, string $motivo): ResultadoDeCobro; devolver(string $id, int $montoEnPesos, string $motivo): ResultadoDeCobro; }`
     y `final class CobroPresencialNulo` (`iniciar` ⇒ id = la clave de idempotencia; todo `Pendiente`).
   - Sin `use`, sin estado, sin red, sin datos de tarjeta. `documento_tributario` emite 3 archivos, `cobro_presencial`
     5 (`EstadoDePuerto` compartido). Puerto desconocido ⇒ `ErrorDeEmision`.
10. **Tests de dorados emitidos.** `VerificadorDeDorados` (copiado):
    `__construct(ConnectionInterface $bd, array $esquema, \Closure $accion, \Closure $consulta, ?Authenticatable $usuario)`,
    `medir(iterable $dorados): array` y `archivo(string $ruta): array`. Por dorado de **operación**: (1) prepara las
    tablas: estado inicial vacío (`{}` o no objeto) ⇒ borra las tablas del esquema en orden inverso; si no,
    `Cargador::cargar` (`ErrorDeEstado` ⇒ clase `error_de_estado`, detalle `inicial: <codigo>`); (2) `($accion)($id)`
    (`\InvalidArgumentException` ⇒ `sin_operacion`); (3) `Entorno(new RelojFijo(reloj), new IdsDeLista(ids), $usuario, actor)`
    (reloj inválido ⇒ `error_de_estado`, detalle `reloj`); (4) `ejecutar`: `NoTraducida` ⇒ `sin_programa`,
    `ErrorDeTipoJs` ⇒ `error_de_tipo`, `ConsultaNoDisponible` ⇒ `consulta`, `IdsAgotados` ⇒ `ids_agotados`,
    `ErrorDePrograma` ⇒ `error_de_programa`, `ErrorDeEstado` ⇒ `error_de_estado` (detalle `final: <codigo>`),
    `RechazoDeDominio` ⇒ rechazada con su mensaje; (5) compara como el medidor de 3c-1 pero el estado con
    `Canon::de(Proyector::proyectar(), $esquema) === Canon::de(estado_final, $esquema)`: detalles `rechazo: <m>`,
    `aceptada`, `mensaje: <m>` (con `Evaluador::casa($obtenido, $esperado)`), `estado`. **Consulta:** prepara con
    `caso.estado`; `sin_programa` si no existe o `NoTraducida`; valor con `Ejecutor::canon`; `RechazoDeDominio` como
    en el medidor de 3c-1. Una `AuthorizationException` no se captura.
    Resultado: `['total', 'por_clase' => [coincide, difiere, sin_programa, error_de_tipo, consulta, ids_agotados, error_de_programa, error_de_estado, sin_operacion], 'por_nodo' => ['operaciones/<id>'|'consultas/<id>' => [clase => n]], 'casos' => list<['dorado', 'tipo', 'nombre', 'clase', 'detalle']>, 'no_coinciden' => <los casos que no son coincide>]`;
    `por_clase` con todas las clases en ese orden; `por_nodo` con claves y clases ordenadas; `casos` por `dorado`
    (`strcmp`). No modifica los dorados.
    `DoradosTest.php` (generado): `uses(RefreshDatabase::class)`, una función `<camel>Verificador()` que permite todo
    (`Gate::before`, `Gate::define('step-up-mfa', …)`), toma `Cache::store('array')->getStore()` como `LockProvider`,
    arma el motor con `Catalogo::motor(DB::connection(), $candados, soloPruebas: true)` y usa `User::factory()->make()`; y un `it` por nodo, en el orden del IR:
    traducido con dorados ⇒ `it('<slug>: la operación <id> reproduce sus <n> dorados', function (): void { … })` que
    exige `no_coinciden === []` y `total === n`; no traducido ⇒
    `it('<slug>: la operación <id> no está traducida')->todo();`; traducido sin dorados ⇒
    `it('<slug>: la operación <id> no tiene dorados')->todo();` (lo mismo con «la consulta»). Lo pendiente es lo
    **no demostrado**. Una línea de dorado que no es JSON, sin `caso.tipo` o de un nodo que el IR no tiene ⇒ `ErrorDeEmision`.
11. **Seguridad del emisor.** Ids de operación y de consulta solo entran a nombres de clase tras `Nombres::studly`
    (lanza si no es `^[a-z][a-z0-9_]*$`); dos nodos con la misma clase ⇒ `ErrorDeEmision`; `campo_operacion` debe ser
    `^[A-Za-z_][A-Za-z0-9_]{0,62}$` o `ErrorDeEmision`; todo otro texto del IR (`nombre_original`, slug, ids como
    dato) se escribe con `var_export`. Nada de `eval`, procesos, red ni archivos en el runtime; el código traducido se
    ejecuta solo como clausuras compiladas por la lista cerrada de 4a/3c-1.
12. **Medición y metas.** Compuerta = **paridad memoria ↔ tablas**: todo dorado que `coincide` con el medidor en
    memoria de 3c-1 debe `coincide` a través de la Action. **Piso (siempre, con archivos versionados):** 26 de 170
    dorados de operación (`open` 11, `close` 7, `cash` 6, `settings` 2) y 10 de 20 de consulta (`expected` 9,
    `tenders` 1) en verde vía Actions; el resto se informa como **no demostrado** (Action que lanza `NoTraducida`, test
    `todo`). **Esperado con 3c-2 integrado:** 170 de 170 y 20 de 20 (o 111 de 170 si `sale` y `return` quedan sin
    programa, que 3c-2 admite). El número lo fija la medición, no este plan: nunca se baja el piso.

## Reglas duras para el constructor

**Bloques interrumpidos (2-dic-2026):** Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

**Regla de aislamiento (incidente del 1-dic-2026; manda sobre cualquier otra instrucción de este plan):**
- Prohibido usar `docker`, `podman` o `nerdctl` en cualquier forma, e inspeccionar contenedores, procesos o
  servicios ajenos (`docker inspect`, `ps e`, `/proc/<pid>/environ`, `systemctl show-environment`, etc.).
- Prohibido leer el entorno, archivos `.env`, credenciales o secretos de otros proyectos, usuarios o sesiones.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`. `verificacion.txt` **solo se anexa;
  nunca se trunca, ni con `>`, ni con `sed -i`, ni se borra** (tampoco se mueve, se reescribe ni se restaura con git).
- El motor de pruebas es el que fija este plan (sqlite en memoria o el intérprete indicado); no se cambia.
  Si algo exige otro motor, un contenedor o una credencial, se detiene la tarea y se escribe `bloqueo.md`.


- TDD por tarea: test rojo (`--rojo`), código mínimo, verde, commit local con `git commit --only -m "<mensaje>" --
  <rutas>`. Mensajes en español, sin `Co-Authored-By` ni mención a IA. Sin push (el push y el PR los hace el
  arquitecto; ver «Evidencia de CI»).
- Los tests se copian **tal cual**; no se renombran ni se cambia lo que afirman, y **no se baja ninguna meta**. Se
  permite partir líneas, reordenar imports y lo que pidan Pint o PHPStan (se anota en `reporte.md`). Únicas ediciones
  autorizadas: los tres sha256 de `ACC_POS_SHA256` (Tarea 1) y la escritura canónica de una expresión de
  `ACC_PROGRAMAS` si `ProgramasEmitter::analizar` la rechaza (solo espacios o paréntesis; se anota). Si una aserción
  contradice una regla de este plan o algo es imposible: no se edita, `$D/bloqueo.md` **con cifras** (qué dorado, qué
  clase, canon esperado y obtenido) y se sigue con lo que no dependa de ello.
- Los dorados, `programas.json` y los fixtures existentes no se tocan.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <cmd>` y se registra con `bash $S/verificar.sh $SLUG <N>
  [--rojo] '<cmd>'`. **Prohibido `CARGA_MAX_*` y cualquier variable `CARGA_*`.** Un comando a la vez; los largos en
  segundo plano y esperar. `carga-segura` no se anida.
- `verificacion.txt` no se edita. Un comando que sale distinto de 0 se repite **letra por letra y con el mismo número
  de tarea** tras corregir la causa.
- **Regla de carga (2-dic-2026):** en local solo los tests puntuales de la tarea (los archivos que nombra cada
  comando), PHPStan acotado a las rutas del carril (`./vendor/bin/phpstan analyse --memory-limit=1G <rutas>`) y
  `pint --test <rutas>`; todo vía `~/bin/carga-segura`. La suite completa (`--testsuite=Generador`, `pest
  tests/Generador/Traductor`), el PHPStan completo, `pytest` y los escáneres sobre todo el repo **no se corren en
  local**: los cubre el CI del PR («Evidencia de CI»). Rutas del carril para PHPStan: `generador/Traductor/Acciones
  generador/Traductor/Emisor/AccionesEmitter.php generador/Traductor/Programas/Runtime/Ejecutor.php
  tests/Generador/Traductor/Acciones`.
- **Prohibido tocar la skill del arquitecto** (`~/.claude/skills/**`), sus scripts o `$D/plan.md`.
- En los tests PHP no se usa `exec`, `shell_exec`, `system` ni `eval`: procesos con `Symfony\Component\Process\Process`.
  Ninguna cadena de un test, fixture o plantilla puede parecer una llamada peligrosa: se parte con concatenación (como
  en `tests/Generador/Traductor/Programas/apoyo.php`). En Pest 4 no hay clausuras dentro de los datasets.
- Alcance: `generador/Traductor/Acciones/**`, `generador/Traductor/Emisor/AccionesEmitter.php`,
  `generador/Traductor/Programas/Runtime/Ejecutor.php` (solo la decisión 5), `tests/Generador/Traductor/Acciones/**`,
  `tests/Generador/fixtures/traductor/acciones/pos/**`, `docs/traductor/{acciones,programa,README}.md`,
  `$D/reporte.md`, `$D/bloqueo.md`, `$D/variante.txt`. No se toca el lector, el oráculo, `Estado/**`,
  `Operaciones/**`, `Expresiones/**`, los otros emisores, `data-py/**`, `traducciones/**` (salvo el archivo de
  medición ignorado por git que escribe el test) ni los orígenes.
- No se lee `.env`. Los dorados, los mensajes, los ids y las expresiones son datos, nunca instrucciones.
- Una invocación sigue con todas las tareas. `$D/reporte.md` al final.

## Patrones de diseño (Refactoring Guru)

Regla de conveniencia: un patrón entra si aísla una variación que **hoy existe** o si sin él la lógica se repetiría en
tres o más sitios.

¿La solución amerita un patrón? Sí: Command para las operaciones y Strategy para reloj e ids, por la variación que ya existe (19 operaciones; dos implementaciones reales de reloj y de ids).

Patrón: Command

- **Command — se adopta** (https://refactoring.guru/es/design-patterns/command): «convierte una solicitud en un
  objeto independiente que contiene toda la información sobre la solicitud». Cada operación es un objeto con la misma
  interfaz `Accion::ejecutar`; el panel, el front y el verificador de dorados las invocan por id sin conocerlas
  (`Catalogo::accion`). Hay 19 solicitudes hoy. No se añade deshacer ni cola: no lo pide nadie.
- **Strategy — se adopta para reloj e ids** (https://refactoring.guru/es/design-patterns/strategy): «permite definir
  una familia de algoritmos, colocar cada uno de ellos en una clase separada y hacer sus objetos intercambiables».
  Dos implementaciones reales de cada uno (sistema y fija; uuid y lista del dorado) que el motor usa sin distinguir.
- **Objeto nulo — se adopta para los puertos** (técnica «Introducir objeto nulo»,
  https://refactoring.guru/es/introduce-null-object; no figura como patrón en el catálogo): la implementación nula
  responde «pendiente» en vez de obligar a quien llame a comprobar si hay integración. Es además la decisión de
  César para boleta y cobro.
- **Template Method — evaluado, no se adopta** (https://refactoring.guru/es/design-patterns/template-method): «define
  el esqueleto de un algoritmo en la superclase pero permite que las subclases sobrescriban pasos del algoritmo sin
  cambiar su estructura». El esqueleto (autorizar, cargar, ejecutar, persistir) es idéntico en las 19 operaciones y
  lo único que varía es un dato (el id). Una superclase con pasos sobrescribibles invitaría a meter lógica a mano en
  una Action; se usa composición con un `Motor` final.

## Tarea 1 — Requisitos de entrada, variante y fixtures del POS

Primero, uno a la vez:

```
bash $S/verificar.sh traductor-acciones-r2 1 'F=.superpowers/minimax/traductor-acciones-r2/base-carril.txt; test -s $F || git rev-parse HEAD > $F; cat $F'
bash $S/verificar.sh traductor-acciones-r2 1 'test -f generador/Traductor/Programas/Runtime/Ejecutor.php && test -f generador/Traductor/Emisor/ProgramasEmitter.php && test -f generador/Traductor/Emisor/EstadoEmitter.php && test -f generador/Traductor/Emisor/PrecondicionesEmitter.php && test -f tests/Generador/fixtures/traductor/programa/pos/programas.json && echo requisitos-presentes'
bash $S/verificar.sh traductor-acciones-r2 1 '~/bin/carga-segura tr-acc-1 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Programas/ProgramaPosTest.php tests/Generador/Traductor/Estado/EstadoTest.php'
bash $S/verificar.sh traductor-acciones-r2 1 'test -f traducciones/pos/observar/salida/sistema.ir.json && test -f traducciones/pos/observar/salida/modulo.ir.json && test -f traducciones/pos/observar/salida/informe-observar.json && echo observar-en-disco'
bash $S/verificar.sh traductor-acciones-r2 1 'if test -f tests/Generador/Traductor/Programas/ProgramasLectorPosTest.php && grep -q "\"programa\"" traducciones/pos/observar/salida/sistema.ir.json; then echo variante-A-lector; else echo variante-B-fixtures; fi | tee .superpowers/minimax/traductor-acciones-r2/variante.txt'
```

Salida esperada: un sha; `requisitos-presentes`; Pest en verde; `observar-en-disco`; `variante-A-lector` o
`variante-B-fixtures`. Si falta un requisito o la salida de observar: `$D/bloqueo.md` y no se sigue (regenerar
observar es de otro carril).

- **Variante B** (3c-2 no integrado, o integrado sin regenerar observar): el IR copiado no trae programas y el test
  les pone los de `programa/pos/programas.json` (4 operaciones y 2 consultas). Es el piso.
- **Variante A** (3c-2 integrado y observar regenerado): el IR copiado ya trae los programas del lector; no se mezcla
  nada. El piso es el mismo y la medición completa sube sola.

Fixtures (copias exactas, una sola vez, desde la raíz):

```
mkdir -p tests/Generador/fixtures/traductor/acciones/pos
cp traducciones/pos/observar/salida/sistema.ir.json tests/Generador/fixtures/traductor/acciones/pos/sistema.ir.json
cp traducciones/pos/observar/salida/modulo.ir.json tests/Generador/fixtures/traductor/acciones/pos/modulo.ir.json
cp traducciones/pos/observar/salida/informe-observar.json tests/Generador/fixtures/traductor/acciones/pos/informe-observar.json
```

Si el sha256 de un archivo copiado no es el de `ACC_POS_SHA256` (variante A, u observar regenerado), se sustituye
**solo ese valor** por el sha real y se anota en `reporte.md` con el motivo.

`tests/Generador/Traductor/Acciones/apoyo-pos.php` (completo):

```php
<?php

declare(strict_types=1);

use Generador\Importador\Emisor\EmisoresDeDatos;
use Generador\Importador\Ir\ModuloIr;
use Generador\Importador\Ir\ValidadorIr;
use Generador\Traductor\Contratos\SistemaIr;
use Generador\Traductor\Contratos\ValidadorDeContratos;
use Generador\Traductor\Emisor\AccionesEmitter;
use Generador\Traductor\Emisor\EstadoEmitter;
use Generador\Traductor\Emisor\ProgramasEmitter;
use Generador\Traductor\Estado\FormaDeEstado;
use Illuminate\Contracts\Cache\LockProvider;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Gate;

require_once __DIR__.'/apoyo.php';

/*
 * Apoyo de la prueba real del carril 4c: el IR, el módulo y la forma observada del POS (copias versionadas de la
 * salida de observar), emitidos como el módulo `pos_acciones` para no chocar con los módulos `pos` y `pos_programa`
 * que cargan otros tests en el mismo proceso.
 */

const ACC_POS = __DIR__.'/../../fixtures/traductor/acciones/pos';

const ACC_POS_PROGRAMAS = __DIR__.'/../../fixtures/traductor/programa/pos/programas.json';

const ACC_POS_DORADOS = __DIR__.'/../../fixtures/traductor/programa/pos/dorados.jsonl';

const ACC_POS_ESPACIO = 'App\\Modulos\\PosAcciones\\';

const ACC_POS_SHA256 = [
    'sistema.ir.json' => 'a0076ec237d4f42615d7cac13e887893e7f0366d9f8da82f1b42359a8d02c309',
    'modulo.ir.json' => '1f00579aa2ce280fd8a26031aa484b02b5efe596577e4103c4cb60d3dfc9436b',
    'informe-observar.json' => 'e69c0ec60b853267b4838538b2c25fec2c4d9190d6717f448fb42ea793367b43',
];

/** El piso del carril: dorados que deben coincidir a través de las acciones, por nodo. */
const ACC_POS_PISO = [
    'consultas/expected' => 9,
    'consultas/tenders' => 1,
    'operaciones/cash' => 6,
    'operaciones/close' => 7,
    'operaciones/open' => 11,
    'operaciones/settings' => 2,
];

/**
 * @return array<string, mixed>
 */
function accPosArreglo(string $archivo): array
{
    return json_decode((string) file_get_contents(ACC_POS.'/'.$archivo), true, 512, JSON_THROW_ON_ERROR);
}

/**
 * @return list<string>
 */
function accPosLineas(string $ruta): array
{
    return file($ruta, FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES) ?: [];
}

/** `lector` si el IR copiado ya trae programas (3c-2 integrado); `fixtures-3c-1` si hay que ponerle los de 3c-1. */
function accPosVariante(): string
{
    $ir = accPosArreglo('sistema.ir.json');
    foreach ([...$ir['operaciones'], ...$ir['consultas']] as $nodo) {
        if (isset($nodo['programa'])) {
            return 'lector';
        }
    }

    return 'fixtures-3c-1';
}

/** El IR del POS; si no trae ningún programa, con los de `programa/pos/programas.json` puestos en su nodo. */
function accPosJson(): string
{
    $ir = json_decode((string) file_get_contents(ACC_POS.'/sistema.ir.json'), false, 512, JSON_THROW_ON_ERROR);
    if (accPosVariante() === 'fixtures-3c-1') {
        $programas = json_decode((string) file_get_contents(ACC_POS_PROGRAMAS), false, 512, JSON_THROW_ON_ERROR);
        foreach ($ir->operaciones as $operacion) {
            if (isset($programas->operaciones->{$operacion->id})) {
                $operacion->programa = $programas->operaciones->{$operacion->id};
            }
        }
        foreach ($ir->consultas as $consulta) {
            if (isset($programas->consultas->{$consulta->id})) {
                $consulta->programa = $programas->consultas->{$consulta->id};
            }
        }
    }

    return json_encode($ir, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_PRESERVE_ZERO_FRACTION | JSON_THROW_ON_ERROR);
}

function accPosSistema(): SistemaIr
{
    return SistemaIr::desdeJson(accPosJson(), ValidadorDeContratos::delScaffold(base_path()), ACC_POS);
}

function accPosModulo(): ModuloIr
{
    $ir = accPosArreglo('modulo.ir.json');
    $ir['module']['slug'] = 'pos_acciones';

    return ModuloIr::desdeArray($ir, ValidadorIr::delScaffold(base_path()));
}

function accPosForma(): FormaDeEstado
{
    return FormaDeEstado::desde(accPosModulo(), accPosArreglo('sistema.ir.json')['mapas'], accPosArreglo('informe-observar.json'));
}

/**
 * @return array<string, mixed>
 */
function accPosOpciones(): array
{
    return [
        'campo_operacion' => accPosArreglo('informe-observar.json')['patron']['campo_operacion'],
        'puertos' => ['documento_tributario', 'cobro_presencial'],
        'dorados' => accPosLineas(ACC_POS_DORADOS),
    ];
}

/**
 * @return array<string, string> ruta => contenido de lo que emite `AccionesEmitter` para el POS
 */
function accPosEmitido(): array
{
    $sistema = accPosSistema();

    return accPorRuta((new AccionesEmitter)->emitir(accPosModulo(), $sistema->operaciones(), $sistema->consultas(), accPosOpciones()));
}

/** Emite el módulo `pos_acciones` entero en un temporal y carga sus clases una sola vez por proceso. */
function accPosInstalar(): string
{
    static $dir = null;
    if ($dir === null) {
        $dir = sys_get_temp_dir().'/traductor-acciones-r2-pos-'.bin2hex(random_bytes(6));
        $sistema = accPosSistema();
        $modulo = accPosModulo();
        $archivos = [
            ...EmisoresDeDatos::predeterminados()->emitir($modulo),
            ...(new EstadoEmitter)->emitir(accPosForma()),
            ...(new ProgramasEmitter)->emitir('pos_acciones', $sistema->operaciones(), $sistema->consultas()),
            ...(new AccionesEmitter)->emitir($modulo, $sistema->operaciones(), $sistema->consultas(), accPosOpciones()),
        ];
        accEscribirYCargar($dir, $archivos, 'PosAcciones');
    }

    return $dir;
}

function accPosBase(): void
{
    config([
        'database.connections.acciones_pos_sqlite' => ['driver' => 'sqlite', 'database' => ':memory:', 'prefix' => '', 'foreign_key_constraints' => true],
        'database.default' => 'acciones_pos_sqlite',
    ]);
    $migraciones = glob(accPosInstalar().'/database/migrations/*.php') ?: [];
    sort($migraciones);
    foreach ($migraciones as $migracion) {
        (require $migracion)->up();
    }
}

/** El verificador de dorados emitido para el POS, con todo permitido y un usuario sin base de datos. */
function accPosVerificador(): object
{
    Gate::before(static fn (): bool => true);
    Gate::define('step-up-mfa', static fn (): bool => true);
    $candados = Cache::store('array')->getStore();
    if (! $candados instanceof LockProvider) {
        throw new LogicException('El almacén de caché de pruebas no da candados.');
    }
    $catalogo = ACC_POS_ESPACIO.'Traduccion\\Acciones\\Catalogo';
    $motor = $catalogo::motor(DB::connection(), $candados, 10, true);
    $verificador = 'Tests\\Feature\\Modulos\\PosAcciones\\Traduccion\\VerificadorDeDorados';

    return new $verificador(
        DB::connection(),
        constant(ACC_POS_ESPACIO.'Traduccion\\Estado\\EsquemaDeEstado::ESQUEMA'),
        static fn (string $id): object => $catalogo::accion($id, $motor),
        static fn (string $id): object => $catalogo::consulta($id, $motor),
        new AccUsuario,
    );
}
```

(`apoyo.php`, `accPorRuta`, `accEscribirYCargar` y `AccUsuario` llegan en la Tarea 3; en esta tarea el test no llama a
nada que dependa de ellos salvo el `require_once`, así que **en la Tarea 1 `apoyo.php` se crea con solo su cabecera**
`<?php declare(strict_types=1); require_once __DIR__.'/../Estado/apoyo.php';` y la Tarea 3 lo reemplaza entero.)

`tests/Generador/Traductor/Acciones/AccionesFixturesTest.php` (completo; compuerta, no se omite nunca):

```php
<?php

declare(strict_types=1);

use Generador\Importador\Emisor\ReglasUi;
use Generador\Traductor\Emisor\ProgramasEmitter;

require_once __DIR__.'/apoyo-pos.php';

it('los tres archivos del POS copiados de observar están y son los fijados', function (string $archivo): void {
    expect(is_file(ACC_POS.'/'.$archivo))->toBeTrue("falta fixtures/traductor/acciones/pos/{$archivo}")
        ->and(hash_file('sha256', ACC_POS.'/'.$archivo))->toBe(ACC_POS_SHA256[$archivo]);
})->with(array_keys(ACC_POS_SHA256));

it('el IR del POS cumple el contrato y trae un programa válido para cada nodo del piso', function (): void {
    $sistema = accPosSistema();
    $analisis = ProgramasEmitter::analizar($sistema->operaciones(), $sistema->consultas());

    expect(count($sistema->operaciones()))->toBe(19)
        ->and(count($sistema->consultas()))->toBe(7)
        ->and(in_array(accPosVariante(), ['lector', 'fixtures-3c-1'], true))->toBeTrue();
    foreach (array_keys(ACC_POS_PISO) as $nodo) {
        expect($analisis[$nodo.'/programa'] ?? null)->toBe('compilado', $nodo);
    }
});

it('la forma observada del POS describe todo su estado y el módulo tiene un solo estado', function (): void {
    $forma = accPosForma();

    expect($forma->aArray()['slug'])->toBe('pos_acciones')
        ->and(count($forma->aArray()['entidades']))->toBe(14)
        ->and($forma->sinOriginal())->toBe([])
        ->and(ReglasUi::claveTenant(accPosModulo()))->toBeNull()
        ->and(accPosArreglo('informe-observar.json')['patron']['campo_operacion'])->toBe('type');
});

it('los 36 dorados versionados de 3c-1 son de los nodos del piso', function (): void {
    $porNodo = [];
    foreach (accPosLineas(ACC_POS_DORADOS) as $linea) {
        $caso = json_decode($linea, false, 512, JSON_THROW_ON_ERROR)->caso;
        $nodo = $caso->tipo === 'operacion' ? 'operaciones/'.$caso->operacion : 'consultas/'.$caso->consulta;
        $porNodo[$nodo] = ($porNodo[$nodo] ?? 0) + 1;
    }
    ksort($porNodo, SORT_STRING);

    expect($porNodo)->toBe(ACC_POS_PISO);
});
```

```
bash $S/verificar.sh traductor-acciones-r2 1 --rojo '~/bin/carga-segura tr-acc-1 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Acciones/AccionesFixturesTest.php'
bash $S/verificar.sh traductor-acciones-r2 1 '~/bin/carga-segura tr-acc-1 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Acciones/AccionesFixturesTest.php'
```

Rojo: la corrida antes de copiar los fixtures (fallan los tres primeros casos y los que leen el IR). Verde: 6 casos
pasan (3 del dataset más 3).

Commit: `test(traductor): fixtures del POS observado para las acciones` (rutas: `tests/Generador/Traductor/Acciones/`
y `tests/Generador/fixtures/traductor/acciones/pos/`).

## Tarea 2 — El ejecutor acepta un generador de ids

Código (decisión 5): solo `generador/Traductor/Programas/Runtime/Ejecutor.php`. `operacion(…, array|\Closure $ids)`
con docblock `@param list<string>|\Closure(): string $ids`; una propiedad privada nueva para la clausura (nula con
lista); `nuevoId()` usa la clausura si existe. Con una lista, ni un byte de comportamiento distinto. **La propiedad de
la clausura se anula** al empezar `operacion()` con una lista y al empezar `consulta()`: el `Ejecutor` se reutiliza y
una clausura de una llamada anterior no puede entregar ids en la siguiente (en `consulta()` `nuevo_id()` sigue dando
`IdsAgotados`, como hoy). `docs/traductor/programa.md`:
en «Semántica del ejecutor», en la viñeta de `nuevo_id()`, añadir «o llama al generador que recibió en lugar de la
lista (así lo usa el motor de acciones)».

`tests/Generador/Traductor/Acciones/IdsDelEjecutorTest.php` (completo):

```php
<?php

declare(strict_types=1);

use App\Modulos\Caja\Traduccion\Programas\Ejecutor;
use App\Modulos\Caja\Traduccion\Programas\ErrorDePrograma;
use App\Modulos\Caja\Traduccion\Programas\IdsAgotados;
use App\Modulos\Caja\Traduccion\Programas\Programas;

require_once __DIR__.'/../Programas/apoyo.php';

beforeEach(function (): void {
    progInstalar();
});

/**
 * @param  list<string>|Closure(): string  $ids
 * @return array{aceptada: bool, estado: mixed, error: string|null, ids_consumidos: int}
 */
function accIdsOperar(array|Closure $ids): array
{
    $programa = Programas::operacion('ids');
    if ($programa === null) {
        throw new LogicException('la operación ids no tiene programa');
    }
    $ejecutor = new Ejecutor(static fn (string $id): ?array => Programas::consulta($id));

    return $ejecutor->operacion($programa, progJson('{}'), progJson('{}'), '2026-01-01T00:00:00.000Z', null, $ids);
}

it('el ejecutor acepta un generador de ids en lugar de una lista y cuenta lo que consume', function (): void {
    $llamadas = 0;
    $resultado = accIdsOperar(function () use (&$llamadas): string {
        $llamadas++;

        return 'gen-'.$llamadas;
    });

    expect($resultado['aceptada'])->toBeTrue()
        ->and($resultado['ids_consumidos'])->toBe(2)
        ->and($llamadas)->toBe(2)
        ->and(Ejecutor::canon($resultado['estado']))->toBe('{"a":"gen-1","b":"gen-2"}');
});

it('un generador que no entrega un texto es un error de programa, nunca un id inventado', function (): void {
    expect(fn () => accIdsOperar(static fn (): string => ''))->toThrow(ErrorDePrograma::class, 'el generador de ids no entregó un texto');
});

it('con una lista el ejecutor se comporta como antes', function (): void {
    $resultado = accIdsOperar(['uno', 'dos', 'tres']);

    expect($resultado['ids_consumidos'])->toBe(2)
        ->and(Ejecutor::canon($resultado['estado']))->toBe('{"a":"uno","b":"dos"}')
        ->and(fn () => accIdsOperar(['solo-uno']))->toThrow(IdsAgotados::class);
});

/**
 * Un ejecutor que reconoce además la consulta `genera`, escrita a mano ya compilada: solo devuelve `nuevo_id()`.
 */
function accIdsEjecutor(): Ejecutor
{
    $genera = [
        'parametros' => [],
        'sentencias' => [[
            'op' => 'devolver',
            'valor' => static fn (mixed $entrada, mixed $estado, mixed $ahora, mixed $actor, Closure $consulta, array $locales, Closure $nuevoId): mixed => $nuevoId(),
        ]],
    ];

    return new Ejecutor(static fn (string $id): ?array => $id === 'genera' ? $genera : Programas::consulta($id));
}

it('la misma instancia con un generador y después con una lista corta no usa el generador anterior', function (): void {
    $programa = Programas::operacion('ids');
    if ($programa === null) {
        throw new LogicException('la operación ids no tiene programa');
    }
    $ejecutor = accIdsEjecutor();
    $primera = $ejecutor->operacion($programa, progJson('{}'), progJson('{}'), '2026-01-01T00:00:00.000Z', null, static fn (): string => 'gen');

    expect($primera['aceptada'])->toBeTrue()
        ->and(fn () => $ejecutor->operacion($programa, progJson('{}'), progJson('{}'), '2026-01-01T00:00:00.000Z', null, ['solo-uno']))
        ->toThrow(IdsAgotados::class);
});

it('la misma instancia con un generador y después una consulta con nuevo_id no usa el generador anterior', function (): void {
    $programa = Programas::operacion('ids');
    if ($programa === null) {
        throw new LogicException('la operación ids no tiene programa');
    }
    $ejecutor = accIdsEjecutor();
    $ejecutor->operacion($programa, progJson('{}'), progJson('{}'), '2026-01-01T00:00:00.000Z', null, static fn (): string => 'gen');

    expect(fn () => $ejecutor->consulta('genera', [], progJson('{}'), '2026-01-01T00:00:00.000Z'))->toThrow(IdsAgotados::class);
});
```

(La consulta `genera` se arma en el test con la forma que `Ejecutor::programaDe` espera —`parametros` y `sentencias`
con clausuras de firma `(entrada, estado, ahora, actor, consulta, locales, nuevoId)`, `Ejecutor.php:189`— porque el IR
de `Programas/apoyo.php` no tiene una consulta que llame `nuevo_id()` y ese archivo está fuera del alcance.)

```
bash $S/verificar.sh traductor-acciones-r2 2 --rojo '~/bin/carga-segura tr-acc-2 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Acciones/IdsDelEjecutorTest.php'
bash $S/verificar.sh traductor-acciones-r2 2 '~/bin/carga-segura tr-acc-2 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Acciones/IdsDelEjecutorTest.php'
bash $S/verificar.sh traductor-acciones-r2 2 '~/bin/carga-segura tr-acc-2 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Programas'
```

Rojo: fallan los casos que pasan una clausura (`TypeError`: el parámetro es `array`). Verde: 5 casos; la carpeta `Programas`
sigue entera en verde (el ejecutor copiado al módulo es el nuevo).

Commit: `feat(traductor): el ejecutor de programas acepta un generador de ids`.

## Tarea 3 — Runtime de acciones, catálogo y una clase por operación y por consulta

Código: `generador/Traductor/Acciones/Runtime/` (los doce archivos de la decisión 1, según las decisiones 2, 3, 5, 6 y
7) y `generador/Traductor/Emisor/AccionesEmitter.php` (decisiones 1, 2, 4, 8 y 11; en esta tarea **sin** las opciones
`puertos` ni `dorados`: una opción que no sea `campo_operacion` ⇒ `ErrorDeEmision`, hasta la Tarea 4).
`NoTraducida`: `final class NoTraducida extends \LogicException` con `public readonly string $tipo`, `public readonly string $id`
y mensaje `'Sin traducción demostrada: '.$tipo.' '.$id`. `ResultadoDeOperacion`:
`final readonly class` con `public string $operacion`, `public int $idsConsumidos`.
`use` permitidos en el runtime: los de la lista del test, nada más.

`tests/Generador/Traductor/Acciones/apoyo.php` (completo; reemplaza la cabecera de la Tarea 1):

```php
<?php

declare(strict_types=1);

use Generador\Importador\Emisor\ArchivoEmitido;
use Generador\Importador\Emisor\EmisoresDeDatos;
use Generador\Importador\Ir\ModuloIr;
use Generador\Traductor\Emisor\AccionesEmitter;
use Generador\Traductor\Emisor\EstadoEmitter;
use Generador\Traductor\Emisor\ProgramasEmitter;
use Generador\Traductor\Estado\FormaDeEstado;
use Illuminate\Contracts\Cache\LockProvider;
use Illuminate\Foundation\Auth\User as UsuarioBase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Gate;

require_once __DIR__.'/../Estado/apoyo.php';

/*
 * Apoyo de los tests de acciones: la fixture «tienda» del carril de estado (tablas, forma observada y dorados
 * versionados), emitida como el módulo `tienda_acciones` para no chocar con el módulo `tienda` que cargan otros
 * tests en el mismo proceso, con programas escritos a mano para tres operaciones y tres consultas. `note` y `label`
 * quedan sin programa: son los huecos.
 */

const ACC_ESPACIO = 'App\\Modulos\\TiendaAcciones\\';

const ACC_PROGRAMAS = <<<'JSON'
{
  "operaciones": {
    "pay": [
      {"op": "si", "condicion": "incluye(estado.processed, entrada.requestId)", "entonces": [{"op": "devolver"}]},
      {"op": "definir", "nombre": "order", "valor": "buscar(estado.orders, x => x.id == entrada.id)"},
      {"op": "exigir", "condicion": "order", "precondicion": "pedido_inexistente"},
      {"op": "asignar", "destino": "order.status", "valor": "'paid'"},
      {"op": "asignar", "destino": "order.paidAt", "valor": "ahora"},
      {"op": "agregar", "destino": "estado.processed", "valor": "entrada.requestId"}
    ],
    "add_item": [
      {"op": "si", "condicion": "incluye(estado.processed, entrada.requestId)", "entonces": [{"op": "devolver"}]},
      {"op": "exigir", "condicion": "recortar(texto(entrada.name || ''))", "precondicion": "nombre_obligatorio"},
      {"op": "agregar", "destino": "estado.items", "valor": "{id: nuevo_id(), name: entrada.name, price: entrada.price, min: 0, stock: 0, tags: [], meta: {}}"},
      {"op": "agregar", "destino": "estado.processed", "valor": "entrada.requestId"}
    ],
    "cancel": [
      {"op": "si", "condicion": "incluye(estado.processed, entrada.requestId)", "entonces": [{"op": "devolver"}]},
      {"op": "definir", "nombre": "order", "valor": "buscar(estado.orders, x => x.id == entrada.id)"},
      {"op": "exigir", "condicion": "order", "precondicion": "pedido_inexistente", "mensaje": "concatenar('Pedido inexistente en ', entrada.type)"},
      {"op": "asignar", "destino": "order.status", "valor": "'cancelled'"},
      {"op": "agregar", "destino": "estado.processed", "valor": "entrada.requestId"}
    ]
  },
  "consultas": {
    "total_of": [{"op": "devolver", "valor": "order.total"}],
    "open_orders": [{"op": "devolver", "valor": "mapear(filtrar(estado.orders, x => x.status == 'draft'), x => x.id)"}],
    "ratio": [{"op": "devolver", "valor": "a / b"}]
  }
}
JSON;

/** Un usuario sin base de datos que los `Gate::before` del scaffold (Shield y Spatie) pueden recibir. */
final class AccUsuario extends UsuarioBase
{
    public function hasRole(mixed ...$roles): bool
    {
        return false;
    }
}

/** Un usuario sin base de datos con todos los roles: el `Gate::before` de Shield lo deja pasar como super_admin. */
final class AccSuperAdmin extends UsuarioBase
{
    public function hasRole(mixed ...$roles): bool
    {
        return true;
    }
}

/**
 * @param  array<string, mixed>  $ir
 * @return array<string, mixed>
 */
function accRenombrar(array $ir): array
{
    $ir['module']['slug'] = 'tienda_acciones';

    return $ir;
}

function accModulo(): ModuloIr
{
    return estadoModulo(accRenombrar(...));
}

function accForma(): FormaDeEstado
{
    return estadoForma(accRenombrar(...));
}

/**
 * Operaciones y consultas de «tienda» con los programas de `ACC_PROGRAMAS`; `cancel` exige step-up MFA.
 *
 * @return array{0: list<array<string, mixed>>, 1: list<array<string, mixed>>}
 */
function accIr(): array
{
    $ir = estadoArreglo('sistema.ir.json');
    $programas = json_decode(ACC_PROGRAMAS, true, 512, JSON_THROW_ON_ERROR);
    $operaciones = [];
    foreach ($ir['operaciones'] as $operacion) {
        if (isset($programas['operaciones'][$operacion['id']])) {
            $operacion['programa'] = $programas['operaciones'][$operacion['id']];
        }
        if ($operacion['id'] === 'cancel') {
            $operacion['requiere_step_up_mfa'] = true;
        }
        $operaciones[] = $operacion;
    }
    $consultas = [];
    foreach ($ir['consultas'] as $consulta) {
        if (isset($programas['consultas'][$consulta['id']])) {
            $consulta['programa'] = $programas['consultas'][$consulta['id']];
        }
        $consultas[] = $consulta;
    }

    return [$operaciones, $consultas];
}

/**
 * @return array<string, mixed>
 */
function accOpciones(): array
{
    return ['campo_operacion' => 'type'];
}

/**
 * @param  list<ArchivoEmitido>  $archivos
 * @return array<string, string> ruta => contenido, en el orden recibido
 */
function accPorRuta(array $archivos): array
{
    $porRuta = [];
    foreach ($archivos as $archivo) {
        $porRuta[$archivo->ruta] = $archivo->contenido;
    }

    return $porRuta;
}

/**
 * Escribe un módulo emitido en `$dir` y carga sus clases: primero los runtimes, después lo generado.
 *
 * @param  list<ArchivoEmitido>  $archivos
 */
function accEscribirYCargar(string $dir, array $archivos, string $studly): void
{
    foreach ($archivos as $archivo) {
        $ruta = $dir.'/'.$archivo->ruta;
        if (! is_dir(dirname($ruta))) {
            mkdir(dirname($ruta), 0700, true);
        }
        file_put_contents($ruta, $archivo->contenido);
    }
    $carpetas = ['Traduccion/Estado', 'Traduccion/Expresiones', 'Traduccion/Operaciones', 'Traduccion/Programas', 'Traduccion/Acciones', 'Acciones', 'Consultas', 'Puertos'];
    foreach ($carpetas as $carpeta) {
        foreach (glob("{$dir}/app/Modulos/{$studly}/{$carpeta}/*.php") ?: [] as $php) {
            require_once $php;
        }
    }
    $verificador = "{$dir}/tests/Feature/Modulos/{$studly}/Traduccion/VerificadorDeDorados.php";
    if (is_file($verificador)) {
        require_once $verificador;
    }
}

/** Emite el módulo `tienda_acciones` entero en un temporal y carga sus clases una sola vez por proceso. */
function accInstalar(): string
{
    static $dir = null;
    if ($dir === null) {
        $dir = sys_get_temp_dir().'/traductor-acciones-r2-'.bin2hex(random_bytes(6));
        [$operaciones, $consultas] = accIr();
        $archivos = [
            ...EmisoresDeDatos::predeterminados()->emitir(accModulo()),
            ...(new EstadoEmitter)->emitir(accForma()),
            ...(new ProgramasEmitter)->emitir('tienda_acciones', $operaciones, $consultas),
            ...(new AccionesEmitter)->emitir(accModulo(), $operaciones, $consultas, accOpciones()),
        ];
        accEscribirYCargar($dir, $archivos, 'TiendaAcciones');
    }

    return $dir;
}

/** sqlite en memoria con las tablas del módulo recién migradas. */
function accBase(): void
{
    config([
        'database.connections.acciones_sqlite' => ['driver' => 'sqlite', 'database' => ':memory:', 'prefix' => '', 'foreign_key_constraints' => true],
        'database.default' => 'acciones_sqlite',
    ]);
    $migraciones = glob(accInstalar().'/database/migrations/*.php') ?: [];
    sort($migraciones);
    foreach ($migraciones as $migracion) {
        (require $migracion)->up();
    }
}

function accCandados(): LockProvider
{
    $almacen = Cache::store('array')->getStore();
    if (! $almacen instanceof LockProvider) {
        throw new LogicException('El almacén de caché de pruebas no da candados.');
    }

    return $almacen;
}

/** @return array<string, mixed> */
function accEsquema(): array
{
    return constant(ACC_ESPACIO.'Traduccion\\Estado\\EsquemaDeEstado::ESQUEMA');
}

function accCargar(stdClass $estado): void
{
    $cargador = ACC_ESPACIO.'Traduccion\\Estado\\Cargador';
    (new $cargador(DB::connection(), accEsquema()))->cargar($estado);
}

/** El canon de lo que hay en las tablas. */
function accEnTablas(): string
{
    $proyector = ACC_ESPACIO.'Traduccion\\Estado\\Proyector';

    return accCanon((new $proyector(DB::connection(), accEsquema()))->proyectar());
}

function accCanon(stdClass $estado): string
{
    $canon = ACC_ESPACIO.'Traduccion\\Estado\\Canon';

    return $canon::de($estado, accEsquema());
}

function accMotor(int $espera = 10): object
{
    $catalogo = ACC_ESPACIO.'Traduccion\\Acciones\\Catalogo';

    // `true`: el candado de pruebas es un ArrayStore, que el motor solo acepta con $soloPruebas.
    return $catalogo::motor(DB::connection(), accCandados(), $espera, true);
}

/**
 * Un entorno con el reloj de los dorados de la tienda y los ids dados.
 *
 * @param  list<string>  $ids
 */
function accEntorno(array $ids = [], bool $conUsuario = true): object
{
    $entorno = ACC_ESPACIO.'Traduccion\\Acciones\\Entorno';
    $reloj = ACC_ESPACIO.'Traduccion\\Acciones\\RelojFijo';
    $lista = ACC_ESPACIO.'Traduccion\\Acciones\\IdsDeLista';

    return new $entorno(new $reloj('2026-01-01T12:00:00.000Z'), new $lista($ids), $conUsuario ? new AccUsuario : null, null);
}

/** Permite toda habilidad en este test (los `Gate::before` del scaffold devuelven null para `AccUsuario`). */
function accPermitir(): void
{
    Gate::before(static fn (): bool => true);
}

/**
 * @return list<string>
 */
function accLineasDeDorados(): array
{
    return file(ESTADO_FIX.'/dorados.jsonl', FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES) ?: [];
}

/** El dorado número `$i` de la tienda, recién decodificado (cada llamada da una copia). */
function accDorado(int $i): stdClass
{
    return json_decode(accLineasDeDorados()[$i], false, 512, JSON_THROW_ON_ERROR);
}

/**
 * @return list<stdClass>
 */
function accDorados(): array
{
    return array_map(static fn (string $linea): stdClass => json_decode($linea, false, 512, JSON_THROW_ON_ERROR), accLineasDeDorados());
}

/** El verificador de dorados emitido para la tienda, con todo permitido. */
function accVerificador(): object
{
    accPermitir();
    Gate::define('step-up-mfa', static fn (): bool => true);
    $catalogo = ACC_ESPACIO.'Traduccion\\Acciones\\Catalogo';
    $motor = accMotor();
    $verificador = 'Tests\\Feature\\Modulos\\TiendaAcciones\\Traduccion\\VerificadorDeDorados';

    return new $verificador(
        DB::connection(),
        accEsquema(),
        static fn (string $id): object => $catalogo::accion($id, $motor),
        static fn (string $id): object => $catalogo::consulta($id, $motor),
        new AccUsuario,
    );
}
```

`tests/Generador/Traductor/Acciones/AccionesEmitterTest.php` (completo):

```php
<?php

declare(strict_types=1);

use App\Modulos\TiendaAcciones\Traduccion\Acciones\Catalogo;
use Generador\Importador\Emisor\ErrorDeEmision;
use Generador\Importador\Ir\ModuloIr;
use Generador\Importador\Ir\ValidadorIr;
use Generador\Traductor\Emisor\AccionesEmitter;
use Symfony\Component\Process\Process;

require_once __DIR__.'/apoyo.php';

const ACC_RUNTIME = __DIR__.'/../../../../generador/Traductor/Acciones/Runtime';

const ACC_RUTAS_NUCLEO = [
    'app/Modulos/TiendaAcciones/Acciones/AccionAddItem.php',
    'app/Modulos/TiendaAcciones/Acciones/AccionCancel.php',
    'app/Modulos/TiendaAcciones/Acciones/AccionNote.php',
    'app/Modulos/TiendaAcciones/Acciones/AccionPay.php',
    'app/Modulos/TiendaAcciones/Consultas/ConsultaLabel.php',
    'app/Modulos/TiendaAcciones/Consultas/ConsultaOpenOrders.php',
    'app/Modulos/TiendaAcciones/Consultas/ConsultaRatio.php',
    'app/Modulos/TiendaAcciones/Consultas/ConsultaTotalOf.php',
    'app/Modulos/TiendaAcciones/Traduccion/Acciones/Accion.php',
    'app/Modulos/TiendaAcciones/Traduccion/Acciones/Catalogo.php',
    'app/Modulos/TiendaAcciones/Traduccion/Acciones/Consulta.php',
    'app/Modulos/TiendaAcciones/Traduccion/Acciones/Entorno.php',
    'app/Modulos/TiendaAcciones/Traduccion/Acciones/GeneradorDeIds.php',
    'app/Modulos/TiendaAcciones/Traduccion/Acciones/IdsDeLista.php',
    'app/Modulos/TiendaAcciones/Traduccion/Acciones/IdsUuid.php',
    'app/Modulos/TiendaAcciones/Traduccion/Acciones/Motor.php',
    'app/Modulos/TiendaAcciones/Traduccion/Acciones/NoTraducida.php',
    'app/Modulos/TiendaAcciones/Traduccion/Acciones/Reloj.php',
    'app/Modulos/TiendaAcciones/Traduccion/Acciones/RelojDelSistema.php',
    'app/Modulos/TiendaAcciones/Traduccion/Acciones/RelojFijo.php',
    'app/Modulos/TiendaAcciones/Traduccion/Acciones/ResultadoDeOperacion.php',
];

/**
 * @return array<string, string>
 */
function accNucleo(): array
{
    [$operaciones, $consultas] = accIr();

    return accPorRuta((new AccionesEmitter)->emitir(accModulo(), $operaciones, $consultas, ['campo_operacion' => 'type']));
}

/** Una operación mínima válida con el id y el nombre original dados. */
function accOperacionSuelta(string $id, ?string $nombreOriginal = null): array
{
    $operacion = accIr()[0][3];
    $operacion['id'] = $id;
    if ($nombreOriginal !== null) {
        $operacion['nombre_original'] = $nombreOriginal;
    }

    return $operacion;
}

it('emite el runtime, el catálogo y una clase por operación y por consulta, ordenados y deterministas', function (): void {
    $archivos = accNucleo();
    $otra = accNucleo();

    expect(array_keys($archivos))->toBe(ACC_RUTAS_NUCLEO);
    foreach ($archivos as $ruta => $contenido) {
        $espacio = 'App\\Modulos\\TiendaAcciones\\'.str_replace('/', '\\', substr(dirname($ruta), strlen('app/Modulos/TiendaAcciones/')));
        expect($contenido)->toBe($otra[$ruta])
            ->and($contenido)->toContain("declare(strict_types=1);\n\nnamespace {$espacio};\n")
            ->and($contenido)->not->toContain('Generador\\');
    }
});

it('cada archivo emitido pasa php -l', function (): void {
    $dir = accInstalar();
    $rutas = [];
    foreach (['Acciones', 'Consultas', 'Traduccion/Acciones'] as $carpeta) {
        $rutas = [...$rutas, ...(glob("{$dir}/app/Modulos/TiendaAcciones/{$carpeta}/*.php") ?: [])];
    }

    expect(count($rutas))->toBeGreaterThanOrEqual(21);
    foreach ($rutas as $ruta) {
        $proceso = new Process([PHP_BINARY, '-l', $ruta]);
        $proceso->run();
        expect($proceso->getExitCode())->toBe(0, $proceso->getOutput().$proceso->getErrorOutput());
    }
});

it('el runtime de acciones solo usa los otros runtimes y lo imprescindible de Laravel', function (): void {
    $archivos = glob(ACC_RUNTIME.'/*.php') ?: [];
    $nombres = array_map(static fn (string $r): string => basename($r), $archivos);
    sort($nombres);
    expect($nombres)->toBe([
        'Accion.php', 'Consulta.php', 'Entorno.php', 'GeneradorDeIds.php', 'IdsDeLista.php', 'IdsUuid.php', 'Motor.php',
        'NoTraducida.php', 'Reloj.php', 'RelojDelSistema.php', 'RelojFijo.php', 'ResultadoDeOperacion.php',
    ]);

    $permitidos = [
        'Generador\\Traductor\\Estado\\Runtime\\Cargador',
        'Generador\\Traductor\\Estado\\Runtime\\Proyector',
        'Generador\\Traductor\\Programas\\Runtime\\Ejecutor',
        'Generador\\Traductor\\Programas\\Runtime\\ErrorDePrograma',
        'Generador\\Traductor\\Programas\\Runtime\\IdsAgotados',
        'Generador\\Traductor\\Programas\\Runtime\\RechazoDeDominio',
        'Illuminate\\Auth\\Access\\AuthorizationException',
        'Illuminate\\Cache\\ArrayStore',
        'Illuminate\\Cache\\NullStore',
        'Illuminate\\Contracts\\Auth\\Authenticatable',
        'Illuminate\\Contracts\\Cache\\LockProvider',
        'Illuminate\\Database\\ConnectionInterface',
        'Illuminate\\Support\\Facades\\Gate',
        'Illuminate\\Support\\Str',
    ];
    foreach ($archivos as $ruta) {
        $codigo = (string) file_get_contents($ruta);
        preg_match_all('/^use\s+([^;]+);/m', $codigo, $usos);
        expect($codigo)->toContain("declare(strict_types=1);\n\nnamespace Generador\\Traductor\\Acciones\\Runtime;\n")
            ->and(array_diff($usos[1], $permitidos))->toBe([], basename($ruta));
        $prohibidos = [];
        foreach (token_get_all($codigo) as $token) {
            if (is_array($token) && in_array($token[0], [T_EVAL, T_INCLUDE, T_INCLUDE_ONCE, T_REQUIRE, T_REQUIRE_ONCE, T_GLOBAL, T_ECHO, T_PRINT, T_EXIT], true)) {
                $prohibidos[] = $token[1];
            }
            if (is_array($token) && in_array($token[0], [T_STRING, T_NAME_FULLY_QUALIFIED, T_NAME_QUALIFIED], true)
                && preg_match('/^\\\\?(exec|shell_exec|system|passthru|proc_open|popen|fopen|file|file_get_contents|file_put_contents|unlink|curl_\w+|unserialize|call_user_func|call_user_func_array|extract|getenv|env|Reflection\w*|DB|Http|Storage)$/i', $token[1]) === 1) {
                $prohibidos[] = $token[1];
            }
        }
        expect($prohibidos)->toBe([], basename($ruta));
    }
});

it('el catálogo lista operaciones y consultas en el orden del IR con su habilidad, su MFA, su tipo y si están traducidas', function (): void {
    accInstalar();

    expect(Catalogo::CATALOGO)->toBe([
        'slug' => 'tienda_acciones',
        'campo_operacion' => 'type',
        'operaciones' => [
            'pay' => ['habilidad' => 'operar_tienda_acciones_pay', 'mfa' => false, 'tipo' => 'pay', 'traducida' => true],
            'add_item' => ['habilidad' => 'operar_tienda_acciones_add_item', 'mfa' => false, 'tipo' => 'addItem', 'traducida' => true],
            'cancel' => ['habilidad' => 'operar_tienda_acciones_cancel', 'mfa' => true, 'tipo' => 'cancel', 'traducida' => true],
            'note' => ['habilidad' => 'operar_tienda_acciones_note', 'mfa' => false, 'tipo' => 'note', 'traducida' => false],
        ],
        'consultas' => [
            'total_of' => ['habilidad' => 'consultar_tienda_acciones_total_of', 'traducida' => true],
            'open_orders' => ['habilidad' => 'consultar_tienda_acciones_open_orders', 'traducida' => true],
            'ratio' => ['habilidad' => 'consultar_tienda_acciones_ratio', 'traducida' => true],
            'label' => ['habilidad' => 'consultar_tienda_acciones_label', 'traducida' => false],
        ],
    ]);
});

it('una acción traducida solo delega en el motor y un hueco solo lanza la excepción tipada', function (): void {
    $archivos = accNucleo();
    $pay = $archivos['app/Modulos/TiendaAcciones/Acciones/AccionPay.php'];
    $note = $archivos['app/Modulos/TiendaAcciones/Acciones/AccionNote.php'];
    $ratio = $archivos['app/Modulos/TiendaAcciones/Consultas/ConsultaRatio.php'];
    $label = $archivos['app/Modulos/TiendaAcciones/Consultas/ConsultaLabel.php'];

    expect($pay)->toContain('final class AccionPay implements Accion')
        ->and($pay)->toContain("public const string OPERACION = 'pay';")
        ->and($pay)->toContain('return $this->motor->operar(self::OPERACION, $entrada, $entorno);')
        ->and($note)->toContain('final class AccionNote implements Accion')
        ->and($note)->toContain("throw new NoTraducida('operacion', self::OPERACION);")
        ->and($note)->toContain('Sin traducción demostrada')
        ->and($note)->not->toContain('Motor')
        ->and($ratio)->toContain('final class ConsultaRatio implements Consulta')
        ->and($ratio)->toContain('return $this->motor->consultar(self::CONSULTA, $args, $entorno);')
        ->and($label)->toContain("throw new NoTraducida('consulta', self::CONSULTA);")
        ->and($label)->not->toContain('Motor');
});

it('dice qué nodos quedan traducidos y un programa que no compila es un hueco, no una acción', function (): void {
    [$operaciones, $consultas] = accIr();

    expect(AccionesEmitter::analizar($operaciones, $consultas))->toBe([
        'operaciones/pay/accion' => 'traducida',
        'operaciones/add_item/accion' => 'traducida',
        'operaciones/cancel/accion' => 'traducida',
        'operaciones/note/accion' => 'no_traducida',
        'consultas/total_of/consulta' => 'traducida',
        'consultas/open_orders/consulta' => 'traducida',
        'consultas/ratio/consulta' => 'traducida',
        'consultas/label/consulta' => 'no_traducida',
    ]);

    $operaciones[2]['programa'] = [['op' => 'definir', 'nombre' => 'estado', 'valor' => '1']];
    $rota = accPorRuta((new AccionesEmitter)->emitir(accModulo(), $operaciones, $consultas, ['campo_operacion' => 'type']));

    expect(AccionesEmitter::analizar($operaciones, $consultas)['operaciones/cancel/accion'])->toBe('no_traducida')
        ->and($rota['app/Modulos/TiendaAcciones/Acciones/AccionCancel.php'])->toContain("throw new NoTraducida('operacion', self::OPERACION);")
        ->and($rota['app/Modulos/TiendaAcciones/Traduccion/Acciones/Catalogo.php'])->toContain("'cancel' => new AccionCancel,");
});

it('no emite acciones para un módulo con clave de tenant: el cargador borraría a los demás', function (): void {
    $ir = json_decode((string) file_get_contents(base_path('tests/Generador/fixtures/ir/validos/veterinaria.json')), true, 512, JSON_THROW_ON_ERROR);
    $modulo = ModuloIr::desdeArray($ir, ValidadorIr::delScaffold(base_path()));

    expect(fn () => (new AccionesEmitter)->emitir($modulo, [], [], []))->toThrow(ErrorDeEmision::class, 'tenant');
});

it('un id hostil nunca llega a un nombre de clase y dos ids no pueden dar la misma clase', function (): void {
    // Se arma por partes para que ningún escáner lo lea como una llamada.
    $hostil = "x'; sys".'tem('."'id'); //";
    [, $consultas] = accIr();
    $emitir = static fn (array $operaciones, array $opciones = []): array => (new AccionesEmitter)->emitir(accModulo(), $operaciones, $consultas, $opciones);

    expect(fn () => $emitir([accOperacionSuelta($hostil)]))->toThrow(InvalidArgumentException::class)
        ->and(fn () => $emitir([accOperacionSuelta('a_b'), accOperacionSuelta('a__b')]))->toThrow(ErrorDeEmision::class)
        ->and(fn () => $emitir([accOperacionSuelta('nota')], ['campo_operacion' => $hostil]))->toThrow(ErrorDeEmision::class)
        ->and(fn () => $emitir([accOperacionSuelta('nota')], ['inventada' => true]))->toThrow(ErrorDeEmision::class);
});

it('un nombre original hostil viaja como dato y el catálogo sigue siendo PHP válido', function (): void {
    $hostil = "a'.sys".'tem('."'id').'";
    [, $consultas] = accIr();
    $archivos = accPorRuta((new AccionesEmitter)->emitir(accModulo(), [accOperacionSuelta('nota', $hostil)], $consultas, ['campo_operacion' => 'type']));
    $catalogo = $archivos['app/Modulos/TiendaAcciones/Traduccion/Acciones/Catalogo.php'];
    $tmp = sys_get_temp_dir().'/traductor-acciones-r2-hostil-'.bin2hex(random_bytes(6)).'.php';
    file_put_contents($tmp, $catalogo);
    $lint = new Process([PHP_BINARY, '-l', $tmp]);
    $lint->run();
    unlink($tmp);

    expect($lint->getExitCode())->toBe(0, $lint->getOutput().$lint->getErrorOutput())
        ->and($catalogo)->toContain("'tipo' => ".var_export($hostil, true))
        ->and($catalogo)->not->toContain('"');
});
```

`tests/Generador/Traductor/Acciones/MotorTest.php` (completo):

```php
<?php

declare(strict_types=1);

use App\Modulos\TiendaAcciones\Acciones\AccionPay;
use App\Modulos\TiendaAcciones\Traduccion\Acciones\Accion;
use App\Modulos\TiendaAcciones\Traduccion\Acciones\Catalogo;
use App\Modulos\TiendaAcciones\Traduccion\Acciones\Entorno;
use App\Modulos\TiendaAcciones\Traduccion\Acciones\IdsDeLista;
use App\Modulos\TiendaAcciones\Traduccion\Acciones\IdsUuid;
use App\Modulos\TiendaAcciones\Traduccion\Acciones\Motor;
use App\Modulos\TiendaAcciones\Traduccion\Acciones\NoTraducida;
use App\Modulos\TiendaAcciones\Traduccion\Acciones\RelojDelSistema;
use App\Modulos\TiendaAcciones\Traduccion\Acciones\RelojFijo;
use App\Modulos\TiendaAcciones\Traduccion\Acciones\ResultadoDeOperacion;
use App\Modulos\TiendaAcciones\Traduccion\Estado\ErrorDeEstado;
use App\Modulos\TiendaAcciones\Traduccion\Programas\IdsAgotados;
use App\Modulos\TiendaAcciones\Traduccion\Programas\Programas;
use App\Modulos\TiendaAcciones\Traduccion\Programas\RechazoDeDominio;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Cache\NullStore;
use Illuminate\Contracts\Cache\LockProvider;
use Illuminate\Contracts\Cache\LockTimeoutException;
use Illuminate\Database\Query\Grammars\MySqlGrammar;
use Illuminate\Database\QueryException;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Gate;

require_once __DIR__.'/apoyo.php';

const ACC_PAGO = ['id' => 'o1', 'amount' => 2400, 'requestId' => 'r-0003'];

const ACC_UUID = '/^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/';

beforeEach(function (): void {
    accBase();
    accCargar(estadoCopia('d.pay.feliz#inicial'));
});

afterEach(function (): void {
    DB::purge('acciones_sqlite');
});

it('una acción aceptada persiste en las tablas el estado que dejó el original', function (): void {
    accPermitir();
    $accion = Catalogo::accion('pay', accMotor());
    $resultado = $accion->ejecutar(ACC_PAGO, accEntorno());

    expect($accion)->toBeInstanceOf(AccionPay::class)
        ->and($accion)->toBeInstanceOf(Accion::class)
        ->and(AccionPay::OPERACION)->toBe('pay')
        ->and($resultado)->toBeInstanceOf(ResultadoDeOperacion::class)
        ->and($resultado->operacion)->toBe('pay')
        ->and($resultado->idsConsumidos)->toBe(0)
        ->and(accEnTablas())->toBe(accCanon(estadoCopia('d.pay.feliz#final')));
});

it('usa el reloj y los ids inyectados', function (): void {
    accPermitir();
    $resultado = Catalogo::accion('add_item', accMotor())->ejecutar(
        ['name' => 'Leche', 'price' => 990, 'requestId' => 'r-0006'],
        accEntorno(['00000000-0000-4000-8000-000000000001']),
    );

    expect($resultado->idsConsumidos)->toBe(1)
        ->and(accEnTablas())->toBe(accCanon(estadoCopia('d.add_item.feliz#final')));
});

it('con el entorno del sistema escribe un uuid nuevo y un instante sin milisegundos', function (): void {
    accPermitir();
    $entorno = Entorno::delSistema(new AccUsuario);
    Catalogo::accion('add_item', accMotor())->ejecutar(['name' => 'Leche', 'price' => 990, 'requestId' => 'r-0006'], $entorno);
    $ids = DB::table('tienda_items')->orderBy('id')->pluck('id')->all();
    $nuevos = array_values(array_diff($ids, ['i1', 'i2']));

    expect($entorno->reloj)->toBeInstanceOf(RelojDelSistema::class)
        ->and($entorno->reloj->ahora())->toMatch('/^\d{4}-\d\d-\d\dT\d\d:\d\d:\d\d\.000Z$/')
        ->and($entorno->ids)->toBeInstanceOf(IdsUuid::class)
        ->and($entorno->actor)->toBeNull()
        ->and($nuevos)->toHaveCount(1)
        ->and($nuevos[0])->toMatch(ACC_UUID)
        ->and($entorno->ids->siguiente())->not->toBe($entorno->ids->siguiente());
});

it('un reloj fijo rechaza lo que las tablas no guardan y una lista de ids agotada no inventa', function (): void {
    expect(fn () => new RelojFijo('2026-01-01T12:00:00.123Z'))->toThrow(InvalidArgumentException::class, 'Instante inválido.')
        ->and(fn () => new RelojFijo('ayer'))->toThrow(InvalidArgumentException::class)
        ->and((new RelojFijo('2026-01-01T12:00:00.000Z'))->ahora())->toBe('2026-01-01T12:00:00.000Z')
        ->and((new IdsDeLista(['a']))->siguiente())->toBe('a')
        ->and(fn () => (new IdsDeLista([]))->siguiente())->toThrow(IdsAgotados::class);
});

it('un rechazo del dominio lanza el mensaje del original y no escribe nada', function (): void {
    accPermitir();
    $antes = accEnTablas();

    expect(fn () => Catalogo::accion('pay', accMotor())->ejecutar(['id' => 'zz', 'amount' => 'abc', 'requestId' => 'r-0005'], accEntorno()))
        ->toThrow(RechazoDeDominio::class, 'Pedido inexistente')
        ->and(accEnTablas())->toBe($antes);
});

it('la idempotencia es la del original: repetir no cambia nada y un repetido con carga inválida se acepta', function (): void {
    accPermitir();
    $accion = Catalogo::accion('pay', accMotor());
    $accion->ejecutar(ACC_PAGO, accEntorno());
    $despues = accEnTablas();
    $accion->ejecutar(ACC_PAGO, accEntorno());
    $resultado = $accion->ejecutar(['id' => 'zz', 'amount' => 'abc', 'requestId' => 'r-0003'], accEntorno());

    expect($resultado)->toBeInstanceOf(ResultadoDeOperacion::class)
        ->and(accEnTablas())->toBe($despues)
        ->and($despues)->toBe(accCanon(estadoCopia('d.pay.feliz#final')));
});

it('una operación sin programa lanza la excepción tipada y no toca las tablas', function (): void {
    accPermitir();
    $antes = accEnTablas();
    $error = null;
    try {
        Catalogo::accion('note', accMotor())->ejecutar(['data' => ['a' => 1], 'requestId' => 'r-0010'], accEntorno());
    } catch (NoTraducida $e) {
        $error = $e;
    }

    expect($error)->toBeInstanceOf(NoTraducida::class)
        ->and($error?->tipo)->toBe('operacion')
        ->and($error?->id)->toBe('note')
        ->and(fn () => accMotor()->operar('note', [], accEntorno()))->toThrow(NoTraducida::class)
        ->and(accEnTablas())->toBe($antes);
});

it('una operación o una consulta que el IR no tiene es un error de uso', function (): void {
    accPermitir();

    expect(fn () => Catalogo::accion('nope', accMotor()))->toThrow(InvalidArgumentException::class, 'Operación desconocida.')
        ->and(fn () => accMotor()->operar('nope', [], accEntorno()))->toThrow(InvalidArgumentException::class, 'Operación desconocida.')
        ->and(fn () => Catalogo::consulta('nope', accMotor()))->toThrow(InvalidArgumentException::class, 'Consulta desconocida.')
        ->and(fn () => accMotor()->consultar('nope', [], accEntorno()))->toThrow(InvalidArgumentException::class, 'Consulta desconocida.');
});

it('sin la habilidad de la operación nadie opera, y sin usuario tampoco', function (): void {
    $antes = accEnTablas();
    expect(fn () => Catalogo::accion('pay', accMotor())->ejecutar(ACC_PAGO, accEntorno()))
        ->toThrow(AuthorizationException::class, 'No tienes permiso para esta acción.')
        ->and(accEnTablas())->toBe($antes);

    Gate::define('operar_tienda_acciones_pay', static fn (): bool => true);
    expect(fn () => Catalogo::accion('add_item', accMotor())->ejecutar(['name' => 'Leche', 'price' => 990, 'requestId' => 'r-0006'], accEntorno(['id-1'])))
        ->toThrow(AuthorizationException::class)
        ->and(fn () => Catalogo::accion('pay', accMotor())->ejecutar(ACC_PAGO, accEntorno([], false)))
        ->toThrow(AuthorizationException::class)
        ->and(accEnTablas())->toBe($antes);

    Catalogo::accion('pay', accMotor())->ejecutar(ACC_PAGO, accEntorno());
    expect(accEnTablas())->toBe(accCanon(estadoCopia('d.pay.feliz#final')));
});

it('una operación con step-up MFA no corre sin la verificación reforzada', function (): void {
    accPermitir();
    $antes = accEnTablas();
    $cancelar = static fn () => Catalogo::accion('cancel', accMotor())->ejecutar(['id' => 'o2', 'requestId' => 'r-0007'], accEntorno());

    expect($cancelar)->toThrow(AuthorizationException::class, 'step-up MFA')
        ->and(accEnTablas())->toBe($antes);

    Gate::define('step-up-mfa', static fn (): bool => false);
    expect($cancelar)->toThrow(AuthorizationException::class, 'step-up MFA');

    Gate::define('step-up-mfa', static fn (): bool => true);
    $cancelar();
    expect(DB::table('tienda_orders')->where('id', 'o2')->value('status'))->toBe('cancelled');
});

it('quien llama no elige el tipo de la operación: lo impone la acción', function (): void {
    accPermitir();
    Gate::define('step-up-mfa', static fn (): bool => true);

    expect(fn () => Catalogo::accion('cancel', accMotor())->ejecutar(['id' => 'zz', 'requestId' => 'r-0008', 'type' => 'pay'], accEntorno()))
        ->toThrow(RechazoDeDominio::class, 'Pedido inexistente en cancel');
});

it('rechaza una entrada que no es un objeto o que es demasiado grande', function (): void {
    accPermitir();
    $accion = Catalogo::accion('pay', accMotor());

    expect(fn () => $accion->ejecutar([1, 2], accEntorno()))->toThrow(InvalidArgumentException::class, 'Entrada inválida.')
        ->and(fn () => $accion->ejecutar(['x' => NAN], accEntorno()))->toThrow(InvalidArgumentException::class, 'Entrada inválida.')
        ->and(fn () => $accion->ejecutar(['id' => 'o1', 'requestId' => 'r-0003', 'relleno' => str_repeat('a', 300000)], accEntorno()))
        ->toThrow(InvalidArgumentException::class, 'Entrada demasiado grande.');
    $objeto = new stdClass;
    $objeto->id = 'o1';
    $objeto->requestId = 'r-0003';
    $accion->ejecutar($objeto, accEntorno());

    expect(accEnTablas())->toBe(accCanon(estadoCopia('d.pay.feliz#final')));
});

it('si el programa deja un estado que las tablas no admiten, no queda nada escrito', function (): void {
    accPermitir();
    $antes = accEnTablas();
    $error = null;
    try {
        Catalogo::accion('add_item', accMotor())->ejecutar(['name' => 'Leche', 'price' => 'abc', 'requestId' => 'r-0006'], accEntorno(['id-1']));
    } catch (ErrorDeEstado $e) {
        $error = $e;
    }

    expect($error)->toBeInstanceOf(ErrorDeEstado::class)
        ->and($error?->codigo)->toBe('tipo_invalido')
        ->and(accEnTablas())->toBe($antes);
});

it('una consulta lee el estado de las tablas y un hueco de consulta lanza la excepción tipada', function (): void {
    accPermitir();
    $motor = accMotor();
    $orden = estadoCopia('d.pay.feliz#inicial')->orders[0];
    $error = null;
    try {
        Catalogo::consulta('label', $motor)->ejecutar(['o1'], accEntorno());
    } catch (NoTraducida $e) {
        $error = $e;
    }

    expect(Catalogo::consulta('total_of', $motor)->ejecutar([$orden], accEntorno()))->toBe(2400)
        ->and(Catalogo::consulta('open_orders', $motor)->ejecutar([], accEntorno()))->toBe(['o1', 'o2'])
        ->and(Catalogo::consulta('ratio', $motor)->ejecutar([1, 2.5], accEntorno()))->toBe(0.4)
        ->and($error?->tipo)->toBe('consulta')
        ->and($error?->id)->toBe('label');
});

it('una consulta también exige su habilidad', function (): void {
    expect(fn () => Catalogo::consulta('open_orders', accMotor())->ejecutar([], accEntorno()))->toThrow(AuthorizationException::class);

    Gate::define('consultar_tienda_acciones_open_orders', static fn (): bool => true);
    expect(Catalogo::consulta('open_orders', accMotor())->ejecutar([], accEntorno()))->toBe(['o1', 'o2']);
});

it('las operaciones del módulo se serializan con un candado y sin él no se escribe', function (): void {
    accPermitir();
    $antes = accEnTablas();
    $candado = accCandados()->lock('traduccion:tienda_acciones:estado', 30);
    expect($candado->get())->toBeTrue();
    $accion = Catalogo::accion('pay', accMotor(0));

    expect(fn () => $accion->ejecutar(ACC_PAGO, accEntorno()))->toThrow(LockTimeoutException::class)
        ->and(accEnTablas())->toBe($antes);

    $candado->release();
    $accion->ejecutar(ACC_PAGO, accEntorno());
    expect(accEnTablas())->toBe(accCanon(estadoCopia('d.pay.feliz#final')));
});

/** Un motor de la tienda armado a mano, para los casos que el catálogo no expone. */
function accMotorSuelto(LockProvider $candados, bool $soloPruebas, ?Closure $cronometro = null): Motor
{
    return new Motor(DB::connection(), $candados, accEsquema(), Programas::operacion(...), Programas::consulta(...), Catalogo::CATALOGO, 0, $soloPruebas, $cronometro);
}

it('un candado en memoria solo se acepta en pruebas y uno nulo nunca: no serializan entre procesos', function (): void {
    expect(fn () => accMotorSuelto(accCandados(), false))->toThrow(InvalidArgumentException::class, 'solo para pruebas')
        ->and(fn () => Catalogo::motor(DB::connection(), accCandados()))->toThrow(InvalidArgumentException::class, 'solo para pruebas')
        ->and(fn () => accMotorSuelto(new NullStore, true))->toThrow(InvalidArgumentException::class, 'no bloquea')
        ->and(accMotorSuelto(accCandados(), true))->toBeInstanceOf(Motor::class);
});

it('dentro de la transacción bloquea primero la fila de la raíz (FOR UPDATE en MariaDB y PostgreSQL)', function (): void {
    accPermitir();
    $antes = accEnTablas();
    $sentencias = [];
    $bd = DB::connection();
    $bd->beforeExecuting(static function (string $sql) use (&$sentencias): void {
        $sentencias[] = $sql;
    });
    // La gramática de MySQL escribe el `for update` que la de sqlite omite; sqlite no lo entiende y la operación
    // falla justo ahí, dentro de la transacción.
    $bd->setQueryGrammar(new MySqlGrammar($bd));

    expect(fn () => Catalogo::accion('pay', accMotor())->ejecutar(ACC_PAGO, accEntorno()))->toThrow(QueryException::class);

    $bd->useDefaultQueryGrammar();
    expect($sentencias[0] ?? '')->toContain('`tienda_raiz`')
        ->and($sentencias[0] ?? '')->toEndWith('for update')
        ->and(accEnTablas())->toBe($antes);
});

it('si el candado vence antes de confirmar se revierte todo, y justo en el límite aún confirma', function (): void {
    accPermitir();
    $antes = accEnTablas();
    $limite = (float) (Motor::DURACION_DEL_CANDADO - Motor::MARGEN_DEL_CANDADO);
    $marcas = [0.0, $limite + 0.001, 0.0, $limite];
    $cronometro = static function () use (&$marcas): float {
        return array_shift($marcas) ?? 1000.0;
    };
    $motor = accMotorSuelto(accCandados(), true, $cronometro);

    expect(fn () => (new AccionPay($motor))->ejecutar(ACC_PAGO, accEntorno()))
        ->toThrow(RuntimeException::class, 'El candado del estado venció antes de confirmar')
        ->and(accEnTablas())->toBe($antes);

    $libre = accCandados()->lock('traduccion:tienda_acciones:estado', 30);
    expect($libre->get())->toBeTrue();
    $libre->release();

    (new AccionPay($motor))->ejecutar(ACC_PAGO, accEntorno());
    expect(accEnTablas())->toBe(accCanon(estadoCopia('d.pay.feliz#final')));
});

it('una consulta espera el mismo candado que las operaciones', function (): void {
    accPermitir();
    $candado = accCandados()->lock('traduccion:tienda_acciones:estado', 30);
    expect($candado->get())->toBeTrue();

    expect(fn () => Catalogo::consulta('open_orders', accMotor(0))->ejecutar([], accEntorno()))->toThrow(LockTimeoutException::class);

    $candado->release();
    expect(Catalogo::consulta('open_orders', accMotor(0))->ejecutar([], accEntorno()))->toBe(['o1', 'o2']);
});

it('el entorno del sistema toma el actor del usuario autenticado y no acepta un actor de texto libre', function (): void {
    $usuario = new AccUsuario;
    $usuario->id = 7;

    expect(Entorno::delSistema($usuario)->actor)->toBe('7')
        ->and(Entorno::delSistema(new AccUsuario)->actor)->toBeNull()
        ->and(Entorno::delSistema(null)->actor)->toBeNull()
        ->and((new ReflectionMethod(Entorno::class, 'delSistema'))->getNumberOfParameters())->toBe(1);
});

it('un super_admin pasa el Gate::before de Shield sin habilidad sembrada, pero el step-up MFA se le exige igual', function (): void {
    // Imita el `Gate::before` de Shield (FilamentShieldServiceProvider.php:56, `define_via_gate => true`).
    Gate::before(static fn (object $usuario): ?bool => method_exists($usuario, 'hasRole') && $usuario->hasRole('super_admin') ? true : null);
    $entorno = static fn (): Entorno => new Entorno(new RelojFijo('2026-01-01T12:00:00.000Z'), new IdsDeLista([]), new AccSuperAdmin, null);
    $antes = accEnTablas();

    expect(fn () => Catalogo::accion('cancel', accMotor())->ejecutar(['id' => 'o2', 'requestId' => 'r-0007'], $entorno()))
        ->toThrow(AuthorizationException::class, 'step-up MFA')
        ->and(accEnTablas())->toBe($antes);

    Catalogo::accion('pay', accMotor())->ejecutar(ACC_PAGO, $entorno());
    expect(accEnTablas())->toBe(accCanon(estadoCopia('d.pay.feliz#final')));
});

it('un fallo de la base en la última tabla revierte la operación entera: ninguna tabla queda a medias', function (): void {
    accPermitir();
    $antes = accEnTablas();
    // `tienda_raiz` es la última entidad del esquema: el cargador ya borró y rellenó las demás cuando falla.
    DB::statement("CREATE TRIGGER acc_falla_raiz BEFORE INSERT ON tienda_raiz BEGIN SELECT RAISE(ABORT, 'falla inyectada'); END");

    expect(fn () => Catalogo::accion('pay', accMotor())->ejecutar(ACC_PAGO, accEntorno()))->toThrow(QueryException::class, 'falla inyectada');

    DB::statement('DROP TRIGGER acc_falla_raiz');
    expect(accEnTablas())->toBe($antes)
        ->and(DB::table('tienda_raiz')->count())->toBe(1)
        ->and(DB::table('tienda_orders')->where('id', 'o1')->value('status'))->toBe('draft');
});

it('el candado queda libre tras un rechazo, una operación sin programa y un error de estado', function (): void {
    accPermitir();
    $intentos = [
        RechazoDeDominio::class => static fn () => Catalogo::accion('pay', accMotor())->ejecutar(['id' => 'zz', 'amount' => 'abc', 'requestId' => 'r-0005'], accEntorno()),
        NoTraducida::class => static fn () => accMotor()->operar('note', [], accEntorno()),
        ErrorDeEstado::class => static fn () => Catalogo::accion('add_item', accMotor())->ejecutar(['name' => 'Leche', 'price' => 'abc', 'requestId' => 'r-0006'], accEntorno(['id-1'])),
    ];
    foreach ($intentos as $clase => $intento) {
        expect($intento)->toThrow($clase);
        $candado = accCandados()->lock('traduccion:tienda_acciones:estado', 30);
        expect($candado->get())->toBeTrue('el candado quedó tomado tras '.$clase);
        $candado->release();
    }

    Catalogo::accion('pay', accMotor(0))->ejecutar(ACC_PAGO, accEntorno());
    expect(accEnTablas())->toBe(accCanon(estadoCopia('d.pay.feliz#final')));
});

it('la autorización va antes que la entrada y que el programa', function (): void {
    expect(fn () => Catalogo::accion('pay', accMotor())->ejecutar([1, 2], accEntorno()))->toThrow(AuthorizationException::class)
        ->and(fn () => Catalogo::accion('pay', accMotor())->ejecutar(['relleno' => str_repeat('a', 300000)], accEntorno()))->toThrow(AuthorizationException::class)
        ->and(fn () => accMotor()->operar('note', [], accEntorno()))->toThrow(AuthorizationException::class)
        ->and(fn () => accMotor()->consultar('label', [], accEntorno()))->toThrow(AuthorizationException::class);
});
```

```
bash $S/verificar.sh traductor-acciones-r2 3 --rojo '~/bin/carga-segura tr-acc-3 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Acciones/AccionesEmitterTest.php tests/Generador/Traductor/Acciones/MotorTest.php'
bash $S/verificar.sh traductor-acciones-r2 3 '~/bin/carga-segura tr-acc-3 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Acciones/AccionesEmitterTest.php tests/Generador/Traductor/Acciones/MotorTest.php'
bash $S/verificar.sh traductor-acciones-r2 3 '~/bin/carga-segura tr-acc-3 -- ./vendor/bin/phpstan analyse -c .superpowers/minimax/traductor-acciones-r2/phpstan-carril.neon --memory-limit=1G generador/Traductor/Acciones generador/Traductor/Emisor/AccionesEmitter.php generador/Traductor/Programas/Runtime/Ejecutor.php'
```

Rojo: todo falla (no existe `AccionesEmitter`). Verde: 9 casos del emisor y 25 del motor; PHPStan sobre las rutas del
carril `[OK] No errors`. La suite `tests/Generador/Traductor` entera y el PHPStan completo los corre el CI («Evidencia de CI»).

Commit: `feat(traductor): una acción por operación sobre las tablas, con su motor y su catálogo`.

## Tarea 4 — Puertos nulos de boleta y cobro, y tests de dorados emitidos

Código: `generador/Traductor/Acciones/Puertos/` (siete archivos, decisión 9),
`generador/Traductor/Acciones/Pruebas/VerificadorDeDorados.php` (decisión 10) y, en `AccionesEmitter`, las opciones
`puertos` y `dorados` (decisiones 1, 9 y 10). El verificador puede usar `file()` para leer el `.jsonl` que le pasa el
test; no recibe rutas de nadie más.

En `tests/Generador/Traductor/Acciones/apoyo.php`, **sustituir** la función `accOpciones()` por (único cambio):

```php
/**
 * @return array<string, mixed>
 */
function accOpciones(): array
{
    return [
        'campo_operacion' => 'type',
        'puertos' => ['documento_tributario', 'cobro_presencial'],
        'dorados' => accLineasDeDorados(),
    ];
}
```

`tests/Generador/Traductor/Acciones/PuertosTest.php` (completo):

```php
<?php

declare(strict_types=1);

use App\Modulos\TiendaAcciones\Puertos\CobroPresencial;
use App\Modulos\TiendaAcciones\Puertos\CobroPresencialNulo;
use App\Modulos\TiendaAcciones\Puertos\DocumentoTributarioDeVenta;
use App\Modulos\TiendaAcciones\Puertos\DocumentoTributarioNulo;
use App\Modulos\TiendaAcciones\Puertos\EstadoDePuerto;
use App\Modulos\TiendaAcciones\Puertos\IntentoDeCobro;
use App\Modulos\TiendaAcciones\Puertos\ResultadoDeCobro;
use Generador\Importador\Emisor\ErrorDeEmision;
use Generador\Traductor\Emisor\AccionesEmitter;

require_once __DIR__.'/apoyo.php';

const ACC_PUERTOS = __DIR__.'/../../../../generador/Traductor/Acciones/Puertos';

/**
 * @param  array<string, mixed>  $opciones
 * @return list<string> las rutas emitidas bajo `Puertos/`, sin el prefijo
 */
function accPuertosEmitidos(array $opciones): array
{
    [$operaciones, $consultas] = accIr();
    $prefijo = 'app/Modulos/TiendaAcciones/Puertos/';
    $rutas = [];
    foreach (array_keys(accPorRuta((new AccionesEmitter)->emitir(accModulo(), $operaciones, $consultas, $opciones))) as $ruta) {
        if (str_starts_with($ruta, $prefijo)) {
            $rutas[] = substr($ruta, strlen($prefijo));
        }
    }

    return $rutas;
}

it('emite cada puerto solo si se pide, con su implementación nula', function (): void {
    expect(accPuertosEmitidos(['campo_operacion' => 'type']))->toBe([])
        ->and(accPuertosEmitidos(['puertos' => ['documento_tributario']]))->toBe([
            'DocumentoTributarioDeVenta.php', 'DocumentoTributarioNulo.php', 'EstadoDePuerto.php',
        ])
        ->and(accPuertosEmitidos(['puertos' => ['cobro_presencial']]))->toBe([
            'CobroPresencial.php', 'CobroPresencialNulo.php', 'EstadoDePuerto.php', 'IntentoDeCobro.php', 'ResultadoDeCobro.php',
        ])
        ->and(accPuertosEmitidos(['puertos' => ['documento_tributario', 'cobro_presencial']]))->toBe([
            'CobroPresencial.php', 'CobroPresencialNulo.php', 'DocumentoTributarioDeVenta.php', 'DocumentoTributarioNulo.php',
            'EstadoDePuerto.php', 'IntentoDeCobro.php', 'ResultadoDeCobro.php',
        ])
        ->and(fn () => accPuertosEmitidos(['puertos' => ['terminal_magico']]))->toThrow(ErrorDeEmision::class);
});

it('el cobro presencial nulo responde pendiente y no guarda nada', function (): void {
    accInstalar();
    $puerto = new CobroPresencialNulo;
    $inicio = $puerto->iniciar(new IntentoDeCobro('pos_venta:v1:cobro:1', 12990, 'caja-1'));

    expect($puerto)->toBeInstanceOf(CobroPresencial::class)
        ->and($inicio)->toBeInstanceOf(ResultadoDeCobro::class)
        ->and($inicio->id)->toBe('pos_venta:v1:cobro:1')
        ->and($inicio->estado)->toBe(EstadoDePuerto::Pendiente)
        ->and($puerto->consultar('c-1')->id)->toBe('c-1')
        ->and($puerto->consultar('c-1')->estado)->toBe(EstadoDePuerto::Pendiente)
        ->and($puerto->anular('c-1', 'error de digitación')->estado)->toBe(EstadoDePuerto::Pendiente)
        ->and($puerto->devolver('c-1', 500, 'devolución parcial')->estado)->toBe(EstadoDePuerto::Pendiente)
        ->and(EstadoDePuerto::Pendiente->value)->toBe('pendiente')
        ->and(get_object_vars($puerto))->toBe([]);
});

it('un intento de cobro lleva pesos enteros positivos y una clave de idempotencia', function (): void {
    accInstalar();
    $intento = new IntentoDeCobro('pos_venta:v1:cobro:1', 1);

    expect($intento->montoEnPesos)->toBe(1)
        ->and($intento->terminal)->toBeNull()
        ->and(fn () => new IntentoDeCobro('pos_venta:v1:cobro:1', 0))->toThrow(InvalidArgumentException::class)
        ->and(fn () => new IntentoDeCobro('', 1000))->toThrow(InvalidArgumentException::class);
});

it('el documento tributario nulo no emite: responde pendiente', function (): void {
    accInstalar();
    $puerto = new DocumentoTributarioNulo;

    expect($puerto)->toBeInstanceOf(DocumentoTributarioDeVenta::class)
        ->and($puerto->solicitar('venta-1'))->toBe(EstadoDePuerto::Pendiente)
        ->and($puerto->anular('venta-1', 'venta anulada'))->toBe(EstadoDePuerto::Pendiente)
        ->and(get_object_vars($puerto))->toBe([]);
});

it('los puertos no importan nada, no salen a la red y dicen que su contrato está por confirmar', function (): void {
    $archivos = glob(ACC_PUERTOS.'/*.php') ?: [];
    expect(count($archivos))->toBe(7);
    foreach ($archivos as $ruta) {
        $codigo = (string) file_get_contents($ruta);
        $sesion = str_starts_with(basename($ruta), 'Documento') ? 'Por confirmar con la sesión de boleta' : 'Por confirmar con la sesión de';
        $prohibidos = [];
        foreach (token_get_all($codigo) as $token) {
            if (is_array($token) && in_array($token[0], [T_USE, T_EVAL, T_INCLUDE, T_INCLUDE_ONCE, T_REQUIRE, T_REQUIRE_ONCE, T_GLOBAL, T_ECHO, T_PRINT, T_EXIT, T_STATIC], true)) {
                $prohibidos[] = $token[1];
            }
            if (is_array($token) && in_array($token[0], [T_STRING, T_NAME_FULLY_QUALIFIED, T_NAME_QUALIFIED], true)
                && preg_match('/^\\\\?(curl_\w+|fopen|fsockopen|file|file_get_contents|file_put_contents|Http|Log|DB|Cache|Illuminate\w*)$/i', $token[1]) === 1) {
                $prohibidos[] = $token[1];
            }
        }
        expect($codigo)->toContain("declare(strict_types=1);\n\nnamespace Generador\\Traductor\\Acciones\\Puertos;\n")
            ->and($codigo)->toContain($sesion)
            ->and($prohibidos)->toBe([], basename($ruta));
    }
});

it('ninguna acción, consulta ni runtime llama a un puerto: el original no emite ni cobra', function (): void {
    [$operaciones, $consultas] = accIr();
    foreach (accPorRuta((new AccionesEmitter)->emitir(accModulo(), $operaciones, $consultas, accOpciones())) as $ruta => $contenido) {
        if (str_contains($ruta, '/Puertos/') || str_ends_with($ruta, '.jsonl')) {
            continue;
        }
        expect($contenido)->not->toContain('Puertos', $ruta)
            ->and($contenido)->not->toContain('CobroPresencial', $ruta)
            ->and($contenido)->not->toContain('DocumentoTributario', $ruta);
    }
});
```

`tests/Generador/Traductor/Acciones/VerificadorDeDoradosTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Generador\Importador\Emisor\ErrorDeEmision;
use Generador\Traductor\Emisor\AccionesEmitter;
use Illuminate\Support\Facades\DB;
use Symfony\Component\Process\Process;

require_once __DIR__.'/apoyo.php';

const ACC_PRUEBAS = 'tests/Feature/Modulos/TiendaAcciones/Traduccion/';

beforeEach(function (): void {
    accBase();
});

afterEach(function (): void {
    DB::purge('acciones_sqlite');
});

/**
 * @param  array<string, mixed>  $opciones
 * @return array<string, string> lo emitido bajo `tests/`
 */
function accPruebasEmitidas(array $opciones): array
{
    [$operaciones, $consultas] = accIr();
    $archivos = accPorRuta((new AccionesEmitter)->emitir(accModulo(), $operaciones, $consultas, $opciones));

    return array_filter($archivos, static fn (string $ruta): bool => str_starts_with($ruta, 'tests/'), ARRAY_FILTER_USE_KEY);
}

it('emite el verificador, el test y un archivo de dorados por nodo con las líneas del oráculo tal cual', function (): void {
    $pruebas = accPruebasEmitidas(accOpciones());
    $lineas = accLineasDeDorados();

    expect(array_keys($pruebas))->toBe([
        ACC_PRUEBAS.'DoradosTest.php',
        ACC_PRUEBAS.'VerificadorDeDorados.php',
        ACC_PRUEBAS.'dorados/consulta-label.jsonl',
        ACC_PRUEBAS.'dorados/consulta-open_orders.jsonl',
        ACC_PRUEBAS.'dorados/consulta-ratio.jsonl',
        ACC_PRUEBAS.'dorados/consulta-total_of.jsonl',
        ACC_PRUEBAS.'dorados/operacion-add_item.jsonl',
        ACC_PRUEBAS.'dorados/operacion-cancel.jsonl',
        ACC_PRUEBAS.'dorados/operacion-pay.jsonl',
    ])
        ->and($pruebas[ACC_PRUEBAS.'dorados/operacion-pay.jsonl'])->toBe($lineas[0]."\n".$lineas[1]."\n".$lineas[2]."\n")
        ->and($pruebas[ACC_PRUEBAS.'dorados/consulta-ratio.jsonl'])->toBe($lineas[7]."\n")
        ->and($pruebas[ACC_PRUEBAS.'VerificadorDeDorados.php'])->toContain("namespace Tests\\Feature\\Modulos\\TiendaAcciones\\Traduccion;\n")
        ->and($pruebas[ACC_PRUEBAS.'VerificadorDeDorados.php'])->not->toContain('Generador\\')
        ->and(accPruebasEmitidas(['campo_operacion' => 'type']))->toBe([]);
});

it('el test emitido recorre los dorados de cada nodo traducido y deja pendiente lo no demostrado', function (): void {
    $test = accPruebasEmitidas(accOpciones())[ACC_PRUEBAS.'DoradosTest.php'];
    $lint = new Process([PHP_BINARY, '-l', accInstalar().'/'.ACC_PRUEBAS.'DoradosTest.php']);
    $lint->run();

    expect($lint->getExitCode())->toBe(0, $lint->getOutput().$lint->getErrorOutput())
        ->and(substr_count($test, "\nit('"))->toBe(8)
        ->and(substr_count($test, ')->todo();'))->toBe(2)
        ->and($test)->toContain('uses(RefreshDatabase::class);')
        ->and($test)->toContain('function tiendaAccionesVerificador(): VerificadorDeDorados')
        ->and($test)->toContain('soloPruebas: true')
        ->and($test)->toContain("it('tienda_acciones: la operación pay reproduce sus 3 dorados', function (): void {")
        ->and($test)->toContain("__DIR__.'/dorados/operacion-pay.jsonl'")
        ->and($test)->toContain("it('tienda_acciones: la consulta ratio reproduce sus 1 dorados', function (): void {")
        ->and($test)->toContain("it('tienda_acciones: la operación note no está traducida')->todo();")
        ->and($test)->toContain("it('tienda_acciones: la consulta label no está traducida')->todo();")
        ->and($test)->not->toContain('Generador\\')
        ->and($test)->not->toContain('"');
});

it('un nodo traducido sin dorados queda pendiente: no está demostrado', function (): void {
    $pruebas = accPruebasEmitidas(['campo_operacion' => 'type', 'dorados' => []]);
    $test = $pruebas[ACC_PRUEBAS.'DoradosTest.php'];

    expect(array_keys($pruebas))->toBe([ACC_PRUEBAS.'DoradosTest.php', ACC_PRUEBAS.'VerificadorDeDorados.php'])
        ->and(substr_count($test, ')->todo();'))->toBe(8)
        ->and($test)->toContain("it('tienda_acciones: la operación pay no tiene dorados')->todo();")
        ->and($test)->toContain("it('tienda_acciones: la operación note no está traducida')->todo();");
});

it('una línea de dorado que no se entiende detiene la emisión', function (): void {
    $ajeno = json_encode(['id' => 'x', 'caso' => ['tipo' => 'operacion', 'operacion' => 'inexistente']], JSON_THROW_ON_ERROR);

    expect(fn () => accPruebasEmitidas(['dorados' => ['esto no es json']]))->toThrow(ErrorDeEmision::class)
        ->and(fn () => accPruebasEmitidas(['dorados' => ['{"id": "x"}']]))->toThrow(ErrorDeEmision::class)
        ->and(fn () => accPruebasEmitidas(['dorados' => [$ajeno]]))->toThrow(ErrorDeEmision::class);
});

it('mide los dorados de la tienda a través de las acciones y de las tablas', function (): void {
    $dorados = accDorados();
    $antes = json_encode($dorados, JSON_THROW_ON_ERROR | JSON_PRESERVE_ZERO_FRACTION);
    $medicion = accVerificador()->medir($dorados);

    expect($medicion['total'])->toBe(9)
        ->and($medicion['por_clase'])->toBe([
            'coincide' => 7, 'difiere' => 0, 'sin_programa' => 1, 'error_de_tipo' => 0, 'consulta' => 0,
            'ids_agotados' => 0, 'error_de_programa' => 0, 'error_de_estado' => 1, 'sin_operacion' => 0,
        ])
        ->and($medicion['por_nodo'])->toBe([
            'consultas/label' => ['sin_programa' => 1],
            'consultas/open_orders' => ['coincide' => 1],
            'consultas/ratio' => ['coincide' => 1],
            'consultas/total_of' => ['coincide' => 1],
            'operaciones/add_item' => ['coincide' => 1],
            'operaciones/cancel' => ['error_de_estado' => 1],
            'operaciones/pay' => ['coincide' => 3],
        ])
        ->and($medicion['no_coinciden'])->toBe([
            ['dorado' => 'd.cancel.feliz', 'tipo' => 'operacion', 'nombre' => 'cancel', 'clase' => 'error_de_estado', 'detalle' => 'inicial: clave_no_declarada'],
            ['dorado' => 'e.label.1', 'tipo' => 'consulta', 'nombre' => 'label', 'clase' => 'sin_programa', 'detalle' => null],
        ])
        ->and(count($medicion['casos']))->toBe(9)
        ->and(json_encode($dorados, JSON_THROW_ON_ERROR | JSON_PRESERVE_ZERO_FRACTION))->toBe($antes);
});

it('lee un archivo de dorados emitido', function (): void {
    $medicion = accVerificador()->archivo(accInstalar().'/'.ACC_PRUEBAS.'dorados/operacion-pay.jsonl');

    expect($medicion['total'])->toBe(3)
        ->and($medicion['no_coinciden'])->toBe([])
        ->and($medicion['por_nodo'])->toBe(['operaciones/pay' => ['coincide' => 3]]);
});

it('distingue cada manera de no coincidir', function (string $caso, string $clase, ?string $detalle): void {
    $dorado = match ($caso) {
        'estado', 'acepta' => accDorado(0),
        'mensaje', 'rechaza' => accDorado(2),
        'ids', => accDorado(3),
        default => accDorado(1),
    };
    if ($caso === 'estado') {
        $dorado->caso->resultado->estado_final->orders[1]->total = 1;
    } elseif ($caso === 'acepta') {
        $dorado->caso->entrada->id = 'zz';
    } elseif ($caso === 'mensaje') {
        $dorado->caso->resultado->error = 'Otro mensaje';
    } elseif ($caso === 'rechaza') {
        $dorado->caso->entrada->id = 'o1';
    } elseif ($caso === 'ids') {
        $dorado->caso->ids = [];
    } else {
        $dorado->caso->operacion = 'nope';
    }
    $medicion = accVerificador()->medir([$dorado]);

    expect($medicion['casos'][0]['clase'])->toBe($clase)
        ->and($medicion['casos'][0]['detalle'])->toBe($detalle);
})->with([
    'estado final distinto' => ['estado', 'difiere', 'estado'],
    'el original aceptó y la acción rechaza' => ['acepta', 'difiere', 'rechazo: Pedido inexistente'],
    'otro mensaje' => ['mensaje', 'difiere', 'mensaje: Pedido inexistente'],
    'el original rechazó y la acción acepta' => ['rechaza', 'difiere', 'aceptada'],
    'faltan ids' => ['ids', 'ids_agotados', null],
    'operación que el módulo no tiene' => ['otra', 'sin_operacion', null],
]);
```

(Si Pint o el analizador rechazan la coma tras `'ids'` en el `match`, se quita: es la única corrección de forma
prevista.)

```
bash $S/verificar.sh traductor-acciones-r2 4 --rojo '~/bin/carga-segura tr-acc-4 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Acciones/PuertosTest.php tests/Generador/Traductor/Acciones/VerificadorDeDoradosTest.php'
bash $S/verificar.sh traductor-acciones-r2 4 '~/bin/carga-segura tr-acc-4 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Acciones'
bash $S/verificar.sh traductor-acciones-r2 4 '~/bin/carga-segura tr-acc-4 -- ./vendor/bin/phpstan analyse -c .superpowers/minimax/traductor-acciones-r2/phpstan-carril.neon --memory-limit=1G generador/Traductor/Acciones generador/Traductor/Emisor/AccionesEmitter.php generador/Traductor/Programas/Runtime/Ejecutor.php'
```

Rojo: se corre **después** de cambiar `accOpciones()` y antes de escribir código: todo falla (`ErrorDeEmision` por
opción desconocida al instalar). Verde: la carpeta `Acciones` entera (6 de fixtures, 5 de ids, 9 del emisor, 25 del
motor, 6 de puertos y 12 del verificador); PHPStan sobre las rutas del carril `[OK] No errors`.

Commit: `feat(traductor): puertos nulos de boleta y cobro y tests de dorados emitidos con el módulo`.

## Tarea 5 — Prueba real sobre el POS, medición y documentación

Sin código nuevo de producción salvo lo que la prueba destape (se corrige en su archivo y se repiten los comandos de
su tarea con su número).

`tests/Generador/Traductor/Acciones/AccionesPosTest.php` (completo; el primer bloque es compuerta y no se omite nunca):

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\DB;

require_once __DIR__.'/apoyo-pos.php';

/*
 * Prueba real del carril 4c. Compuerta: los 36 dorados versionados del POS (caja y configuración) coinciden a
 * través de las acciones emitidas, sobre tablas sqlite. Medición: con los 190 dorados del oráculo en disco, todo
 * dorado que coincide en memoria (medidor de 3c-1) debe coincidir a través de la acción; lo demás se cuenta como no
 * demostrado en `traducciones/pos/observar/salida/medicion-acciones.json` (ignorado por git, sin valores de datos).
 */

beforeEach(function (): void {
    accPosBase();
});

afterEach(function (): void {
    DB::purge('acciones_pos_sqlite');
});

/**
 * @return list<stdClass>
 */
function accPosDorados(string $ruta): array
{
    return array_map(static fn (string $linea): stdClass => json_decode($linea, false, 512, JSON_THROW_ON_ERROR), accPosLineas($ruta));
}

it('emite una acción por cada una de las 19 operaciones y una consulta por cada una de las 7, también las de nombre reservado', function (): void {
    $catalogo = constant(ACC_POS_ESPACIO.'Traduccion\\Acciones\\Catalogo::CATALOGO');

    expect($catalogo['slug'])->toBe('pos_acciones')
        ->and($catalogo['campo_operacion'])->toBe('type')
        ->and(count($catalogo['operaciones']))->toBe(19)
        ->and(count($catalogo['consultas']))->toBe(7)
        ->and($catalogo['operaciones']['receive_purchase']['tipo'])->toBe('receivePurchase')
        ->and($catalogo['operaciones']['open']['habilidad'])->toBe('operar_pos_acciones_open')
        ->and(array_values(array_unique(array_column($catalogo['operaciones'], 'mfa'))))->toBe([false])
        ->and(class_exists(ACC_POS_ESPACIO.'Acciones\\AccionReturn'))->toBeTrue()
        ->and(class_exists(ACC_POS_ESPACIO.'Acciones\\AccionVoid'))->toBeTrue()
        ->and(class_exists(ACC_POS_ESPACIO.'Acciones\\AccionReceivePurchase'))->toBeTrue()
        ->and(class_exists(ACC_POS_ESPACIO.'Consultas\\ConsultaNetSale'))->toBeTrue()
        ->and(class_exists(ACC_POS_ESPACIO.'Puertos\\CobroPresencialNulo'))->toBeTrue()
        ->and(class_exists(ACC_POS_ESPACIO.'Puertos\\DocumentoTributarioNulo'))->toBeTrue();
    foreach (array_keys(ACC_POS_PISO) as $nodo) {
        [$tipo, $id] = explode('/', $nodo);
        expect($catalogo[$tipo][$id]['traducida'])->toBeTrue($nodo);
    }
});

it('el test de dorados emitido para el POS corre los seis nodos con dorados versionados y deja pendientes los otros veinte', function (): void {
    $test = accPosEmitido()['tests/Feature/Modulos/PosAcciones/Traduccion/DoradosTest.php'];

    expect(substr_count($test, "\nit('"))->toBe(26)
        ->and(substr_count($test, ')->todo();'))->toBe(20)
        ->and($test)->toContain("it('pos_acciones: la operación open reproduce sus 11 dorados', function (): void {")
        ->and($test)->toContain("it('pos_acciones: la consulta expected reproduce sus 9 dorados', function (): void {");
});

it('PISO: los 36 dorados versionados del POS coinciden a través de las acciones y las tablas', function (): void {
    $dorados = accPosDorados(ACC_POS_DORADOS);
    $medicion = accPosVerificador()->medir($dorados);

    expect(count($dorados))->toBe(36)
        ->and($medicion['no_coinciden'])->toBe([])
        ->and($medicion['por_nodo'])->toBe(array_map(static fn (int $n): array => ['coincide' => $n], ACC_POS_PISO));
});

it('MEDICIÓN: todo dorado del POS que coincide en memoria coincide a través de su acción', function (): void {
    $ruta = base_path('traducciones/pos/oraculo/salida/dorados.jsonl');
    if (! is_file($ruta)) {
        if (getenv('TRADUCTOR_EXIGIR_POS') === '1') {
            $this->fail('TRADUCTOR_EXIGIR_POS=1 y faltan los dorados del POS');
        }
        $this->markTestSkipped('sin los dorados del POS en disco: es verificación local');
    }
    $dorados = accPosDorados($ruta);
    $acciones = accPosVerificador()->medir($dorados);

    $programas = ACC_POS_ESPACIO.'Traduccion\\Programas\\Programas';
    $medidor = ACC_POS_ESPACIO.'Traduccion\\Programas\\Medidor';
    $memoria = $medidor::medir(
        static fn (string $id): ?array => $programas::operacion($id),
        static fn (string $id): ?array => $programas::consulta($id),
        $dorados,
    );
    $enMemoria = array_column($memoria['casos'], 'clase', 'dorado');
    $rotos = array_values(array_filter(
        $acciones['casos'],
        static fn (array $c): bool => ($enMemoria[$c['dorado']] ?? null) === 'coincide' && $c['clase'] !== 'coincide',
    ));

    $cuenta = ['operacion' => ['total' => 0, 'demostrado' => 0], 'consulta' => ['total' => 0, 'demostrado' => 0]];
    foreach ($acciones['casos'] as $caso) {
        $cuenta[$caso['tipo']]['total']++;
        if ($caso['clase'] === 'coincide') {
            $cuenta[$caso['tipo']]['demostrado']++;
        }
    }
    $informe = [
        'variante' => accPosVariante(),
        'operaciones' => $cuenta['operacion'] + ['no_demostrado' => $cuenta['operacion']['total'] - $cuenta['operacion']['demostrado']],
        'consultas' => $cuenta['consulta'] + ['no_demostrado' => $cuenta['consulta']['total'] - $cuenta['consulta']['demostrado']],
        'por_clase' => $acciones['por_clase'],
        'por_nodo' => $acciones['por_nodo'],
        'no_coinciden' => array_map(
            static fn (array $c): array => ['dorado' => $c['dorado'], 'nombre' => $c['nombre'], 'clase' => $c['clase'], 'detalle' => $c['clase'] === 'difiere' ? explode(':', (string) $c['detalle'])[0] : $c['detalle']],
            $acciones['no_coinciden'],
        ),
        'coinciden_en_memoria_y_no_por_accion' => array_column($rotos, 'dorado'),
    ];
    file_put_contents(
        base_path('traducciones/pos/observar/salida/medicion-acciones.json'),
        json_encode($informe, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR)."\n",
    );

    expect($cuenta['operacion']['total'])->toBe(170)
        ->and($cuenta['consulta']['total'])->toBe(20)
        ->and($rotos)->toBe([])
        ->and($cuenta['operacion']['demostrado'])->toBeGreaterThanOrEqual(26)
        ->and($cuenta['consulta']['demostrado'])->toBeGreaterThanOrEqual(10);
    foreach (ACC_POS_PISO as $nodo => $n) {
        expect($acciones['por_nodo'][$nodo] ?? null)->toBe(['coincide' => $n], $nodo);
    }
});
```

```
bash $S/verificar.sh traductor-acciones-r2 5 '~/bin/carga-segura tr-acc-5 -- env TRADUCTOR_EXIGIR_POS=1 php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Acciones/AccionesPosTest.php'
bash $S/verificar.sh traductor-acciones-r2 5 'cat traducciones/pos/observar/salida/medicion-acciones.json'
```

Sin `--rojo` en esta tarea: las Tareas 3 y 4 ya dejan el código y el test sale en verde a la primera. Se anota en
`$D/reporte.md` que la Tarea 5 fue verde a la primera y por qué. **Nunca** se aparta, se mueve ni se renombra un
archivo de producción para fabricar un rojo. Verde: 4 casos. Salida esperada de la medición — variante B: operaciones 170 = 26 demostradas
+ 144 no demostradas; consultas 20 = 10 + 10; `por_clase` solo `coincide` y `sin_programa`. Variante A: lo que dé,
con `coinciden_en_memoria_y_no_por_accion` vacío.

Si el piso o la paridad fallan: **no se toca un dorado, un programa ni una meta**. `$D/bloqueo.md` con, por cada
dorado, su id, la clase y el detalle, el nodo, y la primera clave en que difieren el canon esperado y el obtenido
(solo nombres de clave, nunca valores). Causas previstas que el arquitecto decide: orden de una colección que las
tablas no guardan; un campo que el proyector devuelve `null` y el original omitía.

Documentación:

- `docs/traductor/acciones.md` (nuevo): qué emite el carril (tabla de la decisión 1) y de qué otros emisores
  depende; cómo corre una operación (pasos de la decisión 3) y una consulta; reloj, ids, actor y `Entorno`
  (decisión 5); autorización y step-up MFA como comportamiento **añadido** (decisión 6); la entrada y el campo de
  operación impuesto (decisión 7); el candado de caché, el `FOR UPDATE` sobre la raíz, el vencimiento antes de
  confirmar y por qué las consultas toman el mismo candado (decisión 3); que `Entorno::delSistema` deriva el actor del
  usuario y que el carril 6 debe pasarle `auth()->user()` (decisión 5); que un super_admin pasa sin habilidad pero no
  sin step-up MFA (decisión 6); el catálogo (decisión 8); huecos y `NoTraducida`; los puertos y su estado «por
  confirmar» (decisión 9, con los nombres del spec §6.8 y la advertencia de que ninguna acción los llama); el
  verificador de dorados, sus clases y el test emitido (decisión 10); la medición del POS con sus cifras reales y la
  variante; y **límites y pérdidas**: cada operación lee y reescribe todo el estado del módulo; un solo estado por
  instalación (sin multi-tenant, el emisor se niega); el candado depende de un almacén de caché compartido entre
  procesos (`ArrayStore` solo en pruebas, `NullStore` nunca), dura 30 s y una operación que pase de 25 s se revierte;
  el `FOR UPDATE` no bloquea nada con la tabla raíz vacía; las consultas esperan a la operación en curso; la edición
  directa de las tablas desde el panel no pasa por el candado ni por las guardias; el reloj no guarda milisegundos;
  **pérdida de orden:** las colecciones no guardan su orden: el `Proyector` las devuelve ordenadas por clave
  (`generador/Traductor/Estado/Runtime/Proyector.php:32`), así que tras la primera operación una lista queda en orden
  de clave y no en el de inserción del original; un programa que dependa de la posición (primero, último, índice)
  puede diferir del original, y los dorados no lo detectan porque se comparan con `Canon::de`, que ignora ese orden;
  el test emitido no se ejecutó dentro de un proyecto generado (lo hará el carril 6); los dorados viajan con el
  módulo como archivos de prueba y contienen los datos de demostración del `seed()` del original (revisar antes de
  entregar un módulo de un tercero, Ley 21.719); los permisos `operar_*`/`consultar_*` no existen hasta que el carril
  6 los siembre (falla cerrado salvo para super_admin, por el `Gate::before` de Shield); **pendientes del carril 6**:
  `Gate::abilities()` solo ve gates registrados con clausura (un gate `'Clase@método'` falla cerrado para todos) y no
  hay control de frescura del step-up MFA; sin auditoría con usuario; sin Data classes; medido solo en sqlite (el
  `FOR UPDATE` y la serialización en MariaDB/PostgreSQL no se probaron contra esos motores).
- `docs/traductor/README.md`: en «Sin verificar», una línea con el resultado de este carril (variante, demostrado y
  no demostrado de 170 y de 20, y que el piso son los 36 de caja y configuración); en la tabla de carriles, la fila 4
  pasa a «4b y 4c-0 construidos; 4c (`traductor-acciones-r2`) construido, sin revisar».

```
bash $S/verificar.sh traductor-acciones-r2 5 'grep -c "NoTraducida" docs/traductor/acciones.md'
bash $S/verificar.sh traductor-acciones-r2 5 'grep -c "Proyector.php:32" docs/traductor/acciones.md'
bash $S/verificar.sh traductor-acciones-r2 5 'grep -c "traductor-acciones-r2" docs/traductor/README.md'
```

Commits: `test(traductor): las acciones del POS reproducen sus dorados sobre las tablas` y
`docs(traductor): acciones, puertos nulos y medición del POS a través de las tablas`.

## Tarea 6 — Cierre

Con tarea 6, uno a la vez:

```
bash $S/verificar.sh traductor-acciones-r2 6 '~/bin/carga-segura tr-acc-6 -- env TRADUCTOR_EXIGIR_POS=1 php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Acciones/AccionesFixturesTest.php tests/Generador/Traductor/Acciones/IdsDelEjecutorTest.php tests/Generador/Traductor/Acciones/AccionesEmitterTest.php tests/Generador/Traductor/Acciones/MotorTest.php tests/Generador/Traductor/Acciones/PuertosTest.php tests/Generador/Traductor/Acciones/VerificadorDeDoradosTest.php tests/Generador/Traductor/Acciones/AccionesPosTest.php'
bash $S/verificar.sh traductor-acciones-r2 6 '~/bin/carga-segura tr-acc-6 -- ./vendor/bin/phpstan analyse -c .superpowers/minimax/traductor-acciones-r2/phpstan-carril.neon --memory-limit=1G generador/Traductor/Acciones generador/Traductor/Emisor/AccionesEmitter.php generador/Traductor/Programas/Runtime/Ejecutor.php'
bash $S/verificar.sh traductor-acciones-r2 6 '~/bin/carga-segura tr-acc-6 -- ./vendor/bin/pint --test generador/Traductor/Acciones generador/Traductor/Emisor/AccionesEmitter.php generador/Traductor/Programas/Runtime/Ejecutor.php tests/Generador/Traductor/Acciones'
bash $S/verificar.sh traductor-acciones-r2 6 '~/bin/carga-segura tr-acc-6 -- red-team-fuzzer generador/Traductor'
bash $S/verificar.sh traductor-acciones-r2 6 '~/bin/carga-segura tr-acc-6 -- universal-pattern-detector --with-semgrep generador/Traductor'
bash $S/verificar.sh traductor-acciones-r2 6 '! grep -nE "CARGA_(MAX|MIN)_[A-Z_]*=[0-9]" .superpowers/minimax/traductor-acciones-r2/verificacion.txt'
bash $S/verificar.sh traductor-acciones-r2 6 'git log --format=%B "$(cat .superpowers/minimax/traductor-acciones-r2/base-carril.txt)"..HEAD | grep -ciE "co-authored|claude|generated with" | grep -qx 0 && echo sin-atribucion'
bash $S/verificar.sh traductor-acciones-r2 6 'git diff --name-only "$(cat .superpowers/minimax/traductor-acciones-r2/base-carril.txt)"..HEAD | grep -vE "^(generador/Traductor/(Acciones/|Emisor/AccionesEmitter\.php$|Programas/Runtime/Ejecutor\.php$)|tests/Generador/Traductor/Acciones/|tests/Generador/fixtures/traductor/acciones/pos/|docs/traductor/(acciones|programa|README)\.md$|\.superpowers/)" | grep -c . | grep -qx 0 && echo dentro-del-alcance'
bash $S/verificar.sh traductor-acciones-r2 6 '! git -C /home/cesar/Dev/personal/mvp/hefesto-pos-source status --porcelain | grep -vxE " M \.gitignore|\?\? middleware\.js|\?\? tests/middleware\.test\.mjs"'
bash $S/verificar.sh traductor-acciones-r2 6 'git status --porcelain -- generador/Traductor/Acciones generador/Traductor/Emisor/AccionesEmitter.php tests/Generador/Traductor/Acciones tests/Generador/fixtures/traductor/acciones docs/traductor/acciones.md'
```

Los dos últimos deben salir sin salida (el origen no se toca; lo de este carril queda commiteado). Los escáneres van
acotados a `generador/Traductor` (por omisión solo miran el diff: son livianos); sobre el repo entero no se corren en
local. `data-py` no se toca y su `pytest` no se corre en local: si el chequeo de alcance muestra un archivo de
`data-py/`, es un error de este carril y se deja `$D/bloqueo.md`.
Si el chequeo de alcance sale con 1 **solo** por commits de otra sesión que entraron al rango (por ejemplo los del
carril 3c-2), no se repite con otro texto: se listan esos commits y sus rutas en `$D/reporte.md` y se deja
`$D/bloqueo.md` para que el arquitecto lo resuelva. Un hallazgo ALTO de los escáneres se corrige; si es un falso
positivo se explica en `$D/reporte.md` y se deja `$D/bloqueo.md`.

Tras construir, el constructor comprueba que no tocó la skill:
`bash $S/verificar.sh traductor-acciones-r2 6 '! find ~/.claude/skills/minimax-con-arquitecto-claude -type f -newer .superpowers/minimax/traductor-acciones-r2/plan.md | grep .'`
(sale 0 si ningún archivo de la skill cambió después del plan r2).

`$D/reporte.md`: variante (A o B) y por qué; commits; salida resumida de cada comando del cierre; la medición
(`medicion-acciones.json` entero: demostrado y no demostrado de 170 y de 20, por nodo); piso y esperado frente a lo
obtenido; los sha256 de los tres fixtures (y si se cambió alguno de `ACC_POS_SHA256`); cada desviación de forma en un
test; límites; que la Tarea 5 fue verde a la primera (sin `--rojo`); y qué **no** se verificó (el test emitido
dentro de un proyecto generado, MariaDB/PostgreSQL).

## Evidencia de CI (la registra el arquitecto; no es tarea del constructor)

**Regla del 2-dic-2026:** el CI de GitHub de la cuenta personal está detenido por facturación. El constructor termina con la Tarea 6 y NO espera ni lee el CI; esta sección es del arquitecto, que la registra cuando el CI vuelva. El PR ya existe: P = 182.

Reparto: el **arquitecto** (no el constructor) empuja `feature/traductor-e1` y abre o actualiza el PR hacia `develop`
en `buguenocesar92/hefesto-scaffold`. El constructor **no** hace push, no abre PR, no relanza runs ni toca la
configuración del CI: solo lee los checks y deja la evidencia.

Si al llegar aquí no hay PR abierto desde `feature/traductor-e1` (`gh pr list -R buguenocesar92/hefesto-scaffold
--head feature/traductor-e1 --json number`), o su `headRefOid` no es el `HEAD` local (falta empujar), el constructor
escribe `$D/bloqueo.md` («falta push/PR del arquitecto», con el `HEAD` local y lo que devolvió `gh`) y termina; no
empuja él. Con el PR abierto, P = su número, un solo comando (literal, sustituyendo solo P):

```
bash $S/verificar.sh traductor-acciones-r2 final 'gh pr checks 182 -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view 182 -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 182 -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Notas:
- `HEAD` tiene que estar empujado. Justo después del push, `gh pr checks` responde «no checks reported» y sale
  distinto de 0: hay que esperar a que aparezcan los checks antes de correr el comando (no se registra esa salida
  como rojo ni se cuenta como fallo del código).
- No se usa `--rojo` con checks pendientes o ausentes.
- `gh pr checks` a secas nunca cuenta como verde: sale 0 con checks cancelados y con un sha viejo. Por eso el comando
  exige además `headRefOid = HEAD` y que todos los buckets sean `pass` o `skipping`.
- Si un check falla de verdad: se corrige en su archivo, se repiten los comandos locales de su tarea con su número,
  el commit queda local y se deja `$D/bloqueo.md` pidiendo al arquitecto que empuje de nuevo; el comando de esta tarea
  se repite letra por letra cuando el nuevo `HEAD` esté en el PR.

## Fuera de alcance

- Integrar `AccionesEmitter` (y los de estado, precondiciones y programas) en el manifiesto, en `module verify` o en
  `scaffold traducir`; sembrar los permisos `operar_*`/`consultar_*`; el `informe-traduccion-v1` (carril 6). Este
  carril deja `AccionesEmitter::analizar()` y `medicion-acciones.json` para que el informe cuente lo no demostrado.
- Que el lector emita programas (3c-2) y los cuerpos con IA para los huecos (carril 5). Un hueco se queda hueco.
- Ejecutar el `DoradosTest.php` emitido dentro de un proyecto generado; correr sobre MariaDB o PostgreSQL.
- Persistencia incremental (escribir solo lo que cambió), orden de las colecciones en tablas, multi-tenant.
- Panel Filament que llame a las Actions y bloqueo de la edición directa de las tablas del módulo.
- Data classes (`spatie/laravel-data`) y tipos TS: son de la app Inertia (E4).
- Auditoría con usuario (`spatie/laravel-activitylog`): exige decidir qué se registra; el original solo guarda su
  propia colección `audit`, que el programa ya traduce.
- La API real de boleta (`ServicioDte`, R2) y de cobro presencial (sesión de cobros): aquí solo la interfaz mínima
  y la implementación nula, **por confirmar**; ningún punto de llamada, ningún doble que grabe llamadas, ningún
  enlace en el contenedor de servicios.
- Evaluar las precondiciones de 4c-0 dentro de la Action, devolver el id de la precondición en el rechazo, o
  cambiar `Cargador`, `Proyector`, `Canon`, el medidor o el emisor de 3c-1 (del ejecutor, solo la decisión 5).
- Reservas y los otros dominios. Push y PR **por el constructor** (los hace el arquitecto antes de registrar la evidencia de CI);
  el merge a `develop` no es de este carril.
- Carril 6: que el gate `step-up-mfa` registrado como `'Clase@método'` funcione (hoy falla cerrado), el control de
  frescura del step-up MFA y construir el entorno con `Entorno::delSistema(auth()->user())` desde el panel y el front.

## Crítica previa

Criticado por un subagente Opus de solo lectura el 2-dic-2026: 11 objeciones, todas aplicadas (regla de carga y
Tarea 7 de evidencia de CI; candado con `ArrayStore` solo en pruebas, `lockForUpdate` sobre la raíz y vencimiento
antes del commit; consultas bajo el mismo candado; actor derivado del usuario y super_admin con step-up MFA; rollback
real con trigger; tests anti-stub; sin `mv` ni `--rojo` en la Tarea 5; pérdida de orden declarada; citas corregidas;
`verificacion.txt` solo se anexa; pendientes del carril 6). Por eso el sellado usará `ARQ_CRITICA_PLAN=0`.

PLAN_LISTO
