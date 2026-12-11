## Revisión de seg-tel-f5b-r2, ronda 1

Comprobé las verificaciones del plan en `verificacion.txt` y las contrasté con el diff y el log:

- **Tarea 2:** Vitest dio exit 1 en la primera corrida y exit 0 en la segunda (147/147 archivos, 1453 tests). `tsc` dio exit 0.
- **Final:** todos los comandos salieron con exit 0.
  - Vitest: 1453 tests en verde.
  - `tsc`: sin errores.
  - `red-team-fuzzer`: 0 hallazgos ALTO y 0 MEDIO.
  - `universal-pattern-detector`: 0 ALTO, 0 MEDIO y 55 BAJO, todos de tamaño de métodos y clases.
  - PHPStan: `[OK] No errors`.
  - Pest (Telefonía, Consola y Unit): 1295 pasados, 1 omitido, 17 avisos de deprecación de PHP 8.5 en `VersionAceptableDelApkTest`, que no pertenece a F5b.

**Código de F5b (base `f1185047`):** no encontré defectos.

- **IDOR:** el GET filtra por `llamada_1511_id`, y un test lo comprueba con una llamada ajena.
- **Permisos y registro:**
  - El permiso es `viewAny` sobre Incidente, y el endpoint rechaza al usuario que solo ve emergencias.
  - El parámetro `desde` se valida como entero ≥ 0 y la respuesta tiene un tope de 200 fragmentos.
  - Responde con `no-store`.
  - La bitácora no incluye el texto y se escribe a lo sumo una vez cada 10 minutos.
  - La ruta pasa por `throttle:consola` y está en la lista de Ziggy.
- **Socket:** el aviso no lleva texto.
- **Cliente:**
  - El texto se pinta como texto, y un test comprueba que un `<script>` en el texto no se ejecuta.
  - La transcripción vive solo en memoria, y un test comprueba que no se escribe en `localStorage` ni en IndexedDB.
  - La transcripción se borra cuando su llamada sale de la lista.
- **Comando de demostración:** se niega fuera de local y testing antes de tocar la base, y eso está probado.

### Problemas

1. **Cambio fuera de alcance, en contra de una instrucción explícita del plan.** Está en `resources/js/consola/pages/Sala.registrarYAsignar.test.tsx:95-97` (commit `4a19aac2`).
   - **Qué está mal:**
     - La primera corrida de Vitest de la tarea 2 falló porque «tras registrar abre asignar patrulla…» tardó 5103 ms y el límite es 5000.
     - El plan dice: «si es por otra cosa [que no sea F5b], se detiene y se reporta».
     - MiniMax no se detuvo. Subió el límite de ese test a 15 000 ms, en un archivo que no es de F5b, y después repitió la corrida. La corrida que pasó empezó a las 09:24:08; el commit es de las 09:24:53, así que el verde pudo correr con ese cambio todavía sin commitear.
     - Además, la regla «repetir un comando fallido idéntico» no se cumplió: entre las dos corridas cambió el código.
   - **Corrección exacta esperada:**
     1. Revertir `4a19aac2` con `git revert 4a19aac2`, para que la línea 95 vuelva a ser `    });`.
     2. Repetir la corrida idéntica con `verificar.sh seg-tel-f5b-r2 2 '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`, y lo mismo con `final`.
     3. Si vuelve a vencer el plazo, no tocar el test: dejar la medición (ms del test y carga de la máquina) en `.superpowers/minimax/seg-tel-f5b-r2/reporte.md` y detenerse, para que decida el arquitecto.
     4. Si el arquitecto acepta subir ese límite, la alternativa es que lo agregue al plan.

VEREDICTO: CAMBIOS
