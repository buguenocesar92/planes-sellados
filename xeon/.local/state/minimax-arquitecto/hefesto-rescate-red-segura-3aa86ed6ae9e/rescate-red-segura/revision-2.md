**Revisión ronda 2, rescate-red-segura: CAMBIOS (4 ítems, ninguno repetido).**

Los dos ítems de la revisión 1 ya están corregidos: el `.gitleaks.toml` autorizado solo excluye `vendor/`, y las corridas de gitleaks y red-team-fuzzer con el texto exacto del plan salen con 0 (`verificacion.txt:5174-5197`). Según `verificacion.txt`, el resto de la verificación final también salió con 0: 266 tests pasan y no hay omitidos (sí hay 2 warnings de `fsockopen` en el soporte de tests). PHPStan nivel 8 y Pint pasan. Contrasté el código de `src/` con el plan: el orden de las comprobaciones de URL y hosts, la IP fijada con `CONNECT_TO`, el mapeo de errores de curl, el plazo total, la vía `postJsonRpc`, la PSL y el desafío están conformes. Los cambios a los tests son solo los autorizados en `anexo-arquitecto.md`. No hay nada fuera de alcance ni secretos en el código.

1. **`packages/hefesto-red-segura/src/ClienteHttpSeguro.php:90` junto con `src/PeticionDeRed.php:60`: `conTopeDeCuerpo` puede subir el tope en vez de bajarlo.**
   - **Qué está mal:** `PeticionDeRed::conTopeDeCuerpo` valida contra `LimitesDeRed::porDefecto()`, y el cliente usa ese valor tal cual, sin compararlo con sus propios límites. Un cliente creado con `ClienteHttpSeguro::crear(limites: new LimitesDeRed(topeDocumentoBytes: 1048576))` acepta un `->conTopeDeCuerpo(5 * 1024 * 1024)` y descarga hasta 5 MiB. Eso pasa por encima del tope configurado y contradice «baja el tope y no admite subirlo».
   - **Corrección:** en la línea 90, calcular primero `$topeDelTipo = $peticion->tipo() === TipoDeRecurso::Medio ? $this->limites->topeMedioBytes : $this->limites->topeDocumentoBytes;` y pasar `min($peticion->topeDeCuerpo() ?? $topeDelTipo, $topeDelTipo)`.
   - **Test:** agregar uno en `tests/ClienteHttpSeguroTest.php`. Con `new LimitesDeRed(topeDocumentoBytes: 1000)` y `conTopeDeCuerpo(5000)`, `$t->solicitudes[0]->topeCuerpoBytes` tiene que ser `1000`.

2. **`packages/hefesto-red-segura/src/Secreto.php:46-48`: `borrar()` no llega a poner en cero el valor.**
   - **Qué está mal:** `$copia = self::$valores[$this]` comparte la cadena con el `WeakMap` (refcount 2). `sodium_memzero` solo pone en cero cuando el refcount es 1; si no, solo deja la variable en `null`. Luego `unset` libera la cadena sin tocarla. No se cumple lo que pide el plan (`sodium_memzero` sobre la copia guardada).
   - **Corrección exacta:** `$copia = self::$valores[$this]; unset(self::$valores[$this]); sodium_memzero($copia);`. Es decir, sacar la entrada del mapa antes de llamar a `sodium_memzero`.

3. **`.superpowers/minimax/rescate-red-segura/verificacion.txt:1` contra el plan, Tarea 1 (`plan.md:144-153`): la precondición se cambió sin autorización registrada.**
   - **Qué está mal:** el plan exige `test "$(git rev-parse --abbrev-ref HEAD)" = feature/rescate-contrato` y, si falla, parar y escribir `bloqueo.md`. MiniMax corrió otro comando (`git merge-base --is-ancestor feature/rescate-contrato HEAD …`) sobre la rama `feature/rescate-red-segura`. No hay `bloqueo.md`, ni decisión en `anexo-arquitecto.md`, ni nota en `reporte.md`. La intención (que la base contenga el carril 1) se cumple, pero el desvío no consta.
   - **Corrección:** anotar en `reporte.md` el desvío de la precondición: comando usado, motivo (el worktree está en `feature/rescate-red-segura` por decisión del coordinador) y la salida con `exit=0`. Que el arquitecto lo confirme en `anexo-arquitecto.md`. No hace falta cambiar código.

4. **`packages/hefesto-red-segura/README.md:79`: el README invierte las capas de defensa.**
   - **Qué está mal:** dice «No reemplaza a nftables: es la segunda capa, la primera es el cortafuegos del servidor». La spec §9.1.9 dice lo contrario: `ClienteHttpSeguro` es la primera capa y nftables de la isla `rescate` es la segunda. Un integrador del portal podría entender que la capa de red ya cubre lo esencial.
   - **Corrección:** reemplazar la línea por «No reemplaza a nftables: el paquete es la primera capa y nftables de la isla `rescate` es la segunda (spec §9.1.9).».

Queda pendiente `/security-review`, porque es zona sensible, después de aprobar.

VEREDICTO: CAMBIOS
