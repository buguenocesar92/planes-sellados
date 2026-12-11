El plan apunta a la causa correcta y su prueba de aceptación sirve, pero dejaría que el constructor decida dos cosas por su cuenta. Lo contrasté con el código:

- **El diagnóstico se sostiene.** `tests/Feature/Seguridad/PlantillaDelSubdominioDelPortalTest.php:59` exige `#   Ejemplo (no es un valor decidido): API_PUBLICA_ORIGENES=https://hefesto-studio.cl`. En `.env.example:383-394` esa línea no está, y `API_PUBLICA_ORIGENES=` sigue vacía en `:394`.
- **Las otras pruebas aguantan el cambio.** Una línea de comentario no rompe la regla de `:42`, que solo mira líneas activas (`^[A-Z0-9_]+=`). Los ejemplos de `AREA_CLIENTE_ORIGENES` ya existen en `.env.example:408` y `:410`.
- **Las herramientas del comando existen.** `~/.local/state/portal-pest/pest.sh` y `~/bin/carga-segura` están en su sitio.
- **No hay riesgo de seguridad.** Ninguna línea activa cambia, no se leen secretos y el uso de Docker queda acotado.

Objeciones:

1. **Paso ambiguo en la Tarea 1 (líneas 60-61 del plan).** «Si hace falta, ajustar la frase… por ejemplo con…» deja la decisión al constructor. Además, en `.env.example:388-390` el ejemplo del apex queda pegado a «el sitio raíz es público y sus visitantes no llegarían a esta API» y a «sin decidirlo en esta plantilla». Sin un rótulo de contexto, el ejemplo parece recomendado. **Corrección:** fijar el texto exacto. Reemplazar `.env.example:390` por `# se abra, se podrá declarar el origen exacto; el de abajo es solo un ejemplo:`. Después del bloque `# Ojo: …` (`:391-393`) y antes de `API_PUBLICA_ORIGENES=`, insertar estas dos líneas, que siguen el patrón de `:409-410`:
   ```
   # Si el sitio raíz llega a consumirla (cambio del apex, decisión de César):
   #   Ejemplo (no es un valor decidido): API_PUBLICA_ORIGENES=https://hefesto-studio.cl
   ```
   Quitar la palabra «por ejemplo» del plan y declarar que no se toca ninguna otra línea.

2. **La prueba pasaría con la línea en cualquier lugar del archivo.** `toContain` no comprueba la posición: la prueba queda en verde aunque la línea se inserte al final de `.env.example` o en el bloque de `AREA_CLIENTE`. El plan exige una posición y no la verifica. **Corrección:** añadir un paso de verificación a la Tarea 1:
   ```
   bash $S/verificar.sh subdominio-plantilla-origen 1 'awk '"'"'/^#   Ejemplo \(no es un valor decidido\): API_PUBLICA_ORIGENES=https:\/\/hefesto-studio\.cl$/{e=NR} /^API_PUBLICA_ORIGENES=$/{a=NR} END{exit !(e && a==e+1)}'"'"' .env.example'
   ```
   Debe salir con 0, porque el ejemplo queda en la línea inmediatamente anterior a `API_PUBLICA_ORIGENES=`.

3. **El criterio de «ninguna línea activa cambia» no se puede comprobar tal como está escrito.** **Corrección:** antes del commit, verificar que el diff solo toca comentarios:
   ```
   bash $S/verificar.sh subdominio-plantilla-origen 1 'test -z "$(git diff -U0 -- .env.example | grep -E "^[+-][^+#-]" )"'
   ```
   Debe salir con 0: ninguna línea añadida o quitada empieza por algo que no sea `#`.

CRITICA: OBJECIONES
