# Reporte — observabilidad de fábrica (slug `observabilidad`)

Rama `feature/observabilidad`, worktree `/home/cesar/ai-worktrees/hefesto-observabilidad`.
Plan sellado: `.superpowers/minimax/observabilidad/plan.md`. Evidencia cruda con códigos de
salida: `.superpowers/minimax/observabilidad/verificacion.txt`.

## Qué quedó hecho

| Tarea | Qué entró | Commit |
|---|---|---|
| 1 | `config/observability.php` (latidos, smoke, metrics), `.env.example`, `Latido`, `SondaDeCola`, latido del programador en `routes/console.php` | `f0599bf` |
| 2 | `php artisan smoke`: una línea JSON por chequeo, `--omitir`, salida 1 si algo falla | `30e5787` |
| 3 | `ContadoresHttp` (contadores en caché) + `MedirHttp` (middleware global) | `f285003` |
| 4 | `SoloRedDeMetricas`, `Indicadores` (texto Prometheus), `MetricasController`, ruta `/metrics` | `9b54b8a` |
| 5 | Sección `## Observabilidad` de `README-despliegue.md` | `c81a6d7` |
| — | Entrada de changelog (la observabilidad de fábrica se trae a un sistema que ya nació) | `7517bad` |

Los tests de aceptación son copia literal de los adjuntos: el `cmp` del plan pasa para los
cinco (`LatidoTest`, `SmokeTest`, `ContadoresHttpTest`, `EndpointDeMetricasTest`,
`ObservabilidadViajaAlProyectoTest`).

## Verificaciones (todas con código de salida real en `verificacion.txt`)

| Tarea | Bloque | Salida |
|---|---|---|
| 1 | rojo (la clase no existía) + verde (12 casos + `EnvExampleCompletoTest` + `RespaldoVigiladoTest`) | 2 → 0 |
| 2 | rojo (el comando no existía) + verde (`SmokeTest` + `LatidoTest`) | 2 → 0 |
| 3 | rojo (la clase no existía) + verde (32 casos: contadores, sondas, observabilidad y frontera de rol) | 2 → 0 |
| 4 | rojo (la ruta no existía) + verde (64 casos: todo `tests/Feature/Observabilidad` + sondas) | 1 → 0 |
| 5 | rojo (faltaba la sección del README) + verde (viaje al proyecto + `EnvExampleCompletoTest`) | 1 → 0 |
| final | suite (95 casos), PHPStan nivel 8 (repo entero, sin errores), Pint (rutas de código), `cmp` de los cinco adjuntos, `red-team-fuzzer` (0 ALTO, 0 MEDIO) y `universal-pattern-detector --with-semgrep` (0 ALTO, 0 MEDIO) | todo 0 |

## Desviaciones del plan, y por qué

1. **La suite necesitaba una base y el worktree no tiene ninguna.** El worktree nace sin
   `.env` y sin MariaDB; `ObservabilidadTest`, `FronteraDeRolTest`, `SondasDeOrquestacionTest`,
   `RespaldoVigiladoTest` y `SaludDelSistemaTest` la piden. Se levantó una MariaDB aislada
   (contenedor `obs-observabilidad-db`, red `obs-observabilidad-net`, puerto local 13308) y se
   apuntaron las variables `DB_*` **en el entorno** del comando de verificación, no en la cadena
   del comando: `verificacion.txt` no guarda ninguna credencial. Para repetirla:

   ```bash
   export DB_HOST=127.0.0.1 DB_PORT=13308 DB_USERNAME=observab
   export DB_PASSWORD="$(docker exec obs-observabilidad-db cat /tmp/obs-app-pass.txt)"
   ~/bin/carga-segura obs-final -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Observabilidad
   ```

   Para la tarea 3 se usó además el rodeo que el propio plan contemplate
   (`tools/dev/test-aislado.sh`); su bloque quedó en verde y con la salida de los 32 casos.

2. **PHPStan sobre un subconjunto de rutas falla por una regla de descarte.** El comando del
   plan (rutas sueltas) devuelve «Ignored error pattern … was not matched in reported errors»:
   es el patrón de descarte de `presets/inertia-react/archivos/app`, que no se encuentra al
   analizar solo una parte. Se registró el análisis **entero** (`phpstan analyse` sin rutas),
   que es el mismo que corre el CI y una supérset de las rutas del plan: sin errores. Y también
   el de las rutas del plan **con** `presets/inertia-react/archivos/app` añadida (con ella el
   patrón de descarte encuentra su camino): sin errores. El bloque del comando tal cual lo dejó
   el plan se retiró con `### VERIFICAR-RETIRADO` —su salida queda en el archivo, sin borrar—
   porque su rojo es del aviso de PHPStan sobre una ruta que el subconjunto no analiza, no del
   código.

3. **La suite completa del repo pasa.** No es un paso del plan, pero es lo que deja claro que
   el middleware global, la ruta nueva y los contadores no rompen nada: 1510 casos en verde,
   45 omitidos y 2 «risky», en el contenedor aislado.

4. **Los dos escáneres encontraron dos BAJOS y no se siguieron.** `Smoke.php` tiene 368 líneas
   (umbral 350) e `Indicadores.php` mezcla dos preocupaciones transversales. Los dos son BAJOS y
   el plan ya decidió —y esta tarea lo repite— que **no** se introduzca un patrón de diseño:
   son piezas pequeñas y directas, sin variantes intercambiables. Quedan anotados, no aplicados.

5. **Conflicto entre dos pasos del plan: Pint y `cmp`.** El paso 3 pide `pint --test` sobre
   `tests/Feature/Observabilidad` y `tests/Generador/ObservabilidadViajaAlProyectoTest.php`, y el
   paso 4 exige que esos archivos sean copia **literal** de los adjuntos. Los tres adjuntos no
   son Pint-clean (`fully_qualified_strict_types`, `ordered_imports`), así que ambos pasos no
   pueden ser verdes a la vez. El detalle está en `bloqueo.md`.

## Riesgos que conviene conocer

- **Cada petición paga unos counters en Redis.** `MedirHttp` está en la pila global: por
  petición hace un `INCRBY` por clase de estado, uno por cada bucket que la duración alcanza
  (2 o 3 en una petición normal), más el contador y la suma: entre 4 y 9 ida y vuelta a Redis.
  Con `OBSERVABILITY_HTTP_METRICS=false` se apaga todo (y `/metrics` no publica el
  histograma). Es el precio de que el histograma sobreviva a varios workers de Octane; si en
  la isla se midiera el INP y molestara, ese interruptor es la salida.
- **`/metrics` es de la isla, no del mundo.** Sin `OBSERVABILITY_METRICS_CIDRS` responde 404 a
  todo, y con cabeceras de túnel o proxy responde 404 aunque la IP del socket esté
  permitida. Publica estados y conteos, nunca mensajes de excepción, hosts, usuarios ni rutas.

## Lo que sigue fuera de alcance

Todo lo de infra-contabo (`ISLA_SMOKE_CMD`, el timer horario, `roles/alertas_envio`, el scrape),
el canal de alerta propio, Horizon y Prometheus/Grafana/Alertmanager, y los carriles
registro-21719, wcag-ci y propagacion. Los archivos compartidos (`bootstrap/app.php`,
`config/observability.php`, `routes/console.php`, `.env.example`, `README-despliegue.md`) solo
sumaron líneas: no se reordenó ni se reformateó nada existente.

## Re-plan 29-nov: cierre del constructor

- Los tres adjuntos reemitidos se copiaron con `cp` (commit `42502cd`); `cmp` y `pint --test` pasan a la vez.
- Pest (final) 95 verdes con MariaDB aislada; PHPStan, red-team-fuzzer y universal-pattern-detector sin hallazgos altos/medios.
- Nota: el comando 2 literal de PHPStan (sin `presets/inertia-react/archivos/app`) sale 1 por un «ignored error pattern» no coincidente
  del `phpstan.neon` al acotar rutas; se registró la variante `obs-phpstan-rutas` (con esa ruta), verde. La salida roja literal se conserva.

## Corrección de la revisión 1
El comando literal de PHPStan con subconjunto de rutas sale 1 por un patrón de `ignoreErrors` de `phpstan.neon`
(`presets/inertia-react/archivos/app/*`) que el subconjunto no analiza: no es un error de código. Sus marcas se
retiraron (`VERIFICAR-RETIRADO`, salida intacta). Evidencia en verde: PHPStan completo sin rutas (`obs-phpstan-full`,
«No errors») y el del plan con la ruta del preset añadida (`obs-phpstan-rutas`, «No errors»).
