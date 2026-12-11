# Revisión 2 — panel MiniMax meticuloso (provisional)
## Revisor 1: criterios
He revisado el plan sellado, la revisión 1, el diff acumulado, los cuatro archivos resultantes y `verificacion.txt`. Reviso contra el plan, no contra gustos de estilo. No ejecuté nada (sesión de solo lectura): todo lo afirmado sale de leer el código y la evidencia, contrastando la una con la otra.

---

# Revisión 2 — panel MiniMax meticuloso

## 1. Corrección de los 3 ítems de CAMBIOS de la revisión 1

| # | Ítem de `revision-1.md` | Estado | Evidencia |
|---|---|---|---|
| 1 | Rules file de 0 bytes: `set -u` sin resolver + sin cobertura (rev-1:109-112) | **CORREGIDO** | `bin/carga-segura-prioridad.bash:32` → `local linea="" nivel re` (con el comentario que explica el `set -u` de `bin/carga-segura:17`); caso nuevo **p2d** en `bin/tests/test-carga-segura-prioridad.sh:141-148` (archivo de 0 bytes → nivel 5, rc 0, stderr vacío). Rojo antes del fix: `verificacion.txt:119-124` (`exit=1`, sin `ok p2d:`); verde después: `:131-135` (`exit=0`). El caso corre con `set -u` activo (`:17`) ✓ |
| 2 | p18 dependía de la holgura real → `instalar.sh` (con `set -euo pipefail`, `:7`) abortaba toda la instalación (rev-1:114-116) | **CORREGIDO** | Bifurcación en `bin/tests/test-carga-segura-prioridad.sh:523-530` y cierre `:533-537`: si la última línea del log es la de «sesión sin holgura de memoria» (`bin/carga-segura:188`), imprime `ok p18: omitido (el equipo no tiene holgura; no se pudo comprobar la cesión)` y no cuenta como fallo; el predicado vive en `:73-76` y el caso **p18b** en `:539-546` (3 ramas: holgura → omisión; cesión → no omisión; línea ajena → no omisión). Rojo antes: `verificacion.txt:125-130`; verde después: `:136-140` y suite completa `:141-145` |
| 3 | `universal-pattern-detector` corrió sobre **0 archivos** y se presentó como aprobado (rev-1:118-120) | **CORREGIDO** | `verificacion.txt:232-247`: el escaneo va acompañado de un recuento explícito («RECUNTO red-team-fuzzer=4 … universal-pattern-detector=0») y de un **AVISO EXPLÍCITO** que dice que la herramienta no analiza shell (`EXTENSIONES_SOPORTADAS = php ts js jsx tsx py go rs`), que su «0 hallazgos» **NO** es evidencia sobre este cambio y que la cobertura real la aporta `red-team-fuzzer` con 4 archivos. Se cumple la segunda rama de la corrección («decirlo explícitamente en la evidencia en vez de presentar un escaneo vacío como aprobado») |

`verificacion.txt` es de **solo anexar**: las líneas 1-118 (la ronda 1) están intactas y lo nuevo va de `:119` en adelante ✓.

---

## 2. Criterios de aceptación del plan — recorrido completo

### Tarea 1 — tests en rojo (`plan.md:38-80`)

| Criterio | Evidencia | Cumple |
|---|---|---|
| Test nuevo, estilo del repo, `set -u`, centinela y `exit 1` (`plan.md:40`) | `bin/tests/test-carga-segura-prioridad.sh:17`, `:35-37`, `:548-550` | Sí |
| `R="$(cd "$(dirname "$0")/../.." && pwd)"` (`plan.md:42`) | `:19`; los caminhos de p7/p9 usan `$R`/`$CS`/`$INST` | Sí |
| `source "${CS_PRIO_LIB:-…}"` + `FALLA sin biblioteca` (`plan.md:43`) | `:22`, `:27-30` | Sí |
| Línea 2 = único `disable` (SC2016); directivas del `source` (`plan.md:44`) | `:2`; `:31-32`; sin más `disable` en el archivo | Sí |
| Un solo `trap EXIT`, literal, registrado **después** de `T` (`plan.md:45-46`) | `:40` (T) → `:41` (trap), literal idéntico al plan; p14 y p18 no declaran otro | Sí |
| Temporal en `$XDG_RUNTIME_DIR`/`~/.cache`, nunca `/tmp` (`plan.md:47`) | `:40` | Sí |
| 20 casos p1–p18 con las aserciones textuales del plan | p1 `:81-94`; p2 `:99-116`; p2c `:121-128`; p2b `:133-138`; **p2d `:143-148`**; p3 `:153-170`; p4 `:176-181`; p5 `:187-192`; p6 `:198-215`; p7 `:220-272`; p8 `:277-288`; p9 `:293-308`; p10 `:314-319`; p11 `:325-335`; p12 `:341-348`; p13 `:354-358`; p14 `:363-394`; p15 `:400-421`; p16 `:427-460`; p17 `:466-486`; p18 `:491-537`; **p18b `:542-546`** | Sí |
| Tarea 1 no toca `carga-segura`/`instalar.sh` ni crea la biblioteca (`plan.md:40`) | commit `e23cf1e`: solo el test (`log.txt:47-60`) | Sí |

### Tarea 2 — biblioteca, cesión, instalador (`plan.md:82-101`)

| Criterio | Evidencia | Cumple |
|---|---|---|
| Nivel = 1er carácter + blanco + regex ERE; gana la primera; 5 por defecto (`plan.md:24`) | `bin/carga-segura-prioridad.bash:33-48` | Sí |
| Ignora vacío, `#`, formato inválido, regex >200, regex inválida sin stderr (`plan.md:24`) | `:36-39`, `:41`, `:44`, `:46` (con `2>/dev/null`) | Sí |
| `\r` y blancos finales fuera antes de separar; última línea sin salto (`plan.md:24`) | `:36-37`, `:35` | Sí |
| Topes 100 líneas / 64 KiB; FIFO, dispositivo y symlink valen 5 (`plan.md:24`) | `:34` (guarda), `:47` | Sí |
| `local LC_ALL=C` en las cinco funciones exigidas (`plan.md:87`) | `:28`, `:54`, `:69`, `:85`, `:120` | Sí |
| `mi_nivel` e `inicio/ahora` validados **antes** de cualquier `(( ))` (`plan.md:87`) | `:89` y `:122` | Sí |
| Formato de entrada `^[1-9] [0-9]{1,12} [01]$` validado antes de aritmética (`plan.md:31`) | `:88`, `:100` — antes de `:104-110` | Sí |
| Precedencia nombre/propio/sin-symlink → contenido → PID/mtime; solo se borra con nombre `cz-*` y contenido válido (`plan.md:32`) | `:93-97`, `:100`, `:105-110` | Sí |
| Vivos: PID `^[1-9][0-9]*$`, `kill -0`, mtime ≤180 s (`plan.md:32`) | `:104-110` | Sí |
| Cesión: nivel **estrictamente** menor; a igual no cede; ignora la propia; dir vacío/inexistente → 1 sin stderr; FIFO/symlink ni se leen ni se borran (`plan.md:33`) | `:90-114` | Sí |
| Anti-inanición 5400 s en la biblioteca, no configurable (`plan.md:34`) | `:122-124` | Sí |
| `cs_endurecido` con 12 args y las 10 bases fijas (`plan.md:30`, p15) | `:131-147` + constantes `:17-24` | Sí |
| Entorno solo baja; `07/08/09` sin octal; >9 → 9; aviso comparando números (`plan.md:26`) | `:53-65`, `:68-80` | Sí |
| Bloque de carga defensiva literal + 6 respaldos (`plan.md:36`, p8) | `bin/carga-segura:123-134` | Sí |
| `NIVEL=`, `m=`, `ENDURECIDO=`, `ESPERANDO=`, `(umask 077; mkdir -p …)`, guarda `FILA=0` con aviso (`plan.md:89`) | `bin/carga-segura:135-141` | Sí |
| Escritura atómica literal, inicial y latido, solo si `(( FILA ))` (`plan.md:28`, p7) | `:217` y `:220` (idéntico al literal del diseño) | Sí |
| Trampas INT/TERM antes del bucle, `kill "${espera:-}"`, sin duplicar (`plan.md:90`, p7) | `:215-216`; `grep -cF` = 1 cada una (p7 `:232-236`) | Sí |
| `sleep 60 … & espera=$!; wait "$espera"; espera=` + línea `  espera=` entre `done` y el scope (`plan.md:90`, p7) | `:221` y `:223` | Sí |
| `rm -f "$ESPERANDO/$unidad"` tras el bucle; `trap EXIT` con ACTIVOS+ESPERANDO (`plan.md:90`, p7) | `:224` y `:228` | Sí |
| Cesión en `tranquilo()` entre el atajo `prioritario` y el cupo, literal (`plan.md:35`) | `:200` → `:203-206` → `:207` | Sí |
| Encabezado con la nota de prioridad y su límite (`plan.md:92`) | `:14-16` | Sí |
| Nada más cambia (cupo, frenos, vigía, seguridad-graneros, validación) | diff hunks: solo cabecera, bloque biblioteca, `tranquilo()` y bucle de espera; `installar.sh` solo añade dos líneas | Sí |
| `instalar.sh`: test antes de instalar y biblioteca antes de `carga-segura` (`plan.md:94`, p9) | `bin/instalar.sh:15`, `:25` antes de `:26` | Sí |
| `cs_nivel` lee con `done < <(head -c 65536 … \| head -n 100)` sin subshell (`plan.md:87`) | `:47` | Sí |
| Sin `set -e`, sin `eval`, sin `shopt`/`set` globales, todas las variables `local`, sin efectos al cargar (`plan.md:87`) | biblioteca `:1-147`: sin `set`/`shopt`/`eval`; todo `local` | Sí |

### Comandos de verificación del plan

| Comando (plan.md) | `verificacion.txt` | Resultado |
|---|---|---|
| T1 rojo («sin biblioteca») | `:1-3` | exit=1 con «FALLA sin biblioteca» ✓ (exactamente lo que pedía `plan.md:77`) |
| T1 `bash -n` / `shellcheck -e SC1091,SC2154` / `git status` | `:4-9` | exit=0 ×3 ✓ |
| T2 suite completa | `:10-32` | exit=0, 20 `ok` + centinela ✓ |
| T2 `test-carga-segura-uso.sh` | `:33-47` | exit=0 ✓ |
| T2 `shellcheck -x` (4 archivos) | `:48-49` | exit=0 ✓ |
| T2 `git status` limpio | `:50-51` | exit=0 ✓ |
| final: suite `test-*.sh` | `:52-102` y re-run `:163-215` | exit=0 ✓ |
| final: `red-team-fuzzer .` | `:103-110` y `:216-223` | exit=0, **4 archivos analizados**, 0 hallazgos ✓ |
| final: `universal-pattern-detector --with-semgrep .` | `:111-118`, `:224-231`, `:232-247` | exit=0 + **AVISO EXPLÍCITO** de no-cobertura ✓ |
| Ronda 3: rojo→verde de p2d y p18b | `:119-140` | rojo y verde documentados por separado ✓ |
| Ronda 3: suite con la lista de ids ampliada (incluye p2d y p18b) | `:141-145` | exit=0 ✓ |
| Ronda 3: `shellcheck -x`, `test-carga-segura-uso.sh`, suite final, `git status` limpio | `:146-162`, `:163-249` | exit=0 ✓ |

---

## 3. Seguridad

Sin hallazgos nuevos. Lo relevante de este diff:

- **Sin `eval` ni ejecución de contenido ajeno**: la regex del archivo de reglas se aplica con `[[ $nombre =~ $re ]]` sobre variable (`carga-segura-prioridad.bash:46`); el contenido de una entrada solo se compara con `=~` y se separa con `${%% *}` (`:101-103`), nunca se evalúa. p6 lo prueba con un payload `$(touch …)` real (`test:201`, `:212`).
- **Rutas no redirigibles por el entorno**: la fila y el archivo de reglas salen de `HOGAR` por `getent` (`bin/carga-segura:34`, `:139`), no de `$HOME`.
- **Lecturas acotadas y sin bloquear FIFOs**: `head -c 65536 | head -n 100` (`:47`) y `head -c 64` (`:98`), siempre tras `-f && ! -L` (`:34`, `:96`); FIFO, dispositivo y symlink valen 5 o se ignoran sin leerlos ni borrarlos (p1 `:90-93`, p6 `:204`, `:213`, p17 `:470-478`).
- **Escritura atómica que no sigue symlinks plantados**: `mktemp` + `mv -f -T --` (`bin/carga-segura:217`, `:220`).
- **Guardas de propiedad**: `-O` en el directorio de la fila (`bin/carga-segura:141`), en el directorio que recibe `cs_cede` (`:90`) y en cada entrada (`:97`); p17 lo exige por texto (`:482-485`).
- **El entorno no puede subir la prioridad ni ablandar los frenos**: `cs_nivel_efectivo` (`:62`) y `cs_endurecido` (`:131-147`); una entrada endurecida no hace ceder a nadie (`:111`).
- **Sin secretos** en código, commits, logs ni tests; el valor del entorno se sanea a 40 caracteres de `[A-Za-z0-9._-]` antes de ir al log (`:73`).

---

## 4. Observaciones (no bloqueantes; no requieren cambios para aprobar)

1. `bin/tests/test-carga-segura-prioridad.sh:222-223` — los mensajes de fallo de p7 dicen «no carga la biblioteca» y «no define ESPERANDO», pero las dos aserciones exigen **que sí estén** (`exige`). Heredado de la revisión 1; solo afecta el texto de un camino que no se dispara.
2. `bin/tests/test-carga-segura-prioridad.sh:533-537` — si la rama de omisión se activa **y** además hubo otro fallo en p18, se imprime igualmente `ok p18: omitido …`. El fallo ya está contabilizado en `fallos`, así que la suite sigue exiting 1: es cosmético, no una pérdida de detección.
3. p18b prueba el predicado `p18_sin_holgura` (`:73-76`), no el cableado de la rama dentro de p18: quitar el `elif p18_sin_holgura "$ult"; then omitido=1` (`:526-527`) no rompería p18b, aunque sí volvería a tumbar `instalar.sh` con el equipo cargado. Es el límite de poder forzar «equipo sin holgura» en un test; el caso real sí quedó probado en esta máquina (`verificacion.txt:184`: `ok p18: el trabajo cede de verdad dentro de carga-segura`, o sea que la cesión **sí** está evidenciada, y la omisión es solo el respaldo ambiental).
4. `bin/carga-segura:140` — el `2>/dev/null` añadido al `mkdir` se aparta del literal del plan (`plan.md:89`), pero **no rompe** el criterio p7 (`grep -qF '(umask 077; mkdir -p "$ESPERANDO")'` sigue Finding el prefijo) y elimina el ruido «File exists» que la revisión 1 había señalado. El test lo fija con una `exige` adicional (`test:265`), de modo que la desviación queda explícita y no silenciosa.
5. `bin/carga-segura-prioridad.bash:44` — la regex del archivo de reglas se evalúa con el ERE de glibc sobre un nombre de ≤60 caracteres: una regla patológica de hasta 200 caracteres podría tardar. El archivo lo escribe el propio usuario (mismo HOME), así que no cruza frontera de privilegios; el riesgo residual ya está documentado en el encabezado (`:9-11`).
6. `bin/instalar.sh:20` — `instalar()` deja la biblioteca en 0755 aunque es un archivo que se carga, no se ejecuta. Cosmético.
7. `bin/carga-segura-prioridad.bash:32` — la inicialización `local linea=""` es cinturón y tirantes: con `read` asignando la variable al llegar a EOF, el bucle ya terminaría sin tocar una variable no asignada. El comportamiento observable (archivo vacío → 5, rc 0, stderr vacío) queda fijado por p2d, que es lo que importaba.

---

## 5. Conclusión

Los tres ítems de CAMBIOS de la revisión 1 están corregidos y con evidencia de rojo→verde en `verificacion.txt`. Recorrí **cada** criterio de aceptación de `plan.md:38-107` y **cada** comando de verificación (`plan.md:77-80`, `98-101`, `105-107`): todos cumplen, con `archivo:línea` en el código y línea en la evidencia. Los cuatro archivos del diff son los del plan; no hay cambios fuera de alcance (`~/.config/carga-segura.prioridad` **no** existe y `~/bin/carga-segura-prioridad.bash` **no** está instalado, como pedía §Fuera de alcance). Los tests ejercitan comportamiento real (archivos, FIFO, symlinks, PID muerto, basura, y `carga-segura` de verdad en p14/p18), no solo literales. Sin problemas de seguridad nuevos. Las observaciones listadas son cosméticas o residuales ya documentados.
## Revisor 2: seguridad
He revisado el plan sellado, la revisión1, el diff acumulado, los cuatro archivos en disco y la evidencia de verificación. No ejecuté comandos: todo lo que afirmo está citado con archivo:línea.

# Revisión 2 — panel MiniMax meticuloso

## 1. Estado de los tres ítems de CAMBIOS de la revisión 1

| Ítem (revision-1.md) | Corrección exigida | Estado verificado |
|---|---|---|
| 1. Archivo de reglas de 0 bytes (`set -u` sin resolver) + sin test | Inicializar `linea` y añadir caso p2d | **Corregido.** `bin/carga-segura-prioridad.bash:32` → `local linea="" nivel re` (con el comentario `:30-31`); caso p2d en `bin/tests/test-carga-segura-prioridad.sh:140-148` (archivo de 0 bytes → nivel 5, rc 0, stderr vacío). TDD respetado: rojo en `verificacion.txt:119-124` (el `ok p2d` no salía), verde en `:131-135`. |
| 2. p18 depende de la holgura real; `instalar.sh` (`set -euo pipefail`, `:7`) tumba la instalación | Distinguir «cedió» de «no se pudo evaluar» y que no cuente como fallo | **Corregido.** Helper `p18_sin_holgura` en `test-carga-segura-prioridad.sh:76`; rama `omitido` en `:492`, `:526-527`, `:533-534`; caso p18b en `:539-546` que fija la rama. Rojo en `verificacion.txt:125-130`, verde en `:136-140`. `instalar.sh:15` ya no aborta por causa ambiental. |
| 3. `universal-pattern-detector` corrió sobre 0 archivos | Re-correr con recuento >0 o decir explícitamente que la cobertura es nula | **Corregido como segunda opción, y es la correcta:** `verificacion.txt:232-247` incluye el recuento (`red-team-fuzzer=4`, `universal-pattern-detector=0`) y el AVISO EXPLÍCITO de que el detector no soporta shell (EXTENSIONES_SOPORTADAS = php ts js jsx tsx py go rs). No se presenta un escaneo vacío como aprobado. La cobertura real del diff la aporta `red-team-fuzzer` con 4 archivos (`verificacion.txt:219`). |

Ninguno de los tres quedó sin corregir. No hay ítems **[REPETIDO]** de la ronda anterior.

## 2. Criterios de aceptación (plan.md) — contraste directo con el código

**Tarea 1 (tests en rojo)** — commit `e23cf1e` solo añade el test (`log.txt:59`): estilo `caso`/`fallos` con centinela y `exit 1` (`:35-37`, `:548-550`); `R` absoluto (`:19`); `source` con `FALLA sin biblioteca` (`:27-33`); línea 2 = único `disable` (`:2`, sin otro en el archivo); directivas del `source` (`:31-32`); `trap EXIT` único y literal tras `T` (`:40-41`); temporal en `$XDG_RUNTIME_DIR`/`~/.cache` (`:40`). p1–p18+p2d+p18b con las aserciones textuales del plan, y las búsquedas literales usan `grep -F` salvo `^done` (`:244`) y `^instalar ` (`:302`). El rojo de la Tarea 1 es «sin biblioteca» (`verificacion.txt:1-3`, exit=1), como pedía el plan.

**Tarea 2 (biblioteca, cesión, instalador)**
- Formato de línea, primera coincidencia, topes 100 líneas/64 KiB, FIFO/symlink = 5: `carga-segura-prioridad.bash:34`, `:41-44`, `:47`. ✓ (plan.md:24)
- `local LC_ALL=C` en las cinco funciones exigidas (`:28`, `:54`, `:69`, `:85`, `:120`); `mi_nivel` y `inicio/ahora` validados **antes** de cualquier `(( ))` (`:89-90`, `:122`). ✓ (plan.md:87)
- Formato de entrada `^[1-9] [0-9]{1,12} [01]$` validado antes de la aritmética (`:88`, `:100` → `:105-112`). ✓ (plan.md:31)
- Precedencia nombre-regular-propio → contenido → PID/mtime; solo borra `cz-*` con contenido válido (`:92-96`, `:100`, `:105-110`). ✓ (plan.md:32)
- Cesión: nivel estrictamente menor, igual no cede, ignora la propia, dir vacío/inexistente → 1 sin stderr, FIFO/symlink no se leen ni se borran (`:91-114`). ✓ (plan.md:33)
- Anti-inanición 5400 s en la biblioteca, no configurable (`:123-124`). ✓ (plan.md:34)
- `cs_endurecido` con 12 args y las 8 `CS_BASE_*` (`:17-24`, `:131-147`); p15 comprueba la alineación con `awk` contra `carga-segura` (test `:411-420`). ✓ (plan.md:30, p15)
- Entorno que solo baja, `07/08/09` sin octal, >9 → 9, aviso comparando números (`:53-80`). ✓ (plan.md:26)
- Bloque de carga defensiva literal con `declare -F` y los 6 respaldos: `carga-segura:122-134`. ✓ (plan.md:36)
- `NIVEL=`, `m=`, `ENDURECIDO=`, `ESPERANDO=`, `(umask 077; mkdir -p "$ESPERANDO") 2>/dev/null`, guarda `FILA=0` con aviso: `carga-segura:135-141`. ✓ (plan.md:89)
- Escritura atómica literal, inicial (`:217`) y latido (`:220`), solo si `(( FILA ))`; `mv -f -T` cuenta 2. ✓ (plan.md:28, p7)
- Trampas INT/TERM movidas antes del bucle, `kill "${espera:-}"`, sin duplicar (`carga-segura:214-216`). ✓ (plan.md:90)
- `sleep 60 … & espera=$!; wait "$espera"; espera=` (`:221`), línea `  espera=` entre `done` (`:222`) y el scope (`:231`) (`:223`), `rm -f` de la entrada (`:224`), `trap EXIT` con ACTIVOS+ESPERANDO (`:228`). ✓ (plan.md:90, p7)
- Cesión en `tranquilo()` entre el atajo `prioritario` (`:200`) y el cupo (`:207`): `:203-206`. ✓ (plan.md:35)
- Encabezado con la nota de prioridad y su límite (`carga-segura:14-16`). ✓ (plan.md:92)
- Instalador: test antes de instalar (`instalar.sh:15`), biblioteca antes de `carga-segura` (`:25` antes de `:26`). ✓ (plan.md:94, p9)
- Nada más cambia: cupo, frenos, vigía, seguridad-graneros y validación de uso intactos (diff: solo cabecera, bloque de biblioteca, `tranquilo()` y bucle de espera). ✓

**Verificaciones** — las 10 del plan están presentes y en verde (`verificacion.txt:1-118`), más el juego `tarea=3` de la ronda 2 (`:119-249`): rojo de p2d y p18b, verde de ambos, suite completa con los 22 IDs (`:141-145`), `shellcheck -x` de los 4 archivos (`:146-147`, exit 0), `test-carga-segura-uso.sh` (`:148-162`), suite `test-*.sh` (`:163-215`), `red-team-fuzzer` 4 archivos (`:216-223`), detectors con recuento y AVISO (`:224-247`), árbol limpio (`:248-249`). Coincide con lo esperado del plan.

## 3. Seguridad

Sin hallazgos nuevos. Verificado en código: sin `eval`, sin `set -e`/`shopt` globales en la biblioteca (solo `local LC_ALL=C`); la regex del archivo de reglas se evalúa sobre variable con `[[ $nombre =~ $re ]]` (`carga-segura-prioridad.bash:46`), sin word splitting ni ejecución; el contenido de una entrada se valida con regex antes de cualquier aritmética (`:100` → `:105`); PID y epochs validados antes de aritmética (`:105`, `:122`); la ruta de la fila sale de `HOGAR` por `getent`, no de `$HOME` (`carga-segura:34`, `:139`), así que el entorno no la redirige; escrituras atómicas con `mktemp`+`mv -f -T` que no sigue un symlink plantado (`:217`, `:220`); guardas `-O`/`! -L` en directorio y entradas (`:34`, `:90`, `:95`); lecturas acotadas (`head -c 65536`, `head -c 64`) y rechazo de FIFO/dispositivo antes de leer (`:34`, `:97`); la fila se crea con `umask 077` y las entradas con `mktemp` (0600). Sin secretos, sin red, sin datos personales. El entorno solo puede **bajar** la prioridad propia (`cs_nivel_efectivo:62`) y una entrada endurecida no hace ceder a nadie (`:111`): el llamador no puede alargar la espera de los demás.

## 4. Observaciones (no bloqueantes)

1. **Fragilidad futura de la rama `omitido`** (`test-carga-segura-prioridad.sh:523-530`): la omisión se decide por la **última** línea del log. Hoy es correcto porque `tranquilo()` se llama **una sola vez** en la ventana de 8 s (el `sleep 60` de `carga-segura:221` es más largo que el `timeout`), así que no puede haber a la vez línea de cesión y de holgura. Si alguien cambia el timeout o el sleep, un `ok p18: omitido` podría tapar una cesión rota. Corrección exacta sugerida (no exigida hoy): comprobar primero `grep -aF "cztest-cede-$$" "$L" | grep -qF 'cede a un trabajo de mayor prioridad'` y solo después la línea de holgura.
2. `[REPETIDO]` Los mensajes de fallo de p7 siguencontradictorios: `test-carga-segura-prioridad.sh:222-223` dicen «no carga la biblioteca» y «no define ESPERANDO», cuando las aserciones exigen que sí estén. Solo texto.
3. `[REPETIDO]` `bin/carga-segura-prioridad.bash` se instala con `chmod 0755` (`instalar.sh:20`) aunque es una biblioteca que se carga, no un ejecutable.
4. `[REPETIDO]` `universal-pattern-detector` no cubre shell: su0 es nulo por diseño de la herramienta, no del cambio. La cobertura real del diff la dan `red-team-fuzzer` (4 archivos) y esta revisión manual. Si se quiere señal automática sobre shell, extender `EXTENSIONES_SOPORTADAS` es trabajo de tooling, fuera de este slug.
5. La biblioteca no documenta que una regex patológica en `~/.config/carga-segura.prioridad` (tope 200 caracteres, `carga-segura-prioridad.bash:44`) contra un nombre de hasta 60 caracteres puede colgarse. El archivo lo escribe el propio usuario, así que es riesgo residual del mismo dominio de confianza; una línea en el encabezado lo dejaría escrito.
6. El plan sellado (`plan.md:68`, `:72`) todavía describe p18 sin la rama «omitido» queordering-1 pidió. El cambio está en el commit `459888e` y en la evidencia, pero el contrato debería quedar en un solo sitio (el plan o un addendum del coordinador).
7. `ok p18: omitido` puede convivir con un `FALLA p18:` ya registrado en el mismo bloque (`:512-516` antes de `:533`). No da verde falso —el exit 1 y el `grep -q "^FALLA"` de la verificación lo cortan— pero el texto puede confundir a quien lea la salida.

**Conclusión:** los tres ítems de la revisión 1 están corregidos con test y evidencia; los criterios de aceptación del plan se cumplen punto por punto; no hay defecto de implementación, ni problema de seguridad, ni cambio fuera de alcance. Las observaciones listadas son de orden menor y no bloquean el cierre.
## Revisor 3: tests
He revisado el plan sellado, el diff completo contra `b8d216e`, los tres archivos de implementación, el test y la evidencia de `verificacion.txt`. Resumen:

## Estado de los 3 ítems de CAMBIOS de la revisión 1

| Ítem | Estado | Evidencia |
|---|---|---|
| 1. Archivo de reglas de 0 bytes (`set -u`) | **Cerrado** | `bin/carga-segura-prioridad.bash:32` (`local linea="" nivel re`) + caso nuevo `bin/tests/test-carga-segura-prioridad.sh:140-148` (nivel 5, rc 0, stderr vacío, bajo `set -u` del propio test `:17`). Rojo→verde registrado: `verificacion.txt:119-124` (rojo, sin `ok p2d:`) y `:131-135` (verde) |
| 2. p18 dependiente de la holgura real | **Cerrado** | `bin/tests/test-carga-segura-prioridad.sh:76` (helper), `:526-527` (rama `omitido`), `:533-534` (mensaje exacto pedido), `:539-546` (p18b). Rojo→verde: `verificacion.txt:125-130` y `:136-140` |
| 3. `universal-pattern-detector` con 0 archivos | **Cerrado** | `verificacion.txt:232-247`: recuento explícito (`red-team-fuzzer=4`, `universal-pattern-detector=0`) + AVISO EXPLÍCITO + salida condicionada a `[ "$n1" -gt 0 ]`. **Verifiqué la afirmación técnica**: `/usr/local/bin/universal-pattern-detector:1586` → `EXTENSIONES_SOPORTADAS = {'.php','.ts','.js','.jsx','.tsx','.py','.go','.rs'}`; un `.sh`/`.bash` nunca se analiza. El aviso es cierto, no una pantalla verde vacía |

## Observaciones (no bloqueantes)

1. **`bin/tests/test-carga-segura-prioridad.sh:533-537` — un p18 fallido puede imprimir a la vez `FALLA p18:` y `ok p18: omitido`.** La rama `if (( omitido ))` se evalúa antes que `(( fallos == antes ))`: si p18 ya.accountabilizó un fallo (p. ej. `:512` «no apareció la entrada») y la última línea del log es la de holgura, se imprime `ok p18: omitido (...)` junto al `FALLA`. El código de salida sigue siendo 1 (`:549`), así que no se enmascara nada, pero la salida se contradice. **Corrección esperada:** `if (( omitido && fallos == antes )); then ok p18 "omitido …"; elif (( fallos == antes )); then ok p18 "el trabajo cede …"; fi`.

2. **`plan.md:84` y `plan.md:72` ya no describen el estado final.** El plan dice «Únicos archivos que cambian: biblioteca, `carga-segura`, `instalar.sh`», pero el test cambió en `ac6f37a` (33 líneas) y en `459888e` (42 líneas); y p18 ahora es condicional («omite» si el equipo no tiene holgura) donde el plan exigía que la línea de cesión estuviera en el log. La desviación la pidió la revisión 1, así que no la cuento como incumplimiento, pero el plan sellado debería registrar ambos cambios para que contrato y archivos sean el mismo (queda para el arquitecto, no para el constructor).

3. **`bin/instalar.sh:20` — la biblioteca se instala con `chmod 0755`** aunque es un archivo que se carga (`source`), no un ejecutable. Cosmético; ya estaba anotado en la ronda 1.

4. **`bin/tests/test-carga-segura-prioridad.sh:545` — la tercera aserción de p18b sobrevalora lo que prueba.** `p18_sin_holgura` solo compara el texto del mensaje; el filtrado por trabajo viene del `grep -aF "cztest-cede-$$"` de `:523`. La aserción no verifica ese filtrado. Inofensivo, pero la descripción engaña.

5. **`bin/carga-segura-prioridad.bash:34` — no se exige `-O` sobre `~/.config/carga-segura.prioridad`** (solo `-f` y `! -L`), igual que el plan; vive en el HOME propio. Riesgo residual ya aceptado y anotado en la ronda 1.

## Comprobado sin observaciones

- **Diseño, punto por punto**: nivel por regex con primera coincidencia (`carga-segura-prioridad.bash:27-50`), topes 100 líneas/64 KiB y rechazo de FIFO/symlink (`:34`, `:47`), entorno que solo baja (`:53-65`), aviso saneado (`:68-80`), cesión con precedencia nombre→contenido→PID/mtime (`:84-115`), anti-inanición 5400 s (`:119-125`), endurecido contra 10 bases fijas (`:131-147`); en `carga-segura`: carga defensiva (`:122-134`), `NIVEL`/`ENDURECIDO`/`ESPERANDO`/guarda `FILA` (`:135-141`), escritura atómica inicial y latido (`:217`, `:220`), trampas antes de la primera escritura (`:214-216`), `sleep & espera=$!; wait "$espera"` y `  espera=` (`:221-223`), cesión entre el atajo de seguridad-graneros (`:200`) y el cupo (`:207`) — orden correcto.
- **Tests que sí prueban comportamiento**: FIFO (`:91`), symlink (`:93`), regex inválida sin stderr (`:113-114`), PID muerto (`:188-191`), payload `$(touch …)` (`:201`, `:212`), entrada con contenido inválido no se borra (`:214`), dotglob (`:479-481`), p14 y p18 ejecutan `bin/carga-segura` de verdad contra la fila y el log reales. En la corrida registrada p18 **cedió de verdad** (`verificacion.txt:185`: `ok p18: el trabajo cede de verdad dentro de carga-segura`), no por la rama de omisión.
- **Seguridad**: sin `eval`, sin `set -e`/`shopt` globales, sin secretos ni red; la regex se aplica con `[[ =~ ]]` sobre variable (no re-expansión); contenido de entradas validado con `[[ =~ ]]` antes de cualquier `(( ))`; PID y epochs validados antes de aritmética; `-O` y `! -L` en fila y entradas; `mv -f -T` no sigue symlinks plantados; lecturas acotadas (`head -c 64`/`65536`); fila creada con `umask 077` y entradas 0600 vía `mktemp`.
- **Alcance**: 4 archivos en el diff, los previstos. Cuota, frenos, vigía y el atajo de seguridad-graneros intactos. `~/.config/carga-segura.prioridad` sigue sin crearse (fuera de alcance).
- **Verificaciones**: las 10 del plan más el ciclo de arreglo, con los códigos de salida esperados; `shellcheck -x` en 0 sobre los 4 archivos (`:146-147`); suite completa en verde (`:163-215`); `red-team-fuzzer` 4 archivos, 0 hallazgos (`:216-223`); árbol limpio (`:248-249`).

Los 3 ítems de CAMBIOS de la ronda anterior están corregidos y con evidencia; lo que queda son Observations cosmetics o de documentación del plan, ninguna con impacto en el comportamiento ni en la seguridad.
VEREDICTO: APROBADO
