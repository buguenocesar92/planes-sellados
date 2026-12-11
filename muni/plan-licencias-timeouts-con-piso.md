# Plan

Que ninguna variable de entorno vacía o inválida deje a licencias con un timeout HTTP infinito, un umbral de
fotomontaje en 0 o la analítica sin caché. Es la misma variante que ya se corrigió en vigencias y purgas: `(int) env()`
convierte `''`, `'true'`, `'abc'` o `'-5'` en 0 (o negativo).

## Diagnóstico

Quedan 6 `(int) env()` en `config/licencias.php` (rama recién creada desde `origin/develop`, que ya trae
`App\Support\EnteroDeEntorno::conMinimo(mixed $valor, int $porOmision, int $minimo): int`):

| Clave | Línea | Uso | Qué pasa con 0 |
|---|---|---|---|
| `validacion.copymove_umbral` (`VALIDACION_COPYMOVE_UMBRAL`, 30) | ~108 | `ValidacionDocumentalService.php:1182` | todo documento se marca como posible fotomontaje |
| `ocr.remoto.timeout` (`OCR_REMOTO_TIMEOUT`, 60) | ~199 | `OcrRemotoService.php:47` `Http::timeout()` | `timeout(0)` = sin límite: el job queda colgado |
| `ocr.remoto.timeout_vivo` (`OCR_REMOTO_TIMEOUT_VIVO`, 10) | ~200 | `OcrService.php:276` | el ciudadano espera sin límite |
| `analitica.timeout` (`ANALITICA_TIMEOUT`, 20) | ~242 | `AnaliticaService.php:57` | sin límite |
| `analitica.cache_min` (`ANALITICA_CACHE_MIN`, 30) | ~243 | `AnaliticaService.php:40` | sin caché: cada carga golpea el servicio |
| `llm.timeout` (`LLM_TIMEOUT`, 90) | ~251 | `LlmExtractorService.php:49` | sin límite |

Las claves de la tabla son relativas al archivo: en código y tests van SIEMPRE completas —
`licencias.validacion.copymove_umbral`, `licencias.ocr.remoto.timeout`, `licencias.ocr.remoto.timeout_vivo`,
`licencias.analitica.timeout`, `licencias.analitica.cache_min`, `licencias.llm.timeout`— tanto en `config('…')` como
en `config()->set('…', …)`.

Los servicios además re-castean con `(int) config(..., N)`: un config cacheado viejo o publicado puede traer 0.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Se reutiliza `EnteroDeEntorno::conMinimo`.

## Tarea 1

- En `config/licencias.php`, las 6 claves pasan a `EnteroDeEntorno::conMinimo(env('<VAR>'), <defecto>, 1)` con los
  mismos defectos de la tabla. Ninguna otra clave cambia.
- En los 5 servicios citados (`ValidacionDocumentalService`, `OcrRemotoService`, `OcrService`, `AnaliticaService`,
  `LlmExtractorService`), todos, el valor leído del config pasa también por `EnteroDeEntorno::conMinimo(config('<clave>'),
  <defecto>, 1)` (defensa contra config cacheado/publicado con 0). En `OcrRemotoService.php:47` el `$timeout` explícito
  que llega por parámetro se respeta si es ≥ 1; si es < 1, se usa el del config.
- Tests en `tests/Unit/ConfigEnvVaciaTest.php`, con `configConEntornoVacio('licencias', [...])` (patrón del archivo),
  un `describe` nuevo `timeouts y umbrales con piso`:
  1. Ausente → cada clave vale su defecto (30, 60, 10, 20, 30, 90).
  2. `''`, `'  '`, `'0'`, `'-5'`, `'true'`, `'abc'`, `'1.5'` → cada clave vale su defecto.
  3. `'45'` → 45 en cada clave; `'1'` → 1.
- En cada servicio, el valor efectivo sale de un método protegido propio que se prueba (obligatorio):
  `AnaliticaService::tiempoDeEsperaEfectivo(): int` (20) y `AnaliticaService::minutosDeCacheEfectivos(): int` (30),
  `LlmExtractorService::tiempoDeEsperaEfectivo(): int` (90), `OcrRemotoService::tiempoDeEsperaEfectivo(?int $explicito): int`
  (60; respeta `$explicito` si es ≥ 1, si es `null`, 0 o negativo usa el config saneado),
  `OcrService::tiempoDeEsperaVivoEfectivo(): int` (10) y `ValidacionDocumentalService::umbralDeFotomontajeEfectivo(): int`
  (30), cada uno con
  `EnteroDeEntorno::conMinimo(config('<clave>'), <defecto>, 1)`. Las llamadas existentes usan esos métodos.
- `tests/Unit/ServiciosTimeoutsTest.php` (obligatorio): para cada método, con `config()->set('<clave>', 0)`, `-5`,
  `'abc'` y `null`, devuelve su defecto; con `45` devuelve 45. Invoca los métodos con una subclase anónima o
  `Closure::bind`/reflexión (sin red). Para `OcrRemotoService`: `5` → 5; `0`, `-5`, `null` → config saneado.
- Complementario y opcional: un `Http::fake` por servicio sólo si en `vendor/laravel/framework/src/Illuminate/Http/Client/`
  existe una vía para leer el timeout del `PendingRequest`; dilo en `reporte.md`.

Verificación (mismo prefijo de entorno MariaDB que `.superpowers/minimax/purgas-seguras/verificacion.txt`; si el
contenedor `licencias-purgas-test-db` está detenido, `docker start licencias-purgas-test-db`):

```bash
bash "$S/verificar.sh" timeouts-con-piso 1 --rojo '<prefijo> php -d memory_limit=1G ./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php --colors=never'
bash "$S/verificar.sh" timeouts-con-piso 1 '<prefijo> php -d memory_limit=1G ./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php --colors=never'
bash "$S/verificar.sh" timeouts-con-piso 1 --rojo '<prefijo> php -d memory_limit=1G ./vendor/bin/pest tests/Unit/ServiciosTimeoutsTest.php --colors=never'
bash "$S/verificar.sh" timeouts-con-piso 1 '<prefijo> php -d memory_limit=1G ./vendor/bin/pest tests/Unit/ServiciosTimeoutsTest.php --colors=never'
bash "$S/verificar.sh" timeouts-con-piso 1 '! git grep -nE "\(int\) env\(" -- config/licencias.php'
bash "$S/verificar.sh" timeouts-con-piso 1 '! git grep -nE "\(int\)[[:space:]]*config\(.licencias\.(validacion\.copymove_umbral|ocr\.remoto\.timeout|ocr\.remoto\.timeout_vivo|analitica\.timeout|analitica\.cache_min|llm\.timeout)" -- app'
bash "$S/verificar.sh" timeouts-con-piso 1 'for k in validacion.copymove_umbral ocr.remoto.timeout ocr.remoto.timeout_vivo analitica.timeout analitica.cache_min llm.timeout; do n=$(git grep -howF "licencias.$k" -- app | wc -l); echo "$k=$n"; [ "$n" -eq 1 ] || exit 1; done'
```

`<prefijo>` es literalmente el que usa el primer comando de `purgas-seguras/verificacion.txt` (copia exacta). Salida
esperada: los dos rojos fallan en los casos nuevos (el de servicios, porque los métodos aún no existen); los verdes
pasan (exit 0) y ejecutan todos los tests de cada archivo; los dos `git grep` no encuentran nada (exit 0): no queda
`(int) env()` en el config ni `(int) config()` directo de esas seis claves en `app/`.

Commit: `fix(config): timeouts, umbral de fotomontaje y caché de analítica con piso`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" timeouts-con-piso final '<comando>'`, todos con exit 0:

```bash
<prefijo> php -d memory_limit=1G ./vendor/bin/pest --colors=never
./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Salida esperada: Pest sin fallos (si un test ajeno falla por tiempo con la máquina cargada, repítelo y demuestra que
falla igual en `origin/develop`), PHPStan `[OK] No errors`, Pint `passed`, escáneres 0 ALTO. Una línea al CHANGELOG.

## Fuera de alcance

- Las claves sin `(int)` (`phash_reuso`, `resolucion_min`, `screen_score`) y cualquier otra clave.
- El throttle encadenado después de `->group()` en `routes/web.php:456` (decisión pendiente de César).

PLAN_LISTO
