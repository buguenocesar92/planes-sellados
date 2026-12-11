Esta ronda corrige los cinco ítems de la revisión anterior. No encontré problemas nuevos.

**Ítems de la revisión 1**

1. **Tablero sin tope (`app/page.tsx:37`): corregido.** La lista se calcula una sola vez en `vista=limita(...)`. La usan `orderTable(vista)` y también el conteo y el `.map` de cada columna del kanban. Un test nuevo en `tests/privacidad.test.mjs:114` falla si vuelve a aparecer `orders.filter((o:any)=>o.status===s).map`.
2. **"a lo veinte": corregido.** Ahora dice "a lo más veinte resultados" en `lib/privacidad.ts:254`, `docs/PRIVACIDAD.md:58` y `README.md:65`. El test de `tests/privacidad.test.mjs:119` revisa que la frase vieja no esté y que la nueva sí esté en los tres archivos.
3. **Base legal ilegible en Configuración: corregido.** Se importa `ETIQUETAS_BASE`, que existe en `lib/privacidad.ts:37` con tipo `Record<BaseLicitud,string>`, y se muestra `{ETIQUETAS_BASE[s.base]}`. Un test prohíbe que vuelva `{s.base}`.
4. **Buscador de clientes sin nombre accesible: corregido.** Tiene `aria-label="Buscar clientes"`. El test está en `tests/teclado.test.mjs:144`, y `tsx` está definido en la línea 6 de ese archivo.
5. **`catalogo.yaml:35` afirmaba una CI en verde sin probar: corregido con el texto exacto pedido.** Un test en `tests/despliegue.test.mjs:58` exige que diga "verde en local" y "pendiente". El checksum de shellcheck se comprobará en la primera corrida en GitHub, que el catálogo ya declara pendiente. Eso no bloquea mientras la rama no se publique.

**Verificación**
- `verificacion.txt` trae los nuevos tests primero en rojo (20 tests, 4 fallos en privacidad + teclado, y 1 fallo en despliegue) y después en verde (35 de 35 y 15 de 15).
- La corrida final dio salida 0: npm test, typecheck, lint, bats, shellcheck, build portable y check de Coolify.
- Los dos escáneres corrieron después del último cambio y no encontraron nada (red-team-fuzzer revisó 17 archivos).
- El contenido del diff coincide con lo que afirman esas salidas.

**Alcance y seguridad**
- Los dos commits nuevos solo tocan `README.md`, `app/page.tsx`, `docs/PRIVACIDAD.md`, `lib/privacidad.ts`, `catalogo.yaml` y tests. Nada queda fuera del plan.
- No hay inyección, IDOR, SSRF ni secretos.

**Pendiente**
- Sigue abierta la observación no bloqueante de la ronda 1: avisar "mostrando 20 de N" cuando el buscador recorta los resultados.

VEREDICTO: APROBADO
