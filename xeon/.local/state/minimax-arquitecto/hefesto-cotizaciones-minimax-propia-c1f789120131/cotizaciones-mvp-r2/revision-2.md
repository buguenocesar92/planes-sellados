**Revisión ronda 2: cotizaciones-mvp-r2**

Las seis tareas están implementadas y casi todos los criterios se cumplen; quedan cinco puntos por corregir (lista abajo). Lo que comprobé contrastando el diff con `verificacion.txt`:

- **Tarea 1:** `ci.yml` instala bats 1.13.0 y shellcheck 0.11.0 con el SHA256 fijado y verificado con `sha256sum -c`, y no pide permisos de escritura. Están los dos scripts nuevos en `package.json`, las tres pruebas nuevas y la tabla del README.
- **Tarea 2:** `comoSeBusca()` es una función exportada, no existe ninguna interfaz `DescribeComoSeBusca`, el texto aparece en «Cotizaciones» con `aria-describedby` y la sección de privacidad está en Configuración.
- **Tarea 3:** `lib/buscador.ts` es una función pura, exige 3 caracteres y corta en 20. Las dos búsquedas pasan por ella y los avisos son visibles.
- **Tarea 4:** tokens `--hf-*`, las dos reglas `body` salen del token, la fila de cobros responde al teclado, el cajón tiene `role="dialog"` y se cierra con Esc.
- **Tarea 5:** prueba que liga la condición del workflow con el catálogo, más `docs/DESPLIEGUE.md`. Es coherente con `catalogo.yaml:29-30`.
- **Tarea 6:** la puerta bats ahora exige el código de rechazo 1 y la palabra `ERROR`, más estricto que el plan.
- **Verificaciones finales:** todas salen 0, y los tres escáneres no tienen hallazgos altos.

**Desvío aceptado:** el plan cita el sha256 `d87d5bfd…`, pero el guard aplicado tiene `233cd373…`. La evidencia (`verificacion.txt`, línea 232 en adelante) muestra que ese sha coincide con las dos copias de los kits de origen, que es lo que pedía el plan («copia del que ya está en los kits»), y `docs/TLS.md` lo documenta. El punto en rojo de la revisión 1 (`sha256sum`, salida 1) quedó corregido con las corridas siguientes.

1. **Falta la evidencia de las corridas en rojo (`.superpowers/minimax/cotizaciones-mvp-r2/verificacion.txt`, todo el archivo).** Cada tarea del plan exige un «Rojo: … → falla», pero todas las entradas tienen `rojo=0` y no hay ninguna `rojo=1`. El commit 1153462 afirma «sin el guard, las tres pruebas de BLOQUEA fallan», pero no hay registro de eso. **Corrección:** en un worktree temporal en `43537bc` con solo los archivos de prueba de cada tarea aplicados, correr `bash $S/verificar.sh cotizaciones-mvp-r2 <N> --rojo '<comando rojo del plan>'` para N=1..6:
   - T1: `node --test tests/ci.test.mjs`
   - T2: `node --test tests/privacidad.test.mjs`
   - T3: `node --test tests/buscador.test.mjs`
   - T4: `node --test tests/marca.test.mjs tests/teclado.test.mjs`
   - T5: `node --test tests/catalogo.test.mjs`
   - T6: `bats tests/tls_destino.bats`

   Cada una debe quedar anexada con salida ≠ 0.

2. **Retorno de foco incorrecto con capas anidadas (`app/page.tsx:18-38`, el `useEffect` con dependencias `[modal,selected]`).** Al abrir un formulario desde el cajón (por ejemplo «Registrar entrega»), la limpieza del efecto devuelve el foco a la fila del fondo, detrás de la capa. Al cerrar el formulario, el efecto se vuelve a ejecutar por el cajón y pone el foco en su primer control, no en el botón que abrió el formulario. Eso incumple el plan («devuelve el foco al elemento que lo tenía antes de abrir») y WCAG 2.4.3.
   - **Corrección:** separar el efecto en dos, cada uno con su propio `previo`: uno para el cajón con `[selected]` y otro para el formulario con `[modal]`, y que el del formulario devuelva el foco al botón que lo abrió. El manejador de `keydown` del cajón debe ignorar las teclas mientras `modal` esté abierto.
   - **Prueba:** agregar a `scripts/verificacion-visual.mjs` el caso «abrir el formulario desde el cajón, Esc, el foco vuelve al botón que lo abrió».

3. **`docs/PRIVACIDAD.md:59` afirma algo falso.** Dice «no hay … envío a terceros», pero `app/globals.css:1` hace `@import` de `fonts.googleapis.com`: el navegador del administrador envía su IP y el referer a Google. La verificación visual registra además ese error de consola. **Corrección:** quitar el `@import` de `app/globals.css:1`. Las fuentes ya tienen `system-ui` de respaldo y el CSP del servidor portable ya bloquea esa petición. Si se prefiere conservarlo, el documento debe declararlo como salida a un tercero. De paso, corregir «no sale a la exterior» por «no sale al exterior».

4. **`docs/PRIVACIDAD.md:67` contradice el propio vocabulario.** Llama «datos sensibles» a RUT, teléfono, correo y dirección, pero `lib/privacidad.ts` (`esSensible`) los clasifica como `identificacion` y `contacto`, que no son sensibles. Además, en `docs/PRIVACIDAD.md:33-34` y en `lib/privacidad.ts` (sistemas `clientes`, `cotizaciones` y `respaldo`) las notas libres se declaran `otro`, que `esSensible` marca como sensible, con base `contrato` y sin ninguna salvedad. **Corrección:**
   - Cambiar la frase a «Los datos de identificación y contacto que se guardan (RUT, teléfono, correo, dirección)…».
   - Agregar en el documento que las notas son texto libre clasificado como `otro` (sensible) y que no deben contener datos de salud, origen, creencias u otros sensibles.
   - Esa misma advertencia debe aparecer como ayuda junto al campo «Notas» del formulario de cliente en `app/page.tsx`.

5. **`scripts/verificacion-visual.mjs` está fuera de las listas de archivos del plan y tiene defectos.**
   - (a) La línea 148 tiene una palabra en cirílico («описido»): debe decir «descrito».
   - (b) La comprobación «contraste con prefers-color-scheme: dark» es tautológica: la app no tiene modo oscuro (está fuera de alcance) y mide los mismos colores que en claro. Hay que renombrarla a «con prefers-color-scheme: dark la app sigue en su tema claro y conserva 4,5:1», para no anunciar un modo oscuro que no existe.
   - (c) `cargarPlaywright()` recorre y carga código desde cualquier directorio de `~/.npm/_npx/*`. Hay que limitarlo a `PLAYWRIGHT_MODULE` explícito o a `playwright` resoluble desde el repo, y quitar el barrido de la caché de npx.
   - Si se prefiere no versionar el script, sacarlo del repo y dejar la evidencia solo en `verificacion.txt` y las capturas.

VEREDICTO: CAMBIOS
