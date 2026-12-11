Revisé el plan contra el código real: `ViewBillingOrder.php`, `BillingOrderResourceTest.php:394-401`, `CHANGELOG.md:6-16`, `.gitignore:54`, `comprobar-entrega.sh` (reglas 1 a 9), `revision-2.md` y `decisiones-revision-2.md`. No pude correr `git diff HEAD` porque esta sesión no tiene shell; el estado sin commit lo contrasté leyendo los archivos.

**Lo que está bien:**
- **Los cuatro puntos con cambio de `revision-2.md` quedan cubiertos.** `ViewBillingOrder.php` ya no tiene `modalContent`, `extraAttributes` ni `HtmlString`. Hay un solo docblock sobre `getHeaderActions` (`:25-29`). La aserción va antes de `mountAction`, como pide la adenda (`BillingOrderResourceTest.php:396-397`), y `use Filament\Actions\Action;` está en `:13`. El ítem 5 se declara superado, con motivo en «Fuera de alcance».
- **Las comprobaciones de la Tarea 4, paso 2a, salen 0 sobre el árbol actual.** No hay coincidencias de `modalContent|extraAttributes|HtmlString`, hay exactamente dos `/**`, y el escape `"/\*\*"` llega bien a grep a través de `bash -c`.
- **La línea del CHANGELOG cae donde dice el plan.** La viñeta `- Devolución pendiente:` es la última de «Sin publicar» (`CHANGELOG.md:15`, seguida de la línea en blanco `:16`). Las cinco pruebas `test … CHANGELOG …` de la Tarea 4 ya se cumplen con `:9-14`.
- **La compuerta no exige rojos y el resto de su contrato se cumple.** Cada `## Tarea 1..5` recibe su bloque verde (`r2-1`, `r2-2` y `r2-3`, y luego `r2-4-stan` y `r2-5-stan` como últimos bloques). `.superpowers/` está ignorado, así que no ensucia `git status` ni la regla 6. Los escáneres los registra el arquitecto en la verificación final.
- **No veo riesgos nuevos de seguridad.** No hay entradas nuevas: solo un comentario y una línea de CHANGELOG.

**Objeciones:**

1. **Hay un criterio de aceptación que no se puede verificar (plan.md:24).** El plan dice que la aserción de la adenda «se comprueba a ojo». Un constructor que sigue el plan al pie de la letra no puede comprobar nada a ojo. Además, es justo el tipo de maquillaje que motivó `revision-2.md` (ítem 2). La prueba `r2-4` no protege el orden: también pasaría si alguien vuelve a poner un `assertSee` después de `mountAction`, o si saca la aserción de la descripción.
   **Corrección:** en el paso 2.a, registrar con `verificar.sh cobros-conciliacion-r3 4` estas dos comprobaciones más. Las dos salen 0 sobre el árbol actual y no llevan comillas simples:
   `test "$(command grep -A1 "assertActionExists(.registrarDevolucion., fn (Action" tests/Feature/BillingOrderResourceTest.php | command grep -c "mountAction(.registrarDevolucion.)")" -eq 1`
   `test "$(command grep -c "assertSee(.ya se devolvió fuera del sistema" tests/Feature/BillingOrderResourceTest.php)" -eq 0`
   En plan.md:24, reemplazar «se comprueba a ojo» por «la comprueban los dos `test` anteriores».

2. **Dos instrucciones se contradicen sobre los cambios sin commit (plan.md:14 frente a :25).** El `:14` dice «revisarlos con `git diff`, conservarlos si coinciden con las decisiones y completarlos». El paso 2.b dice «Única edición permitida: …el comentario». Si el `git diff` muestra algo que no coincide con las decisiones, el constructor no sabe si corregirlo, que es lo que pide el `:14`, o no tocarlo, que es lo que pide el `:25`. Tampoco tiene un criterio mecánico para decidir si «coincide».
   **Corrección:** reescribir el `:14` así: «En el árbol ya hay, sin commit, esos cambios (`ViewBillingOrder.php` y `BillingOrderResourceTest.php`). No se editan salvo lo del paso 2.b. Si alguna comprobación del paso 2.a (incluidas las de la objeción 1) sale distinto de 0, `bloqueo.md` y parar.»

3. **Menor: el comentario del paso 2.b choca con una regla del proyecto (plan.md:25).** Ese comentario lo pedía la Tarea 4 original, pero ni `revision-2.md` ni las decisiones lo piden. Las guías del repo dicen «Prefer PHPDoc blocks over inline comments. Only add inline comments for exceptionally complex logic». Por sí solo no bloquea.
   **Corrección:** quitar el paso 2.b, de modo que el commit de la Tarea 4 lleve solo lo que piden las decisiones. Si se mantiene, anotar en el plan que la excepción es deliberada.

CRITICA: OBJECIONES
