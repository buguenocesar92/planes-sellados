# seg-filament-512-lazy — los snapshots diferidos (`__lazyLoad`) pasan por la misma guardia de forma

Worktree `/home/cesar/ai-worktrees/seg-filament-512`, rama `feature/filament-5-12`, base = HEAD actual. Sin push. Zona sensible. Hallazgo 2 de la segunda casa (Codex), en `~/ai-worktrees/_logs/codex2-filament-512-r3.md`.

## Diagnóstico

- El preflight de Filament 5.12 también verifica los snapshots **diferidos**: `vendor/filament/filament/src/Livewire/ValidatePanelOrigin.php:142-175` (`preflightLazySnapshots`).
  - Por cada `calls[*]` con `method === '__lazyLoad'`, toma `params[0]`, lo decodifica con `base64_decode(…, strict: true)` y luego `json_decode`.
  - Antes de llamar a `Checksum::verify()` solo exige que el resultado sea array con un `checksum` string.
- Nuestro middleware `app/Http/Middleware/SnapshotDeLivewireBienFormado.php` solo valida el snapshot **exterior**. Codex mandó un exterior válido con un diferido sin `memo`: doce envíos dieron 419 y ninguno de los dos contadores (el nuestro y el de Livewire) subió. El envío no tiene tope.
- **Fuera de este plan (decisión del arquitecto):** el hallazgo 1 de Codex, el limitador nativo de checksums de Livewire (IP literal, cupo revisado antes de validar). Es **idéntico en Livewire 4.4.8**, la versión en producción: no lo introduce esta actualización y va en un carril aparte.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es la misma validación de forma aplicada a una segunda entrada de la misma petición.

## Tarea 1 — Validar y contar los snapshots diferidos

1. **Tests primero (rojo)**, en `tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php`. Usar un exterior **válido**, obtenido como en los tests existentes, y en `calls` un `['method' => '__lazyLoad', 'params' => [<diferido>]]`.
   - **(z1)** Para cada variante de diferido malformado, la respuesta es **404 exacto** y nuestro limitador (llave por `RedDeOrigen`) sube en 1:
     - `params` que no es array;
     - `params[0]` ausente o que no es string;
     - base64 inválido (con `strict`);
     - base64 válido pero no JSON;
     - JSON que no es array;
     - sin `checksum`;
     - sin `data` o con `data` que no es array;
     - sin `memo`;
     - `memo.id` o `memo.name` ausente, vacío o que no es string.
   - **(z2)** Agotar el tope con diferidos malformados: el siguiente da **429**. Después, una actualización válida **sin** `calls` diferidos, desde la misma IP, da **200 exacto** y no toca el contador (como l1).
   - **(z3)** Un `calls[*]` con otro `method` (no `__lazyLoad`) y `params` arbitrarios no se valida aquí: lo decide Livewire. Fijar el estado que da hoy, medido.

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filament-512-lazy 1 --rojo '~/bin/carga-segura seg-f512lazy-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php'`

2. **Implementación** en `SnapshotDeLivewireBienFormado`. En `componentesBienFormados()`, después de validar el exterior de cada componente:
   - si `calls` existe, debe ser array (si no, malformado);
   - por cada elemento que sea array y tenga `method === '__lazyLoad'`, exigir que `params` sea array, `params[0]` string, `base64_decode(…, true)` string y que el JSON pase el **mismo** chequeo de forma del exterior.

   Extraer ese chequeo a un método privado reutilizable (`formaMinimaValida(array $snapshot): bool`) para no duplicarlo. Un fallo cuenta y responde igual que el exterior: `hit` atómico, 404, o 429 al pasar el tope. Actualizar el docblock.

Verificación (verde), en **un solo** comando: `~/bin/carga-segura seg-f512lazy-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php tests/Feature/GateMfaLivewireTest.php tests/Feature/Sesion/PollDelPanelConLaSesionVencidaTest.php tests/Feature/GateMfaBroadcastingTest.php tests/Feature/IngresoConElMismoTrabajoTest.php`

Commit: `fix(seguridad): los snapshots diferidos de Livewire pasan por la misma guardia de forma y el mismo límite`.

## Verificación final (sobre el estado final del código)

- `verificar.sh seg-filament-512-lazy final '<el Pest de arriba>'`
- `verificar.sh seg-filament-512-lazy final '~/bin/carga-segura seg-f512lazy-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-filament-512-lazy final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
- `verificar.sh seg-filament-512-lazy final 'git diff --exit-code c06504d0 -- vendor composer.json composer.lock'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Si un comando falla por algo ajeno, repítelo **idéntico**.

## Fuera de alcance

El limitador nativo de checksums de Livewire (carril aparte), vendor, la UI, push, PR y merge.

## Crítica del plan

Ronda acotada por hallazgo de revisión; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
