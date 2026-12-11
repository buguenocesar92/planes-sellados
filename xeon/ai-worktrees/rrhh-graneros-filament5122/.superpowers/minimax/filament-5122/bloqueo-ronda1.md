# Bloqueo filament-5122 — Tarea 1, verificación 8 (humo dirigido): la cláusula `[0-9]+ passed` del literal es insatisfacible en este repo

**NO es una regresión de Filament 5.12.3.** Es un defecto del literal de la verificación. Las tres condiciones que
el plan enuncia como regla se cumplen; la que falla es una cuarta cláusula que el plan no explica y que contradice
su propia regla.

## Comando

Verificación 8 de la Tarea 1, registrada tal cual en el plan:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/sin-fallos-en-base.sh /home/cesar/ai-worktrees/rrhh-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log tests/Feature/EscaladaAlCrearCuentaTest.php tests/Feature/PanelImportarDotacionTest.php tests/Feature/PanelSolicitudesTest.php tests/Feature/TemaMuniUiPublicadoTest.php tests/Feature/ImportarDotacionEstadoDelServidorTest.php && /home/cesar/bin/carga-segura rh5122-humo -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/rrhh-graneros-filament5122 --colors=never <los mismos 5 archivos> > .../rh5122-humo.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar.sh .../suite-base.log .../rh5122-humo.log && l="$(grep -E "^ *Tests: " .../rh5122-humo.log | tail -1)" && echo "$l" | grep -qE "[0-9]+ passed" && ! echo "$l" | grep -qE "failed|skipped|incomplete|risky"'
```

**Salida (exit=1):**

```
ninguno de los 5 tests fallaba en BASE
BASE : Tests: 1 failed, 583 warnings, 20 skipped, 181 passed (5578 assertions)
FINAL: Tests: 33 warnings (130 assertions)
sin fallos nuevos frente a BASE (2 previos)
### VERIFICAR fin tarea=1 rojo=0 exit=1
```

## Qué esperaba el plan

«Sale 0 si no hay fallos nuevos frente a BASE (`comparar.sh`, por nombre). Fallo nuevo: no corregir, `bloqueo.md`
(test, cola del log y punto del delta que parece tocarlo) y detenerse.»

## Qué pasó

Las cuatro etapas del literal, una por una:

| Etapa | Resultado |
|---|---|
| `sin-fallos-en-base.sh` (los 5 tests no fallaban en BASE) | **OK** — «ninguno de los 5 tests fallaba en BASE» |
| La suite corrió sobre 5.12.3 | **OK** — `Tests: 33 warnings (130 assertions)`, sin `failed` |
| `comparar.sh` (sin fallos nuevos por nombre) | **OK** — «sin fallos nuevos frente a BASE (2 previos)» |
| `! grep -qE "failed\|skipped\|incomplete\|risky"` | **OK** — la línea `Tests:` no contiene ninguno |
| `grep -qE "[0-9]+ passed"` | **FALLA** — la línea es `Tests: 33 warnings (130 assertions)`, sin contador `passed` |

La única cláusula que falla es la quinta.

## Causa exacta: falta el `.env` que el CI sí crea

Diagnóstico con `--display-warnings` sobre `tests/Feature/TemaMuniUiPublicadoTest.php`
(log: `diag-warnings.log`):

```
file_get_contents(/home/cesar/ai-worktrees/rrhh-graneros-filament5122/.env): Failed to open stream: No such file or directory
  at vendor/vlucas/phpdotenv/src/Store/File/Reader.php:73
    73▕      $content = Option::fromValue(@\file_get_contents($path), false);
```

Es **phpdotenv buscando el `.env` que no existe en este worktree**. Cada arranque de la app dispara el aviso y
PHPUnit marca el test con estado `!` (warning, `W`) en vez de `passed`.

El CI **sí** lo tiene: `ci.yml:108-111` hace `cp .env.example .env` y `php artisan key:generate` antes de correr Pest
(con el mismo `php -d memory_limit=1G ./vendor/bin/pest`, sin flags extra). Con `.env` presente, phpdotenv lee el
archivo sin avisar y los tests salen `passed`.

`suite.sh` —el ayudante que este carril usa para todos los humos— **no reproduce ese paso**, y el propio plan lo
anota: «el CI además copia `.env.example` y corre `key:generate`, `ci.yml:108-111`, y `suite.sh` no lo reproduce».
El plan, además, prohíbe crear, leer o editar el archivo de entorno de Laravel («Fuera de alcance») y el arnés
bloquea cualquier acceso a `.env`.

**De ahí que `[0-9]+ passed` sea insatisfacible:** con `suite.sh` ningún test de `tests/Feature/` llega a `passed`;
el subconjunto sale entero como `N warnings` y con `0 passed`. En la suite completa de BASE los `181 passed` son de
`tests/Unit/` (`20 skipped, 177 passed` según la línea base del arquitecto).

Las cifras de la suite completa son **idénticas** en BASE y en el final, lo que confirma que 5.12.3 no cambia ni un
aviso:

| | BASE (5.12.1) | Final (5.12.3) |
|---|---|---|
| `Tests:` | `1 failed, 583 warnings, 20 skipped, 181 passed (5578 assertions)` | `1 failed, 583 warnings, 20 skipped, 181 passed (5578 assertions)` |

En BASE, con Filament 5.12.1, esos mismos cinco archivos salen igual:

```
   WARN  Tests\Feature\EscaladaAlCrearCuentaTest
   WARN  Tests\Feature\ImportarDotacionEstadoDelServidorTest
   WARN  Tests\Feature\PanelImportarDotacionTest
   WARN  Tests\Feature\PanelSolicitudesTest
   WARN  Tests\Feature\TemaMuniUiPublicadoTest
```

Es decir: la cláusula `[0-9]+ passed` **nunca pudo dar 0** para un subconjunto formado solo por tests de `Feature`,
ni en BASE ni con 5.12.3. La regla enunciada por el arquitecto en «Respuesta a la crítica (ronda 3) - 1 (humos
enmascarados)» es otra y sí se cumple:

> «cada humo exige antes que sus tests no fallaran en BASE (`sin-fallos-en-base.sh`) y después una línea `Tests:` sin
> `failed|skipped|incomplete|risky`»

## Evidencia de que NO hay regresión

1. **Mismo número de tests por archivo**, BASE (5.12.1) vs. 5.12.3:
   `EscaladaAlCrearCuentaTest` 3/3, `PanelImportarDotacionTest` 4/4, `PanelSolicitudesTest` 17/17,
   `TemaMuniUiPublicadoTest` 6/6, `ImportarDotacionEstadoDelServidorTest` 3/3 → 33/33.
2. **Mensajes de warning byte-idénticos**: se extrajo el sufijo `→ <mensaje>` de las 33 líneas `!` de ambos logs y
   el `diff` sale vacío. 5.12.3 no introduce ni un aviso nuevo.
3. **`comparar.sh`**: «sin fallos nuevos frente a BASE (2 previos)» — los 2 previos son
   `Tests\Feature\PisoDeTiempoDeAutenticacionTest`, ajenos a este carril.
4. Las 33 pruebas corrieron con **130 assertions**, o sea que no fueron saltadas.

## Ajuste que pido al arquitecto

Dos caminos, ambos de una línea. El primero no toca nada del repo y es el que el propio plan ya enuncia:

**A) Cambiar la quinta cláusula por la regla enunciada** en los tres humos que la usan (verificación 8 de la Tarea 1,
«Humo de snapshots» de la Tarea 1 y verificación 3 de la Tarea 2 — los tres corren subconjuntos de `Feature` y los
tres caen en lo mismo):

```
&& l="$(grep -E "^ *Tests: " <log> | tail -1)" && ! echo "$l" | grep -qE "failed|skipped|incomplete|risky"
```

y, si se quiere conservar la garantía de que las pruebas realmente corrieron, acompañarla de la cuenta de assertions
en vez de la de `passed`:

```
&& l="$(grep -E "^ *Tests: " <log> | tail -1)" && echo "$l" | grep -qE "[0-9]+ assertions" && ! echo "$l" | grep -qE "failed|skipped|incomplete|risky"
```

Los dos ayudantes (`sin-fallos-en-base.sh`, `comparar.sh`) quedan igual: ya fallan cerrado y son la parte que
efectivamente detecta una regresión.

**B) Hacer que `suite.sh` reproduzca el `.env` del CI** (el paso `ci.yml:108-111`: `cp .env.example .env` +
`key:generate`). Con `.env` presente, phpdotenv deja de avisar y los tests de `Feature` salen `passed`, con lo que
el literal original funciona sin tocarlo. **No lo hice**: los ayudantes de `/home/cesar/ai-worktrees/_planes/filament-5122/`
están fuera de alcance para el constructor, el plan prohíbe crear el archivo de entorno de Laravel y el arnés
bloquea cualquier acceso a `.env`. Si el arquitecto prefiere esta vía, es un cambio de una línea en `suite.sh` y los
tres humos se vuelven a correr sin tocar el plan.

Con cualquiera de las dos, las cifras que ya están medidas dan el mismo veredicto: **no hay regresión**.

## Qué se hizo mientras tanto

Nada se corrigió ni se reintentó con otros flags. Se siguió con las partes independientes (verificaciones 9 y 10 de
la Tarea 1, el commit de la Tarea 1, la Tarea 2 y el Final), con el mismo criterio: ninguna corrección de código,
solo el resultado medido. La Tarea 1 y la Tarea 2 quedan commiteadas; el Final queda pendiente de que el arquitecto
ajuste el literal y re-ejecute los tres humos con la regla que él enuncia.
