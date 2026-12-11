No hay ítems de cambio: lo entregado en las dos tareas cumple el plan sellado `seg-consulta-codigo-r10`.

**Tarea 1: la migración del hash queda aditiva**
- `database/migrations/2026_11_30_120000_codigos_de_consulta_hash_unico_y_canal.php:25`: se quitó `dropIndex(['hash'])` y quedó el comentario pedido.
- El `down()` deja `dropUnique(['hash'])` y `dropColumn('canal')`, sin recrear `index('hash')`.
- La migración no se agregó a ninguna lista de excepciones de `MigracionesAditivasTest`.
- Los índices `codigos_de_consulta_hash_unique` y `codigos_de_consulta_hash_index` tienen nombres distintos, así que no chocan.
- Verificación:
  - en rojo, `exit=1`: el test marca `dropIndex`;
  - en verde, `exit=0`.
- En el verde se usó `tests/Feature/Publico` en vez de `tests/Feature/Consulta`, como el plan permite. Ahí están los tests de este PR (`CorteDelCanjeTest`, `CanjeDeCodigoTest`).

**Tarea 2: los tests de ajustes miden lo que guarda su acción**
- `ajustesGuardadosSinElCorte()` está en `tests/Pest.php:585`, con el docblock en español que pide el plan. `DB` ya estaba importado en ese archivo.
- Se reemplazaron solo las aserciones `DB::table('ajustes')->count()`. No hay `beforeEach` que borre el corte, la migración del corte no se tocó y `trazasDeAjustes()` sigue igual.
- Las aserciones filtradas por `clave` siguen intactas, por ejemplo `AjustesDeTerrenoTest.php:76` y `DestinatariosDelReporteDiarioTest.php:98`.
- Se quitó `use ...\DB;` en tres archivos. Ninguno de los tres conserva un `DB::`, así que no se rompe nada.
- Verificación:
  - en rojo: 80 fallos, todos «1 is identical to 0»;
  - en verde: 211 tests, 0 fallos, `exit=0`. Son los mismos 211 del rojo (80 fallidos + 131 con aviso).

**Verificación final** (todas con `exit=0`)
- Pest (`tests/Unit`, las carpetas de ajustes y `DocumentacionAlDiaTest`): 494 pasan y 0 fallan; los avisos son el ruido del `.env` que falta en el worktree.
- PHPStan: «No errors».
- `red-team-fuzzer`: 0 ALTO, 2 MEDIO.
- `universal-pattern-detector`: 0 ALTO.

No hay cambios fuera de alcance: no se tocó código de la app, solo la migración del plan y tests. Tampoco hay problemas de seguridad: no se agregaron secretos, entradas nuevas ni consultas armadas con datos del usuario.

**Dos puntos sin cambios requeridos:**
- El `git status` del inicio de la sesión muestra `MM` en tres tests: `AjusteDelCorreoDeTerrenoEnElPanelTest`, `PlazosPorPrioridadEnElPanelTest` y `DestinatariosDelReporteDiarioEnElPanelTest`. El diff contra la base coincide línea a línea con el commit 7fdfd252, así que el árbol de trabajo parece igual a HEAD. Puede quedar algo en el índice. Ese estado puede estar desactualizado y no lo pude comprobar porque no corrí comandos. Conviene revisarlo con `git diff --cached` antes del push, para que un commit posterior no meta una versión vieja.
- No pude buscar en todo `tests/` el patrón `table('ajustes')…count()`. Los siete archivos que falló el CI son los que se corrigieron, y el rojo local los encontró a todos.

VEREDICTO: APROBADO
