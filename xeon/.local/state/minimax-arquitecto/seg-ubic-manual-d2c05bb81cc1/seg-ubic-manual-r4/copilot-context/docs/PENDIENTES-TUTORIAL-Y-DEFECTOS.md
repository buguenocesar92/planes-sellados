# Pendientes: tutorial en video, manuales por rol y defectos (corte 2026-10-01)

Puesto al día contra `origin/develop` (`8ddb0d2f`) el 2026-10-01. Reemplaza el corte del 2026-09-29: el detalle de
las tandas de la nube de ese día (defectos, E2E, herramientas de regrabación) está en `git log` y en la tabla «Estado»
de `docs/manual/funcional/defectos-encontrados.md`. Cada punto «hecho» se comprobó en el historial de `origin/develop`.

## Hecho (en develop)

- **Auditoría security-audit:** las 25 pistas corregidas (#51, `9d9616ae`), integrada con develop sin conflictos. Queda
  una decisión de César (ver abajo, #17).
- **Rama de diseño del tutorial (#52, `13767850`):** ~70 arreglos de diseño y accesibilidad, marca municipal en la
  consola, sala en móvil, guiones y montaje corregidos. Reemplaza al antiguo `fix/defectos-tutorial`.
- **Capturas de los manuales regeneradas** (`adcf9735`, `1ce9bc82`): WebP, con el generador
  `tools/demo/capturas-del-manual.mjs` y su manifiesto (`capturas-manifiesto.mjs`, 140 capturas). Se cierra el punto
  «refrescar y convertir a WebP»; la del patrullero se toma con el bundle de release del APK.
- **Guiones al día** (`89e6fdc7`, `c20fa452`): textos actuales de la sala y el APK; c09 y c17b sin rótulo propio porque
  el motor ya pone el chip por mitad.
- **demo-engine v1.16.1** (`244e8423`): pin en `package.json`; trae `sembrar` como función y `demo vivo`.
  **Cuidado con el tag `v1.16.0`: quedó por error sobre el commit de la 1.15.0** (`126a9d2`, su `package.json` dice
  1.15.0). No fijar nada a ese tag; usar `v1.16.1`.
- **axios `^1.20.0`** y brace-expansion 5.0.12 (`2a7c0781`): cierra las 2 altas de `npm audit`.
- **Folio del primer registro del año sin deadlock 1213** (`075444fb`).
- **Tests de Vitest estabilizados** (`5f1da7dc`, `4622ee83`, `df76b5b4`, `41e07a15`): consultas acotadas, `useRuta` falso
  con una sola función y el import diferido del mapa esperado fuera del plazo de 1 s.
- **`.env.example`:** `62a8279d` agrega `CARGA_REVERB_AUTH_URL`, `DENUNCIA_CON_FOTOS_*` y `REDIS_QUEUE_BLOCK_FOR`, y
  ningún commit posterior toca ese archivo ni `config/queue.php` ni `config/broadcasting.php`. **No corrí
  `DocumentacionAlDiaTest` en este worktree** (sin contenedor ni `vendor` propio) y no leí `.env.example`: confirmar con
  `make test`, en especial `HORIZON_MEMORY_LIMIT` y las claves de la auditoría que el corte anterior daba por faltantes.
- Además, ya en develop: la jefatura audita en solo lectura, borrar incidentes es del administrador con papelera
  (#92), «Adjuntar fotos» decodifica una vez (#93), detalle de la novedad y del pánico de apoyo en el APK (#94),
  `Idempotency-Key` permitida en CORS (#97), spec de distribución de APK y MDM (#96).

## En curso

- **Vista de demostración** (rama local `feat/vista-de-demostracion`, HEAD `784382bf`, sin remoto; spec
  `docs/superpowers/specs/2026-09-30-vista-de-demostracion-design.md`, que vive sólo en esa rama): `/consola/demostracion`
  con las superficies reales en marcos (teléfono, sala, panel). Las decisiones D1 a D12 del spec están marcadas
  «revisables por César» (cabeceras de encuadre intactas, token y cookie del vecino de demo, build «espejo» del APK,
  toque sobre los botones, evento de cámara y foto ficticios). Parte del modo demostración (#64).

## Pendiente para César (no lo puede hacer un agente)

1. **Decisión #17** (anonimizar todos los orígenes de incidente, no sólo las denuncias web) **antes del merge a `main`**
   (`docs/DESPLIEGUE.md`, «César debe confirmar la decisión #17»; spec
   `2026-09-29-correcciones-auditoria-security-audit-design.md`).
2. **Producción:** aplicar a mano el SQL de `docs/migraciones/` (vía del pivote del vecino, transcripciones de audios
   purgados, derivaciones ligadas al incidente, y los 6 de #89 sin respaldo) y poner las variables nuevas en el `.env`
   de producción. Orden y avisos en `docs/DESPLIEGUE-POST-MAIN.md`. Nunca automático.
3. **Teselas locales:** correr `docker/teselas/preparar-teselas.sh` (necesario para la captura `vecino/07` y para que la
   denuncia no diga «El mapa no se pudo cargar» sin internet).
4. **Las 11 decisiones de la lista E del tutorial:** identidad y nombre único del servicio, FAQ en borrador, 134 de la
   PDI en la portada, plazos de la sala por confirmar, pánico despachado a la misma patrulla, teselas locales, portada
   y cierre en todos los capítulos, c21 en el curso de supervisores, línea en «Últimas 12 horas» al confirmar un aviso,
   «solo» o «sólo», y si el tutorial incluye el audio mientras siga apagado. Detalle en el consolidado de diseño
   («Decisiones para César»).
5. **Versión del APK de demo** (`DEMO_VERSION_TERRENO`, hoy `1.0.0` por defecto en `tools/demo/grabar.sh`): fijar una
   y exportarla en toda la sesión de grabación.
6. **Ramas remotas ya mergeadas (~40):** borrarlas; el hook bloquea el push destructivo, hay que hacerlo a mano.
7. **Carpetas `~/Dev/demo-engine-c*` sobrantes:** hoy no existen (`~/Dev` sólo tiene `demo-engine`, con un solo
   worktree); nada que limpiar salvo que reaparezcan.
8. **Decisiones de negocio abiertas desde antes:** «Anulado» de procedimiento, verificación de inventario, sumar apoyo
   desde la sala, widget ARCOP sólo para el administrador, throttle `credenciales` en el token del APK, y las dos de
   la segunda tanda del 09-29 (el acompañante retoma el procedimiento del conductor; «una de las dos» en la denuncia).

## Pendiente técnico

- **Capítulos de octubre (2026-10-02, rama `docs/videos-octubre`):** siete capítulos nuevos con lo mergeado desde
  el 29-09 (01b teléfono de patrulla, 07b avisos en el teléfono, 10b pánico sin red, 12b fotos, 16c sala móvil y
  segunda pantalla, 21b papelera, 22 modo demostración) y c07 regrabado (croquis en vivo). El APK de los videos
  ahora escucha a la central en vivo (origen `localhost` en `servir-terreno.mjs` + `terreno.usuario-id` en
  `entrarDirecto`): **los capítulos de APK grabados antes (03, 10, 13, 14, 17a) se grabaron sin canal en vivo**;
  conviene regrabarlos. Quedan:
  1. **Tag `v1.17.0` de demo-engine mal puesto:** apunta a `8aaf8fb`, el mismo commit que `v1.16.1`, sin el
     arreglo de idioma de `fix/idioma-campos-nativos` (88f377a). No subir el pin a `v1.17.0` hasta corregirlo.
  2. **c22 se pausa en el paso 2 y avanza a mano sólo hasta el 4** porque en la máquina de grabación no está compilado el APK espejo
     (`npm run app:build:espejo` → `storage/app/terreno-espejo/`); con él se puede mostrar el guion completo.
  3. **c01b se arma con capturas del emulador** (`tools/demo/telefono-de-patrulla/clips-desde-capturas.sh`):
     APK de prueba de release firmado con una llave desechable y con HTTP local permitido sólo en esa
     compilación (se ve la fila «Servidor», propia de las compilaciones de prueba). Falta «Turno activo», que
     pide ingresar contra un servidor.
  4. **10b completa el teléfono de la central con un número ficticio** (+56 9 0000 0000) en la respuesta de
     `GET /turno`: en local no está `DESPACHO_TELEFONO_CENTRAL`, y sin él el bloque «Llamar / SMS» no se dibuja.
  5. **Datos sueltos en la base local:** se borraron a mano pánicos y avisos «PRUEBA…» de sesiones anteriores
     (…-000238, 247, 249, 252-256) que el sembrado no limpia porque no llevan la marca de la demo.
  6. **Silencios largos que quedan en el montaje** (`silencedetect`, −50 dB, ≥ 8 s): 44 s en c16b (la
     reproducción del recorrido) y 9 s en c17a, ambos de la grabación del 01-10. Los capítulos nuevos no tienen.

- **Regrabación del tutorial: hecha el 2026-10-01** sobre develop (a9c9d997) más la rama
  `fix/regrabacion-guiones` (sin push), con demo-engine 1.16.1 y el interruptor `modo-demostracion` apagado al
  grabar. 25 capítulos (09b y 16b por primera vez), `tutorial-completo.mp4` de 33:53 (2 032,5 s) copiado a
  `~/Dev/tutorial-seguridad-graneros.mp4` (respaldo del anterior: `tutorial-seguridad-graneros.2026-09-29.bak.mp4`)
  y los 7 cursos. Subtítulos: 0 líneas > 42; negros sólo en el fundido final. La rama arregla 9 guiones que la app
  dejó atrás (c00/c04/c11 ficha `posicion`, c03 «Actualizar» y «Todo en orden», c06 y c09 con la M-02 disponible,
  c13 procedimiento sembrado en curso, c16 resumen «Al abrir», c16b pánico agrupado y `moverFlota`) y dos defectos de
  la app: la descarga del CSV del reporte iba por `wire:navigate` (no descargaba) y el selector «Recorrido» rotulaba
  los turnos cerrados «Turno #id». Sigue pendiente:
  1. Clips de teléfono real (8, emulador AVD `terreno`); `montar-curso.mjs` aún no tiene capítulos `fuente:'video'`.
  2. Motor: `<input type="date">` y el selector de archivos salen en inglés («dd/mm/yyyy», «Choose Files»). Resuelto en
     demo-engine rama `fix/idioma-campos-nativos` (88f377a, `channel: 'chromium'` + `locale`), sin publicar: falta
     etiquetar la 1.17.0, subir el pin y regrabar los capítulos con esos campos.
  3. ~~Re-grabar c16b dentro de los 25 min siguientes a otra corrida falla~~: `demo:preparar-contexto` ya limpia las
     constancias de aviso de la flota y los incidentes de demo (cec27b70).
  4. Datos sembrados relativos a «ahora»: grabado temprano, la ronda de c13 dice «En calle desde 07:23».
- **Capturas del patrullero** con horas de madrugada y `127.0.0.1:8074` visible: recapturar de día y con host coherente.
- **`patrullero/31` sin transcriptor:** la captura muestra el campo vacío; falta el servicio o el doble.
- **Riesgo 1020 en `CreateRecord` del panel** (folio): anotado por César; no lo verifiqué contra el código, revisarlo.
- **Ziggy publica en producción los nombres de las rutas de demo** (leve): no dan acceso, pero conviene dejarlos fuera
  de `config/ziggy.php` fuera del entorno de demo.
- **Rama `chore/httpx2-y-opencv-vision`:** falta un `docker build vision/` real; bug anotado en `docs/PENDIENTE.md`
  (`LectorReal.leer` pasa el recorte en gris y el OCR espera RGB).
- **CI de GitHub:** los jobs morían en ~3 s sin log (facturación de Actions); comprobar que ya corren antes del merge.
