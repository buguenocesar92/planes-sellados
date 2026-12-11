cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-06T18:09:15-03:00 contexto: git archive HEAD b8d216e + .superpowers/minimax/carga-segura-prioridad/plan.md
---
## FONDO

- **La prioridad no garantiza Hefesto antes que muni** (`plan.md:24-25, 106`). El nivel depende de un nombre que el propio caller elige; un trabajo municipal puede usar un nombre que coincida con `portal`, `calify`, `islas` o `hefesto` y obtener prioridad 1. El plan reconoce que no autentica el origen, pero deja fuera precisamente la condición necesaria para hacer cumplir el objetivo. **Arreglo:** derivar la prioridad de un origen verificado —por ejemplo, el repositorio de trabajo— y añadir pruebas de que un caller no puede elevar la prioridad solo cambiando el nombre; si esto se acepta como coordinación cooperativa, dejar explícito que no es una garantía de precedencia.

- **La fila no define un límite seguro frente a symlinks y carreras** (`plan.md:24, 27, 31, 80-81`; pruebas `:51-63`). `mkdir -p` y `printf > "$ESPERANDO/$unidad"` no comprueban que el directorio sea real, privado y propiedad del usuario; la redirección sigue un symlink preexistente. En `cs_cede`, comprobar `-f`/`! -L` y luego abrir o borrar la ruta deja una ventana TOCTOU: puede cambiar a FIFO o symlink entre operaciones. Las pruebas cubren una FIFO y texto malformado, pero no symlinks ni estas carreras. **Arreglo:** validar y asegurar el directorio de estado con permisos restrictivos y propietario correcto; crear/actualizar entradas atómicamente sin seguir enlaces y hacer la lectura/eliminación resistentes a sustituciones; añadir casos de symlink para archivo de prioridades, directorio y entradas.

- **Un PID vivo no prueba que exista otro `carga-segura` esperando** (`plan.md:30-31`; p5, `:55`, solo prueba PID muerto). Se acepta la entrada por el sufijo del nombre y `kill -0`; no se verifica identidad ni inicio del proceso. Un PID reutilizado puede causar cesiones falsas hasta que venza el mtime, y una entrada plantada en un directorio con permisos débiles puede hacer que trabajos cedan a procesos ajenos. **Arreglo:** hacer obligatoria la protección de permisos del directorio y vincular cada registro con identidad del proceso —UID y tiempo de inicio, además del PID—; probar PID ajeno/reutilizado y entrada falsificada.

- **La integración no prueba que la cesión ocurra en ejecución** (`plan.md:57, 63`). p4 prueba `cs_cede` aisladamente; p7 comprueba texto y orden con `grep`, y p14 solo observa que se cree y elimine una entrada. Una llamada comentada o inalcanzable puede satisfacer parte de p7 sin demostrar que el trabajo de menor prioridad ceda realmente. **Arreglo:** añadir una prueba de comportamiento de la decisión integrada en `tranquilo()` con un waiter prioritario controlado, y comprobar que la cesión cesa al alcanzar el límite de 5400 s.

- **El test puede fallar en un perfil limpio** (`plan.md:42`). `mktemp -d -p "${XDG_RUNTIME_DIR:-$HOME/.cache}"` falla si no existe el directorio elegido, especialmente `~/.cache`. **Arreglo:** crear primero un directorio temporal privado bajo el destino elegido o seleccionar uno existente y escribible, y probar el caso sin `~/.cache`.

## FORMA

- No detecté referencias `archivo:línea` del plan que contradigan las ubicaciones actuales del código citado.
- Cada tarea sí incluye comandos de verificación.

CRITICA: OBJECIONES
--- rc=0
