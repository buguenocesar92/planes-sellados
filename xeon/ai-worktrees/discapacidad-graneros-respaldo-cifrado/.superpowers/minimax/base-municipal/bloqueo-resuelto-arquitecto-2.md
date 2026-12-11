# Bloqueo de la ronda 7 resuelto por el arquitecto (23-nov)

El bloqueo original está en `bloqueo-ronda7.md`. El plan respaldado está en `plan.md.bak-replan4`, y el plan nuevo
añade «Re-plan 4» y la Tarea 5. `verificacion.txt` no se tocó: sus números de línea siguen valiendo.
La compuerta (`comprobar-entrega.sh` con el plan sellado de la ronda 7) salía `0` antes de este re-plan, así que
ninguna de las tres decisiones afecta a la compuerta. Las tres tratan de la honestidad de la evidencia.

## 1. Pares de arranque con SQLite: obsoletos, y no se mueven del archivo

- Comprobado:
  - `verificacion.txt:881-883` y `:909-911` siembran el volumen desde `/tmp/r5-schema.sqlite` con un contenedor que lo
    retiene.
  - `:884-895` y `:912-923` salen 0 con `DB_CONNECTION=sqlite`.
  - `:924-932` son los controles de ese `app-antes`.
- Los superan los pares con MariaDB, que recrean la base con `DROP DATABASE`/`CREATE DATABASE` y salen
  `migrate_exit=0` y `up=200`:
  - `:1059-1072`, más los controles `:1073-1081` (`running 0`, `82 82`, `max-requests=100`);
  - `:1105-1118`, más los controles `:1119-1127`.
- Decisión: **se declaran obsoletos en el plan y no se retiran a `verificacion-retirada.txt`**.
  - El precedente del 22-nov retiró entradas **rojas** que bloqueaban la compuerta. Estas son verdes y no la bloquean.
  - Moverlas desplazaría unas 40 citas de `informe.md` (de `:146` a `:539`) y obligaría a rehacer la evidencia otra vez.
- El tramo SQLite anterior (`:669-797`) tampoco cuenta como evidencia de un arranque correcto.

## 2. `verificacion.txt:716` la escribió el arnés del arquitecto, no el constructor

- El sufijo «— corrida cortada; repetida completa más abajo (anotado por el arquitecto)» es literal de
  `scratchpad/f/marcar-interrumpidas.py:27`. Ese script lo ejecuta el carril del arquitecto
  (`scratchpad/f/carril.sh:38,43`) sobre `verificacion.txt`.
- La afirmación del constructor (`bloqueo-ronda7.md`, punto 2) y la revisión 3 (punto 7) son incorrectas en esto: no se
  violó `plan.md:40`.
- La etiqueta sí es inexacta: el script marca un `inicio` sin `fin` antes del siguiente `inicio`, pero esa corrida no
  se cortó, sino que corrió en paralelo:
  - `:716` y `:717` llevan el mismo texto de comando y se cierran con `:784` y `:797` (las dos `exit=1`, `up=500`);
  - el `fin` de `:804` cierra el `inicio` de `:794` (filtro `imagen`, `exit=0`).
- Con la línea `INTERRUMPIDO` contada como `inicio`, el saldo es exacto: 160 + 1 − 161 = 0.
- Decisión: **se da por buena y no se edita**. No hay que regenerar nada. Todo lo de ese tramo es SQLite (punto 1) o
  está repetido más tarde (`imagen`: `:1021-1028` y `:1239-1246`).
- Corrección del arnés pendiente para el arquitecto: `marcar-interrumpidas.py` debería distinguir «cortada» de
  «concurrente» antes de marcar.

## 3. V3: se aprueba la forma alternativa

- La forma literal (`inicio − fin == 1`) no puede pasar porque no cuenta la línea de `:716`.
- La forma que suma `INTERRUMPIDO` es la correcta por el punto 2.
  - El contenido de sus patrones está registrado en `:1247-1251`.
  - Su entrada verde está en `:1252-1253` y `:1266-1267`.
- El plan sustituye V3 por ese texto exacto, y el paso 2 crea ahora los tres archivos de patrones con `printf`.

## Qué queda

La Tarea 5, solo del informe: quitar las decisiones pendientes y la atribución falsa de la línea 716 al constructor,
y commitear el renombre `bloqueo.md` → `bloqueo-ronda7.md` junto con este archivo.
