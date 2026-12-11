# inventario-graneros — barra lateral móvil y alta ARCOP en develop (30-nov-2026)

Verificación de solo lectura sobre `~/ai-worktrees/inv-verif-ola3`, detached en `origin/develop` = `6b02d3d`
(«Merge pull request #7 … deps-al-dia-y-mayores»). Sin commits, push ni PR; no se editó código del repo.
Versiones instaladas (`vendor/composer/installed.json`): Filament v5.12.2, Livewire v4.4.10, laravel-muni-ui v0.23.1.

| Punto | Veredicto |
|---|---|
| (1) La barra lateral móvil atrapa el foco | **PASA** |
| (2) Se cierra con Esc | **PASA** |
| (3) El foco vuelve al botón que la abrió | **PASA** |
| (4) Alta ARCOP sin 500 | **FALLA** (el 500 original está corregido; quedan dos 500 distintos, del repo) |

## Stack usado
- `composer install` del lock de develop, compilación de assets (`npm ci && npm run build` en contenedor de un solo uso) y
  arranque, todo bajo `~/bin/carga-segura inv-verif-*` (sin tocar cupos). Antes de lanzar: 22–24 GB disponibles, carga 11–18.
- Contenedores propios `inv-verif-ola3` (imagen `inventario-graneros-app`, `127.0.0.1:8041`), `inv-verif-ola3-db`
  (MariaDB 11 en tmpfs) e `inv-verif-ola3-redis`, en red propia; claves efímeras generadas al vuelo. `APP_ENV=local`,
  `MFA_ENABLED=false`, `QUEUE_CONNECTION=sync`. `.env` generado desde `.env.example`.
- Datos sintéticos: `.superpowers/verif/sembrar.php` (11 activos) y `.superpowers/verif2/persona.php`
  («Titular Sintetico Deprueba», documento `11111111-1`).
- Playwright MCP, un solo navegador, 390×844, `reducedMotion: reduce`, rutas `*three*` abortadas, `browser_close` al final.
- Evidencia: `~/ai-worktrees/inv-verif-ola3/.superpowers/verif2/` (`stack.sh`, `composer.log`, `assets.log`, `capturas/`).

## (1)(2)(3) Barra lateral móvil — PASA

Pasos (en `/admin/activos` y en `/admin`, 390×844): foco en «Expandir barra lateral» → Enter → 60 Tab → 60 Shift+Tab →
Esc. Repetido abriendo con Espacio y con clic, y en modo oscuro (`localStorage['filament:theme:mode']='dark'`, 45+45 pulsaciones).

| Comprobación | Medido |
|---|---|
| Al abrir | `Alpine.store('sidebar').isOpen = true`; el foco pasa a «Escritorio» (primer enlace de la barra); 4 nodos `inert`, el contenido principal entre ellos |
| 60 Tab | 60 de 60 paradas dentro de `.fi-sidebar`, 0 fuera, en ambas rutas |
| 60 Shift+Tab | 60 de 60 dentro, 0 fuera |
| Esc (foco dentro, tras 3 Tab) | `isOpen = false` |
| Foco tras Esc | `BUTTON` «Expandir barra lateral» (`.fi-topbar-open-sidebar-btn`), visible, anillo `2px solid` |
| Abrir con Espacio o clic + Esc | mismo resultado |
| Modo oscuro | 0 paradas fuera en 90 pulsaciones; Esc cierra y devuelve el foco al botón |

Secuencia de foco con Tab (ciclo de 20 paradas, luego vuelve al inicio): Escritorio (al abrir) → Componentes → Respaldos →
Salud del sistema → Privacidad → Solicitudes ARCOP → Filament Shield → Roles → Inventario → Activos → Discrepancias OCR →
Direcciones → Recintos → Tokens de telemetría → Administración → Usuarios → Auditoría → Sistema → Onboarding →
Administración → Escritorio… Con Shift+Tab, el mismo ciclo al revés.

- Origen del arreglo: Filament 5.12.2 (`vendor/filament/filament/resources/views/livewire/sidebar.blade.php`, con
  `x-on:keydown.tab` y `x-on:keydown.escape.document`). La app no tiene código propio para la barra.
- Capturas: `capturas/sidebar-movil-light-abierta-foco.png`, `sidebar-movil-dark-abierta-foco.png` (barra abierta, anillo
  de foco de 3 px en «Salud del sistema») y `sidebar-movil-{light,dark}-tras-esc.png`.
- Sigue igual que antes: la barra no declara `role` ni `aria-modal` (no era criterio de esta prueba; el resto queda `inert`).
- **Observación nueva, no medida:** en modo claro el ítem enfocado queda con fondo casi blanco y texto claro; en la captura
  `sidebar-movil-light-abierta-foco.png` «Salud del sistema» apenas se lee. Posible incumplimiento de contraste 4.5:1
  (WCAG 1.4.3). No se midió por píxel ni se rastreó el origen del estilo. En oscuro se lee bien.

## (4) Alta ARCOP — FALLA

El 500 original (`Call to undefined method BuscadorDePersonas::comoSeBusca()`) **ya no ocurre**: `comoSeBusca()` existe en
`app/Privacidad/BuscadorDePersonas.php:78`. El listado `/admin/solicitudes-arcop` responde 200. Pero el alta sigue cayendo:

**4a. `GET /admin/solicitudes-arcop/create` → 500 con la configuración de `.env.example`.**
`Muni\Shared\Privacidad\DiscoEvidenciaNoConfigurado` en `vendor/muni-graneros/laravel-muni-ui/src/Filament/Privacidad/SolicitudResource.php:286`:
«privacidad.disco_evidencia está en blanco…». Es un cierre deliberado del paquete, pero en el repo la variable
`PRIVACIDAD_DISCO_EVIDENCIA` solo está **comentada** en `.env.example:272`; no aparece en `docker-compose.yml`,
`docker-compose.prod.yml` ni `README-despliegue.md` (sí en `CHANGELOG.md:14`). Quien levante el sistema tal cual ve un 500.
Captura: `capturas/arcop-create-500.png`.

**4b. Con `PRIVACIDAD_DISCO_EVIDENCIA=local`, el formulario abre (200) pero «Crear» → 500.**
Pasos: titular «Titular Sintetico Deprueba · 11111111-1» (el buscador lo encuentra), número de documento `11111111-1`,
«El propio titular», «Acceso», detalle sintético → «Crear». Respuesta: `500 POST /livewire-…/update`;
`storage/logs/laravel.log`: `BindingResolutionException: Target [Muni\Shared\Privacidad\Contratos\VerificadorIdentidad] is not instantiable`,
desde `vendor/muni-graneros/laravel-muni-ui/src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php:71`.
La página queda en `/create` sin aviso ni error de campo; no se crea la solicitud.
Capturas: `capturas/arcop-create-formulario.png`, `arcop-create-resultado.png`.

- **Es del repo, no del paquete.** muni-ui documenta que el verificador lo «enchufa el adoptante en el contenedor»
  (`PanelArcopPlugin.php:128-135`). En el repo no hay ninguna referencia a `VerificadorIdentidad` (`app/`, `config/`,
  `bootstrap/providers.php`, `tests/`); `AppServiceProvider.php:68` solo enlaza `BuscaTitulares`.
- Hueco de pruebas: el único test del alta es `tests/Feature/ArcopAltaSinPermisoTest.php`; ninguno abre el formulario ni lo envía.
- Test de aceptación propuesto (Pest/Livewire): con `privacidad.disco_evidencia=local` y un `super_admin`,
  `GET /admin/solicitudes-arcop/create` responde 200 y enviar el formulario con una `Persona` de factory crea la
  solicitud sin excepción; y un test aparte que afirme que `app(VerificadorIdentidad::class)` resuelve.
- Riesgo (Ley 21.719): hoy el sistema no puede registrar por el panel una solicitud de derechos ARCOP.

## Cierre y límites
- Stack eliminado: sin contenedores ni red `inv-verif-ola3*`; navegador cerrado. `git status` vacío, HEAD `6b02d3d`.
- Quedan en el worktree, todos ignorados por git: `vendor/` y `node_modules/` al lock de develop, `public/build/`,
  `.superpowers/verif2/` y el `.env` generado desde `.env.example` (el borrado fue denegado por permisos de la sesión; solo
  contiene los valores de ejemplo y una `APP_KEY` local).
- No se probó con lector de pantalla ni en teléfono físico. WebGL no se pudo desactivar por bandera en el navegador del
  MCP; se bloquearon las rutas de three.js y el panel no cargó ninguna.
- El hook de Bash rechazó varias órdenes de lectura sin dar motivo («Blocked by hook»); se repitieron partidas y no afectó
  a los resultados.

## Contraste barra móvil

Medición del pendiente anterior (ítem enfocado en modo claro). Mismo worktree y commit (`6b02d3d`), mismo stack
(`stack.sh subir` bajo `carga-segura`; antes de lanzar: 22 GB disponibles, carga 19), 390×844, Chrome headless 158,
`reducedMotion: reduce`, rutas `*three*` abortadas, `browser_close` al final. Datos sintéticos del seeder. Solo lectura.

**Veredicto: FALLA un caso — ítem enfocado en modo claro: texto 1,21:1 (mínimo 4,5:1) e icono 2,50:1 (mínimo 3:1).**
El resto pasa, incluido el anillo de foco en ambos modos. **El origen está en muni-ui**, no en Filament ni en el repo.

Método: (a) computado — `getComputedStyle` del rótulo, el icono y el botón, componiendo cada capa con alfa hasta la
primera opaca; como la barra y el ítem activo usan degradados, se da el rango entre la peor y la mejor parada.
(b) por píxel — sobre las capturas: fondo = color más frecuente en la caja del rótulo, texto = píxel de mayor
contraste dentro de esa caja. Ambos métodos coinciden. Texto de los ítems: 14 px, peso 500 (texto normal → 4,5:1).

### Texto del ítem (WCAG 1.4.3, mínimo 4,5:1)

| Estado | Modo | Color de texto | Color de fondo | Ratio computado (peor–mejor) | Ratio por píxel | Resultado | Regla CSS | Origen (archivo:línea) |
|---|---|---|---|---|---|---|---|---|
| Normal | claro | `#cfe3e1` | degradado de la barra `#10424c`→`#082228` | 8,25–12,39 | 9,10 (sobre `#0e3b44`) | PASA | `.fi-sidebar-item-label { color:var(--mg-sb-txt) !important }`; fondo `.fi-sidebar, .fi-sidebar-nav` | muni-ui `muni-ui-filament.css:258` y `:232-233` |
| Normal | oscuro | `#cfe3e1` | igual | 8,25–12,39 | 9,10 | PASA | las mismas | las mismas |
| Hover | claro | `#ffffff` | blanco 6 % sobre la barra: `#1e4d57`→`#172f35` | 9,31–14,07 | 10,01 (sobre `#1d4851`) | PASA | `.fi-sidebar-item-btn:hover { background:rgba(255,255,255,.06) !important }` y `…:hover .fi-sidebar-item-label { color:#fff !important }` | muni-ui `:260-261` |
| Hover | oscuro | `#ffffff` | igual | 9,31–14,07 | 10,01 | PASA | las mismas | las mismas |
| Activo | claro | `#ffffff` | degradado lima/oro translúcido sobre la barra: `#326150`→`#2d3929` | 7,12–12,23 | 10,54 (sobre `#2e4434`) | PASA | `.fi-sidebar-item.fi-active .fi-sidebar-item-btn { background:linear-gradient(…) !important }` y `… .fi-sidebar-item-label { color:#fff !important }` | muni-ui `:265-271` |
| Activo | oscuro | `#ffffff` | igual | 7,12–12,23 | 10,54 | PASA | las mismas | las mismas |
| **Foco** | **claro** | `#cfe3e1` | **`#f4f4f5`** (gray-100, opaco) | **1,21** | **1,21** (también en la captura original) | **FALLA** | fondo: `.fi-sidebar-item.fi-sidebar-item-has-url > .fi-sidebar-item-btn:focus-visible { background-color:var(--gray-100) }`; texto: `.fi-sidebar-item-label { color:var(--mg-sb-txt) !important }` | fondo: Filament `vendor/filament/filament/resources/css/components/sidebar.css:204` (`focus-visible:bg-gray-100`), servido en `public/css/filament/filament/app.css`; texto: muni-ui `:258` |
| Foco | oscuro | `#cfe3e1` | blanco 5 % sobre la barra: `#1c4c55`→`#152d33` | 7,13–10,79 | 8,07 (sobre `#1a434b`) | PASA | `…:where(.dark, .dark *):focus-visible { background-color: white/5 }` | Filament `sidebar.css:204` (`dark:focus-visible:bg-white/5`) |
| Activo + foco | claro y oscuro | `#ffffff` | el del activo (su `!important` le gana al gray-100) | 7,12–12,23 | 10,54 | PASA | las del activo | muni-ui `:265-271` |

### Icono del ítem y anillo de foco (WCAG 1.4.11, mínimo 3:1)

| Elemento | Estado | Modo | Color | Fondo adyacente | Ratio computado | Ratio por píxel | Resultado | Origen |
|---|---|---|---|---|---|---|---|---|
| Icono | normal | ambos | `#7ea3a3` | barra | 4,02–6,03 | 4,49 | PASA | muni-ui `:259` |
| Icono | hover | ambos | `#c3e07a` | blanco 6 % sobre la barra | 6,32–9,56 | 6,81 | PASA | muni-ui `:262` |
| Icono | activo | ambos | `#c3e07a` | degradado del activo | 4,84–8,31 | 6,45 | PASA | muni-ui `:272` |
| **Icono** | **foco** | **claro** | `#7ea3a3` | **`#f4f4f5`** | **2,50** | **2,50** | **FALLA** | fondo Filament `sidebar.css:204`; color muni-ui `:259` |
| Icono | foco | oscuro | `#7ea3a3` | blanco 5 % sobre la barra | 3,47–5,25 | 3,98 | PASA | las mismas |
| Anillo de foco | foco | claro | `#c3e07a`, 3 px, separación 2 px | barra (por fuera y en la separación) | 7,48–11,23 | 8,60 fuera · 8,37 en la separación | PASA | muni-ui `:284-287` |
| Anillo de foco | foco | oscuro | `#c3e07a` | barra | 7,48–11,23 | 8,60 · 8,37 | PASA | muni-ui `:284-287` |
| Anillo de foco | activo + foco | ambos | `#c3e07a` | barra | 7,48–11,23 | 8,01 · 10,40 | PASA | muni-ui `:284-287` |

El anillo contra el relleno claro del ítem enfocado da 1,34:1, pero no se tocan: los separan 2 px de barra oscura, así
que el indicador de foco se ve (2.4.7 se cumple). Lo que no se lee es el rótulo de adentro.

### De dónde sale

- Filament pinta el ítem con foco igual que con hover: `hover:bg-gray-100 focus-visible:bg-gray-100` y sus pares
  oscuros `bg-white/5` (`sidebar.css:204`). Con el texto propio de Filament (gray-700) eso contrasta bien: no es un
  defecto de Filament.
- muni-ui vuelve oscura la barra en ambos modos y fuerza el rótulo y el icono a tonos claros con `!important`
  (`muni-ui-filament.css:258-259`). Neutraliza el fondo claro de Filament **solo para hover** (`:260`) y para el ítem
  activo (`:265`); **no hay regla equivalente para `:focus-visible`**, así que en modo claro sobrevive el gray-100 de
  Filament bajo el texto claro de muni-ui. El comentario de `:280-283` asume que «el fondo es siempre oscuro», y con
  foco en modo claro no lo es. En oscuro no se nota porque Filament ya usa blanco al 5 %.
- La hoja servida, `public/vendor/muni-ui/filament.css`, es idéntica byte a byte a
  `vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui-filament.css` (v0.23.1): el repo no la modifica.
- El repo solo aporta `public/css/panel.css:146-153` (`outline: 2px solid currentColor` en el foco), que pierde contra
  el `outline … !important` de muni-ui y no toca fondos ni colores de texto. `resources/css` no tiene reglas de barra.
- Arreglo sugerido, **no aplicado**: en muni-ui, sumar `:focus-visible` a los tres selectores de hover de las líneas
  260-262. Con eso el foco queda como el hover medido (9,31:1 texto, 6,32:1 icono). Afecta a todo panel que use muni-ui.

### Límites

- La regla no depende del ancho de pantalla, así que en escritorio debería verse igual; no se midió ahí.
- En 390 px el hover solo existe con puntero; se midió con el ratón emulado.
- La captura oscura original muestra el ítem enfocado sin el velo blanco del 5 % (9,35:1); la nueva, tomada 500 ms
  después de enfocar, sí lo tiene (8,07:1). Las dos pasan.
- No se midieron los botones de plegar grupo ni eventuales ítems sin URL.
- Evidencia: `~/ai-worktrees/inv-verif-ola3/.superpowers/verif3/` (`medir.js`, `pixel.py`, `pixel.jsonl`, `capturas/`).
- Cierre: navegador cerrado; sin contenedores ni red `inv-verif-ola3*`; `git status` vacío, HEAD `6b02d3d`.

## Re-verificación ARCOP tras #8

Solo lectura sobre `~/ai-worktrees/inv-verif-ola3`, detached en `origin/develop` = `1038e26` («Merge pull request #8 …
feature/arcop-alta»). Sin commits, push ni PR; no se corrigió nada. `composer.lock` y `package-lock.json` no cambian
entre `6b02d3d` y `1038e26`, así que se reutilizaron `vendor/` y `public/build/`.

| Punto | Veredicto |
|---|---|
| (4a) `GET /admin/solicitudes-arcop/create` responde 200 | **PASA** |
| (4b) «Crear» registra sin 500, avisa éxito y aparece en el listado | **PASA** |
| Documento enmascarado en el selector | **PASA** |
| Documento enmascarado en cualquier vista del panel | **FALLA** — el listado muestra el RUN completo |
| Evidencia guardada sin RUN ni hash | **PASA** |
| Disco `evidencia` no servido por HTTP | **PASA** (con una observación sobre el disco `local`) |
| Tests ARCOP | **PASA** — 36 passed, 0 failed |

### Preparación
- `.env` regenerado desde el `.env.example` nuevo conservando la `APP_KEY` local del `.env` anterior (el resto es idéntico
  al ejemplo, comprobado con `diff`). `.env.example:272` trae `PRIVACIDAD_DISCO_EVIDENCIA=evidencia` **activa** (antes
  estaba comentada). No se leyó ningún otro `.env`.
- Stack: `.superpowers/verif4/stack.sh subir` bajo `~/bin/carga-segura` (21 GB disponibles, carga 16; sin tocar cupos).
  Igual al anterior (`inv-verif-ola3`, `-db` MariaDB 11 en tmpfs, `-redis`, `127.0.0.1:8041`, `APP_ENV=local`,
  `MFA_ENABLED=false`, `QUEUE_CONNECTION=sync`), con dos diferencias: no pisa el `.env` y **no** fuerza
  `PRIVACIDAD_DISCO_EVIDENCIA`; se probó el valor del ejemplo. Configuración efectiva leída en el contenedor:
  `privacidad.disco_evidencia = evidencia`, raíz `storage/app/private/evidencia`, `url` y `serve` nulos.
- Datos sintéticos: «Titular Sintetico Deprueba», RUN de prueba `12.345.678-5` (DV calculado con `RutHelper::calcularDv`),
  30 años. Cuenta de demostración local del seeder. Mandato: PDF sintético de 220 bytes con una marca propia.
- Playwright MCP, un navegador, 1280×900, `reducedMotion: reduce`, rutas `*three*` abortadas, `browser_close` al final.

### (4a) Formulario de alta — PASA
`GET /admin/solicitudes-arcop/create` → **200**, título «Recibir una solicitud ARCOP», con los campos Titular, Número de
documento, Quién ejerce el derecho, Derecho que ejerce y Detalle. Sin respuestas ≥ 400. Con la configuración del
`.env.example` tal cual: el 500 `DiscoEvidenciaNoConfigurado` ya no ocurre.

### (4b) «Crear» — PASA
- Titular elegido por el buscador, documento `12.345.678-5`, «El propio titular», «Acceso», detalle sintético → «Crear».
  Redirige a `/admin/solicitudes-arcop` con el aviso **«Solicitud recibida: el plazo legal de respuesta empezó a correr.»**
  Ninguna respuesta ≥ 400; sin entradas nuevas de error en `laravel.log`.
- Listado: fila «Acceso · Recibida · 30/11/2026 · En plazo · Titular Sintetico Deprueba…» con las acciones Tomar,
  Descargar el expediente y Resolver.
- Segunda alta, «Apoderado con mandato» con el PDF sintético adjunto: mismo aviso, segunda fila en el listado,
  `acreditacion_path = acreditaciones/<nombre aleatorio>.pdf` en el disco `evidencia`.
- Capturas: `arcop-formulario-lleno.png`, `arcop-crear-resultado.png`, `arcop-listado.png`,
  `arcop-apoderado-formulario.png`, `arcop-apoderado-resultado.png`.

### Enmascarado — selector PASA, listado FALLA
- **Selector (PASA):** la opción y el valor elegido dicen «Titular Sintetico Deprueba · •••678-5». El texto visible del
  formulario no contiene el RUN completo (salvo el campo donde lo tipea el funcionario). Encuentra por `12.345.678-5`,
  `12345678-5`, `123456785` y por nombre; no encuentra por `12345678` (cuerpo sin DV) ni por `678-5`, así que la máscara
  no sirve para reconstruir el número. Captura `arcop-selector-enmascarado.png`.
- **Listado (FALLA):** la columna «Titular» de `/admin/solicitudes-arcop` muestra **«Titular Sintetico Deprueba
  (12.345.678-5)»**, el RUN completo, en las dos filas (texto de la celda y HTML). Captura `arcop-listado.png`.
  - Origen: no es el buscador del repo sino la etiqueta del paquete. `laravel-muni-ui`
    `src/Filament/Privacidad/SolicitudResource.php:406-408` → `etiquetaTitular()` (`:1152`) →
    `laravel-muni-shared` `src/Privacidad/Ciclo/EtiquetaDeTitular.php`, que usa `Persona::titularDocumento()`
    (`app/Models/Persona.php:134`, devuelve `nro_documento` entero). El comentario de `SolicitudResource.php:352` dice
    que el documento se muestra «tal como lo devuelve `titularDocumento()`». El PR #8 enmascaró solo
    `BuscadorDePersonas::buscar()`.
  - Consecuencia: el argumento del propio #8 (que el documento en pantalla se copia al campo «credencial» sin tener la
    cédula delante) sigue en pie: basta abrir el listado, si el titular ya tiene una solicitud. Además expone el RUN a
    quien tenga `view_any_solicitud` sin `create_solicitud`.
  - Hueco de pruebas: `BuscadorDePersonasEnmascaraTest` cubre el selector; ningún test mira la columna del listado.
- Modal «Resolver»: sin RUN. No existen páginas de detalle ni de edición (`/admin/solicitudes-arcop/2` y `/2/edit` → 404).
  La búsqueda global no devuelve personas. No se abrió «Descargar el expediente» (es la entrega de datos al titular).

### Evidencia guardada — PASA
Leído con un script en el contenedor (`.superpowers/verif4/evidencia.php` → `evidencia.json`):
- `verificacion_identidad` de ambas solicitudes: `{"metodo":"cedula_presencial","evidencia":{"coincide_con_documento_registrado":true,"funcionario_id":1}}`.
- Búsqueda del RUN en cinco formas (`12345678`, `12.345.678`, `123456785`, `12345678-5`, `12.345.678-5`) y de sus
  SHA-256, SHA-1, MD5 y SHA-512: **ausentes** en la fila cruda de `privacidad_solicitudes` (la columna va cifrada,
  empieza por `eyJpdiI6…`), en el modelo descifrado, en la bitácora de privacidad (2 entradas) y en `activity_log` (6 filas).
- La única cadena hexadecimal larga es el `ip_hash` del registro de ingreso al panel (`activity_log`, «ingreso»); no
  deriva del RUN.

### Disco `evidencia` por HTTP — PASA, con observación
Archivo real en `storage/app/private/evidencia/acreditaciones/`. Sin sesión (`curl --path-as-is`, salida en `http-disco.txt`):

| Petición | Respuesta |
|---|---|
| `GET /storage/acreditaciones/<f>` | 403, HTML |
| `GET /storage/evidencia/acreditaciones/<f>` | 403, HTML |
| `GET /storage/private/evidencia/…`, `/storage/app/private/evidencia/…` | 403 |
| `GET /storage/../private/evidencia/…`, `..%2F`, `%2e%2e` | 403 |
| `GET /storage/evidencia/…?expires=…&signature=00` (firma falsa) | 403 |
| `GET /evidencia/…`, `/private/evidencia/…`, `/acreditaciones/…`, `/admin/storage/evidencia/…` | 404 |
| `PUT /storage/evidencia/acreditaciones/intruso.txt` | 403 |

Ninguna respuesta trae la marca del PDF. Con la sesión del administrador, las tres primeras también dan 403.
`public/storage` enlaza a `storage/app/public`, que solo tiene `.gitignore` y `.gitkeep`.
`Storage::disk('evidencia')->temporaryUrl()` lanza «This driver does not support creating temporary URLs».

**Observación (no cumple el criterio de hallazgo, pero contradice el comentario «sin `url` ni `serve`»):** el disco
`local` (`config/filesystems.php`, `'serve' => true`, raíz `storage/app/private`) contiene la carpeta `evidencia/` y
registra las rutas `GET` y `PUT /storage/{path}`. Una URL firmada por el servidor
(`Storage::disk('local')->temporaryUrl('evidencia/acreditaciones/<f>', …)`) devolvió el archivo: **200
`application/pdf`, 220 bytes, con la marca**, sin sesión, sin segundo factor y sin policy. Desde fuera no se puede
fabricar sin la `APP_KEY`, y hoy nada en el repo emite esa URL; el riesgo es que cualquier código futuro que firme una
ruta del disco `local`, o una fuga de la `APP_KEY`, alcanza la evidencia ARCOP y, por estar bajo la misma raíz, también `activos/` (esto último no se probó).
`DiscoDeEvidenciaPrivadoTest` revisa las claves del disco `evidencia`, no que otro disco con `serve` lo abarque.

### Tests ARCOP — PASA
`carga-segura inv-verif-tests -- docker exec -e APP_ENV=testing -e DB_DATABASE=sistema_test inv-verif-ola3 env -u MFA_ENABLED php vendor/bin/pest --filter '/Arcop|Privacidad|Evidencia/'`
(base `sistema_test` creada en el MariaDB efímero; antes de lanzar: 25 GB disponibles, carga 7).
**36 passed, 0 failed, 100 assertions, 4,16 s, rc=0.** Archivos: `ArcopAltaDePuntaAPuntaTest` (6), `ArcopAltaSinPermisoTest` (2),
`ArcopListoTest` (5), `DiscoDeEvidenciaPrivadoTest` (4), `Privacidad/BuscadorDePersonasEnmascaraTest` (5),
`Privacidad/VerificacionPresencialCedulaTest` (14). Se sumó `Evidencia` al filtro pedido para incluir el test del disco.
Un primer intento sin `-e DB_DATABASE=sistema_test` lo abortó la guardia del repo («no termina en _test») sin correr nada.

### Cierre y límites
- Navegador cerrado; PDF sintético borrado del disco; stack eliminado (sin contenedores ni red `inv-verif-ola3*`).
  `git status` limpio, HEAD `1038e26`.
- Quedan en el worktree, ignorados por git: `vendor/`, `node_modules/`, `public/build/`, el `.env` regenerado y
  `.superpowers/verif4/` (`stack.sh`, `persona.php`, `evidencia.php`, `evidencia.json`, `firmada.php`, `hex.php`,
  `http-disco.txt`, `pest-arcop.log`, `capturas/`).
- No se probó: «Tomar», «Resolver» hasta el final, «Descargar el expediente», el alta con la cédula equivocada en vivo
  (sí la cubren los tests), modo oscuro/claro alternado, móvil, ni `php artisan privacidad:diagnostico`.
- Al entrar aparece el tour de bienvenida (driver.js) y su capa intercepta los clics hasta cerrarlo con Esc.
- WebGL no se desactiva por bandera en el navegador del MCP; se bloquearon las rutas de three.js y el panel no cargó ninguna.
