**Revisión de `repo-nuevo` (ronda 1): apruebo**

Comparé el plan sellado con el script `repo-nuevo`, el archivo de ayuda de los tests, `tests/repo-nuevo.bats` y `verificacion.txt`. No ejecuté nada.

**Plan contra lo implementado**
- **Contrato del script:** cumple las opciones en cualquier posición, `--`, `-h`, las entidades exactas, la regex del nombre y las variables con rango. Respeta el orden (a) a (e) sin llamar a gh, y usa los códigos de salida 0 a 5.
- **Llamadas a GitHub:** C2 a C13 salen literales y todas las capturas están protegidas. Los fallos a mitad pasan por `fallar` con el informe de lo hecho y lo que falta (`repo-nuevo:67-79`).
- **Token:** hace `unset GH_TOKEN GITHUB_TOKEN` al inicio (`repo-nuevo:27`). El token viaja solo en el entorno de cada llamada (`repo-nuevo:64`). No hay `gh auth switch`, ni `git`, ni `-X DELETE`, ni borrado de repos.
- **Allowlist del operador:** se crea con un temporal en el mismo directorio y enlace duro, queda en 600 y el temporal se borra por `trap`. El contenido es exacto: `[extend]` y `useDefault = true`, sin bloque `[allowlist]` (`repo-nuevo:245-269`).
- **Plantilla:** rechaza enlaces simbólicos, archivos ilegibles, nombres fuera de la regex y archivos de más de 512 KiB. El contenido va en base64 por `--input`, nunca en los argumentos.
- **Paso 8:** hace `ESPERA/INTERVALO+1` consultas y duerme solo entre ellas. Una respuesta que no es entero cuenta como 0.
- **Archivo de ayuda de los tests:** es idéntico al del plan. Los tests de las Tareas 1 a 4 coinciden con el plan, salvo un cambio justificado (abajo).

**Desviaciones, todas justificadas**
- **Tres tests corregidos:** comparaban `$output` después de un `run !` de bats, que lo sobrescribe. Ahora guardan la salida del script antes (`tests/repo-nuevo.bats:403,448,461`). La aserción sigue igual de fuerte, y el rojo real de la Tarea 3 está en `verificacion.txt:319-321`.
- **Cero a la izquierda:** `REPO_NUEVO_ESPERA_SEG=010` antes se leía como 8 (octal). Ahora se cuenta como 10 y hay un test que lo comprueba.
- **Fallo de `jq` o `base64`:** ahora pasa por `fallar` en vez de cortar el script sin informe.
- **Test nuevo:** con plantilla y sin `jq` en el PATH, sale con 1 sin llamar a gh. El plan lo exigía pero no lo probaba.

**Verificaciones, según `verificacion.txt`**
- Cada tarea tiene un rojo previo con la causa correcta y un verde con salida 0 (bats y `shellcheck -x`).
- La verificación final usa el comando exacto del plan y sale con 0. Corren los 50 tests, `shellcheck` está limpio y la suite completa deja exactamente los 3 rojos de la línea base. `red-team-fuzzer` da 0 hallazgos y `universal-pattern-detector` también da 0, igual que la línea base del plan.

**Seguridad:** no hay inyección de rutas, porque el nombre del repo, la rama base y el nombre de cada workflow se validan con regex antes de armar la URL. Tampoco hay SSRF (el host es fijo, gh), ni IDOR, ni secretos en el código o en los registros. El log de construcción menciona `ANTHROPIC_API_KEY` solo por su nombre, sin valor.

**Detalles menores, no bloquean**
- El script crea un directorio temporal (`mktemp -d`, `repo-nuevo:54`) antes de validar los argumentos. Por eso `--dry-run`, que dice «no se escribió nada», sí crea y borra un temporal en `/tmp`. Se puede mover la línea a justo antes de `obtener_token`.
- Se commiteó `.superpowers/minimax/repo-nuevo/construccion-1.log`, que es un artefacto del proceso y no un archivo del plan. Además tiene cambios sin commitear.

VEREDICTO: APROBADO
