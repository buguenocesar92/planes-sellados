# Reporte — observabilidad-fix (slug `observabilidad-fix`)

Rama `feature/observabilidad`, worktree `/home/cesar/ai-worktrees/hefesto-observabilidad`.
Plan sellado: `.superpowers/minimax/observabilidad-fix/plan.md`. Evidencia cruda con códigos de
salida: `.superpowers/minimax/observabilidad-fix/verificacion.txt`.

## Qué quedó hecho

| Tarea | Qué entró | Commit |
|---|---|---|
| 1 | `app/Support/Observability/Indicadores.php`: `familiaLatidos()` agrupa las muestras **por familia** (no por latido) y `familiaGauge()` declara HELP+TYPE+sus muestras juntas, omitiendo la familia sin muestras | `0a46b73` |
| 1 | `tests/Feature/Observabilidad/FormatoDeExposicionTest.php`: copia literal del adjunto (7 casos) | `0a46b73` |

Un solo commit, las dos rutas. El `git diff` de la tarea no toca nada más: ni `Metrics.php`, ni
`MetricasController.php`, ni `Latido.php`, ni los tests del carril anterior.

## Verificaciones (todas con código de salida real en `verificacion.txt`)

| Bloque | Qué corre | Salida |
|---|---|---|
| rojo (tarea 1) | `pest tests/Feature/Observabilidad/FormatoDeExposicionTest.php` sobre el código viejo | `5 failed, 2 passed (16 assertions)` → exit 1 (exactamente lo que el plan anticipaba) |
| verde (tarea 1) | `pest tests/Feature/Observabilidad` (62 casos, los 7 nuevos incluidos) | exit 0 |
| final 1 | suite del plan (90 casos: observabilidad, viaje al proyecto, sondas, `.env.example`) | exit 0 |
| final 2 | `phpstan analyse` **completo**, sin rutas | `[OK] No errors` → exit 0 |
| final 3 | `pint --test` sobre las dos rutas | `{"tool":"pint","result":"passed"}` → exit 0 |
| final 4 | `cmp` del test nuevo contra su adjunto | sin salida → exit 0 |
| final 5 | `cmp` de `LatidoTest`, `SmokeTest`, `ContadoresHttpTest`, `EndpointDeMetricasTest` contra los adjuntos del carril anterior | sin salida → exit 0 |
| final 6 | `red-team-fuzzer .` (31 archivos) | 0 ALTO, 0 MEDIO → exit 0 |
| final 7 | `universal-pattern-detector --with-semgrep .` (11 archivos) | 0 ALTO, 0 MEDIO, 2 BAJO → exit 0 |

## Desviación del plan, y por qué

**La suite final necesita una base y el worktree no tiene ninguna.** El `.env` del repo apunta al
servicio de Docker `db:3306`, que no resuelve desde el host: la primera corrida del paso final 1
salió con **exit 1** y dos fallos de `SondasDeOrquestacionTest` (`/readyz` en 503 porque la base no
responde). Es el mismo rodeo que ya usó el carril anterior y que el plan contempla en su sección de
PHPStan: se levantó una MariaDB aislada y se apuntaron las variables `DB_*` **en el entorno** del
comando de verificación, no en la cadena del comando — `verificacion.txt` no guarda ninguna
credencial. La salida roja se conserva en el archivo; la repetición del mismo comando con el
entorno listo salió verde.

```bash
# contenedor: obsfix-db (mariadb:11), red obs-observabilidad-net (alias db), 127.0.0.1:13309
export DB_HOST=127.0.0.1 DB_PORT="$(cat /tmp/obsfix-db.port)"
export DB_USERNAME=sistema DB_PASSWORD="$(cat /tmp/obsfix-db.pass)" DB_DATABASE=sistema_test
~/bin/carga-segura obsfix-final -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Observabilidad ...
```

La contraseña es de un solo uso, vive en `/tmp/obsfix-db.pass` (fuera del repo) y se discarded con
el contenedor. Nada de esto toca `.env`, que no se leyó ni se modificó.

**Los dos escáneres encontraron dos BAJOS y no se siguieron.** `app/Console/Commands/Smoke.php:1`
(368 líneas, clase masiva) y `app/Support/Observability/Indicadores.php:1` (mezcla dos
preocupaciones transversales: caché y métricas). Los dos BAJOS ya estaban antes de esta rama —el
archivo de métricas trae `respondeBase()`/`respondeCache()` desde el carril anterior— y el plan ya
decide que **no** se introduzca un patrón de diseño: son piezas pequeñas y directas, sin variantes
intercambiables que justifiquen Builder ni Strategy. Quedan anotados, no aplicados.

## Lo que cambia en el contrato de `/metrics`

- Cada familia sale **entera y una sola vez**: su `# HELP`, su `# TYPE` y después todas sus
  muestras, sin otra familia en medio. Con N latidos, `hefesto_latido_edad_segundos` ya no
  reaparece N veces.
- `hefesto_latido_edad_segundos` **no se declara** cuando ningún latido tiene marca: una familia
  vacía no informa. `hefesto_latido_atrasado` sí se declara, con una muestra por latido esperado.
- No cambian nombres, textos de ayuda, etiquetas ni valores. `/metrics` sigue siendo texto
  Prometheus 0.0.4, sin `# EOF`.

## Fuera de alcance (no se tocó)

`Metrics.php`, `MetricasController.php`, `SoloRedDeMetricas.php`, `Latido.php`,
`ContadoresHttp.php`, `config/`, `routes/`, `bootstrap/`, los tests del carril anterior y sus
adjuntos. Tampoco se tocó la documentación ni el CHANGELOG: el contrato de `/metrics` no cambia,
solo el orden de las líneas.
