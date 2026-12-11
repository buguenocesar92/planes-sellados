**Revisión ronda 2 — seg-run-hash**

Los dos ítems de la ronda 1 quedaron corregidos. No encontré ítems nuevos ni cambios fuera de alcance.

1. **`updated_at` en la migración: corregido.**
   - `database/migrations/2026_11_30_120000_minimizar_evidencia_de_cedula_presencial.php:48` ahora pone `$solicitud->timestamps = false;` antes de `save()`. Mantiene `save()`, así que el cast vuelve a cifrar, y no usa el query builder.
   - m1 fija `updated_at` en `2026-01-01` y compara `updated_at`, `created_at`, `estado`, `detalle`, `recibida_en` y `vence_en` antes y después de `up()`.
   - `verificacion.txt` lo respalda. Primero hay un rojo de m1 (`updated_at` pasó a `2026-11-30 10:41:09`). Después el Pest de la Tarea 2 sale en 0, y el de la verificación final también.

2. **v3 sin cobertura de `metodo` y motivo: corregido.**
   - Los cuatro resultados (`$sinTitular`, `$sinRun`, `$invalido`, `$ajeno`) afirman `metodo` igual a `'cedula_presencial'`.
   - `$sinTitular` afirma además su motivo, `'faltan el titular o el RUN leído de la cédula'`.

Lo que me había quedado sin comprobar tampoco falla. `! grep -rn run_hash app tests --exclude-dir=Privacidad` quedó registrado con `verificar.sh` y sale en 0. Eso es una corrida de MiniMax, y no pude re-ejecutar el grep. Los otros registros finales (PHPStan, `red-team-fuzzer`, `universal-pattern-detector`) salen en 0 y no tienen hallazgos. Cada comando tiene su bloque de inicio y de fin.

No hay hallazgos de seguridad. El cambio incremental son una línea en la migración y aserciones de test, sin inyección, IDOR, SSRF ni secretos nuevos.

Los WARN de `/app/.env` en los resultados son ruido conocido del entorno del worktree, no una regresión.

VEREDICTO: APROBADO
