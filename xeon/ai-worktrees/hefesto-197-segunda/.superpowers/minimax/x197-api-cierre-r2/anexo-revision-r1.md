**Revisión de x197-api-cierre-r2 (segunda casa sobre e9f372c3..8b71c6ac)**

**Lo que pedía el plan se cumplió.** Los cinco comandos del plan están en `verificacion.txt` y todos terminan con exit 0:
- Tarea 1: las seis clases de test salen `PASS` en el job «Pint + Pest» de e4326739. Que corran en la cabeza del PR y no en 8b71c6ac es una limitación que el propio plan ya declara.
- Final: `red-team-fuzzer` y `universal-pattern-detector` dan 0 ALTO y 0 MEDIO; HEAD está en 8b71c6ac sin cambios locales; `FINAL-OK 197 e4326739…`.
- No hay cambios fuera de alcance: el diff del rango coincide exactamente con los 5 commits de `log.txt`.

**El código del rango está bien:**
- La firma propia del comprobante, con kid y claves previas, funciona; un comprobante alterado o con un kid desconocido no verifica.
- La URL del gatekeeper ya no acepta un salto de línea ni otro host al final.
- El listado del portal hace las mismas consultas con 2 que con 8 requerimientos y cuenta las clarificaciones pendientes con la misma regla que la máquina de estados.
- El test de CSRF fuerza la protección real y verifica que un POST con el token correcto pasa.
- No hay secretos en el código, IDOR, SSRF ni inyección.

**Lo que hay que cambiar, en los tests.** El plan prohíbe tocar código en este carril, así que ambos ítems van a un carril nuevo:

1. `tests/Generador/Modulos/Requerimientos/BloqueoAprobarTest.php:569-572` — el test no prueba el `lockForUpdate()` de `RequerimientoTransiciones.php:105`, aunque el commit dice que sí. Si se quita `->lockForUpdate()`, el test sigue en verde. Con la fila bloqueada por la otra conexión, la transición choca igual con el error 1205 por dos caminos: el insert de `sellar()` en `req_versiones` (su clave foránea pide un bloqueo sobre la fila padre) y el `UPDATE` de `$fresco->save()`.
   **Corrección:** después de `->and($error->errorInfo[1] ?? null)->toBe(1205)`, agregar
   `->and(strtolower($error->getSql()))->toContain('for update')->toContain('req_requerimientos')`.
   Así el timeout tiene que ocurrir en la lectura bloqueante. Hay que confirmar que el test falla al quitar `->lockForUpdate()` y vuelve a pasar al reponerlo.

2. `tests/Generador/Modulos/Requerimientos/BloqueoAprobarTest.php:548-550` y `limpiarBloqueo` (`:509-522`) — el test cierra la transacción de `Arranque::preparar()` con commits, pero la limpieza no borra todo lo que quedó guardado:
   - el rol `solicitante` creado con `Role::findOrCreate` (`:538`) queda en la base de pruebas y puede afectar a otros tests;
   - si algo falla entre `:539` y `:555`, antes de entrar al `try`, la limpieza no corre.

   **Corrección:**
   - mover la creación del usuario y del requerimiento dentro del `try`, con `$u` y `$r` iniciados en `null` antes;
   - en `limpiarBloqueo`, borrar también el rol si este test lo creó: guardar `$rolNuevo = ! Role::where('name', 'solicitante')->exists()` antes de crearlo y, si es `true`, borrarlo con `Role::findByName('solicitante', 'web')->delete()`, que también quita sus asignaciones;
   - vaciar la caché de permisos con `app(\Spatie\Permission\PermissionRegistrar::class)->forgetCachedPermissions()`.

VEREDICTO: CAMBIOS
