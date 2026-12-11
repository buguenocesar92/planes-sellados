**Revisión ronda 3: los cuatro ítems de la ronda 2 quedaron corregidos y no hay cambios pedidos.**

**Ítems de la revisión 2**

1. **Estado sin identidad** — corregido. `generador/Graduar/EstadoDeGraduacion.php:63` es literalmente `if ($disco['identidad'] !== $identidad->huella) {`. El dataset de 5 formas está en `EstadoDeGraduacionTest.php:131-163` y además comprueba que `pasos` queda vacío en disco.
2. **Huella con commit y manifiestos** — corregido. `IdentidadDeGraduacion.php:40-51` suma el HEAD (o `sin-git`) y el sha256 de `mvp.json` y `scaffold.json`. `CommitDelMvp` es el cálculo único y `PasoVerificarOrigen.php:33` lo usa; ese archivo ya no tiene `commitEn` ni importa `Process`. Están el test unitario con repo git real y los tres tests del comando, incluido el de `mvp_origen.commit` nuevo.
3. **Rechazo con slug o cliente inválido** — corregido. `DocumentoDeGraduacion.php:41-42` copia solo lo que pasa `ValidadorDeGraduacion::esSlug()`, y la imagen no se deriva de un slug inválido. Los tres tests están en `ComandoGraduarTest.php:179-222`, dos de ellos sobre el binario real.
4. **Lista de fases antes de escribir** — corregido. `new CorredorDeFases` aparece una sola vez (`ComandoGraduar.php:94`), antes de `preparar()`. `IdentidadDeGraduacion::de` quedó dentro del `try` (`:150`). Los dos tests nuevos exigen que `graduacion/` no exista, y el test vacío de `CorredorDeFasesTest` se eliminó junto con su `use`.

**Verificación (`verificacion.txt`, contrastada con el código)**

- Las tareas 4 a 7 tienen su par rojo/verde con la misma cadena, y los rojos fallan por la razón esperada:
  - Tarea 4: 4 de 5 casos del dataset en rojo; verde con 13 tests.
  - Tarea 5: 6 fallos en rojo; verde con 28 tests y ninguno saltado, así que los tests con git corrieron.
  - Tarea 6: 2 fallos con «escribió en el MVP…».
  - Tarea 7: 3 fallos, con el mensaje exacto del defecto («graduacion.json inválido: slug…»).
- El `final` es posterior al verde de la tarea 7 y sale 0: Pest de `tests/Generador` sin fallos, Node 108/108, PHPStan `[OK] No errors`, Pint `passed`.
- Pest reporta 684 warnings y 1 risky. Los warnings ya estaban en las rondas anteriores; atribuirlos a la falta de `.env` y el risky a `CiDelNucleoTest` lo dice el `reporte.md` de la ronda 1, yo no lo comprobé.
- `red-team-fuzzer`: 0 ALTO, 0 MEDIO. `universal-pattern-detector`: 0 ALTO, 3 BAJO, que no bloquean.

**Alcance y seguridad**

- Los cuatro commits (uno por tarea, en español, sin atribución) tocan solo los archivos que el plan lista; no hay cambios en dependencias ni en los archivos de «Fuera de alcance».
- No hay secretos ni vectores nuevos. `CommitDelMvp` corre `git rev-parse HEAD` con argumentos en arreglo y tope de 30 s; es el mismo cálculo que ya existía, solo movido de lugar.

**Observaciones que no bloquean**

- `.superpowers/minimax/graduar-g1/reporte.md` sigue siendo el de la ronda 1. No cita los tres `git grep` del paso 5 de la tarea final ni anota los dos BAJO nuevos de `ComandoGraduar.php` (355 líneas; `execute` de 58). No lo pido como cambio porque comprobé en el código dos de las tres condiciones (la línea 63 y el único `new CorredorDeFases`). Conviene actualizarlo antes del informe de cierre.
- La tercera condición, `commitEn` ausente en todo `generador/`, solo la confirmé en `PasoVerificarOrigen.php`: no tengo búsqueda por contenido en esta sesión. Era el único lugar donde existía según el plan.

VEREDICTO: APROBADO
