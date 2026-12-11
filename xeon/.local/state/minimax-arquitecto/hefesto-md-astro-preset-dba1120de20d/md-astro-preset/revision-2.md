**Revisión ronda 2 — md-astro-preset**

El diff lo confirma: el único ítem de la revisión 1 («Tarea 5 sin verificación en verde») está corregido. `verificacion.txt` ya trae las seis verificaciones de la Tarea 5 registradas como `tarea=5`, en serie y con exit 0:

- **Pest `tests/Generador`:** 645 passed, 1 risky. El risky es `CiDelNucleoTest`, que no es de este cambio.
- **PHPStan completo:** `[OK] No errors`.
- **red-team-fuzzer:** 0 ALTO, 0 MEDIO.
- **universal-pattern-detector:** sale 0, con solo 2 avisos BAJO de «método extenso».
- **Pint:** `passed`.
- **`git diff --stat 0473ce2 -- presets/astro-react tools/aplicar-frontend-astro-react.php generador | wc -l`:** devuelve `0`.

El caso `lento` corrió de verdad (32,65 s), no se saltó.

Contrasté el diff con el plan:

- **Tarea 1:** los cinco archivos de `presets/motor-declarativo/astro/frontend-astro/` y `CLAUDE-motor-astro.md` coinciden byte a byte con el contenido exacto del plan. En `packages/hefesto-astro-ui` solo se agregó la línea `license` en `package.json` y en `package-lock.json`. El test tiene los 7 casos del plan, y el rojo dio 7 fallos antes de la implementación.
- **Tarea 2:** `tools/aplicar-motor-en-astro.php` cumple el contrato:
  - Las constantes tienen los valores exactos.
  - El orden es el del plan: argumentos, origen, el propio scaffold, sin frontend sale 0, requisitos, validar los paquetes y los cuatro JSON, y recién después escribe (pasos 7 a 12).
  - Decodifica a objetos y escribe con el formato de `ArchivoJson`.
  - El presupuesto nunca baja.
  - No lanza procesos ni usa la red.
  - La validación extra que agregó, que `dependencies`, `scripts`, `packages`, `packages[""]` y `overrides` sean objetos JSON, refuerza «todo se valida antes de escribir». No cambia el alcance.

  El rojo dio 8 fallos y 1 verde, el candado, como pedía el plan; después 9 passed.
- **Tarea 3:** la operación nueva es la última y lleva `comprobarAstro()` con los mensajes del plan. La ficha pasa a 1.1.0 con el texto insertado en el lugar exacto. `requiere` e `incompatibleCon` no cambian. En `PresetMotorDeclarativoTest.php` solo aparecen las ediciones autorizadas (`:133`, ficha, título, lista de clases, `$operaciones[12]`, resumen, `$operaciones[11]`, `:433`).
- **Tarea 4:** el caso del grupo `lento` está igual al plan. Corrió y pasó: el archivo dio 8 passed.
- **Fuera de alcance:** no se tocó `presets/astro-react/`, `tools/aplicar-frontend-astro-react.php`, `generador/`, `core-rs/`, `schemas/` ni el código de los paquetes.
- **Seguridad:**
  - No hay credenciales en código. El `.npmrc` está validado: no lleva `_auth`, `token` ni `registry`.
  - La isla no tiene `style=`, `<script>`, `set:html` ni `dangerouslySetInnerHTML`.
  - Los envíos pasan por `safeRelativePath`, y el flujo no recibe un destino desde la página.
  - No hay vector de SSRF, inyección ni IDOR: el sitio es estático y la herramienta es una CLI local que solo recibe una ruta.
- **Estado:** `.env` en el worktree es una copia de `.env.example`, ignorada por git; sirve solo para que la suite no avise en cada test. `reporte.md` está escrito.

No encontré cambios pendientes.

VEREDICTO: APROBADO
