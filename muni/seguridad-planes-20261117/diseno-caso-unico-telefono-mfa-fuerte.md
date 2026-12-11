# Diseño: vista única del caso, vínculo teléfono–persona–turno y método fuerte para administradores

Fecha: 2026-11-17. Investigación de solo lectura; nada editado, commiteado ni desplegado.
**Alcance:** bloques A, B y C. El bloque D (ferias-api al paquete común) se eliminó por decisión del dueño:
`atencionvecino` y `ferias-api-graneros` quedan como están y C no los toca.

**Bases leídas.** Seguridad: worktree `/tmp/ai-worktrees/seguridad-integracion` (HEAD `8bb19b5d`), rutas relativas a él
(`S:`). Dispositivos: `origin/main` local `2675d40` (`D:`). Paquete: etiqueta `v1.25.2` de
`/home/cesar/Dev/muni/laravel-muni-mfa` (`P:`; el checkout está en `develop`, por eso se leyó con `git show v1.25.2:`).
**No verificado contra GitHub:** `gh api` se colgó; versiones adoptadas = `origin/main` LOCAL de cada repo.

Leyenda: **[V]** verificado leyendo el código · **[I]** inferido / propuesta.

## A. Vista única del caso (Seguridad)

### Estado real [V]
- **Reproducción** (consola React): `S:app/Http/Controllers/Consola/ReproduccionDeIncidenteController.php:25-37`,
  permiso `reproducir_incidente_cerrado` (`:27`), solo incidentes cerrados (`:29-33`).
  `S:app/Support/Consola/ArmadorDeReproduccion.php:30-64` junta la bitácora de `ArmadorDeFicha` y el rastro de
  `DatosDelMapa::recorridoDelIncidente()`, y audita cada apertura (`:97-109`, log `personas`, solo ids).
- **Lo que viaja es mínimo a propósito:** `S:app/Data/Consola/Sala/Mapa/FichaDeReproduccionData.php:19-29` deja fuera
  fotos, notas del vecino, antecedentes y coordenadas. La bitácora sale solo de `activity('despacho')` del incidente
  (`S:app/Support/Consola/ArmadorDeFicha.php:163-190`): no trae procedimientos, pasos, audio ni rondas.
- **Recorrido:** tope `MAXIMO_DE_PUNTOS = 1500` (`S:app/Support/Mapa/DatosDelMapa.php:45`, `:146-173`), marca
  `recorrido_truncado` y `rastro_purgado` (retención `despacho.rastro_dias` = 30, `S:config/despacho.php:252`).
- **Audio:** widget Livewire `S:app/Filament/Widgets/CronologiaDeAudio.php` (444 líneas), al pie de la ficha del
  incidente (`S:app/Filament/Resources/Incidentes/Pages/ViewIncidente.php:52-57`) y del procedimiento. Carga con
  `->with(['transcripcion','grabadoPor','turno.ocupantes'])` (`:133`) y decide permiso **por tramo** (`:103-110`,
  `:186`): `widget_cronologia_de_audio` = ver que existe; `escuchar_audio_de_terreno` o aparecer en la grabación =
  oír/leer; `descargar_…` y `retener_…` aparte (`S:app/Support/Permisos.php:39-52`).
- **Procedimientos:** relation managers de solo lectura en incidente y turno, con `view_any_procedimiento`
  (`…/Incidentes/RelationManagers/ProcedimientosDelMovilRelationManager.php:37-40`,
  `…/Turnos/RelationManagers/ProcedimientosRelationManager.php:34-37`). Pasos en `ProcedimientoPaso` (`cumplido_en`).
- **Turno:** el modelo ya tiene todas las relaciones: `rondas` (`S:app/Models/Turno.php:146`), `tramos` (`:160`),
  `incidentes` (`:170`), `panicosPedidos` (`:180`), `posiciones` (`:305`), `procedimientos` (`:317`),
  `verificaciones` (`:323`), checklist de salida (`:553`). Pánico queda en `activity('despacho')`
  (`S:app/Services/Despacho/RegistroDePanico.php:76-102`).
- **Enlace panel → consola:** «Reproducir en la consola» (`…/Incidentes/Pages/EditIncidente.php:121-130`), doble guarda.
- **PDF: no existe generador.** `barryvdh/laravel-dompdf ^3.1` está en `S:composer.json:17` pero ningún archivo de
  `app/` lo usa (búsqueda de `Pdf::`, `loadView`, `dompdf` sin resultados). Lo único exportable hoy es un CSV:
  `S:app/Http/Controllers/ExportarHistoricoController.php` (tope 400 días `:29`, audita en `exportaciones` `:60`).
- **Retenciones vigentes:** rastro 30 d; fotos 180 d (odómetro 365) `S:config/despacho.php:297-304`; audio 180 d,
  dictados 1 d `:329-332`; bitácora 365 d por `activitylog:clean` (`S:routes/console.php:138`); identidad del
  denunciante 180 d `:406`.

### Propuesta mínima [I]
**Un solo armador, dos superficies.** Clase nueva `App\Support\Caso\ArmadorDeCronologia` que devuelve
`CronologiaDelCasoData` (Data class; los tipos TS se generan, no se escriben): lista ordenada de `EventoDelCasoData
{ts, hora, clase, titulo, detalle?, autor?, ref?}` con `clase` ∈ apertura, checklist, ronda, posicion_resumida,
procedimiento, paso, foto, audio, panico, asignacion, estado, cierre. Dos entradas: `delIncidente()` y `delTurno()`.
- **Reutiliza, no recalcula:** bitácora de `ArmadorDeFicha::historial`, recorrido de `DatosDelMapa`, y la decisión por
  tramo de audio extraída de `CronologiaDeAudio::grabaciones()/tramo()` a un servicio compartido (hoy son métodos del
  widget; hay que sacarlos para no duplicar la regla de permisos — es el único refactor obligatorio).
- **Dónde vive:** (1) **consola React**, ampliando `ReproduccionDeIncidente.tsx` (269 líneas): la lista de hitos pasa
  a ser la cronología completa, sincronizada con el mapa que ya existe; (2) **panel Filament**: pestaña «Cronología»
  en `ViewIncidente` y `ViewTurno` como widget Livewire de solo lectura que pinta los mismos eventos. Recomendado
  empezar por (2) para turno + incidente (es donde se rinde cuentas y donde ya están audio y procedimientos) y dejar
  (1) como etapa posterior. Manda `blade-livewire-design` en el panel e `inertia-react-design` en la consola
  (virtualizar sobre ~200 filas con TanStack Virtual, `inertia-react-design/SKILL.md:124`).
- **Sin N+1:** una consulta por fuente, nunca por evento — `Activity` (`whereIn subject` incidente + procedimientos,
  logs `despacho`/`procedimientos`), procedimientos `with(['pasos.paso','fotos','tipo'])`, audio con el `with` actual,
  rondas, verificaciones, tramos de vehículo. **Posiciones resumidas en SQL** (un punto por ventana de N minutos con
  `GROUP BY`), no 1500 filas: en la cronología va «14:10–14:25 en ruta, 3,2 km», el detalle queda en el mapa.
  Test con `DB::enableQueryLog()` que fije el número de consultas con 1 y con 20 procedimientos.
- **Quién la ve — nada nuevo se expone:** entrar a la cronología exige lo que hoy exige la ficha (`view` del incidente
  o del turno). **Cada clase de evento se filtra con el permiso que hoy la protege**, en el servidor: procedimientos y
  pasos → `view_any_procedimiento`; audio → misma regla por tramo (sin permiso de escucha el evento dice «hay audio»
  sin texto); foto original → `ver_foto_original`, si no la difuminada; recorrido/posiciones →
  `reproducir_incidente_cerrado` (cerrado) o `ver_capas_del_mapa`; datos del reportante → **nunca** (igual que hoy).
  Lo que no se puede ver no viaja al navegador.
- **PDF «Informe del caso»:** primera pieza que usa dompdf. Vista Blade propia (sin Livewire), generada en **job en
  cola** y descargada por ruta firmada de vida corta. Permiso **nuevo y separado** `exportar_informe_del_caso` (solo
  jefatura, mismo criterio que `descargar_audio_de_terreno`: entregar copia ≠ mirar). Pide **motivo y destinatario**
  (como la descarga de audio, `CronologiaDeAudio.php:257-300`) y audita en `exportaciones`. Contenido = lo que el
  solicitante puede ver; transcripciones con la marca `Transcripcion::MARCA` (`CronologiaDeAudio.php:113-116`); sin
  audio incrustado ni datos del denunciante; pie con folio, quién lo emitió y huella SHA-256 del contenido.
- **Retención:** la vista **no crea almacén nuevo**: se arma al vuelo y cada parte desaparece con su purga (el evento
  queda como «rastro purgado», patrón de `ArmadorDeReproduccion.php:50-53`). El PDF **no se guarda** en el servidor
  (se genera, se entrega, se borra); lo que perdura es el registro de la entrega. Si el municipio quisiera archivarlo,
  es una decisión de retención nueva (decisión 2).

### Etapas y esfuerzo
1. Extraer la decisión de audio a servicio + `ArmadorDeCronologia` del incidente con tests de permisos — **M** (3–4 tareas).
2. Widget «Cronología» en `ViewIncidente`; luego `delTurno()` + `ViewTurno` — **M** (3 tareas).
3. PDF con permiso, motivo, cola y auditoría — **M** (3 tareas).
4. Consola React: cronología completa en la reproducción (flujo v0 con parada para mostrar) — **M/G** (3–4 tareas).

### Riesgos
- **Agregación = exposición nueva aunque cada dato ya sea visible.** Juntar todo en una pantalla facilita perfilar a
  un funcionario (Ley 21.719, proporcionalidad). Mitigar: un evento de auditoría por apertura (ya es el patrón) y
  ningún permiso «comodín» que abra todo.
- **IDOR:** el incidente/turno llega por route model binding; el riesgo real es un procedimiento o audio de **otro**
  expediente colándose por un `whereIn` mal acotado. Test explícito con dos incidentes.
- **Fuga por PDF:** el archivo sale del sistema y ya no se puede purgar. Por eso permiso aparte, motivo y registro.

### Pruebas
Pest: matriz rol × clase de evento (operador, supervisor, jefatura, patrullero); orden cronológico estable con
empates; evento «purgado»; número de consultas fijo; incidente abierto sin recorrido si falta el permiso; PDF: 403 sin
permiso, motivo obligatorio, auditoría, sin datos del denunciante. Playwright + capturas claro/oscuro, móvil, teclado.

---

## B. Vínculo teléfono–persona–turno

### Estado real [V]
- **Seguridad sigue a la persona.** `S:app/Http/Controllers/Api/TokenTerrenoController.php:49-58` valida
  `dispositivo` como texto libre (máx. 60); la app manda siempre `app-terreno` (docblock `:22-30`); un token vivo por
  nombre (`:106-108`), o sea uno por persona. El propio docblock reconoce que «revocar ese teléfono no se puede» y deja
  el filtro `--dispositivo` «para el día en que la app mande un identificador propio». No exige MFA (`:32-35`).
  El rechazo se audita sin correo ni nombre de dispositivo (`:141-149`).
- **Dispositivos no entrega ningún identificador a la app.** Canjear el código devuelve solo
  `{token, tipo, canal}` (`D:app/Http/Controllers/Catalogo/InscripcionController.php:44-48`). El token es opaco
  (64 hex, `D:app/Services/Catalogo/Inscripciones.php:89`), se guarda como HMAC (`D:app/Models/Dispositivo.php:69-72`).
- **El equipo no está ligado a una persona en Dispositivos:** `dispositivos` tiene `alias`, `tipo`
  (municipal/personal), `canal`, `inventario`, `modelo` (solo municipal), `dado_de_baja_en` (`Dispositivo.php:22-36`).
  El tipo lo fija el código que emite el administrador (`Inscripciones.php:17-19`); el personal exige consentimiento
  versionado (`:82-87`).
- **Baja:** `AutenticarDispositivo` responde 410 `{baja:true}` (`D:app/Http/Middleware/AutenticarDispositivo.php:38-40`).
- **La app** guarda el token del catálogo en el Keystore, es «del aparato, no de la persona» y `salir()` no lo borra
  (`S:resources/app-terreno/catalogo.ts:12-14`); el token de terreno nunca va al catálogo (`:20-21`).
- **No todos los teléfonos están inscritos:** existe un canal autónomo de actualización justamente para el teléfono
  no inscrito (`S:app/Http/Controllers/Api/VersionTerrenoController.php:15`, `S:config/despacho.php:110-120`).

### Opciones para presentar el equipo [I]
| Opción | Cómo | Veredicto |
|---|---|---|
| Secreto por equipo | La app manda su token del catálogo a Seguridad | **No**: la credencial de un sistema viajaría a otro; rompe la regla de `catalogo.ts:20-21` |
| Servidor a servidor | Seguridad pregunta a Dispositivos por cada ingreso | Exige que Seguridad reciba algo del equipo y acopla el ingreso a que Dispositivos esté arriba |
| **Atestación firmada** | Dispositivos firma un comprobante corto; Seguridad lo verifica con la clave pública | **Recomendada**: sin secretos compartidos, sin llamada entre servidores |

### Propuesta mínima [I]
- **Dispositivos (emite):** columna `dispositivos.identificador_publico` (UUID; el `id` autoincremental no se expone)
  y endpoint `POST /catalogo/v1/atestacion` tras `AutenticarDispositivo` + throttle. Recibe `audiencia` y devuelve un
  comprobante firmado **Ed25519** (sodium, sin dependencia nueva) con `{equipo, tipo, alias (solo municipal),
  audiencia, jti, emitido_en, vence_en ≤ 5 min}`. La clave privada vive solo en Dispositivos (secreto del despliegue);
  la pública se publica en una ruta y Seguridad la fija por configuración (admite dos claves para rotar).
- **App de terreno:** antes de pedir el token de terreno solicita la atestación con su token del catálogo y la adjunta
  al ingreso. Sin inscripción o sin red hacia Dispositivos, ingresa sin atestación.
- **Seguridad (verifica y guarda):** `TokenTerrenoController` acepta `atestacion` opcional; verifica firma, audiencia,
  vigencia y `jti` no repetido (caché). Tabla nueva `sesiones_de_terreno` {`personal_access_token_id`, `user_id`,
  `equipo` (UUID, nullable), `tipo`, `estado`: atestado | sin_atestar | rechazado, `atestado_en`}. Al abrir turno se
  copia el equipo a `turno_ocupantes` (foto del momento: cada ocupante trae su teléfono). El nombre del token pasa a
  `terreno:<uuid>` para que `terreno:revocar-tokens --dispositivo` por fin signifique algo.
- **Baja en caliente:** el equipo dado de baja deja de obtener atestación (410) en el siguiente ingreso. Para cortar
  una sesión ya abierta, etapa posterior: re-atestar al abrir turno; un aviso de baja firmado Dispositivos → Seguridad
  es opcional y es el único punto que acoplaría los repos.
- **Panel:** columna «Equipo» en la ficha del turno (alias + estado); filtro «turnos desde equipo no inscrito»;
  aviso al supervisor cuando alguien entra sin atestar o con atestación rechazada; el evento va a `activity('terreno')`.
- **Política:** **solo avisar** al principio (la flota no está toda inscrita; bloquear hoy dejaría patrulleros fuera
  de turno). Interruptor en `InterruptoresDelSistema` para pasar a **bloquear** cuando el 100 % esté inscrito, con
  salida de emergencia documentada (decisión 3).
- **Acoplamiento:** el único contrato es el formato del comprobante + la clave pública. Ningún repo importa código
  del otro; si Dispositivos cae, Seguridad sigue operando en modo «sin atestar».

### Etapas y esfuerzo
1. Dispositivos: UUID + endpoint de atestación + clave + tests — **M** (3 tareas; requiere migración y secreto nuevo:
   recordar que en Dispositivos un cambio de secretos exige recrear app y worker).
2. Seguridad: verificación, `sesiones_de_terreno`, copia al turno, auditoría — **M** (4 tareas, zona sensible: auth).
3. App de terreno: pedir y adjuntar atestación; versión nueva del APK y versión mínima — **M** (2–3 tareas).
4. Panel: columna, filtro, aviso — **C** (2 tareas). 5. Interruptor de bloqueo — **C** (1–2 tareas).

### Riesgos
- **No es atestación de hardware.** Quien extraiga el token del catálogo de un teléfono rooteado puede pedir
  comprobantes desde otro aparato. Sube mucho el costo frente a hoy (texto libre), no lo hace imposible; Play
  Integrity queda fuera de alcance.
- **Repetición / reenvío:** comprobante de ≤ 5 min, audiencia fija y `jti` de un solo uso. Sin `jti`, un comprobante
  interceptado serviría para otra cuenta dentro de la ventana.
- **Autorización:** la atestación identifica el equipo, **no** autentica a la persona; nunca debe relajar la
  contraseña ni convertirse en factor único. El endpoint de ingreso debe responder igual con atestación buena, mala o
  ausente en modo aviso (no crear un oráculo nuevo, criterio de `TokenTerrenoController.php:68-76`).
- **Ley 21.719:** equipo + persona + turno es un dato personal nuevo (qué teléfono usa cada funcionario; el docblock
  `:132-139` lo evita hoy a propósito). Para teléfonos **personales** el consentimiento vigente cubre el catálogo, no
  este uso: o se guarda solo «personal, inscrito» sin identificador, o se versiona el texto de consentimiento
  (decisión 4). Retención propuesta: la del turno; no guardar modelo ni IP.

### Pruebas
Dispositivos: firma verificable con la pública, 401 sin token, 410 dado de baja, personal sin alias, throttle.
Seguridad: firma inválida, vencida, audiencia ajena, `jti` repetido, clave rotada, sin atestación → sesión
«sin_atestar» y aviso; misma respuesta HTTP en los tres casos; copia al turno; IDOR en el filtro del panel.
App: vitest del flujo con y sin inscripción; E2E `e2e/tests/terreno-catalogo.spec.ts` ampliado.

---

## C. Método fuerte obligatorio para administradores (paquete común)

### Estado real [V]
- **El contrato ya recibe a la cuenta:** `P:src/Contratos/PoliticaDeMfa.php:12-14` (`metodosPermitidos($usuario)`,
  `metodoMinimo($usuario)`). La implementación por omisión ignora al usuario y lee la configuración global
  (`P:src/Support/PoliticaMfa.php:12-24`); se registra con `bind` (`P:src/MuniMfaServiceProvider.php:66`), así que un
  sistema puede reemplazarla. Config: `metodos_permitidos` y `metodo_minimo => null` (`P:config/muni-mfa.php:38-40`).
- **Fuerzas:** correo 1, autenticador 2, passkey 3 (`P:src/Metodos/*.php`); los códigos de recuperación heredan la del
  método fuerte registrado (`P:src/Metodos/Recuperacion.php:80-91`).
- **`metodo_minimo` filtra, no acompaña:** `SelectorDeMetodos::disponibles()` descarta lo que no llega al mínimo
  (`P:src/Support/SelectorDeMetodos.php:33-55`). **Con mínimo `totp`, una cuenta que solo tiene correo queda sin
  ningún método**: la pantalla cae a `email` (`P:src/Livewire/VerificarMfa.php:140`) y `verificar()` responde «El
  método MFA seleccionado no está permitido» (`:307-313`). Y no puede inscribir uno fuerte, porque esas rutas exigen
  sesión ya verificada (`P:src/Http/Middleware/ExigirMfaVerificado.php`). **Encender `metodo_minimo` hoy = dejar
  fuera a todo administrador sin passkey ni autenticador.**
- **Quitar métodos ya respeta la política** bajo cerrojo (`SelectorDeMetodos.php:85-110`, `:133-150`).
- **Pantalla de respaldo:** se ofrece una sola vez, solo a cuentas nuevas (`mfa_respaldo_ofrecido_en` nulo) y es
  descartable (`P:src/Support/OfertaDeRespaldo.php:42-67`, desvío en `VerificarMfa.php:644-646`). No hay gracia,
  aviso recurrente ni bloqueo.
- **Rescate:** `panel:codigo-de-rescate {correo} {--force}` rota contraseña, corta sesiones y emite un código que se
  ingresa por el método `email` (`P:src/Console/CodigoDeRescate.php:43-46`, `VerificarMfa.php:378`, `:461`). Como la
  comprobación de método va antes (`:307`), **con mínimo fuerte el código de rescate tampoco entra**. Existe un
  borrador de plan «el rescate quita los métodos (1.26.0)» en
  `/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/borradores/plan-mfa-rescate-quita-metodos.md`
  que aborda eso; su estado de construcción no se verificó.
- **Adopción (origin/main local):** paginaweb, discapacidad, dispositivos, rrhh y control-acceso requieren `^1.24` y
  tienen bloqueada **v1.25.0**; ninguno define `metodo_minimo` ni una política propia. Seguridad: el paquete está
  solo en el worktree de integración (`^1.25.2`, `S:composer.json:30`; `metodo_minimo => null`,
  `eximir_tokens_personales => true`, `S:config/muni-mfa.php:43`, `:220`), no en `main`.
- **Nombres de rol no uniformes:** los cinco usan `super_admin` y además `admin` (paginaweb, dispositivos, rrhh,
  control-acceso) o `administrador` (discapacidad; Seguridad `Roles::ADMINISTRADOR`, `S:app/Support/Roles.php:22`).

### Propuesta mínima [I] — versión 1.27.0 del paquete (la 1.26.0 está reservada al rescate)
1. **Política por rol en el paquete:** clave nueva `muni-mfa.metodo_fuerte_obligatorio = ['roles' => [],
   'gracia_dias' => 14]` y `PoliticaMfa` consulta `hasAnyRole` si el modelo lo ofrece. Lista vacía = comportamiento
   actual (retrocompatible). Cada sistema declara sus nombres de rol; no se asume uno común.
2. **Mínimo solo cuando ya se cumple:** para una cuenta alcanzada, `metodoMinimo()` devuelve `totp` **solo si ya
   tiene** passkey o autenticador (`tieneMetodoFuerte`, `SelectorDeMetodos.php:157-166`). Efecto real de seguridad:
   desde que inscribe un método fuerte, el correo deja de aceptarse para esa cuenta y ya no puede quitárselo.
3. **Gracia con aviso:** columna publicable `users.mfa_fuerte_exigido_desde` (se escribe la primera vez que la
   política alcanza a la cuenta: la gracia corre por cuenta, también para quien asciende a administrador después).
   Durante la gracia, tras verificar por correo se desvía a la pantalla de métodos con aviso en texto «te quedan N
   días» y «Continuar» habilitado (reutiliza el desvío de `OfertaDeRespaldo`), más un aviso persistente en el panel.
4. **Tras la gracia — inscripción obligada, no puerta cerrada:** el correo sigue sirviendo solo para llegar a la
   pantalla de métodos; `ExigirSegundoFactor` devuelve ahí toda otra ruta hasta que exista un método fuerte.
   Alternativa estricta: bloqueo total y rescate por consola para cada caso (decisión 5).
5. **Pérdida del dispositivo:** (a) códigos de recuperación, que siguen valiendo porque heredan la fuerza; la
   pantalla debe exigir generarlos al inscribir el método fuerte; (b) segundo método fuerte recomendado (passkey +
   autenticador); (c) `panel:codigo-de-rescate`, que depende de la 1.26.0 para quitar los métodos y dejar a la cuenta
   de nuevo en inscripción obligada. **Orden forzoso: 1.26.0 antes que 1.27.0.**
6. **Auditoría** (`mfa.fuerte_exigido`, `…_en_gracia`, `…_inscrito`) y **comando** `panel:mfa-fuerte-pendientes`
   (cuentas alcanzadas sin método fuerte) para saber a quién avisar antes de encender.

### Adopción por sistema [I]
| Sistema | Hoy (local) | Roles a declarar | Notas |
|---|---|---|---|
| paginaweb | 1.25.0 | `super_admin`, `admin` | Confirmar qué es `administrador` (1 mención) |
| discapacidad | 1.25.0 | `super_admin`, `administrador` | Datos sensibles: candidato a gracia corta |
| dispositivos | 1.25.0 | `super_admin`, `admin` | Cambio de secretos/config exige recrear app y worker |
| rrhh | 1.25.0 | `super_admin`, `admin` | Memoria: «imagen sin instalar»; verificar estado real antes |
| control-acceso | 1.25.0 | `super_admin`, `admin` | Memoria: PR #142 en espera |
| seguridad | sin paquete en `main` | `administrador` (+ `super_admin` si existe) | Depende de fusionar la rama de MFA; la app de terreno no se afecta (tokens eximidos) |

Por sistema: subir a `^1.27`, publicar la migración de la columna, declarar roles y gracia, ejecutar el comando de
pendientes, avisar a los administradores y recién entonces desplegar. `APLICAR_MIGRACIONES` está en `false` en los
repos municipales: hay que encenderla en ese despliegue. Un despliegue a la vez; merge a `main` con `AUTORIZAR_MAIN=1`.

### Etapas y esfuerzo
1. Paquete 1.26.0 (rescate) — ya planificado, prerrequisito. 2. Paquete 1.27.0: política por rol, gracia, inscripción
obligada, comando, pantallas (a11y, claro/oscuro) — **M/G** (5–6 tareas, zona sensible). 3. Adopción piloto en un
sistema de bajo riesgo (dispositivos o paginaweb) — **C** (2 tareas). 4. Resto de sistemas — **C** cada uno.

### Riesgos
- **Dejar fuera a todos los administradores** de un sistema a la vez (si se enciende sin gracia o sin el punto 2).
  Mitigar: piloto, comando de pendientes, y que al menos dos administradores tengan método fuerte antes del corte.
- **Inscripción obligada por correo:** quien tenga contraseña + buzón podría inscribir su propia passkey en una
  cuenta que aún no tiene método fuerte. No es peor que hoy (ya entra con correo), pero la ventana debe cerrarse
  rápido: de ahí la gracia corta y el aviso por correo al titular cada vez que se inscribe un método.
- **Ley 21.719:** sin datos nuevos salvo una fecha por cuenta; el comando lista correos de funcionarios → solo consola.

### Pruebas
Paquete: lista vacía = idéntico a 1.25.2; admin solo-correo en gracia entra y ve aviso; vencida la gracia toda ruta
va a métodos y no puede salir de ahí salvo cerrar sesión; al inscribir, el correo desaparece de `disponibles()` y no
se puede quitar el último método fuerte; no-admin sin cambios; rescate (con 1.26.0) devuelve a inscripción obligada;
códigos de recuperación válidos con mínimo activo; token personal eximido sigue eximido. En cada sistema: test de
arranque que falle si la lista de roles nombra un rol inexistente, y capturas de la pantalla nueva.

---

## Orden recomendado
1. **C-paquete:** 1.26.0 (rescate) → 1.27.0 (método fuerte). Es lo más barato y lo que más reduce riesgo real.
2. **C-adopción:** piloto en un sistema, luego el resto de uno en uno; Seguridad cuando su rama de MFA llegue a `main`.
3. **A etapas 1–2:** cronología en el panel (incidente, luego turno). No depende de nada externo.
4. **B etapas 1–4** en modo aviso: Dispositivos → Seguridad → app → panel. Toca tres piezas y una versión de APK.
5. **A etapa 3 (PDF)** y **A etapa 4 (consola React)**; la cronología puede sumar «equipo usado» cuando B exista.
6. **B etapa 5 (bloqueo)** solo con la flota completa inscrita.

## Decisiones del dueño
1. **¿Dónde vive primero la cronología?** (a) panel Filament, (b) consola React, (c) ambas a la vez.
   **Recomiendo (a)** y la consola después: en el panel ya están audio, procedimientos y la rendición de cuentas.
2. **¿El informe PDF se archiva?** (a) no, se genera y solo queda el registro de la entrega; (b) se guarda con plazo.
   **Recomiendo (a)**: no crea una copia que escape a las purgas; (b) exige fijar un plazo con Jurídica.
3. **Equipo no inscrito o dado de baja:** (a) solo avisar, (b) bloquear ya, (c) avisar ahora y bloquear con la flota
   completa. **Recomiendo (c)**.
4. **Teléfonos personales:** (a) registrar su identificador igual que los municipales, actualizando el texto de
   consentimiento; (b) registrar solo «personal inscrito» sin identificador; (c) no permitir personales en terreno.
   **Recomiendo (b)** hasta que Jurídica revise el texto.
5. **Administrador sin método fuerte al vencer la gracia:** (a) inscripción obligada (entra por correo solo a
   inscribir), (b) bloqueo total y rescate por consola. **Recomiendo (a)** con gracia de 14 días.
6. **Alcance de roles y plazo:** (a) solo `super_admin`, (b) `super_admin` + administrador de cada sistema, (c) además
   jefaturas/supervisores con acceso a datos sensibles. **Recomiendo (b)** ahora y evaluar (c) tras el piloto.

## Qué no se verificó
Estado en GitHub (PR, etiquetas, `main` remoto; `gh` no respondió) · si la 1.26.0 del rescate está construida · cuántos
administradores carecen hoy de método fuerte (no se consultó producción) · políticas `view` por instancia de incidente,
turno y procedimiento (se asumieron las de Shield) · no se ejecutó ningún test ni se levantó ningún servicio.
