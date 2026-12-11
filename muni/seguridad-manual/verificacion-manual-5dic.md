# Verificación del manual de usuario vs. el sistema real

**Manual verificado:** `manual-v2-texto.md` (13 capítulos + 5 anexos, 1.185 líneas).
**Código verificado:** `/home/cesar/Dev/muni/seguridad-graneros`, rama `origin/feature/release-5dic-integracion`, commit `3695cb3d` ("fix(privacidad): la minimización de cédula compara el rango congelado y no pisa un false original", 2026-12-05).

**Comprobación previa de la rama:** `origin/develop` (`b398cc00`) **es ancestro** de la rama de release, que añade 16 commits encima. El árbol extraído de `3695cb3d` es, entonces, el código que va a producción. `origin/main` (`b433ff78`) **NO** es ancestro de la rama de release: la release se integra después.

**Método:** lectura literal del código de producción (`app/`, `resources/`, `routes/`, `config/`, `database/`, `bootstrap/`) contra el manual, texto por texto. Se descartaron las apariciones en `tests/`, `e2e/`, `docs/` y `CHANGELOG.md` (salvo cuando se dice explícitamente que no hay código de producción). Todo lo que se marca "no confirmable" está fuera de este repositorio (paquete Composer `muni-graneros/laravel-muni-mfa`, paquete `muni-graneros/laravel-muni-ui` v0.23.0, catálogo de dispositivos municipal, instalador de Android).

---

## (a) Veredicto

**Sí, el manual describe el sistema real — con un desajuste de unos veinte textos y una promesa que no se cumple.**

- El manual acierta en la arquitectura, los roles, los permisos, casi todos los plazos, los flujos, los atajos y el 90 % de los textos citados. La estructura de la sala, del panel, de la app de terreno y del sitio público está descrita con fidelidad.
- **Hay que corregir ~20 citas textuales** antes de entregarlo en mano: o el texto no calza con lo que el usuario ve en pantalla, o el manual junta en una línea dos textos que en pantalla salen en dos líneas (o al revés).
- **Hay una promesa que no se cumple y una afirmación que es falsa**: la sección 13.2 lista plazos de la release 3 de telefonía 1511 como si fueran "los plazos con que el sistema funciona hoy", y la sección 5.1 afirma que el pie del sitio "todavía muestra la redacción anterior" de la Ley 21.719 cuando **ya está corregido** en la rama.
- La sección 7 (Telefonía 1511) está bien como está: el manual la declara no publicada varias veces y la release 3 no está en el árbol. Ese es el patrón correcto.

---

## (b) Tabla de correcciones

Ordenada por impacto sobre quien usa el sistema. "Sección del manual" = capítulo/sección de `manual-v2-texto.md`.

### B.1 — Correcciones obligatorias (el texto que el usuario busca en pantalla y no encuentra)

| Sección | Lo que dice el manual | Lo que es realmente | Archivo:línea | Qué cambiar |
|---|---|---|---|---|
| 1.4 (interruptores) | Lista `transcribir_llamadas`: «transcripción de llamadas (ver nota en 7.5)» | **Ese interruptor no existe.** No está en `config/features.php` (29 features declaradas) ni en la allowlist del panel | `config/features.php` (sin entrada) · `app/Support/Interruptores/InterruptoresAdministrables.php:26-92` (10 interruptores administrables, ninguno de transcripción) | **Quitarlo de la lista.** Si se quiere dejar la pista, escribirlo como «no existe todavía: la transcripción en vivo de la llamada viene con la release 3 de la sala». Hoy la lista induce a error sobre lo que el administrador puede tocar. |
| 5.1 (nota del pie) | «(El sitio público todavía muestra la redacción anterior, "se tratan según la Ley 21.719". Ese cambio de texto se aplica junto con la publicación de este manual…)» | **Falso en esta rama.** El pie ya dice la redacción nueva, y el cambio entró con el commit `8bfcf820` ("Textos: la Ley 21.719 todavía no está en vigor"), que está en la rama de release | `resources/views/components/sitio/pie.blade.php:23` | **Borrar la nota.** Y corregir la cita: el pie real es «Los datos personales que se entregan en este sistema se tratan **conforme a la Ley 19.628**, solo para el aviso que los pide. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.» (el manual transcribe «se tratan solo para el aviso que los pide. Hoy rige la Ley 19.628…», que es otra redacción). |
| 13.3 | «Los textos del sitio público que mencionan la Ley 21.719 se están corrigiendo para decir lo mismo.» | Ya están corregidos | `resources/views/components/sitio/pie.blade.php:23` · `resources/views/components/denuncia/marco.blade.php:170-171` | Reescribir la sección como «ya está corregido» (o borrar la afirmación de que falta algo). |
| 9.3 y 5.8 | «Pedir ubicación al afectado» | El botón dice **«Pedir ubicación»**. La forma larga se quitó a propósito porque no cabía en el menú de la fila | `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:1364` (comentario explicativo en `:1362-1363`) | Cambiar a «Pedir ubicación». El modal se titula «Generar enlace de ubicación» (`:1372`) y el botón es «Generar» (`:1374`). |
| 9.3 | «Enlace generado — copialo ahora» | «Enlace generado — **cópialo** ahora» (con tilde) | `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:1384` | Poner la tilde. |
| 6.8 | «⚠ PÁNICO» | La insignia de la tarjeta es **«▲ PÁNICO»** (triángulo ▲). El «⚠» es una forma aparte, en los avisos de plazo | `resources/js/consola/components/sala/TarjetaDeIncidente.tsx:246` · `resources/js/consola/components/sala/AvisosDeSla.tsx:34-35` | Poner «▲ PÁNICO» para la tarjeta, y «PÁNICO» (con «⚠») para la franja de plazo. |
| 11.1 | «No se puede quitar el rol al último administrador…» | «No se puede quitar el rol al último administrador**: el sistema quedaría sin nadie que lo administre.**» (dos puntos, no raya; y sigue con una frase) | `app/Filament/Resources/UserResource.php:222` | Citar el literal completo con los dos puntos. |
| 8.7 | «Todo enviado — No queda nada en cola.» | Son **dos párrafos separados**, sin raya: título «Todo enviado» y detalle «No queda nada en cola.» | `resources/app-terreno/ui/ColaPendiente.tsx:47` (render en `:123-128`) | Escribir «Todo enviado» / «No queda nada en cola.» como dos mensajes, o joined con «.». |
| 8.8 | «Lo de hoy» | La pantalla muestra **«Lo de hoy (N)»** con el número de siempre entre paréntesis | `resources/app-terreno/ui/LoDeHoy.tsx:52` | Anotar «Lo de hoy (N)». |
| 2.6 | «Sin conexión — No pudimos cargar tus avisos…» | «Sin conexión» (título) + «No pudimos cargar tus avisos **porque este teléfono no tiene internet en este momento.**» | `resources/views/vecino/sin-conexion.blade.php:36-37` | Corregir el literal. |
| 5.7 | «Seguridad Municipal — Tu aviso tiene novedades.» | El push tiene **título** «Seguridad Municipal» y **cuerpo** «Tu aviso tiene novedades.», en campos separados (sin raya) | `resources/vecino/sw.js:26` | Describir título y cuerpo por separado. |
| 5.4 | «¿En qué va tu aviso?» (la primera vez, sin «¿») | Solo existe con interrogación: **«¿En qué va tu aviso?»** | `resources/views/consulta/formulario.blade.php:9` | Corregir la primera aparición. |
| 5.1 (paso 3) | «Consulta tu aviso…» | El enlace de la portada dice **«Consulta tu aviso con tu código de seguimiento»** | `resources/views/sitio/portada.blade.php:76` | Usar el texto completo. |
| 5.2 (paso 6) | «Avísame por correo» | La casilla dice «**Avísame por correo cuando la central revise mi aviso, cuando una patrulla vaya en camino y cuando se cierre.**» | `resources/js/publico/components/denuncia/Formulario.tsx:773` · `resources/views/denuncia/partials/formulario-sin-javascript.blade.php:239` | Citar la frase completa. |
| 4.1 (paso 1) | «Abre "Acceso funcionarios"» | «Acceso funcionarios» es el **botón del sitio público**; la pantalla de ingreso se titula **«Acceso al sistema»** (el propio manual lo dice en 4.4) | `resources/views/auth/ingresar.blade.php:10` · botón en `resources/views/components/sitio/cabecera.blade.php:47` | Aclarar: «en el sitio público, el botón "Acceso funcionarios"; la pantalla se titula "Acceso al sistema"». |

### B.2 — Textos que el manual junta en una línea y en pantalla son dos (o al revés)

| Sección | Lo que dice el manual | Lo que es realmente | Archivo:línea | Qué cambiar |
|---|---|---|---|---|
| 9.1 | «No se pudo abrir el turno — La dotación tiene que llevar exactamente un conductor.» | Título **«No se pudo abrir el turno»** + cuerpo con el error de validación | `app/Filament/Resources/Turnos/Pages/CreateTurno.php:101-102` · `app/Filament/Resources/Turnos/Schemas/TurnoForm.php:376` | Separar título y cuerpo. |
| 9.1 | «Turno cerrado — La dotación quedó libre para abrir otro turno.» | Título **«Turno cerrado»** + cuerpo «La dotación quedó libre para abrir otro turno.» | `app/Filament/Resources/Turnos/Pages/EditTurno.php:103-104` | Separar. |
| 9.2 | «Dirección ubicada — Revisa el punto antes de despachar.» | Título **«Dirección ubicada»** + cuerpo «Revisa el punto antes de despachar.» (o «Resultado APROXIMADO: confirma el punto antes de despachar.» si el geocodificado fue aproximado) | `app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php:316-319` | Separar, y mentionar la variante «APROXIMADO». |
| 9.7 | «Fecha de nacimiento acreditada — Ya se puede recibir una solicitud ARCOP de esta persona.» | Título + cuerpo, dos líneas | `app/Filament/Pages/AcreditarEdadArcop.php:195-196` | Separar. |
| 11.1 | «Contraseña segura generada — Haz clic en el icono del ojo para verla.» | Título + cuerpo, dos líneas | `app/Filament/Resources/UserResource.php:141-142` | Separar. |
| 11.4 | «Base de datos — No responde…» | Son dos campos de la misma tarjeta: nombre «Base de datos», detalle «**No responde. No se puede tomar ninguna denuncia.**» | `app/Filament/Pages/SaludDelSistema.php:110` y `:112` | Corregir el detalle literal. |
| 9.6 | «Ver original (queda registrado)» | Rótulo **«Ver original»**; la aclaración va aparte (tooltip + descripción del modal): «Queda registrado quién lo vio, cuándo y con qué motivo.» Además está en la **ficha del procedimiento**, no en «Cronología de audio» | `app/Filament/Resources/Procedimientos/Schemas/ProcedimientoInfolist.php:252-258` | Corregir el rótulo y la ubicación (el manual §9.6 lo lista en la misma tabla que «Cronología de audio», lo que hace creer que están en la misma pantalla). |
| 9.5 | «Mantenciones» alimenta la tarjeta «Vencidos / Vencen pronto» | «Vencidos» y «Vencen pronto» son **dos rótulos distintos** (widget de flota y opciones del filtro de Móviles), y **no están en «Mantenciones»**: la tabla de Mantenciones solo filtra por Móvil/Desde/Hasta | `app/Filament/Widgets/VehiculosPorVencerWidget.php:95,103` · `app/Filament/Resources/Vehiculos/Tables/VehiculosTable.php:117-118` · `app/Filament/Resources/MantencionesVehiculo/Tables/MantencionesVehiculoTable.php:57-65` | Corregir: la tarjeta es de **Móviles/flota**, no de Mantenciones. |
| 10.2 | «Mínimo de casos» | El rótulo lleva dos puntos: **«Mínimo de casos:»** | `resources/views/filament/pages/tablero-de-gestion.blade.php:30` | Poner los dos puntos. |
| 11.3 | «N de los M eventos más recientes coinciden con el filtro.» | El texto real lleva los números: «{visibles} de los {total} eventos más recientes coinciden con el filtro.» (y en singular: «{visibles} del evento más reciente coincide con el filtro.») | `resources/js/consola/pages/Eventos.tsx:38-47` | Escribirlo con la variable, no con letras. |
| 12.5 | «Audio borrado por plazo de conservación» | El literal real es «Audio borrado por plazo de conservación. **La fila se conserva como registro.**» | `resources/views/filament/widgets/cronologia-de-audio.blade.php:65` · `resources/views/filament/widgets/todo-sobre-este-caso.blade.php:83` | Citar la frase completa. |
| 6.7 | «Noche (bajo brillo)» | El botón muestra «**Noche (bajo brillo) activada**» / «**Noche (bajo brillo) apagada**» | `resources/js/consola/components/sala/BotonDeModoNoche.tsx:33` | Anotar el sufijo de estado. |
| 6.1 | «Carga» | En pantalla es «**Carga: Normal**» / «**Carga: Exigida**» / «**Carga: Saturada**» | `resources/js/consola/components/sala/SemaforoDeCarga.tsx:51` · `resources/js/consola/sala/carga.ts:52-61` | Dar los tres valores, no solo el rótulo. |
| 6.3 | «Ficha» | No hay un botón «Ficha» en la tarjeta: el botón visible es «**Ver en el mapa**»; «Ficha del incidente» es el título del panel de ficha | `resources/js/consola/components/sala/TarjetaDeIncidente.tsx:413` · `resources/js/consola/components/sala/FichaDeIncidente.tsx:93` | Corregir el nombre del botón. |
| 6.5 (paso 5) | «Escribe la calle, elige de la lista y agrega el número» | El texto real sigue: «…y agrega el número**. Si no aparece, escribe la dirección a mano.**» | `resources/js/consola/components/sala/ModalDeRegistro.tsx:760` | Citar completo. |
| 5.7 | «Revisado.» como estado del vecino | No es un literal propio: el estado completo es «**Revisado. Esperando una patrulla disponible.**» | `app/Support/Publico/EstadoParaElVecino.php:44` | No citar «Revisado.» suelto. |

### B.3 — Textos que el manual da como literales pero son plantillas con valores

El manual los entrecomilla como si fueran literales exactos ("los textos … se escriben tal cual", convención de la página 12). En pantalla son el valor real. No es un error de contenido, pero conviene marcar la convención: **X = el valor en pantalla**.

| Sección | Plantilla del manual | Archivo:línea |
|---|---|---|
| 3.1 | «Hay una versión nueva de la app (X). Se instala al terminar el turno.» | `resources/app-terreno/ui/AvisoDeActualizacion.tsx:162` |
| 3.1 | «La app se actualizó a la versión X.» | `resources/app-terreno/ui/AvisoDeActualizacion.tsx:141` |
| 3.2 | «Actualización disponible: X» | `resources/app-terreno/ui/AvisoDeActualizacion.tsx:169` |
| 6.4 | «Entregado al teléfono hh:mm» | `resources/js/consola/components/sala/TarjetaDeIncidente.tsx:321` |
| 8.7 | «N acciones esperando señal» | `resources/app-terreno/ui/ColaPendiente.tsx:52` |
| 12.1 | «Aviso sin atender · Folio 2026-000123» | `app/Notifications/Avisos/AvisoDelCad.php:162` |
| 12.1 | «Móvil P-01 salió de la comuna» | `resources/js/consola/sala/useSalaEnVivo.ts:60` |
| 6.8 | «Móvil P-01 lleva 20 min sin reportar posición» | `resources/js/consola/sala/useSalaEnVivo.ts:90` |
| 8.3 | «A 1,2 km · ~4 min» | `resources/app-terreno/ui/IncidenteAsignado.tsx:288` (formato: `A {distancia} · ~{minutos} min`) |
| 5.7 | «Llegada estimada: entre X y Y min.» | `app/Support/Publico/LlegadaParaElVecino.php:42` |

### B.4 — Afirmaciones de contenido que no se sostienen en el código

| Sección | Lo que dice el manual | Lo que es realmente | Archivo:línea | Qué cambiar |
|---|---|---|---|---|
| 3.5 (paso 1) | «se integra a la rama principal (main) y el sistema la despliega solo, **de madrugada**, con un flujo automático que primero la prueba» | El despliegue **no es de madrugada**: se dispara con `workflow_run` al terminar el CI en `main` (o manual con `workflow_dispatch`). **No hay `schedule:` en ningún workflow del repo.** Lo de «un flujo automático que primero la prueba» sí es cierto: exige CI verde | `.github/workflows/imagen.yml:31-39` | Cambiar «de madrugada» por «después de que el CI de la rama principal quede en verde». |
| 3.5 (paso 4) | «Si algo falla, vuelve solo a la versión anterior y avisa.» | Revertir el **código** sí es automático, pero si la migración ya corrió, **volver el código NO revierte el esquema** y restaurar la base es un paso manual | `.github/workflows/imagen.yml:709` | Añadir el matiz: el manual ya explica la compuerta de migraciones (paso 3), pero no este caso. |
| 3.6 | Tabla «Novedades por versión» con fechas del 5-dic y del 4-dic | El CHANGELOG de la rama **no tiene ninguna sección fechada de diciembre**: todo lo de noviembre-diciembre está bajo «## [Sin publicar]», y la última versión con fecha es «## [1.3.4] - 2026-10-29». El código de seguimiento de 12 caracteres, el modal «Registrar incidente», el rol Gestión de riesgo y la agrupación de avisos están todos bajo «[Sin publicar]», no bajo «4 de diciembre» | `CHANGELOG.md:6` y `CHANGELOG.md:907` | La atribución por fecha es editorial. Si se quiere sostener, hay que cortar la versión en el CHANGELOG. |
| 1.4 | «Al 5 de diciembre de 2026, **en producción**: la app del vecino (`pwa-del-vecino`) está apagada y la denuncia en la página nueva (`denuncia-en-react`) está apagada.» | El código declara ambas **apagadas por omisión**, lo que es coherente; pero el estado real de producción vive en las filas de Pennant, en la base, y no es verificable desde el árbol | `config/features.php:116` (`pwa-del-vecino => false`) · `config/features.php:49` (`denuncia-en-react => false`) | Marcarlo como «según el código» o confirmarlo contra la base de producción antes de imprimirlo. |
| 2.2 (nota) | «La app de terreno vigente es la 1.3.12 (4 de diciembre de 2026)» | **Confirmado por la etiqueta git `v1.3.12`**, que apunta a `b433ff78` del 4-dic-2026 07:41. PERO: esa etiqueta **no es ancestro de la rama de release** (`git merge-base --is-ancestor v1.3.12 origin/feature/release-5dic-integracion` → no), o sea que la APK 1.3.12 se construyó desde `main`, no desde esta rama. Y el número de versión **no está en el código**: se inyecta al compilar (`-PterrenoVersionName`), con valor por omisión `0.0.0-PRUEBA-local` | `android/app/build.gradle:8-9,32-33` · `tools/version-apk.mjs` | Añadir de dónde sale el número (la etiqueta de la release) y aclarar que la APK salió de `main`, no de la rama de release. |
| 3.1 (nota) | «El servidor que entrega la app todavía sirve la 1.3.11 porque la sincronización no se ha lanzado» | **No confirmable desde el árbol**: es el valor `TERRENO_VERSION_VIGENTE` del `.env` del servidor, que escribe el workflow de sincronización | `.github/workflows/sincronizar-apk-vps.yml:288-291` | Confirmar contra el servidor o marcarlo como pendiente de verificación. |
| 9.4 | «usa el rol "Gestión de riesgo" **del panel**» | **No existe ninguna pantalla ni recurso llamado «Gestión de riesgo»**. Es un rol que acota el panel: entra a `/admin` con `access_panel_admin` y ve solo el recurso «Incidentes», filtrado al grupo «Emergencias» | `app/Support/Roles.php:46,58` · `database/seeders/RolesSeeder.php:47-52` · `app/Support/Despacho/AlcanceDeIncidentes.php:64-100` | Decir que es un rol que limita el panel, no una pantalla. Todo lo demás que dice el manual del rol es cierto (verificado abajo). |
| 9.4 | «los cinco tipos del grupo "Emergencias" (incendio en casa, incendio forestal, inundación, daños por sismo, árbol o cable caído)» | Los nombres reales son: «**Incendio en una casa o edificio**», «**Incendio de pastizal o forestal**», «**Inundación o anegamiento**», «**Daños por sismo**», «**Árbol o cable caído**» | `database/seeders/TiposIncidenteSeeder.php:55-59` · grupo en `app/Models/TipoIncidente.php:66` | Usar los nombres exactos (o dejar claro que son abreviaturas). |

### B.5 — Textos que pertenecen a sistemas externos (el manual debe decirlo antes, no después)

El manual acierta al marcar esos textos al final de la sección 2.2, pero en §4.1 y §2.2 los presenta como si fueran de este sistema. Cuando el manual se entrega en mano y el usuario no encuentra el texto, pierde confianza.

| Sección | Texto | Dónde vive de verdad |
|---|---|---|
| 2.2 | «Verificar código», «Tu código sirve: descarga la app», «Descargar la app», «No pudimos verificar el código.», «Todavía no se puede descargar», «Demasiados intentos. Espera unos minutos **antes de volver a intentarlo**.» | Página externa `/instalar` del catálogo de dispositivos municipal (`dispositivos.municipalidadgraneros.cl`, referenciado en `config/despacho.php:252`). **Ninguno de estos literales está en este repositorio** (sí están en `docs/manual/roles/puesta-en-marcha-telefono.md`). |
| 2.2 | «App no instalada», «Conflicto con un paquete existente» | Mensajes del **instalador de Android**, no del sistema |
| 4.1 y Anexo D | «Verificación en dos pasos», «Verificar e ingresar», «El código ingresado es incorrecto o ha expirado.», «¿No eres tú? Cerrar sesión» | Paquete Composer `muni-graneros/laravel-muni-mfa` (`composer.json:30`, `^1.26.1`), cuyo `vendor/` no está en este repo. **No confirmables contra este árbol**; confirmarlos contra el paquete antes de imprimir |
| 2.2 (paso 3) | «El enlace de descarga vale 10 minutos» | Es el plazo de la **página externa** `/instalar` (así lo dice `docs/manual/roles/puesta-en-marcha-telefono.md:52`). El enlace firmado de descarga del APK que sí sirve este sistema vive **60 minutos** por omisión | `config/despacho.php:183` (`terreno_version_minutos_expiracion` = 60) |
| 3.3 | «Emitir código de inscripción», «Dar de baja», «Copiar enlace», «Listo, ya lo anoté», el panel «Teléfonos» | Panel del catálogo de actualizaciones, **fuera de este repositorio**. El manual ya lo insinúa, pero conviene decirlo de frente |
| 9.7 | «Tomar», «Rectificar», «Suprimir», «Descargar el expediente», «Plazo legal», «Solicitud acogida.», «Rectificación aplicada y solicitud acogida.», y la pantalla «Solicitudes ARCOP» | Paquete `muni-graneros/laravel-muni-ui` **v0.23.0** (`composer.lock:5768`), registrado con `PanelArcopPlugin` en `app/Providers/Filament/AdminPanelProvider.php:310-319`. **Verificados correctos** contra el `vendor/` instalado: `SolicitudResource.php:83` («Solicitudes ARCOP»), `:373` («Plazo legal»), `:412` («Tomar»), `:554` («Rectificar»), `:599` («Rectificación aplicada y solicitud acogida.»), `:634` («Suprimir»), `:852` («Descargar el expediente»), `:495` («Solicitud {estado}.» → «Solicitud acogida.»). Conviene decir que la pantalla es del paquete compartido |

---

## (c) Lo que quedó verificado y está bien

**Roles y permisos (§1.3, §5, §9, §11) — todo correcto.**
- Los seis roles del sistema existen con esos nombres: `administrador`, `operador`, `supervisor`, `jefatura`, `patrullero`, `gestion_riesgo` (`app/Support/Roles.php:22-46`) y la etiqueta visible «Gestión de riesgo» (`:58`). «Vecino» y «afectado» no son roles del sistema (son actores públicos), lo cual es coherente con lo que dice el manual.
- «Al ingresar, el operador y el supervisor llegan a la sala; la jefatura y el administrador, al panel»: exacto (`app/Models/User.php:286-291`: operador/supervisor → `/consola/sala`; el resto → `/admin`; el patrullero → `/app-de-terreno`).
- «Gestión de riesgo»: **todo lo que dice el manual del rol es cierto** — entra al panel, ve solo el grupo «Emergencias», agrupa, no despacha, no cancela, no borra, no ve turnos, no entra a la sala (403 en `app/Http/Middleware/SoloOperacionDeLaCentral.php:32`) y el motivo de una agrupación fuera de alcance no nombra el folio ajeno (`app/Support/Despacho/AlcanceDeIncidentes.php:43`).
- Reparto por rol verificado contra `database/seeders/RolesSeeder.php:225-263`: «Reporte de operación» y «Tendencias» los ven operador, supervisor y jefatura (§10.2 ✅); «Tablero de gestión», supervisor y jefatura (§10.2 ✅); «Tipos de incidente», supervisor y administrador (§9.8 ✅); «Plantillas de cierre», jefatura y administrador (§9.8 ✅); «Mantenciones», jefatura y administrador (el supervisor solo ve) (§9.5 ✅); «Cancelar el incidente», supervisor ✅; «Revocar acceso de terreno», supervisor y administrador ✅ (`UserResource.php:357`); «Restablecer segundo factor», administrador ✅ (`UserResource.php:903`); ciclo ARCOP de mesón (operador) / resolución (supervisor y administrador) / seguimiento (jefatura) ✅.
- «Lo hace el supervisor (necesita el permiso de cancelar) y Gestión de riesgo (solo sobre avisos aún no despachados)»: exacto (`app/Services/Despacho/AgrupadorDeIncidentes.php:283-303`). «Un pánico no se agrupa»: exacto (`:280`).

**Rutas y pantallas (§1.2) — todas las que el manual nombra existen.**
Sala `/consola/sala` (`routes/consola.php:97`), panel `/admin` (`app/Providers/Filament/AdminPanelProvider.php:190`), app de terreno (`resources/app-terreno/`), sitio público `/` + `/preguntas-frecuentes` (`routes/sitio.php`), app del vecino `/vecino/*` (`routes/vecino/`: inicio, avisos, ajustes, cierre, denuncia, enlace, vincular), enlace de ubicación `/ubicacion/{token}` (`routes/web.php`), catálogo de actualizaciones (externo). Pantallas del panel verificadas una a una: «Incidentes», «Turnos», «Móviles», «Combustible», «Inventario», «Mantenciones», «Plantillas de cierre», «Tipos de incidente», «Respuestas de vecinos», «Usuarios», «Roles», «Auditoría», «Onboarding», «Salud del sistema», «Interruptores del sistema», «Reporte de operación», «Tendencias», «Tablero de gestion», «Acreditar edad (ARCOP)». Todas existen con ese nombre.
- **Screens que existen y el manual no menciona, de uso diario:** «**Procedimientos**» (grupo Operación, `app/Filament/Resources/Procedimientos/ProcedimientoResource.php`) — el manual solo cubre el procedimiento desde la app de terreno (§8.5), pero en el panel hay una lista completa con creación y edición. Y «**Calles**» (grupo Configuración, `Calles/CalleResource.php:40`), que es el catálogo del autocompletado de direcciones de la denuncia. No son urgentes, pero un supervisor que busque «el procedimiento que el patrullero registró» no lo encontrará en el manual.

**Números y plazos (§13.2 y el resto) — todos los verificados, ninguno falla.**

| Dato | Manual | Real | Archivo:línea |
|---|---|---|---|
| RUT/teléfono/correo/identidad del denunciante (aviso resuelto) | 180 días | 180 | `config/despacho.php:604` |
| Rastro GPS de los móviles | 30 días | 30 | `config/despacho.php:313` |
| Fotos de evidencia (cierre), de procedimiento y adjuntas del vecino | 180 días | 180 | `config/despacho.php:495-503` |
| Foto del odómetro | 365 días | 365 | `config/despacho.php:498` |
| Audio de la intervención | 180 días | 180 | `config/despacho.php:527` |
| Dictado por voz | 1 día | 1 | `config/despacho.php:529` |
| Capturas de cámara: descartada / confirmada | 7 / 180 días | 7 / 180 | `config/despacho.php:574-575` |
| Avisos del CAD | 90 días | 90 | `config/avisos.php:131` |
| Bitácora del canal del vecino | 180 días | 180 | `config/vecino.php:56` |
| Registro de avisos al vecino (sin datos personales) | 12 meses | 12 | `config/vecino.php:61` |
| Teléfono del vecino sin uso | 90 días | 90 | `config/vecino.php:28` |
| Vínculo teléfono↔aviso y respuesta del vecino | 180 días | 180 (la respuesta se anonimiza: `comentario`/`ip_hash` a null, no se borra) | `app/Console/Commands/PurgarDatosDelVecino.php:41,51-52,70` |
| Enlace mágico de la app del vecino | 15 minutos | 15 | `config/vecino.php:35` |
| Token de acceso | 7 días | 7 (168 h) | `routes/console.php:139` (`sanctum:prune-expired --hours=168`) |
| Trabajos fallidos de la cola | 30 días | 30 (720 h) | `routes/console.php:217` |
| Respaldos de la base | 37 días (7 + 30) | 7 + 30 | `config/backup.php:365,372` y `.github/workflows/imagen.yml:810` (`-mtime +37 -delete`) |
| Lecturas de fichas / teléfonos de terreno / espejo de personas | Sin plazo definido | Sin valor por omisión | `config/trazabilidad.php:21,24` · `config/privacidad.php:80` |
| Llamadas del 1511 sin incidente | 180 días (no publicado) | — | ver (d) |
| Transcripción en vivo | 180 días (no publicado) | — | ver (d) |

Otros plazos verificados: **15 minutos** del enlace de ubicación (`config/despacho.php:273`) · **90 días** de la huella (`app/Support/Interruptores/InterruptoresAdministrables.php:81`) · **24 h** del código de inscripción (página externa; también `docs/manual/roles/puesta-en-marcha-telefono.md`) · **2 horas** del borrador local del modal (`resources/js/consola/sala/borradorDeRegistro.ts:21`) · **16 h** para el cierre automático de turnos olvidados (`config/despacho.php:537`) · **3 intentos por hora** al restablecer el segundo factor (`app/Support/Acceso/RestablecimientoDeSegundoFactor.php:47,123`) · **20 registros por minuto** en el modal «Registrar incidente» (`app/Providers/AppServiceProvider.php:790`) · **400 días** del reporte (`app/Filament/Pages/ReporteOperacion.php:51,111`; `app/Http/Controllers/ExportarHistoricoController.php:30,51`) · **37 días** de respaldo (§3.5 paso 7, exacto).

**Versiones (§2.2, §3.1, §4.3).**
- Huella: exige **app 1.3.10 o posterior** y vence a los **90 días** — exacto (`app/Support/Interruptores/InterruptoresAdministrables.php:81-82`; el `config/features.php:287` dice «APK 1.3.9 o posterior», una discrepancia interna del propio código que no afecta al manual).
- Versión mínima del interruptor `ingreso-con-huella`: `false` por omisión ✅.
- Catálogo: consulta **al abrir la app y cada 6 horas** — exacto (`resources/app-terreno/ui/useActualizacion.ts:8,10`).
- `tools/version-apk.mjs` existe y calcula el `versionCode` (mayor·10000 + menor·100 + parche).

**Códigos y flujos (§5.3, §5.4, §5.5, §6).**
- **Código de seguimiento: 12 caracteres, forma `XXXX-XXXX-XXXX`, alfabeto sin 0/O, 1/I/L** — exacto (`app/Support/Publico/CodigoDeConsulta.php:20-21,23,36-45`). La forma `ABCD-EFGH-JKMN` del manual es correcta. Acepta los de 10 caracteres ya emitidos (`:27,56-66`), y el manual lo dice bien. Se guarda solo el HMAC (`:61-63`).
- El QR se genera en el servidor y el enlace lleva el código en el fragmento (`/consultar#c=…`) — el CHANGELOG lo confirma y el manual no lo contradice.
- Folio: `2026-000123` (correlativo por año) — correcto.
- RUT: el manual dice «12.345.678-5» como ejemplo; el sistema valida RUT chileno con ese formato ✅ (`resources/js/publico/components/denuncia/Formulario.tsx:424`).

**Textos de pantalla: ~250 cadenas verificadas una a una.** Casos que vale la pena destacar por estar 100 % exactos y ser los que más se tocan:
- Sala: «En vivo» · «Cola» / «Tablero» / «Mapa» (pestañas) · «Confirmar» · «Descartar el aviso» · «Motivo es obligatorio.» (interpolado como «{etiqueta} es obligatorio.» con `etiqueta="Motivo"`) · «Asignar patrulla…» · «Reasignar…» · «Desasignar» · «En cola de P-02 (2.º)» · «Una patrulla va en camino.» · «No hay patrullas disponibles en este momento.» · «Hay filtros puestos: los pánicos se muestran siempre, coincidan o no.» · «Enterado (confirmado por radio)» · «Deshacer Enterado» · «Nota de traspaso publicada.» · «Despachados» / «Cerrados» / «Tiempo medio de asignación» · «Incidentes abiertos (N)» · «No se pudo cargar el mapa. Revisa la conexión y vuelve a intentarlo.» · las cuatro capas «En vivo» / «Recorrido» / «Calor» / «Cobertura».
- Modal «Registrar incidente»: «Registrar» · «Registrar incidente» · «Registrar y asignar» · «Llamada telefónica» (por omisión) · «Qué pasa (obligatorio)» · «Cuándo ocurrió» · «Ahora» · «Informante (opcional)» · «Marcar en el mapa» · «Revisa los campos marcados: el incidente no se registró.» · «Describe qué pasa con al menos 5 caracteres.» · «No hay conexión con el servidor. Lo que escribiste se conserva: vuelve a intentarlo.» · «Recuperamos lo que estabas escribiendo (hace X min).» · «Descartar borrador» · el aviso al informante «Sus datos se usan solo para atender este aviso y contactarlo si hace falta. Puede no darlos.» (marcado como borrador en el manual: correcto, el propio código lo marca como pendiente de Jurídica).
- Sitio público: «¿Es una emergencia en curso? Llama» · «Denunciar un hecho» · «Cómo funciona» · «Abrir la app del vecino» · «¿No sabes a quién llamar? Revisa las preguntas frecuentes» · «Números que ya conoces» · el aviso «Borrador» de las preguntas frecuentes · «¿Qué está pasando?» · «Cuéntanos qué viste» · «¿Cuándo ocurrió?» · «Enviar aviso» · «Aviso recibido» · «Recibimos tu aviso. La central lo va a revisar y, si corresponde, despacha una patrulla.» · «Tu número de folio» · «Recibido. La central lo está revisando.» · «Cerrado sin despacho.» · «Revisado. Esperando una patrulla disponible.» · «Atendido y cerrado.» · «Una patrulla está en el lugar.» · «Folio copiado al portapapeles.» · «Guardar comprobante» · «Copiar folio» · «Copiar enlace» · «¿En qué va tu aviso?» · «Consultando tu aviso…» · «No encontramos un aviso con ese código. Revisa que esté bien escrito.» · «¿Tu denuncia es anterior y no tienes código?» · «Recupera tu código de seguimiento» · «Recuperar mi código» · «¿Conseguiste un dato más?» · «Agregar el dato» · «Gracias. Tu dato quedó agregado al aviso y la central lo va a ver junto con el resto.» · «Por tu privacidad, este correo no incluye el detalle de lo que reportaste.» · «Compartir mi ubicación» · «Enviar la dirección» · «Ubicación recibida» · «Gracias. Ya avisamos a la Municipalidad de Graneros para que envíe ayuda a tu ubicación.»
- App del vecino: las 26 cadenas de la tabla de §5.7 están todas literales salvo las tres anotadas en B.1 («Sin conexión…», «Seguridad Municipal — Tu aviso tiene novedades.») y el encabezado de «Lo de hoy» (que es de la app de terreno). «Mis avisos», «Vincular un aviso con folio y RUT», «Ver mi aviso», «Hacer una denuncia», «Todavía no hay avisos en este teléfono», «Ajustes», «Avisarme cuando cambie mi aviso», «Sonido», «¿Se resolvió tu aviso?», «Gracias por tu respuesta.», «Gracias. Lo revisará un supervisor.», «Borramos tu respuesta.», «Listo. Este teléfono ya no guarda tus avisos. Tus avisos siguen en la central.» ✅
- App de terreno: «En línea» · «GPS ok» · «Al día» · «Ingresa a tu turno» · «Para empezar» · «Esperando que la central abra tu turno» · «Sin señal: no se pudo consultar tu turno» · «Reportando tu posición a la central.» · «Todo enviado» · «Falta el permiso de ubicación: la central no te ve.» · «Las credenciales no coinciden.» · «Checklist de salida registrada.» · «Necesitas una ronda abierta para registrar.» · «Tienes un incidente en curso: termínalo o pide a la central que lo reasigne.» · «Incidente asignado» · «Aceptar incidente» · «Aceptado» · «En sitio» · «Cómo llegar» / «Llegué al lugar» · «Cómo terminó» · «Qué pasó» · «Adjuntar foto» · «PÁNICO» / «¿SEGURO? TOCA DE NUEVO» · «La central no recibió tu aviso de emergencia: quedó guardado y se reintenta solo. Pide apoyo por radio ahora mismo.» · «Llamar a la central» · «Enviar SMS a la central» · «Registrar procedimiento» · «Cerrar procedimiento» · «Cursar una infracción» · «1 infracción cursada en este procedimiento.» · «Usar esta patente» / «Guardar corrección» · «Patente confirmada» · «Grabar intervención» / «Detener» / «Dictar» · «Grabando · esta intervención queda registrada» · «Texto dictado: revísalo antes de guardar» · «Cerrar turno» · «Foto del tablero» · «Confirmar cierre» · «Turno cerrado. Se cerró la sesión de este teléfono.» · «Salir del dispositivo» · «Inscribir este teléfono en el catálogo de actualizaciones» · «Antes de inscribir tu teléfono» · «Leí el texto y acepto inscribir mi teléfono» · «Aceptar e inscribir» · «Todo listo: este teléfono está preparado para el turno.» · «Este teléfono no abrió el ajuste…» · los ocho botones de permisos («Activar la ubicación», «Permitir todo el tiempo», «Activar ubicación precisa», «Quitar el ahorro de batería», «Permitir actualizaciones», «Activar notificaciones», «Permitir el micrófono», «Permitir la cámara») · «Inicio automático» / «Ya lo activé» · «No hay conexión con el catálogo. Intenta de nuevo con señal.» · «Demasiados intentos. Espera unos minutos y vuelve a intentarlo.» · «Este teléfono ya no recibe actualizaciones del catálogo municipal.»
- Atajos: **I** (abrir «Registrar incidente»), **/** (buscar), **?** (ayuda), **Ctrl+Enter** (enviar el modal) — todo exacto (`resources/js/consola/sala/atajos.ts:37-38,56-57`; `resources/js/consola/components/sala/ModalDeRegistro.tsx:615`).

**Resto de contenido (§3.5, §9, §10, §11, §12).**
- Despliegue: respaldo antes de migrar ✅, compuerta `APLICAR_MIGRACIONES` ✅ (`imagen.yml:857-860`), borrado de respaldos de más de 37 días ✅ (`imagen.yml:810`), reversión a la imagen anterior ✅ (`imagen.yml:634,695-757`).
- Denuncia: 10 a 2000 caracteres ✅ (`app/Http/Requests/RegistrarDenunciaRequest.php:111`); modal: 5 a 2000 ✅ (`app/Http/Requests/Consola/RegistrarIncidenteRequest.php:60`).
- Avisos de territorio: «Móvil P-01 lleva 20 min sin reportar posición» ✅ y «Móvil P-01 salió de la comuna» ✅ (`resources/js/consola/sala/useSalaEnVivo.ts:60,90`).
- «Aviso sin atender · Folio 2026-000123» ✅ (`app/Notifications/Avisos/AvisoDelCad.php:162`).
- Canal «Cámara» ✅ (`app/Enums/OrigenIncidente.php:26`); EXIF eliminado de las fotos ✅ (`app/Services/Terreno/FotoDeTerreno.php:479`).
- «Cerrado automáticamente» a las 16 h ✅ (`app/Enums/EstadoTurno.php:21`, `config/despacho.php:537`).
- «Los avisos de denuncias y pánico se están entregando.» ✅ (`app/Filament/Pages/SaludDelSistema.php:132`).
- «Al día» / «Retrasada» / «Sin señal» en la flota ✅ (`app/Enums/EstadoDeSenal.php:66-68`).
- «1 infracción cursada en este procedimiento.» ✅; «Usar esta patente» / «Guardar corrección» ✅; «Patente confirmada» ✅; «Grabando · esta intervención queda registrada» ✅.
- «Cotización del informe»: «Descargar histórico (CSV)» ✅ y el límite de 400 días ✅.
- «Cuentas con acceso» / «Eventos de hoy» / «Entorno» en `/consola` ✅ (`app/Http/Controllers/Consola/EscritorioController.php:96,123,149`).
- «Onboarding» / «Previsualizar» ✅; «Métodos de verificación» ✅; «Mi Perfil» / «Salir» ✅; «¿Olvidaste tu contraseña?» / «Enviar enlace» / «Si el correo está registrado…» / «Tu contraseña fue restablecida. Ya puedes ingresar.» ✅.

---

## (d) Las promesas que no se cumplen

1. **La release 3 de telefonía 1511 no está en el árbol — y el manual publica sus plazos como si funcionaran.**
   No existe en la rama ninguna de estas piezas: la franja «Sonando», la columna «Llamadas del 1511», el botón «Registrar desde esta llamada», los anexos «Sala 101»/«Guardia 102», el modo laboratorio ni la transcripción en vivo. Búsqueda de «Sonando», «Llamadas del 1511», «Registrar desde esta llamada», «Número oculto», «Sala 101», «Guardia 102», «laboratorio» y «transcripción en vivo» en `app/`, `resources/`, `routes/`, `config/` y `database/`: **cero coincidencias**.
   - El manual acierta al marcar la §7 como no publicada (y lo repite en §1.1, §1.2, §3.6 y §7.5/§7.6). Ese es el patrón correcto.
   - **Pero §13.2 mete tres filas de esa release en una tabla titulada «Los plazos con que el sistema funciona hoy»**: «Llamadas del 1511 sin incidente — 180 días (todavía no publicado)», «Transcripción en vivo — 180 días (todavía no publicado)» y **«Llamadas e incidentes de la prueba de laboratorio — 24 horas»**, esta última **sin la marca de «todavía no publicado»**, lo que la presenta como operativa. Además, la frase de entrada de §13.2 («Los tres últimos casos de la tabla no tienen plazo todavía») se refiere a las tres filas de «Sin plazo definido», y queda descolocada por la fila de laboratorio. **Quitar las tres filas de la tabla**, o marcarlas las tres como no publicadas y moverlas a §7.
2. **El interruptor `transcribir_llamadas` no existe** (§1.4). El manual le promete al administrador una casilla que no está en «Interruptores del sistema». Es la versión manejable de la promesa anterior.
3. **El pie del sitio público ya no dice «se tratan según la Ley 21.719»** (§5.1 y §13.3). El manual da por hecho un texto viejo que ya se cambió en esta rama: quien compare el manual con la pantalla verá que no calza, y además el manual se contradice con §13.3.
4. **«Lo de hoy (N)», «▲ PÁNICO», «Pedir ubicación», «cópialo» y las demás citas textuales de B.1**: el manual promete una pantalla literal que difiere. No es una promesa de función inexistente, pero para un manual que se entrega en mano y que declara «los textos … se escriben tal cual», es el defecto más visible.
5. **La sección 7 promete el flujo de la llamada entrante como si ya existiera el botón de la franja** («…Toca el botón "Registrar desde esta llamada"», §7.2 paso 3). Aunque la sección está marcada como no publicada, el paso está redactado en imperativo y se lee como procedimiento. **Marcarlo explícitamente como paso futuro** o moverlo a un recuadro «así será cuando se publique».
6. **§9.4 «usa el rol "Gestión de riesgo" del panel»**: promete una pantalla que no existe; lo que existe es un rol que acota el panel. Un municipal que busque «la pantalla de Gestión de riesgo» no la va a encontrar.
7. **§3.1 «el servidor … todavía sirve la 1.3.11»** y **§1.4 «en producción: la app del vecino está apagada»**: son afirmaciones sobre el estado de producción que no se pueden sostener desde el código (el primero es una variable del `.env` del servidor; el segundo, filas en la base). Verificarlas contra el servidor antes de imprimir, o marcarlas como pendientes de comprobación.

---

## Anexo — Qué no se pudo confirmar desde este repositorio

| Qué | Por qué | Dónde está |
|---|---|---|
| Textos del segundo factor web («Verificación en dos pasos», «Verificar e ingresar», «El código ingresado es incorrecto o ha expirado.», «¿No eres tú? Cerrar sesión») | Paquete Composer `muni-graneros/laravel-muni-mfa` ^1.26.1, cuyo `vendor/` no está instalado en este checkout | `composer.json:30` · `composer.lock` |
| Pantalla y textos del ciclo ARCOP («Solicitudes ARCOP», «Tomar», «Rectificar», «Suprimir», «Descargar el expediente», «Plazo legal», «Solicitud acogida.»…) | Paquete `muni-graneros/laravel-muni-ui` v0.23.0 | Verificados OK contra el `vendor/` instalado del host (`vendor/muni-graneros/laravel-muni-ui/src/Filament/Privacidad/SolicitudResource.php`) |
| Textos de la página `/instalar` del catálogo de dispositivos y el panel «Teléfonos» | Servicio municipal externo (`dispositivos.municipalidadgraneros.cl`) | `config/despacho.php:252` |
| `TERRENO_VERSION_VIGENTE` (= la versión que sirve el servidor) | Variable del `.env` del servidor | `.github/workflows/sincronizar-apk-vps.yml:288-291` |
| Estado real en producción de `pwa-del-vecino` y `denuncia-en-react` | Filas de Pennant en la base de datos | `config/features.php:116` y `:49` (por omisión, apagadas) |
| Mensajes del instalador de Android («App no instalada», «Conflicto con un paquete existente») | El sistema operativo | — |

---

*Verificación hecha solo sobre el código de la rama `origin/feature/release-5dic-integracion` (`3695cb3d`) del repositorio `muni-graneros`. No se modificó ningún archivo del repositorio ni del manual.*
