# Video final de funcionalidades (2026-11-08)

- Archivos: `funcionalidades.mp4`, `funcionalidades.vtt` (subtítulos también quemados y como pista mov_text), 38 fotogramas `fotograma-cXX-03.png` / `-07.png` (2 por capítulo, al 30 % y 70 % de cada capítulo).
- Código grabado: `origin/main` de venta-puestos @ `50211ba` (MFA TOTP, citas de pago, modal Editar Feria arreglado, matriz final). Scripts de grabación: rama `demo/claude-video-funcionalidades-20261106` @ `2945de7` (solo para grabar, no se publica).
- Modo: `regrabar.sh final` = emuladores Firestore + Auth + Cloud Functions (equivalente a `blaze`), build con MFA exigida aparte (puerto 8767), sin API Laravel. Un solo intento, sin reintentos, salida 0. El log no registró ninguna «lámina de respaldo» inesperada.
- Duración: **9:54 (594,3 s)**, 19 capítulos. Los silencios largos se recortan en el acabado.

## ffprobe
- Video: h264, 1920x1080, 30 fps, ~594,3 s.
- Audio: aac, 48 kHz, estéreo.
- Subtítulos: mov_text. Tamaño 24,3 MB (330 kb/s).
- volumedetect: mean -20,8 dB, max -2,2 dB (hay voz, sin recorte).

## Capítulos
Duraciones: c01 23 s · c02 22 · c03 27 · c04 35 · c05 37 · c06 22 · c07 30 · c08 22 · c09 32 · c10 41 · c11 24 · c11b 42 · c12 34 · c13 14 · c14 38 · c15 21 · c16 25 · c17 37 · c18 12.

**UI real (app compilada de origin/main contra emuladores, datos ficticios):** c02 sesiones (+ lámina de tiempos), c03 ferias activas/inactivas, c04 matriz, c05 matriz final de 3 columnas, c06 agenda, c07 equivalencias y sectores, c08 plantillas (con Functions emuladas: guardar y crear desde plantilla), c09 formulario público (Carlos y Rosa), c11 inscritos y asignación y c11b citas de pago (editor con generador de días hábiles, calendario, cupo, horario y lugar, «Guardar citas», panel «Asignar citas» → «Se asignaron 2 citas.»), c12 venta en terreno, c14 permisos granulares (ahora «nueve permisos», con «(requiere código)» y «Exportar contacto» visibles), c15 reportes, c16 bitácora (con búsqueda), c17 primer paso: pantalla real «Inscribe tu segundo factor» con las opciones App autenticadora / SMS.

**Lámina (explicativa, dicho en el pie de cada una):**
- c01 y c18 (bienvenida y cierre).
- c10 Formularios sin feria: la pantalla exige `PUBLIC_API_AUTH_MODO=sanctum` y la API; sin ellas el botón «Nuevo formulario» está deshabilitado.
- c11b: solo «reasignar una cita» y el correo con la cita (el seed no tiene ids de inscripción de 20 caracteres y los correos los envía la API).
- c13 venta validada en el servidor (explicación).
- c17: QR y código de 6 dígitos (el emulador de Auth no soporta TOTP: la generación de la clave devuelve 400), SMS y desafío al iniciar sesión.
- c09: el envío del formulario («Revisa tu correo») y el correo con voucher de c11 no se graban (API).

**API de ferias SIMULADA en c11 y c11b (nueva versión, 8-nov):** para que no salgan avisos rojos por falta de la API Laravel, los guiones interceptan con `page.context().route` las llamadas a `http://127.0.0.1:9` (contacto de la inscripción de Carlos, GET/POST de citas-pago con fechas de diciembre 2026, cupo 40, ocupación, «Se asignaron 2 citas.», intercambio de token) y fuerzan en memoria el modo `sanctum` del cliente de la API (se reescribe el chunk `useAuth` al servirlo; la build en disco no se toca). Las pantallas son las reales; los datos de la API son ficticios. El servidor de la demo suma `http://127.0.0.1:9` al `connect-src` (puerta muerta interceptada por el navegador). La columna «Cita de pago» de la tabla no cambia porque lo escribiría el servidor real.

**A tener en cuenta:**
- Se regrabó el curso completo (no solo c11/c11b) para conservar transiciones, capítulos y subtítulos coherentes; salió a la primera, sin láminas de respaldo inesperadas.
- Fotogramas nuevos de c11 y c11b revisados: sin avisos rojos.
- Corregidos antes del corte: paginación de c03, Paula reactivada al final de c02, selectores de c12 (`puesto 4 par`, `A-002`) y de c08, c10 directo a lámina sin esperas muertas.
- Ruido inofensivo en el log: MetadataLookupWarning.
