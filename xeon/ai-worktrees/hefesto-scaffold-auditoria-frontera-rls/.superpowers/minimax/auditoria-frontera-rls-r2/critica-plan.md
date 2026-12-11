Terminé de contrastar el plan con el código. Casi todo lo que afirma coincide con el repo. Quedan dos objeciones, ninguna de fondo:

- **Coincide:** `AppServiceProvider.php:282-307`, `routes/web.php:74-82`, `routes/api.php:25-32,34-38,68-78`, `bootstrap/app.php:144-146`, `AdminPanelProvider.php:211-212,241-242`, `.ai/rules/middleware-del-panel.md:23-26` y `001_init.sql:50-65`.
- **El test congelado está como dice el plan:** `tests/Feature/FronteraVpnDelBackofficeTest.php:87,94-95` todavía no tiene `memo.route`. La Tarea 0 copia exactamente lo que hace `MfaProtegeAccionesTest.php:132,147`.
- **Subidas y previsualización:** `FileUploadController` y `FilePreviewController` de Livewire implementan `HasMiddleware`, así que el candado ve su middleware y la frontera corre antes del 401 por firma.
- **Descargas de Filament:** `vendor/filament/actions/routes/web.php:9-18` usa el grupo `filament.actions`, y el candado del recorrido de rutas exige esas dos rutas, así que un `prepend` que no actúe falla en CI.
- **Consola del preset:** la expresión regular del candado calza con `presets/inertia-react/archivos/routes/consola.php:158-172`, y el primer elemento queda bien si el comentario va encima de `->middleware([`.
- **RLS:** el test hace lo que debe. El `sistema` del CI es superusuario, así que la carga inicial pasa aunque las tablas tengan `force row level security`. El rojo de hoy en el update del ex miembro es un error de `with check`, no un 0, y el test lo cuenta como rojo.
- **`ci-github.sh`:** existe y acepta `--repo`.

## Objeciones

1. **El candado de todas las rutas también corre en el proyecto generado, y el plan no lo dice.** `generador.yml:258-263` corre Pest completo en el proyecto `inertia-react` generado en cada push a develop o main. Ese proyecto lleva `tests/Feature/FronteraVpnDelBackofficeTest.php`, y su recorrido de rutas va a revisar `consola.escritorio` y `consola.eventos`. Así, el candado de la Tarea 1 depende de la Tarea 2 en un entorno que el PR no prueba: en el PR se genera `astro-react` (`generador.yml:171-174`). El plan solo deja pendiente `ConsolaSoloPorVpnTest`.
   **Corrección:**
   - En «Verificación final», punto 5, después de «Queda PENDIENTE, no cumplida», agregar: «También queda pendiente la corrida de `FronteraVpnDelBackofficeTest` dentro del proyecto `inertia-react` generado (`generador.yml`, paso «Pest del proyecto generado», tras el push a develop). Su recorrido de rutas incluye `/consola` y `/consola/eventos`, y con `--with-rust-wasm --with-go-gateway --with-polars` podría ver rutas que el scaffold no tiene. Si ahí lista una ruta sin frontera, no se exceptúa: se abre una tarea nueva.»
   - En la viñeta de la Tarea 2 en `CHANGELOG.md`, agregar: «el candado de rutas de la Tarea 1 también la exige en el proyecto generado».

2. **La lista de archivos dice «nuevo» para dos tests que ya están en el repo y no se pueden tocar.** La Tarea 1 (línea 298) y la Tarea 3 (línea 843) presentan `tests/Feature/FronteraVpnDelBackofficeTest.php` y `tests/Generador/RlsDelMvpSupabaseTest.php` como «(nuevo, el de abajo)». En la ronda 2 los dos ya están en commits anteriores (`6bf2f70a` y `74023480`), y «Reglas para el constructor» prohíbe recrearlos. Un implementador que siga el texto al pie de la letra puede sobrescribirlos, y con eso pierde la edición de la Tarea 0 si esta no coincide byte a byte.
   **Corrección:** reemplazar en las dos líneas «(nuevo, el de abajo)» por «(ya commiteado en la ronda 1; NO se crea ni se edita salvo la Tarea 0; el bloque de abajo es la referencia del `diff` de congelado)».

CRITICA: OBJECIONES
