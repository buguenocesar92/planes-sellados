# seguridad-graneros: cierre de turno lento en la app de terreno (23-nov-2026)

Estado: **APROBADO (Claude), con PR #299 a develop** (https://github.com/muni-graneros/seguridad-graneros/pull/299). Hubo cuatro rondas: `cierre-turno-app`, `-r2` (el rastro y las esperas en serie), `-r3` (el test de canales que quedó viejo) y `-cierre` (verificación completa sobre la base develop 80d87279). La ronda 1 tiene un bloque cortado por falta de memoria y por eso se rehízo la verificación en `-cierre`.

## Causa raíz (evidencia de producción, log de Caddy de seguridad)
- 19:50:41: el `POST /api/patrullero/turno/cerrar` llegó y el servidor cerró el turno 4 (200 en 0,062 s), así que el tablero lo sacó al instante.
- Entre la preflight (19:50:28) y el POST pasaron unos 13 s de red lenta. `pedir()` corta a los 15 s (`resources/app-terreno/api.js:592`, `AbortSignal.timeout(15_000)`), así que la app tomó el cierre por fallido.
- `cerrarTurno()` (`resources/app-terreno/turno.ts:4274-4429`) no comprueba si el servidor ya cerró. El reintento (19:51:33) recibió 403 de `SoloPatrulleroConTurno` (`routes/api.php:160`), que corre antes de `AccionIdempotente`.
- La app no recibe ningún aviso de cierre: `TurnoActualizado` solo va a `central`. Se enteró por el sondeo de las 19:52:10 (unos 1,5 min), y el patrullero volvió a ingresar a las 19:53:54.
- Ningún camino de cierre escribe en `activity_log` (`app/Models/Turno.php`, `sellarCierre()`).

## Qué se construyó (rama `bugfix/claude-cierre-turno-app-20261123`, sin push)
1. `86d8d65f`: bitácora `activity('despacho')`, evento `turno_cerrado`, en los tres caminos de cierre. Solo guarda `estado`.
2. `2b091652`: el aviso `TurnoCerrado` (`turno.cerrado`) va a `turno.{id}` y al canal de cada ocupante, emitido desde `TurnoObserver`.
3. `d56003e8`: la app comprueba si el servidor ya cerró el turno tras un tiempo agotado o un 403, y relee el turno al instante cuando llega `turno.cerrado`.
4. `5c5ddb13` y `b3a8191f`: «Cerrando turno…» en el botón, con un estado anunciado. Sin señal, el cierre sigue sin encolarse (decisión vigente: el odómetro debe ser el de esa hora). El aviso de texto existente queda cubierto por un test.

## Verificación registrada
- Rojo y verde de las tareas 1 a 4.
- Final de Pest (archivos afectados más `tests/Feature/Api`): exit 0.
- Falta, porque se cortó en curso: `npx vitest run` completo, `tsc --noEmit`, phpstan, pint y los dos escáneres. Tampoco hay `reporte.md`, `revisar`, push ni PR.

## Latencia
- Antes: unos 89 s, de 19:50:41 a 19:52:10.
- Después: al instante, por el aviso o por la comprobación tras el error. Esto está cubierto por tests sin avanzar timers; falta medirlo en un teléfono.

## Verificación final (`-cierre`)
- Vitest completo: 3574 pruebas pasan.
- Pest: las suites afectadas más `tests/Feature/Api`, 115 pruebas.
- `tsc --noEmit`, PHPStan, Pint y los dos escáneres: exit 0.
- Commits de r2: 6bb75efc, 2db7cc1f, 72552a8b. Commit de r3: ef3b94c9.
- `api.js` (r2): `@@ -1603,0 +1604,14 @@` (la bandera y `pausarElRastro()`) y `@@ -1623 +1637 @@` (la condición de salida de `entregarElRastro()`).

## Pendiente
- Capturas de antes y después en un teléfono: no se hicieron, porque la app nativa no corre en este entorno.
- Medir la latencia en el teléfono real. Antes eran unos 89 s; ahora los tests lo muestran inmediato.
- Mandar el rastro después del cierre no es posible: el servidor contesta 403 con el turno cerrado y la política de perderlo al cierre sigue vigente.

## Coordinación con dev-23 (corte MFA en el APK)
- **`resources/app-terreno/api.js`: SIN cambios.** El interceptor de autenticación, el token y el login no se tocaron.
- Cambios en la app, todos contenidos:
  - `resources/app-terreno/tiempo-real.js`: una sola línea en `escucharPatrullero()` (línea 292 nueva), `.listen('.turno.cerrado', …)`.
  - `resources/app-terreno/tiempo-real.d.ts`: `alCerrarTurno?` en `OyentesDelPatrullero`.
  - `resources/app-terreno/turno.ts`:
    - `oyentesDelPatrullero()`, con el manejador `alCerrarTurno` (unas 1004-1016).
    - Una función auxiliar nueva de reconciliación después de `anotarPeticion()` (unas 1733-1764). Hace una sola lectura de `GET turno` con el `pedir()` existente.
    - `accionesDelTurno.cerrarTurno()`: bandera `cierreEnCurso`, aviso «Cerrando turno…» y reconciliación en el `catch` (unas 4248, 4325-4331, 4409-4410, 4451-4467).
  - `resources/app-terreno/ui/CierreDeTurno.tsx`: el texto del botón y el estado mientras `ocupado`.
