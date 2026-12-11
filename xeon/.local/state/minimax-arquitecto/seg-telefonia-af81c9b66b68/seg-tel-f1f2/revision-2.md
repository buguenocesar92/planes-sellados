Sigo esperando al agente que indexa `verificacion.txt` (461 KB); con ese resultado cierro el veredicto.

## Revisión ronda 2: seg-tel-f1f2

**Revisión 1 (Pest de la tarea 3 en rojo, exit 2): corregido.** Ese comando se volvió a correr idéntico y el último bloque de la tarea 3 sale con exit 0: 36 tests, ninguno fallido, en `verificacion.txt` líneas 4661–4709. También están en verde las verificaciones que pide el plan:

- **Tareas 1, 2 y 4:** el último bloque de cada una sale con exit 0. El rojo de la tarea 4 era el número de pruebas vencido del README y ya se corrigió.
- **Final:** bats 53/53; Pest de Consola con 660 tests y exit 0; PHPStan `[OK] No errors`; `red-team-fuzzer` con 0 ALTO y 0 MEDIO; `universal-pattern-detector` con 0 ALTO, 0 MEDIO y 59 BAJO.

Las 660 marcas de Pest son avisos de `file_get_contents(/app/.env)`, ruido conocido del worktree, no fallos.

El diff cumple lo central del plan:
- **Firma:** la cadena `ts.nonce.METODO.ruta.cuerpo` se compara con `hash_equals`, y el nonce se gasta con `Cache::add` antes de mirar la firma.
- **Rechazos:** todos responden el mismo 401; la red no permitida responde 403.
- **Datos:** el teléfono se guarda cifrado y con índice ciego; el aviso en vivo lo lleva enmascarado y la respuesta de la API no lo trae.
- **Canal:** `central.telefonia` exige `view_any_incidente` y tiene sus tests de IDOR.
- **Idempotencia:** `evento` usa `firstOrCreate`, que maneja el duplicado.

No encontré secretos en el código ni cambios fuera de alcance. Quedan tres puntos:

1. **`app/Services/Telefonia/RegistrarEventoDeLlamada.php:78-98` y `:120-155`: el estado puede retroceder si dos avisos llegan a la vez.**
   - **Qué pasa:** `contestada()` y `finalizar()` leen la fila sin bloquearla, deciden con lo que leyeron y la guardan con `save()`. El dialplan lanza los dos hooks en segundo plano (`&`), así que con una llamada que se corta justo al contestar pueden llegar juntos.
   - **Ejemplo:** `finalizar` guarda «finalizada», y luego `contestada`, que leyó «timbrando», guarda «contestada» encima. La llamada queda viva para siempre, aunque el plan (Tarea 3) exige que los estados no retrocedan.
   - **Segundo efecto:** dos `finalizar` repetidos a la vez emiten dos `Llamada1511Finalizada`.
   - **Corrección:** en los dos métodos, después del `evento()`, envolver la decisión y el guardado en `DB::transaction()`. Dentro, volver a leer la fila con `Llamada1511::query()->whereKey($llamada->id)->lockForUpdate()->firstOrFail()` y aplicar las comprobaciones (`esTerminal()` y «ya contestada») sobre esa fila bloqueada. `AvisoEnVivo::intentar` ya difiere el aviso hasta el commit.
   - **Test:** agregar uno en `ApiFirmadaDeTelefoniaTest` que deje la fila «finalizada» entre la lectura y la escritura de `contestada()` y compruebe que sigue terminal sin emitir `Llamada1511Contestada`. Por ejemplo, con un listener de `eloquent.retrieved` que la cambie con un `update` directo.

2. **`routes/channels.php:89`: el comentario cita un test que no existe.** Dice que `CanalDeTelefoniaTest` cobra el canal, pero ese archivo no existe; los dos tests del canal están en `tests/Feature/Telefonia/ApiFirmadaDeTelefoniaTest.php`. El plan exige citar solo archivos que existan. **Corrección:** cambiar el nombre por `ApiFirmadaDeTelefoniaTest`.

3. **`app/Console/Commands/SimularLlamadaTelefonica.php:90` y `:125-131`: el comando informa éxito aunque la API lo rechace.**
   - **Qué pasa:** `enviar()` imprime el error y sigue, y `handle()` devuelve siempre `SUCCESS`. Con un 401 o un 403 (secreto mal puesto, red no permitida), la demostración o la E2E terminan en 0 sin haber creado nada.
   - **Corrección:** que `enviar()` devuelva `bool`. `handle()` debe cortar y devolver `self::FAILURE` en el primer rechazo.
   - **Test:** agregar uno con `config(['telefonia.redes_permitidas' => ['10.0.0.0/8']])` que espere un código de salida distinto de 0 y ninguna fila creada.

Fuera de los ítems: el plan pedía registrar PHPStan también como verificación de la tarea 3, y en lo que revisé del registro solo aparece la de la verificación final, que cubre el mismo código. No lo cuento como bloqueante.

VEREDICTO: CAMBIOS
