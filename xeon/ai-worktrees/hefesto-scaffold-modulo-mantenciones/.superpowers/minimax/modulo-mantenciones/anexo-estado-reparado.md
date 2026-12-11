# Anexo — reparación del estado del carril (2026-12-11)

## Qué se encontró

El carril `modulo-mantenciones` conservaba el `plan.md` sellado y las revisiones 1 y 2, pero el
estado había quedado incoherente:

- `base.txt` apuntaba a `0315cfa8`, que es el commit de la propia corrección de la revisión 2
  (la última obra del carril). Con esa base, `git diff base` devuelve solo el merge de `develop`
  (130 archivos, 13 753 líneas de los módulos `soporte`, `requerimientos` y `obsidian-sync`) y
  **no** muestra la obra de `mantenciones`: la revisión siguiente habría revisado el trabajo de
  otra rama.
- `critico-plan.txt` decía `ninguno`: la cadena de críticos del script no había respondido.
- `revision-1.md`, `revision-2.md` y `ronda.txt` estaban restaurados de una copia anterior al
  re-sella, mezclados con un `base.txt` posterior.

## Qué se hizo

1. **Copia de las revisiones** a `anexo-revision-1.md` y `anexo-revision-2.md` (el `sellar` borra
   las revisiones del estado y del worktree).
2. **Re-sella con la base real del carril**: `a62d497a`, el commit que el propio plan declara en su
   Diagnóstico (`El árbol está limpio y en a62d497a`) y padre del primer commit del módulo
   (`f8d8b602`). Es la única base desde la que el diff muestra la obra completa del carril.
   La base la escribe la skill (`sellar`), no a mano: para que la skill tomara esa base, el `HEAD`
   se movió a `a62d497a` con `git checkout --detach` durante el `sellar` y se volvió a la rama
   `feature/modulo-mantenciones` justo después. No se reescribió historia ni se tocó ningún
   commit.
3. **Motivo de `ARQ_CRITICA_PLAN=0` escrito en el plan** (sección «## Re-sella del 2026-12-11»).

## Por qué no hubo crítico externo hoy (2026-12-11)

| Casa | Estado verificado |
|---|---|
| Copilot | sin créditos (27 min de enfriamiento; la cadena del script lo salta) |
| DeepSeek | sin saldo (402) y vetado en repos municipales |
| Opus | no se llama desde una sesión MiniMax |
| Antigravity directo (`agy` y `agy2`) | `RESOURCE_EXHAUSTED (429) Individual quota reached`; `agy usage`: Gemini 0 % semanal, se restablece el 2026-12-13 |
| Claude (cuenta personal) | `You've hit your weekly limit`, se restablece el 2026-12-17 |
| `claude-api` (clave de la consola) | `Invalid API key` |
| Codex | sin cuota hasta las 09:32; después de esa hora sí respondió (es el revisor de esta ronda) |

## Evidencia nueva que aporta este anexo

- `bash verificar.sh modulo-mantenciones final './vendor/bin/phpstan analyse --no-progress --memory-limit=2G'`
  → `[OK] No errors` (nivel 8, config del repo; el constructor no lo había corrido).
- Suite propia del módulo sin los tests que necesitan base de datos:
  `./vendor/bin/pest` sobre los seis archivos de `tests/Generador/Modulos/Mantenciones` salvo
  `MigracionesDelModuloTest.php` → `125 warnings (378 assertions)`, 0 fallos. Pest rotula
  «warnings» en vez de «passed» por el aviso de `file_get_contents` del arranque (falta el `.env`
  del worktree); el mismo aviso sale en `MigracionesEstaticasTest`, que no toca el módulo.
  `MigracionesDelModuloTest` (33 tests) necesita MariaDB y queda para el CI del PR, como dice el plan.

## Lo que副校长 la compuerta de entrega (commit `5e68f475`)

La compuerta de entrega rechazaba el carril por dos motives, los dos el mismo comando: la carpeta
entera del módulo (`./vendor/bin/pest tests/Generador/Modulos/Mantenciones`) salía con `exit=2`
porque los 33 tests de `MigracionesDelModuloTest` **daban error** (no se omitían) al no haber
MariaDB en el worktree. La última marca verde de ese par era roja.

Causa: `MigracionesDelModuloTest` no tenía guarda de base. El plan deja esos tests para el CI
(`## Cierre`, punto 3) y da el verde local de la tarea 4 con `MigracionesEstaticasTest`, pero el
comando de verificación de la carpeta no era ejecutable sin base.

Corrección (patrón del repo, el mismo del módulo de requerimientos): con `seOmitePorHerramientaAusente`
—el helper de `tests/Pest.php`— el archivo se omite cuando no hay MariaDB, con el motivo escrito;
en CI **no** se omite, falla (`En CI falta «MariaDB»`), porque una omisión dejaría sin probar las
migraciones. Comprobado: sin `CI`, los 33 tests quedan `skipped` (JUnit: `tests=33 failures=0
errors=0 skipped=33`); con `CI=1`, los 33 fallan con `RuntimeException` y el suite sale en `exit=2`.
El CI del PR no cambia: allí hay MariaDB y los 33 tests corren (quedó registrado `gh pr checks 185`
en verde, con los 155 tests del módulo).

Después del cambio, la carpeta entera sale `Tests: 158 warnings (378 assertions)`, `exit=0`, y la
compuerta de entrega da `0` (sin motivos).

## Ronda 2 de revisión (Codex): 10 ítems, 7 de código

Codex revisó la obra completa (base `a62d497a`) y devolvió `VEREDICTO: CAMBIOS` con 10 ítems
(`revision-2.md`). El script re-planificó solo: selló el **plan v2** (7 tareas) y la base se mantuvo.

Los 7 defectos de código se aplicaron con TDD (rojo y verde en `verificacion.txt`, 40 marcas nuevas):

| Ítem | Commit | Qué entró |
|---|---|---|
| 1 | `2c35b028` | el lector rechaza esquemas, enlaces y FIFO **antes** de abrir |
| 2 | `6e1c867a` | la numeración de visitas no falla con el respaldo vacío ni con un id de nueve dígitos |
| 3 | `2efa03c4` | un id duplicado o con formato inválido deja de ser referenciable |
| 4 | `d0fdfcbf` | los ids y las referencias se validan ya normalizados |
| 5 | `5730bff8` | el validador rechaza la severidad, los minutos y el historial que el importador no soporta |
| 6 | `55b877ef` | el lector distingue un objeto JSON de una lista antes de convertir |
| 7 | `480d21e7` | el respaldo comprueba los traslapes de visita y cierra la hora con `\z` |

Verificación final: PHPStan nivel 8 `[OK] No errors` (exit 0) y la carpeta del módulo
`Tests: 175 warnings (423 assertions)` (exit 0; 33 tests de migraciones omitidos sin base).
Pint: `passed`.

## Lo que quedó bloqueado, y por qué

Los ítems 8, 9 y 10 de la revisión (y la tarea 7 del plan v2) **exigen el CI del PR**: el bloque
comprueba que el `headRefOid` del PR 185 sea igual al HEAD que se va a fusionar, con los 33 tests
de migraciones ejecutados y las diez migraciones probadas en PostgreSQL. Eso exige **publicar** el
commit, y este encargo prohíbe push/PR/merge. Se registró el intento honesto como rojo esperado
(`tarea=7`, `verificar.sh --rojo`, exit del comando distinto de 0) y el cierre queda para quien
publique.

Por lo mismo, la ronda 3 se corrió con `ARQ_COMPUERTA_ENTREGA=0`: la compuerta de entrega solo deja el
motivo «Tarea 7 sin verificación en verde», es decir, el bloque de CI que exige el push. El resto
de la compuerta pasa (tareas con verde, escáneres en 0, nada sin commitear, espejo idéntico).
