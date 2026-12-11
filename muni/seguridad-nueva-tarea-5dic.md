# seguridad-graneros — estado de lo pendiente y próximo carril (5-dic-2026)

> Documento de arquitectura. Solo lectura sobre el repo: no se cambió código ni se tocó GitHub.
> **Base de verificación:** `origin/develop` = `b398cc00` (cabeza de PR #415) y `origin/main` = `b433ff78`
> (PR #407), leídos con `git show origin/develop:<ruta>` / `git grep … origin/develop`.
> PR #396 (minimización de la evidencia de cédula) **fusionado a `develop` el 5-dic 04:00 UTC** (`b398cc00`),
> **todavía no está en `main`**. PR #415 (release) **abierto** al momento de escribir esto.
> Ley 21.719: verificada contra fuentes externas (BCN idNorma 1230520; análisis de Garrigues, Alessandri
> Legal, Cubillos Lama) — la **Ley 21.855** (D.O. 23-nov-2026) postpone la entrada en vigor de la 21.719
> al **15 de octubre de 2027**. Hoy rige la **Ley 19.628**.

---

## Estado de lo pendiente

Dueño: **YA** = se puede hacer y verificar en el repo sin esperar a nadie · **CÉSAR** · **DIRECCIÓN**
(Seguridad Pública) · **JURÍDICA**.

### YA — verificable en el repo, sin dependencia externa

| # | Pendiente | Dueño | Riesgo | Estado real verificado en código |
|---|---|---|---|---|
| 1 | **3 textos públicos afirman que la 21.719 ya se aplica** | YA | **ALTO (legal)** | **VERIFICADO-PENDIENTE.** `resources/views/components/sitio/pie.blade.php:23`, `resources/views/components/denuncia/marco.blade.php:170`, `resources/js/publico/components/denuncia/Marco.tsx:253`. Formato usado: «se tratan **según la Ley 21.719**» / «**de acuerdo con la Ley 21.719**». Hoy la 21.719 no está en vigor → el municipio afirma ante el público una base legal que no rige. Fórmula correcta ya decidida en el proyecto: «el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027» |
| 2 | **26 menciones de 21.719 en los manuales por rol** + 9 en `catalogo-tareas.md` | YA | MEDIO | **VERIFICADO-PENDIENTE.** `docs/manual/roles/{administrador 8, jefatura 4, operador 3, patrullero 2, vecino 3, supervisor 3, afectado 1, telefono-del-patrullero 1, puesta-en-marcha-telefono 1}` = 26; `docs/manual/funcional/catalogo-tareas.md` = 9, una de ellas cita textual del pie (`catalogo-tareas.md:132`) |
| 3 | **Dos documentos internos con la fecha de vigencia equivocada** | YA | MEDIO | **VERIFICADO-PENDIENTE.** `docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md:209-215` dice «1 de diciembre de 2026» y «prórroga a 1-dic-2027»; `docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md:561` dice «vigencia 1-dic-2026, con prórroga en discusión». Las dos fechas están derogadas por la Ley 21.855 |
| 4 | **El manual del vecino documenta una consulta que ya no funciona** | YA | **ALTO (operativo)** | **VERIFICADO-PENDIENTE.** `docs/manual/roles/vecino.md:22` (§2.6 «Consultar en qué va tu aviso (folio + RUT)») y `:231-248` (§2.5 «el folio es la llave para consultar tu aviso»). Desde el release 2 (#403, en `main` el 4-dic) `/consultar` pide **solo el código de seguimiento de 12 caracteres**: `app/Http/Controllers/ConsultaDeFolioController.php:129` (`buscarPorCodigo`), `resources/views/consulta/formulario.blade.php:18-23`; folio y RUT «se ignoran». El mensaje de error que el manual reproduce («Revisa que el folio y el RUT estén bien escritos») **ya no existe** en las vistas. Último toque de `vecino.md`: 30-nov (`7ebac153`); el cambio llegó el 1-dic |
| 5 | **Manual por rol desactualizado respecto del release 2 y del release 3** | YA | MEDIO | **VERIFICADO-PENDIENTE.** `docs/manual/roles/README.md:26` dice «revisados contra el sistema vigente (rama `develop` al 2026-10-02)». No cubren: código de seguimiento + QR, restablecimiento del segundo factor, método fuerte para administradores, agrupación de avisos del mismo hecho, rol Gestión de riesgo, minimización de la evidencia de cédula (#396). Dicen app **1.3.11** (la vigente es **1.3.12**, 4-dic) y «huella con app 1.3.9» (pide **1.3.10+**: `app/Support/Terreno/CapacidadDeLaApp.php:62`) |
| 6 | **`MANUAL_USUARIO.md/.html/.pdf` es una plantilla de otro sistema, versionada** | YA | MEDIO | **VERIFICADO-PENDIENTE.** `docs/manual/MANUAL_USUARIO.md` (40 líneas) dice en su primera línea que está reemplazado y que es «una plantilla genérica heredada, con capturas que no son de este sistema»; el `.pdf` (188 KB) y el `.html` (3,2 KB) siguen versionados. Retirarlo es «decisión pendiente» desde el 29-sep (`docs/manual/funcional/defectos-encontrados.md`, MF-2) |
| 7 | **Los PDF de los 7 manuales por rol no están versionados** | YA | BAJO | **VERIFICADO.** `docs/manual/roles/.gitignore` excluye `*.pdf` y solo re-incluye las dos guías de teléfono. El README (`roles/README.md`) afirma «Cada manual tiene su PDF al lado». Solo hay 3 PDF en `docs/manual/` y 2 son de la plantilla heredada |
| 8 | **`incidentes.direccion` no se anonimiza** | YA (decisión de César+Jurídica) | MEDIO | **VERIFICADO-PENDIENTE.** `app/Console/Commands/AnonimizarDenunciantes.php:123`: «`direccion` no se toca (otra decisión)». La decisión no está registrada |
| 9 | **El espejo de personas conserva RUT, nombres y teléfono en claro, con la retención apagada** | YA (la decisión es de Jurídica) | **ALTO (datos)** | **VERIFICADO-PENDIENTE.** El comando pone `incidentes.persona_id = null` (`AnonimizarDenunciantes.php:101-114`) pero la fila de `personas` conserva los datos (`database/migrations/2026_08_17_210000_crear_personas.php:59-68`). El mecanismo de retención existe (`app/Privacidad/TitularesVencidosDelEspejo.php:76-80`) pero está **apagado**: `config/privacidad.php:78` no tiene valor por defecto y `privacidad:aplicar-retencion` **no está agendado** (`app/Providers/AppServiceProvider.php:329-331`) |
| 10 | **Cédula en claro en la bitácora histórica de ARCOP, sin remediación** | YA (decisión de César) | **ALTO (datos)** | **VERIFICADO-PENDIENTE.** #396 minimizó la evidencia en `privacidad_solicitudes` (`app/Privacidad/MinimizadorDeEvidenciaDeCedula.php:40-47`), pero las filas históricas de `privacidad_bitacora` con `evento='persona.edad_acreditada'` y `datos.documento` (= RUN) siguen ahí. La fase `historicas` del comando **solo cuenta**; la fase `limpiar` **solo toca `privacidad_solicitudes`**. La bitácora es append-only con triggers de inmutabilidad → remediarla es una decisión, no un fix |
| 11 | **`VECINO_AVISO_CORREO` no cita ninguna ley** | YA (el texto es de Jurídica) | MEDIO | **VERIFICADO.** `config/privacidad.php:118-123`: «Usamos tu correo solo para avisarte del estado de este aviso, porque tú lo pides (consentimiento)… Texto en revisión por Jurídica.» No nombra 21.719 ni 19.628. El interruptor `texto-legal-del-correo` nace apagado (`config/features.php:264`), así que no se muestra al vecino |
| 12 | **Plazos de conservación dispersos y dos hardcodeados** | YA | MEDIO | **VERIFICADO.** Cada purgador lee su propia clave: `config/despacho.php` (denunciante 180, rastro 30, fotos 180/365, audio 180, capturas 7/180), `config/avisos.php:131` (90), `config/consola.php:30` (90), `config/vecino.php` (90), `config/trazabilidad.php:21,24` (**sin valor → no borran**), `config/activitylog.php` (365). **Hardcodeados:** 30 días de enlace de ubicación (`AnonimizarDenunciantes.php:163,176`) y 1 día de enlace/dispositivo vacío (`PurgarDatosDelVecino.php:50,74`) |
| 13 | **Sin candado que impida volver a afirmar la 21.719** | YA | MEDIO | **VERIFICADO-PENDIENTE.** `tests/Feature/DocumentacionAlDiaTest.php` (333 líneas) vigila variables de entorno, package config, README y versión de PHP — **no vigila los textos legales ni los manuales**. No existe ningún test que falle si un texto visible vuelve a decir «según la Ley 21.719» |
| 14 | **Sin Lighthouse** | YA | BAJO | **VERIFICADO.** Cero coincidencias de `lighthouse` en `origin/develop`. El control de rendimiento es LCP/CLS medido con Playwright (`e2e/tests/publico-presupuesto.spec.ts`). `docs/PENDIENTE.md:457-489` registra LCP de `/denuncia` en ~2,77 s (techo de CI subido a 3,0 s) |
| 15 | **Prueba de carga contra producción nunca ejecutada** | YA (con autorización de César) | MEDIO | **VERIFICADO.** `docs/PRUEBA-DE-CARGA.md:9-10`: «Está preparada, no ejecutada: nunca se ha corrido contra producción». Guiones k6 en `tools/carga/produccion/` |
| 16 | **`docs/PENDIENTE.md` con 1631 líneas y pendientes marcados «sin verificar»** | YA | BAJO | **VERIFICADO.** Vive en `origin/develop`; el corte del 30-nov marca `grabacion-de-terreno` encendido en producción, `TERRENO_VERSION_MINIMA` sin verificar, pruebas en teléfono real sin verificar, D-1 a D-9 (visión/cámaras) abiertas |

### CÉSAR

| # | Pendiente | Riesgo | Estado real verificado |
|---|---|---|---|
| 17 | **`grabacion-de-terreno` encendido en producción sin puertas legales cerradas** | **ALTO (legal)** | **VERIFICADO-PENDIENTE.** El repo lo declara **apagado** (`config/features.php:96`), pero `docs/PENDIENTE.md:102-104` y `docs/DESPLIEGUE.md:3066-3068` registran que **en producción figuraba ENCENDIDO** (tabla `features`, verificado 30-nov) — *NO VERIFICADO hoy contra la base de producción*. Las puertas están enumeradas en `docs/DESPLIEGUE.md:3074-3092`: respuesta de Jurídica sobre la Ley 21.802, acto administrativo, EIPD firmada con WER dentro, aviso a la asociación de funcionarios, criterio ARCOP sobre audios, plazo y cifrado. `docs/PENDIENTE.md:866-882` lo dice literal: «este documento no registra cerradas las puertas». La tabla de WER está **vacía** (`docs/DESPLIEGUE.md:3120-3126`) |
| 18 | **`apk-firmado` sin revisores obligatorios** | **ALTO** | **VERIFICADO-PENDIENTE.** API de GitHub: `protection_rules` = solo `branch_policy`; **no hay `required_reviewers`**. Quien pueda empujar una etiqueta `v*` firma sin revisión |
| 19 | **`TERRENO_VERSION_MINIMA` / `TERRENO_VERSION_VIGENTE` en 0** | MEDIO | **VERIFICADO-PENDIENTE.** Defaults `0` en `config/despacho.php:121,167`; con 0 no rechaza a nadie. El valor **en producción NO VERIFICADO**. El CI lo escribe (`.github/workflows/sincronizar-apk-vps.yml:288,319,572`) |
| 20 | **Clave de los respaldos fuera del servidor** | MEDIO-ALTO | **NO VERIFICADO** (no hay acceso al VPS desde este carril) |
| 21 | **Probar en teléfono real**: huella (con y sin StrongBox), geocerca, proximidad, rastro nativo, token cifrado del Keystore | MEDIO-ALTO | **VERIFICADO-PENDIENTE.** Todo está implementado y apagado o con pruebas solo de emulador; las cuatro funciones están en producción desde el 24/28-nov |
| 22 | **Límites de la huella por escrito** / **listado de revocación de Google no consultado** | MEDIO | **VERIFICADO-PENDIENTE** (`docs/PENDIENTE.md:1620-1631`) |
| 23 | **Cierre de turno con mala red** (¿el servidor acepta puntos previos al cierre que llegan tarde?) | MEDIO | **NO VERIFICADO** en esta pasada |
| 24 | **Encender `queue-prefork`** | BAJO | **VERIFICADO-PENDIENTE.** `config/queue-prefork.php` existe; decisión de César |
| 25 | **Retirar `MANUAL_USUARIO.pdf`** (plantilla de otro sistema, versionada) | MEDIO | **VERIFICADO-PENDIENTE.** Decisión pendiente desde el 29-sep |

### DIRECCIÓN (Seguridad Pública)

| # | Pendiente | Riesgo | Estado real verificado |
|---|---|---|---|
| 26 | **Plazos oficiales y destinatarios del reporte diario** (`escalar-por-prioridad` ya encendido) | MEDIO | **NO VERIFICADO** en esta pasada |
| 27 | **Quién atiende el buzón ARCOP** `privacidad@municipalidadgraneros.cl` | MEDIO | **VERIFICADO-PENDIENTE.** `config/privacidad.php:45`; `docs/privacidad/decisiones-del-municipio.md` §3 (l.86) lo pide: que exista la dirección no significa que alguien la lea, y la solicitud ARCOP corre un plazo legal desde que llega |
| 28 | **Quién es «Gestión de riesgo»** (rol nuevo del release 2, `app/Support/Roles.php:46,58`) | MEDIO | **VERIFICADO-PENDIENTE.** El rol existe en el código; la persona no está designada. Es el [POR CONFIRMAR] nº 12 del manual nuevo |
| 29 | **Qué tipos de incidente exigen identificar al denunciante** (hoy el RUT es obligatorio para todas) | MEDIO | **VERIFICADO-PENDIENTE.** `docs/privacidad/decisiones-del-municipio.md` §4 (l.116): sobre-recolección que la ley pide evitar; si se decide, es un cambio de código |
| 30 | **Cierre de la anónima**: si `direccion` se borra o se generaliza | MEDIO | **VERIFICADO-PENDIENTE.** `AnonimizarDenunciantes.php:123` |

### JURÍDICA

| # | Pendiente | Riesgo | Estado real verificado |
|---|---|---|---|
| 31 | **Redacción del aviso de privacidad del formulario** | MEDIO | **VERIFICADO-PENDIENTE.** `config/privacidad.php:26` (`aviso_denuncia`) es un **BORRADOR** declarado (bloque de comentario l.10-24): le falta el responsable del tratamiento y la base de licitud. Se cambia por variable de entorno (`DENUNCIA_AVISO_PRIVACIDAD`), sin código |
| 32 | **17 textos legales en borrador** | MEDIO | **VERIFICADO-PENDIENTE.** `config/privacidad.php`: `aviso_pwa_vecino` (92), `aviso_push_vecino` (98), `aviso_correo_vecino` (118), `aviso_enlace_vecino` (127), `aviso_respuesta_vecino` (133). Además `app/Support/Interruptores/InterruptoresAdministrables.php:30` (aviso del interruptor de grabación), `resources/js/consola/sala/avisoAlInformante.ts:11` (`AVISO_AL_INFORMANTE`, pendiente de validación jurídica — es el [POR CONFIRMAR] nº 8 del manual), `resources/views/filament/respuestas-del-vecino/detalle.blade.php:12`, `resources/app-terreno/ui/IncidenteAsignado.tsx:518` |
| 33 | **Plazos de conservación por ratificar** | **ALTO (datos)** | **VERIFICADO-PENDIENTE.** Denunciante 180 (`config/despacho.php:604`), fotos de cierre 180 / odómetro 365 (`config/despacho.php:495-502`), audio 180 (`:527-530`), capturas 7/180 (`:573-576`), rastro 30, avisos 90, novedades 90. Los manuales ya lo dicen al usuario: «Varios plazos siguen **pendientes de ratificar por Asesoría Jurídica**» (`roles/administrador.md:600`, `roles/jefatura.md:562`, `roles/operador.md:786`, `roles/vecino.md:625`) |
| 34 | **Alcance del cese frente a la excepción de seguridad pública** | ALTO | **VERIFICADO-PENDIENTE.** `docs/privacidad/decisiones-del-municipio.md` §5 (l.142): el sistema no promete cese amplio y toda supresión sobre un incidente despachado espera a una persona. Documento fechado **25-ago-2026**, con 14 secciones; no registra lo que cambió desde entonces (#396, consulta por código, el enlace de ubicación que ya no se borra a los 30 días, teléfono 1511) |
| 35 | **Puertas de `grabacion-de-terreno`** (8 decisiones, §7 del spec `2026-09-21-grabacion-y-transcripcion-terreno-design.md`) | **ALTO (legal)** | **VERIFICADO-PENDIENTE.** `docs/privacidad/decisiones-del-municipio.md:287-295`: «Ocho decisiones, ninguna de este código» |

### Lo que YA se resolvió (para no volver a mirarlo)

- **#396 minimización de la evidencia de cédula**: fusionado a `develop` el 5-dic (`b398cc00`); entra en producción con #415. Implementación en `app/Privacidad/{VerificacionPresencialCedula,MinimizadorDeEvidenciaDeCedula,ComprobacionDeEvidenciaDeCedula}.php` + migración `2026_11_30_120000_minimizar_evidencia_de_cedula_presencial` (irreversible a propósito, con guardas fail-closed) + runbook `docs/DESPLIEGUE.md:826-861`.
- **Release 2 (#407) está en producción**: run «Imagen y despliegue» en verde sobre `main` `b433ff78` el 4-dic 10:55 UTC; app de terreno `v1.3.12` publicada ese mismo día.
- **Telefonía 1511 («release 3», «F5b», «3b») sigue FUERA**: no hay una línea de ese código en `b398cc00`; vive en ramas que no son ancestro de `develop`.
- **Lint/CI**: `docs/privacidad/decisiones-del-municipio.md` existe (676 líneas, 14 secciones) y es el registro maestro de lo que el municipio tiene que decidir.

---

## Candidatos

### Candidato 1 — `manual-vigente-ley-21719`

**Título:** Que ningún documento del sistema afirme que la Ley 21.719 ya se aplica, y que el manual describa el sistema que hay en producción.

**Objetivo (una frase):** Corregir los 3 textos públicos y los 35 documentos que afirman que la Ley 21.719 ya rige (entra el 15-oct-2027) y alinear los manuales por rol con el sistema desplegado, de modo que un vecino que siga el manual pueda consultar su aviso y el municipio no afirme ante el público una base legal que no está en vigor.

**Por qué ahora:**
1. #415 y #396 se despliegan hoy: es el momento en que el manual puede describir un sistema estable.
2. El desfase ya está medido: el manual del vecino documenta folio+RUT, y desde el 4-dic `/consultar` pide solo el código de 12 caracteres. Cada día sin corregirlo es un vecino que no puede seguir su aviso.
3. La fórmula legal ya está decidida y verificada (Ley 21.855, D.O. 23-nov-2026). No hace falta esperar a nadie.
4. El manual nuevo (borrador 1.1, 61,9 KB + PDF de 33 páginas) ya existe en `~/Dev/reports/muni/seguridad-manual/`; lo que falta es el tramo final, y este carril lo acota.

**Alcance (qué entra):**
- **Textos públicos (3):** `resources/views/components/sitio/pie.blade.php:23`, `resources/views/components/denuncia/marco.blade.php:170`, `resources/js/publico/components/denuncia/Marco.tsx:253` → fórmula «el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027» (+ la Ley 19.628 como la que rige hoy, si Jurídica no indica otra cosa).
- **Candado nuevo (lo que evita la recaída):** un test Pest que falle si cualquier texto visible del sitio o de los manuales vuelve a decir «se tratan según la Ley 21.719» / «de acuerdo con la Ley 21.719» sin la cláusula de vigencia.
- **Documentos internos (2):** `docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md:209-215` y `docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md:561` → 15-oct-2027.
- **Manuales por rol (9 archivos):** corregir `roles/vecino.md` §2.5/§2.6 (código de seguimiento en lugar de folio+RUT, con el mensaje de error nuevo), app 1.3.12, huella 1.3.10+, y las 26 menciones de la 21.719.
- **Catálogo funcional:** `docs/manual/funcional/catalogo-tareas.md` (9 menciones, incluida la cita textual del pie en :132).
- **Manual nuevo:** pegar el bloque «3.6 Novedades por versión» ya verificado en `~/Dev/reports/muni/seguridad-manual/novedades-5dic.md`, y marcar como pendientes las capturas que dependen de release 3 (telefonía 1511, que no está en `develop`).
- **Retirar la plantilla heredada:** `docs/manual/MANUAL_USUARIO.md/.html/.pdf` y el flag `--legado` de `e2e/build-manual.mjs`.

**Fuera de alcance:** tomar las 117 capturas y cerrar el PDF del manual nuevo (depende de release 3 → carril aparte); redactar los textos que son borrador de Jurídica; cambiar plazos, `direccion` o el circuito ARCOP; el inventario de datos (candidato 3).

**Dependencias y prerrequisitos:**
- #415 y #396 en producción (hoy) — si no, el manual describe un sistema que aún no está.
- `informe-graneros` para el PDF institucional (fuera del repo).
- Playwright/Chromium solo para el carril de capturas, no para este.
- **Sin** respuesta de Jurídica ni de Dirección: la fórmula legal está decidida y el resto son hechos verificados en el código.

**Riesgos:**
- *Legal:* el texto nuevo es **más restrictivo**, nunca menos; improbable que reduzca cumplimiento. Riesgo real: que quede un texto «a medio cerrar» (existe el precedente `version_aviso_push_vecino = '2026-09-24-borrador'`). Se mitiga guardando la versión del texto junto a la fecha de vigencia.
- *Legal (segundo):* tocar el pie del sitio obliga a re-tomar las capturas que lo incluyen (`docs/manual/capturas.manifiesto.json` y los specs de captura).
- *Operativo:* los manuales por rol y el manual nuevo pueden contradecirse si se editan en carriles distintos → este carril edita una sola vez, con el bloque 3.6 pegado desde el archivo ya verificado.
- *Alcance:* 117 capturas + 9 manuales + 3 textos es mucho para un carril; por eso el carril acota a lo verificable y deja las capturas aparte.

**Criterio de éxito medible:** cero textos visibles que afirmen que la 21.719 se aplica (grep = 0); el manual del vecino describe el código de seguimiento y el texto existe en la pantalla; PDFs regenerados; test del candado en verde.

**Qué haría falta de César:** decidir si el manual nuevo (único, 13 capítulos) **reemplaza** a los 9 por rol o si conviven, y si `MANUAL_USUARIO.pdf` se retira (hoy está versionado y el repo ya lo declara obsoleto).

---

### Candidato 2 — `plazos-retencion-centralizados-y-ratificables`

**Título:** Una sola tabla de plazos de conservación, visible en el panel y ratificable sin cambiar código.

**Objetivo (una frase):** Que cada plazo de conservación (rastro 30, denunciante 180, fotos 180/365, audio 180, capturas 7/180, avisos 90, novedades 90, espejo de personas) viva en un único lugar del código, aparezca en una pantalla del panel y quede en un documento que Asesoría Jurídica pueda ratificar, para que ratificar un plazo sea cambiar un valor y no tocar un comando que borra datos.

**Por qué ahora:**
- Los manuales ya le dicen al usuario «varios plazos siguen pendientes de ratificar por Asesoría Jurídica» (`roles/administrador.md:600`, `roles/jefatura.md:562`, `roles/operador.md:786`, `roles/vecino.md:625`), y el documento que los pedigree (`docs/privacidad/decisiones-del-municipio.md`, 25-ago) tiene 14 decisiones. Falta el instrumento, no la decisión.
- Hay **dos plazos hardcodeados** dentro de un purgador (`AnonimizarDenunciantes.php:163,176` → 30 días; `PurgarDatosDelVecino.php:50,74` → 1 día) y **dos purgadores apagados por falta de valor** (`config/trazabilidad.php:21,24`): el detalle de cada retención está en el código, no en un documento.
- El mecanismo de retención del espejo de personas **ya existe y está apagado** (`app/Privacidad/TitularesVencidosDelEspejo.php`), esperando solo un valor (`config/privacidad.php:78`) y un agendado (`AppServiceProvider.php:329-331`).

**Alcance:** `config/privacidad.php` gana la tabla de plazos (dato, plazo, base, dónde se aplica, quién ratifica); los comandos `Purgar*` y `AnonimizarDenunciantes` leen de ahí **sin cambiar ningún valor**; los dos hardcodeados salen a config; una pantalla en «Salud del sistema» que muestre la tabla y su estado (ratificado / provisional); un documento generado `docs/privacidad/plazos-de-conservacion.md` con la misma tabla, listo para la firma.

**Fuera de alcance:** cambiar cualquier plazo; ratificar; el mecanismo del espejo (no se enciende sin la decisión); la auditoría del RAT.

**Dependencias y prerrequisitos:** ninguno externo para construirlo. La ratificación es externa, pero el carril entrega el instrumento, no la respuesta.

**Riesgos:** *ALTO en ejecución, por tocar código que borra datos.* Mitigación: ningún valor cambia; un test fija los valores actuales antes y después; la revisión de esta zona es sensible (Codex + Opus, no MiniMax). *Legal:* publicar plazos provisionales sin marcarlo puede leerse como política aprobada → cada fila lleva su estado.

**Criterio de éxito:** la tabla del panel y el documento salen del mismo `config/`; los valores en producción no cambian; `git diff` de los purgadores muestra solo la lectura del valor.

**Qué haría falta de César:** quién firma el documento y a quién se le manda; si la pantalla es para todos los administradores o solo para el responsable de datos.

---

### Candidato 3 — `candado-de-minimizacion-e-inventario-de-datos`

**Título:** Que no se pueda volver a filtrar un dato personal sin declararlo.

**Objetivo (una frase):** Un inventario de datos personales por tabla y por pantalla (qué se guarda, por qué, quién lo ve, cuánto se retiene) más un candado de CI que falle cuando aparece un campo personal nuevo sin declarar, para que la minimización no dependa de que alguien se acuerde.

**Por qué ahora:** el proyecto ya se encontró con tres casos reales de fuga por cambio de código — el hash reversible del RUN (#396), la nota automática que hacía pasar por del vecino una posición del operador (#398), la posición manual que sobrevivía a la anonimización (#398) — y ninguno lo detectó un test: los encontró una auditoría externa. Además, `incidentes.direccion` y `personas.*` quedan fuera de la anonimización por decisión, sin inventario que lo diga.

**Alcance:** un inventario generado desde el esquema y las clases `Data` (`app/Data/**`), en JSON versionado; una lista aprobada de campos declarados; un test que falle si aparece un campo nuevo sin declarar; marcar los exportadores y los logs; un capítulo «datos» en el manual nuevo.

**Fuera de alcance:** cambiar el modelo de datos, la minimización de `direccion`, la remediación de la bitácora histórica (#10).

**Dependencias:** ninguna externa. Es el candidato más mecánico de los tres.

**Riesgos:** *ruido y falsos positivos* (el candado puede frenar cambios legítimos), *deuda de mantenimiento* (el inventario hay que actualizarlo con cada migración). Riesgo legal: este carril **no** arregla lo que ya está guardado.

**Criterio de éxito:** el inventario cubre el 100 % de las columnas con contenido personal; el candado falla en rojo cuando se inserta un campo sin declarar (probado revirtiendo el fix, como manda el flujo).

**Qué haría falta de César:** quién es el dueño del inventario (el administrador de datos) y si el candado bloquea el CI o solo informa.

---

## Recomendación: `manual-vigente-ley-21719`

**Por qué este, en cinco líneas:**
1. **No espera a nadie:** la fórmula legal está decidida (Ley 21.855 verificada) y el resto son hechos comprobables en el código, así que no hay una sola tarea bloqueada por Jurídica o Dirección.
2. **Cierra un riesgo real y de frente:** hoy el sitio afirma al público que los datos «se tratan según la Ley 21.719», que no entra en vigor hasta el 15-oct-2027; corregirlo reduce exposición legal sin cambiar una sola línea de conducta del sistema.
3. **Cierra un fallo operativo que ya está roto:** el manual del vecino enseña una consulta por folio+RUT que desde el 4-dic devuelve error, y su mensaje de error tampoco existe; el manual es el documento que el municipio reparte y se entrega en mano.
4. **Deja el manual y la operación más claros:** retira la plantilla heredada de otro sistema que sigue versionada, alinea los nueve manuales por rol con el sistema desplegado y deja un candado que impide la recaída (hoy `DocumentacionAlDiaTest` vigila variables y README, no los textos legales).
5. **Es la menor de las tres en riesgo:** solo texto y documentación, sin tocar una sola línea de borrado de datos ni de lógica de negocio; y deja preparada la mecánica (bloque 3.6 pegado, plantillas listas) para el carril de las 117 capturas, que queda bloqueado por la release 3 de telefonía.

### Objetivo

Que ningún texto visible ni documento del sistema afirme que la Ley 21.719 ya se aplica, y que los manuales describan el sistema que hay en producción: **cero afirmaciones legales falsas, cero flujos documentados que ya no funcionan, y un candado que impida que vuelvan.**

### Alcance

**Tarea 1 — Candado primero (rojo).** Test Pest que recorra los textos visibles del sitio (pie del sitio, marco de denuncia Blade, marco de denuncia React) y todos los `.md` de `docs/manual/`, y falle si encuentra «se tratan según la Ley 21.719» o «de acuerdo con la Ley 21.719» sin la cláusula «entra en vigencia el 15 de octubre de 2027». Debe fallar contra `origin/develop` antes de tocar nada.
- Verificación: `php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Legal/TextosDeLeyEnElSitioTest.php`

**Tarea 2 — Los tres textos públicos.** `resources/views/components/sitio/pie.blade.php:23`, `resources/views/components/denuncia/marco.blade.php:170`, `resources/js/publico/components/denuncia/Marco.tsx:253`. Texto único, sin versión: «Los datos personales que se entregan en este sistema se tratan para el aviso que los pide, bajo la Ley 19.628, que es la que rige hoy. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.»
- Verificación: el mismo test de la tarea 1 en verde + `npm run test:js` (react) + `npm run types:check`.

**Tarea 3 — Los documentos internos de fecha.** `docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md:209-215` y `docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md:561` → 15-oct-2027 con la cita de la Ley 21.855.
- Verificación: `grep -rn "1 de diciembre de 2026\|1-dic-2026\|1 de diciembre de 2027" docs/ resources/ app/ config/ | wc -l` → 0.

**Tarea 4 — Las 35 menciones de manual y catálogo** (26 en `roles/*.md` + 9 en `catalogo-tareas.md`) 26 en `docs/manual/roles/*.md` + 9 en `docs/manual/funcional/catalogo-tareas.md`. En el manual del vecino (§4 «Tu privacidad») y en los capítulos de privacidad de operador/supervisor/jefatura/administrador, usar la fórmula; en las menciones operativas («el rastro se borra a los 30 días»), mencionar la ley sin número de artículo y sin afirmar vigencia.
- Verificación: `grep -rn "21\.719" docs/manual/ | wc -l` y revisión manual de que ninguna afirma aplicación actual.

**Tarea 5 — Manual del vecino: el flujo que ya no funciona.** `docs/manual/roles/vecino.md` §2.5 y §2.6 → el código de seguimiento de 12 caracteres, el enlace con `#c=` y el QR; §2.10 (vincular con folio+RUT) se queda porque la PWA sí lo usa. Capturas: rehacer las de la consulta (`docs/manual/img/roles/vecino/12-consultar-folio-rut.webp` y `13-consultar-resultado.webp`).
- Verificación: E2E `cd e2e && npx playwright test tests/vecino-flujo.spec.ts` + `node --test tests/js/capturas-del-manual.test.js` (el manifiesto debe seguir cuadrando con las imágenes que los manuales citan).

**Tarea 6 — Manual por rol: versiones y novedades.** App 1.3.11 → 1.3.12 (`roles/*.md`, `puesta-en-marcha-telefono.md`); huella «app 1.3.9» → 1.3.10+; y el bloque «3.6 Novedades por versión» de `~/Dev/reports/muni/seguridad-manual/novedades-5dic.md` pegado en el manual nuevo. `roles/README.md:26` debe dejar de decir «al 2026-10-02».
- Verificación: `grep -rn "1\.3\.11" docs/manual/` → solo donde corresponda; test de consistencia de versión (Pest) que compare la versión del manual con `android/app/build.gradle`.

**Tarea 7 — Retirar la plantilla heredada.** Borrar `docs/manual/MANUAL_USUARIO.md`, `.html` y `.pdf`; quitar el flag `--legado` de `e2e/build-manual.mjs`; corregir `docs/manual/funcional/defectos-encontrados.md` (MF-2). Solo si César confirma (ver pregunta).
- Verificación: `node e2e/build-manual.mjs` en verde y `ls docs/manual/*.pdf` → sin archivos.

**Tarea 8 — Cerrar el carril.** `CHANGELOG.md` con lo que cambia para el vecino; informe en `~/Dev/reports/muni/seguridad-graneros-manual-vigente-ley-21719.md`.

**Verificación global del carril:**
```
php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Legal/TextosDeLeyEnElSitioTest.php
php -d memory_limit=1G ./vendor/bin/pest --testsuite=Feature
./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
./vendor/bin/pint --test
node --test tests/js/*.test.js
npm run types:check && npm run test:js
cd e2e && npx playwright test
```

### Fuera de alcance

- Tomar las 117 capturas del manual nuevo y generar su PDF final: depende de la release 3 (telefonía 1511), que **no está en `develop`**. Carril aparte, cuando la release 3 entre.
- Redactar los textos que son borrador de Jurídica (`config/privacidad.php` y `avisoAlInformante.ts`): no se tocan.
- Cambiar plazos, `direccion`, la retención del espejo de personas o el circuito ARCOP: son candidatos 2 y 3 y decisiones de Jurídica.
- Cualquier cambio de comportamiento del sistema: este carril solo toca texto y documentación.

### Prerrequisitos

1. **#415 y #396 en producción** (hoy). Si el despliegue se cae, el manual describe un sistema que no está y hay que esperar.
2. `informe-graneros` disponible (para el PDF, aunque el PDF final es del carril de capturas).
3. Chromium de Playwright instalado **solo** si se rehacen las capturas del vecino (tarea 5): `cd e2e && npx playwright install chromium`.
4. Entorno de demo sembrado para tomar capturas reales (el repo tiene `DemoPrepararContexto`).

### Criterios de aceptación verificables (rojo → verde)

| # | Criterio | Comando de verificación |
|---|---|---|
| 1 | El candado falla contra el código de hoy | `php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Legal/TextosDeLeyEnElSitioTest.php` → rojo con la lista de los 38 sitios (3 públicos + 35 en `docs/manual/`) |
| 2 | El candado pasa tras corregir | mismo comando → verde |
| 3 | No queda ninguna fecha de vigencia vieja | `git grep -n "1 de diciembre de 2026\|1-dic-2026\|1 de diciembre de 2027" origin/develop -- docs/ resources/ app/ config/` → 0 coincidencias |
| 4 | Los tres textos públicos tienen la fórmula | `git grep -n "15 de octubre de 2027" -- resources/` → 3 coincidencias |
| 5 | El manual del vecino ya no dice que la llave es el folio | `grep -n "folio + RUT\|folio y RUT" docs/manual/roles/vecino.md` → 0 coincidencias en §2.5/§2.6 |
| 6 | Los nueve manuales tienen la versión correcta de la app | `grep -rn "1\.3\.11" docs/manual/` → 0 |
| 7 | El manifiesto de capturas sigue cuadrando con las imágenes citadas | `node --test tests/js/capturas-del-manual.test.js` → verde |
| 8 | Nada roto en el resto | `php -d memory_limit=1G ./vendor/bin/pest --testsuite=Feature` y `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` y `cd e2e && npx playwright test` → verde |

### Riesgos y mitigación

| Riesgo | Tipo | Mitigación |
|---|---|---|
| El texto nuevo es un cambio visible en el pie de todas las páginas | operativo | Se avisa en el `CHANGELOG.md`; el manual nuevo lo documenta en §5.1 y en el capítulo de privacidad |
| El pie cambia → las capturas del manual que lo incluyen quedan desactualizadas | operativo | Se re-toman solo las affected con `tools/demo/capturas-del-manual.mjs`; el test del manifiesto (`tests/js/capturas-del-manual.test.js`) avisa de las que no calzan |
| Quedar un texto a medio cerrar (precedente: `version_aviso_push_vecino = '2026-09-24-borrador'`) | legal | El texto va sin versión en el código, con la fecha de vigencia dentro; si Jurídica cambia la redacción después, se cambia una constante, no el archivo |
| Editar a la vez los 9 manuales por rol y el manual nuevo produce contradicciones | operativo | El bloque 3.6 se pega desde `novedades-5dic.md`, que ya está verificado contra `b398cc00`; un solo commit de manual |
| Que se tape el caso del folio+RUT que sí sigue vivo en la PWA (§2.10) | operativo | La tarea 5 lo dice explícitamente: §2.10 se queda; solo §2.5/§2.6 cambian |
| Que el carril crezca a tomar las 117 capturas | alcance | Las capturas están explícitamente fuera de alcance y tienen carril propio, bloqueado por la release 3 |

### La pregunta concreta para César

1. **¿El manual nuevo (único, 13 capítulos) reemplaza a los nueve manuales por rol, o conviven los dos?** Esto decide si este carril actualiza los 9 (más trabajo, más superficie) o solo el nuevo (menos trabajo, pero el repositorio queda con material viejo). *Pregunta de una línea; sin ella el carril no se puede cerrar porque la tarea 5 depende de la respuesta.*
2. **¿Se retira `docs/manual/MANUAL_USUARIO.pdf`** (plantilla heredada de otro sistema, versionada, con capturas ajenas)? El repo ya la declara obsoleta desde el 29-sep y quedó la decisión pendiente.
3. **Menor, pero bloquea la tarea 5:** ¿el texto del pie puede decir «la Ley 19.628, que es la que rige hoy», o prefiere que solo mencione la 21.719 futura sin nombrar la ley vigente (por si Jurídica prefiere no citar la ley derogada antes de tiempo)?

Si no hay respuesta, el carril se puede arrancar igual por las tareas 1 a 4 y 6 a 8 (no dependen de ninguna de las tres decisiones), y las tareas 5 y 7 quedan en espera con la evidencia de por qué.
