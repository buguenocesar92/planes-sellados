# Plan pendientes-movil-altura — la lista «Pendientes» del Tablero mide 0 px en móvil

Base: `origin/develop` 679b7189. Rama `bugfix/pendientes-movil-altura`, worktree `~/ai-worktrees/seguridad-pendientes-movil`.

## Diagnóstico

El defecto se ve en `/consola/sala`, pestaña «Tablero», a 390×844. La lista «Pendientes» tiene 16 `<li>` y mide 0 px de
alto, así que no se ve ninguna tarjeta. dev-ec lo midió en las capturas 10 y 11 de su informe.

- `resources/js/consola/pages/Sala.tsx:404`: por debajo de `xl` (1280 px), la zona del tablero es
  `min-h-0 max-h-[70dvh] overflow-y-auto`. La zona desplaza su contenido y su alto queda topado en 70dvh.
- `resources/js/consola/components/sala/Tablero.tsx:152`: la raíz es `flex h-full flex-col gap-4`. `h-full` toma el
  alto de la celda del grid, que tiene tope de 70dvh.
  - Arriba está `<PatrullasEnTurno />`.
  - Debajo, en `:155`, va el contenedor de columnas, `flex min-h-0 flex-1 flex-col gap-4 lg:flex-row`.
- `Tablero.tsx:44`: cada `Columna` es `flex min-h-0 flex-1 flex-col`. Dentro, en `:54`, el `<ul>` es
  `relative flex flex-col gap-2 overflow-y-auto`.
- **Causa de fondo:**
  - La zona es un ítem estirado del grid de `<main>` y tiene alto definido. Por eso el `h-full` de `Tablero.tsx:152`
    resuelve a unos 591 px a 390×844.
  - Dentro de ese alto, el contenedor de columnas y cada `section` llevan `min-h-0` y se encogen.
  - El `<ul>` con `overflow-y-auto` tiene alto mínimo 0, así que queda recortado.
  - Resultado: dos desplazamientos anidados.
  - Cuánto se recorta depende del alto de `<PatrullasEnTurno />`.
    - Con muchas patrullas, que a 390 px se apilan de a dos, la lista queda en 0 px. Así lo midió dev-ec, con los
      datos demo.
    - Sin turnos queda en unos 200 px, igual recortada.
  - En escritorio (`xl`) ese esquema es correcto: la sala ocupa la ventana y cada columna se desplaza por dentro.
  - Por debajo de `xl` sobra, porque ya desplaza la zona (`Sala.tsx:404`). Hay dos scrolls anidados y el interior
    queda en 0 px.
- Entre `lg` y `xl` (1024 a 1279 px) las columnas van en fila, pero la zona sigue topada en 70dvh. Hay que medir
  también a 1024×768.
- **Candado vigente que no se puede romper:** `e2e/tests/consola-sala-sin-scroll-de-pagina.spec.ts`, a 1366×768.
  - Exige que el documento no mida más que la ventana.
  - Exige que los `ul.overflow-y-auto` existan y desborden.
  - El comentario de `Tablero.tsx:51-53` explica por qué el `<ul>` lleva `relative`.

## Patrones de diseño (Refactoring Guru)

No aplica ninguno: es un ajuste de clases de layout, más una E2E de regresión.

## Entorno para la E2E (preparación, sin commit)

No hay stack de worktree; se levanta uno efímero con `docker run`, según el `CLAUDE.md` del repo, línea 658.
- **No tocar el stack `seguridad-graneros-app-*`.** Es el checkout de otra sesión. Solo se usan su red y su MariaDB.
- **Prohibido leer o imprimir `.env`.** Copiarlo sin mirarlo:
  `cp /home/cesar/Dev/muni/seguridad-graneros/.env .env` (está en `.gitignore`).
- **Dependencias, si faltan.** Todo va por `$HOME/bin/carga-segura spm --`, y nunca se usan variables `CARGA_*`.
  - `vendor/`:
    `COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}" $HOME/bin/carga-segura spm -- composer install --no-interaction --no-scripts`.
  - `node_modules`: `$HOME/bin/carga-segura spm -- npm ci`.
  - `e2e/node_modules`: `$HOME/bin/carga-segura spm -- npm --prefix e2e ci`.
- **Red:** confirmar el nombre con `docker network ls | grep seguridad-graneros`. Se espera
  `seguridad-graneros_seguridad-graneros_network`.
- **Antes del `docker run`, en el host:**
  - instalar las dependencias;
  - correr `$HOME/bin/carga-segura spm -- npm run build`.
  Así el `docker-entrypoint.sh` no instala ni compila dentro del contenedor.
- **Base propia.** El nombre es `seguridad_pmv`. `MARIADB_USER` es `sistema`, según `docker-compose.yml:214`.
  - La creación va así, con la variable expandida dentro del contenedor y nunca impresa:
    `docker exec seguridad-graneros-app-mariadb sh -c 'mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" -e "CREATE DATABASE IF NOT EXISTS seguridad_pmv; GRANT ALL ON seguridad_pmv.* TO \"$MARIADB_USER\"@\"%\""'`.
  - Si la variable tiene otro nombre en ese contenedor, mirar solo los NOMBRES con `docker exec … env | cut -d= -f1`.
- **Contenedor de la app:**
  ```bash
  docker run -d --name seg-pmv-app --network seguridad-graneros_seguridad-graneros_network \
    --user 1000:1000 -v "$PWD":/app -p 127.0.0.1:8079:8000 \
    -e HOME=/tmp -e XDG_CONFIG_HOME=/tmp/caddy-config -e XDG_DATA_HOME=/tmp/caddy-data \
    -e DB_CONNECTION=mariadb -e DB_HOST=db -e DB_PORT=3306 -e DB_USERNAME=sistema -e DB_DATABASE=seguridad_pmv \
    -e REDIS_HOST=redis -e CACHE_PREFIX=pmv_ -e REDIS_PREFIX=pmv_ -e APP_URL=http://127.0.0.1:8079 \
    -e DEMO_USER_PASSWORD=solo-e2e-no-es-secreto \
    seguridad-graneros-app
  ```
  - `DEMO_USER_PASSWORD` es sintético, igual que en `ci.yml:298`. Lo exige `e2e/tests/credenciales.ts` y no es un
    secreto.
  - El entrypoint ya corre `migrate` y `db:seed` en local (`docker-entrypoint.sh:105-125`). No se repite a mano.
  - Antes de lanzar Playwright, esperar a que `/up` responda:
    `until curl -fsS http://127.0.0.1:8079/up >/dev/null; do sleep 5; done`, con un tope de 5 minutos.
  - Si el sembrado por defecto no crea las cuentas demo de `auth.setup.ts`, ver qué seeder las crea y correrlo.
- **Tras cada `npm run build` posterior al primero:** `docker exec seg-pmv-app php artisan octane:reload`. Octane guarda
  el manifiesto de Vite en memoria y no vigila `public/build`.
- **Playwright corre desde `e2e/`, como en CI** (`ci.yml:786-807`), y con `auth.setup` dentro del filtro.
- **Al terminar:**
  - `docker rm -f seg-pmv-app`.
  - Borrar la base `seguridad_pmv`, con el mismo `sh -c` de la creación.
  - `rm .env`.

## Tarea 1 — E2E roja, y luego el arreglo

### Test (rojo primero)

Crear `e2e/tests/consola-sala-pendientes-movil.spec.ts`. Sigue el patrón de `consola-sala-sin-scroll-de-pagina.spec.ts`:
`crearIncidentesDePrueba` / `borrarIncidentesDePrueba` de `./sala-datos` y `conTeselasSimuladas()`.

```ts
import { expect, test } from '@playwright/test';
import { borrarIncidentesDePrueba, crearIncidentesDePrueba } from './sala-datos';
import { conTeselasSimuladas } from './teselasDeTerceros';

conTeselasSimuladas();

/*
 * Bajo 1280 px la zona del tablero ya se desplaza por dentro (Sala.tsx, max-h 70dvh).
 * El Tablero repetía el esquema de escritorio (h-full + min-h-0 + flex-1): las
 * columnas se encogían y la lista «Pendientes» (overflow-y-auto) quedaba en 0 px
 * con 16 tarjetas dentro (medido por dev-ec el 30-nov-2026 a 390×844).
 */
const PREFIJO = '[e2e:pendientes-movil]';

test.beforeAll(() => {
  crearIncidentesDePrueba(PREFIJO, 'Pendiente para medir la lista', { cantidad: 16, estado: 'pendiente' });
});
test.afterAll(() => borrarIncidentesDePrueba(PREFIJO));

for (const caso of [
  { ancho: 390, alto: 844 },
  { ancho: 1024, alto: 768 },
]) {
  test(`la lista Pendientes del Tablero no se recorta a ${caso.ancho}×${caso.alto}`, async ({ page }) => {
    await page.emulateMedia({ reducedMotion: 'reduce' });
    await page.setViewportSize({ width: caso.ancho, height: caso.alto });
    await page.goto('/consola/sala');

    await page.getByRole('navigation', { name: 'Zonas de la sala' }).getByRole('button', { name: /tablero/i }).click();

    const region = page.getByRole('region', { name: /pendientes/i });
    const lista = region.locator('ul').first();
    await expect(lista.locator('article').first()).toBeAttached();
    await expect.poll(() => lista.locator(':scope > li').count()).toBeGreaterThanOrEqual(16);

    // Bajo 1280 px la que desplaza es la zona: la lista crece con su contenido y
    // no se recorta por dentro. Hoy (develop) clientHeight queda en 0–200 px con
    // 16 tarjetas, según el alto de «Patrullas en turno».
    const medida = await lista.evaluate((ul) => ({ visible: ul.clientHeight, contenido: ul.scrollHeight }));
    expect(medida.visible).toBeGreaterThan(80);
    expect(medida.contenido).toBeLessThanOrEqual(medida.visible + 1);

    // La primera tarjeta queda visible y con alto tras llevarla a la vista.
    const primera = lista.locator('article').first();
    await primera.scrollIntoViewIfNeeded();
    await expect(primera).toBeVisible();
    expect((await primera.boundingBox())?.height ?? 0).toBeGreaterThan(40);

    // Y la última también se alcanza desplazando: ninguna queda recortada a 0 px.
    const ultima = lista.locator(':scope > li').last().locator('article');
    await ultima.scrollIntoViewIfNeeded();
    await expect(ultima).toBeVisible();
  });
}
```

Si el nombre accesible real de la pestaña o de la región difiere, se ajusta el selector al del DOM, sin
debilitar las aserciones. Lo mismo vale para el `button` dentro de `nav[aria-label="Zonas de la sala"]`, cuyo
patrón es `aria-pressed`. Al terminar siempre se cierra el navegador; Playwright lo hace solo al acabar el
proceso, así que no se dejan instancias `--headed` ni procesos colgados.

### Arreglo

Cambio en `resources/js/consola/components/sala/Tablero.tsx`: el esquema «altura de la ventana con columnas que se
desplazan por dentro» queda solo para `xl`.
- Raíz (`:152`): `h-full` pasa a `xl:h-full`. Este es el arreglo mínimo y suficiente.
- Refuerzo declarado, para que la intención se lea en las tres capas:
  - contenedor de columnas (`:155`): `min-h-0 flex-1` pasa a `xl:min-h-0 xl:flex-1`, y se conserva
    `flex flex-col gap-4 lg:flex-row`;
  - `Columna` (`:44`): `min-h-0` pasa a `xl:min-h-0`; `flex-1` se mantiene, porque reparte el ancho en `lg:flex-row`.
- En `xl` las clases efectivas quedan idénticas.
- `<ul>` (`:54`): mantener `relative` y `overflow-y-auto`, que son los que mide el candado de escritorio. Bajo `xl`, sin
  tope de alto, no se desplaza y crece con su contenido; la zona de `Sala.tsx` es la que desplaza.
- Agregar un comentario de 2 o 3 líneas en `:152` con el porqué y la referencia a la E2E nueva. El porqué: `h-full`
  contra un ítem de grid con alto definido, más el scroll propio de la zona, daba dos desplazamientos anidados.
- **No tocar `Sala.tsx`.** Si con esto la E2E no pasa, parar y escribir `bloqueo.md` con la medida, sin inventar otro
  esquema.

Si `Tablero.test.tsx` afirma clases de layout, se actualiza en el mismo commit. Hay que decirlo en el mensaje.

### Verificación

```bash
bash $S/verificar.sh pendientes-movil-altura 1 --rojo 'cd e2e && BASE_URL=http://127.0.0.1:8079 E2E_CONTENEDOR=seg-pmv-app DEMO_USER_PASSWORD=solo-e2e-no-es-secreto $HOME/bin/carga-segura spm -- npx playwright test auth.setup consola-sala-pendientes-movil --retries=0'
bash $S/verificar.sh pendientes-movil-altura 1 'cd e2e && BASE_URL=http://127.0.0.1:8079 E2E_CONTENEDOR=seg-pmv-app DEMO_USER_PASSWORD=solo-e2e-no-es-secreto $HOME/bin/carga-segura spm -- npx playwright test auth.setup consola-sala-pendientes-movil consola-sala-sin-scroll-de-pagina consola-sala.spec --retries=0'
bash $S/verificar.sh pendientes-movil-altura 1 '$HOME/bin/carga-segura spm -- npx vitest run resources/js/consola/components/sala'
```
- El rojo corre ANTES del arreglo, con el build de develop, y tiene que fallar en
  `contenido <= visible + 1` o en `visible > 80`.
- El verde corre con `npm run build` y `octane:reload` hechos después del arreglo.
- `e2e/.auth/` no se commitea.

## Verificación final
```bash
bash $S/verificar.sh pendientes-movil-altura final '$HOME/bin/carga-segura spm -- npm run types:check'
bash $S/verificar.sh pendientes-movil-altura final '$HOME/bin/carga-segura spm -- npm run test:js'
bash $S/verificar.sh pendientes-movil-altura final '$HOME/bin/carga-segura spm -- npm run build'
bash $S/verificar.sh pendientes-movil-altura final 'test -z "$(git status --porcelain --untracked-files=no)"'
bash $S/verificar.sh pendientes-movil-altura final 'red-team-fuzzer --base 679b7189 .'
bash $S/verificar.sh pendientes-movil-altura final 'universal-pattern-detector --base 679b7189 --with-semgrep .'
```

## Reglas para el constructor
- TDD: un commit con `git commit --only -m '<español, con el porqué>' -- <rutas>` y sin atribución a IA.
- Prohibido:
  - variables `CARGA_*`;
  - leer, imprimir o commitear `.env`;
  - tocar `vendor/`;
  - push, merge, stash o cambiar de rama;
  - tocar los contenedores `seguridad-graneros-app-*`, salvo `docker exec` en mariadb para crear y borrar `seguridad_pmv`;
  - editar la skill o los scripts del arnés.
- Un solo trabajo pesado a la vez.
- Se cierra el entorno efímero al terminar, como dice la sección «Entorno».

## Fuera de alcance
- `Sala.tsx` y el esquema de la zona (70dvh) no cambian.
- `ColaDeAvisos`: si tiene el mismo patrón, se anota en `nota-constructor.md` y no se toca.
- El escritorio `xl` no cambia; lo cuida el candado sin-scroll.

PLAN_LISTO
