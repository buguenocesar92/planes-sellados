# Manual v3 — informe de cambios

**Origen:** `manual-v2-texto.md` (1.185 líneas, 13 capítulos + 5 anexos, 118 marcadores `[CAPTURA: …]`).
**Salida:** `manual-v3-texto.md`.
**Código de referencia:** `/home/cesar/Dev/muni/seguridad-graneros`, rama `origin/feature/release-5dic-integracion`, commit `3695cb3d` (mismo commit que revisó el informe de verificación).
**Fuente de las correcciones:** `verificacion-manual-5dic.md` (216 líneas) + el encargo.

Se aplicaron **36 cambios**. **No se cambió** el orden, los encabezados, la estructura de las tablas ni ningún pie de imagen, salvo los dos que pide el encargo (capturas 32 y 91).

---

## 1. Cambios aplicados

| Sección | Antes | Después | De dónde sale el dato |
|---|---|---|---|
| 1.4 (interruptores) | «- `transcribir_llamadas`: transcripción de llamadas (ver nota en 7.5).» | Se quita la viñeta y se agrega la nota: «La transcripción en vivo de la llamada todavía no se puede encender: no hay ningún interruptor para ella en «Interruptores del sistema». Viene con la próxima versión de la sala (ver 7.5).» | `config/features.php` (sin la entrada) · `app/Support/Interruptores/InterruptoresAdministrables.php:26-92` (allowlist del panel) · `git grep transcribir` solo devuelve el transcriptor del **audio de terreno** (`app/Services/Transcripcion/Transcriptor.php`), no de llamadas |
| 2.6 | «Sin internet muestra «Sin conexión — No pudimos cargar tus avisos…».» | «…muestra «Sin conexión» y, debajo, «No pudimos cargar tus avisos porque este teléfono no tiene internet en este momento.»» | `resources/views/vecino/sin-conexion.blade.php:36-37` |
| 3.5 (paso 1) | «…se integra a la rama principal (`main`) y el sistema la despliega solo, **de madrugada**, con un flujo automático que primero la prueba» | «…el flujo automático espera a que el CI de esa rama termine en verde y despliega el commit que lo pasó, nunca en paralelo con él. No hay una hora fija: el despliegue ocurre en cuanto termina el CI.» | `docs/DESPLIEGUE.md:196-204` · `.github/workflows/imagen.yml:31-39` (`on: workflow_run` sobre CI `completed` en `main`; **no hay `schedule:` en ningún workflow**) |
| 3.5 (paso 4) | «Si algo falla, vuelve solo a la versión anterior y avisa.» | + «Ojo: volver la imagen anterior no deshace una migración que ya se aplicó; si la versión nueva traía cambios de estructura, la base queda en la versión nueva y hay que corregirla a mano.» | `docs/DESPLIEGUE.md:222-227` («Volver la imagen NO revierte una migración ya aplicada») |
| 4.1 (paso 1) | «1. Abre «Acceso funcionarios».» | «1. En el sitio público, abre el botón «Acceso funcionarios»; la pantalla de ingreso se titula «Acceso al sistema».» | `resources/views/components/sitio/cabecera.blade.php:47` (el botón) · `resources/views/auth/ingresar.blade.php:10` (el `<h1>`) |
| 5.1 (paso 3) | ««Consulta tu aviso…»» | ««Consulta tu aviso con tu código de seguimiento»» | `resources/views/sitio/portada.blade.php:76` |
| 5.1 (nota del pie) | Pie transcrito como «se tratan solo para el aviso que los pide. Hoy rige la Ley 19.628…» + «(El sitio público todavía muestra la redacción anterior, «se tratan según la Ley 21.719». Ese cambio de texto se aplica junto con la publicación de este manual…)» | Pie real: «…se tratan **conforme a la Ley 19.628**, solo para el aviso que los pide. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.» + se agrega el pie del formulario de denuncia con su redacción propia | `resources/views/components/sitio/pie.blade.php:23` · `resources/views/components/denuncia/marco.blade.php:170-172` |
| 5.2 (paso 6) | «marca «Avísame por correo»» | «marca la casilla «Avísame por correo cuando la central revise mi aviso, cuando una patrulla vaya en camino y cuando se cierre.»» | `resources/js/publico/components/denuncia/Formulario.tsx:773` |
| 5.4 (pie de la captura 32) | «consulta con folio y RUT» | «consulta con el código de seguimiento» | `resources/views/consulta/formulario.blade.php:9-33` · `img/captura-32.webp` (la imagen nueva) · `capturas-1-75.md:56` («El agente que fusione debe corregir el pie del marcador de la 32») |
| 5.7 | «La notificación dice «Seguridad Municipal — Tu aviso tiene novedades.»» | «La notificación llega con el título «Seguridad Municipal» y el cuerpo «Tu aviso tiene novedades.»» | `resources/vecino/sw.js:26` (`TEXTO_DEL_AVISO = { titulo: 'Seguridad Municipal', cuerpo: 'Tu aviso tiene novedades.' }`) |
| 6.1 | «el semáforo «Carga»» | «el semáforo «Carga: Normal», «Carga: Exigida» o «Carga: Saturada»» | `resources/js/consola/components/sala/SemaforoDeCarga.tsx:51` · `resources/js/consola/sala/carga.ts:52-61` |
| 6.5 (qué es) | «un botón rojo con el texto «Registrar»… En una pantalla de teléfono el botón se lee «Registrar»» | «…con el texto «Registrar incidente»… En una pantalla de teléfono el botón se lee «Registrar»» | `resources/js/consola/components/sala/BarraDeSala.tsx:268-283` (el texto «incidente» va en `sr-only` solo en móvil) |
| 6.5 (paso 1) | «Toca el botón «Registrar» de la barra» | «Toca el botón «Registrar incidente» de la barra» | Ídem |
| 6.5 (paso 5) | ««Escribe la calle, elige de la lista y agrega el número»» | ««Escribe la calle, elige de la lista y agrega el número. Si no aparece, escribe la dirección a mano»» | `resources/js/consola/components/sala/ModalDeRegistro.tsx:760` |
| 6.7 | «**Pantalla oscura:** «Noche (bajo brillo)».» | «**Pantalla oscura:** el botón dice «Noche (bajo brillo) activada» o «Noche (bajo brillo) apagada».» | `resources/js/consola/components/sala/BotonDeModoNoche.tsx:33` |
| 6.8 | «Aparece la franja «⚠ PÁNICO»» | «Aparece la franja «⚠ PÁNICO» y, en la tarjeta del incidente, la insignia «▲ PÁNICO»» | `resources/js/consola/components/sala/AvisosDeSla.tsx:34-35` (franja: forma `⚠` + etiqueta `PÁNICO`) · `TarjetaDeIncidente.tsx:246` (insignia de la tarjeta: `▲ PÁNICO`) |
| 8.7 | ««Todo enviado — No queda nada en cola.»» | «dos mensajes: «Todo enviado» y «No queda nada en cola.»» | `resources/app-terreno/ui/ColaPendiente.tsx:47` (`{ titulo: 'Todo enviado', detalle: 'No queda nada en cola.' }`) |
| 8.8 | «Al bajar a «Lo de hoy»» | «Al bajar a «Lo de hoy (N)»» | `resources/app-terreno/ui/LoDeHoy.tsx:52` |
| 9.1 (abrir) | ««Turnos», «Nuevo»;…» | ««Turnos», «Abrir turno»;…» | `app/Filament/Resources/Turnos/Pages/CreateTurno.php:41,46,56` (título, botón del formulario y migas) · `resources/js/consola/sala/ayuda.ts:38` («El turno se abre en el Panel, en Turnos, con «Abrir turno»») |
| 9.1 (abrir, error) | ««No se pudo abrir el turno — La dotación tiene que llevar exactamente un conductor.»» | «el aviso «No se pudo abrir el turno» y, debajo, «La dotación tiene que llevar exactamente un conductor.»» | `app/Filament/Resources/Turnos/Pages/CreateTurno.php:101-102` (título + cuerpo) · `TurnoForm.php:376` (texto de la validación) |
| 9.1 (cerrar) | ««Turno cerrado — La dotación quedó libre para abrir otro turno.»» | «el aviso «Turno cerrado» y, debajo, «La dotación quedó libre para abrir otro turno.»» | `app/Filament/Resources/Turnos/Pages/EditTurno.php:103-104` |
| 9.1 (pie de la captura 91) | ««Turnos», «Nuevo», formulario» | ««Abrir turno», formulario del turno» | `img/captura-91.webp` (h1 «Abrir turno») · `capturas-76-120.md:45` (`/admin/turnos/create`) |
| 9.2 | ««Dirección ubicada — Revisa el punto antes de despachar.»» | «el aviso «Dirección ubicada» y, debajo, «Revisa el punto antes de despachar.» (si el punto quedó aproximado, en vez de eso: «Resultado APROXIMADO: confirma el punto antes de despachar.»)» | `app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php:316-319` |
| 9.3 | ««Más», «Pedir ubicación al afectado», «Generar»» | ««Más», «Pedir ubicación», «Generar»» | `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:1364` (el comentario 1362-1363 explica que la forma larga se quitó a propósito) · modal «Generar enlace de ubicación» en `:1372-1374` |
| 9.3 | ««Enlace generado — copialo ahora»» | ««Enlace generado — cópialo ahora»» | `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:1384` |
| 9.4 | «usa el rol «Gestión de riesgo» **del panel**» + «los cinco tipos del grupo «Emergencias» (incendio en casa, incendio forestal, inundación, daños por sismo, árbol o cable caído)» | «tiene asignado el rol «Gestión de riesgo». **No hay ninguna pantalla con ese nombre: es un rol que acota el panel.**» + los cinco tipos con su nombre exacto | `app/Support/Roles.php:46,58` · `database/seeders/RolesSeeder.php:47-52` · `app/Support/Despacho/AlcanceDeIncidentes.php:64-100` · `database/seeders/TiposIncidenteSeeder.php:55-59` |
| 9.5 | ««Mantenciones» y «Nuevo» … actualiza el kilometraje si es mayor y **alimenta la tarjeta «Vencidos / Vencen pronto»**» | «…actualiza el kilometraje si es mayor. La tarjeta «Vencidos» y «Vencen pronto» **no es de Mantenciones: es de la flota**, está en el Escritorio y también se puede filtrar en «Móviles» con «Vencimientos».» | `app/Filament/Widgets/VehiculosPorVencerWidget.php:95,103` · `app/Filament/Resources/Vehiculos/Tables/VehiculosTable.php:117-118` · `app/Filament/Resources/MantencionesVehiculo/Tables/MantencionesVehiculoTable.php:57-65` (Mantenciones solo filtra por Móvil/Desde/Hasta) |
| 9.6 | ««Ver original (queda registrado)», «Motivo», «Ver original»» (en la misma fila que «Cronología de audio») | «**En la ficha del procedimiento**, «Ver original», «Motivo», «Ver original»» | `app/Filament/Resources/Procedimientos/Schemas/ProcedimientoInfolist.php:252-258` (rótulo `Ver original`; la aclaración «Queda registrado quién lo vio, cuándo y con qué motivo.» va en el tooltip y en la descripción del modal) |
| 9.7 | ««Fecha de nacimiento acreditada — Ya se puede recibir una solicitud ARCOP de esta persona.»» | «el aviso «Fecha de nacimiento acreditada» y, debajo, «Ya se puede recibir una solicitud ARCOP de esta persona.»» | `app/Filament/Pages/AcreditarEdadArcop.php:195-196` |
| 10.2 | «el «Mínimo de casos»» | «el «Mínimo de casos:»» | `resources/views/filament/pages/tablero-de-gestion.blade.php:30` |
| 11.1 (crear cuenta) | ««Contraseña segura generada — Haz clic en el icono del ojo para verla.»» | «El sistema avisa «Contraseña segura generada» y, debajo, «Haz clic en el icono del ojo para verla.»» | `app/Filament/Resources/UserResource.php:141-142` |
| 11.1 (último administrador) | ««No se puede quitar el rol al último administrador…»» | ««No se puede quitar el rol al último administrador: el sistema quedaría sin nadie que lo administre.»» | `app/Filament/Resources/UserResource.php:222` |
| 11.3 | ««N de los M eventos más recientes coinciden con el filtro.»» | «…cuenta cuántos de los eventos más recientes coinciden con el filtro: «{visibles} de los {total} eventos más recientes coinciden con el filtro.» (si solo hay un evento: «{visibles} del evento más reciente coincide con el filtro.»)» | `resources/js/consola/pages/Eventos.tsx:38-47` (función `recuento`) |
| 11.4 | «por ejemplo «Base de datos — No responde…»» | «la fila «Base de datos» muestra el detalle «No responde. No se puede tomar ninguna denuncia.»» | `app/Filament/Pages/SaludDelSistema.php:110,112` |
| 12.5 | ««Audio borrado por plazo de conservación»» | ««Audio borrado por plazo de conservación. La fila se conserva como registro.»» | `resources/views/filament/widgets/cronologia-de-audio.blade.php:65` · `resources/views/filament/widgets/todo-sobre-este-caso.blade.php:83` |
| 13.2 (entrada) | «La tabla siguiente muestra los plazos con que el sistema funciona hoy…» | + «Las tres filas de telefonía 1511 son de una función que todavía no está publicada: el sistema todavía no borra esas llamadas ni las transcripciones (ver la sección 7).» | `git grep` de «Sonando», «Llamadas del 1511», «Registrar desde esta llamada», «Número oculto», «Sala 101», «Guardia 102» y «laboratorio» en `app/`, `resources/`, `routes/`, `config/`, `database/`: **cero coincidencias** en la rama |
| 13.2 (tres filas) | «180 días (todavía no publicado)» / «180 días (todavía no publicado)» / «24 horas» (sin marca) | «180 días (todavía no publicada; ver 7.7)» / «180 días (todavía no publicada; ver 7.5)» / «24 horas (todavía no publicada; ver 7.6)» | Ídem; se usa el criterio de §7 («**Todavía no está publicada**», que ya repetía la §1.1, la §1.2, la §3.6 y la §7.5/§7.6) |
| 13.3 | «Los textos del sitio público que mencionan la Ley 21.719 **se están corrigiendo** para decir lo mismo.» | «…**ya están corregidos**: el pie del sitio y el pie del formulario de denuncia dicen, en los dos casos, que el sistema «está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027».» | `resources/views/components/sitio/pie.blade.php:23` · `resources/views/components/denuncia/marco.blade.php:170-172` |

### Nota sobre la redacción de §1.4 y §13.2

El informe de verificación propone «la transcripción en vivo de la llamada viene con la **release 3** de la sala» y el encargo pide marcar las filas de §13.2 como «de la **release 3**, todavía no publicada». No se usó esa fórmula porque el encargo también exige que el manual **no contenga la cadena «release 3»** (ni «release 2»): son dos instrucciones incompatibles y, para el manual impreso, la numeración interna de releases no le dice nada a quien lo va a usar. Se usó el mismo criterio que §7, que ya funcionaba: «**todavía no está publicada**» + «viene con la próxima versión de la sala» + remisión a la sección 7. Si César prefiere la otra fórmula, es un cambio de dos líneas.

---

## 2. Correcciones del informe que NO se aplicaron

| Sección | Lo que pedía el informe | Por qué no se aplicó |
|---|---|---|
| 6.3 | «§6.3 'Ficha': no hay un botón «Ficha» en la tarjeta; el visible es «Ver en el mapa»» | **El informe está equivocado.** En `resources/js/consola/components/sala/TarjetaDeIncidente.tsx:409-415` hay dos botones: el primero muestra el texto «Mapa» (su `aria-label` es «Ver en el mapa {folio}») y el segundo el texto «Ficha» (su `aria-label` es «Ficha del incidente {folio}»). La imagen `img/captura-60.webp` lo confirma: en la tarjeta se ven los botones «Cercanas», «Mapa» y «Ficha». El manual dice «Toca «Ficha»» y es **correcto**: no se cambió |
| 5.4 | «§5.4: la primera aparición de «En qué va tu aviso» va sin «¿»» | No aplica a este archivo: el v2 ya decía «¿En qué va tu aviso?» (`manual-v2-texto.md:495`). No-op |
| 5.7 | «§5.7: el manual cita «Revisado.» suelto; el estado completo es «Revisado. Esperando una patrulla disponible.»» | No aplica: no existe esa cita. La única mención está en §6.2 y ya dice el texto completo. No-op |
| 13.2 | «la frase «Los tres últimos casos de la tabla no tienen plazo todavía» queda descolocada por la fila de laboratorio» | Con el orden que tiene la tabla, los tres últimos casos **siguen siendo** los tres «Sin plazo definido» (el borrador local y las tres filas de telefonía quedan antes). Se conservó la frase y se agregó la nota de la entrada |
| 1.4 y 3.1 y 2.2 | «el estado real de producción no es verificable desde el árbol» | No se cambió el texto (ver §4 de este informe). Queda pendiente de comprobación contra producción |

---

## 3. Defectos detectados FUERA del encargo (no se aplicaron)

No los toqué porque el encargo dice «NO cambies nada más… Ni una palabra de los pies de imagen». Quedan listados para que César decida si pide una v3.1.

1. **Los botones de alta del panel no se llaman «Nuevo»: se llaman «Crear X».** El panel los renombra a todos en `app/Providers/Filament/AdminPanelProvider.php:107-110` con la traducción de Filament `filament-actions::create.single.label` = «Crear :label». Quedan 7 menciones de «Nuevo» en el manual:
   - §9.2 «Incidentes», «Nuevo» → «Crear incidente» (`IncidenteResource.php:54`).
   - §9.5 «Móviles» → «Crear móvil» (`VehiculoResource.php:33`); «Combustible» → «Crear carga» (`CargaCombustibleResource.php:26`); «Inventario» → «Crear ítem» (`ItemInventarioResource.php:26`); «Mantenciones» → «Crear mantención» (`MantencionVehiculoResource.php:36`).
   - §9.8 «Plantillas de cierre», «Nuevo» → «Crear plantilla de cierre» (`PlantillaCierreResource.php:40`).
   - §11.1 «Usuarios», «Nuevo» → «Crear usuario» (`UserResource.php:70`). La imagen `img/captura-110.webp` muestra el formulario con el título «Crear usuario» y los botones «Crear» / «Crear y crear otro».
   - §11.6 «Onboarding», «Nuevo» → «Crear tour» (`OnboardingTourResource.php:42`).
   - El pie de la captura 110 («Usuarios», «Nuevo» con roles) — **no se tocó** por la instrucción de no tocar pies de imagen.
   - §9.7 «Solicitudes ARCOP», «Nuevo» viene del paquete `laravel-muni-ui` v0.23.0: no verificado contra esta rama.
2. **§1.4 lista interruptores que no están en «Interruptores del sistema».** Esa pantalla solo muestra los de la allowlist (`InterruptoresAdministrables.php`, 9 claves). `pwa-del-vecino`, `denuncia-en-react`, `patente-por-foto`, `difuminado-de-caras`, `eventos-de-camaras` y `texto-legal-del-correo` se cambian por consola (`php artisan feature`), no desde el panel.
3. **§6.5: el encabezado de la sección** dice «el botón «Registrar»». En escritorio el botón dice «Registrar incidente» (el «Registrar» corto es el del teléfono). Se dejó el encabezado por no tocar los encabezados.
4. **§9.4, pie de la captura 94:** dice «panel con el rol Gestión de riesgo, solo emergencias». Como no existe ninguna pantalla con ese nombre, ese pie promete una pantalla que no hay (el texto de §9.4 ya no lo hace). **No se tocó** por la instrucción de no tocar pies de imagen.
5. **Dos pantallas del panel que el manual no menciona** y que sí existen: «Procedimientos» (lista completa con creación y edición; el manual solo cubre el procedimiento desde la app de terreno, §8.5) y «Calles» (catálogo del autocompletado de direcciones de la denuncia). No son urgentes, pero un supervisor que busque «el procedimiento que el patrullero registró» no lo encuentra.

---

## 4. Lo que no se pudo verificar

| Qué | Por qué | Dónde está |
|---|---|---|
| Estado real en producción de `pwa-del-vecino` y `denuncia-en-react` (lo afirma la nota de §1.4) | Vive en filas de Pennant, en la base del servidor. El código los declara apagados por omisión (`config/features.php:116` y `:49`) y el CHANGELOG y `docs/DESPLIEGUE.md` confirman que nacieron apagados, pero la fila en producción no se puede leer desde el árbol | `config/features.php:116`, `:49` |
| «El servidor que entrega la app todavía sirve la 1.3.11» (§3.1) | Es la variable `TERRENO_VERSION_VIGENTE` del `.env` del servidor, que escribe el workflow de sincronización | `.github/workflows/sincronizar-apk-vps.yml:288-291` |
| Texto del segundo factor web (§4.1: «Verificación en dos pasos», «Verificar e ingresar», «El código ingresado es incorrecto o ha expirado.», «¿No eres tú? Cerrar sesión») | Paquete Composer `muni-graneros/laravel-muni-mfa` ^1.26.1, cuyo `vendor/` no está instalado en este checkout | `composer.json:30` |
| Textos del ciclo ARCOP (§9.7) | Paquete `muni-graneros/laravel-muni-ui` v0.23.0. El informe los verificó contra el `vendor/` del host, no contra esta rama | `composer.lock` · `app/Providers/Filament/AdminPanelProvider.php:310-319` |
| Página `/instalar` y panel «Teléfonos» del catálogo de dispositivos (§2.2, §3.3) | Servicio municipal externo | `config/despacho.php:252` |
| «App no instalada» / «Conflicto con un paquete existente» (§2.2, §2.7) | Los mensajes del instalador de Android | — |
| Número de versión de la app de terreno | No está en el código: se inyecta al compilar (`-PterrenoVersionName`, valor por omisión `0.0.0-PRUEBA-local`). La etiqueta `v1.3.12` **no es ancestro** de la rama de release: esa APK se construyó desde `main`, no desde esta rama | `android/app/build.gradle:8-9,32-33` · `tools/version-apk.mjs` |

---

## 5. Comprobaciones finales ejecutadas

```
$ diff <(grep -o '\[CAPTURA: [^]]*\]' manual-v2-texto.md) \
       <(grep -o '\[CAPTURA: [^]]*\]' manual-v3-texto.md)
34c34
< [CAPTURA: captura-32.webp — consulta con folio y RUT]
> [CAPTURA: captura-32.webp — consulta con el código de seguimiento]
90c90
< [CAPTURA: captura-91.webp — «Turnos», «Nuevo», formulario]
> [CAPTURA: captura-91.webp — «Abrir turno», formulario del turno]
```

- **118 marcadores `[CAPTURA: …]`** en el v3 (los mismos 118 del v2, en el mismo orden y en la misma posición). Solo cambian esos dos pies.
- `grep -n 'release 2\|release 3'` → **ninguno**.
- `grep -n 'próximamente'` → **ninguno**.
- `grep -n 'Ya no está en producción'` → **ninguno**.
- `grep -n '1 de diciembre de 2026'` → **ninguno**.
- `grep -n 'Ley 21.719' | grep -v '15 de octubre de 2027'` → **ninguno** (las 6 menciones de la ley llevan la coletilla de la fecha).
- Se comprobó además que el texto nuevo de cada cita literal se lee en el código de la rama: los 36 cambios se aplicaron con reemplazo exacto y con aserción de que cada «antes» aparecía **una sola vez** (si alguno no calzaba, el script abortaba sin escribir).

---

*Los cambios se hicieron solo sobre el archivo de salida. No se modificó el repositorio `seguridad-graneros` ni el `manual-v2-texto.md`. En el repositorio solo se ejecutó `git fetch` y lecturas (`git show`, `git grep`, `git ls-tree`). El checkout local tiene un cambio previo ajeno a esta tarea en `android/gradle/wrapper/gradle-wrapper.properties` (mtime 2026-11-26 12:52, antes de hoy): no lo toqué.*
