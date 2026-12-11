# Plan: bitácora de la consola, ronda de cierre (dev-68, PENDIENTE #17, slug nuevo tras el reinicio)

Rama `bugfix/dev-68-bitacora-consola`. Worktree `~/ai-worktrees/inv-bitacora-consola`. Repo
`Graneros-Municipalidad/inventario-graneros`.

**Por qué un slug nuevo (2-dic).** El carril `inv-bitacora-consola` quedó cortado por el reinicio del Xeon en plena
Tarea 4: su `verificacion.txt` termina con un inicio sin fin y es de solo anexar. Además César fijó reglas nuevas el
2-dic: **nada de carga en el Xeon** (sin Docker, sin stacks, sin suites completas, sin E2E ni builds pesados en local);
el CI corre en GitHub y es la evidencia final. Este plan reemplaza al anterior para lo que falta.

**Ya construido y commiteado en el carril anterior** (no se rehace ni se edita): Tarea 1, tests de aceptación (`8ddc436`);
Tarea 2, `EventoData` legible desde el servidor (`7d277f2`); Tarea 3, `Tabla` apilada por consulta de contenedor
(`b28c31b`). La revisión mide todo el carril desde `d02c215`. El plan original con el detalle de esas tareas está en
`.superpowers/minimax/inv-bitacora-consola/plan.md`; solo se lee, no se toca.

**Trabajo a medias que se encuentra en el árbol:** `resources/js/consola/pages/Eventos.tsx` tiene cambios sin commitear
del constructor cortado (Tarea 4 anterior). Se revisan contra la Tarea 1 de este plan: se conservan si cumplen y se
completan o corrigen si no. No se descartan a ciegas.

## Diagnóstico

`docs/PENDIENTE.md:41` (punto 17): en la bitácora de la consola (`/consola/eventos`) la fecha sale en ISO crudo, hay
textos técnicos o en inglés (`created`, `User #5`) y en 390 px la columna «Detalle» queda fuera de vista hasta desplazar
la tabla. Son tres causas distintas; dos nacen en el servidor.

### (a) Fecha en ISO crudo

- `app/Data/Consola/EventoData.php:39` entrega `fecha` con `toIso8601String()` y nada más; el comentario de la línea 17
  dice «el cliente la ordena y la formatea él», pero el cliente nunca la formatea.
- `resources/js/consola/pages/Eventos.tsx:47`: la columna `fecha` no tiene `contenido`, así que `Tabla` pinta el valor tal
  cual (`Tabla.tsx:103-106`, `String(info.getValue())`).
- El mismo ISO se repite en el nombre accesible del botón (`Eventos.tsx:74`), en el título de la ventana de detalle
  (`Eventos.tsx:133`) y en su cuerpo (`Eventos.tsx:154`). No hay ningún `<time>`.

### (b) Textos técnicos o en inglés

- `app/Data/Consola/EventoData.php:36`: `descripcion` es `$evento->description` sin traducir. De dónde salen los valores:
  - `app/Models/User.php:33` usa `LogsActivity` (`getActivitylogOptions()` en `User.php:56-62`) sin
    `setDescriptionForEvent`: la descripción es el nombre del evento de Eloquent (`created`, `updated`, `deleted`).
    `User` es el único modelo del sistema con ese trait.
  - `app/Http/Controllers/Terreno/RegistroController.php:328` y `:370`: `registro_rechazado` y `consulta_maestro`.
  - Los paquetes municipales registran claves con punto: `mfa.fallido`, `mfa.verificado`, `mfa.rescate_emitido`…
    (`vendor/muni-graneros/laravel-muni-mfa/src/Support/DesafioMfa.php:62,126`) y `supresion.aplicada`,
    `rectificacion.fallida`, `bloqueo.aplicado`… (30 claves en total, todas con la forma `ambito.suceso_con_guiones`).
  - El resto ya está en español (`ingreso`, `ingreso fallido`, `cambio de roles`, `acta de cargo generada`…) y no se toca.
- `app/Data/Consola/EventoData.php:59`: `sujeto` es `class_basename($tipo).' #'.$subject_id` → `User #5`,
  `DocumentoInventario #12`: el nombre de la clase en inglés y el id interno.
- El panel Filament ya traduce lo mismo por su cuenta (`app/Filament/Widgets/MovimientoReciente.php:70-72` y `:149`,
  `app/Filament/Resources/ActivityResource.php:56` y `:72`): la consola es la única vista de la bitácora sin traducir.
- Lado servidor completo: `app/Http/Controllers/Consola/EventosController.php:91-93` entrega
  `EventoData::collect($this->ultimosEventos())`; la consulta (`:110-133`) carga solo `causer`. No hace falta tocar el
  controlador: el defecto está entero en la Data class.

### (c) «Detalle» fuera de vista en 390 px

- `resources/js/consola/components/ui/Tabla.tsx:148`: `<table className="w-full min-w-[40rem] …">` fuerza 640 px de
  ancho. En una ventana de 390 px el contenedor (`Tabla.tsx:142-146`, `overflow-x-auto`) mide unos 358 px, así que la
  tabla desborda y la última columna —«Detalle», `Eventos.tsx:51-56`, la única con un control— queda a la derecha, fuera
  de la vista. El propio comentario del componente lo asume (`Tabla.tsx:24`: «El contenedor scrollea en horizontal»).
- WCAG 1.4.10 (reflow) pide que el contenido se lea en 320 px CSS sin desplazamiento en dos dimensiones. Una tabla de
  datos puede quedar exenta, pero acá la columna oculta lleva el único control de la fila.
- `Eventos.tsx:56` le da a esa columna `w-px whitespace-nowrap`, pensado para la rejilla.
- `Tabla` solo la usa `Eventos.tsx` (y sus tests).

### Restricciones que el arreglo no puede romper

- `e2e/tests/consola-accesibilidad.spec.ts:326-332` exige que la bitácora siga siendo una `<table>` visible con
  `th[aria-sort]` y un `<button>` de orden dentro; `:378-429` exige `[aria-haspopup="dialog"]` por fila, foco atrapado,
  `Esc` y devolución del foco. Ese archivo bloquea el merge (`.github/workflows/ci.yml:359`,
  `npx playwright test accesibilidad`) y **no se edita**.
- `tests/Feature/Consola/TiposGeneradosAlDiaTest.php`: `resources/js/consola/types/generated.d.ts` tiene que coincidir
  con lo que generan las Data classes. Los tipos TS no se escriben a mano.
- `resources/js/consola/components/ui/Tabla.test.tsx` (caso «el contenedor que scrollea…») exige que la región conserve
  `overflow-x-auto` y `relative`.
- CSP de la consola: sin `style="…"` en el marcado ni prop `style` de React. Solo clases de Tailwind.

### Decisiones del arquitecto

1. **La fecha legible la formatea el servidor**, en la zona horaria de la aplicación (`config('app.timezone')`,
   `America/Santiago`), con meses abreviados propios y sin punto: «1 dic 2026, 14:05». No se usa `Intl` en el navegador
   (depende de la zona horaria del equipo y de la versión de ICU: Node y Chrome no formatean igual) ni el locale de Carbon
   (`MMM` en `es` trae punto). `fecha` sigue en ISO 8601: es lo que va en `dateTime` y por lo que ordena la columna.
2. **Ley 21.719, minimización.** Hoy la consola muestra del sujeto el tipo y el id, y del autor el nombre
   (`EventoData.php:38`). El nombre de la cuenta **afectada** no viaja hoy y **no viaja** con este cambio. Para una cuenta
   el sujeto pasa a ser «Usuario», sin id interno y sin rol (cargar el rol de un tercero sería un dato nuevo y una
   consulta por fila). Costo aceptado: dos eventos sobre cuentas distintas no se distinguen en la lista de la consola; el
   panel Filament conserva ese detalle para quien tiene acceso a él. `autor` no cambia.
3. **Una sola `<table>` que cambia de `display`**, no un segundo listado para móvil: el spec de accesibilidad exige la
   tabla, y dos marcados duplicarían los botones `aria-haspopup`. El cambio de vista lo decide el **ancho del contenedor**
   (consulta de contenedor de Tailwind 4, `@container` + variantes `@max-[40rem]:`/`@min-[40rem]:`), no el de la ventana:
   la tabla se apila exactamente cuando no caben los 40rem que antes forzaba.
4. **Roles ARIA explícitos** (`table`, `rowgroup`, `row`, `columnheader`, `cell`): al cambiar el `display` de `<table>`,
   `<tr>` y `<td>` hay navegadores que dejan de exponerlos como tabla. Mismo criterio que `Modal.tsx:149`
   (`role="dialog"` explícito sobre `<dialog>`).

### Qué verificó el arquitecto y qué no

- Verificado: `tsc --noEmit` de `e2e/` con el spec nuevo en su sitio (sin errores); `php -l` y Pint sobre el test de
  Pest (sin cambios); `php artisan typescript:transform` dentro de la imagen con `en-imagen.sh` (corre y no cambia nada
  sobre `develop`); la compuerta de patrones sobre este plan.
- **No corrido por el arquitecto:** ninguno de los tests de aceptación (Pest, Vitest, Playwright). La sesión era solo de
  planificación y el Xeon estaba saturado al escribir esto (carga 42, cupo de `carga-segura` lleno): el trabajo quedó en
  la fila sin arrancar y se retiró. Los rojos esperados de la Tarea 1 salen de leer el código, no de una corrida. La
  Tarea 1 los corre antes de tocar código: si un test falla por algo ajeno al diagnóstico (error de sintaxis o de
  arranque del test, sesión, 403, assets, una violación de axe que no es de la bitácora) o si ya está en verde sin
  arreglo, se escribe `bloqueo.md` con la salida literal y se para. No se «arregla» el test.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son tres arreglos de causa: dos tablas de traducción y un formato de
  fecha dentro de la Data class que ya existe, y clases CSS más dos atributos en un componente. Las reglas de traducción
  son datos (constantes), no comportamientos intercambiables: un Strategy o un Adapter para cuatro reglas fijas sería
  anticipación. Hay un solo consumidor de `Tabla` y una sola Data class, no tres casos ni un acoplamiento que desarmar.


## Reglas de entorno (sin excepción)

```bash
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
VITEST='~/bin/carga-segura inv-bit -- npx vitest run'
```

- **Sin Docker** de ningún tipo (ni `docker`, ni `tools/dev/test-aislado.sh`, ni `en-imagen.sh`, ni `stack.sh`). Este
  plan no tiene sección `## Docker permitido`.
- **Localmente solo los comandos de verificación de la Tarea 1**, literales, por `~/bin/carga-segura`. Nada de suites
  completas, Pest, PHPStan, Playwright, `npm run build` ni escáneres: eso lo corre el CI de GitHub.
- Prohibido definir o subir `CARGA_MAX_*`/`CARGA_MEM_*`, tocar `~/bin/carga-segura`, `.githooks/`, `.env*`, saltarse
  hooks (`--no-verify`) o envolver comandos en scripts para pasar un hook.
- No se instala nada; no se edita nada dentro de `vendor/` ni `node_modules/` (comparten inodos con otro worktree).
- No se edita nada bajo `.superpowers/` salvo lo que escribe `verificar.sh` y `bloqueo.md`. `verificacion.txt` es de
  solo anexar: una verificación interrumpida se repite como entrada nueva.
- Los tests de aceptación (`Eventos.test.tsx`, `Tabla.test.tsx`, `BitacoraLegibleTest.php`,
  `e2e/tests/accesibilidad-consola-bitacora.spec.ts`) **no se editan**. Si uno parece imposible, `bloqueo.md` y se para.
- Commit local con `git commit --only -m "…" -- <rutas>`, mensaje en español con el porqué, **sin atribución a ninguna
  IA**. Sin push y sin PR: los hace el arquitecto.

## Tarea 1


**`Eventos` muestra la fecha legible en un `<time>`.**

Archivo: modificar `resources/js/consola/pages/Eventos.tsx`.

- Columna `fecha` (`Eventos.tsx:47`): conserva `clave: 'fecha'` (se ordena por el ISO) y gana `contenido`: si
  `evento.fecha === ''`, el texto `evento.fechaLegible`; si no, `<time dateTime={evento.fecha}>{evento.fechaLegible}</time>`.
  Un componente local del mismo archivo (se usa dos veces: en la celda y en la ventana de detalle); no se crea un archivo
  nuevo.
- Nombre accesible del botón (`:74`): `Ver detalle del evento del ${evento.fechaLegible}`; sin fecha,
  `Ver detalle del evento sin fecha`. El texto visible sigue siendo «Ver detalle» y el nombre empieza por él (WCAG 2.5.3).
- Título de la ventana (`:133`): `Evento del ${detalle.fechaLegible}`; sin fecha, `Evento sin fecha`.
- Cuerpo de la ventana (`:154`): el mismo `<time>` (un solo `<time>` dentro del diálogo).
- Filtro (`:93`): la cadena en la que se busca incluye `fechaLegible` además de lo de hoy (`fecha`, `descripcion`,
  `sujeto`, `autor`).
- No se formatea ninguna fecha en el cliente (`Intl`, `Date`, `toLocale*`): el texto viene del servidor.
- No cambian las columnas, sus títulos, el `aria-haspopup="dialog"`, el `aria-live`, ni el `Modal`.
- Los tipos salen de `App.Data.Consola.EventoData` (generado en la Tarea 2): no se declara ninguna interfaz a mano para
  el evento.

Verificación:

```bash
bash $S/verificar.sh inv-bitacora-consola-r2 1 "$VITEST resources/js/consola/pages/Eventos.test.tsx resources/js/consola/components/ui/Tabla.test.tsx"
bash $S/verificar.sh inv-bitacora-consola-r2 1 '~/bin/carga-segura inv-bit -- npx tsc --noEmit'
```

Salida esperada: los dos archivos de Vitest en verde (8 + 11 casos); `tsc --noEmit` sin salida y código 0.

Criterios de aceptación:

- Los tests pasan sin editarlos.
- Commit local con `git commit --only -- resources/js/consola/pages/Eventos.tsx`.


## Verificación final (la corre el arquitecto, no el constructor)

El arquitecto hace push de la rama, abre el PR a `develop` y registra la evidencia con:

```bash
bash $S/verificar.sh inv-bitacora-consola-r2 final 'gh pr checks <N> --watch --fail-fast -R Graneros-Municipalidad/inventario-graneros'
```

Aceptación: todos los checks en `pass`/`skipping` (Pint + Pest con PHPStan, Playwright E2E con el spec
`accesibilidad-consola-bitacora` y `consola-accesibilidad`, Trivy) y `headRefOid` igual al HEAD revisado.

## Fuera de alcance

- `app/Http/Controllers/Consola/EventosController.php`, `app/Models/User.php`, `app/Listeners/RegistrarAcceso.php`, los
  controladores de terreno y los paquetes `muni-graneros/*`: las descripciones se traducen al mostrarlas, no se cambia lo
  que se guarda en la bitácora (rompería el historial y los filtros del panel).
- El panel Filament (`ActivityResource`, `MovimientoReciente`): ya traduce por su cuenta; unificar las dos traducciones
  es otra tarea.
- Mostrar el nombre o el rol de la cuenta afectada, o cualquier dato de `properties`: decisión de minimización
  (Ley 21.719). Si César quiere distinguir cuentas en la consola, se decide aparte y con base de licitud escrita.
- La barra superior (`Marco.tsx`, `consola.css`): es del carril `consola-foco-cabecera`. Si en 390 px la **página**
  desborda por la barra y no por la tabla, es `bloqueo.md`, no un arreglo acá.
- 320 px de ancho (el mínimo de WCAG 1.4.10) y el zoom al 400 %: el spec mide 390×844 y 1280×800, que es lo pedido. Se
  puede medir a mano e informar; no se agregan casos al spec.
- El orden de la columna «Fecha» alrededor del cambio de hora (el ISO lleva desplazamientos distintos y se ordena como
  texto): defecto previo, se informa.
- `consola-accesibilidad.spec.ts`, `Modal.tsx`, `Boton.tsx`, `Campo.tsx`, `Escritorio.tsx`, `SelectorDeTema`.
- `docs/PENDIENTE.md`, `CHANGELOG.md`, `README.md`: los lleva la sesión de documentación de dev-68 al integrar.
- Dependencias nuevas (npm o Composer), cambios de versión, `.github/workflows/**`, `.githooks/**`, archivos de entorno,
  `phpunit.xml`, `playwright.config.ts`, `vitest.config.ts`.
- Push, PR, limpieza del worktree: los hace el arquitecto después del APROBADO.

PLAN_LISTO
