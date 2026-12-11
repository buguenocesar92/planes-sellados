# Diseño: un solo teléfono por turno reporta la posición

Fecha: 2026-11-19 · Repo: seguridad-graneros · Slug del plan: `un-reportero-por-turno`
Borrador del plan: `/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/borrador-plan-un-reportero-por-turno.md`
Prototipo (servidor y app, con los tests corridos): `/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/proto-un-reportero-por-turno/`

## 1. El problema, confirmado

- App: `resources/app-terreno/turno.ts:2399-2400` arranca el GPS en todo teléfono cuyo turno tenga patrulla; `arranque-nativo.ts:213-241` no mira el rol. La respuesta de `GET turno` no le dice al teléfono quién es dentro de la dotación (`PatrulleroController.php:381-392`: nombre y rol, sin marcar al que pregunta).
- Servidor: `SoloPatrulleroConTurno.php:35-39` resuelve el turno por la dotación (cualquier ocupante). `ubicacion()` (`PatrulleroController.php:664-693`) y `ubicacionLote()` (`:709-781`) guardan lo que llegue de cualquiera. El propio código lo sabe: `:75-80` y `:676-681` («dos teléfonos del mismo móvil…») y `PosicionVehiculo.php:33-36` (la clave única lleva las coordenadas justamente porque «el teléfono del conductor y el del acompañante» dan lecturas distintas del mismo segundo).
- Efecto: por patrulla con dos teléfonos, todo doble (peticiones, `upsert`, `UPDATE` de `ultima_*`, trabajo de difusión, evento a la sala) y un recorrido que zigzaguea entre dos GPS.
- Medido en el prototipo (sin contar el token, cola en `sync`): un lote de quien reporta son 14 sentencias con 2 escrituras y 1 difusión.

## 2. La regla

Decide el servidor. La app sólo recuerda lo último que le dijeron.

| Situación | Qué pasa |
|---|---|
| Interruptor apagado (por defecto) | Nada cambia: reportan todos, respuestas idénticas a hoy. |
| Se enciende y un teléfono carga el turno | El reportero se fija en el **conductor** (o en quien pregunta, si el turno no tiene conductor). `GET turno` trae `reportero.te_toca`. |
| Reporta el que le toca | Camino de hoy + un latido en la caché. La respuesta suma `reporta: true`. |
| Manda el que NO le toca | 200 siempre. Lo capturado **antes** de que el reportero vigente tomara el relevo se guarda (evidencia); lo posterior se omite (`omitidos`, nunca `rechazados`). `reporta: false`. |
| El reportero calla `relevo_tras_s` (45 s) y el otro lleva ≥ 20 s presentando puntos | Relevo al otro; su lote entra completo. Bitácora `relevo-de-reportero` (motivo `silencio`), sin coordenadas. |
| Vuelve el conductor | Sigue de reserva hasta que el relevo cumpla `retencion_s` (120 s); entonces lo recupera (motivo `conductor`). Con `vuelve_al_conductor=false` el relevo se queda donde está. |
| Pánico abierto del turno | Regla suspendida: reportan todos, como hoy. |
| Un solo ocupante | Siempre le toca; nunca hay relevo. |
| Cambio de conductor a mitad de turno | El sistema hoy no lo permite (nadie edita `turno_ocupantes` con el turno abierto); si se cambian de asiento, la regla sigue al conductor registrado. |

Parámetros (`config/despacho.php` → `reportero`): `relevo_tras_s` 45 (acotado 20–90), `vuelve_al_conductor` true, `retencion_s` 120. **Son la propuesta por defecto; la decisión es de César.**

### Por qué no hay ping-pong

1. El conductor no recupera el relevo antes de `retencion_s`: con señal que va y viene, como mucho un cambio cada ~2 minutos.
2. El relevo por silencio exige que la reserva lleve 20 s presentando puntos sin pausa. Sin eso, al arrancar después de una detención (los dos teléfonos callados porque el GPS reporta por distancia, 25 m) el primero en llegar se quedaba con el relevo. Probado: «tras una detención larga, que la reserva llegue primero no le quita el relevo al conductor».
3. El relevo sólo se evalúa cuando el otro teléfono presenta puntos, o sea, cuando hay movimiento que el reportero no está reportando. Un móvil estacionado no genera relevos. `GET turno` nunca entrega relevos (sólo fija el inicial).

## 3. Dónde vive el estado y qué cuesta

- `turnos.reportero_user_id` y `turnos.reportero_desde` (migración aditiva, dos columnas nulables, sin llave ni índice). El turno ya viene cargado por `SoloPatrulleroConTurno`: leerlo es gratis.
- Latido del reportero y «desde cuándo se presenta la reserva»: llaves de caché con vencimiento (`reportero:latido:{turno}`, `reportero:candidato:{turno}:{usuario}`). Sin coordenadas ni nombres.
- El cambio de reportero es un `UPDATE … WHERE reportero_user_id = <el que leí>`: de dos peticiones que compiten gana una. Sin candados.

Costo medido en el prototipo (sentencias SQL por lote, sin contar el token):

| Petición | Sentencias | Escrituras | Difusión |
|---|---|---|---|
| Hoy, cualquiera de los dos | 14 | 2 | 1 |
| Regla encendida, quien reporta | 14 (**+0**) + 1 escritura en caché | 2 | 1 |
| Regla encendida, la reserva | 6, todas lecturas | 0 | 0 |

Con APK nuevo la reserva además baja de ~5 peticiones por minuto (un lote cada 12 s) a 2 (una presentación cada 30 s, sólo en movimiento).

### Interruptor: Pennant, pero no en el camino caliente

El almacén de Pennant es la base (`config/pennant.php`): leerlo en cada posición sería una consulta más, que es lo que el plan `posiciones-en-vivo` recorta (su Tarea 5 fija «a lo más 15 sentencias»). Solución: el interruptor `un-reportero-por-turno` se lee (a) al cargar el turno y (b) en la petición de quien NO reporta, que es la única donde la regla descarta algo. La petición de quien reporta decide con la columna del turno, sin consultar nada. Apagarlo deja de descartar en la petición siguiente de la reserva y suelta el turno (probado). No hizo falta pasarlo a configuración.

Seguro extra: si alguien enciende el interruptor sin haber aplicado la migración, la regla no rige (el turno leído no trae la columna) en vez de romper `GET turno`.

## 4. Cómo se entera cada teléfono

- En las respuestas que ya recibe: `reporta` en `ubicacion` y `ubicacion/lote`, `reportero.te_toca` en `turno`. Sin sondeo nuevo.
- **No** se agregó evento por el canal privado: con la pantalla apagada el WebView frena temporizadores y sockets (por eso el sondeo del turno sólo corre en primer plano, `arranque-nativo.ts:132-135`), así que el evento no llegaría justo cuando hace falta. Lo único que corre con la pantalla apagada es el oyente del GPS, y de ahí se cuelga la presentación de la reserva.

## 5. Qué hace el teléfono que no reporta: sigue capturando, no envía

Se evaluaron las dos opciones:

| | Detener el GPS | Capturar sin enviar (**recomendada**) |
|---|---|---|
| Batería | Ahorra GPS y red | Ahorra red; el GPS sigue |
| Pánico | Sin posición fresca al apretar | Posición fresca |
| Relevo con pantalla apagada | No se entera nunca (no queda ningún reloj) | Se entera en ≤ 30 s de marcha |
| Evidencia del tramo sin reportero | Se pierde | La cubre la reserva en memoria |

El teléfono de reserva guarda en memoria (nunca en disco) los últimos 2 minutos, 100 puntos como mucho, y cada 30 s —movido por el GPS— los presenta por `ubicacion/lote`. Si el servidor contesta `reporta: true`, ya los guardó y el teléfono pasa a reportar. Al salir de la sesión la reserva se borra (Ley 21.719).

**Pánico.** Tres capas: (1) el `POST panico` ya lleva la posición de quien aprieta, sea quien sea (`turno.ts`, `posicionActual()`), sin cambios; (2) desde el segundo toque el teléfono reporta aunque esté de reserva y aunque no haya señal para preguntar; (3) el servidor, con pánico abierto, acepta a todos y le dice a todos `reporta: true`.

## 6. Casos límite

- **Teléfono sin señal que vuelve con cola.** Si sigue siendo el reportero, entra todo. Si perdió el relevo, entra lo capturado antes del relevo (el tramo que el otro no cubre) y se omite lo posterior. La clave única `(turno_id, vehiculo_id, registrado_en, latitud, longitud)` no cambia: son lecturas distintas, conviven. Duplicación acotada: hasta ~2 minutos alrededor de cada relevo (la reserva que entra completa se cruza con el final del reportero anterior). Lo atrasado no mueve «dónde está ahora» (regla existente de `Vehiculo::avanzarLaPosicionEnVivo()`), probado.
- **APK antiguo.** No entiende la regla y sigue mandando todo. El servidor le contesta 200 y omite lo que corresponde; como los omitidos no van en `rechazados`, la app vieja no muestra ningún aviso y los saca de su cola. Si le toca reportar, funciona igual que hoy. Ahorro con APK viejo de reserva: escrituras, trabajos y difusiones, no peticiones.
- **Servidor antiguo con APK nuevo.** Sin la clave, la app reporta como siempre.
- **Carrera al otorgar.** `UPDATE` condicional + relectura del reportero en el camino de la reserva. Test con procesos reales (grupo `concurrencia`) que falla si se quita la condición (comprobado).
- **La caché se vacía.** Se pierde el latido: la reserva recibe el relevo en su segunda presentación. Un relevo de más, sin pérdida.

## 7. Riesgos conocidos

1. **Acompañante a pie lejos del móvil.** Si el conductor queda estacionado (callado) y el acompañante camina, a los ~75 s el relevo pasa al acompañante y el marcador del móvil lo sigue a él. Hoy ya pasa algo peor (el marcador salta entre los dos). El conductor lo recupera al moverse, tras la retención.
2. **Sala sin posición nueva hasta ~75 s** (45 + 30) cuando el teléfono que reporta muere en marcha; el tramo no se pierde, llega junto con el relevo.
3. **Dos peticiones simultáneas del mismo teléfono justo en el relevo**: la segunda puede quedar como reserva en esa petición (omite lo reciente). Ventana de milisegundos; se corrige sola en el envío siguiente.
4. **Pánico cerrado por la central antes de que el teléfono lo vea en `turno`**: ese teléfono sigue enviando hasta salir de la sesión; el servidor lo omite. Costo, no error.
5. **`CACHE_STORE`**: `.env.example` dice `redis`; si en producción fuera `database`, el latido sería una consulta por posición. Hay que mirarlo antes de encender (sólo el nombre de la variable, no su valor secreto).
6. **No probado en teléfonos**: que la presentación de la reserva salga con la pantalla apagada depende del HTTP nativo del plan `posiciones-por-lote` (Tarea 3).

## 8. Comprobado / no comprobado

Comprobado ejecutando (copia del repo fuera del worktree, MariaDB 11 y Redis propios):
- 19 tests Pest nuevos (`UnReporteroPorTurnoTest`, `RelevoDelReporteroTest`) + 1 de concurrencia con 12 procesos; el de concurrencia falla al quitar la condición del `UPDATE`.
- El estado intermedio de la Tarea 1 por separado (tests, Pint, PHPStan).
- 598 tests vecinos (todo lo que toca `/api/patrullero/turno` o `ubicacion`, contrato de tipos, interruptores, pánico, sin lazy loading) en verde con el cambio.
- PHPStan nivel 8 sobre los archivos tocados; Pint sobre `app`, `config`, migraciones y los tests nuevos.
- App: 22 tests Vitest nuevos; la carpeta completa del prototipo `posiciones-por-lote` + estos cambios: 1.499 pasan, 12 fallan sólo por la ubicación de la copia (los mismos 12 que reportó ese plan); `tsc` sin errores en los archivos tocados.

No comprobado:
- La suite completa, `red-team-fuzzer`, `universal-pattern-detector`, Playwright.
- Sobre el código real de `posiciones-en-vivo` y `posiciones-por-lote` ya integrados: el servidor se prototipó sobre `63c21b78` (no toca `Vehiculo.php`, que es lo que cambia `posiciones-en-vivo`) y la app sobre el prototipo de `posiciones-por-lote`, no sobre su implementación final.
- El SQL manual de la migración (no se corrió `migrate --pretend`).
- Nada en teléfonos reales ni en producción.

## 9. Decisiones que necesita César

1. **La regla y sus números**: ¿reporta el conductor por defecto y lo recupera al volver? ¿45 s para el relevo y 120 s de retención?
2. **Cuándo encender**: requiere la migración aplicada. ¿Se espera a que toda la flota tenga el APK nuevo (ahorro completo) o se enciende antes (ahorra escrituras y difusiones, no peticiones)?
3. **¿Interruptor en el panel?** Hoy quedaría sólo por `php artisan feature un-reportero-por-turno encendida`. Sumarlo a «Interruptores del sistema» es una entrada más y tocar `CambiadorDeInterruptoresTest`.
4. **¿La app debe decirle al patrullero que su teléfono está de reserva?** Hoy la notificación fija dice «Reportando tu posición a la central»; de reserva el teléfono captura pero no envía. Texto y, si corresponde, consulta a Jurídica: no lo inventé.
5. **`posiciones_vehiculo.user_id`** hoy guarda al conductor, no a quien mandó el punto. Con relevos, ¿interesa saber qué teléfono reportó cada tramo? Queda fuera.
6. **El caso del acompañante a pie** (riesgo 1): ¿aceptable, o se quiere que el relevo exija cercanía al último punto del móvil?
