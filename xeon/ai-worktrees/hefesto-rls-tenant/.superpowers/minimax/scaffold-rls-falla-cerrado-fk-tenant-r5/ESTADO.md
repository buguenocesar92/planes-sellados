# ESTADO scaffold-rls-falla-cerrado-fk-tenant-r5 — Tarea 2 cerrada

- Rama `fix/rls-falla-cerrado-fk-tenant`, worktree `~/ai-worktrees/hefesto-rls-tenant`, repo `Hefesto-spa/hefesto-scaffold`. Sin push ni PR.
- Base `86f6a587` (Tarea 1) → HEAD `244f6788` (Tarea 2). Árbol limpio; 2 commits sobre `0b4644e4`.

## Qué se hizo

- **Tarea heredada conservada y commiteada.** Las 11 rutas sin commit (los dos emisores, el test del emisor, `ModulosPortablesTest`, los 6 dorados y `manifest.json`) eran la Tarea 2 de la r1. No se descartaron ni se tocaron: se cerraron con el commit `244f6788` y las 11 rutas literales que pide el plan. El índice traía el cambio viejo (`QueryException` calificado) y el `--only` lo alineó con el árbol.
- **Un solo cambio nuevo** (objeción 1 de Copilot-2): la guarda `_test` en `ModulosPortablesTest.php`, en el test `en PostgreSQL una atención no puede apuntar al paciente de otro tenant`, después del bloque `pdo_pgsql`. Rojo previo registrado (`grep -c "no termina en _test" = 2` fallaba con 1) y verde final con 2.
- **Pint:** el plan obliga a pasarlo por los 4 archivos (no por los dorados). Reformateó `tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php` (`fully_qualified_strict_types`, `unary_operator_spaces`, `not_operator_with_successor_space`). Por eso el verde de Pest se repitió **después** del Pint, para que la evidencia cubra los bytes commiteados. Los dorados pasaron `pint --test` de solo lectura antes del commit (`result: passed`).

## Desviaciones (todas reversibles, ninguna toca el diseño)

1. `data-py/.venv` (venv ignorado por git, con symlinks al intérprete de uv fuera del repo) hizo fallar la guarda de symlinks de `claude-arquitecto.sh revisar` con exit 1. La guarda dice «quitarlo antes de consultar», así que se movió a `/home/cesar/ai-worktrees/.cache-venv-data-py-r5/venv` y se restauró de inmediato después de la revisión. No se borró nada.
2. Se repitió el verde de Pest de la Tarea 2 después del Pint (el plan no lo pedía; sin eso la evidencia sería de bytes anteriores al commit).

## Verificación

- 15 bloques en `verificacion.txt` (30 marcas), todos `exit=0` salvo el rojo (`exit=1`, esperado).
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO, exit 0. `universal-pattern-detector --with-semgrep .`: 0 ALTO, 0 MEDIO, 6 BAJO (heurísticas de clase grande / match / lista de parámetros en `MigracionPortableEmitter`), exit 0.
- PHPStan nivel 8 completo: `[OK] No errors` (590 archivos).
- Pest: `ModulosPortablesTest` (3 warnings), suite del importador + veterinaria + migraciones portables (560 warnings, 2317 assertions), dorados (21 warnings, 73 assertions). Los warnings son los de `tests/TestCase.php:11` por el `.env` ausente en el worktree, documentados en el plan.

## Revisión

`ARQUITECTO_CADENA=minimax … claude-arquitecto.sh revisar scaffold-rls-falla-cerrado-fk-tenant-r5` → **exit 5 (BLOQUEADO)**: zona sensible (aislamiento de tenant), MiniMax no puede aprobar. No gastó modelo.

## Pendiente (arquitecto o César, no el constructor)

1. Rojo remoto de la Tarea 1: push de `86f6a587` sola a la rama y **PR en borrador hacia develop**; `ci-github.sh` tiene que salir distinto de 0 con exactamente los dos tests de PostgreSQL fallando en «Pint + Pest».
2. Push de la rama completa y PR a develop; final remoto `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --intervalo 120'` en 0, con la rama al día con develop (develop entra por merge).
3. Revisión de otra casa (`copilot2.sh` o Codex desde el 10-dic), en `revision-N.md`.
4. Avisar a dev-5e al fusionar: su rama `i141-fix-emisores-datos` entra después, con los pivotes (`scaffold-rls-pivotes-tenant`) en el mismo PR.
