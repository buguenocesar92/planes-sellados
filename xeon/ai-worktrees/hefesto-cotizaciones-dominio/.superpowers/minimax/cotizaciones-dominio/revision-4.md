**Revisión ronda 4 de `cotizaciones-dominio`.** Leí el diff completo desde `098f6018` contra el plan sellado. También contrasté `verificacion.txt` con el diff y los tests.

**Ítems de la revisión 3: ambos corregidos**
- **Ítem 1 (líneas no-objeto y conteo de líneas): corregido.**
  - El tope de 100 líneas se mide sobre la lista completa antes de recorrerla (`presets/modulos/cotizaciones/src/Importacion/EstadoMvp.php:210`).
  - `objetosDe()` rechaza cualquier elemento no-objeto en `lines`, `payments` y `history`, cada uno con su mensaje (`EstadoMvp.php:364-377`).
  - Lo cubren tres casos nuevos: «linea escalar», «evento de historial numerico» y «pago nulo».
- **Ítem 2 (batería final): corregido.** El bloque `tarea=final` (`verificacion.txt:4841-5260`) corrió sobre el árbol final: su salida ya lista esos tres casos nuevos (`:4948-4950`). Los siete comandos coinciden con el plan y todos salen con `exit=0`:

| Comando | Resultado |
|---|---|
| `git status` (antes y al cierre) | limpio |
| Pest | 3059 aserciones, 0 fallos |
| PHPStan | `[OK] No errors`, sin acotar |
| Pint | passed |
| `red-team-fuzzer` | 0 ALTO / 0 MEDIO |
| `universal-pattern-detector` | 0 ALTO / 0 MEDIO / 14 BAJO |

  Pest muestra «244 warnings» en lugar de «passed». El aviso es `file_get_contents(...)` por falta de `.env` en el worktree, y aparece igual en los tests de `comun`, que esta rama no toca. No es un fallo.

**Cumplimiento del plan, tarea por tarea**
- **T1 (esquema y tenant):**
  - Las cinco migraciones van en orden de FK, sin `enum` ni SQL crudo.
  - Los `$fillable` son exactos.
  - `CifradoCast` está en todos los campos de datos personales.
  - El chequeo de tenant de los hijos (`PerteneceACotizacion`) y el de `origen_id` corren en `saving` con `isDirty`, con el scope de tenant activo. Sin tenant falla cerrado.
- **T2 (cálculo):**
  - Todo el cálculo es en enteros. El descuento por porcentaje partido en dos (`intdiv(b,100)*p + intdiv((b%100)*p+50,100)`) da exactamente lo mismo que `intdiv(b*p+50,100)` para brutos no negativos, sin desbordar.
  - El reparto del IVA por documento usa `Sale::allocate`.
  - Los vectores v1 están filtrados como pide el plan, y hay un test por tokens contra la coma flotante.
- **T3 (máquina de estados):**
  - El JSON coincide con la tabla de transiciones que exige el test.
  - Los textos en blanco viajan como `null`, así que no satisfacen la guarda `present`.
  - La vigencia se calcula en hora de Santiago.
  - `RUTA` usa `__DIR__.'/../../…'` en vez de `dirname(__DIR__, 2)`: una constante no puede llamar funciones y la ruta resultante es la misma.
- **T4 (reglas):**
  - Ninguna regla trunca: si el valor no cabe, falla.
  - El tipo de la evidencia se detecta por contenido con `finfo`, con tope de 10 MB y sha256.
- **T5:** «Para hoy» compara con `whereDate` en hora de Santiago; la nota y el seguimiento rechazan una cotización de otro tenant.
- **T6 (importación del MVP):**
  - Validaciones del MVP más las propias de Hefesto, con patrones anclados `\A…\z/D`.
  - Una fila emitida que no cuadra se rechaza en cascada: caen sus seguimientos, su auditoría y el origen de su copia.
  - La cuadratura «antes» y «después» queda en el plan de importación.
  - No escribe nada: lo vigilan el test arch, el de tokens y el de cero consultas.
- **Desviaciones de los tests literales del plan:** son todas justificadas. Hay `Arranque::registrarAutoload()` y `Arranque::raiz()` porque los datasets se resuelven antes de que exista la app, Pint normalizó los imports y se agregaron casos extra.

**Alcance y seguridad**
- El diff solo toca `presets/modulos/cotizaciones/` y `tests/Generador/Modulos/Cotizaciones/`.
- No toca `comun`, `packages/hefesto-php`, `composer.*`, `.env` ni `.githooks`.
- No hay secretos ni superficie HTTP, y la ruta de la evidencia la pone el servidor (sin SSRF).
- Los commits van uno por tarea, con mensajes en español y sin atribución a IA.

**Observaciones que no bloquean** (están fuera de lo que exige el plan; conviene resolverlas en P4):
1. `TraduccionMvp.php` convierte a texto con `(string)` tres campos que `EstadoMvp` no valida: `sourceId`, `payments[].id` y `payments[].date`. Si uno llega como arreglo, `traducir()` se cae con un `ErrorException` (falla cerrado, sin escribir), no con `EstadoMvpInvalido`. Además, un `payments[].date` vacío pasaría como `ocurrio_en`. En P4: validarlos como texto (y `date` con formato de fecha) dentro de `validarPagos` y del chequeo de la cotización.
2. Erratas en docblocks:
   - `presets/modulos/cotizaciones/src/Models/AjustesDeCotizaciones.php:45` dice «creations»; debe decir «creados».
   - `presets/modulos/cotizaciones/src/Models/Cotizacion.php:114` dice «NO leva»; debe decir «NO lleva».

VEREDICTO: APROBADO
