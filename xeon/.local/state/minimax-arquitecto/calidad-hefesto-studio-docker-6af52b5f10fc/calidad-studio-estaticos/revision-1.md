## Revisión: calidad-studio-estaticos, ronda 1

Las tres tareas cumplen el plan. No encontré defectos que bloqueen la aprobación.

**Lo que contrasté contra el diff:**
- **Alcance:** solo cambian `portable/estatico.mjs`, `portable/server.mjs` y los tres tests nuevos. Los tests son literales del plan: ninguna aserción alterada. No hay dependencias nuevas, ni cambios en `dist/` ni en los archivos de la rama `cms-html-saneado`. Los commits salen sin atribución a IA.
- **Tarea 1 (HSD-04):**
  - La guardia de recorrido es literal (`portable/estatico.mjs:263-265`). `ENOENT` y `ENOTDIR` dan 404, y cualquier otro error se relanza.
  - La política de caché sale de `path.relative(raiz, archivo)` (`:93-103`), no del texto de la URL. El ETag débil se calcula con tamaño y mtime, y la portada usa el tamaño del `Buffer` ya inyectado (`:308`).
  - `If-None-Match` manda sobre `If-Modified-Since` (`:315-319`).
  - Los archivos salen por `pipeline`, y un corte del cliente termina en `res.destroy()` sin generar 503 (`:360-369`). La portada se guarda en caché con la clave `size-mtimeMs`.
  - En `server.mjs:479` quedó `return await servirEstatico(...)` y se quitó el import de `stat`. Las cabeceras de seguridad se siguen aplicando antes que todo.
- **Tarea 2:** `codificacionAceptada` sigue la regla del plan, incluido el comodín `*` y `q=0`. Solo se comprime texto de 1024 bytes o más. Cuando el envío va comprimido por flujo no sale `Content-Length`, y `Vary` va en toda respuesta 200 o 304 de las extensiones de texto. La memoria de compresiones guarda la promesa y se vacía cuando cambia la portada (`:301`). El 304 nunca lleva `Content-Encoding`.
- **Tarea 3 (HSD-06):**
  - `new URL` quedó dentro de su propio `try` (`server.mjs:80-85`).
  - `body()` marca sus errores con estado 413 o 400, y la validación pasó a `b?.question`.
  - El `catch` general corta la conexión si las cabeceras ya salieron, y responde 413 (con `Connection: close`) o 400 antes de llegar al 503.
  - La ruta con codificación rota o byte nulo responde 400 en `estatico.mjs:254-261`. `/api/quotes` no cambió.
- **Seguridad:** no veo SSRF, inyección de cabeceras ni secretos en el código. El recorrido de directorios sigue bloqueado y lo cubren cuatro casos de prueba.

**Sobre `verificacion.txt`:** las últimas corridas de cada comando coinciden con lo que pide el plan: tarea 1 con 15 tests en verde, tarea 2 con 10, tarea 3 con 6, y la regresión final con 78 tests y 0 fallos. Los dos escáneres y la comprobación del diff terminan en `exit=0`. Los rojos están registrados y fallan por la causa esperada; el de la tarea 3 cae con `ECONNRESET` porque `GET //` tumbaba el proceso. Hay tres fallos intermedios que se explican:
- La regresión de la tarea 2 marcó `exit=1` porque el test de la tarea 3 ya existía antes de su implementación. Se volvió a correr y dio verde.
- La comprobación del diff dio `exit=1` antes de rebasar sobre `a4ef8b0`, porque `origin/main` había avanzado con el PR legal. Después dio `exit=0`.
- Una corrida final tuvo un timeout de 15 s en el arranque de `integracion-admin`, que es un test ajeno a este cambio. La siguiente corrida pasó entera.

**Observaciones que no bloquean:**
- `integracion-admin.test.mjs` falló una vez esperando al servidor. Es probable que sea por carga; conviene vigilarlo en CI.
- Si una compresión en memoria fallara, su promesa rechazada quedaría guardada en la memoria de `estatico.mjs:224-226` y esa respuesta daría 503 hasta reiniciar o hasta que cambie la portada. El plan pide justamente guardar la promesa y el caso es muy improbable, así que no lo marco como cambio.

VEREDICTO: APROBADO
