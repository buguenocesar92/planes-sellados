He verificado todo el código relevante contra el árbol actual. Aquí va el plan.

# Plan `scaffold-rls-pivotes-tenant` — el pivote del importador lleva clave de tenant, FK compuestas y RLS

Repo `Hefesto-spa/hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-141-emisores`, rama `fix/import-emisores-datos`, HEAD `af9b1f7f` (Tarea 3 del carril `i141-fix-emisores-datos`). Este plan se construye **encima de ese HEAD**, en la misma rama. Slug: `scaffold-rls-pivotes-tenant` → `.superpowers/minimax/scaffold-rls-pivotes-tenant/plan.md` (no se versiona: `.superpowers/` está en `.gitignore:54`).

**Zona sensible: SÍ** (aislamiento de tenant; el defecto se copia a cada módulo importado). Si la revisión la hace solo MiniMax, este plan queda **PROVISIONAL**: sin push, sin PR y sin merge hasta que otra casa lo confirme.

**Quién lo escribió y quién lo sella**: lo escribió el arquitecto de la cadena de esta sesión, que cayó a **MiniMax**
(Codex y Gemini sin cuota; Copilot no se usa en esta sesión), y lo sella **la misma sesión que lo construye**. Por eso el
plan queda **PROVISIONAL**: lo confirma otra casa (Copilot cuenta 2 o Codex), que es la que puede aprobar en zona sensible.
Se sella con `ARQ_CRITICA_PLAN=0` y **con este motivo escrito**, como manda la skill («si ningún crítico responde no se
sella: la salida explícita es `ARQ_CRITICA_PLAN=0` y el porqué escrito en el plan»). Lo que la otra casa tiene que mirar
primero está en «Crítica» más abajo: la FK compuesta contra el `UNIQUE (tenant, primaria)` del extremo, el `down` del
pivote y el orden de los hooks del pivote.

**Entrega atómica con `i141-fix-emisores-datos`**: la columna NOT NULL y el `WITH CHECK` del pivote rompen `attach()` si no entra el relleno de `PivoteDeTenant` (las dos cosas entran en la Tarea 1 de este plan). Mismo PR, misma rama. Push, PR y merge los hace el arquitecto.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos se corren desde la raíz del worktree, **en serie** (el candado de `verificar.sh` es por slug).

---

## Diagnóstico

### D1 — la tabla pivote se emite sin clave de tenant, sin FK compuestas y sin RLS

- `generador/Importador/Emisor/MigracionPortableEmitter.php:276-322` (`pivotes()`): arma la tabla pivote con **las dos FK simples** (`:311-315`, `->constrained(...)->cascadeOnDelete()`) y la primaria compuesta (`:316-317`). Nada más: no hay columna de tenant, ni FK compuesta, ni RLS.
- `generador/Importador/Emisor/MigracionPortableEmitter.php:57-59` (en `emitir()`): los pivotes se emiten con `null` como clave de tenant. `archivo()` (`:339-384`) solo emite la RLS cuando esa clave no es `null` (`:341-342`), y por eso el pivote nunca recibe ni el `ENABLE`/`FORCE`/`CREATE POLICY` (`:362-371`) ni el `down` que deja la política (`:374-380`).
- El hueco es real: `generador/Importador/Emisor/ModeloEloquentEmitter.php:419-421` emite `belongsToMany(...)` y, cuando al menos un extremo está aislado, `->using(PivoteDeTenant::class)` (`:421`, con `:423` para el `@return` genérico). El pivote se guarda como modelo, pero **la fila no dice de qué tenant es**: en MariaDB y SQLite (sin RLS) el único control es el modelo, y en PostgreSQL la tabla pivote no tiene política que filtre.
- El corpus no tapa el hueco, y por eso **los dorados no cambian**:
  - `tests/Generador/fixtures/ir/validos/multitenant_sin_rls.json:9` → `"multi_tenant_key": null`, luego `Esquema::esAislada()` (`generador/Importador/Emisor/Datos/Esquema.php:117-120`) es siempre `false` y su pivote `alumno_curso` se queda como está (`tests/Generador/fixtures/emisores/academia/database/migrations/0003_create_alumno_curso_table.php:18-22`: dos FK simples y la primaria, sin `tenant_id`).
  - `tests/Generador/fixtures/ir/validos/veterinaria.json:105-115` y `:223-231`: veterinaria no tiene ninguna `belongsToMany`.
  - Ningún módulo del corpus tiene un pivote con extremo aislado → `tests/Generador/fixtures/emisores/{academia,veterinaria}` y `tests/Generador/fixtures/modulos/veterinaria` **no cambian** (lo comprueba `tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php:50-58`, que compara el árbol emitido completo con el dorado, y `MigracionPortableEmitterTest.php:16-18`).

### D2 — `PivoteDeTenant` valida los extremos pero no llena (ni puede) la columna de tenant

- `generador/Importador/Emisor/AlcanceDeTenantEmitter.php:221-278` (constante `PIVOTE`): `:240` `final class PivoteDeTenant extends Pivot`; `:242-252` `booted()` con los hooks `creating` (`:244-246`) y `updating` (`:247-251`); `:255-276` `exigirExtremosDelTenant()`, que exige que cada extremo aislado sea del tenant actual (`:266-275`) y falla cerrada sin tenant (`:258-260`).
- Lo que falta es exactamente la columna: hoy el pivote valida **a quién** se enlaza, pero la fila no queda **de qué tenant** es.
- El acuerdo ya está escrito, no es una decisión nueva: `.superpowers/minimax/i141-fix-emisores-datos/PENDIENTE-RESELLADO.md:2-8` — «Pone la columna de tenant en el pivote con el nombre de la clave del módulo (`$esquema->claveTenant`), NOT NULL y del tipo de la clave de los padres; además FK compuestas y RLS ENABLE+FORCE con WITH CHECK», «`PivoteDeTenant::creating` tiene que RELLENAR esa columna con el tenant actual (o el de `comoTenant`) antes de validar los extremos», «El nombre de la columna lo emite el emisor como constante, no va fijo en el código».
- Y el carril hermano lo dejó explícito: `.superpowers/minimax/i141-fix-emisores-datos/plan.md:1946-1958` (Fuera de alcance): «La defensa en la base de los pivotes (columna de tenant NOT NULL en la tabla pivote, FK compuesta y RLS con `WITH CHECK`) y el relleno de esa columna en `PivoteDeTenant`: plan `scaffold-rls-pivotes-tenant`».

### D3 — el motor de Eloquent sí pasa por el modelo: el relleno es posible y llega al INSERT

Verificado en el `vendor/` de este worktree (Laravel 13.42.0):

- `vendor/laravel/framework/src/Illuminate/Database/Eloquent/Relations/Concerns/InteractsWithPivotTable.php:336-341` (`attach()`: con `$this->using` → `attachUsingCustomClass()`), `:376-385` (`attachUsingCustomClass()` → `$this->newPivot($record, false)->save()`), `:99-147` (`sync()` → `attachNew()` → `attach()`), `:267-286` (`updateExistingPivot()`: con `$this->using` → `updateExistingPivotUsingCustomClass()` → `$pivot->fill($attributes)->save()`).
- `vendor/laravel/framework/src/Illuminate/Database/Eloquent/Model.php:1630-1655` (`performInsert()`): el evento `creating` (`:1636`) se dispara **antes** de `getAttributesForInsert()` (`:1650`) → lo que el hook escriba va en el INSERT.
- `vendor/laravel/framework/src/Illuminate/Database/Eloquent/Relations/Pivot.php:24` (`protected $guarded = []`) → `fill()` no filtra la columna de tenant.
- `vendor/laravel/framework/src/Illuminate/Database/Eloquent/Relations/Concerns/AsPivot.php:16-23` (`pivotParent`, `pivotRelated`) → de ahí saca `exigirExtremosDelTenant()` los dos extremos.

### D4 — lo que ya existe y hay que reutilizar (no reescribir)

- `MigracionPortableEmitter::archivo()` (`:339-384`) ya sabe emitir la RLS de una tabla con clave de tenant: `ENABLE` + `FORCE` + `CREATE POLICY ... USING ... WITH CHECK` (`:362-371`) y el `down` que deja la política (`:374-380`). `FUNCION_DE_TENANT` (`:23-37`) es la función que falla cerrado.
- `MigracionPortableEmitter::sentenciasPostgres()` (`:72-112`) ya emite, para cada entidad aislada, el `UNIQUE ("tenant_id", "id")` (`:80-83`) que es el **destino** de la FK compuesta del pivote, y el `CHECK` cuando la primaria del destino es su propia clave de tenant (`:91-95`).

### D5 — por qué la columna del pivote no necesita una constante nueva

`AlcanceDeTenant::CLAVE` (`AlcanceDeTenantEmitter.php:45`) ya vale la clave de tenant del módulo (`$esquema->claveTenant`, la misma que `Esquema::claveTenant`). La columna del pivote se llama **exactamente igual** (requisito del objetivo y del acuerdo D2). El `PivoteDeTenant` emitido usa `AlcanceDeTenant::CLAVE` y no hace falta ningún placeholder nuevo en la plantilla `PIVOTE`.

---

## Patrones de diseño (Refactoring Guru)

**No.** La solución no introduce familia de clases ni indirección nueva: extiende dos emisores privados que ya existen (`pivotes()` y `archivo()`, que ya sabe emitir la RLS) y añade dos eventos de modelo (`creating`/`updating`) sobre una subclase de `Pivot` que ya existe. Revisado el catálogo local (`claude-arquitecto.sh patron`): **Strategy/State** no aplican (no hay `switch`/`match` de 3+ ramas: el `match` de tipos es el mismo que ya usa `columna()`); **Factory Method/Abstract Factory/Adapter/Facade/Decorator** no aplican (no hay `new` de servicios externos, ni API externa que envolver, ni 6+ dependencias, ni preocupación transversal); **Chain of Responsibility** no aplica; **Builder/DTO** no aplica (la estructura que devuelve `pivotes()` tiene 3 claves y va con `array{...}` tipado en el PHPDoc, no es un array asociativo sin tipar ni una firma de más de 5 argumentos).

Lo que **sí** hay que tratar es un *smell*, no un patrón: `pivotes()` pasa de 50 líneas → se extraen tres métodos privados con nombre (`campoDeTenant()`, `columnaDeTenant()`, `sentenciasDePivote()`), que es el tratamiento que la ficha de **Long Method / Command · Extract Method** indica («Conveniente cuando un método supera las 50 líneas: extrae la operación a un método privado»; umbral: más de 50 líneas). `MigracionPortableEmitter` queda sobre 350 líneas pero con una sola responsabilidad (emitir migraciones portables), así que **Extract Class** no conviene por tamaño.

---

## Tarea 1 — El pivote con extremo aislado lleva columna de tenant, y `PivoteDeTenant` la rellena

Cubre el requisito 2 del objetivo y la mitad del 1 (la columna). **Atómica con la columna NOT NULL**: la columna y su relleno no se separan, porque la columna NOT NULL sin el relleno rompe `attach()` (`vendor/.../InteractsWithPivotTable.php:376-385`).

**Rutas permitidas (3):** `generador/Importador/Emisor/MigracionPortableEmitter.php`, `generador/Importador/Emisor/AlcanceDeTenantEmitter.php`, `tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php`.

**Pasos**

1. Crear los tests de aceptación (se copian tal cual y no se ajustan después). Añadir al final de `tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php` los casos 1-7 de abajo, y **añadir** los dos `use` que faltan al bloque de imports del archivo (junto a los que ya están, orden alfabético: `EmisoresDeDatos`, `ErrorDeEmision`, `MigracionPortableEmitter`):

```php
use Generador\Importador\Emisor\ErrorDeEmision;
use Generador\Importador\Emisor\MigracionPortableEmitter;
```

2. Rojo (tests creados, emisores sin tocar):

```bash
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 1 --rojo '~/bin/carga-segura srpt-rojo-1 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'
```
   → sale distinto de 0: **fallan 6 de los 7 casos nuevos**; el séptimo («un pivote sin ningún extremo aislado no lleva columna de tenant ni RLS») **pasa** (es la guarda de regresión: hoy ese pivote tampoco lleva nada). Los 13 casos que ya estaban pasan. Los 6 rojos fallan por lo que toca: cuatro por `QueryException` (la columna `tenant_id` no existe todavía) y dos por falta de excepción.

3. Editar los emisores. Cada bloque «Antes» es texto del árbol actual y debe aparecer literal y una sola vez; si no, `bloqueo.md` con el archivo y el bloque, y PARA (no lo «adaptes»).

**Edición 1.1** — `generador/Importador/Emisor/MigracionPortableEmitter.php` (el paso que emite los pivotes, en `emitir()`).

Antes (debe aparecer literal y una sola vez):
```php
        foreach ($this->pivotes($esquema) as $pivote => $columnas) {
            $archivos[] = $this->archivo(++$numero, $esquema->slug, $pivote, $columnas, null);
        }
```
Después:
```php
        foreach ($this->pivotes($esquema) as $pivote => $datos) {
            $archivos[] = $this->archivo(++$numero, $esquema->slug, $pivote, $datos['columnas'], $datos['claveTenant'], $datos['sentencias']);
        }
```

**Edición 1.2** — `generador/Importador/Emisor/MigracionPortableEmitter.php` (docblock y tipo de retorno de `pivotes()`).

Antes (literal y una sola vez):
```php
    /**
     * Tablas pivote de las relaciones belongsToMany, ordenadas por nombre.
     *
     * @return array<string, list<string>>
     */
    private function pivotes(Esquema $esquema): array
```
Después:
```php
    /**
     * Tablas pivote de las relaciones belongsToMany, ordenadas por nombre. Un pivote con al menos un extremo aislado
     * lleva su propia columna de tenant (el mismo nombre y tipo que la clave de tenant del extremo aislado), porque
     * sin ella un vínculo podría enlazar una fila del tenant A con una del tenant B.
     *
     * @return array<string, array{columnas: list<string>, claveTenant: ?string, sentencias: list<string>}>
     */
    private function pivotes(Esquema $esquema): array
```

**Edición 1.3** — `generador/Importador/Emisor/MigracionPortableEmitter.php` (el final de `pivotes()`).

Antes (literal y una sola vez):
```php
        $pivotes = [];
        foreach ($declarados as $pivote => [$a, $b]) {
            Guardia::derivado($pivote);
            $lineas = [];
            foreach ([$a, $b] as $lado) {
                Guardia::derivado("{$pivote}_{$lado['columna']}_foreign");
                Guardia::identificador($lado['columna'], 'columna de pivote');
                $lineas[] = '$table->'.$this->tipoDeForanea($lado['entidad']->primaria()->tipo)."('{$lado['columna']}')".$this->constrained($lado['entidad']).'->cascadeOnDelete();';
            }
            Guardia::derivado("{$pivote}_{$a['columna']}_{$b['columna']}_primary");
            $lineas[] = "\$table->primary(['{$a['columna']}', '{$b['columna']}']);";
            $pivotes[$pivote] = $lineas;
        }

        return $pivotes;
    }
```
Después:
```php
        $pivotes = [];
        foreach ($declarados as $pivote => [$a, $b]) {
            Guardia::derivado($pivote);
            $aislados = [];
            foreach ([$a, $b] as $lado) {
                if ($esquema->esAislada($lado['entidad'])) {
                    $aislados[] = $lado;
                }
            }
            $clave = $aislados === [] ? null : (string) $esquema->claveTenant;
            $lineas = [];
            if ($clave !== null) {
                $lineas[] = $this->columnaDeTenant($pivote, $this->campoDeTenant($esquema, $pivote, $aislados));
            }
            foreach ([$a, $b] as $lado) {
                Guardia::derivado("{$pivote}_{$lado['columna']}_foreign");
                Guardia::identificador($lado['columna'], 'columna de pivote');
                $lineas[] = '$table->'.$this->tipoDeForanea($lado['entidad']->primaria()->tipo)."('{$lado['columna']}')".$this->constrained($lado['entidad']).'->cascadeOnDelete();';
            }
            Guardia::derivado("{$pivote}_{$a['columna']}_{$b['columna']}_primary");
            $lineas[] = "\$table->primary(['{$a['columna']}', '{$b['columna']}']);";
            $pivotes[$pivote] = [
                'columnas' => $lineas,
                'claveTenant' => $clave,
                'sentencias' => [],
            ];
        }

        return $pivotes;
    }
```
   (La clave `'sentencias' => []` la llena la Tarea 2; la Tarea 1 deja la columna y el relleno, y nada de SQL crudo.)

**Edición 1.4** — `generador/Importador/Emisor/MigracionPortableEmitter.php` (dos métodos nuevos, justo después de `firma()`).

Antes (literal y una sola vez):
```php
    /**
     * @param  list<array{columna: string, entidad: Entidad}>  $columnas
     */
    private static function firma(array $columnas): string
    {
        $partes = array_map(fn (array $c) => $c['columna'].'>'.$c['entidad']->nombre, $columnas);
        sort($partes, SORT_STRING);

        return implode(',', $partes);
    }
```
Después (ese bloque, más los dos métodos siguientes):
```php
    /**
     * @param  list<array{columna: string, entidad: Entidad}>  $columnas
     */
    private static function firma(array $columnas): string
    {
        $partes = array_map(fn (array $c) => $c['columna'].'>'.$c['entidad']->nombre, $columnas);
        sort($partes, SORT_STRING);

        return implode(',', $partes);
    }

    /**
     * El campo de tenant del extremo aislado: el pivote tiene una sola columna de tenant, así que los dos extremos
     * aislados tienen que usar claves de tenant del mismo tipo.
     *
     * @param  list<array{columna: string, entidad: Entidad}>  $aislados
     */
    private function campoDeTenant(Esquema $esquema, string $pivote, array $aislados): Campo
    {
        $campo = null;
        foreach ($aislados as $lado) {
            $propio = $lado['entidad']->campo((string) $esquema->claveTenant);
            if ($propio === null) {
                throw new ErrorDeEmision("La entidad aislada {$lado['entidad']->nombre} no tiene la clave de tenant.");
            }
            if ($campo === null) {
                $campo = $propio;

                continue;
            }
            if ($campo->tipo !== $propio->tipo) {
                throw new ErrorDeEmision("Los dos extremos aislados del pivote {$pivote} tienen claves de tenant de tipos distintos.");
            }
        }

        if ($campo === null) {
            throw new ErrorDeEmision("El pivote {$pivote} no tiene ningún extremo aislado.");
        }

        return $campo;
    }

    /** Columna de tenant del pivote: el mismo nombre y tipo que la clave de tenant del extremo aislado, y NOT NULL. */
    private function columnaDeTenant(string $pivote, Campo $campo): string
    {
        $n = $campo->nombre;
        $linea = '$table->'.match ($campo->tipo) {
            'uuid' => "uuid('{$n}')",
            'string' => "string('{$n}', ".($campo->longitud ?? 255).')',
            'int' => "integer('{$n}')",
            'bigint' => "bigInteger('{$n}')",
            'enum' => "string('{$n}', ".self::largoDeEnum($campo).')',
            default => throw new ErrorDeEmision("La clave de tenant {$n} de tipo {$campo->tipo} no se puede emitir en el pivote {$pivote}."),
        };

        return $linea.';';
    }
```

**Edición 1.5** — `generador/Importador/Emisor/AlcanceDeTenantEmitter.php` (plantilla `PIVOTE`: docblock, `booted()` y el método nuevo).

Antes (literal y una sola vez):
```php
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
```
Después:
```php
/**
 * Pivote de las relaciones belongsToMany con al menos un extremo aislado por tenant. La tabla del pivote lleva su
 * propia columna de tenant (AlcanceDeTenant::CLAVE, el mismo nombre que la clave de tenant del módulo) y la clave
 * foránea de cada extremo solo mira el id: sin esto, un attach o un sync podría enlazar una fila del tenant A con una
 * del tenant B. Al crear el vínculo (attach, sync, toggle, save) la columna de tenant se rellena con el tenant actual
 * y se rechaza un tenant distinto; al cambiar uno de sus dos extremos, cada extremo aislado debe ser del tenant
 * actual; si no hay tenant, falla cerrada. Un extremo sin scope de tenant (un catálogo compartido) no se comprueba.
 * Al actualizar, la columna de tenant no se puede cambiar. Solo cubre lo que pasa por Eloquent: un insert directo con
 * el query builder no dispara el hook.
 *
 * Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
 */
final class PivoteDeTenant extends Pivot
{
    protected static function booted(): void
    {
        static::creating(function (self $pivote): void {
            $pivote->fijarTenant();
            $pivote->exigirExtremosDelTenant();
        });
        static::updating(function (self $pivote): void {
            if ($pivote->isDirty(AlcanceDeTenant::CLAVE)) {
                throw new AuthorizationException('No se puede mover un vínculo a otro tenant.');
            }
            if ($pivote->isDirty([$pivote->getForeignKey(), $pivote->getRelatedKey()])) {
                $pivote->exigirExtremosDelTenant();
            }
        });
    }

    /**
     * Fija la columna de tenant del vínculo con el tenant actual (o el de comoTenant): sin ella, la fila del pivote
     * no sabría de qué tenant es. Un tenant distinto al actual se rechaza; sin tenant, no se crea nada.
     */
    private function fijarTenant(): void
    {
        $tenant = AlcanceDeTenant::tenantActual();
        if ($tenant === null) {
            throw new AuthorizationException('No hay tenant para el vínculo.');
        }

        $valor = $this->getAttribute(AlcanceDeTenant::CLAVE);
        if ($valor === null || $valor === '') {
            $this->setAttribute(AlcanceDeTenant::CLAVE, $tenant);

            return;
        }

        if (! is_scalar($valor) || (string) $valor !== $tenant) {
            throw new AuthorizationException('No se puede crear un vínculo en otro tenant.');
        }
    }
```
   (`fijarTenant()` va **antes** de `exigirExtremosDelTenant()`: es el orden que fijó el acuerdo D2. `AlcanceDeTenant::CLAVE` no necesita placeholder nuevo: ya vale la clave de tenant del módulo, que es el nombre de la columna del pivote.)

4. `vendor/bin/pint --dirty --format agent` (el hook de Pint borra un `use` que no se use: los dos `use` nuevos se añaden en el mismo paso que los casos que los usan).

5. Comprobar que el árbol cambió exactamente en los 3 archivos declarados:

```bash
git add -- tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php "
```
   Si algo no se cumple, `bloqueo.md` con la salida de `git status --short` y PARA.

6. Commit:

```bash
git -c core.fsmonitor=false commit -m "fix(importador): el pivote con extremo aislado lleva columna de tenant y el modelo la rellena" --only -- generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php
```

7. Verdes, cada uno con `1`, **en serie**:

   - `bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 1 '~/bin/carga-segura srpt-pest-1 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php tests/Generador/Importador/Emisores/HashYTenantEmitterTest.php tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php'`
   - `bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 1 '~/bin/carga-segura srpt-amplio -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/ConvivenciaDeEmisoresTest.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php tests/Generador/Importador/Emisores/EdicionConCifradosTest.php tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php tests/Generador/Importador/Emisores/EmisoresUiSinEfectosTest.php tests/Generador/Importador/Emisores/FastApiModuleEmitterTest.php tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php tests/Generador/Importador/Emisores/HashYTenantEmitterTest.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php tests/Generador/Importador/Emisores/NombresYEsquemaTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/Importador/Emisores/ReglasUiTest.php tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php tests/Generador/Importador/Emisores/TestModuloEmitterTest.php tests/Generador/Importador/Emisores/TypeSpecModuloEmitterTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php'`
   - `bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 1 '~/bin/carga-segura srpt-phpstan -- env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
   - `bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 1 'vendor/bin/pint --test generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'`
   - `bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 1 'T="$(mktemp -d)" && trap "rm -rf $T" EXIT && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria'`
   - `bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 1 'U="$(mktemp -d)" && trap "rm -rf $U" EXIT && SCAFFOLD_MODULOS_DIR="$U" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/multitenant_sin_rls.json --reemplazar --json >/dev/null && for f in $(cd tests/Generador/fixtures/emisores/academia && find . -type f); do cmp "$U/academia/$f" "tests/Generador/fixtures/emisores/academia/$f" || exit 1; done'`
   - `bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 1 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php "'`

   **Salida esperada de los verdes:** todos con `exit=0`. Los dos de fixtures **no cambian nada** (el `diff -r` vacío y el `cmp` sin diferencias): el corpus no tiene ningún pivote con extremo aislado (D1), así que sus dorados siguen byte a byte igual.

**Criterios de aceptación de la Tarea 1**

- La migración del pivote con al menos un extremo aislado lleva la columna de tenant **NOT NULL**, con el nombre y el tipo de la clave de tenant del módulo (`$table->uuid('tenant_id');` para una clave `uuid`).
- Un pivote **sin** ningún extremo aislado no cambia: ni columna de tenant ni RLS (lo cubren `EmisoresDeDatosTest.php:50-58` y `MigracionPortableEmitterTest.php:16-18`, y el caso nuevo explícito).
- `attach`, `sync` y `updateExistingPivot` guardan la fila del pivote con la columna de tenant = tenant actual (o el de `comoTenant`).
- Un `tenant_id` explícito distinto del actual al crear el vínculo lanza `AuthorizationException('No se puede crear un vínculo en otro tenant.')` y no deja fila.
- Actualizar la columna de tenant del vínculo lanza `AuthorizationException('No se puede mover un vínculo a otro tenant.')` y la fila sigue con su tenant.
- Sin tenant sigue lanzando `AuthorizationException('No hay tenant para el vínculo.')` (el caso que ya existía no cambia de mensaje).
- `ErrorDeEmision` cuando los dos extremos aislados tienen claves de tenant de tipos distintos.
- PHPStan nivel 8 en `[OK] No errors` y `pint --test` en `passed`.

---

## Tarea 2 — La base hace cumplir el aislamiento del pivote: FK compuestas, RLS y los rechazos de la emisión

Cubre el resto del requisito 1 y el requisito 3 del objetivo. No toca el modelo: solo `MigracionPortableEmitter.php` y los tests.

**Rutas permitidas (2):** `generador/Importador/Emisor/MigracionPortableEmitter.php`, `tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php`.

**Pasos**

1. Crear los tests de aceptación: añadir al final de `tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php` los casos 8 y 9 de abajo (los `use` que hacen falta ya están desde la Tarea 1).

2. Rojo (tests creados, emisor sin tocar):

```bash
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 2 --rojo '~/bin/carga-segura srpt-rojo-2 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'
```
   → sale distinto de 0: **fallan los 2 casos nuevos** (el de la FK compuesta + RLS + `down`, y el del `ErrorDeEmision` con la primaria igual a la clave de tenant); los 20 casos anteriores pasan.

3. Editar el emisor.

**Edición 2.1** — `generador/Importador/Emisor/MigracionPortableEmitter.php` (la línea que llena `'sentencias'`).

Antes (literal y una sola vez):
```php
            $pivotes[$pivote] = [
                'columnas' => $lineas,
                'claveTenant' => $clave,
                'sentencias' => [],
            ];
```
Después:
```php
            $pivotes[$pivote] = [
                'columnas' => $lineas,
                'claveTenant' => $clave,
                'sentencias' => $clave === null ? [] : $this->sentenciasDePivote($pivote, $aislados, $clave),
            ];
```

**Edición 2.2** — `generador/Importador/Emisor/MigracionPortableEmitter.php` (el método nuevo, justo después de `columnaDeTenant()`).

Antes (literal y una sola vez):
```php
        return $linea.';';
    }
```
   (el final de `columnaDeTenant()`)
Después:
```php
        return $linea.';';
    }

    /**
     * Sentencias PostgreSQL del pivote: por cada extremo aislado, la FK compuesta con la columna de tenant. El
     * destino (la tabla del extremo) ya tiene su UNIQUE (tenant, primaria), que emite `sentenciasPostgres()`; la RLS
     * y el `down` que la deja los pone `archivo()` con la clave de tenant.
     *
     * @param  list<array{columna: string, entidad: Entidad}>  $aislados
     * @return list<string>
     */
    private function sentenciasDePivote(string $pivote, array $aislados, string $clave): array
    {
        $sentencias = [];
        foreach ($aislados as $lado) {
            $primaria = $lado['entidad']->primaria()->nombre;
            if ($primaria === $clave) {
                throw new ErrorDeEmision("El pivote {$pivote} no se puede aislar: la primaria de {$lado['entidad']->tabla} es su clave de tenant.");
            }
            $nombre = Guardia::derivado("{$pivote}_{$lado['columna']}_tenant_foreign");
            $sentencias[] = "ALTER TABLE \"{$pivote}\" ADD CONSTRAINT \"{$nombre}\" FOREIGN KEY (\"{$clave}\", \"{$lado['columna']}\") REFERENCES \"{$lado['entidad']->tabla}\" (\"{$clave}\", \"{$primaria}\") ON DELETE CASCADE";
        }

        return $sentencias;
    }
```
   (El `ON DELETE CASCADE` es el mismo que el de las FK simples del pivote, `:314` de la versión actual.)

4. `vendor/bin/pint --dirty --format agent`.

5. Comprobar que el árbol cambió exactamente en los 2 archivos declarados:

```bash
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php "
```

6. Commit:

```bash
git -c core.fsmonitor=false commit -m "fix(importador): el pivote aislado lleva FK compuestas y RLS del tenant, y la emisión rechaza los pivotes que no se pueden aislar" --only -- generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php
```

7. Verdes, cada uno con `2`, **en serie**: los mismos siete comandos de la Tarea 1 con `2` en lugar de `1`, y el chequeo de archivos del commit ajustado:

```bash
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 2 '~/bin/carga-segura srpt-pest-2 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php tests/Generador/Importador/Emisores/HashYTenantEmitterTest.php tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 2 '~/bin/carga-segura srpt-amplio -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/ConvivenciaDeEmisoresTest.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php tests/Generador/Importador/Emisores/EdicionConCifradosTest.php tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php tests/Generador/Importador/Emisores/EmisoresUiSinEfectosTest.php tests/Generador/Importador/Emisores/FastApiModuleEmitterTest.php tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php tests/Generador/Importador/Emisores/HashYTenantEmitterTest.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php tests/Generador/Importador/Emisores/NombresYEsquemaTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/Importador/Emisores/ReglasUiTest.php tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php tests/Generador/Importador/Emisores/TestModuloEmitterTest.php tests/Generador/Importador/Emisores/TypeSpecModuloEmitterTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 2 '~/bin/carga-segura srpt-phpstan -- env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 2 'vendor/bin/pint --test generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 2 'T="$(mktemp -d)" && trap "rm -rf $T" EXIT && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 2 'U="$(mktemp -d)" && trap "rm -rf $U" EXIT && SCAFFOLD_MODULOS_DIR="$U" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/multitenant_sin_rls.json --reemplazar --json >/dev/null && for f in $(cd tests/Generador/fixtures/emisores/academia && find . -type f); do cmp "$U/academia/$f" "tests/Generador/fixtures/emisores/academia/$f" || exit 1; done'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 2 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php "'
```

**Criterios de aceptación de la Tarea 2**

- La migración del pivote con extremo aislado lleva, por cada extremo aislado, `ALTER TABLE "<pivote>" ADD CONSTRAINT "<pivote>_<columna>_tenant_foreign" FOREIGN KEY ("tenant_id", "<columna>") REFERENCES "<tabla>" ("tenant_id", "<primaria>") ON DELETE CASCADE`.
- La misma migración lleva `ENABLE ROW LEVEL SECURITY`, `FORCE ROW LEVEL SECURITY` y `CREATE POLICY "<pivote>_tenant" ... USING ("tenant_id"::text = hefesto_tenant_actual()) WITH CHECK (...)`, y su `down` deja la política (`DROP POLICY IF EXISTS`, `NO FORCE`, `DISABLE`).
- `ErrorDeEmision` cuando la primaria de un extremo aislado **es** su clave de tenant (no se puede armar la FK compuesta).
- Un pivote sin extremo aislado no cambia.
- PHPStan nivel 8 en `[OK] No errors` y `pint --test` en `passed`.

---

## Los tests de aceptación (completos, se copian tal cual)

Van al final de `tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php`. Los casos 1-7 son de la Tarea 1; los casos 8-9, de la Tarea 2.

```php
it('el vínculo guarda en su columna de tenant el tenant actual', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());

    expect(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});

it('un tenant distinto en la columna del vínculo se rechaza y no deja fila', function () {
    $ajeno = fn () => $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey(), ['tenant_id' => 't-a']);

    expect($ajeno)->toThrow(AuthorizationException::class, 'No se puede crear un vínculo en otro tenant.');
    expect(DB::table('articulo_etiqueta')->count())->toBe(0);
});

it('el vínculo no se puede mover a otro tenant al actualizarlo', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());

    $mover = fn () => $this->articuloDeB->etiquetas()->updateExistingPivot($this->etiquetaDeB->getKey(), ['tenant_id' => 't-a']);

    expect($mover)->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});

it('con la vía explícita comoTenant la columna del vínculo queda con ese tenant', function () {
    Auth::forgetUser();

    AlcanceDeTenant::comoTenant('t-b', fn () => $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey()));

    expect(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});

it('la migración del pivote lleva su columna de tenant, con el nombre y el tipo de la clave del módulo', function () {
    $mapa = emisoresMapa((new MigracionPortableEmitter)->emitir(emisoresIrDe(pivoteIr())));
    $php = $mapa['database/migrations/0003_create_articulo_etiqueta_table.php'];

    expect($php)->toContain("\$table->uuid('tenant_id');")
        ->and($php)->not->toContain("\$table->uuid('tenant_id')->nullable();");
});

it('un pivote sin ningún extremo aislado no lleva columna de tenant ni RLS', function () {
    $mapa = emisoresMapa((new MigracionPortableEmitter)->emitir(emisoresIrDe(pivoteIr(false, false, 'pivotes_plano'))));
    $php = $mapa['database/migrations/0003_create_articulo_etiqueta_table.php'];

    expect($php)->not->toContain('tenant_id')
        ->and($php)->not->toContain('ROW LEVEL SECURITY');
});

it('la emisión rechaza un pivote cuyos extremos aislados tienen claves de tenant de tipos distintos', function () {
    $ir = emisoresIrBase([
        emisoresEntidad('Articulo', 'articulos', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('tenant_id', 'uuid')], [['type' => 'belongsToMany', 'target' => 'Etiqueta', 'foreign_key' => 'articulo_id', 'pivot_table' => 'articulo_etiqueta']]),
        emisoresEntidad('Etiqueta', 'etiquetas', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('tenant_id', 'string')], [['type' => 'belongsToMany', 'target' => 'Articulo', 'foreign_key' => 'etiqueta_id', 'pivot_table' => 'articulo_etiqueta']]),
    ]);
    $ir['entities'][0]['rls_isolated'] = true;
    $ir['entities'][1]['rls_isolated'] = true;
    $ir['module']['multi_tenant_key'] = 'tenant_id';

    expect(fn () => (new MigracionPortableEmitter)->emitir(emisoresIrDe($ir)))
        ->toThrow(ErrorDeEmision::class, 'Los dos extremos aislados del pivote articulo_etiqueta tienen claves de tenant de tipos distintos.');
});

it('la migración del pivote lleva la FK compuesta de cada extremo aislado y la RLS del tenant', function () {
    $mapa = emisoresMapa((new MigracionPortableEmitter)->emitir(emisoresIrDe(pivoteIr())));
    $php = $mapa['database/migrations/0003_create_articulo_etiqueta_table.php'];

    expect($php)->toContain('DB::statement(\'ALTER TABLE "articulo_etiqueta" ADD CONSTRAINT "articulo_etiqueta_articulo_id_tenant_foreign" FOREIGN KEY ("tenant_id", "articulo_id") REFERENCES "articulos" ("tenant_id", "id") ON DELETE CASCADE\');')
        ->and($php)->toContain('DB::statement(\'ALTER TABLE "articulo_etiqueta" ADD CONSTRAINT "articulo_etiqueta_etiqueta_id_tenant_foreign" FOREIGN KEY ("tenant_id", "etiqueta_id") REFERENCES "etiquetas" ("tenant_id", "id") ON DELETE CASCADE\');')
        ->and($php)->toContain('DB::statement(\'ALTER TABLE "articulo_etiqueta" ENABLE ROW LEVEL SECURITY\');')
        ->and($php)->toContain('DB::statement(\'ALTER TABLE "articulo_etiqueta" FORCE ROW LEVEL SECURITY\');')
        ->and($php)->toContain('DB::statement(\'CREATE POLICY "articulo_etiqueta_tenant" ON "articulo_etiqueta" USING ("tenant_id"::text = hefesto_tenant_actual()) WITH CHECK ("tenant_id"::text = hefesto_tenant_actual())\');')
        ->and($php)->toContain('DB::statement(\'DROP POLICY IF EXISTS "articulo_etiqueta_tenant" ON "articulo_etiqueta"\');')
        ->and($php)->toContain('DB::statement(\'ALTER TABLE "articulo_etiqueta" NO FORCE ROW LEVEL SECURITY\');')
        ->and($php)->toContain('DB::statement(\'ALTER TABLE "articulo_etiqueta" DISABLE ROW LEVEL SECURITY\');');
});

it('la emisión rechaza un pivote cuyo extremo aislado tiene la clave de tenant como primaria', function () {
    $ir = emisoresIrBase([
        emisoresEntidad('Articulo', 'articulos', [emisoresCampo('tenant_id', 'uuid', ['primary' => true]), emisoresCampo('nombre', 'string', ['length' => 60])], [['type' => 'belongsToMany', 'target' => 'Etiqueta', 'foreign_key' => 'articulo_id', 'pivot_table' => 'articulo_etiqueta']]),
        emisoresEntidad('Etiqueta', 'etiquetas', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('nombre', 'string', ['length' => 60])], [['type' => 'belongsToMany', 'target' => 'Articulo', 'foreign_key' => 'etiqueta_id', 'pivot_table' => 'articulo_etiqueta']]),
    ]);
    $ir['entities'][0]['rls_isolated'] = true;
    $ir['module']['multi_tenant_key'] = 'tenant_id';

    expect(fn () => (new MigracionPortableEmitter)->emitir(emisoresIrDe($ir)))
        ->toThrow(ErrorDeEmision::class, 'El pivote articulo_etiqueta no se puede aislar: la primaria de articulos es su clave de tenant.');
});
```

**Nota sobre el host (por qué el bloque de PostgreSQL se mide por texto).** En este host hay MariaDB real (`127.0.0.1:3306`) y **no** PostgreSQL (el PHP de este host no tiene `pdo_pgsql`): el SQL crudo de la RLS y de las FK compuestas **no se puede ejecutar aquí**. Por eso los casos 5, 6, 8 y 9 son **de texto** (verifican lo que el emisor escribe, byte a byte) y el comportamiento en runtime se mide en SQLite (casos 1-4 y 7), donde la columna NOT NULL y el relleno sí se ejecutan de verdad. **El rojo del bloque PostgreSQL (la política y las FK compuestas ejecutándose contra un PostgreSQL real) lo mide el arquitecto en la CI** (`gh pr checks`, job «Proyecto generado (postgres, stan + test)»); ese caso no se puede marcar en verde en este host y no debe fingirse.

---

## Extensión por hallazgo de seguridad (8-dic): la puerta del tenant no puede depender solo de los eventos del modelo

**Por qué se extiende un plan ya sellado.** El revisor de seguridad automático marcó **fail-open** la guarda del
pivote que dejó la Tarea 1: `PivoteDeTenant::booted()` cubre la **creación** (hook `creating`, que rellena la columna
de tenant y rechaza un tenant distinto) y la **modificación por evento** (hook `updating`, que rechaza cualquier
cambio de la columna), pero una **actualización en masa** por el query builder
(`PivoteDeTenant::where(...)->update(['tenant_id' => ...])`) **no dispara ningún evento del modelo**, así que se
saltaba la guarda: el vínculo se podía mover a otro tenant por esa vía. La extensión se escribe **antes** de la
revisión, con su justificación, y el plan se vuelve a sellar: el revisor compara contra esta versión, que es la que
se sella y la que se construye.

**Qué cambia (Tarea 3).**

1. **Una sola puerta, dos caminos.** `PivoteDeTenant::exigirColumnaDeTenantIntacta(array $columnas)` es la única
   función que decide si la columna de tenant del vínculo se puede escribir: si las columnas que se van a escribir
   incluyen la clave de tenant, lanza `AuthorizationException('No se puede mover un vínculo a otro tenant.')`. La
   usan el evento `updating` (con `getDirty()`) y el **constructor de consultas del pivote** (con los valores de la
   actualización en masa).
2. **El pivote usa su propio constructor de consultas** (`Scopes/PivoteDeTenantBuilder.php`, enganchado con el
   atributo `#[UseEloquentBuilder]` de Laravel 13): su `update()` pasa los valores por la misma puerta. Así la
   actualización en masa deja de ser una vía sin puerta.
3. **La base es la tercera puerta** (Tarea 2): en PostgreSQL la FK compuesta y el `WITH CHECK` de la RLS rechazan
   cualquier cambio de la columna de tenant, venga del modelo o de SQL crudo. En MariaDB y SQLite no hay RLS ni FK
   compuesta (fuera de alcance por decisión del carril RLS), y por eso el constructor de consultas no es opcional: es
   la puerta que queda.

**Lo que sigue abierto, y por qué (limitación conocida).** Una actualización en masa puede cambiar la **columna de un
extremo** del pivote (la FK) sin pasar por el modelo. En PostgreSQL la FK compuesta lo rechaza; en MariaDB y SQLite
quedaría abierto. Cerrarlo en los tres motores exigiría emitir la `UNIQUE (tenant, primaria)` de la tabla aislada de
forma portable, lo que cambia los dorados de `veterinaria` (fuera de alcance de este plan, ver «Fuera de alcance»).

## Tarea 3 — La puerta del tenant cubre también la actualización en masa (hallazgo de seguridad)

**Rutas permitidas (3):** `generador/Importador/Emisor/AlcanceDeTenantEmitter.php`,
`tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php`, y el mismo archivo de tests para el `use` que
falta.

### Tests (primero)

Al final de `tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php` (y el `use` de `PivoteDeTenant`):

```php
it('un vínculo no se puede mover a otro tenant por la vía en masa', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());

    $masivo = fn () => PivoteDeTenant::where('articulo_id', $this->articuloDeB->getKey())->update(['tenant_id' => 't-a']);

    expect($masivo)->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});

it('una actualización en masa que no toca la columna de tenant sí pasa', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());

    $legitimo = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')
        ->newQuery()->where('articulo_id', $this->articuloDeB->getKey())
        ->update(['etiqueta_id' => $this->etiquetaDeB->getKey()]);

    expect($legitimo)->not->toThrow(AuthorizationException::class);
    expect(DB::table('articulo_etiqueta')->count())->toBe(1)
        ->and(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});
```

### Rojo

```bash
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 3 --rojo '~/bin/carga-segura srpt-rojo-3 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'
```

Sale distinto de 0: **falla el caso de la vía en masa** (el vínculo se mueve a `t-a` y no se rechaza). El caso de la
vía legítima pasa.

### Implementación (mínima)

En `generador/Importador/Emisor/AlcanceDeTenantEmitter.php`:

1. **Puerta nueva** (en la plantilla `PIVOTE`, junto a los hooks):

```php
    /**
     * La columna de tenant del vínculo no se escribe a mano: la pone el modelo con el tenant del contexto (hook
     * `creating`). Es la única puerta y la usan los dos caminos que podrían cambiarla: el evento `updating` del pivote
     * y su constructor de consultas, que cierra la actualización en masa (por query builder no se disparan los eventos
     * del modelo).
     *
     * @param  array<string, mixed>  $columnas  las columnas del vínculo que se quieren escribir
     */
    public static function exigirColumnaDeTenantIntacta(array $columnas): void
    {
        if (array_key_exists(AlcanceDeTenant::CLAVE, $columnas)) {
            throw new AuthorizationException('No se puede mover un vínculo a otro tenant.');
        }
    }
```

2. El evento `updating` pasa por la puerta: donde hoy dice

```php
            if ($pivote->isDirty(AlcanceDeTenant::CLAVE)) {
                throw new AuthorizationException('No se puede mover un vínculo a otro tenant.');
            }
```

   queda

```php
            self::exigirColumnaDeTenantIntacta($pivote->getDirty());
```

3. **Constructor de consultas nuevo** (constante `PIVOTE_CONSULTA` en el mismo archivo, emittedo como
   `{$raiz}/Scopes/PivoteDeTenantBuilder.php` cuando `tienePivotesDeTenant()`):

```php
<?php

declare(strict_types=1);

namespace __ESPACIO__\Scopes;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

/**
 * Consulta del pivote de tenant: una actualización en masa (where(...)->update(...)) no dispara los eventos del
 * modelo, así que la columna de tenant se cierra también aquí, con la misma puerta que el evento `updating`.
 *
 * @template TModel of Model
 * @extends Builder<TModel>
 */
final class PivoteDeTenantBuilder extends Builder
{
    /**
     * @param  array<mixed, mixed>  $values
     */
    public function update(array $values): int
    {
        PivoteDeTenant::exigirColumnaDeTenantIntacta($values);

        return parent::update($values);
    }
}
```

4. La clase `PivoteDeTenant` engancha su constructor de consultas con el atributo de Laravel 13
   (`use Illuminate\Database\Eloquent\Attributes\UseEloquentBuilder;` y
   `#[UseEloquentBuilder(PivoteDeTenantBuilder::class)]` sobre la clase).

5. `PivoteDeTenant` declara `public $timestamps = false;`: la tabla del pivote no tiene marcas de tiempo (el emisor
   no las emite) y, sin eso, una actualización en masa escribiría un `updated_at` inexistente. La relación ya lo hacía
   así (`AsPivot::fromAttributes`), así que el modelo y su tabla quedan de acuerdo.

6. `emitir()` (`:295-297`) emite también el archivo del constructor de consultas, junto al del pivote.

### Verde

```bash
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 3 '~/bin/carga-segura srpt-pest-3 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 3 '~/bin/carga-segura srpt-amplio-3 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/ConvivenciaDeEmisoresTest.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php tests/Generador/Importador/Emisores/EdicionConCifradosTest.php tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php tests/Generador/Importador/Emisores/EmisoresUiSinEfectosTest.php tests/Generador/Importador/Emisores/FastApiModuleEmitterTest.php tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php tests/Generador/Importador/Emisores/HashYTenantEmitterTest.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php tests/Generador/Importador/Emisores/NombresYEsquemaTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/Importador/Emisores/ReglasUiTest.php tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php tests/Generador/Importador/Emisores/TestModuloEmitterTest.php tests/Generador/Importador/Emisores/TypeSpecModuloEmitterTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 3 '~/bin/carga-segura srpt-phpstan-3 -- env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant 3 'vendor/bin/pint --test generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'
```

### Criterios de aceptación

- Un `PivoteDeTenant::where(...)->update(['tenant_id' => ...])` lanza `AuthorizationException('No se puede mover un
  vínculo a otro tenant.')` y la fila se queda con su tenant.
- Una actualización en masa que no toca la columna de tenant sigue pasando.
- `attach`, `sync`, `toggle` y `updateExistingPivot` siguen funcionando (los casos que ya estaban).
- El módulo emitido usa el constructor de consultas propio (el atributo `#[UseEloquentBuilder]`).

### Commit

`git -c core.fsmonitor=false commit -m "fix(importador): la puerta del tenant del pivote también cierra la actualización en masa, que no dispara los eventos del modelo" --only -- generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php`


---

## Verificación final (cada uno con `final`, en este orden, después de la Tarea 2)

Con **exactamente tres commits nuevos** sobre `af9b1f7f` (el HEAD de partida de este plan):

```bash
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant final '~/bin/carga-segura srpt-amplio -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/ConvivenciaDeEmisoresTest.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php tests/Generador/Importador/Emisores/EdicionConCifradosTest.php tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php tests/Generador/Importador/Emisores/EmisoresUiSinEfectosTest.php tests/Generador/Importador/Emisores/FastApiModuleEmitterTest.php tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php tests/Generador/Importador/Emisores/HashYTenantEmitterTest.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php tests/Generador/Importador/Emisores/NombresYEsquemaTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/Importador/Emisores/ReglasUiTest.php tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php tests/Generador/Importador/Emisores/TestModuloEmitterTest.php tests/Generador/Importador/Emisores/TypeSpecModuloEmitterTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant final '~/bin/carga-segura srpt-phpstan -- env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant final 'vendor/bin/pint --test generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant final 'T="$(mktemp -d)" && trap "rm -rf $T" EXIT && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant final 'U="$(mktemp -d)" && trap "rm -rf $U" EXIT && SCAFFOLD_MODULOS_DIR="$U" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/multitenant_sin_rls.json --reemplazar --json >/dev/null && for f in $(cd tests/Generador/fixtures/emisores/academia && find . -type f); do cmp "$U/academia/$f" "tests/Generador/fixtures/emisores/academia/$f" || exit 1; done'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant final 'test "$(git diff --name-only HEAD~3 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php "'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant final 'test "$(git rev-list --count HEAD~3..HEAD)" = 3'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant final '! git diff HEAD~3 HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)"'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant final '~/bin/carga-segura srpt-redteam -- red-team-fuzzer --base HEAD~3 .'
bash "$S/verificar.sh" scaffold-rls-pivotes-tenant final '~/bin/carga-segura srpt-patrones -- universal-pattern-detector --with-semgrep --base HEAD~3 .'
```

**Salida esperada:** todos con `exit=0`. Los dos escáneres aceptan `--base <ref>` y analizan solo el diff contra esa referencia: la línea «Alcance: diff contra … N archivos analizados» debe traer **N > 0** (el detector no mira `tests/`, así que N = 2, los dos emisores). Salida 1 = hallazgo alto en una línea del diff: se corrige. Si el hallazgo no está en una línea que añade el diff, se anota en `reporte.md` y no se corrige.

**La base del diff es `HEAD~3`, no `git merge-base HEAD origin/develop`.** Motivo (medido, no supuesto): `origin/develop` todavía no trae el RLS r5, las credenciales-r2 ni el emisores-datos (`.superpowers/minimax/i141-fix-emisores-datos/ESTADO.md:9-42`), así que `merge-base` da la base antigua y el diff incluiría los 22 archivos del otro carril. `HEAD~3` es la base de **este** plan y sobrevive al rebase futuro.

### El rebase futuro (dejarlo escrito ahora)

Cuando RLS r5, credenciales-r2 y emisores-datos entren en `develop`, la rama entera se rebasa: `git rebase --onto <develop nuevo> 6c4f763f fix/import-emisores-datos` (los 8 cherry-picks se vuelven vacíos y se descartan; mis tres commits se reproducen encima). **Hay que repetir la verificación final completa de este plan** (los mismos comandos: siguen valiendo porque usan `HEAD~3`). Y hay que ajustar el check del carril hermano: el suyo (`i141-fix-emisores-datos/plan.md:1896`) exige `rev-list --count "$B"..HEAD = 3`, y con estos tres commits encima serán 6; el arquitecto lo ajusta al rebase. Si el rebase produce conflictos, es porque el `develop` nuevo traiga otra versión del RLS r5 o de las credenciales-r2: se resuelven a favor del `develop` y se repite la verificación.

---

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. Prohibido leer el entorno, los archivos de entorno o credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si `verificacion.txt` tiene un bloque `### VERIFICAR inicio` sin su `fin`, NO lo toques: escribe `bloqueo.md` con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar archivos de entorno, `.github/`, `.githooks/` ni la skill.
- No se agrega `ignoreErrors`, ni `@phpstan-ignore`, ni `treatPhpDocTypesAsCertain: false`.
- **Ningún comando fuera de `~/bin/carga-segura` corre tests, PHPStan ni escáneres**: nada de `nice`, `systemd-run` ni lanzarlos por otra vía. `verificar.sh` se corre **en serie** (el candado es por slug y la compuerta de entrega lee el bloque).
- Solo se editan las rutas permitidas de cada tarea. En particular **no se tocan** `tests/Generador/fixtures/**` (los dorados no cambian: D1), `generador/Importador/Emisor/ModeloEloquentEmitter.php`, `generador/Importador/Emisor/Datos/Esquema.php`, `data-py/**`, `schemas/**`, `presets/**`, `docs/**` ni `.github/**`.
- Los tests de aceptación se copian tal cual y no se ajustan. Si un bloque «Antes» de una edición no aparece literal (y una sola vez) en el archivo, escribe `bloqueo.md` con el archivo y el bloque, y PARA. No lo «adaptes».
- No se restauran los fixtures a mano: se comprueban con `diff -r`/`cmp` contra lo que emite `bin/scaffold import --desde-ir`. Si algo cambiara, es un defecto: `bloqueo.md` con la salida de `git status --short` y PARA.
- No se relaja ninguna regla: sin tenant no se enlaza nada, y un vínculo no se mueve de tenant.
- Commits: `git -c core.fsmonitor=false commit --only -- <rutas>`, en español, sin atribución a IA. Pruebas por `~/bin/carga-segura`, sin subir su cupo.
- **Entorno**: el `data-py/.venv` de este worktree está movido a `~/.local/state/hefesto-141-emisores/traslado/data-py-venv` (para que la revisión no lo consulte por el enlace simbólico). Por eso la suite amplia de este plan **excluye** `GuardiaReservadasTest.php`, `ComandoImportTest.php` e `ImportadorUniversalTest.php` (los tres llaman a `uv run --project data-py`, `tests/Generador/Importador/Emisores/GuardiaReservadasTest.php:83`): es una limitación del entorno, no del cambio. Si el arquitecto quiere la suite entera, restaura el venv antes de la revisión.

---

## Fuera de alcance

- **La revisión de código**: la hace otra casa (Copilot → Codex → Claude → Claude-API → MiniMax). Si solo queda MiniMax, el plan queda PROVISIONAL y no hay push, PR ni merge. Push, PR y merge los hace el arquitecto.
- **El SQL de PostgreSQL ejecutado de verdad**: no hay PostgreSQL en este host (`pdo_pgsql` ausente). El rojo del bloque PostgreSQL (política con `WITH CHECK` y FK compuestas contra un PostgreSQL real) lo mide el arquitecto en la CI, job «Proyecto generado (postgres, stan + test)».
- **Un insert directo con el query builder sobre la tabla pivote**: no dispara los hooks del modelo. Con la columna NOT NULL, el insert directo tiene que **nombrar** el tenant; el RLS de PostgreSQL lo filtra igual. La defense en depth del modelo sigue siendo la de `PivoteDeTenant`.
- **`comoTenant()` que fije también `app.tenant_id` en PostgreSQL**: con la RLS que falla cerrado, un seeder o job sobre PostgreSQL necesitará además fijar el contexto de la sesión (hoy lo hace solo el middleware de petición). Es seguimiento del plan de RLS, no de este.
- **`alActualizar` sin tenant en las entidades**: una instancia ya cargada puede actualizarse aunque no haya usuario. No es la rama de creación y afecta a otros flujos; queda anotado (mismo punto que el carril hermano, `i141-fix-emisores-datos/plan.md:1954-1955`).
- **Ampliar `TestModuloEmitter`** para que los tests emitidos ejerciten el pivote con tenant: es otro archivo y otro carril; el comportamiento queda cubierto por los tests de este plan sobre el módulo emitido.
- **Reinstalar los módulos ya instalados** en proyectos generados: este plan cambia lo que se emite, no lo ya emitido.
- **Los fixtures dorados** `tests/Generador/fixtures/emisores/{academia,veterinaria}` y `tests/Generador/fixtures/modulos/veterinaria`: **no cambian** (D1). El plan los comprueba (`diff -r` = 0), no los toca.
- **El `manifest.json` del módulo de muestra**: no cambia (ningún fixture cambia).
- **Los avisos `file_get_contents` de las suites** en un worktree sin archivo de entorno: son del entorno.

PLAN_LISTO
