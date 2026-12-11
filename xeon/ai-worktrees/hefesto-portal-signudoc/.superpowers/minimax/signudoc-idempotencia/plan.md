# Plan: Idempotency-Key de SignuDoc acotada al tenant del portal

Worktree `~/ai-worktrees/hefesto-portal-signudoc`, rama `feature/signudoc-cliente` (sigue al slug `signudoc-cliente`).
Entorno: `source .superpowers/minimax/signudoc-cliente/entorno-test.sh`.

## Diagnóstico

- `app/Services/Firma/SignuDocClient.php:80` manda `Idempotency-Key` = `referenciaDeFirma()` a secas. Todo el portal es
  **un solo** tenant de SignuDoc y SignuDoc deduplica por llave de API: dos clientes del portal con la misma referencia
  (`cotizacion-42`) chocan; el segundo recibe la respuesta del primero (mismo cuerpo ⇒ el sobre de otro cliente,
  fuga entre tenants) o un 422. Lo reportó el constructor en `signudoc-cliente/reporte.md`.
- SignuDoc acepta claves de 1 a 255 caracteres (`hefesto-signudoc/src/lib/api/route.ts:234`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un cambio de una línea en cómo se deriva una clave.

## Tarea 1 — Clave derivada de tenant y referencia

Archivos: `app/Services/Firma/SignuDocClient.php`, tests `tests/Feature/Firma/SignuDocClientTest.php` y
`tests/Feature/Firma/EnviarAFirmaTest.php` (ajustar las aserciones que comparaban la clave con la referencia).

Contrato: `public static function claveDeIdempotencia(DocumentoFirmable $doc): string` que devuelve
`'hp:'.hash('sha256', strtolower($doc->tenantUuid())."\n".$doc->referenciaDeFirma())` (67 caracteres); `crearSobre`
la usa como `Idempotency-Key`. `metadata.portal_ref` sigue siendo la referencia.

Tests (primero):
1. Dos documentos con la misma referencia y `tenantUuid` distintos (`UUID_DEMOINTERNO`, `UUID_OTRO_TENANT`) ⇒ claves
   distintas en las dos peticiones (`Http::assertSent`).
2. Mismo tenant y misma referencia ⇒ misma clave; la clave empieza con `hp:` y mide 67.
3. Los tests previos de idempotencia de `EnviarAFirmaTest` siguen verdes con la clave nueva.

Verificación:
```
source .superpowers/minimax/signudoc-cliente/entorno-test.sh && php -d memory_limit=1G vendor/bin/pest tests/Feature/Firma tests/Unit/Firma && ./vendor/bin/phpstan analyse --memory-limit=2G
```
Esperado: verde y PHPStan sin errores.

## Fuera de alcance

Todo lo demás del cliente SignuDoc.

PLAN_LISTO
