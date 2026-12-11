Ronda 1, veredicto: CAMBIOS. El código cumple el plan casi entero. Lo que falla es la evidencia: ninguna corrida de Pest da la salida que pide el plan, y la verificación final pasó solo al segundo intento, sin cambio de código entre medio.

**Lo que está en orden:**
- Los siete archivos de test (incluido `Arranque.php`) coinciden con el plan sellado, texto por texto. No se debilitó ni se borró ninguno.
- Los fixtures del contrato v1 son idénticos byte a byte al origen (`cmp` da `fixtures-identicos`).
- PHPStan dio `[OK] No errors` y Pint quedó en verde.
- `red-team-fuzzer` y `universal-pattern-detector` salieron con 0 hallazgos altos o medios. Los 5 bajos son de largo de métodos y no bloquean.
- Seguridad:
  - El tenant falla cerrado: sin tenant, las consultas no devuelven nada.
  - Hay control de tenant en `ejecutar()` y el estado se relee bajo bloqueo.
  - La IP queda solo como HMAC y el correlativo se reserva con `FOR UPDATE`.
  - El sello SHA-256 se compara con `hash_equals`.
  - No hay secretos ni SQL crudo, y el `whereRaw('1 = 0')` no lleva datos del usuario.
- Alcance: solo se tocaron archivos bajo `presets/modulos/requerimientos/` y `tests/Generador/Modulos/Requerimientos/`, además de `plan.md`, que coincide con la copia sellada.

**Cambios pedidos:**

1. **`.superpowers/minimax/req-nucleo/verificacion.txt:130, 309, 437, 668, 876, 947, 1028`: ninguna corrida coincide con la salida esperada.** El plan exige `Tests: 4 passed`, `8 passed`, `5 passed`, `8 passed`, `8 passed`, `3 passed` y `36 passed` en la final. Todas las corridas dan `N warnings` ("Pest reports warnings"), con un aviso de `file_get_contents(/home/cesar/ai-worktre…` que sale cortado y no se ve a qué archivo apunta.
   - El mismo aviso aparece en tests que ya existían (`LosTestsDelGeneradorNoViajanTest`, `MigracionesPortablesTest`). Lo probable es que sea del entorno, por ejemplo que falte `.env` en el worktree, pero no está demostrado.
   - Corrección:
     - Volver a correr un archivo con `--display-warnings` para ver la ruta completa.
     - Eliminar la causa sin tocar `pest.sh` ni nada versionado. Si es `.env`, basta un `cp .env.example .env` sin commitear.
     - Repetir con `verificar.sh` todas las verificaciones de las tareas 1 a 6 y la final, hasta que digan literalmente `Tests: N passed`.
     - Si la causa no se puede eliminar, dejarla documentada en `bloqueo.md` con la ruta exacta y la prueba de que también sale en `main`, para que se decida si se acepta.

2. **`verificacion.txt:1032-1087`: la verificación final falló y se repitió sin diagnóstico.**
   - La primera corrida de `MigracionesPortablesTest` falló con `migrate:reset dejó tablas del proyecto: users, …`. La segunda pasó con el mismo comando y sin cambio de código.
   - Ese test y `MigracionesDelModuloTest` usan la misma base, `sistema_portabilidad_test`, y la falla vino justo después de correr la suite del módulo. Puede ser contaminación causada por el módulo.
   - Corrección:
     - Reproducir en serie: la suite del módulo y enseguida `MigracionesPortablesTest`, dos veces seguidas.
     - Si se repite, encontrar qué estado deja el módulo y arreglarlo en el código del módulo, no en los tests del plan.
     - Si no se repite, registrar las dos secuencias en verde y explicar la causa probable en el informe.

3. **`presets/modulos/requerimientos/src/Policies/RequerimientoPolicy.php:42`: el commit 075b5d0 cambió una regla de acceso sin test que la cubra.**
   - El plan define `update` como: mismo tenant, permiso `update_requerimiento` y requerimiento sin sellar. La implementación agrega la condición `view()` (dueño o permiso `view_any_requerimiento`).
   - Es más restrictivo y cierra un IDOR real, así que el cambio se queda. Pero ningún test lo cubre: revertir esa línea deja los 3 tests de `PolicyTest` en verde.
   - Corrección: agregar en `tests/Generador/Modulos/Requerimientos/PolicyTest.php` un test nuevo, sin tocar los tres del plan. Debe cubrir:
     - Un usuario del mismo tenant con `update_requerimiento`, que no es solicitante ni tiene `view_any_requerimiento`: `can('update', $this->req)` da `false`.
     - El mismo usuario, después de recibir `view_any_requerimiento`: da `true`.
   - Registrar el rojo (con la línea revertida) y el verde con `verificar.sh`.

4. **`presets/modulos/requerimientos/src/Consola/VencerEmergencias.php:28-41`: el comando puede saltarse emergencias cuando hay más de 1000.**
   - `->each()` recorre por páginas con desplazamiento (`forPage`), y cada vuelta cambia el `estado` que la consulta usa como filtro. Las filas que vencen salen del conjunto, la página siguiente se corre y con más de 1000 emergencias vencidas se salta un bloque entero en cada corrida.
   - Corrección: reemplazar `->orderBy('id')->each(...)` por `->lazyById(200)->each(...)`, o por `chunkById`. Agregar a `TransicionesTest.php` un test nuevo que lo pruebe:
     - Con `Config::set` o un tamaño de bloque chico (por ejemplo, 2).
     - Con 3 emergencias vencidas.
     - Que afirme `Vencidas: 3` en una sola corrida.

VEREDICTO: CAMBIOS
