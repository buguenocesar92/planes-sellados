# Guía de captura — pantallas del catálogo de actualizaciones de teléfonos

**Para qué:** el manual oficial de Seguridad Pública (`seguridad-graneros/docs/manual/roles/puesta-en-marcha-telefono.md`,
secciones 2.0, 2.1, 2.2, 3.2 y 4) describe pantallas que nunca se capturaron. Esta guía dice **de qué repo sale cada
pantalla**, **qué texto literal tiene** y **cómo tomarla**.

Fecha: 2026-12-05 · Todo se leyió en modo lectura (`git show origin/develop:<ruta>` / `git archive` a `/tmp`).
**No se cambió nada en ningún repo ni en ningún servidor.**

---

## 0. Corrección de la premisa (importante)

El encargo daba por hecho que las nueve capturas salen de `dispositivos-graneros`. **No es así: solo tres.**

| Grupo | Capturas | Dónde vive de verdad |
|---|---|---|
| Página `/instalar` del catálogo | **1, 2, 3** | `dispositivos-graneros` (Blade, `resources/views/instalar/pagina.blade.php`) |
| Diálogos del sistema operativo Android | **4, 5** | **Ninguno**: son del SO (emulador o teléfono real) |
| App de terreno «Terreno Graneros» | **6, 7, 8, 9** | `seguridad-graneros` (React + Capacitor, `resources/app-terreno/ui/`) |

O sea: `dispositivos-graneros` es la parte de **servidor** (la página web y el panel que emite el código); la app que
el funcionario instala es de `seguridad-graneros`; y el instalador de Android y el aviso de «fuente» son de Android,
no de ningún sistema del ecosistema.

**Consecuencia práctica:** el flujo de capturas ya existe casi entero y está repartido en dos equipos. Las capturas 1-3
se toman en el navegador contra el catálogo; las 6-7 se toman en el navegador contra el bundle de la app de terreno
(hay un doble del catálogo ya escrito); las 4-5 y 8-9 exigen un emulador Android con el APK instalado.

---

## 1. Tabla por captura

Referencias de línea contra `origin/develop` de cada repo.

### Captura 1 — «Instalar la app de terreno» con el código ya escrito

| Campo | Contenido |
|---|---|
| **N.º** | 1 |
| **Pantalla** | Página de instalación del catálogo, con el código **precargado** en el campo |
| **Ruta** | `GET /instalar?c=<CÓDIGO>` → `routes/web.php:66-68` (nombre `instalar.formulario`) |
| **Componente** | Blade puro, sin JavaScript ni Livewire: `resources/views/instalar/pagina.blade.php` |
| **Texto literal** | Cinturón superior: `Instalar la app de terreno` (línea 46) · Título `<h1>`: `Instalar la app de terreno` (línea 104) · Campo: `Código de inscripción` (línea 118) · Ayuda: `10 letras y números. Da igual si lo escribes con espacios, guiones o en minúsculas.` (línea 119) · Botón: `Verificar código` (línea 136) · Pie: `Verificar el código no lo gasta: se usa recién cuando inscribes el teléfono desde la app.` (línea 141) |
| **Cómo tomarla** | 1) `browser_resize` 412×915. 2) `browser_navigate` a `http://127.0.0.1:8090/instalar?c=ABCDE%20FGHJK`. 3) `browser_take_screenshot` (`filename: capturas-dispositivos/01-instalar.png`, `fullPage: true`). El prellenado sale de `InstalarController::formulario` (`app/Http/Controllers/Catalogo/InstalarController.php:32-42`), que normaliza el `?c=` con `Inscripciones::normalizar` (línea 38) y lo escribe en el `value` del input (línea 124) |
| **Nota** | El código va en la URL y **no se guarda en ningún lado** (docblock del controller, líneas 20-26). El `?c=` es lo que codifica el QR del panel (`app/Support/Catalogo/EnlaceDeInstalacion.php`). El texto del input sale en mayúsculas y con espacios por CSS (`uppercase tracking-widest`) |

### Captura 2 — «Tu código sirve: descarga la app» con versión y tamaño

| Campo | Contenido |
|---|---|
| **N.º** | 2 |
| **Pantalla** | Resultado de verificar un código válido: ficha de la app, versión, tamaño y botón de descarga |
| **Ruta** | `POST /instalar` → `routes/web.php:69-71` (nombre `instalar.verificar`; `throttle:catalogo-instalar` + `sin-cache`) |
| **Componente** | Blade: misma vista `resources/views/instalar/pagina.blade.php`, rama `@if ($version !== null)` (líneas 50-97) |
| **Texto literal** | `Tu código sirve: descarga la app` (línea 51) · Nombre de la app: `Terreno Graneros` (línea 60; sale de `config/catalogo.php:42`, no del panel) · Descripción: `La app de terreno de Seguridad Pública de la Municipalidad de Graneros.` (línea 61; `config/catalogo.php:43`) · Etiquetas: `Versión` (línea 65) y `Tamaño` (línea 67) · Botón: `Descargar la app` (línea 71) · Nota: `El botón funciona durante 10 minutos. Si pasa ese tiempo, vuelve a escribir tu código en esta página.` (línea 74) · Paso 3: `Toca «Inscribir este teléfono en el catálogo de actualizaciones» y escribe el mismo código que usaste aquí…` (línea 91) |
| **Cómo tomarla** | 1) Navegar a `/instalar?c=<CÓDIGO>`. 2) `browser_fill_form` sobre `#codigo` con el mismo código. 3) `browser_click` en el botón `Verificar código` (o `browser_press_key` Enter dentro del campo). 4) `browser_wait_for` el texto `Tu código sirve: descarga la app`. 5) `browser_take_screenshot` (`02-tu-codigo-sirve.png`) |
| **Nota** | **Requiere una versión publicada** en el catálogo: `InstalarController::verificar` (líneas 59-64) busca `Aplicacion` con paquete `cl.graneros.seguridad.terreno` (`config/catalogo.php:33`) y su versión vigente para el canal del código. Sin versión, la página dice `Todavía no se puede descargar` (línea 99) — esa es otra captura útil, pero no la que pide el manual. La URL de descarga es firmada y dura `catalogo.descarga_minutos` = 10 (líneas 70-75) |

### Captura 3 — error «No pudimos verificar el código.»

| Campo | Contenido |
|---|---|
| **N.º** | 3 |
| **Pantalla** | La misma página de instalación con el recuadro de error |
| **Ruta** | `POST /instalar` con un código inexistente/vencido/usado → respuesta **HTTP 422** |
| **Componente** | Blade: `pagina.blade.php`, rama `@else` + `@if ($conProblema)` (líneas 109-114) |
| **Texto literal** | Título de la alerta: `No pudimos verificar el código.` (línea 111) · Cuerpo: `Ese código no sirve. Revisa que esté bien escrito. Si ya se usó o pasaron más de 24 horas desde que te lo dieron, pide uno nuevo a quien administra los teléfonos.` (`InstalarController::CODIGO_INVALIDO`, línea 30) · Etiquetas del recuadro: `id="codigo-error"`, `role="alert"` (línea 110) |
| **Cómo tomarla** | 1) Navegar a `/instalar` (sin `?c=`). 2) `browser_fill_form` en `#codigo` con un código inválido, p. ej. `ZZZZ ZZZZZZ`. 3) `browser_click` en `Verificar código`. 4) `browser_wait_for` `#codigo-error`. 5) `browser_take_screenshot` (`03-codigo-invalido.png`) |
| **Nota** | El mensaje es **idéntico** para las cuatro causas (mal escrito, ya usado, vencido, inexistente) — es deliberado (`InstalarController` docblock, líneas 22-24). No se puede «forzar» un mensaje distinto por tipo de error. El caso «Demasiados intentos.» (línea 111, misma rama) sale del limitador `catalogo-instalar` y también sirve de captura, pero **no es la que pide el manual** |

### Captura 4 — instalador de Android «Terreno Graneros»

| Campo | Contenido |
|---|---|
| **N.º** | 4 |
| **Pantalla** | Diálogo del instalador de Android (Package Installer) con el nombre de la app |
| **Ruta** | **Ninguna**: es el sistema operativo |
| **Componente** | Android `com.android.packageinstaller` (fuera del navegador) |
| **Texto literal** | `Terreno Graneros` — el `app_name` del APK. Sale de `config/catalogo.php:42` (`'nombre' => 'Terreno Graneros'`), que es el mismo nombre que el APK muestra en el instalador (`config/catalogo.php:35-40` lo explica) |
| **Cómo tomarla** | Solo con emulador Android: abrir el APK descargado → aparece el instalador → `adb exec-out screencap -p > 09-instalar.png`. Ya existe el paso a paso en `seguridad-graneros/tools/demo/telefono-de-patrulla/toma.sh` (segmento `1`, líneas 63-75) y el mapa de nombres de captura en `tools/demo/telefono-de-patrulla/clips-desde-capturas.sh` línea 30: `01-instalar … 09-instalar:2.5 10-instalada:2 11-app:2.5` |
| **Nota** | **FUERA de alcance del navegador.** Requiere: AVD limpio (el aviso de «fuente» solo aparece la primera vez), APK de **prueba** firmado con llave desechable, `adb reverse` contra un catálogo local, y un código emitido por ese catálogo. El `toma.sh` lo documenta en su cabecera (líneas 13-24) |

### Captura 5 — aviso «Permitir desde esta fuente»

| Campo | Contenido |
|---|---|
| **N.º** | 5 |
| **Pantalla** | Ajustes de Android → «Permitir de esta fuente» (permiso por app) |
| **Ruta** | **Ninguna**: es el sistema operativo |
| **Componente** | `com.android.settings` (fuera del navegador) |
| **Texto literal** | `Permitir desde esta fuente` (el rótulo exacto cambia según marca/Android; el manual de `seguridad-graneros` lo dice: «el texto exacto cambia según la marca del teléfono») |
| **Cómo tomarla** | Mismo emulador. En `toma.sh` es el **segmento 0** (líneas 53-61): abrir Archivos, tocar el APK, `foto c01b-0b-aviso`, tocar `Configuración`, `foto c01b-0c-fuente`, `Confiar en esta fuente`, `foto c01b-0d-fuente-activa`. El texto real del aviso en el emulador es `Configuración` / `Confiar en esta fuente` (no `Permitir desde esta fuente`): si el manual exige esa frase literal, hay que transcribirla o marcar la captura como «el rótulo depende de la marca» |
| **Nota** | **FUERA de alcance del navegador.** Ojo con el texto: el guion `toma.sh` busca `Configuración` y `Confiar en esta fuente`; la captura 07 del mapa (`clips-desde-capturas.sh` línea 30) es la que muestra el interruptor de la fuente |

### Captura 6 — recuadro «Inscribir este teléfono en el catálogo de actualizaciones» (tema claro **y** oscuro)

| Campo | Contenido |
|---|---|
| **N.º** | 6 |
| **Pantalla** | Desplegable de inscripción dentro de la app de terreno |
| **Ruta** | App de terreno (bundle servido), pantalla de ingreso `Ingresa a tu turno` |
| **Componente** | React: `seguridad-graneros/resources/app-terreno/ui/InscripcionEnElCatalogo.tsx` — el desplegable es `<Desplegable titulo="Inscribir este teléfono en el catálogo de actualizaciones">` (línea 50) |
| **Texto literal** | Botón del desplegable: `Inscribir este teléfono en el catálogo de actualizaciones` (línea 50) · Etiqueta del campo: `Código de inscripción` (líneas 54-56) · `input#catalogo-codigo` (línea 58) · Botón: `Inscribir` (líneas 68-70) |
| **Cómo tomarla** | Ver §3 (procedimiento). El camino corto es el que ya usa el manifiesto de `seguridad-graneros`: `docs/manual/capturas.manifiesto.json`, entrada `roles/patrullero/42-inscribir-en-el-catalogo.webp` — pasos `catalogo-falso` (escenario `inscripcion`), `ir` a la URL del bundle, `clic` en el botón `Inscribir este teléfono en el catálogo de actualizaciones`, `llenar` el campo `Código de inscripción` con `ABCDE FGHJK`; `recorte`: `div:has(> button[aria-expanded="true"]):has(#catalogo-codigo)`. **Tema oscuro**: repetir con `browser_emulate_media` `colorScheme: "dark"` — el CSS responde a `prefers-color-scheme` (`resources/app-terreno/ui/terreno.css:75`) y la app lo refleja en `document.documentElement.dataset.tema` (`Terreno.tsx:135`) |
| **Nota** | Es la **misma** captura que ya existe como `roles/patrullero/42-inscribir-en-el-catalogo.webp` en `seguridad-graneros/docs/manual/img/`. Si el manual de puesta en marcha la reutiliza, basta con **copiar ese WebP** y solo sacar una versión en tema oscuro. El doble del catálogo (`catalogo-falso`) está en `tools/demo/capturas-del-manual.mjs:404-430` |

### Captura 7 — consentimiento «Antes de inscribir tu teléfono»

| Campo | Contenido |
|---|---|
| **N.º** | 7 |
| **Pantalla** | Pantalla de consentimiento dentro del mismo desplegable (teléfono **personal**) |
| **Ruta** | App de terreno, misma pantalla, después de pulsar `Inscribir` |
| **Componente** | React: `InscripcionEnElCatalogo.tsx`, rama `consentimiento !== null` (líneas 72-92) |
| **Texto literal** | `<h2>`: `Antes de inscribir tu teléfono` (líneas 74-76) · Cuerpo: el texto del consentimiento que **devuelve el servidor** (línea 77) · Casilla: `Leí el texto y acepto inscribir mi teléfono` (línea 86) · Botón: `Aceptar e inscribir` (líneas 88-90) |
| **Cómo tomarla** | Igual que la 6, pero con el doble de catálogo en modo `consentimiento` (en el manifiesto el escenario es `consentimiento`; el doble devuelve `409` con `requiere_consentimiento: true` y un texto de relleno, `tools/demo/capturas-del-manual.mjs:410-417`). Con Playwright MCP: `browser_navigate` al bundle → `browser_click` en el desplegable → `browser_fill_form` en `#catalogo-codigo` → `browser_click` en `Inscribir` → `browser_wait_for` el texto `Antes de inscribir tu teléfono` → `browser_take_screenshot` |
| **Nota** | El texto real del consentimiento vive en **otro repo**: `dispositivos-graneros/config/catalogo.php:66-73` (`consentimiento.texto`, versión `2026-10-01-provisional`). En la demo sale el texto de relleno del doble, **no** el del servidor: si el manual exige el texto institucional exacto, hay que cambiar el doble (o apuntarlo al catálogo local) |

### Captura 8 — tarjeta «Preparar este teléfono» con ítems en «Falta»

| Campo | Contenido |
|---|---|
| **N.º** | 8 |
| **Pantalla** | Tarjeta de preparación del teléfono, con ítems que falta dejar listos |
| **Ruta** | App de terreno **dentro del APK** (no en el navegador) |
| **Componente** | React: `seguridad-graneros/resources/app-terreno/ui/PreparacionDelTelefono.tsx` |
| **Texto literal** | `<h2>`: `Preparar este teléfono` (línea 48) · Resumen: `Falta 1 de 5. Toca el botón, cambia el ajuste y vuelve a la app: la lista se revisa sola.` (líneas 40-43; la forma es `Falta`/`Faltan` según el número) · Estado de cada ítem: `Falta` (línea 67) · Botón por ítem: `Activar la ubicación`, `Dar permiso de ubicación`, `Permitir todo el tiempo`, `Activar ubicación precisa`, `Quitar el ahorro de batería`, `Permitir actualizaciones`, `Activar notificaciones`, `Permitir el micrófono`, `Permitir la cámara` (en `resources/app-terreno/preparacion.ts:294-361`) · Botón final: `Ocultar por ahora` (línea 95) |
| **Cómo tomarla** | Solo con el APK en el emulador: `adb exec-out screencap -p`. El mapa de capturas ya lo tiene: `clips-desde-capturas.sh` línea 33 → `19-bateria … 25-todo-listo:3.5`. La toma la hace `tools/demo/telefono-de-patrulla/toma.sh` (segmentos `3`, `4`, `5`) |
| **Nota** | **FUERA de alcance del navegador**: la tarjeta solo se pinta si el plugin nativo respondió. `usePreparacion.ts:104` expone `disponible: revision !== null`, y `preparacion.ts:168-178` devuelve `null` si no está en el APK. En navegador, `Terreno.tsx:116` no muestra ni el botón `Preparar este teléfono` |

### Captura 9 — tarjeta «Preparar este teléfono» con «Todo listo»

| Campo | Contenido |
|---|---|
| **N.º** | 9 |
| **Pantalla** | La misma tarjeta, ya con todos los ítems en «Listo» |
| **Ruta** | App de terreno dentro del APK |
| **Componente** | React: `PreparacionDelTelefono.tsx` |
| **Texto literal** | `Todo listo: este teléfono está preparado para el turno.` (línea 42) · Estado de cada ítem: `Listo` (línea 67) · Botón final: `Cerrar` (línea 95) |
| **Cómo tomarla** | Mismo emulador, después de activar ubicación «todo el tiempo», quitar el ahorro de batería, dar el permiso de actualizaciones y activar notificaciones (`toma.sh` segmentos 3-5). Volver a la app y capturar la tarjeta completa |
| **Nota** | La lista se revisa sola al volver a la app (`preparacion.ts:545-559`, `alVolverALaApp`). La captura 25 del mapa (`25-todo-listo`) es exactamente esta |

---

## 2. Cómo se emite un código de inscripción válido

**Pantalla (no hay comando artisan):** panel Filament del catálogo, ruta `/admin/telefonos`
→ `app/Filament/Resources/DispositivoResource/Pages/ListDispositivos.php`.

1. Acción de cabecera **`Emitir código de inscripción`** — `ListDispositivos.php:31`.
   Visible solo para quien tiene el permiso `emitirCodigo` sobre `Dispositivo` (línea 33).
2. El formulario pide: `¿De qué tipo es el teléfono?` (Personal / Municipal, línea 35), `Alias` (línea 44),
   `Canal` (Estable / Piloto, línea 46) y, **solo si es municipal**, `N.º de inventario` (línea 48).
3. `Emitir` llama a `Inscripciones::emitir(...)` (línea 57) y avisa `Código de inscripción emitido` (línea 65).
4. Se abre el modal **`Código de inscripción`** (`codigoEmitidoAction()`, líneas 81-105) con:
   el código en grande (`resources/views/filament/catalogo/codigo-emitido.blade.php:25`), su **QR** (línea 27),
   el **enlace de instalación** `/instalar?c=…` (línea 38) con botón `Copiar enlace` (línea 44) y el aviso
   `El código, el QR y el enlace se muestran una sola vez y vencen en 24 horas.` (líneas 50-54).
   El botón de cierre es **`Listo, ya lo anoté`** (`ListDispositivos.php:87`).

**Datos del código** (`app/Services/Catalogo/Inscripciones.php`):

| Dato | Valor | Dónde |
|---|---|---|
| Longitud | 10 caracteres | `Inscripciones.php:25` |
| Alfabeto | `ABCDEFGHJKMNPQRSTUVWXYZ23456789` — **sin I, L, O, 0 ni 1** | `Inscripciones.php:23` |
| Vigencia | **24 horas** desde que se emite | `Inscripciones.php:41` → `config('catalogo.codigo_vigencia_horas', 24)`; el valor 24 está en `config/catalogo.php:19` |
| Un solo uso | Lo gasta la inscripción desde la app (`canjear()`, líneas 70-114) | `Inscripciones.php:101-105` |
| Verificar **no** lo gasta | `verificar()` (líneas 58-65) solo lee | `InstalarController` docblock, línea 18 |
| Formato flexible | Se normaliza: mayúsculas, sin espacios ni guiones | `Inscripciones::normalizar`, líneas 116-119 |

**Quién puede pedirlo:** el **administrador del catálogo de apps** (distinto del administrador de Seguridad Pública).
En el panel es quien tiene el permiso `emitirCodigo`; en el seeder de demostración ese rol es
`administrador_de_dispositivos` (`demo/sembrar-catalogo.php:41`). El tipo de teléfono **lo elige el emisor** y viaja
dentro del código: el teléfono no lo decide (`Inscripciones.php:14-19`). Si es `Personal`, el servidor exige que la
persona acepte el texto de consentimiento vigente antes de inscribir (`Inscripciones.php:85-87`).

> **Reglas de seguridad (del propio repo, para el documento):** el código se entrega **en persona**; nunca por chat,
> correo ni planilla; no se fotografía en la pantalla. Los manual de `dispositivos-graneros`
> (`docs/manual/catalogo/funcionario-instalar-y-mantener-la-app.md:184`) y de `seguridad-graneros` lo repiten.

---

## 3. Procedimiento con Playwright (MCP) — capturas 1, 2, 3 y 6, 7

### 3.1 Preparar el catálogo local (`dispositivos-graneros`)

```bash
cd /home/cesar/Dev/muni/dispositivos-graneros
make up                       # stack local; la app queda en http://127.0.0.1:8090
docker compose exec -T app php < demo/sembrar-catalogo.php   # siembra el elenco y la flota
```

Cuentas de la demo (`demo/sembrar-catalogo.php:40-44`, contraseña `password` — `demo.config.mjs:19`):

| Correo | Rol | Para qué |
|---|---|---|
| `andres@catalogo.test` | `administrador_de_dispositivos` | **el que emite el código** |
| `tomas@catalogo.test` | `publicador` | sube el APK |
| `veronica@catalogo.test` | `promotor` | promueve a estable |

> **Ojo:** este repo **no** tiene `demo:preparar-contexto` ni `CuentasDemo`. `demo/CONTEXTO-Y-SEEDER.md:35` los
> menciona solo como *modelo a seguir*; la siembra real es `demo/sembrar-catalogo.php`. El seeder **tampoco** crea la
> aplicación ni sus versiones (líneas 11-15 y 66-71), así que para la captura 2 hay que dar de alta
> `cl.graneros.seguridad.terreno` y subir una versión (ver §3.2).

### 3.2 Código válido + versión publicada

- **Código**: entrar al panel (`/admin/login`), pulsar `Emitir código de inscripción`, rellenar el formulario y
  `Emitir`. Leer el código del modal (`.codigo-emitido__codigo`) y copiar el enlace de instalación
  (`.codigo-emitido__enlace`). **Vence en 24 h**, así que hay que tomarlo justo antes de capturar.
  Alternativa para no garabatear: `EnlaceDeInstalacion::url($codigo)` arma `/instalar?c=…` — con eso la captura 1
  sale con el código ya escrito sin tipear nada.
- **Versión publicada** (para la captura 2): la sube `tomas@catalogo.test` en `/admin/versiones` con el botón
  `Subir APK`. El APK de prueba se genera con `keytool`/`aapt2`/`apksigner` (receta en
  `demo/guiones/catalogo.mjs:16-24`) y la huella se pasa con `DEMO_HUELLA`. **Alternativa sin APK real:** con
  `php artisan tinker` crear `Aplicacion` (paquete `cl.graneros.seguridad.terreno`, `huella_certificado` de 64 hex)
  y una `VersionDeAplicacion` con `canal = estable`, `version_code`, `version_name` y `tamano`. La página solo
  necesita que exista una versión vigente (`InstalarController::verificar`, líneas 59-64); el botón de descarga no
  hace falta para la foto.
- **Código inválido** (para la captura 3): cualquier cosa que no sea el código emitido, p. ej. `ZZZZ ZZZZZZ`.
  Ojo con el limitador `catalogo-instalar`: unos pocos intentos, no más.

### 3.3 Serie de capturas con el MCP de Playwright

```text
browser_resize        width=412  height=915        # emulación de teléfono
browser_navigate      url=http://127.0.0.1:8090/instalar?c=<CÓDIGO>
browser_take_screenshot  filename=capturas-dispositivos/01-instalar.png  fullPage=true

# captura 2: verificar el código
browser_click         target=button:has-text("Verificar código")
browser_wait_for      text="Tu código sirve: descarga la app"
browser_take_screenshot  filename=capturas-dispositivos/02-tu-codigo-sirve.png  fullPage=true

# captura 3: código inválido
browser_navigate      url=http://127.0.0.1:8090/instalar
browser_fill_form     fields=[{name="Código de inscripción", type="textbox", target="#codigo", value="ZZZZ ZZZZZZ"}]
browser_click         target=button:has-text("Verificar código")
browser_wait_for      target=#codigo-error
browser_take_screenshot  filename=capturas-dispositivos/03-codigo-invalido.png  fullPage=true

# tema oscuro (solo aplica a la app de terreno; la página /instalar usa el tema del sistema)
browser_emulate_media colorScheme=dark
```

La página `/instalar` **no** tiene conmutador de tema: usa `sitio.css` con `color-scheme: light dark`
(`pagina.blade.php:34`), así que `browser_emulate_media` también la oscurece. Para la captura 6 en tema oscuro,
además de `colorScheme=dark`, la app refleja el tema en `document.documentElement.dataset.tema`
(`Terreno.tsx:135`); el botón de la app es `resources/app-terreno/ui/ConmutadorDeTema.tsx`.

### 3.4 Capturas 6 y 7 con la app de terreno (`seguridad-graneros`)

El bundle de la app se sirve con el mismo origen que la API (sin CORS):

```bash
cd /home/cesar/Dev/muni/seguridad-graneros
node tools/demo/servir-terreno.mjs      # http://localhost:8073  (API → 127.0.0.1:8071)
```

El bundle tiene que estar compilado con el catálogo de mentira:
`VITE_CATALOGO_TERRENO=http://localhost:18090` y `VITE_VERSION_CODE_TERRENO=10100`
(`tools/demo/capturas-del-manual.mjs:400-403`). El doble del catálogo ya está escrito en el mismo archivo
(líneas 404-430) con tres escenarios: `inscripcion`, `consentimiento` y `actualizacion`.

Con el MCP de Playwright (el doble del catálogo es una interceptor de Playwright: hay que usar el guion, no el MCP
puro; para el MCP hay que levantar el doble como servicio real en `localhost:18090`):

```text
browser_resize   width=412  height=915
browser_navigate url=http://localhost:8073/
browser_click    target=button:has-text("Inscribir este teléfono en el catálogo de actualizaciones")
browser_fill_form fields=[{name="Código de inscripción", type="textbox", target="#catalogo-codigo", value="ABCDE FGHJK"}]
browser_click    target=button:has-text("Inscribir")
browser_wait_for text="Antes de inscribir tu teléfono"     # captura 7
browser_take_screenshot filename=capturas-dispositivos/07-consentimiento.png fullPage=true
```

Y con el guion ya hecho, lo más corto es la entrada del manifiesto
`docs/manual/capturas.manifiesto.json` → `roles/patrullero/42-inscribir-en-el-catalogo.webp`:

```bash
DEMO_ENTORNO=local node tools/demo/capturas-del-manual.mjs --solo "patrullero/42-inscribir-en-el-catalogo"
```

El script usa `docs/manual/img` como salida y escribe WebP (necesita `cwebp`).

---

## 4. Qué queda fuera de alcance y por qué

| Captura | Por qué queda fuera | Qué haría falta |
|---|---|---|
| **4** — instalador de Android «Terreno Graneros» | Es el *Package Installer* del sistema operativo. Ningún repo del ecosistema lo dibuja: es un diálogo de Android, no una pantalla web. Además el nombre que muestra es el `app_name` del APK, no una cadena de código del catálogo | Emulador Android (AVD **recién creado**: el permiso por fuente solo se pide la primera vez), APK de prueba firmado con llave desechable, `adb reverse` contra un catálogo local. Ver `seguridad-graneros/tools/demo/telefono-de-patrulla/toma.sh` |
| **5** — aviso «Permitir desde esta fuente» | Igual que la 4: es `com.android.settings`. Además **el texto literal depende de la marca y de la versión de Android** (el manual de `seguridad-graneros` lo dice: «el texto exacto cambia según la marca del teléfono»), así que hay que decidir en el documento si se transcribe o se ilustra | El mismo emulador; en `toma.sh` es el segmento 0 (líneas 53-61) |
| **8** — «Preparar este teléfono» con «Falta» | La tarjeta **solo existe dentro del APK**: `usePreparacion.ts:104` (`disponible: revision !== null`) y `preparacion.ts:168-178` devuelven `null` fuera del nativo. En el navegador no sale ni el botón `Preparar este teléfono` (`Terreno.tsx:116`) | El APK en el emulador; los ítems «Falta» se dejan a propósito sin activar |
| **9** — «Preparar este teléfono» con «Todo listo» | Igual que la 8: hace falta el plugin nativo para leer el estado real de los permisos. No hay forma de falsearlo desde fuera sin tocar el código | El APK en el emulador, con ubicación «todo el tiempo», sin ahorro de batería, con los permisos de notificaciones e instalación dados |

**Lo que sí es de otro sistema y por eso el manual no las tenía:** las capturas 1, 2 y 3 son del **catálogo**
(`dispositivos-graneros`), no de la app de terreno; y las 6-9 son de la **app de terreno**
(`seguridad-graneros`), no del catálogo. Ninguna de las dos pantallas es «del sistema de seguridad» que el manual
describe, así que el equipo queArmó ese manual no las tenía a mano.

---

## 5. Lo que NO se verificó (marcado como pendiente)

1. **No se levantó ningún entorno.** No se ejecutó el stack, no se emitió ningún código y no se tomó ninguna captura.
   Todo lo anterior sale de leer el código en `origin/develop` de los dos repos.
2. **No se comprobó el puerto 8294** que menciona la nota de la entrada `roles/patrullero/42-inscribir-en-el-catalogo.webp`
   del manifiesto. La nota es de cuando el bundle se servía en otro puerto; hoy `demo.config.mjs:216` apunta a
   `TERRENO_URL ?? 'http://localhost:8073'` y `tools/demo/servir-terreno.mjs` sirve en 8073. **Hay que confirmar el
   puerto antes de correr el guion.**
3. **No se comprobó que el texto de la app de terreno y el del catálogo coincidan.** La app muestra el texto que le
   manda el servidor (`InscripcionEnElCatalogo.tsx:77`); en la demo sale el texto de relleno del doble, no el de
   `dispositivos-graneros/config/catalogo.php:66-73`. Conectar el bundle al catálogo local real es lo que hace que
   el texto coincida.
4. **No se comprobó la etiqueta exacta del aviso de «fuente».** En `toma.sh` se busca `Configuración` y
   `Confiar en esta fuente`; la captura 07 del mapa es la que muestra el interruptor. La frase «Permitir desde esta
   fuente» la usa el manual, pero **conviene mirarla a ojo en el emulador antes de publicarla**.
5. **No se verificó que exista en `seguridad-graneros` un `docs/manual/roles/puesta-en-marcha-telefono.md` con huecos
   de imagen.** Se verificó que ese archivo **no tiene ninguna marca «imagen pendiente» ni ninguna referencia
   `![]()`**: son 9 secciones con texto y cero imágenes. Las marcas «(imagen pendiente: teléfono real)» que sí
   existen están en `manuales-seguridad-graneros/roles/patrullero.md` (líneas 59, 220, 258, 344, 462, 576) y se
   refieran a otro capturero. **Falta decidir dónde se insertan estas nueve capturas** (en el `.md` de
   `seguridad-graneros`, en `manuales-seguridad-graneros/roles/`, o en el PDF de `manuales-seguridad-graneros-pdf`).
6. **No se comprobó la línea del botón «Verificar código»** en el DOM renderizado; se tomó del Blade
   (`pagina.blade.php:136`). El texto visible es el que se transcribe arriba.
7. **El número de versión y el tamaño que salen en la captura 2** dependen de la versión publicada; no hay un valor
   fijo. Conviene usar uno de prueba (`1.2.0`) y un tamaño real del APK de prueba, para que la foto sea coherente.
