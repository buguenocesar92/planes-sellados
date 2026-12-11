# Plan: terreno-checklist-espera

Rama `bugfix/dev-68-terreno-checklist-espera` (desde `origin/develop` @ `31078fc`). Repo municipal `inventario-graneros`.

Objetivo: que `e2e/tests/terreno-checklist.spec.ts` sea determinista. Hoy falla de forma intermitente sin
reintentos por una carrera del propio spec; el producto está bien.

## Diagnóstico

- `e2e/tests/terreno-checklist.spec.ts:16` — `if (await empezar.isVisible().catch(() => false))`.
  `locator.isVisible()` **no espera**: devuelve el estado del instante. Se llama justo después de
  `page.goto(...)` (línea 14).
- `resources/js/terreno/pages/Terreno/Inventario/Checklist.tsx:81-97` — la pantalla tiene tres estados
  excluyentes: mientras `ck.cargando` pinta un esqueleto («Cargando el checklist…», líneas 81-87); después,
  si no hay auditoría en el teléfono (`estado === null`), pinta el botón «Empezar el checklist» (líneas 88-97);
  si la hay, pinta el checklist con un `role="group"` «Resultado de MUNG-NNNNNN» por activo
  (`resources/js/terreno/components/inventario/TarjetaActivoEsperado.tsx:102`).
- `resources/js/terreno/hooks/useChecklist.ts:72` — `cargando` nace en `true`: el primer render SIEMPRE es
  el esqueleto. Si `isVisible()` se evalúa durante el esqueleto devuelve `false`, el `if` no hace clic, y la
  línea 19 espera 15 s un grupo que nunca aparece porque la página se queda en «Empezar el checklist».
- Evidencia previa (verificador de solo lectura, 30-nov, mismo código de producto):
  spec original con `--retries=0` → `2 failed, 4 passed`; con la espera corregida → `6 passed`. El
  `retries: 1` de `e2e/playwright.config.ts:13` esconde la carrera en las corridas normales.
- Reproducción propia en este carril (antes de tocar el spec), contra el stack local del carril
  (`http://127.0.0.1:8042`): ver «Rojo previo» en la Tarea 1.
- Barrido del antipatrón en el resto de `e2e/tests` (`isVisible()`/`isHidden()` usados como espera, o un
  `.catch(() => false)` que tape el error): `grep -nE "isVisible\(|isHidden\(" e2e/tests/*.ts` solo devuelve
  la línea 16 de este spec. No hay más casos que corregir. Los `locator.count()` de
  `interaccion.spec.ts:61,69,77`, `animacion-panel.spec.ts:22`, `consola-accesibilidad.spec.ts:379` y
  `sitio.spec.ts:63` y los `waitForTimeout` son otra cosa (ver «Fuera de alcance»).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un arreglo de causa de una línea de sincronización en
  un helper de prueba (esperar el estado antes de bifurcar); hay un solo caso, no tres, y no hay acoplamiento
  que desarmar.

## Tarea 1

Corregir la carrera de `abrirChecklist` en `e2e/tests/terreno-checklist.spec.ts`.

**Archivo exacto (el único que se toca):** `e2e/tests/terreno-checklist.spec.ts`, función `abrirChecklist`
(líneas 13-20). No se toca ningún test del `describe`, ni `e2e/playwright.config.ts`, ni código del producto.

**Contrato.** La función queda así (fragmento crítico exacto; el texto de los comentarios puede ajustarse,
el código no):

```ts
async function abrirChecklist(page: Page): Promise<void> {
    await page.goto(`/terreno/auditorias/${recinto}`);
    const empezar = page.getByRole('button', { name: 'Empezar el checklist' });
    const primerGrupo = page.getByRole('group', { name: /^Resultado de MUNG-\d{6}$/ }).first();

    // La pantalla nace en un esqueleto («Cargando el checklist…») y recién después decide entre el botón
    // (auditoría sin empezar) y el checklist (auditoría retomada). isVisible() no espera: hay que aguardar
    // a que salga del esqueleto ANTES de bifurcar, o el clic se salta y el checklist nunca se abre.
    await expect(empezar.or(primerGrupo)).toBeVisible();
    if (await empezar.isVisible()) {
        await empezar.click();
    }
    await expect(primerGrupo).toBeVisible();
}
```

Razones de cada decisión (para que no se «mejoren»):

- `expect(empezar.or(primerGrupo)).toBeVisible()` es la aserción que espera (web-first, con el
  `expect.timeout` de 15 s de la config). `empezar` y los grupos son excluyentes en el árbol de React
  (`Checklist.tsx:81-97`), y `primerGrupo` ya lleva `.first()`, así que el `or` nunca viola el modo estricto.
- El `isVisible()` que queda se evalúa sobre un estado YA asentado: es una bifurcación, no una espera. Va
  **sin** `.catch(() => false)`: si falla, tiene que verse.
- Prohibido resolverlo con `waitForTimeout`, con `waitForLoadState('networkidle')`, subiendo `retries` o
  `timeout`, o envolviendo el clic en `try/catch`.

**Rojo previo (ya registrado por el arquitecto antes de sellar, sobre el spec original):** el comando de
verificación de abajo, sobre el código de la base, falla (al menos un test rojo en 5 repeticiones sin
reintentos). Queda en `verificacion.txt` como bloque `tarea=1 rojo=1`.

**Verificación 1a (la corre el constructor):** tipos del proyecto e2e.

```bash
bash $S/verificar.sh terreno-checklist-espera 1 'cd e2e && npx tsc --noEmit'
```

Salida esperada: sin errores, código 0.

**Verificación 1b (la corre el ARQUITECTO, no el constructor):** aceptación contra el stack local del carril.
Es pesada (Playwright) y va por la fila `carga-segura`, que puede tardar; el constructor **no** la lanza ni
espera por ella, y **no** levanta ni baja contenedores.

```bash
bash $S/verificar.sh terreno-checklist-espera 1 'cd e2e && BASE_URL=http://127.0.0.1:8042 E2E_RECINTO_ID="$(cat ../.superpowers/minimax/terreno-checklist-espera/recinto.txt)" ~/bin/carga-segura inv-b -- npx playwright test tests/terreno-checklist.spec.ts --config .auth/pw-carril.config.ts --project=chromium --repeat-each=5 --retries=0'
```

(`e2e/.auth/pw-carril.config.ts` es un envoltorio local e ignorado de la config del repo: añade
`reducedMotion: 'reduce'`, `--disable-webgl` y quita el `webServer`. El stack es el contenedor
`inv-b-checklist` con MariaDB efímera y datos sintéticos; lo levanta y lo borra el arquitecto.)

Salida esperada: los 5 tests del spec × 5 repeticiones (más el setup) en verde, `0 failed`, `0 flaky`,
código 0.

**Criterios de aceptación:**

1. `abrirChecklist` espera con una aserción web-first a que la pantalla salga del esqueleto antes de decidir
   si hace clic; no queda ningún `isVisible()`/`isHidden()` usado como espera ni ningún `.catch(() => false)`
   en `e2e/tests`.
2. El spec pasa 5 corridas seguidas sin reintentos (`--repeat-each=5 --retries=0`) contra el stack local.
3. `cd e2e && npx tsc --noEmit` sale 0.
4. El diff toca solo `e2e/tests/terreno-checklist.spec.ts` (fuera de `.superpowers/`).
5. Un commit local, mensaje en español con Conventional Commits (`fix(e2e): …` con el porqué), sin
   `Co-Authored-By` ni atribución a ninguna IA, hecho con `git commit --only -- e2e/tests/terreno-checklist.spec.ts`.
   Sin push.

**Verificación final (la corre el arquitecto):** `red-team-fuzzer .` y
`universal-pattern-detector --with-semgrep .` con `verificar.sh terreno-checklist-espera final`, ambos en 0.

## Fuera de alcance

- Código del producto (`resources/`, `app/`, `routes/`): la pantalla funciona; no se toca.
- `e2e/playwright.config.ts` (incluido `retries: 1`) y cualquier otro spec.
- Los `waitForTimeout` de `recorrido.spec.ts`, `animacion-panel.spec.ts` e `interaccion.spec.ts`, y los
  `locator.count()` usados como sondeo en `interaccion.spec.ts`: son esperas fijas / sondeos de specs de
  medición, no el antipatrón `isVisible()` de este carril. Si se quieren revisar, es otro carril.
- La barra lateral móvil de Filament, la cabecera de la consola y el exportador DAF (otros puntos del mismo
  reporte): tienen sus propios carriles.
- Archivos de entorno, contenedores, CI, dependencias. Nada de `npm install`.
- Push, PR y merge: los hace el arquitecto tras el APROBADO.

PLAN_LISTO
