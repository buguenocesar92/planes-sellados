Ronda 3 aprobada. Los dos puntos marcados `[REPETIDO]` en la revisión 2 quedaron resueltos, y la Tarea 6 cumple el plan sellado.

**Puntos de la revisión 2**
1. **Línea 30 de `politica-privacidad.md`:** ya no es una edición prohibida. El arquitecto adoptó esa redacción en el plan, tal como la propia revisión 2 permitía. Revertirla haría fallar `NoPromesaDeConocimientoCeroTest`, que el plan exige en verde. La comprobación `git diff --exit-code 38e069d -- resources/legal/borradores` sale 0 al empezar y al final de la Tarea 6.
2. **Prueba del menú partida en dos:** ahora tiene su explicación en tres sitios:
   - en el plan (diagnóstico y «Cambios al plan»);
   - en el comentario de `tests/Feature/Legal/TextosLegalesPanelTest.php:181-183`;
   - en la prueba nueva de `:191-206`, que vacía el estado entre peticiones como lo hace Octane.

   El plan prohíbe crear `bloqueo.md` por estos dos puntos, y no se creó.

**Tarea 6 (commit `9a35de5`)**
- **Pruebas:** la prueba y el comentario son idénticos a los pasos 1 y 3 del plan. Ninguna aserción anterior cambió, y el commit toca un solo archivo.
- **Rojo:** `cl-6-rojo` salió 1 con `1 failed`, en `assertDontSee('Textos legales')` (línea 198 antes de insertar el vaciado). Es el rojo que el plan pedía.
- **Verde:** `cl-6`, `cl-6-mdb`, `cl-6-pint`, `cl-6-post` y `cl-6-stan` salieron 0. `git diff --stat 38e069d` muestra solo `TextosLegalesPanelTest.php`.
- **Comprobación cruzada:** los números de verificacion.txt coinciden con el diff. El rojo da 4 aserciones (el verde con el vaciado son 5), el verde 61 pruebas y la de MariaDB 10.

**Commits `4543a6a` y `75fd170` (insignia del borrador y tablas con nombre propio)**
No están en `plan.md`, pero los autorizó el arquitecto por escrito en `decisiones-ui.md`. El código coincide literal con ese documento:
- `LegalDocumentResource.php:89-92`;
- `MarkdownLegal.php:25-32`.

Sus rojos y verdes están registrados como `cl-4-*` y `cl-2-*`.

**Seguridad**
- No hay cambios de seguridad nuevos. La numeración de tablas solo genera un entero interno y no mete texto del usuario en el HTML.
- `red-team-fuzzer` no encontró nada alto. Marcó dos avisos medios, ya conocidos y aceptables:
  - el `{!! $html !!}` sale de `Str::markdown` con `html_input=escape` y enlaces inseguros apagados, y lo prueba `PaginasLegalesTest`;
  - el `DB::statement` está en el helper de pruebas.

**Verificación final**
- La suite completa en PostgreSQL pasó: 2095 pruebas, 22 saltadas (las que necesitan Docker de verdad) y 1 marcada como riesgosa.
- En MariaDB pasaron las 50 pruebas legales.
- PHPStan y Pint salieron limpios. `composer.json`, `composer.lock` y los `package*.json` no cambiaron respecto de `7f70a5d`.

VEREDICTO: APROBADO
