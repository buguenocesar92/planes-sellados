Esta ronda corrige el producto de los rojos (4) y (5), pero falta una verificación registrada, así que no apruebo.

**Revisión anterior**
- **Ítem 1 (denuncia-errores) — corregido en el producto.**
  - Se quitó `reducedMotion` del spec y el test volvió al camino por defecto, `behavior: 'smooth'`.
  - `Formulario.tsx` ahora espera `scrollend`, con 700 ms de respaldo. Si el mensaje queda fuera de `window.innerHeight`, hace `scrollIntoView({ block: 'center', behavior: 'auto' })`.
  - `Formulario.errores.test.tsx` tiene los dos casos pedidos: el desplazamiento que no llega, y el que no se repite si el mensaje ya está a la vista.
  - `reporte.md` anota el commit de origen `ffcca604`.
  - El rojo de Vitest está registrado con exit 1: salió `behavior: 'smooth'` en vez de `'auto'`. El verde sigue con 16 de 16.
  - El rojo del E2E no se reproduce en local. `reporte.md` lo admite y lo atribuye a la VM lenta del CI, así que acepto el rojo unitario como evidencia.
- **Ítem 2 (CLS de /login) — no pude comprobarlo.** `reporte.md` dice que el proxy `cls-login.sh` está registrado con `--rojo` y en verde sobre HEAD. No tengo grep y el archivo tiene 31042 líneas. Solo confirmé los bloques del 30337 al final, y ahí no aparece.

**Verificaciones del final del archivo**
- Pest: 9208 pasan y salen con exit 0.
- tsc: exit 0.
- Vitest: 4290 de 4290 pasan. Dos corridas anteriores fallaron en `ModalDeMotivo` y `FotosDelHecho`, tests ajenos al diff, y quedaron registradas.
- `red-team-fuzzer`: 0 ALTO y 0 MEDIO, exit 0.
- `universal-pattern-detector`: solo 14 BAJO, exit 0.

**CAMBIOS**

1. **`verificacion.txt` (bloques de Playwright de la Tarea 2): falta el verde de los 5 specs con el arreglo ya aplicado.**
   - Los dos últimos bloques de Playwright salen con `rojo=1` y exit 0: el de 9 passed + 1 skipped y el de 10 passed. El de 10 passed corrió antes de tocar `Formulario.tsx`, según `reporte.md`. Ninguno prueba el cambio.
   - Después del arreglo (bloque Vitest verde en el 30493) no hay ningún Playwright con `rojo=0`.
   - El verde 9/9 de la ronda anterior se obtuvo con `reducedMotion` en el spec, que ya no existe.
   - **Corrección:**
     - Registrar con `verificar.sh seg-e2e-develop-r1 2 '<mismo comando de Playwright de los 5 specs>'`, sin `--rojo`, sobre el árbol actual.
     - Debe salir exit 0 con 10 passed. Con `denuncia-en-react` encendido, el spec 45 no puede quedar en skipped.

2. **`verificacion.txt` (CLS de /login): confirmar que el proxy quedó registrado.** Si `cls-login.sh` no tiene un bloque `--rojo` con CLS ≥ 0.1 sobre el árbol anterior a `004520cc`, y otro en verde con CLS < 0.1 sobre HEAD, registrarlos. Si ya existen, indicar sus números de línea en `reporte.md`.

VEREDICTO: CAMBIOS
