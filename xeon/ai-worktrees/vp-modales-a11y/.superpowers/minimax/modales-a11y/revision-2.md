## Revisión ronda 2: modales-a11y

**Contra el plan**
- **Tareas 1 a 4:** el diff coincide línea a línea con los cambios exactos del plan en `PanelDialogo.jsx`, `Dashboard.jsx`, `GestionFerias.jsx` y `GestionPuestos.jsx`:
  - las clases CSS no cambian;
  - los títulos tienen los ids pedidos;
  - `onCerrar` usa el mismo manejador que la X de cada modal;
  - `aria-label="Cerrar Verificar Pagos"` y `aria-label="Cerrar exportación"` siguen igual;
  - `if (!isOpen) return null;` sigue antes del panel en `ListaPreciosModal`.
- **Tests de aceptación:** los cuatro tests nuevos y la ayuda `app/tests/helpers/dialogo.js` son copia literal del plan. Prueban comportamiento real: rol y nombre, foco atrapado en los dos sentidos, Esc cierra, el foco vuelve al disparador y la pila de diálogos queda vacía. El de `ListaPreciosModal` lee la fuente, como pide el plan, porque ese componente no se puede abrir montando la pantalla.
- **Rojo y verde por tarea:** `verificacion.txt` trae los ocho bloques con los comandos del plan. Los rojos dan los errores esperados (`Failed to resolve import`, 5 fallos `Unable to find role="dialog"`…) y los verdes salen con exit 0.
- **Verificación final:**
  - `npm run test:unit`: la primera corrida salió con exit 1 (lo que marcó la revisión 1). Se repitió con el mismo comando después del merge de las 17:09:39 y pasó: 552 archivos y 6140 tests, exit 0.
  - `npm run build`: exit 0.
  - `red-team-fuzzer`: 0 hallazgos ALTO y 0 MEDIO.
  - `universal-pattern-detector`: exit 0, en las líneas revisadas solo hay hallazgos BAJO heredados.
  - `git diff --stat -- app/src`: solo muestra los cuatro archivos previstos (69 líneas añadidas, 38 quitadas).
- **Seguridad:** el cambio solo añade atributos ARIA y un envoltorio de UI. No hay entradas nuevas, ni URLs, ni secretos, ni permisos, así que no hay vector de inyección, IDOR ni SSRF.

**Fuera de alcance, sin bloquear:** el diff incluye un cambio a `app/tests/unit/gestionFormulariosFaltantes.test.jsx`, que es un test preexistente. Entró por el merge de la rama aparte `bugfix/claude-test-fecha-formularios-20261127`, en el commit 4a703f87 de César. El test había empezado a fallar porque su fecha de cierre de prueba (27-nov 13:00) ya pasó con el reloj real. Ese commit fija el reloj (solo `Date`) y agrega un test que comprueba a propósito el bloqueo por plazo vencido. Está justificado, no toca la lógica de la app y es lo que dejó verde `test:unit`. Lo dejo anotado para la integración: ese commit llega a `main` junto con esta rama.

No quedan ítems pendientes de la revisión 1.

VEREDICTO: APROBADO
