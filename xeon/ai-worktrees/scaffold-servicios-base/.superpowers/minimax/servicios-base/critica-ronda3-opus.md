# Crítica del plan `servicios-base`

Contrasté el plan con el código del worktree. Casi todos los supuestos se sostienen:

- `ComandoNew.php:253` llama a la sincronización de la bóveda solo si existe `OBSIDIAN_VAULT_PATH` (`SincronizacionAutomatica.php:19-21`).
- `PostGeneracion.php:97-105` no cambia el código de salida si falla el commit.
- El slug que sale de `Slug.php:13-16` es `hefesto-servicios`.
- `Meta.php:38-42` escribe `scaffold.commit`, y `Manifiesto::toArray` incluye `entidad`, `frontend`, `db` y `puertos`.
- `.gitignore:12` es exactamente `.env`.
- La generación sin `--repos-locales` no vuelve a resolver `composer.lock`. `usar-paquete-compartido.php:364` vuelve a poner `^0.1`, que ya está en `composer.json:20`.
- `AppServiceProvider.php:70` sí registra `BuscadorDePersonas`.

Quedan estas objeciones:

1. **La decisión 3 parte de un supuesto falso.** El plan dice que la app lleva «solo el panel privado» y que no tiene pantalla pública. Pero el árbol base copia la landing pública: `routes/web.php:44-45` dice que «/» es la portada pública de `routes/sitio.php`. Además, `tools/usar-paquete-compartido.php:355-358` le aplica la paleta de Hefesto y fija `'tipo' => 'empresa'` en `config/sitio.php`. César aprobaría la decisión sobre una premisa errónea.
   **Corrección:** reescribir la decisión 3: «La base trae la landing Blade genérica en `/` (plantilla del scaffold, sin contenido del negocio). En este plan queda tal cual. Sacarla o llenarla es un plan aparte.» Agregar a «Fuera de alcance»: «decidir si la landing `/` se retira o se completa».

2. **Si se repite el comando de generación, la evidencia queda en rojo para siempre.** El primer `verificar.sh … 2` de la Tarea 2 crea `$A`. Si se vuelve a correr (reintento, revisión, reanudación), sale con 1 por `ComandoNew.php:181-183` («El destino ya existe»), y esa marca roja pasa a ser la última de ese comando.
   **Corrección:** añadir después del paso 2.1: «Este comando se corre UNA sola vez. Si ya existe una marca verde suya en `verificacion.txt`, no se repite por ningún motivo. Si `$A` existe sin esa marca verde, se escribe `bloqueo.md` y PARA.»

3. **Falta qué hacer si falla la verificación estructural.** El paso 2.2 de la Tarea 2 solo cubre dos fallos (la clave `.scaffold.commit` y la línea `.env`). No dice qué hacer si fallan `composer validate --strict` (con `--strict` cualquier aviso da salida ≠ 0), el `grep` de `BuscadorDePersonas` o los `test -e`.
   **Corrección:** añadir: «Si el comando sale distinto de 0 por cualquier otra causa, escribe en `bloqueo.md` las últimas 40 líneas de su salida y PARA. No edites la app, no cambies el comando y no regeneres.»

4. **Carrera con otras sesiones en la verificación de la Tarea 1.** El comando compara `HEAD` de `$G` con `origin/develop` en el momento de verificar. Otras sesiones hacen `fetch` en el mismo repo `~/Dev/personal/hefesto-scaffold`, que comparte las refs. Si `develop` avanza entre el `worktree add` y la verificación, la marca sale roja sin que haya error, y queda así para siempre.
   **Corrección:** en el paso 2, justo después del `fetch`, guardar el SHA: `git -C ~/Dev/personal/hefesto-scaffold rev-parse origin/develop > ~/ai-worktrees/scaffold-servicios-base/.superpowers/minimax/servicios-base/base.sha`. Crear el worktree con ese SHA: `worktree add --detach "$G" "$(cat …/base.sha)"`. En la verificación, comparar `git -C "$G" rev-parse HEAD` con `"$(cat …/base.sha)"` en vez de `origin/develop`.

5. **`test ! -e "$A"` del paso 1.2 no dice qué hacer si falla.** La guarda de `$G` sí lo dice; esta no.
   **Corrección:** «`test ! -e "$A"`; si falla, escribe en `bloqueo.md` «$A ya existe» y PARA. No lo borres ni lo renombres.»

6. **Los pasos de «Después» están desordenados:** van 1, 2, 3, 5, 4. Quien ejecute al pie de la letra puede leer el «Siguiente plan» antes que el «Cierre».
   **Corrección:** renumerar: 4 = Cierre, 5 = Siguiente plan.

7. **La verificación no prueba que el generador reconozca el proyecto.** Los `test -f` y `jq` confirman piezas sueltas, pero nada confirma que el generador lea el resultado como proyecto propio. Hay una comprobación sin red ni carga, que no está entre los comandos permitidos.
   **Corrección:** añadirla a las permitidas sin red y al final del comando de verificación 2: `&& php "$G/bin/scaffold" info --proyecto="$A" --json | jq -e '.slug == "hefesto-servicios"'`. Antes hay que confirmar la clave exacta con `ComandoInfo.php`; si no se llama `slug`, usar la que imprima.

8. **Aviso menor de privacidad.** `Meta.php:55` escribe en `scaffold.json` el `destino` absoluto (`/home/cesar/Dev/personal`), y ese archivo se versiona en el repo privado al hacer el primer commit. No bloquea, pero conviene que César lo sepa en el paso 1 de «Después». Basta con una línea: «`scaffold.json` lleva la ruta local del equipo en `destino`».

CRITICA: OBJECIONES
