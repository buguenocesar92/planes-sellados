# Prueba de carga contra producción

Scripts: `tools/carga/produccion/` (orquestador `correr.sh`, freno `freno.sh`, pila de ensayo
`pila-local.sh`, guiones de k6 en `k6/`, criterios y guarda en `lib/`). Extiende la prueba del
tiempo real del PR #305 (`tools/carga/tiempo-real/`, `php artisan carga:tiempo-real`); no la
reemplaza.

## Para qué sirve y qué NO es

Es una **prueba de capacidad del VPS real** (alias SSH `graneros`, sólo por VPN), en horario
valle, con teléfonos de **simulación** (`DEMO-CARGA-NNN`). Está **preparada, no ejecutada**: nunca
se ha corrido contra producción. Se corre más adelante, tras cerrar R5, con autorización escrita.

Mide, por paso: cuántas peticiones respondió el servidor, cuántas con 5xx y 429, el p95 de cada
endpoint (rastro, latido, firma de canales, sala), las fallas de WebSocket y, en modo real, la
latencia del broadcast al muro.

**No mide**: la red celular de los teléfonos reales, fotos, audio, el pánico, la denuncia
ciudadana ni la PWA del vecino. El **despacho se mide por lectura** (operadores leyendo la sala
bajo carga) y con un **paso manual cronometrado**: los móviles `DEMO-CARGA-*` no son despachables
a propósito (`Despachador`, `ColaDeDespacho`), así que la asignación de escritura no se automatiza.

## Prerrequisitos

Cada ítem con su comprobación. Si uno no se cumple, no se corre.

1. **P0 — #305 en main y desplegado**, R5 cerrada y esta rama fusionada. Comprobación (el comando
   es oculto: `list` no lo muestra, `help` sí):
   `ssh graneros docker exec seguridad-graneros-app-frankenphp php artisan help carga:tiempo-real`.
   Sin `tools/carga/tiempo-real/` en el árbol, `correr.sh` se niega con salida `1`.
2. **Autorización explícita y por escrito de César, con fecha**, y aviso previo a la central: los
   móviles de simulación se ven en la sala (hasta 120 patrullas «Simulación de carga»).
3. **Sin turnos activos** (la prueba corre sin turnos reales abiertos): `carga:tiempo-real contar` informa 0 turnos reales abiertos (el
   prechequeo de #305 se niega si hay uno, y el vigía aborta si aparece uno durante la corrida).
   Además, confirmar con la central que no hay patrullaje programado entre 02:00 y 05:00.
4. **Interruptores** (`config/features.php`), revisados en el panel «Interruptores del sistema»
   y **anotados a mano ANTES de empezar** (el informe lo recuerda en su cabecera):
   - `modo-demostracion`: **apagado** (con una demostración en curso `preparar` se niega).
   - `boton-de-emergencia`: como esté; no se toca.
   - `un-reportero-por-turno`, `incidentes-en-tiempo-real`, `rastro-nativo-de-terreno`,
     `segundo-factor-de-terreno`: anotar su valor y **no cambiarlos** durante la corrida.
   - Ningún despliegue en curso (`imagen.yml`) ni migraciones pendientes.
   - Lo que la prueba NO toca: el `.env` del VPS. La autorización viaja sólo en el entorno del
     proceso (`docker exec -e CARGA_TIEMPO_REAL_AUTORIZADA=1`).
5. **Usuarios y vehículos de prueba**: los crea y los retira un comando, nunca a mano.
   `carga:tiempo-real preparar --vehiculos=N` (usuarios con rol patrullero, vehículos
   `DEMO-CARGA-NNN`, turno abierto fuera de servicio, token de 60 minutos), `contar` y `limpiar`.
   `correr.sh` limpia entre pasos y al salir por cualquier camino.
   **Cómo verificar la limpieza**:
   - `limpieza.json` de la corrida con `despues` todo en 0;
   - `ssh graneros docker exec -e CARGA_TIEMPO_REAL_AUTORIZADA=1 seguridad-graneros-app-frankenphp php artisan carga:tiempo-real contar` en 0;
   - que no queden turnos abiertos de `DEMO-CARGA-*` ni tokens llamados `carga-tiempo-real`
     (los de 60 minutos vencen solos);
   - 25 minutos después, ningún aviso «sin señal» nuevo en la central
     (`avisos.sin_senal_minutos` = 20);
   - en el panel, ningún `DEMO-CARGA-*` en la sala ni en el mapa.
6. **Operador del escenario de panel** (opcional): sesión iniciada a mano por quien opera la
   central con `node tools/carga/tiempo-real/tablero.mjs --guardar-sesion <archivo-fuera-del-repo>`.
   Se usa sólo para LEER `GET /consola/sala/estado`; el orquestador la copia a su carpeta privada y
   la borra al terminar; el archivo original se borra a mano. No se crea ninguna cuenta ni se salta
   el MFA.
7. **La máquina que dispara es el Xeon**, con la VPN arriba (`ssh graneros true`),
   `MemAvailable` ≥ 6 GB, `docker`, la imagen de k6 fijada por digest
   (`grafana/k6:2.3.0@sha256:2dd4…`) y `GH_TOKEN="$(gh auth token --user muni-graneros)"`
   (nunca `gh auth switch`).

## Cómo se lanza

Tres modos; exactamente uno por llamada.

```bash
# 1. En seco, a cualquier hora: valida, imprime el cronograma y la ventana, inspecciona k6 sin red.
tools/carga/produccion/correr.sh --seco [--con-panel /ruta/sesion.json]

# 2. Ensayo local contra una pila efímera propia (127.0.0.1:8050 y :8051), nunca el VPS.
CARGA_SALIDA=/tmp/carga-ensayo tools/carga/produccion/correr.sh --local --arbol <árbol-con-#305> \
  --escenarios rastro-punto,rastro-lote,reverb --telefonos 10 --duracion 60
#    (el panel en local: --escenarios panel --operadores 1 --con-panel local)

# 3. Producción: fecha de HOY en Chile, bandera y ventana.
GH_TOKEN="$(gh auth token --user muni-graneros)" \
CARGA_PRODUCCION_CONFIRMO=CORRER-EN-PRODUCCION-AAAA-MM-DD \
  tools/carga/produccion/correr.sh --confirmo-produccion [--con-panel /ruta/sesion.json]
```

Opciones: `--duracion S` (60 a 300, por omisión 180), `--ritmo S` (≥ 5, por omisión 15),
`--puntos-por-lote N` (1 a 20, por omisión 5), `--escenarios LISTA`, `--telefonos LISTA`
(10, 30, 60, 120), `--operadores LISTA` (1, 3, 5), `--con-panel ARCHIVO`.

### La guarda (lib/guarda.js): qué se niega y con qué salida

| Caso | Salida | ¿Toca algo? |
|---|---|---|
| `CI` definida | `2` | No |
| Ninguno o más de un modo | `2` | No |
| Opción fuera de límites o escenario desconocido; `panel` sin `--con-panel` | `2` | No |
| Modo real sin `CARGA_PRODUCCION_CONFIRMO` o con la fecha de otro día | `2` | No |
| Modo real con `CARGA_PRODUCCION_AHORA` definida (el reloj de prueba no vale en producción) | `2` | No |
| Modo real fuera de **02:00 a 04:55** hora de Chile, o la corrida estimada no cabe antes de las 04:55 | `2` | No |
| 8050 u 8051 ya ocupados (¿un túnel a producción?) | `2` | No |
| Falta #305, `ssh graneros` no responde o el prechequeo falla | `1` | No |

La ventana es de 02:00 a 05:00; la carga se corta a las **04:55** y los últimos 5 minutos son sólo
para limpiar. La hora es la de Chile (`America/Santiago`, con su horario de verano), nunca la del
reloj local ni un desfase fijo.

### Límites duros (lib/limites.js)

**120 teléfonos**, 5 operadores, ritmo ≥ 5 s por teléfono, **40 peticiones por segundo** en total
(también en el pico de firmas del socket al arrancar), 60 a 300 s por paso, 20 puntos por lote y
corte a las 04:55. El destino es siempre `127.0.0.1:8050` y `:8051` (`lib/destino.js`): el túnel en
producción, la pila efímera en `--local`.

## Escenarios

| Id | Qué hace cada teléfono | Cadencia | Endpoint | Cuántos | Qué mide | Duración |
|---|---|---|---|---|---|---|
| `rastro-punto` | un punto | cada 15 s | `POST /api/patrullero/ubicacion` | 10/30/60/120 teléfonos | p95 del rastro, 5xx, 429 | 180 s por paso |
| `rastro-lote` | un lote de 5 puntos | cada 15 s | `POST /api/patrullero/ubicacion/lote` (límite 30/min por usuario) | 10/30/60/120 | p95 del lote, 5xx, 429 | 180 s |
| `reverb` | socket + firma de tres canales + un punto + latido | punto cada 15 s, latido cada 30 s | `/broadcasting/auth`, `ubicacion`, `GET /api/patrullero/turno` | 10/30/60/120 | p95 de rastro, latido y firma; fallas de WebSocket; latencia del broadcast al muro con `escucha-muro.mjs` de #305 (sólo en modo real) | 180 s |
| `panel` | 60 teléfonos de fondo (punto) y 1/3/5 operadores leyendo la sala | sala cada 10 s | `GET /consola/sala/estado` | 1/3/5 operadores | p95 de la sala bajo carga; sesión vencida | 180 s; sólo con `--con-panel` |
| `despacho` | — | — | — | — | lectura dentro de `panel` + paso manual | — |

Antes del primer paso corre un **humo** de 1 teléfono durante 30 s; si tiene una sola respuesta
500, la corrida se aborta.

**Despacho: paso manual cronometrado** (durante `panel-3` o con 60 teléfonos en marcha):

1. Con la carga de 60 teléfonos en marcha, un operador abre un incidente de prueba ya existente o lo crea con el flujo normal.
2. Abre el selector de patrullas.
3. Comprueba que NINGÚN `DEMO-CARGA-*` aparece como disponible.
4. Cronometra cuánto tarda el selector en responder.
5. Anota el valor en el informe de la corrida.
6. La asignación real NO se hace con simulación: el incidente de prueba se cierra con el flujo normal.

Duración total estimada por omisión: 12 pasos de 180 s + 30 s de preparación cada uno + humo de
30 s = 2 550 s ≈ 43 min. Con panel, 3 pasos más = 3 180 s ≈ 53 min. Una corrida que empieza a las
02:00 termina hacia las 02:53; la guarda no deja empezar una que no quepa antes de las 04:55.

## Criterios de éxito y de aborto

| Criterio | Umbral | Fuente |
|---|---|---|
| Errores de servidor | **0 respuestas 500** (una sola ya falla el paso) | `lib/criterios.js`, `veredictoDelPaso` |
| 429 | ≤ 0,1 % de las peticiones | idem (`OBJETIVOS.tasa_429`) |
| p95 del rastro | ≤ 500 ms | `OBJETIVOS.p95_rastro_ms` |
| p95 de latido, firma de canales y sala | ≤ 800 ms | `OBJETIVOS.p95_otros_ms` |
| p95 del broadcast (si se midió) | ≤ 3 000 ms | `OBJETIVOS.p95_broadcast_ms` |
| Fallas de WebSocket | 0 | `veredictoDelPaso` |
| **Aborto** en el acto | p95 ≥ 1 500 ms o 5xx ≥ 1 % | `ABORTO` (k6 `abortOnFail` y `debeAbortar` tras cada paso) |
| **Aborto** de #305 (vigía) | memoria del VPS < 1 GB, una isla vecina deja de responder `/up`, un contenedor se reinicia, aparece un turno real, empieza un despliegue | `tools/carga/tiempo-real/lib/aborto.js` |

**Línea base**: el banco p95 sin red, en el Xeon, a ritmo acelerado (`REGLA.md` de la medición
`seguridad-integracion-10-medir2`): p95 del punto 29 a 31 ms con 10 a 60 clientes, p95 del lote de
10 puntos 42 a 46 ms, 0 respuestas distintas de 200 en 648 series. Producción suma la VPN, el
túnel SSH y los vecinos del VPS: por eso el objetivo es 500 ms y no 50. Es un punto de partida: se
recalibra con el humo de la primera corrida.

Qué se decide con cada resultado: `EXITO` hasta 120 teléfonos ⇒ la flota actual cabe con margen;
`FALLA` en un escalón ⇒ ése es el techo medido y se busca el cuello en `muestras.jsonl` del vigía;
`ABORTADO` ⇒ se corrige la causa antes de reintentar, nunca se reintenta la misma noche.

## Freno de emergencia

Tres niveles, todos con la misma salida (cortar k6, borrar la simulación con evidencia, informe):

1. **Ctrl-C** (o SIGTERM) en la terminal de `correr.sh`: salida `130` (`143` con SIGTERM).
2. **`freno.sh`** desde otra terminal: deja el archivo de freno (el orquestador lo ve en el
   siguiente segundo, salida `5`) y corta en el acto los contenedores `carga-prod-*-k6-*`, ningún
   otro. Si el orquestador ya no vive, imprime el comando de limpieza y lo ejecuta sólo con
   `freno.sh --limpiar`.
3. **Corte horario**: a las 04:55 hora de Chile el orquestador corta solo (salida `5`, motivo
   «corte horario 04:55»).

**Si el Xeon muere a mitad de la corrida**: limpiar desde otro equipo con la VPN arriba:
`ssh graneros docker exec -e CARGA_TIEMPO_REAL_AUTORIZADA=1 seguridad-graneros-app-frankenphp php artisan carga:tiempo-real limpiar`
y comprobar con `contar`. Los tokens de simulación vencen solos a los 60 minutos; a los 20
minutos sin señal la central recibe un aviso «sin señal» por cada móvil de simulación que quedó.

Salidas de `correr.sh`:

| Código | Significado |
|---|---|
| `0` | Terminó con todos los criterios de éxito y la limpieza en 0 |
| `1` | El prechequeo o la pila no pasaron: no se tocó nada |
| `2` | Uso o guarda: no se tocó nada |
| `3` | Abortada por un criterio |
| `4` | **La limpieza falló: hay que limpiar a mano** |
| `5` | Frenada (freno de emergencia o corte horario) |
| `6` | Terminó sin abortar, pero algún paso no cumplió los criterios |

## Después de la corrida

- El informe queda en `informe.md` de la carpeta de resultados
  (`~/Dev/reports/muni/carga-produccion-<sello>/` en real) y termina con una línea
  `RESULTADO: EXITO`, `RESULTADO: ABORTADO (criterio)`, `RESULTADO: FRENADO (motivo)` o
  `RESULTADO: FALLA (pasos)`. Sin evidencia de limpieza, o con restos, nunca es `EXITO`.
- Verificar la limpieza como en el prerrequisito 5.
- Comparar cada p95 con la línea base del banco p95.
- Un `FALLA` no es un incidente: es información sobre el techo. Se anota y se decide.
- El informe se guarda en `~/Dev/reports/muni/`; nunca lleva datos personales (sólo códigos
  `DEMO-CARGA-NNN` y coordenadas de simulación). Los tokens viven en una carpeta 0700 que se
  borra al salir.

## Riesgos conocidos

- Los móviles de simulación se ven en la sala y en el mapa mientras corre: por eso el aviso a la central.
- Los sockets de simulación suman conexiones a Reverb, que comparte con la operación real.
- El túnel SSH es una sola conexión TCP: puede ser el cuello antes que el servidor.
- El latido cada 30 s es el peor caso (la app sin tiempo real).
- El panel usa una sesión humana: si vence a mitad, el paso falla con «sesión vencida».
- El despacho de escritura no se mide de forma automática.
- El escucha del muro (`escucha-muro.mjs`) se reinicia en cada paso con socket: se lanza después de
  `preparar`, con el plan de ese paso, y se detiene antes del `limpiar` del siguiente. Si se cae a
  mitad de un paso, la corrida aborta con `escucha_caido` en vez de dejar el broadcast «no medido»
  sin aviso. El humo no lo lanza.
- Sin verificar: nunca se ha ejecutado contra producción; la corrida local no incluye la VPN, el
  túnel ni los vecinos del VPS; la latencia del broadcast sólo se mide en modo real.
