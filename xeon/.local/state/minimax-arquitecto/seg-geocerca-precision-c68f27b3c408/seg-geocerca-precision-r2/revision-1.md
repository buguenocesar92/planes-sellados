Revisión de la ronda 1 contra el plan sellado: sin ítems de cambio.

**Alcance**
- El diff toca solo tres archivos: `docs/seguridad/limites-de-intentos.md`, `tests/Feature/Geocerca/IngresoEnLaZonaTest.php` y `tests/Feature/Huella/IngresoConHuellaGeocercaTest.php`.
- Nada de `app/`, `config/`, `routes/` ni `database/`; lo confirma además el `git diff --exit-code 727f32d4 -- app config routes database` registrado con salida 0.
- Dos commits, con los mensajes exactos del plan.

**Tarea 1 — cruce de endpoints (`IngresoConHuellaGeocercaTest.php:227-267`)**
- `(h6b)` y `(h6c)` usan la clave real `despacho.geocerca.reintentos_por_precision` en 3 y siguen la secuencia pedida: N−1 por un camino, luego 422 y 429 por el otro.
- Golpean los endpoints reales (`/api/terreno/token` y `/api/terreno/huella/ingresar`), no el helper.
- Prueban de verdad el cupo compartido:
  - Con llaves separadas, el cuarto intento sería 422 y no 429.
  - Una contraseña errada no cobraría el cupo de precisión, y el conteo final de `login_ubicacion_imprecisa` en 3 no se cumpliría.
  - El 429 no viene del tope propio de la huella: en `(h2)` un segundo intento con huella da 422.

**Tarea 1 — ausencia de desafío (`IngresoEnLaZonaTest.php:189-221`)**
- El desafío se guarda con `Cache::put` bajo el prefijo `terreno:desafio:` (`app/Support/Terreno/DesafioDeIngreso.php:46,58`).
- `(2.8g)` escucha `KeyWritten`, afirma cero escrituras con ese prefijo y que la respuesta no trae `desafio`.
- `(2.8i)` es el control positivo: con buena precisión da 202, trae `desafio` y registra exactamente una escritura con ese prefijo. Se llama `(2.8i)` porque `(2.8h)` ya existía.
- El contador de intentos usa otro prefijo (`terreno-desafio:`), así que no contamina la cuenta.
- `(2.8g)` no afirma aparte que no salió correo. Lo acepto: el envío solo ocurre en `respuestaConDesafio()`, el mismo método que crea el desafío.

**Tarea 2 — documentación (`limites-de-intentos.md:144-147`)**
- Conserva la frase original y agrega la excepción del cupo por precisión (`intentos:precision:{id}`), compartido por contraseña y huella.
- Es coherente con la sección «Cupo de la mala precisión del GPS» (líneas 133-140).

**Verificaciones (`verificacion.txt`)**
- Están los ocho bloques que pide el plan, cada uno con inicio y fin, todos con `exit=0`.
- Pest sobre Geocerca y Huella: 277 tests y 1506 aserciones, con `(h6b)`, `(h6c)`, `(2.8g)` y `(2.8i)` en la lista. Los WARN son el `file_get_contents(/app/.env)` del worktree, no fallos.
- `DocumentacionAlDiaTest`: 8 tests en verde.
- PHPStan: sin errores.
- `red-team-fuzzer`: 0 ALTO, 0 MEDIO.
- `universal-pattern-detector`: 0 ALTO, 0 MEDIO y 4 BAJO, todos en archivos de `app/` y `config/` que esta ronda no toca.

**Seguridad**
- Sin secretos ni datos personales nuevos; los tests usan fixtures y helpers existentes.

VEREDICTO: APROBADO
