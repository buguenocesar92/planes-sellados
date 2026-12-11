**Revisión ronda 1 — seg-run-hash**

El núcleo cumple el plan: la evidencia nueva es la mínima, los rechazos no cambiaron, la migración limpia por Eloquent sin tocar triggers ni `vendor/`, y el CHANGELOG está en «Sin publicar → Seguridad». `verificacion.txt` trae todos los bloques pedidos y el último de cada comando sale en 0; los rojos coinciden con el diff. Aun así quedan dos ítems.

1. **`database/migrations/2026_11_30_120000_minimizar_evidencia_de_cedula_presencial.php:48`** — `$solicitud->save()` pisa `updated_at` de cada solicitud limpiada.
   - Qué está mal: el plan (Tarea 2, implementación) dice «No tocar … otras columnas». `Solicitud` usa los timestamps por defecto, así que la migración reescribe la fecha de última modificación de un expediente ARCOP. Ningún test lo detecta.
   - Corrección: poner `$solicitud->timestamps = false;` justo antes de `$solicitud->save();`. Se mantiene `save()` para que el cast vuelva a cifrar; no usar el query builder.
   - Test: en `tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php`, m1, fijar un `updated_at` antiguo en la fila (a) antes de `up()` (por ejemplo `DB::table('privacidad_solicitudes')->where('id', $vieja->getKey())->update(['updated_at' => '2026-01-01 00:00:00'])`). Después de `up()`, afirmar que la fila cruda de (a) conserva idénticos `updated_at`, `created_at`, `estado`, `detalle`, `recibida_en` y `vence_en`.
   - Registro: volver a correr con `verificar.sh` el Pest de la Tarea 2 y el de la verificación final.

2. **`tests/Feature/Privacidad/VerificacionPresencialCedulaTest.php:76-83`** — v3 no cubre «mismo `metodo` y mismo motivo» en los tres rechazos.
   - Qué está mal: solo `$sinTitular` afirma `metodo`, y `$sinTitular` no afirma su motivo. Un cambio de `metodo` en «RUN inválido» o «RUN ajeno» pasaría en verde.
   - Corrección: afirmar en los cuatro resultados (`$sinTitular`, `$sinRun`, `$invalido`, `$ajeno`) `->metodo` igual a `'cedula_presencial'`. Añadir además `$sinTitular->evidencia['motivo']` igual a `'faltan el titular o el RUN leído de la cédula'`.

**No pude comprobar:** este cliente no tiene grep, así que no confirmé que no quede otro `run_hash` en `tests/` o `app/`. Leí a mano `CeseDeTratamientoTest`, `ArcopListoTest` y `AcreditarEdadArcopTest` y no lo afirman. No existe `reporte.md`, lo que es coherente con «nada que ajustar». Conviene que MiniMax registre `verificar.sh seg-run-hash final '! grep -rn run_hash app tests --exclude-dir=Privacidad'` para dejarlo probado.

**Sin hallazgos de seguridad:** no hay inyección, IDOR, SSRF ni secretos. La entrada de bitácora lleva solo conteo, motivo y autorización, sin titular ni hashes. No hay cambios fuera de alcance en el diff.

VEREDICTO: CAMBIOS
