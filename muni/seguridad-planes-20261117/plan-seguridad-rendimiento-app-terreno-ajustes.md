# Plan

Cerrar los hallazgos de la auditoría de seguridad de la rama `feature/claude-rendimiento-app-terreno-20261119` antes de integrarla.

## Diagnóstico

Auditoría del 19-nov sobre `git diff origin/develop...HEAD`. Ninguno alto. Confirma rutas y líneas leyendo el código antes de tocar.

1. **B-1 (media).** `resources/app-terreno/turno.ts`: el temporizador de 2 s (~línea 2466) pinta el turno guardado; si después `GET /turno` responde un rechazo de la central (403/404/409/422), la rama de error (~2822) solo actúa si `estado.patrulla === null && sePuedeReintentar(error)` y la pantalla queda en `'turno'` (~2843). Contradice la regla escrita en ~2814-2818 («un rechazo de la central es una respuesta, no falta de señal»): el patrullero ve un turno vivo que la central ya rechazó.
2. **B-2 (baja).** `routes/api.php` (~167): `POST /api/patrullero/medicion` queda dentro del grupo `throttle:terreno-acciones` (120/min por usuario, `AppServiceProvider.php` ~604-606), el mismo cupo que `/panico`.
3. **B-3 (baja).** `MedicionDeTerrenoController.php`: `ruta` se valida con `regex:/^[a-z\-\/:]+$/`; acepta cualquier texto en minúsculas de hasta 80 caracteres en vez de una lista cerrada de plantillas.
4. **B-4 (baja).** `resources/app-terreno/tiempo-real.js` (~106-116): con Echo/Pusher cargados con `import()`, si `salir()` corre mientras se carga el módulo, el socket se crea después con el token de la sesión anterior.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son una marca de origen en el estado, un limitador propio, una lista cerrada y una comprobación tras una carga asíncrona.

## Tarea 1

B-1: un rechazo de la central sobre un turno pintado desde la instantánea deja la app en «sin turno».

- Marca en el estado que la patrulla viene de la instantánea (por ejemplo `desdeInstantanea: true`), y que se limpia cuando llega una respuesta válida de la central.
- En la rama de error de la primera lectura y de los sondeos: si el error NO es reintentable (`!sePuedeReintentar(error)`) y la patrulla en pantalla viene de la instantánea, se limpia la patrulla y la pantalla pasa a `'sin-turno'`, igual que hacía antes sin instantánea. Un error reintentable (sin señal, 5xx, tiempo agotado) sigue mostrando el turno guardado.
- No cambies el camino del pánico.

Test de aceptación (Vitest, en el archivo de tests del arranque con instantánea que trae esta rama; usa sus dobles de `pedir` y temporizadores falsos):

1. `un rechazo de la central tras pintar la instantánea deja la app sin turno`: `pedir('turno')` tarda 3 s y luego falla con `{ estado: 403 }`; con turno guardado. Tras avanzar 2 s, `pantalla === 'turno'`; al resolverse la petición, `pantalla === 'sin-turno'` y `patrulla === null`.
2. Igual con `{ estado: 409 }`.
3. Control: si falla por falta de señal (error reintentable), la pantalla sigue en `'turno'` con la instantánea.

Verificación:

```bash
bash "$S/verificar.sh" rendimiento-app-terreno-ajustes 1 --rojo 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" rendimiento-app-terreno-ajustes 1 'npx vitest run resources/app-terreno'
```

Commit: `fix(app-terreno): un rechazo de la central no deja en pantalla el turno guardado`.

## Tarea 2

B-2, B-3 y B-4: medición con cupo propio y lista cerrada, y Echo diferido sin carrera con el cierre de sesión.

- `POST /api/patrullero/medicion` sale del grupo `throttle:terreno-acciones` y queda con su propio limitador con nombre (mismo patrón que los otros limitadores con nombre del archivo), sin perder el resto del middleware que hoy tiene (autenticación, habilidad de terreno, turno abierto, versión mínima).
- `ruta` se valida con `Rule::in([...])` contra la lista cerrada de plantillas que la app realmente envía (léelas de `resources/app-terreno/medicion.ts` o donde se arme la ruta); cualquier otra es 422.
- En `tiempo-real.js`, tras el `import()` de Echo/Pusher, antes de crear el socket se vuelve a leer el token y la generación de sesión; si cambió o ya no hay sesión, no se conecta.

Tests de aceptación:

- Pest en `tests/Feature/MedicionDeTerrenoTest.php` (ajusta el caso que hoy fija el cupo compartido: ahora debe fijar que la medición NO gasta el cupo de las acciones): agotar el cupo de medición no impide un `POST /api/patrullero/panico` (o la acción de terreno que el archivo ya use como referencia), y una `ruta` fuera de la lista da 422.
- Vitest en el test de `tiempo-real` que exista: si `salir()` ocurre mientras el `import()` está pendiente, no se crea el socket.

Verificación:

```bash
bash "$S/verificar.sh" rendimiento-app-terreno-ajustes 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MedicionDeTerrenoTest.php'
bash "$S/verificar.sh" rendimiento-app-terreno-ajustes 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MedicionDeTerrenoTest.php'
bash "$S/verificar.sh" rendimiento-app-terreno-ajustes 2 'npx vitest run resources/app-terreno'
```

Commit: `fix(app-terreno): la medición tiene cupo propio y lista cerrada, y Echo diferido respeta el cierre de sesión`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" rendimiento-app-terreno-ajustes final '<comando>'`:

```bash
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
npm run test:js
node --test tests/js/*.test.js
npx tsc --noEmit
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Si en la raíz hay un archivo de entorno creado por el arnés de E2E, bórralo antes de Pest. Una línea al CHANGELOG por tarea.

## Fuera de alcance

- El escudo WebP y el resto de la rama.
- Acciones encoladas sin señal sobre un turno guardado (sospecha previa, otro plan si se confirma).

PLAN_LISTO
