Contrasté el plan con `bin/carga-segura`, `bin/instalar.sh`, `bin/tests/test-carga-segura-uso.sh`, `.gitignore` y `verificar.sh`. Lo que el plan dice del código está bien: los números de línea (`:47`, `:49-71`, `:96-108`, `:113-116`, `:119`, `:177-178`, `:182-191`), los `awk` de p15 sobre las líneas `solo_endurecer`, la ruta del instalador y que `.superpowers/` está ignorado, así que el `git status` vacío es alcanzable. Las objeciones están en las reglas sugeridas, en tres pruebas que dejarían pasar código malo y en un riesgo de shellcheck.

1. **Las reglas sugeridas invierten el objetivo** (plan:104, repetido en p1). Con «menor = más prioridad» y 5 por defecto, la regla `3 ^(composer-dispositivos|composer-control-acceso|ensayo-restauracion|restauracion)` pone a muni y a los ensayos **por delante** de todo trabajo que no esté en la lista, incluidos los de Hefesto que no calcen con `^(portal|calify|islas|hefesto)`. Esos trabajos cederían ante el `composer-*` de muni. Eso va contra la regla «Hefesto antes que muni».
   - **Corrección:** en Fuera de alcance y en el encabezado de `carga-segura`, sugerir `1 ^(portal|calify|islas|hefesto)` y `7 ^(composer-dispositivos|composer-control-acceso|ensayo-restauracion|restauracion)`.
   - Agregar al Diseño: «los trabajos de muni y los ensayos van con un nivel mayor que 5, nunca menor».
   - p1 puede seguir usando `3` como dato de prueba.

2. **p6 no detecta la inyección aritmética** (plan:56). El contenido `x[$(touch "$T/pwn")] 1 0` lleva `$T` literal. El test nunca exporta `T` (plan:42). Dentro de `timeout 5 bash -c '…'`, una biblioteca vulnerable que haga `(( nivel < mi ))` ejecutaría `touch "/pwn"`: falla por permisos y no crea `$T/pwn`. Si además esa biblioteca descarta stderr con `2>/dev/null`, `$T/err3` queda vacío y p6 pasa en verde con código inyectable.
   - **Corrección:** al crear el temporal, `export T`.
   - Agregar dos entradas más en `$T/esp3`, para cubrir el segundo y el tercer campo:
     - `cz-iny2-$$` con `1 x[$(touch "$T/pwn")] 0`
     - `cz-iny3-$$` con `1 $now x[$(touch "$T/pwn")]`
   - Escribir las tres entradas con comillas simples, para que el test no expanda el `$(...)`.
   - Exigir que `"$T/pwn"` no exista.

3. **`CARGA_PRIORIDAD` no tiene prueba de inyección** (p3, plan:53; p16, plan:65). Ese valor es justo el que controla quien llama, que es el modelo de amenaza del script (`bin/carga-segura:10-13`). El caso `3 abc` pasa aunque el código haga `(( v < 3 ))` sin validar: `abc` vale 0, y 0 < 3 se ignora, así que devuelve 3 igual.
   - **Corrección en p3:** `cs_nivel_efectivo 3 'x[$(touch "$T/pwn2")]'` imprime `3`, con stderr vacío y sin que exista `"$T/pwn2"`.
   - **Corrección en p16:** `cs_aviso_prioridad 3 'x[$(touch "$T/pwn2")]'` no imprime nada y tampoco crea el archivo.
   - Agregar a la Tarea 2: «validar `^[0-9]+$` antes de cualquier `(( ))`, también en `cs_nivel_efectivo` y `cs_aviso_prioridad`».

4. **Nada prueba que el script siga funcionando sin la biblioteca** (Diseño, plan:34; p8, plan:58). p8 solo busca texto con `grep`. La afirmación «una biblioteca ausente o cargada a medias nunca impide correr un trabajo» queda sin verificar. Un error en el bloque de reemplazo (por ejemplo, una función que `set -u` corta, o un `declare -F` mal armado) pasaría todas las pruebas.
   - **Corrección:** agregar un caso p17. Copiar `$R/bin/carga-segura` a `$T/sola/carga-segura` sin la biblioteca y repetir el patrón de p14 con el nombre `cztest-sola-$$`. Se espera:
     - que aparezca exactamente una entrada `"$E"/cz-cztest-sola-$$-*` con contenido `^5 [0-9]+ 1$` (sin biblioteca el nivel es 5 y el reemplazo ignora `CARGA_PRIORIDAD`);
     - que termine en menos de 15 s;
     - que no quede la entrada;
     - que `grep -F "cztest-sola-$$ AVISO sin biblioteca de prioridad" ~/.local/state/carga-segura.log` encuentre la línea.
   - Agregar p17 al `for id` de la verificación de la Tarea 2 (plan:89) y a la limpieza del `trap EXIT`.

5. **Riesgo de que shellcheck bloquee al constructor** (plan:77 y plan:91). Las funciones de reemplazo `cs_cede() { return 1; }` y `cs_nivel() { echo 5; }` del bloque sin biblioteca nunca se llaman directamente desde `carga-segura`: `cs_cede` solo la llama `cs_debe_ceder`. Las versiones recientes de shellcheck pueden marcarlas con SC2329 («function never invoked») o SC2317 («unreachable»). Con cualquier hallazgo `shellcheck -x` sale distinto de 0, y el plan prohíbe toda directiva `disable` salvo SC2016 en el test. El constructor quedaría sin salida o tentado a reescribir el bloque, que p8 exige literal. Que se dispare depende de la versión instalada y de cómo `-x` une los archivos; no lo pude correr porque esta revisión es de solo lectura.
   - **Corrección:** que el arquitecto corra shellcheck sobre un borrador del bloque antes de sellar. Si aparece SC2329/SC2317, autorizar explícitamente `# shellcheck disable=SC2317,SC2329  # reemplazos que solo se usan sin biblioteca` en la línea anterior al `if ! source …`, y agregar esa excepción a la lista de plan:77.

6. **Detalle a dejar explícito en el Diseño** (plan:29-31). No dice en qué orden se hacen las comprobaciones de `cs_cede`.
   - **Corrección:** fijar el orden: (a) archivo regular, no symlink; (b) contenido que calce con `^[1-9] [0-9]{1,12} [01]$`, y si no calza, se ignora sin borrar; (c) PID y mtime: si la entrada está muerta o vencida, se borra; (d) comparación de nivel y del campo endurecido.
   - Una implementación que borre antes de validar el contenido podría borrar la entrada de un proceso vivo justo mientras la reescribe con `>`, que la deja vacía por un instante.

CRITICA: OBJECIONES
