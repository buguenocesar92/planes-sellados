# Capturas 1, 2 y 3 (instalador de la app de terreno) — manual de Seguridad Graneros

Ejecutado el 5-dic-2026 contra el repo `/home/cesar/Dev/muni/dispositivos-graneros` (rama de trabajo local,
sin commits). Las tres capturas salen de la página pública **`/instalar`** de ese sistema, que es la que sirve
la app de terreno que instala el funcionario.

| N.º | Estado | Archivo | Qué muestra | Texto literal que se ve | Método |
|---|---|---|---|---|---|
| 1 | **TOMADA** | `img/captura-1.webp` (824×1830) | Página «Instalar la app de terreno» con el código de inscripción ya escrito en el campo. Tema claro. | «Instalar la app de terreno» / «Escribe el código de inscripción que te dio quien administra los teléfonos. Ábrelo desde el teléfono donde vas a instalar la app.» / «Código de inscripción» / «10 letras y números. Da igual si lo escribes con espacios, guiones o en minúsculas.» / campo: `RQW5DSRASW` / botón «Verificar código» / «Verificar el código no lo gasta: se usa recién cuando inscribes el teléfono desde la app.» | `GET /instalar?c=RQW5DSRASW` (es el enlace del QR del panel: prellena el campo, no lo valida). 412×915 CSS a 2×. |
| 2 | **TOMADA** | `img/captura-2.webp` (824×1830) | Página «Tu código sirve: descarga la app», con la ficha de la app, la versión y el tamaño. Tema claro. | «Tu código sirve: descarga la app» / «Terreno Graneros» / «La app de terreno de Seguridad Pública de la Municipalidad de Graneros.» / «Versión 1.3.13» / «Tamaño 38,5 MB» / botón «Descargar la app» / «El botón funciona durante 10 minutos. Si pasa ese tiempo, vuelve a escribir tu código en esta página.» / «Después de descargarla» con los pasos 1, 2 y 3 | `POST /instalar` con el código válido: se escribe en el campo y se toca «Verificar código». 412×915 CSS a 2×. |
| 3 | **TOMADA** | `img/captura-3.webp` (824×1830) | Error «No pudimos verificar el código.» con un código inválido. Tema claro. | «Instalar la app de terreno» / recuadro de aviso: «No pudimos verificar el código.» / «Ese código no sirve. Revisa que esté bien escrito. Si ya se usó o pasaron más de 24 horas desde que te lo dieron, pide uno nuevo a quien administra los teléfonos.» / «Código de inscripción» (campo vacío, con foco) / botón «Verificar código» | `POST /instalar` con `RQW5DSRASX` (el código de demo con una letra cambiada). La respuesta es 422 y el campo vuelve vacío. 412×915 CSS a 2×. |

Las tres quedaron tomadas. Ninguna quedó PENDIENTE.

## Cómo se tomaron (para repetir)

El repo no trae `demo:preparar-contexto`: el suyo es `demo/sembrar-catalogo.php`, que está pensado para el
contenedor Docker (`/app/vendor/autoload.php`). Para estas capturas se corrió **sin Docker**, con una base
SQLite aparte y el mismo script adaptado:

```bash
# 1) Base de demo (SQLite, en /tmp; el repo no se toca)
export APP_ENV=local APP_DEBUG=true APP_URL=http://127.0.0.1:8093
export DB_CONNECTION=sqlite DB_DATABASE=/tmp/instalador-demo-5dic/demo.sqlite
export CACHE_STORE=file SESSION_DRIVER=file QUEUE_CONNECTION=sync MAIL_MAILER=log MFA_ENABLED=false
php artisan migrate --force        # el repo sí usa MySQL/MariaDB

# 2) Roles del catálogo (administrador_de_dispositivos, publicador, promotor)
php artisan db:seed --class=CatalogoSeeder --force

# 3) Siembra: demo/sembrar-catalogo.php adaptado + app, versión y código
php /tmp/instalador-demo-5dic/sembrar-demo.php

# 4) Servidor
php artisan serve --host=127.0.0.1 --port=8093
```

- **Una migración no corre en SQLite:** `2026_08_18_120000_create_personas_table` usa columnas generadas con
  `REGEXP_REPLACE` (sólo MariaDB/MySQL). Se emuló la tabla `personas` en la base del demo (mismas columnas,
  sin las generadas) y se marcó esa migración como aplicada. No se tocó el archivo del repo. Ninguna otra
  migración depende de `personas`.
- **El código de inscripción** (`RQW5DSRASW`) se emitió con el servicio real
  `App\Services\Catalogo\Inscripciones::emitir()`, que es el mismo camino que la acción «Emitir código de
  inscripción» del panel (`app/Filament/Resources/DispositivoResource/Pages/ListDispositivos.php:31`).
  Es de demo: 10 caracteres del alfabeto `ABCDEFGHJKMNPQRSTUVWXYZ23456789`, vigencia 24 h, de un solo uso.
- **La app y la versión** (`cl.graneros.seguridad.terreno`, 1.3.13, 38,5 MB) se sembraron a mano en el catálogo
  del demo porque `demo/sembrar-catalogo.php` no las crea (dice que «la da de alta Andrés en el video»).
  La **1.3.13** es la versión que el propio manual declara vigente (5-dic-2026, §2.2); el **tamaño 38,5 MB**
  es de relleno.
- **El CSS compilado estaba viejo:** `public/build/assets/sitio-DfxGgNb6.css` no traía los tokens del sitio
  (`bg-gob-petroleo-oscuro`) ni las utilidades responsivas, y la barra institucional salía con texto claro
  sobre fondo crema. Se recompiló con `npm run build` (1,6 s). `public/build` está en `.gitignore`: el repo
  quedó limpio (`git status` sin cambios) y no se versionó nada.
- **Puerto:** el `8090` que usa `demo.config.mjs` está tomado en este host por un contenedor de otro proyecto
  (`docker-proxy` → `127.0.0.1:8090`), así que el demo se levantó en el **`8093`**.
- **Capturas:** Playwright por el MCP, viewport **412×915 CSS** con `deviceScaleFactor: 2` (824×1830 px),
  `colorScheme: 'light'`, `reducedMotion: 'no-preference'`, idioma `es-CL`. Sin cursor. WebP.

## Avisos para quien edite el manual

1. **El pie dice «Dispositivos Graneros».** Es el nombre del sistema del catálogo (así está en el `.env` de
   `dispositivos-graneros`) y aparece bajo «Municipalidad de Graneros». Si en el manual molesta que se vea el
   nombre de otro sistema, se puede sobreescribir `SITIO_ENTIDAD` en el demo y volver a tomar las tres.
   La cabecera y el título del navegador tampoco son problema: la barra sólo muestra «Municipalidad de
   Graneros» en 412 px (el «/ Instalar la app de terreno» y el enlace «Ir al sitio municipal» se ocultan bajo
   640 px y 480 px, como está diseñado).
2. **La 1 deja el copyright del pie a media línea.** La página mide 963 px de alto y el viewport es de 915: la
   línea «© 2026 Ilustre Municipalidad de Graneros · municipalidadgraneros.cl» queda cortada abajo. Es el
   comportamiento real de un teléfono; si molesta, la alternativa es tomar la página completa (824×1926).
3. **La 2 no muestra el pie** (la página de descarga mide 1.377 px): la figura corta en «Si el teléfono es tuyo,
   la app te explicará qué datos recibe la Municipalidad…». Es lo que importa de esa pantalla; el pie está en la 1.
4. **Los mensajes que cita el manual son los del código, pero resumidos.** Los títulos coinciden al pie de la
   letra («No pudimos verificar el código.», «Demasiados intentos.», «Todavía no se puede descargar»); lo que
   cambia es el segundo renglón, que el manual no reproduce: la vista dice «Ese código no sirve. Revisa que
   esté bien escrito. Si ya se usó o pasaron más de 24 horas desde que te lo dieron, pide uno nuevo a quien
   administra los teléfonos.» y el manual parafrasea «revisa que esté bien escrito y que no haya vencido».
   Si se va a transcribir el mensaje completo en el manual, conviene usar el texto de la tabla.
5. **Sin datos reales:** el código, la flota, el inventario y la huella del certificado son ficticios; en la
   página sólo se ve el código de demo.
