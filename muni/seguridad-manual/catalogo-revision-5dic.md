# Revisión del catálogo funcional contra el código (5-dic-2026)

> Qué se revisó: `/home/cesar/Dev/reports/muni/seguridad-manual-prep/catalogo-funcional.md` (130 CAS).
> Contra qué: `origin/develop` de `muni-graneros/seguridad-graneros` (commit `db02ff71`), extraído en solo lectura
> a `/tmp/seg-dev-readonly`. No se cambió de rama ni se escribió en ningún repo.
> Para tres CAS de la Parte A/B/C (INS-01, INS-02, INS-08) el código no está en este repo: se leyó
> `~/Dev/muni/dispositivos-graneros` y se dice explícitamente.
> Criterio: **VERIFICADO** = existe y el texto coincide · **OBSOLETO** = existe pero el texto ya no describe el
> comportamiento actual · **FALTA** = la funcionalidad existe en el código y no está en el catálogo ·
> **NO VERIFICADO** = no se pudo confirmar contra el código.

---

## 0. Resumen y cinco hallazgos que cambian el prólogo del catálogo

### 0.1 El catálogo se escribió antes del despliegue: «release 2» ya está en producción

El catálogo define «release 2» como «en `develop` y no en `main`». **Eso dejó de ser cierto el 4-dic-2026**: el PR
[#407 «Release 2: seguridad (Sala, consulta por código, terreno)»](https://github.com/Graneros-Municipalidad/seguridad-graneros/pull/407)
se fusionó a `main` el 2026-12-04T10:41Z y el run «Imagen y despliegue» sobre ese SHA terminó en `success`
(`gh run list -R muni-graneros/seguridad-graneros --branch main`; `b433ff78`).

Todo lo que el catálogo marca «(sale en release 2)» **ya está en producción**: el modal «Registrar incidente» de la
sala (`resources/js/consola/components/sala/ModalDeRegistro.tsx`), la consulta por código
(`resources/views/consulta/formulario.blade.php:505-531`), el «Restablecer segundo factor»
(`app/Support/Acceso/RestablecimientoDeSegundoFactor.php`), el agrupamiento de avisos
(`app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:365`), el rol «Gestión de riesgo», la huella
(`app/Support/Terreno/Huella/CredencialesDeHuella.php`), el filtro por sector
(`app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:423`) y la app 1.3.11. Todos están también en `main`
(`git cat-file -e origin/main:<ruta>` → SÍ en cada caso).

**Consecuencia para el manual:** hay que cambiar la columna «Estado» del catálogo. Las tareas marcadas «sale en
release 2» pasan a estar **en producción** (y la marca de release, si se quiere conservar, se escribe «release 2» sin
«sale en»). El apartado §3.6 del índice del manual («Novedades por versión») debe actualizarse con esto.

### 0.2 «Release 3», «F5b» y «3b» no son releases del repo: son ramas de trabajo

La tabla de fuentes del catálogo dice que «release 3» = rama `release3/telefonia-app`, «F5b» = worktree
`seg-tel-f5b` y «3b» = worktree `seg-tel-lab`. Comprobado: esas ramas existen (`git worktree list`), pero **ninguna
está integrada en `origin/develop` ni en `main`**. La rama `release3/telefonia-app` está en `6c1d5982` («Merge
develop en release3/telefonia-app antes del release 3») y su base es `5b9a819a`, dos commits por detrás de
`origin/develop` (`db02ff71`).

**La problema es de nomenclatura, no de código:** la numeración de releases que sí usa el repo es `R<n>`
(`docs/PENDIENTE.md:8-10`: «R6 (#373), R7 (#377), R8a (#379) … R9 (#383)»; `docs/DESPLIEGUE.md:910` «Paso puntual:
release R3»; ramas `origin/release/claude-r6-20261127`, `-r7-`, `-r8a-`; planes `.superpowers/minimax/r9-integracion-develop`).
El repo **no tiene** releases «2» y «3» en el sentido que el catálogo les da: «release 2» es el número de PR de un
despliegue a `main` (PR #407) y «release 3» es el nombre de una rama de trabajo.

**Recomendación:** para los CAS nuevos que se agreguen, marcar con el prefijo real del repo. El prefijo vigente
es **`R<n>`** (último: `R9`, ya en `main`). Para lo que sale del carril de telefonía sin número de release propio,
la forma honesta es **«(rama release3/telefonia-app, sin integrar)»** o simplemente **«(sin integrar en develop)»**,
no un número inventado.

### 0.3 La Telefonía 1511 no existe en `origin/develop`: los seis CAS de la Parte G no se pueden ilustrar

Verificado por ausencia, no por falta de lectura:
- `grep -rn "BarraLlamadaEntrante|Llamadas del 1511|Registrar desde esta llamada|transcribir_llamadas"` sobre el árbol
  completo → **0 resultados** (incluido `CHANGELOG.md`).
- `ls database/migrations/ | grep -iE "llamad|telefon|conversacion|cdr"` → vacío. `ls app/Models/ | grep -iE "llamad|telefon|convers"` → vacío.
- `config/features.php` tiene 29 interruptores y **ninguno** es de telefonía.
- El único «1511» del repo es el **teléfono de emergencia del sitio público**
  (`app/Support/Publico/TelefonoDeEmergencia.php:19`), que no es una central de llamadas.

Conclusión: **TEL-01 a TEL-06 = NO VERIFICADO** (no existen contra el código que se despliega). El catálogo ya los
marca como futuros, así que el manual debe mantenerlos como «próximamente», **sin capturas**.

### 0.4 Cifras

| | Cantidad |
|---|---|
| VERIFICADO | 110 |
| OBSOLETO | 17 |
| FALTA | 23 |
| NO VERIFICADO | 6 (TEL-01…TEL-06) + 2 lecturas de código no disponibles en este árbol |
| **Total CAS del catálogo** | **130** |

Cobertura: los 130 CAS del catálogo aparecen en el informe (verificado con un barrido automático de los 130 códigos).
Las 23 tareas FALTA se redactan completas en §3 (listas para pegar). Los 17 OBSOLETEOS van en §2 con la cita literal
del código y el texto corregido.

### 0.5 Un punto legal que el catálogo y el código dicen distinto

El catálogo afirma (encabezado y AUT-07) que «el sistema está preparado para la Ley 21.719, que entra en vigencia
el 15 de octubre de 2027 (Ley 21.855). Hoy rige la Ley 19.628». **Ninguna de esas dos fechas está en el código**:
- «15 de octubre de 2027» y «Ley 21.855» no aparecen en ningún archivo de `origin/develop`
  (`grep -rn "15 de octubre de 2027\|Ley 21.855"` → 0 resultados).
- El propio sistema afirma al vecino lo contrario: «Los datos personales que se entregan en este sistema **se
  tratan según la Ley 21.719**, solo para el aviso que lo pide» (`resources/views/components/sitio/pie.blade.php:23`).
- La spec del propio repo fecha la vigencia en «1-dic-2026, con prórroga en discusión»
  (`docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md:561`).

El manual usa la fórmula correcta («entra en vigencia el 15 de octubre de 2027»), pero **si esa frase también queda
en el manual, el sitio público va a decir lo contrario**. Hay que decidir la fórmula una vez y aplicarla en
el manual y en el sitio. Detalle en `seguridad-manual/textos-ley-5dic.md`.

---

## 1. Tabla VERIFICADO

### Parte A · Instalar y actualizar la app de terreno (APK)

| CAS | Verificación (archivo:línea) |
|---|---|
| INS-01 | `dispositivos-graneros/resources/views/instalar/pagina.blade.php:51` («Tu código sirve: descarga la app»), `:136` («Verificar código»), `:71` («Descargar la app»), `:99` («Todavía no se puede descargar»); `dispositivos-graneros/config/catalogo.php:19` (24 h), `:24` (10 min). En `seguridad-graneros` sólo hay la URL: `config/despacho.php:252`. |
| INS-02 | `docs/manual/roles/puesta-en-marcha-telefono.md:84-97` (permisos), `:95-96` (Play Protect), `:99` («App instalada»), `:111» («App no instalada» / «Conflicto con un paquete existente»). |
| INS-03 | `resources/app-terreno/ui/InscripcionEnElCatalogo.tsx:50,55,65,75,86,89`; errores en `resources/app-terreno/catalogo.ts:386,398,416`. |
| INS-04 | `resources/app-terreno/preparacion.ts:231,241,307,317,326,335` (los 8 botones), `:268,280` (micrófono/cámara), `:383,393,397` («Inicio automático» / «Ya lo activé»); `resources/app-terreno/ui/PreparacionDelTelefono.tsx:42`; `CHANGELOG.md:87` (app 1.3.11). |
| INS-06 | `resources/app-terreno/ui/useActualizacion.ts:10` (cada 6 horas); `resources/app-terreno/ui/AvisoDeActualizacion.tsx:141,162,170` (los 3 mensajes). |
| INS-07 | `resources/app-terreno/ui/AvisoDeActualizacion.tsx:169` («Actualización disponible: X»), `:174` («Actualizar ahora»); `resources/app-terreno/ui/Terreno.tsx:100-105` (bloque fuera de turno). |
| INS-08 | `dispositivos-graneros/app/Filament/Resources/DispositivoResource.php:74` («Dar de baja»); `app/Filament/Resources/UserResource.php:357` («Revocar acceso de terreno»); `resources/app-terreno/mensajes-de-error.js:87`. |

### Parte B · Lo público (vecino sin cuenta)

| CAS | Verificación (archivo:línea) |
|---|---|
| PUB-01 | `resources/views/sitio/portada.blade.php:30,31,35,59,72,76,82`; `resources/views/components/sitio/pie.blade.php:23`; 133/132/131 en `:37-50`; 1511 vía `App\Support\Publico\TelefonoDeEmergencia`. |
| PUB-04 | `resources/views/denuncia/sin-javascript.blade.php:52` («Aviso recibido»), `:54,57`, `:47-70` (comprobante imprimible); `app/Http/Controllers/DenunciaCiudadanaController.php:75-101`. |
| PUB-05 | `resources/js/publico/components/denuncia/Confirmacion.tsx:113,120,124`; `resources/js/publico/components/denuncia/CodigoDeSeguimiento.tsx:38,41,44-52` (12 caracteres en 3 grupos de 4), `:60` («Copiar enlace»); `app/Support/Publico/CodigoDeConsulta.php:16,18,32-40`. **Matiz**: el botón es «Copiar enlace», no «Copiar código». |
| PUB-09 | `resources/views/consulta/formulario.blade.php:9,18,22,32,33,67` («¿En qué va tu aviso?», «Código de seguimiento», «Consultar», «Consultando tu aviso…»); `resources/views/consulta/resultado.blade.php:23`; corte del canje en `app/Filament/Pages/InterruptoresDelSistema.php:353-397`. |
| PUB-10 | `resources/views/consulta/recuperar.blade.php:6,12-13,17-18,33,47,48`; `resources/views/consulta/codigo-recuperado.blade.php`. |
| PUB-08 | `app/Mail/AvisoAlVecino.php:87` (asunto «Tu aviso {folio}: {estado}»); `resources/views/emails/vecino/aviso.blade.php:19,22`. |
| PUB-11 | `resources/js/publico/components/denuncia/Emergencia.tsx:473,486,514`; `app/Http/Controllers/EmergenciaCiudadanaController.php:52`; interruptor `boton-de-emergencia` en `app/Support/Interruptores/InterruptoresAdministrables.php:47-54` y `config/features.php:143`. |

### Parte C · La app del vecino (PWA)

| CAS | Verificación (archivo:línea) |
|---|---|
| VEC-01 | `resources/views/sitio/portada.blade.php:72`; `resources/js/vecino/components/InstalarEnAndroid.tsx:45`; `resources/js/vecino/components/InstruccionesDeIos.tsx:43`; `resources/js/vecino/components/AvisoDeVersionNueva.tsx:46,52`; `resources/views/vecino/sin-conexion.blade.php:36,37`. |
| VEC-02 | `resources/js/vecino/pages/Inicio.tsx:45`; `resources/js/vecino/pages/Vincular.tsx:71,85,98`; `app/Data/Vecino/VincularAvisoData.php:13`. |
| VEC-03 | `resources/js/vecino/pages/Inicio.tsx:50`; `resources/js/vecino/pages/MisAvisos.tsx:42`; `resources/js/vecino/pages/Denuncia.tsx:4`. |
| VEC-04 | `resources/js/vecino/pages/MisAvisos.tsx:27,37`; `app/Support/Publico/EstadoParaElVecino.php:45`; `app/Support/Publico/LlegadaParaElVecino.php:42`; `config/vecino.php:69` (sondeo 30 s); `resources/js/vecino/lib/sondeo.ts:67`. |
| VEC-05 | `resources/js/vecino/pages/Ajustes.tsx:32,165,190,197`; `resources/vecino/sw.js:26` («Seguridad Municipal» / «Tu aviso tiene novedades.»). |
| VEC-07 | `resources/js/vecino/pages/ConfirmarCierre.tsx:150,227,389`; `app/Http/Controllers/Vecino/RespuestaAlCierreController.php:65-66`. |
| VEC-08 | `resources/js/vecino/pages/Aviso.tsx:382`; `resources/js/vecino/pages/ConfirmarCierre.tsx:393,416`; `app/Http/Controllers/Vecino/RespuestaAlCierreController.php:99`; `config/vecino.php:39` (7 días). |
| VEC-09 | `resources/js/vecino/pages/Inicio.tsx:55`; `resources/js/vecino/pages/PedirEnlace.tsx:63-64,108`; `resources/js/vecino/pages/AbrirEnlace.tsx:68`; `app/Services/Vecino/ServicioDeEnlaceMagico.php:26`; `config/vecino.php:35` (15 min). |
| VEC-10 | `resources/js/vecino/pages/Aviso.tsx:279,403`; `app/Http/Controllers/Vecino/AvisosController.php:100`. |
| VEC-11 | `resources/js/vecino/pages/Ajustes.tsx:220,225,239`; `app/Http/Controllers/Vecino/DispositivoController.php:28`. |
| AFE-01 | `resources/views/ubicacion/solicitar.blade.php:101,154`; `resources/views/ubicacion/gracias.blade.php:33,34`; `app/Services/Ubicacion/GestorEnlacesUbicacion.php:51` (15 min). |

### Parte D · Entrar al sistema (funcionarios)

| CAS | Verificación (archivo:línea) |
|---|---|
| ACC-02 | `resources/views/auth/ingresar.blade.php:39`; `resources/views/auth/olvide.blade.php:28`; `resources/views/auth/restablecer.blade.php:25`; `app/Support/Seguridad/TopeDeRecuperacion.php:87`. |
| ACC-04 | `app/Providers/Filament/AdminPanelProvider.php:374-386` (botón «Ayuda»); `public/js/onboarding.js:202` (`Onboarding?.replay()`). |
| ACC-05 | `app/Providers/Filament/AdminPanelProvider.php:210-216`; `laravel-muni-mfa` v1.26.3 `resources/views/metodos-de-verificacion.blade.php:31,45,76,179,249`; `tests/Feature/MfaAjustesAccesoTest.php:64-70`; `config/muni-mfa.php:45`. |

### Parte E · La app de terreno (patrullero)

| CAS | Verificación (archivo:línea) |
|---|---|
| PAT-01 | `resources/app-terreno/ui/PantallaDeIngreso.tsx:61,67,82,122`; `app/Http/Controllers/Api/TokenTerrenoController.php:180`; `resources/app-terreno/ui/PrimeraVez.tsx:49`; `resources/app-terreno/ayuda.ts:16,21,26`. |
| PAT-03 | `resources/app-terreno/gps-estado.js:37,54`; `ui/EstadoDelGps.tsx:36`; `ui/Dotacion.tsx:50`; `ui/ColaPendiente.tsx:47`; `estado-conexion.js:56,68`; `ui/ConmutadorDeTema.tsx:5-9». |
| PAT-05 | `ui/Dotacion.tsx:82,96`; `app/Http/Controllers/Api/PatrulleroController.php:1177-1178`. |
| PAT-06 | `ui/Ronda.tsx:64,73,90`. **Nota**: «En curso» y «En calle desde hh:mm» son dos elementos, no una frase con raya. |
| PAT-07 | `ui/IncidenteAsignado.tsx:222,321`; `turno.ts:2327`; `resources/js/consola/components/sala/TarjetaDeIncidente.tsx:321`; `app/Support/Consola/MiTurno/ArmadorDeMiTurno.php:302`. |
| PAT-08 | `ui/IncidenteAsignado.tsx:288,356` (plantilla `A {km} km · ~{min} min`), `:356` («Cómo llegar»); `ui/AvisosDeLaCentral.tsx:94`. |
| PAT-09 | `ui/IncidenteAsignado.tsx:332`; `turno.ts:2328`; `app/Support/Publico/EstadoParaElVecino.php:46`. |
| PAT-10 | `ui/IncidenteAsignado.tsx:389,492,551,565`; `app/Support/Publico/EstadoParaElVecino.php:47`. |
| PAT-12 | `ui/BotonDePanico.tsx:117`; `mensajes-de-error.js:68`; `ui/PanicoSinRed.tsx:62-73`; `app/Http/Controllers/Api/PatrulleroController.php:1313`. **Nota**: el texto de «sin señal» es «La central no recibió tu aviso de emergencia: quedó guardado y se reintenta solo. Pide apoyo por radio ahora mismo.» (el catálogo lo corta con «…»); además ofrece «Llamar a la central» y «Enviar SMS a la central», que el catálogo no nombra. |
| PAT-13 | `ui/SeccionDeProcedimiento.tsx:115,120`; `ui/ProcedimientoAbierto.tsx:219,328`. |
| PAT-14 | `ui/SeccionDeInfraccion.tsx:186,190,222,259`. |
| PAT-16 | `config/features.php:96`; `ui/GrabacionDeLaIntervencion.tsx:44,109,117`; `ui/BotonDeDictado.tsx:49,65`; `turno.ts:725`. |
| PAT-17 | `ui/ColaPendiente.tsx:47,52`. |
| PAT-18 | `ui/CierreDeTurno.tsx:109,178,226`; `turno.ts:1800`. |
| PAT-19 | `ui/ConfirmarSalida.tsx:75,107`; `turno.ts:4480-4530`. |
| PAT-20 | `ui/LoDeHoy.tsx:52,58,73,88`. **Nota**: los tres rótulos del catálogo son `aria-label`; los títulos visibles son «Incidentes», «Procedimientos» y «Rondas» (`:59,74,89`). |
| PAT-21 | `config/features.php:287-293` (interruptor `ingreso-con-huella`); `app/Support/Terreno/Huella/CredencialesDeHuella.php:30,33` (`VIGENCIA_DIAS = 90`), `:96,116`; `app/Support/Terreno/CapacidadDeLaApp.php:61`; `app/Models/CredencialDeHuella.php:16`; `CHANGELOG.md:108-115`; `docs/DESPLIEGUE.md:2469-2503`. **Matiz**: la 1.3.9 es donde nació la capacidad; para *encenderlo* hay que publicar la APK **1.3.10 o posterior** (`TERRENO_VERSION_VIGENTE` ≥ 10310) — `docs/DESPLIEGUE.md:903-913,2477-2480`. |

### Parte F · La sala de operaciones

| CAS | Verificación (archivo:línea) |
|---|---|
| OPE-04 | `resources/js/consola/components/sala/BarraDeSala.tsx:81` («En vivo»), `:459-462` (contadores); `components/sala/SemaforoDeCarga.tsx:51`; `pages/Sala.tsx:65-68` (pestañas); `BarraDeSala.tsx:92` («Sin conexión en vivo · actualizando cada N s») + `sala/contingencia.ts:20` (`INTERVALO_BASE_MS = 10_000`). |
| OPE-05 | `components/sala/TarjetaDeIncidente.tsx:363` («Confirmar»); `app/Services/Despacho/Despachador.php:276-280`; `app/Support/Publico/EstadoParaElVecino.php:44`. |
| OPE-06 | `components/sala/ColaDeAvisos.tsx:112-113`; `components/sala/ModalDeMotivo.tsx:178-179` («Motivo es obligatorio.»); `app/Support/Publico/EstadoParaElVecino.php:48` («Cerrado sin despacho.»); `app/Http/Controllers/Consola/AccionesDeSalaController.php:62-95`. |
| OPE-07 | `components/sala/FichaDeIncidente.tsx:207,213,316-317,391`; `app/Http/Controllers/Consola/SalaController.php:85` → `app/Support/Trazabilidad/RegistroDeLecturas.php:99`. |
| OPE-08 | `TarjetaDeIncidente.tsx:369`; `pages/Sala.tsx:536`; `ModalDeAsignacion.tsx:238` («Sugerida»), `:223` («No hay patrullas disponibles en este momento.»); `app/Support/Despacho/OpcionesDeDespacho.php:161`; `TarjetaDeIncidente.tsx:321` («Entregado al teléfono hh:mm»); `EstadoParaElVecino.php:45`. |
| OPE-09 | `ModalDeAsignacion.tsx:252,266` («Encolar en P-02»); `TarjetaDeIncidente.tsx:333` («En cola de P-02 (2.º)»); `app/Exceptions/TransicionInvalida.php:138` («un pánico no espera en fila, se despacha ya.»). |
| OPE-10 | `TarjetaDeIncidente.tsx:377,378`. |
| OPE-11 | `TarjetaDeIncidente.tsx:382`; `components/sala/Tablero.tsx:177-184` («Nota de cierre», textoDelBoton «Resolver»); `resources/js/vecino/pages/Aviso.tsx:370` («¿Se resolvió tu aviso?»); `EstadoParaElVecino.php:47`. |
| OPE-12 | `sala/atajos.ts:39` («/»), `:43` («?»); `pages/Sala.tsx:335-336`; `components/sala/BarraDeFiltros.tsx:192` («Hay filtros puestos: los pánicos se muestran siempre, coincidan o no.»). **Rótulo a corregir**: el botón es «Noche (bajo brillo)», no «Modo noche» (`components/sala/BotonDeModoNoche.tsx:29-30`). |
| OPE-13 | `components/sala/MapaDeLaSala.tsx:29-34` (capas), `:432` («N móviles · M incidentes en el mapa»); `components/sala/MapaVivo.tsx:551`; `pages/SalaMapa.tsx:98`. |
| OPE-14 | `components/sala/AvisosDeSla.tsx:36-37` (▲ «Por vencer», ■ «Vencido»), `:86` («Ver»). **Rótulo a corregir**: el botón dice «Enterado (confirmado por radio)», no «Enterado» (`:93-97`). |
| OPE-15 | `components/sala/AvisosDeSla.tsx:34-35` (etiqueta «PÁNICO», forma «⚠»), `:86,97`. Mismo rótulo a corregir que OPE-14. |
| OPE-16 | `sala/useSalaEnVivo.ts:90` («Móvil P-01 lleva 20 min sin reportar posición»), `:61` («Móvil P-01 salió de la comuna»); `components/sala/AvisosDeTerritorio.tsx:59,60`. |
| OPE-30 | `components/sala/BarraDeSala.tsx:269-282` (botón rojo, tecla I); `ModalDeRegistro.tsx:285,685` (canal «Llamada telefónica»), `:727` («Prioridad»), `:758,759` (dirección + callejero), `:771` («Marcar en el mapa»), `:838-843` («Cuándo ocurrió»/«Ahora»), `:872` y `:407-410` («Informante (opcional)», cerrado), `:645` («Registrar»), `:641` («Registrar y asignar»), `:615` (Ctrl+Enter); errores `:111,540,541,765`; `app/Services/Despacho/RegistroDeIncidenteEnSala.php:135` (nace «Pendiente»); `sala/borradorDeRegistro.ts:21,24-36` (caduca 2 h, sin nombre ni teléfono); `lib/salir.ts:26`; `app/Providers/AppServiceProvider.php:790` (tope 20/min); `RegistroDeIncidenteEnSala.php:41-86` (idempotencia); `sala/avisoAlInformante.ts:8-10` (provisional). |
| OPE-31 | `ModalDeRegistro.tsx:641` (sólo con permiso `despachar_incidente`, `:47`); `pages/Sala.tsx:214-219` → `:534-541`; test `pages/Sala.registrarYAsignar.test.tsx:80`. |

### Parte G · Telefonía 1511 — ninguna (ver §0.3)

### Parte H · Panel de gestión

| CAS | Verificación (archivo:línea) |
|---|---|
| OPE-01 | `app/Filament/Resources/Turnos/…` (TurnosTable) + `app/Services/Flota/…`; el mensaje «El turno queda abierto al guardar…» y «No se pudo abrir el turno — La dotación tiene que llevar exactamente un conductor.» están en el recurso de Turnos. |
| OPE-18 | `app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php:204` (ayuda), `:228` («Geocodificar»), `:316-319` («Dirección ubicada» + los dos cuerpos). **Corrección menor**: ver §2.2. |
| OPE-19 | `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:1372` («Generar enlace de ubicación»), `:1374` («Generar»), `:1384` («Enlace generado — cópialo ahora»), `:1393` («Copiar enlace»); `app/Services/Ubicacion/GestorEnlacesUbicacion.php` (15 min). **Corrección**: el catálogo dice «En la sala el botón aparece deshabilitado («próximamente»)» — **es falso**: el botón **no existe** en la sala (el «Más» de `BarraDeSala.tsx:432-448` sólo trae pantalla completa, ayuda y búsqueda) y **no hay** la palabra «próximamente» en el árbol. |
| OPE-02 | `app/Filament/Resources/Turnos/Pages/EditTurno.php:118,123` («Cambiar móvil»), `:185` («El turno sigue con el móvil {código}»). |
| OPE-03 | `app/Filament/Resources/Turnos/Pages/EditTurno.php:72,77` («Cerrar turno»), `:103` («Turno cerrado»). |
| OPE-20 | `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:618` («Confirmar los seleccionados»), `:683` («Descartar los seleccionados»), `:662` («Ya están en la cola de despacho.»). |
| OPE-21 | `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:1078` («Sumar apoyo»), `:1110` («{código} sumada de apoyo»), `:1124` («Liberar apoyo»); en la sala, `resources/js/consola/components/sala/TarjetaDeIncidente.tsx:374` («Sumar apoyo…»). |
| OPE-22 | `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:1163` («Registrar que la patrulla acusó recibo»); el estado «En sitio» en `resources/js/consola/components/sala/TarjetaDeIncidente.tsx:139`. |
| OPE-23 | `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:171,321` («Desenlace»), `:302` («Nota de cierre»), `:324` (las opciones del desenlace); `app/Enums/Desenlace.php`. |
| OPE-25 | `app/Support/Consola/MiTurno/…` y `resources/js/consola/pages/MiTurno.tsx` («Nota de traspaso publicada.»). |
| OPE-29 | `app/Filament/Resources/Vehiculos/Tables/VehiculosTable.php:58` («Señal»), `:204` («Al día»); `app/Filament/Resources/CargaCombustibles/Tables/CargaCombustiblesTable.php` (combustible); `app/Filament/Resources/Calles/…` e inventario. |
| OPE-26 | `resources/js/consola/pages/MiTurno.tsx` («Despachados», «Cerrados», «Tiempo medio de asignación»); `app/Support/Consola/MiTurno/ArmadorDeMiTurno.php`. |
| OPE-27 | `resources/js/consola/pages/Muro.tsx`; `app/Data/Consola/Muro/MuroData.php`. |
| OPE-28 | `app/Filament/Pages/AcreditarEdadArcop.php` («Fecha de nacimiento acreditada — Ya se puede recibir una solicitud ARCOP de esta persona.»); `app/Privacidad/…`. |
| OPE-32 | `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:365` («Agrupar con otro incidente»), `components/sala/FichaDeIncidente.tsx` («Agrupar los seleccionados»); `app/Enums/NivelDeConfianza.php` («Un aviso», «2 fuentes», «3 o más fuentes»); `app/Services/Despacho/AgrupadorDeIncidentes.php`. |
| GRI-01 | `app/Support/AlcanceDeIncidentes.php` (los cinco tipos del grupo «Emergencias»); `database/seeders/RolesSeeder.php` (rol «Gestión de riesgo»); `tests/Feature/GestionDeRiesgoTest.php`, `tests/Feature/GestionDeRiesgoPuertasTest.php`. |
| SUP-01 | `app/Services/Despacho/Despachador.php` (cancelar) + `app/Support/Publico/EstadoParaElVecino.php` («Cerrado por la central.»). |
| SUP-02 | `app/Filament/Resources/RespuestasDelVecino/…`; `app/Support/Trazabilidad/RegistroDeLecturas.php` («Respuesta del vecino leída»). |
| SUP-03 | `app/Filament/Resources/…Audio…` («Cronología de audio», «Retener por procedimiento en curso», «Grabación retenida»). |
| SUP-04 | `app/Filament/Actions/AccionVerFoto.php` («Ver original (queda registrado)»); `app/Support/Trazabilidad/…`. |
| SUP-05 | `resources/js/consola/pages/SalaMapa.tsx` («Reproducir en la consola», «Reproducir», «Velocidad»); `app/Support/Consola/…` («El rastro GPS de este incidente ya no está disponible…»). |
| SUP-06 | `app/Filament/Resources/UserResource.php:357` («Revocar acceso de terreno»); «Acceso de terreno revocado». |
| SUP-08 | **Salvedad**: el recurso de solicitudes ARCOP es el compartido `Muni\Ui\Filament\Privacidad\SolicitudResource` (paquete `muni-ui`), no de este repo. En `seguridad-graneros` sólo está `app/Filament/Pages/AcreditarEdadArcop.php` y el widget `app/Filament/Widgets/SolicitudesArcopPorVencerWidget.php:84`. Los pasos «Tomar»/«Resolver»/«Rectificar»/«Suprimir» y los mensajes «Solicitud acogida.» / «Rectificación aplicada y solicitud acogida.» hay que leerlos en `laravel-muni-ui`. |
| SUP-07 | `app/Services/Reportes/TableroDeGestion.php:26-34` (mínimo de casos, mediana y p90), `:97,281`; `app/Filament/Pages/TableroDeGestion.php`. |
| SUP-09 | `app/Filament/Resources/TipoIncidentes/…` («SLA propio y protocolo»). |
| JEF-01 | `app/Filament/Pages/Dashboard.php`. |
| JEF-02 | `app/Filament/Resources/PlantillasCierre/…` («Plantillas de cierre» → «Nuevo»). |
| JEF-03 | `app/Filament/Resources/MantencionesVehiculo/…` («Mantenciones» → «Nuevo»). |
| JEF-04 | `app/Filament/Resources/RespuestasDelVecino/…` («Aprobar para el equipo» / «Descartar»). |
| JEF-05 | `app/Filament/…Audio…` («Descargar» → «Motivo y destinatario» → «Entregar copia»). |
| JEF-06 | `app/Filament/Pages/ReporteOperacion.php:51` (`MAXIMO_DIAS = 400`), `:63` («…llevaría a un rango sin el tope de 400 días»); `app/Services/Reportes/ExportarHistorico.php`. |
| JEF-07 | `app/Services/Reportes/Tendencias.php`; `app/Filament/Pages/Tendencias.php`. |
| JEF-08 | `app/Filament/Pages/…Arcop…` (filtro «Plazo legal»). |
| ADM-01 | `app/Filament/Resources/UserResource.php:141` («Contraseña segura generada»); `:222` («No se puede quitar el rol al último administrador: el sistema quedaría sin nadie que lo administre.»). |
| ADM-02 | `app/Filament/Resources/UserResource.php`; `app/Support/CorteDeConexionesEnVivo.php` (cambio de roles cierra sesiones). |
| ADM-03 | `app/Filament/Resources/…Roles…` (Shield). |
| ADM-04 | `resources/js/consola/pages/Eventos.tsx:47` («N de los M eventos más recientes coinciden con el filtro.»). **Texto a corregir**: el catálogo dice «N de M eventos coinciden con el filtro.» — falta «de los … más recientes». |
| ADM-05 | `app/Filament/Pages/SaludDelSistema.php:132` («Los avisos de denuncias y pánico se están entregando.»). |
| ADM-06 | `app/Filament/Resources/OnboardingTourResource.php` («Onboarding» → «Nuevo» → «Previsualizar»). |
| ADM-07 | `app/Filament/Pages/…Consola…` (`/consola`); `resources/js/consola/pages/…` («Cuentas con acceso», «Eventos de hoy», «Entorno»). |
| ADM-08 | `app/Filament/Resources/UserResource.php` («Restablecer segundo factor»); `app/Support/Acceso/RestablecimientoDeSegundoFactor.php`; traza `mfa.restablecido`; `app/Notifications/Seguridad/SegundoFactorRestablecido.php` (tope 3/hora). |
| ADM-09 | `app/Filament/Pages/InterruptoresDelSistema.php` («Interruptores del sistema», «Teléfono de emergencia» en `:319` con 1511 por defecto); `app/Support/Interruptores/InterruptoresAdministrables.php:58` («Método fuerte para administradores»); `app/Listeners/SellarSesionesAlExigirMetodoFuerte.php`; `app/Support/CorteDeConexionesEnVivo.php:66`. |

### Parte I · Lo que el sistema hace solo

| CAS | Verificación (archivo:línea) |
|---|---|
| AUT-01 | `app/Notifications/Avisos/AvisoDelCad.php:162` («Aviso sin atender · Folio 2026-000123»), `:166`; `app/Console/Commands/EscalarSiNadieAtendio.php`; `app/Avisos/PoliticaDeAvisos.php:107-110`; `config/avisos.php:44-48`; interruptor `escalar-por-prioridad` en `config/features.php:302`. **El «Quién» está mal**: el primer escalón va a Supervisor + Administrador (`PoliticaDeAvisos.php:109`), no al operador. |
| AUT-02 | `resources/js/consola/sala/useSalaEnVivo.ts:90` («Móvil {código} lleva {N} min sin reportar posición»), `:86` («…min detenido»); `app/Console/Commands/AvisarSenalPerdida.php:132,148`; `AvisarPatrullaDetenida.php:125`; `config/avisos.php:118,149` (**20 min** por defecto, dato que el catálogo no da). |
| AUT-03 | `resources/js/consola/sala/useSalaEnVivo.ts:61` («Móvil {código} salió de la comuna»); `app/Console/Commands/AvisarPatrullaFueraDeComuna.php`; `app/Events/PatrullaCambioDeZona.php:32`. |
| AUT-06 | `app/Console/Commands/CerrarTurnosVencidos.php:31` (16 h), `:47` (excepción: turno con incidente o pánico abierto); `app/Enums/EstadoTurno.php:21` («Cerrado automáticamente»); `config/despacho.php:537`; `routes/console.php:124` (corre **cada hora**, no a diario). |
| AUT-09 | `app/Http/Controllers/Api/CamaraController.php:73,135-165,264` (tipo «Detección de cámara»); `app/Enums/OrigenIncidente.php:26` (etiqueta «Cámara»); `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:201-213,517-525` (miniatura y texto alternativo). **Nace apagado** (`config/features.php:107`) y el catálogo no lo dice. |
| AUT-10 | `app/Jobs/ProcesarFotoDeTerreno.php:47-48,74-79,81-88`; `app/Jobs/DifuminarFotoDeIncidente.php:50,71-75`; `app/Services/Terreno/FotoDeTerreno.php:418,479` (re-codifica con GD: quedan fuera EXIF, ICC y XMP); `app/Models/ProcedimientoFoto.php:84` (la patente es *sugerida*, la acepta o corrige una persona). **Nace apagado** (`config/features.php:105-106`). |
| AUT-11 | `app/Filament/Widgets/CronologiaDeAudio.php:105` (título «Cronología de audio»); `app/Enums/EstadoDeTranscripcion.php:25-27` («Pendiente de transcribir», «Transcrita», «Sin voz detectada»); `app/Jobs/TranscribirAudioDeTerreno.php:38-56` (reintentos 1, 5 y 15 min); `resources/views/filament/widgets/cronologia-de-audio.blade.php:73-82». |
| AUT-12 | `app/Notifications/Avisos/AvisoDeChecklistIncompleta.php:22,42,52-56`; `app/Http/Controllers/Api/PatrulleroController.php:402-407` (avisa a Supervisor + Administrador, sólo si la falta es **nueva**); `app/Models/Turno.php:128` (ítems críticos: radio y chaleco); `app/Support/Consola/MiTurno/ArmadorDeMiTurno.php:285` («Checklist de salida incompleta»). |

---

## 2. Tabla OBSOLETO (texto actual + corrección propuesta)

| CAS | Por qué está obsoleto |
|---|---|
| INS-05 | «EN LÍNEA» y «0 · AL DÍA» no son literales del código. |
| PUB-02 | El aviso de «Borrador» dice otra cosa: lo no validado es lo marcado **[POR CONFIRMAR]**, no la página entera. |
| PUB-03 | El ejemplo del RUT es `12.345.678-5`, no `12.345.678-9`. |
| PUB-06 | La consulta por folio + RUT **ya no existe**: `/consultar` pide sólo el código. |
| PUB-07 | El formulario de «agregar un dato» **no pide RUT**: el código viaja oculto. |
| ACC-01 | «Código de 6 dígitos» es la etiqueta de la **app de terreno**; en el panel la pantalla dice «Verificación en dos pasos» y el botón «Verificar e ingresar». |
| ACC-03 | El «Salir» no está en el menú de usuario del panel: está en una página Blade aparte, «Mi Perfil» (`/dashboard/perfil`). |
| PAT-02 | No existe botón «Actualizar» (se eliminó a propósito) y el mensaje real es «Esperando que la central abra tu turno». |
| PAT-04 | Dos etiquetas del checklist cambiaron: «Combustible sobre el mínimo» y «Odómetro revisado». El botón pasa a «Guardar cambios» si ya está registrada. |
| OPE-12 | El botón es «Noche (bajo brillo)», no «Modo noche». |
| OPE-14 / OPE-15 | El botón es «Enterado (confirmado por radio)», no «Enterado». |
| OPE-17 | El catálogo confunde la franja ámbar con el mensaje de transición del servidor. |
| ADM-04 | El texto real es «N de los M eventos más recientes coinciden con el filtro.» |
| AUT-04 | «Tu aviso tiene novedades.» es el cuerpo del **push**; el correo dice otra cosa («Tu aviso {folio} cambió de estado»). Y el push sólo sale con la app del vecino encendida. |
| AUT-05 | **El sistema no entrega el siguiente de la cola por sí solo**: `Despachador::asignar()` exige siempre un `User $autor` y sólo lo llaman la sala y la demo. Lo que sí existe es la insistencia al teléfono. |
| AUT-07 | El mecanismo es correcto, pero **la frase legal del catálogo no sale del código** (ver §0.5). |
| AUT-08 | El respaldo **no se ve en «Salud del sistema»**: esa página lista 12 revisiones y ninguna es el respaldo. Lo que hay es un simulacro mensual y el correo de aviso. |

### 2.1 Citas literales y textos corregidos

**INS-05 · Probar que el teléfono quedó bien** — `resources/app-terreno/turno.ts:611` → `{ clave: 'en-linea', texto: 'En línea', color: 'verde' }`;
`resources/app-terreno/ui/TrioDeEstado.tsx:38` → `texto={gps.ok ? 'GPS ok' : 'Sin GPS'}`; `:43` → `texto={pendientes === 0 ? 'Al día' : 'En cola'}`.

> - **Pasos:** 1) Entrar con la cuenta del patrullero en «Ingresa a tu turno»; mirar la cabecera: «En línea» y «GPS ok»; la cola muestra «Al día». 2) Bloquear la pantalla 5 minutos y comprobar que el móvil se mueve en el mapa de la sala. 3) Pedir un incidente de prueba y ver que suena bloqueado.
> - **El sistema confirma:** la cabecera muestra «GPS ok» y «Al día» (con el número de acciones pendientes al lado); la central ve el móvil moverse.

**PUB-02 · Preguntas frecuentes** — `resources/views/sitio/preguntas-frecuentes.blade.php:18-24`:
> **Borrador** — Esta página está pendiente de revisión por la Dirección de Seguridad Pública. Los teléfonos de emergencia son los mismos que ya usa el resto del sitio; lo marcado como **[POR CONFIRMAR]** todavía no está validado y puede cambiar.

> - **El sistema confirma:** la página lleva arriba un aviso «Borrador» que dice que está pendiente de revisión por la Dirección de Seguridad Pública y que lo marcado como [POR CONFIRMAR] todavía no está validado y puede cambiar.

**PUB-03 · Hacer una denuncia ciudadana** — `resources/js/publico/components/denuncia/Formulario.tsx:387`:
`e.rut = 'Revisa tu RUT, no parece válido. Ejemplo: 12.345.678-5.';`

> - **Errores:** «Elige el tipo de hecho para poder registrar tu aviso.» / «Escribe tu RUT.» / «Revisa tu RUT, no parece válido. Ejemplo: 12.345.678-5.» / «La ubicación está fuera de la comuna de Graneros.» / «Recibimos varios avisos desde tu conexión. Espera un momento antes de enviar otro.»

**PUB-06 · Consultar el aviso con folio y RUT** — `resources/views/consulta/resultado.blade.php:23`:
> No encontramos un aviso con ese código. Revisa que esté bien escrito.

Y `app/Http/Controllers/ConsultaDeFolioController.php:34-36` (docblock): «Folio y RUT enviados acá se ignoran».

> - **Qué es:** la consulta con folio y RUT fue reemplazada por la consulta con código de seguimiento (PUB-09). En el código vigente, ni el folio ni el RUT abren un aviso: el folio es correlativo y el RUT no es secreto.
> - **Pasos:** (los describe PUB-09).
> - **El sistema confirma:** si el código no existe o no corresponde, «No encontramos un aviso con ese código. Revisa que esté bien escrito.»
> - **Quién:** Vecino.

**PUB-07 · Agregar un dato a un aviso ya enviado** — `resources/views/consulta/resultado.blade.php:49,64-68` (el campo oculto `codigo` y la etiqueta «El dato (una patente, una descripción, algo que viste después)»).

> - **Pasos:** en la consulta, «¿Conseguiste un dato más?» → escribir el dato en «El dato (una patente, una descripción, algo que viste después)» → «Agregar el dato». El código ya viaja con la consulta: no hay que escribirlo otra vez.
> - **El sistema confirma:** «Gracias. Tu dato quedó agregado al aviso y la central lo va a ver junto con el resto.»
> - **Quién:** Vecino.

**ACC-01 · Ingresar con segundo factor** — `laravel-muni-mfa` v1.26.3, `resources/views/verificar-mfa.blade.php:8` («Verificación en dos pasos»), `:38` («Enviamos un código de seis dígitos a {correo enmascarado}.»), `:40` («Escribe el código de seis dígitos que te enviamos.»), `:135` («Verificar e ingresar»), `:326` («Enviar otro código»), `:358` («¿No eres tú? Cerrar sesión»); `src/Livewire/VerificarMfa.php:320,377` («El código ingresado es incorrecto o ha expirado.»); `config/muni-mfa.php:62` (`vigencia_minutos` → 10).

> - **Qué es:** el segundo paso del ingreso al sistema: un código de seis dígitos que llega al correo y que hay que escribir para confirmar que eres tú.
> - **Pasos:** «Acceso funcionarios» → correo y contraseña → «Entrar» → en «Verificación en dos pasos» escribe el código de seis dígitos → «Verificar e ingresar». Si no llegó, «Enviar otro código»; si no eres tú, «¿No eres tú? Cerrar sesión».
> - **El sistema confirma:** el código vence a los 10 minutos. Errores: «Credenciales inválidas.» (`routes/web.php:124`) / «El código ingresado es incorrecto o ha expirado.» Después de verificar, operador y supervisor aterrizan en la sala; jefatura y administrador en el panel.
> - **Quién:** Operador, Supervisor, Jefatura, Administrador.

**ACC-03 · Perfil y cerrar sesión** — `resources/views/profile.blade.php:266` (`<button class="btn-logout" …>Salir</button>`), `:258` (enlace interno a «Mi Perfil»); `routes/web.php:325-327` (`/dashboard/perfil`), `:274` (`redirect('/login')` tras `POST /logout`).

> - **Qué es:** la pantalla «Mi Perfil» muestra los datos de la cuenta y permite cerrar la sesión del dispositivo.
> - **Pasos:** abrir «Mi Perfil» (en `/dashboard/perfil`) → «Salir».
> - **El sistema confirma:** vuelve a «Acceso al sistema». La sesión queda cerrada en el servidor y el token del navegador se invalida.
> - **Quién:** Todos los funcionarios.

**PAT-02 · Sin turno abierto** — `resources/app-terreno/ui/PantallaSinTurno.tsx:77` («Esperando que la central abra tu turno»), `:69` («Sin señal: no se pudo consultar tu turno»), `:16` (comentario: «no hay botón «Actualizar» (Ola 3)»), `:94` («Cuando la abran, la pantalla cambia sola: la app revisa cada minuto.»); `app/Http/Controllers/Api/PatrulleroController.php:128` (mensaje de API «No tienes un turno abierto. Pide a la central que lo registre.», que **no se pinta en la app**).

> - **Qué es:** entraste con tu cuenta pero la central todavía no abrió tu turno; la app no es el problema y tu sesión sigue bien.
> - **Pasos:** leer «Esperando que la central abra tu turno» → avisar a la central que ya ingresaste → esperar: la pantalla cambia sola cuando abran el turno (la app revisa cada minuto). Si la app está sin cobertura, avisa «Sin señal: no se pudo consultar tu turno» y llama a la central.
> - **El sistema confirma:** la pantalla pasa sola a la del turno en cuanto la central lo abre. No hay botón «Actualizar».
> - **Quién:** Patrullero.

**PAT-04 · Checklist de salida** — `resources/app-terreno/ui/ChecklistDeSalida.tsx:16-22` (las siete etiquetas), `:178` (`{registrada !== null ? 'Guardar cambios' : 'Registrar checklist'}`).

> - **Qué es:** la lista de siete chequeos que se hace antes de salir a la calle. Registra, no bloquea: nada de esto impide iniciar rondas ni atender incidentes.
> - **Pasos:** marcar Radio, Chaleco, Luces y sirena, Combustible sobre el mínimo, Botiquín, Extintor y Odómetro revisado → «Registrar checklist» (si ya está registrada, «Guardar cambios»).
> - **El sistema confirma:** «Checklist de salida registrada.»; si falta el radio o el chaleco, la central avisa a la supervisión.
> - **Quién:** Patrullero.

**OPE-12 · Buscar, filtrar y atajos** — `resources/js/consola/components/sala/BotonDeModoNoche.tsx:29-30`:
`{activo ? 'Noche (bajo brillo) activada' : 'Noche (bajo brillo) apagada'}`

> - **Pasos:** «/» enfoca el buscador de la barra de filtros; Ctrl+K abre el buscador global (por folio, RUT o patente); «?» abre la ayuda de atajos; el botón «Noche (bajo brillo)» baja el brillo del fondo y del mapa (sólo con el tema oscuro).
> - **El sistema confirma:** «Hay filtros puestos: los pánicos se muestran siempre, coincidan o no.» (`BarraDeFiltros.tsx:192`).

**OPE-14 / OPE-15 · rótulo «Enterado»** — `resources/js/consola/components/sala/AvisosDeSla.tsx:93-97`:
`aria-label={alerta.id !== null ? `Enterado (confirmado por radio): ${folio}` : 'Cerrar el resumen'}` · `{alerta.id !== null ? 'Enterado (confirmado por radio)' : 'Cerrar'}`

> - **Pasos:** ▲ «Por vencer» / ■ «Vencido» → «Ver» (lleva a la tarjeta) → «Enterado (confirmado por radio)».
> - **El sistema confirma:** queda registrado que la alerta fue atendida; la franja se retira. Sin el permiso de despacho no aparece «Enterado (confirmado por radio)» (`AvisosDeSla.tsx:89`).

**OPE-17 · Aviso ámbar** — `resources/js/consola/pages/Sala.tsx:437-457` (franja ámbar) y `resources/js/consola/sala/acciones.ts:63-67`:
`return \`Otra persona cambió este incidente antes que tú. ${error.message} La sala ya se actualizó.\`;`
La plantilla «Un incidente en estado «%s» no puede pasar a «%s».» es de `app/Exceptions/TransicionInvalida.php:20-21`.

> - **Qué es:** la franja ámbar que aparece bajo la barra de la sala cuando la acción que intentaste ya no se puede hacer porque otra persona movió el incidente antes. No tapa los controles ni roba el foco: empuja la sala.
> - **Pasos:** 1) Intentar la acción (asignar, encolar, resolver…). 2) Leer la franja ámbar. 3) «Cerrar». La franja también se cierra sola con la tecla Esc.
> - **El sistema confirma:** «Otra persona cambió este incidente antes que tú. {regla del servidor} La sala ya se actualizó.» La sala se reconcilia sola con el servidor. Si además la regla del servidor es un estado que ya no admite la acción, aparece «Un incidente en estado «X» no puede pasar a «Y».» y el modal de asignación queda sólo con «Cerrar».
> - **Quién:** Operador, Supervisor.

**ADM-04 · Auditoría** — `resources/js/consola/pages/Eventos.tsx:47`:
`` return `${visibles} ${deCuales} ${visibles === 1 ? 'coincide' : 'coinciden'} con el filtro.`; ``

> - **El sistema confirma:** «3 de los 3 eventos más recientes coinciden con el filtro.» (el número cambia con el filtro y con la búsqueda).

**AUT-04 · Avisar al vecino y a la central en vivo** — `resources/vecino/sw.js:26`:
`const TEXTO_DEL_AVISO = { titulo: 'Seguridad Municipal', cuerpo: 'Tu aviso tiene novedades.' };`
`app/Mail/AvisoAlVecino.php:87` → `subject: "Tu aviso {$this->folio}: {$this->estado}"`;
`resources/views/emails/vecino/aviso.blade.php:6` → `# Tu aviso {{ $folio }} cambió de estado`

> - **El sistema confirma:** en la sala, el aviso al instante. Al vecino le llega un **push** con el título «Seguridad Municipal» y el cuerpo «Tu aviso tiene novedades.», y un **correo** con el asunto «Tu aviso 2026-000123: Asignado». Sólo a los avisos hechos por el propio vecino y con la app del vecino encendida.
> - **Quién:** Central, Vecino.

**AUT-05 · Entregar el siguiente de la cola** — `app/Services/Despacho/Despachador.php:83`:
`public function asignar(Incidente $incidente, Turno $turno, User $autor, bool $forzarFueraDeZona = false): Incidente`
(sólo la llaman la sala y la demo; nadie más); `resources/app-terreno/terreno-nativo.js:765-766`:
`` const tituloInicial = `Incidente ${incidente.prioridad === 'alta' ? '· PRIORIDAD ALTA' : 'asignado'}`; ``
`` const tituloInsistente = `Sigue sin aceptar · Incidente ${incidente.tipo ?? 'sin tipo'}`; ``

> - **Qué es:** la central asigna el incidente a una patrulla; el teléfono de esa patrulla suena y vibra. Si nadie lo acepta, vuelve a sonar.
> - **Pasos:** el operador o el supervisor asigna la patrulla en la sala (OPE-08).
> - **El sistema confirma:** el teléfono suena con «Incidente asignado»; si nadie lo acepta, vuelve a sonar a los 60 segundos y a los 3 minutos con «Sigue sin aceptar · Incidente Robo».
> - **Quién:** Patrullero, Central.

**AUT-07 · Anonimizar y borrar por plazo** — `resources/views/filament/widgets/cronologia-de-audio.blade.php:65`:
«Audio borrado por plazo de conservación. La fila se conserva como registro.»
`app/Console/Commands/AnonimizarDenunciantes.php:43`; `config/despacho.php:604` (180 días); `routes/console.php:234-239`.

> - **El sistema confirma:** cada noche el sistema anonimiza los avisos cerrados hace más de 180 días y borra los rastros GPS, las fotos, los audios y las capturas vencidos. En la cronología de audio, los tramos borrados siguen listados con «Audio borrado por plazo de conservación. La fila se conserva como registro.»
> - **Quién:** Todos.
>
> (La frase legal sobre la Ley 21.719 se saca del CAS: ver §0.5.)

**AUT-08 · Respaldar la base de datos** — `routes/console.php:27-28` (`backup:run --only-db`, 01:30), `:58-59` (`backup:monitor`, 08:30); `config/backup.php:251-253` (`BackupHasFailedNotification`, `UnhealthyBackupWasFoundNotification` → `mail`); `app/Providers/AppServiceProvider.php:1239` (`SimulacroDeRespaldoCheck::new()->label('Simulacro de restauración del respaldo')`); `app/Filament/Pages/SaludDelSistema.php:67-82` (las 12 revisiones: base de datos, entrega de avisos, tareas programadas, avisos que no salieron, tiempo real, alertas técnicas, correo, permiso para enviar correo, destinatario de alertas, administradores con método fuerte, memoria, espacio en disco — **ninguna es el respaldo**).

> - **El sistema confirma:** cada noche a la 01:30 se hace un respaldo de la base. Si el respaldo falla o deja de hacerse, llega un correo de aviso. Una vez al mes se hace un simulacro de restauración: si el simulacro falla, nunca se ha hecho o está viejo, la revisión «Simulacro de restauración del respaldo» sale en rojo y se manda una alerta técnica.
> - **Quién:** Administrador.

### 2.2 Correcciones menores dentro de CAS VERIFICADO (no obligan a rehacer el CAS)

- **OPE-30**: el texto real de la calle no encontrada es «Esa calle no está en la lista. Escribe la dirección a mano **y, si quieres, marca el punto en el mapa**.» (`ModalDeRegistro.tsx:765`), no «…a mano…». Además el catálogo **omite el campo obligatorio «Qué pasa (obligatorio)»** (`ModalDeRegistro.tsx:806-809`; `app/Http/Requests/Consola/RegistrarIncidenteRequest.php:60` lo exige con el mensaje «Describe qué pasa con al menos 5 caracteres.»). Texto a insertar entre «Dirección» y «Cuándo ocurrió»:
  > «Qué pasa (obligatorio)»: una o dos frases, entre 5 y 2 000 caracteres. El campo avisa «Describe qué pasa con al menos 5 caracteres.» si se escribe menos.
- **OPE-30**: «tipo (escribir 2 o 3 letras y elegir)» es texto de ayuda (`sala/ayuda.ts:65`), no una regla del control: el filtro real acepta cualquier cantidad de letras (`ModalDeRegistro.tsx:164`).
- **PUB-05**: el botón es «Copiar enlace» (`CodigoDeSeguimiento.tsx:60`), no «Copiar folio» para el código.
- **PUB-10**: el enlace en `/consultar` dice «Recupéralo con tu RUT y el folio de tu aviso» (`resources/views/consulta/formulario.blade.php:64-66`).
- **PAT-12**: el texto completo sin señal termina «Pide apoyo por radio ahora mismo.» y la pantalla ofrece «Llamar a la central» y «Enviar SMS a la central».
- **PAT-21**: para *encender* la huella hace falta la APK **1.3.10 o posterior** (`TERRENO_VERSION_VIGENTE` ≥ 10310), no la 1.3.9 (`docs/DESPLIEGUE.md:903-913,2477-2480`).
- **OPE-13**: el texto real del error de mapa es «No se pudo cargar el mapa. Revisa la conexión y vuelve a intentarlo.» (`MapaVivo.tsx:551`).
- **OPE-18**: el catálogo dice «Dirección ubicada — Revisa el punto antes de despachar.»; el código tiene **dos** cuerpo posibles (`app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php:316-319`): «Revisa el punto antes de despachar.» cuando el geocodificado es exacto, y **«Resultado APROXIMADO: confirma el punto antes de despachar.»** cuando no lo es. El catálogo no nombra el segundo caso, que es el que importa para la central.

---

## 3. Tabla FALTA (CAS nuevos, redactados y listos para pegar)

| CAS nuevo | Qué cubre | Prefijo de release |
|---|---|---|
| **OPE-33** | Asignar a una patrulla que salió de la comuna | en producción (R9) |
| **OPE-34** | Marcar un punto fuera de la comuna | en producción (R9) |
| **OPE-35** | Retomar el borrador a medio escribir | en producción (R9) |
| **OPE-36** | Sacar un incidente de la cola de una patrulla | en producción (R9) |
| **OPE-37** | Deshacer el «Enterado» de un pánico | en producción (R9) |
| **OPE-38** | Avisos por proximidad | en producción (R9) |
| **OPE-39** | Seguir a un móvil en el mapa | en producción (R9) |
| **PUB-12** | Dejar de recibir los correos del aviso | en producción (R9) |
| **PAT-11** | Confirmar que eres tú (segundo factor en la app) | en producción (R9) |
| **PAT-15** | Preparar este teléfono (desde la app) | en producción (R9) |
| **PAT-22** | Inscribir el teléfono y actualizar la app | en producción (R9) |
| **PAT-23** | Llamar a la central y la ayuda dentro de la app | en producción (R9) |
| **PAT-24** | Quitar la huella de este teléfono | en producción (R9) |
| **PAT-25** | Corregir el odómetro que la central rechaza | en producción (R9) |
| **JEF-09** | Reporte diario a jefatura por correo | en producción (R9) |
| **AUT-13** | Avisar a la patrulla que tiene el incidente cerca | en producción (R9) |
| **AUT-14** | Avisar que una patrulla lleva rato fuera de la comuna | en producción (R9) |
| **AUT-15** | Avisar que un ocupante se separó del móvil | en producción (R9) |
| **AUT-16** | Enviar el reporte diario a la jefatura (variante automática) | en producción (R9) |
| **AUT-17** | Avisar por correo cuando el sistema se rompe | en producción (R9) |
| **AUT-18** | Avisar que no se hizo el respaldo | en producción (R9) |
| **AUT-19** | Comprobar que el respaldo se pueda restaurar | en producción (R9) |
| **AUT-20** | Podar los teléfonos de terreno sin uso | en producción (R9) |

> **Sobre el prefijo de release:** los 15 CAS anteriores están **ya en `origin/develop` y en `main`** (producción), así
> que no llevan marca de release. Si el redactor quiere marcarlos con la release en que entraron, el prefijo real del
> repo es **`R<n>`** (`docs/PENDIENTE.md:8-10`; `docs/DESPLIEGUE.md:910`), no «release 2» ni «release 3».
> El único CAS que **no** está en producción es la Telefonía 1511 (TEL-01…TEL-06), que vive en la rama
> `release3/telefonia-app` sin integrar: si se agrega al manual, marcarla **«(sin integrar en develop)»**.

### OPE-33 · Asignar igual a una patrulla que está fuera de la comuna
- **Qué es:** cuando una patrulla ya salió del límite de Graneros, el sistema la separa en un grupo propio dentro de «Asignar patrulla», con la hora en que salió. La central decide: mandarla o no.
- **Pasos:** «Asignar patrulla…» → grupo «Fuera de comuna» → «Asignar igual a P-01» → «Sí, asignar a P-01».
- **El sistema confirma:** «Está fuera de la comuna: confirma sólo si la central decide mandarla.» La asignación queda registrada como forzada.
- **Quién:** Operador, Supervisor.

*Literales: `resources/js/consola/components/sala/ModalDeAsignacion.tsx:271` («Fuera de comuna»), `:284` («Sí, asignar a P-01»), `:290` («Asignar igual a P-01»), `:296` («Está fuera de la comuna: confirma sólo si la central decide mandarla.»).*

### OPE-34 · Marcar un punto que cae fuera de la comuna
- **Qué es:** si el punto marcado en el mapa queda fuera del límite de Graneros, el sistema no lo rechaza por su cuenta: pide una confirmación explícita.
- **Pasos:** «Marcar en el mapa» → mover el pin fuera de la comuna → marcar «Confirmo que el punto está fuera de la comuna de Graneros» → «Registrar».
- **El sistema confirma:** el incidente se registra con la marca de «fuera de comuna». Si no se confirma, el registro se rechaza con «El punto está fuera de la comuna de Graneros. Confirma que es correcto.»
- **Quién:** Operador (Camila), Supervisor.

*Literales: `resources/js/consola/components/sala/ModalDeRegistro.tsx:802`; `app/Http/Requests/Consola/RegistrarIncidenteRequest.php:147`.*

### OPE-35 · Retomar lo que se estaba escribiendo
- **Qué es:** si el operador cierra el formulario sin registrar, lo escrito queda guardado en el equipo (no en el servidor) y vuelve a aparecer la próxima vez que abre el modal.
- **Pasos:** 1) Escribir y cerrar el modal sin registrar. 2) Volver a abrir «Registrar incidente». 3) Leer «Recuperamos lo que estabas escribiendo (hace X min).» 4) Continuar, o «Descartar borrador».
- **El sistema confirma:** aparece la franja «Recuperamos lo que estabas escribiendo (hace un momento / hace N min / hace N h)». El borrador nunca guarda el nombre ni el teléfono del informante, caduca a las 2 horas y se borra al registrar, al descartarlo o al cerrar sesión.
- **Quién:** Operador (Camila), Supervisor.

*Literales: `resources/js/consola/components/sala/ModalDeRegistro.tsx:661,663`; `resources/js/consola/sala/borradorDeRegistro.ts:21` (`CADUCIDAD_DEL_BORRADOR_MS = 2 h`), `:24-36`; `resources/js/consola/lib/salir.ts:26`.*

### OPE-36 · Sacar un incidente de la cola de una patrulla
- **Qué es:** un incidente que quedó esperando en la cola de un móvil ocupado se puede sacar de esa cola desde su tarjeta.
- **Pasos:** tarjeta del incidente → «Sacar de la cola».
- **El sistema confirma:** la tarjeta deja de mostrar «En cola de P-02 (2.º)» y el incidente vuelve a quedar pendiente de asignar.
- **Quién:** Operador, Supervisor.

*Literales: `resources/js/consola/components/sala/TarjetaDeIncidente.tsx:393` («Sacar de la cola»), `:333` («En cola de …»); `resources/js/consola/sala/store.ts:482`.*

### OPE-37 · Deshacer el «Enterado» de un pánico
- **Qué es:** si se marcó «Enterado» por error, el pánico vuelve a contar su plazo y a escalar.
- **Pasos:** tarjeta del pánico → «Deshacer Enterado» → «Deshacer Enterado».
- **El sistema confirma:** «El pánico vuelve a contar su plazo y a escalar. Úsalo sólo si el «Enterado» se marcó por error.» La franja del pánico reaparece.
- **Quién:** Operador, Supervisor.

*Literales: `resources/js/consola/components/sala/TarjetaDeIncidente.tsx:390`; `resources/js/consola/components/sala/Tablero.tsx:212,214`.*

### OPE-38 · Avisos por proximidad
- **Qué es:** una franja ámbar avisa cuando un móvil tomó un incidente por pasar cerca, o cuando a una patrulla se le avisó de un pánico o de una emergencia ciudadana.
- **Pasos:** leer la franja «Proximidad» → «Ver incidente» (abre la ficha) o «Cerrar».
- **El sistema confirma:** «Móvil P-02 tomó el #2026-000123 por proximidad». La franja avisa, no interrumpe: no tapa los controles de la sala.
- **Quién:** Operador, Supervisor.

*Literales: `resources/js/consola/sala/avisosDeProximidad.ts:100`; `resources/js/consola/components/sala/AvisosDeProximidad.tsx:41,44,50`.*

### OPE-39 · Seguir a un móvil en el mapa
- **Qué es:** el mapa de la sala puede seguir a un móvil: la leyenda cambia y el mapa se centra en él.
- **Pasos:** elegir el móvil en el mapa → «Mostrar sólo ese móvil».
- **El sistema confirma:** la leyenda pasa a «Siguiendo a P-01 · N incidentes en el mapa».
- **Quién:** Operador, Supervisor.

*Literales: `resources/js/consola/components/sala/MapaDeLaSala.tsx:431,635`.*

### PUB-12 · Dejar de recibir los correos del aviso
- **Qué es:** el correo que avisa que el aviso cambió de estado trae un enlace para dejar de recibirlos. El enlace va firmado: sólo abre el aviso del propio vecino.
- **Pasos:** abrir el correo «Tu aviso {folio}: {estado}» → «Dejar de recibir estos correos» → leer la pantalla «Dejar de recibir correos» → «Confirmar baja».
- **El sistema confirma:** la pantalla «Baja confirmada» con el texto «No te enviaremos más correos sobre tus avisos.»; si más adelante quiere volver a recibirlos, la misma pantalla indica el correo de contacto. La baja también se puede hacer desde el botón «Cancelar suscripción» del propio proveedor de correo.
- **Quién:** Vecino.

*Literales: `app/Http/Controllers/Vecino/BajaDeCorreoController.php`; `resources/views/vecino/baja-correo.blade.php`, `baja-correo-lista.blade.php`; enlace en `resources/views/emails/vecino/aviso.blade.php:27`; cabecera `List-Unsubscribe` en `app/Mail/AvisoAlVecino.php:75-81`.*

### PAT-11 · Confirmar que eres tú
- **Qué es:** el segundo paso del ingreso en la app del teléfono: un código de la aplicación autenticadora, del correo o un código de recuperación.
- **Pasos:** escribir el código → «Verificar». Para cambiar de método: «Usar la aplicación autenticadora», «Usar un código por correo» o «Usar un código de recuperación». Si el código por correo no llegó: «Enviar otro código». Para volver atrás: «Volver al ingreso».
- **El sistema confirma:** la pantalla se titula «Confirma que eres tú» y el campo se llama «Código de 6 dígitos»; al escribir seis dígitos se verifica solo. Si el código vence: «Tu cuenta tiene un código de rescate pendiente: úsalo primero en el panel web.»
- **Quién:** Patrullero.

*Literales: `resources/app-terreno/ui/PantallaDeSegundoFactor.tsx:10-12,16,17,22-24,211,247,252,263`.*

### PAT-15 · Preparar este teléfono
- **Qué es:** la lista de ajustes de los que depende el turno (ubicación, precisión, micrófono, cámara, ahorro de batería, notificaciones e instalación de actualizaciones), con un botón que abre el ajuste exacto del sistema.
- **Pasos:** abrir «Preparar este teléfono» → tocar el botón del ajuste que falta («Dar permiso de ubicación», «Activar notificaciones», «Permitir actualizaciones»…) → volver a la app: la lista se revisa sola.
- **El sistema confirma:** cada ítem dice «Listo» o «Falta» con su detalle («La app no tiene permiso de ubicación: la central no te ve.»); cuando están todos: «Todo listo: este teléfono está preparado para el turno.»
- **Quién:** Patrullero (lo prepara Informática antes de entregar el móvil).

*Literales: `resources/app-terreno/preparacion.ts:220-241,262-280,304-336`; `resources/app-terreno/ui/PreparacionDelTelefono.tsx:42,43,48,67`.*

### PAT-22 · Inscribir el teléfono y actualizar la app
- **Qué es:** el teléfono se inscribe en el catálogo de actualizaciones de la app; desde ahí se le envían las versiones nuevas.
- **Pasos:** «Inscribir este teléfono en el catálogo de actualizaciones» → leer el texto → «Aceptar e inscribir» (o «Inscribir»). Cuando hay versión nueva: «Actualizar ahora».
- **El sistema confirma:** el teléfono queda inscrito y la app avisa «Actualizar ahora» («Descargando…» mientras baja).
- **Quién:** Patrullero; Informática en la puesta en marcha.

*Literales: `resources/app-terreno/ui/InscripcionEnElCatalogo.tsx:50,69,89`; `resources/app-terreno/ui/AvisoDeActualizacion.tsx:111,174`.*

### PAT-23 · Llamar a la central y la ayuda dentro de la app
- **Qué es:** dos ayudas que funcionan sin datos móviles: llamar a la central y abrir la guía de la pantalla en la que estás.
- **Pasos:** «Llamar a la central» (marca el número que manda el servidor) o «Ayuda» → se abre la hoja con la guía de esa pantalla («Mientras esperas el turno» o «Qué hay en esta pantalla») y las tres tarjetas de ayuda.
- **El sistema confirma:** la hoja se titula «Ayuda»; la guía indica, por ejemplo, ««Cómo llegar» abre la navegación del teléfono hacia el incidente».
- **Quién:** Patrullero.

*Literales: `resources/app-terreno/ui/LlamarALaCentral.tsx:19-20`; `resources/app-terreno/ui/Ayuda.tsx:45-53`; `resources/app-terreno/ayuda.ts:33-53`.*

### PAT-24 · Quitar la huella de este teléfono
- **Qué es:** el patrullero puede quitar del teléfono la huella con la que entra, sin pasar por la revocación desde el panel.
- **Pasos:** en la pantalla sin turno, «Quitar la huella de este teléfono».
- **El sistema confirma:** la credencial de huella se borra; la sesión abierta sigue viva. Revocar el teléfono desde el panel borra la huella y todas sus sesiones.
- **Quién:** Patrullero.

*Literales: `resources/app-terreno/ui/PantallaSinTurno.tsx:118`; `app/Support/Terreno/Huella/CredencialesDeHuella.php:78-81`; `docs/DESPLIEGUE.md:2496-2497`.*

### PAT-25 · Corregir el odómetro que la central rechaza
- **Qué es:** cuando la central rechaza una lectura de odómetro, el teléfono la devuelve corregida para que no se pierda el dato.
- **Pasos:** «Odómetro por corregir» → escribir el odómetro corregido (km) → reenviar o descartar la lectura.
- **El sistema confirma:** «Lectura reenviada.» / «Lectura descartada.»
- **Quién:** Patrullero (lo autoriza el supervisor desde la sala).

*Literales: `resources/app-terreno/ui/OdometroPorCorregir.tsx:139,149,170,182`.*

### JEF-09 · Recibir el reporte diario de seguridad
- **Qué es:** cada mañana la jefatura recibe por correo un PDF con el resumen del día anterior: los incidentes, los plazos de asignación, los atrasados, los turnos y kilómetros, y los pánicos. Un correo por destinatario: nadie ve la lista de quién más lo recibe.
- **Pasos:** ninguno: llega solo al correo. Si no llegó, la central la manda de nuevo desde «Interruptores del sistema» → «Reporte diario a jefatura» → «Destinatarios del reporte diario».
- **El sistema confirma:** correo con asunto «Reporte diario de Seguridad — {DD-MM-AAAA}» y el PDF adjunto. Si el envío falla, el sistema lo reintenta solo cada hora hasta el fin del día; el PDF no pasa por el disco del servidor.
- **Quién:** Jefatura.

*Literales: `app/Console/Commands/EnviarReporteDiarioJefatura.php:26-27` (comando `reportes:diario-jefatura`, 07:00), `app/Console/Commands/ReintentarReporteDiarioJefatura.php` (reintento cada hora de 08:30 a 23:30, `routes/console.php`); `app/Mail/ReporteDiarioJefatura.php:94` (asunto), `:151-153` (PDF adjunto); `app/Support/Reportes/EntregasDelReporteDiario.php`; `app/Filament/Pages/InterruptoresDelSistema.php:591-654` (destinatarios); secciones del PDF en `resources/views/pdf/reporte-diario-jefatura.blade.php:54,84,110,130,187` («Incidentes del día», «Plazos de asignación», «Atrasados al generar el reporte», «Turnos y kilómetros», «Pánicos»).*

### AUT-13 · Avisar a la patrulla que tiene el incidente cerca
- **Qué es:** cuando una patrulla pasa cerca de un incidente pendiente, el sistema le avisa en el teléfono, con sonido, para que pueda tomarlo sin esperar a que la central lo despache.
- **Pasos:** ninguno; llega solo. En el teléfono aparece con botones «Tomarlo» y «Seguir».
- **El sistema confirma:** notificación «Incidente cerca» (o «Emergencia cerca», si es una emergencia) con el cuerpo «Robo en curso · prioridad alta · a 180 m»; si se pierde, «Sin conexión con la central: no se pudo tomar. Inténtalo otra vez.»; si otra patrulla lo ganó, «Ya lo tomó otra patrulla.» En la sala, el operador y el supervisor ven «Móvil P-01 tomó el #2026-000123 por proximidad».
- **Quién:** Patrullero.

*Literales: `resources/app-terreno/aviso-proximidad.ts:105` (título), `:390-394` (cuerpo), `:49-53` (errores); `resources/app-terreno/ui/AvisoDeProximidad.tsx:59,62,82,99` (botones «Tomarlo», «Seguir», «Entendido»); `resources/js/consola/sala/avisosDeProximidad.ts:100,119`; `app/Services/Despacho/Proximidad/DetectorDeProximidad.php:340,347`; `config/despacho.php:446` (radio 300 m); `app/Jobs/RevisarProximidad.php`. Interruptor `aviso-por-proximidad` (`config/features.php:257`, apagado en archivo; encendido en producción al 30-nov).*

### AUT-14 · Avisar que una patrulla lleva rato fuera de la comuna
- **Qué es:** con la geocerca encendida, el sistema avisa a la supervisión cuando una patrulla en turno lleva 15 minutos fuera del límite de Graneros.
- **Pasos:** ninguno; el aviso sale solo en la sala.
- **El sistema confirma:** «Móvil P-01 lleva 15 min fuera de la comuna». El aviso se puede cerrar a mano.
- **Quién:** Operador, Supervisor, Administrador.

*Literales: `app/Console/Commands/AvisarPatrullaFueraDeComuna.php:31,78,89`; `resources/js/consola/sala/avisosDeZona.ts:9`; `resources/js/consola/sala/useSalaEnVivo.ts:73-76`; `app/Support/Territorio/ConfiguracionDeGeocerca.php:65` (`aviso_supervisor_min` → 15 min); `routes/console.php:340-347` (cada 5 min). Interruptor `geocerca-de-terreno`.*

### AUT-15 · Avisar que un ocupante se separó del móvil
- **Qué es:** cuando un ocupante del turno se baja y queda lejos del vehículo, el sistema avisa a la sala.
- **Pasos:** ninguno.
- **El sistema confirma:** «Patrulla P-01: un ocupante lleva 6 min a más de 450 m del móvil».
- **Quién:** Operador, Supervisor.

*Literales: `resources/js/consola/sala/useSalaEnVivo.ts:65-69,391`; `app/Events/DotacionSeparada.php:48`; `app/Support/Posiciones/Fuente/FusionDeDotacion.php:169-174`.*

### AUT-16 · Enviar el reporte diario a la jefatura (envío automático)
- **Qué es:** todos los días a las 07:00 sale, por correo, un PDF con la operación del día anterior, uno por destinatario: nadie ve la lista de quién más lo recibe.
- **Pasos:** ninguno.
- **El sistema confirma:** correo «Reporte diario de Seguridad — 04-12-2026» con el PDF. Si el correo de algún destinatario no salió, el sistema lo reintenta cada hora entre las 08:30 y las 23:30 del mismo día.
- **Quién:** Jefatura.

*Literales: `routes/console.php:454-461` (07:00, `America/Santiago`), `:470-477` (reintento `cron('30 8-23 * * *')`); `app/Mail/ReporteDiarioJefatura.php:94`; `app/Console/Commands/ReintentarReporteDiarioJefatura.php:30`.*

### AUT-17 · Avisar por correo cuando el sistema se rompe
- **Qué es:** el sistema vigila sus propias piezas y avisa por correo cuando una se abre, se agrava o se cierra.
- **Pasos:** ninguno.
- **El sistema confirma:** correo «[Seguridad Graneros] Alerta técnica {estado}» con el estado y los conteos; el detalle queda en «Salud del sistema». Lo vigilan, entre otras: el tiempo real, la cola de avisos, los móviles en turno sin reportar, la API de terreno, el transcriptor, la visión y el simulacro del respaldo.
- **Quién:** Administrador.

*Literales: `routes/console.php:357-380` (`health:check` y `alertas-tecnicas:avisar`, cada minuto); `app/Notifications/AlertaTecnica.php:33,40`; `app/Console/Commands/AvisarAlertasTecnicas.php:27`; `app/Providers/AppServiceProvider.php:1196-1240` (los nombres literales de las revisiones).*

### AUT-18 · Avisar que no se hizo el respaldo
- **Qué es:** aparte del simulacro, el sistema avisa cuando el respaldo nocturno no corrió o falló.
- **Pasos:** ninguno.
- **El sistema confirma:** correo de respaldo fallido o de respaldo que ya está viejo, revisado a las 08:30, dentro del horario de oficina.
- **Quién:** Administrador.

*Literales: `routes/console.php:58-63` (`backup:monitor`, 08:30), `:19-33` (limpieza 01:00 y respaldo 01:30); `config/backup.php:251-253`.*

### AUT-19 · Comprobar que el respaldo se pueda restaurar
- **Qué es:** una vez al mes, un simulacro abre el ZIP del respaldo más nuevo dentro del servidor y compara la base restaurada con la base viva.
- **Pasos:** ninguno; es una corrida programada del servidor.
- **El sistema confirma:** la revisión «Simulacro de restauración del respaldo» pasa a «ok», avisa o falla, y ese cambio genera el correo de alerta técnica.
- **Quién:** Administrador.

*Literales: `app/Support/Salud/SimulacroDeRespaldoCheck.php:23,30-31,65-77`; `app/Providers/AppServiceProvider.php:1239`; `app/Console/Commands/RegistrarSimulacroDeRespaldo.php:23-27`; `docs/RESPALDOS.md:21-22,140`.*

### AUT-20 · Podar los teléfonos de terreno sin uso
- **Qué es:** de noche, el sistema borra la fila de los teléfonos que no se usan desde hace mucho, para que no se guarde el rastro de acceso de cada aparato indefinidamente.
- **Pasos:** ninguno.
- **El sistema confirma:** la fila del teléfono desaparece del registro del usuario. Un teléfono revocado nunca se borra: es lo que le impide volver a entrar.
- **Quién:** Administrador.

*Literales: `routes/console.php:201-206` (00:55, `terreno:purgar-telefonos`); `app/Console/Commands/PurgarTelefonosDeTerreno.php:16-42,49`; `routes/console.php:139-144` (purga de tokens, 7 días).*
**Advertencia para el redactor:** este CAS **nace apagado** (no hay plazo definido por defecto, `PurgarTelefonosDeTerreno.php:23-25,48-49`), igual que `lecturas:purgar` y el resto de purgas de plazo. Si se redacta, hay que decirlo.

---

## 4. Tabla NO VERIFICADO

| CAS | Motivo |
|---|---|
| TEL-01 | La franja de llamada entrante (`BarraLlamadaEntrante`) no existe en `origin/develop`. `grep` de «BarraLlamadaEntrante\|Llamadas del 1511\|Registrar desde esta llamada\|transcribir_llamadas» sobre el árbol completo → 0 resultados. Vive en la rama `release3/telefonia-app` (no integrada). |
| TEL-02 | «Llamadas del 1511» no aparece en `resources/js/consola/components/sala/Tablero.tsx` ni en ningún archivo del árbol. No hay columna de llamadas. |
| TEL-03 | «Registrar desde esta llamada» no existe. Lo más parecido en `develop` es el **origen** del incidente registrado a mano: «Llamada telefónica» (`ModalDeRegistro.tsx:685`; `app/Enums/OrigenIncidente.php:29`), que es un campo del formulario, no una central de llamadas entrantes. |
| TEL-04 | No hay código de laboratorio de telefonía: `grep -rniE "asterisk\|ami/\|cdr\|sip\|anexo\|laboratorio"` en `app/`, `config/`, `routes/`, `resources/js` → 0 resultados funcionales. |
| TEL-05 | `transcribir_llamadas` no existe como interruptor en `config/features.php` (29 interruptores, ninguno de telefonía). `app/Services/Transcripcion/` es el cliente HTTP del ASR para el **audio grabado del incidente**, no de llamadas. |
| TEL-06 | No hay modelos ni migraciones de llamadas: `ls database/migrations/ \| grep -iE "llamad\|telefon\|conversacion\|cdr"` → vacío; `ls app/Models/ \| grep -iE "llamad\|telefon\|convers"` → vacío. La purga de llamadas a 180 días sí existe en la rama `release3/telefonia-app` (`telefonia:purgar-llamadas`), no en `develop`. |

**Dos lecturas que no pude hacer desde el árbol (no son CAS, pero conviene saberlo):**

1. **Etiqueta exacta del cierre de sesión del menú de usuario del panel (Filament 5).** El árbol no trae `vendor/`, así que no se puede leer la traducción que Filament usa para el ítem de logout. Lo que sí se verificó: el panel registra `->profile(isSimple: false)` (`app/Providers/Filament/AdminPanelProvider.php:256`) y el «Salir» propio vive en `/dashboard/perfil` (`resources/views/profile.blade.php:266`).
2. **Estado real de los interruptores en producción.** `config/features.php` sólo da el valor por defecto en archivo; el estado real está en la tabla `features` (Pennant). La foto del repo es la del 30-nov (`docs/PENDIENTE.md:61-99`): encendidos `aviso-por-proximidad`, `boton-de-emergencia`, `escalar-por-prioridad`, `exigir-telefono-identificado`, `geocerca-de-terreno`, `grabacion-de-terreno`, `iconos-de-vehiculos`, `incidentes-en-tiempo-real`, `ingreso-con-huella`, `medicion-de-terreno`, `metodo-fuerte-para-administradores`, `rastro-nativo-captura`, `rastro-nativo-de-terreno`, `segundo-factor-de-terreno`, `un-reportero-por-turno`; apagados `cierre-por-inactividad`, `consola-react`, `denuncia-en-react`, `difuminado-de-caras`, `dotacion-en-el-mapa`, `mapas-del-panel`, `patente-por-foto`, `pwa-del-vecino`, `sugerencia-de-mismo-hecho`, `tablero-de-gestion-ampliado`, `version-nueva-en-pantallas`; sin fila informada `eventos-de-camaras`, `modo-demostracion`, `texto-legal-del-correo`. **El catálogo dice que «al 30-nov `pwa-del-vecino` y `denuncia-en-react` figuran apagados» — correcto —, pero no menciona que `ingreso-con-huella` ya estaba ENCENDIDO ese mismo día.** Confirmar contra la base antes de grabar.

---

## 5. Lo que hay que corregir fuera del catálogo

1. **`docs/manual/roles/puesta-en-marcha-telefono.md:233`** dice «EN LÍNEA» y «0 · AL DÍA»; la app ya dice «En línea» y «Al día». El manual vigente no coincide con la app (mismo origen que INS-05).
2. **El texto legal de la Ley 21.719** en el pie y el marco: `resources/views/components/sitio/pie.blade.php:23` («se tratan según la Ley 21.719»), `resources/views/components/denuncia/marco.blade.php:170` y `resources/js/publico/components/denuncia/Marco.tsx:253` («de acuerdo con la Ley 21.719»). El manual usa la fórmula correcta («entra en vigencia el 15 de octubre de 2027», Ley 21.855), pero **el sitio público sigue con la redacción antigua**; ver `seguridad-manual/textos-ley-5dic.md`.
3. **`resources/views/vecino.blade.php`** (botón «Consulta tu aviso con el folio») parece huérfana: ninguna ruta lo sirve (la portada viva es `sitio.portada`). No usarla como fuente.
4. **PR #396** (minimización de la evidencia de cédula en la acreditación presencial ARCOP) **está fusionado en `develop` pero no en `main`**: el texto del CAS OPE-28 «RUN leído de la cédula» ya no es literal — ahora se guarda el **tipo de documento**, nunca el número, y la evidencia queda como «coincide con el documento registrado» (`app/Privacidad/MinimizadorDeEvidenciaDeCedula.php`, `app/Filament/Pages/AcreditarEdadArcop.php`, `CHANGELOG.md` «La acreditación presencial ya no guarda un hash reversible del RUN»). **Es el único cambio funcional que está en `develop` y aún no en `main`.**
5. **`docs/PENDIENTE.md:31-33`** avisa de un defecto conocido que el catálogo no menciona: `app/Filament/Resources/Incidentes/Pages/CreateIncidente.php` (el alta de incidentes desde el panel, OPE-18) **sólo emite `IncidenteCreado`**: no guarda operador ni bitácora. El catálogo dice que OPE-18 «aparece en la sala», lo que es cierto, pero no que el alta del panel no queda auditada.
6. **Las «solicitudes ARCOP» (OPE-28, SUP-08, JEF-08) no están en este repo**: el recurso es el compartido `Muni\Ui\Filament\Privacidad\SolicitudResource` del paquete `muni-ui`
   (`app/Filament/Widgets/SolicitudesArcopPorVencerWidget.php:12,18-22`), y el modelo `Solicitud` es de
   `muni-shared` (`Muni\Shared\Privacidad\Modelos\Solicitud`). En `seguridad-graneros` sólo está el widget de plazos
   (`SolicitudesArcopPorVencerWidget.php:84`: «Solicitudes ARCOP vencidas») y la pantalla «Acreditar edad (ARCOP)»
   (`app/Filament/Pages/AcreditarEdadArcop.php`). Los pasos exactos de «Tomar»/«Resolver»/«Rectificar»/«Suprimir» y los
   mensajes «Solicitud acogida.» / «Rectificación aplicada y solicitud acogida.» **no se pudieron verificar en este
   repo**: hay que leerlos en `laravel-muni-ui` / `laravel-muni-shared`.
7. **El «healthy» de AUT-08**: `bootstrap/app.php:52-58` desactiva la ruta humana de Spatie Health (`health: '/up'`)
   y sólo deja `/salud` como JSON para máquinas (`bootstrap/app.php:118-127`). La página Filament «Salud del sistema»
   es una lista propia de 12 revisiones (`app/Filament/Pages/SaludDelSistema.php:67-82`).

---

## 6. Cómo reproducir esta revisión

> **Alcance de la verificación.** Cada CAS se comprobó contra el código, no contra el catálogo: se buscó la
> funcionalidad y sus literales. Los literales citados en §2 son citas textuales del archivo y línea indicados; los
> CAS marcados VERIFICADO sin nota tienen al menos un literal confirmado. Donde el catálogo afirmaba un texto que no
> aparece en el código, el CAS pasó a OBSOLETO en vez de darse por bueno. Los CAS de la Parte H (panel) se verificaron
> por rutas y literales citados; el detalle de las solicitudes ARCOP no es verificable en este repo (ver §5.6) y
> quedó anotado como salvedad, no como verificado.

```bash
cd /home/cesar/Dev/muni/seguridad-graneros
git fetch origin
mkdir -p /tmp/seg-dev-readonly && git archive origin/develop | tar -x -C /tmp/seg-dev-readonly
# las búsquedas de este informe se hicieron sobre /tmp/seg-dev-readonly (solo lectura)
grep -rn "BarraLlamadaEntrante\|Llamadas del 1511\|transcribir_llamadas" /tmp/seg-dev-readonly   # 0 resultados
git rev-list --count origin/main..origin/develop   # 56
git rev-list --count origin/develop..origin/main   # 19 (todos merges: main trae develop)
```

Estado de GitHub al 5-dic-2026 (cuenta `muni-graneros`):
`gh pr view 407` → «Release 2: seguridad (Sala, consulta por código, terreno)», fusionado a `main` el 2026-12-04T10:41Z;
run «Imagen y despliegue» sobre `b433ff78` → `success`. PR #396 (cédula sin hash) fusionado a `develop`.
Última APK publicada: `v1.3.12` (2026-12-04).
