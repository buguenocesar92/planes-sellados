# GUÍA DE CAPTURAS — Manual oficial Seguridad Graneros

> Guía operativa para el agente que va a tomar las capturas de pantalla del manual
> `/home/cesar/Dev/reports/muni/seguridad-manual/manual-seguridad-graneros.md`.
> El manual tiene **118 líneas de marcador** `[CAPTURA: captura-N.webp — …]` que
> apuntan a **117 imágenes distintas**: la numeración va de 1 a 120, el número 75
> no existe y `captura-46.webp` se usa dos veces.
>
> Todo lo que está aquí está **verificado en vivo** contra el código de
> `origin/develop` (commit `b398cc00`) en un entorno local con datos ficticios.
> Las citas `archivo:línea` son del worktree `/home/cesar/ai-worktrees/seg-demo-capturas`.

---

## 0. Resumen en 30 segundos

| Dato | Valor |
|---|---|
| URL base | `http://127.0.0.1:8099` |
| Login (todas las superficies) | `/login` |
| Contraseña de las cuentas demo | `demo-graneros-local-2026` |
| Worktree con el código | `/home/cesar/ai-worktrees/seg-demo-capturas` (commit `b398cc00`) |
| Base de datos | MariaDB 11 en el contenedor `seg-demo-db`, `127.0.0.1:3399`, base `seguridad_demo` |
| Donde van las imágenes finales | `/home/cesar/Dev/reports/muni/seguridad-manual/img/captura-N.webp` |
| Donde van las imágenes de prueba | `/home/cesar/Dev/reports/muni/seguridad-manual-pruebas/` (**nunca** en `img/`) |
| Cómo se inserta en el manual | `![Leyenda](img/captura-N.webp)` |

**El manual todavía no tiene imágenes**: sólo marcadores `[CAPTURA: …]`. Las imágenes
se guardan en `img/` y después se reemplaza cada marcador por la línea
`![…](img/captura-N.webp)`.

---

## 1. Levantar el entorno

### 1.1 Si el servidor ya está arriba

Comprobar:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8099/login   # → 200
```

### 1.2 Si hay que levantarlo de nuevo

```bash
bash /home/cesar/Dev/reports/muni/seguridad-manual/arrancar-demo-local.sh
```

Ese script hace, en orden: contenedor MariaDB → `php artisan migrate --force` →
`php artisan db:seed --force` → `php artisan demo:preparar-contexto --interruptores
--escena=sala-cargada` → `php artisan feature modo-demostracion encendida` →
`php artisan serve --host=127.0.0.1 --port=8099`.

### 1.3 Por qué MariaDB y no SQLite

El esquema usa **columnas generadas con `IF()`**, que es de MySQL/MariaDB y no existe
en SQLite. La migración `database/migrations/2026_07_30_190001_agregar_indice_ronda_vigente_unico_a_rondas.php:34`
no tiene la rama por driver que sí tienen sus hermanas
(`database/migrations/2026_07_30_180432_agregar_indice_turno_abierto_unico.php:41`),
así que con SQLite la siembra revienta con
`SQLSTATE[HY000]: General error: 1 unknown function: IF()`.
**No se puede sembrar la población de demostración sobre SQLite.**

### 1.4 Variables de entorno del `.env` del worktree

`/home/cesar/ai-worktrees/seg-demo-capturas/.env` (no versionado). Lo que importa:

| Variable | Valor local | Por qué |
|---|---|---|
| `APP_ENV` | `local` | Sin esto no se siembran cuentas demo: `app/Support/CuentasDemo.php:43` |
| `DB_CONNECTION` | `mariadb` | Ver 1.3 |
| `DB_HOST` / `DB_PORT` | `127.0.0.1` / `3399` | MariaDB del contenedor `seg-demo-db` |
| `DB_DATABASE` / `DB_USERNAME` / `DB_PASSWORD` | `seguridad_demo` / `sistema` / `sistema` | — |
| `DEMO_USER_PASSWORD` | `demo-graneros-local-2026` | La contraseña de las 5 cuentas demo. Sin valor por defecto: `app/Support/CuentasDemo.php:92-105` aborta el seeder |
| `MFA_ENABLED` | `false` | **Imprescindible**: sin esto el login rebota en `/verificar-mfa` y no hay sesión de captura. Interruptor maestro en `config/muni-mfa.php:26` |
| `CACHE_STORE` / `SESSION_DRIVER` | `database` | Sin Redis local |
| `QUEUE_CONNECTION` | `sync` | Sin Redis local |
| `APP_URL` | `http://127.0.0.1:8099` | Para `webauthn.rp_id` y enlaces firmados |

> **No existen** `MODO_DEMOSTRACION` ni `LLAVE_DEMO` como variables de entorno.
> El interruptor del modo demostración es la *feature* de Laravel Pennant
> `modo-demostracion`, que nace **apagada** en `config/features.php:124` y se enciende
> con `php artisan feature modo-demostracion encendida`
> (`app/Console/Commands/FeatureCommand.php:39`).

### 1.5 La doble llave del modo demostración

`app/Support/Demo/EntornoDeDemo.php:28-32` — hacen falta **las dos**:

1. entorno ∈ `local`, `testing`, `demo` (`EntornoDeDemo.php:19`);
2. interruptor `modo-demostracion` encendido.

Con cualquiera cerrada, las rutas de demo responden **404** (no 403):
`app/Http/Middleware/SoloModoDemostracion.php:24` y
`app/Http/Middleware/SoloConLaLlaveDeDemo.php:24`.

---

## 2. Cuentas de demostración y URL de entrada

Lista única en `app/Support/CuentasDemo.php:63-71` (la misma que consume el seeder
`database/seeders/RolesSeeder.php:343` y el comando `seguridad:cuentas-demo`).
**La contraseña es la misma para las cinco**: el valor de `DEMO_USER_PASSWORD`.

| Rol | Correo | Contraseña | Entra en | Notas |
|---|---|---|---|---|
| Administrador | `admin@seguridad.test` | `demo-graneros-local-2026` | `/admin` | Panel Filament. Es el único que puede presentar la demo en vivo |
| Operador | `operador@seguridad.test` | `demo-graneros-local-2026` | `/consola/sala` | Consola React: sala, mapa, registro de incidentes |
| Supervisor | `supervisor@seguridad.test` | `demo-graneros-local-2026` | `/consola/sala` | Igual que el operador, con permisos de reasignar/cancelar. También puede presentar la demo |
| Jefatura | `jefatura@seguridad.test` | `demo-graneros-local-2026` | `/admin` | Panel en modo lectura: tablero, reportes, mapa de calor |
| Patrullero | `patrullero@seguridad.test` | `demo-graneros-local-2026` | `/app-de-terreno` | Pantalla informativa. **El trabajo real es en el APK**, no en el navegador |

Destinos verificados en vivo (landing después del login) y su regla en el código:
`app/Models/User.php:278-291` (`homePath()`), `app/Models/User.php:251`
(`INICIO_DEL_PATRULLERO = '/app-de-terreno'`).

### 2.1 El vecino no tiene cuenta

`App\Support\CuentasDemo::cuentas()` **no incluye** al vecino: el vecino no entra con
correo y contraseña, sino con la **PWA del vecino** (`/vecino`) y, en modo demostración,
con un **pase firmado de un solo uso con 60 segundos de vida**
(`app/Support/Demo/PaseDelVecino.php:25-35`, ruta `routes/vecino/demo.php:20-28`).
Ese pase lo emite la vista de demostración del supervisor/administrador.

### 2.2 Superficies sin login (captura directa)

| Superficie | URL | Condición |
|---|---|---|
| Portada pública | `/` | siempre |
| Formulario de denuncia ciudadana | `/denuncia` | interruptor `denuncia-en-react` (lo enciende el seeder de demo) |
| PWA del vecino | `/vecino` | interruptor `pwa-del-vecino` (lo enciende el seeder de demo) |
| Pantalla del patrullero | `/app-de-terreno` | requiere sesión de patrullero |
| Vista de demostración | `/consola/demostracion` | administrador o supervisor + doble llave |

### 2.3 Entrar como vecino y como afectado

El seeder de demo deja los enlaces y la cookie del teléfono ficticio:

```bash
cd /home/cesar/ai-worktrees/seg-demo-capturas
php artisan demo:preparar-contexto --json
```

Devuelve, entre otras cosas:

- `vecino.enlace_magico` → `http://127.0.0.1:8099/vecino/enlace/<token>` — es el
  **enlace mágico** que «recibe el vecino». Al abrirlo queda el teléfono ficticio
  vinculado (cookie `vecino_dispositivo`, `Path=/vecino`), y desde ahí `/vecino`
  muestra **«Mis avisos»** con el caso principal ya en curso. Sirve para las capturas
  n.º 38-43 (app del vecino: inicio, mis avisos, detalle, ajustes, ¿se resolvió?,
  olvidar teléfono).
- `vecino.cookie.valor` — el valor de la cookie, por si hay que fijarla a mano.
- `ubicacion.enlace` → `http://127.0.0.1:8099/ubicacion/<token>` — el enlace que
  comparte **el afectado** (Luis Carrasco) para que la central ubique el lugar.
  Sirve para las capturas n.º 2-3 y 36.
- `caso_principal` → folio `2026-000123`, correo `marta.soto@seguridad.test`
  (RUT ficticio `41234567-3`), turno P-01. Es el caso que aparece en la sala.

El token del enlace mágico **vence** (60 minutos para el pase del vecino de demo;
el enlace mágico del seeder tiene su propia expiración). Si caducó, volver a correr
`demo:preparar-contexto --json` y usar el valor nuevo.

---

## 3. Tema claro / oscuro

Cada superficie tiene su propia clave en `localStorage`. **Verificado en vivo**:

| Superficie | Clave y valores | Efecto |
|---|---|---|
| **Consola React** (`/consola/*`) | `localStorage['consola.tema']` = `auto` \| `claro` \| `oscuro` | Pone `<html data-tema="…">`. Código: `resources/js/consola/lib/tema.ts:18-53`. Selector visible en la barra superior: «Automático / Claro / Oscuro» |
| **Panel Filament** (`/admin/*`) | `localStorage['filament:theme:mode']` = `light` \| `dark` | Pone `<html class="fi dark">`. Por defecto **Light** (`app/Providers/Filament/AdminPanelProvider.php:286`) |
| **Login** (`/login`) | `localStorage['acceso.tema']` = `claro` | `<html data-tema="oscuro">` por defecto; con `claro` pasa a tema claro (`resources/views/auth/layout.blade.php:2,14`) |
| **Sitio público / PWA del vecino** | — | Sólo siguen `prefers-color-scheme`; **no hay conmutador** |

### 3.1 Cómo forzarlo en Playwright

```js
// Contexto nuevo (recomendado: es lo que hace el generador del repo)
const ctx = await browser.newContext({ colorScheme: 'dark', reducedMotion: 'reduce' });
await ctx.addInitScript((oscuro) => {
  localStorage.setItem('filament:theme:mode', oscuro ? 'dark' : 'light'); // PANEL Filament
  localStorage.setItem('consola.tema',      oscuro ? 'oscuro' : 'claro'); // CONSOLA React
  localStorage.setItem('acceso.tema',       oscuro ? 'oscuro' : 'claro'); // LOGIN
  localStorage.setItem('admin_tour_seen',   'true');                      // quita el tour de bienvenida
}, oscuro);
```

> ⚠️ **Trampa comprobada**: `tools/demo/capturas-del-manual.mjs:493-497` escribe
> `localStorage['theme']`, y esa clave **no controla nada** en Filament 5. Medido:
> con `theme=dark` el `<html>` queda `class="fi"` y el fondo `rgb(248,245,236)`
> (claro); con `filament:theme:mode=dark` queda `class="fi dark"` y el fondo
> `rgb(8,20,24)` (oscuro). **Usar `filament:theme:mode`.**
>
> `emulateMedia({ colorScheme })` **no basta** para la consola ni para el panel:
> ninguna de las dos lee `prefers-color-scheme` cuando hay una preferencia guardada.

### 3.2 Alternativa: el conmutador de la propia UI

- Consola: radios «Automático / Claro / Oscuro» en la barra superior de la sala.
- Login: botón «Tema claro» al pie de la tarjeta.
- Panel: el conmutador de Filament (arriba a la derecha).

---

## 4. Viewport (escritorio / móvil)

Los tamaños **oficiales del manifiesto** (`docs/manual/capturas.manifiesto.json:8-20`):

| Dispositivo | Ancho × Alto | `deviceScaleFactor` | Extra |
|---|---|---|---|
| `escritorio` | **1440 × 900** | 1 | — |
| `telefono` | **412 × 915** | **2** | `isMobile: true`, `hasTouch: true` |

Los tamaños que usan las pruebas E2E del repo, si se prefiere esa convención:

- `escritorio` 1280 × 800 — `e2e/tests/panel-a11y-fase4.spec.ts:65`
- `movil` 390 × 844 — `e2e/tests/panel-a11y-fase4.spec.ts:66`, `e2e/tests/panel-vision-4-9.spec.ts:44`

### 4.1 Cómo cambiarlo con el MCP de Playwright

```js
await page.setViewportSize({ width: 1440, height: 900 });   // escritorio
await page.setViewportSize({ width: 412,  height: 915 });   // teléfono
```

El MCP expone esto como `browser_resize` con `width` y `height`.

**Aviso**: `browser_resize` **no** cambia el `deviceScaleFactor`. Para el 2× del
`telefono` hay que abrir un contexto nuevo (como hace
`tools/demo/capturas-del-manual.mjs:472-497`). Si sólo se usa el MCP, capturar a 1×:
se ve menos nítida pero el manual sigue siendo legible.

---

## 5. Tomar las capturas con el MCP de Playwright

### 5.1 Iniciar sesión (por rol)

```js
// 1. abrir el login
await page.goto('http://127.0.0.1:8099/login');

// 2. llenar el formulario (los ids están en resources/views/auth/ingresar.blade.php)
await page.locator('#email').fill('operador@seguridad.test');
await page.locator('#password').fill('demo-graneros-local-2026');
await page.locator('button[type=submit]').click();
```

En el MCP esto es `browser_navigate` + `browser_fill_form` + `browser_click`.

**Para cambiar de rol hay que cerrar la sesión.** La cookie de sesión es `HttpOnly`,
así que `document.cookie` no la puede borrar: usar

```js
await page.context().clearCookies();
```

o la UI (el panel tiene «Cerrar sesión»; el logout del sitio es `POST /logout`,
`routes/web.php:257`).

### 5.2 Preparar la pantalla antes de la foto

1. **Esperar el pintado.** La consola recarga por sondeo; para la foto final conviene
   esperar a que la sala se estabilice (el propio generador espera `data-mapa-quieto`
   y fuentes: `tools/demo/capturas-del-manual.mjs`, función `esperarPintado`).
2. **Cerrar los modales que tapan la pantalla.** En `/admin` aparece el tour
   «Bienvenido/a al Panel de Control» (se calla con `admin_tour_seen`). En
   `/consola/sala` aparece un aviso emergente («Hay N vencidos…») que se cierra con el
   botón «Cerrar» (`aria-label="Cerrar el resumen"`).
3. **Sin cursor.** En el MCP, `browser_take_screenshot` no dibuja el puntero del sistema;
   el cursor del CSS (`cursor: pointer`) sí aparece si se pasa el mouse encima.
4. **Sin datos reales.** Todo lo que hay en la base local es de la población de
   demostración: el elenco ficticio (Marta Soto, Camila Fuentes, Rodrigo Álvarez…) y
   folios `2026-0001xx` con la marca `[DEMO]`.

### 5.3 Guardar la foto

```js
await page.screenshot({ path: '/ruta/absoluta/captura-N.png', scale: 'css', type: 'png' });
```

Con el MCP: `browser_take_screenshot` acepta un `filename` **absoluto** y un `scale`
(`css` = píxeles CSS, `device` = píxeles del dispositivo, x2). Guardar siempre en
`/home/cesar/Dev/reports/muni/seguridad-manual-pruebas/` mientras se está probando.

### 5.4 Recortes

El manifiesto admite `recorte` (un selector CSS) para capturar sólo una parte:
`{ "recorte": ".card" }` en la entrada `roles/administrador/01-acceso-al-sistema`.
Equivalente en Playwright: `page.locator('.card').screenshot({...})`.

---

## 6. Convertir a WebP

El manual usa `.webp`. En esta máquina está instalado `cwebp` (`/usr/bin/cwebp`), que
es el que usa el propio repo (`tools/demo/capturas-del-manual.mjs:523-533`).

```bash
cwebp -quiet -q 88 -m 6 entrada.png -o salida.webp
```

- `-q 88` es la calidad que usa el repo.
- Sin `cwebp` sirve `magick entrada.png -quality 88 salida.webp` o
  `ffmpeg -i entrada.png -c:v libwebp -quality 88 salida.webp`.
- Para comprobar el formato: `file salida.webp` → `Web/P image`.

---

## 7. Insertar la imagen en el manual

1. Copiar la imagen final a `/home/cesar/Dev/reports/muni/seguridad-manual/img/`
   con el nombre exacto del marcador: `captura-N.webp`
   (el marcador dice `captura-46.webp`, luego el archivo es `img/captura-46.webp`).
2. En `manual-seguridad-graneros.md`, reemplazar la línea del marcador

   ```
   [CAPTURA: captura-46.webp — barra superior «En vivo» de la sala con contadores]
   ```

   por

   ```markdown
   ![Barra superior «En vivo» de la sala con contadores](img/captura-46.webp)
   ```

   La carpeta `img/` es **relativa al `.md`**, porque el manual vive en
   `/home/cesar/Dev/reports/muni/seguridad-manual/`.
3. El texto entre `[CAPTURA: … — …]` es la **leyenda**: reutilizarla como texto
   alternativo de la imagen (texto entre `[` y `]`, sin la parte del archivo).
4. **La numeración no es corrida**: existen 117 nombres para 118 marcadores, porque
   `captura-46.webp` aparece dos veces y **el número 75 no se usa**. No «rellenar»
   el 75 ni renumerar: usar exactamente el nombre que dice el marcador.
5. **No borrar el marcador** hasta que la imagen esté verificada: si la imagen falla
   o se regenera, el marcador sigue diciendo qué falta.

Comprobación rápida de que no queda ningún marcador sin resolver:

```bash
grep -n "CAPTURA" /home/cesar/Dev/reports/muni/seguridad-manual/manual-seguridad-graneros.md
```

Y de que todas las rutas citadas existen:

```bash
cd /home/cesar/Dev/reports/muni/seguridad-manual && grep -o 'img/captura-[0-9]*\.webp' manual-seguridad-graneros.md | sort -u | while read f; do [ -f "$f" ] || echo "FALTA $f"; done
```

---

## 8. Fuentes canónicas (no inventar datos)

| Qué | Dónde | Qué hay |
|---|---|---|
| **Lista de las 120 capturas que pide el manual** | `/home/cesar/Dev/reports/muni/seguridad-manual-prep/capturas-necesarias.md` | Tabla con n.º, pantalla, rol, estado, dispositivo (E/M), tema (C/O/A) y sección del índice. **Es el pedido** |
| **Estado del avance al 5-dic-2026** | `/home/cesar/Dev/reports/muni/seguridad-manual/capturas-estado-5dic.md` | Qué hay listo, qué falta, y los bloqueos |
| **Manifiesto de capturas (174 entradas)** | `docs/manual/capturas.manifiesto.json` en el worktree | Actor, escena, pasos de Playwright, viewport, tema, recorte, texto alternativo de cada imagen |
| **Generador de capturas del repo** | `tools/demo/capturas-del-manual.mjs` + `tools/demo/capturas-manifiesto.mjs` | Toma las 174 capturas con Playwright y las guarda en `docs/manual/img/roles/**.webp` |
| **Imágenes ya existentes** | `docs/manual/img/roles/**/*.webp` del worktree | **171** WebP (21 administrador, 3 afectado, 25 jefatura, 31 operador, 48 patrullero, 16 supervisor, 27 vecino). Son la fuente canónica: **no hay que recapturar lo que ya existe, hay que re-etiquetar y recortar** |
| **Escenas de siembra** | `database/seeders/DemoContexto.php` (`ESCENAS`), `app/Console/Commands/DemoPrepararContexto.php:65-71` | `apertura`, `inicio`, `asignado`, `en-sitio`, `resuelto`, `respondido`, `sala-cargada` |

### 8.1 Opción A — reusar el generador del repo (recomendada para lo que ya existe)

El generador funciona contra este entorno local **sin Docker**, con estas variables:

```bash
cd /home/cesar/ai-worktrees/seg-demo-capturas
DEMO_ENTORNO=local \
BASE_URL=http://127.0.0.1:8099 \
DEMO_ARTISAN="php artisan" \
DEMO_CLAVE=demo-graneros-local-2026 \
node tools/demo/capturas-del-manual.mjs --listar

# una sola captura (verificado: siembra, crea sesión, foto y WebP en ~5 s)
DEMO_ENTORNO=local BASE_URL=http://127.0.0.1:8099 DEMO_ARTISAN="php artisan" \
DEMO_CLAVE=demo-graneros-local-2026 \
node tools/demo/capturas-del-manual.mjs \
  --solo "roles/administrador/01-acceso-al-sistema" \
  --salida /tmp/capturas-prueba
```

Opciones: `--listar`, `--validar`, `--solo <patrón>`, `--salida <dir>`,
`--sin-sembrar`, `--calidad <n>` (por defecto 88).

**Ojo**: el generador pone `localStorage['theme']`, que no oscurece el panel Filament
(ver 3.1). Para las capturas en tema oscuro del panel hay que corregir esa clave a
`filament:theme:mode` en `tools/demo/capturas-del-manual.mjs:493-497`, o tomar esas
pocas a mano.

### 8.2 Opción B — Playwright MCP a mano

Para las capturas que **no** están en el manifiesto (las 49 «sin material» del
inventario) y para las que hay que repetir con ajustes. Es el flujo de la sección 5.

### 8.3 Las dos cosas juntas (lo que hay que hacer)

Según `capturas-estado-5dic.md`, de las 120 filas:

- **66** tienen material listo → re-etiquetar (`docs/manual/img/roles/...` → `img/captura-N.webp`) y a veces recortar.
- **5** son parciales (n.º 30, 41, 59, 65, 69) → repetir con ajustes.
- **49** hay que capturarlas de cero.
- **17** no salen del stack de demo (catálogo de apps, emulador Android, correos, laboratorio de
  telefonía 1511, salud del sistema) → dependen de otros entornos, no de este.
- **9** exigen un interruptor hoy apagado en producción (12, 25, 38-43, 88) → en local el
  seeder los enciende, pero en producción hay que encenderlos a mano.

---

## 9. Comandos de demo (todos verificados)

| Comando | Qué hace |
|---|---|
| `php artisan demo:preparar-contexto --interruptores --escena=sala-cargada` | Siembra la población de demostración (elenco, flota, turnos, incidentes en cada estado, un mes de historia) y enciende los interruptores de grabación. Idempotente (`app/Console/Commands/DemoPrepararContexto.php:65-71`) |
| `php artisan demo:preparar-contexto --limpiar` | Borra **sólo** lo que es de la demo (`DemoLimpieza`) |
| `php artisan demo:preparar-contexto --json` | Entrega el contexto (folio, turnos, enlaces, cookie del vecino) en JSON |
| `php artisan feature modo-demostracion encendida` | Enciende la doble llave del modo demostración (`app/Console/Commands/FeatureCommand.php:39`) |
| `php artisan feature <nombre> apagada \| por-defecto` | Apaga o devuelve un interruptor a su valor por defecto |
| `php artisan seguridad:cuentas-demo` | Lista las cuentas de demostración de esta base (`app/Console/Commands/CuentasDemo.php:51-52`) |
| `php artisan seguridad:cuentas-demo --deshabilitar` | Las deja sin acceso (contraseña aleatoria, sin roles, con registro en la bitácora). **Reversible** volviendo a sembrar |

Los interruptores que enciende el seeder (`DemoPrepararContexto::INTERRUPTORES`,
`app/Console/Commands/DemoPrepararContexto.php:56-63`): `denuncia-en-react`,
`pwa-del-vecino`, `consola-react`, `eventos-de-camaras`, `patente-por-foto`,
`grabacion-de-terreno`. **No** enciende `modo-demostracion`: ese va aparte.

---

## 10. Checklist antes de dar por buena una captura

- [ ] Es del entorno local (`http://127.0.0.1:8099`), no de producción.
- [ ] La sesión es la del rol que pide la fila de `capturas-necesarias.md`.
- [ ] No hay datos reales: ni RUT, ni nombres, ni teléfonos de personas reales.
- [ ] No hay modales ni popups tapando la pantalla (tour del panel, aviso de la sala).
- [ ] El tema es el que pide la columna «Tema» (C / O / A).
- [ ] El viewport es el que pide la columna «Disp.» (E → 1440×900, M → 412×915).
- [ ] Está en `.webp`, calidad 88, y pesa poco.
- [ ] Se llama `captura-N.webp` y está en `img/`.
- [ ] El marcador `[CAPTURA: captura-N.webp — …]` del manual quedó reemplazado por
      `![Leyenda](img/captura-N.webp)`.
- [ ] **Se abrió la imagen y se miró**: una captura del Login en tema oscuro no es un
      rectángulo negro.

---

## 11. Estado verificado al escribir esta guía (5-dic-2026)

- ✅ `php -v` → 8.4.28; `composer.json` exige `^8.4` → cumple.
- ✅ `composer install` y `npm install && npm run build` sin errores en el worktree.
- ✅ `php artisan migrate --force` y `db:seed --force` sin errores sobre MariaDB 11.8.9.
- ✅ `demo:preparar-contexto --interruptores --escena=sala-cargada` → 19 incidentes
      (8 sin confirmar, 9 pendientes, 2 en curso), 5 turnos abiertos, carga «Saturada».
- ✅ Login de las 5 cuentas demo verificado en el navegador; destinos `/admin`,
      `/consola/sala`, `/app-de-terreno` correctos.
- ✅ Vista de demostración (`/consola/demostracion`) con los 12 guiones, accesible por
      administrador y supervisor.
- ✅ PWA del vecino (`/vecino`) responde 200 y se ve bien en 412×915.
- ✅ Conmutador de tema de la consola verificado (Claro/Oscuro/Automático) y
      `localStorage['consola.tema']` confirmado.
- ✅ `localStorage['filament:theme:mode']` confirmado como la clave real del panel
      Filament (y `localStorage['theme']` confirmado como **inoperante**).
- ✅ Generador `tools/demo/capturas-del-manual.mjs` ejecutado contra este entorno:
      produjo WebP correcto sin Docker.
