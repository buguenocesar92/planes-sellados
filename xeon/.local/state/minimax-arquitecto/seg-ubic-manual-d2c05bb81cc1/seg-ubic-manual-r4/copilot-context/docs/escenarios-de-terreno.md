Escenarios de terreno
=====================

Pruebas que juntan **la app de terreno real** (`api.js`, `turno.ts`, `terreno-nativo.js`, tal cual viajan en el APK) con **la API real** (Laravel con MariaDB y Redis). No hay ambiente de ensayo: esto es lo que lo reemplaza para lo que más se rompe en la calle, que es la juntura entre el teléfono y la central cuando la red falla.

Cómo correrlos
--------------

Desde un worktree **sin `.env`**, con `vendor/` y `node_modules/` instalados:

```bash
tools/escenarios-terreno/correr.sh                                         # los ocho (~90 s)
tools/escenarios-terreno/correr.sh resources/app-terreno/escenarios/03     # uno solo
```

- Levanta MariaDB (en memoria), Redis y la app en contenedores con nombre propio de la corrida, en un puerto libre, y los borra al terminar aunque falle.
- No lee ni crea ningún `.env`: toda la configuración viaja por variables de entorno. Si el árbol trae un `.env`, se niega.
- Necesita 6 GB de memoria libres. En la máquina compartida, una corrida a la vez.
- Si algo falla, el diagnóstico queda en `storage/logs/escenarios-terreno/`: la secuencia de peticiones de cada teléfono (método, ruta sin ids y resultado; nunca cuerpos ni coordenadas), el resultado de Vitest y los logs del servidor.
- En el CI corre el job `escenarios-terreno` (siempre, sin reintentos, 12 minutos de tope).

`npm run test:js` **no** los corre: necesitan servidor. Sí corre los dos candados que no lo necesitan (`escenarios/arnes/*.test.ts`).

Las piezas
----------

| Pieza | Qué es | Qué NO es |
|---|---|---|
| `arnes/plataforma.ts` | Lo que en el teléfono pone Android: almacén, GPS de fondo, estado de la red, plugins | No dobla `api.js`, `turno.ts` ni ningún módulo de la app |
| `arnes/telefono.ts` | Un teléfono: `encender`, `gps()`, `avisarRed()`, `pasan(ms)`, `matar()`, `abrir()`, `hacer()` | — |
| `arnes/red.ts` | La red del teléfono: `cortar()`, `volver()`, `guion()` (sin red, respuesta perdida, 5xx, retener) | **No fabrica 429**: sólo vale el del limitador real |
| `arnes/servidor.ts` | Siembra y lee la base por `php artisan terreno:escenario` | No habla con ningún servidor que no sea `127.0.0.1` |
| `terreno:escenario` | Comando oculto: `sembrar`, `inspeccionar`, `vencer-cupo` | **No corre fuera de `APP_ENV=testing`** y no tiene `--force` |

- **El reloj.** `relojDeTelefono()` pone temporizadores falsos en el teléfono; `telefono.pasan(60_000)` adelanta un minuto sin esperarlo. El servidor usa su reloj real.
- **El 429.** Se gasta el cupo con pedidos reales (29 lotes vacíos, que el servidor cuenta y rechaza con 422) y el siguiente lote de la app recibe el 429 del limitador, con su `Retry-After`. Después de comprobar que la app esperó, `vencerCupo()` borra el contador de ese usuario: es «pasó el minuto» en el servidor.
- **Cerrar la app.** `telefono.matar()` deja sin efecto la memoria, los temporizadores y las respuestas en vuelo; `telefono.abrir()` vuelve a importar la app sobre el mismo almacén.

Cómo agregar un escenario
-------------------------

1. Crear `resources/app-terreno/escenarios/NN-nombre.escenario.ts`. Cada caso siembra **su propia** patrulla (`sembrarPatrulla()`): los cupos son por usuario y así ningún caso contamina a otro.
2. Hacer que el teléfono haga lo que haría el patrullero (`telefono.hacer(() => telefono.turno.cerrarTurno())`), nunca llamar a la API a mano en su lugar.
3. Afirmar **en la base** (`loQueQuedo(turno)`) conteos, unicidad y orden. Nunca tiempos de reloj real ni lo que la app cree.
4. Guion de red fijo, nunca aleatorio. Sin `sleep` ni esperas fijas: `await telefono.reposo()` espera a que la app termine lo que estaba haciendo.
5. Si falta leer algo de la base, se agrega a `inspeccionar` en `app/Console/Commands/EscenarioDeTerreno.php` (con su test en `tests/Feature/EscenarioDeTerrenoTest.php`). No se agregan rutas HTTP de prueba.
6. Verlo fallar una vez: revertir a mano el arreglo que protege y comprobar que el escenario lo detecta.

Pruebas de aceptación de planes en cola (`it.fails`)
-----------------------------------------------------

Un caso marcado `it.fails` describe un comportamiento que **todavía no existe** y que un plan en cola va a traer. Lleva arriba un comentario `// ACEPTACIÓN de \`<plan>\``. Mientras el plan no entra, el caso falla y Vitest lo cuenta como «fallo esperado». **Cuando el plan entra, el caso pasa y Vitest lo pone en rojo**: ahí se cambia `it.fails(` por `it(` y se borra el comentario, en el mismo PR del plan. Nunca `skip` ni `todo`: `escenarios-completos.test.ts` lo impide.

Hoy no queda ninguno: los de `rastro-seguimiento` y `evidencia-sin-senal` ya entraron y sus casos corren como `it(` normales. `PLANES_EN_COLA` (en `escenarios-completos.test.ts`) está vacío; el próximo plan que deje un caso pendiente se anota ahí y en una tabla «Caso / Plan que lo pone en verde» en esta sección.

Lo que este nivel no cubre
--------------------------

El plugin nativo, el GPS con la pantalla apagada y la muerte real del proceso siguen en el emulador (`e2e/android/`). Nada reemplaza probar en un teléfono.
