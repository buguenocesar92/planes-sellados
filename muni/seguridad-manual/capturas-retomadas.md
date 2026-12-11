# Capturas retomadas (11, 16, 76, 78, 90 y 101) — Manual oficial Seguridad Graneros

Ejecutado el 5-dic-2026 contra `origin/develop` del worktree
`/home/cesar/ai-worktrees/seg-demo-capturas` (commit `b398cc00`).
No se editó `manual-seguridad-graneros.md` ni ningún archivo del repositorio: el
bundle se compiló a `/tmp` y los scripts quedaron en `/tmp/capturas-retomadas/`.
Las seis capturas se miraron una por una (`Read` sobre el WebP final) antes de
darlas por buenas.

## 1. Resumen

| N.º | Estado | Qué se cambió | Archivo | Método |
|---|---|---|---|---|
| 11 | **TOMADA** | Antes era **el mismo archivo que la 79** (md5 `a65c2e44…`): el manual mostraba dos veces la pantalla del turno. Ahora es un **recorte de la cabecera** de la app de terreno: la fila de marca («Seguridad Pública», «P-01») y las tres casillas de estado **«En línea»**, **«GPS ok»** y «0 · Al día». No hay datos reales ni URL local. md5 nuevo `a9d47b86…`, distinto del de la 79 (`a65c2e44…`). | `img/captura-11.webp` (824×196) | Bundle **1.3.13** con el servidor de producción horneado (`https://seguridad.municipalidadgraneros.cl`), servido en `http://127.0.0.1:8075`; central falseada con `page.route` (nada sale a internet); teléfono simulado del repo (`telefonoSimulado`) + plugin `TokenSeguro`. Recorte **medido** con `boundingBox()`: de la fila de marca al borde inferior de la primera fila de casillas. |
| 16 | **TOMADA** | La fila «Servidor: http://localhost:8074» ahora dice «Servidor: https://seguridad.municipalidadgraneros.cl». Se rehizo contra el bundle 1.3.2 (el de las capturas 13-15), así que la pantalla es la misma que antes, con la dirección real. | `img/captura-16.webp` (824×1830) | App de terreno servida en `http://localhost:8074`; parche en vuelo del HTML para cambiar el servidor horneado y de las peticiones al dominio de producción hacia la central local de demostración. Teléfono con una acción en la cola y la central revocando el acceso (401 real de la central). |
| 76 | **TOMADA** | «Servidor: http://127.0.0.1:8074» → «Servidor: https://seguridad.municipalidadgraneros.cl». | `img/captura-76.webp` (824×1830) | Igual que la 16, contra el bundle recompilado con la versión 1.3.2. Ingreso sin sesión. |
| 78 | **TOMADA** | El pie «v1.0.0 · 127.0.0.1:8074» → «v1.3.2 · seguridad.municipalidadgraneros.cl». | `img/captura-78.webp` (824×1830) | Sesión iniciada de verdad contra la central local; la respuesta de `GET /api/patrullero/turno` se parcheó para que figure «sin turno abierto» (así estaba en la captura original). |
| 90 | **TOMADA** | El pie «v1.0.0 · 127.0.0.1:8074» → «v1.3.2 · seguridad.municipalidadgraneros.cl». | `img/captura-90.webp` (824×1830) | Turno real de la patrulla P-01; la respuesta de `GET /api/patrullero/turno` se parcheó con `ronda: null` (la ronda ya estaba cerrada en la captura original); formulario de cierre con el odómetro 124452. |
| 101 | **TOMADA** | Ya no se ve ningún RUT: se recortó la columna «Titular» (que traía «Hugo Vidal Castro (44.567.342-0)»). Además se fue el aviso «Los avisos no están saliendo — Caído». | `img/captura-101.webp` (1655×1200) | Panel real (`/admin/solicitudes-arcop`, sesión de supervisor) a 1440×900 con escala 2 y **recorte a 1655 px**, justo antes de la columna «Titular» (posición medida en el navegador, no a ojo). |

Ninguna quedó PENDIENTE.

## 2. Cómo se hizo (para repetir)

### El servidor que se ve es el de producción

El bundle de la app de terreno trae el servidor **horneado** en el HTML
(`window.__SERVIDOR_TERRENO__`), y de ahí salen las dos cosas que aparecían
mal: la fila «Servidor: …» del ingreso y el pie «v1.0.0 · host». Se intercepta
el documento que sirve el bundle (`page.route` sobre `/`) y se cambia esa
dirección por `https://seguridad.municipalidadgraneros.cl`:

```js
const parcheado = html.replace(
    /window\.__SERVIDOR_TERRENO__ = "[^"]*"/,
    `window.__SERVIDOR_TERRENO__ = "${PRODUCCION}"`,
);
```

Las peticiones que la app hace a ese dominio **no salen a internet**: se
interceptan y las responde la central local de demostración
(`http://127.0.0.1:8099`), agregando las cabeceras de CORS que el navegador
exige (el dominio mostrado es https y la página local es http). Así la
pantalla es la de producción y los datos son los de la demo. El `reverb` que
devuelve la central apunta a `localhost:8080`, o sea que tampoco sale nada.

Se reaprovechó el doble nativo del propio repo
(`demo/guiones/_terreno.mjs` → `telefonoSimulado`), que es lo que hace que la
app se comporte como en el APK («GPS ok», permisos, cámara muda), y hubo que
añadirle el plugin `TokenSeguro` (el almacén cifrado del token, que el doble
del repo no trae): sin él la app no encuentra la sesión y vuelve al ingreso.
El guion anterior (`/tmp/capturas-terreno.mjs`) ya usaba las dos cosas.

El bundle se recompiló **fuera del repo**:

```bash
cd /home/cesar/ai-worktrees/seg-demo-capturas
VITE_VERSION_TERRENO=1.3.2 VITE_VERSION_CODE_TERRENO=10302 npx vite build \
  --config vite.app-terreno.config.js --outDir /tmp/terreno-capturas-www --emptyOutDir
CAPACITOR_WWW=/tmp/terreno-capturas-www TERRENO_PUERTO=8074 \
  TERRENO_BACKEND=http://127.0.0.1:8099 node tools/demo/servir-terreno.mjs
```

`VITE_VERSION_TERRENO` importa: sin esa variable el pie de la app dice
**«desarrollo»** (el bundle de `capacitor-www/` del repo está compilado sin
ella), y eso tampoco puede quedar en un manual oficial. Con 1.3.2 el pie queda
«v1.3.2 · seguridad.municipalidadgraneros.cl», que es la versión que publica
la central de demostración por defecto (`config/despacho.php`:
`terreno_version_nombre = 1.3.2`).

### La 11: la cabecera se recorta, no la pantalla

El manual pide la 11 como la **cabecera** con el estado de conexión (§2.5: «Comprueba que la
cabecera diga «En línea» y «GPS ok»»), pero el archivo era la pantalla completa del turno, la
misma que la 79. Se rehízo la toma con el bundle **1.3.13** que dejó la otra tanda (con
`https://seguridad.municipalidadgraneros.cl` horneado) y se recortó **sólo la franja superior**:

| | Antes | Ahora |
|---|---|---|
| Qué muestra | Pantalla completa del turno (idéntica a la 79) | Fila de marca + casillas «En línea», «GPS ok» y «0 · Al día» |
| Tamaño | 824×1830 | 824×196 (412×98 CSS, escala 2) |
| md5 | `a65c2e4468880fc4427f355a18842646` | `a9d47b862ac221f881c087a7cf033ad2` |

El recorte no se hizo a ojo: se midieron en el navegador las cajas de la fila de marca
(`.marca`) y de la casilla «GPS ok» (`.trio .chip`), y se cortó de la primera al borde
inferior de la fila de casillas.

**Quedan fuera del recorte** dos cosas que en la pantalla completa sí aparecen, a propósito:

- La franja ámbar **«Sin tiempo real — actualizando cada 30 s»**. Es un artefacto del entorno
  de captura (no hay Reverb al que conectarse); en el APK de producción dice «En vivo». En un
  manual oficial se leería como una falla.
- Los conmutadores de tema («Automático / Claro / Oscuro») y la franja de siete colores: no
  son parte del estado de conexión que pide el pie de foto.

**El texto real de la app es «En línea» y «GPS ok»** (con «E» y «l» mayúsculas, y «GPS» en
mayúsculas). El pie de foto del manual v3 escribe «EN LÍNEA» en mayúsculas; el recorte
muestra el texto como sale en pantalla, que es lo que manda.

### El RUT de la 101: no hay conmutador, se recorta

La tabla de ARCOP viene montada por el paquete compartido
(`muni-graneros/laravel-muni-ui`, `SolicitudResource`): ninguna de sus columnas
es «toggleable», así que Filament **no dibuja el gestor de columnas** y no hay
manera de esconder «Titular» desde la pantalla (se comprobó en el navegador:
en la cabecera de la tabla sólo está el botón «Filtrar»). El código lo
confirma: `Column::isToggledHidden()` devuelve `false` si la columna no es
toggleable, y `Table::hasColumnManager()` sólo se activa si hay columnas
toggleable o reordenables.

Por eso se recorta, que es lo que la tarea pedía como alternativa:

- La captura se tomó a 1440×900 con escala 2 (2880×1800 px).
- La columna «Titular» empieza en x = 838 px CSS (medido con `boundingBox()`).
- Se recorta a **1655×1200**, que es justo antes de esa columna y por debajo de
  la última fila.

Efectos del recorte, para que quede anotado:

- No se ve ningún RUT. **Tampoco los nombres** del elenco: el nombre y el RUT
  venían en la misma celda («Hugo Vidal Castro (44.567.342-0)»), así que al
  cortar la columna se van los dos. Sigue siendo válido según el encargo (los
  nombres podían verse, pero no el RUT; no había forma de dejar uno sin el
  otro).
- Se fue la fila de paginación («Se muestran de 1 a 5 de 5 resultados» y el
  selector «por página»): el selector «por página» cae justo debajo de la
  columna «Titular», así que cortar la columna cortaba ese control por la
  mitad. Se cortó la imagen por debajo de la última fila en vez de dejar un
  control partido.
- Se fue además el aviso del panel «Los avisos no están saliendo — Caído»: se
  marcó el latido del worker y del planificador
  (`App\Support\Salud\Latido::marcar`, lo que hacen esos procesos al pasar) y
  el aviso desaparece. Es una escritura en caché, no en la base.

## 3. Lo que NO se tocó (y conviene que César lo sepa)

1. **La base de demostración no se modificó.** No se cerró ninguna ronda ni
   ningún turno: la ronda cerrada de la 90 y el turno inexistente de la 78 se
   dejaron así con un parche a la respuesta de la API en vuelo. Lo único que
   escribió en la base fue la propia app reportando su posición (las peticiones
   `POST /api/patrullero/ubicacion` y `POST /api/patrullero/medicion`), que es
   lo que hace sola.
2. **La 90 sale con el aviso «Sin tiempo real — actualizando cada 30 s»** (la
   franja ámbar de arriba). Es real, pero es del entorno: en la demostración no
   hay Reverb, así que el canal en vivo no conecta y la app avisa que va
   consultando cada 30 s. En el APK de producción esa franja dice «En vivo».
   **La 14, que ya estaba entregada, sale con la misma franja.** Si hay que
   sacarla, hay que levantar un Reverb (o un doble que hable el protocolo de
   Pusher) en el entorno de captura; no se puede con la app sola.
3. **La 90 muestra «Lo de hoy (0)»** (la captura anterior mostraba «Lo de hoy
   (2)»): el resumen «Lo de hoy» sale del turno real y hoy no hay nada cerrado
   en ese turno. También salen dos líneas que la captura anterior no tenía, y
   que son correctas: «Última lectura: 124.380 km» y «Recorrido en este turno:
   72 km».
4. **Versiones de la app mezcladas en el manual.** Estas cuatro capturas salen
   con «v1.3.2». Las 13-15 también (1.3.2/1.3.3 en sus textos). Pero las del
   material del repo (77, 79-89) salen con «v1.0.0» en el pie. Y el texto del
   manual habla de «app 1.3.11» (release 2) en §2.2, §2.4 y §5. Conviene
   decidir una sola versión y rehacer el resto de las capturas de terreno con
   ella; no es un problema de estas cuatro.
5. **La 101 quedó más angosta que las demás del panel** (1655×1200 en vez de
   1440×900) y a distinta proporción. Al maquetar el PDF conviene revisarla: si
   molesta, se puede reducir a 1440 de ancho (1044 de alto, misma proporción) y
   queda al tamaño del resto.
6. El texto del manual para la 78 dice «No tienes un turno abierto», pero la
   pantalla dice «Esperando que la central abra tu turno» (ya lo había anotado
   el informe anterior de este rango).
7. **La 11 no se editó el texto del manual**, sólo la imagen. El pie de foto de
   `manual-v3-texto.md` (línea 211) dice «EN LÍNEA» en mayúsculas, pero la app
   escribe **«En línea»** (y «GPS ok»). Como la captura muestra el texto real,
   convendría que el pie de foto diga «En línea» —lo mismo que el cuerpo de §2.5,
   que ya escribe «En línea»— para que la imagen y el texto no se contradigan.
   Mismo criterio para el título de la sección, si lo hubiera.
8. **La 11 no muestra la versión de la app ni la URL**, porque la cabecera no
   las tiene: salen al pie de otras pantallas (13-16, 76, 78, 90). El bundle
   usado es el 1.3.13 igual que en esas, así que todo el manual muestra la
   misma versión.

## 4. Archivos

- Imágenes entregadas:
  `/home/cesar/Dev/reports/muni/seguridad-manual/img/captura-{11,16,76,78,90,101}.webp`
- Este informe:
  `/home/cesar/Dev/reports/muni/seguridad-manual/capturas-retomadas.md`
- Guiones y PNG intermedios (fuera del repo): `/tmp/capturas-retomadas/`
  (`terreno.mjs` para las cuatro de la app de terreno, `arcop.mjs` para la 101,
  `salida/` con los PNG, `anteriores/` con las versiones viejas de los WebP).
- Para la 11: guion `/tmp/captura-11.mjs`, PNG en `/tmp/captura-11/`
  (`completa.png` = pantalla completa, `cabecera.png` = el recorte) y el bundle 1.3.13
  servido por `/tmp/servir-1313.mjs` en `http://127.0.0.1:8075`. La versión anterior de la
  11 (la duplicada de la 79) quedó de respaldo en `/tmp/captura-11-respaldo.webp`.
- Los servidores usados: la app de terreno en `http://localhost:8074` (bundle
  recompilado, API → 8099) y el panel de demostración en `http://127.0.0.1:8099`.

---

# Capturas retomadas (119 y 25) — texto legal nuevo — 5-dic-2026

Ejecutado el 5-dic-2026 contra el commit `1bc78a20` (rama `feature/release-5dic-integracion`
del remoto), que es el código nuevo: en `b398cc00` el pie del sitio decía «se tratan según la
Ley 21.719» y el marco de la denuncia «de acuerdo con la Ley 21.719 sobre protección de datos
personales». El worktree de demo `/home/cesar/ai-worktrees/seg-demo-capturas` estaba en
`b398cc00` y quedó en `1bc78a20` (HEAD suelto).

El commit cambia `resources/views/components/sitio/pie.blade.php`,
`resources/views/components/denuncia/marco.blade.php` y
`resources/js/publico/components/denuncia/Marco.tsx`, así que **el bundle público se recompiló**
(`npm run build`, 11,7 s; `public/build` está en `.gitignore`, el worktree no quedó sucio por eso).
El servidor `php artisan serve` de `http://127.0.0.1:8099` siguió corriendo y lee los archivos en
cada pedido: no hubo que reiniciarlo.

No se editó `manual-seguridad-graneros.md` ni ningún archivo del repositorio de la app, y **no se
tocó la base de demostración** (`seg-demo-db`): el formulario se llenó en el navegador y no se
envió. Las imágenes se miraron una por una (`Read` sobre el WebP final) antes de darlas por buenas.

## 1. Resumen

| N.º | Estado | Qué se ve ahora | Archivo | Método |
|---|---|---|---|---|
| 119 | **TOMADA** | El pie del sitio público completo, con el texto legal **nuevo** (4 líneas, entero): «Los datos personales que se entregan en este sistema se tratan conforme a la Ley 19.628, solo para el aviso que los pide. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.» Encima, «Dirección de Seguridad Pública · Ilustre Municipalidad de Graneros»; abajo, «Preguntas frecuentes» y «Acceso funcionarios». Sin URL local, sin cursor, sin datos reales. | `img/captura-119.webp` (824×570) | Portada `/` (Blade) en móvil 412×915 a 2×. **Recorte del elemento `footer.pie`** (la pantalla completa está en `img/variantes/captura-119-pie-contexto.webp`). |
| 25 | **TOMADA** | El final de la página de denuncia con el **marco institucional nuevo**: el aviso de privacidad (plazo de 180 días y `privacidad@municipalidadgraneros.cl`), el lateral «Cómo funciona» y «¿Ya tienes un folio?», y el pie institucional con el texto legal **nuevo** entero: «Tus datos se tratan solo para gestionar esta denuncia y de acuerdo con la Ley 19.628 sobre protección de datos personales. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Puedes pedir acceder a ellos o rectificarlos ante la Municipalidad de Graneros.» Sin URL local, sin cursor, sin datos reales. | `img/captura-25.webp` (824×1830) | `/denuncia` (**React**, interruptor `denuncia-en-react` encendido) en móvil 412×915 a 2×, con el formulario lleno de datos ficticios y la página al final. |

Ninguna quedó PENDIENTE.

## 2. Variantes entregadas

| Archivo | Qué es |
|---|---|
| `img/variantes/captura-119-pie-contexto.webp` (824×1830) | La **pantalla completa** del final de la portada, con el pie en su contexto (cabecera fija + pasos «2. La central lo recibe» / «3. Se despacha la patrulla más cercana» / «4. Queda registrado»). El pie con el texto nuevo se ve entero, pero más pequeño. |
| `img/variantes/captura-25-oscuro.webp` (824×1830) | La misma toma de la 25 en **tema oscuro** (la fila 25 pide tema «A»: ambos). |
| `img/variantes/captura-25-pie-institucional.webp` (824×390) y `-oscuro.webp` | **Recorte** del pie institucional de la denuncia: sólo el texto legal, listo para imprimir grande. |
| `img/variantes/captura-25-formulario.webp` (824×1830) y `-oscuro.webp` | El **formulario con los datos ficticios**, con el encuadre de la toma anterior (sección «¿Qué está pasando?» → «Robo» marcado → «Cuéntanos qué viste» → «¿Cuándo ocurrió?»). No se ve el texto legal (está más abajo en la página). |

## 3. Decisiones que conviene que César sepa

1. **La 25 se toma al final de la página, no en el formulario.** Medido en el navegador con el
   formulario lleno: la página de la denuncia en React mide **4746 px CSS** de alto; el campo «Tu
   correo» termina en y = 3621 y el pie institucional empieza en y = 4551. Entre el último dato
   y el texto legal hay **930 px**, y la pantalla del teléfono es de **915 px**: en una sola toma
   de móvil **no caben** los datos ficticios y el texto legal. Como el encargo es que el texto
   nuevo se vea completo, la imagen principal va al final de la página y el encuadre del
   formulario con datos ficticios quedó como variante.
   **El marcador del manual dice «[CAPTURA: captura-25.webp — formulario de denuncia con datos
   ficticios]»**: quien fusione tiene que cambiar ese pie de foto o usar
   `img/variantes/captura-25-formulario.webp` en ese marcador y dejar la imagen principal para
   §13.3.
2. **La 119 es un recorte del pie, no una pantalla completa.** El texto del pie mide 13,5 px: en
   una captura de móvil completa, al maquetarla en el PDF quedaría a tamaño de letra ilegible, y
   esta captura existe justamente para documentar ese texto (§13.3 «Marco legal»). Recortando el
   elemento `footer.pie` completo (824×570) el texto se lee de sobra; la pantalla completa quedó
   en `img/variantes/captura-119-pie-contexto.webp`.
3. **Las 25 nuevas son a 2× (824×1830); la anterior era a 1× (412×915).** El resto de las
   capturas de móvil del manual (`captura-23`, `captura-24`, …) están a 2×, así que esto las
   iguala. Los archivos anteriores quedaron de respaldo en
   `/tmp/capturas-texto-legal/anteriores/`.
4. **La 25 usa el build de React, no el de Blade.** El interruptor `denuncia-en-react` ya estaba
   encendido en la base de demostración, así que `/denuncia` sirve React. El Blade
   (`/denuncia/sin-javascript`) tiene **el mismo texto legal** (es el espejo del `Marco.tsx`, y hay
   un test de paridad que lo cobra), así que el marco institucional nuevo se ve igual por los dos
   caminos.
5. **La toma anterior de la 25 no mostraba ningún texto legal**: encuadraba la parte de arriba del
   formulario (los tipos de hecho) y el pie institucional quedaba fuera de la pantalla. Por eso
   «la toma anterior era de la versión vieja del texto» no se veía en la imagen: la foto nueva
   se tomó en otro punto de la página justamente para que el texto nuevo se lea.
6. **El mapa no sale en ninguna de las dos tomas.** El servidor de teselas no está en pie en el
   entorno de demo (`/teselas/estilo.json` responde 404), pero el mapa queda por encima de la
   parte capturada y no aparece en ninguna imagen.
7. **Los datos del formulario son ficticios** y no se enviaron: tipo «Robo», relato «Veo a dos
   personas forzando la reja de la casa del lado. Uno lleva polerón oscuro con capucha.», RUT de
   ejemplo «12.345.678-5», teléfono «+56 9 9123 4567» y correo `marta.soto@seguridad.test` (el
   mismo del resto de las tomas del manual). Lo único que se ve y es real es el correo
   institucional `privacidad@municipalidadgraneros.cl`, que es correcto en un manual oficial.

## 4. Archivos

- Imágenes entregadas:
  `/home/cesar/Dev/reports/muni/seguridad-manual/img/captura-119.webp`,
  `/home/cesar/Dev/reports/muni/seguridad-manual/img/captura-25.webp` y las seis de
  `img/variantes/`.
- Este informe:
  `/home/cesar/Dev/reports/muni/seguridad-manual/capturas-retomadas.md`
- Guion y salidas intermedias (fuera del repo): `/tmp/capturas-texto-legal/`
  (`tomar.mjs`, `salida/` con los PNG y WebP, `anteriores/` con las dos 25 viejas).
- El worktree de demo quedó en `1bc78a20` con el bundle público recompilado. Las dos
  modificaciones locales que ya traía (`package-lock.json` y
  `tools/demo/capturas-del-manual.mjs`) no se tocaron.
