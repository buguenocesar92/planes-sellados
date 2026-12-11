**Ronda 2: apruebo.** El cambio cumple la Tarea 1 y la Tarea 2 del plan y no toca nada fuera de alcance.

**Tarea 1**
- **`emisoresInstalar` movida sin cambios:** pasó de `EmisoresDeDatosTest.php` a `ApoyoEmisores.php` con la misma firma y el mismo cuerpo. Solo se agregó el `use EmisoresDeDatos` que necesita, como pedía el plan.
- **Desvío justificado en `uiCargarVeterinaria()`:** MiniMax la movió de `CargaRealRecursoTest.php` a `ayuda-emisores-ui.php`. Era necesario, porque el test de aceptación solo incluye `ApoyoEmisores.php` y `ayuda-emisores-ui.php`; si la función se quedaba en el otro test, ese archivo no funcionaría corrido solo. Ahora carga los modelos reales con `emisoresInstalar('veterinaria')`.
- **Fixture de modelos falsos:** `modelos-minimos.php` está borrado.
- **Test nuevo:** `ConvivenciaDeEmisoresTest.php` es idéntico al del plan.
- **Ajuste de preparación en `CargaRealRecursoTest.php`:** la nueva función `uiPacienteGuardado()` (líneas 55-76) se limita a preparar los datos y respeta el plan:
  - Ninguna aserción se modificó.
  - La subclase reemplaza `save()` por lo mismo que hace el modelo real al guardar: llama a `validarValores()` y `validarEstado()`, ambos públicos en el modelo emitido.
  - `syncOriginal()` es necesario porque el `puedeTransicionar` real mira el estado guardado.
  - El test pasa a comprobar las reglas reales del modelo en vez de las del modelo falso, así que queda más exigente, no menos.

**Verificaciones** (según `verificacion.txt`, contrastado con el diff)
- **Rojo registrado:** antes del cambio aparece el fatal `Cannot redeclare class …AtencionClinica`.
- **Directorio `tests/Generador/Importador` completo:** ya no hay `FatalException`. Sale con código 1 por un solo fallo, `relations_objeto.json` en `ValidadorIrTest`, que es anterior y ajeno a este cambio; el plan dice explícitamente que no se le exige salida 0.
- **`tests/Generador/Importador/Emisores`:** salida 0.
- **Los dos archivos juntos, en ambos órdenes:** salida 0.
- **PHPStan:** `[OK] No errors`.
- **Pint:** `passed`.
- Los avisos `file_get_contents` que salen en casi todos los tests ya estaban en la corrida en rojo de antes del cambio; no vienen de aquí.

**Tarea 2:** `red-team-fuzzer` da 0 hallazgos altos y `universal-pattern-detector` 0 altos y 0 medios; los 62 bajos son de código que no tocó este cambio.

**Alcance y seguridad**
- Solo cambian archivos de `tests/`; no se tocaron `generador/` ni los emisores.
- No hay secretos ni entradas externas.
- El commit está en español y no lleva atribución a la IA.

VEREDICTO: APROBADO
