# Plan

Que `config/sentry.php` de `control-acceso-graneros` no deje `org_id` ni `log_flush_threshold` en 0 cuando la variable viene vacía, con
texto o negativa (cierre del barrido de `(int) env()`, gravedad baja).

## Diagnóstico (origin/develop)

- `config/sentry.php:34`: `org_id` = `env('SENTRY_ORG_ID') === null ? null : (int) env('SENTRY_ORG_ID')`
- `config/sentry.php:55`: `log_flush_threshold` = `env('SENTRY_LOG_FLUSH_THRESHOLD') === null ? null : (int) env(...)`
- La guarda `=== null` solo cubre la variable AUSENTE: `''`, `'abc'` o `'0'` dan 0 (org_id 0 / vaciado del log en cada
  entrada). Aquí el valor "sin configurar" correcto es `null` (lo que el SDK entiende como no definido), no un número
  de fábrica.
- El repo tiene `app/Support/VariableDeEntorno.php` (patrón `enteroPositivo`) y `tests/Unit/ConfigEnvVaciaTest.php`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Un método más en el helper existente.

## Tarea 1

- `VariableDeEntorno::enteroPositivoONulo(mixed $valor): ?int` — entero ≥ 1 (int, o string entera tras `trim`) → ese
  entero; cualquier otra cosa (null, `''`, `'0'`, `'-5'`, `'true'`, `'abc'`, `'1.5'`, bool) → `null`. Con sus casos
  en el test del helper (`tests/Unit/VariableDeEntornoTest.php` si existe; si no, en `ConfigEnvVaciaTest.php`).
- `config/sentry.php`: las dos claves pasan a `VariableDeEntorno::enteroPositivoONulo(env('<VAR>'))` (con su `use`).
- Test en `tests/Unit/ConfigEnvVaciaTest.php` (carga de config con entorno manipulado): ausente, `''`, `'0'`, `'abc'` →
  `null`; `'12345'` → 12345; para ambas claves.

Verificación (comando de tests del repo; si exige el contenedor del checkout principal, usa
`php -d memory_limit=1G ./vendor/bin/pest` con los archivos de test indicados y dilo en `reporte.md`):

```bash
bash "$S/verificar.sh" sentry-enteros 1 --rojo '<pest del repo> tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" sentry-enteros 1 '<pest del repo> tests/Unit/ConfigEnvVaciaTest.php tests/Unit/VariableDeEntornoTest.php'
bash "$S/verificar.sh" sentry-enteros 1 '! git grep -nE "\(int\) ?env\(" -- config/sentry.php'
```

Salida esperada: rojo exit ≠ 0 por aserción; verde exit 0; `git grep` sin coincidencias.

Commit: `fix(config): los enteros de Sentry quedan sin definir, no en 0, con una variable inválida`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" sentry-enteros final '<comando>'`: PHPStan y Pint del repo, `red-team-fuzzer .`
y `universal-pattern-detector --with-semgrep .`, todos con exit 0. La suite completa la valida el CI del Xeon en la PR
(en el worktree no hay base de datos ni archivo de entorno): no la registres si no puede correr; dilo en `reporte.md`.
Una línea al CHANGELOG si el repo lo tiene.

## Fuera de alcance

- Otras claves de `config/sentry.php` u otros archivos.

PLAN_LISTO
