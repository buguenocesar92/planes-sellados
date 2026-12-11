# Plazo de confirmación extendido — feria `wtRy7JllD8EOFrES4tRX` (2026-11-09)

Operación en producción autorizada por César: no borrar datos; dar tiempo a las inscripciones `por_confirmar`
hasta que exista el recordatorio. Sin datos personales en este informe: solo ids, conteos y fechas.

## Código leído (`origin/main` = `9e05f4e`, la misma imagen que corre en producción)

- `app/Ferias/Purga/PurgaDeSinConfirmar.php::plazoDe()` — el plazo es el campo `confirmarAntesDe` del documento
  (texto ISO-8601). Borra cuando `confirmarAntesDe + margen` ya pasó; margen = `config('ferias.purga_margen_horas')`,
  por omisión 24 h, mínimo 1. Sin `confirmarAntesDe` usa `creadoEn + PlazoDeConfirmacion::HORAS + margen`.
  El borrado es condicional por `updateTime`. Solo recorre ferias con espejo en `inscripciones_publicas`.
- `app/Ferias/Firebase/FirestoreRest.php::inscripcionesPorConfirmar()` — consulta `estado == por_confirmar` y lee
  solo `confirmarAntesDe` y `creadoEn` (acepta `stringValue` o `timestampValue`, ambos como texto).
- `app/Http/Controllers/Ferias/InscripcionController.php:319` — el alta escribe
  `confirmarAntesDe = now()->addHours(HORAS_PARA_CONFIRMAR)->toIso8601String()` (texto).
- `app/Http/Controllers/Ferias/ConfirmacionController.php::vencio()` — la confirmación TAMBIÉN rechaza por ese campo:
  `Carbon::parse(confirmarAntesDe)->isPast()` → página genérica de enlace inválido (sin margen).
- El plazo no vive en otro lado: `confirmarAntesDe` solo aparece en esos archivos (búsqueda en `~/Dev/muni`, sin
  tabla ni espejo en la API ni en las reglas de Firestore).

## Estado antes (lectura 2026-11-09 03:57 UTC)

| Conteo | Valor |
|---|---|
| `por_confirmar` en la feria | 72 (las 72 con `confirmarAntesDe` tipo `stringValue`) |
| Plazo ya vencido | 0 |
| Plazo vence en próximas 24 h | 0 |
| Plazo vence en 24–48 h | 72 |
| Rango de plazos | 2026-11-10T10:47:54-03:00 … 2026-11-10T19:13:34-03:00 |
| Purgables ahora / en 24 h / en 48 h | 0 / 0 / 0 (la purga habría empezado 2026-11-11 10:47 -03) |

¿Ya se purgó alguna? **No.** Logs `laravel-2026-11-04..09.log` y `laravel.log`: todas las líneas `ferias.purga`
tienen `"borradas":0` (esta feria: 103 líneas, todas en 0), 0 líneas `ferias.purga.error`. `activity_log`: 0
registros de purga (el comando no escribe ahí).

## Respaldo

`respaldo-plazos-por-confirmar-20261109/plazos-wtRy7JllD8EOFrES4tRX.json` — 72 objetos `{id, confirmarAntesDe}`,
ids únicos, archivo 600 en directorio 700.

## Cambio

PATCH a `ferias/wtRy7JllD8EOFrES4tRX/inscripciones/{id}` con `updateMask.fieldPaths=confirmarAntesDe` y
`currentDocument.updateTime=<el leído>`; valor `{"stringValue": "2026-11-16T23:59:00-03:00"}` (mismo tipo que el
original). Solo documentos de esa feria devueltos por la consulta `estado == por_confirmar`.

Resultado: escritas 72 · saltadas por cambio 0 · saltadas por tipo 0 · errores 0.

## Estado después (03:58 UTC)

72 `por_confirmar`, 72 con `confirmarAntesDe = 2026-11-16T23:59:00-03:00`, 0 vencidas, 0 purgables.

`php artisan ferias:purgar-sin-confirmar --simular` en `ferias-api-graneros-app-frankenphp` (00:58:13 -03):
`Vencidas: 0 · Borradas: 0 · Con cambio: 0 · Sin fecha: 0 · Errores: 0`, rc=0; línea de log de la feria con
`"vencidas":0,"simulacion":true`. (Antes del cambio también daba 0: no había nada vencido todavía.)

## Efectos

- **Purga:** con margen 24 h, ninguna de estas 72 se borra antes de **2026-11-17 23:59 -03**.
- **Enlaces antiguos:** sí funcionan. `vencio()` solo mira `confirmarAntesDe`, y `tokenHash` no se tocó, así que el
  enlace original del correo confirma hasta 2026-11-16 23:59 -03 (mientras siga `por_confirmar` y la feria no esté
  terminada, `FechaFeria::terminada`).
- Pendiente para el recordatorio: el testigo no se guarda (solo su huella), así que un correo de recordatorio con
  enlace nuevo tendrá que generar testigo nuevo y reescribir `tokenHash` (invalida el enlace viejo), o reenviar sin
  enlace. Las inscripciones nuevas de esta feria siguen naciendo con 48 h: esta extensión no las cubre.
