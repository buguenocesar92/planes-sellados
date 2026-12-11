# Capturas 13-16 (app de terreno) y 37 (correo al vecino) — manual de Seguridad Graneros

> **Actualizado (5-dic-2026, más tarde):** las capturas 13, 14, 15 y 16 se volvieron a tomar con la app
> **1.3.13** y el dominio real (`https://seguridad.municipalidadgraneros.cl`). Las versiones que se mencionan
> más abajo (1.3.3 / 1.3.2) son las de la primera tanda. Ver `capturas-version-unificada.md`.

Ejecutado el 5-dic-2026 contra `origin/develop` del worktree `/home/cesar/ai-worktrees/seg-demo-capturas`.
No se tocó `manual-seguridad-graneros.md` ni ningún archivo del repositorio.

| N.º | Estado | Archivo | Cómo se tomó |
|---|---|---|---|
| 13 | **TOMADA** | `img/captura-13.webp` (824×1830) | App de terreno, pantalla «Ingresa a tu turno» (fuera de turno), tema claro. La central publica la versión 1.3.3 y el aviso dice «Actualización disponible: 1.3.3» con el botón «Actualizar ahora». |
| 14 | **TOMADA** | `img/captura-14.webp` (824×1830) | App de terreno, pantalla del turno (patrulla P-01 «Móvil Centro»), tema claro. Con turno abierto y versión 1.3.3 publicada: «Hay una versión nueva de la app (1.3.3). Se instala al terminar el turno.» |
| 15 | **TOMADA** | `img/captura-15.webp` (824×1830) | App de terreno, pantalla «Ingresa a tu turno», tema claro, con la instalación de la 1.3.2 recién terminada: «La app se actualizó a la versión 1.3.2.» |
| 16 | **TOMADA** | `img/captura-16.webp` (824×1830) | App de terreno, pantalla «Ingresa a tu turno», tema claro, después de que la central respondiera 401 al vaciar la cola: «Tu sesión se cerró: la central revocó el acceso de este teléfono. Quedó 1 acción sin enviar y se perdió: avisa a la central.» |
| 37 | **TOMADA** | `img/captura-37.webp` (1440×900) | Correo real que recibe el vecino: la plantilla `resources/views/emails/vecino/aviso.blade.php` renderizada por el propio sistema (`App\Mail\AvisoAlVecino`), con el logo institucional incrustado. Se ve el asunto «Tu aviso 2026-000125: Revisado. Esperando una patrulla disponible.» y el cuerpo del correo. Escritorio, tema claro. |

Las 5 quedaron tomadas. Ninguna quedó PENDIENTE.

## Cómo se tomaron (para repetir)

### 13-16 · app de terreno

La app de terreno no se sirve desde Laravel: es el bundle de `capacitor-www/`. Se compiló **una copia aparte**, sin
tocar el bundle del repo ni el servidor que ya estaba en `:8073`:

```bash
cd /home/cesar/ai-worktrees/seg-demo-capturas
VITE_VERSION_CODE_TERRENO=10302 npx vite build \
  --config vite.app-terreno.config.js --outDir /tmp/terreno-capturas-www --emptyOutDir
CAPACITOR_WWW=/tmp/terreno-capturas-www TERRENO_PUERTO=8074 \
  TERRENO_BACKEND=http://127.0.0.1:8099 node tools/demo/servir-terreno.mjs
```

- `VITE_VERSION_CODE_TERRENO=10302` deja el teléfono en la **1.3.2** (la versión que publica el sistema por
  defecto, `config/despacho.php`: `terreno_version_nombre = 1.3.2`). La central «publica» la **1.3.3** en las
  capturas 13 y 14; en la 15 la app se actualizó a la 1.3.2. Las tres versiones encajan entre sí.
- El bundle se sirvió con la herramienta del propio repo (`tools/demo/servir-terreno.mjs`), que además lo deja
  apuntando a la central local y en modo `release` (como el APK firmado: sin campo «Servidor» editable).
- La API se falseó con `page.route` de Playwright (mismo criterio que `e2e/tests/terreno-apk.ts`): la versión
  publicada, el turno de la patrulla y el 401 de la revocación. **No hizo falta base de datos ni turno sembrado.**
- El teléfono se simuló con el doble nativo del propio repo (`demo/guiones/_terreno.mjs` → `telefonoSimulado`),
  que es lo que usan las capturas del manifiesto: con eso la app se comporta como en el APK y la cabecera dice
  **«En línea»** y **«GPS ok»**. Hubo que añadirle el plugin `TokenSeguro` (el almacén cifrado del token, que el
  doble del repo no trae): sin él la app no encuentra la sesión y vuelve al ingreso.
- Salida: PNG en `/tmp/capturas-terreno/` y WebP con la convención del repo (`cwebp -q 88 -m 6`).

**Aviso sobre 13, 14 y 15**: esos tres archivos ya existían (los escribió otra sesión a las 03:50 de este mismo día;
el 13 era el recorte viejo `docs/manual/img/roles/patrullero/43-actualizacion-disponible.webp` re-etiquetado).
Quedaron **reemplazados** por estos, porque los anteriores se tomaron con el bundle corriendo en el navegador y
por eso mostraban «Sin GPS» y una franja roja «GPS sin reportar — Instala la app para reportar con la pantalla
apagada», que en el manual se leería como una falla. Las nuevas son del APK simulado y salen «En línea» /
«GPS ok». Si la otra sesión vuelve a escribirlas, hay que volver a poner estas.

### 37 · correo al vecino

No hay `mail:preview` en el sistema, ni Mailpit/Mailhog en el entorno (el `MAIL_MAILER` del demo es `log`), pero
sí se puede renderizar la plantilla de verdad:

1. Se mandó el `AvisoAlVecino` real por el transporte `array` (`Mail::mailer('array')`), que es el mismo mensaje
   que saldría por Graph o por el log: con el logo institucional incrustado (`cid:` → parte MIME, lo hace
   `IncrustarLogoInstitucional`).
2. Se sacó el HTML del cuerpo y las cabeceras (asunto, de, para) del mensaje capturado, y se puso el logo como
   `data:` URI para que se viera en la captura.
3. Se armó una página-visor mínima con esas cabeceras y el cuerpo del correo, y se capturó a 1440×900.

Datos usados: son los de la siembra de demo (folio **2026-000125**, `marta.soto@seguridad.test`, estado «pendiente»
→ «Revisado. Esperando una patrulla disponible.»). **No se modificó la base de datos** (no se transicionó el
incidente para que saliera otro estado, porque la otra sesión está capturando del mismo seeding).

**Lo que hay que saber de esta captura**: el marco de arriba (remitente, asunto, destinatario, fecha) es un **visor
de correo mínimo, no una pantalla del sistema**; lo que sí es del sistema es todo lo de abajo: el logo, la franja
de siete colores, el encabezado «Tu aviso 2026-000125 cambió de estado», el panel con folio y estado, el botón
«Consultar mi aviso», el texto de privacidad, el enlace de baja y el pie institucional. Si en el manual se quiere
sólo el cuerpo del correo, esta misma imagen sirve recortando la franja superior.

## Detalles que conviene revisar en el texto del manual

- La 16 muestra el aviso completo, con una segunda frase que el manual no transcribe: «Quedó 1 acción sin enviar
  y se perdió: avisa a la central.» (sale sola cuando había algo en la cola; con la cola vacía la frase sería
  «No quedaba nada pendiente de enviar.»). Si el manual quiere sólo la primera frase, hay que recortar o transcribir
  la cita como «…teléfono.» a secas.
- La 14 muestra de paso el chip «Sin tiempo real — actualizando cada 30 s»: es real (en el entorno de captura no hay
  Reverb al que conectarse), pero en el APK de verdad dice «En vivo».
- La 13 y la 15 muestran la línea «Servidor: http://localhost:8074» (el campo de servidor, visible en modo
  `release`). Las capturas viejas del repo (`patrullero/02-ingresa-a-tu-turno`) lo muestran igual, así que no es una
  rareza, pero si molesta en el PDF se puede recortar el pie.

## Archivos

- Imágenes: `/home/cesar/Dev/reports/muni/seguridad-manual/img/captura-{13,14,15,16,37}.webp`
- Este informe: `/home/cesar/Dev/reports/muni/seguridad-manual/capturas-terreno-correo.md`
- Guiones de captura (temporales, fuera del repo): `/tmp/capturas-terreno.mjs`, `/tmp/captura-correo.mjs`,
  `/tmp/prepara-correo.php`, `/tmp/make-viewer.py`
