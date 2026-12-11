# Plan rl-sim-1: reescribir los bloques que el control de similitud marcó como idénticos a código externo

## Diagnóstico

El arquitecto corrió `jscpd` (≥ 40 tokens, ≥ 4 líneas) entre este paquete y dos bases de código externas que el
constructor no ve. Fuera de cabeceras de migración de Laravel y listas de `use` (que impone el lenguaje), quedaron estos
bloques con la MISMA FORMA de código (los nombres y valores son contrato y no cambian; lo que cambia es la forma):

1. `src/Privacidad/Ciclo/EstadoDePlazo.php:15-23` — `etiqueta()` con un `match ($this)` que devuelve cada etiqueta.
2. `src/Privacidad/TipoDeSolicitud.php:16-25` — `etiqueta()`, misma forma.
3. `src/Privacidad/EstadoDeSolicitud.php:16-25` — `etiqueta()`, misma forma.
4. `src/Privacidad/Ciclo/ResultadosDisponibles.php:25-31` — el bucle `foreach ($estados as $estado) { $resultados[$estado->value] = $estado->etiqueta(); }`.
5. `src/Privacidad/Modelos/Solicitud.php:19-38` — el bloque `@property` en el orden de las columnas de la migración.

Política (César, 23-nov): cualquier bloque idéntico se reescribe aunque sea trivial.

## Patrones de diseño (Refactoring Guru)

**No.** Es un cambio de forma sin cambio de comportamiento; los tests existentes son la red.

## Tarea 1: Etiquetas de los tres enums desde una tabla constante

Archivos: `src/Privacidad/Ciclo/EstadoDePlazo.php`, `src/Privacidad/TipoDeSolicitud.php`,
`src/Privacidad/EstadoDeSolicitud.php`, y crear `tests/Feature/FormaDeLasEtiquetasTest.php`.

En cada uno de los tres enums, reemplaza el cuerpo de `etiqueta()` por una búsqueda en una constante privada del enum,
indexada por el valor string del caso, con las MISMAS etiquetas exactas que hoy (cópialas del `match` actual de ese
mismo archivo, sin cambiar ni una tilde):

```php
private const ETIQUETAS = [
    'resuelta' => 'Resuelta',
    // ... una entrada por caso, en el orden de los casos
];

public function etiqueta(): string
{
    return self::ETIQUETAS[$this->value];
}
```

(En PHP 8.4 un enum puede declarar constantes; `private const` es válido.) No toques los demás métodos de los enums.

Test completo `tests/Feature/FormaDeLasEtiquetasTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\Ciclo\EstadoDePlazo;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;

it('da una etiqueta no vacía y distinta a cada caso de los tres enums', function (string $enum) {
    $etiquetas = array_map(fn ($c) => $c->etiqueta(), $enum::cases());

    expect($etiquetas)->each->not->toBe('')
        ->and(array_unique($etiquetas))->toHaveCount(count($enum::cases()));
})->with([EstadoDePlazo::class, EstadoDeSolicitud::class, TipoDeSolicitud::class]);

it('ya no arma las etiquetas con un match en el método', function (string $archivo) {
    $codigo = (string) file_get_contents(dirname(__DIR__, 2).'/src/'.$archivo);
    $cuerpo = substr($codigo, (int) strpos($codigo, 'function etiqueta'));
    $cuerpo = substr($cuerpo, 0, (int) strpos($cuerpo, "\n    }"));

    expect($cuerpo)->not->toContain('match')
        ->and($codigo)->toContain('private const ETIQUETAS');
})->with(['Privacidad/Ciclo/EstadoDePlazo.php', 'Privacidad/EstadoDeSolicitud.php', 'Privacidad/TipoDeSolicitud.php']);
```

Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-sim-1 1 --rojo 'vendor/bin/pest tests/Feature/FormaDeLasEtiquetasTest.php'`
Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-sim-1 1 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest'`
(toda la suite en verde: los tests existentes que comparan etiquetas exactas siguen pasando sin cambios).

Criterios: etiquetas idénticas a las de antes (lo prueban los tests existentes), `etiqueta()` sin `match`.
Commit: `git commit --only -- <los 3 enums> tests/Feature/FormaDeLasEtiquetasTest.php` (con `git add` previo del test
nuevo si `--only` lo rechaza), en español, sin atribución a IA.

## Tarea 2: `ResultadosDisponibles::para` sin bucle de acumulación

Archivo: `src/Privacidad/Ciclo/ResultadosDisponibles.php`.

Sustituye las líneas desde `$resultados = [];` hasta `return $resultados;` por una sola expresión:

```php
return array_combine(
    array_map(static fn (EstadoDeSolicitud $e): string => $e->value, $estados),
    array_map(static fn (EstadoDeSolicitud $e): string => $e->etiqueta(), $estados),
);
```

El `match` previo que elige `$estados` y el método `nota()` no cambian. Debe conservar exactamente el mismo arreglo
(mismas claves, mismo orden). Si PHPStan nivel 8 se queja del tipo de retorno de `array_combine`, ajusta solo el
docblock `@return` o agrega una aserción de tipo; no cambies la firma pública.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-sim-1 2 "! grep -n 'foreach' src/Privacidad/Ciclo/ResultadosDisponibles.php && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest"`
Commit: `git commit --only -- src/Privacidad/Ciclo/ResultadosDisponibles.php`.

## Tarea 3: Docblock de `Solicitud` agrupado por tema

Archivo: `src/Privacidad/Modelos/Solicitud.php`.

Reescribe el bloque de `@property` del docblock de la clase agrupándolo por tema, con una línea de comentario por grupo,
en este orden: (a) identidad y alcance: `id`, `sistema`; (b) quién: `titular_type`, `titular_id`, `solicitante`,
`user_registro_id`, `user_tramite_id`, `@property-read ... $titular`; (c) qué: `tipo`, `estado`, `detalle`,
`fundamento_resolucion`; (d) respaldo: `verificacion_identidad`, `acreditacion_path`; (e) plazos: `recibida_en`,
`vence_en`, `resuelta_en`, `created_at`, `updated_at`. Mismos tipos que hoy, una propiedad por línea, sin quitar ni
agregar ninguna. Los grupos van como líneas ` * — Quién:` etc. dentro del mismo docblock. El texto descriptivo de la
clase queda igual.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-sim-1 3 "test \$(grep -c '@property' src/Privacidad/Modelos/Solicitud.php) -eq 19 && grep -q 'Quién' src/Privacidad/Modelos/Solicitud.php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest"`
(19 = número actual de líneas `@property`/`@property-read`; compruébalo con `grep -c` ANTES de cambiar y, si da otro
número, usa ese en el comando y dilo en el commit).
Commit: `git commit --only -- src/Privacidad/Modelos/Solicitud.php`.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-sim-1 final 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && red-team-fuzzer --todo . && universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- Cambiar nombres, valores o etiquetas (son contrato con los sistemas que consumen el paquete).
- Listas de `use` y cabeceras de migración.
- Cualquier otro archivo.

PLAN_LISTO
