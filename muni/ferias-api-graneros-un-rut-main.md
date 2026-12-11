# ferias-api-graneros — un-rut-main (integración de `origin/main` en `un-rut-endurecer`)

Rama `hotfix/claude-un-rut-endurecer-20261110` · worktree `~/Dev/muni/.worktrees/api-un-rut-endurecer-20261110`
· base `c29c333` (parent 1) · plan `.superpowers/minimax/un-rut-main/plan.md` (sellado).
Revisión 1 = APROBADO · revisión 2 = CAMBIOS (esta ronda los resuelve) · la revisión de esta ronda la hace el
arquitecto al cerrar la sesión.

**Todo queda en local**: sin push, sin PR, sin merge, sin despliegue y sin Telegram (fuera de alcance del plan).

## Qué quedó

| Commit | Qué |
| --- | --- |
| `49fe8ab` | Fusión de `origin/main` (`--no-ff`), con el único conflicto resuelto en `ModificarDatosController.php` |
| `9776311` | `chore(ferias):` cubre el contador de avisos del reenvío desde el panel (esta ronda) |

### La fusión

- `origin/main` traía la integración (#65), los avisos a inscritos (#66), el panel de solo ferias activas (#61) y los
  validadores de texto libre (#63, #64). La rama traía el endurecimiento de «un RUT, una inscripción» y la
  edición de datos con el enlace del correo.
- **Conflicto textual (uno):** `ModificarDatosController.php`. Se conservó la estructura por campo de la rama
  (`NORMALIZADORES`, `camposEditablesPara()`, bucle por campo) y se aplicó dentro del bucle, solo para `giro` y solo
  cuando es editable, el `NormalizadorInscripcion::errorDeGiro()` de main. Con el puesto ya asignado, el nombre y el
  giro se conservan sin validarse ni escribirse.
- **Incompatibilidad semántica que git NO marcó:** main cambió la firma de `renovarTestigoDeConfirmacion` y la rama
  la volvió a cambiar (suma el contador de avisos del día). El punto de llamada de main
  (`PanelInscripcionController`) quedó con 4 argumentos contra una firma de 6: sin adaptarlo, 4 pruebas de
  `CorregirCorreoApiTest` fallaban. Se adaptó: el reenvío lee con `inscripcionParaAvisar` (que ya trae el
  contador), cuenta el reenvío como un aviso más y lo escribe en la MISMA operación que rota el testigo.
- **Revisión del paso 4 del plan** (los 7 archivos que tocaron ambas ramas): en 6, todas las líneas que{main} y
  {la rama} añadieron están en la fusión — 0 perdidas. En `ModificarDatosController.php` las 3 líneas de main no
  están tal cual (la resolución las reescribió dentro del bucle por campo, con el mismo comportamiento).

### La ronda de corrección (revisión 2)

1. **Faltaba prueba del contador de avisos del reenvío del panel.** Hay dos ahora, con la fecha fija en
   `America/Santiago`: contador de hoy (2 → 3) y cambio de día (el contador de ayer no cuenta hoy: 5 → 1). Se
   demostró que sirven mutando el producto a propósito (`$avisosHoy + 1` → `$avisosHoy`): las dos caen; con el
   código restaurado salen en verde con el mismo comando literal.
2. **Docblock corrupto** en `ModificarDatosController.php:37` («lo que vale para who'd que se inscribe»): viene de los
   dos padres de la fusión (lo introdujo `0d57150`, que ya está en producción), así que **no se tocó** — corregirlo
   aquí sería editar código de la base y dejaría el texto distinto entre la rama y `main`. Queda anotado para
   corregirlo sobre `main`, en su propio commit.

## Verificación

- **Suite completa:** contenedor desechable `tools/dev/test-aislado.sh un_rut_main` (imagen derivada
  `ferias-api-graneros-test:local`) → **1 omitido, 3638 en verde, 0 fallos**. El único omitido es el que el plan
  admite: el candado de terceros de `CandadosDelEcosistemaTest`.
- Dirigidas en el host (PHP 8.5, base y Redis propios): `tests/Feature/Ferias` 1366 en verde; la tríada de la tarea 1
  45 en verde; `CorregirCorreoApiTest` 33 en verde.
- PHPStan nivel 8 sin errores · `red-team-fuzzer .` exit 0 (sin ALTOS) · `universal-pattern-detector --with-semgrep .`
  exit 0 (solo BAJOS heurísticos) · `npm run test:js` 33 en verde, 0 fallos, **1 omitida** (la de paridad, que
  necesita `PERMISOS_FRONT`; ese comando no es del plan) · árbol limpio · merge sin marcadores de conflicto.
- Los códigos de salida reales están en `.superpowers/minimax/un-rut-main/verificacion.txt` (33 bloques), con el
  informe de la ronda en `reporte.md` de la misma carpeta.

## Lo que sigue

La publicación (push, PR, merge) y el despliegue quedan fuera del alcance de este plan; la rama sigue local en la
worktree, con la fusión y la corrección commiteadas.
