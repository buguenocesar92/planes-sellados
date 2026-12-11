# Traspaso de `fase4-completar` a una sesión en la nube

Para una sesión de Claude Code en claude.ai/code que clona este repo desde GitHub. Esa sesión **no ve**
`.superpowers/` (ledgers, briefs, reportes de revisión y capturas: está git-ignorado) ni el entorno
local. Todo lo que necesitas está en este archivo o en los documentos que enlaza.

Actualizado el **2026-09-28**. Rama: `fase4-completar`, con 129 commits sobre `origin/develop`, todos
del 27 y 28/09. Lo anterior ya está en `develop`. Antes de empezar, lee `CLAUDE.md`. Las fuentes de
verdad son [`CHANGELOG.md`](../CHANGELOG.md) («Sin publicar»), [`docs/PENDIENTE.md`](PENDIENTE.md) y
`git log --oneline origin/develop..HEAD`. Este archivo solo las resume.

El §0 es el estado actual. Del §1 al §7 quedan como estaban el 2026-09-25, como registro de ese
cierre. Lo que dicen de trabajo «en curso» o «sin commitear» ya está commiteado. Antes de retomar
algo de ahí, revisa `git log`.

---

## 0. Nivelación y funcionalidades del 2026-09-27/28

**Ninguno de estos cambios está en producción.** Para llevarlos, sigue el runbook
[`docs/DESPLIEGUE.md`](DESPLIEGUE.md), «Desplegar la nivelación del 27-28/09 (fase4-completar)». Pide
seis migraciones nuevas con su SQL de revisión (las aplica el job sólo cuando César enciende
`APLICAR_MIGRACIONES=true`), re-sembrar roles (lo hace el job), reconstruir `vision` y `transcriptor` y cifrar los audios que ya existan. El
detalle de cada funcionalidad está en `CHANGELOG.md`, «[Sin publicar]».

### Qué quedó hecho, por área

| Área | Qué se agregó o corrigió | Commits principales |
|---|---|---|
| **Sala de operaciones** (`/consola/sala`) | Asignar con un clic desde «Patrullas cercanas» y desde la ficha del incidente. Semáforo de carga (Normal, Exigida o Saturada). SLA propio y protocolo por tipo de incidente. Plantillas de cierre en el modal «Resolver». Nota de traspaso de turno. Avisos de territorio: cruce del límite comunal, patrulla sin señal y patrulla detenida. Modo noche. Interruptor para apagar los atajos (WCAG 2.1.4). Carga perezosa de Echo | `2fc8196`, `6060ab6`, `94803fb`, `383f83d`, `155582b`, `71d8f49`, `961620a`, `7f4943e`, `0cc162e`, `d1251c2`, `40885bd` |
| **Consola: pantallas nuevas** | Vista «muro» para el televisor de la central (`/consola/muro`, datos recortados). «Mi turno» del operador (`/consola/mi-turno`, últimas 12 h). Reproducir un incidente cerrado, con bitácora y recorrido GPS (sólo supervisor y jefatura, acceso auditado) | `24eebf8`, `a8e8ac1`, `b43b5ce`, `49ee7b2`, `3e499bc`, `4fda793`, `9b90543`, `7daa026` |
| **Panel (Filament)** | Gestión de flota: mantenciones, kilometraje y vencimientos, con el widget «Vehículos por vencer». Catálogo de plantillas de cierre por tipo. Selectores cortos y fechas pasados a controles nativos (teclado) | `335c668`, `b5b889a`, `7135b0b`, `8add4c0`, `e575fa1`, `1b3b657` |
| **Servidor y avisos** | `avisos:sin-senal` y `avisos:detenida` (cada 5 min), `novedades:purgar` (00:20), aviso de cruce del límite comunal y `carga:reverb` (prueba de carga, sólo local) | `672d467`, `bb990ab`, `7ae05cf`, `11eef20`, `ea2e7cf` |
| **App de terreno (APK)** | «Cómo llegar» con etiqueta genérica, la cola visible («Después de este tienes N en cola») y la checklist de salida del turno, que registra y no bloquea | `decd193`, `3a6b6bd`, `68d01dd` |
| **Sitio público** | Página «Preguntas frecuentes» (a quién llamar), indexable. Contenido `[POR CONFIRMAR]` | `ddcdc48` |
| **Seguridad** | `TrustHosts` contra `X-Forwarded-Host` arbitrario. Un token comodín `*` ya no opera la API de terreno. Crear, editar o borrar roles exige el rol administrador. `registrado_por_user_id` ya no se reescribe desde el panel. Audio de terreno cifrado en reposo con `APP_KEY`. `file_paths.xml` acotado. Bomba de descompresión en `vision`. CVE de starlette cerrados en `vision` y `transcriptor`. `pip-audit` en el CI | `56d0a88`, `c17d494`, `c2ce172`, `4e8c6a9`, `bee84f9`, `76b5c71`, `ac4ec18`, `ae9447c`, `b47dcf1`, `326f75e`, `2dd06ea` |
| **Accesibilidad** | Sala medida en navegador: contraste, nombres y área táctil. Reflujo a 195 px y axe en las siete páginas públicas en claro y oscuro. `Marco` de la consola a 400 % | `2380dec`, `51fbe3a`, `591cf59`, `6bf2163`, `2491fcc`, `cf969a3`, `327a6d8` |
| **Revisión final de la rama** (28/09) | Muro con datos recortados, FK de `notas_de_novedades` que bloqueaba el ARCOP, CHANGELOG y comentarios corregidos, Shield con el permiso del traspaso | `a8e8ac1`, `4c2a496`, `55a1910`, `7cca7b8`, `7f8019f` |

### Qué queda abierto

Todo está en [`docs/PENDIENTE.md`](PENDIENTE.md), sección **«Nivelación y funcionalidades del
2026-09-27/28: lo que queda abierto»**. Por encima: producción y despliegue, accesibilidad sin
medir en navegador (traspaso de turno, contraste del modo noche, checklist del APK, reproducción de
incidentes), la contraprueba de los E2E del bundle de terreno y deuda de rendimiento (latencia de
Reverb, LCP e INP de la sala en móvil).

Hallazgos de la preparación del despliegue (2026-09-28), que bloqueaban el merge a `main` (los tres,
resueltos):

- ~~**`DocumentacionAlDiaTest` estaba en rojo en `HEAD`.**~~ **Resuelto en `3219a81`**: `.env.example` nombra,
  comentadas, `AVISOS_CARGA_EXIGIDA_POR_PATRULLA`, `AVISOS_CARGA_SATURADA_POR_PATRULLA`,
  `CONSOLA_NOVEDADES_LARGO_MAXIMO` y `CONSOLA_NOVEDADES_CONSERVAR_DIAS`.
- ~~**TrustHosts rechazaba el healthcheck en producción.**~~ **Resuelto en `5688922`**: la loopback
  (`localhost`, `127.0.0.1`, `[::1]`) se confía en el código, así que `localhost:8000/up` y
  `URL_SALUD` responden 204 sin declarar `TRUSTED_HOSTS`.
- ~~**`TRUSTED_HOSTS` se interpretaba como regex sin anclar.**~~ **Resuelto en `9fcfe3c`**:
  `config/proxies.php` escapa y ancla cada valor; `otro-dominio.cl` ya no acepta
  `otro-dominio.cl.atacante.com`. `TRUSTED_HOSTS` queda opcional.

### Decisiones de César que siguen pendientes (de esta nivelación)

Tomadas de `docs/PENDIENTE.md`, «Nivelación y funcionalidades del 2026-09-27/28» → «Decisiones de
César». No las implementes:

- **Patrulla sin señal y patrulla detenida sin segundo escalón.** Si nadie ve el aviso en la sala,
  no escala ni manda correo. Hay que decidirlo antes de cerrar el ítem 16 del backlog.
- **«Mi turno» mide las últimas 12 horas.** ¿Se ata a los horarios de turno de la central? Hoy no
  existen en el sistema.
- **«Sonidos más suaves de 00 a 07 h»** (ítem 95): ¿por la hora local del equipo o atado al
  interruptor de modo noche?
- **Widget «Vehículos por vencer»**: muestra conteos y enlaza a «Mantenciones», no a los móviles
  vencidos.
- **Preguntas frecuentes públicas**: el contenido `[POR CONFIRMAR]` lo define la Dirección de
  Seguridad Pública. Qué avisos recibe Seguridad Municipal y si atiende las 24 h, cuándo conviene la
  PDI en vez de Carabineros, y si hay un teléfono directo para lo que no es emergencia, distinto del
  1402, con su horario.
- **Token de terreno sin cifrar en el teléfono** (`@capacitor/preferences`). Arreglarlo pide una
  dependencia nueva de almacenamiento seguro (PENDIENTE, «Auditoría de seguridad del 2026-09-27»).

---

## 1. Estado por sistema

Todo lo nuevo está **detrás de un interruptor Pennant apagado** (`config/features.php`). Ninguna
migración se aplicó a producción; cada una tiene su SQL de revisión en [`docs/migraciones/`](migraciones/).

| Sistema | Qué está hecho | Revisiones que pasó | Dónde seguir |
|---|---|---|---|
| **Consola de sala** (`/consola/sala`, interruptor `consola-react`) | Entrega 1 completa: cola por confirmar, tablero, mapa vivo (teselas de `tile.openstreetmap.org`, decisión D-10 del spec de la consola; las teselas propias no se adoptaron), SLA, acuse del teléfono, presencia y atajos. Después: cola por patrulla (`a4d9555`, deadlock medido de 1 a 0 en `d9e236d`), franja del 409 cuando otro se adelanta, `Esc` que cierra solo el modal y color del mapa en vivo con `estado_despacho_para_mostrar` (`4dc481b`) | Revisor por tarea. E2E de a11y con axe en claro y oscuro. LCP 312 ms, INP 24 ms y CLS 0,0006 medidos con `presupuesto-sala.spec.ts` | PENDIENTE, «Consola de operaciones, entrega 1»: entregas 2 a 5, E-O1 y E-O8 |
| **APK de patrulla, Fase 4.5** (ronda 2, F4-32 a F4-43, F4-62 y F4-72) | Cadena de custodia de la foto (GD, sin EXIF, tope de 40 MP), llamar a la central, versión y ayuda, ruta OSRM, estado de la señal, aviso que insiste, «Lo de hoy», batería, tema, galería, desenlace tipificado, cierre encolado y revocar desde el panel | Rondas de revisión por tarea A1–A9 y B2–B4, revisión D1 (`266c250`) y fixes de ronda 1 (`dc96c67`, `6ea9eff`, `e9f7a05`) | PENDIENTE, «Cierre de la Fase 4.5 …»: tabla de lo aparcado |
| **Dirección y denuncia, Fase 4.3** (F4-16 a F4-19, E-P9, H-12) | Callejero propio y autocompletado sin rastro, CSP pública sin orígenes externos, mapa con pin, «cuándo ocurrió», catálogo agrupado con desvío al 149 y al 1455, `/ubicacion/{token}` que solo muestra el folio y puerta `--confirmar` de `geo:geocode`. T11 no se hizo, por decisión | Ronda 1 por tarea (`335425e`, `d75772f`, `1082e09`) | PENDIENTE, «La puerta del geocodificador»: E-T7 en el paquete compartido |
| **Visión, Fase 4.9** (`patente-por-foto`, `difuminado-de-caras`, `eventos-de-camaras`) | Patente sugerida que nunca entra sola, copia con caras difuminadas y «Ver original» con permiso y motivo, eventos del NVR con miniatura, microservicio `vision/` nativo o remoto, `VisionCheck` y puente en `dahua-bridge` | Revisión de la fase y ronda 1 de la ficha (`fd16c3f`, `fdd068d`). La acción «Ver original» ya tiene test Livewire (`1ce8398`) | PENDIENTE, «Visión por foto …»: D-1 a D-9 y deuda técnica |
| **Login por rol** | El destino tras el ingreso ya no depende de `consola-react` (`e4ad3fc`). Sesión regenerada tras el segundo factor, y el patrullero nunca aterriza en el panel (`3e01a90`) | Endurecido tras la revisión (`3e01a90`), con tramos `.`/`..`, host imitado y otro puerto cubiertos | CHANGELOG, «El aterrizaje al iniciar sesión …» |
| **PWA del vecino** (`/vecino`, interruptor `pwa-del-vecino`) | Servidor, pantallas T21–T25 (aprobadas por César en v0), worker propio, Web Push real (`minishlink/web-push`, D-1 resuelta), enlace mágico, respuesta al cierre, «olvidar este teléfono», «dejar de compartir», purga y E2E/a11y T26 | Revisor por tarea (p. ej. `task-13-review` → `7dada3b`). Auditoría de seguridad de la rama, partes 1 y 2 (CHANGELOG «Corregido»). Ficha 2 de la auditoría 2026-09-24 | PENDIENTE, «PWA del vecino …». Puertas en [`docs/DESPLIEGUE.md`](DESPLIEGUE.md), «Encender la PWA del vecino» |

**No hay registro commiteado de un review final de la rama completa** (el revisor en el modelo más
capaz, antes de llevarla a `develop`). Queda por hacer antes del PR a `develop`.

## 2. Últimas verificaciones (local, 2026-09-25)

- **Pest completo:** 2738 pasados, 0 fallos.
- **PHPStan:** nivel 8, limpio.
- **Vitest:** 1076 tests.
- **E2E de Playwright:** 133 pasados, 0 fallos, contra `127.0.0.1:8060`.

**La tanda 2 de deuda sigue en curso en local.** Ya se commitearon el voseo del panel y la consulta
(`d91e1c7`, `d0aec78`), el chip de conexión (`2bafa86`) y el teléfono chileno en el panel (`86d37b9`).
En el árbol local hay cambios **sin commitear**, así que no están en GitHub, en estos archivos:

- `Doctor`, `ProvisionEnvironment`, `SaludDelSistema` y `OpcionesDeDespacho`;
- `PoliticaDeAvisos`, `BuscadorDePersonas`, `FotoDeTerreno` y `RespaldoConfigurado`;
- `IncidenteForm` y `CreateTurno`;
- `resources/views/consulta/formulario.blade.php`;
- varios de `resources/app-terreno/`;
- `CHANGELOG.md` y `docs/PENDIENTE.md`.

**No toques esos archivos desde la nube** hasta que esa tanda esté commiteada: el PR chocaría.

## 3. Qué NO puede hacer la nube

- **No hay Docker local:** ni MariaDB ni Redis del compose, ni la app en `127.0.0.1:8060`. Los
  objetivos del `Makefile` (`make test`, `make stan`, `make pint`) usan `docker compose exec` y **no
  sirven** en la VM.
- **No hay `.env`,** ni VPN (`ssh graneros`), ni teléfono, ni emulador Android. Tampoco keystore,
  claves VAPID, SOPS ni Vaultwarden.
- **No se corren los E2E** contra `127.0.0.1:8060`: nada de capturas, a11y medida en navegador ni
  LCP/INP. Si escribes un E2E, déjalo escrito y di que se corre en local con `BASE_URL=http://127.0.0.1:8060`.

**Lo que sí debería correr sin base de datos:**

- `./vendor/bin/pint --test`;
- `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress`;
- `npm run test:js` (Vitest), `npm run types:check` y `node --test tests/js/*.test.js`.

Para instalar dependencias: `composer install` y `npm ci`. Los paquetes `muni-graneros/*` salen de
repos VCS de GitHub (`composer.json`, `repositories`) y son **privados**: el CI los instala con el PAT
`COMPOSER_GH_TOKEN` (el secreto del repositorio), porque el token efímero del job no puede leerlos.
Si la VM no puede, dilo en vez de improvisar.

**Pest, si la VM puede levantar MariaDB.** Replica lo que hace [`.github/workflows/ci.yml`](../.github/workflows/ci.yml), no el Makefile:

1. **Base de datos:** MariaDB 11 con la base `sistema_test`, usuario `sistema`, clave `sistema_pass`.
   Redis 7 en `127.0.0.1`.
2. **Variables de entorno del proceso:** `DB_CONNECTION=mariadb`, `DB_HOST=127.0.0.1`,
   `DB_PORT=3306`, `DB_DATABASE=sistema_test`, `DB_USERNAME=sistema`, `DB_PASSWORD=sistema_pass` y
   `REDIS_HOST=127.0.0.1`.
3. **Preparar la app:** `cp .env.example .env && php artisan key:generate` crea un `.env` desechable
   desde el ejemplo. Nunca pongas un secreto en él.
4. **Migrar y correr:** `php artisan migrate --force` y después
   `php -d memory_limit=1G ./vendor/bin/pest`. El CI usa PHP 8.5 con `pdo_mysql`, `redis`, `gd`,
   `intl`, `zip`, `pcntl`, `bcmath` y `gmp`.

`phpunit.xml` fuerza `DB_DATABASE=sistema_test`, `APP_ENV=testing`, `QUEUE_CONNECTION=sync`,
`CACHE_STORE=array` y `MFA_ENABLED=false`. **No fija `DB_CONNECTION`**: sin el paso 2, Pest no sabe a qué
base conectarse. El grupo `concurrencia` lanza procesos paralelos; si falla por el entorno, repórtalo
aparte. **Si Pest no corre, di exactamente qué tests quedaron sin correr.**

## 4. Reglas del repo (resumen; manda `CLAUDE.md`)

- **Commits:** en español, explicando el porqué, sin `Co-Authored-By` ni ninguna atribución a la IA.
  Sin `--no-verify`.
- **Siempre `git commit --only -- <rutas>`:** nunca un `git add .`.
- **TDD con contraprueba:** test en rojo, implementación mínima, test en verde. Después revierte el fix
  y confirma que el test vuelve a fallar.
- **Migraciones:** solo con su SQL de revisión en `docs/migraciones/`. Nunca se aplican a producción.
- **Textos y accesibilidad:** tuteo, nunca voseo. WCAG 2.2 AA: contraste 4.5:1 y 3:1, foco visible,
  24×24 px (44×44 en terreno) y el color nunca como único portador.
- **Ley 21.719:** el vecino **nunca** ve la posición del móvil, la patente ni el código o número del
  móvil (tampoco el nombre del patrullero ni la nota interna). No se lee `.env`. Nunca hay PII en
  logs ni en fixtures.
- **Dependencias:** ninguna nueva, de Composer o de npm, sin el OK explícito de César.
- **PR:** **nunca mergear.** Abre el PR contra `fase4-completar` y ahí te detienes.

## 5. Tareas aptas para la nube (con prompt listo)

Todas empiezan igual:

> En la rama `fase4-completar`, lee `CLAUDE.md` y `docs/TRASPASO.md` y respeta sus reglas. No toques
> los archivos que el §2 lista como tanda en curso. Commits en español sin atribución IA, con
> `git commit --only`. Corre Pint, PHPStan, Vitest y los Pest que puedas, y di cuáles no corriste.
> Abre el PR contra `fase4-completar` y no mergees.

Lo que ya se cerró y **no hay que repetir**:

- `alpinejs` fuera (`6a4d41d`) y el glob de tests en el build (`1947883`);
- `aria-modal` de la infracción (`ae5fe61`), fixtures con `patentes` (`e028396`) y chip y aviso (`2bafa86`);
- candado de `salir()` (`1838e34`), test de «Ver original» (`1ce8398`) y voseo de `app/` y `resources/views` (`d0aec78`);
- manual de operadores (`docs/manual/operadores-cambios-fase4.md`) y guía del vecino (`docs/manual/guia-del-vecino-pwa.md`).

**Revisiones de solo lectura** (entregan un informe en el PR, sin tocar código):

1. *«Revisa los commits de la PWA del vecino contra `docs/superpowers/specs/2026-09-24-pwa-del-vecino-design.md`
   y `docs/superpowers/plans/2026-09-24-pwa-del-vecino-v1.md`. Lista las desviaciones con archivo:línea.»*
2. *«Audita en lectura la tabla de incidentes y la ficha del procedimiento de la Fase 4.9, los permisos
   de Shield de los recursos nuevos de esta rama y el voseo que quede fuera de `app/` y `resources/views`.»*
3. *«Cruza `docs/DESPLIEGUE.md` con el código: que cada variable, migración y comando citado exista.
   Informa lo que no exista.»*

**Deuda chica:**

4. ~~`Ayuda.tsx` con `aria-modal`~~: hecho en `ffc66a6`.
5. *«Escribe el test del tiempo de vida del token de terreno (30 días), con el valor sacado de config y
   no escrito a mano (PENDIENTE §i).»* **Antes de empezar**, revisa `git log` por si ya se hizo: estaba
   en curso en local.
6. ~~Spec E2E de la 4.9~~: hecho en `d04b182`. Destapó 3 defectos del panel, cuyo arreglo estaba en curso en
   local (§7).

**Capacitación:**

7. *«Convierte el escenario de demo en un comando o seeder que solo corra en local (backlog ítem 23,
   "simulador de turno"). Primero el spec en `docs/superpowers/specs/`, en un PR aparte.»*

**Features del backlog** ([`docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md`](superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md)).
Cada una va en dos PR: **primero el spec, después la implementación con TDD**.

- **Sala:**
  - asignar con un clic desde «Patrullas cercanas» y desde el mapa (ítem 14);
  - patrulla sugerida por tiempo real de llegada con OSRM (15);
  - aviso de patrulla detenida o sin reportar posición (16);
  - nota de traspaso de turno (17);
  - plantillas de cierre (19);
  - rombo vencido latiendo en el mapa (20);
  - leyenda de íconos (21);
  - enlace al panel (22) e indicador «hay audio» (22b);
  - atajos `A` + `1/2/3`, modo noche y vista «muro».
- **Panel:** tablero de Jefatura con el SLA mensual, informe mensual en PDF y catálogo de tipos con SLA
  y protocolo. Todo agregado, sin datos personales.
- **Web del vecino:** preguntas frecuentes y la línea de tiempo del caso en `/consultar`.
- **Infraestructura:** modo contingencia si Reverb cae y métricas de alertas sin «Enterado».

Las capturas en claro y oscuro, en móvil y escritorio, y la verificación en vivo se hacen en local.
Una pantalla nueva de la app React pasa además por v0 y por la revisión de César, también en local.

## 6. Decisiones pendientes de César (no las implementes)

Detalle en [`docs/PENDIENTE.md`](PENDIENTE.md):

- **§j «Decisiones que quedan para César»:**
  - «Desasignar» que en realidad confirma;
  - rechazar un APK viejo por versión (cambio de API);
  - `file_paths.xml`;
  - pinning TLS;
  - `REVERB_HOST` de producción.
- **«PWA del vecino …»:**
  - el trade-off de «dejar de compartir con los otros teléfonos»;
  - la purga a las 24 h de los teléfonos sin avisos;
  - que la bandeja de respuestas sea solo de jefatura, también frente al administrador técnico;
  - `RutValido` en el paquete compartido;
  - HMAC de `app.key` sin separar por propósito (necesita un plan de migración);
  - `VECINO_VAPID_ASUNTO`.
- **«Visión por foto …», D-1 a D-9:** NVR, convenio, original frente a copia, retención de capturas,
  formatos de patente, CPU del VPS, visión nativa o remota, encargos por robo y la prueba del OCR.
- **«Cierre de la Fase 4.5 …»:** el aviso del dictado del teclado, la retención de fotos a 180 días y
  la miniatura que sirve el original.
- **§4 «Decisiones de producto»:** la bitácora del vecino y el `activitylog:clean` sin `--force`.
- **Backlog que espera decisión:**
  - pánico en el APK para las patrullas cercanas (ítem 6);
  - botón de pánico ciudadano (8);
  - varios operadores repartiendo por sector (12);
  - fotos del vecino en la denuncia;
  - denuncia anónima sin RUT;
  - estadísticas públicas agregadas;
  - geocercas, chat operador–patrulla y radio de alerta.

## 7. Lo que quedó abierto al cerrar la sesión local (2026-09-25)

> **Estado al 2026-09-26 (revisión final de la Fase 4, en la nube):** los ítems 1 a 7 ya estaban
> cerrados en la rama: 1 `c1ac923`; 2 `1bd646f` + `95eaf6f`; 3 `603577c`, `a58040a`, `37b59cf`;
> 4 `0c2b27e`, `39029d7`, `aa5b7e0`; 5 `3087db5`; 6 `d103d03`, `3f3bb81`, `f32d969` (las dos
> entradas que quedaban en `DEFECTOS` de `panel-a11y-fase4.spec.ts` se quitaron en la revisión);
> 7 `2f48119`. El 8 (CHANGELOG) y el 9 (revisión final) los cerró esa revisión; su informe va en
> el PR y lo que quedó abierto está en `docs/PENDIENTE.md`, «Revisión final de la Fase 4».

La sesión local dejó varias tareas corriendo. **Antes de tomar cualquiera de estas, revisa `git log`
de la rama**: si ya hay un commit que la cierra, no la repitas. Todas siguen el prompt base del §5.

**Terminar, si no aparecen en `git log`:**

1. **Borrar la respuesta al cierre.** `docs/privacidad/decisiones-del-municipio.md` §11.3 dice que el
   vecino puede «editar o borrar» su respuesta durante 7 días. Hoy solo se puede editar. Hace falta
   un endpoint en `routes/vecino/cierre.php` que solo pueda usar el teléfono que respondió
   (`RespuestaDelVecino::esDe()`), un `Dialogo` de confirmación en `ConfirmarCierre.tsx`, la
   bitácora sin contenido y que la respuesta salga de la bandeja de moderación.
2. **Sacar el motivo de «Ver original» de la URL** (Ley 21.719). Hoy el motivo viaja en la query
   string de `fotos.original` y queda en los logs de acceso. Hay que usar una autorización de un
   solo uso en la sesión, con vida corta y atada al usuario y a la foto. Actualiza
   `tests/Feature/VerOriginalDeLaFotoTest.php`.
3. **Tres defectos del panel** que destapó `e2e/tests/panel-vision-4-9.spec.ts`:
   - el contraste de `.fi-in-placeholder` en `resources/css/filament/admin/theme.css`;
   - «Administración» ilegible en el menú móvil, que se arregla con un override en `theme.css`
     porque el origen está en laravel-muni-ui;
   - el enlace vacío de la columna «En el teléfono» en `IncidentesTable.php:168-176`.
4. **Red en la app de terreno.** Tres cambios:
   - que `anotarSincronizacion()` actualice `ultimaPeticion` cuando hubo envíos;
   - que `salir()` no fuerce `red = true`;
   - un candado para que todo aviso de red esté en `AVISOS_DE_RED`, en `resources/app-terreno/mensajes-de-error.js`.
5. **Test del token de 30 días** (ítem 5 del §5).
6. **Accesibilidad del panel en claro y oscuro** (`e2e/tests/panel-a11y-fase4.spec.ts`): si el spec
   existe, lee los `test.fail` que dejó y arregla cada defecto con TDD. Los E2E se corren en local.

**Mantenimiento de docs** (solo docs, bajo riesgo):

7. En `docs/PENDIENTE.md` §i, el ítem «Chip de conexión y aviso pueden contradecirse» tiene que
   quedar RESUELTO en `2bafa86`. Un commit con índice viejo (`2e5166c`) lo volvió a dejar abierto.
8. Cruza `CHANGELOG.md` con `git log develop..HEAD`: cada commit de código de la tanda del
   2026-09-25 tiene que tener su línea. Hubo commits con índice viejo que borraron líneas, y un
   script vació el archivo una vez. Agrega las que falten sin duplicar.

**Revisión final de la rama completa** (la más importante antes del PR a `develop`):

9. *«Haz la revisión final de toda la rama `fase4-completar` contra `develop`: spec y plan de cada
   fase (docs/superpowers/specs y plans), seguridad (IDOR, CSRF, datos personales en logs, límites),
   accesibilidad, CHANGELOG, DESPLIEGUE y PENDIENTE al día, migraciones con su SQL de revisión y
   `.env.example`. Busca también contrapruebas olvidadas (`false &&`, `if (false)`, `CONTRAPRUEBA`,
   `// roto`) y commits que reviertan trabajo ajeno. Veredicto LISTO / NO LISTO con archivo:línea.
   Solo lectura, en un informe dentro del PR.»*

**No lo hagas en la nube:** los E2E contra 8060, `npm run build` para verificar en vivo, el
teléfono o el emulador, el push y el merge.

10. **Revisión commit por commit que quedó a medias.** De la tanda del 2026-09-25 ya se aprobaron
    e028396, 6a4d41d, 1947883, 76f0ea5, c0d9597, 8c37020, 4a1272e, 2f7bff1, 5e60410, 1d90b67, 721ccdf y
    1f4f5b1. Quedaron **sin revisar**:
    - 629f20d, ad4da75 (CSP del 304), 442adad, 3eb9c75 (retención), 1a4205f, b7feb28, 1f64ad5, ed35cfc (301 cacheable),
      7b47eb6, 701d3b2 y 819753f;
    - 180e7bb se revisó solo en parte: falta confirmar que el teléfono se guarda normalizado y que un test lo
      cubre.

    Para cada uno: ¿cumple su mensaje?, ¿el test caería si se revierte?, ¿revierte trabajo ajeno?
    Revisa también todos los commits posteriores a 573eb78.
