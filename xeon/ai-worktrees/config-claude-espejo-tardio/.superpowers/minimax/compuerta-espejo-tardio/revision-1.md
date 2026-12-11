No encontré nada que corregir. Revisé el diff contra el plan sellado y contrasté `verificacion.txt` con el diff y los tests.

**Tarea 1 (`comprobar-entrega.sh`)**
- **Criterio 1:** `EVIDENCIA` se fija antes de la regla 1 y por defecto es `$VERIFICACION` (`comprobar-entrega.sh:74`).
- **Criterio 2:** el espejo tardío se acepta solo si cumple todas las condiciones a la vez (`:76-93`):
  - el espejo no está vacío y es más corto que `verificacion.txt`;
  - su primera línea empieza con `### VERIFICAR inicio `;
  - el byte anterior a la cola es `\n`;
  - la cola coincide byte a byte (`tail -c` + `cmp`).
  
  El aviso va por `error` a stderr con el texto literal del plan.
- **Criterio 3:**
  - La regla 1 (`:97`) y la lectura de marcas que alimenta las reglas 2 a 5 (`:133`) leen `$EVIDENCIA`.
  - La regla 7 sigue leyendo `$VERIFICACION` completo (`:232`).
  - La regla 8 no cambia.
- **Criterio 4:** la regla 9 no agrega motivo si el espejo tardío es válido; cualquier otra diferencia da el motivo literal de antes. Sin espejo, se comporta igual que antes (`:257-270`).
- **Criterio 5:** la cabecera está actualizada (`:19-22`, `:42-43`).
- **Seguridad:** lo que se anteponga a mano a `verificacion.txt` queda fuera de la evidencia. El espejo vive fuera del repo y la regla 7 sigue revisando las marcas en todo el archivo. No hay inyección: las rutas van siempre entre comillas y los tamaños son numéricos, sacados de `wc -c`. No hay secretos.

**Tests:** los 6 tests están agregados tal cual dice el plan, al final de `tests/comprobar-entrega.bats`. Cubren:
- la cola válida con el conteo de líneas previas;
- una cola que empieza a mitad de una entrada (se rechaza);
- evidencia que solo está en la parte previa (no cuenta);
- un rojo final en la parte cubierta (manda);
- un espejo vacío (no es cola válida);
- la regla 7 sobre la parte previa.

Un detalle: el test de la regla 7 ya pasaba antes del fix, porque solo comprueba la salida 1. Es el texto literal del plan y protege contra una regresión, así que no lo cuento como defecto.

**Tarea 2:** la frase quedó en `SKILL.md`, en la viñeta pedida y antes de «**Límite:**».

**Verificación:** la salida de cada paso coincide con lo que espera el plan.
- **Rojo:** salió con exit 1, con los tests 1 y 3 fallando por las razones esperadas.
- **Verde:** la suite completa, con `carga-segura`, salió con exit 0 (435 de 435 `ok`).
- **Tarea 2:** exit 0.
- **Verificación final:** `shellcheck`, los dos escáneres y la comprobación de alcance terminaron con exit 0. `universal-pattern-detector` analizó 0 archivos, como el plan ya advertía, así que no cuenta como evidencia.

**Alcance:** solo cambian los 3 archivos permitidos y no hay nada sin commitear. Los commits son locales, por tarea, sin push y sin atribución a la IA.

VEREDICTO: APROBADO
