# venta-puestos — vp-panel-formularios (pantalla «Formularios» del panel)

Rama `feature/claude-panel-formularios-20261107` · worktree `~/Dev/muni/.worktrees/vp-panel-formularios-20261107`
· base `78f94e7` · plan `.superpowers/minimax/vp-panel-formularios/plan.md` (sellado, v1).

**Revisión del arquitecto: APROBADO** (Claude, ronda 3, salida 0; la ronda 2 pidió CAMBIOS y se corrigió).

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | Alcance `FORMULARIOS` en `apiAuth` (siempre Sanctum) y cliente `formulariosCliente.js` | `5306aa1` |
| 2 | Modelo puro `formularioConfig.js` (preguntas, comunas, ventana, payload) | `1adf16e` |
| 3 | Constructor de preguntas y selector de comunas, operables solo con teclado | `e60387f` |
| 4 | Editor de formulario: crear y configurar, con plazo, cupo y comunas | `16908b7` |
| 5 | Pantalla «Formularios», vinculación a feria, página y entrada en el menú | `999f6f0` |
| corrección | Una vinculación `fallida` se avisa como error y los conflictos van en la región viva | `b408253` |
| corrección | Los errores 422 por campo llegan a su control y ninguno se pierde en silencio | `acad789` |
| refactor | Los errores que ningún control muestra, como función pura en `erroresFormulario.js` | `9257fb1`, `518a752` |

El navegador no escribe nada: todo pasa por la API municipal (`api-formularios-admin`), que valida con
`ConfiguracionFormulario` y escribe con la cuenta de servicio.

## Verificación (en `verificacion.txt`, etiqueta de tarea `6`)

- Suite unitaria de la app: **2871 en verde** (267 archivos), 1 saltada. Funciones: **166 en verde**.
- Reglas de Firestore: `comparar-reglas.sh` → `IDENTICAS` (59 archivos, 934 reglas, 0 fallos).
- Build: `dist/formularios/index.html` generado. Sin `console.*` en los archivos nuevos.
- `red-team-fuzzer`: 0 ALTO / 0 MEDIO. `universal-pattern-detector --with-semgrep`: 0 ALTO / 0 MEDIO,
  103 BAJOS (sin hallazgos nuevos en los archivos de la tarea).
- Rutas protegidas sin diff contra la base: `app/firestore.rules`, `app/functions/`, tests de `apiAuth`.
- Verificación visual en vivo (`/tmp/claude-1000/vp-panel-visual/`): 19 capturas en escritorio (1280×800)
  y móvil (390×844), claro y oscuro, con el editor abierto y el foco visible; recorrido completo con Tab
  por el constructor; y el estado de error de una opción vacía con el foco en ella.

## Notas

- El panel no tiene paleta oscura por diseño (`tailwind.config.mjs`): con `data-modo="oscuro"` la página
  se ve idéntica. Eso se comprobó con una sonda con clases `dark:`, que sí cambia de color.
- Fuera de alcance, según el plan: la API, el render del formulario público, las reglas de Firestore y
  borrar formularios.
