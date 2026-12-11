# Plan

Que `laravel-rag` no se rompa ni quede inútil con una variable de entorno vacía o inválida (cierre del barrido de
`(int) env()`). Base: `origin/develop`.

## Diagnóstico

| config | variable | omisión | uso | qué hace un 0 |
|---|---|---|---|---|
| `config/rag.php:6` | `RAG_DIMENSIONES` | 384 | `src/RagServiceProvider.php:22` → `src/Vectorizadores/VectorizadorDeterminista.php:33` | `% 0`: `DivisionByZeroError` al vectorizar |
| `config/rag.php:10` | `RAG_TAMANO_PASAJE` | 800 | `src/RagServiceProvider.php:35` → `src/Indexador.php:77` | cada palabra queda como pasaje: índice inflado |
| `config/rag.php:13` | `RAG_K` | 3 | `src/RagServiceProvider.php:28` → `src/Indices/IndiceEnMariaDb.php:95` | la búsqueda devuelve 0 resultados |

`src/RagServiceProvider.php` además re-castea con `(int) config(...)`: un config publicado viejo con 0 también rompe.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Un helper chico de lectura de enteros.

## Tarea 1

- Crea `src/Support/EnteroDeEntorno.php` (namespace del paquete) con
  `public static function conPiso(mixed $valor, int $porOmision, int $minimo = 1): int` — int o string entera (tras
  `trim`) ≥ `$minimo` → ese entero; cualquier otra cosa → `$porOmision`.
- `config/rag.php`: las tres claves pasan a `EnteroDeEntorno::conPiso(env('<VAR>'), <omisión>)`.
- `src/RagServiceProvider.php:22,28,35`: `(int) config(...)` → `EnteroDeEntorno::conPiso(config(...), <omisión>)`.
- Tests (Pest del paquete): el helper (ausente, `''`, `'0'`, `'-5'`, `'true'`, `'abc'`, `'1.5'` → omisión; `'45'` → 45);
  y que con `config()->set('rag.dimensiones', 0)` el vectorizador resuelto por el contenedor NO lanza
  `DivisionByZeroError` (usa 384).

Verificación:

```bash
bash "$S/verificar.sh" rag-enteros 1 --rojo './vendor/bin/pest'
bash "$S/verificar.sh" rag-enteros 1 './vendor/bin/pest'
bash "$S/verificar.sh" rag-enteros 1 '! git grep -nE "\(int\) ?(env|config)\(" -- config src'
```

Salida esperada: rojo exit ≠ 0 (los tests nuevos fallan); verde exit 0; `git grep` sin coincidencias.

Commit: `fix(config): dimensiones, tamaño de pasaje y k con piso; un 0 ya no rompe el vectorizador`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" rag-enteros final '<comando>'`, todos con exit 0: `./vendor/bin/pest`,
PHPStan y Pint si el paquete los tiene (`composer.json`), `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`.
Una línea al CHANGELOG si existe.

## Fuera de alcance

- Cambiar las omisiones o la lógica de vectorización/indexado.

PLAN_LISTO
