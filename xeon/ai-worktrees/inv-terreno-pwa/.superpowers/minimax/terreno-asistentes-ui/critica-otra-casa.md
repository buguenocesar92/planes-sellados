# Crítica de otra casa — terreno-asistentes-ui (ronda 13)

- Cuenta: agy cuenta 1 (~/.gemini de César), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity / Gemini (agy por defecto (agy1.sh)), ARQ_GEMINI_MUNI=1 — no Claude
- Fecha: 2026-12-07 07:03 -0300
- Plan criticado: sha256 d1e341b3c89248a8

revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T06:55:59-03:00 contexto: git archive HEAD 60c3f97 + .superpowers/minimax/terreno-asistentes-ui/plan.md
---
1. **[FONDO] Los `beforeEach` de los E2E agotan el limitador `throttle:api-inventario-escritura` (30/min) y fallarán con 429** (`plan.md:640-646, 671-675`).
   - En [api.php](file:///home/cesar/.cache/agy1.MMXpXA/routes/api.php#L119-L122), tanto `PUT /api/v1/direccion-de-trabajo` como `DELETE /api/v1/direccion-de-trabajo` comparten `throttle:api-inventario-escritura` con `POST /api/v1/activos` y `POST /api/v1/activos/{codigo}/verificar` ([api.php](file:///home/cesar/.cache/agy1.MMXpXA/routes/api.php#L126-L132)), cuyo tope es `30` peticiones por minuto por cuenta ([inventario.php](file:///home/cesar/.cache/agy1.MMXpXA/config/inventario.php#L152); [api.php](file:///home/cesar/.cache/agy1.MMXpXA/routes/api.php#L82-L90)). Todos los specs E2E corren en serie bajo la misma sesión (`workers: 1`, [playwright.config.ts](file:///home/cesar/.cache/agy1.MMXpXA/e2e/playwright.config.ts#L11-L12)). Llamar en cada `beforeEach` a `fijarDireccion(request, await direccionParaPruebas(request, …))` (que hace `DELETE` + `PUT`, es decir, 2 escrituras antes del test) en todos los casos `dark`/`light` de `terreno-asistentes.spec.ts` más los 5 tests de [terreno-inventario.spec.ts](file:///home/cesar/.cache/agy1.MMXpXA/e2e/tests/terreno-inventario.spec.ts) y los 5 de [terreno-checklist.spec.ts](file:///home/cesar/.cache/agy1.MMXpXA/e2e/tests/terreno-checklist.spec.ts) supera las 30 escrituras/minuto y hace fallar `expect(respuesta.status()).toBe(204)` con `429`.
   - **Corrección exacta:** Resolver el `direccionId` una sola vez en `beforeAll` por bloque `describe` (en vez de llamar a `direccionParaPruebas` en cada `beforeEach`), y en `fijarDireccion`/`olvidarDireccion` consultar primero `GET /api/v1/bootstrap` (límite de lectura: 120/min) o recordar el estado actual de la sesión para omitir el `PUT`/`DELETE` cuando la dirección de trabajo ya coincide.

2. **[FONDO] El código literal del paso 4 de `Checklist.tsx` deja `ocupado` en `false` durante `enviarAhora()` y puede trabarlo en `true` al usar un `useRef` en el render** (`plan.md:525-587`).
   - En `plan.md:527-533, 586`, `ocupado` es `quiereCerrar || cerrandoAhora.current`. Mientras `await ck.enviarAhora()` (`plan.md:531`) está en vuelo, ambos son `false`, así que el botón «Enviar la revisión» sigue habilitado y admite doble clic. Además, en `plan.md:579`, `cerrandoAhora.current = false` no dispara re-render: si `ck.cerrar(enCola)` devuelve `null` conservando el mismo `ck.error` previo (p. ej. segundo intento sin señal) o si lanza una excepción, el botón queda trabado en `ocupado: true`.
   - **Corrección exacta:** Usar estado `const [enviando, setEnviando] = useState(false)` para `ocupado: enviando` (manteniendo el `ref` solo como candado síncrono de reentrada): fijar `setEnviando(true)` al inicio de `alEnviarLaRevision` antes de `await ck.enviarAhora()`, y `setEnviando(false)` en el `catch` de `alEnviarLaRevision`, en los retornos tempranos del `useEffect` (`ck.porEnviar > 0`, `userId === null`) y en el `finally` de la IIFE de cierre.

3. **[FONDO] En `Checklist.tsx`, el borrador de una sala se aplica por error a otra sala del mismo departamento** (`plan.md:304-305, 593-603`).
   - `plan.md:304-305` define el `validar` de Sala solo comprobando que `recintoId` esté en `bootstrap.recintos`. Si la persona abre `/terreno/auditorias/10` (Sala A), avanza al paso 3 con sobrantes y luego abre `/terreno/auditorias/20` (Sala B del mismo departamento), `10` sigue estando en `bootstrap.recintos`, así que el borrador de la Sala A pasa la validación y muestra el paso 3 con los `sobrantes` y `ultimo` de la Sala A sobre el checklist de la Sala B.
   - **Corrección exacta:** Cuando `checklist !== null`, exigir en `validar` que `datos.recintoId === checklist.recinto.id`; si no coincide, descartar el borrador y volver al estado inicial (`paso: 2, recintoId: checklist.recinto.id, ultimo: null, sobrantes: []`). Añadir el test correspondiente en [Checklist.test.tsx](file:///home/cesar/.cache/agy1.MMXpXA/resources/js/terreno/pages/Terreno/Inventario/Checklist.test.tsx).

4. **[FONDO] En `Checklist.tsx` abierto en `/terreno/auditorias/{recinto}` con `sin_elegir`, elegir otro departamento deja la pantalla en un 422 permanente** (`plan.md:320-321, 340-341, 486-499`).
   - En [ChecklistDeSalaController.php](file:///home/cesar/.cache/agy1.MMXpXA/app/Http/Controllers/Terreno/ChecklistDeSalaController.php#L38-L41), si `DireccionDeTrabajo::de($usuario)` es `null` (`sin_elegir`), `/terreno/auditorias/10` (de Dirección A) carga con `checklist !== null` y antepone `<PasoDepartamento>`. Si la persona elige Dirección B, `dir.puedeEscribir` pasa a `true`, el hijo con `key={recinto.id}` se monta y llama a `ck.empezar()` (`POST /api/v1/auditorias` con `recinto_id: 10`), que falla con 422 (`plan.md:54`) y deja la pantalla atascada en «Reintentar» porque el prop `checklist` sigue siendo de Dirección A.
   - **Corrección exacta:** En `Checklist.tsx`, cuando `checklist !== null` y tras elegir departamento `dir.direccionId !== checklist.direccion.id`, limpiar el borrador y redirigir con `router.visit(ruta('terreno.auditorias.asistente'))` al paso 1 (elegir una sala de la dirección nueva).

5. **[FONDO] En `Escanear.tsx` paso 1, `tipo === 'activo' && enIndice` con señal no especifica el caso `consultarActivo(codigo) === null` (404)** (`plan.md:384-386`).
   - `plan.md:384-386` solo contempla llenar la tarjeta o, si lanza error, avanzar al paso 2 mostrando únicamente el código. Si el índice local está desactualizado (activo dado de baja o trasladado a otro departamento), `consultarActivo(codigo)` devuelve `null` por 404 (`plan.md:135`), no lanza; avanzar al paso 2 con solo el código violaría la regla de no avanzar en activos ajenos/inexistentes y fallaría recién al confirmar.
   - **Corrección exacta:** Especificar que en `tipo === 'activo' && enIndice` con señal, si `consultarActivo(codigo)` devuelve `null` se muestra el texto «Ajeno» sin avanzar al paso 2, y solo si lanza excepción de red/5xx se avanza al paso 2 con el código solo. Cubrirlo con un test en `Escanear.test.tsx`.

6. **[FONDO] En `PasoDepartamento.tsx`, si `elegir(id)` devuelve `'bloqueada'` mientras `cola.pendientes` todavía es `0`, se pinta «Tienes 0 registros esperando señal»** (`plan.md:46, 310, 315-317, 324-325`).
   - `plan.md:310` reconoce que `cola.pendientes` puede ir atrasado respecto de `contarMutaciones` y `elegir(id)` devuelve solo `'bloqueada'` sin conteo (`plan.md:46`), pero `plan.md:324-325` manda renderizar el mismo texto con `N` (`plan.md:316`).
   - **Corrección exacta:** Especificar que cuando el bloqueo llega por `'bloqueada'` y `pendientes <= 0`, el mensaje se muestre sin el número (`«Tienes registros esperando señal. Cuando se envíen podrás cambiar de departamento.»`), y con el número solo cuando `pendientes > 0`.

7. **[FONDO] En `Inicio.tsx`, la lectura de `localStorage` para `bienvenidaInicial` no lleva `try/catch`** (`plan.md:210-211`).
   - A diferencia de `CascaraTerreno` (`plan.md:195-197`), `Bienvenida` (`plan.md:204`) y `borrador.ts` (`plan.md:292, 301`), `Inicio.tsx` solo indica `bienvenidaInicial = falta la clave`. En modo privado estricto (`SecurityError` al leer `localStorage`), `/terreno` fallaría al renderizar.
   - **Corrección exacta:** Leer `localStorage.getItem('terreno.bienvenida.vista')` dentro de `try/catch` en `Inicio.tsx`, devolviendo `bienvenidaInicial = false` en caso de error para no abrir el diálogo en cada carga sin poder persistir el cierre.

8. **[FORMA] En `terreno.css`, faltan los valores concretos (o la fuente exacta) de `--gob-stripe-1..7` y su relación con `muni-ui.css`** (`plan.md:178-180`).
   - [terreno.css](file:///home/cesar/.cache/agy1.MMXpXA/resources/css/terreno.css#L40) ya importa `muni-ui.css`, que según [sitio.css](file:///home/cesar/.cache/agy1.MMXpXA/resources/css/sitio.css#L14) ya define `.gob-stripe`. El plan da los hex de `--gob-petroleo` y `--gob-on-petroleo`, pero no los 7 colores de `--gob-stripe-1..7` ni si sobreescriben o reutilizan `.gob-stripe` de `muni-ui.css`.
   - **Corrección exacta:** Indicar explícitamente si los 7 colores se copian literales de `diseno/Main.dc.html` (o listarlos en el plan) y aclarar que `.gob-stripe` en `terreno.css` sobreescribe la clase de `muni-ui.css`.

9. **[FORMA] En `Escanear.tsx` paso 3 no se especifica qué hace el botón «Atrás»** (`plan.md:404-416`).
   - El plan define «Atrás» en el paso 2 (`plan.md:400`, vuelve al 1) y en el paso 4 (`plan.md:416`, vuelve al 3), pero omite el del paso 3; si volviera al paso 2, pulsar «Sí, es este» de nuevo generaría otro `uuidV4()` y enviaría una verificación duplicada.
   - **Corrección exacta:** Explicitar el destino de «Atrás» en el paso 3 (p. ej., vuelve al paso 1 limpiando la lectura actual, o vuelve al paso 2 sin reenviar si ese código ya fue verificado).

CRITICA: OBJECIONES
--- rc=0
