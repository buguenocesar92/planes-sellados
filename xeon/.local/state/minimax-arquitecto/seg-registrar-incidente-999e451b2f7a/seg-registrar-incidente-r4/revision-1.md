Revisión de la ronda 1 contra el plan sellado: la implementación cumple, pero faltan pruebas y evidencia.

**Lo que está bien** (contrastado con el diff, no solo con `verificacion.txt`):
- La caducidad quedó en 2 h y el dueño se guarda como `usuario_id` numérico, sin correo ni nombre.
- Al leer se descartan los borradores de otra cuenta y los que no traen dueño.
- `cerrarSesion()` llama a `borrarBorradorDeRegistro()` antes de `clearHistory` y del `post`.
- Todo acceso a `localStorage` va en `try/catch` y el borrador no viaja en ningún POST.
- El rojo de la Tarea 1 es legítimo (6 fallos por la constante, el dueño y la función nueva) y los escáneres dan 0 ALTO y 0 MEDIO.
- No hay cambios fuera de alcance ni secretos; el cambio es solo de cliente, sin vectores de inyección, IDOR ni SSRF.

**Cambios pedidos:**

1. `resources/js/consola/components/sala/ModalDeRegistro.borrador.test.tsx:86` — ninguna corrida registrada ejecuta este archivo. El filtro del plan (`…/ModalDeRegistro.test.tsx`) no lo empareja y `resources/js/consola/sala` tampoco: los 50 archivos corridos son los 47 de `consola/sala` más los 3 nombrados. Quedan sin evidencia b2 (línea 70), b6 (línea 86) y «funciona si localStorage lanza» (línea 119).
   - Corrección: mover b6 a `ModalDeRegistro.test.tsx`, como pide el plan, y agregar allí b2 y el caso de `localStorage` lanzando.
   - Alternativa: registrar con `verificar.sh` (tarea 1 y final) una corrida adicional `~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola/components/sala/ModalDeRegistro.borrador.test.tsx`, en verde.

2. `resources/js/consola/lib/salir.test.ts:41-52` — b3 no prueba el «antes». Lee `localStorage` después de que `cerrarSesion()` retorna, así que pasaría igual si el borrado ocurriera después del `post`; la variable `original` no aporta nada.
   - Corrección: capturar el estado dentro del mock, p. ej. que `router.post` (y `clearHistory`) empujen a `llamadas` el valor de `window.localStorage.getItem('sala.registro.borrador.7')` en ese instante, y afirmar que es `null` en el momento del `post`.

3. `resources/js/consola/components/sala/ModalDeRegistro.borrador.test.tsx:142` — «descarta un borrador vencido» siembra un borrador sin `usuario_id`. Ahora se descarta por dueño y no por caducidad, así que pasa por la razón equivocada.
   - Corrección: agregar `usuario_id: 1` al JSON sembrado.
   - En «no mezcla borradores de dos usuarios» (línea 152), afirmar además que `CLAVE(1)` quedó en `null` (b4 a nivel del modal).

4. `docs/superpowers/specs/2026-11-30-registrar-incidente-en-sala-design.md:359` — la decisión nueva se rotuló «P8», que ya existe («Cuándo ocurrió», línea 361), y quedó entre P6 y P7.
   - Corrección: renumerarla con el siguiente identificador libre de la lista y ponerla al final.

Sin herramienta de búsqueda de texto en esta sesión, no pude repetir el `grep "12 h\|12 horas"` del plan sobre `docs`, `CHANGELOG.md` y `resources/js/consola`. Solo confirmé los cuatro reemplazos del diff; MiniMax debe correr ese grep y confirmar que no queda ninguna mención del borrador a 12 h.

VEREDICTO: CAMBIOS
