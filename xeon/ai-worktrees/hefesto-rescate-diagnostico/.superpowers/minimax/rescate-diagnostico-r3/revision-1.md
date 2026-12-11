## Revisión de rescate-diagnostico-r3, ronda 1: aprobado

MiniMax implementó lo que pedía el plan, y la evidencia de `verificacion.txt` coincide con el diff.

**Tarea 1** (commit `f297b4bf`, con el mensaje literal del plan)
- **Alcance:** solo cambian los 3 archivos permitidos. No hay `@phpstan-ignore`, ni baseline, ni `assert()`, ni `@var` en línea.
- **`Diagnosticador.php:76`:** el closure quedó exactamente como pedía el paso 2: `static fn (array $a): string => strtolower((string) ($a['host'] ?? ''))`.
- **`Diagnosticador.php:418`:** ahora es `$completo = count($lista) < 100;`. Es equivalente al original, porque en esa rama `$completo` siempre vale `true`.
- **`DiagnosticarPendientes.php:24-31`:** usa la única forma permitida (`orderBy('id')->pluck('id')->each(...)`) y se quitó el `use` de `Eloquent\Collection`. Encola los mismos ids en el mismo orden.
- **Test nuevo** (`DiagnosticadorTest.php:401-426`): es literal al paso 1b. El helper `rddDiagnosticar` acepta `atributos` y `archivo` (`:30`). Junto con el test de `:83`, que no aprueba el host, distingue el caso.
- **PHPStan:** el rojo quedó registrado con rc=1 y los 3 errores del diagnóstico. Después del cambio sale `[OK] No errors` con exit 0.
- **Resto de verificaciones:** Pint en exit 0. La regresión de `TrabajoDeDiagnosticoTest` + `DiagnosticadorTest` pasa 51 tests. El filtro del test nuevo, con `--fail-on-empty-test-suite`, encuentra y pasa 1 test.

**Tarea 2**
- Los 6 comandos salen con exit 0.
- Están en verde los dos casos que pedía el plan: «UTF-16LE sin BOM» y «hallazgo 2: si el tope se llena…».

**Tarea final**
- Con `build/` borrado, `DiagnosticadorTest` pasa 29 tests.
- Los dos tests Node de `schemas/` pasan 47 de 47.
- PHPStan sale en verde.
- `red-team-fuzzer .`: 0 ALTO, exit 0. El único MEDIO está en un test (`TrabajoDeDiagnosticoTest.php:194`) que esta ronda no tocó.
- `universal-pattern-detector` sobre los dos archivos: exit 0, solo hallazgos BAJO. El plan ya decidió que no se aplica ningún patrón de diseño.
- `git status --porcelain -- packages schemas` está vacío.

**Seguridad:** el cambio no introduce entradas nuevas del cliente, ni hosts nuevos, ni secretos. `ClienteHttpSeguro` sigue rechazando el host CDN aprobado (la lista de las 15 peticiones no lo incluye), así que no se abre una vía de SSRF.

VEREDICTO: APROBADO
