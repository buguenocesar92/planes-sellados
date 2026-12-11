# seguridad-graneros: lo que queda pendiente (30-nov-2026)

Actualiza `seguridad-pendientes-20261126.md` (se conserva la numeración de ese informe). Solo lectura: no se cambió nada en GitHub, en el servidor ni en el repo. Consultado el 30-nov a las 05:00 UTC contra `origin/develop` = `20a1b68d` y `origin/main` = `b0839715` (merge del PR #383, R9).

> **Nota del 5-dic-2026 (actualización posterior; el corte del 30-nov de arriba se conserva tal cual).**
>
> - **La Ley 21.719 todavía no está en vigor.** Entra el **15 de octubre de 2027** (Ley **21.855**, D.O. 23-nov-2026)
>   y mientras tanto sigue rigiendo la Ley 19.628. La 21.719 ya no se presenta como base legal inmediata en los
>   textos que alguien lee: los nueve manuales por rol, el catálogo de tareas y el mapa funcional dicen ahora, en
>   cada mención, qué régimen aplica hoy y cuál entra.
> - **La consulta web `/consultar` se abre solo con el código de seguimiento** (folio y RUT se ignoran). La PWA
>   del vecino («Vincular un aviso») sí sigue con folio + RUT, y el canje de las denuncias anteriores (folio + RUT
>   por un código) queda aparte, con su fecha de corte.
> - **Release vigente: `v1.3.12`.** El ingreso con **huella** (junto con la geocerca) exige la **1.3.10 o
>   posterior**; el comentario de `config/features.php` pedía la 1.3.9 y mandaba a instalar una app que el
>   servidor rechaza.
>
> Archivos corregidos en el repo: `docs/manual/roles/{afectado,administrador,jefatura,operador,patrullero,puesta-en-marcha-telefono,supervisor,telefono-del-patrullero,vecino}.md`,
> `docs/manual/funcional/{catalogo-tareas,mapa-funcional}.{md,json}`,
> `docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md`,
> `docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md`, `config/features.php` y `CHANGELOG.md`.
> Candados: `tests/Feature/Documentacion/{Ley21719Vigencia,MarcoLegalYCatalogoVigentes,ConsultaDocumentadaComoCodigo,VersionesVigentes}Test.php`
> y `tests/Feature/Privacidad/TextosDeLaLey21719Test.php`.

Dueño: YA = se puede hacer sin esperar a nadie; CÉSAR; DIRECCIÓN (Seguridad Pública); JURÍDICA.

## A. Cerrado desde el 26-nov

| # | Qué era | Cómo se cerró | Evidencia |
|---|---|---|---|
| 1 | `incidentes:reconocer-calles` prohibido en producción | El relleno excluye todo incidente cerrado sin contacto y se levantó la prohibición | PR #356 (`b32ee8dc`, `2eb1599f`), en `main`. Verificado en el código |
| 3 | `apk-firmado` sin protección | El environment solo firma desde etiquetas `v*` | Verificado con la API de GitHub. **Cierre parcial:** sigue sin revisores obligatorios (ver B.1) |
| 4 | Publicación de la APK | Publicada la 1.3.11 el 29-nov | Release `v1.3.11` en GitHub (29-nov 21:45 UTC), PR #380 y #381. Verificado |
| 7 | Token de terreno sin cifrar | Cifrado con AES-GCM y clave del Keystore desde la 1.3.11 | `a4e37d7e`, PR #380; documentado en PR #388 (fusionado). Falta la prueba en teléfono real (ver B.5) |
| 10 | `exigir-telefono-identificado` apagado | Encendido desde el 28-nov 11:07 | Tabla `features` de producción. El único teléfono sin identificar quedó bloqueado |
| 13 | #316 aviso al denunciante | Fusionado y publicado con R6 | PR #316 fusionado; R6 = PR #372 y #373 |
| 18 | Búsqueda global: clave del índice de RUT | `INDICE_RUT_CLAVE` cargada e índice al día (2/2) | Según dev-ec. Lo del proxy y las cabeceras sigue sin verificar (ver D) |
| 20 | Redis sin clave | Redis con contraseña; sin ella responde `NOAUTH` | Comprobado el 30-nov por dev-ec |
| B (26-nov) | PR viejos de dependencias | #312, #313, #348, #349 y #295 cerrados; `setup-java` 6.3.0 entró con R8a (#378); #353 (R3) fusionado | Verificado en GitHub |

Además, desde el 26-nov llegaron a `main`: R6 (#373), R7 (#377), R8a (#379), APK 1.3.11 (#381) y R9 (#383: restablecimiento del segundo factor y `queue-prefork` instalado y apagado).

## B. Lo que sigue abierto

### B.1 Para César

| # | Pendiente | Qué falta | Riesgo |
|---|---|---|---|
| nuevo | **`grabacion-de-terreno` figura encendido en producción** | El repo dice que no se enciende sin la respuesta de Jurídica (Ley 21.802), el acto administrativo, la EIPD y el WER medido. Ninguna de esas puertas consta cerrada en la documentación. Decidir: confirmar por escrito que están cumplidas o apagarlo | ALTO (legal) |
| 3 | `apk-firmado` sin revisor obligatorio | Agregar *Required reviewers* al environment. Hoy quien pueda empujar una etiqueta `v*` firma sin revisión | ALTO |
| nuevo | Instalación de R9 sin confirmar | El run de despliegue 46345548181 tenía la imagen publicada (04:54 UTC) y el job «Instalar en el VPS municipal» en curso a las 05:02 UTC. Confirmar que terminó en verde | MEDIO |
| nuevo | Encender `queue-prefork` | Está instalado y apagado (`QUEUE_PREFORK`). Encenderlo es decisión de César | BAJO |
| 5 | Pruebas que solo corren en un teléfono real | `connectedDebugAndroidTest` (Keystore), actualizar de 1.3.10 a 1.3.11 con sesión abierta, huella con y sin StrongBox, Android 9/10/11+, rastro en segundo plano | MEDIO-ALTO: la huella, la geocerca, la proximidad y el rastro nativo ya están encendidos |
| 6 | Límites de la huella por escrito | «Cualquier huella guardada en el teléfono entra con la cuenta que la activó»; la atestación no consulta la lista de revocación de Google | MEDIO |
| 9 | Cierre de turno con mala red | Decidir si el servidor acepta puntos previos al cierre que llegan tarde | MEDIO |
| 19 | Prueba de carga de tiempo real | Correrla en horario valle con la autorización de César | ALTO si se corre mal |
| 22 | Clave de los respaldos fuera del servidor | La clave está definida en el servidor; no consta una copia fuera | MEDIO-ALTO: sin la clave los respaldos no se recuperan |
| 22 | Fecha de la lápida de `sw.js` | La lápida está publicada, pero su fecha de despliegue no está anotada; el borrado a los 30 días sigue abierto | BAJO |
| 22 | `TERRENO_VERSION_MINIMA` en producción | El rechazo del APK viejo existe (`e5274009`), pero con la variable en 0 no rechaza a nadie. Valor sin verificar | MEDIO |

### B.2 Para César con Jurídica o la Dirección

| # | Pendiente | Qué falta | Dueño |
|---|---|---|---|
| 2 | La anonimización no borra `direccion` | Decidir si se borra o se generaliza. El comando sigue diciendo «`direccion` no se toca (otra decisión)» (`AnonimizarDenunciantes.php:121`) | CÉSAR + JURÍDICA |
| 11 | Plazos oficiales y destinatarios del reporte diario | `escalar-por-prioridad` ya está encendido: confirmar que los plazos cargados son los oficiales de la Dirección, y los tres correos definitivos | DIRECCIÓN / CÉSAR |
| 12 | Textos legales | Licitud del aviso al denunciante (`VECINO_AVISO_CORREO`), `config/privacidad.php` (borrador), buzón ARCOP, plazo de la bitácora del vecino (180 días por omisión) | JURÍDICA |
| 22 | Decisiones de módulos apagados | Visión por foto y cámaras (D-1 a D-9), PWA del vecino (textos en borrador), retención de fotos (180 días) | JURÍDICA / DIRECCIÓN |

### B.3 En curso (carriles y PR abiertos)

| Carril | Estado al 30-nov |
|---|---|
| #382 CI: Pint + Pest con 50 min en el Xeon | PR abierto |
| #385 dependencias menores (sin Filament 5.12) | PR abierto |
| #387 filtro por sector en Incidentes (era parte del punto 21) | PR abierto |
| #386 aserciones estables frente a Faker | Fusionado a `develop` el 30-nov 05:02 UTC |
| #388 documentación del token de terreno | Fusionado a `develop` |
| Filament 5.12 | En construcción, sin PR |
| Precisión de la geocerca (punto 8) | En construcción, sin PR |
| Sellado de sesiones (era parte del punto 21) | En construcción, sin PR |
| Documentación al 30-nov | Plan sellable en `~/ai-worktrees/seg-docs-30nov/.superpowers/minimax/seg-docs-30nov/plan.md` |

### B.4 Se puede hacer ya, sin esperar a nadie

| # | Pendiente | Nota |
|---|---|---|
| 14 | Odómetro fase 2 (foto del tablero) | No existe: `odometro-con-evidencia` sin coincidencias en `config/` ni `app/` |
| 15 | Rondas preventivas (F4) | Sin evidencia nueva; no se revisó |
| 16 | Verificación de la UI en navegador | Sala, muro, lista, búsqueda, casilla de baja: escritorio y móvil, claro y oscuro, teclado |
| 17 | Segunda opinión en zona sensible | Pendiente de las casas con cuota |
| 21 | Deuda menor | Lo que queda tras #387 y el sellado de sesiones: `FotoPrivadaController`, `AgrupadorDeIncidentes`, `SaludDeAvisosTest`, exportar con `exports`, fecha y hora por defecto |
| nuevo | Comentario viejo en un test | `tests/Feature/CabecerasDeSeguridadTest.php:236` justifica una decisión de indexación con «este sistema no está expuesto a internet». Ya está publicado: revisar si la decisión sigue valiendo |

### B.5 Interruptores en producción al 30-nov

Encendidos (15): `aviso-por-proximidad`, `boton-de-emergencia`, `escalar-por-prioridad`, `exigir-telefono-identificado`, `geocerca-de-terreno`, `grabacion-de-terreno`, `iconos-de-vehiculos`, `incidentes-en-tiempo-real`, `ingreso-con-huella`, `medicion-de-terreno`, `metodo-fuerte-para-administradores`, `rastro-nativo-captura`, `rastro-nativo-de-terreno`, `segundo-factor-de-terreno`, `un-reportero-por-turno`.

Apagados (11): `cierre-por-inactividad`, `consola-react`, `denuncia-en-react`, `difuminado-de-caras`, `dotacion-en-el-mapa`, `mapas-del-panel`, `patente-por-foto`, `pwa-del-vecino`, `sugerencia-de-mismo-hecho`, `tablero-de-gestion-ampliado`, `version-nueva-en-pantallas`.

Sin fila informada (3): `eventos-de-camaras`, `modo-demostracion`, `texto-legal-del-correo`. Están en `config/features.php` (apagados) y no vinieron en la lista de la tabla `features`.

## C. Qué se verificó y cómo

| Dato | Cómo | Quién |
|---|---|---|
| El sitio responde 200 en `/`, `/login`, `/admin/login` y 204 en `/up` | Petición al dominio | Coordinación, 30-nov |
| `/sw.js` responde 200 con `registration.unregister`; `/terreno` responde 404 | Petición al dominio | Esta pasada |
| Correo por `graph` con todas sus claves; clave de respaldos; `INDICE_RUT_CLAVE` | Configuración del servidor | Coordinación, 30-nov |
| Redis con contraseña; índice de RUT 2/2; keystore y su respaldo (`secretos-graneros` #44) | En el servidor y en el repo de secretos | dev-ec |
| Interruptores | Tabla `features` de producción | Coordinación, 30-nov |
| Environment `apk-firmado`: solo etiquetas `v*`, sin revisores | API de GitHub | Esta pasada |
| PR y releases (#316, #353, #356, #372 a #388, `v1.3.11`) | `gh` con la cuenta municipal | Esta pasada |
| Commits citados (`e5274009`, `24b09cc2`, `5fccf865`, `56f36b1a`, `a4e37d7e`, `b32ee8dc`) están en `origin/main` | `git merge-base --is-ancestor` y lectura del código | Esta pasada |

## D. Sin verificar

- **Que el correo llegue**: solo consta la configuración de Graph, no una entrega real.
- **Copia de la clave de los respaldos fuera del servidor.**
- **Instalación de R9** en el VPS: el run 46345548181 no había concluido a las 05:02 UTC del 30-nov.
- **Que cada merge a `main` (R6, R7, R8a) quedó instalado**: se vieron los merges, no cada despliegue.
- **Estado legal de `grabacion-de-terreno`**: si las puertas se cerraron fuera del repo, no hay registro acá.
- **Proxy delante de Caddy** (cabeceras duplicadas, `REDACTADO` del RUT en el log): sin acceso al VPS.
- **`TERRENO_VERSION_MINIMA` y `TERRENO_VERSION_VIGENTE`** en producción.
- **Que `activitylog:clean --force` esté borrando** en producción (está agendado desde `24b09cc2`).
- **Las seis migraciones del 27-sep** que `docs/PENDIENTE.md` da por no aplicadas: no se consultó la base.
- **Administrador real, datos reales de la Muni y flota completa en 1.3.11**: se infiere del uso, no se comprobó.
- **Pruebas en teléfono real** de la huella, la geocerca, la proximidad, el rastro nativo y el token cifrado.
- **El resto de `docs/PENDIENTE.md`**: se leyó completo, pero solo se marcó como resuelto lo que tenía evidencia en el código, en GitHub o en los datos de arriba. Las deudas de accesibilidad, E2E y rendimiento de septiembre no se revisaron una por una.
