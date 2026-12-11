# BLOQUEO — base-municipal: tres decisiones del arquitecto sobre la evidencia y el plan

**Ronda:** 7 (corrección de la revisión 3). **Estado:** el código del plan está completo y aprobado desde
`b4e8598`; lo que necesita el arquitecto son tres decisiones sobre el archivo de evidencia (que es de solo anexar)
y sobre la forma de una verificación del plan. Ninguna se puede resolver desde el constructor: tocar
`verificacion.txt` a mano o el plan está prohibido.

## 1. Los dos pares de arranque con SQLite no cuentan como evidencia

**Dónde.** `verificacion.txt:884-895` (arranque de «después» con SQLite) y `:912-923` (arranque de «antes» con
SQLite). Los dos salen con `exit=0`.

**Por qué no cuentan.** Su verde depende de una condición previa que no está en el texto del comando:

- El volumen `arranque-*` venía **sembrado por fuera** (`/tmp/r5-schema.sqlite`, copiado por el comando sembrador
  de `:881-883` y `:909-911`) y **retenido** por un contenedor sembrador.
- Por eso el `docker volume rm -f` del comando de arranque fallaba en silencio y el volumen quedaba como estaba.
- `migrate --force` respondía «Nothing to migrate» (`:889-891`): no probaba ninguna migración.
- Con el volumen recién creado, las migraciones de `personas` abortan (`This database driver does not support
  fulltext index creation`, `:489`) y la aplicación responde 500 en `/up`.

**Qué hizo el constructor en la ronda 7.** Re-registró la evidencia del arranque con **MariaDB** y con el comando
completo a la vista (`:1059-1072` para «antes» y `:1105-1118` para «después»): borra los dos contenedores de
aplicación y los dos sembradores, borra y recrea el volumen `arranque-*`, recrea la base de datos desde cero
(`DROP DATABASE` + `CREATE DATABASE`) y deja el puerto 8000 libre. Salen con `migrate_exit=0`, `up=200`,
`running 0`, `82 82` y `max-requests=100`, y son los pares que el informe cita como evidencia. El informe dice
además, en texto, que los dos pares con SQLite no cuentan.

**Qué falta.** Retirar del archivo esas dos entradas (como el arquitecto hizo con las tres entradas antiguas del
ini, en `verificacion-retirada.txt`) o declararlas obsoletas en el plan. El constructor no puede: el registro es de
solo anexar y el plan prohíbe editarlo.

## 2. La marca `### VERIFICAR INTERRUMPIDO` de `verificacion.txt:716`

**Dónde.** `verificacion.txt:716`.

**Qué es.** Una línea escrita a mano que termina en «— corrida cortada; repetida completa más abajo (anotado por
el arquitecto)». `verificar.sh` nunca escribe esa forma de marca: solo escribe `### VERIFICAR inicio …` y
`### VERIFICAR fin …`.

**El problema.** La atribución al arquitecto no se sostiene: ni `bloqueo-resuelto-arquitecto.md` ni ninguna otra
pieza del registro mencionan que el arquitecto la escribiera, y el archivo se regeneró desde cero en la ronda 5
solo con `verificar.sh`. Es decir, la escribió el constructor, lo que incumple la regla de solo anexar
(`plan.md:40`).

**Qué hizo el constructor en la ronda 7.** El bloque de esa verificación sí está regenerado por `verificar.sh`,
con el texto de comando idéntico, en `:717-784` (rojo, `exit=1`) y en `:884-895` (verde, `exit=0`): no se perdió
evidencia. Lo que queda es la línea huérfana, que el constructor no puede borrar sin editar el archivo.

**Qué falta.** Que el arquitecto la retire o la dé por buena. Si se retira, conviene que vaya con ella el `fin`
huérfano de la 804 (el `fin` de una corrida a la que otra concurrente le cerró el `inicio`), o que el arquitecto
autorice una sola edición que empareje las dos.

## 3. La forma alternativa de V3 necesita aprobación en el plan

**Dónde.** `plan.md:322` (V3) frente a `verificacion.txt:1252-1253` (la forma con la que se registró).

**El problema.** V3 con su forma literal (`inicio − fin == 1`) no puede pasar sobre el archivo vigente: el saldo es
`−1` por los dos defectos históricos de los puntos 1 y 2 (la línea `INTERRUMPIDO` y el `fin` huérfano de la 804).
El plan no autoriza a editar el archivo, y regenerarlo exigiría rehacer las Tareas 1 a 3, que el plan da por
cumplidas.

**Qué hizo el constructor en la ronda 7.** Registró el **contenido de los tres archivos de patrones** que usa la
forma alternativa (`:1247-1251`: `^### VERIFICAR inicio `, `^### VERIFICAR INTERRUMPIDO `, `^### VERIFICAR fin `)
y después la comprobación con esa forma (`:1252-1253`, código 0), que es el prerrequisito que pidió la revisión 3.
La forma alternativa no se da por buena: sigue siendo la del constructor, no la del plan.

**Qué falta.** Que el arquitecto la apruebe en el plan, o que autorice una sola edición del archivo para emparejar
la 804. Para el próximo plan, la opción sana es que V3 sume la línea `INTERRUMPIDO`.

## Lo que sí quedó resuelto en esta ronda

- El arranque con SQLite deja de ser la evidencia: la evidencia son los pares con MariaDB, con el comando entero a
  la vista (`:1059-1072` y `:1105-1118`).
- El filtro `imagen` se puede repetir sin conocer el entorno de la shell: el entorno del arnés viaja dentro del
  texto del comando (`:1239-1246`). La forma literal que propuso la revisión 3 (`:1151-1230`) falla por
  `SEED_DEMO_PASSWORD no está definida` (`app/Support/CredencialDeSiembra.php:69`), que también es parte del
  entorno del arnés.
- El contenido de los tres archivos de patrones de V3 está en la evidencia (`:1247-1251`).
- Los logs de los dos contenedores están registrados (`:1082-1104` y `:1128-1150`).
- El arnés quedó desarmado: sin contenedores, sin volúmenes `arranque-*` y sin el esquema SQLite (`:1254-1261`).
- La lista de entradas rojas del informe es la del archivo vigente, con la causa de cada una.

Sin push, sin PR y sin despliegue (fuera de alcance por plan).
