# Plan: el buscador de titulares ARCOP no muestra el documento completo

Rama `bugfix/arcop-buscador-enmascara-documento-20261130`, base `origin/develop` (`51d13a1`). Worktree:
`/home/cesar/ai-worktrees/muni-ui-0231/scaffold-laravel-filament-pwa`. Zona sensible: datos personales (Ley 21.719).

## Diagnóstico

- `app/Privacidad/BuscadorDePersonas.php:59-62` arma la etiqueta de cada opción del selector del alta ARCOP con
  `$persona->nro_documento` completo («Ana Prueba · 12.345.678-5»).
- El alta ARCOP del panel verifica la identidad pidiendo a quien atiende que escriba el documento de la cédula que
  tiene delante. Si el selector ya lo muestra entero, se puede copiar de la opción y pasar esa verificación sin la
  cédula. Vector: cualquier cuenta con permiso de recibir solicitudes ARCOP; además, buscar por un apellido común
  lista hasta 15 RUN completos (enumeración de documentos por nombre).
- `inventario-graneros` (nacido de este scaffold) ya lo corrigió en su `develop` enmascarando como `•••678-5`. Este
  plan trae el mismo arreglo al scaffold para que los sistemas nuevos nazcan con la máscara.
- La búsqueda por documento completo NO cambia (`Persona::scopePorDocumento`, `app/Models/Persona.php:81`).
- El scaffold tiene su propio `App\Helpers\RutHelper::normalize()` (`app/Helpers/RutHelper.php:20`), que devuelve
  `cuerpo-DV` sin puntos. Se usa ese, no el del paquete.
- `PersonaFactory::conDocumento()` (`database/factories/PersonaFactory.php:34`) fija `tipo_documento = 'RUN'`.

## Entorno

- `vendor/` ya está instalado en este worktree con el lock de `develop`. No correr `composer update`.
- `tests/Feature` usa MariaDB y Redis: levantar efímeros propios en 127.0.0.1:33981 (MariaDB, usuario `sistema`,
  clave `sistema_pw`, base `sistema_test`) y 127.0.0.1:33982 (Redis), con nombres `buscador-enmascara-db` y
  `buscador-enmascara-redis`, y usar el envoltorio `~/ai-worktrees/_pruebas-muni-ui/pest`. Retirarlos al terminar.
- Todo comando pesado por `~/bin/carga-segura buscador -- <cmd>`, uno a la vez; esperar la cola, no cancelar.
  **Prohibido** definir o subir `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`.
- No leer archivos de entorno reales; no tocar `.githooks`; temporales en `~/ai-worktrees/_pruebas-muni-ui/tmp`.
- Para una misma verificación, siempre el MISMO texto de comando en `verificar.sh`.
- Los RUN de las pruebas son ficticios; las líneas que los llevan terminan en `// gitleaks:allow`, como abajo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un método privado que formatea una etiqueta dentro de la
  clase que ya la arma. No hay variantes ni estructura nueva.

## Tarea 1 — Enmascarar el documento en las opciones del buscador

### Prueba de aceptación (primero, en rojo)

Crear `tests/Feature/BuscadorDePersonasEnmascaraTest.php` con EXACTAMENTE este contenido:

```php
<?php

declare(strict_types=1);

use App\Models\Persona;
use App\Privacidad\BuscadorDePersonas;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

/*
 * El selector del alta ARCOP no puede mostrar el documento completo: quien
 * atiende lo copiaría al campo donde se verifica la identidad sin tener la
 * cédula delante, y la verificación presencial no verificaría nada. Los RUN
 * de estas pruebas son ficticios.
 */

it('la etiqueta enmascara el RUN y deja solo los últimos tres dígitos y el verificador', function (): void {
    $persona = Persona::factory()->conDocumento('12.345.678-5')->create(['nombres' => 'Ana', 'apellidos' => 'Prueba Uno']); // gitleaks:allow

    $etiqueta = (new BuscadorDePersonas)->buscar('Prueba Uno')[$persona->getKey()];

    expect($etiqueta)->not->toContain('12345678')->not->toContain('12.345.678')
        ->and($etiqueta)->toContain('Ana Prueba Uno')
        ->and($etiqueta)->toContain('•••678-5');
});

it('la búsqueda por el RUN completo sigue encontrando a la persona', function (): void {
    $persona = Persona::factory()->conDocumento('12.345.678-5')->create(); // gitleaks:allow

    $resultado = (new BuscadorDePersonas)->buscar('12.345.678-5'); // gitleaks:allow

    expect($resultado)->toHaveKey($persona->getKey())
        ->and($resultado[$persona->getKey()])->not->toContain('12345678')->not->toContain('12.345.678');
});

it('un documento que no es RUN muestra solo sus últimos tres caracteres', function (): void {
    $persona = Persona::factory()->create([
        'nombres' => 'Eva', 'apellidos' => 'Pasaporte Dos', 'tipo_documento' => 'Pasaporte', 'nro_documento' => 'AB123456',
    ]);

    $etiqueta = (new BuscadorDePersonas)->buscar('Pasaporte Dos')[$persona->getKey()];

    expect($etiqueta)->toContain('•••456')->not->toContain('AB123456');
});

it('un documento de tres caracteres o menos se muestra solo como puntos', function (): void {
    $persona = Persona::factory()->create([
        'nombres' => 'Ivo', 'apellidos' => 'Corto Cuatro', 'tipo_documento' => 'Pasaporte', 'nro_documento' => 'X12',
    ]);

    $etiqueta = (new BuscadorDePersonas)->buscar('Corto Cuatro')[$persona->getKey()];

    expect($etiqueta)->toContain('•••')->not->toContain('X12');
});

it('sin documento sigue diciendo «sin documento»', function (): void {
    $persona = Persona::factory()->create([
        'nombres' => 'Luz', 'apellidos' => 'Sindoc Tres', 'tipo_documento' => null, 'nro_documento' => null,
    ]);

    expect((new BuscadorDePersonas)->buscar('Sindoc Tres')[$persona->getKey()])->toContain('sin documento');
});
```

Rojo esperado: fallan la 1.ª, la 2.ª, la 3.ª y la 4.ª (la etiqueta trae el documento completo); la 5.ª pasa.

    bash $S/verificar.sh buscador-enmascara 1 --rojo '~/bin/carga-segura buscador -- ~/ai-worktrees/_pruebas-muni-ui/pest tests/Feature/BuscadorDePersonasEnmascaraTest.php'

Si el rojo no es ese (por ejemplo, la 5.ª falla porque la base no admite `nro_documento` nulo), NO cambiar las
aserciones: escribir `.superpowers/minimax/buscador-enmascara/bloqueo.md` con la salida literal y terminar.

### Código

En `app/Privacidad/BuscadorDePersonas.php`:

1. Agregar `use App\Helpers\RutHelper;` (en orden alfabético con los demás `use`).
2. En `buscar()`, reemplazar `.' · '.($persona->nro_documento ?? 'sin documento'),` por
   `.' · '.$this->documentoEnmascarado($persona),`.
3. Agregar, entre `buscar()` y `encontrar()`, este método:

```php
    /**
     * Solo lo justo para distinguir a dos vecinos del mismo nombre.
     *
     * El documento completo en pantalla se copiaría al campo donde el alta
     * verifica la identidad, sin tener la cédula delante: la verificación
     * presencial dejaría de verificar. La búsqueda sí usa el completo.
     */
    private function documentoEnmascarado(Persona $persona): string
    {
        $documento = trim((string) $persona->nro_documento);

        if ($documento === '') {
            return 'sin documento';
        }

        $tipo = mb_strtoupper(trim((string) $persona->tipo_documento));

        if (in_array($tipo, ['', 'RUN', 'RUT'], true)) {
            // Cuerpo + guion + verificador: los últimos tres del cuerpo y el verificador.
            if (preg_match('/^(\d+)-([\dK])$/', RutHelper::normalize($documento), $partes) === 1) {
                return '•••'.mb_substr($partes[1], -3).'-'.$partes[2];
            }
        }

        // Con tres caracteres o menos, «los últimos tres» serían el documento entero.
        if (mb_strlen($documento) <= 3) {
            return '•••';
        }

        return '•••'.mb_substr($documento, -3);
    }
```

No cambiar nada más de la clase (ni `comoSeBusca()`, ni la consulta, ni `MAXIMO`).

### Verificación (todas con salida 0)

    bash $S/verificar.sh buscador-enmascara 1 '~/bin/carga-segura buscador -- ~/ai-worktrees/_pruebas-muni-ui/pest tests/Feature/BuscadorDePersonasEnmascaraTest.php tests/Feature/ArcopListoTest.php tests/Feature/ArcopNuevaSolicitudTest.php'
    bash $S/verificar.sh buscador-enmascara final '~/bin/carga-segura buscador -- ~/ai-worktrees/_pruebas-muni-ui/pest tests/Feature --filter=Arcop'
    bash $S/verificar.sh buscador-enmascara final '~/bin/carga-segura buscador -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
    bash $S/verificar.sh buscador-enmascara final './vendor/bin/pint --test app/Privacidad/BuscadorDePersonas.php tests/Feature/BuscadorDePersonasEnmascaraTest.php'
    bash $S/verificar.sh buscador-enmascara final 'red-team-fuzzer .'
    bash $S/verificar.sh buscador-enmascara final 'universal-pattern-detector --with-semgrep .'

Si Pint pide un cambio de estilo, aplicarlo solo a esos dos archivos sin cambiar aserciones y repetir la primera
verificación y Pint. Si PHPStan objeta el método nuevo, corregir el tipo sin `@phpstan-ignore` ni tocar baselines.

### Commit único, local

`git add -N tests/Feature/BuscadorDePersonasEnmascaraTest.php` y
`git commit --only -- app/Privacidad/BuscadorDePersonas.php tests/Feature/BuscadorDePersonasEnmascaraTest.php` con:

    El buscador de titulares ARCOP ya no muestra el documento completo

    Las opciones del selector del alta traían el RUN entero. El alta verifica
    la identidad pidiendo ese mismo documento, así que se podía copiar de la
    opción sin tener la cédula delante. Ahora se ven los últimos tres dígitos
    y el verificador; la búsqueda por documento completo no cambia.

Sin atribución a IA en el commit.

## Tarea 2 — Alinear la máscara con la del panel ARCOP (plan v2)

**Por qué (v2, 2026-11-30):** la Tarea 1 ya está construida y commiteada (`aaa2a8f`); NO rehacerla ni reescribir ese
commit. Después de sellar la v1, la revisión de `laravel-muni-ui` 0.23.2 rechazó el umbral «tres caracteres o menos»:
con un padrón de 4 a 6 caracteres, mostrar los últimos tres deja cien o mil posibilidades. El paquete quedó con otra
regla (`Muni\Ui\Filament\Privacidad\DocumentoEnmascarado::de()`, todavía sin publicar) y el scaffold debe dar el
mismo formato, para que el selector y el listado no muestren dos máscaras distintas. La regla:

- Vacío o nulo: `sin documento`.
- Se mira el ÚLTIMO BLOQUE del documento, partiendo solo por espacios en blanco («Padrón 54321» → «54321»).
- RUN: se reconoce solo con guion, con el patrón `/^(\d{1,2}(?:\.?\d{3}){2})-([\dkK])$/` sobre el último bloque, sin
  mirar `tipo_documento`. Sale `•••` + últimos tres dígitos del cuerpo sin puntos + `-` + verificador en mayúscula.
- Cualquier otro: se quitan del último bloque los caracteres que no son letra ni número; con menos de 7 sale solo
  `•••`; con 7 o más, `•••` + los últimos tres de esa cadena limpia.

### Prueba de aceptación (primero, en rojo)

AGREGAR al final de `tests/Feature/BuscadorDePersonasEnmascaraTest.php` (sin tocar las cinco pruebas existentes)
EXACTAMENTE esto:

```php

it('la etiqueta usa la misma máscara que el panel ARCOP', function (string $documento, string $esperado): void {
    $persona = Persona::factory()->create([
        'nombres' => 'Noa', 'apellidos' => 'Alineada Cinco', 'tipo_documento' => 'Otro', 'nro_documento' => $documento,
    ]);

    $etiqueta = (new BuscadorDePersonas)->buscar('Alineada Cinco')[$persona->getKey()];

    expect($etiqueta)->toBe('Noa Alineada Cinco · '.$esperado);
})->with([
    'RUN con puntos y guion, aunque el tipo diga otra cosa' => ['12.345.678-5', '•••678-5'], // gitleaks:allow
    'RUN sin puntos' => ['12345678-5', '•••678-5'], // gitleaks:allow
    'RUN de siete dígitos' => ['9.876.543-2', '•••543-2'], // gitleaks:allow
    'RUN con verificador k minúscula' => ['9.876.543-k', '•••543-K'], // gitleaks:allow
    'RUN sin guion: no se adivina el verificador' => ['123456785', '•••785'], // gitleaks:allow
    'RUN detrás de un rótulo' => ['RUN 12.345.678-5', '•••678-5'], // gitleaks:allow
    'pasaporte de ocho caracteres' => ['P1234567', '•••567'],
    'siete caracteres: se ven tres, quedan cuatro ocultos' => ['AB12345', '•••345'],
    'seis caracteres: no se muestra nada' => ['ABC123', '•••'],
    'padrón de cinco dígitos: no se muestra nada' => ['Padrón 54321', '•••'],
    'padrón largo detrás de su rótulo' => ['Padrón 1234567', '•••567'],
    'cuatro caracteres: no se muestra nada' => ['AB12', '•••'],
]);
```

Rojo esperado, con el código de la Tarea 1: fallan al menos «seis caracteres», «padrón de cinco dígitos» y «cuatro
caracteres» (hoy muestran los últimos tres); las cinco pruebas de la Tarea 1 siguen pasando.

    bash $S/verificar.sh buscador-enmascara 2 --rojo '~/bin/carga-segura buscador -- ~/ai-worktrees/_pruebas-muni-ui/pest tests/Feature/BuscadorDePersonasEnmascaraTest.php --filter=panel'

Si el rojo es otro (por ejemplo, la base rechaza alguno de esos documentos o el modelo los transforma al guardar),
NO cambiar las aserciones: escribir `bloqueo.md` con la salida literal y terminar sin commit de la Tarea 2.

### Código

En `app/Privacidad/BuscadorDePersonas.php`:

1. Quitar `use App\Helpers\RutHelper;` (deja de usarse).
2. Agregar, junto a `MAXIMO`, estas dos constantes:

```php
    /**
     * Con seis caracteres o menos, mostrar tres deja a lo sumo mil
     * combinaciones (un padrón de cinco dígitos, cien): se oculta entero.
     */
    private const MINIMO_PARA_MOSTRAR_LA_COLA = 7;

    /**
     * Un RUN se reconoce solo con su guion: sin él no se sabe si el último
     * carácter es el verificador, y se trata como un documento más.
     */
    private const RUN = '/^(\d{1,2}(?:\.?\d{3}){2})-([\dkK])$/';
```

3. Reemplazar ENTERO el método `documentoEnmascarado()` (su docblock incluido) por:

```php
    /**
     * Solo lo justo para distinguir a dos vecinos del mismo nombre.
     *
     * El documento completo en pantalla se copiaría al campo donde el alta
     * verifica la identidad, sin tener la cédula delante: la verificación
     * presencial dejaría de verificar. La búsqueda sí usa el completo.
     *
     * Es la misma regla que el panel ARCOP de `laravel-muni-ui` aplica al
     * listado y al titular elegido: si cambia allá, cambia acá.
     */
    private function documentoEnmascarado(Persona $persona): string
    {
        $documento = trim((string) $persona->nro_documento);

        if ($documento === '') {
            return 'sin documento';
        }

        // Se mira el último bloque: en «Padrón 54321» el rótulo no es parte de lo que hay que adivinar.
        $bloques = preg_split('/\s+/u', $documento) ?: [$documento];
        $ultimo = (string) end($bloques);

        if (preg_match(self::RUN, $ultimo, $partes) === 1) {
            return '•••'.substr(str_replace('.', '', $partes[1]), -3).'-'.strtoupper($partes[2]);
        }

        $significativo = (string) preg_replace('/[^\p{L}\p{N}]/u', '', $ultimo);

        if (mb_strlen($significativo) < self::MINIMO_PARA_MOSTRAR_LA_COLA) {
            return '•••';
        }

        return '•••'.mb_substr($significativo, -3);
    }
```

Nada más cambia en la clase.

### Verificación (todas con salida 0; mismos textos de comando que la Tarea 1 donde coinciden)

    bash $S/verificar.sh buscador-enmascara 2 '~/bin/carga-segura buscador -- ~/ai-worktrees/_pruebas-muni-ui/pest tests/Feature/BuscadorDePersonasEnmascaraTest.php tests/Feature/ArcopListoTest.php tests/Feature/ArcopNuevaSolicitudTest.php'
    bash $S/verificar.sh buscador-enmascara final '~/bin/carga-segura buscador -- ~/ai-worktrees/_pruebas-muni-ui/pest tests/Feature --filter=Arcop'
    bash $S/verificar.sh buscador-enmascara final '~/bin/carga-segura buscador -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
    bash $S/verificar.sh buscador-enmascara final './vendor/bin/pint --test app/Privacidad/BuscadorDePersonas.php tests/Feature/BuscadorDePersonasEnmascaraTest.php'
    bash $S/verificar.sh buscador-enmascara final 'red-team-fuzzer .'
    bash $S/verificar.sh buscador-enmascara final 'universal-pattern-detector --with-semgrep .'

Ojo: un hook de formato quita un `use` que todavía no se usa; verificar el archivo final antes de correr.

### Commit (uno, local, además del de la Tarea 1)

`git commit --only -- app/Privacidad/BuscadorDePersonas.php tests/Feature/BuscadorDePersonasEnmascaraTest.php` con:

    El buscador ARCOP usa la misma máscara de documento que el panel

    La primera versión mostraba los últimos tres caracteres de cualquier
    documento de más de tres: un padrón de cinco dígitos quedaba a cien
    intentos. Ahora un documento de menos de siete caracteres se oculta
    entero y el RUN se reconoce por su forma, igual que en laravel-muni-ui.

Sin atribución a IA en el commit.

## Fuera de alcance

- `laravel-muni-ui` (el listado y la etiqueta del titular elegido los enmascara el paquete en la 0.23.2).
- `Persona`, `PersonaFactory`, migraciones, `RutHelper`, `comoSeBusca()` y cualquier otra prueba.
- `composer.json`, `composer.lock`, `vendor/`, README, CHANGELOG, CLAUDE.md, `docs/`, presets.
- Push, PR y cualquier consulta a la API de GitHub.

PLAN_LISTO
