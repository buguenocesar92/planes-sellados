# Plan: aviso «Entrada libre» de la feria, sin publicar el formulario

Repo: `paginaweb-graneros` (checkout `web-graneros`), worktree `~/ai-worktrees/web-aviso-entrada-libre`,
rama `feature/claude-aviso-entrada-libre-20261126` desde `origin/develop` (a0529ba).
Stack: Laravel 13, Filament 5.10, Pest 4, Blade con CSP (sin estilos en línea).

## Objetivo

César pidió integrar el diseño «Feria Santísima Concepción — Aviso entrada libre» (export en
`~/Dev/muni/Feria Santísima Concepción — Aviso entrada libre.html`) al sitio y poder **activarlo sin que se
active el formulario dinámico de inscripción**. El diseño es el mismo bloque «feria en vivo» que ya existe
(hero teal con banderines, chips, título con resaltado, reloj con cuenta regresiva, franja de colores,
cuerpo crema, tarjetas de datos, mapa), pero con la tarjeta de cupos reemplazada por un aviso
«Entrada libre» y sin ningún llamado a inscribirse.

## Diagnóstico (archivo:línea en el worktree)

- `app/Models/FeriaEnVivo.php` `scopePublicables()` (≈l.224): exige `formulario->visibles()` y `feria_id`.
  Todo el bloque depende de que el formulario esté visible.
- `app/Http/Controllers/Sitio/PortadaController.php` ≈l.73: la portada solo carga bloques en vivo si
  `AjusteDelSitio::paginaDeFeriasActiva()` y `publicables()`. En producción `/ferias` da 404 (página de ferias
  apagada) y el bloque no sale.
- `app/Http/Controllers/Sitio/FeriaEnVivoController.php` `show()` ≈l.38: JSON same-origin que da la hora del
  servidor a la cuenta regresiva; aborta 404 si la página de ferias está apagada o el formulario no es visible.
- `resources/views/components/feria-en-vivo.blade.php` (722 líneas): botón principal `$textoBoton` →
  `$urlInscripcion` (≈l.359), tarjeta de cupos `@if ($vivo->mostrar_cupos)` (≈l.414), listas de sectores,
  tarjeta «Inscripción» con enlace «Ir al formulario» (≈l.549-561), «Consulta tu inscripción» (≈l.594).
- `public/sitio-nuxt/css/ferias.css`: estilos del bloque con variables `--feria-*` (paleta del diseño).
- `app/Filament/Resources/FeriaEnVivoResource.php`: formulario del panel por secciones;
  `opcionesDeFormularios()` (l.392) ya lista cualquier formulario con `feria_id`, visible o no.
- `TransparenciaController::feria()` y `ConsultaDeInscripcionController`: NO se tocan; siguen exigiendo el
  formulario visible (la ficha `/ferias/{slug}` y la consulta siguen en 404 con el formulario apagado).

## Diseño de la solución

Nuevo **modo aviso** por fila de `ferias_en_vivo`, encendido desde el panel:

- Columnas nuevas: `aviso_entrada_libre` TINYINT(1) NOT NULL DEFAULT 0 (después de `mostrar_consulta`),
  `aviso_titulo` VARCHAR(255) NULL, `aviso_texto` TEXT NULL, `aviso_puntos` JSON NULL (lista de strings),
  `aviso_comerciantes` VARCHAR(255) NULL. Nacen apagadas/vacías: nada publicado cambia al migrar.
- Con `aviso_entrada_libre = true` y `mostrar_en_portada = true`, el bloque sale en la portada **aunque el
  formulario no sea visible y aunque la página de ferias esté apagada**, siempre que el formulario exista y
  tenga `feria_id`. En modo aviso el HTML del bloque **no contiene ningún enlace ni texto que lleve al
  formulario** (ni `#formulario`, ni la URL de la ficha `/ferias/{slug}`, ni «Inscríbete», ni «Ir al
  formulario», ni «Consulta tu inscripción»), ni cupos, ni listas de sectores/rubros, ni `data-firebase`.
- El endpoint JSON del bloque responde 200 para un bloque en modo aviso visible en portada, con
  `puestos`, `inscripcion` y `actualizadoEn` en `null` (solo `intervalo` y `ahora` con valor), para que la
  cuenta regresiva tenga la hora del servidor sin exponer datos de inscripción.

Textos por omisión (los del diseño) cuando el campo del panel está vacío:

- `aviso_titulo`: `Entrada libre`
- rótulo superior fijo: `Aviso para visitantes`
- `aviso_texto`: `La feria está abierta a toda la comunidad. No necesitas inscribirte ni reservar para visitarla: ven el día y a la hora que prefieras durante el horario de funcionamiento.`
- `aviso_puntos`: `Sin inscripción ni reserva previa`, `Abierta a toda la comunidad`, `Llega cuando quieras durante los días de feria`
- chip extra del hero: `Entrada liberada`
- tarjeta de datos «Acceso»: `Libre para visitantes, sin inscripción`
- tarjeta «Comerciantes»: solo si `aviso_comerciantes` tiene texto (ej. «Inscripción de puestos cerrada el 26 de noviembre»).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. El modo aviso es una variante de presentación de un único bloque con
dos ramas (`esAvisoDeEntradaLibre()` sí/no). Un Strategy o un componente Blade aparte por modo duplicaría el
hero, la cuenta regresiva y el mapa (≈80 % del bloque) por una diferencia en el cuerpo. Se usa lo que el
repo ya hace: un query scope de Eloquent (`avisosDeEntradaLibre`) y métodos del modelo que resuelven los
textos por omisión (equivale a un Null Object liviano para los campos vacíos), con condicionales acotados
en la vista.

## Tarea 1 — Esquema, modelo y scope

Archivos: `database/migrations/2026_11_26_000001_agregar_aviso_entrada_libre_a_ferias_en_vivo.php`,
`docs/migraciones/2026-11-26-agregar-aviso-entrada-libre-a-ferias-en-vivo.sql.txt` (mismo formato que
`2026-11-13-agregar-consulta-a-ferias-en-vivo.sql.txt`: propósito, ALTER, control, riesgo, rollback),
`app/Models/FeriaEnVivo.php`, `database/factories/FeriaEnVivoFactory.php`.

- Migración aditiva con `down()` que borra las 5 columnas.
- Modelo: las 5 columnas en `$fillable` (son del panel: el guardado limpia la caché), casts
  `aviso_entrada_libre => boolean`, `aviso_puntos => array`, `@property` en el docblock.
- `scopeAvisosDeEntradaLibre(Builder $query)`: `where('aviso_entrada_libre', true)` y
  `whereHas('formulario', fn ($q) => $q->whereNotNull('feria_id'))` — **sin** `visibles()`.
- Métodos públicos: `esAvisoDeEntradaLibre(): bool`, `tituloDelAviso(): string`, `textoDelAviso(): string`,
  `puntosDelAviso(): list<string>` (filtra vacíos y no-strings; vacío → los 3 por omisión).
- Factory: estado `avisoDeEntradaLibre()`.

Tests de aceptación — `tests/Feature/Ferias/FeriaEnVivoAvisoEntradaLibreModeloTest.php` (RefreshDatabase):

1. Una fila nueva tiene `aviso_entrada_libre === false` y los 4 campos de texto en null.
2. `avisosDeEntradaLibre()` devuelve una fila con aviso encendido cuyo formulario NO es visible (por ejemplo
   formulario no publicado o fuera de ventana, usar el estado de factory que ya exista para eso) y con `feria_id`.
3. `avisosDeEntradaLibre()` NO devuelve: una fila con aviso apagado; una fila con aviso encendido cuyo
   formulario no tiene `feria_id`.
4. `tituloDelAviso()`/`textoDelAviso()`/`puntosDelAviso()` devuelven los textos por omisión exactos de arriba
   cuando los campos están vacíos y los del panel cuando están llenos; `puntosDelAviso()` descarta `''` y no-strings.
5. Cambiar `aviso_entrada_libre` y guardar vacía la caché de páginas (`Cache::tags([CachearPaginaPublica::ETIQUETA])`),
   igual que los otros campos del panel (seguir el patrón de test existente en `FeriaEnVivoModeloTest.php`).

Verificación: `php -d memory_limit=1G vendor/bin/pest tests/Feature/Ferias/FeriaEnVivoAvisoEntradaLibreModeloTest.php`

## Tarea 2 — Portada y JSON en modo aviso

Archivos: `app/Http/Controllers/Sitio/PortadaController.php`, `app/Http/Controllers/Sitio/FeriaEnVivoController.php`.

- Portada: `ferias_en_vivo` = (si `paginaDeFeriasActiva()`: `publicables()->where('mostrar_en_portada', true)`)
  ∪ `avisosDeEntradaLibre()->where('mostrar_en_portada', true)`, sin duplicados por id, con `formulario`
  cargado. El agrupado por zona no cambia.
- JSON `show()`: buscar la fila de ese formulario; si es aviso encendido y `mostrar_en_portada`, responder 200
  con `puestos => null, inscripcion => null, actualizadoEn => null, intervalo, ahora` y el mismo
  `Cache-Control`, **sin** exigir página de ferias ni formulario visible. Si no es aviso, el comportamiento
  actual queda idéntico (mismos 404).

Tests de aceptación — `tests/Feature/Ferias/FeriaEnVivoAvisoEntradaLibrePortadaTest.php`:

1. Página de ferias APAGADA, formulario NO visible, bloque con aviso encendido y `mostrar_en_portada`:
   `GET /` muestra el título del aviso «Entrada libre» y el título del bloque.
2. Mismo caso con `mostrar_en_portada = false`: la portada no muestra el bloque.
3. Mismo caso con aviso apagado: la portada no muestra el bloque (comportamiento actual).
4. Página de ferias encendida, formulario visible, aviso encendido: el bloque sale UNA sola vez.
5. JSON del bloque en modo aviso (página apagada, formulario no visible): 200, `puestos`, `inscripcion` y
   `actualizadoEn` son null aunque la fila tenga `resumen` con puestos e inscripción; `ahora` e `intervalo` presentes.
6. JSON de un bloque NO aviso con formulario no visible: sigue 404.
7. Con el formulario NO visible y aviso encendido, `GET /ferias/{slug}` sigue 404 y la consulta de
   inscripción (ruta existente de `ConsultaDeInscripcionController`) sigue 404/igual que hoy.

Verificación: `php -d memory_limit=1G vendor/bin/pest tests/Feature/Ferias/FeriaEnVivoAvisoEntradaLibrePortadaTest.php`

## Tarea 3 — Vista del bloque en modo aviso + estilos

Archivos: `resources/views/components/feria-en-vivo.blade.php`, `public/sitio-nuxt/css/ferias.css`.

Con `$vivo->esAvisoDeEntradaLibre()`:

- Hero: chips de fechas y lugar como hoy + chip `Entrada liberada` (clase nueva, fondo verde `#2e8b57` con
  texto blanco o el verde ya definido en variables si existe; contraste ≥ 4.5:1). Título, resaltado y bajada como hoy.
- Botones: principal «Cómo llegar» → `#{{ $idMapa }}` (solo si `mostrar_mapa`); contorno «Ver horario» →
  `#{{ $id }}-horario` (solo si hay fechas). Ningún botón a `$urlInscripcion`.
- Cuenta regresiva: igual que hoy (respeta `mostrar_cuenta_regresiva`).
- Section sin `data-firebase` en modo aviso; `data-feria-id`, `data-url-respaldo`, `data-intervalo` quedan.
- Cuerpo: en lugar de cupos y listas, la tarjeta aviso (`div.feria-en-vivo__aviso`, sin `<section>` anidado):
  rótulo `Aviso para visitantes` con punto decorativo `aria-hidden`, `<h3>` con `tituloDelAviso()`, párrafo
  con `textoDelAviso()`, `<ul>` con `puntosDelAviso()` y un check SVG `aria-hidden` por punto. Layout de dos
  columnas que pasa a una en móvil (flex-wrap o grid auto-fit como `.feria-en-vivo__cupos`).
- Datos: Fechas y Horario como hoy (el contenedor del horario lleva `id="{{ $id }}-horario"`), luego
  «Acceso» → `Libre para visitantes, sin inscripción`, luego «Comerciantes» → `aviso_comerciantes` si tiene
  texto. La tarjeta «Inscripción» y su «Ir al formulario» NO salen. «Consulta tu inscripción» NO sale.
- Mapa: igual que hoy.
- Todo escapado con `{{ }}`. Ningún `style=` (CSP). Iconos SVG con `aria-hidden="true" focusable="false"`.
- CSS: clases nuevas `feria-en-vivo__aviso*` y `feria-en-vivo__pastilla--libre` (o el nombre que siga la
  convención de chips existente) en `ferias.css`, usando las variables `--feria-*` existentes; texto
  amarillo `#f5b82e`/acento sobre teal y `#e3eeee` sobre teal (≥ 4.5:1 en ambos modos; el bloque es oscuro
  en claro y oscuro). Área táctil de botones ≥ 44px (los botones existentes ya cumplen: reutilizar sus clases).
- Sin modo aviso, el HTML del bloque queda idéntico al actual (los tests existentes deben pasar sin tocarlos).

Tests de aceptación — `tests/Feature/Ferias/FeriaEnVivoAvisoEntradaLibreVistaTest.php` (reloj congelado como
en `FeriaEnVivoVistaTest.php`; renderizar la portada con página apagada y formulario no visible):

1. Contiene: `Entrada liberada`, `Aviso para visitantes`, `Entrada libre`, el texto y los 3 puntos por omisión,
   `Libre para visitantes, sin inscripción`, `Cómo llegar`, `Ver horario`, `id="feria-en-vivo-{id}-horario"`,
   `data-cuenta-regresiva`.
2. NO contiene: `Inscríbete`, `Ir al formulario`, `Consulta tu inscripción`, `#formulario`, la URL de
   `route('sitio.ferias.ficha', $formulario->slug)` (absoluta ni relativa), `data-cupos`, `data-tabla=`,
   `data-firebase`, `data-estado-inscripcion` — aunque la fila tenga `resumen` con puestos/inscripción y
   `mostrar_cupos`, `mostrar_sectores`, `mostrar_consulta` encendidos y credenciales Firebase cargadas.
3. Con `aviso_titulo`, `aviso_texto`, `aviso_puntos` y `aviso_comerciantes` llenos, salen esos textos y la
   tarjeta «Comerciantes»; sin `aviso_comerciantes`, no sale la palabra `Comerciantes`.
4. Un texto del panel con `<script>` sale escapado.
5. El bloque en modo aviso no tiene atributo `style=` (assert sobre el fragmento de la sección del bloque).
6. Bloque NO aviso: sigue mostrando `Inscríbete` y `data-cupos` (regresión).

Verificación: `php -d memory_limit=1G vendor/bin/pest tests/Feature/Ferias`

## Tarea 4 — Panel

Archivo: `app/Filament/Resources/FeriaEnVivoResource.php`.

- Sección nueva «Aviso de entrada libre» (después de «Dónde se muestra»): `Toggle::make('aviso_entrada_libre')`
  con label «Mostrar como aviso de entrada libre» y helperText «Muestra el bloque en la portada como aviso de
  entrada libre, aunque el formulario y la página de ferias estén apagados. No publica el formulario ni enlaza
  a la inscripción.»; `TextInput aviso_titulo` (maxLength 255, placeholder «Entrada libre»);
  `Textarea aviso_texto` (maxLength 1000); `TagsInput aviso_puntos` (o Repeater simple si TagsInput no
  existe en Filament 5.10 — verificar con context7/vendor) con máximo 6 puntos de hasta 120 caracteres;
  `TextInput aviso_comerciantes` (maxLength 255). Los campos de texto visibles solo con el toggle encendido.
- Columna de tabla `ToggleColumn::make('aviso_entrada_libre')` con label «Aviso entrada libre».

Tests de aceptación — `tests/Feature/Ferias/FeriaEnVivoAvisoEntradaLibrePanelTest.php` (seguir el patrón de
`FeriaEnVivoPanelTest.php`: usuario con permiso y sin permiso):

1. Un usuario con permiso edita un bloque, enciende el aviso y llena los 4 textos: se guardan.
2. Validación: `aviso_titulo` de 256 caracteres falla.
3. La lista muestra la columna «Aviso entrada libre».
4. Un usuario sin permiso no puede editar (403/redirección como en los tests existentes).

Verificación: `php -d memory_limit=1G vendor/bin/pest tests/Feature/Ferias/FeriaEnVivoAvisoEntradaLibrePanelTest.php`

## Verificación final

- `php -d memory_limit=1G vendor/bin/pest` (suite completa) en verde.
- `./vendor/bin/phpstan analyse --memory-limit=2G` sin errores nuevos.
- `vendor/bin/pint --dirty` sin cambios pendientes.
- Las pruebas usan la MariaDB efímera del worktree ya configurada (no cambiar `phpunit.xml`, no tocar `.env`).

## Datos de cliente: no

## Re-arm del carril (2026-12-11)

El estado del carril se restauró el 10-dic con `base.txt` apuntando al commit final de la
implementación (8edd16e) y no al commit previo a la tarea (a0529ba, `origin/develop`): con esa
base el diff de la revisión salía vacío y no había nada que revisar. Se re-sella este mismo
plan, sin cambiar una línea del alcance, con la base correcta (a0529ba) para que el revisor
vea la implementación completa. El código, los tests y la evidencia no se tocan.

### Por qué se sella sin crítica de la cadena (ARQ_CRITICA_PLAN=0)

La cadena de críticos por defecto (`copilot → deepseek → opus`) no puede responder aquí:

- **copilot**: vetado por entidad en los repos municipales (el veto es de procedencia, no de
  cuota; `ARQ_GEMINI_MUNI=1` no lo levanta).
- **deepseek**: sin saldo (402) y vetado en repos municipales.
- **opus**: no se llama desde una sesión MiniMax (`_critico_opus` devuelve 6).
- **Antigravity directo** (`agy` y `agy2`, con `flock ~/.cache/agy1.turno`): las dos cuentas
  están sin cuota individual (`RESOURCE_EXHAUSTED`, renueva en ~57 h).

César autorizó para este carril (10-dic-2026) sellar con `ARQ_CRITICA_PLAN=0` cuando la
cadena no responde, con el porqué escrito en el plan. Por eso se sella así. La revisión del
diff la hace la cadena de revisores (`codex → gemini → copilot → minimax`), que es otro
control y sí corre.

## Fuera de alcance

- No tocar `TransparenciaController`, `ConsultaDeInscripcionController`, `CatalogoDeFerias`, las rutas
  ni la API de ferias. No cambiar `resources/js/feria-en-vivo.js` salvo que un test demuestre que la cuenta
  regresiva rompe sin cupos (en ese caso, solo guardas null).
- No activar el aviso en ninguna fila por migración ni seeder: se enciende desde el panel.
- No cambiar `phpunit.xml`, `docker-compose*`, `.githooks/`, workflows ni `composer.lock`.
- No push, PR ni merge (los hace el arquitecto).

PLAN_LISTO
