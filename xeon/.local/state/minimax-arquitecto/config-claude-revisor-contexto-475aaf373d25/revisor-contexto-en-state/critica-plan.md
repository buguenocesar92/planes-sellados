Contrasté el plan v14 con el código real y **no encontré objeciones bloqueantes**. No edité nada.

**Referencias que comprobé:**
- **`claude-arquitecto.sh`:**
  - `PROHIBIDO` está en `:632` y su comentario en `:629-631`.
  - `git_seguro` está en `:641-653`, y `"$@"` va después de los `-c`.
  - Los diffs que se dejan en `$STATE` están en `:1130-1135`.
  - `ROL_REVISOR` está en `:686` y contiene el ancla `es un ítem de CAMBIOS.` justo antes de `Si un ítem ya estaba…`.
  - El prompt de `revisar` está en `:1239-1247`.
  - `proveedores.sh` se carga en `:35`, bajo `set -euo pipefail` (`:25`).
- **`proveedores.sh`:**
  - Los tres sitios donde se agrega `--tools` existen: `:79`, `:117` y `:528`.
  - `origenes` está en `:718-719` y la lista de redacción en `:736`.
  - `_copilot_redactar` (`:598-602`) convierte `rut_9.876.543-2.txt` en `rut_[RUT].txt`, como espera ra2. El prefijo `_` se conserva y el `\b` corta antes del `.txt`.
- **`criticos.sh:311`:** el crítico Opus pasa por `claude_nativo`, así que la lista blanca que se agrega en `:79` también lo cubre.
- **Helpers de los tests:**
  - En `claude-arquitecto.bats` existen `con_trabajo`, `estado` y `arg_de` (`:46-59`).
  - En `respaldo.bats` existen `arg_tras` y `args` (`:45-46`) y `crear_clave` (`:602`), y los tests de referencia están en `:245`, `:383` y `:617`.
  - En `copilot-contexto.bats`, `STATE` está en `:16` y `CTX` en `:58`.
- **`comprobar-entrega.sh`:** la regla 3 ignora los bloques marcados `rojo=1`, así que el rojo provocado de ra4 no ensucia la entrega. La regla 4 lee `## Tarea N` fuera de los bloques de código, y el plan tiene las Tareas 1 y 2.
- **Textos que el plan cambia:** el comentario «se le antepone» está en `minimax-construye.sh:17` y la frase final de **Secretos:** en `SKILL.md:45`.

**Por qué los tests prueban lo que dicen:**
- **ra4 falla de verdad si se usa `git status` directo.** Con el mismo tamaño, o cambia el mtime o la entrada queda «racily clean», y en ambos casos git lee el contenido y corre el filtro `clean`. El `diff` previo, que va por `git_seguro`, no deja el índice como si el archivo estuviera limpio, porque el contenido difiere.
- **ra1, ra1b, ra1c, ra2, ra2b y ra3b fallan antes del cambio y solo pasan con la implementación correcta.**
  - ra2b fallaría si `status.txt` cayera en la rama `*) cp` sin redacción.
  - ra2 calcula el conteo esperado antes de `revisar` y prueba tanto lo sin rastrear como un archivo rastreado con RUT en el nombre.
- **El bloque de `status.txt` no rompe con `set -euo pipefail`.** Cubre los casos sin cambios y solo con archivos sin rastrear (`grep -c … || true` imprime `0`).

**Riesgos residuales que el plan ya declara:**
- La ruta `claude-api` queda sin prueba de humo con la CLI real (gastaría crédito).
- Si la CLI rechazara algún nombre de `PROHIBIDO`, la prueba de humo lo detecta y deja `bloqueo.md`.
- No pude buscar con Grep, que está deshabilitado en esta sesión. Entre los 20 scripts de la skill solo revisé estos llamadores de solo lectura de la CLI de Claude: `claude_nativo`, `claude_api`, `minimax_lectura` y el crítico Opus de `criticos.sh`. No puedo descartar que otro script invoque la CLI con `PROHIBIDO` sin `--tools`.

CRITICA: SIN_OBJECIONES
