No apruebo esta ronda: la Tarea 1 y tres de los cinco E2E están bien, pero el arreglo del rojo (4) maquilla el test en vez de corregir el producto, y la evidencia de los rojos (4) y (5) no está en `verificacion.txt`.

**Qué está bien:**
- **Tarea 1 (setup-php):** el paso de mitigación va justo antes de cada setup-php de `ci.yml`, con `timeout-minutes: 8` en el propio paso. Es el único workflow que usa setup-php, y el candado `WorkflowsMitiganCuelgueDeSetupPhpTest` recorre todos. Quedó registrado rojo (3 fallan) y después verde (4 pasan).
- **Rojo (1), barra de la sala:** se corrigió el producto (`BarraDeSala.tsx`) y la barra mide 195 px. El límite de 200 px no se tocó.
- **Rojo (2), registrar incidente:** también es arreglo de producto. La sección del informante vuelve plegada al reabrir, que es coherente con P5.
- **Rojo (3), comprobante:** #403 cambió el producto a propósito. El test ahora apunta al párrafo «Consulta en qué va…» y sigue igual de estricto.
- **Verificaciones registradas:** Playwright con los 5 specs (rojo con exit 1, verde 9/9 con exit 0) y Vitest (4288 pasan). La suite Pest final también: el último bloque termina con exit 0, 9208 passed y 0 failed. Las corridas interrumpidas quedaron marcadas RETIRADO con una nota firmada «[Arquitecto]».
- **Seguridad y alcance:** no encontré inyección, IDOR, SSRF ni secretos en el código. Tampoco hay cambios de producto fuera del alcance.

**Lo que no pude comprobar:** no tengo grep ni shell, y el archivo pesa 3,8 MB. No localicé los bloques finales de PHPStan, tsc, `red-team-fuzzer` y `universal-pattern-detector`, así que no confirmé sus códigos de salida. Las tres revisiones mecánicas anteriores no reclamaron su falta, pero eso no lo verifiqué yo.

**CAMBIOS**

1. **`e2e/tests/publico-denuncia-errores.spec.ts:45-49` y `resources/js/publico/components/denuncia/Formulario.tsx:221-228`: se ajustó el test sin que el producto cambiara a propósito, y no se encontró la causa real.**
   - **Qué está mal:**
     - La regla del plan solo permite ajustar un test cuando el producto cambió a propósito. Aquí no cambió nada a propósito.
     - `reducedMotion: 'reduce'` hace que la prueba deje de cubrir el camino por defecto, `behavior: 'smooth'`. Es justo el que usa casi todo teléfono, y el test existe por un fallo en terreno el 18-nov.
     - En el CI el fallo era determinista (falló en el intento y en el reintento) a 390×844. En local no se reprodujo con ese alto: `reporte.md` dice que hubo que bajarlo a 600 px.
     - `toBeInViewport` reintenta durante 15 s. Si el problema fuera solo un desplazamiento lento, la prueba pasaría igual. Que quede en ratio 0 significa que el desplazamiento suave termina con el mensaje fuera de la vista. Eso es un fallo del producto, no de la animación sin pantalla.
     - `reporte.md` no identifica el commit que lo introdujo, cosa que la regla exige.
   - **Corrección exacta:**
     - Quitar el `test.use({ contextOptions: { reducedMotion: 'reduce' } })` y su comentario (líneas 45-49).
     - En `irAlCampo` (`Formulario.tsx:227`), después del `scrollIntoView` suave, esperar a `scrollend` una vez, con un `setTimeout` de unos 700 ms como respaldo.
     - Al terminar, si el rectángulo de `mensaje ?? control` sigue fuera de `window.innerHeight`, llamar a `scrollIntoView({ block: 'center', behavior: 'auto' })`.
     - Agregar en `Formulario.errores.test.tsx` un caso con un `scrollIntoView` simulado que no mueve nada la primera vez. Debe exigir una segunda llamada con `behavior: 'auto'`.
     - Registrar con `verificar.sh … 2 --rojo` los 5 specs, con el test ya sin `reducedMotion`, antes del arreglo. Después, el verde con el comando idéntico.
     - Anotar en `reporte.md` el commit de origen (`git log -S comportamientoDelDesplazamiento` o `git log -S "behavior: 'smooth'"`).

2. **`.superpowers/minimax/seg-e2e-develop-r1/verificacion.txt:317-322` (rojo de la Tarea 2): los rojos (4) y (5) no se reprodujeron en el registro, así que su arreglo no está demostrado.**
   - **Qué está mal:**
     - En el bloque `--rojo`, `publico-denuncia-errores.spec.ts:45` y los cinco `publico-presupuesto.spec.ts:41`, incluido «ingreso», salieron en verde.
     - La reproducción del CLS de 0,198 que cita `reporte.md` (`cls-troceado.mjs`) no aparece en `verificacion.txt`.
     - El test PHP nuevo (`TarjetaDeAccesoNoSaltaAlCargarTest`) solo comprueba que el texto `<link rel="expect" …>` esté en el HTML. No mide el salto.
   - **Corrección exacta:**
     - Dejar el script de medición con proxy en `.superpowers/minimax/seg-e2e-develop-r1/`.
     - Registrar con `verificar.sh seg-e2e-develop-r1 2 --rojo '<comando del proxy>'` la medición sobre el árbol anterior a `004520cc`. Debe dar CLS ≥ 0.1 y salir distinto de 0.
     - Registrar después el mismo comando sobre HEAD: CLS < 0.1 y exit 0.
     - Para el (4), el registro rojo y verde lo cubre el ítem 1.

VEREDICTO: CAMBIOS
