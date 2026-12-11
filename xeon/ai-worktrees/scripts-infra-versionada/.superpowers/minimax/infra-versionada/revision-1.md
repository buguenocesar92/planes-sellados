Ya revisé el plan, los cuatro scripts, los units y los tests. Los resultados:

**Lo que está bien:**
- **Archivos y tests:** los 11 archivos que pide el plan están creados y los tests coinciden con el plan, sin aserciones debilitadas.
- **`verificacion.txt`:** está completo. Tiene el rojo de cada tarea, el verde de las tareas 1 a 4 (19, 26, 11 y 12 tests) y la verificación final: 49 ok, la línea base de 59 ok, los escáneres con salida 0 y el diff limitado a esos 11 archivos. La corrida final es posterior al commit `99ab2fb` (el arreglo del alias `github-graneros`).
- **`desplegar-infra`:** sigue el orden del plan del paso 1 al 12.
  - Rechaza el tag movido gracias al refspec sin `+`.
  - Valida el origen antes de crear el espejo.
  - El token llega solo por el entorno (vía `GIT_ASKPASS`) y nunca se escribe en disco.
  - `--estado` no toma el candado.
- **`reporte-deriva`:** clasifica bien por la URL cruda del origin, protege fsmonitor y hooks, y la salida no trae ramas ni rutas.
- **Fuera de alcance:** no se tocó nada fuera de `infra-versionada/`.

**CAMBIOS**

1. `infra-versionada/reporte-deriva:9` y `:234`: el recorte a 3900 corta bytes, no caracteres, y puede dejar un mensaje que Telegram rechaza.
   - **Qué está mal:** el script fija `export LC_ALL=C` (el plan no lo pedía para este script). Con eso, `${mensaje:0:3900}` mide en bytes. Los mensajes llevan caracteres de dos bytes: `·`, `última` y `más`. Cuando un mensaje pasa de 3900 bytes, el corte puede caer en medio de uno de ellos. Lo más probable es que caiga en la sección `infra:`, que va al final. El resultado es UTF-8 inválido: la API de Telegram rechaza el envío y se pierde el aviso completo de esa entidad.
   - **Por qué el test pasa igual:** el test 10 de `reporte-deriva-envio.bats` mide `${#h}` en el locale de bats, así que no lo detecta.
   - **Corrección:** hacer el recorte en un locale UTF-8, por ejemplo con `recortar() { local LC_ALL=C.UTF-8; printf '%s' "${1:0:3900}"; }` y `MENSAJES+=("$(recortar "$mensaje")")`. Otra opción es quitar `export LC_ALL=C` del script y fijar `LC_ALL=C` solo en las llamadas a `sort` y `grep`.
   - **Test a añadir:** un mensaje de más de 3900 caracteres con caracteres multibyte justo en el punto de corte. Con `--seco`, la salida debe pasar `iconv -f UTF-8 -t UTF-8 >/dev/null` sin error y su largo debe ser de 3900 caracteres o menos, medido con `LC_ALL=C.UTF-8`.

2. `infra-versionada/reporte-deriva:150` y `:156`: los worktrees quedan fuera del reporte sin aviso.
   - **Qué está mal:** el plan dice "que tenga `.git`", pero el script exige que sea un directorio (`[[ -d "$raiz/.git" ]]`, `[[ -d "$hijo/.git" ]]`). En un git worktree o en un submódulo, `.git` es un archivo. Esos checkouts no aparecen en el reporte, ni siquiera en el conteo, que es justo la deriva que el reporte debe mostrar.
   - **Corrección:** usar `-e` en ambas líneas: `[[ -e "$raiz/.git" ]]` y `[[ -e "$hijo/.git" ]]`.
   - **Test a añadir:** en `reporte-deriva-repos.bats`, `git -C "$DEV/personal/calify" worktree add -q "$DEV/personal/calify-wt" -b develop`, y comprobar que el mensaje de Hefesto dice `: 4 repos`.

VEREDICTO: CAMBIOS
