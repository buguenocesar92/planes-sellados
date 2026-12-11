revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-06T20:09:16-03:00 contexto: git archive HEAD 8b0321ca + .superpowers/minimax/i141-fix-emisores-datos/plan.md
---
### Respuesta a las 5 preguntas

1. **¿El diagnóstico y los `archivo:línea` son correctos?**
   Sí en lo sustancial: los tres hallazgos (F06, N1/F04, F08 en modelo y pivotes) y todas las anclas de código en `generador/` y `presets/` coinciden literalmente con el repo (`ModeloEloquentEmitter.php:96,98,158-160,285-288,313-333,338,352`, `FilamentResourceEmitter.php:114,245,398,415-421`, `AlcanceDeTenantEmitter.php:17-104,51-55,66-72,154-170`, `Esquema.php:117,177-180`, `OrdenTopologico.php:71-97`, `MigracionPortableEmitter.php:26,39-41,96-112,208-250`, `PerteneceATenant.php:43-57`, `TenantBuilder.php:34-36`, `TestModuloEmitter.php:173-203`, `EmisoresDeDatosTest.php:118-136`). Solo hay imprecisiones menores de línea en tres referencias a tests (ver **DE FORMA**).

2. **¿Los tests de aceptación prueban lo que dicen y fallarían sin el cambio?**
   Sí. Los conteos de rojo/verde son coherentes con el código actual:
   - Tarea 1 (`ModeloOcultaCifradosTest.php` y `EdicionConCifradosTest.php`): fallan 6/8 casos antes del cambio (pasan solo los 2 de entidades sin cifrados).
   - Tarea 2 (`TenantFallaCerradoTest.php`): fallan los 6/6 casos antes del cambio.
   - Tarea 3 (`DestinoDelMismoTenantTest.php` y `PivoteDelMismoTenantTest.php`): fallan 4/7 y 10/13 respectivamente antes del cambio, ejercitando `attach`, `sync`, `updateExistingPivot`, `comoTenant`, ids inexistentes, soft deletes, ausencia de tenant y pivotes con catálogo compartido.

3. **¿El código propuesto cierra el hallazgo de seguridad sin abrir otro (fuga de secretos, fallo abierto, IDOR entre tenants)?**
   Sí, dentro del alcance declarado:
   - **F06**: `ocultos()` oculta todo campo cifrado, toda credencial (`clasificacion === 'credential'`) y todo `_hash` en `$hidden`. `mutateFormDataBeforeFill()` en `Edit*` rellena únicamente campos cifrados visibles en el formulario y excluye explícitamente `ReglasUi::esCredencial($campo)`, evitando fuga de credenciales y el borrado silencioso al editar en Filament.
   - **N1/F04**: `alCrear()` falla cerrado siempre que `tenantActual() === null` (incluso con `tenant_id` explícito). `comoTenant()` usa pila estática con `try`/`finally`, rechaza `''` y no actúa como bypass (`apply()` y `alCrear()` siguen aplicando sobre el tenant del contexto).
   - **F08 (FK y pivotes)**: `exigirDestinosDelTenant()` consulta `withoutGlobalScopes()->whereKey(...)->where(self::CLAVE, ...)` contra el tenant de la fila (y falla cerrado si la fila no tiene tenant). `PivoteDeTenant` valida ambos extremos aislados en `creating` y `updating` (cuando cambia FK o related key) contra `tenantActual()` y falla cerrado sin tenant. Los límites conocidos (query builder directo, `alActualizar` sin tenant, `app.tenant_id` en PostgreSQL dentro de `comoTenant`, columna/RLS de pivotes a cargo de dev-da) quedan documentados explícitamente en «Entrega» y «Fuera de alcance».

4. **¿Los comandos de verificación son válidos y literales?**
   **No en Tarea 3 y en Verificación final.** En la Tarea 3 se coló `CredencialesModeloTest.php` en las comprobaciones de `git diff --name-only` y en el `git commit`, lo que garantiza un `exit=1` y bloqueo del constructor; y en Verificación final los dos escáneres se ejecutan sin `~/bin/carga-segura`, contradiciendo una prohibición explícita del propio plan.

5. **¿Hay huecos que dejen al constructor cumplir la letra y no la intención?**
   No en el código ni en los tests (las ediciones están ancladas con bloques «Antes» literales y únicos, y los tests de aceptación fijan tanto el comportamiento runtime como el código emitido). El riesgo real es el inverso: los dos defectos **DE FONDO** abajo impiden completar el plan si se ejecuta al pie de la letra.

---

### Objeciones DE FONDO

1. **Comandos de verificación y commit de la Tarea 3 rotos por incluir `CredencialesModeloTest.php`** — [plan.md](file:///home/cesar/.cache/agy1.R5mdqj/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L1064), [plan.md](file:///home/cesar/.cache/agy1.R5mdqj/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L1847-L1852), [plan.md](file:///home/cesar/.cache/agy1.R5mdqj/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L1859), [plan.md](file:///home/cesar/.cache/agy1.R5mdqj/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L1867), [plan.md](file:///home/cesar/.cache/agy1.R5mdqj/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L1871)
   - Las `Rutas permitidas` de la Tarea 3 (`:1064`) y el texto de `:1847` y `:1898` declaran exactamente **10 archivos** y NO incluyen `tests/Generador/Importador/Emisores/CredencialesModeloTest.php` (que solo se edita y commitea en la Tarea 1, según `:254-255` y `:733`).
   - Sin embargo, el paso 6 (`:1851`), el `git commit --only --` (`:1859`), `pint --test` (`:1867`) y la verificación verde `git diff --name-only HEAD~1 HEAD` (`:1871`) listan **11 archivos** incluyendo `CredencialesModeloTest.php`.
   - Consecuencia: `:1851` y `:1871` fallarán siempre (`exit=1`) porque `CredencialesModeloTest.php` no tiene cambios en la Tarea 3, forzando al constructor a detenerse en `bloqueo.md`. Hay que eliminar `tests/Generador/Importador/Emisores/CredencialesModeloTest.php` de esas cuatro líneas.

2. **Contradicción directa entre la prohibición de `carga-segura` y los comandos de escáneres en Verificación final** — [plan.md](file:///home/cesar/.cache/agy1.R5mdqj/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L249-L250), [plan.md](file:///home/cesar/.cache/agy1.R5mdqj/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L1886-L1887)
   - `:249-250` establece en *Prohibiciones del constructor (sin excepción)*: «Ningún comando fuera de `~/bin/carga-segura` corre tests, PHPStan ni escáneres».
   - `:1886-1887` invocan `red-team-fuzzer --base "$B" .` y `universal-pattern-detector --with-semgrep --base "$B" .` directamente, sin envolverlos en `~/bin/carga-segura`.
   - El constructor no puede obedecer ambos mandatos a la vez: debe envolverse cada escáner en `~/bin/carga-segura` o corregir la prohibición.

---

### Objeciones DE FORMA

1. **Cita imprecisa de líneas para la regla de PII en `ModuloVeterinariaVersionadoTest.php`** — [plan.md](file:///home/cesar/.cache/agy1.R5mdqj/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L102) vs [ModuloVeterinariaVersionadoTest.php](file:///home/cesar/.cache/agy1.R5mdqj/tests/Generador/ModuloVeterinariaVersionadoTest.php#L15-L41)
   - `plan.md:102` cita `:15-21` y su segundo caso como los que exigen `encrypted_seguro` para PII; en realidad `:15-21` solo ejecuta `module verify` y la comprobación de PII está únicamente en el segundo caso (`:23-41`, líneas `:28` y `:34-40`).

2. **Desfase menor de líneas en citas a tests de dorados** — [plan.md](file:///home/cesar/.cache/agy1.R5mdqj/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L209-L210) vs [ModeloEloquentEmitterTest.php](file:///home/cesar/.cache/agy1.R5mdqj/tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php#L12-L14) y [HashYTenantEmitterTest.php](file:///home/cesar/.cache/agy1.R5mdqj/tests/Generador/Importador/Emisores/HashYTenantEmitterTest.php#L10-L23)
   - `ModeloEloquentEmitterTest.php` tiene el caso dorado en `:12-14` (no `:11-13`) y `HashYTenantEmitterTest.php` cubre los dorados en `:10-23` (no `:13-17`).

3. **Tarea 0 no verifica la existencia de `CredencialesEmisoresTest.php`, que la Tarea 1 sí ejecuta** — [plan.md](file:///home/cesar/.cache/agy1.R5mdqj/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L279), [plan.md](file:///home/cesar/.cache/agy1.R5mdqj/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L738)
   - La compuerta de Tarea 0 (`:279`) solo hace `test -f tests/Generador/Importador/Emisores/CredencialesModeloTest.php`, mientras que el verde focal de Tarea 1 (`:738`) pasa además `tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php` a Pest. Conviene comprobar ambos archivos en Tarea 0.

4. **Redacción en Verificación final incompatible con el conteo exacto de 3 commits** — [plan.md](file:///home/cesar/.cache/agy1.R5mdqj/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L1876), [plan.md](file:///home/cesar/.cache/agy1.R5mdqj/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L1885)
   - `:1876` permite «más solo commits de `.superpowers/`, si los hubiera», pero `:1885` exige `test "$(git rev-list --count "$B"..HEAD)" = 3` (y `:17` ya dice que el plan no se versiona).

5. **Sentido inverso no probado en runtime para pivote con catálogo compartido** — [plan.md](file:///home/cesar/.cache/agy1.R5mdqj/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L1394-L1409)
   - El test runtime de pivote mixto solo ejercita `$articuloDeA->etiquetasM()->attach($compartida->getKey())` (extremo aislado como `pivotParent`). Aunque `exigirExtremosDelTenant()` (`:1777-1790`) es simétrico y `:1423-1431` verifica la emisión en ambos modelos, añadir `$compartida->articulosM()->attach($articuloDeA->getKey())` reforzaría la prueba del extremo aislado como `pivotRelated`.

CRITICA: OBJECIONES
--- rc=0
