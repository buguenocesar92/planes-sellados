# Traspaso: qué está hecho y qué falta en seguridad-graneros (2026-09-23)

Documento para que otro agente (claude-or con DeepSeek) continúe el trabajo sin contexto previo.
Léelo entero antes de tocar nada. Todo lo que dice «verificado» se comprobó con la suite; lo que
dice «a medias» quedó escrito por un agente que se cortó por cuota y **no está verificado**.

---

## 0. Reglas que no se negocian (leer primero)

1. **Idioma:** respuestas, mensajes de commit y documentación en español. Código e identificadores
   como ya están en el repo (mayoritariamente en español).
2. **Commits:** automáticos al cerrar cada tarea, en español, explicando el *porqué*. **NUNCA**
   `Co-Authored-By`, «Generated with», enlaces a claude.ai ni ninguna atribución a IA. Autor único:
   `buguenocesar92`. **Nunca `--no-verify`**: si el hook (gitleaks, Pint, PHPStan) rechaza, se arregla
   la causa.
3. **Commit siempre acotado:** `git add -- <archivos nuevos>` y luego
   `git commit -m "…" --only -- <rutas>`. Nunca `git add -A`, `git stash`, `git reset`, `git checkout`
   de archivos ajenos. El índice lo comparten varios agentes.
4. **Push, PR y merge:** **solo cuando César lo pida explícitamente.** No pushear nada.
5. **Nunca leer** `.env`, `.env.*` (salvo escribir en `.env.example` **solo por append**:
   `printf '\nVAR=valor\n' >> .env.example`), `auth.json`, `~/Dev/secretos-graneros`,
   `~/Dev/credenciales-graneros`, `config.yml` ni `*.sqlite3` de `~/Dev/dahua-bridge`.
6. **Nunca** escribir credenciales, tokens, IPs reales de equipos en código, tests, ejemplos ni commits.
7. **Migraciones:** nunca se aplican a producción. Cada migración nueva lleva su SQL de revisión en
   `docs/migraciones/AAAA-MM-DD-<tema>.sql.txt`, generado con `migrate --pretend` (ver §2.4).
8. **TDD estricto por tarea:** test en ROJO (ver el fallo) → implementación → VERDE → **contraprueba**
   (romper a propósito la línea que el test cuida, ver que cae, restaurar) → Pint + PHPStan limpios →
   commit. Un test que nunca se vio en rojo no cuenta.
9. **Ley 21.719** (datos personales): minimización, nada del reportante en la sala ni en eventos de
   tiempo real, cifrado con `EncryptedSeguro` para datos de contacto. **WCAG 2.2 AA**: contraste 4,5:1
   en claro y oscuro, foco visible, teclado completo, 24×24 (44×44 en la app de terreno),
   `prefers-reduced-motion`, modales que atrapan foco y cierran con `Esc`.
10. **Seguridad:** autorización por recurso en cada acción, rol comprobado en cada petición, nada del
    cliente decide hosts ni URLs del servidor, throttle en endpoints públicos, `ShouldQueue` para
    trabajo pesado.
11. **No tocar otros repos** salvo que la tarea lo diga (§4.8 toca `~/Dev/dahua-bridge`).
12. **Si un plan choca con el código real:** adaptar lo mínimo siguiendo lo que ya existe en el repo
    y anotarlo en el mensaje del commit. No diseñar cosas nuevas.

Lee también `CLAUDE.md` de la raíz del repo: tiene las fronteras Inertia/Blade, la app de terreno,
el audio, la visión y la sala.

---

## 1. Resumen de lo hecho

Repo: `muni-graneros/seguridad-graneros` (CAD municipal: Laravel 13.30, Filament 5.7, Livewire 4,
Octane/FrankenPHP, Reverb, Inertia 3 + React 19 + TS, app de terreno React sin Inertia dentro de un
APK Capacitor 8).

| Frente | Estado | Dónde |
|---|---|---|
| Fase 3: app de terreno en React, PWA retirada | Verificada y revisada | `develop` local |
| Fase 4.1: desatascar el embudo de avisos | Verificada y revisada | `develop` local |
| Audio: grabación por intervención, dictado, transcripción (Whisper), cronología, entrega y retención | Verificado, revisado dos veces, **interruptor `grabacion-de-terreno` apagado** | `develop` local |
| Consola en tiempo real (sala de operaciones), entrega 1 | S1–S8 y C1–C11 commiteados; I3 (docs) commiteado; **I1 e I2 pendientes** (§3.1) | `fase4-completar` |
| 4.3 Dirección de punta a punta | T1, T2, T3, T5 commiteados; T4, T7, T8 **a medias sin commitear**; T6, T9, T10, T11 sin empezar | `fase4-completar` |
| 4.4 / 4.6 Complemento al vecino (apoyos, correo, /consultar, comprobante) | Commiteado y verificado | `fase4-completar` |
| 4.5 Terreno ronda 2 | T1 y T5 **a medias sin commitear**; resto sin empezar | `fase4-completar` |
| 4.7 Terreno ronda 3 | Solo spec y plan | — |
| 4.8 Retiro de Filament operativo | T1 (combustible legible) commiteado; T3 y T4 son **para dentro de un mes** por diseño | `fase4-completar` |
| 4.9 Visión y cámaras | T2–T14 commiteados en el CAD; T1 espera fotos reales de César | `fase4-completar` |
| Puente de cámaras | T11–T12 commiteados, 234 tests verdes | `~/Dev/dahua-bridge` rama `feat/puente-de-camaras` |

Nada está pusheado. `develop` local del checkout principal (`~/Dev/seguridad-graneros`) está en
`b51e12d`. La rama de trabajo `fase4-completar` (en `~/Dev/seguridad-nivelar`) lleva 57 commits sobre
`develop`.

Última batería completa verificada (antes de las fases 4.3–4.5): Pest 1750 pasan, PHPStan nivel 8 sin
errores, Pint 650 archivos, Vitest 549, `node --test` 90, E2E bundle 30, E2E web 140 (1 skip).

---

## 2. Entorno

### 2.1 Dónde trabajar

- **Checkout de trabajo:** `/home/cesar/Dev/seguridad-nivelar`, rama **`fase4-completar`**. Es el único
  con el stack Docker levantado (proyecto compose `seguridad-nivelar`). Verifica siempre con
  `git -C /home/cesar/Dev/seguridad-nivelar branch --show-current`.
- **No** trabajar en `~/Dev/seguridad-graneros` (checkout principal en `develop`) salvo para el merge
  final (§5), y solo cuando César lo pida.
- No crear worktrees: se trabajó todo el día en un solo checkout con commits acotados y funcionó.
- Antes de empezar: `/home/cesar/Dev/scripts/sesion estado /home/cesar/Dev/seguridad-nivelar`; al empezar
  `sesion tomar … "qué vas a hacer"`, al terminar `sesion soltar …`.

### 2.2 Comandos (copiar tal cual)

```bash
N=/home/cesar/Dev/seguridad-nivelar
D="docker compose -f $N/docker-compose.yml -p seguridad-nivelar"

# Pest (un archivo, varios, o la suite completa). Siempre dentro del contenedor, base sistema_test.
$D exec -T -e APP_ENV=testing -e DB_DATABASE=sistema_test -e PRIVACIDAD_SISTEMA=seguridad app \
  php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Algo.php --compact
$D exec -T -e APP_ENV=testing -e DB_DATABASE=sistema_test -e PRIVACIDAD_SISTEMA=seguridad app \
  php -d memory_limit=1G ./vendor/bin/pest --compact            # suite completa (~5 min)

$D exec -T app vendor/bin/phpstan analyse --memory-limit=1G      # nivel 8, debe dar [OK]
$D exec -T app vendor/bin/pint --format agent <archivos>          # formatea
$D exec -T app vendor/bin/pint --test                             # comprueba todo

npm --prefix $N run test:js                                       # Vitest (consola, público, terreno)
$N/node_modules/.bin/vitest run --root $N <archivo.test.ts>       # uno
$N/node_modules/.bin/tsc --noEmit -p $N/tsconfig.json             # tipos
node --test $N/tests/js/*.test.js                                 # .js heredados de terreno (90)

npm --prefix $N run build && $D exec -T app php artisan octane:reload   # tras tocar frontend web
npm --prefix $N run app:build                                     # bundle del APK -> capacitor-www/
env -C $N/e2e npx playwright test --config playwright.bundle.config.ts --reporter=line   # bundle (30)
env -C $N/e2e BASE_URL=http://127.0.0.1:8060 npx playwright test --reporter=line          # web (140)

npm --prefix $N run types:generate    # tras tocar una Data class de app/Data/**: regenera y se commitea
```

Notas del entorno que ya costaron horas:

- Los comandos `docker`, Pest, Playwright y todo lo que toque `127.0.0.1` necesitan correr **fuera del
  sandbox de red** de Bash. Dentro del sandbox Pest cae a sqlite y falla con `near "IF": syntax error`
  en un trigger: eso NO es un bug del repo.
- Si el hook bloquea `cd … && …`, usar `git -C` y `env -C`.
- Tras `npm run build`, **siempre** `octane:reload` (Octane cachea el manifiesto de Vite).
- `npx vitest` desde otro directorio intenta bajar vitest: usar `node_modules/.bin/vitest`.
- En tests de Filament 5, el `visible()` de una columna corre sin `$record`: usar `state()`.
- En Pest, `toContain`/`toHaveKey` con el mensaje en el argumento equivocado pasan siempre: usar
  `toBeTrue($mensaje)` o `expect(...)->toBe(..., $mensaje)`.
- `maplibre-gl` 6.9 no tiene export `default`: `const gl = await import('maplibre-gl'); new gl.Map(…)`.
- `DocumentacionAlDiaTest` exige que la cifra de pruebas del `README.md` (línea 54, «NNNN+ pruebas»)
  no quede a más de 100 de la real: subirla cuando falle.
- `ParidadDeLosDosCaminosDeDenunciaTest` falla si un campo entra en el formulario React y no en el Blade
  sin JavaScript (o al revés, o en las claves de `useForm`).

### 2.3 Entorno de desarrollo vivo

- Panel: `http://127.0.0.1:8060/admin`, sala: `http://127.0.0.1:8060/consola/sala`.
- El interruptor `consola-react` está **encendido en dev** (para las E2E de la sala). Apagarlo:
  `$D exec -T app php artisan feature consola-react apagada`.
- Las teselas de Graneros están generadas en `public/teselas/` (67 MB teselas, 800 KB glifos) y en
  `docker/teselas/data/calles.geojson`; están git-ignoradas. Regenerar:
  `bash $N/docker/teselas/preparar-teselas.sh` (necesita docker y el extracto
  `docker/osrm/data/graneros.osm.pbf`, que ya está). Importar calles:
  `$D exec -T app php artisan calles:importar docker/teselas/data/calles.geojson`.
- La base de dev tenía 900 incidentes basura de corridas E2E: se cancelaron. Si reaparecen y la sala
  se pone lenta, cancelar los de más de una hora con tinker.

### 2.4 SQL de revisión de una migración

```bash
M=2026_09_22_XXXXXX_nombre.php
$D exec -T -e APP_ENV=testing -e DB_DATABASE=sistema_test app php artisan migrate:rollback --path=database/migrations/$M --force
$D exec -T -e APP_ENV=testing -e DB_DATABASE=sistema_test app php artisan migrate --pretend --path=database/migrations/$M
$D exec -T -e APP_ENV=testing -e DB_DATABASE=sistema_test app php artisan migrate --path=database/migrations/$M --force
```

Copiar las líneas que empiezan con `⇂` (sin el símbolo, terminadas en `;`) bajo una cabecera de
comentarios (`-- Migración: … / -- Propósito: … / -- Generado con migrate --pretend. Revisar antes de
aplicar; no se aplica solo.`). Si el rollback no aplica, crear una base vacía temporal y hacer
`migrate --pretend` completo (así se hizo en `docs/migraciones/2026-09-22-origen-incidente-notas.sql.txt`).

---

## 3. Tareas pendientes en `fase4-completar`, en orden

Cada fase tiene spec en `docs/superpowers/specs/2026-09-22-*.md` y plan con **código literal por
tarea** en `docs/superpowers/plans/2026-09-22-*.md`. El plan manda: transcribir su código, correr sus
comandos, usar su mensaje de commit. Si el plan tiene un defecto real, arreglarlo y anotarlo.

### 3.0 PRIMERO: trabajo a medias sin commitear (dejado por agentes cortados)

`git status --short` hoy muestra estos archivos modificados o nuevos. **No borrar nada.** Revisar cada
grupo contra su tarea del plan, completarlo, verificarlo y commitearlo, o dejarlo anotado.

**Grupo A, consola (mío, casi listo):**
- `resources/js/consola/components/sala/MapaVivo.tsx`: el mapa vivo de la sala ahora usa las teselas
  propias (`/teselas/estilo.json`) en vez de `tile.openstreetmap.org`, que la CSP bloqueaba. Vitest y
  tsc verdes. Commitear con mensaje «La sala usa las teselas propias: la CSP bloqueaba OSM y ningún
  tercero ve qué mira la central».
- `e2e/tests/auth.setup.ts` (línea 70 acepta aterrizar en `/consola`), `e2e/tests/consola-accesibilidad.spec.ts`
  (sala agregada a `PANTALLAS`) y `e2e/tests/consola-sala.spec.ts` (nuevo, crea el aviso vía
  `enLaAplicacion` de `e2e/tests/tinker.ts`). Van con la tarea I2 (§3.1).

**Grupo B, fase 4.3 T4/T7/T8 (a medias):**
- `app/Support/Csp/PoliticaBase.php` + `tests/Feature/CabecerasDeSeguridadTest.php`,
  `tests/Feature/PoliticaDeSpatieTest.php`, `tests/Feature/Sitio/PoliticaDeContenidoDeLaLandingTest.php` → T4.
- `app/Enums/CuandoOcurrio.php`, `database/migrations/2026_09_22_110000_agregar_cuando_y_ocurrido_en_a_incidentes.php`,
  `docs/migraciones/2026-09-22-cuando-ocurrido-en-incidentes.sql.txt`, `tests/Feature/Publico/CuandoOcurrioTest.php`,
  `app/Data/Publico/FormularioDeDenunciaData.php`, `app/Http/Requests/RegistrarDenunciaRequest.php`,
  `app/Models/Incidente.php` (1 línea), `resources/js/publico/components/denuncia/Formulario.tsx`
  y `.test.tsx`, `resources/js/publico/pages/Denuncia.test.tsx`, `e2e/tests/publico-accesibilidad.spec.ts`,
  `resources/js/consola/types/generated.d.ts` → T7.
- `database/migrations/2026_09_22_120000_agregar_grupo_ayuda_y_desvio_a_tipos_incidente.php`,
  `docs/migraciones/2026-09-22-grupo-ayuda-desvio-tipos-incidente.sql.txt`, `app/Models/TipoIncidente.php`,
  `app/Data/Publico/TipoOfrecibleData.php`, `database/seeders/TiposIncidenteSeeder.php`,
  `tests/Feature/Publico/CatalogoOrdenadoTest.php` → T8.
- **Ojo con la numeración:** ya existe `2026_09_22_110000_crear_calles.php`. Dos migraciones con el mismo
  timestamp dejan el orden al azar: renombrar la de `cuando` a `2026_09_22_160000_…` y la de grupo a
  `…_170000_…` (siguientes libres; revisar `ls database/migrations | grep 2026_09_22`), y regenerar sus SQL.
- Los SQL de revisión de este grupo pueden estar escritos a mano: regenerarlos con §2.4.

**Grupo C, fase 4.5 T1 servidor (a medias):**
- `database/migrations/2026_09_22_130000_agregar_custodia_a_fotos_de_terreno.php` (**choca de timestamp
  con `2026_09_22_130000_crear_incidente_apoyos.php`**: renombrar), `docs/migraciones/2026-09-22-custodia-fotos-de-terreno.sql.txt`,
  `app/Support/Terreno/SelloDeCaptura.php`, `app/Services/Terreno/FotoDeTerreno.php`,
  `app/Models/ProcedimientoFoto.php`, `app/Http/Controllers/Api/ProcedimientoController.php`,
  `app/Http/Controllers/Api/CamaraController.php` (la captura del NVR usa la misma cadena de custodia),
  `app/Models/TurnoVehiculo.php`, `config/despacho.php`, `tests/Feature/CustodiaDeFotosTest.php`.
- Posible parte de T2 mezclada (`PatrulleroController.php`, número de la central en `GET /turno`): separar
  por tarea al commitear.

**Grupo D, fase 4.5 T5 app (a medias):**
- `resources/app-terreno/ajustes.ts`, `version.ts`, `ui/dialogo.ts`, `ui/Ayuda.tsx`, `ui/LlamarALaCentral.tsx`,
  `ui/PieDeVersion.tsx`, `ui/PrimeraVez.tsx` y sus `.test.tsx`, `turno-central.test.ts`, y cambios en
  `tipos.ts`, `turno.ts`, `ui/iconos.tsx`, `ui/terreno.css`. El agente llegó a ver el ROJO y empezó la
  implementación. Completar según el plan 4.5 Task 5.
- Si se agregan campos al store de `turno.ts`, agregarlos también a `estadoDeUnTurnoUsado()` en
  `resources/app-terreno/borrado-al-salir.test.ts` (candado de `salir()`).

### 3.1 Consola en tiempo real: cerrar la entrega 1

Plan: `docs/superpowers/plans/2026-09-22-consola-tiempo-real-entrega-1.md`.

1. **I2 (E2E en navegador)** — `e2e/tests/consola-sala.spec.ts` + sala en `consola-accesibilidad.spec.ts`.
   Hoy pasan 12 de 13: axe claro y oscuro de la sala ✓, aviso en vivo sin recargar ✓, teclado a la
   primera tarjeta ✓, atajos `?`/`Esc`/`2`/`3` ✓. **Falla uno:** «descartar abre un modal que atrapa el
   foco…»: al tabular 8 veces dentro del modal de descartar, el foco sale del `<dialog>`
   (`resources/js/consola/components/ui/Modal.tsx`, usado por `ModalDeMotivo.tsx`). Es un bug real de
   accesibilidad (WCAG 2.4.3). Investigar: `showModal()` debería hacer inerte el resto; revisar si el
   modal se abre con `show()` en algún camino, o si el foco sale a la barra de URL/`body` al pasar el
   último control (en ese caso atrapar el foco en `alPulsarTecla` con Tab/Shift+Tab cíclico).
   Recordar el gotcha: `offsetParent` es `null` en elementos `position:fixed`, no usarlo para decidir
   visibilidad. Arreglar, reproducir en verde, contraprueba, y commitear I2 con el mensaje del plan.
   Correr: `env -C $N/e2e BASE_URL=http://127.0.0.1:8060 npx playwright test consola-sala consola-accesibilidad --reporter=list --retries=0`.
2. **Capturas** de la sala: escritorio y móvil (390 px) × claro y oscuro en
   `.superpowers/sdd/capturas-sala/` (git-ignorado), y medir LCP e INP de `/consola/sala` (objetivo LCP
   < 2,5 s, INP < 200 ms). Reemplazar los `<PENDIENTE: lo mide I2>` de `docs/PENDIENTE.md` y
   `docs/DESPLIEGUE.md` con los valores reales.
3. **I1 (batería):** suite completa Pest, PHPStan, Pint, Vitest, tsc, node, build, bundle y E2E web.
   Todo verde antes de seguir.
4. **Pendiente conocido:** `app/Http/Controllers/DenunciaCiudadanaController.php:171` emite
   `IncidenteCreado::dispatch($incidente)` sin protección. Con `ShouldBroadcastNow` (S7), un Reverb caído
   o colgado (el SDK espera 30 s) hace que el vecino reciba 500 **después** de guardarse la denuncia.
   Envolver igual que en `CamaraController` y `CreateIncidente` (commit `aba8d4c`):
   `AvisoEnVivo::intentar(fn () => IncidenteCreado::dispatch($incidente), "incidente {$incidente->folio} creado");`
   con test que simule el broadcaster lanzando y compruebe que la denuncia responde con folio.
5. Entregas 2 a 5 de la consola: solo están esbozadas en el spec §3. **No implementar** sin plan escrito.

### 3.2 Fase 4.3 «La dirección, de punta a punta»

Plan: `docs/superpowers/plans/2026-09-22-fase4-3-direccion.md`. Hechas T1 (teselas), T2 (tabla
`calles`), T3 (`GET /denuncia/calles`), T5 (mapa con pin en React, commit `9bb3f10`).

- **T4** CSP pública sin ningún origen externo (a medias, §3.0 grupo B).
- **T6** el camino sin JavaScript también sabe de calles (sin autocompletar) y «Cuándo». Respetar la
  paridad de los dos caminos.
- **T7** servidor + vistas: «Cuándo ocurrió», `pin_movido` y las props nuevas (a medias).
- **T8** servidor + vistas: categorías con grupo (`<optgroup>`), ayuda y aviso de desvío (a medias).
  Decisión ya tomada: desvío a 149/1455 sin bloquear el envío; textos de ayuda como BORRADOR en el seeder.
- **T9** `/ubicacion/{token}` con dos vías y solo el folio (decisión E-P9).
- **T10** el geocodificador tiene puerta y deja rastro (`--confirmar` + traza).
- **T11** el mapa del panel (`resources/js/mapa.js`) usa las teselas propias y la bandeja «Sin ubicar»
  ofrece «Ubicar».
- Cierre: CHANGELOG, CLAUDE.md, E2E públicos (`publico-*.spec.ts`) y capturas claro/oscuro de
  `/denuncia` y `/denuncia/sin-javascript` (el carril 4.4 cambió esta última a `publico.css`: verificar
  que se vea igual).

### 3.3 Fase 4.5 «Terreno, ronda 2»

Plan: `docs/superpowers/plans/2026-09-22-fase4-5-terreno-ronda-2.md`. Dos carriles: servidor y app.

| Task | Qué | Carril |
|---|---|---|
| 1 | Cadena de custodia de la foto: sin EXIF (re-codificar con GD), `sha256`, sello de captura | servidor (a medias) |
| 2 | Número de la central y versión mínima en `GET /turno` | servidor |
| 3 | Ruta hasta el incidente por OSRM (M2) y ETA en el panel; OSRM por configuración, nunca del cliente | servidor |
| 4 | Estado de señal derivado (al día / retrasada / sin señal) y H5 | servidor |
| 5 | «Llamar a la central», versión en el pie, primera ejecución y hoja de ayuda | app (a medias) |
| 6 | «Lo de hoy» en `GET /turno` | servidor |
| 7 | Aviso que insiste (0 s, 60 s, 180 s) y se calla al aceptar | app |
| 8 | Batería con la posición (servidor + panel) | servidor |
| 9 | Distancia y minutos en la tarjeta, batería en el reporte, tema y trío anunciado | app |
| 10 | Galería del procedimiento | servidor + app |
| 11 | Desenlace tipificado en el cierre: crea el enum `Desenlace`. Enchufar `desenlace?->label()` en `app/Support/Publico/EstadoParaElVecino::motivo()` (el carril 4.4 dejó marcado dónde) | servidor |
| 12 | Cierre sin teclear: desenlace y respuestas rápidas en el APK; texto del cierre sin señal | app |
| 13 | Revocar acceso de terreno desde el panel (Filament, con policy y motivo) | servidor |

Recordar: el rol `patrullero` se comprueba en cada petición; los apoyos (fase 4.4) no tienen
transiciones; toda clave nueva de `GET /turno` va también en `resources/app-terreno/tipos.ts` y la
compara `ContratoDeTiposDeTerrenoTest`. Tras la app: `npm run app:build` + E2E bundle.

### 3.4 Fase 4.7 «Terreno, ronda 3»

Plan: `docs/superpowers/plans/2026-09-22-fase4-7-terreno-ronda-3.md`. Detalle para 4.7a:

1. El cierre de turno viaja sellado (`cliente_id` idempotente por turno) y se encola.
2. Versión mínima del APK (HTTP 426), **apagada por defecto** hasta repartir el APK firmado.
3. Otras patrullas, la lista (por código de móvil, nunca personas).
4. Puntos de control de ronda por geocerca (revalidación contra el rastro).
5. Checklist de inicio de turno.

4.7b está solo como esquema: no implementar sin plan detallado.

### 3.5 Fase 4.8 Retiro de Filament operativo

Plan: `docs/superpowers/plans/2026-09-22-fase4-8-retiro-filament-operativo.md`. T1 hecha. **T3 (menú por
rol) y T4 (borrado definitivo) NO se hacen ahora**: van un mes después de encender `consola-react` en
producción. No tocar.

### 3.6 Fase 4.9 Visión y cámaras

Todo el código está. Queda:
- **T1** (spike de exactitud del OCR sobre 30 fotos reales): espera fotos y consentimiento de César. No
  inventar.
- Verificación en navegador de la miniatura de captura en Filament y de «Ver original» (capturas
  claro/oscuro, contraste por píxel con `e2e/tests/contraste.ts`).
- Imagen `vision`: construye y ambos motores infieren sin red (`docker build -t seguridad-graneros-vision:local $N/vision`).

### 3.7 Puente de cámaras (`~/Dev/dahua-bridge`)

Rama `feat/puente-de-camaras`, 3 commits sobre `develop`, 234 tests y ruff verdes, sin push. Pendientes:
- Latido propio de los streams de cámaras para el healthcheck del contenedor `camaras-bridge` (hoy
  `healthcheck: disable: true`).
- **Riesgo latente anotado:** `dahua_bridge/eventstream.py` (relojes) usa `iter_lines()` sin
  `chunk_size=1`: `requests` junta 512 bytes antes de entregar una línea. En cámaras causaba 5 s de
  atraso (arreglado en `a8da3ca`). En relojes hoy funciona porque los eventos son largos. Es decisión
  de César si se toca; no tocar sin pedirlo.
- Tomar/soltar `sesion` en ese repo. No leer `config.yml`.

---

## 4. Revisión antes de dar una fase por cerrada

Al terminar cada fase (4.3, 4.5, 4.7, y la consola entrega 1 con I1/I2), antes de declararla lista:

1. Batería completa en verde (§2.2), con la salida pegada.
2. Revisión independiente de la rama de esa fase: seguridad (IDOR, autorización por recurso, rol en
   cada petición, CSP, SSRF), Ley 21.719, accesibilidad en navegador (4 capturas: escritorio y móvil ×
   claro y oscuro; teclado; contraste por píxel), rendimiento (N+1, INP). En las rondas anteriores esta
   revisión encontró defectos reales **siempre** (custodia que borraba en silencio, rol perdido al sacar
   rutas de un middleware, `retry_after` menor que el timeout del job). No saltarla.
3. `CHANGELOG.md`, `CLAUDE.md` (si cambia una regla), `docs/PENDIENTE.md` y `docs/DESPLIEGUE.md` al día.

---

## 5. Lo que NO hace el agente (es de César)

- Push, PR, merge de `fase4-completar` a `develop` y de `develop` a `main`. Cuando César lo pida: merge
  ff de `fase4-completar` en `develop` del checkout principal, `composer install`, `migrate`, build y
  suite, y recién ahí push.
- Despliegue a producción (runbook en `docs/DESPLIEGUE-POST-MAIN.md` y `docs/DESPLIEGUE.md`): dominio,
  keystore y 4 secretos `ANDROID_*`, environment `apk-firmado`, imágenes `transcriptor` y `vision`,
  teselas, SQL de migraciones revisado a mano.
- Encender interruptores en producción (`grabacion-de-terreno`, `patente-por-foto`,
  `difuminado-de-caras`, `eventos-de-camaras`, `consola-react`).
- Jornada en teléfono real (audio, GPS de fondo, WER del transcriptor).
- Decisiones abiertas: listadas en `docs/PENDIENTE.md` (secciones de cada fase) y en el §9 del spec de
  visión (D-1 a D-9), más: el texto de la transcripción sobrevive a la purga del audio (decidir por
  escrito), consulta a Jurídica por la Ley 21.802 y el audio.

---

## 6. Orden recomendado

1. §3.0 grupo A y §3.1 (cerrar la consola: arreglar el foco del modal, I2, capturas, I1, envolver
   `IncidenteCreado` en la denuncia).
2. §3.0 grupo B y §3.2 (fase 4.3 completa) → revisión §4.
3. §3.0 grupos C y D y §3.3 (fase 4.5 completa) → revisión §4.
4. §3.4 (fase 4.7a) → revisión §4.
5. Batería final completa sobre `fase4-completar` y actualizar la memoria del proyecto
   (`~/.claude/projects/-home-cesar-Dev/memory/project_migracion_seguridad_graneros_cli.md`).
6. Avisar a César que está listo para merge y push. No pushear.
