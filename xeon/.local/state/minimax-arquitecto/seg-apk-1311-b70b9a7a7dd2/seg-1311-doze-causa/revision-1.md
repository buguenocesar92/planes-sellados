**Revisión ronda 1 — seg-1311-doze-causa**

Sin ítems de cambio. Contrasté el diff con el plan sellado y con `verificacion.txt`; no ejecuté nada.

**Cumplimiento por tarea**

- **Tarea 1** (`e2e/android/medicion-del-rastro.ts`): `clasificarFilas`, `ClasificacionDeFilas` y `PASO_POR_DEFECTO_GRADOS` siguen el contrato: precedencia, borde `>=` con el desfase corregido, fórmula del desvío, redondeo a 0,1 y `throw` si el radio no supera la tolerancia. `medirRastro` no cambia; `coincide` sólo amplía su parámetro a `Coordenada`, que hace falta para el punto 0. Los 8 tests son los del plan, literales. Rojo registrado (7 fallan; el del `toThrow` pasa en rojo porque «is not a function» también lanza) y verde 18/18.
- **Tarea 2** (`e2e/android/rastro-pantalla-apagada.spec.ts`): los 8 cambios están donde el plan los pide:
  - `retries: 0` en `:61`;
  - clasificación antes de `salirDeDoze()` en `:429`;
  - adjunto y línea `RASTRO filas:` sin coordenadas en `:462`;
  - campos opcionales del informe y `RASTRO diagnostico` ampliado en `:206`;
  - aserción nueva `enElPuntoCero` entre rechazos/reloj y Doze en `:501`;
  - mensaje nuevo de `perdidas` con el mismo `toEqual([])` en `:511`.
  
  No se tocó ninguna tolerancia, umbral ni aserción existente. `tsc`, vitest de `e2e/tests/` y los dos `grep -c` salen en 0.
- **Tarea 3** (Java): `ContadoresDeCaptura` cumple el contrato y `porProveedor()` devuelve copia. `ServicioDeRastro.entregar` (`:243-258`) conserva la guarda y sólo cuenta lo que dijo el filtro, así que lo que entra al rastro no cambia. El reinicio ocurre al crear el filtro (`:184`). `informe()` agrega sólo cuentas y nombres de proveedor, ninguna coordenada. El test es el del plan, literal; rojo por símbolo inexistente y verde con `BUILD SUCCESSFUL`.
- **Tarea 4**: el paso de `ci.yml` (`:1288-1295`) es el texto exacto del plan, entre el paso de R8 y «Habilitar KVM», y no toca otra línea con `./gradlew`. `correr.sh` imprime la línea `MEMORIA` inicial, muestrea cada 30 s y corta con `kill "$muestreo_memoria"` en la trampa de EXIT, sin `pkill`. El test es el del plan; rojo y verde registrados, y el candado `release-sin-red-de-ci` sigue verde (15/15).

**Verificación final**

Están los cinco comandos del plan con salida 0, más los dos escáneres (0 ALTO, 0 MEDIO; los 3 BAJO son de tamaño de archivo en archivos del alcance, sin acción). No hay PHP tocado ni archivos fuera de alcance; el commit `c89b44a6` sólo corrige comentarios.

**Seguridad**

Sin secretos, sin superficie nueva de red y sin coordenadas en logs ni en el informe. Las últimas coordenadas aceptadas viven sólo en memoria dentro de `ContadoresDeCaptura`.

**Observaciones (no bloquean)**

- La primera corrida de `npx vitest run` de la tarea final salió con exit 1 por `FotosDelHecho.test.tsx`, archivo que este diff no toca; la repetición inmediata dio 409/409. Lo tomo como fallo intermitente ajeno al cambio.
- Gradle no imprime el conteo de tests, así que los «7 tests» de `ContadoresDeCapturaTest` no se leen en la salida. La evidencia es que `compileDebugUnitTestJavaWithJavac` y `testDebugUnitTest` se ejecutaron con éxito y que el archivo de test coincide con el del plan.
- `tools/e2e-android/correr.sh:41`: al matar el subshell del muestreo, su `sleep 30` hijo puede quedar huérfano hasta 30 s. No afecta el código de salida.
- El comentario de `retries: 0` omite «la medición dura 5,5 min» que pedía el plan; es cosmético.

VEREDICTO: APROBADO
