# Reporte md-sync-pull

Tareas 1 a 6 completas. Sin push ni merge. Salidas y códigos reales en `verificacion.txt`.

| Tarea | Commit | Rojo | Verde |
|---|---|---|---|
| 1 | `a6037d6` | 6 fallan | `tests/Declarativo/Sync` 243 pasan, PHPStan sin errores, Pint passed |
| 2 | `c8a199e` | 20 fallan (`Unknown named parameter $pull`) | 264 pasan, PHPStan sin errores, Pint passed |
| 3 | `5f4b6cc` | 2 fallan, 1 pasa | 3 pasan |
| 4 | `25d165a` | 12 fallan, 70 pasan | 82 pasan, `tsc` limpio |
| 5 | `32c8bac` | archivo nuevo en rojo (`engine.pull` no existe) | Vitest 198 pasan, `tsc` limpio, sección en README |
| 6 / final | sin código | — | Pest 1203 pasan; PHPStan, Pint, Vitest 198, `tsc`, grep: salida 0; `red-team-fuzzer` 0 ALTO / 0 MEDIO; `universal-pattern-detector` 0 ALTO / 0 MEDIO / 8 BAJO |

Criterios: `git status --short` limpio; `outbox-engine.test.ts` y `outbox-version.test.ts` sin cambios; 0 enlaces
simbólicos nuevos; commits sin atribución a IA.

## Ajustes respecto del plan

- `SyncPullController`: PHPStan (sin larastan) tipaba `orderBy()->orderBy()->limit()->get()` como `stdClass` (3
  errores). Se separó en sentencias sueltas; la consulta es la misma. Sin `@var` ni ignores.
- Tests y fixtures PHP: se quitó la línea `// tests/...` que el plan usa como rótulo y se aplicó Pint (solo formato).
- Se agregó `assertPullCursor` en `storage/types.ts` (calca `assertServerVersion`); queda exportado. Su mensaje no
  repite el cursor.
- El hook pre-commit avisa que no encuentra `./vendor/bin/pint` en la raíz y omite el formateo; Pint se corrió en el
  paquete.

## Observaciones para la revisión (detectadas leyendo el código, SIN test que las reproduzca; no se cambió el diseño)

1. **Carrera `pull` / `save` (la más seria).** `held` se calcula una vez por página, como pide el plan. Un `save()` o
   `remove()` de la app mientras se aplican los registros de esa página no queda en `held`: `pull` puede pisar la
   edición local y subir la versión guardada. La mutación sale entonces con `base_version` = esa versión nueva y puede
   sobrescribir en el servidor datos que el usuario no vio. Posibles arreglos: releer el outbox por registro (reduce la
   ventana) o serializar `pull` con `save`/`remove` por entidad (la cierra dentro de un mismo engine).
2. **Registro `held` con cursor ya avanzado.** El cursor pasa por encima de los registros retenidos. Si la mutación
   termina en `conflict`, el cursor se olvida y se reconcilia. Si queda `rejected` y después se descarta, el cambio del
   servidor no se vuelve a descargar hasta otro cambio de ese registro o un reinicio del cursor. Hoy el engine no ofrece
   descartar mutaciones.
3. **`flush` y `pull` simultáneos.** Un `delete` aplicado olvida la versión; una página pedida antes puede volver a
   crear el registro local. El tombstone lo corrige en la descarga siguiente (solo si el modelo usa `SoftDeletes`).
4. El detector marca como BAJO el tamaño de `engine.ts` y de `SyncPullController::__invoke` (82 líneas). Se dejó como
   lo fija el plan.
