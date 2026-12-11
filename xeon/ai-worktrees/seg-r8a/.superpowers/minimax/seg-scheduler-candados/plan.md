# Plan: los candados del planificador vencen en minutos y no sobreviven a un reinicio

Rama `feature/claude-seg-scheduler-candados-20261127`, creada desde `origin/develop` (`b5fd833b`). Worktree
`/home/cesar/ai-worktrees/seg-scheduler-candados`. El test de aceptación
`tests/Feature/CandadosDelPlanificadorTest.php` YA está commiteado y NO se modifica (su copia de referencia está en
`.superpowers/minimax/seg-scheduler-candados/CandadosDelPlanificadorTest.php`).

REGLAS DE MEMORIA (obligatorias): todo Pest SOLO bajo flock y SOLO los tests del área:
`PEST='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-scheduler-candados'`
(seg-test.sh levanta MariaDB y Redis propios de este worktree; el arquitecto los borra al terminar, no tú).
Pint en docker y bajo el mismo flock:
`flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-scheduler-candados:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app ./vendor/bin/pint --test routes/console.php tests/Feature/CandadosDelPlanificadorTest.php`
PHPStan no aplica: `phpstan.neon` analiza solo `app/` y este plan no toca `app/`.
Sin `pkill -f`, sin push, sin gh, sin rebase/reset/stash ni cambio de rama, sin atribución a IA en commits (mensajes
en español, sin Co-Authored-By ni Claude-Session). Commit por tarea con `git commit --only -- <rutas>`. No tocar
`phpunit.xml`. `vendor/` está sin seguimiento y NO se commitea. Toda verificación se registra con
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-scheduler-candados <N|final> [--rojo] '<comando>'`
(nunca con `tee`). El aviso de phpdotenv «Failed to open stream» y los «warnings» que imprime Pest son del entorno
(el worktree no tiene archivo de entorno): Pest sale 0 igual.

## Diagnóstico

- `routes/console.php:263` (`avisos:escalar`, cada 2 min: el escalamiento del pánico), `:282` (`avisos:sin-senal`),
  `:295` (`avisos:detenida`), `:308` (`avisos:fuera-de-comuna`, las tres cada 5 min) y `:334`
  (`alertas-tecnicas:avisar`, cada minuto) usan `->withoutOverlapping()` sin argumento. En el framework instalado
  (`vendor/laravel/framework/src/Illuminate/Console/Scheduling/ManagesAttributes.php:184`) la firma es
  `withoutOverlapping($expiresAt = 1440, $releaseOnTerminationSignals = true)`: el candado vive 1.440 minutos en el
  almacén de caché (Redis en producción, `docker-compose.prod.yml:123`). Laravel lo suelta al terminar la corrida y
  al recibir SIGTERM, pero NO si al proceso lo matan sin aviso (memoria agotada, SIGKILL de Docker al vencer
  `stop_grace_period: 70s`, caída del VPS). En ese caso `skip(fn () => $this->mutex->exists($this))` salta la tarea
  en silencio hasta 24 h: un día sin escalar el pánico de una patrulla.
- `routes/console.php:320` (`RunHealthChecksCommand`, cada minuto) y `:402` (`ScheduleCheckHeartbeatCommand`, cada
  minuto) no tienen `withoutOverlapping`: `schedule:work` lanza un `schedule:run` por minuto sin esperar al anterior,
  así que una corrida lenta se solapa con la siguiente.
- `docker/supervisord.conf:43-45`: el planificador arranca con `command=php /app/artisan schedule:work` y nada borra
  los candados huérfanos al reiniciar el contenedor `worker` (el único que corre el planificador:
  `docker-compose.prod.yml:139-140`, `worker-lento` va sin supervisord).
- Las corridas duran segundos: los comandos de `app/Console/Commands/` (`EscalarSiNadieAtendio`,
  `AvisarSenalPerdida`, `AvisarPatrullaDetenida`, `AvisarPatrullaFueraDeComuna`, `AvisarAlertasTecnicas`) consultan
  la base y encolan avisos, sin llamadas de red; las comprobaciones de salud que salen a la red esperan 2 s cada una
  (`app/Support/Salud/OsrmCheck.php:48`, `config/alertas-tecnicas.php:44`).

Decisión de cada N (minutos). El candado huérfano se pone al segundo 0 de una corrida y vence N minutos después:

| Tarea (monitorName) | Intervalo | N | Por qué |
|---|---|---|---|
| `escalamiento-de-avisos` | 2 min | 3 | Tarda segundos; 3 min de margen. Huérfano: se salta la corrida del minuto 2 y la del 4 ya entra, dentro de los 5 min de gracia del vigilante. Con 2 el vencimiento coincide con la corrida siguiente y queda en carrera. |
| `aviso-de-senal-perdida`, `aviso-de-patrulla-detenida`, `aviso-de-patrulla-fuera-de-comuna` | 5 min | 4 | Tardan segundos; 4 min de margen. Menor que el intervalo: el huérfano ya venció en la corrida siguiente y no se salta ninguna. |
| `comprobaciones-de-salud`, `avisador-de-alertas-tecnicas`, `latido-del-planificador` | 1 min | 2 | Tardan segundos (tiempos de espera de red de 2 s); 2 min de margen. Huérfano: se saltan a lo sumo dos corridas; el latido sigue dentro de los 5 min de `ScheduleCheck::heartbeatMaxAgeInMinutes(5)`. |

`schedule:clear-cache` al arranque: SÍ, pero solo en el programa `laravel-schedule` de supervisord. No en
`docker/docker-entrypoint.prod.sh`: ese entrypoint lo comparten `app`, `worker-lento` y `reverb`, y un reinicio de
cualquiera de ellos le borraría el candado a una tarea que el planificador tiene corriendo en `worker`. La forma
exacta del comando ya se probó con el supervisord real de la imagen `seguridad-graneros-app` (un primer comando que
falla no impide el `exec`, y el proceso supervisado queda siendo el del `exec`, no un shell):

```
command=/bin/sh -c "php /app/artisan schedule:clear-cache || true && exec php /app/artisan schedule:work"
```

`|| true` y no `;`: en supervisord un ` ;` empieza un comentario, y si Redis no contesta al arrancar el planificador
debe partir igual. Costo aceptado: si supervisord reinicia solo `schedule:work` (sin reiniciar el contenedor) mientras
un `schedule:run` hijo sobrevivió, esa única corrida podría solaparse; `stopasgroup`/`killasgroup` ya matan al grupo
y los comandos no repiten lo ya avisado.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa (un argumento de configuración por tarea
  y un comando de arranque); no hay tres casos de estructura repetida ni acoplamiento que un patrón resuelva.

## Tarea 1

Archivos: `routes/console.php`, `docker/supervisord.conf`. Test (ya commiteado, no se toca):
`tests/Feature/CandadosDelPlanificadorTest.php`.

Primero el rojo (el test falla con el código actual):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-scheduler-candados 1 --rojo 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-scheduler-candados --compact tests/Feature/CandadosDelPlanificadorTest.php'
```

Cambios exactos en `routes/console.php` (solo el encadenado de estas siete tareas; ninguna otra tarea cambia, las
diarias y la horaria conservan `->withoutOverlapping()` a secas):

1. `avisos:escalar`: `->withoutOverlapping()` → `->withoutOverlapping(3)`.
2. `avisos:sin-senal`, `avisos:detenida`, `avisos:fuera-de-comuna`: `->withoutOverlapping()` → `->withoutOverlapping(4)`.
3. `RunHealthChecksCommand::class`: agregar `->withoutOverlapping(2)` entre `->everyMinute()` y `->monitorName(...)`.
4. `alertas-tecnicas:avisar`: `->withoutOverlapping()` → `->withoutOverlapping(2)`.
5. `ScheduleCheckHeartbeatCommand::class` (última tarea del archivo): agregar `->withoutOverlapping(2)` entre
   `->everyMinute()` y `->monitorName(...)`. Sigue siendo la ÚLTIMA tarea del archivo.

En cada una, un comentario breve en español (estilo del archivo) que diga el porqué del número, con la razón de la
tabla del diagnóstico. En el bloque de `avisos:escalar`, completar el párrafo que hoy explica `withoutOverlapping()`
con: el candado vence en 3 minutos porque el de 24 h por defecto, si matan al contenedor a media corrida, deja el
escalamiento sin correr un día.

Cambio exacto en `docker/supervisord.conf`, sección `[program:laravel-schedule]`: la línea `command=` pasa a ser,
literal:

```
command=/bin/sh -c "php /app/artisan schedule:clear-cache || true && exec php /app/artisan schedule:work"
```

Encima de `[program:laravel-schedule]`, un bloque de comentario con `;` al inicio de línea (estilo del de Horizon)
que explique: borra los candados huérfanos al arrancar; va acá y no en el entrypoint porque el entrypoint lo
comparten otros contenedores; `|| true` para partir aunque Redis no conteste; `exec` para que supervisord vigile a
`schedule:work`. Ninguna otra línea del archivo cambia. No tocar `docker/docker-entrypoint.prod.sh`,
`docker-compose.yml`, `docker-compose.prod.yml` ni `Dockerfile`.

Verificación (salida esperada: código 0, `Tests: ... passed`, ningún `failed`):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-scheduler-candados 1 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-scheduler-candados --compact tests/Feature/CandadosDelPlanificadorTest.php tests/Feature/TareasVigiladasTest.php tests/Unit/ProcesosDeColaTest.php tests/Unit/DrenadoDelWorkerAlDesplegarTest.php tests/Feature/CachesDeArranqueEnProduccionTest.php tests/Feature/HorizonConfiguradoTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-scheduler-candados 1 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-scheduler-candados:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app ./vendor/bin/pint --test routes/console.php tests/Feature/CandadosDelPlanificadorTest.php'
```

Criterios de aceptación:
- Los tres tests de `CandadosDelPlanificadorTest` pasan sin modificar el archivo de test.
- `git diff b5fd833b -- routes/console.php` solo muestra los siete encadenados y sus comentarios.
- `git diff b5fd833b -- docker/supervisord.conf` solo muestra la línea `command=` del planificador y su comentario.

Commit: `git commit --only -m '<mensaje en español con el porqué>' -- routes/console.php docker/supervisord.conf`.

## Tarea 2

Archivos: `CHANGELOG.md`, `docs/DESPLIEGUE.md`.

- `CHANGELOG.md`: una entrada nueva al INICIO de la lista de `### Corregido` de `## [Sin publicar]` (la primera
  `### Corregido` del archivo), en lenguaje llano como las vecinas, ancho de línea ≤ 120: los candados de las tareas
  frecuentes del planificador vencían en 24 h y, si el contenedor moría a media corrida, el escalamiento del pánico
  podía quedar un día sin correr; ahora vencen en 2 a 4 minutos según la tarea, las comprobaciones de salud y el
  latido tampoco se solapan, y el planificador borra los candados huérfanos al arrancar. Candado:
  `tests/Feature/CandadosDelPlanificadorTest.php`.
- `docs/DESPLIEGUE.md`: en el punto que describe el servicio `worker` («colas `avisos` y `default`, y el
  planificador. Arranca con supervisord.», cerca de la línea 599), agregar una frase: al arrancar, el planificador
  borra sus candados (`schedule:clear-cache`), y si una tarea frecuente aparece «saltada» tras una caída brusca se
  recupera sola en minutos; a mano: `docker exec seguridad-graneros-app-worker php artisan schedule:clear-cache`.

Verificación (salida esperada: código 0):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-scheduler-candados 2 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-scheduler-candados --compact tests/Feature/DocumentacionAlDiaTest.php'
```

Criterios de aceptación: la entrada está bajo `## [Sin publicar]` → `### Corregido`; `DocumentacionAlDiaTest` pasa.

Commit: `git commit --only -m '<mensaje en español>' -- CHANGELOG.md docs/DESPLIEGUE.md`.

## Verificación final

Con todo commiteado (`git status --short` sin cambios rastreados pendientes):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-scheduler-candados final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-scheduler-candados final 'universal-pattern-detector --with-semgrep .'
```

Salida 1 de un escáner = hallazgo alto: se corrige y se vuelve a correr.

## Fuera de alcance

- Las tareas diarias y la horaria (`withoutOverlapping()` de 24 h): el borrado al arranque ya las cubre tras un
  reinicio; decidir un vencimiento propio para cada una es otro carril.
- `docker/docker-entrypoint.prod.sh`, los compose, el `Dockerfile`, `app/`, `config/`, `phpunit.xml`.
- El test de aceptación: no se modifica.
- Push, PR y despliegue.

PLAN_LISTO
