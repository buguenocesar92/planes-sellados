**Revisión ronda 3 — `rescate-contrato-b`: sin ítems de cambios.**

Los cuatro ítems de la revisión 2 y su nota no bloqueante quedaron corregidos, así que no hay ítems `[REPETIDO]`. No ejecuté nada: contrasté el código en `7887cec1` con el plan y leí `verificacion.txt` por tramos.

**Ítems de la revisión 2**

| Ítem | Estado | Evidencia |
|---|---|---|
| 1. Lo gratis que cede se perdía con el worker por omisión | Corregido | `tests/Feature/ColasTest.php:42-45`: `trabajar()` ya no pasa `--tries`. `src/Colas/TrabajoDeRescate.php:22-36`: `maxExceptions = 1`, `failOnTimeout = true` y `tries(): 0`, como en el plan. Los dos tests nuevos están en `:72-102` y la aserción `['p1','g2','g3','g1']` quedó intacta en `:69`. |
| 2. El `catch` del panel atrapaba una excepción que nunca llega | Corregido | `src/Panel/Paginas/VerRescate.php:14` y `:144` atrapan `TransicionNoPermitida`. Test en `tests/Panel/PanelTest.php:98-110`. |
| 3. `ValidarCredencial` no era atómico | Corregido | `src/Jobs/ValidarCredencial.php:39-77` es el `handle` del plan: corte temprano, llamada al origen fuera de la transacción, relectura con candado y descarte si cambió el estado o el cifrado. Tests en `tests/Feature/CustodiaTest.php:223-265`. |
| 4. El nonce repetido en carrera respondía 409 | Corregido | `src/Verificacion/VerificadorDePrueba.php:303-321` atrapa `UniqueConstraintViolationException` y lanza `prueba_repetida`. Test con `DB::listen` en `tests/Feature/PruebaDeVerificacionTest.php:194-213`. |
| Nota: `llave-credenciales` daba 500 | Corregido | `src/Http/Controladores/LlaveCredencialesController.php:21-25` responde 503 `motor_no_configurado`. Test en `CustodiaTest.php:267-270`. |

**Rojos de esta ronda en `verificacion.txt`**

Los cuatro rojos fallan justo donde el plan lo esperaba, y no falla ningún test anterior:

- **Tarea 1 (línea 5695):** 1 fallo y 23 pasados. El test nuevo recibe 409 en vez de 422.
- **Tarea 2 (línea 6040):** 6 fallos y 15 pasados. Son el test del rescate suspendido, los cuatro del dataset y el del 503.
- **Tarea 3 (línea 6331):** 3 fallos y 2 pasados. El `§16.5` pierde `g1`, el payload trae `maxTries` nulo y el trabajo que cede dos veces se pierde. Es la marca roja que le faltaba a la Tarea 3.
- **Tarea 5 (línea 6686):** 1 fallo y 6 pasados. El test nuevo revienta con `TransicionNoPermitida` sin atrapar.

**Tarea 6 (líneas 6734 a 8480)**

Las órdenes están en el orden y con las cadenas del plan, todas con `exit=0`:

- **Pint:** `passed` dos veces, sin cambios, así que no generó commit.
- **Tareas 1, 2, 3 y 5:** 438 tests pasados (1964 aserciones) y `[OK] No errors` en cada una; Node con `# fail 0`.
- **Tarea 4:** 2 tests pasados, Node 1/1 y `git diff --stat` de `ci.yml` vacío.
- **`final`:** PHPStan `[OK] No errors`, Pest 438 pasados, Node 141 pasados y 0 fallos, gitleaks `no leaks found` en los ocho directorios.
- **Escáneres:** `red-team-fuzzer` con 0 ALTO y 0 MEDIO; `universal-pattern-detector` con 0 ALTO, 0 MEDIO y 19 BAJO, que el plan manda anotar y no seguir.

Las marcas no llevan hora. El único sello es el de gitleaks, 22:11, posterior al último commit (22:09:40), y el árbol está limpio.

**Alcance y seguridad**

- Los cuatro commits de la ronda tocan solo los nueve archivos que nombran las subsecciones 1.2, 2.1, 3.1 y 5.1. No hay cambios en `CedeAnteElPago`, `Despachador`, `Custodia`, schemas, migraciones ni `ci.yml`.
- No hay secretos en código: las llaves de los tests se generan en cada corrida. La clave del cliente sigue sin salir hacia el origen cuando el rescate no la espera, y no hay vectores nuevos de inyección, IDOR ni SSRF.
- `reporte.md` tiene las dos frases que pedía el Paso 5 de 3.1.

**Observaciones no bloqueantes**

- `.superpowers/minimax/rescate-contrato-b/reporte.md:3-4` sigue diciendo que las verificaciones finales se repitieron sobre `6e655b93`. Las de esta ronda corrieron sobre `7887cec1`, y la lista de commits no incluye los cuatro `fix` nuevos. Conviene actualizarlo en el informe de cierre.
- Con `tries() = 0` y sin `retryUntil`, un trabajo gratis espera sin tope mientras haya pago en cola. El plan lo dejó fuera de alcance, pendiente de decisión de César.
- La parada de UI de la Tarea 5 sigue vigente: las capturas del panel las toma el arquitecto y el plugin no se registra en ninguna host.
- La concurrencia real en Postgres y MariaDB (`FOR UPDATE`, carrera de nonces) sigue sin probar, porque SQLite no la reproduce. El plan la deja para la isla.

VEREDICTO: APROBADO
