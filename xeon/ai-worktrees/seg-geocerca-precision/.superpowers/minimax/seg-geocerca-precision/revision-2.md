**Revisión 2 — seg-geocerca-precision**

Sin ítems de cambio. El ítem de la revisión 1 (Tarea 0 sin verificación en verde) está corregido: `verificacion.txt:918-919` registra `test -d vendor && test -d node_modules && test ! -e .env` con `exit=0`.

**Cumplimiento del plan (contrastado con el diff)**
- **Tarea 1, regla:** `app/Support/Territorio/IngresoEnLaZona.php:74-81` rechaza con `UBICACION_IMPRECISA` antes de medir la distancia, con el texto exacto de la decisión 2 y la precisión acotada a 99 999. El orden sin ubicación → precisión → distancia se conserva.
- **Tarea 1, contraseña:** `TokenTerrenoController.php:134-171` sólo dice antes de la cuenta «sin ubicación». La mala precisión pasa por el cupo de fallos y responde lo mismo con la clave buena, la mala y la cuenta inexistente; la clave acertada devuelve su reserva.
- **Tarea 1, huella:** `HuellaIngresoController.php` dice el rechazo sólo tras la firma válida, con `metodo: huella`. El 429 se devuelve (no se lanza) dentro de la transacción y sale con `no-store`.
- **Tarea 1, cupo:** `LimiteDeIntentos::cobrarALaPrecision()` usa la llave `intentos:precision:{id}` y sólo se cobra con la cuenta comprobada. Agotado, no escribe otra fila en la bitácora. El tope está acotado 1–60 y declarado en `config/despacho.php` y `.env.example`.
- **Tarea 2:** los cinco puntos están (CHANGELOG, los cuatro ajustes de `DESPLIEGUE.md`, `limites-de-intentos.md`, §12 del spec y `api-geocerca.test.ts`).
- **Tests:** coinciden con los del plan. Se eliminaron sólo (2.8), (2.8b), (2.13) y (h) antiguos; (2.8c) y (2.9) quedaron intactos.

**Verificación**
- El rojo de la Tarea 1 falla por el motivo correcto (200 donde se espera 422, método inexistente), con 14 fallos.
- Verde de Tarea 1 y Tarea 2, Pint, suite final (2 274 aserciones), PHPStan sin errores, Vitest 8/8 y `red-team-fuzzer` con 0 ALTO / 0 MEDIO: todos con `exit=0`.
- `universal-pattern-detector` deja 4 BAJO, todos de tamaño de archivos y métodos que ya existían.
- Los WARN de `file_get_contents(/app/.env)` son ruido del worktree sin `.env`.

**Seguridad y alcance**
- **Inyección, IDOR, SSRF, secretos:** nada nuevo. La llave del cupo sale del id del usuario ya autenticado, y la bitácora guarda sólo `precision_m` entero, sin coordenadas ni distancia (tests 2.8d y h).
- **Valores extremos:** `1e999` pasa `numeric` como INF y queda acotado a 99 999.
- **Fuera de alcance:** el diff no toca rutas, `bootstrap/app.php`, migraciones, `android/` ni código de producción de la app.

**Observaciones no bloqueantes**
- El plan (§1.3) preveía que (h3) y (h7) fallaran en rojo, y pasaron. Es un error de predicción del plan: antes del cambio la firma alterada ya daba `huella_no_valida` y el teléfono revocado ya daba 403. No hay nada que el constructor deba corregir.
- Con el cupo de precisión agotado, el 429 sólo sale con la clave buena (con la mala sigue el 422 hasta el cupo de fallos). Es la asimetría por conteo que el plan ya acepta en su «Crítica».
- Es zona sensible (autenticación de terreno): según el plan, esta aprobación queda provisional hasta que la confirme otra casa.

VEREDICTO: APROBADO
