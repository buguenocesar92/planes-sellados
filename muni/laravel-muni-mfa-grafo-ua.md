# laravel-muni-mfa v1.25.1 — grafo de Understand-Anything y lectura de arquitectura

Fecha: 2026-11-16 · Commit analizado: `5d1cd87` (tag `v1.25.1`) · Copia: `/tmp/ai-worktrees/laravel-muni-mfa-ua-v1251`
Rutas `archivo:línea` relativas a esa copia. Nada se envió a servicios externos; sin commit, push ni PR.

## 1. Dónde quedó el grafo y cómo abrir el panel

- Grafo: `/tmp/ai-worktrees/laravel-muni-mfa-ua-v1251/.ua/knowledge-graph.json` (más `meta.json`, `fingerprints.json`,
  `config.json` con `outputLanguage: es`). `.ua/` queda sin seguimiento en git; es lo único creado en la copia.
- Contenido: 331 nodos (162 archivos, 56 clases, 84 métodos, 7 endpoints, 5 tablas/columnas, 9 documentos, 5 config,
  3 pipelines), 726 aristas, 11 capas, recorrido guiado de 14 pasos. 179 archivos analizados.
- Validación: validador en línea de la skill sin `issues` (11 avisos de nodos huérfanos: tests y migraciones de
  fixtures sin imports) y `validateGraph` del núcleo (`packages/core/dist/schema.js`) con `success: true`.
- Abrir el panel (visor local ya compilado, sin instalar ni descargar nada; probado: sirve el grafo y exige token):
  `node /home/cesar/Dev/tools/understand-anything/understand-anything-plugin/packages/viewer/bin/viewer.mjs /tmp/ai-worktrees/laravel-muni-mfa-ua-v1251 --port 5199`
  Imprime `Dashboard URL: http://127.0.0.1:5199/?token=…`; abrir esa URL completa (por reenvío de puertos de VS Code
  si es desde otro equipo). No usar `/understand-dashboard` tal cual: su vía rápida descarga un tarball de GitHub.
- Cómo se generó: la skill `understand` no está cargada en esta sesión, así que se siguió su `SKILL.md` a mano. Los
  pasos deterministas corrieron con los scripts del plugin (scan, import map, lotes, extracción tree-sitter, merge,
  normalización del tour, fingerprints). El análisis semántico (resúmenes, aristas `calls`/`implements`, capas,
  recorrido) lo escribí yo leyendo el código, sin subagentes.
- Límites: `/tmp` es volátil (copiar `.ua/` si se quiere conservar). No se generaron `code-lessons.json` (el panel de
  lecciones no aparece) ni corrió el revisor LLM de la fase 3. Los 81 tests tienen resumen mecánico (títulos de sus
  casos) y sin nodos por método. Las aristas `tested_by` (136) salen de los imports de cada test, no de cobertura real.

## 2. Los cuatro factores

Contrato común `MetodoMfa` (`src/Contratos/MetodoMfa.php:9-25`): `id, fuerza, etiqueta, registrado, verificar,
registrar, quitar`. Los cuatro se instancian en `src/MuniMfaServiceProvider.php:67-73` y se listan en `:92-97`.

| Factor | Clase (id, fuerza) | Contratos | Almacenamiento / migración | UI y rutas |
|---|---|---|---|---|
| Correo | `src/Metodos/Email.php:12` (`email`, 1 en `:19-22`) | `MetodoMfa` | `users.two_factor_code` + `two_factor_expires_at` (ya existen en los sistemas; HMAC en `src/Support/CodigoPendiente.php:135-163`); purga publicable `database/migrations/purgar_los_codigos_mfa_en_claro.php.stub` | `VerificarMfa` (`src/Livewire/VerificarMfa.php:43`), `GET /verificar-mfa` (`routes/web.php:18-20`); correo `src/Notifications/CodigoDeAcceso.php:26`, canal fijo `['mail']` en `:35-38` |
| TOTP | `src/Metodos/Totp.php:15` (`totp`, 2 en `:24-27`) | `MetodoMfa` | `users.app_authentication_secret` (`database/migrations/agregar_totp_a_users.php.stub:11-13`); el `User` implementa `HasAppAuthentication` de Filament | Alta/baja en `MetodosDeVerificacion` (`src/Livewire/MetodosDeVerificacion.php:151-256`, `:268-291`), `GET /mfa/metodos` (`routes/web.php:41-43`); desafío en `VerificarMfa` |
| Passkey | `src/Metodos/Passkey.php:20` (`passkey`, 3 en `:43-46`) | `MetodoMfa` + `MetodoMfaConDesafio` (`src/Contratos/MetodoMfaConDesafio.php:19-23`) | tabla `passkeys` (`database/migrations/crear_passkeys.php.stub:11-21`); `User` con `HasPasskeys` de Spatie; opciones en sesión (`Passkey.php:23-36`) | `src/Http/Controllers/PasskeyMfaController.php:28,33,44,89`; rutas `routes/web.php:30-37` (desafío) y `:51-56` (registro); JS `resources/js/muni-mfa-passkeys.js`; acciones WebAuthn en `src/Metodos/Passkey/` |
| Recuperación | `src/Metodos/Recuperacion.php:32` (`recuperacion`, 0 fija en `:51-54`; real en `fuerzaPara` `:80-91`) | `MetodoMfa` + `MetodoMfaDeUltimoRecurso` (`src/Contratos/MetodoMfaDeUltimoRecurso.php:20-28`) | tabla `mfa_recovery_codes` (`database/migrations/crear_codigos_mfa_recuperacion.php.stub:11-18`); lógica en `src/Support/CodigosDeRecuperacion.php:15-74` | Emisión en `MetodosDeVerificacion::regenerarCodigos` (`:326-372`) y al dar de alta el primer método fuerte; campo propio en `resources/views/verificar-mfa.blade.php:158` |

Filament: el paquete no trae páginas ni recursos de Filament. Usa `AppAuthentication` (TOTP y QR), las URLs de
login/salida del panel, y espera que el sistema ponga el alias `mfa` en el `authMiddleware` del panel. El proveedor
registra los componentes Livewire (`MuniMfaServiceProvider.php:153-154`), los alias `mfa` y `mfa.verificado`
(`:156-157`), el middleware persistente de Livewire (`:163`) y agrega `mfa` al grupo `filament.actions` (`:172`).
Las migraciones son publicables, nunca se cargan solas (`:261-272`).

## 3. Flujo de verificación y de registro

**Verificación**
1. `ExigirSegundoFactor::handle` (`src/Http/Middleware/ExigirSegundoFactor.php:49-95`) cierra sesiones revocadas,
   aplica interruptor y exenciones, y si falta `MarcaDeVerificacion::estaVerificada()` (`:82`) redirige a `mfa.verify`.
2. `VerificarMfa::mount` (`src/Livewire/VerificarMfa.php:113-151`) pide `SelectorDeMetodos::primero()` (`:140`).
   Solo si el método es `email` prepara y envía el código (`:146-150` → `prepararCorreo` `:190-221` →
   `generarYEnviarCodigo` `:553-624`, con `Notification::send` en `:567`).
3. `SelectorDeMetodos::disponibles` (`src/Support/SelectorDeMetodos.php:33-55`) filtra por política
   (`PoliticaDeMfa` → `src/Support/PoliticaMfa.php:12-24`, que lee `metodos_permitidos` y `metodo_minimo`), por
   `registrado()` y por fuerza; ordena del más fuerte al de último recurso. `elegir` (`:173-182`) valida el intento.
4. `VerificarMfa::verificar` (`:296-475`) se bifurca en `:318`:
   - no `email` → `DesafioMfa::verificar` (`src/Support/DesafioMfa.php:38-108`): tope por minuto, tope diario
     compartido, `$metodo->verificar()`, `session()->regenerate()`, `MarcaDeVerificacion::marcar()` y auditoría.
     La passkey llega también por `PasskeyMfaController::verificar` (`:89-118`), mismo `DesafioMfa`.
   - `email` → lógica propia en el componente (`:338-475`): mismos topes más `fallos_por_codigo` y rescate, sobre
     `CodigoPendiente::comprobar` (`src/Support/CodigoPendiente.php:222-236`).
5. `redirectAfterVerification` (`:636-654`): si `OfertaDeRespaldo::corresponde` (`src/Support/OfertaDeRespaldo.php:42-67`)
   guarda el destino en sesión, marca la oferta (`:74-92`) y va a `mfa.respaldo`; si no, a `destino()` (`:660-698`).

**Registro y baja**
1. `/mfa/metodos` y `/mfa/respaldo` cargan `MetodosDeVerificacion` con `mfa.verificado` (`routes/web.php:41-50`); el
   componente lo vuelve a exigir en cada actualización (`src/Livewire/MetodosDeVerificacion.php:103-106`).
2. Alta de TOTP (`confirmarTotp` `:178-256`) y de passkey (`PasskeyMfaController::registrar` `:44-87`): bajo
   `CerrojoDeCuenta::ejecutar` (`src/Support/CerrojoDeCuenta.php:47-57`, llave `mfa-cuenta:{id}`, cuenta recién leída)
   registran y, si es el primer método fuerte, emiten los códigos de recuperación.
3. Baja: `Totp::quitar` (`src/Metodos/Totp.php:69-86`) y `Passkey::quitar` (`src/Metodos/Passkey.php:187-217`) pasan por
   `SelectorDeMetodos::quitar` (`:133-150`), que evalúa `seguiriaCumpliendoSin` (`:85-111`) dentro del cerrojo y
   lanza `BajaDeMetodoRechazada` si la cuenta quedaría bajo el mínimo.
4. Modo bienvenida: `continuar()` (`MetodosDeVerificacion.php:121-126`) saca el destino de la sesión y lo valida con
   `OfertaDeRespaldo::destinoSeguro` (`OfertaDeRespaldo.php:101-130`).

## 4. Acoplamientos que dificultan canales nuevos y dispositivos de confianza

**Canales nuevos (Telegram, WhatsApp)**
1. **El contrato no modela el envío.** `MetodoMfa` no tiene un paso «emitir/enviar desafío»; `MetodoMfaConDesafio`
   solo descarta. Todo el ciclo del código enviado (generar, enviar, reenviar, topes de envío, restaurar si falla la
   cola) vive en `VerificarMfa` condicionado al literal `'email'` (`:146`, `:167`, `:178`, `:318`, `:338-475`) y a
   `CodigoDeAcceso` con canal `['mail']`. Un canal nuevo caería en `DesafioMfa` sin nadie que le envíe el código.
2. **Un solo código pendiente por cuenta.** `CodigoPendiente` escribe en `users.two_factor_code` y
   `two_factor_expires_at` (`:150-153`) y sus llaves de caché y topes son por cuenta, no por canal. Dos canales
   con código enviado se pisarían, y el rescate (`generarDeRescate` `:89-97`) usa ese mismo espacio.
3. **Lista de métodos cerrada.** El selector recibe un arreglo fijo en el proveedor (`MuniMfaServiceProvider.php:92-97`),
   sin registro, etiqueta de contenedor ni configuración. `metodos_permitidos` solo filtra ids ya conocidos, y un id
   desconocido como mínimo vale `PHP_INT_MAX` (`SelectorDeMetodos.php:184-197`).
4. **Qué es «fuerte» está repetido a mano.** `FUERTES = ['passkey','totp']` (`SelectorDeMetodos.php:18`), el
   constructor y `fuerzaPara` de `Recuperacion` (`:37-40`, `:80-91`), `MetodosDeVerificacion::tieneMetodoFuerte`
   (`:482-485`), `PasskeyMfaController.php:57` y `OfertaDeRespaldo.php:54`. La fuerza es un entero fijo por clase
   (1, 2, 3): habría que decidir dónde cae un canal de mensajería y tocar esos cinco puntos.
5. **La interfaz ramifica por id.** `resources/views/verificar-mfa.blade.php:17-25`, `:93`, `:158`, `:280`, `:301` y las
   secciones fijas de `metodos-de-verificacion.blade.php` (`:75`, `:186`, `:257`). `MetodosDeVerificacion` no tiene un
   alta genérica: cada método trae sus acciones, su estado en sesión y sus mensajes. Vincular un chat (alta en dos
   pasos, dato de contacto nuevo) exige sección, tabla o columna y auditoría propias.
6. **`registrado()` del correo es «la cuenta tiene email»** (`Email.php:29-32`); un canal por teléfono o chat necesita
   un dato verificado que hoy no existe en el modelo ni en las migraciones.

**Dispositivos de confianza**
7. **La verificación es una marca de sesión.** `MarcaDeVerificacion` (`src/Support/MarcaDeVerificacion.php:19-37`)
   guarda el id de la cuenta en `auth.two_factor_verified` y es lo único que consultan `ExigirSegundoFactor.php:82`,
   `ExigirMfaVerificado.php:26`, `VerificarMfa.php:134` y `MetodosDeVerificacion.php:105`. No hay cookie, tabla ni
   concepto de dispositivo: un dispositivo de confianza obliga a un segundo origen de verdad en esos cuatro puntos.
8. **`mfa.verificado` protege el alta de métodos** con esa misma marca. Si un dispositivo recordado la satisface,
   quien tenga la contraseña y ese navegador puede registrar una passkey propia: hay que distinguir «verificado
   ahora» de «dispositivo recordado».
9. **La revocación solo conoce sesiones.** El rescate corta por `users.sesiones_validas_desde`
   (`src/Http/Middleware/CerrarSesionesRevocadas.php:76-96`, `src/Support/RescateDeCuenta.php:58-95`); los dispositivos
   recordados tendrían que invalidarse ahí, al cambiar la contraseña y al quitar un método, y hoy no hay gancho.
10. **El ingreso por «recordarme» ya se trata como no confiable** (`MuniMfaServiceProvider.php:195-203`): la regla
    actual va en sentido contrario a recordar un dispositivo, así que es una decisión de política, no solo de código.

Riesgos a decidir antes de diseñar: Telegram y WhatsApp sacan el código por un tercero y agregan un dato personal
(teléfono o chat id) que requiere base de licitud y minimización bajo la Ley 21.719; su fuerza no debería superar
la del correo. Un dispositivo de confianza rebaja el segundo factor a posesión de una cookie: necesita vencimiento,
listado y revocación por la persona, y exclusión explícita de las rutas de registro de métodos.
