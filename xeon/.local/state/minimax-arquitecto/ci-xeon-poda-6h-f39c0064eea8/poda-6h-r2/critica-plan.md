Revisé el plan contra `podar-contenedores.sh`, el bats, `host/usuario/LEEME.md`, `verificar.sh` y `~/Dev/scripts/sesion`. Casi todas sus referencias son exactas:
- Las líneas del script que cita (`:23`, `:36-37`, `:50-51`, `:61-65`, `:107-143`, `:165-167`, `:174-177`) coinciden.
- Los tests T4 están en el bats entre `:315` y `:488`.
- El párrafo de `LEEME.md:21-23` existe.
- `verificar.sh:181-184` funciona como dice el plan.
- El formato `rama=` del candado está en `sesion:89-95`.
- El candado vive en `--git-common-dir` (`sesion:49`).

Recorrí a mano los tests T4 y T5 contra las reglas 3a–3g y (a)–(e) y no encontré ninguno contradictorio. Las objeciones son huecos de cobertura y dos riesgos de robustez.

1. **La regla de "exactamente 9 separadores `\x1f`" no tiene ningún test que la cubra.** El test del salto de línea (plan:569-585) lo detectan el id repetido y la cuenta de líneas. El del id falso (plan:587-600) lo detecta el id que `docker ps` no listó. Una implementación sin el conteo de separadores pasa toda la suite. Ese es justo el ataque de fondo. Un `working_dir` con valor `a\x1f\x1ffalse` en un contenedor `--rm` deja `conservar=""` y `autoremove=false`, y entonces `docker stop` borra el contenedor y su tmpfs. **Corrección:** agregar a los tests T5 este test:
   ```bash
   @test "T5b: un \x1f dentro de un label corre los campos: sale 1 sin ningún docker stop" {
     ctr c1 pest-a-db mariadb:11 "$VIEJO"
     local f=$'\x1f' i1; i1="$(fid c1)"
     printf '%s\n' "$i1$f/pest-a-db${f}mariadb:11$f$VIEJO${f}a$f${f}false$f${f}true$f$f$f" > "$BATS_TEST_TMPDIR/raw.txt"
     STUB_INSPECT_RAW="$BATS_TEST_TMPDIR/raw.txt" run --separate-stderr "$SCRIPT" --ejecutar
     [ "$status" -eq 1 ] || { echo "status $status: $output $stderr"; return 1; }
     [[ "$stderr" == *"registro malformado"* ]]
     run ! grep -q 'docker stop' "$STUB_LOG"
   }
   ```
   El registro tiene 10 separadores, y su id y la cuenta de líneas son válidos. Hay que agregarlo también en «Reglas para el constructor» como test permitido.

2. **Hay cuatro guardas de la regla (b) y la (e) sin test, que un constructor podría omitir sin que nada falle:**
   - la línea vacía como registro malformado (plan:431);
   - `$R/.git` como enlace simbólico (plan:451);
   - `<gitdir>/HEAD` como enlace (plan:458);
   - `commondir` con una ruta absoluta válida, que es el camino positivo alternativo a `../..` (plan:455).

   **Corrección:** sumar casos al test T5e de enlaces (plan:752): un `lk-gl` cuyo `.git` es un enlace a un archivo `gitdir:` válido de su misma rama con candado reciente, que debe terminar en `DETENIDO … dueno-sin-sesion`, y un `lk-hl` con `HEAD` enlazado, con el mismo resultado esperado. Sumar al test T5e positivo un `lk-abs` con `commondir` igual a `$C` absoluto, que debe conservarse. Y sumar un T5b con `STUB_INSPECT_RAW` que contenga un registro válido seguido de una línea vacía, con la cuenta de ids ajustada para que sea la línea vacía la que dispare el error, y que exija salida 1.

3. **`read` sobre archivos que controla el dueño del label no tiene tope de longitud.** La regla (e) lee la primera línea de `$R/.git`, de `<gitdir>/HEAD`, de `commondir` y del candado con `read`. `[[ -f ]]` descarta FIFOs y dispositivos, pero no un archivo regular de varios GB sin saltos de línea: `read` lo carga entero en memoria en cada pasada del timer, una vez por contenedor. **Corrección:** fijar en la regla (e) que toda lectura sea `IFS= read -r -n 4096 linea` y que, si la línea llega a 4096 bytes, no se confirme nada. Además, el `while read` del candado debe cortar tras 16 líneas.

4. **`PODA_HORAS_DUENO` acepta valores enormes.** `^[1-9][0-9]*$` (plan:121) deja pasar algo como `99999999999999999999`. Entonces `corte*3600` desborda la aritmética de bash, y si el resultado queda negativo detiene todo dueño muerto de inmediato. El mismo problema existe hoy con `PODA_HORAS` (`podar-contenedores.sh:50`). **Corrección:** validar con `^[1-9][0-9]{0,4}$` (como máximo 99999 h) y agregar `99999999999999999999` al bucle del test «PODA_HORAS_DUENO inválido» (plan:355): `for v in abc '6;rm' 0 99999999999999999999; do`.

5. **La guarda estática de git (plan:777-781) se puede eludir y además puede dar falsos positivos.** Una llamada indirecta como `"$G" rev-parse` o `command -p git` no la detecta. Y un comentario al final de una línea de código, como `stat … # sin git`, la hace fallar aunque el código sea correcto, porque `grep -vE '^[[:space:]]*#'` solo quita las líneas que son enteras de comentario. **Corrección:** indicar al constructor que en el script no ponga comentarios al final de las líneas de código y que no use la palabra `git` en mensajes. En «Reglas para el constructor» hay que dejar escrito que el test estático complementa al stub de `git` en `PATH` y no lo reemplaza, y que las invocaciones de git por variable o por ruta están prohibidas aunque el test no las vea.

CRITICA: OBJECIONES
