# Desviación: el comando de PHPStan con ruta explícita no puede salir 0

No bloquea la Tarea 1. El test, Pint y PHPStan del proyecto están en verde.

## Qué pasa
El plan pide `phpstan analyse … tests/Feature/IngresoConElMismoTrabajoTest.php` con salida 0, suponiendo
que si `phpstan.neon` no incluye `tests/` saldría 0 o «No files found». No es así: `phpstan.neon` tiene
`paths: [app]`, pero una ruta explícita anula `paths` y analiza el test. Salida 1.

## Medición (misma configuración, `--error-format=raw`)
- Versión de HEAD (c299a171), copiada a un directorio temporal: **47 errores**.
- Con el cambio: **49 errores**.
- Los 2 de diferencia salen del texto literal que el plan manda pegar:
  - `method.notFound`: `travelTo()` sobre `test()` (tipo `TestCall|HigherOrderTapProxy`). En ejecución
    existe: los 6 casos pasan, así que no hizo falta la alternativa `Carbon::setTestNow`.
  - `missingType.iterableValue`: `consultasEnVentanaNueva(): array` (igual que `consultasDelRechazo`, ya en HEAD).
- Todos son del mismo ruido de tipado de Pest. No se corrigen: el plan exige el bloque exacto y no tocar
  el resto del archivo; no se añaden ignores ni baseline.

## Puerta real
`./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` sin rutas (el mismo alcance que
`.github/workflows/ci.yml:347`): `[OK] No errors`, salida 0, registrado como tarea 1.

## Registro
El bloque en rojo del comando con ruta explícita queda en `verificacion.txt` **sin editar ni retirar**.
Si la compuerta lo rechaza, decide el arquitecto (corregir esa verificación del plan).
