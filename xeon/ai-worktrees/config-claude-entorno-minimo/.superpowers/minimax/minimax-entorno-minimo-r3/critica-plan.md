Terminé de cotejar el plan con el código. El diagnóstico del bug es correcto y la Tarea 2 lo corrige. Lo verifiqué paso a paso:

- **em36:** el ro-bind de `$v` choca con `--symlink`, que está en `entorno-minimo.sh:252`.
- **em36b:** el ro-bind de `$v` deja oculta la máscara de `pkg/.npmrc`, y `-maxdepth 3` (`:214`) no llega a esa profundidad.
- **em36c:** funciona como guarda de la ruta literal.

Ningún test que use `indice` depende del orden de las máscaras de herramientas: em7c y em15 solo miran el repo, la skill y el common dir.

Los problemas están en el lanzador del constructor y en algunos pasos ambiguos:

1. **`aislado.sh` deja visibles `/mnt`, `/media`, `/srv` y `/var/tmp`, cosa que el propio entorno mínimo evita.** La línea 7 hace `--ro-bind / /` de forma recursiva y solo convierte en tmpfs `/tmp`, `/run` y `$HOME`. En cambio, `entorno-minimo.sh:362-365` pone tmpfs sobre `/var/tmp`, `/mnt`, `/media` y `/srv`, y `:69-71` advierte que un bind recursivo de `/` falla con «No such device» si el automontaje CIFS de `/mnt` está caído. Con la red abierta, cualquier dato que el usuario pueda leer en un recurso CIFS montado o en `/srv` quedaría expuesto. Si ese recurso es municipal, además se mezclan entidades. La lista «Qué cubre» no lo menciona.
   - **Corrección:** agregar en `aislado.sh`, antes de `--tmpfs "$HOME"`, `--tmpfs /var/tmp` y un `--tmpfs` para cada uno de `/mnt`, `/media` y `/srv` que exista. Mejor aún, reemplazar `--ro-bind / /` por la raíz montada por partes, como hace `_entorno_minimo_raiz`. Después, recalcular el sha256 y volver a sellar.

2. **`aislado.sh` no aplica Landlock y no aísla la red, así que se alcanzan los servicios de loopback y los sockets unix abstractos.** El entorno mínimo pasa por `entorno-minimo-landlock.py` con `ENTORNO_MINIMO_PUERTOS=443,80` (`entorno-minimo.sh:103-104`). Acá no hay nada equivalente. Dentro del sandbox, el constructor puede conectarse a 127.0.0.1 en cualquier puerto (MariaDB, Redis, servidores MCP, una API de Docker por TCP) y a sockets abstractos del host (shims de containerd o buses en modo `unix:abstract=`). Por eso la frase «Docker queda inalcanzable» solo es cierta para el socket de archivo.
   - **Corrección:** terminar el `exec` con `env -i … ENTORNO_MINIMO_PUERTOS=443,80 /usr/bin/python3 -I <ruta absoluta>/entorno-minimo-landlock.py "$@"`. Agregar a las comprobaciones del coordinador una sonda dentro del sandbox que exija el rechazo de `bash -c 'exec 3<>/dev/tcp/127.0.0.1/22'`. Recalcular el hash y volver a sellar.

3. **`aislado.sh:10` monta `~/.config-claude` completo y nadie comprobó que no guarde secretos ignorados por git.** El `.gitignore` de ese repo (líneas 2-15) prevé justamente que haya `.credentials.json`, `.claude.json*`, `projects/`, `history*`, `*.key` y `.env*` en su raíz. Si existe alguno, queda legible dentro del sandbox. El plan afirma que no se ven `~/.claude/projects` ni `~/.claude.json`, pero no verifica `~/.config-claude`.
   - **Corrección:** en «Antes de cada fase», agregar `[ -z "$(git -C ~/.config-claude ls-files --others --ignored --exclude-standard)" ] || detener`. La alternativa es montar en solo lectura únicamente `$(git rev-parse --git-common-dir)` en lugar de todo el repo.

4. **El plan no dice qué hacer si la guarda em36c sale roja antes del arreglo.** La línea 135 la registra y la línea 104 afirma que «pasa ya», pero si falla, el implementador no tiene instrucción.
   - **Corrección:** agregar «Si la guarda em36c no sale 0, el coordinador escribe `bloqueo.md` con la salida, no lanza la fase B y vuelve a sellar el plan con em36c corregido».

5. **La comprobación del árbol (línea 76) no da el formato exacto de las líneas nuevas.** `.superpowers/` está ignorado (`.gitignore:18`), así que `FASE_A_LISTA` y `bloqueo.md` aparecen en `git status --porcelain --ignored` como `!! .superpowers/minimax/minimax-entorno-minimo-r3/FASE_A_LISTA`, no como `??`.
   - **Corrección:** escribir literalmente las líneas esperadas: `!! .superpowers/minimax/minimax-entorno-minimo-r3/FASE_A_LISTA` (fase A) y `!! .superpowers/minimax/minimax-entorno-minimo-r3/bloqueo.md` (si aparece).

6. **La regla de revisión del diff (línea 77) detendría la fase A sin motivo.** Prohíbe la «escritura fuera de `$BATS_TEST_TMPDIR`», pero em36, igual que em1 y em1b, escribe con `arma` bajo `$HOME`, que el `setup` fija en `$BASE_EM/home` dentro de `~/.cache` (`entorno-minimo.bats:15-17`), no en `$BATS_TEST_TMPDIR`. Un coordinador que la aplique al pie de la letra detiene el slug con un diff correcto.
   - **Corrección:** cambiarla por «escritura fuera de `$BATS_TEST_TMPDIR` o del `$HOME` de prueba que fija `setup` (`$BASE_EM/home`)».

Verifiqué y están bien: `minimax-construye.sh:140` y `:382-383`, `claude-arquitecto.sh:75-76`, `minimax-cuentas.sh:75` (la sonda tiene el host fijo en `:17` y no imprime la key) y que existe `minimax-cuentas.bats`. No pude comprobar el contenido real de `~/.config-claude` (punto 3), porque Glob podría estar ocultando los archivos ignorados.

CRITICA: OBJECIONES
