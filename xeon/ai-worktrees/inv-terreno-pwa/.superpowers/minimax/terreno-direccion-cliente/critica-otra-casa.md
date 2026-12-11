# Crítica de otra casa — terreno-direccion-cliente (ronda 13)

- Cuenta: agy cuenta 1 (~/.gemini de César), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity / Gemini (agy por defecto (agy1.sh)), ARQ_GEMINI_MUNI=1 — no Claude
- Fecha: 2026-12-07 06:53 -0300
- Plan criticado: sha256 a7500d5621838e0a

revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T06:48:19-03:00 contexto: git archive HEAD 60c3f97 + .superpowers/minimax/terreno-direccion-cliente/plan.md
---
1. **[FONDO] Ciclo `online → offline → online` vacía la cola sin reconfirmar el bootstrap ni resincronizar `direccion_de_trabajo` (rompe la precondición 2).**
   - **Evidencia:** [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L382-L383), [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L636-L653) (`alVolver`/`alIrse`), [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L796) (test E11), [useInventarioLocal.ts](file:///home/cesar/.cache/agy1.mFifSz/resources/js/terreno/hooks/useInventarioLocal.ts#L64-L141) y [useColaInventario.ts](file:///home/cesar/.cache/agy1.mFifSz/resources/js/terreno/hooks/useColaInventario.ts#L353-L357).
   - **Problema:** `useInventarioLocal` no escucha `offline`, así que si la pantalla abrió con señal (`local.confirmado === true`, estado `lista`), pierde red (`alIrse` solo hace `setEnLinea(false)`), la persona encola mutaciones offline y luego vuelve la señal (`online`):
     - `local.confirmado` sigue en `true`, por lo que `puedeSincronizar` nunca pasó a `false`.
     - En `alVolver`, `bloqueo !== null || !local.confirmado` es `false` → no se llama a `reintentar()` ni se re-descarga el bootstrap.
     - En paralelo, `alVolverLaRed` de `useColaInventario` ve `puedeSincronizarRef.current === true` y manda la cola inmediatamente; si la sesión venció o perdió `direccion_de_trabajo` mientras estuvo sin red, las mutaciones pueden perderse con 404.
     - El test de E11 en [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L796) oculta el fallo porque solo comprueba `puedeSincronizar` false «si no estaba confirmado».
   - **Corrección exacta:** En `useDireccionDeTrabajo.ts`, agregar `const [requiereReconfirmar, setRequiereReconfirmar] = useState(false)`:
     - En `alIrse` (`offline`): `setEnLinea(false); setRequiereReconfirmar(true);`.
     - Calcular `const confirmadoEfectivo = local.confirmado && !requiereReconfirmar;` y usarlo en `decidirDireccion`, `puedeSincronizar` y `alVolver` (`bloqueo !== null || !confirmadoEfectivo`).
     - En `recargarYComprobar`: si `nuevo !== null`, ejecutar `setRequiereReconfirmar(false)`.
     - Así, mientras está offline D8 no se activa (`enLinea === false`) y D11 mantiene `lista` (`puedeEscribir: true`), pero `puedeSincronizar` es `false`; al volver `online`, `alVolver` ejecuta `reintentar()` y la cola espera confirmación.
     - Ampliar el test de E10/E11 para cubrir `lista` con `confirmado: true` → `offline` (`estado.tipo === 'lista'` y `puedeSincronizar === false`) → `online` (dispara `recargar()` antes de volver a `puedeSincronizar === true`).

2. **[FONDO] `intentados` en `useDireccionDeTrabajo.ts` nunca se limpia tras una resincronización o elección exitosa y puede dejar el hook atascado en `resincronizar`.**
   - **Evidencia:** [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L493), [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L590-L596), [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L608-L612) y [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L687).
   - **Problema:** `intentados.current` solo se limpia en `reintentar()` ([plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L631)). Si un par (por ejemplo `5|null` o `7|5`) ya se intentó y resolvió bien, y más adelante en la misma instancia del hook vuelve a aparecer el mismo par (p. ej. nueva pérdida de sesión o cambio de ida y vuelta), `decidirDireccion` devuelve `resincronizar`, pero el efecto E4 retorna en `if (intentados.current.has(par))` sin enviar `PUT` ni marcar `bloqueo`, dejando `puedeEscribir` y `puedeSincronizar` en `false` indefinidamente.
   - **Corrección exacta:** Ejecutar `intentados.current.clear()` cuando `recargarYComprobar` confirma la recarga con éxito (`nuevo !== null` y coincide con `esperada` si `esperada !== null`), y eliminar `intentados.current.add(...)` de E14 (ver objeción 3).

3. **[FONDO] Condiciones de carrera en `elegir()` / E4 (`resincronizar`) y estado transitorio `resincronizar` durante `guardarSinFallar`.**
   - **Evidencia:** [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L585-L626) (E4–E6) y [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L656-L694) (E12–E15).
   - **Problema:**
     - `elegir(id)` no comprueba ni toma `enCurso.current`. Si se llama mientras E4 tiene un `PUT` en vuelo, o si se invoca `elegir()` dos veces concurrentes, corren dos `PUT` y dos `recargar()` en paralelo: el segundo `recargar()` hace que el primero resuelva `null` ([plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L268)), provocando que el primer `recargarYComprobar` ejecute `setBloqueo('fallo')` sobre una segunda elección que sí tuvo éxito. Además, en E4 `enCurso.current` se libera en la línea 602 antes de terminar `recargarYComprobar`.
     - En E14 ([plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L685-L689)), `setLocalId(id)` y `setBloqueo(null)` ocurren antes de `await guardarSinFallar(...)`, pero `setEsperando(true)` recién ocurre después dentro de `recargarYComprobar(id)`. Durante ese `await`, el hook renderiza en `resincronizar` con el bootstrap viejo; si `servidor` cambió mientras el `PUT` estaba en vuelo, el par agregado a `intentados` en la línea 687 queda desfasado y E4 dispara un segundo `PUT`. Lo mismo aplica a E5 ([plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L610-L612)).
   - **Corrección exacta:**
     - Proteger `elegir(id)` con `enCurso.current` (si `enCurso.current` es `true`, retornar `'bloqueada'` o `'error'` sin llamar a la API; si no, marcar `enCurso.current = true` y liberarlo en un `finally` al concluir `recargarYComprobar`), y en E4 liberar `enCurso.current = false` en un `finally` al finalizar todo el bloque (incluyendo `recargarYComprobar`).
     - Llamar `setEsperando(true)` sincrónicamente junto con `setLocalId(id)` / `setBloqueo(null)` **antes** de `await guardarSinFallar(...)` en E5, E6 y E14, de modo que D6 mantenga `estado.tipo === 'cargando'` durante todo el guardado y la recarga sin pasar por `resincronizar` ni necesitar `intentados.current.add(...)` en E14.
     - Agregar en `useDireccionDeTrabajo.test.ts` un caso que verifique que un `elegir` mientras otro `elegir` o E4 está en vuelo no dispara un segundo `PUT` ni deja el hook en `fallo`.

4. **[FONDO] `useInventarioLocal.ts` sobrescribe el `bootstrap` en memoria con `null` al llamar `recargar()` si IndexedDB no tiene copia (y contradice su propio test).**
   - **Evidencia:** [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L179), [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L221), [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L236-L238), [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L312-L315) y [useInventarioLocal.test.ts](file:///home/cesar/.cache/agy1.mFifSz/resources/js/terreno/hooks/useInventarioLocal.test.ts#L11-L19).
   - **Problema:** En cada `recargar()`, el efecto lee IndexedDB (`let actual = bootstrapGuardado(await leerSinFallar(userId, 'bootstrap'))`) y llama `aplicar(false)` (`setBootstrap(actual)`). Si IndexedDB no está disponible (modo privado estricto), si falló `guardarEstado` en la primera descarga, o en `useInventarioLocal.test.ts` (donde `guardarEstado` es un mock no-op y `leerEstado` devuelve `null`), `actual` es `null` y `aplicar(false)` borra el `bootstrap` válido que ya estaba en memoria — contradiciendo directamente el criterio del test «recarga en vuelo» («`bootstrap` sigue siendo el anterior (no pasa a null)») y perdiendo el bootstrap si la recarga falla.
   - **Corrección exacta:** En `useInventarioLocal.ts`, guardar `const vigenteUsuario = useRef<number | null>(null)` junto a `vigente`, limpiarlo cuando `userId === null` y en la línea 179 hacer:
     ```ts
     const desdeDisco = bootstrapGuardado(await leerSinFallar(userId, 'bootstrap'));
     let actual = desdeDisco ?? (vigenteUsuario.current === userId ? vigente.current : null);
     ```
     actualizando `vigenteUsuario.current = userId` en `aplicar`. En el test «recarga en vuelo», dejar `leerEstado` devolviendo `null` para verificar que realmente preserva el bootstrap en memoria.

5. **[FORMA] El `--rojo` de la Tarea 1 fallará por exportación inexistente en `apiInventario.ts`, no por aserción.**
   - **Evidencia:** [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L103-L105), [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L301-L305), [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L342) y [apiInventario.ts](file:///home/cesar/.cache/agy1.mFifSz/resources/js/terreno/lib/inventario/apiInventario.ts#L237-L241).
   - **Problema:** El plan exige que `--rojo` falle «por aserción, no por sintaxis ni por el import de un archivo inexistente», y en la Tarea 2 ([plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L817-L820)) especifica crear stubs mínimos, pero omite ese paso en la Tarea 1. Sin exportar un stub de `fijarDireccionDeTrabajo` en `apiInventario.ts`, `apiInventario.test.ts` fallará al resolver el import antes de ejecutar las pruebas.
   - **Corrección exacta:** Añadir en la verificación de la Tarea 1 la instrucción de declarar el stub `export async function fijarDireccionDeTrabajo(): Promise<'ok' | 'no_existe' | 'prohibido' | 'sin_senal' | 'error'> { throw new Error('sin implementar'); }` en `apiInventario.ts` antes de registrar el `--rojo`.

6. **[FORMA] El test de `content-type: text/html` en `fijarDireccionDeTrabajo` puede pasar aunque nunca se llame a `llegaComoPagina`.**
   - **Evidencia:** [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L124-L125) y [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L305).
   - **Problema:** Como cualquier status distinto de `204` ya devuelve `'error'`, si el test mockea `{ status: 200, headers: { 'content-type': 'text/html' } }`, pasará incluso si el código omite `llegaComoPagina(respuesta)`.
   - **Corrección exacta:** Especificar en la línea 305 que el caso de `content-type: text/html` pruebe con `status: 204` (para garantizar que `llegaComoPagina` se evalúa antes de aceptar 204), además de `status: 200` con `text/html` (redirección a login).

7. **[FORMA] Faltan los `export` explícitos en los tipos de `direccionDeTrabajo.ts` (sección 2.1).**
   - **Evidencia:** [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L350-L355) y [plan.md](file:///home/cesar/.cache/agy1.mFifSz/.superpowers/minimax/terreno-direccion-cliente/plan.md#L452).
   - **Problema:** En 2.1 se listan `type TipoDireccion`, `type EstadoDireccion` y `type Entradas` sin `export`, pero 2.2 importa `type EstadoDireccion` desde `direccionDeTrabajo.ts` y `direccionDeTrabajo.test.ts` necesita `Entradas`.
   - **Corrección exacta:** Escribir `export type TipoDireccion`, `export type EstadoDireccion` y `export type Entradas` en la sección 2.1.

CRITICA: OBJECIONES
--- rc=0
