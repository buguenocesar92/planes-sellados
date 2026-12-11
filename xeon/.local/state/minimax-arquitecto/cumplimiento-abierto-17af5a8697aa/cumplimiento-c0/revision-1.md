Revisión terminada: tres defectos que corregir; el resto cumple el contrato y los tests cubren los casos del plan.

**Verificación (`verificacion.txt`, contrastada con el diff y los tests).** Están todas las ejecuciones del plan, con su rojo previo por tarea, y la última de cada comando sale 0. La suite final da 147 tests, PHPStan `[OK] No errors`, pint y `composer audit` limpios, y bats 40/40. Las corridas de MariaDB y Postgres fallaron primero con `Connection refused` (motores sin levantar) y se repitieron en verde, 4/4 en cada motor. No hay tests omitidos ni `not ok`.

## Cambios

1. **`privado/sala-limpia/caja.sh:39` — la lista de rutas vedadas se salta con un segmento `.` (seguridad).**
   - **Qué está mal:** `motivo_de_rechazo` solo rechaza `..`. `ro ~/./.ssh`, `ro ~/./Dev` y `ro ~/.config/.` pasan la comparación de texto y `bwrap` monta la zona vedada; `ro ~/.` monta el directorio personal entero. Lo deduje leyendo el código, no lo ejecuté.
   - **Por qué importa:** `montajes.conf` vive dentro del repo, que la caja monta con escritura, así que un constructor puede dejar esa línea para la corrida siguiente.
   - **Corrección:** después de la línea 39 agregar `[[ "/$ruta/" != *"/./"* ]] || { echo "la ruta lleva un segmento ."; return; }`.
   - **Test:** en `privado/pruebas/caja.bats:131-132` sumar a la lista de rechazados `'ro ~/.'`, `'ro ~/./.ssh'`, `'ro ~/./Dev'` y `'ro ~/.config/.'` (sale 2 y nombra la línea 2).

2. **`bin/comprobar-dco:30` — un rango inválido pasa como «sin faltas».**
   - **Qué está mal:** `git rev-list` corre en una sustitución de proceso, así que `set -e` y `pipefail` no ven su fallo. Con una referencia inexistente (por ejemplo `origin/<base>` sin traer) el bucle no itera y el script sale 0: el DCO queda aprobado sin revisar ningún commit.
   - **Corrección:** antes del bucle, `commits="$(git rev-list --no-merges "$rango")" || { echo "rango inválido" >&2; exit 2; }` y alimentar el `while` con `<<< "$commits"`. El rango vacío válido sigue saliendo 0.
   - **Test:** en `tests/Higiene/ComprobarDcoTest.php`, un caso con el rango `no-existe..main` que salga 2.

3. **`herramientas/Guardia/ReglaUrlNoReservada.php:29-38` — trata un `false` de `preg_*` como «no casa» y deja pasar hosts con guion bajo.**
   - **Qué está mal:** el contrato dice que ninguna regla trata un `false` de `preg_*` como «no casa». En la línea 32, `preg_match(...) !== 1` convierte un `false` en `continue`, y en la 29 el `(string) preg_replace(...)` convierte un `null` en host vacío; en ambos casos la URL se descarta en silencio.
   - **Excepción no prevista:** el mismo patrón descarta cualquier host con `_`, de modo que `http://srv_interno:8080/x` no se marca. El plan no prevé esa excepción.
   - **Corrección:** lanzar `RuntimeException` si `preg_replace` devuelve `null` o si cualquiera de los dos `preg_match` devuelve `false` (la base ya lo convierte en `línea no examinable`), y admitir `_` en el patrón del host: `/^[a-z0-9_]([a-z0-9._-]*[a-z0-9_])?$/`.
   - **Test:** en `tests/Herramientas/Guardia/ReglasTest.php`, `ver http://srv_interno:8080/x` → detalle exacto `srv_interno`.

## Para el arquitecto (no son ítems del constructor)

- **La caja se puede reconfigurar desde adentro.** `caja.sh`, `montajes.conf`, `entorno.conf` y `.git/` (hooks y `config`) quedan escribibles dentro de la caja porque el repo se monta con escritura. La validación del ítem 1 no es una barrera real mientras eso siga así; conviene que C1 monte `privado/sala-limpia` y `.git/hooks` de solo lectura, o lea la configuración desde fuera del repo.
- **Los escáneres estáticos no cubrieron el carril.** `red-team-fuzzer` analizó solo el diff contra el penúltimo commit (13 archivos) y `universal-pattern-detector` 0 archivos. Su salida 0 no dice nada del resto.
- **Desviación aceptada.** `ReglaIpNoReservada` marca una IP seguida de punto al final de una frase (`10.0.0.5.`), cuando el contrato decía «sin punto pegado». Marca de más, nunca de menos, y trae su test.
- **Sin cambios fuera de alcance.** No hay secretos en el código, remoto ni push; los commits van uno por tarea, en español y sin atribución a IA.

VEREDICTO: CAMBIOS
