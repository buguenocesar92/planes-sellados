# Plan: `incidentes:reconocer-calles` nunca devuelve la calle a un anonimizado a pedido

Rama `bugfix/claude-reconocer-calles-anonimizados-20261127`, worktree `~/ai-worktrees/seg-reconocer-calles`,
base `origin/develop` `bec55033`. Repo municipal (Ley 21.719).

## Reglas del carril (obligatorias)

- **Memoria acotada:** todo Pest y PHPStan va precedido de
  `flock /home/cesar/ai-worktrees/_planes/seg-suite.lock` (una suite pesada a la vez entre carriles). El candado
  puede tardar minutos en liberarse: esperar, no saltárselo.
- **Base de test propia:** `phpunit.xml` de este worktree apunta a `sistema_reccalles_test` y está marcado
  `skip-worktree`. No commitear `phpunit.xml`, no usar `sistema_test`, nunca `migrate:fresh` contra otra base.
- **Solo los tests del área** (los tres archivos de abajo), nunca la suite completa.
- No `pkill -f`, no `git stash`, no cambiar de rama, no push, no `gh`. Commit local con
  `git commit --only -- <rutas>`, mensaje en español, **sin ninguna atribución a IA** (ni `Co-Authored-By`).
- Registrar cada verificación con `bash $S/verificar.sh reconocer-calles-anonimizados <N|final> [--rojo] '<comando>'`
  (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`).

## Diagnóstico

- `app/Console/Commands/ReconocerCallesDeIncidentes.php:48-57`: la consulta toma todo incidente (papelera incluida)
  con `calle_id` nulo y dirección no vacía. Sólo excluye los cerrados **fuera** del plazo de conservación
  (`cerradosAntesDe($corte)`, líneas 51-53, salvo cámara). No excluye los anonimizados **a pedido** dentro del plazo.
- `app/Models/Persona.php:231-253`: `Persona::anonimizar()` (ARCOP, a pedido) pone en `null` a todos los incidentes
  de la persona `reportado_por`, `reportante_telefono`, `reportante_correo`, `reportante_correo_indice`,
  `reportante_rut_norm`, `reportante_rut_indice`, `persona_id`, `ip_hash` **y `calle_id`** (#324). Exige que la
  persona no tenga incidentes abiertos (`abiertos()`), así que todo incidente anonimizado está cerrado. No deja otra
  marca en el incidente: después de anonimizar, un incidente es indistinguible de uno cerrado que nunca tuvo contacto.
- Consecuencia: el comando le devolvería `calle_id` (reconocida desde `direccion`, que se conserva) a un anonimizado
  dentro del plazo; la calle deduce dónde vive o estuvo quien avisó. Por eso `docs/DESPLIEGUE.md:807-812` lo prohíbe
  en producción, también con `--dry-run`, y el docblock del comando (líneas 16-19) lo repite.
- Única regla posible sin marca: **excluir todo incidente cerrado sin ningún dato de contacto**. «Cerrado» = no
  abierto (`resuelto_en` o `cancelado_en` con valor, o `estado` fuera de `abiertos()`). «Sin contacto» = `persona_id`,
  `reportado_por`, `reportante_telefono`, `reportante_correo`, `reportante_rut_norm` e `ip_hash` todos `NULL`
  (exactamente lo que deja `anonimizar()`). Vale para **todo origen, cámara incluida**: una cámara vinculada a una
  persona anonimizada también perdió su calle a propósito, y no hay forma de distinguirla. Costo aceptado: los
  pánicos, cámaras y cierres de operador sin contacto anteriores a `calle_id` quedan sin calle (sólo estadística).
- `scopeAbiertos` (`app/Models/Incidente.php` ~770-783) filtra por `estado`; `scopeCerradosAntesDe` (799-805) es el
  cierre por fechas. Ambos quedan como están.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es agregar una condición de exclusión a una sola consulta de un
  comando; no hay tres casos ni acoplamiento probado. Un arreglo de causa no es un patrón.

## Tarea 1: excluir del relleno los cerrados sin contacto (anonimizados a pedido), en simulación y en real

**Archivos:** `tests/Feature/Calles/IncidenteConCalleTest.php` (test nuevo, primero),
`app/Console/Commands/ReconocerCallesDeIncidentes.php`.

### Test (escribir primero, tal cual, en la sección «// 4. El comando para los incidentes antiguos.», después del
test «el comando también alcanza a los incidentes de la papelera»)

Agregar a los `use` del archivo (orden alfabético): `use App\Enums\EstadoIncidente;` y `use App\Models\Persona;`.

```php
it('el comando nunca devuelve la calle a un anonimizado a pedido ni a un cerrado sin contacto, tampoco en simulación', function () {
    $persona = Persona::factory()->create();
    $contacto = ['reportado_por' => 'Dummy Uno', 'reportante_telefono' => '+56900000001'];

    // Anonimizados a pedido DENTRO del plazo de conservación: la exclusión por plazo (#324) no los cubre.
    $anonimizado = Incidente::factory()->create($contacto + [
        'origen' => OrigenIncidente::Ciudadano, 'direccion' => 'Los Quinotos 123', 'persona_id' => $persona->id,
        'estado' => EstadoIncidente::Cancelado, 'cancelado_en' => now()->subDays(2),
    ]);
    $anonimizadoEnPapelera = Incidente::factory()->create($contacto + [
        'origen' => OrigenIncidente::Llamada, 'direccion' => 'Los Quinotos 124', 'persona_id' => $persona->id,
        'estado' => EstadoIncidente::Resuelto, 'resuelto_en' => now()->subDays(2),
    ]);
    // Cerrados que nunca tuvieron contacto: indistinguibles de un anonimizado, también quedan fuera.
    $panicoCerrado = Incidente::factory()->create([
        'origen' => OrigenIncidente::Radio, 'direccion' => 'Los Quinotos 200',
        'estado' => EstadoIncidente::Resuelto, 'resuelto_en' => now()->subDays(2),
    ]);
    $camaraCerrada = Incidente::factory()->create([
        'origen' => OrigenIncidente::Camara, 'direccion' => 'Los Quinotos 300',
        'estado' => EstadoIncidente::Resuelto, 'resuelto_en' => now()->subDays(2),
    ]);
    // Los normales sí reciben su calle: uno abierto sin contacto y uno cerrado que conserva su contacto.
    $abierto = Incidente::factory()->create(['origen' => OrigenIncidente::Radio, 'direccion' => 'Los Quinotos 456']);
    $cerradoConContacto = Incidente::factory()->create([
        'origen' => OrigenIncidente::Llamada, 'direccion' => "Av. O'Higgins 45",
        'reportado_por' => 'Dummy Dos', 'reportante_telefono' => '+56900000002',
        'estado' => EstadoIncidente::Resuelto, 'resuelto_en' => now()->subDays(2),
    ]);

    $persona->anonimizar();
    $anonimizadoEnPapelera->delete();
    // Como estaban antes de la migración de `calle_id`.
    DB::table('incidentes')->update(['calle_id' => null]);

    $this->artisan('incidentes:reconocer-calles', ['--dry-run' => true])
        ->expectsOutputToContain('Reconocidos: 2')
        ->expectsOutputToContain('No reconocidos: 0')
        ->assertSuccessful();

    expect(Incidente::withTrashed()->whereNotNull('calle_id')->count())->toBe(0);

    $this->artisan('incidentes:reconocer-calles')
        ->expectsOutputToContain('Reconocidos: 2')
        ->expectsOutputToContain('No reconocidos: 0')
        ->assertSuccessful();

    expect($anonimizado->refresh()->persona_id)->toBeNull()
        ->and($anonimizado->reportado_por)->toBeNull()
        ->and($anonimizado->calle_id)->toBeNull()
        ->and(Incidente::withTrashed()->findOrFail($anonimizadoEnPapelera->id)->calle_id)->toBeNull()
        ->and($panicoCerrado->refresh()->calle_id)->toBeNull()
        ->and($camaraCerrada->refresh()->calle_id)->toBeNull()
        ->and($abierto->refresh()->calle_id)->toBe($this->quinotos->id)
        ->and($cerradoConContacto->refresh()->calle_id)->toBe($this->ohiggins->id);
});
```

Rojo esperado antes del código: la simulación cuenta `Reconocidos: 6`, no 2.

### Código

En la consulta de `handle()`, junto al `where` del plazo, agregar una condición (closure sobre el builder de
Eloquent, para poder usar el scope `abiertos()`) equivalente a:

```php
// Anonimizados a pedido (`Persona::anonimizar()`): cerrados y sin ningún dato de
// contacto. No dejan otra marca, así que ningún cerrado sin contacto recupera su calle.
->where(fn ($conservaSuCalle) => $conservaSuCalle
    ->where(fn ($abierto) => $abierto->abiertos()->whereNull('resuelto_en')->whereNull('cancelado_en'))
    ->orWhereNotNull('persona_id')
    ->orWhereNotNull('reportado_por')
    ->orWhereNotNull('reportante_telefono')
    ->orWhereNotNull('reportante_correo')
    ->orWhereNotNull('reportante_rut_norm')
    ->orWhereNotNull('ip_hash'))
```

- La exclusión va en la consulta, así que aplica igual con `--dry-run` y sin él (los excluidos no se cuentan).
- Conservar todo lo demás: `withTrashed()`, exclusión por plazo con su excepción de cámara, `chunkById(500)`,
  escritura directa de sólo `calle_id`, salida con sólo conteos (nunca la dirección).
- Reescribir el docblock de la clase (líneas 16-19): quitar «En producción está PROHIBIDO…» y explicar la exclusión
  (anonimizados a pedido = cerrados sin contacto, de cualquier origen; y los cerrados fuera de plazo salvo cámara).
- PHPStan nivel 8 sin errores nuevos (tipar los closures si PHPStan lo pide; sin `@phpstan-ignore`).

### Verificación

```bash
bash $S/verificar.sh reconocer-calles-anonimizados 1 --rojo 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/Calles/IncidenteConCalleTest.php --filter="anonimizado a pedido"'
# (antes del código: debe FALLAR)
bash $S/verificar.sh reconocer-calles-anonimizados 1 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/Calles/IncidenteConCalleTest.php tests/Feature/AnonimizarDenunciantesTest.php'
bash $S/verificar.sh reconocer-calles-anonimizados 1 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Console/Commands/ReconocerCallesDeIncidentes.php'
bash $S/verificar.sh reconocer-calles-anonimizados 1 './vendor/bin/pint --test app/Console/Commands/ReconocerCallesDeIncidentes.php tests/Feature/Calles/IncidenteConCalleTest.php'
```

Salida esperada: rojo en el primero; los otros tres salen 0 (Pest todo verde, PHPStan `[OK] No errors`, Pint sin
cambios pendientes).

### Criterios de aceptación

- El test nuevo pasa; los existentes de `IncidenteConCalleTest.php` y `AnonimizarDenunciantesTest.php` (incluido
  «reconocer-calles no devuelve la calle a un incidente ya anonimizado») siguen verdes sin modificarse.
- Commit local: `git commit --only -- app/Console/Commands/ReconocerCallesDeIncidentes.php tests/Feature/Calles/IncidenteConCalleTest.php`.

## Tarea 2: levantar la prohibición en DESPLIEGUE.md y registrar el cambio en CHANGELOG

**Archivos:** `docs/DESPLIEGUE.md`, `CHANGELOG.md`.

- `docs/DESPLIEGUE.md:807-812`: reemplazar el ítem «**PROHIBIDO `php artisan incidentes:reconocer-calles` en
  producción**…» por uno que diga, en el mismo estilo (español, viñeta, líneas ≤ 120 columnas):
  - que el comando **ya puede correrse en producción** (opcional, después del despliegue), primero con `--dry-run`,
    que sólo muestra conteos;
  - qué excluye **siempre, también en `--dry-run`**: todo incidente cerrado (resuelto o cancelado) sin ningún dato de
    contacto, de cualquier origen. Ahí caen los anonimizados a pedido (`Persona::anonimizar()` les quita la calle
    junto con el contacto y no deja otra marca), así que ninguno recupera la calle que deduciría dónde vive o estuvo
    quien avisó (Ley 21.719). También excluye los cerrados fuera del plazo de conservación (salvo cámara, #324);
  - el costo: pánicos, cámaras y cierres sin contacto anteriores quedan sin calle;
  - el candado: `tests/Feature/Calles/IncidenteConCalleTest.php`.
  No debe quedar la palabra «PROHIBIDO» asociada a `incidentes:reconocer-calles` en ningún archivo de `docs/`.
- `CHANGELOG.md`, sección `## [Sin publicar]` → `### Seguridad`: agregar como **primer** ítem una entrada con el
  formato de las vecinas (título en negrita, qué pasaba, qué cambia, «**Al desplegar:**», candado). Debe decir que el
  comando excluye siempre, también en simulación, a los anonimizados a pedido (cerrados sin contacto) y que con eso
  se levanta la prohibición de correrlo en producción.

### Verificación

```bash
bash $S/verificar.sh reconocer-calles-anonimizados 2 '! grep -rn "PROHIBIDO.*reconocer-calles" docs app && grep -q "reconocer-calles" CHANGELOG.md && grep -q "IncidenteConCalleTest" docs/DESPLIEGUE.md'
bash $S/verificar.sh reconocer-calles-anonimizados 2 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/DocumentacionAlDiaTest.php'
```

Salida esperada: ambos salen 0.

### Criterios de aceptación

- Commit local: `git commit --only -- docs/DESPLIEGUE.md CHANGELOG.md`.

## Cierre (tarea `final`)

```bash
bash $S/verificar.sh reconocer-calles-anonimizados final 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/Calles/IncidenteConCalleTest.php tests/Feature/AnonimizarDenunciantesTest.php tests/Feature/DocumentacionAlDiaTest.php'
bash $S/verificar.sh reconocer-calles-anonimizados final 'red-team-fuzzer .'
bash $S/verificar.sh reconocer-calles-anonimizados final 'universal-pattern-detector --with-semgrep .'
```

`git status --porcelain` sin cambios propios sin commitear (`phpunit.xml` es `skip-worktree` y no aparece).

## Fuera de alcance

- `Persona::anonimizar()` actualiza `$this->incidentes()`, que excluye los de la papelera: un incidente borrado
  antes de anonimizar conserva su contacto. Es otro defecto; no se toca acá (se reporta aparte).
- Agregar una marca persistente de «anonimizado» al incidente (migración).
- Cambiar `AnonimizarDenunciantes`, `scopeCerradosAntesDe` o `scopeAbiertos`.
- Correr el comando en producción.
- La suite completa, push, PR.

PLAN_LISTO
