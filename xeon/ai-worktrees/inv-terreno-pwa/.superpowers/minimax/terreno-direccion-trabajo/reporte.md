# Reporte — terreno-direccion-trabajo

## Tarea 1 (única)
- Tests primero: `DireccionDeTrabajoTest` (17 `it`) y `DireccionDeTrabajoEstructuraTest` (a–e), commit solo de esos dos archivos.
  - Rojo de comportamiento: 16 fallidos y 1 verde (el `it` del test 5, regresión ya verde). Todos fallan por la lógica (PUT 404≠204, falta `direccion_de_trabajo_id`, 403≠422 en altas).
  - Rojo de estructura: (a) y (c) fallan; (b), (d) y (e) ya verdes (regresión).
- Implementación:
  - `App\Support\DireccionDeTrabajo`: clave de sesión atada a la cuenta, caché por petición, olvida valores inválidos y direcciones borradas.
  - `Activo::scopeVisiblesEnTerrenoPara`; `scopeVisiblesPara` intacto.
  - `PUT` y `DELETE /api/v1/direccion-de-trabajo` con `DireccionDeTrabajoController` y `ElegirDireccionDeTrabajoRequest`, con el throttle de escritura.
  - Lecturas acotadas: `ResuelveActivoVisible`, `BuscarActivoController`, `BootstrapController` (recintos e índice), `InventarioController` y `ChecklistDeSalaController`.
  - Escrituras acotadas: `GuardarActivoRequest` (403 por rol antes de validar y recinto acotado), `AbrirAuditoriaRequest`, `AuditoriaRecintoController::autorizar` y `RegistrarDetallesRequest`.
  - `BootstrapData.direccion_de_trabajo_id` y `generated.d.ts` regenerado.
  - Comentarios desactualizados al día.
  - `AltaDeActivosTest`: solo título y aserción del encargado (422).

## Commits
- 1b74d6b: tests en rojo
- abf7b2b: ajuste de los tests (el rojo falla por la lógica, no por el propio test)
- b5c7b4c: implementación

## Verificaciones (exit code)
- Rojo `test-aislado.sh dir_trabajo …DireccionDeTrabajoTest.php`: 1, con resumen de Pest (16 failed, 1 passed).
- Rojo `pest …EstructuraTest`: 1 (2 failed, 3 passed).
- Verde, comando compuesto (estructura 5/5, pint, PHPStan nivel 8 «No errors», `types:check`): 0.
- Verde, `test-aislado.sh` con DireccionDeTrabajo, AltaDeActivos, Bootstrap y ChecklistDeSala: 0, 65 tests pasados.
- Final `red-team-fuzzer .`: 0 (sin hallazgos).
- Final `universal-pattern-detector --with-semgrep .`: 0 (solo avisos de olor, p. ej. `__invoke` largo de Bootstrap, no hallazgo alto).
- Tests DB de la verificación final y push/CI: del arquitecto, no corridos.

## Datos
No se contrastaron datos reales: todo con datos sintéticos del escenario de pruebas.

## Desvíos
- Primer commit de tests: hubo que usar `git add -N` porque `commit --only` no acepta archivos nuevos sin rastrear.
- Test 16: usa el literal `'inventario.direccion_de_trabajo'` en `withSession` en vez de `DireccionDeTrabajo::CLAVE`, para que el rojo no sea «clase inexistente» (es el mismo valor).
- Tests de estructura: aserciones con `expect([archivo => bool])->toBe(...)` en lugar de pasar un mensaje a `toContain`, que lo trataba como otra aguja.
- `test-aislado.sh` imprimió «container … is not running» al limpiar, tras el resumen de Pest; salida 0 y tests corridos, no lo tomé como fallo de entorno.

## Ronda 1 de revisión
- Test 16 de `DireccionDeTrabajoTest.php`: `withSession([DireccionDeTrabajo::CLAVE => 'abc'])` en lugar de la clave escrita a mano.
- Docblock de `NO_ENCONTRADO` en `ResuelveActivoVisible.php` actualizado con el texto de la revisión.
- `pint --dirty`: passed.
- Verificación 1 (pint --test + phpstan sobre `app/Http/Controllers/Api/V1`): exit 0, sin errores.
- Verificación 2 (`test-aislado.sh dir_trabajo DireccionDeTrabajoTest`): exit 0, 17 tests, 202 aserciones.
- Commit local solo con las dos rutas. Sin push.
