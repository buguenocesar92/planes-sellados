# seguridad-graneros: runbook de la APK 1.3.10 (versionCode 10310)

25-nov-2026 ~20:45 -03. Preparado en solo lectura sobre los repos; la única escritura fue un worktree desechable
(`/tmp/ai-worktrees/seguridad-apk-1310-build`, desacoplado en `1ff2f482`) para un build de prueba sin firmar.
**No se publicó, no se etiquetó, no se hizo push.** Decisión 3 de César (25-nov): la APK 1.3.10 va a producción con los
interruptores apagados; él prueba el jueves 26-nov en un teléfono real antes de encender.

## 0. Lo que hay que saber antes (hallazgos que cambian decisiones)

1. **Nunca se publicaron la 1.3.8 ni la 1.3.9.** El último tag y la última release es **v1.3.7** (19-nov, `gh release list`).
   La 1.3.10 salta de 1.3.7 a todo lo acumulado: 132 archivos de `resources/app-terreno` y `android` distintos entre `v1.3.7`
   y la integración 10 (rastro nativo, captura propia `ServicioDeRastro`, identificador de instalación, segundo factor,
   huella, geocerca, proximidad, fotos retenidas, reanudación...). **La prueba del jueves cubre todo eso, no solo huella y geocerca.**
2. **El cambio a 10310 NO está hecho todavía.** En la punta actual de la integración 10 (`1ff2f482`), `CapacidadDeLaApp.php` declara
   `Geocerca` e `IngresoConHuella` en **10309 / 1.3.9**. Con una APK 10310, funciona (10310 >= 10309), pero los textos del 426, el
   aviso legal del interruptor y las guardas dirían «1.3.9», una versión que no existe. Hay que corregirlo antes de la release (§2).
3. **La integración 10 NO contiene `origin/develop`.** `origin/develop` es hoy `ad94218e` (suma #343 a `f5a2886b`). i10 trae
   `f5a2886b` (huella #338 y #327), así que la huella ya está; falta absorber #343 (es el piso de recuperación, no toca la APK).
4. **La integración 11 (F5) no contiene a la 10** (sale de `30deea10`, 33 commits propios). Lo de F5 que va en la APK son solo 5 archivos
   de JS (`turno.ts`, `tipos.ts`, `ui/IncidenteAsignado.tsx` y sus tests): «Cómo terminó» en el cierre guiado. Fusionar i11 sobre i10 con
   `git merge-tree`: **un solo conflicto**, en `tests/Feature/CambiadorDeInterruptoresTest.php` (los dos lados agregan casos).
5. **`geocerca-de-terreno` y `aviso-por-proximidad` no tienen guarda de versión de encendido.** `GuardasDeEncendido::para()` solo cubre
   segundo factor, identificador de instalación e `ingreso-con-huella`. La geocerca se protege por otra vía: con el interruptor encendido,
   el ingreso de una APK anterior a `CapacidadDeLaApp::Geocerca` recibe 426. Eso deja sin ingresar a toda patrulla que no se haya actualizado.
6. **El environment `apk-firmado` existe pero sin revisor** (`gh api .../environments`: 0 reglas de protección, igual que `produccion`). Los 4 secretos
   (`ANDROID_KEYSTORE_*`, `ANDROID_KEY_*`) están a nivel de repo desde el 1-oct. Consecuencia: **empujar el tag `v1.3.10` firma de inmediato**, sin aprobación.
   El tag es el acto irreversible: se hace solo con todo lo demás listo.
7. **Publicar con `sincronizar-apk-vps.yml` avisa a toda la flota por Reverb** y los teléfonos municipales con «Instalar apps desconocidas» se actualizan
   en silencio fuera de turno. Eso choca con «César prueba antes de encender»: la flota recibe la APK antes de la prueba de César (los interruptores siguen
   apagados, así que no debería romper nada, pero es una APK 10 versiones nueva sin prueba de campo). Ver §4, decisión pendiente.
8. **No se puede volver atrás a una APK de menor versionCode** (Android lo rechaza; hay que desinstalar y se pierden token, cola offline y huella). La vuelta
   atrás es hacia adelante: §8.

## 1. Cómo se construye y publica hoy (verificado en `origin/develop`)

| Pieza | Dónde | Qué hace |
|---|---|---|
| Versión | `tools/version-apk.mjs` | del tag: `versionName` = tag sin `v`, `versionCode` = mayor*10000 + menor*100 + parche; menor y parche 0-99. `v1.3.10` da `1.3.10` / `10310` (comprobado: `node tools/version-apk.mjs v1.3.10`) |
| Build y firma | `.github/workflows/apk.yml`, `on: push: tags: ['v*']` (o `workflow_dispatch` variante `release` con `version=1.3.10`) | job `android` en el runner del Xeon (`RUNNER_CI=xeon`), environment `apk-firmado`: Node 24, Java 21, `npm ci`, `npm run app:build`, `fijar-servidor-terreno.mjs` (release solo apunta a `https://seguridad.municipalidadgraneros.cl`), `cap sync android`, `./gradlew assembleRelease` con `-PterrenoVersionCode/-Name/-Servidor/-Keystore`, R8 activo |
| Verificaciones del job | mismo workflow | `apksigner verify` (no puede ser clave de depuración), `aapt2 badging`: versionCode/versionName exactos y sin `application-debuggable`; `verificar-release-limpio.sh` (sin CA de CI ni tráfico en claro); `verificar-r8.sh` (6 plugins propios conservan clase y métodos); mapa de R8 guardado |
| Salida | job `publicar-release` (solo con tag) | adjunta a la release de GitHub: `terreno-graneros-1.3.10.apk`, `.apk.sha256`, `terreno-graneros-1.3.10-mapping.txt`, `.sha256` (el APK viaja entre jobs por la caché de Actions, no por artefactos) |
| Publicar al servidor | `.github/workflows/sincronizar-apk-vps.yml`, **manual**, runner `[self-hosted, municipal]`, environment `produccion` | `gh workflow run sincronizar-apk-vps.yml -f tag=v1.3.10 -f version_code=10310`: valida tag y código, baja el asset, comprueba SHA-256 y tamaño, copia a `storage/app/apks/terreno-10310.apk` (host y contenedor), escribe `TERRENO_VERSION_VIGENTE/NOMBRE/SHA256/TAMANO`, `URL=""`, `TERRENO_DESCARGA_EXIGIR_FIRMA=true` en el `.env`, `config:cache`, `octane:reload`, corre `terreno:verificar-apk 10310 --sha256=...`, comprueba `/api/terreno/version` y la descarga, y recién entonces avisa a la flota |
| Firma esperada por el servidor | `VerificadorDeAtestacion::FIRMA_DEL_APK` | `edd3b0d8...252d`. **Comprobado**: el `terreno-graneros-1.3.7.apk` publicado está firmado con ese certificado (`CN=Municipalidad de Graneros, OU=Seguridad Publica`; SHA-256 coincide). Mientras se firme con el mismo keystore, la huella funciona; una APK de depuración o con otro keystore no puede activarla |
| Tags | `v1.3.0` ... `v1.3.7` | nada de 1.3.8/1.3.9 |
| Docs | `docs/DESPLIEGUE.md` («La app de terreno (APK)» ~l.1504, «Versión mínima (426)», «canal autónomo», huella ~l.2274, geocerca ~l.2028), `docs/DESPLIEGUE-POST-MAIN.md` §4-§5 | |

El tag no dispara despliegue de la imagen (`imagen.yml` va por `workflow_run` del CI en `main`): etiquetar no despliega código, solo firma la APK.

## 2. Desde qué commit

Regla de la casa: tag solo tras merge verificado a `main` (`mavis-main-gate`; memoria `feedback-tag-solo-tras-merge-verificado`). El tag va sobre el commit
de `main` que contiene todo lo siguiente.

Contenido obligatorio del commit de la APK:

1. `main` actual (`0f9b5412` al 25-nov 19:05; verificar).
2. Huella (#338) y búsqueda global (#327): ya en `origin/develop` (`f5a2886b`) y dentro de la i10.
3. **Integración 10** (`release/claude-integracion-10-20261124`, punta `1ff2f482`, 164 commits sobre `origin/develop`): geocerca, proximidad, rastro nativo, captura propia,
   banco de mapa, etc. Sin PR todavía (rama local, no está en `origin`).
4. **Cambio de numeración (pendiente, lo escribe el constructor, no yo):** en `app/Support/Terreno/CapacidadDeLaApp.php`
   `Geocerca` e `IngresoConHuella`: `versionMinima()` 10309 -> **10310** y `nombreDeVersion()` '1.3.9' -> **'1.3.10'**; comentarios de cabecera del enum
   («v1.3.9» -> v1.3.10, y aclarar que 1.3.8 y 1.3.9 nunca se publicaron: el identificador de instalación `IdentificadorDeInstalacion` 10308 queda como está,
   su mínimo sigue siendo correcto porque 10310 >= 10308). Hay que mover con él, por orden de aparición:
   - `tests/Feature/Geocerca/IngresoEnLaZonaTest.php:146-153` (`version_requerida` 10309, mensaje, `versionMinima()`, `nombreDeVersion()`)
   - `tests/Feature/Huella/RevocacionDeCredencialesTest.php:309-317` (texto «1.3.9» y `terreno_version_vigente` 10309)
   - `tests/Feature/Huella/IngresoConHuellaTest.php:232` (`terreno_version_minima` 10309)
   - `app/Support/Interruptores/InterruptoresAdministrables.php:81` (aviso legal «la 1.3.9 o posterior»)
   - `config/features.php:280`, `CHANGELOG.md:19`, `docs/DESPLIEGUE.md` líneas ~810, ~2046, ~2285,
     `docs/superpowers/specs/2026-11-24-geocerca-de-graneros-design.md:364`
   - `tests/Support/CadenaDeAtestacion.php:121` (`Integer::create(10309)`) es el `versionCode` de un certificado de prueba y la atestación no lo compara
     (grep de `versionCode` en `VerificadorDeAtestacion`: sin coincidencias): se puede dejar, o subir por coherencia.
   Verificar con `grep -rn "10309\|1\.3\.9"` que no quede nada fuera de esos lugares.
5. **F5 de la integración 11** (`release/claude-integracion-11-20261125`, `f96bb995`): entra por el flujo de R4. Solo el JS de la app importa para la APK:
   `turno.ts`, `tipos.ts`, `ui/IncidenteAsignado.tsx`. **Para que 1.3.10 lo traiga, R4 debe estar fusionado antes del tag.** Si R4 se retrasa: etiquetar sin F5 es válido
   (el servidor sigue aceptando `desenlace` nulo; `plan-seguridad-cierre-guiado.md:12`), pero la consola exigirá «Cómo terminó» y la app no lo pedirá en el cierre guiado hasta una 1.3.11.
   Recomiendo esperar a R4 (el runbook de la release grande ya recomendaba una sola APK después de R4).
6. **#328 (odómetro, R3)** toca `resources/app-terreno/{odometro.js,turno.ts,api.js}`; el runbook de la release grande ya advierte que con APK vieja un 422 de odómetro descarta de la cola.
   Si R3 va antes del tag, queda dentro; si va después, se pierde la cobertura. **Preferible que R3 esté en main antes de la 1.3.10.**
7. #343 (`ad94218e`) y todo lo que entre a `develop` antes: la i10 debe absorber `origin/develop` actual antes de fusionarse (como ya se hizo con `f5a2886b`).

Comprobación del commit final, antes de etiquetar, en el worktree de la release:

```
git merge-base --is-ancestor <sha-huella f5a2886b> HEAD && echo huella
git merge-base --is-ancestor 1ff2f482 HEAD && echo i10        # o su sucesor
git merge-base --is-ancestor f96bb995 HEAD && echo i11-F5
grep -n "10310" app/Support/Terreno/CapacidadDeLaApp.php        # 2 coincidencias
grep -rn "10309" app tests config docs | grep -v CadenaDeAtestacion   # vacío
```

## 3. Qué cambia en la versión (el qué ya está en el flujo; el cómo sale solo)

- **No se edita ningún archivo de versión**: `versionCode`/`versionName` salen del tag (`-PterrenoVersionCode=10310 -PterrenoVersionName=1.3.10` en `assembleRelease`; `android/app/build.gradle` solo lee las propiedades, con valor de prueba por defecto).
  `package.json` no lleva versión de la app. `VITE_VERSION_TERRENO`/`VITE_VERSION_CODE_TERRENO` las inyecta el workflow al `app:build`.
- Lo que sí se edita es `CapacidadDeLaApp` (§2.4), que es el lado del servidor.
- `capacitor.config.json`, `android/variables.gradle` (`androidxBiometricVersion = 1.1.0`, `compileSdk 36`) y el manifiesto ya traen todo (`USE_BIOMETRIC` viene vía `androidx.biometric`; `FOREGROUND_SERVICE_LOCATION`, `ACCESS_BACKGROUND_LOCATION` y el servicio `location` ya están declarados). **El `AndroidManifest.xml` sí va compilado en el APK**: el cambio de permisos exige instalar encima.
- Plugins nativos propios registrados en `MainActivity`: `UbicacionDeFondo`, `GrabacionDeAudio`, `Actualizador`, `Preparacion`, `RastroNativo`, **`Huella`**.

## 4. Orden de publicación (con los interruptores apagados)

Prerrequisitos de servidor (de `seguridad-release-grande-runbook-20261125.md`, no se repiten aquí): R1 (tabla `credenciales_de_huella`, migración 3) y R2 (migraciones 5 y 6 de geocerca, tabla `avisos_de_proximidad`, supervisor Horizon `proximidad`) ya desplegados. **La APK no debe salir antes que la tabla de huella**: sin ella fallan ingreso y revocación aunque el interruptor esté apagado.

1. Fusionar R1, R2, (R3, R4) a `main` por el flujo de siempre (los hace el coordinador). Confirmar CI verde con el código de salida de `gh pr checks`.
2. `git tag -a v1.3.10 <sha de main>` y `git push origin v1.3.10`. **Esto firma y construye** (sin revisor). Seguimiento: `gh run watch` sobre `apk.yml`.
3. Verificar la release (§5). Si falla algo, **borrar la release y el tag** y repetir con otro parche: un tag borrado no deja nada en servidor.
4. `gh workflow run sincronizar-apk-vps.yml -f tag=v1.3.10 -f version_code=10310`. Escribe `TERRENO_VERSION_VIGENTE=10310`. Esto es lo que desbloquea el interruptor de huella (la guarda exige `vigente >= 10310`).
5. En el teléfono de César: instalar (por el canal de actualización o descargando el asset de la release) y probar (§7).
6. Encender, uno a uno, con motivo, y solo tras la prueba: `ingreso-con-huella`; `aviso-por-proximidad`; `geocerca-de-terreno` (esta última, solo con la flota actualizada).

**Decisión de César pendiente (§0.7):** el paso 4 avisa a la flota entera. Alternativas:
- (a) aceptar que la flota se actualiza el miércoles/jueves con los interruptores apagados y el jueves se prueba (lo que dice la decisión 3, tal cual).
- (b) instalar la APK solo en el teléfono de César por el asset de la release (sin correr `sincronizar`) y probar todo lo que no exija el interruptor de huella; **pero la huella no se puede encender sin `VIGENTE >= 10310`** (guarda), así que la prueba de la huella obliga a publicar.
- (c) subir la APK al catálogo de apps (`dispositivos`) como «piloto» antes de promoverla; no evita el canal autónomo de `/api/terreno/version`.
La (a) es la coherente con lo decidido; la (b) reduce riesgo pero deja la huella sin probar hasta publicar. Lo decide César.

**No subir `TERRENO_VERSION_MINIMA` a 10310** hasta que toda la flota esté en 1.3.10 (la cola de un APK viejo descarta lo que recibe 426). Antes del jueves, comprobar el valor actual de `TERRENO_VERSION_MINIMA` y `TERRENO_VERSION_VIGENTE` en el `.env` de producción (yo no tengo acceso; lo lee `terreno:verificar-apk` o `php artisan tinker`).

## 5. Cómo verificar que la APK publicada trae el plugin Huella y la geocerca

Sobre el asset descargado de la release (`gh release download v1.3.10 -D <dir nuevo>`; no ejecutar nada desde ese directorio):

```
sha256sum -c terreno-graneros-1.3.10.apk.sha256
BT=$ANDROID_HOME/build-tools/36.0.0
$BT/apksigner verify --print-certs terreno-graneros-1.3.10.apk     # SHA-256 del certificado = edd3b0d8f896790eb1ab8c86fb1f3f79c1c457fea4f6d040bb88f4eab546252d
$BT/aapt2 dump badging terreno-graneros-1.3.10.apk | grep -E "^package|debuggable"   # versionCode='10310' versionName='1.3.10', sin application-debuggable
tools/e2e-android/verificar-r8.sh terreno-graneros-1.3.10.apk      # 6 plugins propios conservan clase y métodos (incluye Huella)
# la web de la app va dentro:
unzip -p terreno-graneros-1.3.10.apk 'assets/public/assets/*.js' | grep -c acepta_geocerca     # >= 1
unzip -p terreno-graneros-1.3.10.apk 'assets/public/assets/*.js' | grep -c Huella               # >= 1
unzip -p terreno-graneros-1.3.10.apk 'classes*.dex' | strings | grep -E "HuellaPlugin|ReglasDeHuella|ServicioDeRastro" | sort -u   # las tres clases
```

Contra el servidor, tras `sincronizar`: `terreno:verificar-apk 10310 --sha256=<huella>` (lo corre el propio workflow) y `GET /api/terreno/version` publica 10310 y la huella.
La comprobación de nombres de clase solo vale con el APK de release **sin** ofuscar nombres de plugins: `verificar-r8.sh` ya exige que se conserven. Probado hoy con el build sin firmar: ver §6.

## 6. Build de prueba hecho hoy (sin firma, sin publicar)

- Fuente: integración 10 en `1ff2f482` (la punta del 25-nov, con huella `f5a2886b` ya dentro). **No incluye** el cambio a 10310 de §2.4, #343, F5 ni R3: es una prueba de que el árbol compila, no el artefacto final.
- Comandos (los del workflow, sin keystore): `node tools/version-apk.mjs v1.3.10` (exit 0: `VERSION_NAME=1.3.10`, `VERSION_CODE=10310`); `npm ci` (exit 0); `VITE_VERSION_TERRENO=1.3.10 VITE_VERSION_CODE_TERRENO=10310 npm run app:build` (exit 0);
  `fijar-servidor-terreno.mjs --servidor https://seguridad.municipalidadgraneros.cl --modo release` (exit 0); `npx cap sync android` (exit 0); `./gradlew assembleRelease --no-daemon -PterrenoVersionCode=10310 -PterrenoVersionName=1.3.10 -PterrenoServidor=...` (exit 0, **BUILD SUCCESSFUL en 1 min 8 s**, 479 tareas; JDK 21, Android SDK 36 local).
- Resultado: `app-release-unsigned.apk`, 3.47 MB, SHA-256 `444678184cd196ce149df1526cc24d6116c522757d717c548cb4dda794d1746b`. Copia en
  `/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/apk1310/terreno-1.3.10-i10-1ff2f482-UNSIGNED.apk` (no instalable: sin firmar; no distribuir).
- `aapt2 dump badging`: `versionCode='10310' versionName='1.3.10'`, sin `application-debuggable`. `apksigner verify`: «DOES NOT VERIFY / Missing META-INF/MANIFEST.MF» (esperado: sin firma).
- `verificar-r8.sh` sobre el APK: exit 0, «R8 (release) aplicado; 6 plugins propios conservan clase y métodos».
- Dentro del APK: `HuellaPlugin`, `ReglasDeHuella`, `ServicioDeRastro` presentes en los dex (7 coincidencias de cadena); el bundle web (`assets/public/assets/index-*.js`) contiene `acepta_geocerca` y `Huella`.
- **No se corrió**: la suite JS (`vitest`), PHPStan/Pest, los tests de Android (`testReleaseUnitTest`, `connectedDebugAndroidTest`, que exigen teléfono o emulador), ni `verificar-release-limpio.sh`. La firma real y la instalación en un teléfono tampoco.
- Advertencias del build: `flatDir`, versión de XML del SDK, `source/target 8` de Java 21. No son nuevas ni bloquean.

## 7. Qué probará César el jueves 26-nov en el teléfono (huella firmada; con los interruptores todavía apagados salvo cuando se diga)

Precondiciones: servidor en R2 + migraciones; APK 1.3.10 firmada instalada (la instalación sobre la 1.3.7 conserva sesión); teléfono propio con una sola huella inscrita en Android (la huella «entra con la cuenta que la activó» sin distinguir de quién es); batería sin optimización para la app («Preparar este teléfono» en verde).

A. **Sin interruptores (regresión; debe funcionar igual que la 1.3.7):** abrir la app, ingreso con contraseña (y código si el 2FA está encendido), turno, rastro, cola offline, pánico (nunca recibe 426), «Cómo terminó» en el cierre guiado (si F5 entró).
B. **Huella (`ingreso-con-huella` encendido por el administrador, con motivo):**
   1. Tras ingresar con contraseña, aparece «activar huella». Activar: pide la huella.
   2. Cerrar sesión y volver a entrar con la huella: entra. Huella equivocada o cancelar: no entra y vuelve a ofrecer contraseña.
   3. Agregar una huella nueva en Ajustes de Android: la llave se invalida y hay que reactivarla (documentado).
   4. «Revocar un teléfono» en Usuarios desde la consola: la huella y las sesiones de ese teléfono desaparecen.
   5. Apagar el interruptor: la huella deja de entrar; **las sesiones abiertas no se cierran** (documentado).
   6. Verificar en servidor: fila en `credenciales_de_huella`; `personal_access_tokens.credencial_de_huella_id` poblada para ese token.
C. **Rastro en segundo plano (`rastro-nativo-de-terreno` y, si procede, `rastro-nativo-captura`):** con turno abierto, pantalla apagada, 15 min en movimiento: las posiciones llegan con menos de 30 s de atraso (`created_at - registrado_en` en `posiciones_vehiculo`); notificación «Turno activo» visible; cerrar la app desde recientes y comprobar que la captura sigue (servicio en primer plano); modo avión y reconexión: la cola vuelve a llegar completa; sin pérdida al cerrar el turno.
D. **Geocerca (`geocerca-de-terreno`, solo con migraciones 5 y 6 y la APK en la flota):** ingreso dentro de la comuna (entra); un teléfono con GPS simulado fuera de comuna + margen no entra con el mensaje claro; con el turno abierto, salir y volver a la zona: el estado de zona cambia con histéresis (sin rebote); fuera: reporta cada ~240 s y la sala lo ve «Fuera de comuna · desde HH:MM»; pánico desde fuera de zona funciona con ubicación exacta.
E. **Proximidad (`aviso-por-proximidad`):** con un incidente pendiente cerca, la patrulla libre ve el aviso con tipo, prioridad y distancia y puede tomarlo con un toque; un pánico solo informa; con el interruptor apagado el toma responde 409.
F. **Fallos a vigilar:** permiso de ubicación «todo el tiempo» negado; Samsung/Xiaomi con ahorro de batería agresivo (no probados en la documentación); un 426 inesperado en el ingreso (indica numeración mal puesta).

## 8. Cómo se vuelve atrás

- **Interruptores:** `php artisan feature <clave> apagada` (o el panel) para `ingreso-con-huella`, `aviso-por-proximidad`, `geocerca-de-terreno`: inmediato, sin redeploy. La huella apagada no cierra sesiones; `terreno:revocar-tokens` cierra sesiones y borra huellas. La geocerca apagada devuelve el ingreso sin ubicación sin tocar las columnas.
- **Servidor:** imagen anterior; **no hacer rollback de migraciones** (todas aditivas, el código anterior corre sobre el esquema nuevo; `docs/DESPLIEGUE.md` «Vuelta atrás»). El rollback de la huella pierde las huellas inscritas.
- **Versión publicada:** `gh workflow run sincronizar-apk-vps.yml -f tag=v1.3.7 -f version_code=10307` re-publica la anterior como vigente (el asset de v1.3.7 existe en GitHub; SHA-256 `fa5c2914cddedb4d3778f9ec10fe23ce37d66be8b7354b7ee71dc2217f24368a`). **No quita la 1.3.10 de los teléfonos que ya la instalaron**: Android no instala una versión menor encima. Ojo: con VIGENTE por debajo de 10310 la guarda impide *volver a encender* la huella, no apaga lo ya encendido.
- **APK en los teléfonos:** no hay retroceso hacia una versión inferior sin desinstalar (perdería token, cola offline, huella). Un APK defectuoso se corrige hacia adelante: nuevo tag `v1.3.11` (10311) desde el commit bueno y `sincronizar` con ese tag. Mientras tanto, apagar el interruptor que cause el problema.
- **Release/tag errado antes de sincronizar:** `gh release delete v1.3.10 --cleanup-tag` (decisión de César, borra el tag). No hay efecto en producción porque el servidor aún no publica esa versión.
- **No** subir `TERRENO_VERSION_MINIMA`; si estaba subida, devolverla a su valor anterior (`php artisan config:cache` + `octane:reload`).

## 9. Cambio de la guarda de versión del servidor

Hoy: `app/Support/Terreno/CapacidadDeLaApp.php` (único lugar con los números). `versionMinima()` lo usan `VersionPublicadaDeLaApp` (guarda de encendido: `TERRENO_VERSION_VIGENTE >= mínimo`) y el middleware de ingreso de la geocerca (426 con `version_requerida`).
Cambio a hacer: `Geocerca` y `IngresoConHuella` -> 10310 / '1.3.10' (§2.4) con los tests de §2.4; PHPStan nivel 8 y Pest de `tests/Feature/Geocerca`, `tests/Feature/Huella`, `tests/Feature/CambiadorDeInterruptoresTest.php` (donde choca con i11).
Opcional recomendado (decisión de César, no hecho): agregar `GuardasDeEncendido` para `geocerca-de-terreno` (`VersionPublicadaDeLaApp(CapacidadDeLaApp::Geocerca, ...)`) y para `aviso-por-proximidad`, que hoy no tienen guarda: encender la geocerca con una `VIGENTE` menor deja a la flota sin ingresar (§0.5), y la guarda solo mira `VIGENTE`, no lo que hay instalado en los teléfonos. Es una protección parcial.
Efecto de encender mal la geocerca: toda patrulla con APK < 10310 recibe 426 y no ingresa (el pánico no).

## 10. Pendientes, límites y NO VERIFICADO

- Valores actuales en producción de `TERRENO_VERSION_VIGENTE` y `TERRENO_VERSION_MINIMA`: no verificados (sin acceso). Si la vigente es 10307, correcto; la tabla de versiones de la flota no se consultó.
- Número de teléfonos con «Instalar apps desconocidas» (los que se actualizan en silencio): no verificado.
- `apk-firmado` sin revisor (§0.6): `docs/PENDIENTE.md` §a.1 pide crearlo con revisor obligatorio. Cualquiera con permiso de push de tags firma una release. Recomiendo agregar a César como revisor antes del tag; no lo toqué.
- El APK firmado por el workflow es una repetición del build de §6 con keystore: no hay garantía de que no aparezcan diferencias de firma (R8, `apksigner`); el workflow las comprueba.
- Tests instrumentados de Android (Keystore del teléfono) pendientes «antes de repartir el APK» (`./gradlew :app:connectedDebugAndroidTest`, `docs/DESPLIEGUE.md` ~l.1668): requieren teléfono o emulador; no corridos.
- Prueba en teléfono real de rastro en segundo plano: nunca medida según la propia documentación («las pruebas automatizadas miden el contrato, no el comportamiento de Android en segundo plano»).
- Limpieza: el worktree `/tmp/ai-worktrees/seguridad-apk-1310-build` se retiró tras copiar el APK sin firmar; la rama i10 y el resto de refs no se tocaron.
