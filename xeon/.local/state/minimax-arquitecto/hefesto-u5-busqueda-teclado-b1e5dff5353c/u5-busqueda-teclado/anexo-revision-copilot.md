# Anexo: revisión cruzada de Copilot (obligatoria)

Fuente: revision-3 de Copilot (1-dic), en el estado del arquitecto, copilot-context/.architect-state/revision-3.md.

> 1. **[REPETIDO]** `public/js/atajos.js:9`: el comentario indica ejecutar `node --test tests/js/`, pero la
>    verificación registrada usa `node --test tests/js/atajos.test.cjs`. Actualiza el comentario al comando que se
>    ejecuta y pasa.
>
> VEREDICTO: CAMBIOS

## Lo que hay que hacer

- En `public/js/atajos.js`, línea 9, reemplazar `node --test tests/js/` por `node --test tests/js/atajos.test.cjs`.
  No tocar ningún otro archivo.
- Correr `node --test tests/js/atajos.test.cjs` con `verificar.sh` (tarea `final`) y confirmar que sale 0.
- Commit local: `git -c core.fsmonitor=false commit --only -m "panel(u5): el comentario de atajos.js nombra el comando de prueba que se corre" -- public/js/atajos.js`. Sin atribución a IA.

## Prohibiciones (dev-8a)

- Prohibido usar docker o inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros, y leer `.env`.
- Prohibido editar a mano `verificacion.txt`, `plan.md`, `pest.sh` o cualquier `revision-*.md`.
- El motor de pruebas queda fijo. **No ejecutes `pest.sh`, en particular con `U5_DB=mariadb`**: el arquitecto
  corre las verificaciones con base de datos.
- Prohibido subir `CARGA_MAX_*` y usar nice o ionice.
- Prohibido git stash, push, PR, tags o cambiar de rama.
