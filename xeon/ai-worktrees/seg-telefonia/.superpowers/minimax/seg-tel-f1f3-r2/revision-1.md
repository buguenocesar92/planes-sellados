Sigo esperando al extractor de verificacion.txt. Por ahora encontré un hallazgo: `tests/Feature/CandadosDelPlanificadorTest.php` tiene una lista cerrada de tareas programadas que no incluye `purga-llamadas-1511`, así que la nueva purga lo rompe.

**Revisión de seg-tel-f1f3-r2, ronda 1: hay que hacer un cambio antes de aprobar.** La nueva purga de llamadas rompe un test de otra carpeta que ninguna verificación de esta ronda corrió.

**Lo que cumple el plan**
- **Tarea 1 (límite antes de la firma, nonce después):**
  - El límite va antes de la firma en `routes/telefonia.php:29`.
  - En `app/Http/Middleware/VerifyTelefoniaHmac.php:87-104` la firma se compara con `hash_equals` antes de gastar el nonce con `Cache::add`, y el comentario explica el nuevo orden.
  - Los tests r1–r5 cubren lo que pide el plan, más un test del orden de los middleware. Fallaron antes del arreglo y pasan después.
- **Tarea 2 (plazo de las llamadas):**
  - El comando `PurgarLlamadas1511` borra solo llamadas sin incidente y ya terminadas; nunca toca las que siguen timbrando o contestadas, y solo imprime un conteo.
  - `config/telefonia.php` fija 180 días en el archivo y no en el entorno, con el comentario «MECANISMO, no la decisión».
  - `AnonimizarDenunciantes` pone en null el teléfono y su índice ciego en las llamadas de incidentes cerrados fuera de plazo.
  - El comando corre a diario a las 01:05, antes del respaldo de las 01:30. Los tests p1–p5 fallaron sin el código y pasan con él.
- **Tarea 3 (la clave dura lo mismo que el borrador):** la clave vale 150 minutos. Hay un test que lee el valor del borrador del archivo `.ts` y falla si la clave dura menos, e i1 viaja 119 minutos. Las dos pruebas fallaron antes del cambio.
- **Tarea 3b (carrera del alta y test de MFA):**
  - La clave se marca «en curso» antes de crear el incidente, y una segunda petición recibe `RegistroEnCurso`.
  - Si el alta falla, el marcador se borra en `finally`, y el candado subió a 60 segundos como respaldo.
  - El test i2 simula el candado vencido y su rojo quedó registrado; un segundo i2 comprueba que tras el fallo el reintento crea el incidente.
  - El test de MFA ahora exige la redirección exacta a `mfa.verify` y suma el caso con el segundo factor superado.
- **Tarea 4:** el CHANGELOG y `docs/DESPLIEGUE.md` están actualizados, y `DocumentacionAlDiaTest` pasa.
- **verificacion.txt cuadra con los tests:** cada tarea tiene su rojo y su verde con los fallos esperados. La verificación final pasa con 180 tests, PHPStan sin errores, y los dos escáneres sin hallazgos altos ni medios. La corrida interrumpida está marcada RETIRADO con su nota.
- **Seguridad y alcance:** no hay secretos en el código, la salida no imprime datos personales y nada queda fuera de alcance.

**CAMBIOS**

1. `tests/Feature/CandadosDelPlanificadorTest.php:199-221` (a raíz de `routes/console.php:215-219`): el test «cada tarea diaria u horaria trae el vencimiento que se decidió para ella» compara contra una lista cerrada de tareas. La tarea nueva `purga-llamadas-1511`, con candado de 60 minutos, no está en esa lista, así que el `toBe([...])` falla con el árbol actual. No apareció en verificacion.txt porque los comandos del plan solo corren `tests/Feature/Telefonia`, `tests/Feature/Despacho` y los archivos del alta.
   - **Corrección:**
     - Agregar `'purga-llamadas-1511' => 60,` a la lista esperada, en orden alfabético entre `'purga-lecturas-de-fichas'` y `'purga-novedades'`.
     - Sumar «llamadas del 1511» a la enumeración de «Purgas y podas diarias» del docblock, alrededor de la línea 169.
     - En `routes/console.php:217`, poner antes de `->withoutOverlapping(60)` el mismo comentario que llevan las demás purgas: `// El candado vence en 1 h, no en 24 h: mismo motivo que la purga del rastro GPS.`
     - Registrar el verde con `verificar.sh seg-tel-f1f3-r2 2 '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/Telefonia tests/Feature/CandadosDelPlanificadorTest.php'`.

VEREDICTO: CAMBIOS
