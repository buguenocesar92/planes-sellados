# Crítica del plan `hefesto-determinismo-100` (r2)

El plan no se puede ejecutar tal como está. Las 23 correcciones de r1 se pegaron como texto al final, sin integrarlas a las tareas. Un implementador que sigue el plan al pie de la letra se encuentra con contradicciones sin resolver, con decisiones que quedaron abiertas («X o Y») y con dos tareas que no tienen encabezado propio.

## Estructura del plan

1. **Las tareas 0 y 6 no existen como tareas (líneas 279 y 301).** Solo aparecen dentro de las correcciones. No hay un encabezado `## Tarea 0` ni `## Tarea 6`, que es lo que lee el flujo para repartir y verificar las tareas. Por eso `det-invariantes.bats` y la documentación de `SKILL.md` quedan fuera de la construcción.
   **Corrección:** crear `## Tarea 0: tests/det-invariantes.bats` y `## Tarea 6: SKILL.md`, cada una con sus tests y su comando de verificación, al mismo nivel que las demás.

2. **El bloque «Correcciones r2» deja el plan lleno de contradicciones y además trae una línea `CRITICA: OBJECIONES` (línea 309).** Hay contradicciones directas con el texto original:
   - Código del freno: 75 (línea 103) contra 76 (línea 259).
   - Ubicación de las rutas: `$ARQ_GLOBAL/locks` contra `$ARQ_GLOBAL/det/locks`.
   - Zona sensible: «no» (línea 16) contra «sí» (línea 242).
   - `semaforo-lib.sh`: «no cambia» (línea 87) contra «se agrega a la lista de archivos que cambian».
   - Dónde va `daily-summary` (líneas 137 y 285).
   - Contrato de `ronda.sh`: el texto original no lo cuadra con las correcciones.

   Que «mandan estas» no basta: obliga a quien implementa a fusionar a mano 23 parches. Además, cualquier herramienta que busque el veredicto de la crítica con un grep puede leer esa línea `CRITICA: OBJECIONES` como estado del plan.
   **Corrección:** reescribir las secciones de cada tarea con las correcciones ya aplicadas y borrar el bloque pegado, incluida la línea `CRITICA: OBJECIONES`.

3. **El encabezado de zona sensible sigue diciendo «no» (línea 16), aunque la corrección 10 la declara sensible.** `semaforo-lib.sh` filtra modelos para `proveedores.sh` y `criticos.sh` (`scripts/contexto/semaforo-lib.sh:4-5`), así que el cambio toca la cadena de revisores.
   **Corrección:** cambiar la línea 16 a `**Zona sensible: sí (Tarea 2, semaforo-lib.sh)**`, con `confirmar` de otra casa que no sea Codex.

4. **Hay líneas rotas por un redactado (líneas 68 y 222).** Dicen literalmente «la asignación de REDIS_URLunix://…`» y «la asignación de REDIS_URLredis://127.0.0.1:<puerto>`». Quien implementa no puede deducir de ahí qué exportar.
   **Corrección:** escribir «exporta `REDIS_URL` con el valor `redis://127.0.0.1:<puerto>`» y borrar la variante `unix://`.

## Decisiones que quedaron abiertas

5. **Corrección 18, `run-all.sh`: dice «quitar la doble corrida, o hacer que `aislar.bash` respete `ARQ_SEMAFORO_SUITE`…».** Es una elección que no le corresponde a quien implementa. Hoy `aislar.bash:38` fija `ARQ_SEMAFORO=0` en cada `setup`.
   **Corrección:** fijar «una sola corrida; `aislar.bash` no cambia en ese punto». La salida es 0 si no hay ningún `not ok` en `bats --tap tests/*.bats`. Los `# skip` se listan y no hacen fallar la salida. Agregar el test que inyecta un `.bats` que falla.

6. **Corrección 17: dice «el plan debe nombrar ese archivo exacto», y no lo nombra.** El archivo existe: `$STATE/base.txt` lo escribe `scripts/claude-arquitecto.sh:722`, y `STATE` sale de `scripts/comun.sh:142`.
   **Corrección:** `paquete` lee `${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/<id>/<slug>/base.txt`, con `<id>` calculado igual que en `verificar.sh:118`. Si no existe o no calza con `^[0-9a-f]{40}$`, sale con 64. ro5 crea ese archivo, y se agrega un test ro5b: sin `base.txt`, sale con 64.

7. **Corrección 16: dice «Se agrega a Fuera de alcance o a la consigna del constructor».** `minimax-construye.sh` no está en la lista de archivos que se pueden modificar, así que la segunda opción viola I1.
   **Corrección:** elegir «Fuera de alcance: modificar la consigna del constructor». Dejar escrito que el freno es una señal y no una barrera: un constructor con `bypassPermissions` puede ejecutar `reset`, y solo queda registro en `resets.log`.

8. **Corrección 21: dice «antes de fijar el comando de gitleaks, comprobar la versión».** Eso pide criterio a quien implementa.
   **Corrección:** fijar el comando en tiempo de ejecución, sin elección manual:
   - Si `gitleaks dir --help` sale con 0: `gitleaks dir --redact --no-banner --report-format json --report-path "$tmp" <repo>`.
   - Si no: `gitleaks detect --no-git --redact --report-format json --report-path "$tmp" --source <repo>`.
   - De `$tmp` se extraen solo `File`, `StartLine` y `RuleID` con `python3 -I`, y `$tmp` se borra con `trap`.

## Contratos sin definir

9. **`cuota.sh color <ruta>` se usa en la corrección 10, pero la Tarea 2 solo define `sync` y `estado`.** Tampoco se dice si `color` corre `sync`, que recorre todos los transcripts en cada llamada de la cadena, o si lee el contador guardado.
   **Corrección:** `color <ruta>` hace `perfil`, lee el contador guardado con `estado.sh get` (sin `sync`) e imprime `verde`, `amarillo` o `rojo`. Si el dominio es `desconocido` o no hay ningún límite (ni por dominio ni global), no imprime nada y sale con 0. cu4 llama primero a `sync` o fija el contador con `estado.sh set`.

10. **No se valida `<ttl_s>`, ni se dice qué TTL usa `ronda.sh` para su lock.** **Corrección:** `ttl_s` cumple `^[1-9][0-9]{0,4}$`; si no, sale con 64 (agregar ese caso a es8). `ronda.sh` usa un TTL de 30 s.

11. **El paso de Redis a disco a mitad de camino (línea 65) deja dos dominios de lock.** Un lock tomado en Redis no se ve desde disco, y al revés, así que dos procesos pueden tomar el mismo recurso. Con los contadores pasa algo parecido: `get` en Redis no ve lo que `incr` escribió en disco.
   **Corrección:**
   - En modo Redis, `lock` revisa también el `.meta` vigente en disco antes del `SET NX`, y sale con 1 si hay uno.
   - Al caer a disco, `lock` lo anota en stderr.
   - Se agrega el test es11: lock en disco y después, con Redis arriba, `lock` del mismo recurso sale con 1. Este test se salta si no hay `redis-server` (ver el punto 12).

12. **La ruta Redis no se va a probar nunca.** En el host no aparece `redis-server`; solo `redis-cli` (`/usr/bin/redis-cli`). Por la corrección 7, todos los tests con Redis real se saltan y `run-all` sale con 0. Quedan sin probar el `EVAL` con `KEYS`/`ARGV`, `REDISCLI_AUTH` y que la contraseña no aparezca en `ps`.
   **Corrección:** agregar es12, con un `redis-cli` falso en el `PATH` que guarda su argv y su entorno. El test exige cuatro cosas:
   - El argv no contiene la contraseña.
   - `REDISCLI_AUTH` llega definida.
   - La URL que se pasa no trae `user:pass@`.
   - `EVAL` recibe el dueño como `ARGV[1]` y la clave como `KEYS[1]`, sin interpolarlos en el script Lua.

   Además, definir cómo se separa la contraseña: `^(rediss?)://([^:@/]*):([^@/]*)@(.+)$`. La URL con contraseña nunca se manda a stdout, stderr ni a un archivo. En el informe de cierre, decir explícitamente que la ruta con Redis real quedó sin probar si `redis-server` no estaba instalado.

13. **`cuota_por_cwd.py` asume datos que `semaforo.py` no entrega.** `semaforo.py` no lee `cwd` en ningún lado, y `_cuenta_entrada(entrada, hoy, vistos, desconocidos)` (`semaforo.py:190`) recibe `hoy` y `desconocidos`, que la corrección 9 no menciona.
   **Corrección:** el script toma `cwd` directamente de cada entrada JSON. Si falta, la entrada va al dominio `desconocido`. Llama a `_cuenta_entrada(entrada, _hoy(), vistos, desconocidos)` con un solo `vistos` (un `set`) compartido, y suma las unidades por `cwd` como `float`. `cuota.sh` las redondea con `round()` antes de llamar a `set`.

14. **I1 es ambigua y en parte no se puede verificar.**
    - La corrección 10 dice «agregar `semaforo-lib.sh` a I1» sin decir a cuál de las dos listas. Debe ir a la de archivos modificables.
    - La corrección 19 pide verificarla con `git diff 7f7b9b1 -- <lista>`, pero `~/Dev/scripts/sesion`, `~/.gitconfig*`, `~/.bashrc`, `~/.zshrc` y `.git/hooks/*` no son rutas del repo.

    **Corrección:**
    - Escribir la lista exacta dentro del repo: `CLAUDE.md`, `.claude/settings.json`, `skills/minimax-con-arquitecto-claude/scripts/verificar.sh`, `…/scripts/contexto/simbolos.sh`, y las rutas reales de `carga-segura`, `strix-guard`, `pre-push`, `ci-github.sh` y `fusionar.sh` dentro del repo.
    - El resto se comprueba con I2: ningún script nuevo escribe fuera de `$ARQ_GLOBAL`, `$BATS_TEST_TMPDIR` o `.superpowers/`.

15. **mt5: `systemd-analyze --user verify` puede fallar sin un gestor de usuario (sin `XDG_RUNTIME_DIR` ni D-Bus) aunque las unidades estén bien.** **Corrección:** correr `systemd-analyze verify` sin `--user` sobre las copias. Si la salida contiene `Failed to connect` o `XDG_RUNTIME_DIR`, `skip` con el motivo. Cualquier otro error hace fallar el test.

16. **El integrado de dominio afecta solo a `semaforo_color`.** `semaforo.sh estado` usa `_semaforo_color_de` (`semaforo-lib.sh:59-85`), así que el estado que ve el usuario y el filtro de la cadena pueden mostrar colores distintos. **Corrección:** declararlo en `## Fuera de alcance` y documentarlo en `SKILL.md` (Tarea 6).

17. **`worktrees-prune` y `simbolos-drift` confían en `repos-mant.txt` sin validarlo.** Un timer que corre cada hora termina escribiendo en repos de Graneros y de Hefesto. **Corrección:** cada línea pasa por `realpath -m`. Se acepta solo si está bajo `$HOME/Dev/` o `$HOME/.config-claude` y `git -C … rev-parse` sale con 0; si no, se ignora y se anota. Se agrega un test mt7 con una entrada `/etc` y otra inexistente: no se procesan y no se cae el script.

18. **Faltan tests que demuestren que los recortes y los resets hacen algo.**
    - ro3 exige 38 líneas o menos, pero una salida vacía también cumple.
    - El log de resets de la corrección 16 no tiene test.

    **Corrección:**
    - ro3 exige además el marcador `[… N líneas omitidas` (`recortar.sh:50`) y la última línea del comando.
    - ro4 exige que `resets.log` gane exactamente una línea con el slug y la tarea, y que `paquete` la incluya.

CRITICA: OBJECIONES
