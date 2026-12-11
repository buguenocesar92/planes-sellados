# Plan

Extensión del pedido del panel admin a la consola (dev-b4, de parte de César): la sala, la segunda pantalla y el muro muestran lo vigente y marcan como **«Atrasados»** los pendientes de más de X horas. Las X horas son configurables, se muestran con contador y con una marca en texto, y esos pendientes **nunca se cierran solos**. La sala conserva su orden por prioridad.

## Diagnóstico (develop)

- **Qué entrega hoy la sala.**
  - `app/Support/Consola/ArmadorDeSala.php:36-54` arma la sala con `Incidente::...->abiertos()`, es decir, todos los estados salvo resuelto y cancelado (`app/Models/Incidente.php:655-663`). Ordena por `FIELD(prioridad)` y luego por `created_at` ascendente, sin límite.
  - Los cerrados NUNCA llegan a la sala, así que «cerrados de días anteriores» ya está cubierto. Lo que falta es distinguir los abiertos viejos.
  - `SalaData` (`app/Data/Consola/Sala/SalaData.php:17-30`) lleva `incidentes`, `patrullas`, `umbrales` (`UmbralesDeSlaData`), `centro`, `generado_en` y `umbrales_carga`. Se construye en `ArmadorDeSala.php:88`.
  - `IncidenteDeSalaData` ya trae `creado_en`.
- **Muro.** `VistaMuroController` llama a `ArmadorDeSala->armar()`, y `MuroData::desdeLaSala` (`app/Data/Consola/Muro/MuroData.php:30-50`) copia `umbrales`, `centro`, `generado_en` y `umbrales_carga`.
- **Cliente, filtros.**
  - `resources/js/consola/sala/filtros.ts`: `soloVencidos` (`:21`, `:30`, `:81`) se evalúa con `evaluarSla(i, ctx.umbrales, ctx.ahora)`.
  - `useIncidentesVisibles.ts:19` y `components/sala/BarraDeFiltros.tsx:54`, `:160` (`['soloVencidos', 'Sólo vencidos']`) leen `e.ahora` del store, que avanza solo.
  - `filtros.ts:151` cuenta los filtros activos.
- **Cliente, tarjetas y vistas.** La tarjeta es `components/sala/TarjetaDeIncidente.tsx`. El muro es `pages/Muro.tsx`. El mapa (`MapaVivo.tsx`) usa `evaluarSla`.
- **Tipos TS.** Se generan desde las Data classes: `php artisan typescript:transform` (`npm run types:generate`) escribe en `resources/js/consola/types/generated.d.ts`. Nunca se editan a mano.
- **Configuración.** `config/despacho.php` usa `VariableDeEntorno::entero(env(...), omisión)` (`app/Support/VariableDeEntorno.php:51`). No hay `enteroPositivo`.
- **Índices.** Ya existe `(estado, created_at)` (`2026_09_02_133000_indice_de_escalamiento_en_incidentes.php:34`). No hace falta una migración.
- **Tareas programadas.** `routes/console.php` agenda `avisos:escalar` (`:261`), `turnos:cerrar-vencidos` (`:111`), `avisos:sin-senal`, `avisos:detenida` y otras.
- **Tests JS.** Se usa vitest (`npm run test:js`) junto a cada archivo, por ejemplo `filtros.test.ts`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un umbral más en la configuración y una función pura en el cliente, con el mismo patrón que `soloVencidos`.

## Tarea 1 — servidor: umbral configurable en la sala y en el muro

- `config/despacho.php`: `'atrasado_horas' => max(1, VariableDeEntorno::entero(env('DESPACHO_ATRASADO_HORAS'), 24))`, con un comentario corto. La regla es: «un pendiente abierto hace más de estas horas se marca Atrasado en la sala y en el muro; nunca se cierra solo». Documentar la variable en `.env.example`.
- `SalaData` y `MuroData`: un campo nuevo `public int $atrasado_horas`, con docblock. Lo llena `ArmadorDeSala` (`:88`) desde `config('despacho.atrasado_horas')` y lo copia `MuroData::desdeLaSala`.
- Regenerar `generated.d.ts` con `php artisan typescript:transform` y commitear el resultado generado.
- NO cambies la consulta ni el orden de `ArmadorDeSala`. Los abiertos viejos siguen en la sala, solo que marcados.
- Tests en `tests/Feature/Consola/AtrasadosEnLaSalaTest.php`, con el patrón de los tests de `SalaController` o `ArmadorDeSala` que ya existan (`git grep -l ArmadorDeSala tests`):
  1. El payload Inertia de `/consola/sala` y el JSON de `/consola/sala/estado` traen `atrasado_horas` = 24 por omisión. Con `config(['despacho.atrasado_horas' => 6])` traen 6.
  2. `/consola/muro` trae el mismo valor.
  3. Un incidente pendiente creado hace 30 h SÍ aparece en la sala, en su posición por prioridad. Uno resuelto ayer NO aparece.
  4. **Nunca se cierra solo**: con un incidente `pendiente` y otro `asignado` creados hace 72 h, correr `avisos:escalar`, `turnos:cerrar-vencidos`, `avisos:sin-senal` y `avisos:detenida` (los que existan) con `$this->artisan(...)` y comprobar que ambos siguen en su estado, sin `resuelto_en` ni `cancelado_en`.
  5. `config/despacho.php` con `DESPACHO_ATRASADO_HORAS` en `''`, `'0'`, `'-3'` o `'abc'` da 24 o el mínimo 1. Usa el patrón de los tests de configuración del repo (`git grep -l "VariableDeEntorno" tests`). Si no hay forma de recargar la configuración, prueba la expresión del helper.
  6. Gestión de riesgo sigue con 403 en la sala, sin cambios.

Verificación (entorno aislado de Seguridad: contenedor MariaDB PROPIO de este carril, o base `sistema_test_atrasados_sala` vía `phpunit.xml` local con `git update-index --skip-worktree`, nunca commiteada y borrada al terminar. Nunca el `app` del checkout principal ni la `sistema_test` compartida. **Solo archivos filtrados, sin `--parallel`**):

```bash
bash "$S/verificar.sh" atrasados-sala 1 --rojo '<pest aislado> tests/Feature/Consola/AtrasadosEnLaSalaTest.php'
bash "$S/verificar.sh" atrasados-sala 1 '<pest aislado> tests/Feature/Consola/AtrasadosEnLaSalaTest.php'
```

Commit: `feat(consola): umbral de atrasados configurable en la sala y el muro; un pendiente viejo nunca se cierra solo`.

## Tarea 2 — cliente: sección «Atrasados» con contador y marca en texto

- `resources/js/consola/sala/atrasados.ts`: función pura `esAtrasado(incidente: Pick<Incidente, 'estado' | 'creado_en'>, horas: number, ahora: number): boolean`. Devuelve true si el incidente está abierto (no `resuelto` ni `cancelado`) y `ahora - creado_en >= horas * 3600 * 1000`. Incluye también `horasDeAtraso(...)`, que da el número entero de horas.
- `filtros.ts`: nuevo filtro `soloAtrasados: boolean` (falso por defecto), evaluado con `esAtrasado(i, ctx.atrasadoHoras, ctx.ahora)`. Los pánicos siguen siempre visibles, como hoy. Se cuenta en el total de filtros activos (`:151`). El contexto (`ctx`) recibe `atrasadoHoras` desde el store, que lo toma de `sala.atrasado_horas` y lo actualiza en cada reconciliación con `/estado`.
- `BarraDeFiltros.tsx`: un conmutador `['soloAtrasados', 'Sólo atrasados']` junto a «Sólo vencidos», con el contador en texto: «Atrasados (N)». N sale de los abiertos atrasados ANTES de aplicar los demás filtros.
  - Con N = 0, el conmutador sigue visible y dice «Atrasados (0)».
  - Debe ser accesible: botón con `aria-pressed` y un área táctil ≥ 24×24.
  - El color nunca es el único portador de información.
- `TarjetaDeIncidente.tsx`: si `esAtrasado`, muestra una marca de TEXTO «Atrasado · N h» además de cualquier color. Con lector de pantalla se lee «Atrasado, hace N horas».
- `pages/Muro.tsx`: la misma marca en la tarjeta del muro y un contador «Atrasados: N» en la cabecera del muro. El muro no tiene filtros, así que no lleva conmutador.
- El orden de la sala NO cambia: los atrasados quedan donde los pone su prioridad.
- `e.ahora` ya se mueve solo, de modo que un incidente pasa a atrasado sin recargar. Para el filtro, sigue el patrón de `soloVencidos` (`useIncidentesVisibles.ts:19`).
- Tests vitest:
  - `atrasados.test.ts`:
    - borde exacto (24 h → true; 23 h 59 m → false);
    - cerrado nunca es atrasado;
    - `horas` configurable (6).
  - `filtros.test.ts`: casos nuevos de `soloAtrasados`, incluido que un pánico no atrasado sigue visible y que el filtro suma al contador de filtros activos.
  - Un test de componente de `BarraDeFiltros` o de `TarjetaDeIncidente` con Testing Library, si el repo ya lo usa (busca `@testing-library` en `package.json`). Debe comprobar que aparecen el texto «Atrasados (N)» y «Atrasado · N h». Si el repo no usa Testing Library, cubre la lógica en `filtros.test.ts` y dilo en `reporte.md`.

Verificación:

```bash
bash "$S/verificar.sh" atrasados-sala 2 --rojo 'npx vitest run resources/js/consola/sala/atrasados.test.ts'
bash "$S/verificar.sh" atrasados-sala 2 'npx vitest run resources/js/consola/sala/atrasados.test.ts resources/js/consola/sala/filtros.test.ts'
bash "$S/verificar.sh" atrasados-sala 2 'npx tsc --noEmit'
```

Commit: `feat(consola): sección «Atrasados» en la sala y el muro, con contador y marca en texto`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" atrasados-sala final '<comando>'`, todos con exit 0:

```bash
<pest aislado> tests/Feature/Consola/AtrasadosEnLaSalaTest.php
npx vitest run resources/js/consola/sala
npx tsc --noEmit
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

**No corras la suite completa de Pest, Playwright ni el emulador** (OOM en el Xeon): la suite la valida el CI en la PR. `vitest` solo sobre `resources/js/consola/sala`. **No edites CHANGELOG.md.** Al terminar, borra la base o el contenedor de test propio.

## Fuera de alcance

- Cambiar la consulta, el orden o el alcance de `ArmadorDeSala` y de `SalaController`.
- Mi turno, que ya tiene ventana de 12 h, y el escritorio.
- La app de terreno (`resources/app-terreno/**`, `api.js`, `turno.ts`): se coordina con dev-10 y dev-e6 en otro carril.
- Configurar el umbral desde el panel. Por ahora se hace por variable de entorno; queda anotado como mejora.
- Panel admin (otros carriles), F6 y F9.

PLAN_LISTO
