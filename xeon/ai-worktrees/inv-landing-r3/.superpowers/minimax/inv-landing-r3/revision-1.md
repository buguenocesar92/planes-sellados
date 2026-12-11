La revisión está hecha: tanto la Tarea 1 de r3 como la construcción completa de r2 cumplen el plan, y no encontré nada que bloquee.

**Tarea 1 (r3)**
- `tests/Feature/Sitio/PortadaDisenoAprobadoTest.php:111-114` tiene exactamente el comentario de 3 líneas y la aserción `toMatch('/^v0\.(23\.[1-9]|24\.)/')` que pide el plan. Acepta 0.23.1 en adelante y 0.24.x, y rechaza 0.23.0.
- El bucle de los 8 componentes quedó igual.
- El commit `6d511b9` solo toca ese archivo, con mensaje en español y sin atribución a una IA.

**Verificación**
- En `verificacion.txt`, los comandos de las Tareas 1 y 2 son los del plan, byte a byte, y los dos salen con código 0: 44 tests verdes en `tests/Feature/Sitio`, el build bien, Pint pasa y PHPStan sin errores.
- Lo que dice esa salida cuadra con el diff: los 8 casos de `PortadaDisenoAprobadoTest` y los cambios de texto esperado en `PortadaTest` y `DireccionCanonicaTest`.
- Los dos escáneres de cierre salen con 0.
- Faltan las capturas 1440/390 en claro y oscuro y el CI en GitHub, que el plan deja a cargo del arquitecto.

**r2 contra su plan (sigue vigente salvo lo del kit)**
- **Contenido:** los textos de `config/sitio.php` son los exactos: el claim, la bajada, el antetítulo, las 6 tarjetas, los 3 pasos y el bloque de acceso.
- **Componentes del kit:**
  - Se usan `skip-link`, `gob-stripe`, `gob-escudo`, `button`, `card`, `badge`, `page-header` y `timeline`.
  - No se usa `gob-footer`.
  - No usar `gob-bar` en la cabecera y usar `timeline` en vez de `stepper` son excepciones que el plan permitía, y el porqué está tanto en el código como en el commit.
- **Pie:** el contacto sale solo de `sitio.entidad`. Cada dato vacío se omite entero y la salida va escapada con `{{ }}`. El enlace «Acceso para el personal» apunta a `#acceso`, como pide el plan.
- **Sin JavaScript:** no hay `<script>` salvo el JSON-LD ni hay Alpine, y el test lo vigila. Los enlaces internos son relativos con `route(..., false)`.
- **Estilos:** no hay hex en las vistas. Los tokens `--muni-*` están mapeados a `--sitio-*` en claro y en oscuro. El foco mide 3 px y lleva un halo para el contraste. Los `!important` están justificados por los `style` en línea del kit. Hay regla para `prefers-reduced-motion` y área táctil de 44 px.
- **Producción:**
  - El `@import` del CSS del kit sale de `vendor/`, y es seguro porque la etapa `assets` del `Dockerfile` (línea 148) copia `vendor/` antes de compilar.
  - La fuente `@fontsource-variable/dm-sans` está en `dependencies`, así que entra en la imagen aunque el build use `--omit=dev`.
  - El escudo `/vendor/muni-ui/logo-graneros.png` existe en `public/`.
- **Seguridad:** no hay superficie nueva de inyección, IDOR ni SSRF, y no hay secretos en el código.
- **Tests:** el test se endureció un poco respecto del plan. `strpos($html, $texto, $pos + 1)` mide el orden de las secciones y no la primera vez que aparece «Cómo funciona» en la barra. `Livewire::flushState()` evita falsos rojos según el orden de los tests. Ninguna aserción se relajó.

**Observaciones que no bloquean**
1. En `package-lock.json:3` cambió `"name"` de `"deps-al-dia"` a `"inv-landing"`. Es un efecto de haber corrido npm en un directorio con otro nombre y no afecta nada. Si se quiere un diff limpio, basta con devolverlo a `"deps-al-dia"` en una ronda futura.
2. En `.ai/rules/sitio-publico.md:47` la regla sigue diciendo «`:focus-visible` de 2 px», pero el diseño aprobado y el e2e ahora usan 3 px. Conviene actualizar ese texto en otro cambio; queda fuera del alcance de esta ronda.

VEREDICTO: APROBADO
