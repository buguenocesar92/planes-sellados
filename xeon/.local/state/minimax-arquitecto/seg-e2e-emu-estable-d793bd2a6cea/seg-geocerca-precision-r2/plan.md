# seg-geocerca-precision-r2 — los tests prueban lo que dicen y la documentación no se contradice

Worktree `/home/cesar/ai-worktrees/seg-geocerca-precision`, rama `feature/geocerca-precision`, base = HEAD actual (tras `727f32d4` y este plan). Sin push. Zona sensible (ingreso). Hallazgos de la segunda casa (Codex, `~/ai-worktrees/_logs/codex2-seg-geocerca-precision.md`). Solo tests y documentación: **no se toca código de `app/`**.

## Diagnóstico

1. `tests/Feature/Huella/IngresoConHuellaGeocercaTest.php:205` `(h6)` afirma que contraseña y huella comparten el cupo de precisión, pero llama al helper `LimiteDeIntentos::cobrarALaPrecision()` directamente. Nunca cruza los dos endpoints, así que no detectaría llaves separadas por accidente.
2. `tests/Feature/Geocerca/IngresoEnLaZonaTest.php:187` `(2.8g)` dice «no hay desafío», pero solo comprueba el 422.
3. `docs/seguridad/limites-de-intentos.md:142-144` («Fuera de alcance») sigue afirmando que el ingreso con huella conserva contadores propios. Eso contradice el cupo compartido por precisión que entró en este carril.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: son tests y un párrafo de documentación.

## Tarea 1 — Tests que cruzan los dos caminos y comprueban la ausencia de desafío

1. En `IngresoConHuellaGeocercaTest.php`, junto a `(h6)`, agregar:
   - **(h6b) contraseña → huella:** con el tope configurado en N (`config(['despacho.<clave del tope de precisión>' => 3])`, la clave real en `config/despacho.php`), hacer N−1 ingresos por contraseña con clave correcta y mala precisión (cada uno 422 `ubicacion_imprecisa`). El siguiente por **huella**, con firma válida y mala precisión, da 422. El siguiente por huella da **429**.
   - **(h6c) huella → contraseña:** lo mismo al revés: N−1 por huella y luego contraseña hasta el 429.
   - Ambos usan los mismos helpers y fixtures que `(h6)` y los tests de huella del archivo (firma, credencial, `geoRancagua()` / helper de mala precisión de `tests/Pest.php`). Con el código actual deben pasar a la primera. Si alguno falla, **no** corregir `app/`: detenerse y escribirlo en `reporte.md` (sería un defecto real que decide el arquitecto).
2. En `IngresoEnLaZonaTest.php` `(2.8g)`: además del 422, afirmar que **no** se creó ni se emitió un desafío del segundo factor. Buscar en `app/Http/Controllers/Api/TokenTerrenoController.php` cómo se persiste o emite el desafío de terreno (tabla, caché, notificación o evento) y afirmar su ausencia por el mismo medio: `assertDatabaseCount`/`assertDatabaseMissing`, `Cache::has` falso, `Notification::assertNothingSent()` o `Event::assertNotDispatched(...)`, según corresponda. Hacer también la afirmación positiva en un test hermano que ya exista (o en uno nuevo `(2.8h)`): con buena precisión y segundo factor exigido, el desafío **sí** se crea. Así se demuestra que la comprobación de ausencia mira el lugar correcto.

Verificación (estos tests se esperan verdes con el código actual: no hay rojo exigible, basta el verde):
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-geocerca-precision-r2 1 '~/bin/carga-segura seg-geor2-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-geocerca-precision tests/Feature/Geocerca tests/Feature/Huella'`
- `verificar.sh seg-geocerca-precision-r2 1 'git diff --exit-code 727f32d4 -- app config routes database'`

Commit: `test(geocerca): el cupo de precisión se cruza entre contraseña y huella, y el rechazo no deja desafío`.

## Tarea 2 — Documentación sin contradicción

En `docs/seguridad/limites-de-intentos.md:142-144` («Fuera de alcance»), conservar lo que sigue siendo cierto y agregar la excepción: el cupo por **precisión** (`intentos:precision:{id}`) es de la cuenta y lo comparten la contraseña y la huella; los demás contadores de la huella siguen siendo propios. Una o dos oraciones, en el estilo del archivo.

Verificación:
- `verificar.sh seg-geocerca-precision-r2 2 '~/bin/carga-segura seg-geor2-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-geocerca-precision tests/Feature/DocumentacionAlDiaTest.php'`
- `verificar.sh seg-geocerca-precision-r2 2 'grep -q "precision" docs/seguridad/limites-de-intentos.md && git diff --exit-code 727f32d4 -- app config routes database'`

Commit: `docs(limites): el cupo de precisión es de la cuenta y lo comparten contraseña y huella`.

## Verificación final

- `verificar.sh seg-geocerca-precision-r2 final '<el Pest de la Tarea 1>'`
- `verificar.sh seg-geocerca-precision-r2 final '~/bin/carga-segura seg-geor2-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-geocerca-precision-r2 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No correr la suite completa. No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano.

## Fuera de alcance

Código de `app/`, configuración, rutas, migraciones, el APK, push, PR y merge.

## Crítica del plan

Ronda acotada por hallazgos de revisión; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
