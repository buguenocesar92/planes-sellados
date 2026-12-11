## Crítica del plan `traducciones-kit-r2`

Contrasté el plan con `ci.yml`, `ops/gateway-start.sh`, `tests/ensayo-restauracion.sh`, `.gitleaks.toml` y `tests/extraccion_segura.bats` de la rama `coolify` del checkout compartido, y con el worktree, que todavía está en `origin/main`.

**Lo que sí cuadra:**
- **Números de línea del CI.** `ci.yml:22-25` (shellcheck), `29-47` (los dos `run: |` con sangría de 8 espacios, así que el YAML no parsea) y `52` (gitleaks por etiqueta) coinciden con el archivo.
- **Líneas de las directivas.** `gateway-start.sh:4`, `ensayo-restauracion.sh:34` (`limpiar(){`), `:49` (`trap limpiar EXIT`) y `:143` (`RESPALDO="$(ls -1d …`) coinciden con el plan. Los comprobadores `sed -n 4p`, `sed -n 34p` y `grep -B1` miran la línea correcta después de insertar.
- **Comillas de los comandos.** Las de `verificar.sh` (`\$files`, `awk "{print \$1…}"`, `":!.superpowers"`) se expanden como se espera.
- **Tarea 1.** `tests/extraccion_segura.bats` no existe en el worktree y sí en `coolify`, así que el rojo es real. `.gitleaks.toml` existe.
- **Tests que distinguen.** El diff con `-w` deja solo la línea de la directiva SC2086. El chequeo con `l == l.lstrip()` detecta una sangría mal hecha. El conteo de `bats` respeta el código de salida.

### Objeciones

1. **No se puede comprobar en local que la directiva doble `SC2317,SC2329` deje limpio el shellcheck del CI, y el plan no dice qué hacer si el CI sale rojo.** Afecta a la Tarea 3, paso 3, y a la Tarea final, criterio «`shellcheck --version` registrado».
   - El plan da por hecho que `ubuntu-latest` trae shellcheck 0.9.x (`ci.yml:18`) y que esa versión reporta SC2317 justo en `limpiar`. Ningún criterio lo comprueba. La Tarea final solo registra la versión local, que no es la 0.9.
   - La 0.9.0 tenía falsos positivos de SC2317 en funciones definidas y no invocadas dentro del mismo archivo. Eso puede tocar a `tests/ayudante.bash`, que entra en el `find … -name "*.bash"`, y a otras funciones auxiliares que la versión local no marca. Si pasa, el CI queda rojo aunque el r2 diga «shellcheck exit 0».
   - Además, el párrafo final (líneas 202-205) solo habla de qué hacer si fallan los pasos con Docker en GitHub, no si falla «Shellcheck limpio».
   - **Corrección (elegir una):**
     - (a) Agregar a la Tarea final una verificación con el binario estático oficial `shellcheck-v0.9.0.linux.x86_64.tar.xz` de `github.com/koalaman/shellcheck/releases`. Se descarga en un directorio nuevo bajo `mktemp -d`, se compara su sha256 con un valor fijado en el plan y se corre `"$d/shellcheck-v0.9.0/shellcheck" -S style -x $(find scripts ops tests -type f \( -name "*.sh" -o -name "*.bash" \))`, que debe salir 0. Si aparece otro código, se escribe `bloqueo.md` con archivo:línea.
     - (b) Si no se quiere descargar nada: añadir en las líneas 202-205 que un rojo de «Shellcheck limpio» en GitHub cuenta como rojo de la Tarea 3 y no como hallazgo para un r3. Y quitar de la línea 179-180 la afirmación de que «la directiva doble cubre la diferencia», que el plan no comprueba.

2. **El criterio «exactamente 132 `ok`» de la Tarea final no cubre la suite «Suite bats» del CI, y el plan no dice quién la verifica en GitHub ni con qué condición.** Las líneas 202-205 dicen que «las suites en GitHub las corre el coordinador con `ci-github.sh`», pero ninguna `## Tarea` ni criterio de aceptación exige el verde de GitHub para el commit final. Con eso, `revisar` puede aprobar un CI que nunca corrió bien: con el YAML roto, GitHub nunca ejecutó este workflow en `coolify`.
   - **Corrección:** agregar un criterio explícito para el coordinador, no para el constructor: «`ci-github.sh` sobre el SHA final: los pasos *Shellcheck limpio*, *Suite bats* y *Buscar secretos* en `success`. *Composicion valida* y *Composicion de la receta de deploy* se informan aparte». Su salida se registra en `verificacion.txt` antes de `revisar`.

CRITICA: OBJECIONES
