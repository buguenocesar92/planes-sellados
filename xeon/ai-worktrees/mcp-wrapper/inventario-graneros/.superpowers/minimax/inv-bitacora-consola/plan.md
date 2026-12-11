# Plan: la bitácora de la consola, legible y sin desplazamiento horizontal (dev-68, PENDIENTE #17)

Rama `bugfix/dev-68-bitacora-consola`, desde `origin/develop` @ `1c08029`. Worktree `~/ai-worktrees/inv-bitacora-consola`.
Actualización del 1-dic (antes de construir, ronda 0): se fusionó `origin/develop` @ `1c9b446` (PR #5, escape de fórmulas de la
planilla DAF; el #10 ya estaba en `1c08029`). El merge toca solo `app/Services/Inventario/**`, `app/Support/Inventario/**` y
sus tests: ningún archivo:línea de este plan cambió y los tres locks quedaron iguales. El plan se vuelve a sellar sobre el
commit del merge para que la revisión mida solo el diff del carril.
Corrección del 1-dic, 21:50 (ronda 0, tras el `bloqueo.md` del primer rojo): el helper `registroDeBitacora()` del
borrador de Pest asignaba `created_at` en UTC; Eloquent lo guarda como texto sin zona y lo relee en la zona de la
aplicación, así que el instante se corría tres horas y «conserva la fecha ISO» y «14:05» no podían pasar con ninguna
implementación. El borrador ahora pasa la fecha a `config('app.timezone')` antes de asignarla (como quedan los registros
reales). Ninguna aserción cambió. El constructor vuelve a copiar el borrador y rehace la Tarea 1 desde el `cmp`.
Manda la skill `inertia-react-design` (todo lo de pantalla vive bajo `/consola`). Repo municipal: nada de datos reales,
solo los del seeder y sintéticos.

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

## Preparación (común a todas las tareas)

Variables y comandos literales. **Se usan tal cual** en `verificar.sh` (la compuerta indexa por tarea y comando
literal: no se renombran ni se reescriben).

```bash
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
A=.superpowers/minimax/inv-bitacora-consola
PEST='~/bin/carga-segura inv-bit -- tools/dev/test-aislado.sh inv_bit'
VITEST='~/bin/carga-segura inv-bit -- npx vitest run'
EN_IMAGEN='~/bin/carga-segura inv-bit -- bash .superpowers/minimax/inv-bitacora-consola/en-imagen.sh'
E2E='~/bin/carga-segura inv-bit -- bash -c "cd e2e && BASE_URL=http://127.0.0.1:8047 npx playwright test --config ../.superpowers/minimax/inv-bitacora-consola/pw.config.cjs accesibilidad-consola-bitacora --project=chromium"'
E2E_CONSOLA='~/bin/carga-segura inv-bit -- bash -c "cd e2e && BASE_URL=http://127.0.0.1:8047 npx playwright test --config ../.superpowers/minimax/inv-bitacora-consola/pw.config.cjs consola-accesibilidad --project=chromium"'
```

Reglas de entorno, sin excepción:

- **Todo lo pesado pasa por `~/bin/carga-segura`**, un trabajo a la vez, sin anidar. **Prohibido** definir, exportar o
  subir cualquier variable `CARGA_MAX_*` o `CARGA_MEM_*`, editar `~/bin/carga-segura` o `~/.config/carga-segura.max`. Si
  la fila tarda, se espera.
- **Prohibido tocar `.githooks/`, `.env`, `.env.example`, `.env.testing`** y cualquier archivo de entorno, y saltarse
  hooks (`--no-verify`). El stack del carril recibe su configuración por variables del contenedor (`stack.sh`).
  `tools/dev/test-aislado.sh` crea por su cuenta un `.env` vacío si no existe: eso no se edita ni se commitea.
- `vendor/`, `node_modules/` y `e2e/node_modules/` ya están en el worktree (árboles de enlaces duros desde
  `~/ai-worktrees/inv-verif-ola3`, locks idénticos). **No se instala nada**: ni `composer install`, ni `npm ci`, ni
  dependencias nuevas. Como comparten inodos con ese otro worktree, **no se edita ni se parchea nada dentro de
  `vendor/` ni `node_modules/`**.
- No se edita nada bajo `.superpowers/` salvo `verificacion.txt` (lo escribe `verificar.sh`) y `bloqueo.md` si hace falta.
  Tampoco los scripts de la skill ni el arnés de revisión.
- Commits locales por tarea con `git commit --only -m "…" -- <rutas>`, mensaje en español con el porqué, **sin
  atribución a ninguna IA**. Sin push, sin PR.
- Los cuatro tests de aceptación del borrador **no se editan**: ni aserciones, ni ventanas, ni nombres. Si alguno parece
  imposible de cumplir, `bloqueo.md` con el motivo exacto y se para.

## Docker permitido

Regla de César del 1-dic: el constructor no usa Docker salvo lo que diga esta sección. **Permitido solo** a través de
`~/bin/carga-segura inv-bit -- tools/dev/test-aislado.sh …` (`$PEST`) y
`~/bin/carga-segura inv-bit -- bash .superpowers/minimax/inv-bitacora-consola/en-imagen.sh …` (`$EN_IMAGEN`), con los
comandos literales del plan. Nada de `docker` directo, `docker compose`, `docker exec` ni `docker run` a mano.

**Los stacks y los E2E los corre el arquitecto, no el constructor:** `stack.sh up`, `stack.sh down`, `$E2E`,
`$E2E_CONSOLA` y el `npm run build && docker exec inv-bit php artisan octane:reload` de la Tarea 5. El constructor salta
esas líneas (no las corre ni las simula) y sigue con lo demás; `npm run build` suelto sí lo corre.
`verificacion.txt` es de solo anexar: no se edita, reordena ni prefija lo ya escrito; una verificación interrumpida se
repite como entrada nueva.

## Tarea 1

**Tests de aceptación en su sitio y en rojo.**

Archivos (copia byte a byte desde `.superpowers/minimax/inv-bitacora-consola/borrador/`):

| Borrador | Destino | |
|---|---|---|
| `BitacoraLegibleTest.php` | `tests/Feature/Consola/BitacoraLegibleTest.php` | nuevo |
| `Eventos.test.tsx` | `resources/js/consola/pages/Eventos.test.tsx` | reemplaza al actual |
| `Tabla.test.tsx` | `resources/js/consola/components/ui/Tabla.test.tsx` | reemplaza al actual (los 5 casos de hoy siguen, más 6 de la vista apilada) |
| `accesibilidad-consola-bitacora.spec.ts` | `e2e/tests/accesibilidad-consola-bitacora.spec.ts` | nuevo; el prefijo «accesibilidad» lo mete en el paso bloqueante de la CI |

```bash
cp $A/borrador/BitacoraLegibleTest.php tests/Feature/Consola/BitacoraLegibleTest.php
cp $A/borrador/Eventos.test.tsx resources/js/consola/pages/Eventos.test.tsx
cp $A/borrador/Tabla.test.tsx resources/js/consola/components/ui/Tabla.test.tsx
cp $A/borrador/accesibilidad-consola-bitacora.spec.ts e2e/tests/accesibilidad-consola-bitacora.spec.ts
```

Qué exige cada uno (resumen; manda el archivo):

- **Pest** (`BitacoraLegibleTest.php`): `EventoData::fromActivity()` traduce `descripcion` (dataset de 14 claves técnicas
  y 7 descripciones en español que quedan intactas), nombra el sujeto en español (`Usuario` sin id;
  `Documento de inventario N.º 12`; `Auditoria recinto N.º 3`; `Sistema`), nunca con `#` ni `User`; entrega
  `fechaLegible` («1 dic 2026, 14:05», doce meses, 24 h, zona de la aplicación) y conserva `fecha` en ISO; un evento sin
  fecha da `fecha: ''` y `fechaLegible: 'Sin fecha'`. Y por HTTP: lo que llega a `/consola/eventos` trae exactamente las
  claves `id, descripcion, sujeto, autor, fecha, fechaLegible`, el alta de una cuenta llega como «creó» / «Usuario», y el
  sujeto no lleva ni el nombre ni el id de la cuenta afectada.
- **Vitest** (`Eventos.test.tsx`): la fecha se pinta legible dentro de `<time dateTime={ISO}>`; el ISO no aparece en el
  texto ni en ningún `aria-label`; un evento sin fecha no pinta `<time>`; la ventana de detalle igual; el filtro busca por
  la fecha legible y sigue encontrando por `2026-12-01`.
- **Vitest** (`Tabla.test.tsx`): roles explícitos; cada celda con `[data-etiqueta-apilada]` (`aria-hidden="true"`) y
  `[data-valor-de-celda]`; la región lleva `@container`; la tabla ya no lleva `min-w-[40rem]`.
- **Playwright** (`accesibilidad-consola-bitacora.spec.ts`): 390×844 y 1280×800, claro y oscuro (4 casos). En cada uno:
  sin desplazamiento horizontal de la página ni de la región de la tabla; el botón «Ver detalle» y el rótulo «Detalle»
  dentro del ancho de la ventana (en 390: las cinco etiquetas por celda visibles; en 1280: la cabecera visible y las
  etiquetas ocultas); las cinco celdas de la primera fila dentro del ancho; los cuatro controles de orden visibles y
  operables con teclado; cada fila con `<time datetime=ISO>` y texto legible, sin ISO a la vista ni en `aria-label`; sin
  `created|updated|deleted|restored`, sin `User #`, ni en pantalla ni en las props de Inertia; la ventana de detalle cabe
  y cierra con `Esc`; axe WCAG 2.2 AA sobre `main` sin violaciones graves.

Verificación:

```bash
bash $S/verificar.sh inv-bitacora-consola 1 "cmp $A/borrador/BitacoraLegibleTest.php tests/Feature/Consola/BitacoraLegibleTest.php && cmp $A/borrador/Eventos.test.tsx resources/js/consola/pages/Eventos.test.tsx && cmp $A/borrador/Tabla.test.tsx resources/js/consola/components/ui/Tabla.test.tsx && cmp $A/borrador/accesibilidad-consola-bitacora.spec.ts e2e/tests/accesibilidad-consola-bitacora.spec.ts"
bash $S/verificar.sh inv-bitacora-consola 1 'cd e2e && npx tsc --noEmit'
bash $S/verificar.sh inv-bitacora-consola 1 --rojo "$PEST tests/Feature/Consola/BitacoraLegibleTest.php"
bash $S/verificar.sh inv-bitacora-consola 1 --rojo "$VITEST resources/js/consola/pages/Eventos.test.tsx resources/js/consola/components/ui/Tabla.test.tsx"
bash $S/verificar.sh inv-bitacora-consola 1 '~/bin/carga-segura inv-bit -- npm run build'
bash $S/verificar.sh inv-bitacora-consola 1 '~/bin/carga-segura inv-bit -- bash .superpowers/minimax/inv-bitacora-consola/stack.sh up'
bash $S/verificar.sh inv-bitacora-consola 1 --rojo "$E2E"
```

Salida esperada:

- `cmp` y `tsc --noEmit`: sin salida, código 0.
- Pest `--rojo`: el comando falla. Fallan los casos de traducción, sujeto y `fechaLegible` (la propiedad no existe) y los
  dos casos HTTP; pasan los de «deja intactas las descripciones que ya están en español», «un evento sin sujeto es del
  sistema» y «conserva la fecha ISO» (9 pasan: 7 + 1 + 1). `verificar.sh --rojo` sale 0.
- Vitest `--rojo`: el comando falla. En `Eventos.test.tsx` pasa solo «cada botón de detalle lleva su texto visible…» y
  «el filtro sigue encontrando por la fecha en números»; en `Tabla.test.tsx` pasan los cuatro primeros casos de hoy y
  fallan «ordena por columna…» (lee `[data-valor-de-celda]`, que aún no existe) y los de «vista apilada» salvo el de la
  fila vacía.
- `npm run build`: `vite build` termina sin errores y deja `public/build/manifest.json` (ignorado por git).
- `stack.sh up`: imprime `ARRIBA tras Ns` (contenedores `inv-bit` e `inv-bit-db`, `127.0.0.1:8047`, base en `tmpfs`
  sembrada con el seeder).
- Playwright `--rojo`: el comando falla: `1 passed` (`auth.setup`) y `4 failed`. En 390×844 el primer fallo es el
  desplazamiento horizontal de la región (≈640 px en ≈358 px); en 1280×800, la fecha («Cada fila debe llevar su fecha en
  un <time>»).
  Si el fallo es otro (403, rebote a `/login`, página en blanco, `main` invisible), **no es el rojo correcto**:
  `bloqueo.md` y se para.

Criterios de aceptación:

- Los cuatro archivos son idénticos al borrador y los tres rojos fallan por las razones del diagnóstico.
- Commit local: `git add` de los cuatro y
  `git commit --only -m "…" -- tests/Feature/Consola/BitacoraLegibleTest.php resources/js/consola/pages/Eventos.test.tsx resources/js/consola/components/ui/Tabla.test.tsx e2e/tests/accesibilidad-consola-bitacora.spec.ts`.

## Tarea 2

**Servidor: `EventoData` entrega la bitácora ya legible.**

Archivos:

- Modificar `app/Data/Consola/EventoData.php`.
- Regenerar `resources/js/consola/types/generated.d.ts` (**con el comando, nunca a mano**).
- **No** se toca `app/Http/Controllers/Consola/EventosController.php` ni `app/Models/User.php`.

Contrato (exacto):

```php
public function __construct(
    public int $id,
    public string $descripcion,
    public string $sujeto,
    public string $autor,
    public string $fecha,
    public string $fechaLegible,
) {}
```

`fromActivity(Activity $evento): self` sigue siendo el único punto de entrada. Reglas, todas en métodos privados
estáticos de la misma clase y con las tablas como constantes privadas (sin clases nuevas, sin archivos de idioma):

1. **`descripcion`**, sobre `(string) $evento->description`, en este orden; la primera que aplica gana:
   1. Mapa exacto: `created`→`creó`, `updated`→`actualizó`, `deleted`→`eliminó`, `restored`→`restauró`,
      `registro_rechazado`→`registro rechazado`, `consulta_maestro`→`consulta del maestro`.
   2. Clave con punto, `/^([a-z]+(?:_[a-z]+)*)\.([a-z]+(?:_[a-z]+)*)$/`: resultado `"{ámbito}: {suceso}"`, donde el
      suceso es el segundo grupo con `_`→espacio, y el ámbito sale del mapa `mfa`→`segundo factor`,
      `supresion`→`supresión`, `rectificacion`→`rectificación`, `retencion`→`retención`, `informacion`→`información`; si
      no está en el mapa, el primer grupo con `_`→espacio.
   3. Clave en `snake_case`, `/^[a-z0-9]+(?:_[a-z0-9]+)+$/`: `_`→espacio.
   4. Cualquier otra cosa: sin cambios (ya es una frase).
2. **`sujeto`**, sobre `subject_type` y `subject_id`:
   - sin tipo (no es string o está vacío) → `Sistema` (como hoy);
   - `App\Models\User` → `Usuario`, **sin id, sin nombre, sin rol**;
   - `App\Models\DocumentoInventario` → `Documento de inventario N.º {id}`;
   - cualquier otro tipo → `Str::ucfirst(Str::lower(Str::headline(class_basename($tipo))))` seguido de ` N.º {id}`
     (`AuditoriaRecinto` → `Auditoria recinto N.º 3`). Si `subject_id` es nulo, solo el nombre.
   - Nunca `#`, nunca el nombre de la clase tal cual. No se consulta la base para resolver nombres.
3. **`autor`**: sin cambios (`$autor->name` o `Sistema`).
4. **`fecha`**: sin cambios (`toIso8601String()` del `created_at`; `''` si no hay fecha).
5. **`fechaLegible`**: `created_at` llevado a `config('app.timezone')` (sobre una copia: no se muta el modelo) y
   formateado como `{día sin cero} {mes} {año}, {HH}:{mm}` con los meses
   `ene feb mar abr may jun jul ago sep oct nov dic` (constante propia; no `isoFormat`, no `setlocale`, no `Intl`). Sin
   fecha → `Sin fecha`.

Actualizar el comentario de la clase: por qué la fecha legible la arma el servidor, y la decisión de minimización del
sujeto (Ley 21.719). Comentarios en español, como el resto del archivo.

Tipos generados:

```bash
bash $S/verificar.sh inv-bitacora-consola 2 "$EN_IMAGEN php artisan typescript:transform"
```

Tiene que aparecer `fechaLegible: string,` en `App.Data.Consola.EventoData` de `generated.d.ts` y **ningún otro cambio**
en ese archivo (`git diff --stat` lo muestra con 1 línea agregada). Si el generador deja
`resources/js/consola/types/typescript-transformer-manifest.json`, no se commitea.

Verificación:

```bash
bash $S/verificar.sh inv-bitacora-consola 2 "$PEST tests/Feature/Consola/BitacoraLegibleTest.php"
bash $S/verificar.sh inv-bitacora-consola 2 "$PEST tests/Feature/Consola"
bash $S/verificar.sh inv-bitacora-consola 2 "$EN_IMAGEN php -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"
bash $S/verificar.sh inv-bitacora-consola 2 "$EN_IMAGEN ./vendor/bin/pint --test app/Data/Consola/EventoData.php tests/Feature/Consola/BitacoraLegibleTest.php"
```

Salida esperada: `BitacoraLegibleTest` con todos sus casos en verde (0 fallidos); `tests/Feature/Consola` completo en
verde, incluidos `TiposGeneradosAlDiaTest`, `PropsDeLaConsolaSonDataTest` y `ConsultaDeBitacoraQuedaRegistradaTest`;
PHPStan nivel 8 `[OK] No errors`; Pint `PASS`.

Criterios de aceptación:

- El test de Pest pasa **sin editarlo**.
- `generated.d.ts` sale del comando y solo gana `fechaLegible`.
- Ninguna consulta nueva a la base por fila (no se resuelve el sujeto ni se cargan roles).
- Commit local con `git commit --only -- app/Data/Consola/EventoData.php resources/js/consola/types/generated.d.ts`.

## Tarea 3

**`Tabla` se apila cuando su contenedor es angosto.**

Archivo: modificar `resources/js/consola/components/ui/Tabla.tsx`. No se toca `resources/css/consola.css` (las clases
de `resources/js/consola/**` ya entran por `@source`); si una utilidad de las de abajo no se generara, `bloqueo.md`.

Contrato de marcado (lo que miden los tests):

- Contenedor (`<div role="region">`): conserva `role`, `aria-label`, `tabIndex={0}`, `relative`, `overflow-x-auto` y el
  anillo de foco; **agrega `@container`**.
- `<table role="table">`: se quita `min-w-[40rem]`. `<thead role="rowgroup">`, `<tbody role="rowgroup">`, todo
  `<tr role="row">`, todo `<th role="columnheader">` (conserva `scope="col"` y `aria-sort`), todo `<td role="cell">`
  (también el de «no hay registros»).
- Cada `<td>` de datos contiene, en este orden y como hijos directos:
  1. `<span data-etiqueta-apilada aria-hidden="true">{titulo de la columna}</span>`;
  2. `<div data-valor-de-celda>` con lo que hoy se pinta en la celda (`<tabla.FlexRender cell={celda} />`).
  El título sale de la `ColumnaDeTabla` cuya `clave` es el `id` de la columna. Las `clases` de la columna siguen yendo
  al `<td>`. La fila de «no hay registros» no lleva etiqueta.
- La interfaz pública (`ColumnaDeTabla`, `PropsDeTabla`) **no cambia**.

Comportamiento visual (lo mide el E2E; las clases son guía, el resultado es el contrato):

- **Contenedor de 40rem o más** (`@min-[40rem]:`): la rejilla de hoy, sin diferencias: cabecera en una fila, cinco
  columnas, etiquetas por celda ocultas (`display: none`).
- **Contenedor de menos de 40rem** (`@max-[40rem]:`): vista apilada.
  - `table`, `caption`, `thead`, `tbody`, `tr` y `td` pasan a `display: block` (el `tr` de la cabecera, a
    `flex flex-wrap`).
  - La cabecera queda como una fila que envuelve con los **botones de orden**, visibles y operables (ya miden
    `min-h-[44px]`). Las cabeceras **no ordenables** («Detalle») se ocultan a la vista sin sacarlas del árbol de
    accesibilidad (`@max-[40rem]:sr-only`; la región ya es `relative`).
  - Cada fila es un bloque separado por el borde de hoy; cada celda ocupa todo el ancho y muestra su etiqueta
    (`[data-etiqueta-apilada]`, texto chico y atenuado con los tokens existentes, p. ej. `text-xs font-semibold
    text-atenuado`) y debajo o al lado su valor. El texto largo envuelve (`break-words`), nada desborda.
  - Las `clases` de ancho de una columna pensadas para la rejilla (`w-px whitespace-nowrap`, `Eventos.tsx:56`) no pueden
    dejar la celda apilada en 1 px: en apilado la celda mide el ancho completo (`@max-[40rem]:w-auto` y
    `@max-[40rem]:whitespace-normal` en el `<td>`).
- Sin `style`, sin hex, sin tokens nuevos, sin animaciones. Contraste de la etiqueta ≥ 4.5:1 en claro y oscuro (lo
  mide axe en el E2E).
- Actualizar el comentario de cabecera del componente: la línea «El contenedor scrollea en horizontal, nunca la página»
  pasa a explicar la vista apilada, por qué va por consulta de contenedor y por qué los roles son explícitos.

Verificación:

```bash
bash $S/verificar.sh inv-bitacora-consola 3 "$VITEST resources/js/consola/components/ui/Tabla.test.tsx"
```

Salida esperada: `Tabla.test.tsx` con sus 11 casos en verde.

Criterios de aceptación:

- El test pasa sin editarlo; `ColumnaDeTabla` y `PropsDeTabla` intactas.
- Commit local con `git commit --only -- resources/js/consola/components/ui/Tabla.tsx`.

## Tarea 4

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
bash $S/verificar.sh inv-bitacora-consola 4 "$VITEST resources/js/consola/pages/Eventos.test.tsx resources/js/consola/components/ui/Tabla.test.tsx"
bash $S/verificar.sh inv-bitacora-consola 4 '~/bin/carga-segura inv-bit -- npx tsc --noEmit'
```

Salida esperada: los dos archivos de Vitest en verde (8 + 11 casos); `tsc --noEmit` sin salida y código 0.

Criterios de aceptación:

- Los tests pasan sin editarlos.
- Commit local con `git commit --only -- resources/js/consola/pages/Eventos.tsx`.

## Tarea 5

**El E2E en verde y la verificación final.**

Sin archivos nuevos. Se reconstruyen los assets con el arreglo, se recarga Octane (conserva en memoria el manifiesto de
Vite anterior) y se corre el spec nuevo y el que ya bloqueaba:

```bash
bash $S/verificar.sh inv-bitacora-consola 5 '~/bin/carga-segura inv-bit -- bash -c "npm run build && docker exec inv-bit php artisan octane:reload"'
bash $S/verificar.sh inv-bitacora-consola 5 "$E2E"
bash $S/verificar.sh inv-bitacora-consola 5 "$E2E_CONSOLA"
bash $S/verificar.sh inv-bitacora-consola 5 "$VITEST"
bash $S/verificar.sh inv-bitacora-consola 5 "$PEST tests/Feature/Consola"
bash $S/verificar.sh inv-bitacora-consola final "$EN_IMAGEN php -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"
bash $S/verificar.sh inv-bitacora-consola final '~/bin/carga-segura inv-bit -- red-team-fuzzer .'
bash $S/verificar.sh inv-bitacora-consola final '~/bin/carga-segura inv-bit -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh inv-bitacora-consola final 'bash .superpowers/minimax/inv-bitacora-consola/stack.sh down'
```

Salida esperada:

- `vite build` sin errores y `octane:reload` correcto.
- `$E2E`: `5 passed` (1 de `auth.setup`, 4 del spec nuevo), 0 fallidos, 0 saltados. Un caso saltado por «bitácora
  vacía» **no** vale acá: el seeder deja las altas de las cuentas; si ocurre, se investiga y se informa.
- `$E2E_CONSOLA`: `7 passed` (1 de `auth.setup`, 4 de axe, el recorrido por teclado y la ventana de detalle), 0 fallidos.
- Vitest completo en verde (todas las carpetas de `vitest.config.ts`); `tests/Feature/Consola` en verde.
- PHPStan `[OK] No errors`; los dos escáneres con código 0 (un hallazgo alto sobre el diff se corrige; del detector de
  patrones solo cuenta `conveniencia.conveniente == true`).
- `stack.sh down`: `down-ok`. El navegador de Playwright queda cerrado (lo cierra el runner; no se abre ninguno a mano).

Criterios de aceptación:

- Los cuatro casos del spec nuevo en verde **sin editar el spec**, y `consola-accesibilidad.spec.ts` sigue en verde sin
  tocarlo.
- `git status --short` sin cambios pendientes fuera de lo ignorado (`.superpowers/`, `vendor/`, `node_modules/`,
  `public/build/`, `.env`, `storage/`).
- Informe final del constructor: los commits, y cualquier cosa medida y no arreglada (ver «Fuera de alcance»).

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
