# seguridad-graneros — snapshot-topes (issue #402, PR #406)

Estado al 2026-12-01: PR #406 abierto a develop (head `e7007b08`, ya con develop y cross-spawn 7.1.2), aprobado por
las dos casas. CI verde estricto sobre ese head (11 pass + 1 skipping, leído dos veces). **No fusionado**: espera el
aviso de dev-8b de que el release 2 está en main (va en el release 3).

## Qué cambia
- `SnapshotDeLivewireBienFormado` responde 413, sin cobrar en el cupo, cuando la petición supera
  `livewire.payload.max_size` / `max_components` / `max_calls`, antes de decodificar snapshots y de calcular HMAC.
- Todo 429 del middleware lleva `Retry-After`.
- Una lista `components` vacía, o un componente sin `updates` o sin `calls`, es malformado (404 cobrado), igual que
  lo exige Livewire.
- Prueba nueva `tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php` (14 casos), docs y CHANGELOG.

## Commits
- `4e9232f6` topes y `Retry-After` (plan `snapshot-topes`, Tarea 1)
- `043979b8` documentación (Tarea 2)
- `5db44174` forma igual a la de Livewire y bordes que exigen 200 (plan `snapshot-topes-forma`)

## Quién construyó y quién revisó
- Arquitecto: Fable 5.2 (planes). Crítica del primer plan antes de sellar: Opus (8 objeciones, todas aplicadas).
- Constructor: sonnet headless, en las dos rondas. Sin bloqueos.
- Revisión formal: Opus aprobó `snapshot-topes` (ronda 1) y confirmó la provisional de Codex (ronda 3); Opus aprobó
  `snapshot-topes-forma`.
- Segunda casa: Codex. Su revisión en la cadena formal miró un diff incremental vacío, así que se repitió sobre el
  diff completo: primera pasada **CAMBIOS** (lista vacía y componentes sin `updates`/`calls` no se cobraban; tres
  pruebas de borde no exigían 200), corregido en `5db44174`; segunda pasada sobre `origin/develop...HEAD`: **APROBADO**.

## Verificación local (códigos reales de `verificar.sh`)
- Pest: `tests/Feature/Seguridad`, `GateMfaLivewireTest`, `PollDelPanelConLaSesionVencidaTest`, `MetodoFuerte`,
  `PantallasAutenticadasSinCacheTest`: 0. PHPStan: 0. Pint: 0. `red-team-fuzzer`: 0. `universal-pattern-detector`: 0.
- Rojos registrados antes del código en las dos rondas.

## Pendiente
- Fusionar con `--match-head-commit` y sin `--delete-branch` tras el aviso de dev-8b. Si develop se mueve antes,
  actualizar (CHANGELOG: conservar ambos lados) y repetir la lectura de CI.
- Tercer punto del issue #402 (cupo mantenido lleno por un tercero): decisión abierta, fuera de este PR.

Logs: `~/Dev/reports/muni/logs/seg-snapshot-topes-*.log`.
