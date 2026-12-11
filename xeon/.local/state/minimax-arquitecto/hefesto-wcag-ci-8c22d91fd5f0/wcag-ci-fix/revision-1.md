**Revisión `wcag-ci-fix`, ronda 1: sin ítems de CAMBIOS.**

Contrasté el diff con el plan y con `verificacion.txt`. De `verificacion.txt` leí las líneas 1-440 y 2200-2604; del tramo intermedio (la corrida final de `pest tests/Generador`) solo vi su resumen y su código de salida.

**Tarea 1**
- `e2e/wcag/informe.ts`: las exportaciones nuevas tienen la firma pedida, la regla de `ok` es la de las cuatro condiciones y el informe no gana claves. `commitMedido` sigue el orden `WCAG_COMMIT` → `GITHUB_SHA` → respaldo, con `trim()` y sin validar. El archivo sigue sin `import`.
- `e2e/wcag/consolidar.ts`: ya no hay `export default`; `consolidarInforme(corrida)` es síncrona, devuelve el informe, imprime el resumen nuevo y un `Sin medir: …` por faltante. Conserva el aviso de excepciones sin usar.
- `e2e/wcag/reportero.ts`: es el código del plan, con cabecera en español y sin `try/catch` en `onEnd`.
- `e2e/wcag.config.ts`: sale `globalTeardown`, entra el `reporter` literal y se queda `globalSetup`.
- `e2e/wcag/auditar.ts`: llama a `exigirDeclarada` después de `temaDe` y antes de axe.
- Los tres specs: solo cambian el import y la firma de `test(...)`; títulos y cuerpos intactos.
- Verificación: los dos rojos dan el motivo esperado, `node --test` da 32/32, `typecheck` sale 0, el humo da las siete líneas `VERDE` más `HUMO_REPORTERO_OK`, `cmp` no imprime nada y `grep -c` da 1 en cada spec.

**Tarea 2**
- Workflow y candado Pest son copia literal (`cmp` sin salida). `WCAG_COMMIT` va por `env` y no se interpola en ningún `run`.
- La spec recibió las cuatro ediciones pedidas: reportero, origen de `commit` con la nota del árbol de fusión, regla de `ok` y decisión revertida con su porqué.
- Verificación: el rojo falla solo en «el paso que mide recibe en WCAG_COMMIT…»; después Pest sale 0, `actionlint` no imprime nada y la política de workflows da OK.

**Verificación final**
- Están los nueve comandos del plan, todos con salida 0: Pest de `tests/Generador` sin fallos, PHPStan sin errores, `pint --test` aprobado, `red-team-fuzzer` con 0 hallazgos altos o medios.
- `universal-pattern-detector` deja 6 hallazgos BAJO de tamaño de archivo o método. El plan ya decidió que no amerita patrón, y uno de ellos está en `generador/Operaciones/Exclusiones.php`, que este diff no toca.

**Seguridad y alcance**
- No hay secretos ni inyección: el SHA viaja por `env`, y la validación de 40 hex sigue fallando cerrado (el humo `commit-invalido` termina sin informe).
- El diff toca solo los archivos del plan, en dos commits con los mensajes pedidos. Nada de lo listado en «Fuera de alcance» cambió.

**Observaciones no bloqueantes**
- `e2e/wcag/informe.ts`, `medicionesFaltantes`: devuelve los mismos objetos de `esperadas` en vez de copias `{ url, tema }`. Con los llamadores actuales el resultado es idéntico.
- Pest reporta «1 risky» y avisos de `file_get_contents` en todos los tests de `tests/Generador`, incluidos los que este cambio no toca. No vienen de archivos del diff.

VEREDICTO: APROBADO
