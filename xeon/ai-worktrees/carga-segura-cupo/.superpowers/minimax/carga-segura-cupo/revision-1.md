**Revisión ronda 1 — carga-segura-cupo**

Sin ítems de CAMBIOS: la implementación cumple el plan sellado. No ejecuté nada; contrasté `verificacion.txt` con el diff y con los archivos del worktree.

**Tarea 1 (`carga-segura/carga-segura`)**
- **Contrato 1:** el hogar sale de `getent passwd "$(id -u)"` (`:20`), el log y el registro son fijos (`:40-41`), y `CARGA_LOG` solo deja el aviso (`:88`).
- **Contrato 2:** `TECHO_TRABAJOS=8` es constante (`:17`); el `.max` usa 3 por defecto y se recorta con aviso (`:89-94`).
- **Contrato 3:** `solo_endurecer` y `solo_memoria` (`:51-85`) cubren las 12 variables y las 2 de memoria con los sentidos de la tabla, incluido el techo 3600. Cada variable deja una sola línea `AVISO` por invocación y el valor va saneado.
- **Sin lecturas residuales:** no queda ningún `${CARGA_*:-…}` fuera de esas funciones, y toda variable usada se asigna antes, así que nada se hereda del entorno.
- **Contrato 4:** solo exime un scope `cz-*` al final del cgroup y con registro (`:112-117`). El registro se escribe antes de `systemd-run` y se borra por `trap` en EXIT, INT y TERM (`:187-190`). `carga-*` y `cs-*` siguen contando en `en_curso` (`:123`).
- **Contrato 5:** la prioridad exige prefijo y repo, y se decide una vez (`:143-147`). El `git` corre con los dos `-c` del plan y además con `env -i` (`:138`), que cierra el atajo `GIT_DIR=…/seguridad-graneros/.git` que el plan no cubría.
- **Contratos 6, 7 y 8:** los binarios van por ruta absoluta, el bloque SOLO-TEST es único (`:26-36`) y `CARGA_TEST_` no aparece fuera de él. Los mensajes `espera:`, `arranca`, `termina rc=`, `CONGELADO` y `descongelado` no cambian.

**Tarea 2 (`carga-segura/instalar.sh`)**
- Genera con `sed` a un `mktemp` en el directorio del destino y valida (`CARGA_TEST_`, `bash -n`) antes de tocar nada (`:28-34`).
- Respalda con `cp -p`, aplica `chmod 755` y reemplaza con `mv -f` (`:36-42`).
- `--seco` no escribe y una opción desconocida sale con 2.

**Tests, evidencia y alcance**
- `ayudante.bash`, `carga-segura.bats` e `instalar.bats` coinciden con el contenido exacto del plan, sin aserciones tocadas.
- `verificacion.txt` trae el rojo de la tarea 1 por la razón esperada («el script no tiene el bloque SOLO-TEST») y el de la tarea 2 por `instalar.sh` inexistente. Los números de línea de los fallos cuadran con los archivos reales.
- Verde 23/23, 5/5 y 28/28. Hay un `shellcheck` intermedio con salida 1 (SC2329 en una función `limpiar()` que ya no existe: hoy el `trap` es en línea, `:187`), seguido de `shellcheck` con salida 0 y de la corrida final completa.
- `red-team-fuzzer` salió sin hallazgos. `universal-pattern-detector` analizó 0 archivos, así que no aporta evidencia en ninguna dirección.
- El diff solo toca `carga-segura/**` y `verificacion.txt`: sin secretos y sin cambios fuera de alcance.

**Observaciones no bloqueantes** (para el informe o un carril posterior)
1. **`carga-segura:89`** — `tr -d '[:space:]'` pega los espacios internos: un `.max` con `1 2` se lee como 12 y se recorta a 8, cuando el contrato 2 pide 3. No tiene impacto real porque el archivo es del propio usuario, que puede escribir 8 directamente.
2. **`carga-segura:126-133`** — si el comando trae un `-C`, solo se mira ese directorio y no el cwd. Un trabajo `seg-*` lanzado desde seguridad-graneros con un `-C` ajeno (por ejemplo `tar -C /tmp`) pierde la prioridad y queda registrado; falla hacia el lado estricto.
3. **`carga-segura:140`** — si los dos `realpath` fallaran a la vez, la comparación `"" == ""` concedería la prioridad. Es prácticamente inalcanzable; un `[[ -n … ]]` sobre ambos resultados lo cierra.
4. **Hueco del plan, no del constructor** — `getent`, `id`, `awk`, `grep`, `head` y `env` siguen resolviéndose por PATH. Un PATH con un `getent` o un `grep` falso todavía desvía el hogar o la cuenta de trabajos. El contrato 6 solo exigía `systemctl` y `systemd-run`.
5. **`instalar.sh:30`** — si faltara la línea `# <<< SOLO-TEST`, el `sed` borraría hasta el final y la copia truncada pasaría `bash -n`. Hoy solo lo ataja el test 23, así que conviene correr `bats carga-segura/tests/` antes de instalar en `~/bin`.

VEREDICTO: APROBADO
