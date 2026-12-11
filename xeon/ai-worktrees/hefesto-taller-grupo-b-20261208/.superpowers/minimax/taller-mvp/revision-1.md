Revisé el plan sellado, los 5 commits, el código final de `lib/privacidad.ts`, `app/page.tsx`, la hoja de estilos, los tests y `catalogo.yaml`, y `verificacion.txt`. El veredicto es **CAMBIOS** por cuatro problemas menores; ninguno es de seguridad.

**Lo que está bien**
- **Evidencia de verificación:** cada tarea tiene su corrida en rojo y luego en verde. La verificación final de la suite completa (test, typecheck, lint, bats, lint de shell, build portable y check de Coolify) terminó con salida 0, y los dos escáneres no encontraron nada.
- **Los escáneres sí revisaron el cambio:** comparan contra `bbb33a0`, no contra `3715f69`, pero analizan 16 archivos, exactamente los que tocan los 5 commits.
- **Alcance:** no hay cambios fuera del plan. No se tocó `lib/workshop*.ts`, `migration/`, `supabase/`, `portable/` ni Odoo. No hay `composer.json` y el working tree está limpio.
- **CI:** se mantiene `permissions: contents: read` y las acciones siguen fijadas por SHA. bats va con versión fija (1.13.0) y shellcheck con checksum.
- **Seguridad:** no hay inyección, IDOR, SSRF ni secretos en el diff. `desplegar.yml` solo cambió comentarios.
- **Tests:** coinciden con el plan (privacidad 9+2, marca 4, teclado 5, ci +3, despliegue +2, catálogo +1). `contraste.test.mjs` sigue midiendo el fondo de `body` a través de `--hf-bg`, así que retirar `--bg` no le quitó cobertura.

**CAMBIOS**

1. **`app/page.tsx:37` — la vista Tablero no limita los resultados.** El criterio de la Tarea 5 dice que el buscador devuelve como máximo veinte resultados. Hoy solo la vista Lista pasa por `limita(...)`. El kanban recorre `orders.filter((o:any)=>o.status===s)` sin tope, así que una búsqueda en Tablero muestra todas las coincidencias.
   - **Corrección:** calcular una sola vez `const vista=limita(page==='Presupuestos'?orders.filter((o:any)=>o.lines.length):orders)` y usar `vista` tanto en `orderTable(vista)` como en las columnas del kanban (el conteo y el `.map`).
   - **Test:** agregar en `tests/privacidad.test.mjs` una aserción que falle si queda `orders.filter((o:any)=>o.status===s).map` sin pasar por la cota.

2. **Texto mal escrito en la interfaz y la documentación: "devuelve a lo veinte resultados".** Falta una palabra. Aparece en `lib/privacidad.ts:254` (lo muestran las dos pantallas de búsqueda y Configuración), en `docs/PRIVACIDAD.md:58-59` y en la sección Privacidad de `README.md`.
   - **Corrección:** reemplazarlo por "devuelve a lo más veinte resultados" (o "hasta veinte resultados") en los tres archivos.

3. **`app/page.tsx:44` — Configuración muestra el identificador interno de la base legal** (`contrato`, `interes_legitimo`) en vez de su nombre legible.
   - **Corrección:** importar `ETIQUETAS_BASE` desde `../lib/privacidad` y renderizar `{ETIQUETAS_BASE[s.base]}` en lugar de `{s.base}`.

4. **`app/page.tsx:39` — el buscador de clientes no tiene nombre accesible.** Este diff le agregó `aria-describedby`, pero no tiene `aria-label` ni `<label>`; solo un placeholder (incumple WCAG 4.1.2 y 3.3.2). El buscador de órdenes de la línea 37 sí tiene `aria-label`.
   - **Corrección:** agregar `aria-label="Buscar clientes"` al `<input>`.

5. **`catalogo.yaml:35` — afirma que la CI con bats y shellcheck está en verde, y eso no está verificado.** La rama no se publicó (el plan lo prohíbe), así que GitHub nunca ejecutó esos pasos. Solo pasaron en local con los binarios de la máquina. El checksum `SHA256` de shellcheck 0.11.0 (`ci.yml:36`) tampoco se ha comprobado contra la descarga real; si está mal, la CI se rompe en la primera corrida.
   - **Corrección:** reescribir la línea como `ci: verde en local (suite, typecheck, lint, build portable, contrato de Coolify, bats, shellcheck); la primera corrida en GitHub de los pasos bats y shellcheck queda pendiente hasta publicar la rama`, y dejar el checksum confirmado en esa primera corrida.

**Observaciones (no bloquean)**
- Limitar a veinte resultados sin avisar puede hacer creer que un cliente no existe. Convendría mostrar "mostrando 20 de N; afine la búsqueda".
- El límite no protege contra la enumeración: `/api/workshop` ya envía todo el estado al navegador. El plan lo asume como medida declarativa, pero `docs/PRIVACIDAD.md` no debería sugerir que impide enumerar.
- En `app/globals.css`, la regla `.privacidad` está en la `<section>` y en el `<ul>`, así que pisa el padding izquierdo de `.pad` en esa sección.

VEREDICTO: CAMBIOS
