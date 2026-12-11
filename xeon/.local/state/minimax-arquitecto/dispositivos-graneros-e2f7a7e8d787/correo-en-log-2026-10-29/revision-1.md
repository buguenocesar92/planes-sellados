**Revisión ronda 1: correo-en-log-2026-10-29 (dispositivos-graneros)**

El plan cierra con una "Decisión del arquitecto": seguir al scaffold. Por eso reviso contra esa decisión cuatro cosas que no siguen el cuerpo del plan, y no las cuento como desvíos: la API `paraRegistro`/`paraLimitador` con separación de dominio, que el helper no lance sin APP_KEY, la selección `like '%"cuenta"%'` y la fila `'"cuenta"'` en lugar del JSON corrupto. No pude abrir los commits del scaffold porque están fuera del alcance de lectura, así que no confirmé que esos archivos sean copia literal.

**Lo que está bien:**
- **Listener:** ya no escribe la clave `cuenta`, y `ip_hash` y `contexto()` quedan intactos.
- **Llave del limitador:** `Ingresar::llaveDeCuenta` usa `HuellaDeCuenta::paraLimitador`, y `llaveDelOrigen` no se tocó.
- **Migración:** no usa `config('activitylog.*')`, cubre el caso sin tabla, procesa por lotes con `chunkById(500)`, y el `update` del Query Builder no toca las fechas.
- **Commits:** son 5 y ninguno incluye `.githooks/strix-guard.sha256`, que sigue sin commitear.
- **Comprobaciones:** PHPStan y Pint salen limpios, y el grep final da `rc=1` (sin resultados).
- **Seguridad:** no encontré inyección, IDOR, SSRF ni secretos en el código.

**CAMBIOS**

1. **`tests/Feature/SeudonimizarCorreosDelRegistroTest.php:124`: faltan tests para criterios de aceptación de la Tarea 4.**
   - El plan espera 12 tests (o 10-11 si se retiran los dos opcionales por el motor). La verificación muestra 9.
   - Sin test quedan el criterio "ninguna fecha cambia" y que `down()` no haga nada.
   - Antes del `it('sin tabla de bitácora…')`, que debe seguir siendo el último por el DDL, agregar estos tres:
     - **Fechas:** el `it('no cambia las fechas de la fila', …)` del plan, líneas 530-538.
     - **`down()`:** el `it('down no hace nada: el correo en claro no se reconstruye', …)` del plan, líneas 558-564.
     - **Misma huella que el listener:** el `it('la huella de la migración es idéntica a la que guarda el listener hoy', …)` del plan, líneas 449-459.
   - Al copiarlos, usar `filaDeBitacora` y `require database_path(MIGRACION_CUENTA_HASH)`.
   - Volver a correr el archivo y agregar la salida a `verificacion.txt`.

2. **`tests/Feature/RegistroDeAccesosTest.php:55-62`: el test "un correo que no es texto…" no detecta el bug.**
   - En la verificación, con el listener revertido, este test siguió en verde ("3 failed, 5 passed"). Con el bug, la clave `cuenta` se escribe con el arreglo y `cuenta_hash` igual queda en null, así que el test pasa.
   - Agregar `->and($registro->properties->has('cuenta'))->toBeFalse()` al `expect`.
   - El plan también pedía cubrir en el listener los casos `''` y `'   '`. Convertir el test `no crea una huella…` de las líneas 45-53 en un dataset `[[]]`, `[['email' => '']]`, `[['email' => '   ']]`, `[['email' => ['no','es','texto']]]`, con las mismas tres aserciones: el registro existe, `cuenta_hash` es null y `has('cuenta')` es falso.
   - Repetir la prueba con el listener revertido y confirmar que estos casos quedan en rojo.

3. **`verificacion.txt:127-164`: la suite completa tiene fallos sin la justificación que pide el plan.**
   - La suite da "3 failed, 3 risky". La Tarea 5, paso 2, exige demostrar que esos fallos no vienen del diff.
   - **Sin justificar:** los fallos son de `HookPreCommitConPhpExcluidoTest`. El mensaje apunta a un hook global XEON que bloquea el commit en `main` dentro del repo temporal del test, pero eso no está documentado.
   - **Encabezado incorrecto:** la nueva corrida aparece bajo "== pint --test".
   - **Falta un paso:** no está la corrida del paso 1 de la verificación global (los 5 archivos juntos).
   - **Sin explicar:** el primer grep dio `rc=0`, es decir, encontró coincidencias.
   - Corrección esperada:
     - Correr `tests/Feature/HookPreCommitConPhpExcluidoTest.php` en un worktree limpio de `origin/develop`, o mostrar que falla igual sin el diff.
     - Agregar esa salida con un encabezado correcto, junto con la corrida del paso 1.
     - Anotar en una línea la causa de los fallos, los 3 tests "risky" y el `rc=0` del primer grep.

VEREDICTO: CAMBIOS
