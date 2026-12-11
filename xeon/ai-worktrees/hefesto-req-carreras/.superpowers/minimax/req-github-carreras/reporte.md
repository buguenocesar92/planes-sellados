# Reporte: req-github-carreras

Implementación completada en un único commit:

`7542f95 fix(requerimientos): el puente con GitHub resiste carreras de job, rama y lote`

Cambios:

- El job tolera únicamente `TransicionRechazada` causada por una carrera ya desplegada.
- La apertura de ramas usa `Cache::lock`, espera configurable con fallback seguro y traduce timeout a GitHub 423.
- La decisión del lote usa `lockForUpdate()` dentro de la transacción y refresca el modelo en memoria.
- Se agregaron las pruebas A1–A4, B1–B3 y C1–C3 del plan.

Verificaciones de Tarea 1 registradas con `verificar.sh`:

- Rojo TDD: correcto.
- Carril específico: correcto.
- Módulo completo: correcto.
- PHPStan: correcto.
- Pint: correcto.

Verificaciones finales registradas con `verificar.sh`:

- `red-team-fuzzer`: correcto, 0 hallazgos altos/medios.
- `universal-pattern-detector --with-semgrep`: correcto, 0 altos/medios y 2 bajos informativos ya contemplados por el plan.
- Árbol limpio y diff limitado a las rutas permitidas: correcto.
