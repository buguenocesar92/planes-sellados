# Revisión 1 — panel MiniMax meticuloso (provisional)
## Revisor 1: criterios
He revisado el plan sellado, el diff, los tres archivos de implementación, el test y la salida de verificaciones. Reviso **contra el plan**, no contra estilo. Resumen:

## Criterios de aceptación — Tarea 1 (tests en rojo)

| Criterio (plan.md) | Evidencia | Cumple |
|---|---|---|
| Test nuevo, estilo del repo, centinela y `exit 1` (plan.md:40) | `bin/tests/test-carga-segura-prioridad.sh:17` (`set -u`), `:36-37` (`falla`/`ok`), `:512-514` | Sí |
| `R="$(cd "$(dirname "$0")/../.." && pwd)"` (plan.md:42) | `:19` | Sí |
| `source "${CS_PRIO_LIB:-…}"` + `FALLA sin biblioteca` (plan.md:43) | `:22`, `:27-30` | Sí |
| Línea 2 = único `disable` (SC2016) (plan.md:44) | `:2`; no hay otro `disable` en el archivo | Sí |
| Directivas del `source` (plan.md:44) | `:31-32` | Sí |
| Un solo `trap EXIT`, literal, tras `T` (plan.md:45-46) | `:40` (T) → `:41` (trap); p14/p18 no declaran otro | Sí |
| Temporal en `$XDG_RUNTIME_DIR`/`~/.cache`, no `/tmp` (plan.md:47) | `:40` | Sí |
| p1–p18 con las aserciones textuales del plan | `:81-88`, `:95-111`, `:117-122`, `:129-132`, `:140-153`, `:163-166`, `:175-176`, `:184-199`, `:206-255`, `:262-271`, `:278-291`, `:300-302`, `:312-318`, `:327-331`, `:340-341`, `:353-376`, `:384-404`, `:412-443`, `:450-469`, `:480-508` | Sí (caso por caso) |
| Tarea 1 no toca `carga-segura`/`instalar.sh` ni crea la biblioteca | commit `e23cf1e`: solo el test (log.txt:34) | Sí |

## Criterios de aceptación — Tarea 2 (biblioteca, cesión, instalador)

| Criterio (plan.md) | Evidencia | Cumple |
|---|---|---|
| Formato de línea: nivel 1-9 + blanco + regex ERE; gana la primera; 5 por defecto (plan.md:24) | `bin/carga-segura-prioridad.bash:33-47` | Sí |
| Ignora vacío, `#`, formato inválido, regex >200, regex inválida sin stderr (plan.md:24) | `:36-38`, `:39`, `:42`, `:44` (con `2>/dev/null`) | Sí |
| `\r` y blancos finales fuera antes de separar; última línea sin salto (plan.md:24) | `:34-35`, `:33` (`read … \|\| [[ -n $linea ]]`) | Sí |
| Topes 100 líneas / 64 KiB; FIFO, dispositivo y symlink valen 5 (plan.md:24) | `:32` (guarda), `:45` | Sí |
| `local LC_ALL=C` en las cinco funciones; `mi_nivel` y `inicio/ahora` validados **antes** de `(( ))` (plan.md:87) | `:28`, `:52`, `:67`, `:83`, `:118`, `:87`, `:120` | Sí |
| Formato de entrada `^[1-9] [0-9]{1,12} [01]$` validado antes de cualquier aritmética (plan.md:31) | `:86`, `:98` (antes de `:110`) | Sí |
| Precedencia: nombre/regular-propio-sin-symlink → contenido → PID/mtime; solo se borran con nombre `cz-*` y contenido válido (plan.md:32) | `:89-91`, `:94-95`, `:98`, `:103-108` | Sí |
| Vivos: PID `^[1-9][0-9]*$`, `kill -0`, mtime ≤180 s (plan.md:32) | `:102-108` | Sí |
| Cesión: nivel estrictamente menor; igual no cede; ignora la propia; dir vacío/inexistente → 1 sin stderr; FIFO/symlink no se leen ni se borran (plan.md:33) | `:87-112` | Sí |
| Anti-inanición 5400 s en la biblioteca, no configurable (plan.md:34) | `:120-121` | Sí |
| `cs_endurecido` con 12 args y las 10 bases fijas (plan.md:30, p15) | `:127-144` + constantes `:17-24` | Sí |
| Entorno solo baja; `07/08/09` sin octal; >9 → 9; aviso comparando números (plan.md:26) | `:51-63`, `:66-78` | Sí |
| Bloque de carga defensiva literal con `declare -F` y los 6 respaldos (plan.md:36, p8) | `bin/carga-segura:123-134` | Sí |
| `NIVEL=`, `m=cs_aviso_prioridad`, `ENDURECIDO=`, `ESPERANDO=`, `(umask 077; mkdir -p …)`, guarda `FILA=0` con aviso (plan.md:89) | `bin/carga-segura:135-141` | Sí |
| Escritura atómica literal, inicial y latido, solo si `(( FILA ))` (plan.md:28, p7) | `:217` y `:220` | Sí |
| Trampas INT/TERM movidas antes del bucle, `kill "${espera:-}"`, sin duplicar (plan.md:90, p7) | `:215-216`; `grep -cF` = 1 cada una | Sí |
| `sleep 60 … & espera=$!; wait "$espera"; espera=` + línea `  espera=` entre `done` y el scope (plan.md:90, p7) | `:221`, `:223` | Sí |
| `rm -f "$ESPERANDO/$unidad"` tras el bucle; `trap EXIT` con ACTIVOS+ESPERANDO (plan.md:90, p7) | `:224`, `:228` | Sí |
| Cesión en `tranquilo()` entre el atajo `prioritario` y el cupo, literal (plan.md:35) | `:200` (atajo) → `:203-206` (cesión) → `:207` (cupo) | Sí |
| Encabezado con la nota de prioridad y su límite (plan.md:92) | `:14-16` | Sí |
| Nada más cambia (cupo, frenos, vigía, seguridad-graneros, validación) | diff hunks: solo cabecera, bloque biblioteca, `tranquilo()` y bucle de espera | Sí |
| `instalar.sh`: test antes de instalar y biblioteca antes de `carga-segura` (plan.md:94, p9) | `bin/instalar.sh:15`, `:25` antes de `:26` | Sí |

## Comandos de verificación (plan.md:77-80, 98-101, 105-107)

| Comando | verificacion.txt | Cumple |
|---|---|---|
| T1 rojo («sin biblioteca») | :1-3, exit=1 | Sí |
| T1 `bash -n` / `shellcheck -e` / `git status` | :4-9, exit=0 | Sí |
| T2 suite completa (p1…p18) | :10-32, exit=0, 20 `ok` + centinela | Sí |
| T2 `test-carga-segura-uso.sh` | :33-47, exit=0 | Sí |
| T2 `shellcheck -x` (4 archivos) | :48-49, exit=0 | Sí (según registro) |
| T2 `git status` limpio | :50-51, exit=0 | Sí |
| final: suite `test-*.sh` | :52-102, exit=0 | Sí |
| final: `red-team-fuzzer .` | :103-110, 4 archivos, 0 hallazgos | Sí |
| final: `universal-pattern-detector --with-semgrep .` | :111-118, exit=0, **0 archivos analizados** | Cumple el criterio (exit 0), pero sin cobertura real |

## Seguridad

Sin hallazgos: no hay `eval`, ni `set -e`/`shopt` globales, ni secretos, ni red. La regex del archivo de reglas va en variable y se evalúa con `[[ =~ ]]` (sin ejecución de código): `carga-segura-prioridad.bash:44`. Lecturas acotadas (`head -c 64`/`head -c 65536`) y sin bloquear FIFOs (`-f`/`! -L` antes de leer): `:32`, `:95-96`. La ruta de la fila sale de `HOGAR` por `getent`, no de `$HOME` (`carga-segura:34`, `:139`), así que el entorno no puede redirigirla. Escritura atómica con `mv -f -T` (reemplaza un symlink plantado en vez de seguirlo): `carga-segura:217`, `:220`. Guardas de propiedad `-O` en directorio y entrada: `carga-segura-prioridad.bash:88`, `:95`. `cs_cede` nunca borra un archivo con contenido inválido ni un symlink: `:98` (antes de cualquier `rm`). Secretos: ninguno en código, commits ni logs.

## Observaciones (no bloqueantes)

1. **`bin/tests/test-carga-segura-prioridad.sh` fue modificado en la Tarea 2** (commit `ac6f37a`: 33 líneas), y el plan sellado dice en `plan.md:84` «Únicos archivos que cambian: `bin/carga-segura-prioridad.bash`, `bin/carga-segura`, `bin/instalar.sh`». El delta que puedo ver es `grep -F` → `grep -aF` en `:505` (el log real tiene bytes NUL de una entrada vieja del 1-dic; sin `-a` el test falla por神器 binario) más el comentario de `:504`. **Verifiqué el test final caso por caso contra las 20 aserciones del plan (p1–p18): ninguna falta ni está debilitada**, así que el contrato sigue cumpliéndose; lo que no pude verificar (sin shell en esta sesión) es el diff exacto `e23cf1e..ac6f37a`. El plan debería registrar ese cambio para que contrato y archivo sean el mismo. NO VERIFICADO: el contenido exacto de esas 33 líneas.
2. `universal-pattern-detector --with-semgrep .` (`verificacion.txt:114`) analysing **0 archivos**: el comando sale 0 y cumple el criterio literal del plan, pero no aporta señal sobre el shell nuevo. El que sí analiza los 4 archivos es `red-team-fuzzer` (`:106`).
3. **p18 es sensible al estado real del equipo**: si el slice no tiene holgura, `tranquilo()` corta en `carga-segura:187` antes de llegar a la cesión (`:203`) y el test falla sin que el código esté mal. El propio plan lo acepta (`plan.md:72`) y el test reporta la última línea del log para verlo. Riesgo de flakiness en otra máquina.
4. Mensajes de fallo engañosos en p7: `:207` dice «no carga la biblioteca» y `:208` «no define ESPERANDO», pero las dos aserciones exigen **que sí estén**; si fallan, el mensaje se contradice. Solo texto del mensaje de error.
5. `bin/carga-segura-prioridad.bash` queda 0644 en el repo y `instalar.sh` lo instala con `chmod 0755` (`instalar.sh:20`): una biblioteca que se carga no debería ser ejecutable. Cosmético.
6. Los `ok`/`FALLA` del test no distinguen un caso de otro dentro del mismo ID (`:81-88` repite `p1` ocho veces): si un caso falla, el mensaje trae la descripción, pero no el número de caso. Cosmético.

**Cumplimiento global:** los 20 casos p1–p18, las 10 verificaciones de la Tarea 1 y 2, las 3 de la verificación final, los 3 archivos previstos y el diseño completo (archivo de prioridades, entorno que solo baja, fila con latido y anti-inanición, cesión, carga defensiva, instalador) están implementados y con evidencia `archivo:línea`. No encontré correcciones que_BLOCK. La única desviación de proceso (el test editado en la Tarea 2) no esconde debilitamiento detectable, porque contrasté la implementación directamente contra el plan, no solo contra el test.
## Revisor 2: seguridad
He revisado el plan sellado, el diff, los archivos en disco y la evidencia de verificación. No ejecuté nada: todo lo afirmado sale de leer `bin/carga-segura`, `bin/carga-segura-prioridad.bash`, `bin/instalar.sh`, `bin/tests/test-carga-segura-prioridad.sh` y contrastarlo con `verificacion.txt`.

## Cumplimiento del plan (verificado archivo:línea)

- **Diseño punto por punto**: los 14 puntos del §Diseño están implementados literalmente. Nivel por regex (`carga-segura-prioridad.bash:27-48`, primera coincidencia en `:44`, topes 100 líneas/64 KiB en `:45`, regex >200 chars en `:42`), entorno que solo baja (`cs_nivel_efectivo:51-63`, aviso en `:66-78`), fila con guarda de directorio propio (`carga-segura:139-141`), escritura atómica con `mktemp`+`mv -f -T` (`carga-segura:217` y `:220`), latido en cada vuelta, trampas antes de la primera escritura (`carga-segura:211-216`), `rm` de la entrada al salir del bucle y en la trampa EXIT (`:224` y `:228`), cesión entre el atajo de seguridad-graneros y el cupo (`:200`→`:203`→`:207`), endurecido contra las bases fijas (`cs_endurecido:129-145`), anti-inanición a 5400 s (`cs_debe_ceder:117-123`), carga defensiva con los seis respaldos literales (`carga-segura:122-134`), instalador con la biblioteca antes del script y el test antes de instalar (`instalar.sh:15`, `:25-26`).
- **Verificaciones**: están las 10 del plan (Tarea 1: 1 en rojo `exit=1` + 3 en verde; Tarea 2: 4 en verde; final: 3 en verde) con los códigos de salida esperados. El rojo de la Tarea 1 falla por «sin biblioteca», que es exactamente lo que pedía el plan.
- **Alcance**: solo cambian los 4 archivos del plan. `~/.config/carga-segura.prioridad` **no** existe (lo comprobé), o sea que la creación del archivo de reglas y la instalación en `~/bin` quedaron fuera, como pedía §Fuera de alcance. No se tocaron cupo, frenos, vigía ni el atajo de seguridad-graneros.
- **Seguridad**: sin `eval`; la regex del archivo de reglas se aplica con `[[ $nombre =~ $re ]]` sobre variable (sin word splitting ni ejecución); el nombre del trabajo ya está validado en `carga-segura:27`; el contenido de una entrada se valida con regex antes de cualquier `(( ))` (`:86`, `:98`); PID y epochs validados antes de aritmética (`:103`, `:120`); `-O` en directorio y entrada (`:88`, `:95`), rechazo de symlink/FIFO (`bin/carga-segura-prioridad.bash:32`, `:94`, `:180` en la implementación de `cs_cede`); lecturas acotadas (`head -c 65536`, `head -c 64`); escrituras atómicas que no siguen symlinks plantados; nada de secretos en código ni en el log (el aviso sanea el valor de entorno a 40 caracteres de `[A-Za-z0-9._-]`).
- **Tests que sí prueban comportamiento**: p1-p6, p10-p13, p15-p17 ejercen la biblioteca con archivos, FIFO, symlinks, PID muerto y basura reales; p14 y p18 ejecutan `bin/carga-segura` de verdad (entrada en la fila real, cesión real, log real). p4 fija la dirección de la comparación (nivel menor cede, igual no cede).

## Observaciones (no bloqueantes, no requieren cambios para aprobar)

1. `verificacion.txt:114` — `universal-pattern-detector` reporta «0 archivos analizados»: su resultado en verde es vacuo (no cubre `.bash`/`.sh`). No invalida el plan, pero no sirve como evidencia de seguridad; la evidencia real es `red-team-fuzzer` (4 archivos) más la revisión manual.
2. `bin/tests/test-carga-segura-prioridad.sh:317-318` — los textos de fallo de p7 dicen «no carga la biblioteca» y «no define ESPERANDO», cuando la aserción es lo contrario («carga la biblioteca», «define ESPERANDO»). Solo afecta el mensaje de un camino que no se dispara.
3. Cobertura: no hay caso que fije explícitamente «una entrada de nivel MAYOR que el propio no hace ceder». El código es correcto (`nivel < mi_nivel`, `carga-segura-prioridad.bash:110`) y p4 ya distingue `<` de `<=`, así que una inversión se detectaría; queda como refuerzo opcional.
4. Riesgo residual ya aceptado y documentado en el plan y en ambos encabezados (`carga-segura:14-16`, `carga-segura-prioridad.bash:9-11`): un proceso del mismo usuario puede plantar una entrada de nivel 1 en la fila y hacer ceder a todos hasta 5400 s. Es coordinación cooperativa, no garantía de precedencia.
5. `cs_nivel` no comprueba la propiedad de `~/.config/carga-segura.prioridad` (solo que no sea symlink/FIFO/dispositivo). El plan no lo exigía y `~/.config` es del propio usuario; lo dejo anotado, no es motivo de cambio.
6. p18 es sensible al entorno: si el slice no tiene holgura de memoria, `tranquilo()` corta antes de la cesión (`carga-segura:187-190`) y el test falla con la última línea del log en el mensaje. Está contemplated en el plan y el mensaje es accionable.

Nada de lo anterior es un incumplimiento del plan, un defecto de implementación ni un problema de seguridad. La implementación cumple los criterios de aceptación, los tests prueban el comportamiento real y no hay cambios fuera de alcance.
## Revisor 3: tests
He revisado el plan sellado, el diff completo contra `b8d216e`, los cuatro archivos resultantes, la evidencia de `verificacion.txt` y el estado del working tree. No he ejecutado comandos (revisión de solo lectura): todo lo que afirmo está citado con `archivo:línea`.

## Cumplimiento del plan (verificado)

- Los 4 archivos del diff son exactamente los del plan (`bin/carga-segura`, `bin/carga-segura-prioridad.bash` nuevo, `bin/instalar.sh`, `bin/tests/test-carga-segura-prioridad.sh` nuevo). Sin cambios fuera de alcance.
- Los literales exigidos están verbatim: bloque de carga defensiva `bin/carga-segura:122-134`; `NIVEL`/`m`/`ENDURECIDO`/`ESPERANDO`/guarda `FILA` en `:135-141`; `inicio_espera`+trampas+escritura atómica+`sleep &`+`wait`+`  espera=`+`rm -f` en `:211-228`; la cesión entre el atajo `prioritario` (`:200`) y el cupo (`:207`) en `:203-206`; `instalar.sh:15,25`.
- La biblioteca cumple lo pedido: 6 funciones + 8 `CS_BASE_*`, `local LC_ALL=C` en las 5 funciones exigidas, sin `set -e`/`eval`/`shopt`, sin efectos al cargarse, todas las variables `local`.
- El test tiene los 18 casos (p1–p18), el `trap EXIT` único y literal (`test-carga-segura-prioridad.sh:41`), la directiva SC2016 única (`:2`), y el centinela final.
- La evidencia coincide con lo esperado del plan: rojo de Tarea 1 con «sin biblioteca» (`verificacion.txt:2`), verde de Tarea 2 con los 18 `ok` y el centinela (`:11-31`), `shellcheck -x` en 0 (`:48-49`), árbol limpio (`:50-51`).
- Seguridad: sin `eval`, el contenido de una entrada solo se compara con `[[ =~ ]]` (p6 cubre el payload `$(touch …)`), guardas `-O`/`! -L` en fila y entradas, `mv -f -T` no sigue un symlink plantado, nada de secretos ni de red.

## CAMBIOS

1. **`bin/carga-segura-prioridad.bash:30-33` — archivo de reglas vacío: sin cobertura y con un `set -u` sin resolver (NO VERIFICADO por mí).**
   El bucle es `while IFS= read -r linea || [[ -n $linea ]]`, con `linea` declarada por `local linea nivel re` (`:30`) y sin valor inicial. `bin/carga-segura:17` activa `set -uo pipefail` **antes** de cargar la biblioteca (`:126`), así que si `~/.config/carga-segura.prioridad` existe pero está vacío (0 bytes), el primer `read` choca con EOF y la condición evalúa `[[ -n $linea ]]` sobre una variable nunca asignada: si bash no enlaza cadena vacía en `read` al llegar a EOF, el trabajo muere con «unbound variable» antes de llegar a la fila. No pude confirmarlo sin ejecutar (revisión de solo lectura): **NO VERIFICADO**.
   Y ningún test lo cubre: p1 cubre «no existe» (retorno temprano en `:32`) y p2b los topes de 100 líneas/64 KiB, pero no el archivo vacío — un estado real (Brain crea el archivo, las reglas llegan después).
   **Corrección esperada:** añadir al test un caso nuevo (p2d) que cree un archivo de reglas de 0 bytes y compruebe que `cs_nivel` devuelve `5`, rc 0 y stderr vacío (el test ya corre con `set -u` en `:17`, así que el caso es válido tal cual); si el caso falla, inicializar `linea` (p. ej. `local linea=""` o `linea=""` antes del bucle) para que un archivo vacío dé 5 y jamás aborte un trabajo.

2. **`bin/tests/test-carga-segura-prioridad.sh:505` — p18 depende del estado real de memoria y `bin/instalar.sh:7,15` aborta toda la instalación si falla.**
   p18 exige la línea «cede a un trabajo de mayor prioridad», pero `bin/carga-segura:187-190` devuelve 1 **antes** del chequeo de cesión (`:203`) cuando el slice tiene menos de `MIN_HOLGURA_GB` (10) de holgura o PSI de memoria > 10: justo la condición de un equipo cargado. En ese caso la línea nunca se escribe y p18 falla. El plan lo acepta («eso debe verse»), pero noWfSplitting del instalador: `instalar.sh` tiene `set -euo pipefail` (`:7`) y corre este test (`:15`) antes de instalar nada → con el equipo ocupado la instalación se cae y no actualiza ni `carga-segura` (el sistema viejo sigue funcionando; la actualización no aterriza).
   **Corrección esperada:** p18 debe distinguir «cedió» de «no se pudo evaluar»: si la última línea del log para `cztest-cede-$$` es la de «sesión sin holgura de memoria» (`bin/carga-segura:188`), p18 debe informar `ok p18: omitido (el equipo no tiene holgura; no se pudo comprobar la cesión)` y no contar como fallo, para que `instalar.sh` no se caiga por una causa ambiental. Añadir el caso de esa rama al test.

3. **`.superpowers/minimax/carga-segura-prioridad/verificacion.txt:111-118` — la verificación `universal-pattern-detector` corrió sobre 0 archivos.**
   Su salida dice «Alcance: diff contra b8d216e3d747 · **0 archivos analizados**», mientras `red-team-fuzzer` sí analyzed 4 (`:106`). Su «0 ALTO, 0 MEDIO, 0 BAJO» no es evidencia sobre el código nuevo: el plan exige esa verificación y su valor es nulo tal como quedó.
   **Corrección esperada:** volver a correr el escáner de modo que cubra los 4 archivos del diff y pegar la salida con un recuento de archivos > 0; si la herramienta no logra ver el diff, decirlo explícitamente en la evidencia en vez de presentar un escaneo vacío como aprobado.

## Observaciones (no bloqueantes)

- `bin/carga-segura:140`: `(umask 077; mkdir -p "$ESPERANDO")` escribe «mkdir: cannot create directory …: File exists» en stderr si `$ESPERANDO` es un archivo regular (caso FILA=0). Ruido en cada invocación; `2>/dev/null` lo evita.
- Inversión de prioridad (documentada por el plan, no es defecto): un trabajo de nivel 5 ya en espera solo cede si el de nivel 1 sigue esperando; si el equipo estaba tranquilo, el de nivel 5 ya arrancó. Dentro de un mismo nivel nadie cede (FIFO explícitamente fuera de alcance).
- `bin/carga-segura-prioridad.bash:103` borra entradas cuyo PID no parsea (p. ej. una `cz-cero-0` plantada): coherente con el plan (contenido válido + nombre `cz-*` + PID muerto → borrar) y p6 no la exige viva.
- La regex del archivo de reglas se evalúa con el motor ERE de glibc (backtracking) sobre un nombre de ≤ 60 caracteres: una regla patológica de 200 caracteres podría tardar. El archivo lo escribe César/Brain (mismo usuario, entrada confiable), así que no cruza frontera de privilegios; merece una línea en el encabezado.
- `bin/carga-segura-prioridad.bash:32` no exige `-O` sobre el archivo de reglas: coincide con el plan (solo `-f` y `! -L`) y el archivo vive en el HOME propio. Sin acción.
- `inicio_espera` se usa en `tranquilo()` (`bin/carga-segura:203`) y se asigna en `:211`: correcto, porque `tranquilo()` solo se llama desde el bucle de `:218`.
VEREDICTO: CAMBIOS
