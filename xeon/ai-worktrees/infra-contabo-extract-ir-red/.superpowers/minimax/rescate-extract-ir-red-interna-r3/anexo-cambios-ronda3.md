# Anexo: cambios de la ronda 3 (revisión de Codex) — 11-dic-2026

La ronda 3 (Codex, `revision-3.md` del estado) dio **VEREDICTO: CAMBIOS** con
cuatro puntos (dos repetidos de la ronda 1). Con esa revisión, la skill selló un
**plan v2** (el re-plan que dispara el mecanismo de `[REPETIDO]`): sus tareas 3 y
4 son exactamente estos dos puntos, con el detalle de la implementación y los
cuatro tests que las deben cubrir. La implementación de este carril sigue ese
plan v2 al pie de la letra (`inspeccionar_compose` con sus tres variables, el
filtro de base64 por registro, el centinela de decodificación, el escapado
`%q` de los nombres con caracteres de control, `redes_dns` y `enlaces_cliente`
con los tres operandos del caso `alias_tercero`) y el archivo de pruebas queda
con los 19 tests que el plan pide.

Lo que sigue es el detalle de cada punto:

## 1 · Las rutas viajan íntegras y los motivos van en su propio canal

**Qué:** quedaban tres holes del mismo tipo:

- Las rutas de los secretos faltantes seguían dividiéndose por líneas (un
  salto de línea partía la ruta en dos).
- El canal de los motivos («@red <motivo>») seguía siendo el mismo que el de
  los nombres de archivo, y la lista de motivos válidos aceptaba un marcador
  que **coincidiera con un código válido**: un secreto llamado `@red
  alias_tercero` se convertía en el motivo `alias_tercero`.
- Al decodificar una ruta de montaje, la sustitución de comandos se comía el
  salto de línea final: `realpath` comprobaba una ruta distinta de la que
  monta compose.

**Cómo:**

- Cada ruta (de archivo secreto y de montaje) viaja como **registro íntegro**
  (base64) y se decodifica **sin sustitución de comandos**
  (`IFS= read -r -d ''`), de modo que llega a `stat` y a `realpath` tal cual,
  con sus saltos de línea.
- Los motivos del candado **ya no salen por la salida de `secretos_faltan`**:
  van a su propio archivo (`diagnosticos_fichero`), que se lee aparte. Lo
  mismo con los **`@imagen`** (las imágenes que no son la del despliegue), que
  hasta ahora compartían canal con los nombres de archivo. La salida de esa
  función lleva **solo** nombres de archivo; el canal de los diagnósticos lleva
  **solo** códigos del contrato y nombres de servicio. Ninguno puede
  disfrazarse del otro.

**Prueba:** tres tests nuevos — un bind de un tercero con un **salto de línea
final** en la ruta que apunta al token (falla `token_otro_servicio`), un
secreto faltante cuyo nombre es **un motivo válido** del contrato (sigue
reportándose como `etapa=secretos`, no como motivo) y el canal de los
diagnósticos (una imagen que no es la del despliegue se sigue avisando, sin
que se mezcle con los nombres de archivo).

## 2 · El chequeo de alias ve los alias efectivos del cliente

**Qué:** el chequeo de alias miraba el hostname, el container_name, los
`extra_hosts` y los aliases de red, pero no:

- el **nombre del servicio** de un tercero (compose lo registra como alias de
  la red: un servicio llamado `EXTRACT-IR` responde por `extract-ir`, porque la
  resolución de nombres no distingue mayúsculas);
- los **`links` y `external_links` del propio cliente** (`worker-rescate`): un
  enlace `otro:extract-ir` pone la entrada `extract-ir` en `/etc/hosts` y
  manda el token a otro contenedor, aunque la URL configurada sea la buena.

**Cómo:** se comparan también los nombres de servicio de los terceros y los
enlaces del par (`worker-rescate` y `extract-ir`): un enlace es legítimo solo
si apunta al servicio `extract-ir` del proyecto (con o sin alias); el que pone
el alias `extract-ir` a otro servicio, o un enlace externo a un contenedor
llamado `extract-ir`, es `alias_tercero`.

**Prueba:** cinco casos nuevos — el `link` del cliente a `otro:extract-ir`, sus
`external_links` a `extract-ir` y a `otro:extract-ir`, un servicio tercero
llamado `EXTRACT-IR`, y el enlace legítimo `extract-ir:ir` (que sigue
pasando).

## 3 y 4 · La evidencia

- **Remota (para el mismo SHA revisado `de7b949`, run `47363063730`):** los
  tres jobs obligatorios en `success` (`Tests (bats)`, `Lint`, `Secretos`) y la
  línea de la **paridad con docker compose real, sin `# skip`**:
  `ok 1003 paridad (solo CI): el motivo sobre renderizar_fixture es el de
  docker compose config real, fixture por fixture`. Queda registrada en
  `verificacion.txt`.
- **Local:** la suite del carril (19 pruebas en el archivo de la Tarea 4: las 13
  de antes más 6 nuevas) y los lints, con su código de salida real.
- **`red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`:** se
  vuelven a correr **sobre el diff revisado** (antes solo estaban los de la
  primera corrida) y quedan registrados con su código de salida.

Nota sobre el alcance de la evidencia remota: el commit de esta ronda **no se
publica** (el encargo no incluye push ni PR), así que su CI no existe todavía;
la evidencia remota es la del SHA base revisado (`de7b949`), que es la que el
revisor tenía delante.

## Una nota sobre el bloque de verificación que se interrumpió

Al empezar a registrar la evidencia de esta ronda se canceló (a propósito) la
corrida de la suite, para corregir antes el canal de los diagnósticos. Eso dejó
un bloque `inicio` sin `fin` en `verificacion.txt`. El bloque se cerró con el
código real de la interrupción (`143`, SIGTERM) y una nota que lo explica, en
el archivo y en su espejo (byte a byte igual); la corrida **completa** del
mismo comando quedó registrada por `verificar.sh` en el bloque siguiente, con
su código de salida real. No se fabricó ningún resultado de verificación: el
bloque interrumpido dice que se interrumpió.

## La tarea 7 del plan v2 no se puede hacer aquí

El plan v2 pide, en su tarea 7, **publicar la rama y abrir un PR** para que el CI
corra sobre el SHA final y sus tres checks (y la línea de paridad sin `# skip`)
se puedan acreditar. Este encargo **no incluye push, PR ni merge**: la
publicación la hace el arquitecto cuando el carril está aprobado. Lo que sí
queda registrado es la evidencia remota del **SHA base revisado** (`de7b949`, PR
#85, run `47363063730`): los tres jobs en `success` y la línea de paridad real
(`ok 1003 paridad (solo CI): …`), sin `# skip`. El CI del SHA final no existe
todavía porque el commit no se publica.
