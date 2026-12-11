Reví el plan contra el código. Tiene defectos que conviene corregir antes de sellarlo. El más grave es que la regla del piso no repara las filas que la 1.27.1 ya dejó a medianoche, aunque el CHANGELOG diga que sí.

1. **La regla de `alDiaConPiso` deja sin reparar justo el daño de la 1.27.1 (plan:33, :54, :120).**
   - En una solicitud que la 1.27.1 ya truncó, `resuelta_en` quedó en 00:00:00 y `created_at` en 09:40:10 del mismo día.
   - El comando llama a `alDiaConPiso(00:00:00, 09:40:10)`. Entra en la rama `$creado->gt($marca)` y devuelve la marca, 00:00:00. El objetivo coincide con el valor actual, así que la fila no se cuenta (plan:46).
   - La incoherencia `resuelta_en < recibida_en` del objetivo 1 queda en la base. El CHANGELOG («Ahora respeta el piso», plan:120) afirmaría algo falso.
   - Hoy el comando no toca las marcas que ya están a medianoche (`RepararAnonimizacionesCommand.php:238`), así que por ese lado tampoco se arregla.
   - **Corrección:** cambiar la rama 3 por `if ($creado->gt($marca)) { return $creado->isSameDay($marca) ? $creado->copy() : $marca->copy(); }`.
   - Cambiar el caso de test de plan:54 por dos casos:
     - `created_at` posterior y del mismo día → `created_at`;
     - `created_at` de un día posterior → la marca.
   - Agregar en `RepararAnonimizacionesTest` una solicitud agrupada con `created_at` 09:40:10 y `resuelta_en`/`updated_at` 00:00:00 del mismo día. Tras `--ejecutar` queda en 09:40:10, y una segunda corrida cuenta 0.
   - Si se decide no reparar ese caso, quitar del CHANGELOG la frase sobre el piso y documentar el residuo.

2. **El test del comando de la Tarea 3 nunca pasa por rojo (plan:97-103).**
   - Se escribe en el paso 6, después de que el paso 5 ya separó `MARCAS_REPARABLES`, así que nace en verde.
   - Si el paso 5 faltara, el comando truncaría el `revocado_en` de hace 30 días, porque `marcasFinas` no filtra por frontera (`:217-241`). El test existe para detectar eso.
   - **Corrección:** mover el test del paso 6 a antes del paso 5 (justo después del paso 2) y correrlo con `verificar.sh 3 --rojo`.

3. **El techo `<= now()` del comando no tiene test (plan:100).**
   - Con `MARCAS_REPARABLES = ['updated_at','resuelta_en']`, ningún test siembra una marca futura. Si se borra el `continue`, todo sigue verde.
   - **Corrección:** agregar un test con una solicitud agrupada con `resuelta_en` en `now()->addDays(2)` a una hora no redonda, que debe quedar idéntica tras `--ejecutar`. Hacerlo en rojo antes de agregar el `continue`. Si no se quiere ese test, quitar el requisito.

4. **Los tests nuevos de la Tarea 1 no tienen montaje definido (plan:49-64).**
   - Un `describe('piso en created_at (1.27.2)')` nuevo no hereda los `beforeEach` de `retención` (`VentanaDeAnonimizacionTest.php:129-168`) ni de `supresión` (`:203-229`). Le faltarían la `config`, el bind de `PropagaSupresion`, la `Finalidad` con `plazo_retencion_meses`, el bind de `ResuelveTitularesVencidos` y la persona/solicitud.
   - Además, esos `beforeEach` crean personas de hace 3 días, lo que choca con «crear la persona a las 09:15».
   - **Corrección:** en el `describe` nuevo, escribir un `beforeEach` propio. Debe copiar la `config` y los binds de `:130-141` y `:158-168` sin crear personas, y cada test crea las suyas con `travelTo`.
   - O bien: dejar los tests de `alDiaConPiso` sueltos y meter «supresión del mismo día» y «retención del mismo día» como `it()` dentro de los `describe` existentes. En ese caso hay que filtrar la aserción por la persona/solicitud propia, porque las de 3 días antes también se procesan.

5. **El test de zona de la Tarea 2 no es determinista (plan:77-78).**
   - `$instante = now()->startOfSecond()` y el registro posterior pueden caer en segundos distintos. No rompe el test, pero queda frágil.
   - **Corrección:** `$this->travelTo($instante = now()->startOfSecond()->addMilliseconds(300));` antes de registrar. Luego `desvincular(..., desde: $instante->copy()->setTimezone('Asia/Tokyo'))`.
   - Agregar la aserción `expect(EntradaBitacora::whereNotNull('titular_ref')->count())->toBe(2)`, igual que en `:66`.

6. **El test de `revocado_en` es ambiguo (plan:88-92).**
   - «Con el API del paquete o un insert directo» deja al constructor adivinar las columnas obligatorias de `privacidad_consentimientos`.
   - «Con el patrón de `cruzarElSegundoTrasLaEvidencia`» no dice si también se adelanta el reloj.
   - No dice en qué `describe` va.
   - **Corrección:**
     - ubicarlo dentro de `describe('supresión')`;
     - sembrar con el modelo `Consentimiento` (`Muni\Shared\Privacidad\Modelos\Consentimiento`), usando los mismos campos que algún test existente de consentimientos, citado por archivo:línea;
     - el listener solo hace el `update`, sin `Carbon::setTestNow`;
     - la aserción busca la fila por `id` y espera `titular_ref` no nulo y `revocado_en` a las `00:00:00` de hoy.

7. **El docblock de `truncarMarcasFinas` quedaría falso (`Bitacora.php:472`, «Se resuelve por valores distintos»).** El plan solo pide conservar el porqué de `DATE()` (plan:40). **Corrección:** reescribir el docblock: «fila por fila, por `id`, con piso en `created_at` y techo en `now()`», y mantener la razón de `DATE()`.

8. **El CHANGELOG choca con la sección abierta (`CHANGELOG.md:10-12`).**
   - `## [Sin publicar]` todavía dice «Se publicará como **1.27.1**» y ya tiene `### Seguridad` y `### Después de actualizar`.
   - «Poner 1.27.2» y «agregar» viñetas en negrita (plan:116-120) borra la 1.27.1 o duplica subsecciones con otro formato.
   - **Corrección:** confirmar si el tag `v1.27.1` existe.
     - Si existe: renombrar la sección actual a `## [1.27.1] - <fecha>` y abrir una `## [Sin publicar]` nueva para la 1.27.2, con subsecciones `###` (Corregido, Seguridad, Qué se rompe al subir, Después de actualizar).
     - Si no existe: decir explícitamente que la 1.27.1 se publica junto con la 1.27.2, o cerrarla antes.

9. **El rojo de la Tarea 1 no queda registrado (plan:71).** Dice «rojo antes» pero no lo exige con `verificar.sh 1 --rojo`, a diferencia de las Tareas 2 y 3. **Corrección:** escribir `bash $S/verificar.sh shared-1272-piso 1 --rojo 'vendor/bin/pest …'` antes de implementar.

10. **Falta la nota de privacidad que pide la zona sensible.**
    - Con el piso, `personas.updated_at` puede quedar igual a `personas.created_at`, y `resuelta_en` igual al `created_at` de la solicitud.
    - No abre una correlación nueva, porque ambos valores ya están en la misma fila. Pero el plan debe dejarlo dicho en el docblock de `alDiaConPiso`, para que un revisor no lo lea como fuga.
    - **Corrección:** una línea en el docblock: «el piso solo copia un `created_at` que ya está en la misma fila; no agrega ningún instante nuevo».

CRITICA: OBJECIONES
