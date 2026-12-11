# Capturas del manual de Seguridad Graneros — rango 1 a 75

> Ejecutado el 5-dic-2026 contra el código de `origin/develop` (**b398cc00**) servido por el demo local
> `http://127.0.0.1:8099` y el bundle de la app de terreno en `http://localhost:8073`
> (worktree `/home/cesar/ai-worktrees/seg-demo-capturas`).
> Destino: `/home/cesar/Dev/reports/muni/seguridad-manual/img/captura-N.webp` (WebP, calidad 88, sin cursor).
> No se editó `manual-seguridad-graneros.md` ni se tocó el repositorio.

## 1. Recuento

| | N.º | Detalle |
|---|---|---|
| Faltaban en el rango 1–75 | **37** | al arrancar el trabajo |
| **TOMADAS** por este agente | **21** | 7, 8, 9, 10, 12, 14, 15, 20, 22, 25, 27, 28, 29, 30, 31, 32, 33, 35, 37, 41, 43 |
| **REUTILIZADA / re-tomada** | (incluida en las 21) | la 32 se volvió a tomar: la que había mostraba una pantalla que ya no existe |
| Ya existía (tomada por otro agente en paralelo) | **1** | la 16 (no se repitió) |
| **PENDIENTES** | **15** | 1, 2, 3, 4, 5, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75 |

21 + 1 + 15 = 37. ✔

## 2. Tabla de las 37 filas que faltaban

| N.º | Estado | Archivo | Ruta / cómo se tomó | Nota |
|---|---|---|---|---|
| 1 | PENDIENTE | — | `/instalar` del servicio `muni/dispositivos-graneros` | Otro servicio, no existe en este repo. Además el código de inscripción es de un solo uso y vence a 24 h: hay que emitirlo en el panel del catálogo en el momento de la foto. |
| 2 | PENDIENTE | — | `/instalar` (POST `instalar.verificar`) | Es la respuesta del POST del mismo servicio ausente. |
| 3 | PENDIENTE | — | `/instalar` (código agotado o inválido) | Igual que 1: requiere el catálogo con un código real. |
| 4 | PENDIENTE | — | Instalador de Android | Pantalla del sistema operativo Android; requiere el emulador del repo (`e2e/playwright.android.config.ts`). No hay emulador en este entorno. |
| 5 | PENDIENTE | — | «Permitir desde esta fuente» | Diálogo de Android; mismo emulador. |
| 6 | *(ya existía)* | `img/captura-6.webp` | — | Fuera de lo que me tocaba. |
| 7 | **TOMADA** | `img/captura-7.webp` | APK, `/` → «Inscribir este teléfono en el catálogo de actualizaciones» → código → **«Antes de inscribir tu teléfono»** | Bundle parcheado **en el vuelo** (no se recompiló): se sustituyó el host del catálogo horneado (`""` → `http://localhost:18090`) y el modo `release` → `prueba` en el HTML servido, con el catálogo falso respondiendo 409 `requiere_consentimiento` (texto del propio `capturas-del-manual.mjs`). |
| 8 | **TOMADA** | `img/captura-8.webp` | APK, tarjeta «Preparar este teléfono» con 6 de 7 ítems en «Falta» | Se forzó el puente nativo `Preparacion.revisar()` por `addInitScript` (sin tocar el bundle). |
| 9 | **TOMADA** | `img/captura-9.webp` | APK, «Todo listo: este teléfono está preparado para el turno.» (7 ítems «Listo») | Mismo puente, con la revisión en verde y el inicio automático confirmado. |
| 10 | **TOMADA** | `img/captura-10.webp` | APK, paso «Inicio automático» de Xiaomi | Texto literal del código: «En Xiaomi, Redmi y POCO: activa «Inicio automático»…», con «Abrir el ajuste de la marca» y «Ya lo activé». |
| 11 | *(ya existía)* | `img/captura-11.webp` | — | — |
| 12 | **TOMADA** | `img/captura-12.webp` (+ `img/variantes/captura-12-iphone.webp`) | PWA del vecino `/vecino/` | Versión Android (con «Instalar la app») en `img/`; la guía de iPhone («Instala la app en tu iPhone») queda como variante. |
| 13 | *(ya existía)* | `img/captura-13.webp` | — | — |
| 14 | **TOMADA** | `img/captura-14.webp` | APK, turno abierto + `GET /api/terreno/version` interceptado | Texto exacto: «Hay una versión nueva de la app (1.4.0). Se instala al terminar el turno.» |
| 15 | **TOMADA** | `img/captura-15.webp` | APK, `CapacitorStorage.terreno.catalogo.instalando` + versión no disponible | Texto exacto: «La app se actualizó a la versión 1.3.9.» |
| 16 | *(ya existía; tomada por otro agente en paralelo)* | `img/captura-16.webp` | APK, 401 en la cola → aviso de revocación | Ya mostraba el texto exacto «Tu sesión se cerró: la central revocó el acceso de este teléfono. Quedó 1 acción sin enviar y se perdió: avisa a la central.»; no se repitió. **Verificar**: se ve la fila «Servidor: http://localhost:8074», una dirección local que no debería salir en el manual. |
| 17 | *(ya existía)* | `img/captura-17.webp` | — | — |
| 18 | *(ya existía)* | `img/captura-18.webp` | — | — |
| 19 | *(ya existía)* | `img/captura-19.webp` | — | — |
| 20 | **TOMADA** | `img/captura-20.webp` | `/olvide-contrasena`, escritorio 1440×900, tema claro | Texto exacto: «Si el correo está registrado, te enviamos un enlace para restablecer tu contraseña.» |
| 21 | *(ya existía)* | `img/captura-21.webp` | — | — |
| 22 | **TOMADA** | `img/captura-22.webp` | APK, pantalla de ingreso con huella | «Entrar con huella» + «También puedes entrar con tu correo y tu contraseña, más abajo.». Se recortó la fila «Servidor: http://localhost:8073» (dirección local). |
| 23 | *(ya existía)* | `img/captura-23.webp` | — | — |
| 24 | *(ya existía)* | `img/captura-24.webp` | — | — |
| 25 | **TOMADA** | `img/captura-25.webp` (+ `img/variantes/captura-25-oscuro.webp`) | `/denuncia` (React), móvil 412×915 | **No se reutilizó** `docs/manual/img/roles/vecino/05-denuncia-que-paso.webp`: esa foto muestra el `<select>` nativo anterior; el código vigente agrupa los tipos en `<details>` («CONTRA LA PROPIEDAD» → «Robo»). Se volvió a tomar con datos ficticios. |
| 26 | *(ya existía)* | `img/captura-26.webp` | — | — |
| 27 | **TOMADA** | `img/captura-27.webp` | `/denuncia` con RUT inválido | Texto exacto: «Revisa tu RUT, no parece válido. Ejemplo: 12.345.678-5.» |
| 28 | **TOMADA** | `img/captura-28.webp` | `/denuncia/sin-javascript` | Formulario sin JavaScript (selector nativo «Elige una opción»). |
| 29 | **TOMADA** | `img/captura-29.webp` | `/denuncia/emergencia` → botón «Emergencia» | Diálogo «Aviso de emergencia» con «Enviar aviso de emergencia», «Cancelar» y «Llamar al 1511». |
| 30 | **TOMADA** | `img/captura-30.webp` | `/denuncia` enviado | «Aviso recibido» con folio **código de seguimiento y QR** (release 2). |
| 31 | **TOMADA** | `img/captura-31.webp` | La misma pantalla de confirmación con `emulateMedia({media:'print'})`, escritorio 1440×900 | «Comprobante de aviso · Municipalidad de Graneros, Seguridad Pública» con folio, fecha, estado, código y QR. |
| 32 | **TOMADA (reemplazo)** | `img/captura-32.webp` | `/consultar`, móvil 412×915, tema claro | **La que había mostraba un formulario de folio + RUT que ya no existe en este código**: `/consultar` sólo pide «Código de seguimiento» (12 caracteres). Se reemplazó por el formulario vigente. **El agente que fusione debe corregir el pie del marcador de la 32**, que dice «consulta con folio y RUT». |
| 33 | **TOMADA** | `img/captura-33.webp` | `/consultar`, móvil 412×915, tema **oscuro** | Mismo formulario por código; con la ventana de canje abierta se ve «¿Tu denuncia es anterior y no tienes código? Recupéralo con tu RUT y el folio de tu aviso». |
| 34 | *(ya existía)* | `img/captura-34.webp` | — | — |
| 35 | **TOMADA** | `img/captura-35.webp` (+ `img/variantes/captura-35-resultado.webp`) | `/consultar/recuperar` | «Recupera tu código de seguimiento», folio y RUT escritos. La variante muestra el resultado («Tu código de seguimiento S8DF-ABEC-CJA4» + línea de tiempo). Requiere la ventana de canje abierta (ver §4). |
| 36 | *(ya existía)* | `img/captura-36.webp` | — | — |
| 37 | **TOMADA** | `img/captura-37.webp` | Correo real, escritorio 1440×900 | Aviso-citizen disparado de verdad (denuncia con «Avísame por correo» + confirmación por el operador) y renderizado desde el MIME que dejó `MAIL_MAILER=log` en `storage/logs/laravel.log`, con el escudo incrustado. Asunto: «Tu aviso 2026-000125: Revisado. Esperando una patrulla disponible.» |
| 38 | *(ya existía)* | `img/captura-38.webp` | — | — |
| 39 | *(ya existía)* | `img/captura-39.webp` | — | — |
| 40 | *(ya existía)* | `img/captura-40.webp` | — | — |
| 41 | **TOMADA** | `img/captura-41.webp` | PWA `/vecino/ajustes` | «Ajustes» con la sección «Avisos» y «Sonido · activado». |
| 42 | *(ya existía)* | `img/captura-42.webp` | — | — |
| 43 | **TOMADA** | `img/captura-43.webp` | PWA `/vecino/ajustes` → «Olvidar este teléfono» | Diálogo de confirmación (sin ejecutar la baja). |
| 44 | *(ya existía)* | `img/captura-44.webp` | — | — |
| 45 | *(ya existía)* | `img/captura-45.webp` | — | — |
| 46 | *(ya existía)* | `img/captura-46.webp` | — | — |
| 47 | *(ya existía)* | `img/captura-47.webp` | — | — |
| 48 | *(ya existía)* | `img/captura-48.webp` | — | — |
| 49 | *(ya existía)* | `img/captura-49.webp` | — | — |
| 50 | *(ya existía)* | `img/captura-50.webp` | — | — |
| 51 | *(ya existía)* | `img/captura-51.webp` | — | — |
| 52 | *(ya existía)* | `img/captura-52.webp` | — | — |
| 53 | *(ya existía)* | `img/captura-53.webp` | — | — |
| 54 | *(ya existía)* | `img/captura-54.webp` | — | — |
| 55 | *(ya existía)* | `img/captura-55.webp` | — | — |
| 56 | *(ya existía)* | `img/captura-56.webp` | — | — |
| 57 | *(ya existía)* | `img/captura-57.webp` | — | — |
| 58 | *(ya existía)* | `img/captura-58.webp` | — | — |
| 59 | *(ya existía)* | `img/captura-59.webp` | — | — |
| 60 | *(ya existía)* | `img/captura-60.webp` | — | — |
| 61 | *(ya existía)* | `img/captura-61.webp` | — | — |
| 62 | *(ya existía)* | `img/captura-62.webp` | — | — |
| 63 | *(ya existía)* | `img/captura-63.webp` | — | — |
| 64 | *(ya existía)* | `img/captura-64.webp` | — | — |
| 65 | *(ya existía)* | `img/captura-65.webp` | — | — |
| 66 | PENDIENTE | — | `BarraLlamadaEntrante.tsx` (sólo en `~/ai-worktrees/seg-telefonia`) | Release 3 de telefonía 1511: **no existe en `origin/develop` (b398cc00)**. |
| 67 | PENDIENTE | — | ídem | El botón «Registrar desde esta llamada» tampoco existe en este código. |
| 68 | PENDIENTE | — | ídem, en móvil | — |
| 69 | PENDIENTE | — | `TarjetaLlamada1511.tsx` | Columna «Llamadas del 1511»: release 3, fuera de `develop`. |
| 70 | PENDIENTE | — | ídem | — |
| 71 | PENDIENTE | — | `ModalDeRegistro` con canal «Llamada» precargado | Release 3, fuera de `develop`. |
| 72 | PENDIENTE | — | Transcripción en vivo (F5b) | El **manual las omite a propósito** (`PENDIENTES.md` §1: función no habilitada en producción) y no hay marcadores para ellas en `manual-seguridad-graneros.md`. La función tampoco está en `develop`. |
| 73 | PENDIENTE | — | Botón «Ir a lo último» | Ídem 72. |
| 74 | PENDIENTE | — | Columna del 1511 ensanchada | Ídem 72. |
| 75 | PENDIENTE | — | `SimularLlamadaTelefonica.php` (sólo en `seg-telefonia`) | Modo laboratorio de telefonía: release 3, fuera de `develop`. |

## 3. Variantes adicionales (no son marcadores del manual)

En `img/variantes/` (carpeta que ya usaba el agente del rango 76-120):

| Archivo | Qué es |
|---|---|
| `captura-12-iphone.webp` | La misma sección de instalación en iPhone («Instala la app en tu iPhone» / «Cómo instalar en iPhone»). |
| `captura-25-oscuro.webp` | El formulario de denuncia en tema oscuro (la fila 25 pide tema «A»: ambos). |
| `captura-35-resultado.webp` | El resultado del canje de código («Tu código de seguimiento S8DF-ABEC-CJA4» + línea de tiempo del aviso 2026-000030). |

## 4. Cambios que se hicieron en la base de demostración (y cómo se restituyeron)

Todos sobre la base `seguridad_demo` del contenedor `seg-demo-db`; **no se tocó el repositorio**.

| Cambio | Para qué | Estado final |
|---|---|---|
| `ajustes.consulta.canje.corte`: `2026-12-06` → `2026-12-01` | Abrir la ventana de canje para poder tomar la 35 (`/consultar/recuperar` responde 404 fuera de la ventana) | **Restituido** a `2026-12-06` y caché limpiada |
| `turnos.checklist_salida` del turno P-01: a `null` | Forzar el formulario de checklist (necesario para intentar la 16) | **Restituido** al valor sembrado (`radio, chaleco, luces_sirena, combustible, botiquin, extintor, odometro`) |
| Dos avisos ciudadanos nuevos (2026-000125 y 2026-000126) con correo ficticio `marta.soto@seguridad.test` | Para las capturas 30, 31 y 37 (el 37 necesita un aviso con consentimiento de correo) | Quedan en la base como datos de demo; el 2026-000125 quedó «pendiente» tras la confirmación que disparó el correo |

## 5. Observaciones para quien fusione el manual

1. **La 32 cambió de pantalla.** `/consultar` ya no acepta folio + RUT: sólo el código de seguimiento de 12 caracteres. El pie del marcador de la 32 («consulta con folio y RUT») está desactualizado; la 33 («consulta con código de seguimiento») es la misma pantalla.
2. **La 16** se ve con la fila «Servidor: http://localhost:8074» (dirección local). Conviene recortarla o aceptar que difiera del APK real.
3. **Material del repo que ya no sirve tal cual**: `docs/manual/img/roles/vecino/05-denuncia-que-paso.webp` (y las demás capturas de denuncia) muestran la interfaz anterior (selector nativo de tipos). La 25 se volvió a tomar con el código vigente.
4. **Textos verificados tal cual** en las capturas tomadas: «Si el correo está registrado…», «Revisa tu RUT, no parece válido…», «Aviso recibido», «Todo listo: este teléfono está preparado para el turno.», «Hay una versión nueva de la app (1.4.0). Se instala al terminar el turno.», «La app se actualizó a la versión 1.3.9.», «Antes de inscribir tu teléfono», «Recupera tu código de seguimiento», «Tu aviso 2026-000125: Revisado. Esperando una patrulla disponible.», «Todo enviado», «En línea».
5. **La franja del 1511** (n.º 66-71 y 75) no existe en este código: el texto «Registrar desde esta llamada» que pide el catálogo sigue sin aparecer en `develop`.
