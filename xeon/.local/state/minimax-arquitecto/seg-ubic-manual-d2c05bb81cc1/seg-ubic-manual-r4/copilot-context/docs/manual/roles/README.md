# Manuales por rol — Seguridad Pública de Graneros

Un manual por persona que usa el sistema, ordenado como su día real, con capturas del sistema
funcionando. Todas las personas, RUT, correos, folios y patentes de las capturas son **ficticios**
(el elenco del video).

| Rol | Manual | Para quién | Superficie que usa | Curso en video |
|---|---|---|---|---|
| **Vecino** | [vecino.md](vecino.md) | Quien avisa un hecho y sigue su aviso, sin cuenta. | Sitio público (`/`, `/denuncia`, `/consultar`) y la app del vecino (`/vecino`, en el teléfono). | `curso-vecino.mp4` (5:34 · caps. 00, 04, 08, 15) |
| **Afectado** | [afectado.md](afectado.md) | Quien llamó a la central y recibe un enlace para compartir su ubicación. | Enlace de ubicación (`/ubicacion/…`), en el teléfono. | `curso-afectado.mp4` (2:37 · caps. 00, 11) |
| **Operador** | [operador.md](operador.md) | La central: confirma avisos, despacha patrullas y abre turnos. | Sala de operaciones (`/consola/sala`) y panel de gestión (`/admin`: turnos, incidentes por teléfono, mesón ARCOP, flota). | `curso-operador.mp4` (16:32 · caps. 02, 03, 05, 06, 07, 09, 09b, 10, 11, 12, 16b, 17b) |
| **Supervisor** | [supervisor.md](supervisor.md) | Supervisor de turno: lo del operador más cancelar, catálogo, audio, reproducción, ARCOP y revocar acceso de terreno. | Sala de operaciones y panel de gestión. | `curso-supervisor.mp4` (18:47 · caps. 01, 02, 05, 06, 09, 09b, 10, 14, 16, 16b, 17b, 20, 21) |
| **Patrullero** | [patrullero.md](patrullero.md) | Quien sale en el móvil: recibe, llega, resuelve y registra procedimientos. | App de terreno (APK Android) en el teléfono del móvil. | `curso-patrullero.mp4` (8:24 · caps. 03, 07, 10, 13, 14, 17a) |
| **Jefatura** | [jefatura.md](jefatura.md) | Jefa o jefe de Seguridad Pública: mide el servicio, modera respuestas, mantiene plantillas y flota, entrega audio y fotos por oficio. | Panel de gestión (`/admin`); la sala, solo lectura. | `curso-jefatura.mp4` (11:47 · caps. 01, 02, 12, 13, 14, 15, 18, 19, 20) |
| **Administrador** | [administrador.md](administrador.md) | Administración técnica: cuentas, roles, catálogo, flota, ARCOP, revocaciones, auditoría y salud. | Panel de gestión (`/admin`) y «Eventos» de la consola (`/consola/eventos`). | `curso-administrador.mp4` (7:23 · caps. 01, 02, 19, 20, 21) |

### Los teléfonos de patrulla (instalación y primeros pasos)

| Guía | Para quién es | Qué resuelve |
|---|---|---|
| [puesta-en-marcha-telefono.md](puesta-en-marcha-telefono.md) | **Quien instala**: encargado de informática o quien designe la jefatura. | Descargar el APK firmado, dar el permiso «instalar apps desconocidas», **inscribir el teléfono en el catálogo** con el código de un solo uso, permisos de ubicación («todo el tiempo» y precisa), batería «sin restricciones», actualizaciones y qué hacer si dice «Sin GPS» o «No hay conexión con el catálogo». |
| [telefono-del-patrullero.md](telefono-del-patrullero.md) | **El patrullero** que usa el teléfono. | La revisión de un minuto antes de salir, «Sin GPS», avisos del catálogo, actualizar la app y qué hacer si se pierde el teléfono. |

## Qué se actualizó en octubre de 2026

Los manuales se revisaron contra el sistema vigente (rama `develop` al 2026-10-02). Lo nuevo desde el 29 de
septiembre y dónde leerlo:

| Novedad | Dónde |
|---|---|
| Sala en tiempo real y en el teléfono (zonas Cola, Tablero y Mapa), selector de tema **Automático / Claro / Oscuro** | [operador.md](operador.md), 2.14 |
| **«Ver en el mapa»** desde la tarjeta y **mapa en una segunda pantalla** («Mapa en otra ventana») | [operador.md](operador.md), 2.15 |
| **Modo demostración** guiado (solo capacitación, nunca en el sistema real) | [operador.md](operador.md), 2.14; [supervisor.md](supervisor.md), 2.11 bis |
| **Fotos**: galería en la ficha, adjuntar desde el panel, denuncia con fotos y cadena de custodia | [vecino.md](vecino.md), 2.3; [operador.md](operador.md), 2.16; [administrador.md](administrador.md), 2.13; [jefatura.md](jefatura.md), 2.16 |
| **Papelera de incidentes** (solo administrador, con motivo y bitácora; el supervisor no borra) y **auditoría** visible para la jefatura | [administrador.md](administrador.md), 2.12; [jefatura.md](jefatura.md), 2.15; [supervisor.md](supervisor.md), 2.11 bis |
| **«Enterado»**: solo operador y supervisor | [operador.md](operador.md), 2.10; [supervisor.md](supervisor.md), 2.1 |
| **Derivaciones ligadas al incidente** («Derivado a») | [operador.md](operador.md), 2.13; [supervisor.md](supervisor.md), 2.11 bis |
| **App de terreno**: distancia en vivo, avisos de la central sin «Actualizar», pánico sin red (llamar o SMS) que no se duplica, detalle de la novedad y del pánico de apoyo, actualizaciones | [patrullero.md](patrullero.md), 1.1, 2.6 bis, 2.7, 2.10 y 3.2 |
| **Instalar la app en un teléfono e inscribirlo en el catálogo de apps** | [puesta-en-marcha-telefono.md](puesta-en-marcha-telefono.md) y [telefono-del-patrullero.md](telefono-del-patrullero.md) |

## Los PDF

Cada manual tiene su PDF al lado (`<manual>.pdf`), con las capturas incluidas. Se regeneran desde el Markdown con:

```
cd e2e && node build-manual.mjs              # todos los manuales de esta carpeta
cd e2e && node build-manual.mjs operador     # solo uno
```

(`npm run manual:build` hace lo primero.) Edita siempre el `.md` y vuelve a generar: el PDF no se edita a mano.

## Los videos

Los cursos por rol (`curso-<rol>.mp4`) y el tutorial completo (`tutorial-completo.mp4`, 33:53) se
generan **en local** en `demo/salida/final/` y **se distribuyen aparte**: no están en el
repositorio. Cada uno viene con sus subtítulos (`.vtt`) y su índice de capítulos (`.md`).

- **Guion completo del video**, capítulo por capítulo y con la voz en off exacta:
  [`../guion-tutorial.md`](../guion-tutorial.md).
- **Mapa funcional** (capas, recorrido del caso, estados, matriz de roles y hallazgos):
  [`../funcional/mapa-funcional.md`](../funcional/mapa-funcional.md).
- **Catálogo de tareas** (pasos, mensajes de éxito y de error, orden del día de cada rol):
  [`../funcional/catalogo-tareas.md`](../funcional/catalogo-tareas.md).

## Qué manual anterior queda reemplazado

| Manual anterior | Reemplazado por | Por qué |
|---|---|---|
| [`../guia-del-vecino-pwa.md`](../guia-del-vecino-pwa.md) | [vecino.md](vecino.md) | Solo cubría la app; decía que no se podía borrar la respuesta al cierre, y hoy sí se puede. |
| [`../operadores-cambios-fase4.md`](../operadores-cambios-fase4.md) | [operador.md](operador.md) y [supervisor.md](supervisor.md) | Era una guía de cambios, no un manual completo; decía que los avisos de territorio «llegan pronto» y ya están en la sala. |
| [`../patrulleros-app-terreno.md`](../patrulleros-app-terreno.md) | [patrullero.md](patrullero.md) | Guía corta de cambios de la app; no cubría el día completo. |
| [`../jefatura-y-supervision.md`](../jefatura-y-supervision.md) | [jefatura.md](jefatura.md) y [supervisor.md](supervisor.md) | Decía que jefatura configura el plazo y el protocolo de los tipos de incidente (lo hacen supervisor y administrador) y que las plantillas de cierre no estaban en la sala (ya están). |
| [`../MANUAL_USUARIO.md`](../MANUAL_USUARIO.md) (y su `.html`/`.pdf`) | [administrador.md](administrador.md) y el resto de este índice | Plantilla genérica heredada, con capturas que no son de este sistema. |

El afectado no tenía manual: [afectado.md](afectado.md) es nuevo.

## Capturas

Cada manual usa sus imágenes en `../img/roles/<rol>/` (WebP), tomadas desde cero —sin cursor, zoom
ni fichas del video— por `tools/demo/capturas-del-manual.mjs` según
`docs/manual/capturas.manifiesto.json`: después de un cambio de interfaz se rehacen con el mismo
comando (`--solo <rol>/<nn>` para una sola). Lo que el video no graba (por ejemplo, la bandeja
«Solicitudes ARCOP», que necesita `PRIVACIDAD_SISTEMA` y `PRIVACIDAD_DISCO_EVIDENCIA`
configuradas) se describe desde el catálogo y el manual lo dice.
