# Plan rl-l3-3: nombres de índice cortos para MariaDB

## Diagnóstico

- `database/migrations/2026_08_10_000003_create_privacidad_consentimientos_table.php:32` declara
  `$t->index(['titular_type', 'titular_id', 'finalidad_id']);` sin nombre. Laravel lo nombra
  `privacidad_consentimientos_titular_type_titular_id_finalidad_id_index` (69 caracteres). MariaDB y MySQL limitan los
  identificadores a 64 caracteres: la migración falla con `SQLSTATE[42000] 1059 Identifier name ... is too long`. El
  arquitecto lo reprodujo corriendo la suite con `PRUEBAS_MOTOR=mariadb` contra MariaDB 11: los 171 tests fallan en el
  `RefreshDatabase`. SQLite no tiene ese límite, por eso la suite local pasaba.
- Los demás índices sin nombre de las migraciones del paquete (`2026_08_01_000001_crear_privacidad_bitacora.php:22,24,25`,
  `2026_08_10_000001_create_privacidad_finalidades_table.php:31`, `2026_08_10_000002_create_privacidad_textos_table.php:24`,
  `2026_08_10_000003_create_privacidad_consentimientos_table.php:23,24,30,33`) caben hoy, pero dependen de la misma regla
  implícita. Las claves foráneas de `foreignId()->constrained()` también reciben un nombre generado.

## Patrones de diseño (Refactoring Guru)

**No.** Es una corrección de nombres en migraciones; no hay estructura que reorganizar.

## Tarea 1: Todo índice, único y clave foránea del paquete con nombre explícito de ≤ 64 caracteres

Archivos a modificar: `database/migrations/2026_08_10_000003_create_privacidad_consentimientos_table.php`.
Archivo a crear: `tests/Feature/NombresDeIndiceTest.php`.

Cambios exactos en `2026_08_10_000003_create_privacidad_consentimientos_table.php` (solo los nombres; columnas, tipos,
orden y triggers quedan iguales):
- `$t->index(['titular_type', 'titular_id', 'finalidad_id'], 'priv_consent_titular_finalidad_idx');`
- `$t->index('user_id', 'priv_consent_user_idx');`
- `$t->char('vigente_clave', 64)->nullable()->unique('priv_consent_vigente_clave_uq');`
- Las dos claves foráneas pasan a la forma explícita, conservando `restrictOnDelete()`:
  `$t->foreignId('finalidad_id')->constrained('privacidad_finalidades', 'id', 'priv_consent_finalidad_fk')->restrictOnDelete();`
  `$t->foreignId('texto_id')->constrained('privacidad_textos', 'id', 'priv_consent_texto_fk')->restrictOnDelete();`
  (firma de Laravel 12/13: `constrained($table = null, $column = 'id', $indexName = null)`; compruébala en
  `vendor/laravel/framework/src/Illuminate/Database/Schema/ForeignIdColumnDefinition.php` antes de usarla).

No toques las migraciones de L0 (`2026_08_01_*`) ni las de finalidades y textos: sus nombres generados caben (el test lo
vigila). Si el test de abajo encuentra otro nombre > 64, nómbralo explícitamente con el mismo estilo `priv_<tabla>_<que>_<idx|uq|fk>`.

Test completo `tests/Feature/NombresDeIndiceTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Schema;

it('no deja ningún índice ni clave foránea del paquete con un nombre de más de 64 caracteres', function () {
    $largos = [];

    foreach (Schema::getTables() as $tabla) {
        $nombre = $tabla['name'];
        if (! str_starts_with($nombre, 'privacidad_')) {
            continue;
        }
        foreach (Schema::getIndexes($nombre) as $indice) {
            if (strlen((string) $indice['name']) > 64) {
                $largos[] = $nombre.'.'.$indice['name'];
            }
        }
        foreach (Schema::getForeignKeys($nombre) as $clave) {
            if ($clave['name'] !== null && strlen((string) $clave['name']) > 64) {
                $largos[] = $nombre.'.'.$clave['name'];
            }
        }
    }

    expect($largos)->toBe([]);
});

it('nombra explícitamente el índice compuesto de consentimientos', function () {
    $nombres = array_column(Schema::getIndexes('privacidad_consentimientos'), 'name');

    expect($nombres)->toContain('priv_consent_titular_finalidad_idx')
        ->and($nombres)->toContain('priv_consent_vigente_clave_uq');
});
```

Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-3 1 --rojo 'vendor/bin/pest tests/Feature/NombresDeIndiceTest.php'`
(falla: el primer test lista el índice de 69 caracteres y el segundo no encuentra los nombres explícitos).

Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-3 1 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest'`
(sale 0; toda la suite en verde).

Criterios de aceptación:
- Ningún nombre de índice, único o clave foránea de las tablas `privacidad_*` supera 64 caracteres.
- Los cinco nombres explícitos de arriba existen en la migración de consentimientos.
- No cambió ninguna columna, tipo, orden de columnas ni trigger (el diff de la migración solo toca argumentos de nombre).

Commit: `git commit --only -- database/migrations/2026_08_10_000003_create_privacidad_consentimientos_table.php tests/Feature/NombresDeIndiceTest.php`
con mensaje en español que explique el límite de 64 caracteres de MariaDB, sin atribución a IA.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-3 final 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`
(salida 0, sin hallazgos ALTO).

## Fuera de alcance

- Migraciones de L0 (`2026_08_01_*`), de finalidades y de textos, salvo que el test encuentre en ellas un nombre > 64.
- Correr la suite contra MariaDB (no hay motor en este entorno; lo hace el arquitecto después).
- Cualquier otro cambio de comportamiento.

PLAN_LISTO
