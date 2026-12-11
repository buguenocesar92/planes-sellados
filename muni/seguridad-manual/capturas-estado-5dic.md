# Estado de las capturas para el manual PDF de Seguridad Graneros (5-dic-2026)

> Revisión de las 120 filas de `seguridad-manual-prep/capturas-necesarias.md` contra el código de
> `origin/develop` de `muni/seguridad-graneros`, contra el inventario de capturas ya existentes y contra el
> borrador `seguridad-manual/manual-seguridad-graneros.md` (que tiene 118 marcadores `[CAPTURA: captura-N.webp]`).
> Todo verificado el 5-dic-2026 con `git fetch origin` + `git show origin/develop:<ruta>` (el checkout local
> está 1656 commits atrás) y con `php artisan route:list` contra el contenedor que corre en `:8071`.

## 1. Resumen

| Dato | Valor |
|---|---|
| Capturas pedidos por el manual | **120** filas (117 imágenes distintas: la 46 se usa dos veces) |
| Material listo para re-etiquetar (no hay que volver a capturar) | **66** |
| Material **parcial** (repetir con ajustes) | **5** (n.º 30, 41, 59, 65, 69) |
| **Sin material: hay que capturar de cero** | **49** |
| De las 120, **no salen del stack de demo**: requieren sesión/entorno real | **17** |
| De las 120, requieren un **interruptor hoy apagado en producción** | **9** (12, 25, 38-43, 88) |
| Viven en **otro servicio**, no en `seguridad-graneros` | 5 (n.º 1-5, del catálogo `dispositivos-graneros`) |

**Las 120 están marcadas «falta» en el borrador** (ningún `img/captura-N.webp` existe todavía), pero 66+5 tienen
material de partida: son las 174 entradas de `docs/manual/capturas.manifiesto.json` con sus `.webp` en
`docs/manual/img/roles/`. En la práctica hay que **re-etiquetar** (renombrar a `captura-N.webp`) y **recortar** el
71 que ya existe —varias piden además la versión en tema **oscuro**, que el manifiesto no tiene— y **tomar 49 de
cero**.

**Las 17 que requieren entorno real** son: 1-3 (catálogo de apps, con un código de inscripción vigente que hay que
emitir en el momento), 4-5 (pantallas del sistema operativo Android: emulador), 37 y 120 (correos: catcher de correo),
66-71, 72-74 y 75 (laboratorio de telefonía 1511 con el worktree `seg-telefonia` y el Asterisk de lab) y 115
(salud del sistema todo verde, que exige cola, scheduler y correo sanos).

### Los cuatro bloqueos que hay que resolver antes de tocar el navegador

1. **El checkout local está 1656 commits atrás de `origin/develop`.** El contenedor `seguridad-graneros-app-frankenphp`
   monta `/home/cesar/Dev/muni/seguridad-graneros` → `/app`, así que `:8071` sirve la versión vieja: ahí **no**
   existen `/app-de-terreno`, `/denuncia/emergencia`, `/consultar/recuperar`, `/mfa.metodos`, `/vecino/*`,
   `/consola/sala/registro*`, `/consola/sala/novedades`, `/consola/sala/plantillas-cierre`,
   `/consola/sala/reproduccion`, `/consola/mismo-hecho/*` ni `/api/terreno/huella/*`. Tomar capturas ahora
   mostraría una interfaz que ya no es la del manual.
   → **Actualizar el checkout a `origin/develop` (o levantar un worktree con `develop` y apuntar el stack ahí).**
2. **El release 2 vive en un worktree, no en `develop`**: `~/ai-worktrees/seg-e2e-develop`.
   El release 3 (telefonía 1511) vive en `~/ai-worktrees/seg-telefonia`.
   `origin/develop` ya trae parte del release 2 (modal «Registrar incidente», «Restablecer segundo factor»,
   columna «Confianza», código de seguimiento con QR, `huella` en el APK), pero **no** trae la franja del 1511
   (`BarraLlamadaEntrante.tsx` sólo existe en `seg-telefonia`).
3. **Tres interruptores están apagados en producción** (al 30-nov) y sin ellos no hay pantalla que capturar:
   `denuncia-en-react` (n.º 25), `pwa-del-vecino` (n.º 12 y 38-43) y `grabacion-de-terreno` (n.º 88).
   En local el sembrador los enciende (`DemoPrepararContexto::INTERRUPTORES`), pero **en producción hay que
   encenderlos a mano** o la captura no sale.
4. **El texto legal del pie público todavía no está corregido** (`resources/views/components/sitio/pie.blade.php:23`
   dice «se tratan según la Ley 21.719»). El n.º 119 no se puede tomar hasta corregirlo
   (ver `seguridad-manual-prep/textos-ley-a-corregir.md`).

## 2. Dónde vive cada captura hoy

| Repositorio / ruta | Qué hay | Estado |
|---|---|---|
| `muni/seguridad-graneros` → `docs/manual/img/roles/**/*.webp` | **175** imágenes (21 administrador, 3 afectado, 25 jefatura, 31 operador, 48 patrullero, 16 supervisor, 27 vecino) + 4 PNG de `MANUAL_USUARIO.md` | **Fuente canónica.** Es lo que se debe re-etiquetar como `captura-N.webp` |
| `muni/seguridad-graneros` → `docs/manual/capturas.manifiesto.json` | **174** entradas: actor, escena de siembra, pasos de Playwright, viewport, tema, recorte | **Es el generador.** Toda captura nueva se declara aquí |
| `muni/manuales-seguridad-graneros` → `img/roles/**/*.png` | 137 PNG (copia de una tanda anterior, en PNG) | Archivo viejo del manual por rol; no es fuente |
| `~/Dev/reports/muni/cas-graneros-pr4-capturas/` | 22 PNG: `login-{escritorio,movil}-{light,dark}`, `mfa-{escritorio,movil}-light`, `dashboard-*`, `foco-*`, `componentes-*` | **Cubre los n.º 17 y 18** (acceso y segundo factor) en escritorio/móvil y claro/oscuro, pero con el panel de otro sistema: re-tomar |
| `~/ai-worktrees/_capturas/f5b/` y `f5b-r8/` | 12 PNG: la sala con la columna «LLAMADAS DEL 1511» y la transcripción en vivo, escritorio 1440×900 y móvil 390×844, claro y oscuro | **Cubre los n.º 69, 72 y 74** (F5b). No muestra el botón «Ir a lo último» (n.º 73) |
| `~/Dev/reports/muni/seguridad-manual/` | `manual-seguridad-graneros.md` (118 marcadores), `.pdf` (1,1 MB), `PENDIENTES.md` | Destino. Falta crear `img/` |

## 3. Cómo se toman (procedimiento)

### 3.1 Herramienta propia del repo (preferida)

El repo ya trae un generador que produce exactamente lo que pide el manual (WebP, sin cursor, sin zoom,
viewports correctos, temas claro/oscuro, espera a que la página pinte):

```bash
cd /home/cesar/Dev/muni/seguridad-graneros   # con develop actualizado a origin/develop
docker compose up -d                        # stack local (app en :8071, reverb, worker, mariadb, redis)
node tools/demo/servir-terreno.mjs &         # bundle del APK en :8073 (para las capturas de la app de terreno)
DEMO_ENTORNO=local node tools/demo/capturas-del-manual.mjs --solo "vecino/05*"   # sólo un grupo
DEMO_ENTORNO=local node tools/demo/capturas-del-manual.mjs                     # todas
```

Opciones: `--listar`, `--validar`, `--solo <patrón>`, `--salida <dir>`, `--sin-sembrar`, `--calidad <n>`.
Salida por defecto `docs/manual/img`. Env: `BASE_URL` (por defecto `http://localhost:8071`), `TERRENO_URL`
(`http://localhost:8073`), `DEMO_ARTISAN`, `DEMO_SESIONES`.

**Cada captura nueva = una entrada más en `docs/manual/capturas.manifiesto.json`**, con la forma que valida
`tools/demo/capturas-manifiesto.mjs`:

```json
{
  "archivo": "roles/vecino/28-error-rut.webp",
  "actor": "vecina",
  "escena": "apertura",
  "pasos": [{ "ir": "/denuncia" }, { "esperar": "text=Revisa tu RUT" }],
  "recorte": ".sp-comprobante",
  "alt": "Error «Revisa tu RUT, no parece válido…»"
}
```

Actores permitidos (de `demo.config.mjs`): `vecina`, `vecina-app`, `afectado`, `operador`, `operadora-panel`,
`supervisor`, `supervisor-movil`, `operador-mapa`, `jefatura`, `administrador`, `administrador-sala`, `patrullero`,
`telefono-patrulla`. Escenas: `apertura`, `inicio`, `asignado`, `en-sitio`, `resuelto`, `respondido`, `sala-cargada`.

### 3.2 MCP Playwright (para las que no entran en el manifiesto: Android, correos, impresión)

El MCP `playwright` sirve para lo que el generador no cubre:

| Necesidad | Herramienta MCP |
|---|---|
| Viewport escritorio (1440×900) / móvil (412×915) | `browser_resize` |
| Tema oscuro | `browser_emulate_media` con `colorScheme: "dark"` |
| Vista de impresión (n.º 31) | `browser_emulate_media` con `media: "print"` |
| Captura a archivo | `browser_take_screenshot` (`filename`, `fullPage`) |

`browser_emulate_media` es la clave para el n.º 31 (el comprobante se imprime con `window.print()` y una hoja
`@media print` en `resources/js/publico/.../publico.css`), y para los pares claro/oscuro.

### 3.3 Sesiones y credenciales

- **Base local**: `http://localhost:8071` (app), `:8073` (bundle del APK), `:8294` (catálogo de apps simulado,
  como se usa en `patrullero/42` y `43`).
- **Cuentas de demo** (las crea `php artisan demo:preparar-contexto`, dominio `seguridad.test`, contraseña
  **`password`** — el default de `UserFactory`, el mismo `DEMO_CLAVE` de `demo.config.mjs`):

| Actor | Correo | Rol |
|---|---|---|
| operador | `operador@seguridad.test` | Operador (sala) |
| supervisor | `supervisor@seguridad.test` | Supervisor |
| jefatura | `jefatura@seguridad.test` | Jefatura |
| administrador | `admin@seguridad.test` | Administrador |
| patrullero | `patrullero@seguridad.test` | Patrullero (Pedro Morales) |
| cuenta de guion | `paula.rivas@seguridad.test` | (creada por el guion, no por el seeder) |
| vecinos ficticios | `marta.soto@`, `luis.carrasco@`, `jorge.pino@`, `carmen.reyes@`, `hugo.vidal@`, `rosa.fuenzalida@seguridad.test` | vecinos con folio |

- **Segundo factor**: el código de 6 dígitos llega **por correo**, no es TOTP. Para automatizar:
  `DEMO_ENTORNO=local node tools/demo/sesiones-web.mjs [actor…]` deja en `.sesiones/<actor>.json` la sesión ya
  verificada (escribe el código por dentro del contenedor; nunca pasa por el navegador ni por un log).
  Si no se usa ese helper, hay que leer el código del buzón de correo (Mailpit) y escribirlo en las 6 casillas
  `input.muni-otp`.
- **Sembrado del estado**: `php artisan demo:preparar-contexto --interruptores --escena=<apertura|inicio|asignado|en-sitio|resuelto|respondido|sala-cargada> [--sin-panico]`.
  Es idempotente y enciende `denuncia-en-react`, `pwa-del-vecino`, `consola-react`, `eventos-de-camaras`,
  `patente-por-foto` y `grabacion-de-terreno`.
- **Correos**: para los n.º 37 y 120 hay que leer el correo de verdad → `MAIL_MAILER=log` + leer el log, o Mailpit.

### 3.4 Entornos que no son el stack de demo (marca «requiere sesión real»)

| # | Qué hace falta |
|---|---|
| 1, 2, 3 | El **catálogo de apps es otro servicio** (`muni/dispositivos-graneros`), con su propio stack. La página es `/instalar` (GET `instalar.formulario`, POST `instalar.verificar`) y el código de inscripción es **de un solo uso y vence a 24 h**: hay que emitirlo en el panel del catálogo (`filament/catalogo/codigo-emitido`) en el momento de la captura. No hay un código de prueba fijo. |
| 4, 5 | Son pantallas del **sistema operativo Android** (instalador y diálogo «Permitir desde esta fuente»). Requiere el emulador: el repo tiene `e2e/playwright.android.config.ts`, `e2e/android/` y `e2e/tests/terreno-apk.spec.ts`. |
| 37, 120 | Correos reales: catcher de correo (Mailpit) o `MAIL_MAILER=log`. El n.º 120 además necesita `php artisan avisos:escalar` con un incidente vencido. |
| 66-71, 75 | **Laboratorio de telefonía**: worktree `~/ai-worktrees/seg-telefonia` + el contenedor `asterisk-1511` (ya está arriba: `seguridad-graneros/asterisk-1511:lab`) + `php artisan telefonia:simular` (`SimularLlamadaTelefonica.php`). El stack de demo de `:8071` no lo trae. |
| 72-74 | Ídem + el servicio de transcripción; hay material en `~/ai-worktrees/_capturas/f5b/`. |
| n.º 115 | «Salud del sistema en verde» exige cola, scheduler y correo funcionando en el mismo entorno. |

Además, aunque el stack de demo los enciende solo, **están apagados en producción** y sin ellos la pantalla no
existe o devuelve 404: `denuncia-en-react` (n.º 25), `pwa-del-vecino` (n.º 12 y 38-43) y
`grabacion-de-terreno` (n.º 88). En local los enciende `demo:preparar-contexto --interruptores`; en producción hay
que encenderlos a mano antes de capturar (o la captura sale con el estado anterior).

## 4. Tabla de estado (las 120 filas)

Leyenda de viewport: **E** = escritorio 1440×900 · **M** = teléfono 412×915 · **E/M** = ambos.
Modo: **C** claro · **O** oscuro · **A** ambos.
«Archivo» = dónde está hoy el material (relativo a `seguridad-graneros` salvo ruta absoluta).
Columna «Estado» = estado de la imagen `captura-N.webp` que pide el manual:
**falta** = todavía no existe como archivo del manual (aunque haya material de partida que re-etiquetar, y la
celda «Archivo» dice cuál) · **parcial** = hay que repetir la captura con ajustes.

### 4.1 Sección 2 — Instalación y puesta en marcha (n.º 1-11)

| N.º | Captura | Página | Ruta / pantalla | Rol | Estado | Vp | Modo | Archivo | Estado | Cómo tomarla |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Página «Instalar la app de terreno» con código ya escrito | 2.2 | `/instalar` — **servicio `dispositivos-graneros`**, no en este repo | Informática | antes de verificar | M | C | — | **falta** | Levantar `muni/dispositivos-graneros`; emitir un código real en su panel (un solo uso, 24 h) y llenar «Código de inscripción» en el móvil. **Requiere sesión real** (servicio aparte + código vigente) |
| 2 | «Tu código sirve: descarga la app» con versión y tamaño | 2.2 | `/instalar` (POST `instalar.verificar`) | Informática | código válido | M | C | — | **falta** | Igual que 1; es la respuesta del POST. **Requiere sesión real** |
| 3 | Error «No pudimos verificar el código.» | 2.2 | `/instalar` (mismo POST, código agotado o inválido) | Informática | código malo | M | C | — | **falta** | Repetir 1 con un código ya usado. **Requiere sesión real** |
| 4 | Instalador de Android «Terreno Graneros» | 2.2 | Pantalla del sistema operativo Android | Informática | listo para instalar | M | C | — | **falta** | Emulador Android del repo (`e2e/playwright.android.config.ts`, `e2e/tests/terreno-apk.spec.ts`); `adb install` del APK de prueba |
| 5 | Aviso «Permitir desde esta fuente» | 2.2 | Diálogo de Android (ajustes de «Instalar apps desconocidas») | Informática | permiso pendiente | M | C | — | **falta** | Ídem 4, en el paso de permisos del emulador |
| 6 | Recuadro «Inscribir este teléfono en el catálogo de actualizaciones» | 2.3 | APK · `resources/app-terreno/ui/InscripcionEnElCatalogo.tsx` | Informática | abierto | M | A | `docs/manual/img/roles/patrullero/42-inscribir-en-el-catalogo.webp` | **falta** (parcial: hay que re-etiquetar y sacar versión oscura) | Re-etiquetar a `captura-6.webp`; el estado oscuro se toma con `browser_emulate_media` o con `tema: "oscuro"` en el manifiesto |
| 7 | Consentimiento «Antes de inscribir tu teléfono» | 2.3 | APK · `InscripcionEnElCatalogo.tsx`, sub-estado del consentimiento | Informática | teléfono personal | M | C | — | **falta** | El manifiesto ya tiene el ayudante `catalogo-falso` con `escenario: "consentimiento"` → usarlo con el bundle del catálogo en `:8294` |
| 8 | Tarjeta «Preparar este teléfono» con ítems en «Falta» | 2.4 | APK · `resources/app-terreno/ui/PreparacionDelTelefono.tsx` | Informática | permisos pendientes | M | A | — | **falta** | APK: forzar permisos denegados en el emulador o usar `preparacion.ts` en estado «Falta» |
| 9 | Tarjeta «Todo listo: este teléfono está preparado para el turno.» | 2.4 | APK · `PreparacionDelTelefono.tsx` | Informática | todo en «Listo» | M | A | — | **falta** | Ídem 8, con todos los ítems «Listo» (el texto exacto está en `PreparacionDelTelefono.tsx:42`) |
| 10 | Paso «Inicio automático» de una marca | 2.4 | APK · `resources/app-terreno/preparacion.ts` (ítem `inicio-automatico`) | Informática | pendiente | M | C | — | **falta** | El texto por marca está en `preparacion.ts:125-131` (Xiaomi/OPPO/Huawei). Captura en el APK con la marca simulada |
| 11 | Cabecera «EN LÍNEA» y «GPS ok» | 2.5 | APK · pantalla del turno (`Terreno.tsx`) | Patrullero | prueba final | M | C | `docs/manual/img/roles/patrullero/01-pantalla-del-turno.webp` | **falta** (re-etiquetar; el encuadre actual es más ancho) | Recorte de la cabecera con `recorte:` en el manifiesto |

### 4.2 Sección 3 — Actualizaciones y teléfono perdido (n.º 12-16)

| N.º | Captura | Página | Ruta / pantalla | Rol | Estado | Vp | Modo | Archivo | Estado | Cómo tomarla |
|---|---|---|---|---|---|---|---|---|---|---|
| 12 | Instalar la app del vecino (Android) y guía iPhone | 2.6 | `/vecino` · `resources/js/vecino/components/InstalarEnAndroid.tsx` + `InstruccionesDeIos.tsx` | Vecino | portada de la app | M | C | — | **falta** | Requiere `pwa-del-vecino` **encendido** (en producción está apagado → 404 en `/vecino/*`). Bloqueado hasta encenderlo |
| 13 | Aviso «Actualización disponible: X» con «Actualizar ahora» | 3.2 | APK · `resources/app-terreno/ui/AvisoDeActualizacion.tsx` | Patrullero | sin turno | M | C | `docs/manual/img/roles/patrullero/43-actualizacion-disponible.webp` | **falta** (re-etiquetar) | Re-etiquetar a `captura-13.webp` |
| 14 | «Hay una versión nueva de la app (X). Se instala al terminar el turno.» | 3.1 | APK · `AvisoDeActualizacion.tsx`, estado «en turno» | Patrullero | en turno | M | C | — | **falta** | APK con turno abierto |
| 15 | «La app se actualizó a la versión X.» | 3.1 | APK · aviso posterior a la actualización | Patrullero | tras actualizar | M | C | — | **falta** | APK; hay que simular la instalación para que el aviso aparezca |
| 16 | «Tu sesión se cerró: la central revocó el acceso de este teléfono.» | 3.3 | APK · `resources/app-terreno/ui/AvisoDeReingreso.tsx` | Patrullero | acceso revocado | M | C | — | **falta** | APK; el estado se fuerza revocando el acceso de terreno desde el panel (n.º 112) |

### 4.3 Sección 4 — Entrar al sistema (n.º 17-22)

| N.º | Captura | Página | Ruta / pantalla | Rol | Estado | Vp | Modo | Archivo | Estado | Cómo tomarla |
|---|---|---|---|---|---|---|---|---|---|---|
| 17 | Acceso al sistema (correo y contraseña) | 4.1 | `/login` (`auth.ingresar`) | Funcionario | vacío | E | A | `docs/manual/img/roles/operador/01-acceso-al-sistema.webp`, `administrador/01`, `jefatura/01` + `~/Dev/reports/muni/cas-graneros-pr4-capturas/login-{escritorio,movil}-{light,dark}.png` | **falta** (re-etiquetar) | El manifiesto ya tiene `sesion: false` + `recorte: ".card"` para `/login`. La variante móvil/oscura del PR4 sirve de referencia de encuadre |
| 18 | Verificación en dos pasos | 4.1 | `/verificar-mfa` (`Muni\Mfa\Livewire\VerificarMfa`) | Funcionario | pidiendo código | E | A | `docs/manual/img/roles/operador/02-verificacion-en-dos-pasos.webp`, `supervisor/01`, `jefatura/02` + `cas-graneros-pr4-capturas/mfa-{escritorio,movil}-light.png` | **falta** (re-etiquetar) | Igual; para el estado «código escrito» usar `codigo-mfa` (ayudante del manifiesto) |
| 19 | Error «El código ingresado es incorrecto o ha expirado.» | 4.1 | `/verificar-mfa` | Funcionario | error | E | C | — | **falta** | Escribir un código caducado |
| 20 | Recuperar contraseña con «Si el correo está registrado…» | 4.2 | `/olvide-contrasena` (`auth.olvide`) | Funcionario | enviado | E | C | — | **falta** | Formulario con un correo ficticio (`marta.soto@seguridad.test`) |
| 21 | Métodos de verificación (passkey, autenticador) | 4.3 | `/mfa.metodos` (ruta del paquete `laravel-muni-mfa`; no está en la ruta local vieja) | Funcionario | lista | E | C | — | **falta** | Requiere `develop` actualizado: la ruta no existe en el checkout local. El enlace está en `resources/js/consola/components/ui/Marco.tsx:225` |
| 22 | Ingreso con huella [R2] | 4.3 | APK · `resources/app-terreno/ui/IngresoConHuella.tsx` (activar: `ActivarHuella.tsx`) | Patrullero | activada | M | C | — | **falta** | APK: `/api/terreno/huella/inscripcion` + `/reto` + `/ingresar` (existen en `origin/develop`, no en el checkout viejo) |

### 4.4 Sección 5 — El vecino y la cara pública (n.º 23-45)

| N.º | Captura | Página | Ruta / pantalla | Rol | Estado | Vp | Modo | Archivo | Estado | Cómo tomarla |
|---|---|---|---|---|---|---|---|---|---|---|
| 23 | Portada pública con números de emergencia | 5.1 | `/` (`sitio.portada`) | Vecino | inicio | M | A | `docs/manual/img/roles/afectado/01-portada-emergencias.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 24 | Preguntas frecuentes | 5.1 | `/preguntas-frecuentes` (`sitio.preguntas-frecuentes`) | Vecino | pregunta abierta | M | C | `docs/manual/img/roles/vecino/02-preguntas-frecuentes.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 25 | Formulario de denuncia | 5.2 | `/denuncia` (React, `resources/js/publico/pages/Denuncia.tsx`) | Vecino | relleno ficticio | M | A | `docs/manual/img/roles/vecino/05`–`09` | **falta** (re-etiquetar) | Requiere `denuncia-en-react` **encendido**; con el interruptor apagado `/denuncia` redirige al formulario sin JavaScript |
| 26 | Mapa de la denuncia con pin | 5.2 | `/denuncia` (paso «Ubicación») | Vecino | pin puesto | M | C | `docs/manual/img/roles/vecino/07-denuncia-ubicacion-mapa.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 27 | Error «Revisa tu RUT, no parece válido…» | 5.2 | `/denuncia` | Vecino | validación | M | C | — | **falta** | RUT inválido en el formulario |
| 28 | Denuncia sin JavaScript | 5.2 | `/denuncia/sin-javascript` (`denuncia.sin-js`) | Vecino | formulario | M | C | — | **falta** | Ruta existe en `origin/develop`; en `:8071` local responde 200 incluso en la versión vieja |
| 29 | Botón «Emergencia» con su confirmación | 5.2 | `/denuncia/emergencia` (`denuncia.emergencia`) + `resources/js/publico/components/denuncia/Emergencia.tsx` | Vecino | paso de confirmar | M | C | — | **falta** | Ruta **nueva** en `origin/develop` (404 en `:8071` actual). Actualizar el checkout |
| 30 | «Aviso recibido» con folio [R2: con código y QR] | 5.3 | `/denuncia` → `Confirmacion.tsx` + `CodigoDeSeguimiento.tsx` | Vecino | recién enviado | M | A | `docs/manual/img/roles/vecino/10-aviso-recibido-folio.webp` | **parcial** | La foto actual es **sin** código ni QR (eso es R2). Repetir con `origin/develop`: el QR lo arma el servidor (`EnlaceDeConsulta`) |
| 31 | Comprobante impreso | 5.3 | `/denuncia` → `Confirmacion.tsx` (`window.print()` + `@media print` en `publico.css`) | Vecino | vista de impresión | E | C | — | **falta** | MCP `browser_emulate_media` con `media: "print"`; el generador del repo no tiene modo impresión |
| 32 | Consulta con folio y RUT | 5.4 | `/consultar` (`consulta`) | Vecino | formulario | M | C | `docs/manual/img/roles/vecino/12-consultar-folio-rut.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 33 | Consulta con código de seguimiento [R2] | 5.4 | `/consultar` con código (`CanalDeCodigoDeConsulta`, `app/Support/Publico/CodigoDeConsulta.php`) | Vecino | formulario | M | A | — | **falta** | Release 2; en `origin/develop` ya está (`resources/js/publico/components/denuncia/CodigoDeSeguimiento.tsx`) |
| 34 | Resultado «Aviso 2026-…» con línea de tiempo | 5.4 | `/consultar` (resultado) | Vecino | patrulla en camino | M | A | `docs/manual/img/roles/vecino/13-consultar-resultado.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 35 | «Recupera tu código de seguimiento» [R2] | 5.5 | `/consultar/recuperar` (`consulta.recuperar`) | Vecino | formulario y resultado | M | C | — | **falta** | Ruta nueva en `origin/develop` (404 local). **Ojo**: el canje responde 404 fuera de la ventana del código → hay que sembrar una denuncia con código vigente |
| 36 | «¿Conseguiste un dato más?» | 5.6 | `/consultar` (POST `consulta.dato`) | Vecino | agregado | M | C | `docs/manual/img/roles/vecino/14-agregar-dato.webp` + `15-dato-agregado.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 37 | Correo «Tu aviso 2026-…: <estado>» | 5.6 | `app/Mail/AvisoAlVecino.php` + `resources/views/emails/vecino/aviso.blade.php` | Vecino | correo de demo | E | C | — | **falta** | Capturar el correo renderizado (Mailpit o `MAIL_MAILER=log`). **Requiere buzón real** |
| 38 | App del vecino: inicio | 5.7 | `/vecino` (`vecino.inicio`, `resources/js/vecino/pages/Inicio.tsx`) | Vecino | sin avisos | M | C | `docs/manual/img/roles/vecino/16-app-inicio.webp` | **falta** (re-etiquetar) | Requiere `pwa-del-vecino` **encendido** |
| 39 | App del vecino: «Mis avisos» | 5.7 | `/vecino/avisos` (`vecino.avisos`) | Vecino | con un aviso | M | C | `docs/manual/img/roles/vecino/20-mis-avisos.webp` | **falta** (re-etiquetar) | Ídem |
| 40 | App del vecino: detalle del aviso | 5.7 | `/vecino/avisos/{folio}` (`vecino.avisos.mostrar`) | Vecino | patrulla en camino | M | A | `docs/manual/img/roles/vecino/18-detalle-en-camino.webp` | **falta** (re-etiquetar) | Ídem |
| 41 | App del vecino: «Ajustes» con avisos y sonido | 5.7 | `/vecino/ajustes` (`vecino.ajustes`, `pages/Ajustes.tsx`) | Vecino | activados | M | C | (parcial: `vecino/19-sonido-activado.webp` es el detalle, no los ajustes) | **parcial** | Repetir en la pantalla de Ajustes |
| 42 | App del vecino: «¿Se resolvió tu aviso?» | 5.7 | `/vecino/avisos/{folio}/cierre` (`vecino.cierre`) | Vecino | formulario | M | C | `docs/manual/img/roles/vecino/23-responder-pregunta.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 43 | App del vecino: «Olvidar este teléfono» | 5.7 | `/vecino/ajustes` → diálogo (POST `vecino.olvidar`) | Vecino | diálogo | M | C | — | **falta** | Abrir el diálogo de «Olvidar este teléfono» en Ajustes |
| 44 | Enlace de ubicación «Compartir mi ubicación» | 5.8 | `/ubicacion/{token}` (`ubicacion.solicitar`) | Afectado | inicial | M | C | `docs/manual/img/roles/afectado/02-enlace-ubicacion.webp` | **falta** (re-etiquetar) | El token lo siembra `demo:preparar-contexto` (marcador `{UBICACION}` en el manifiesto) |
| 45 | «Ubicación recibida» | 5.8 | `/ubicacion/gracias` (`ubicacion.gracias`) | Afectado | final | M | C | `docs/manual/img/roles/afectado/03-ubicacion-recibida.webp` | **falta** (re-etiquetar) | Re-etiquetar |

### 4.5 Sección 6 — La sala de operaciones (n.º 46-65)

| N.º | Captura | Página | Ruta / pantalla | Rol | Estado | Vp | Modo | Archivo | Estado | Cómo tomarla |
|---|---|---|---|---|---|---|---|---|---|---|
| 46 | Sala: barra superior «En vivo» | 6.1 | `/consola/sala` (`consola.sala`, Inertia+React) | Operador | con contadores | E | A | `docs/manual/img/roles/operador/19-sala-en-vivo.webp` (escena `sala-cargada`) | **falta** (re-etiquetar; sale dos veces en el manual) | Re-etiquetar a `captura-46.webp` |
| 47 | Sala: «Cola» con avisos por confirmar | 6.2 | `/consola/sala`, pestaña «Por confirmar» | Operador | un aviso nuevo | E | A | `docs/manual/img/roles/operador/03-sala-de-operaciones.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 48 | Sala: motivo de descarte | 6.2 | `/consola/sala` → diálogo «Descartar el aviso» (POST `consola.sala.descartar`) | Operador | diálogo | E | C | `docs/manual/img/roles/operador/06-descartar-el-aviso.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 49 | Ficha del incidente con protocolo | 6.3 | `/consola/sala` → ficha (GET `consola.sala.ficha`) | Operador | abierta | E | A | `docs/manual/img/roles/operador/05-ficha-del-incidente.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 50 | Diálogo «Asignar patrulla» con sugerida | 6.4 | `/consola/sala` (GET `consola.sala.patrullas`) | Operador | patrullas disponibles | E | A | `docs/manual/img/roles/operador/07-asignar-patrulla-sugerida.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 51 | Tarjeta «En cola de P-02 (2.º)» | 6.4 | `/consola/sala` (POST `consola.sala.encolar`) | Operador | encolado | E | C | `docs/manual/img/roles/operador/09-en-cola-de-patrulla.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 52 | Modal «Registrar incidente» (ModalDeRegistro) [R2] | 6.5 | `/consola/sala` → `resources/js/consola/components/sala/ModalDeRegistro.tsx` (POST `consola.sala.registrar`) | Operador | vacío, canal «Llamada telefónica» | E | A | — | **falta** | El componente **ya está en `origin/develop`**; falta la captura. Es el botón rojo «Registrar» de `BarraDeSala.tsx` |
| 53 | Modal con calle sugerida y mapa «Marcar en el mapa» [R2] | 6.5 | ModalDeRegistro + GET `sala.registro.calles` + `resources/views/filament/forms/punto-en-el-mapa.blade.php` | Operador | calle elegida | E | C | — | **falta** | Igual que 52, escribiendo la calle |
| 54 | Modal con error «Revisa los campos marcados…» [R2] | 6.5 | ModalDeRegistro (validación) | Operador | validación | E | C | — | **falta** | Enviar vacío |
| 55 | Modal «Registrar incidente» en teléfono [R2] | 6.5 | ModalDeRegistro en viewport 412×915 | Operador | abierto | M | C | — | **falta** | Ídem 52 con `dispositivo: "telefono"` |
| 56 | Diálogo «Resolver el incidente» con plantilla | 6.6 | `/consola/sala` → resolver (POST `consola.sala.resolver`) + GET `consola.sala.plantillas_cierre` | Operador | plantilla cargada | E | C | — | **falta** | La ruta de plantillas es nueva en `origin/develop` |
| 57 | Atajos de teclado «?» | 6.7 | `/consola/sala` (ayuda de atajos) | Operador | abierto | E | C | — | **falta** | Tecla `?` en la sala |
| 58 | Mapa de la sala: «En vivo» | 6.7 | `/consola/sala/mapa` (`consola.sala.mapa`) y la capa del mapa dentro de `/consola/sala` | Operador | móviles e incidentes | E | A | `docs/manual/img/roles/operador/24-ventana-del-mapa.webp`, `19-sala-en-vivo.webp`, `supervisor/05`, `06` | **falta** (re-etiquetar) | Re-etiquetar |
| 59 | Alertas «Por vencer» y «Vencido» | 6.8 | `/consola/sala` (panel de alertas) + `app/Filament/Widgets/AlertasDeLaSala.php` | Operador | ambas | E | A | (parcial: `supervisor/02-sala-del-supervisor.webp` sale «Por vencer» y «Al abrir», no «Vencido») | **parcial** | Repetir con un incidente ya vencido (plazo forzado en la siembra) |
| 60 | Franja roja «⚠ PÁNICO» | 6.8 | `/consola/sala` (franja de pánico) | Operador | activa | E | A | `docs/manual/img/roles/operador/12-franja-de-panico.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 61 | Aviso de territorio «salió de la comuna» | 6.8 | `/consola/sala` (aviso de zona) | Operador | activo | E | C | `docs/manual/img/roles/operador/13-aviso-de-territorio.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 62 | Franja ámbar «otra persona se adelantó» | 6.8 | `/consola/sala` (aviso ámbar de reasignación) | Operador | visible | E | C | `docs/manual/img/roles/operador/10-otra-persona-se-adelanto.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 63 | Nota de traspaso publicada | 6.9 | `/consola/sala` → POST `consola.sala.novedades` (ruta nueva en `origin/develop`) | Operador | publicada | E | C | `docs/manual/img/roles/operador/17-nota-de-traspaso.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 64 | «Mi turno» | 6.9 | `/consola/mi-turno` (`consola.mi_turno`) | Operador | con datos de demo | E | C | `docs/manual/img/roles/operador/18-mi-turno.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 65 | Muro | 6.9 | `/consola/muro` (`consola.muro`) | Operador | pantalla grande | E | O | `docs/manual/img/roles/supervisor/07-vista-muro.webp` (tema **claro**) | **parcial** | Repetir en tema **oscuro** (el manual lo pide) y a pantalla grande |

### 4.6 Sección 7 — Telefonía 1511 (n.º 66-75) — **release 3 / F5b / 3b, fuera de `origin/develop`**

| N.º | Captura | Página | Ruta / pantalla | Rol | Estado | Vp | Modo | Archivo | Estado | Cómo tomarla |
|---|---|---|---|---|---|---|---|---|---|---|
| 66 | Franja «Sonando · Llamada entrante al 1511» (BarraLlamadaEntrante) [R3/3b] | 7.2 | `/consola/sala` → `resources/js/consola/components/sala/BarraLlamadaEntrante.tsx` (**sólo en `~/ai-worktrees/seg-telefonia`**) | Operador | timbrando | E | A | — | **falta** | **Requiere sesión real (laboratorio)**: worktree `seg-telefonia` + contenedor `asterisk-1511` + `php artisan telefonia:simular` |
| 67 | Franja con botón «Registrar desde esta llamada» [R3] | 7.2 | BarraLlamadaEntrante | Operador | timbrando | E | C | — | **falta** | Ídem 66 |
| 68 | Franja de llamada en teléfono [R3] | 7.2 | BarraLlamadaEntrante en viewport 412×915 | Operador | timbrando | M | C | — | **falta** | Ídem 66 |
| 69 | Columna «Llamadas del 1511» con una llamada contestada [R3/3b] | 7.3 | `/consola/sala` → `TarjetaLlamada1511.tsx` (columna en `Tablero.tsx`) | Operador | lista con 2 llamadas | E | A | `~/ai-worktrees/_capturas/f5b-r8/escritorio-claro.png` y `-oscuro.png` (muestran la columna con 1 llamada «Contestada» y su transcripción) | **parcial** | Material utilizable; falta la versión con **2** llamadas y la de modo laboratorio |
| 70 | Llamadas previas del mismo número desplegadas [R3] | 7.3 | `TarjetaLlamada1511.tsx` (desplegable) | Operador | desplegado | E | C | — | **falta** | Ídem 66 |
| 71 | Modal de registro abierto desde la llamada, canal «Llamada» [R3] | 7.4 | ModalDeRegistro con canal precargado «Llamada» | Operador | teléfono precargado | E | C | — | **falta** | Ídem 66 |
| 72 | Transcripción en vivo dentro de la tarjeta [F5b] | 7.5 | `TarjetaLlamada1511.tsx` (texto de la transcripción) | Operador | texto fluyendo | E | A | `~/ai-worktrees/_capturas/f5b/escritorio-{claro,oscuro}.png`, `f5b-r8/escritorio-{claro,oscuro}.png`, `movil-{claro,oscuro}.png` | **falta** (re-etiquetar; el material ya está) | Convertir a WebP y re-etiquetar; el manual por ahora lo omite (PENDIENTES §1) |
| 73 | Botón «Ir a lo último» y borde del recuadro [F5b] | 7.5 | TarjetaLlamada1511 (botón de salto al final) | Operador | desplazado | E | C | — | **falta** | En las capturas F5b **no** se ve el botón: hay que desplazarlo a propósito |
| 74 | Columna del 1511 ensanchada con transcripción [F5b] | 7.5 | Tablero de la sala con la columna ensanchada | Operador | transcripción activa | E | C | `~/ai-worktrees/_capturas/f5b-r8/extra-escritorio-claro-scroll.png` / `-oscuro.png` / `extra-movil-*` | **falta** (re-etiquetar) | Re-etiquetar |
| 75 | Llamada de prueba marcada (modo laboratorio) [3b] | 7.6 | `app/Console/Commands/SimularLlamadaTelefonica.php` (**sólo en `seg-telefonia`**) | Informática | llamada de prueba | E | C | — | **falta** | **Requiere sesión real (laboratorio)**: `php artisan telefonia:simular` con el Asterisk de lab |

### 4.7 Sección 8 — La app de terreno (n.º 76-90)

| N.º | Captura | Página | Ruta / pantalla | Rol | Estado | Vp | Modo | Archivo | Estado | Cómo tomarla |
|---|---|---|---|---|---|---|---|---|---|---|
| 76 | «Ingresa a tu turno» | 8.1 | APK · `resources/app-terreno/ui/Terreno.tsx` | Patrullero | vacío | M | A | `docs/manual/img/roles/patrullero/02-ingresa-a-tu-turno.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 77 | «Para empezar» con tres tarjetas | 8.1 | APK · `Terreno.tsx` | Patrullero | primera vez | M | C | `docs/manual/img/roles/patrullero/04-para-empezar.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 78 | «No tienes un turno abierto» | 8.1 | APK · `Terreno.tsx` | Patrullero | sin turno | M | C | `docs/manual/img/roles/patrullero/03-sin-turno-abierto.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 79 | Pantalla del turno | 8.1 | APK · `Terreno.tsx` | Patrullero | turno abierto | M | A | `docs/manual/img/roles/patrullero/01-pantalla-del-turno.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 80 | Checklist de salida | 8.2 | APK · `ChecklistDeSalida.tsx` | Patrullero | con ítems | M | C | `docs/manual/img/roles/patrullero/05-checklist-marcado.webp`, `06-checklist-registrado.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 81 | Ronda «En curso» | 8.2 | APK · ronda (`Ronda.tsx`) | Patrullero | iniciada | M | C | `docs/manual/img/roles/patrullero/08-ronda-en-curso.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 82 | Incidente asignado con «Aceptar incidente» | 8.3 | APK · `Terreno.tsx` (incidente asignado) | Patrullero | recién llegado | M | A | `docs/manual/img/roles/patrullero/09-incidente-asignado.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 83 | «Cómo llegar» con distancia | 8.3 | APK · `CroquisDelDestino.tsx` | Patrullero | asignado | M | C | `docs/manual/img/roles/patrullero/35-croquis-y-distancia.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 84 | Resolver con desenlace y foto | 8.3 | APK · resolver («Qué pasó» + foto) | Patrullero | formulario | M | C | `docs/manual/img/roles/patrullero/11-como-termino.webp`, `12-que-paso-y-foto.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 85 | Botón «PÁNICO» armado | 8.4 | APK · `BotonDePanico.tsx` | Patrullero | «¿SEGURO? TOCA DE NUEVO» | M | A | `docs/manual/img/roles/patrullero/16-boton-panico.webp` | **falta** (re-etiquetar) | La foto actual es el botón en reposo: falta el estado armado (2 toques) |
| 86 | Registrar procedimiento con pasos | 8.5 | APK · `Procedimiento.tsx` / `PasoProcedimiento` | Patrullero | en curso | M | C | `docs/manual/img/roles/patrullero/19-procedimiento-pasos.webp`, `20-procedimiento-pasos-cumplidos.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 87 | Cursar una infracción | 8.5 | APK · diálogo de infracción | Patrullero | confirmación | M | C | `docs/manual/img/roles/patrullero/24-infraccion-confirmar.webp`, `25-infraccion-cursada.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 88 | «Grabando · esta intervención queda registrada» | 8.6 | APK · grabación (API `AudioController`) | Patrullero | grabando | M | C | `docs/manual/img/roles/patrullero/28-grabando-aviso-tapado.webp` | **falta** (re-etiquetar) | Requiere `grabacion-de-terreno` **encendido** (apagado en producción) |
| 89 | «1 acción esperando señal» | 8.7 | APK · `ColaPendiente.tsx` | Patrullero | sin señal | M | C | `docs/manual/img/roles/patrullero/46-panico-en-cola-sin-senal.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 90 | Cerrar el turno con odómetro y foto | 8.8 | APK · `CierreDeTurnoOdometro.tsx` | Patrullero | formulario | M | C | `docs/manual/img/roles/patrullero/32-cerrar-turno-odometro.webp`, `33-foto-del-tablero-lista.webp`, `34-turno-cerrado.webp` | **falta** (re-etiquetar) | Re-etiquetar |

### 4.8 Secciones 9 y 10 — El panel de gestión y jefatura (n.º 91-109)

| N.º | Captura | Página | Ruta / pantalla | Rol | Estado | Vp | Modo | Archivo | Estado | Cómo tomarla |
|---|---|---|---|---|---|---|---|---|---|---|
| 91 | Panel: «Turnos» → «Nuevo» | 9.1 | `/admin/turnos/create` (`filament.admin.resources.turnos.create`) | Operador | formulario | E | C | `docs/manual/img/roles/operador/04-abrir-turno.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 92 | Panel: lista de incidentes con pestañas | 9.2 | `/admin/incidentes` (`filament.admin.resources.incidentes.index`) | Operador | con filtros | E | A | `docs/manual/img/roles/jefatura/23-incidentes-captura-de-camara.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 93 | Panel: «Agrupar con otro incidente» y columna «Confianza» [R2] | 9.4 | `/admin/incidentes` → acción «Agrupar con» (`app/Filament/Resources/Incidentes/Tables/IncidentesTable.php`, `app/Enums/NivelDeConfianza.php`) | Supervisor | agrupado | E | C | — | **falta** | La acción existe en `origin/develop`; falta la captura |
| 94 | Panel con rol Gestión de riesgo [R2] | 9.4 | `/admin/incidentes` con `Roles::GESTION_RIESGO` (`app/Support/Roles.php:46`, `app/Support/Despacho/AlcanceDeIncidentes.php:70`) | Gestión de riesgo | solo emergencias | E | C | — | **falta** | Crear un usuario con el rol `gestion_riesgo` (no está en `DemoContexto`) y entrar con él |
| 95 | Panel: móviles con «Señal» | 9.5 | `/admin/vehiculos` (`filament.admin.resources.vehiculos.index`) | Operador | lista | E | C | `docs/manual/img/roles/administrador/08-moviles.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 96 | Panel: «Cancelar el incidente» | 9.6 | `/consola/sala` (POST `consola.sala.cancelar`) | Supervisor | diálogo | E | C | `docs/manual/img/roles/supervisor/03-cancelar-el-incidente.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 97 | Panel: «Respuestas de vecinos» | 9.6 | `/admin/respuestas-del-vecino` | Supervisor | lista y lectura | E | C | `docs/manual/img/roles/jefatura/04-respuestas-de-vecinos.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 98 | Panel: «Cronología de audio» | 9.6 | `/admin/incidentes/{id}` → widget `app/Filament/Widgets/CronologiaDeAudio.php` | Supervisor | con retención | E | C | `docs/manual/img/roles/supervisor/10-cronologia-de-audio.webp`, `jefatura/13` | **falta** (re-etiquetar) | Re-etiquetar |
| 99 | Panel: «Ver original (queda registrado)» | 9.6 | `/admin/incidentes/{id}` → diálogo de la foto (`app/Filament/Acciones/AccionVerFoto.php`) | Supervisor | diálogo | E | C | `docs/manual/img/roles/jefatura/15-ver-original-motivo.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 100 | Reproducción de un incidente cerrado | 9.6 | `/consola/sala/incidentes/{id}/reproduccion` (`consola.sala.reproduccion`) | Supervisor | en pausa | E | C | `docs/manual/img/roles/supervisor/08-reproduccion.webp`, `jefatura/12-reproduccion.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 101 | «Solicitudes ARCOP» con plazos | 9.7 | `/admin/solicitudes-arcop` (`filament.admin.resources.solicitudes-arcop.index`, del paquete `laravel-muni-ui`) | Supervisor | lista | E | C | — | **falta** | La ruta existe en el `route:list`; falta la captura |
| 102 | Resolver ARCOP con fundamento | 9.7 | `/admin/solicitudes-arcop/{id}` (editar/resolver) | Supervisor | diálogo | E | C | — | **falta** | Ídem 101 |
| 103 | Tipos de incidente: «SLA propio y protocolo» | 9.8 | `/admin/tipos-incidente` → editar (`TipoIncidenteResource`, `sla_sin_atender_min` + `protocolo`) | Supervisor | abierto | E | C | `docs/manual/img/roles/administrador/07-sla-propio-y-protocolo.webp`, `supervisor/09` | **falta** (re-etiquetar) | Re-etiquetar |
| 104 | Plantillas de cierre | 9.8 | `/admin/plantillas-cierre` (`PlantillaCierreResource`) | Jefatura | formulario | E | C | `docs/manual/img/roles/jefatura/16-plantillas-de-cierre.webp`, `17-crear-plantilla.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 105 | Escritorio del panel | 10.1 | `/admin` (`filament.admin.pages.dashboard`) | Jefatura | con tarjetas | E | A | `docs/manual/img/roles/jefatura/03-escritorio.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 106 | Reporte de operación con «Descargar histórico (CSV)» | 10.2 | `/admin/reporte-operacion` (export: `/admin/reporte-operacion/exportar`) | Jefatura | con datos | E | C | `docs/manual/img/roles/jefatura/06-reporte-de-operacion.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 107 | Tendencias | 10.2 | `/admin/reporte-tendencias` (`ReporteTendencias`) | Jefatura | con comparación | E | C | `docs/manual/img/roles/jefatura/07-tendencias-por-tipo.webp`, `08` | **falta** (re-etiquetar) | Re-etiquetar |
| 108 | Tablero de gestión | 10.2 | `/admin/tablero-de-gestion` (`TableroDeGestion`) | Jefatura | con datos | E | C | `docs/manual/img/roles/jefatura/09-tablero-de-gestion.webp`, `10` | **falta** (re-etiquetar) | Re-etiquetar |
| 109 | Entregar copia del audio | 10.3 | `app/Http/Controllers/AudioPrivadoController.php` (rutas `audios.ver`, `audios.descargar`) | Jefatura | diálogo | E | C | — | **falta** | No hay pantalla de entrega en el panel (sólo descarga): hay que revisar si el «diálogo» existe o hay que tomarlo como pantalla de descarga |

### 4.9 Secciones 11, 12 y 13 (n.º 110-120)

| N.º | Captura | Página | Ruta / pantalla | Rol | Estado | Vp | Modo | Archivo | Estado | Cómo tomarla |
|---|---|---|---|---|---|---|---|---|---|---|
| 110 | Usuarios: «Nuevo» con roles | 11.1 | `/admin/usuarios/create` (`filament.admin.resources.usuarios.create`) | Administrador | formulario | E | C | `docs/manual/img/roles/administrador/04-crear-usuario.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 111 | Roles y permisos | 11.1 | `/admin/shield/roles` (**no** `/admin/roles`: así lo confirma el `route:list`) | Administrador | un rol abierto | E | C | `docs/manual/img/roles/administrador/02-roles.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 112 | «Revocar acceso de terreno» | 11.2 | `/admin/usuarios` → diálogo (`app/Support/Acceso/RestablecimientoDeSegundoFactor.php`, `Resources/UserResource.php`) | Administrador | diálogo | E | C | `docs/manual/img/roles/administrador/14-revocar-acceso-de-terreno.webp`, `15`, `16` | **falta** (re-etiquetar) | Re-etiquetar |
| 113 | «Restablecer segundo factor» [R2] | 11.2 | `/admin/usuarios` → acción de restablecer (`app/Support/Acceso/RestablecimientoDeSegundoFactor.php`, `app/Notifications/Seguridad/SegundoFactorRestablecido.php`) | Administrador | diálogo | E | C | — | **falta** | La función **ya está en `origin/develop`**; falta la captura |
| 114 | Auditoría | 11.3 | `/admin/auditoria` (`ActivityResource`, slug `auditoria`) | Administrador | con filtro | E | C | `docs/manual/img/roles/administrador/17-auditoria.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 115 | Salud del sistema en verde | 11.4 | `/admin/salud-del-sistema` (`SaludDelSistema`) | Administrador | todo verde | E | C | — | **falta** | La foto actual (`administrador/19`) sale con «Tareas programadas» en **Mal** y «Correo» en **Atención**: falta el estado todo verde. Requiere cola/scheduler/correo sanos. **Requiere entorno real** |
| 116 | Salud del sistema con una fila en rojo | 11.4 | `/admin/salud-del-sistema` | Administrador | alerta | E | C | `docs/manual/img/roles/administrador/19-salud-del-sistema.webp` | **falta** (re-etiquetar) | Re-etiquetar |
| 117 | Interruptores del sistema y teléfono de emergencia | 11.5 | `/admin/interruptores-del-sistema` (`InterruptoresDelSistema`) | Administrador | lista | E | C | — | **falta** | La página existe (`route:list` la confirma); falta la captura |
| 118 | Tours de ayuda | 11.6 | `/admin/onboarding-tours` (`OnboardingTourResource`) | Administrador | lista | E | C | — | **falta** | La página existe; falta la captura |
| 119 | Pie del sitio público con el texto legal corregido | 13.3 | `/` → `resources/views/components/sitio/pie.blade.php:23` | Vecino | pie visible | M | C | — | **falta** | **Bloqueado por texto**: el pie dice «se tratan según la Ley 21.719». Hay que corregirlo primero (`textos-ley-a-corregir.md`) y después capturar |
| 120 | Correo de escalamiento «Aviso sin atender» | 12.1 | `app/Notifications/Avisos/AvisoDelCad.php` (`->comoEscalamiento()`) + `php artisan avisos:escalar` | Operador | correo de demo | E | C | — | **falta** | Sembrar un incidente vencido, correr `avisos:escalar` y capturar el correo (Mailpit o `MAIL_MAILER=log`). **Requiere buzón real** |

## 5. Orden de ejecución sugerido

1. **Actualizar el checkout** a `origin/develop` (o crear un worktree con `develop`) y apuntar el stack ahí.
   Verificar que `http://localhost:8071/app-de-terreno`, `/denuncia/emergencia`, `/consultar/recuperar`,
   `/mfa.metodos` y `/vecino/avisos` ya no dan 404.
2. **Crear `img/`** en `/home/cesar/Dev/reports/muni/seguridad-manual/` (destino de `captura-N.webp`).
3. **Re-etiquetar las 71 capturas que ya existen**: copiar de `docs/manual/img/roles/**` a
   `img/captura-N.webp` (mismo orden de filas) y convertirlas a WebP si hace falta.
   Los pares «A» (ambos temas) necesitan la versión oscura, que el manifiesto no tiene para casi todas:
   añadir `tema: "oscuro"` al manifiesto y volver a correr el generador.
4. **Tomar las 49 que faltan** en este orden: lo público (23-45), la sala (46-65), el panel (91-118),
   la app de terreno (76-90), la instalación (1-16) y por último la telefonía (66-75, laboratorio).
5. **Sustituir los marcadores** `[CAPTURA: captura-N.webp — …]` del borrador por
   `![Leyenda](img/captura-N.webp)`.
6. **Corregir el pie legal** (n.º 119) antes de esa captura.

## 6. Comprobaciones hechas (evidencia)

- `git fetch origin` + `git log --oneline -1 origin/develop` → `db02ff71` (PR #417).
- `git rev-list --count HEAD..origin/develop` → **1656**: el checkout local está atrasado.
- `git ls-tree -r --name-only origin/develop -- routes/` → todas las rutas citadas existen
  (`web.php`, `sitio.php`, `vecino/*.php`, `consola.php`, `consola/*.php`, `denuncia-pwa.php`, `consola-pwa.php`).
- `git ls-tree -r --name-only origin/develop -- app/Filament/` → 21+ páginas y recursos; slugs confirmados.
- `php artisan route:list --json` contra el contenedor que sirve `:8071` → slugs exactos del panel
  (`/admin/shield/roles`, `/admin/solicitudes-arcop`, `/admin/mantenciones-vehiculo/mantencion-vehiculos`,
  `/admin/tipo-procedimientos`, `/admin/item-inventarios`, `/admin/carga-combustibles`, `/admin/auditoria`).
- `curl` sobre 40 rutas del entorno local → las que devuelven 404 son las **nuevas de `origin/develop`**
  (`/app-de-terreno`, `/denuncia/emergencia`, `/mfa.metodos`, `/consultar/recuperar` — esta última por diseño:
  el canje sólo existe dentro de la ventana del código) y dos slugs mal adivinados (`/admin/roles`,
  `/admin/inventarios`), que ya están corregidos en la tabla.
- `git grep` en `origin/develop` → `BarraLlamadaEntrante.tsx`, `TarjetaLlamada1511.tsx`,
  `SimularLlamadaTelefonica.php` **no existen** en `develop`; sí en `~/ai-worktrees/seg-telefonia`.
- `git grep` en `~/ai-worktrees/seg-e2e-develop` → release 2 (columna «Confianza», «Agrupar con»,
  `RestablecimientoDeSegundoFactor`, `CodigoDeConsulta`).
- `git grep` en `muni/dispositivos-graneros` → `routes/web.php` declara `/instalar` (GET formulario,
  POST verificar) y `resources/views/instalar/pagina.blade.php` tiene los textos «Tu código sirve: descarga la app»,
  «No pudimos verificar el código.», «Código de inscripción», «Verificar código», «Versión», «Tamaño».
- `git show origin/develop:database/seeders/DemoContexto.php` → cuentas `@seguridad.test`;
  `database/factories/UserFactory.php` → contraseña `password`.
- `git show origin/develop:docs/manual/capturas.manifiesto.json` → 174 entradas, todas con archivo correspondiente
  en `docs/manual/img/roles/`.
