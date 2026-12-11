**Revisión ronda 3: seg-tel-f1f2**

Los tres ítems de la revisión 2 quedaron corregidos.

1. **Carrera entre `contestada` y `finalizar`: corregido.** En `RegistrarEventoDeLlamada.php`, ambos métodos ahora corren dentro de `DB::transaction()`. Releen la fila con `lockForUpdate()` y deciden sobre esa fila bloqueada. Si la llamada ya estaba terminal o contestada, devuelven `null` y no guardan ni emiten nada. `AvisoEnVivo::intentar` sigue difiriendo el aviso hasta el commit.
   - El test nuevo («una contestada que llega a la vez que el final…») usa un listener `retrieved` para dejar la fila terminal justo después de la lectura de `evento()`. Comprueba que el estado sigue `NoContestada` y que no se emite `Llamada1511Contestada`.
   - Es un test válido: la relectura con cerrojo ve el estado terminal.
   - La verificación lo confirma. El bloque rojo de la tarea 3 falló con 2 tests, y el bloque verde posterior sale con exit 0 (38 tests).
2. **Comentario de `routes/channels.php`: corregido.** Ahora cita `ApiFirmadaDeTelefoniaTest`, que existe y cobra el canal.
3. **El simulador informa éxito aunque la API rechace: corregido.** En `SimularLlamadaTelefonica.php`, `enviar()` devuelve `bool` y `handle()` devuelve `FAILURE` ante el primer rechazo. El test nuevo fija `redes_permitidas` en `10.0.0.0/8` y exige salida distinta de 0 y ninguna fila creada.

**Verificaciones según `verificacion.txt`:**

- **PHPStan:** `[OK] No errors`, tanto en la tarea 3 como en la final.
- **bats:** 53/53.
- **Pest final:** `tests/Feature/Telefonia` y `tests/Feature/Consola` salen con exit 0. Las 662 marcas son avisos de `file_get_contents(/app/.env)`, ruido conocido del worktree, sin fallos.
- **Escáneres:** `red-team-fuzzer` con 0 ALTO y 0 MEDIO. `universal-pattern-detector` con 0 ALTO y 0 MEDIO, y 57 BAJO de olores de código. Los BAJO son sobre todo de commits anteriores. El único de este diff es `handle` de `SimularLlamadaTelefonica.php`, con 53 líneas (umbral 50), y no bloquea.

No hay secretos en el código ni cambios fuera de alcance en el diff incremental.

VEREDICTO: APROBADO
