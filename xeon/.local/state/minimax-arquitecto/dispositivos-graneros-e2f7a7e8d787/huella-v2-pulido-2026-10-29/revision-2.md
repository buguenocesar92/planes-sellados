## Revisión ronda 2: huella-v2-pulido

**Ítems de la revisión 1:**

1. **Test que no distinguía la guarda: corregido.**
   - `HuellaDeCuenta.php:44-52` ahora lee `self::clave()` antes de `normalizar()`. `hmac()` recibe la clave como parámetro y el docblock está actualizado. Coincide al pie de la letra con el Paso 1.2 del plan.
   - `LlaveDeCuentaDelLimitadorTest.php` coincide con el contenido del plan: el caso NBSP salió del dataset con clave vacía y pasó a un test propio con clave válida (NBSP y BOM+em-space).
   - Revisé cada corrida contra el código, no solo contra lo que dice `verificacion.txt`:
     - **Rojo (`verificacion.txt:96`):** `3 failed, 20 passed`. Los 3 fallos se deben a que se lanza el mensaje de correo vacío en vez de `APP_KEY ausente…`, que es justo lo que predice el orden viejo.
     - **Verde (`:140`):** `34 passed`.
     - **Mutación con el `Ingresar.php` de `6a336fb` (`:250`):** `5 failed, 6 passed`. Los 5 fallos son `RuntimeException` desde `HuellaDeCuenta.php:49`, que es la nueva línea `self::clave()`. Ahora el test sí detecta si se quita la guarda.
     - **Restauración y vuelta a verde (`:254`, `:271`):** `Ingresar.php restaurado a HEAD` y luego `11 passed`.
   - `toThrow(RuntimeException::class, 'APP_KEY ausente o vacía')` comprueba la clase y el mensaje, así que el test nuevo del helper no pasa por un motivo equivocado.
2. **`strix-guard.sha256`:** se dejó sin tocar y documentado en `verificacion.txt:1-10`, como permite el plan. La línea 1 suelta desapareció. El commit `820f080` lista solo los 3 archivos previstos.
3. **Pest filtrado:** ya no hay `--no-ansi`. Cada bloque va precedido de su `$ comando` y los 4 archivos relacionados dan `68 passed` (`:364`).
4. **Fallos de la suite:**
   - La suite completa termina en `3 failed, 980 passed` (`:1718`) y las 3 trazas están completas.
   - Las corridas en la rama y en la base `6a336fb` dan los mismos 3 tests fallidos (`:1797`, `:1878`).
   - El `git diff --stat` contra lo que prueban esos tests sale vacío (`:1897`).
5. **MariaDB:**
   - `docker run … mariadb:11` con nombre y puerto únicos (`:281`).
   - `MariaDB lista en 15s`.
   - Las variables de BD aparecen sin la contraseña.
   - Al final, `docker stop` y un `docker ps` vacío (`:1898-1900`).

**Observación, no bloqueante:** el `diff` literal del plan salió con 1 (`verificacion.txt:1888-1896`). Según el plan, eso obligaba a escribir `FALLO NO EXPLICADO`, y MiniMax en cambio agregó una comparación sin duraciones. Lo comprobé en la salida cruda: las líneas `⨯` de base y rama nombran los mismos 3 tests y solo cambian los tiempos (`0.01s`/`0.02s`, `0.50s`/`0.79s`, `0.14s`/`0.15s`). El error está en el plan, que no previó que las duraciones forman parte de esas líneas. La desviación se hizo a la vista y es correcta. Escribir `FALLO NO EXPLICADO` habría sido falso.

**Resto del alcance:**
- `Ingresar.php` y la migración solo tienen los cambios de los commits de la ronda 1.
- No se tocaron listeners, `normalizar()`, `clave()` ni los tests de seudonimización o registro.
- Pint pasa y PHPStan da `[OK] No errors`.
- Los mensajes de commit están en español y no mencionan IA ni llevan `Co-Authored-By`.
- No hay secretos en el código ni en la verificación.
- Que ahora los callers propaguen `RuntimeException` sin `APP_KEY` es el comportamiento que buscaba el plan (falla cerrado).

**Pendiente tuyo:** `.githooks/strix-guard.sha256` sigue modificado y sin commitear. Es el pin del escáner que compara `pre-push`. Tienes que decidir si lo commiteas o lo restauras.

VEREDICTO: APROBADO
