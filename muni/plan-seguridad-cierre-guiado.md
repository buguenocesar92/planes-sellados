# Plan: F5 — cierre guiado

Cerrar un incidente como «resuelto» exige decir cómo terminó (el motivo tipificado, `Desenlace`) y ofrece las `PlantillaCierre` del tipo: servidor de la consola, modal de la sala, panel y app de terreno.

(Sellado sin crítica de DeepSeek: ARQ_CRITICA_PLAN=0, DeepSeek está sin saldo.)

## Diagnóstico

- Panel: `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:1163-1240` ya exige `desenlace` y ofrece plantillas. No necesita cambio de producto: sólo candado de test.
- Consola, servidor: `app/Http/Controllers/Consola/AccionesDeSalaController.php:249-269` valida `desenlace` y `unidad` como `nullable`: se puede cerrar sin motivo.
- Consola, modal: `resources/js/consola/components/sala/ModalDeMotivo.tsx` ofrece «Sin tipificar» y, si el catálogo no carga, deja cerrar sin motivo (`:13-15`, `:121-125`, `:157-162`). Usos con `urlDePlantillas`: sólo «Resolver» en `Tablero.tsx`. El mismo modal sirve a «Cancelar» y a `ColaDeAvisos` (no cambian).
- Terreno, servidor: `app/Http/Controllers/Api/PatrulleroController.php:471-545` acepta `desenlace` nulo. **DEBE SEGUIR ACEPTÁNDOLO**: la cola sin señal del APK descarta un 422 (`app/Enums/Desenlace.php:22-27`) y el cierre se perdería con la patrulla ocupada. `incidenteComoArray()` (`:1275`) manda `desenlaces` y no las plantillas.
- Terreno, app: `resources/app-terreno/ui/IncidenteAsignado.tsx:225-241,380-520` y `turno.ts:3445-3498` dejan resolver sin elegir desenlace. El catálogo viaja con el incidente, así que está disponible sin señal.
- `Despachador::resolver()` (`app/Services/Despacho/Despachador.php:317`) recibe `?Desenlace`; un cierre sin tipificar no deja más huella que el null.
- `PlantillaCierre::scopeActivas` y el filtro por tipo ya existen (`PlantillasCierreController.php:33`). Las plantillas no llevan datos personales (`PlantillaCierreForm.php`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Se endurecen validaciones existentes y se manda un catálogo más en un payload que ya existe.

## Tarea 1 — servidor: motivo obligatorio en la consola, plantillas en terreno, huella del cierre sin tipificar

Archivos: `AccionesDeSalaController.php`, `PatrulleroController.php`, `Despachador.php`, `resources/app-terreno/tipos.ts` (sólo el tipo nuevo, por `ContratoDeTiposDeTerrenoTest`), `tests/Feature/CierreGuiadoTest.php` (nuevo) y los tests existentes que cierran por la consola sin desenlace.

- Consola `resolver`: `desenlace` => `required` + `Rule::enum`; `unidad` => `required_if:desenlace,derivado` (además de `nullable` + enum). Mensajes: «Elige cómo terminó el incidente.» y «Elige a qué unidad se derivó.», conservando los de catálogo para un valor inválido (mensajes por regla). 422 JSON con `errors.desenlace`.
- Terreno `resolver`: NO cambia su validación. Sigue respondiendo 200 sin `desenlace`.
- `Despachador::resolver()`: si `$desenlace === null`, dentro de la misma transacción deja `activity('despacho')->performedOn(...)->causedBy($autor)->log('cierre_sin_tipificar')`, sin propiedades (ni nota ni datos de personas). Con desenlace, nada nuevo. Si hay un mapa de etiquetas legibles de eventos de la bitácora `despacho` (buscar `apoyo_sumado` en `app/` y `lang/`), sumar «Cierre sin tipificar».
- `incidenteComoArray()`: clave nueva `plantillas_cierre`: lista de `{id, nombre, texto}` de las ACTIVAS del tipo del incidente, en su orden, sólo con `rol === 'titular'` (lista vacía para apoyo y origen, y si el incidente no tiene tipo). En `tipos.ts`: `plantillas_cierre?: PlantillaDeCierre[]` con su interfaz (opcional, por un servidor anterior).
- Tests `CierreGuiadoTest` (todos completos, con roles reales del `RolesSeeder`, patrón de `AccionesDeSalaTest` y `DesenlaceAlResolverTest`):
  1. Consola sin `desenlace` → 422 con `errors.desenlace`, el incidente sigue en su estado y no hay nota nueva. Con `''` o un valor inventado → 422.
  2. Consola con `derivado` sin unidad → 422 en `unidad`; con unidad → 200 y una derivación.
  3. Consola con `resuelto` → 200, `desenlace` guardado y NINGÚN `cierre_sin_tipificar`.
  4. Terreno sin `desenlace` (APK anterior o cola) → 200, resuelto, patrulla libre, exactamente un `cierre_sin_tipificar` con causer el patrullero y `properties` vacías. Repetir la misma petición no deja otra.
  5. `GET` del turno de la titular trae sólo las plantillas activas del tipo, en orden (no las inactivas ni las de otro tipo); el apoyo recibe `[]`.
  6. Autorización: sin sesión → 401/redirección; patrullero, jefatura sin `despachar_incidente` y gestión de riesgo → 403 en `sala.resolver` y en la ruta de plantillas de la consola; en la API, una patrulla ajena → 403 sin cambiar nada.
  7. Panel: `resolver` sin `desenlace` da error de formulario y no cierra; con un `plantilla_id` de otro tipo no precarga texto ajeno (si `PlantillasDeCierreTest` ya lo cubre, citarlo en `reporte.md` y no repetirlo).

```bash
bash "$S/verificar.sh" cierre-guiado 1 --rojo '/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5/pest.sh tests/Feature/CierreGuiadoTest.php'
bash "$S/verificar.sh" cierre-guiado 1 '/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5/pest.sh tests/Feature/CierreGuiadoTest.php tests/Feature/Consola/AccionesDeSalaTest.php tests/Feature/Consola/PlantillasCierreDeSalaTest.php tests/Feature/DerivacionAlResolverTest.php tests/Feature/DesenlaceAlResolverTest.php tests/Feature/DesenlaceTest.php tests/Feature/PlantillasDeCierreTest.php tests/Feature/ContratoDeTiposDeTerrenoTest.php tests/Feature/ApiPatrulleroTest.php tests/Feature/CronologiaDelCasoTest.php tests/Feature/Strix/AutorizacionDeAccionesTest.php tests/Feature/CierreDelPanicoTest.php'
```

Commit: `feat(cierre): la consola exige cómo terminó el incidente y terreno recibe las plantillas de cierre`.

## Tarea 2 — modal «Resolver» de la sala

Archivos: `ModalDeMotivo.tsx`, `ModalDeMotivo.test.tsx`, y `Tablero.tsx`/`Tablero.test.tsx`/`Sala.test.tsx` si lo exige el contrato.

- Con `urlDePlantillas` (Resolver): «Cómo terminó» va PRIMERO, antes de «Plantilla de cierre», es obligatorio (`required`, asterisco y «(obligatorio)» para lector de pantalla, igual que la unidad), su opción vacía dice «Elige cómo terminó…». Enviar sin elegir: error en texto «Elige cómo terminó el incidente.» con `role="alert"`, `aria-invalid`, `aria-describedby`, foco al campo, y NO se llama a `alConfirmar`.
- Catálogo cargando: el botón de confirmar queda deshabilitado u ocupado y se dice «Cargando opciones de cierre…» en texto (región viva). Error de red o catálogo vacío: mensaje «No se pudieron cargar las opciones de cierre.» y botón «Reintentar» (44 px de alto) que vuelve a pedirlas; no se puede confirmar sin desenlace; la nota escrita no se pierde al reintentar.
- El foco inicial del modal de Resolver es «Cómo terminó» cuando ya está el catálogo, y no se mueve solo si la persona ya está escribiendo.
- «Cancelar» y `ColaDeAvisos` (sin `urlDePlantillas`) quedan idénticos.
- Un 422 del servidor se muestra en texto como hoy. La cabecera del archivo (docblock) se actualiza.
- Tests vitest: obligatorio sin elegir no confirma y anuncia el error; elegir y confirmar entrega `{desenlace, unidad}`; error de red → mensaje y reintento que carga; nota conservada tras reintentar; sin `urlDePlantillas` no aparece «Cómo terminó». Actualizar los existentes que esperaban «Sin tipificar».

```bash
bash "$S/verificar.sh" cierre-guiado 2 --rojo 'npx vitest run resources/js/consola/components/sala/ModalDeMotivo.test.tsx'
bash "$S/verificar.sh" cierre-guiado 2 'npx vitest run resources/js/consola/components/sala resources/js/consola/pages/Sala.test.tsx'
bash "$S/verificar.sh" cierre-guiado 2 'npx tsc --noEmit'
```

Commit: `feat(consola): el modal Resolver pide cómo terminó y deja reintentar si el catálogo no carga`.

## Tarea 3 — app de terreno

Archivos: `resources/app-terreno/ui/IncidenteAsignado.tsx`, `resources/app-terreno/turno.ts`, sus tests, y los E2E `e2e/tests/terreno-desenlace.spec.ts`, `e2e/tests/terreno-a11y-fase4.spec.ts`, `e2e/tests/terreno-en-cola.spec.ts`, `e2e/android/terreno-apk.spec.ts` y `e2e/tests/panel-plantillas-de-cierre.spec.ts` SÓLO donde resuelvan sin elegir desenlace (se corrigen y no se ejecutan: los corre el CI).

- Si el incidente trae catálogo (`desenlaces` no vacío) y no hay uno elegido: «Resolver» deshabilitado y una región viva siempre montada (`role="status"`, clase `campo__ayuda`) dice «Elige cómo terminó para poder resolver.». Sin catálogo (servidor anterior) se comporta como hoy.
- `turno.ts::resolver()`: red de seguridad ANTES de cortar la grabación o confirmar dictados: con catálogo no vacío y sin desenlace válido, `escribir({ aviso: 'Elige cómo terminó antes de resolver.', avisoUrgente: true })` y volver sin encolar. El cuerpo que viaja no cambia. Nota y foto no se pierden. Los cierres YA encolados por una versión anterior se siguen enviando tal cual (no tocar `cola.ts`).
- Plantillas: si `incidente.plantillas_cierre` trae elementos, un grupo «Plantillas de cierre» (`role="group"` con su `aria-label`) con un botón por plantilla (texto visible = `nombre`, `aria-pressed`), que reutiliza `alUsarRespuesta(texto)` y por tanto «Deshacer». Va después de «Cómo terminó» y antes de «Qué pasó»; las respuestas rápidas siguen. La confirmación «Escrito en «Qué pasó».» también vale para ellas. Sin plantillas, el grupo no aparece.
- Los botones miden ≥ 44 px (usar `Boton`), y el estado no depende sólo del color.
- Tests vitest: botón deshabilitado y texto; se habilita al elegir; sin catálogo sigue como hoy; `turno.resolver()` sin elegir no encola ni llama a la red y conserva nota y foto; con elegido el cuerpo es el de siempre; plantilla llena «Qué pasó» y se puede deshacer; apoyo u origen no ven el formulario.

```bash
bash "$S/verificar.sh" cierre-guiado 3 --rojo 'npx vitest run resources/app-terreno/ui/IncidenteAsignado.test.tsx resources/app-terreno/turno-desenlace.test.ts'
bash "$S/verificar.sh" cierre-guiado 3 'flock /tmp/claude-1000/pesado-seg.lock npx vitest run resources/app-terreno'
bash "$S/verificar.sh" cierre-guiado 3 'npx tsc --noEmit'
bash "$S/verificar.sh" cierre-guiado 3 'npm --prefix e2e run typecheck'
```

Si `npm --prefix e2e run typecheck` no puede correr porque faltan las dependencias de e2e, instala con `npm --prefix e2e ci --ignore-scripts` y reintenta.

Commit: `feat(terreno): resolver pide cómo terminó y ofrece las plantillas de cierre del tipo`.

## Tarea final

```bash
bash "$S/verificar.sh" cierre-guiado final '/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5/pest.sh tests/Feature/CierreGuiadoTest.php tests/Feature/Consola/AccionesDeSalaTest.php tests/Feature/DerivacionAlResolverTest.php tests/Feature/DesenlaceAlResolverTest.php tests/Feature/PlantillasDeCierreTest.php tests/Feature/ContratoDeTiposDeTerrenoTest.php tests/Feature/PatrullasDeApoyoTest.php tests/Feature/Demo/GuionRedespachoYDerivacionTest.php tests/Feature/ModalesSinBurbujaNativaTest.php'
bash "$S/verificar.sh" cierre-guiado final 'flock /tmp/claude-1000/pesado-seg.lock npx vitest run resources/js/consola/components/sala resources/app-terreno'
bash "$S/verificar.sh" cierre-guiado final 'npx tsc --noEmit'
bash "$S/verificar.sh" cierre-guiado final '/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5/php.sh ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" cierre-guiado final '/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5/php.sh ./vendor/bin/pint --test $(git diff --name-only --diff-filter=AM d09f331b -- "*.php")'
bash "$S/verificar.sh" cierre-guiado final 'red-team-fuzzer .'
bash "$S/verificar.sh" cierre-guiado final 'universal-pattern-detector --with-semgrep .'
```

Reglas: nunca la suite completa ni `--parallel`; nunca Playwright ni emulador; nunca push; no edites `CHANGELOG.md`; sin datos personales; commits en español con `git commit --only -- <rutas>` sin atribución a IA; no toques otros worktrees ni contenedores.

## Fuera de alcance

- Cancelar, descartar, agrupar y el cierre del pánico (`ReglaDelPanico`).
- Exigir desenlace en la API de terreno (perdería cierres encolados). Nota obligatoria. Migraciones. Valores nuevos en `Desenlace`.
- Versión del APK, `cola.ts`, workflows.

PLAN_LISTO
