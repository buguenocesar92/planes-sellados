# ferias-api-graneros — un-rut-endurecer (endurecer «un RUT, una inscripción»)

Rama `hotfix/claude-un-rut-endurecer-20261110` · worktree `~/Dev/muni/.worktrees/api-un-rut-endurecer-20261110`
· base `7b933c2` · plan `.superpowers/minimax/un-rut-endurecer/plan.md` (sellado, v1).

**Todo queda en local**: sin push, sin PR, sin merge, sin despliegue y sin Telegram (el plan los deja fuera de
alcance sin autorización explícita).

## Estado de la aprobación

- **Codex (ronda 1)**: `revision-1.md`, VEREDICTO: APROBADO — salida 0. Final: el diff no toca zonas sensibles
  (ni migraciones, ni rutas, ni auth, ni CI, ni infraestructura, ni CSP), así que la aprobación de Codex cierra
  la cadena de la sesión MiniMax (Codex → Gemini → Copilot → MiniMax).
- **Revisión (ronda 2)**: `revision-2.md`, VEREDICTO: CAMBIOS — un solo hallazgo, en el test (abajo).
- **Compuerta de entrega**: `comprobar-entrega.sh` sale 0 (34 bloques `### VERIFICAR` completos, ninguna
  verificación interrumpida, los dos escáneres en verde, nada sin commitear).

## Ronda 2: qué pidió la revisión y qué se hizo

`revision-2.md` pidió un cambio y nada más: en `tests/Feature/Ferias/ModificarDatosTest.php:281` la aserción
negativa usaba `assertNotSentTo()` con un `AnonymousNotifiable` nuevo, y el `use` de esa clase quedaba sin
efecto. Se cambió a la macro propia del repo (`Notification::assertNotSentOnDemand`, `tests/Pest.php:40`), que
es lo que prescribe el plan textualmente, y se fue el `use` que PHP 8.5 marcaba como sin efecto.

Commit: `53f68a5` — `fix(ferias): el aviso con puesto asignado se comprueba con assertNotSentOnDemand`.

**Una precisión sobre el motivo del hallazgo** (medida, no supuesta): en Laravel 13 la forma anterior **también
atrapaba** el aviso con campos incorrectos. `AnonymousNotifiable::getKey()` devuelve `null` para toda instancia,
así que `NotificationFake::sent()` mira el mismo cubo de notificaciones «a demanda» que usa la macro
`assertNotSentOnDemand`. Mutado el producto (el aviso llevaba los cuatro campos en vez de `['telefono',
'email']`), la forma vieja falló con «actual size 2 matches expected size 0». O sea: el cambio es de forma y de
consistencia con el plan, no un agujero de cobertura que la forma anterior dejara abierto. El rojo deliberado
queda registrado igual, porque sirve para probar que la aserción no es vacua.

Verificación de la ronda 2 (con el entorno propio: PHP 8.5 del host por envoltorio y `pest-unrut-db` en el puerto
3402): suite completa **3180 pasaron, 20 saltadas, 0 fallos** · `npm run test:js` 31/0 · PHPStan nivel 8
`[OK] No errors` · Pint `passed` · `red-team-fuzzer --base 7b933c2 .` 0 ALTO, 0 MEDIO ·
`universal-pattern-detector --with-semgrep --base 7b933c2 .` 0 ALTO, 0 MEDIO.

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 (A-1) | El mensaje de éxito dice qué hacer si el correo no llega: «…Si en 30 minutos no te llega, acércate a la Municipalidad de Graneros con tu cédula de identidad». Sigue siendo idéntico con el RUT libre y con el RUT ocupado | `71db8ba` |
| 2 (M-1) | Con el puesto **asignado** solo se corrigen el correo y el teléfono: `camposEditablesPara()` decide por estado, `leer()` manda la lista en el JSON y `guardar()` reemplaza nombre y giro por los GUARDADOS antes de validar (un POST sin ellos no da 422) | `dbedc19` |
| 3 (M-1) | El formulario bloquea nombre y giro en el navegador: `camposBloqueados()` + `aplicarBloqueo()` en el guion, el `<p id="ayuda-campos-bloqueados">` y los `disabled` con `aria-describedby` en la vista | `f0d8af5` |
| 4 (B-1) | Tope de **3 avisos por inscripción y por día**, atómico: el contador va en el MISMO `:commit` que rota el testigo, con la misma precondición `currentDocument.updateTime`; el día es el de Santiago | `c0cd4d2` |
| 5 (B-3) | La lectura de los datos con el enlace queda en la bitácora: `ferias_datos_leidos` con `feria` e `inscripcion`, nunca valores; un enlace que no sirve no deja rastro | `d029ba8` |
| ronda 2 | Corrección de la revisión: el aviso con puesto asignado se comprueba con `assertNotSentOnDemand` (la forma propia del repo) en vez de `assertNotSentTo` con un `AnonymousNotifiable` nuevo | `53f68a5` |

## Verificación

TDD estricto: cada tarea con su test en rojo (FAIL en ESE test, no «No tests found») antes del código.

| Qué | Resultado |
| --- | --- |
| `./vendor/bin/pest` (suite completa) | 3180 pasaron, 20 saltadas, 0 fallos |
| `npm run test:js` | 31 pasaron, 1 saltada, 0 fallos |
| `./vendor/bin/phpstan analyse --memory-limit=2G` | `[OK] No errors` (nivel 8) |
| `./vendor/bin/pint --test` | `passed` |
| `red-team-fuzzer --base 7b933c2 .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep --base 7b933c2 .` | 0 ALTO, 0 MEDIO, 68 BAJO (65 preexistentes) |

La evidencia está en `.superpowers/minimax/un-rut-endurecer/verificacion.txt` (compactada: conserva todas las
marcas `### VERIFICAR inicio/fin` con su código de salida real y un índice arriba; el respaldo completo quedó en
`/tmp/verificacion-completa-verificacion.txt`).

## Decisiones que conviene saber

- **Los dos BAJOS nuevos del detector** (Lista Larga de Parámetros en `renovarTestigoDeConfirmacion`, 6
  argumentos, y en `abrirEdicionDeDatos`, 7) NO se refactorizaron: el plan evalúa explícitamente que la
  solución **no amerita patrón** y prescribe esas firmas exactas. Un DTO/Builder para dos métodos sería
  *patternitis* en un repo que ya tiene métodos de 9 argumentos.
- **`guardarDatosEditados` sigue escribiendo nombre y giro** (el contrato no cambió): para `asignado` el
  controlador les pasa el valor GUARDADO, así que el documento no cambia de valor; el contador de campos
  corregidos sale vacío para esos dos.
- **La base de pruebas es propia** (`pest-un-rut-db`, MariaDB 11 en el puerto 3413) y el PHP es el 8.5 del
  host vía envoltorio: las sesiones del Xeon se pisan la base `sistema_test` si comparten. Sin
  `DB_CONNECTION=mariadb` la suite corre contra sqlite y falla con «no such function: REGEXP_REPLACE»; sin un
  `APP_KEY` de 32 bytes, 48 tests de exportes mueren con «Unsupported cipher or incorrect key length».
- **`tests/Feature/HookPreCommitConPhpExcluidoTest.php` es flakieste bajo carga**: su `git commit` tiene un
  timeout de 60 s y con el host saturado (load 132, muchas sesiones en paralelo) se pasó una vez; en
  isolation pasa los 6. La segunda corrida de la suite completa dio verde.

## Lo que NO se hizo (fuera de alcance del plan)

- Revelar si un RUT ya está inscrito, la doble confirmación del correo nuevo, un límite de correos por casilla
  para altas con RUT distintos, el frontend de inscripción de `venta-puestos`.
- Push, PR, merge, despliegue y Telegram.
