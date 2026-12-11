# Versión unificada de las capturas de la app de terreno — 1.3.13

5-dic-2026. Cierra el manual con **una sola versión** en todas las capturas de la app de terreno: la del
release que se etiqueta en `main` hoy, **1.3.13** (`versionCode` 10313), y el **dominio real**
`https://seguridad.municipalidadgraneros.cl` (nada de `localhost`).

Se.retomaron las capturas que mostraban una versión o una URL local. Las que no muestran ninguna de las dos
quedaron como estaban. **No se modificó el repositorio ni `manual-seguridad-graneros.md`.**

| N.º | Versión que muestra ahora | Archivo | Qué se hizo |
|---|---|---|---|
| 6 | — (no muestra versión ni URL) | `img/captura-6.webp` | sin cambios |
| 7 | — (no muestra versión ni URL) | `img/captura-7.webp` | sin cambios |
| 8 | — (no muestra versión ni URL) | `img/captura-8.webp` | sin cambios |
| 9 | — (no muestra versión ni URL) | `img/captura-9.webp` | sin cambios |
| 10 | — (no muestra versión ni URL) | `img/captura-10.webp` | sin cambios |
| 11 | — (cabecera «En línea» / «GPS ok») | `img/captura-11.webp` | sin cambios (ver aviso al final) |
| 13 | **1.3.13** — «Actualización disponible: 1.3.13» + «Actualizar ahora»; abajo «Servidor: https://seguridad.municipalidadgraneros.cl» | `img/captura-13.webp` | **retomada** |
| 14 | **1.3.13** — «Hay una versión nueva de la app (1.3.13). Se instala al terminar el turno.» | `img/captura-14.webp` | **retomada** |
| 15 | **1.3.13** — «La app se actualizó a la versión 1.3.13.»; «Servidor: https://seguridad.municipalidadgraneros.cl» | `img/captura-15.webp` | **retomada** |
| 16 | — (no muestra versión); «Servidor: https://seguridad.municipalidadgraneros.cl» + aviso de sesión revocada | `img/captura-16.webp` | **retomada** |
| 76 | — (no muestra versión); «Servidor: https://seguridad.municipalidadgraneros.cl» | `img/captura-76.webp` | **retomada** |
| 77 | — (no muestra versión ni URL) | `img/captura-77.webp` | sin cambios |
| 78 | **v1.3.13 · seguridad.municipalidadgraneros.cl** | `img/captura-78.webp` | **retomada** (antes «v1.3.2») |
| 79 | — (no muestra versión ni URL) | `img/captura-79.webp` | sin cambios |
| 80 | — (no muestra versión ni URL) | `img/captura-80.webp` | sin cambios |
| 81 | — (no muestra versión ni URL) | `img/captura-81.webp` | sin cambios |
| 82 | — (no muestra versión ni URL) | `img/captura-82.webp` | sin cambios |
| 83 | — (no muestra versión ni URL) | `img/captura-83.webp` | sin cambios |
| 84 | — (no muestra versión ni URL) | `img/captura-84.webp` | sin cambios |
| 85 | — (no muestra versión ni URL) | `img/captura-85.webp` | sin cambios |
| 86 | — (no muestra versión ni URL) | `img/captura-86.webp` | sin cambios |
| 87 | — (no muestra versión ni URL) | `img/captura-87.webp` | sin cambios |
| 88 | — (no muestra versión ni URL) | `img/captura-88.webp` | sin cambios |
| 89 | — (no muestra versión ni URL) | `img/captura-89.webp` | sin cambios |
| 90 | **v1.3.13 · seguridad.municipalidadgraneros.cl** | `img/captura-90.webp` | **retomada** (antes «v1.3.2») |

**7 capturas retomadas** (13, 14, 15, 16, 76, 78, 90). Las demás de la app de terreno quedaron como estaban:
revisadas una por una y **ninguna** muestra una versión ni una URL local.

## Cómo se hizo

1. **Bundle nuevo, con la versión del release y el servidor de producción horneado** (copia aparte; el
   `capacitor-www/` del repo y el bundle que ya servía otra sesión en `:8073`/`:8074` no se tocaron):

   ```bash
   node /tmp/build-1313.mjs        # vite build con VITE_VERSION_TERRENO=1.3.13 y VITE_VERSION_CODE_TERRENO=10313
   node tools/fijar-servidor-terreno.mjs \
       --servidor https://seguridad.municipalidadgraneros.cl --modo release --archivo /tmp/terreno-1313/index.html
   node /tmp/servir-1313.mjs        # sirve /tmp/terreno-1313 en http://127.0.0.1:8075
   ```

   El horneado es el del APK firmado: `window.__SERVIDOR_TERRENO__ = "https://seguridad.municipalidadgraneros.cl"`
   y `__MODO_TERRENO__ = "release"` (sin campo «Servidor» editable). Por eso la fila «Servidor: …» y el pie de
   versión salen con el dominio real.

2. **La central se falseó con `page.route`**, igual que en `e2e/tests/terreno-apk.ts`: todo lo que va al
   dominio de producción se responde con datos de demostración y **todo lo que no sea el bundle local se
   aborta** — en la corrida no salió ninguna petición a internet (el registro de la consola no tiene ninguna
   línea «abortada»).

3. **El teléfono se simuló con el doble nativo del repo** (`demo/guiones/_terreno.mjs` → `telefonoSimulado`),
   más el plugin `TokenSeguro` (el almacén cifrado del token, que ese doble no trae). Así la app se comporta
   como en el APK: «En línea» y «GPS ok».

4. **Los datos son los del material del repo** (P-01 «Móvil Centro», Pedro Morales y Tomás Riquelme, la ronda
   en curso, la última lectura del odómetro 124.380 km). No se tocó la base de datos.

5. Cada PNG se verificó con `Read` (pantalla correcta, sin URL local, sin RUT, sin cursor ni anillo de foco) y
   se pasó a WebP con la convención del repo: `cwebp -q 88 -m 6`.

## Detalles que hay que saber

- **El aviso de actualización y la versión conviven por construcción**: el bundle es la 1.3.13 y el aviso
  «Actualización disponible: 1.3.13» lo anuncia la central. La app sólo compara `versionCode`, así que la
  versión publicada en la central va un código por encima (10314) con el nombre 1.3.13. No se ve el código en
  pantalla.
- **La 90 cambió un poco el encuadre**: arriba del «CERRAR EL TURNO» sale «Registrar procedimiento» en vez de
  «Lo de hoy (0)», porque el resumen del día lo manda la central y aquí va falseado. El pie con la versión y el
  formulario del odómetro (última lectura 124.380 km, recorrido 72 km, foto del tablero, «Confirmar cierre»)
  están igual.
- **La 78 no dice «No tienes un turno abierto»** (que es lo que pide el texto del manual) sino «Esperando que la
  central abra tu turno»: la versión actual de la app ya no tiene esa frase. No se cambió para no meterse en el
  texto del manual sin aviso.
- **`img/captura-11.webp` y `img/captura-79.webp` son el mismo archivo** (mismo md5). El n.º 11 pide la
  cabecera «En línea» / «GPS ok» recortada y el 79 la pantalla del turno: con el mismo archivo el manual
  muestra dos veces la misma imagen. No es cosa de la versión, así que no lo toqué.
- **Ojo con la otra sesión**: a las 04:36 del mismo día alguien más reescribió 76, 78 y 90 (con «v1.3.2»).
  Estas 7 capturas son de las 04:55. Si esa sesión vuelve a escribirlas, hay que volver a poner estas.

## Archivos

- Imágenes: `/home/cesar/Dev/reports/muni/seguridad-manual/img/captura-{13,14,15,16,76,78,90}.webp`
- Este informe: `/home/cesar/Dev/reports/muni/seguridad-manual/capturas-version-unificada.md`
- Guiones (temporales, fuera del repo): `/tmp/build-1313.mjs`, `/tmp/servir-1313.mjs`, `/tmp/capturas-1313.mjs`
