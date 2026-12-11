# Plan: registro-21719 — Registro de Actividades de Tratamiento (Ley 21.719)

Spec: `docs/superpowers/specs/2026-11-28-registro-21719-design.md` (leerla entera antes de empezar).
Rama `feature/registro-21719` desde `origin/develop` a62d497. Entidad: Hefesto. Nada municipal.

Contrato fijado con el carril `graduar` (dev-09), que usa este comando como compuerta: **no se cambia ni una
clave, código de salida ni nombre de archivo** sin re-planificar.

Los tests de aceptación y los fixtures son **adjuntos de copia literal** en
`.superpowers/minimax/registro-21719/adjuntos/` (misma ruta relativa, con `.txt` al final). Se copian tal cual y
no se editan: el paso final los compara con `cmp`. Si un test parece incorrecto, se escribe `bloqueo.md` con la
razón y se re-planifica; no se toca el test.

## Diagnóstico

- `tests/Feature/EncryptedSeguroTest.php:15-17`: ningún modelo del scaffold usa todavía el cast
  `Hefesto\Shared\Casts\EncryptedSeguro` (viene de `hefesto/laravel-shared`, `composer.json:20`,
  `vendor/hefesto/laravel-shared/src/Casts/EncryptedSeguro.php`).
- `app/Models/Persona.php:35` (`class Persona`) trata diez columnas personales (`:44-55` fillable) más dos
  generadas (`nro_documento_norm`, `telefono_norm`, docblock `:25,:28`); ninguna declara finalidad ni base de
  licitud en ninguna parte.
- `app/Models/User.php:20` (`class User`), `:103-110`: `name`, `email`, `direccion` de funcionarios.
- `app/Privacidad/` hoy solo tiene `BuscadorDePersonas.php`: el registro va en `app/Privacidad/Registro/`.
- `app/Console/Commands/*.php`: Laravel 13 descubre solo los comandos de esa carpeta (`bootstrap/app.php` no
  registra comandos a mano); el nuevo va ahí y no se toca `bootstrap/app.php`.
- `vendor/laravel/framework/src/Illuminate/Database/Eloquent/Concerns/HasAttributes.php:1726` `getCasts()` y
  `Model.php:2355` `getTable()`: públicos, no tocan la base.
- `phpstan.neon` analiza `app` a nivel 8 (no `tests/`). `tests/Pest.php` extiende `Tests\TestCase` en `Feature`
  sin `RefreshDatabase`: los tests nuevos no usan la base.
- `generador/Consola/ComandoEvidence.php` / `ComandoSecurity.php` son del control plane Aegis y no viajan al
  proyecto generado: no se tocan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un lector por reflexión y dos serializadores (JSON y
  Markdown) sin tres variantes reales ni acoplamiento probado; un Strategy/Builder sería patternitis.

## Tarea 1: atributo, enum, generador y comando `registro:tratamiento`

### Archivos

Crear (código de producción):
- `app/Privacidad/Registro/Tratamiento.php`
- `app/Privacidad/Registro/BaseDeLicitud.php`
- `app/Privacidad/Registro/FormatoDeDato.php`
- `app/Privacidad/Registro/GeneradorDeRegistro.php`
- `app/Privacidad/Registro/RegistroEnMarkdown.php`
- `app/Console/Commands/RegistroTratamiento.php`

Copiar literal desde los adjuntos (quitando `.txt`):
- `tests/Feature/RegistroTratamientoTest.php`
- `tests/Fixtures/RegistroTratamiento/PacienteFicticio.php`
- `tests/Fixtures/RegistroTratamiento/ContactoFicticio.php`
- `tests/Fixtures/RegistroTratamiento/SinDatosPersonales.php`
- `tests/Fixtures/RegistroTratamiento/NoEsModelo.php`
- `tests/Fixtures/RegistroTratamientoCompleto/ProveedorFicticio.php`
- `tests/Fixtures/RegistroTratamientoDuplicado/CampoDuplicado.php`

Todos los archivos PHP nuevos de `app/` con `declare(strict_types=1);` y docblock en español que diga el porqué.

### Contratos exactos

`App\Privacidad\Registro\Tratamiento`:

```php
#[Attribute(Attribute::TARGET_CLASS | Attribute::IS_REPEATABLE)]
final readonly class Tratamiento
{
    /**
     * @param  list<string>  $campos
     * @param  list<string>|null  $destinatarios  null = no declarado (FALTA); [] = declarado «ninguno»
     * @param  list<string>|null  $medidas
     */
    public function __construct(
        public array $campos,
        public ?string $categoria = null,
        public ?string $finalidad = null,
        public ?BaseDeLicitud $baseLicitud = null,
        public ?string $conservacion = null,
        public ?array $destinatarios = null,
        public ?array $medidas = null,
        public ?FormatoDeDato $formato = null,
    ) {}
}
```

`App\Privacidad\Registro\FormatoDeDato` — `enum FormatoDeDato: string` con exactamente estos casos y en este
orden: `Rut = 'rut'`, `Correo = 'correo'`, `Telefono = 'telefono'`, `Nombre = 'nombre'`, `Texto = 'texto'`,
`Binario = 'binario'`. Pedido de dev-09 (`graduar`): es **opcional**, nunca se deduce (ni del nombre de la
columna ni del cast) y no cuenta para `faltantes` ni para `--estricto`. El conjunto cerrado lo garantiza el enum.

`App\Privacidad\Registro\BaseDeLicitud` — `enum BaseDeLicitud: string` con exactamente estos casos:
`Consentimiento = 'consentimiento'`, `ObligacionLegal = 'obligacion_legal'`, `Contrato = 'contrato'`,
`InteresVital = 'interes_vital'`, `FuncionPublica = 'funcion_publica'`, `InteresLegitimo = 'interes_legitimo'`.
Docblock: la lista debe validarse con asesoría legal contra los arts. 12-13 de la Ley 21.719 (pregunta abierta
de la spec).

`App\Privacidad\Registro\GeneradorDeRegistro` (final, sin estado):

```php
public const string FALTA = 'FALTA';
public const string MEDIDA_CIFRADO = 'cifrado en reposo (EncryptedSeguro)';
/** Claves cuyo FALTA hace fallar --estricto. */
public const array OBLIGATORIOS = ['categoria', 'finalidad', 'base_licitud'];

/** @return list<class-string<Model>> */
public function descubrir(string $directorio, string $namespace): array;

/**
 * @param  list<class-string<Model>>  $modelos
 * @return array{version: int, generado_en: string, actividades: list<array<string, mixed>>, faltantes: list<array{modelo: string, campo: string, falta: list<string>}>}
 *
 * @throws \LogicException si un campo aparece en dos #[Tratamiento] del mismo modelo
 */
public function generar(array $modelos, \DateTimeInterface $fecha): array;

/** @param  array{faltantes: list<array{modelo: string, campo: string, falta: list<string>}>}  $registro */
public static function incumpleObligatorios(array $registro): bool;
```

Reglas de `descubrir`: recorrer recursivamente `$directorio` (ruta absoluta) buscando `*.php`; nombre de clase =
`$namespace` + `\` + ruta relativa sin `.php` con `/` → `\`. Quedarse solo con las que `class_exists()` (autoload
PSR-4; **nunca** `require`/`include` del archivo), sean subclase de `Illuminate\Database\Eloquent\Model` y no
sean abstractas. Devolver ordenado con `strcmp`. Directorio inexistente → lista vacía.

Reglas de `generar`, por modelo (instanciar con `new $clase()`; no se consulta la base):
1. Columnas cifradas: claves de `getCasts()` cuyo valor, cortado en el primer `:`, cumple
   `is_a($cast, EncryptedSeguro::class, true)`.
2. Declaraciones: `(new ReflectionClass($clase))->getAttributes(Tratamiento::class)` → `newInstance()`; cada
   campo de `campos` apunta a su `Tratamiento`. Campo repetido en el mismo modelo → `LogicException` con el
   mensaje exacto `El campo «{campo}» de {FQCN} está declarado en más de un #[Tratamiento].`
3. Columnas personales = unión de 1 y 2. Una actividad por columna, con las claves en ESTE orden:
   `modelo` (FQCN), `tabla` (`getTable()`), `campo`, `categoria`, `finalidad`, `base_licitud`
   (`->value` del enum), `conservacion`, `destinatarios`, `medidas`, `formato` (`->value` del enum, o
   `null` si no se declaró: **nunca** `"FALTA"`).
   - Texto `null` o `''` → `"FALTA"`. `destinatarios` `null` → `"FALTA"`; `[]` se conserva como `[]`.
   - `medidas` = las declaradas (en su orden) + `MEDIDA_CIFRADO` al final si la columna es cifrada
     (sin duplicar); si la lista queda vacía → `"FALTA"`.
4. `faltantes`: por cada actividad con al menos una clave en `"FALTA"`, `{modelo, campo, falta}` con las claves
   faltantes en el orden de arriba (`categoria`…`medidas`; `formato` nunca aparece en `falta`).
5. Actividades y faltantes ordenados por `modelo` y luego `campo` (`strcmp`).
6. Resultado: `['version' => 1, 'generado_en' => $fecha->format('Y-m-d'), 'actividades' => …, 'faltantes' => …]`
   en ese orden de claves.

`incumpleObligatorios`: `true` si algún `falta` contiene alguna clave de `OBLIGATORIOS`.

`App\Privacidad\Registro\RegistroEnMarkdown::render(array $registro): string` (estático, mismo tipo de
`$registro` que devuelve `generar`). Salida exacta (líneas separadas por `\n`, termina en `\n`):

```
# Registro de Actividades de Tratamiento (Ley 21.719)

Generado el {generado_en} con `php artisan registro:tratamiento`. Se deriva del código: no se edita a mano.

## Actividades

| Modelo | Tabla | Campo | Categoría | Finalidad | Base de licitud | Conservación | Destinatarios | Medidas | Formato |
|---|---|---|---|---|---|---|---|---|---|
| {modelo} | {tabla} | {campo} | {categoria} | {finalidad} | {base_licitud} | {conservacion} | {destinatarios} | {medidas} | {formato} |

## Faltantes

- {modelo} · {campo}: {falta unidas por ", "}
```

- Celdas: las listas se unen con `"; "`; una lista vacía se escribe `ninguno`; `"FALTA"` se escribe `FALTA`.
  `formato` `null` se escribe `sin declarar`. Escapar `|` como `\|` y reemplazar saltos de línea por un espacio.
- Sin actividades: en lugar de la tabla, la línea `Sin columnas personales.` Sin faltantes: `Sin faltantes.`

`App\Console\Commands\RegistroTratamiento`:

```php
protected $signature = 'registro:tratamiento
    {--estricto : Sale 1 si alguna columna personal no tiene categoría, finalidad o base de licitud}
    {--formato=ambos : json|md|ambos}
    {--directorio=app/Models : Carpeta de modelos, relativa a la raíz del proyecto}
    {--namespace=App\Models : Namespace PSR-4 de esa carpeta}
    {--salida=docs/legal : Carpeta de salida, relativa a la raíz del proyecto}';
```

Flujo de `handle(): int`:
1. `--formato` fuera de `json|md|ambos` → `error()` y `return self::INVALID` (sin crear nada).
2. `--salida` absoluta (empieza con `/` o `\`) o con un segmento `..` (regex `#(^|[\\/])\.\.([\\/]|$)#`) →
   `error()` y `return self::INVALID`.
3. `descubrir(base_path(--directorio), --namespace)` y `generar(…, now())`; `LogicException` → `error($e->getMessage())`
   y `return self::FAILURE`.
4. `File::ensureDirectoryExists(base_path(--salida))`; escribir `registro-tratamiento.json`
   (`json_encode` con `JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR`
   + `"\n"`) y/o `registro-tratamiento.md` según `--formato`. Informar cada ruta escrita y el número de
   actividades y de faltantes.
5. Con `--estricto` y `incumpleObligatorios()` → `error()` listando cada `modelo · campo` con obligatorios en
   FALTA y `return self::FAILURE`. Si no, `return self::SUCCESS` (sin `--estricto` es 0 aunque haya faltantes:
   `warn()` con el número).

El comando no lee la base, no sale a la red y nunca escribe valores de datos: solo metadata.

### Test (ya escrito, primero)

Adjunto: `.superpowers/minimax/registro-21719/adjuntos/tests/Feature/RegistroTratamientoTest.php.txt`, más los
seis fixtures listados arriba. Copiarlos antes de escribir código.

### Verificación

```bash
V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
bash $V registro-21719 1 --rojo 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroTratamientoTest.php'
# … implementar …
bash $V registro-21719 1 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroTratamientoTest.php'
bash $V registro-21719 1 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroTratamientoTest.php tests/Feature/EncryptedSeguroTest.php'
bash $V registro-21719 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $V registro-21719 1 './vendor/bin/pint --test app/Privacidad/Registro app/Console/Commands/RegistroTratamiento.php'
```

Nota (re-plan tras `bloqueo.md`, 29-nov): PHPStan de esta tarea es el análisis **completo** con la
configuración del repo. El comando acotado anterior (con el directorio `app/Privacidad/Registro`) no puede
salir en verde con `phpstan.neon` intacto: al recibir un directorio, PHPStan reporta como «no casado» el
silencio del preset `inertia-react` (`phpstan.neon:117-120`), que no tiene relación con esta tarea.
`phpstan.neon` **no se toca** (ni `reportUnmatched` ni nada). El `verificacion.txt` de la ronda anterior
quedó archivado como `verificacion-ronda1.txt` (evidencia histórica, no se edita): el constructor vuelve a
registrar con `verificar.sh` **todas** las verificaciones de las Tareas 1, 2 y final sobre el estado actual.
El paso `--rojo` ya no aplica (el código existe): no se repite; su evidencia está en el archivo archivado.

Salida esperada: rojo con código ≠ 0 (clases inexistentes); verde `Tests: 16 passed` (14 tests, uno con 3
casos), código 0; PHPStan `[OK] No errors`; Pint `PASS`/sin archivos por corregir.

### Criterios de aceptación

- Los 16 casos de `RegistroTratamientoTest.php` en verde, con el adjunto idéntico (`cmp`).
- PHPStan nivel 8 sin errores ni `@phpstan-ignore` nuevos en `app/`; Pint limpio.
- Commit local: `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas de la tarea>`
  con mensaje en español y sin atribución a IA.

## Tarea 2: Persona y User declaran sus columnas personales (de fábrica)

### Archivos

- Modificar `app/Models/Persona.php`: **solo añadir** los `use` de `App\Privacidad\Registro\Tratamiento` y los
  cuatro atributos encima de `class Persona` (no tocar nada más del archivo):

```php
#[Tratamiento(campos: ['nombre_completo', 'nombres', 'apellidos'], categoria: 'identificación')]
#[Tratamiento(campos: ['tipo_documento', 'nro_documento', 'nro_documento_norm', 'documento_acreditado'], categoria: 'identificación (documento)')]
#[Tratamiento(campos: ['telefono', 'telefono_norm', 'email', 'direccion'], categoria: 'contacto')]
#[Tratamiento(campos: ['fecha_nacimiento'], categoria: 'fecha de nacimiento')]
```

- Modificar `app/Models/User.php`: **solo añadir** el `use` y, encima de `class User`:

```php
#[Tratamiento(campos: ['name', 'email', 'direccion'], categoria: 'identificación y contacto del funcionario')]
```

  Sin finalidad ni base de licitud **a propósito** (spec §4): dependen de cada sistema. Añadir sobre los
  atributos un comentario de una o dos líneas que lo diga y que remita a `php artisan registro:tratamiento --estricto`.
- Copiar literal `tests/Feature/RegistroTratamientoDeFabricaTest.php` desde su adjunto.

### Verificación

```bash
V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
bash $V registro-21719 2 --rojo 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroTratamientoDeFabricaTest.php'
# … añadir los atributos …
bash $V registro-21719 2 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroTratamientoDeFabricaTest.php tests/Feature/PersonaTest.php tests/Feature/PersonaTitularDeDatosTest.php'
bash $V registro-21719 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Models/Persona.php app/Models/User.php'
bash $V registro-21719 2 './vendor/bin/pint --test app/Models/Persona.php app/Models/User.php'
```

Nota: `PersonaTest`/`PersonaTitularDeDatosTest` pueden necesitar la base `_test`. Si fallan por conexión a la
base (no por el cambio), registrar esa evidencia en `verificacion.txt` con
`bash $V registro-21719 2 'tools/dev/test-aislado.sh registro-21719 tests/Feature/PersonaTest.php tests/Feature/PersonaTitularDeDatosTest.php'`
o, si no hay contenedores, dejar el impedimento escrito; no se omite en silencio.

Salida esperada: rojo ≠ 0 (Persona/User aún sin atributos); verde `3 passed` para el test de fábrica.

### Criterios de aceptación

- `RegistroTratamientoDeFabricaTest.php` idéntico al adjunto y en verde; los dos de Tarea 1 siguen en verde.
- El diff de `Persona.php` y `User.php` son solo líneas añadidas (`use` + atributos + comentario).
- Commit local por tarea con `git commit --only`.

## Tarea 3: `--salida=<ruta>.json` escribe el JSON en esa ruta (pedido de dev-09, carril `graduar`)

Contexto: las Tareas 1 y 2 ya están construidas y aprobadas; no se rehacen. `graduar` necesita el JSON en una
ruta suya (`graduacion/compuerta/registro-tratamiento.json`) sin que el comando toque `docs/legal/`.

Decisión del arquitecto: `--salida` ya existe como **carpeta** (por defecto `docs/legal`) y así lo usan los tests
sellados. No se rompe: la opción pasa a aceptar las dos formas, distinguidas por el sufijo.

### Archivos

- Modificar `app/Console/Commands/RegistroTratamiento.php` (y solo si hace falta, clases de
  `app/Privacidad/Registro/`):
  1. Si `--salida` termina en `.json` (minúsculas, comparación exacta del sufijo), es una **ruta de archivo**
     relativa a la raíz del proyecto: el JSON del registro se escribe en esa ruta exacta, se crean los
     directorios que falten y **no se escribe nada más** (ni el `.md`, ni nada en `docs/legal/`).
  2. Con ruta de archivo, `--formato` vale `json` o el valor por defecto `ambos` (se escribe solo el JSON).
     `--formato=md` con una ruta `.json` es contradictorio: mensaje de error y `Command::INVALID`, sin crear
     directorios ni archivos.
  3. Si `--salida` no termina en `.json`, todo sigue exactamente igual que hoy (carpeta, nombres
     `registro-tratamiento.json`/`.md`, valor por defecto `docs/legal`). Sin la opción, todo sigue igual.
  4. La ruta de archivo pasa por las **mismas** validaciones que la carpeta, antes de crear nada: no vacía,
     no absoluta, sin `..`, y con el camino real resuelto dentro de `base_path()` (los enlaces simbólicos que
     salen del proyecto se rechazan, tanto en los directorios como en el archivo destino). Rechazo =
     `Command::INVALID` y nada escrito. Reutilizar `esFueraDelProyecto`, `estaDentroDelProyecto` y `escribir`;
     no duplicar la lógica.
  5. El contenido del JSON es byte a byte el mismo que el de la forma carpeta, y los códigos de salida no
     cambian: `--estricto` sale `FAILURE` con obligatorios faltantes (y el archivo se escribe igual), `SUCCESS`
     si no faltan.
  6. Actualizar la descripción de la opción en `$signature` para que diga las dos formas.
- Copiar **literal** `tests/Feature/RegistroTratamientoSalidaTest.php` desde
  `.superpowers/minimax/registro-21719/adjuntos/tests/Feature/RegistroTratamientoSalidaTest.php.txt` (ya está en
  el formato de Pint; no se edita).
- Sacar del índice la evidencia de proceso que quedó versionada por error, sin borrarla del disco:
  `git -c core.fsmonitor=false -c core.hooksPath=/dev/null rm --cached .superpowers/minimax/registro-21719/reporte.md .superpowers/minimax/registro-21719/verificacion.txt`
  y commitear ese retiro. De ahí en adelante `reporte.md` y `verificacion.txt` **no se commitean**.
- No se toca `phpstan.neon`, ni los tests ni adjuntos ya sellados, ni `RegistroTratamientoSalidaSeguraTest.php`.

### Verificación

```bash
V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
bash $V registro-21719 3 --rojo 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroTratamientoSalidaTest.php'
# … implementar …
bash $V registro-21719 3 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroTratamientoSalidaTest.php'
bash $V registro-21719 3 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroTratamientoTest.php tests/Feature/RegistroTratamientoDeFabricaTest.php tests/Feature/RegistroTratamientoSalidaSeguraTest.php'
bash $V registro-21719 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $V registro-21719 3 './vendor/bin/pint --test app tests/Feature/RegistroTratamientoSalidaTest.php'
bash $V registro-21719 3 "cmp .superpowers/minimax/registro-21719/adjuntos/tests/Feature/RegistroTratamientoSalidaTest.php.txt tests/Feature/RegistroTratamientoSalidaTest.php"
bash $V registro-21719 3 'test ! -e graduacion && test ! -e docs/legal'
```

Si la suite necesita `APP_KEY` (el `.env` del worktree está vacío), exportar una clave efímera en el entorno,
como en la ronda anterior; nunca escribirla en un archivo del repo.

Salida esperada: rojo ≠ 0 (hoy `--salida=x.json` crea una carpeta con ese nombre); verde con los 10 casos del
test nuevo (7 tests, dos con dataset) y los tests previos sin cambios; PHPStan `[OK] No errors`; Pint limpio;
`cmp` con código 0; y los tests no dejan `graduacion/` ni `docs/legal/` en el repo.

### Criterios de aceptación

- `RegistroTratamientoSalidaTest.php` idéntico al adjunto y en verde; los tests de las Tareas 1 y 2 y
  `RegistroTratamientoSalidaSeguraTest.php` siguen en verde sin haberse editado.
- Con `--salida` de carpeta o sin la opción, el comportamiento y la salida por consola no cambian.
- Ninguna ruta de escritura nueva queda sin la validación de «dentro del proyecto» ni sin el rechazo de enlaces.
- PHPStan nivel 8 sin errores ni `@phpstan-ignore` nuevos; Pint limpio; `phpstan.neon` intacto.
- Commit local por tarea con `git commit --only`, en español y sin atribución a IA.

## Verificación final

```bash
V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
A=.superpowers/minimax/registro-21719/adjuntos
bash $V registro-21719 final 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroTratamientoTest.php tests/Feature/RegistroTratamientoDeFabricaTest.php tests/Feature/EncryptedSeguroTest.php'
bash $V registro-21719 final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $V registro-21719 final './vendor/bin/pint --test app tests/Feature/RegistroTratamientoTest.php tests/Feature/RegistroTratamientoDeFabricaTest.php tests/Feature/RegistroTratamientoSalidaTest.php tests/Fixtures'
bash $V registro-21719 final "cmp $A/tests/Feature/RegistroTratamientoTest.php.txt tests/Feature/RegistroTratamientoTest.php"
bash $V registro-21719 final "cmp $A/tests/Feature/RegistroTratamientoDeFabricaTest.php.txt tests/Feature/RegistroTratamientoDeFabricaTest.php"
bash $V registro-21719 final "cmp $A/tests/Fixtures/RegistroTratamiento/PacienteFicticio.php.txt tests/Fixtures/RegistroTratamiento/PacienteFicticio.php"
bash $V registro-21719 final "cmp $A/tests/Fixtures/RegistroTratamiento/ContactoFicticio.php.txt tests/Fixtures/RegistroTratamiento/ContactoFicticio.php"
bash $V registro-21719 final "cmp $A/tests/Fixtures/RegistroTratamiento/SinDatosPersonales.php.txt tests/Fixtures/RegistroTratamiento/SinDatosPersonales.php"
bash $V registro-21719 final "cmp $A/tests/Fixtures/RegistroTratamiento/NoEsModelo.php.txt tests/Fixtures/RegistroTratamiento/NoEsModelo.php"
bash $V registro-21719 final "cmp $A/tests/Fixtures/RegistroTratamientoCompleto/ProveedorFicticio.php.txt tests/Fixtures/RegistroTratamientoCompleto/ProveedorFicticio.php"
bash $V registro-21719 final "cmp $A/tests/Fixtures/RegistroTratamientoDuplicado/CampoDuplicado.php.txt tests/Fixtures/RegistroTratamientoDuplicado/CampoDuplicado.php"
bash $V registro-21719 final "cmp $A/tests/Feature/RegistroTratamientoSalidaTest.php.txt tests/Feature/RegistroTratamientoSalidaTest.php"
bash $V registro-21719 final 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroTratamientoSalidaTest.php tests/Feature/RegistroTratamientoSalidaSeguraTest.php'
bash $V registro-21719 final 'red-team-fuzzer .'
bash $V registro-21719 final 'universal-pattern-detector --with-semgrep .'
```

Esperado: Pest en verde (código 0); PHPStan `[OK] No errors`; Pint limpio; cada `cmp` sin salida y código 0;
`red-team-fuzzer` y `universal-pattern-detector` con código 0 (un hallazgo alto se corrige; un
`conveniente == false` no es trabajo). Todo lo pesado puede ir por `~/bin/carga-segura <nombre> -- <cmd>`.

## Fuera de alcance

- CI del proyecto generado (`.github/`), integración con `graduar`, `./scaffold` (generador/), `bootstrap/app.php`,
  `CHANGELOG.md`, README y catálogo de presets: no se tocan.
- Archivos de otros carriles paralelos (observabilidad, wcag-ci, propagación / `ComandoUpgrade`).
- Llenar finalidad o base de licitud de Persona/User (no se inventa).
- PDF, panel Filament para editar el registro, lectura del motor declarativo (`packages/hefesto-php`).
- Commitear `docs/legal/` generado (pregunta abierta para César). No dejar archivos generados en el repo: los
  tests escriben bajo `storage/framework/testing/` y los borran.
- Push, PR, merge, `gh auth switch`.

PLAN_LISTO
