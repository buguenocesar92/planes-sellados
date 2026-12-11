# Seguridad Graneros: prueba en terreno de la APK 1.3.8

Fecha: 20-nov-2026. Para: César. Lo ejecuta el arquitecto (la sesión de Claude) en todo lo que sea servidor;
César maneja el teléfono, recorre y anota.

Fuentes: planes en `~/Dev/reports/muni/seguridad-planes-20261117/` (posiciones por lote, rastro nativo
subida/traspaso/captura, diseño del rastro nativo, un reportero por turno, GPS nativo ajustes, fotos como archivo,
rendimiento de la app, APK R8 y splash, R8 ajustes) y `docs/DESPLIEGUE.md` de las ramas
`release/claude-integracion-8-20261120`, `feature/claude-posiciones-en-vivo-20261118` y
`feature/claude-apk-r8-y-splash-20261119`. Los nombres de los interruptores los revisé en `config/features.php` de
esas ramas, no en los planes.

---

## 1. Qué trae esta APK y por qué hay que probarla en la calle

| Cambio | Qué notará la central | ¿Tiene interruptor? |
|---|---|---|
| **Envío por lotes y HTTP nativo**: el GPS ya no manda un punto por petición. Junta los puntos y los manda cada 12 s, y lo hace por un canal que Android no frena con la pantalla apagada. | El móvil se mueve en el mapa casi en vivo aunque el patrullero lleve el teléfono bloqueado. En el piloto, 469 de 517 puntos llegaron con más de 2 min de atraso. | No. Viene dentro de la APK. |
| **GPS nativo (subida)**: el recorrido se guarda cifrado en el teléfono y lo sube Android directamente, en lotes cada 5 s. | Lo mismo, más firme con la pantalla apagada. | Sí: `rastro-nativo-de-terreno` |
| **Captura propia**: un servicio de Android que sigue tomando el GPS aunque se cierre la app desde «recientes». | No hay huecos cuando el patrullero «cierra» la app. Queda fija la notificación «Turno activo». | Sí: `rastro-nativo-captura` |
| **Un teléfono por turno**: si van dos funcionarios con la app, reporta uno solo, y el otro toma el relevo si el primero se calla. | Se acaba el recorrido en zigzag. Hay la mitad de peticiones. | Sí: `un-reportero-por-turno` |
| **Fotos como archivo**: la foto del procedimiento sale como archivo (pesa 25 % menos) y, mientras espera señal, queda en otro almacén del teléfono. | Ninguno, si funciona. | No. |
| **Arranque rápido**: el turno, con su botón de pánico, aparece a los 2 s aunque la central no conteste. | Ninguno. | Solo la medición: `medicion-de-terreno` |
| **Minificación R8 y splash WebP**: la APK sale más chica. El riesgo es que una pieza interna (cámara, GPS de fondo, notificaciones) quede rota y falle recién en la calle. | Ninguno, si funciona. | No. |

**Por qué en la calle.** Las pruebas automáticas comprueban el contrato con el servidor. No comprueban cómo se porta
Android con la pantalla apagada, con la app cerrada desde recientes, sin señal o en otra marca de teléfono. Eso solo
lo da un recorrido real. El propio runbook lo dice: «Sin ese teléfono, el cambio queda sin verificar».

---

## 2. Antes del día de la prueba (lo hace el arquitecto; César solo confirma)

### 2.1 El servidor tiene que ir primero

1. **Desplegar en producción el código del servidor con todos los interruptores apagados.** Hoy esto vive en dos
   lugares:
   - **R8** (`release/claude-integracion-8-20261120`): fotos como archivo, medición, cierre por inactividad y
     versión nueva en pantallas. **Ojo:** cuando revisé, esa rama tenía a medio terminar una fusión de
     `feature/claude-rendimiento-consola-20261119`, con 79 archivos preparados sin commit y otra sesión
     trabajando ahí. Esa fusión es la que trae el envío por lotes.
   - **R9** (`feature/claude-posiciones-en-vivo-20261118`, con los ajustes del GPS nativo ya aprobados): trae los
     interruptores `rastro-nativo-de-terreno`, `rastro-nativo-captura` y `un-reportero-por-turno`.

   **Por qué el orden importa:** una APK nueva contra un servidor viejo recibe un error (422) en **cada foto**, y
   sin R9 en el servidor los tres interruptores del GPS no existen.
2. **Migración del reportero**: aplicar `docs/migraciones/2026-11-19-reportero-en-turnos.sql.txt`, o desplegar con
   `APLICAR_MIGRACIONES=true` solo en esa corrida y devolverla a `false`. Sin la columna, `un-reportero-por-turno`
   no rige.
3. **Comprobar que la caché de producción es Redis** (`CACHE_STORE`). Sin Redis, el relevo entre teléfonos nunca
   ocurre.
4. **Comprobar la versión mínima** (`TERRENO_VERSION_MINIMA`). La APK de «prueba» tiene número de versión 1. Si la
   mínima de producción es mayor que 1, la APK de prueba recibe «actualiza la app» y no entra. En ese caso la prueba
   se hace con la **APK firmada 1.3.8** (número 10308), instalada solo en el teléfono de prueba y **sin** publicarla
   para la flota (no se corre `sincronizar-apk-vps.yml` ni se promueve en el catálogo).

### 2.2 La APK

5. La PR de la APK, en verde, incluido el job «E2E del APK en emulador Android» y su paso «El APK del E2E pasó por
   R8 y conserva los plugins propios». Un job omitido no cuenta como verde: si salió omitido, se lanza a mano.
6. `apk.yml` con `variante=prueba` (o la etiqueta `v1.3.8`, según el punto 4). El arquitecto le deja a César el
   archivo `.apk` y su suma `.sha256`.
7. Antes de entregar la APK, los tests instrumentados del lado nativo (`./gradlew :app:connectedDebugAndroidTest`)
   en un emulador o en un teléfono. Así lo pide el runbook del rastro nativo.

### 2.3 Personas y avisos

8. **Avisar a la sala y a Jefatura** del día y la hora. El pánico de prueba llega a la sala real y notifica a los
   supervisores reales. No existe un pánico «de mentira».
9. **Cuenta de prueba**: una cuenta con **solo** el rol Patrullero, que no sea de una persona de la flota. Para la
   parte de «un teléfono por turno» hacen falta **dos** cuentas y **dos** teléfonos en el mismo turno.
10. **Vehículo**: uno del registro acordado con Jefatura para la prueba. El turno de prueba se ve en la sala como
    cualquier otro.
11. **Datos personales.** El recorrido de quien lleva el teléfono es dato personal (Ley 21.719). Quien lo lleva
    tiene que saberlo y aceptarlo. Se borra solo a los 30 días con la purga del rastro (`DESPACHO_RASTRO_DIAS`). No
    sacar capturas del mapa ni de la base fuera de la Municipalidad.

### 2.4 Riesgo que hay que conocer: los interruptores valen para TODO el sistema

Los interruptores no se encienden para un solo teléfono: se encienden para toda la flota.

| Interruptor | ¿Afecta a la flota con la APK 1.3.7 mientras dura la prueba? |
|---|---|
| `medicion-de-terreno` | No. Solo informa una APK que trae la medición. |
| `rastro-nativo-de-terreno` | No. Una APK sin el plugin nativo sigue enviando por la web. |
| `rastro-nativo-captura` | No. Exige la APK nueva. |
| `un-reportero-por-turno` | **Sí.** Con teléfonos viejos el servidor **igual** deja de guardar en vivo lo reciente del segundo teléfono de cada patrulla. No da error y no se pierde evidencia, pero cambia lo que la sala ve de **todas** las patrullas que lleven dos teléfonos. |

Por eso `un-reportero-por-turno` se enciende **al final**, por el menor tiempo posible, en un horario tranquilo y
con la sala avisada. Después se apaga.

---

## 3. El teléfono

- **Uno de prueba, nunca uno de la flota.** La APK de prueba es de depuración: no se instala encima de la versión
  oficial, así que hay que desinstalar la app, y con eso se pierde lo que el teléfono tenía guardado sin enviar.
- De preferencia, **la misma marca y modelo que la mayoría de la flota**: Samsung y Xiaomi recortan el segundo plano
  cada uno a su manera. Si se puede, un segundo teléfono con Android 11 o anterior para mirar el splash.
- Con **chip de datos móviles** (no solo Wi-Fi), la batería **sobre 80 %** y sin modo de ahorro de batería.
- Para «un teléfono por turno», **un segundo teléfono de prueba** con las mismas condiciones.

### Instalarla (César)

1. Si el teléfono tiene la app de Seguridad, **desinstalarla**.
2. Copiar al teléfono el `.apk` que entregó el arquitecto y abrirlo. Android pide permiso para «Instalar apps
   desconocidas»: concederlo solo a la app con que se abrió el archivo.
3. Abrir la app. Mirar el **splash** (el escudo centrado y sin deformar, con el teléfono vertical y después
   horizontal).
4. Ingresar con la cuenta de prueba.
5. En **«Preparar este teléfono»**, dejar todo en verde: ubicación **«Permitir todo el tiempo»** y **sin
   optimización de batería**. Tocar cada «Abrir» y comprobar que lleva a la pantalla correcta de Ajustes.
6. Avisar al arquitecto. Él comprueba que el teléfono aparece en el panel (Usuarios → la cuenta → teléfonos) **con
   su modelo**.
7. Abrir el turno con el vehículo de prueba.

---

## 4. Los interruptores durante la prueba: orden y comando

Los enciende y los apaga **el arquitecto**, cuando César avisa por teléfono o chat «terminé el tramo N». César no
escribe comandos.

Cómo se conecta el arquitecto (por la VPN, en el servidor de la isla, igual que en el runbook):

```bash
ssh graneros
cd /srv/app-seguridad/repo          # como el usuario de la isla
PC="docker compose --env-file .env -f docker-compose.yml -f docker-compose.prod.yml"
```

Antes de empezar, el arquitecto anota el estado de los interruptores con esta consulta de solo lectura. Si un
interruptor no tiene fila, rige su valor por defecto:

```sql
SELECT name, value, updated_at FROM features
WHERE name IN ('medicion-de-terreno','rastro-nativo-de-terreno','rastro-nativo-captura','un-reportero-por-turno');
```

| Paso | Momento | Comando (lo corre el arquitecto) | Qué cambia en el teléfono |
|---|---|---|---|
| 0 | Antes de salir | `$PC exec -T --user www-data app php artisan feature medicion-de-terreno encendida` | La app informa cuánto tardó en abrir y cuánto tardan sus acciones, sin datos personales. Se lee después con `$PC logs app \| grep rendimiento-terreno`. |
| 1 | Tramo A (control): todo lo demás apagado | — | Envío por lotes por el camino web. |
| 2 | Al terminar el tramo A | `$PC exec -T --user www-data app php artisan feature rastro-nativo-de-terreno encendida` | César abre la app una vez (para que relea el turno) y espera ver pasar un punto en la sala. |
| 3 | Al terminar el tramo B | `$PC exec -T --user www-data app php artisan feature rastro-nativo-captura encendida` | César abre la app una vez. Debe aparecer **una** notificación «Turno activo», no dos. |
| 4 | Al terminar el tramo C, con el segundo teléfono en el mismo turno | `$PC exec -T --user www-data app php artisan feature un-reportero-por-turno encendida` | Uno de los dos teléfonos pasa a «reserva». |
| 5 | Al terminar el tramo D | `$PC exec -T --user www-data app php artisan feature un-reportero-por-turno apagada` | Vuelven a reportar los dos (en la petición siguiente). |
| 6 | Al terminar la prueba | `… feature rastro-nativo-captura apagada`, `… feature rastro-nativo-de-terreno apagada`, `… feature medicion-de-terreno apagada` | Todo como antes. Encenderlos para la flota es otra decisión (ver el runbook de encendidos). |

Si un tramo falla, el arquitecto apaga **en el acto** el último interruptor encendido. Los teléfonos vuelven solos
al camino anterior en la relectura siguiente del turno, sin reinstalar nada.

**Apagar el GPS nativo con señal.** Si `rastro-nativo-de-terreno` se apaga mientras el teléfono está sin señal, lo
que tenía guardado no sale después y se borra al cerrar sesión. Se apaga con el teléfono **con** señal.

---

## 5. El recorrido (César)

Duración total: unas 2 horas, en vehículo, por calles conocidas y con al menos un lugar sin señal. Anotar en la
planilla del final la **hora exacta** (con segundos, del mismo teléfono) de inicio y fin de cada tramo y de cada
evento: sin esas horas no se puede medir.

**Tramo A: control, 15 min.** Pantalla apagada, teléfono en el bolsillo o en el soporte, en movimiento y con señal.

**Tramo B: GPS nativo, 15 a 30 min** (después del paso 2).
- Pantalla apagada todo el tiempo.
- Una **detención de 2 minutos** con el motor andando.
- **Perder la señal:** entrar a un lugar sin cobertura, o poner el modo avión, por 3 a 5 minutos en movimiento, y
  volver. Anotar la hora en que se perdió y en que volvió.
- Al final, encender la pantalla: la tarjeta de la cola debe decir **«Todo enviado»**.

**Tramo C: captura propia, 15 min** (después del paso 3).
- Con la app abierta, **cerrarla desde recientes** (deslizarla fuera) y seguir 10 min con la pantalla apagada. Antes,
  en esta situación se detenía el GPS. Ahora debe seguir reportando. La notificación «Turno activo» sigue a la vista.
- Si el teléfono va con cable a un computador de informática, el arquitecto puede además forzar la muerte del
  proceso (`adb shell am kill cl.graneros.seguridad.terreno`) y medir cuánto tarda en retomar. Si no hay cable, se
  anota «no probado».

**Pánico de prueba** (en el tramo B o C, con la sala avisada). Tocar el pánico. En la sala debe aparecer en
segundos, **con su ubicación**. La sala lo atiende y lo cierra, y anota en la observación que fue una prueba.

**Foto** (con turno abierto, en un procedimiento de prueba).
1. Una foto con señal: tiene que aparecer en la galería del procedimiento en el panel.
2. Otra en **modo avión**. Después, cerrar la app desde recientes, reabrirla, quitar el modo avión y comprobar que
   la foto llega.
3. La foto del **odómetro** al cerrar el turno (esa sigue saliendo por el camino antiguo y tiene que seguir
   funcionando).

**Tramo D: cambio de patrullero, 15 min** (dos teléfonos en el mismo turno, después del paso 4).
1. Los dos con la pantalla apagada y en movimiento. A los 5 min, **apagar el teléfono del conductor** (el que
   reporta). En unos 65 s (45 s de silencio más 20 s de presentación) el otro debe tomar el relevo, y la sala no
   debe perder al móvil.
2. **Pánico desde el teléfono de reserva**: tiene que llegar con su propia ubicación.
3. Prender de nuevo el teléfono del conductor: recupera el relevo, pero no antes de 2 min.
4. **El mismo teléfono con otra persona:** en un teléfono, «Salir» y que ingrese la otra cuenta de prueba. No debe
   heredar el recorrido pendiente de la cuenta anterior.

**Durante toda la prueba**, anotar lo raro: que la app se cierre sola, un botón que no responda, la cámara que no
abra, la notificación de incidente asignado que no suene o no vibre, el dictado que no funcione. Con R8, una pieza
rota puede fallar sin aviso.

**Al final:** «Salir del dispositivo» tiene que dejar el teléfono limpio. Anotar la batería al inicio y al final de
cada tramo.

---

## 6. Qué mirar en la sala (una segunda persona, o César al volver)

- **El móvil se mueve en el mapa con la pantalla del teléfono apagada**, sin saltos de minutos. En el tramo A puede
  ir algo más atrasado (cada 12 s). En el B y el C debe ir casi en vivo (cada 5 s).
- **Detención de 2 min:** el móvil queda quieto, no desaparece.
- **Sin señal:** el móvil queda congelado en el último punto. Al volver la señal, **el tramo perdido se dibuja
  completo**, sin una línea recta que cruce manzanas.
- **Sin zigzag** en el tramo D (un solo teléfono reporta).
- **Pánico:** aparece en segundos y con ubicación.
- **Registro de actividad**, canal `terreno`, evento `relevo-de-reportero`: quién relevó a quién y por qué
  (`inicio`, `silencio`, `conductor`). Nunca muestra coordenadas.

---

## 7. La medición (consulta de solo lectura, la corre el arquitecto)

El atraso de cada punto es la diferencia entre la hora en que llegó al servidor (`created_at`) y la hora en que el
teléfono lo tomó (`registrado_en`). Se mide **por tramo**, con las horas de la planilla. Para la parte sin señal se
corre aparte: ahí el atraso alto es lo esperado.

```sql
-- Una vez por tramo con señal (:turno, :desde, :hasta)
SELECT COUNT(*)                                                                    AS puntos,
       SUM(TIMESTAMPDIFF(SECOND, registrado_en, created_at) <= 30)                 AS hasta_30_s,
       ROUND(100 * SUM(TIMESTAMPDIFF(SECOND, registrado_en, created_at) <= 30) / COUNT(*), 1) AS pct_hasta_30_s,
       SUM(TIMESTAMPDIFF(SECOND, registrado_en, created_at) > 120)                 AS mas_de_2_min,
       MAX(TIMESTAMPDIFF(SECOND, registrado_en, created_at))                       AS peor_atraso_s,
       MAX(TIMESTAMPDIFF(SECOND, registrado_en, created_at))
         - MIN(TIMESTAMPDIFF(SECOND, registrado_en, created_at))                   AS dispersion_s,
       MIN(bateria) AS bateria_min, MAX(bateria) AS bateria_max
FROM posiciones_vehiculo
WHERE turno_id = :turno
  AND registrado_en BETWEEN :desde AND :hasta;
```

```sql
-- Huecos: los 10 saltos más largos entre puntos seguidos del tramo
SELECT registrado_en,
       TIMESTAMPDIFF(SECOND, LAG(registrado_en) OVER (ORDER BY registrado_en), registrado_en) AS segundos_desde_el_anterior
FROM posiciones_vehiculo
WHERE turno_id = :turno AND registrado_en BETWEEN :desde AND :hasta
ORDER BY segundos_desde_el_anterior DESC
LIMIT 10;
```

El arquitecto las corre con `$PC exec -T --user www-data app php artisan tinker` y `DB::select(...)`, solo con
`SELECT`. Para el informe no hace falta sacar coordenadas.

**El reloj del teléfono.** La resta mezcla el reloj del servidor con el del teléfono. Si el teléfono está adelantado
o atrasado, todos sus atrasos se corren por igual: por eso la consulta trae la dispersión. Si el peor atraso y el
mejor están cerca de un mismo número alto, el problema es el reloj, no el envío.

La medición del arranque está en el registro: `$PC logs app | grep rendimiento-terreno` (tiempo hasta la primera
pantalla, y p50/p95 de cada tipo de acción).

---

## 8. Criterio de aceptación

La APK pasa si se cumple **todo** esto:

| # | Qué | Umbral |
|---|---|---|
| 1 | Puntos con 30 s o menos de atraso, en los tramos B y C con señal | **95 % o más** (`pct_hasta_30_s >= 95`) |
| 2 | Puntos con más de 2 min de atraso fuera del tramo sin señal | **Ninguno** |
| 3 | El tramo sin señal | Llegan **todos** sus puntos al volver la señal |
| 4 | Huecos entre puntos en movimiento (también después de cerrar la app desde recientes, tramo C) | **Ninguno** de más de 60 s |
| 5 | Batería | Caída por hora no más de **2 puntos** sobre la del tramo A |
| 6 | Pánico (normal y desde el teléfono de reserva) | Llega a la sala con ubicación |
| 7 | Fotos (con señal, sin señal y tras cerrar la app, odómetro) | Llegan todas |
| 8 | Relevo en el tramo D | Ocurre en unos 65 s y la sala no pierde al móvil |
| 9 | Arranque | Turno y pánico a la vista en unos 2 s |
| 10 | R8 | Ninguna pieza rota: ingreso, cámara, GPS de fondo, notificación con vibración, cola sin señal, dictado, «Preparar este teléfono», «Salir del dispositivo» |

El tramo A no tiene que cumplir el 95 %: es la línea base. Aun así debe ser mucho mejor que el piloto (469 de 517
puntos atrasados más de 2 min).

**Si falla solo el atraso** (puntos que llegan tarde pero llegan): falla el envío. Se apaga
`rastro-nativo-de-terreno` y se revisa. **Si fallan los huecos** (puntos que nunca se tomaron): falla la captura.
Es el caso de `rastro-nativo-captura`.

**Si falla R8** (algo roto que funcionaba en la 1.3.7): no se publica la APK.

---

## 9. Volver atrás

| Qué | Cómo | Cuánto tarda |
|---|---|---|
| GPS nativo, captura propia, un teléfono por turno, medición | El arquitecto: `… php artisan feature <nombre> apagada` | En la relectura siguiente del turno; sin reinstalar |
| La APK en el **teléfono de prueba** | Desinstalar e instalar la 1.3.7 de su release | Minutos; se pierde lo guardado sin enviar en ese teléfono |
| La APK en la **flota**, si ya se hubiera repartido | **No sirve reinstalar la 1.3.7 encima**: Android rechaza una versión menor. Hay que sacar una release nueva (1.3.9) que revierta el cambio, con número mayor. Esa actualización no borra sesión, cola ni identificador. | Un ciclo de release |
| El servidor | No volver a una versión anterior a «fotos como archivo» mientras haya APK nuevas en la calle: cada foto daría error | — |

Esta prueba **no** publica la APK para la flota. Publicarla (`sincronizar-apk-vps.yml`, catálogo en piloto y
después estable) y subir `TERRENO_VERSION_MINIMA` son pasos posteriores, cuando la prueba pase.

---

## 10. Lista para imprimir

**Antes (arquitecto)**
- [ ] Servidor R8 + R9 desplegado, todos los interruptores apagados
- [ ] Migración del reportero aplicada; `APLICAR_MIGRACIONES` de vuelta en `false`
- [ ] `CACHE_STORE` es Redis
- [ ] `TERRENO_VERSION_MINIMA` revisada; decidido si va la APK de prueba o la firmada
- [ ] CI de la APK en verde, con el E2E del emulador R8 (no omitido)
- [ ] Tests instrumentados nativos corridos
- [ ] Estado de los interruptores anotado (consulta `features`)

**Antes (César)**
- [ ] Sala y Jefatura avisadas (día, hora, pánico de prueba)
- [ ] Dos cuentas de prueba solo Patrullero; vehículo de prueba acordado
- [ ] Quien lleva los teléfonos sabe que su recorrido queda registrado 30 días
- [ ] Teléfono 1 y teléfono 2 de prueba (no de la flota), con chip de datos, batería sobre 80 %, sin ahorro de batería

**Instalación**
- [ ] App anterior desinstalada · APK instalada · splash bien en vertical y horizontal
- [ ] Ingreso OK · teléfono visible en el panel con su modelo
- [ ] «Preparar este teléfono» todo en verde · cada «Abrir» lleva a la pantalla correcta
- [ ] Turno abierto · paso 0: `medicion-de-terreno` encendida

**Recorrido** (hora inicio / hora fin / batería inicio / batería fin)
- [ ] Tramo A, control, 15 min, pantalla apagada ____ / ____ / ___ % / ___ %
- [ ] Paso 2: `rastro-nativo-de-terreno` encendida · app abierta una vez · punto visto en la sala
- [ ] Tramo B, nativo, 15 a 30 min ____ / ____ / ___ % / ___ %
  - [ ] Detención de 2 min a las ____
  - [ ] Sin señal desde ____ hasta ____
  - [ ] Al final, «Todo enviado»
- [ ] Paso 3: `rastro-nativo-captura` encendida · **una** notificación «Turno activo»
- [ ] Tramo C, captura, 15 min ____ / ____ / ___ % / ___ %
  - [ ] App cerrada desde recientes a las ____ · siguió reportando
  - [ ] (Opcional, con cable) proceso forzado a morir · retomó en ___ s
- [ ] Pánico de prueba a las ____ · llegó con ubicación · la sala lo cerró como prueba
- [ ] Foto con señal · foto en modo avión + app cerrada + llegó · foto del odómetro
- [ ] Paso 4: `un-reportero-por-turno` encendida (sala avisada)
- [ ] Tramo D, dos teléfonos, 15 min ____ / ____
  - [ ] Conductor apagado a las ____ · relevo a las ____ (unos 65 s)
  - [ ] Pánico desde la reserva con ubicación
  - [ ] Conductor de vuelta · recuperó el relevo después de 2 min
  - [ ] Otra cuenta en el mismo teléfono · no heredó el recorrido pendiente
- [ ] Paso 5: `un-reportero-por-turno` apagada
- [ ] Notificación de incidente asignado con vibración · dictado · cola sin señal
- [ ] «Salir del dispositivo» deja el teléfono limpio
- [ ] Paso 6: los otros tres interruptores apagados

**Resultado (arquitecto)**
- [ ] Tramos B y C: ___ % de puntos con 30 s o menos (meta: 95 % o más)
- [ ] Más de 2 min fuera del tramo sin señal: ___ (meta: 0)
- [ ] Tramo sin señal completo: sí / no
- [ ] Huecos de más de 60 s en movimiento: ___ (meta: 0)
- [ ] Batería por hora, tramo A ___ / B ___ / C ___ (meta: no más de 2 puntos sobre A)
- [ ] Arranque, primera pantalla: ___ s (meta: unos 2 s)
- [ ] Nada roto por R8: sí / no
- [ ] **Veredicto: pasa / no pasa**. Informe en `~/Dev/reports/muni/`
