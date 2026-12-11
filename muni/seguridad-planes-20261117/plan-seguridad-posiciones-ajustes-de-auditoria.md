# Plan

Cerrar los hallazgos de la auditoría de seguridad de las ramas de posiciones en vivo (servidor) y de la subida nativa del rastro (Android) antes de conectar el envío nativo y de publicar.

## Diagnóstico

Auditoría del 19-nov. Ninguno alto. Las rutas son las que dio el auditor; confírmalas leyendo el código antes de tocar.

1. **B-M1 (media), Android.** `android/app/src/main/java/cl/graneros/seguridad/terreno/ReglasDeSubida.java`, `veredicto()`, traduce CUALQUIER 403 a `SIN_TURNO`, y `SubidaDeRastro.java`, rama `case SIN_TURNO` de `enviarUnLote`, llama a `cola.borrarTodo()` (destruye la clave y la cola). Un 403 de un borde (Cloudflare/WAF ante una IP móvil), de un middleware de versión o rol, o de una mala configuración durante un despliegue, borra para siempre horas de rastro acumulado sin señal, que es evidencia.
2. **B-B1 (baja), Android y app.** `SubidaDeRastro.java`, `case SESION_VENCIDA`, conserva la cola a propósito, y nada en `resources/app-terreno` llama a `RastroNativo.detener({borrar:true})` al cerrar sesión: en un teléfono compartido las posiciones cifradas de un patrullero quedan en `filesDir/rastro` sin plazo.
3. **B-B2 (baja), Android.** `ColaDeRastro.java`, `agregar()`: `abierto.add(punto)` ocurre antes de `escribir` y `lotes.put` después; con el disco lleno, el primer punto de un lote nuevo queda solo en memoria y no se cuenta como descartado.
4. **A-B1 (baja), servidor.** `config/horizon.php`, `environments.production.supervisor-1`: `maxProcesses` bajó de 3 a 2 para dar un proceso a la cola nueva `posiciones`; con `balance: auto` y `minProcesses: 1` por cola, `avisos` ya no puede pasar de un proceso en una ráfaga.
5. **A-B2 (baja), servidor y sala.** `app/Support/Mapa/DatosDelMapa.php` (`pasoDelRecorrido()`, que nadie llama) y `MapaDeSalaController.php` (recorrido): un turno largo se muestra submuestreado y la pantalla no lo dice; quien lo revise como evidencia no sabe que faltan puntos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son condiciones en reglas existentes, un borrado al cerrar sesión, un orden de operaciones, un valor de configuración y un campo más en un Data.

## Tarea 1

B-M1: solo se borra la cola ante un 403 que el servidor marque explícitamente como «sin turno».

- Servidor: las respuestas 403 por falta de turno del rastro (`turnoObligatorio()` o el punto equivalente de `PatrulleroController`/`SoloPatrulleroConTurno`, confírmalo) llevan un cuerpo JSON con `"motivo": "sin_turno"`. No cambies el código de estado ni otras respuestas.
- Android: `ReglasDeSubida.veredicto()` devuelve `SIN_TURNO` solo si el 403 trae ese motivo (lectura defensiva del JSON: cuerpo vacío, HTML o JSON inválido no es «sin turno»). Cualquier otro 403 se trata como «reintentar con espera» (el mismo camino que un 5xx) y nunca borra.

Tests de aceptación:

- JUnit en `android/app/src/test/java/cl/graneros/seguridad/terreno/` (usa los dobles y el patrón de los tests existentes de `SubidaDeRastro`/`ReglasDeSubida`, por ejemplo `CifradoDePrueba` y un reloj falso si existen; léelos antes):
  - `unCuatroCeroTresDelBordeNoBorraLaCola`: 150 puntos encolados, respuesta 403 con cuerpo HTML; tras `enviar`, `pendientes()` sigue en 150.
  - `unCuatroCeroTresSinCuerpoNoBorraLaCola`: igual con cuerpo vacío.
  - `unCuatroCeroTresSinTurnoSiBorra`: 403 con `{"motivo":"sin_turno"}`; la cola queda en 0.
- Pest en el archivo de tests del rastro por lote que ya exista (búscalo con `grep -rln "ubicacion/lote" tests/Feature`): un patrullero sin turno abierto que envía un lote recibe 403 con `motivo` igual a `sin_turno`.

Verificación:

```bash
bash "$S/verificar.sh" posiciones-ajustes-de-auditoria 1 --rojo 'cd android && ./gradlew --offline testDebugUnitTest --tests "*Subida*"'
bash "$S/verificar.sh" posiciones-ajustes-de-auditoria 1 'cd android && ./gradlew --offline testDebugUnitTest'
bash "$S/verificar.sh" posiciones-ajustes-de-auditoria 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="astro|bicacion|Lote" tests/Feature'
```

Si `--offline` falla porque falta una dependencia en caché, repite sin `--offline` y anótalo en `reporte.md`.

Commit: `fix(rastro): solo un 403 marcado «sin turno» borra la cola nativa`.

## Tarea 2

B-B1 y B-B2: la cola nativa se borra al cerrar sesión y no pierde puntos con el disco lleno.

- App: el cierre de sesión de la app de terreno (busca la función `salir` en `resources/app-terreno/turno.ts` o donde se cierre la sesión) llama a `RastroNativo.detener({ borrar: true })` cuando el plugin está disponible (sin romper en web ni en APK sin el plugin: captura y sigue).
- Android: si la cola sigue en `SESION_VENCIDA` más de 12 horas sin un `iniciar`, se borra al siguiente intento de envío o al arrancar (marca de tiempo persistida; reloj inyectable para el test).
- Android: en `ColaDeRastro.agregar()`, si `escribir` falla, el punto sale de `abierto` y se cuenta en `descartados`.

Tests de aceptación:

- Vitest en el test del cierre de sesión de la app que ya exista (búscalo con `grep -rln "salir" resources/app-terreno/*.test.ts`), con el doble del plugin que use ese archivo: `al cerrar sesión se borra el rastro nativo` (espera `detener` llamado con `{ borrar: true }`), y `sin el plugin el cierre de sesión sigue funcionando`.
- JUnit: `laColaVencidaMasDeDoceHorasSeBorra` (reloj falso avanzado 13 h) y `unPuntoQueNoSePuedeEscribirSeCuentaComoDescartado` (cifrado de prueba que lanza `IOException` en el primer `cifrar` de un lote nuevo: `pendientes() + descartados()` igual a lo recibido).

Verificación:

```bash
bash "$S/verificar.sh" posiciones-ajustes-de-auditoria 2 --rojo 'cd android && ./gradlew --offline testDebugUnitTest --tests "*Cola*"'
bash "$S/verificar.sh" posiciones-ajustes-de-auditoria 2 'cd android && ./gradlew --offline testDebugUnitTest'
bash "$S/verificar.sh" posiciones-ajustes-de-auditoria 2 'npx vitest run resources/app-terreno'
```

Commit: `fix(rastro): la cola nativa se borra al cerrar sesión y no pierde puntos con el disco lleno`.

## Tarea 3

A-B1 y A-B2: la cola de avisos conserva su respaldo y el recorrido resumido se dice en pantalla.

- `config/horizon.php`: la cola `posiciones` no le quita procesos a `avisos`. Deja `supervisor-1` con `maxProcesses` 3 en producción; el proceso de `posiciones` se suma aparte. Si eso excede la memoria declarada del contenedor del worker en `docker-compose.prod.yml`, súbela en la medida justa y documenta el cálculo en el comentario y en `docs/DESPLIEGUE.md`.
- `RecorridoData` (o el Data que devuelva el recorrido de la sala) agrega `resumido: bool` y `paso: int`, calculados con `pasoDelRecorrido()`. La sala muestra un texto visible y accesible («Recorrido resumido: se muestra 1 de cada N puntos») cuando `resumido` es verdadero. El mapa del panel muestra el mismo aviso. Regenera los tipos TS con el comando del repo, nunca a mano.

Tests de aceptación:

- Pest: un test que lea `config('horizon.environments.production.supervisor-1')` y exija `maxProcesses - count(queue) >= 1`.
- Pest: `el recorrido resumido lo dice` (crea un turno con `DatosDelMapa::MAXIMO_DE_PUNTOS * 2` posiciones con las factories existentes y pide el recorrido por la ruta real de la sala con un usuario que tenga la capa; afirma `resumido === true` y `paso >= 2`), y su control con pocos puntos (`resumido === false`).
- Vitest: el componente del recorrido muestra el texto cuando `resumido` es verdadero y no lo muestra cuando es falso.

Verificación:

```bash
bash "$S/verificar.sh" posiciones-ajustes-de-auditoria 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="ecorrido|orizon" tests/Feature'
bash "$S/verificar.sh" posiciones-ajustes-de-auditoria 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="ecorrido|orizon|apa|osicion" tests/Feature'
bash "$S/verificar.sh" posiciones-ajustes-de-auditoria 3 'npx vitest run resources/js/consola'
```

Commit: `fix(posiciones): avisos conserva su proceso de respaldo y el recorrido resumido se avisa en pantalla`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" posiciones-ajustes-de-auditoria final '<comando>'`:

```bash
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
npm run test:js
node --test tests/js/*.test.js
npx tsc --noEmit
cd android && ./gradlew --offline testDebugUnitTest
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

La suite Pest va en esas dos mitades. Si en la raíz hay un archivo de entorno creado por el arnés de E2E, bórralo antes de Pest. Una línea en el CHANGELOG por tarea.

## Fuera de alcance

- Conectar el envío nativo desde la web (es el plan `rastro-nativo-traspaso`).
- El límite de `mesesDeCalor` del mapa y la carrera entre una posición encolada y `TurnoActualizado` (anotados para otro plan).

PLAN_LISTO
