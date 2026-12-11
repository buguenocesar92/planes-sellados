Ya revisé el plan, `chk.sh`, los dos borradores, los tests de `tests/Feature/Legal/` y `pest.sh`. Abajo van las objeciones.

**Lo que está bien:**
- `chk.sh` hoy falla, así que la fase roja es real.
- `pest.sh` recibe los argumentos en el orden en que el plan los pasa (`pest.sh:3,9-10`).
- La línea 1 nueva sigue conteniendo «Borrador», que es lo que exige `TextosLegalesTest.php:244`.
- La vigencia de la 21.719 (`politica-privacidad.md:12`) queda vigilada por `chk.sh:10`.

**Objeciones**

1. **El texto nuevo no está escrito en el plan.** Se pide «volver al texto de 31 días de develop» y solo se citan fragmentos («el **día 31** contado desde la cancelación (los primeros 30 días son de suspensión)»). Quien construye tendría que armar 4.3, 4.4 y la fila de `politica-privacidad.md:32` con `git show` y su propio criterio. Además, 4.3 trae hoy una frase que develop no tiene («Si el Cliente vuelve entre el día 30 y el 60…», `terminos-servicio.md:31`), y el plan no dice qué hacer con ella.
   - **Corrección:** poner en el plan el texto final, literal y completo, de `terminos-servicio.md:31`, `:33` y `politica-privacidad.md:32`, y decir que cada línea se reemplaza entera. También decir qué pasa con la reactivación dentro de los 30 días: por ejemplo, «hasta el día 30 el Cliente puede exportar o reactivar».

2. **No queda claro cuánto de la nota se reemplaza.** Las notas de `terminos-servicio.md:32` y `politica-privacidad.md:37` traen además:
   - el plazo en mora («en mora, el día 0 es el vencimiento…»);
   - la referencia a la DECISIÓN C1;
   - «los workflows de n8n».
   
   El plan da una frase entre comillas, pero no dice si reemplaza la línea entera ni si se conserva el prefijo `> ⚠ `.
   - **Corrección:** indicar «reemplazar la línea completa N por exactamente: `> ⚠ Nota interna: día 31, … si cambia.`». Y dejar decidido si el régimen de mora se borra o se conserva, porque la cláusula 3.4 habla de una gracia de `[3 A 5]` días y el texto actual de mora contradice el calendario de 31 días.

3. **`chk.sh` aprueba con cambios que no cumplen los criterios.**
   - `terminos-servicio.md:35` (4.6) ya dice «día 31», así que `chk.sh:7` pasa aunque 4.3 se borre o quede sin plazo.
   - No comprueba el texto de la nota.
   - No comprueba que «aprobación del responsable» esté en la línea 1.
   - No comprueba que 4.6 y las demás menciones al abogado sigan intactas (`terminos-servicio.md:57,68,76`; `politica-privacidad.md:50,63`). Borrarlas también pasa.
   
   **Corrección:** si se aplica la objeción 1, comparar cada línea tocada contra su texto exacto (`sed -n '31p' … | grep -Fxq '<texto>'`). Para el resto: `head -1` igual a la línea esperada, `grep -c abogado` igual al número esperado por archivo, y 4.6 igual byte a byte.

4. **Ningún test versionado protege el cambio.** `chk.sh` vive en `.superpowers/` (ni siquiera el plan se versiona, según el propio plan) y CI no lo corre. `<PEST>` solo ejecuta `TextosLegalesTest.php`, que pasa con o sin el cambio: lo único que mira de estos archivos es que contengan «Borrador» (`:244`). Ese test no detecta una regresión a 60/120.
   - **Corrección:** agregar a la Tarea 1 un test Pest nuevo, por ejemplo `tests/Feature/Legal/BorradoresLegalesPlazosTest.php`, que lea ambos borradores y compruebe:
     - que no aparezcan «día 60», «día 120» ni «30/60/120»;
     - que 4.3 y la fila de conservación digan «día 31»;
     - que la línea 1 sea la del responsable;
     - que no aparezca «revisión del/de abogado».
   - Ese test debe estar en rojo antes del cambio (registrarlo con `--rojo`) y sumarse a la lista de archivos del commit. Así se deja de citar como test de aceptación uno que no lo es.

5. **No se corre el test que sí lee estos archivos.** `SinVigenciaDeLaLey21719Test.php` recorre `resources/legal/borradores/` (`:66,79`). Además, el test `:263-272` hoy no se salta: los borradores ya no contienen «Agencia» ni «1-12-2026», y `pest.sh:27` usa `--fail-on-skipped`. Copiar líneas de develop podría reintroducir «Agencia», «rige» o una fecha junto a «21.719», y nada local lo detectaría.
   - **Corrección:** agregar en la Verificación la línea `bash $S/verificar.sh docs-legal-31-dias 1 '~/bin/carga-segura portal-docs-legal-31-dias-pest2 -- ~/.local/state/portal-pest/pest.sh /home/cesar/ai-worktrees/hefesto-portal-docs-legal-calendario sistema_def_docs31_test tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php'` → 0.

6. **«Ninguna mención a los días 60 o 120» se puede leer de más de una forma.** `chk.sh:4` solo busca «día 60» y «día 120», así que «el 60» o «hasta 120 días» pasarían.
   - **Corrección:** ampliar el patrón a `\b(60|120)\b` en las líneas 28-37 de términos y 28-37 de política, o resolverlo con el texto literal de la objeción 1.

7. **Riesgo legal (no bloquea el plan, pero hay que decírselo a César).** El borrador pasa a decir que basta la aprobación del responsable, pero la aplicación sigue cerrando el registro con `approved_by_lawyer_at` (`TextosLegalesTest.php:21-26`), y la pantalla 503 dice «revisión legal». Además siguen abiertos puntos que requieren abogado:
   - `terminos-servicio.md:77`: si la Ley 19.496 aplica a pymes (retracto, renovación automática, cláusulas abusivas);
   - `:68`: la cláusula de limitación de responsabilidad;
   - `politica-privacidad.md:50`: el mecanismo de transferencias internacionales.
   
   **Corrección:** anotar en «Fuera de alcance» que el candado de datos y su nombre no cambian, y que publicar sin abogado deja abiertos esos tres puntos. Así César lo decide sabiendo lo que implica.

8. **`<PEST>` deja un `.env` vacío en el worktree** (`pest.sh:14`). Si `.env` no está en `.gitignore` de este worktree, la «Verificación final» con `git status --porcelain` limpio fallaría por un efecto del propio comando.
   - **Corrección:** confirmar que `.env` está ignorado o mencionarlo en la Verificación final.

CRITICA: OBJECIONES
