# Fase 4.7 — Terreno, ronda 3 · Documento de diseño

Fecha: **2026-09-22** · Repo `seguridad-graneros` · Rama `fase4-completar`.

**Fuente del alcance:** `docs/superpowers/analisis/2026-09-21-brechas-tres-aplicaciones.md`,
sección (D) **Fase 4.7**: F4-45 (teléfono), F4-46, F4-56, F4-57 (encolar), F4-58, F4-59, F4-60,
F4-61, F4-63.

**Plan de ejecución:** `docs/superpowers/plans/2026-09-22-fase4-7-terreno-ronda-3.md` (entrega
**4.7a** con detalle; **4.7b** como esquema con contratos).

**Depende de:** Fase 4.5 (una release firmada del APK ya repartida, `central` y `desenlace` en el
turno) y, para el relevo, de la pantalla de relevo de la consola (4.6a: define el formato E-O2).

---

## 1. Objetivo

Lo que cambia la operación diaria del patrullero: trabajar sin señal en todo el carril de
procedimientos, cerrar el turno sin señal, relevar en la calle, ver a las otras patrullas, dejar
constancia del paso por los puntos de ronda, y que el servidor exija una versión mínima del APK.

---

## 2. Entrega 4.7a (se planifica con detalle)

### F4-57 — El cierre de turno se encola

- La app manda el **hecho sellado**: `POST /turno/cerrar` acepta `capturado_en` (patrón
  `marcaDeCaptura()`), y `Turno::cerrar()` usa esa hora como `finalizado_en` cuando viene. La foto
  del odómetro viaja en la misma acción encolada (ya es base64 en JSON). Si al llegar el turno
  ya lo cerró `CerrarTurnosVencidos`, el servidor **acepta igual** y completa `odometro_final` y
  la foto (idempotente: 200 con el turno cerrado). `salir()` corre **después** de encolar, como
  siempre: la cola sobrevive a `salir()` solo para esta acción (generación de sesión respetada:
  la cola vuelve a intentar en el próximo ingreso **del mismo usuario**, si no, se registra el
  descarte como con el audio).

### F4-63 — Versión mínima del APK

- `POST /api/terreno/token` exige la cabecera `X-Terreno-Version: <versionCode>`; por debajo de
  `config('despacho.apk_version_minima')` responde **426** con `{mensaje, version_minima,
  url_descarga}`. Con `0` (por defecto) no exige nada: **se enciende después de repartir el APK
  firmado**, no antes (E-T4). La app muestra «Actualiza la app» con el enlace. Además, toda
  respuesta de la API de terreno lleva `X-Terreno-Version-Minima` para que la app avise antes de
  que la corten.

### F4-59 — Otras patrullas, primero la lista

- `GET /turno` suma `otras_patrullas: [{codigo, distancia_m, hace_s}]` (máximo 10, solo turnos
  abiertos con señal al día o retrasada, **sin nombres de personas**: E-J6 se cumple mostrando
  el móvil, no al funcionario). Sección «Otras patrullas» en la app: «P-02 a 800 m · hace 1 min».

### F4-58 — Puntos de control de ronda por geocerca

- Tabla `puntos_de_control` (nombre, lat, lng, radio_m, activo) que administra la jefatura en
  Filament; `GET /turno` los trae; la app compara cada lectura del GPS de fondo contra los puntos
  (haversine, en el cliente, sin red) y manda `POST /rondas/{ronda}/pasos` `{punto_id,
  capturado_en}` **encolado**; el servidor deduplica por `(ronda, punto)` en una ventana de 10
  min. Retención: los pasos son parte de la ronda y se conservan con ella (E-J4: 180 días,
  purga nueva). QR/NFC queda fuera (E-O7: exige instalar marcas).

### F4-46 — Checklist de inicio de turno

- Seis ítems fijos (luces, frenos, neumáticos, combustible aproximado, daños visibles con foto,
  equipamiento) sí/no/observación, colgados del tramo vigente (`turno_vehiculos.checklist`
  JSON + `checklist_en`), `POST /turno/checklist` **encolado**, valores por defecto «sí», y se
  pide **una vez por tramo** al entrar con turno abierto. La Dirección ajusta los ítems en
  `config/despacho.php` (`checklist_items`), no en el APK: viajan en `GET /turno`.

## 3. Entrega 4.7b (esquema con contratos; se planifica cuando 4.7a esté en producción)

### F4-56 — Procedimientos sin señal (E-T6: **sí**, id de cliente)

- `POST /procedimientos` acepta `cliente_id` (UUID v4 que genera el teléfono) e **idempotente**:
  si ya existe un procedimiento con ese `cliente_id` para ese turno, responde 200 con el
  existente. Las rutas anidadas (`/pasos`, `/cerrar`, `/derivar`, `/fotos`, `/infracciones`,
  `/audio`) aceptan **`{procedimiento}` = id del servidor o `c:<uuid>`** (binding propio que
  resuelve por `cliente_id`). Con eso el procedimiento entero entra a la cola en orden. Es un
  cambio de contrato **aditivo** (el id numérico sigue valiendo).
- Migración: `procedimientos.cliente_id` (uuid nullable, único por turno).

### F4-45 (teléfono) — Relevo en la calle

- `POST /turno/relevar` `{entrante: {email, password}, odometro, novedades}`: cierra el turno
  saliente y abre el siguiente con el **mismo vehículo** y `odometro_inicial = odometro_final`,
  hereda la ronda abierta si la hay, y registra el traspaso (`relevos`: saliente, entrante,
  novedades, hora). El saliente pasa por `salir()` igual (21.719). Formato del libro de guardia y
  firma: el que defina 4.6a (E-O2); hasta entonces `novedades` es texto.

### F4-61 — Bloqueo al volver al frente (E-T5: **sin biometría**)

- Tras N minutos en segundo plano (`config` en `GET /turno`, 5 por defecto) la app pide **la
  contraseña de nuevo** (no un PIN propio: no hay nada nuevo que guardar) y el botón de pánico
  sigue visible y operativo en la pantalla bloqueada. Cero dependencias nuevas.

### F4-60 — Push con la app cerrada

- **Bloqueado por E-T1** (cuenta de Firebase de la Muni). No se planifica; F4-07 (acuse) y F4-37
  (aviso que insiste) cubren lo peor.

---

## 4. Seguridad

- `capturado_en` siempre pasa por `marcaDeCaptura()` (futuro y anterior al turno se rechazan).
- Idempotencia de `cliente_id` acotada al turno: un UUID adivinado de otro turno da 403.
- 426 no filtra nada: la versión mínima es pública por diseño (va en cada respuesta).
- Otras patrullas: nunca nombres; solo código del móvil, distancia y antigüedad.
- Puntos de control: el cliente calcula la geocerca, el servidor **revalida** con la posición
  registrada más cercana en el tiempo (± 2 min) antes de aceptar el paso.

## 5. Decisiones tomadas por César

| id | Decisión | Por qué |
|---|---|---|
| **E-T6** | Sí: `cliente_id` idempotente por turno, contrato aditivo | Sin esto el patrullaje de iniciativa propia no se registra sin cobertura, que es la mayor parte del turno |
| **E-T4** | Versión mínima configurable, apagada (0) hasta repartir el APK firmado | Encenderla antes deja la flota fuera |
| **E-T5** | Bloqueo con la contraseña de siempre, sin biometría ni PIN | Respeta cero dependencias y no guarda un secreto nuevo en el teléfono |
| **E-O7** | Geocerca, no QR/NFC | No exige instalar ni mantener marcas físicas |
| **E-J6** | Otras patrullas por código de móvil, sin personas | Interno y proporcionado; no muestra funcionarios |
| **E-P6** | El patrullero puede: checklist, relevo (con credenciales del entrante) y puntos de control; **no** abrir un turno desde cero (sigue en la central) | Mantiene el control de la central sobre quién sale y con qué |
| **E-T1** | FCM no se planifica | Sin cuenta de Firebase no hay nada que construir |
