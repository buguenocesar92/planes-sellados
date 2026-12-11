## Revisión de `snapshot-topes`, ronda 1

**Cumplimiento del plan**

- **Pruebas.** `tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php` coincide línea por línea con el contenido que exige el plan. No se cambió ninguna aserción ni ningún dato.
- **Rojo.** En el rojo registrado fallan exactamente las cinco pruebas previstas: las tres de 413 (respondían 419 y 500) y las dos de `Retry-After`. Las cuatro pruebas candado ya pasaban.
- **Orden de comprobación** en `app/Http/Middleware/SnapshotDeLivewireBienFormado.php:80-107`, conforme a la Decisión 5:
  - El tope de tamaño se mira con `getContent()` antes de `input()`.
  - Si `components` no es una lista, se deja pasar sin contar y termina en el 404 cobrado de siempre.
  - Después va el conteo de componentes y, en una pasada sin decodificar nada, el conteo de `calls` por componente (líneas 125-148).
  - Luego la forma y por último los checksums.
- **413 sin cobro.** El 413 se responde con `abort(413)` antes de `RateLimiter::hit`, así que no gasta cupo.
- **Topes.** Se leen de `config('livewire.payload.*')` en cada petición; `null` significa sin tope y, si hay valor, se compara contra `(int)` del valor. No guarda estado en propiedades, así que no hay riesgo con Octane.
- **429.** Lleva `Retry-After` con `max(1, RateLimiter::availableIn($llave))`. El 404 y el 419 no llevan la cabecera.
- **Docblock.** Explica los tres topes, de dónde salen, por qué 413 sin cobro y el `Retry-After`, con la frase exigida («antes de decodificar los snapshots y de calcular HMAC»).
- **Documentación.** `docs/seguridad/limites-de-intentos.md` y la entrada del `CHANGELOG.md` en `### Seguridad` cumplen; la entrada termina en «**Al desplegar:** nada.».
- **Alcance.** El diff solo toca los 4 archivos previstos. No hay cambios en `config/`, `vendor/`, otros middleware, otras pruebas ni en las rutas que el plan marca como no tocar.
- **Commits.** Los mensajes son exactamente los del plan y no llevan atribución a IA.

**Verificaciones** (cotejadas contra el diff y las pruebas, no solo leídas de `verificacion.txt`)

| Etapa | Qué se corrió | Resultado |
|---|---|---|
| Tarea 1, rojo | Prueba nueva sola | Salida 2 (rojo esperado) |
| Tarea 1, verde | Prueba nueva más las dos existentes de snapshots | Salida 0 |
| Tarea 2 | Pest de `tests/Feature/Seguridad` y el `grep` de la documentación | Salida 0 en ambos |
| Final | Pest ampliado, PHPStan sin errores, Pint en PASS, `red-team-fuzzer` y `universal-pattern-detector` con 0 hallazgos | Salida 0 en todos |

Los avisos `file_get_contents(/app/.env)` que aparecen en la salida son ruido conocido del worktree, no fallos.

**Seguridad**

- La respuesta 413 no revela el contenido ni el checksum.
- No aparece ninguna superficie nueva de inyección, IDOR o SSRF, ni secretos en el código.
- Que el 413 no cobre en el cupo es la decisión explícita del plan: el trabajo que se ahorra es decodificar los snapshots y calcular el HMAC.

**Lo que no puedo comprobar desde aquí:** el retiro de los contenedores `seg-mfa-db-*` y `seg-mfa-redis-*` de este worktree. Es limpieza del entorno y no afecta la entrega.

No hay ítems de cambio.

VEREDICTO: APROBADO
