# Auditoría del carril «release 3 de telefonía 1511» — `seguridad-graneros`

**Fecha:** 2026-12-05 · **Autor:** auditoría de preparation de carril (solo lectura; no se publicó nada, no se cambió de rama)
**Repo:** `/home/cesar/Dev/muni/seguridad-graneros` · **Base del análisis:** `origin/develop` = `2ed06cd9` (PR #424, «manual vigente ley 21.719»)

---

## 0. Veredicto en una línea

La release 3 **ya está escrita** (≈7.500 líneas en 104 archivos, 95 commits) y está en la rama `release3/telefonia-app`, pero **no es ancestro de `develop`** y le faltan cuatro cosas para aterrizar: (a) rebasing sobre el develop actual (135 commits de atraso), (b) tres archivos versionados que filtran la IP real del Xeon —incluido un archivo de producción—, (c) la transcripción en vivo **en la sala** (F5b), que vive en otra rama, y (d) el **manual del operador**, que hoy no menciona la 1511 ni una sola vez. El laboratorio Asterisk (`infra/`) es la «3b» y está deliberadamente fuera del release 3.

---

## 1. Estado real de `origin/develop`

Verificado con `git show origin/develop:<ruta>` (no con memoria):

| Artefacto | ¿Está en `origin/develop`? |
|---|---|
| `app/Models/Llamada1511.php` | **NO** |
| `app/Http/Controllers/Consola/LlamadaDeSalaController.php` | **NO** |
| `config/telefonia.php` | **NO** |
| `app/Console/Commands/SimularLlamadaTelefonica.php` | **NO** |
| `app/Http/Middleware/VerifyTelefoniaHmac.php` | **NO** |
| `routes/telefonia.php` | **NO** |
| `resources/js/consola/components/sala/BarraLlamadaEntrante.tsx` | **NO** |
| `resources/js/consola/components/sala/TarjetaLlamada1511.tsx` | **NO** |
| `infra/asterisk/**`, `infra/transcripcion-1511/**` | **NO** |

Lo único de la 1511 que sí está en `develop` es el **número configurable** (rama `bugfix/telefono-1511-configurable`, ya fusionada): `app/Support/Publico/TelefonoDeEmergencia.php`, `app/Support/TelefonoChileno.php` y `tests/Feature/Sitio/TelefonoDeSeguridadEnLasVistasTest.php`. Es decir: el público ya llama al 1511; **nadie lo atiende**.

En el manual oficial tampoco hay nada: `docs/manual/roles/operador.md` termina en `## 6. Referencias` y no menciona «1511», «llamada entrante» ni «Llamadas del»; `docs/manual/funcional/catalogo-tareas.md` tampoco. El PDF `manuales-seguridad-graneros-pdf/operador.pdf` es un snapshot viejo de ese mismo texto (sin sección 7 y sin la 1511). Confirmado con `pdftotext`.

> **NO VERIFICADO — la premisa de las «9 capturas» y las «secciones 7.x».** No encontré en `origin/develop`, en `manuales-seguridad-graneros` ni en `manuales-seguridad-graneros-pdf` ningún documento que marque 9 capturas como «no publicada» ni que tenga secciones 7.x sobre la 1511: el manual de operador llega a §6 y no menciona la 1511 en absoluto. Puede que ese estado viva en un worktree del repo de manuales o en una versión más nueva que no está en este checkout. **Lo que sí está verificado es el hueco**: el manual publicado no describe la función, así que sea cual sea el conteo exacto de capturas, la tarea de documentación es real. La cifra de 9 queda pendiente de confirmar contra la fuente real antes de escribirla en el manual.

---

## 2. Inventario de ramas y worktrees

Todas las ramas de la 1511 están **por detrás** de `origin/develop` y **ninguna** es ancestro suyo (comprobado con `git merge-base --is-ancestor`).

| Rama | Worktree | Base (merge-base con develop) | Commits | Atras de develop | Archivos | App (sin infra/planes) | `infra/` |
|---|---|---|---|---|---|---|---|
| `release3/telefonia-app` | `seg-tel-r3` | `5b9a819a` (PR #408) | 95 | 135 | 104 (+7.491/−111) | **81** | 0 |
| `feature/telefonia-1511-sala-transcripcion` | `seg-tel-f5b` | `0ec14cfc` (PR #400) | 121 | 184 | 127 (+9.750/−115) | **95** | 0 |
| `feature/telefonia-modo-laboratorio` | `seg-tel-lab` | `e266f492` | 119 | 275 | 221 (+13.609/−287) | **114** | 55 |
| `feature/telefonia-1511-lab-asterisk` | `seg-asterisk` | `a5823302` (PR #395) | 37 | 278 | 49 (+28.107) | 0 | 41 |
| `feature/telefonia-1511-asterisk-endurecido` | `seg-asterisk-endurecido` | `e266f492` | 145 | 275 | 246 (+41.475/−284) | 94 | 95 |
| `feature/telefonia-1511-transcripcion` | `seg-tel-f5` | `e266f492` | 81 | 275 | 158 (+10.109/−174) | 56 | 55 |
| `feature/telefonia-1511` | `seg-telefonia` | `e266f492` | 127 | 275 | 225 (+39.174/−284) | 94 | 76 |
| `ci/asterisk-endurecido-r2` | `asterisk-endurecido-r2` | `6c926b8b` | 10 | 85 | 71 | 0 | 69 |
| `ref/asterisk-endurecido-r2-evidencia-incompleta` | `asterisk-endurecido-r2` | `6c926b8b` | 4 | 85 | 70 | 0 | 68 |
| `wip/asterisk-endurecido-r3` | — | `e266f492` | 128 | 275 | 226 | 94 | 77 |
| `feature/healthchecks-20261127` | `hc-muni-seguridad-graneros` | — | — | — | 0 archivos de 1511 | 0 | 0 |

### 2.1 Qué parte de la 1511 tiene cada una

**`release3/telefonia-app` — «solo la app» (el release 3)**

Es la rama del release 3, creada a propósito. El commit que la define es `68c92bdb` (1-dic 08:37):

> «telefonía 1511 para el release 3: solo la app; el laboratorio Asterisk y el puente de transcripción (infra/) salen con el 3b, tras compilar Asterisk y pjproject corregidos»

Trae, completo y verificado:

- **F1 + F2 (servidor)** — modelo `app/Models/Llamada1511.php`, migraciones `2026_11_30_160000_crear_llamadas_1511` y `2026_11_30_170000_crear_transcripciones_1511`, API firmada `routes/telefonia.php` + `app/Http/Controllers/Api/Telefonia1511Controller.php` + middleware `app/Http/Middleware/VerifyTelefoniaHmac.php` (HMAC-SHA256 sobre la petición entera, sin sesión ni cookie), `app/Support/Seguridad/RedesPermitidas.php`, `app/Support/Telefonia/AjustesDeTelefonia.php` (interruptor `transcribir_llamadas`), eventos `Llamada1511Recibida/Contestada/Finalizada/Transcripcion`.
- **F3 + F3b (la Sala)** — franja «Sonando», columna «Llamadas del 1511» y botón «Registrar desde esta llamada»:
  - `resources/js/consola/components/sala/BarraLlamadaEntrante.tsx` (texto literal `Sonando` en la línea de render, y `«Sonando»` en el test `LlamadaDel1511.test.tsx`);
  - `resources/js/consola/components/sala/TarjetaLlamada1511.tsx`;
  - `resources/js/consola/sala/llamadas1511.ts`, `llamadasPuras.ts`;
  - `resources/js/consola/components/sala/Tablero.tsx` (la columna es `Llamadas del 1511`, con contador);
  - `app/Http/Controllers/Consola/LlamadaDeSalaController.php` (número completo, con permiso y bitácora sin el número);
  - `resources/js/consola/components/sala/ModalDeRegistro.tsx` (prellena el teléfono del informante).
- **F1F3 (idempotencia)** — `database/migrations/2026_12_01_100000_agregar_clave_de_envio_a_incidentes.php` con índice único; borra `app/Services/Despacho/RegistroEnCurso.php` (que `develop` aún usa en `RegistrarIncidenteController.php:…` y `RegistroDeIncidenteEnSala.php:…`, y que release3 deja de usar).
- **F5a (transcripción, servidor)** — `app/Http/Controllers/Api/TranscripcionDeLlamadaController.php`, `app/Models/Transcripcion1511.php`, middleware `TranscripcionDeLlamadasActiva`.
- **Purga y simulador** — `PurgarLlamadas1511.php`, `PurgarTranscripcionesDeLlamadas.php` y `SimularLlamadaTelefonica.php` (`php artisan telefonia:simular-llamada`, que **firma las peticiones igual que el laboratorio y las mete por el núcleo HTTP de la app**: corre el middleware de firma, el limitador y el controlador de verdad, sin Asterisk).
- **Docs de despliegue** — `docs/DESPLIEGUE.md` +129 líneas: runbook «Telefonía del 1511 (F1 y F2)» con variables, migración y política de redes.

**Lo que release3 NO tiene** (verificado archivo por archivo):

| Falta | Dónde está |
|---|---|
| Transcripción en vivo **en la Sala** (F5b): `TranscripcionDeLlamadaEnSalaController.php`, `TranscripcionEnVivo.tsx`, `sala/transcripcionEnVivo.ts`, `sala/tipos.ts`, `DemoTranscripcionDeLlamada.php`, `FragmentoDeTranscripcionData.php`, E2E `consola-sala-llamada-1511.spec.ts`, 2 tests Pest | `feature/telefonia-1511-sala-transcripcion` |
| Modo laboratorio: `app/Support/Telefonia/PoliticaDeOrigenDeLlamada.php`, `PurgarLlamadasDePrueba.php`, migración `2026_12_01_120000_agregar_es_prueba_a_llamadas_1511.php`, y las 22 líneas extra de `config/telefonia.php` (`TELEFONIA_MODO_LABORATORIO`, `TELEFONIA_ANEXOS_LAB`) | `feature/telefonia-modo-laboratorio` |
| `infra/asterisk/**` (imagen, compose, dialplan, softphone, 14 bats) y `infra/transcripcion-1511/**` (puente Python + 9 tests pytest) | `feature/telefonia-1511-modo-laboratorio`, `-lab-asterisk`, `-asterisk-endurecido`, `-transcripcion` |
| Manual del operador con la 1511 | **ninguna rama**: no existe |

### 2.2 Evidencia de verificación (en disco, sin versionar)

Cada carril tiene su `verificacion.txt` con códigos de salida reales (los planes no se versionan, la evidencia tampoco):

| Carril | Evidencia | Estado |
|---|---|---|
| `seg-tel-r3-boton` (r1) | `.superpowers/minimax/seg-tel-r3-boton/reporte.md` | **Detenido**: el borde `#ff8195` contra la franja clara `#f7dde1` daba 1,86:1 (WCAG 1.4.11 pide 3:1). Sin commit. |
| `seg-tel-r3-boton-r2` | `…/seg-tel-r3-boton-r2/reporte.md` | **Cerrado**: commit `5f561158` — el botón pasa a la variante `registrar` (`#c8102e`, 4,59:1 contra la franja) y el test `botonRegistrarContraste.test.ts` fija la regla contra `--muni-danger-bg` en claro y en oscuro. Vitest 145 archivos / 1431 tests en verde, `tsc` exit 0, fuzzer 0 ALTO, detector 0 ALTO. |
| `seg-tel-f5b-r8` | `…/seg-tel-f5b-r8/reporte.md` | **Cerrado**: el desborde de la tarjeta de transcripción se reprodujo (1440×900) y se corrigió en su causa (`li` flex + `min-h-0`); E2E `consola-sala-llamada-1511.spec.ts` con rojo antes y verde después. |
| `seg-tel-lab-r1` | `…/seg-tel-lab-r1/verificacion.txt` | **Cerrado**: 95 checks bats en verde; `red-team-fuzzer` marca 1 ALTO en `TiemposDeReaccion.php:116` que el reporte califica de falso positivo (interpolación de nombres de columna constantes). |
| `asterisk-endurecido` | `…/asterisk-endurecido/verificacion.txt` | **Cerrado**: imagen `docker.io/seguridad-graneros/asterisk-1511:endurecido` compilada, `Asterisk 20.22.0`, uid/gid `100:101`, sin `cdr_*`/`cel_*`, sin librerías faltantes. |

**Ningún `verificacion.txt` de la 1511 está versionado.** Al aterrizar la rama hay que decidir si la evidencia entra al repo o se queda fuera (la regla del repo es que los planes no se versionan; la evidencia tampoco).

---

## 3. Qué falta para que la release 3 entre a `develop`

### 3.1 Rebasing (el bloqueo número uno)

`release3/telefonia-app` está **135 commits atrás** de `origin/develop`. Solapan **cinco** archivos (intersección exacta, calculada con `comm` sobre los dos lados del diff):

- `.env.example`
- `CHANGELOG.md`
- `README.md`
- `docs/DESPLIEGUE.md`
- `resources/js/consola/components/sala/ModalDeRegistro.tsx`

Los otros ~99 archivos de la rama son **nuevos** (`A`) o tocados por archivos que `develop` no ha movido desde la base → el conflicto real es chico y acotado a cinco archivos. `routes/telefonia.php` se registra suelto desde `bootstrap/app.php:144-153` (`Route::group([], base_path('routes/telefonia.php'))`), fuera del `apiPrefix` de `withRouting()`; `routes/api.php` y `routes/web.php` no se tocan.

Ojo con un cambio de comportamiento que entra con el rebase: release3 **borra** `app/Services/Despacho/RegistroEnCurso.php` (la excepción de «otro registro con la misma clave sigue en curso»). En `develop` ese archivo lo siguen usando `app/Http/Controllers/Consola/RegistrarIncidenteController.php` y `app/Services/Despacho/RegistroDeIncidenteEnSala.php`; release3 modifica ambos, así que el merge es coherente, pero hay que revisarlo a ojo, no a ciegas.

### 3.2 Los tres archivos que filtran la IP real (esto sí entra a `develop`)

Verificado con `git show <rama>:<archivo>` (no de memoria):

| Rama | Archivo | Línea | Contenido |
|---|---|---|---|
| `release3/telefonia-app` | **`app/Support/Seguridad/RedesPermitidas.php`** | **13-14** | `Una IPv4 escrita como IPv6 mapeada (::ffff:100.88.136.51) es la misma IPv4 que 100.88.136.51` — **código de producción**, docblock |
| `release3/telefonia-app` | `.superpowers/minimax/seg-tel-f1f2/plan.md` | 17 | `TELEFONIA_URL_BASE (por ejemplo http://100.88.136.51:<puerto>/api/telefonia)` |
| `release3/telefonia-app` | `.superpowers/minimax/seg-asterisk-lab/plan.md` | 7, 17, 31, 36, 112, 128 | Tailscale del Xeon en texto |

Esto es lo que hace que la rama no se pueda mergear tal cual: la IP real del host del laboratorio **quedaría en el historial de `develop`**, y el historial no se reescribe. El plan `seg-tel-integra-webrtc-r3` (`.superpowers/minimax/seg-tel-integra-webrtc-r3/plan.md`, Tarea 2, línea 53) ya lo dice: «Cero IP personal versionada, sin excepciones», y el patrón **no debe escribirse literal en ningún archivo** (se arma por partes).

### 3.3 Los archivos que hay que portar de otras ramas

| Falta | Archivo | Rama que lo tiene |
|---|---|---|
| Transcripción en la Sala | `app/Http/Controllers/Consola/TranscripcionDeLlamadaEnSalaController.php` | `feature/telefonia-1511-sala-transcripcion` |
| | `app/Data/Telefonia/FragmentoDeTranscripcionData.php` | íd. |
| | `app/Console/Commands/DemoTranscripcionDeLlamada.php` | íd. |
| | `resources/js/consola/components/sala/TranscripcionEnVivo.tsx` (+ test) | íd. |
| | `resources/js/consola/sala/transcripcionEnVivo.ts` (+ test), `sala/tipos.ts` | íd. |
| | `e2e/tests/consola-sala-llamada-1511.spec.ts` | íd. |
| | `tests/Feature/Telefonia/TranscripcionEnLaSalaTest.php`, `DemoTranscripcionTest.php` | íd. |
| Modo laboratorio (3b) | `app/Support/Telefonia/PoliticaDeOrigenDeLlamada.php`, `app/Console/Commands/PurgarLlamadasDePrueba.php`, migración `2026_12_01_120000_agregar_es_prueba_a_llamadas_1511.php` | `feature/telefonia-modo-laboratorio` |
| Laboratorio Asterisk | `infra/asterisk/**` (49-95 archivos según la rama), `infra/transcripcion-1511/**` | `-modo-laboratorio`, `-lab-asterisk`, `-asterisk-endurecido`, `-transcripcion` |

### 3.4 Lo que no existe en ninguna rama

- **El manual del operador con la 1511.** release3 **no toca `docs/manual/` en absoluto** (lo único que toca bajo `docs/` es `DESPLIEGUE.md`). Verificado: `git show origin/develop:docs/manual/roles/operador.md | grep -i "1511"` → vacío.
- **El CHANGELOG de la release**: release3 ya tiene las entradas de la 1511 («Telefonía del 1511 (segunda casa, F1-F3)», «El sitio público mostraba 1402…»), pero están bajo `## [Sin publicar]`; hay que cerrarlas al liberar.
- **`README.md`**: release3 lo modifica, pero el diff **no menciona la 1511**.

### 3.5 Dependencias de despliegue (no de código)

De `docs/DESPLIEGUE.md` (runbook que ya está en la rama):

- `TELEFONIA_HMAC_SECRETO` — mismo valor en el `.env` del servidor y en `infra/asterisk/.env`. Sin él **la API rechaza todo (401)**; no hay modo abierto.
- `TELEFONIA_REDES` — por omisión `127.0.0.1/32,100.64.0.0/10`. En producción debe ser **sólo la VLAN de voz** (`TELEFONIA_REDES=10.42.0.0/24` es el ejemplo del runbook). **Es un dato de la red municipal que hay que confirmar, no copiar.**
- `TELEFONIA_HMAC_VENTANA_SEGUNDOS=60`, `TELEFONIA_POR_MINUTO=120`, `TELEFONIA_POR_HORA=2000`, `TELEFONIA_TRANSCRIPCION_POR_MINUTO=300`.
- Migración `2026_11_30_160000_crear_llamadas_1511`: **a mano**, con `APLICAR_MIGRACIONES=true`; el entrypoint de producción no migra solo.
- Tras cambiar variables: rehacer `config:cache` y recargar Octane.
- `grabacion_path` existe pero **siempre va en null**: la grabación está apagada (y lo debe seguir: Ley 21.719).

---

## 4. Las trampas (verificadas en el código)

### Trampa A — La IP y el nombre de host reales del Xeon

**Valor real:** `100.88.136.51` (Tailscale del Xeon) y `xeon-x99.tail864b6d.ts.net`.
**Sustitución ya existente:** `100.64.0.10` y `laboratorio.tailnet.example`.

Ramas con la IP/host **reales** en archivos versionados (conteo por archivo, `git show <rama>:<archivo>`):

| Rama | Archivos con fuga | Detalle |
|---|---|---|
| `feature/telefonia-1511-asterisk-endurecido` | **25** | `infra/asterisk/{README.md, CUTOVER_GTD.md, entrypoint.sh, docker-compose.tailscale.yml, scripts/certificado-lab.sh, scripts/llamada-wss-prueba.py, scripts/registro-wss-prueba.py, scripts/validar-publicacion.sh, softphone/app.js, softphone/index.html, tests/hook.bats, tests/humo.sh, tests/infra.bats, tests/publicacion.bats, tests/softphone-configuracion.cjs, tests/softphone.bats, tests/webrtc.bats}`, `infra/transcripcion-1511/tests/test_destino.py`, `app/Support/Seguridad/RedesPermitidas.php`, 5 planes bajo `.superpowers/` |
| `feature/telefonia-1511-lab-asterisk` | **17** | los mismos `infra/asterisk/**` (sin `docker-compose.tailscale.yml` ni `publicacion.bats`) + 2 planes |
| `feature/telefonia-modo-laboratorio` | **13** | `infra/asterisk/**` + `infra/transcripcion-1511/tests/test_destino.py` + `app/Support/Seguridad/RedesPermitidas.php` + `docs/DESPLIEGUE.md` + 3 planes |
| `feature/telefonia-1511` | 19 | (id. asterisk-endurecido, sin la imagen endurecida) |
| `release3/telefonia-app` | **3** | `app/Support/Seguridad/RedesPermitidas.php`, `seg-tel-f1f2/plan.md`, `seg-asterisk-lab/plan.md` |

Ramas con la **sustitución ya aplicada** (cero IP real, cero host real):

- `ci/asterisk-endurecido-r2` (HEAD `ebd0e471`) — 69 archivos de `infra/`, **todos** con `100.64.0.10` / `laboratorio.tailnet.example`.
- `ref/asterisk-endurecido-r2-evidencia-incompleta` (HEAD `2f5f69ff`) — 68 archivos, idéntico.

Los dos commits que hacen el cambio:

- **`8ce2cc14`** «asterisk: la IP de tailnet de ejemplo reemplaza a la del Xeon en todo el árbol (regla: ninguna IP personal publicada)» — solo en `ci/asterisk-endurecido-r2`.
- **`3469ee52`** «asterisk: nombre de host de tailnet de ejemplo en vez del del Xeon (regla: nada que ubique al servidor en lo publicado)» (3-dic 14:37) — solo en `ci/asterisk-endurecido-r2`. Reemplaza `wss://xeon-x99.tail864b6d.ts.net:8089` por `wss://laboratorio.tailnet.example:8089` en el CSP de `infra/asterisk/softphone/index.html:7`, y además saca de `humo.sh` la ruta del cliente de REGISTER (una ruta de directorio personal tampoco puede quedar versionada). Añade `infra/asterisk/tests/publicacion.bats` (18 líneas) que **falla si el id de la tailnet o una ruta personal vuelven a un archivo versionado**.

`d245260c` es el mismo cambio de IP en la rama `ref/…` (rama espejo, base `6c926b8b`, solo CI).

**Conclusión de la trampa A:** la sustitución existe y está probada, pero **está en las ramas de CI**, no en las ramas de trabajo. Para la 3b hay que **portar `8ce2cc14` + `3469ee52`** a la rama del laboratorio, y para el release 3 hay que arreglar **los tres archivos** (uno de producción) querelease3 sí lleva.

### Trampa B — El commit del softphone que falta

- **`5c1f0a31`** «fix(telefonia): el softphone no registra antes de que el transporte conecte» (1-dic 19:24). Quita **`ua.register()`** de `infra/asterisk/softphone/app.js:278`, justo después de `ua.start()` (asíncrono): el REGISTER salía sin transporte conectado, JsSIP emitía `registrationFailed` sin respuesta SIP (código 0) y el manejador detenía el UA, cerrando el WebSocket antes de establecerse. Con `register: true` en `infra/asterisk/softphone/configuracion.js:15`, JsSIP se registra solo cuando el transporte conecta. El commit añade además 11 líneas a `infra/asterisk/tests/softphone.bats`.
- **Está en una sola rama: `feature/telefonia-1511-lab-asterisk`.**
- **Falta en** `feature/telefonia-1511` (HEAD `021f7d91`), `feature/telefonia-1511-asterisk-endurecido` (HEAD `937102d6`), `ci/asterisk-endurecido-r2`, `ref/asterisk-endurecido-r2-evidencia-incompleta` y `wip/asterisk-endurecido-r3`.

Verificado por conteo de `ua.register()` en el archivo de cada rama: `feature/telefonia-1511-lab-asterisk` → **0**; las otras cinco → **1**.

**Conclusión de la trampa B:** la rama del laboratorio endurecido (`-asterisk-endurecido`), que es la que tiene la imagen compilada y validada, **arrastra el bug de registro**. Hay que portar `5c1f0a31` (o el equivalente) antes de dar por bueno el softphone.

---

## 5. Plan del carril

> **Slug propuesto:** `seg-tel-r3-app` (kebab-case, un carril = un slug).
> **Rama de trabajo:** `release3/telefonia-app` rebaseada sobre `origin/develop` — **no** crear una rama nueva desde cero: el trabajo ya está escrito y verificado.
> **S:** `$S = ~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
> **Docker:** no se necesita. **No** se usa `carga-segura` para más de un trabajo a la vez (`CARGA_MAX_TRABAJOS`).

### Objetivo

Que la release 3 de la telefonía 1511 (la parte de la app: registro de llamadas, API firmada, y la llamada del 1511 en la Sala con su franja «Sonando», su columna «Llamadas del 1511» y su botón «Registrar desde esta llamada») entre a `develop` **por el flujo único** (plan sellado → MiniMax construye → revisión de arquitecto → cierre), sin filtrar la IP real del laboratorio, y con el manual del operador describiendo la función que queda publicada.

### Alcance

- Rebase/merge de `release3/telefonia-app` sobre `origin/develop` y resolución de los cinco archivos solapados.
- Saneado de la IP real en los tres archivos versionados que release3 lleva.
- Regeneración de `resources/js/consola/types/generated.d.ts` desde las Data classes (nunca a mano).
- Puerto de la transcripción en vivo en la Sala (F5b) desde `feature/telefonia-1511-sala-transcripcion`.
- Documentación: manual del operador (sección 7.x), catálogo de tareas, CHANGELOG cerrado, `docs/DESPLIEGUE.md` revisado con la red de voz real.
- Verificación completa (Pest, Vitest, `tsc --noEmit`, PHPStan 8, fuzzer, detector de patrones, suite en GitHub).

### Fuera de alcance

- **El laboratorio Asterisk y el puente de transcripción (`infra/`)** — eso es la **3b**, otra rama y otro carril.
- **El modo laboratorio** (`PoliticaDeOrigenDeLlamada`, `PurgarLlamadasDePrueba`, `es_prueba`, `TELEFONIA_MODO_LABORATORIO`): es 3b.
- **El troncal GTD, el cutover a la central y el PJSIP real**: dependen de la central telefónica y los decide César.
- **La grabación de llamadas**: apagada, y no entra en esta release.
- **La app de terreno (flota)**: no trae 1511 y no se le agrega nada en este carril.
- Push, PR y merge: los hace el arquitecto al final.

### Tarea 1 — La rama de la release 3 se apoya en el develop actual

**Diagnóstico.** `release3/telefonia-app` (HEAD `6c1d5982`) tiene su base en `5b9a819a` y está **135 commits** atrás de `origin/develop` (`2ed06cd9`). Solapan cinco archivos: `.env.example`, `CHANGELOG.md`, `README.md`, `docs/DESPLIEGUE.md`, `resources/js/consola/components/sala/ModalDeRegistro.tsx`. La rama **borra** `app/Services/Despacho/RegistroEnCurso.php`, que `develop` todavía usa en `app/Http/Controllers/Consola/RegistrarIncidenteController.php` y `app/Services/Despacho/RegistroDeIncidenteEnSala.php`.

**Qué hacer.** Traer `origin/develop` a la rama y resolver los cinco solapamientos **a mano**, no con `ours`/`theirs`: el CHANGELOG debe quedar con las entradas de `develop` **y** las de la 1511; `docs/DESPLIEGUE.md` con el runbook de la 1511 **y** lo que develop haya añadido; `.env.example` con las variables `TELEFONIA_*`; `ModalDeRegistro.tsx` con el prellenado de la llamada y los cambios de develop. Revisar que ningún archivo que use `RegistroEnCurso` quede referencias.

**Test de aceptación.** (a) `git merge-base --is-ancestor origin/develop HEAD` es verde; (b) el árbol contiene los 33 archivos nuevos de la 1511 y los 5 solapados tienen el contenido combinado; (c) `grep -R "RegistroEnCurso" app/ resources/` no devuelve nada y `composer dump-autoload` no deja clases huérfanas; (d) `vendor/bin/pest tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php tests/Unit/Services/RegistroDeIncidenteEnSalaTest.php` en verde.

**Verificación.**
```
bash $S/verificar.sh seg-tel-r3-app 1 'git merge-base --is-ancestor origin/develop HEAD && test -f app/Models/Llamada1511.php && test -f routes/telefonia.php && ! grep -rq "RegistroEnCurso" app/ resources/ && vendor/bin/pest tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php tests/Unit/Services/RegistroDeIncidenteEnSalaTest.php'
```

### Tarea 2 — Cero IP ni nombre de host del laboratorio en lo versionado

**Diagnóstico.** Tres archivos versionados de `release3/telefonia-app` llevan la IP real del Xeon: `app/Support/Seguridad/RedesPermitidas.php:13-14` (docblock de producción), `.superpowers/minimax/seg-tel-f1f2/plan.md:17` y `.superpowers/minimax/seg-asterisk-lab/plan.md:7,17,31,36,112,128`. El patrón **no se escribe literal en ningún archivo** (se arma por partes en el comando y en el test, como pide el plan `seg-tel-integra-webrtc-r3`, Tarea 2, línea 53).

**Qué hacer.** Sustituir por el valor de ejemplo del rango CGNAT (`100.64.0.10`) y por `laboratorio.tailnet.example` para el nombre de host. Añadir un test que recorra `git ls-files` y falle si el patrón armado reaparece en cualquier archivo versionado (el mismo criterio que `infra/asterisk/tests/publicacion.bats`, pero para toda la rama, sin excepciones).

**Test de aceptación.** `tests/Feature/Telefonia/NingunaIpDelLaboratorioVersionadaTest.php`: arma el patrón por partes, recorre `git ls-files` y afirma que ningún archivo lo contiene; y además que `app/Support/Seguridad/RedesPermitidas.php` no lo contenga.

**Verificación.**
```
bash $S/verificar.sh seg-tel-r3-app 2 'IP=$(printf %s%d.%s 100 88 136.51); HOST=$(printf %s.%s xeon-x99 tail864b6d.ts.net); test -z "$(git grep -Il -e "$IP" -e "$HOST" -- .)" && vendor/bin/pest tests/Feature/Telefonia/NingunaIpDelLaboratorioVersionadaTest.php'
```

### Tarea 3 — Los tipos de TypeScript se regeneran, no se escriben a mano

**Diagnóstico.** `resources/js/consola/types/generated.d.ts` viene modificado en la rama (relación con las Data classes). Rebasado sobre develop, puede quedar desalineado. Los tipos **se generan** desde las Data classes (`spatie/laravel-data` + `typescript-transformer`), nunca a mano.

**Qué hacer.** Regenerar el archivo con el comando del repo y revisar el diff: deben aparecer los tipos de `Llamada1511`/`Llamada1511Data` y ninguno de develop puede perderse.

**Test de aceptación.** `npx tsc --noEmit` en verde y el archivo generado contiene los tipos de la 1511.

**Verificación.**
```
bash $S/verificar.sh seg-tel-r3-app 3 'npx tsc --noEmit && grep -q "Llamada1511" resources/js/consola/types/generated.d.ts'
```

### Tarea 4 — La Sala con la llamada del 1511, en verde

**Diagnóstico.** Franja «Sonando» (`resources/js/consola/components/sala/BarraLlamadaEntrante.tsx`), columna «Llamadas del 1511» (`Tablero.tsx`), botón «Registrar desde esta llamada» (`TarjetaLlamada1511.tsx`, `ModalDeRegistro.tsx`) y sus tests (`LlamadaDel1511.test.tsx`, `ModalDeRegistro.llamada.test.tsx`, `Sala.llamadaDel1511.test.tsx`, `llamadas1511.test.tsx`, `botonRegistrarContraste.test.ts`, `BarraDeSala.registrar.test.tsx`).

**Qué hacer.** Nada nuevo: correr la suite y arreglar lo que el rebase rompa. La variante del botón ya es la `registrar` (commit `5f561158`) y el test de contraste ya mide contra `--muni-danger-bg` en claro y en oscuro; verificar que sigue verde tras el rebase.

**Test de aceptación.** `npx vitest run resources/js/consola` en verde (145 archivos / 1431 tests según la última corrida) y `npx tsc --noEmit` en verde.

**Verificación.**
```
bash $S/verificar.sh seg-tel-r3-app 4 'npx tsc --noEmit && npx vitest run resources/js/consola'
```

### Tarea 5 — El backend de la 1511, en verde sobre develop

**Diagnóstico.** Siete archivos de test nuevos en `tests/Feature/Telefonia/` (`ApiFirmadaDeTelefoniaTest`, `Llamadas1511Test`, `LlamadaEnLaSalaTest`, `PurgaDeLlamadas1511Test`, `TranscripcionTest`, `AjustesDeTelefoniaTest`) más `tests/Feature/Despacho/ClaveDeEnvioDeIncidentesTest.php`.

**Qué hacer.** Correr la suite focal. Si el rebase cambió algo del dominio de incidentes (que es lo único que `develop` sí movió desde la base), arreglarlo acá.

**Test de aceptación.** `vendor/bin/pest tests/Feature/Telefonia tests/Feature/Despacho/ClaveDeEnvioDeIncidentesTest.php` en verde, con **aserciones reales** (sin `skip`) y sin depender del `.env` local.

**Verificación.**
```
bash $S/verificar.sh seg-tel-r3-app 5 'vendor/bin/pest tests/Feature/Telefonia tests/Feature/Despacho/ClaveDeEnvioDeIncidentesTest.php'
```

### Tarea 6 — La transcripción en vivo llega a la Sala (F5b)

**Diagnóstico.** release3 trae la transcripción **en el servidor** (`TranscripcionDeLlamadaController`, `Transcripcion1511`, evento `Llamada1511Transcripcion`, middleware `TranscripcionDeLlamadasActiva`), pero **la Sala no la dibuja**: `grep -i transcri` sobre `useSalaEnVivo.ts`, `Tablero.tsx`, `TarjetaLlamada1511.tsx` y `llamadas1511.ts` **no devuelve nada** en release3. El componente vive en `feature/telefonia-1511-sala-transcripcion`.

**Qué hacer.** Portar del carril F5b: `app/Http/Controllers/Consola/TranscripcionDeLlamadaEnSalaController.php`, `app/Data/Telefonia/FragmentoDeTranscripcionData.php`, `app/Console/Commands/DemoTranscripcionDeLlamada.php`, `resources/js/consola/components/sala/TranscripcionEnVivo.tsx` (+ test), `resources/js/consola/sala/transcripcionEnVivo.ts` (+ test), `resources/js/consola/sala/tipos.ts`, el E2E `e2e/tests/consola-sala-llamada-1511.spec.ts` y los tests Pest `TranscripcionEnLaSalaTest.php` + `DemoTranscripcionTest.php`. Más los ajustes de `TarjetaLlamada1511.tsx`, `Tablero.tsx`, `Sala.tsx`, `llamadas1511.ts`, `llamadasPuras.ts`, `store.ts`, `useSalaEnVivo.ts`, `routes/consola/llamadas.php`, `config/ziggy.php` y `resources/css/consola.css` (+9 líneas).

**Decisión de César antes de esta tarea:** si F5b entra en el release 3 o se deja para la 3b (ver §7).

**Test de aceptación.** `TranscripcionEnLaSalaTest.php` en verde; `npx vitest run resources/js/consola/sala/transcripcionEnVivo.test.tsx` en verde; el E2E `consola-sala-llamada-1511.spec.ts` con la tarjeta dentro del `ul` (sin desborde) en escritorio 1440×900.

**Verificación.**
```
bash $S/verificar.sh seg-tel-r3-app 6 'vendor/bin/pest tests/Feature/Telefonia/TranscripcionEnLaSalaTest.php tests/Feature/Telefonia/DemoTranscripcionTest.php && npx vitest run resources/js/consola/sala/transcripcionEnVivo.test.tsx resources/js/consola/components/sala/TranscripcionEnVivo.test.tsx'
```

### Tarea 7 — El manual del operador describe la 1511 (y sus capturas)

**Diagnóstico.** `docs/manual/roles/operador.md` termina en `## 6. Referencias` y no menciona la 1511, ni la franja «Sonando», ni la columna «Llamadas del 1511», ni el botón «Registrar desde esta llamada». El catálogo de tareas tampoco. El PDF `manuales-seguridad-graneros-pdf/operador.pdf` es un snapshot viejo. release3 **no toca `docs/manual/`**.

**Qué hacer.** Escribir la sección 7.x del manual del operador (una por función: la llamada que suena, la tarjeta con el número, el botón «Registrar desde esta llamada», la transcripción en vivo si entra) y la entrada en `docs/manual/funcional/catalogo-tareas.md`. Tomar las capturas que el manual declara «no publicada» (9) del entorno de demostración, en escritorio y móvil, claro y oscuro, y dejarlas en `docs/manual/img/roles/operador/`. Regenerar el PDF con `informe-graneros` (nunca una plantilla propia).

**Test de aceptación.** `tests/Feature/DocumentacionAlDiaTest.php` (ya existe en develop) en verde; más un test nuevo que exija que el manual del operador mencione la 1511 y que las capturas declaradas existan en `docs/manual/img/roles/operador/`.

**Verificación.**
```
bash $S/verificar.sh seg-tel-r3-app 7 'vendor/bin/pest tests/Feature/DocumentacionAlDiaTest.php && grep -q "1511" docs/manual/roles/operador.md'
```

### Tarea 8 — Cierre: CHANGELOG, runbook y verificación completa

**Qué hacer.** Cerrar el CHANGELOG (`## [Sin publicar]` → release), dejar el runbook de `docs/DESPLIEGUE.md` con la **VLAN de voz real** (no el ejemplo), y correr la verificación completa.

**Verificación final.**
```
bash $S/verificar.sh seg-tel-r3-app final 'vendor/bin/pest && npx tsc --noEmit && npx vitest run resources/js/consola && ~/bin/carga-segura seg-r3-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh seg-tel-r3-app final 'red-team-fuzzer .'
bash $S/verificar.sh seg-tel-r3-app final 'universal-pattern-detector --with-semgrep .'
```
Y la suite completa en GitHub sobre el commit publicado (skill «Suites en GitHub» / `ci-github.sh`), porque el Xeon no es el lugar de la suite completa.

### Dependencias externas del carril

| Dependencia | Qué necesita | Quién la resuelve |
|---|---|---|
| **Asterisk (la 3b)** | La imagen endurecida ya está compilada y validada (`asterisk-1511:endurecido`, 20.22.0). Falta el commit del softphone (`5c1f0a31`) y la sustitución de IP/host (`8ce2cc14` + `3469ee52`). | carril 3b |
| **Tailscale** | «HTTPS Certificates» **no** está activado en la tailnet: `tailscale cert xeon-x99.tail864b6d.ts.net` falla con «your Tailscale account does not support getting TLS certs». Por eso el certificado se monta por archivo. | **César** (consola de Tailscale) |
| **Laboratorio de la central 1511** | Extensión 999 (origen) y 101web (sala), y el anexo de destino. El softphone sirve en `https://<host>:8089/static/softphone/`. | 3b |
| **Red de voz (VLAN)** | `TELEFONIA_REDES` en producción. El runbook pone `10.42.0.0/24` como ejemplo: **no se copia sin confirmar**. | **César / central** |
| **Secreto HMAC compartido** | `TELEFONIA_HMAC_SECRETO` idéntico en el `.env` del servidor y en `infra/asterisk/.env`. Sin él la API rechaza todo. | despliegue |
| **Central telefónica 1511** | El troncal GTD, `GTD_DID`, `GTD_SBC_IP`, el ACL y el cutover. Nada de esto es del release 3. | **César / GTD** |

---

## 6. Riesgos

### 6.1 La flota (los teléfonos de la patrulla)

**Hecho verificado: la app de terreno NO tiene 1511 en ninguna rama.** El diff contra `develop` de `release3/telefonia-app`, `feature/telefonia-1511`, `feature/telefonia-1511-sala-transcripcion` y `feature/telefonia-modo-laboratorio` sobre `resources/app-terreno` es de **0 archivos** en las cuatro.

Consecuencias:

- Un vecino llama al 1511 → la llamada **suena en la Sala** (franja «Sonando»), **no** en el teléfono de la patrulla. La app de terreno no tiene ningún camino de la 1511: ni vibración, ni notificación, ni pantallita de llamada entrante.
- **¿Puede el servidor publicar la 1511 sin la app?** **Sí, y de forma limpia.** La 1511 no necesita la app de terreno para existir: el servidor recibe la llamada por la API firmada (`routes/telefonia.php`), la registra y la difunde por el canal `central.telefonia`; la Sala la ve y el operador la atiende. La app de terreno es, hoy, un **cliente opcional más** de ese mismo sistema. Y para probar sin Asterisk está el simulador `php artisan telefonia:simular-llamada`, que firma y mete la petición por el núcleo HTTP de la app.
  - **Matiz importante:** el simulador y la API existen, pero **en desarrollo no entra ninguna llamada real** mientras no haya Asterisk desplegado (3b) y mientras `TELEFONIA_HMAC_SECRETO` y `TELEFONIA_REDES` no estén puestos en el servidor. Publicar la app sin la 3b deja la 1511 **operable pero sin origen**: solo se ven las llamadas simuladas.
- El riesgo real de la flota es de **operación, no de código**: el rol de patrulla no tiene la 1511 en su app, así que el operador de la Sala tiene que **derivar** la llamada al móvil por otro canal (radio, teléfono). Si el municipio espera que el teléfono de la patrulla suene, esa expectativa hay que dejarla por escrito o hay que abrir un carril de app de terreno.
- La app de terreno tampoco recibe la **transcripción**: la transcripción vive en la Sala. Si la 1511 debe llegar al móvil del patrullero, es un carril aparte (push + llamada entrante en la PWA del terreno), y no está en ningún plan.

### 6.2 La Sala, si el panel no trae la franja

- **La franja no es opcional dentro del release 3**: `BarraLlamadaEntrante.tsx` (el «Sonando»), `TarjetaLlamada1511.tsx` (la tarjeta de la llamada) y la columna «Llamadas del 1511» en `Tablero.tsx` son **la mitad del valor de la función**. Sin ellos, la 1511 registra llamadas que **nadie ve**: el operador pierde la llamada entrante y el número.
- Si la app se publica sin la franja, el sistema queda en una situación peligrosa por silencio: la llamada entra, se registra, se guarda 180 días (`telefonia.llamadas_dias`), y **no aparece en ningún lado**. Hay que evitar esa asymetría: o entra la franja con la app, o la API de la 1511 **no se habilita** en producción (el interruptor / la variable de red / el secreto) hasta que la fringe esté.
- **Dato de diseño ya resuelto** (no rehacer): el botón «Registrar desde esta llamada» usa la variante `registrar` (rojo profundo `#c8102e`), no la `peligro` (rosado), porque la rosada daba 1,86:1 contra la franja clara `#f7dde1` (WCAG 1.4.11 exige 3:1). El test `botonRegistrarContraste.test.ts` lo fija en claro y en oscuro.
- La franja **no** muestra el número completo al azar: el número se pide bajo permiso (`LlamadaDeSalaController`, `Gate::authorize('viewAny', Incidente::class)`) y la bitácora guarda `numero_consultado` **sin** el número (Ley 21.719). Mantener eso.
- Riesgo de accesibilidad ya medido y cerrado: «Sonando» tiene **icono y texto**, no solo color.

### 6.3 Qué necesita la central telefónica

- El **trunk GTD**: `GTD_DID` (numérico, con `+` inicial y solo dígitos), `GTD_SBC_IP` (IPv4 válida), `GTD_TRUNK` — el ACL debe permitir **sólo** `GTD_SBC_IP/32`; sin `GTD_SBC_IP` el troncal no acepta a nadie (laboratorio). `pjsip_gtd_identify.conf.tpl` y `CUTOVER_GTD.md` lo describen.
- El **anexo de destino** y el **horario vigente**: `GET /api/telefonia/horario` existe para que el laboratorio decida localmente; la central tiene que confirmar el horario de atención y a qué anexo se enruta cada llamada.
- **El identificador de la llamada**: el `call_id` de Asterisk es la clave de idempotencia (índice único en `llamadas_1511`); si la central lo entrega distinto entre troncales, la idempotencia se rompe y la sala ve llamadas duplicadas.
- **La puerta de la red**: la VLAN de voz (la red de la central) tiene que existir y estar en `TELEFONIA_REDES`. Sin ella, la API rechaza por red **antes** de mirar la firma.
- **El módulo UNISTIM**: la imagen endurecida lo desactiva (`u1` en `modules.conf`), porque `chan_unistim` tiene CVE-2026-57194. Si la central exige UNISTIM, hay que cambiar de imagen y revisar la CVE.
- **La grabación**: está apagada y la columna `grabacion_path` siempre va en null. Si la central exige grabación, es un carril aparte con su acto administrativo (Ley 21.719: finalidad y base de licitud).

### 6.4 Riesgos del carril en sí

| Riesgo | Mitigación |
|---|---|
| La rama está 135 commits atrás y toca 5 archivos que develop también movió | Intersección medida: 5 archivos. Resolver a mano y con test, nunca `ours`/`theirs` |
| La IP real queda en el historial de `develop` (no se reescribe) | Tarea 2 **antes** de la Tarea 1 (que es la que mergearía) — o, mejor, Tarea 2 en la rama y Tarea 1 después |
| release3 borra `RegistroEnCurso`, que develop usa | Revisarlo en la Tarea 1 con test de la sala |
| Los tipos TS generados pueden quedar desalineados | Tarea 3 los regenera desde las Data classes |
| El plan `seg-tel-r3-boton` r1 quedó a medias y su r2 está en otra worktree | La r2 **está aplicada** (commit `5f561158`) y verificada; no rehacerla |
| El simulador permite probar la 1511 sin Asterisk | Bueno para el release 3; **no** usarlo como prueba de que la central funciona |
| La transcripción es la función más invasiva en datos (voz del vecino) | `transcripciones_dias = 180` es **propuesta**, no decisión; el acto administrativo define el plazo. El interruptor `transcribir_llamadas` debe quedar **apagado** por omisión |

---

## 7. Lo que depende de una persona (César)

1. **¿La 1511 entra ahora o espera a la release de la app de terreno?**
   - **Mi recomendación: entra ahora, sola.** No bloquea nada de la app de terreno (0 archivos overlapped) y el manual oficial puede publicarse con la función real. Lo que hay que decidir es qué **documenta** el manual: si la 1511 se atiende en la Sala (y el manual lo dice así), la flota no necesita la 1511 para que esto sea coherente. Si el municipio espera que el móvil suene, entonces sí conviene esperar o abrir el carril de la app de terreno.
2. **¿F5b (transcripción en vivo en la Sala) entra en el release 3 o se va a la 3b?**
   - Es voz del vecino guardada como texto: la función de mayor sensibilidad de todo el carril. El servidor ya está (F5a). Si entra, hay que fijar el plazo real (`transcripciones_dias`) y dejar el interruptor apagado por omisión.
3. **¿El modo laboratorio y el `infra/` entran ahora o en la 3b?**
   - El commit `68c92bdb` ya decidió «solo la app» y dejó la 3b para después. Si se adelanta, hay que portar los tres commits de las trampas (`8ce2cc14`, `3469ee52`, `5c1f0a31`) y decidir qué pasa con el laboratorio: **¿se mantiene como laboratorio o se cortaoveriza al tronco GTD?** Ese es el corte que pide la central.
4. **La VLAN de voz**: `TELEFONIA_REDES` en producción. Hay que confirmarla con la red municipal. El runbook pone `10.42.0.0/24` como ejemplo y avisa explícitamente de no copiarlo sin revisar.
5. **«HTTPS Certificates» de Tailscale**: sin eso, el certificado del laboratorio se autogenera y el navegador lo avisa. Hay que decidir si se activa en la tailnet.
6. **El manual**: si el manual oficial debe incluir las 9 capturas ahora, hace falta una corrida de capturas contra un entorno con la 1511 encendida (la demo). Si no, la función se documenta sin capturas y las 9 quedan como «no publicada» en la release siguiente.

---

## Anexo — Comandos usados en la auditoría (reproducibles)

```bash
cd /home/cesar/Dev/muni/seguridad-graneros
git worktree list
git branch -r | grep -iE "telefon|1511|asterisk"
git merge-base --is-ancestor <rama> origin/develop     # ninguna de la 1511 lo es
git merge-base origin/develop <rama>                    # base de cada rama
git rev-list --count <base>..<rama>                     # commits
git diff --name-only <base>..<rama> | wc -l             # archivos
git diff --shortstat <base>..<rama>                     # tamaño
git show <rama>:<archivo> | grep -n "100.88.136.51"     # fuga de IP real
git show <rama>:<archivo> | grep -n "ua.register()"     # trampa del softphone
git for-each-ref --contains <commit> refs/heads        # quién tiene un commit
git log --all --oneline -S'100.64.0.10' -- infra/asterisk
```

Todos los comandos se corrieron en modo lectura. **No se publicó nada, no se hizo push, no se cambió de rama, no se modificó ningún archivo del repo.** Este informe es el único archivo escrito.
