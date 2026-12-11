# Plan: dos arreglos en el PR del revisor QR (aviso doble en «QR inválido» y selector de foto en inglés)

Zona sensible: no (solo presentación)

## Datos de cliente: no

## Docker permitido: no

Repo `feria-graneros` (Municipalidad de Graneros, entidad muni) · worktree `/home/cesar/ai-worktrees/feria-qr-muniui` ·
rama `feature/claude-scanner-muni-ui-20261206` (PR #171, abierto, sin fusionar) · base de este plan: la cabeza
**a6986ff** de esa rama. César aprobó las capturas del PR y, antes de fusionar, pidió dos arreglos en el mismo PR:

- **(a)** en «QR inválido» el mensaje sale dos veces: el aviso en línea (`MuniAviso`) y el aviso flotante de sonner;
- **(b)** el selector de foto muestra «Choose File / No file chosen» (texto nativo del navegador, en inglés): tiene que
  decir «Elegir foto» y el nombre del archivo o «Ningún archivo seleccionado».

Construye: **MiniMax** (zona no sensible). **Sin despliegue mientras haya ferias.** Entregable: los commits locales
en la rama, las 10 capturas regeneradas en `/home/cesar/Dev/reports/muni/feria-qr-muniui/` y `reporte.md`. La
publicación (push al PR) la hace el coordinador, no este plan.

Reglas de trabajo para quien construye:
- Un commit local por tarea, mensaje en español con el porqué, **sin ninguna atribución a IA**. Siempre
  `git -c core.fsmonitor=false commit --only -m "…" -- <rutas>`; un archivo nuevo necesita antes `git add -- <ruta>`.
  Nada de push, PR ni merge.
- No leer ni crear `.env`. No tocar `.githooks/`, `.github/`, `composer.json`, `package.json`, los `package-lock.json`,
  `vendor/`, ni nada fuera de las rutas que cada tarea nombra. No cambiar dependencias.
- Prohibido `docker`, `podman`, `nsenter`, y leer entorno o credenciales ajenas.
- `verificacion.txt` lo escribe solo `verificar.sh` (solo anexar). No se edita, no se borra, no se regenera.
- El motor de pruebas es el comando literal de cada `verificar.sh` de este plan. No hay alternativas.
- Si algo exige salirse de estas reglas, se escribe
  `/home/cesar/ai-worktrees/feria-qr-muniui/.superpowers/minimax/feria-qr-muniui-r2/bloqueo.md` con el motivo exacto
  y se detiene. No se busca un rodeo.

## Entorno

- **Sin `.env`, sin Docker, sin base de datos.** Pest con BD, PHPStan y el E2E del stack vivo corren en el CI de GitHub
  sobre el PR, no acá.
- **No borrar nada en `/tmp`** (tmpfs que ya se quedó sin inodos). Todo comando de Node/Playwright exporta
  `TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp` (`mkdir -p` si no existe). Si sale `ENOSPC`: `bloqueo.md` con
  `df -i /tmp`.
- Rutas absolutas; nunca cambiar de directorio con `cd` encadenado (un hook lo bloquea): `npm --prefix`, `git -C` o el
  binario por ruta. `verificar.sh` corre cada comando con `bash -c` en la raíz del repo: dentro de sus comandos valen
  rutas relativas.
- Node: `/home/cesar/.nvm/versions/node/v22.23.4/bin` (v22.23.4).
- PHP: `/tmp/pest-privado-develop-verde/bin/php` (8.5.13). Control previo: `test -x /tmp/pest-privado-develop-verde/bin/php`;
  si sale ≠0, `bloqueo.md` («falta el PHP 8.5 de pruebas») y detenerse.
- `node_modules/`, `e2e/node_modules/`, `vendor/` y `public/build/` ya están (ignorados por git). Si falta
  `node_modules/` o `e2e/node_modules/`: `npm --prefix <ruta> ci --no-audit --no-fund` con el Node de arriba. Si
  falta `vendor/`: `bloqueo.md` (este plan no da Composer).
- Navegador: Playwright 1.65.2 (`e2e/node_modules`) con el Chromium de `~/.cache/ms-playwright`. Nada de
  `playwright install --with-deps`.
- **Antes de la Tarea 1**: `git -C /home/cesar/ai-worktrees/feria-qr-muniui rev-parse --short HEAD` = `a6986ff` y `git -C /home/cesar/ai-worktrees/feria-qr-muniui status --porcelain` vacío. Si no:
  `bloqueo.md` y detenerse.

Alias usados abajo (se escriben literales en cada `verificar.sh`):
- **ARNÉS** = `export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness`
- **TSC** = `export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run typecheck && npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui/e2e run typecheck`
- **BUILD** = `export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run build`
- **PIEL** = `/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Feature/TerrenoUsaShadcnSobreTokensMunicipalesTest.php --colors=never` (no usa BD)

No hay ESLint ni Prettier en el repo: el «lint» del front es TSC (raíz + `e2e/`).

## Diagnóstico (sobre a6986ff)

### (a) El mensaje de «QR inválido» sale dos veces: causa

En `resources/js/pages/Terreno/Scanner.tsx`, la rama «no encontrado» del manejador `buscar` (l.160-197) hace DOS
cosas con el mismo texto del servidor:

- l.186-187 `setMensaje(respuesta.mensaje)` / `setMensajeTipo(respuesta.mensajeTipo)` → el JSX pinta el aviso en línea
  `MuniAviso … role="status"` (l.452-456) dentro de la región `aria-live="polite" aria-atomic="true"` (l.451);
- l.188 `avisar(respuesta.mensaje ?? 'No se encontró el puesto.', respuesta.mensajeTipo ?? 'warn')` → aviso flotante
  de sonner (`resources/js/components/ui/sonner.tsx:89-94`), que se pinta con su propio `role="status"`
  (`ContenidoAviso`, `sonner.tsx:69-81`) dentro de la sección `aria-live="polite"` que monta sonner (el `<Toaster />`
  está en `CascaraTerreno.tsx:131`).

Medido en el arnés (a6986ff, 800 ms después de buscar): **2** elementos `role="status"` con el texto del servidor (el
aviso en línea y el flotante). El lector de pantalla lo anuncia dos veces y la persona lo ve dos veces.

Otros `avisar` del mismo archivo **no** tienen aviso en línea y no se tocan: búsqueda vacía (l.165), error de red al
buscar (l.191), cámara (l.246), cola offline (l.287, l.291) y resultado del registro (l.329; el E2E real
`e2e/tests/manual.spec.ts:48` espera ese flotante «Visita registrada»).

### (a) Decisión: quitar el flotante solo cuando hay aviso en línea

El flotante se dispara desde la lógica (el manejador `buscar`). Las dos salidas posibles:

1. **No pintar el aviso en línea** (solo JSX). Se descarta: el flotante desaparece a los 2,8 s (`DURACION`,
   `sonner.tsx:25`). En la calle, con sol y una mano ocupada, el fiscalizador puede no alcanzar a leerlo (WCAG 2.2.1,
   tiempo suficiente). Además aparece abajo, lejos del campo de búsqueda donde está la vista. Y se perdería el aviso
   persistente que fijan la Tarea 1 y el helper `estadoInvalido` del arnés (`main [aria-live="polite"] [role="status"]`).
2. **Quitar el flotante solo cuando hay aviso en línea** (elegida). El aviso en línea es persistente, está junto al
   campo, lleva texto + glifo del tono y un solo `role="status"`. Es **un único anuncio**, el más útil.

La edición es una sola línea del manejador: la l.188 pasa a avisar **solo si el servidor no mandó texto**
(`respuesta.mensaje === null`). En ese caso no hay aviso en línea (el JSX solo lo pinta con `mensaje !== null`, l.452)
y el flotante de respaldo con el literal `'No se encontró el puesto.'` se conserva tal cual. No cambia la cola, los
endpoints, el GPS ni ningún texto. Un test de guardia fija ese respaldo (R1g).

Fuera de esta corrección, anotado como deuda: la región `aria-live` de l.451 envuelve también la ficha y el formulario
con `aria-atomic="true"`, y dentro hay `role="status"` anidados. Viene de antes del PR y lo fija el test de
caracterización de la Tarea 1 del PR. No se toca aquí.

### (b) «Choose File / No file chosen»: causa

`resources/js/components/terreno/EntradaFoto.tsx:39-48` usa `<Input type="file">` (`ui/input`). El botón y el
«ningún archivo» de un `<input type="file">` los pinta el navegador, en SU idioma (Chromium en inglés: «Choose File»,
«No file chosen»). No hay atributo para traducirlos.

Contratos del archivo que se conservan literales:
- `id="visita-foto"`, `accept="image/jpeg,image/png,image/webp,image/heic,image/heif"`, `capture="environment"`,
  `htmlFor="visita-foto"` (los lee como texto `tests/Feature/Feria/FiscalizacionFotoTest.php:259-261`);
- `aria-describedby` hacia `visita-foto-ayuda`, `disabled={procesando}`, `onChange` que llama a `onElegir`;
- los textos «Foto de evidencia (opcional)», la ayuda, «Preparando la foto…», el error, la vista previa y el `Sheet`.

`EntradaFoto` no tiene `data-testid` ni `data-tour` (medido con `grep`): no hay nada que conservar ahí.

Lógica que **no** se toca: la reducción y el error viven en `resources/js/hooks/useFotoComprimida.ts:82-102`
(`elegir`: lee `files[0]`, comprime, y si falla pone `ERROR_FOTO` y vacía el `value` del campo). El GPS no está en
`EntradaFoto`: lo pide `Scanner.tsx:311` (`obtener()`) al registrar. `EntradaFoto` solo recibe `foto`, `error`,
`procesando` y `onElegir`.

### (b) Diseño

Patrón «control nativo oculto pero vivo + etiqueta con forma de botón» (muni-ui no trae un Blade de selector de
archivo; se porta en `muni-react.css` con tokens, como el resto):

- El `<input type="file">` sigue en el DOM, con los mismos atributos. Queda **visualmente oculto** (1×1 px,
  `clip-path: inset(50%)`), pero se enfoca con Tab, se abre con Espacio y lo nombran sus dos `<label for>`:
  «Foto de evidencia (opcional)» y «Elegir foto».
- Lo visible es `<label htmlFor="visita-foto" className="muni-btn muni-btn--ghost muni-btn--sm">`: tocarlo abre el
  selector, porque es la etiqueta del campo. Mide 44 px de alto (`.muni-btn`). El foco del campo se dibuja en la
  etiqueta (`.muni-archivo__control:focus-visible + .muni-btn`).
- Al lado, `<span id="visita-foto-nombre">`: el nombre del archivo elegido o «Ningún archivo seleccionado».
  `aria-describedby="visita-foto-nombre visita-foto-ayuda"`, así que el lector dice también el nombre.
- El nombre es estado de presentación (`useState` en `EntradaFoto`). Un `alElegir` lo guarda y llama a `onElegir`
  con el mismo evento. Si el hook rechaza la foto (`error !== ''`), se vuelve a mostrar «Ningún archivo
  seleccionado», que coincide con el campo vaciado por el hook.
- `ui/label` → `MuniEtiqueta`; `ui/input` sale; `ui/sheet` (vista previa) se queda.

El contenedor `data-fuera-alcance="entrada-foto"` de `FormularioVisita.tsx:111` **se queda**. El botón de vista
previa (con foto) sigue fuera de alcance. El selector nuevo se prueba aparte: axe con `.include` de ese contenedor
sin foto, 44 px y foco.

### Medido por el arquitecto (6-dic, plan aplicado sobre a6986ff y luego revertido)

- Prueba completa: los bloques de este plan, extraídos tal cual y aplicados tarea por tarea sobre a6986ff. Cada
  comando `verificar.sh` se corrió literal con `bash -c` en la raíz del repo; después todo se revirtió.
- Tarea 1:
  - rojo: **1 failed, 1 passed** (R1 recibió `{ anuncios: 2, flotantes: 1 }`);
  - verde: arnés **40 passed**, TSC 0, guarda de `Scanner.tsx` 0.
- Tarea 2:
  - rojo: **3 failed, 3 passed**;
  - verde: arnés **46 passed**, TSC 0, build 0, PIEL 9 passed, control de literales y de `hooks/` y `lib/` 0.
- Tarea 3: `--project=capturas` con `CAPTURAS_DIR` en un directorio temporal de `~/.cache`: **10 passed**.
  - En «QR inválido» hay un solo aviso, sin flotante.
  - En «QR válido», el formulario muestra «Elegir foto · Ningún archivo seleccionado», en los dos temas.
- Verificación final:
  - arnés 46 passed; `--list` 0 («Total: 46 tests in 5 files»); TSC, build y PIEL en verde;
  - alcance exacto 0 (las 5 rutas; los archivos nuevos se marcaron con `git add -N` solo para medir);
  - control `--help` 0; `red-team-fuzzer --base a6986ff .` 0; `universal-pattern-detector --with-semgrep --base a6986ff .` 0;
  - el control de árbol limpio no aplica sin commits: en la medición listó exactamente las 5 rutas del plan y nada más.
- Estabilidad: los 8 tests nuevos ×3 (`--repeat-each=3`): 24/24.
- Trampa medida: `toHaveCount` reintenta hasta 5 s, el flotante caduca a los 2,8 s y el test daba **verde falso** en
  la base. Por eso R1 cuenta una sola vez, sin reintentos, 800 ms después de buscar.

## Patrones de diseño (Refactoring Guru)

- **Adapter** (ya en el PR): `components/muni/*` adapta los contratos Blade de muni-ui a React. El selector de archivo
  sigue la misma idea, con clases `muni-*` y tokens.
- **Decorator** liviano: `alElegir` envuelve `onElegir` para recordar el nombre sin cambiar el contrato del hook.
- Se descarta un componente `MuniSelectorArchivo` genérico: hay un solo consumidor (YAGNI).

---

## Tarea 1: un solo anuncio en «QR inválido»

Archivos: `e2e/harness/tests/scanner-un-anuncio.spec.ts` (nuevo), `resources/js/pages/Terreno/Scanner.tsx` (l.188).

### Test primero: `e2e/harness/tests/scanner-un-anuncio.spec.ts`

```ts
import { expect, test } from '@playwright/test';
import { abrir, buscar, MENSAJE_INVALIDO, RESPUESTA_INVALIDA, simularBusqueda } from './datos';

/**
 * Corrección pedida por César en el PR del revisor QR: en «QR inválido» el
 * mensaje salía DOS veces (aviso en línea y aviso flotante de sonner) y se
 * anunciaba dos veces. Datos ficticios (Ley 21.719).
 */

test.describe('R1 · un solo anuncio por resultado de búsqueda', () => {
  test('R1 · QR inválido: el mensaje se anuncia una sola vez y queda en pantalla', async ({ page }) => {
    await abrir(page);
    await simularBusqueda(page, RESPUESTA_INVALIDA);
    await buscar(page, 'ZZ-99');

    const enLinea = page.locator('main .muni-alert[role="status"]').filter({ hasText: MENSAJE_INVALIDO });

    await expect(enLinea).toBeVisible();
    // Se da tiempo a que el aviso flotante (si lo hubiera) entre en pantalla y se cuenta UNA vez, sin
    // reintentos: `toHaveCount` reintenta hasta 5 s y el flotante caduca a los 2,8 s (daría un falso verde).
    await page.waitForTimeout(800);

    const anuncios = await page.locator('[role="status"], [role="alert"]').filter({ hasText: MENSAJE_INVALIDO }).count();
    const flotantes = await page.locator('[data-sonner-toast]').filter({ hasText: MENSAJE_INVALIDO }).count();

    expect({ anuncios, flotantes }).toEqual({ anuncios: 1, flotantes: 0 });
    // El aviso en línea no caduca (el flotante duraba 2,8 s).
    await page.waitForTimeout(3_200);
    await expect(enLinea).toBeVisible();
  });

  test('R1g · sin texto del servidor no hay aviso en línea: el flotante de respaldo se conserva', async ({ page }) => {
    await abrir(page);
    await simularBusqueda(page, { ...RESPUESTA_INVALIDA, mensaje: null, mensajeTipo: null });
    await buscar(page, 'ZZ-99');

    await expect(page.locator('[data-sonner-toast]').filter({ hasText: 'No se encontró el puesto.' })).toBeVisible();
    expect(await page.locator('main .muni-alert').count()).toBe(0);
  });
});
```

**Rojo:**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 1 --rojo 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness e2e/harness/tests/scanner-un-anuncio.spec.ts'
```

Esperado: **1 failed, 1 passed**.
- Falla R1: `{ anuncios: 2, flotantes: 1 }` en lugar de `{ anuncios: 1, flotantes: 0 }`.
- Pasa R1g, que es la guardia del respaldo: hoy ya se cumple y tiene que seguir cumpliéndose.

Si el número es otro, anotar en `reporte.md` cuál y por qué. Si R1 pasa sobre a6986ff, `bloqueo.md`: el test no
detecta el defecto.

### Implementación

En `resources/js/pages/Terreno/Scanner.tsx`, reemplazar **solo** la l.188:

```tsx
                    avisar(respuesta.mensaje ?? 'No se encontró el puesto.', respuesta.mensajeTipo ?? 'warn');
```

por estas cinco líneas (misma sangría de 20 espacios):

```tsx
                    // Con texto del servidor, el aviso en línea (role="status") ya lo anuncia y queda a la
                    // vista: un segundo aviso flotante lo repetía. El flotante queda solo de respaldo.
                    if (respuesta.mensaje === null) {
                        avisar('No se encontró el puesto.', respuesta.mensajeTipo ?? 'warn');
                    }
```

Nada más cambia en `Scanner.tsx`.

**Verde:**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 1 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 1 'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run typecheck && npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui/e2e run typecheck'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 1 'd=$(git -C /home/cesar/ai-worktrees/feria-qr-muniui diff -U0 a6986ff -- resources/js/pages/Terreno/Scanner.tsx); test "$(grep -c "^@@" <<<"$d")" = 1 && grep -q "^@@ -188 +188,5 @@" <<<"$d" && grep -q "^-.*avisar(respuesta.mensaje ?? " <<<"$d" && grep -q "^+ *if (respuesta.mensaje === null) {$" <<<"$d" && test "$(grep -c "^+.*avisar(" <<<"$d")" = 1'
```

Esperado:
- arnés **40 passed** (38 del PR + 2), TSC 0;
- la guarda de `Scanner.tsx` sale 0. Exige:
  - un solo bloque de diff, en `-188 +188,5`;
  - que lo quitado sea el `avisar(respuesta.mensaje ?? …`;
  - que lo agregado traiga `if (respuesta.mensaje === null) {` y un solo `avisar(`.

  Así no entra nada de cola, endpoints, GPS ni textos.

Commit:

```
git -C /home/cesar/ai-worktrees/feria-qr-muniui add -- e2e/harness/tests/scanner-un-anuncio.spec.ts
git -C /home/cesar/ai-worktrees/feria-qr-muniui -c core.fsmonitor=false commit --only -m "fix(terreno): «QR inválido» se anuncia una sola vez (el aviso en línea queda; el flotante solo si el servidor no manda texto)" -- e2e/harness/tests/scanner-un-anuncio.spec.ts resources/js/pages/Terreno/Scanner.tsx
```

Controles post-commit (si cualquiera ≠0: `bloqueo.md`):

```
test "$(git -C /home/cesar/ai-worktrees/feria-qr-muniui show --name-only --format= HEAD | sort | tr '\n' ' ')" = "e2e/harness/tests/scanner-un-anuncio.spec.ts resources/js/pages/Terreno/Scanner.tsx "
test -z "$(git -C /home/cesar/ai-worktrees/feria-qr-muniui status --porcelain -- ':!.superpowers')"
```

---

## Tarea 2: selector de foto en español

Archivos: `e2e/harness/tests/scanner-foto-es.spec.ts` (nuevo), `resources/js/components/terreno/EntradaFoto.tsx`,
`resources/css/muni-react.css`.

### Test primero: `e2e/harness/tests/scanner-foto-es.spec.ts`

```ts
import AxeBuilder from '@axe-core/playwright';
import { expect, test } from '@playwright/test';
import { estadoValido, TEMAS } from './datos';

/**
 * Corrección pedida por César en el PR del revisor QR: el selector de foto
 * mostraba el texto nativo del navegador («Choose File / No file chosen»), en
 * inglés. Datos ficticios (Ley 21.719).
 */

/** PNG de 1×1 (un píxel) para elegir una foto sin tocar el disco. */
const PNG_1X1 = Buffer.from(
  'iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg==',
  'base64',
);

test.describe('R2 · selector de foto en español', () => {
  test('R2 · botón «Elegir foto» asociado al campo, texto en español y control nativo oculto', async ({ page }) => {
    await estadoValido(page);

    const campo = page.locator('#visita-foto');
    const boton = page.locator('label[for="visita-foto"].muni-btn');

    await expect(boton).toHaveText('Elegir foto');
    await expect(page.getByLabel('Elegir foto')).toHaveAttribute('id', 'visita-foto');
    await expect(page.getByLabel('Foto de evidencia (opcional)')).toHaveAttribute('id', 'visita-foto');
    await expect(page.locator('#visita-foto-nombre')).toHaveText('Ningún archivo seleccionado');
    await expect(campo).toHaveAttribute('aria-describedby', 'visita-foto-nombre visita-foto-ayuda');

    // El control nativo (que pinta «Choose File / No file chosen») no se ve: mide 1×1 y está recortado.
    const caja = await campo.boundingBox();

    expect(caja === null || (caja.width <= 1 && caja.height <= 1)).toBe(true);
  });

  test('R2g · el campo conserva id, accept, capture y la etiqueta de siempre', async ({ page }) => {
    await estadoValido(page);

    const campo = page.locator('#visita-foto');

    await expect(campo).toHaveAttribute('type', 'file');
    await expect(campo).toHaveAttribute('accept', 'image/jpeg,image/png,image/webp,image/heic,image/heif');
    await expect(campo).toHaveAttribute('capture', 'environment');
    await expect(page.getByLabel('Foto de evidencia (opcional)')).toHaveAttribute('type', 'file');
  });

  test('R2 · elegir con el botón abre el selector y muestra el nombre del archivo', async ({ page }) => {
    await estadoValido(page);

    await expect(page.locator('label[for="visita-foto"].muni-btn')).toHaveCount(1);

    const [selector] = await Promise.all([
      page.waitForEvent('filechooser'),
      page.locator('label[for="visita-foto"].muni-btn').click(),
    ]);

    await selector.setFiles({ name: 'evidencia-ficticia.png', mimeType: 'image/png', buffer: PNG_1X1 });

    await expect(page.locator('#visita-foto-nombre')).toHaveText('evidencia-ficticia.png');
    await expect(page.getByRole('img', { name: 'Vista previa de la foto de evidencia' })).toBeVisible();
  });

  test('R2 · con teclado el foco llega al campo y se ve en el botón (44×44)', async ({ page }) => {
    await estadoValido(page);

    await page.locator('#visita-observacion').focus();
    await page.keyboard.press('Tab');
    await expect(page.locator('#visita-foto')).toBeFocused();
    await expect(page.locator('label[for="visita-foto"].muni-btn')).toHaveCount(1);

    const boton = await page.locator('label[for="visita-foto"].muni-btn').evaluate((nodo) => {
      const estilo = getComputedStyle(nodo);
      const caja = nodo.getBoundingClientRect();

      return { contorno: estilo.outlineStyle, ancho: Math.round(caja.width), alto: Math.round(caja.height) };
    });

    expect(boton.contorno).toBe('solid');
    expect(boton.ancho).toBeGreaterThanOrEqual(44);
    expect(boton.alto).toBeGreaterThanOrEqual(44);
  });

  for (const tema of TEMAS) {
    test(`R2g · axe sin violaciones en el selector de foto · ${tema}`, async ({ page }) => {
      await page.emulateMedia({ reducedMotion: 'reduce' });
      await estadoValido(page, tema);

      const resultado = await new AxeBuilder({ page })
        .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'])
        .include('[data-fuera-alcance="entrada-foto"]')
        .analyze();

      expect(
        resultado.violations.map((v) => `${v.id}: ${v.nodes.map((n) => n.target.join(' ')).join(' | ')}`),
      ).toEqual([]);
    });
  }
});
```

**Rojo:**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 2 --rojo 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness e2e/harness/tests/scanner-foto-es.spec.ts'
```

Esperado: **3 failed, 3 passed**.
- Fallan los tres R2:
  - no existe la etiqueta-botón «Elegir foto» ni `#visita-foto-nombre`;
  - no hay `label[for="visita-foto"].muni-btn` que abra el selector;
  - el foco no se dibuja en ningún botón.
- Pasan las tres R2g, que son guardias: los atributos de siempre y axe sobre el selector en los dos temas. Pasan antes
  y después.

Si el número es otro, anotar en `reporte.md` cuál y por qué.

### Implementación

**`resources/js/components/terreno/EntradaFoto.tsx`** (contenido completo; se escribe el archivo entero tal cual).
Cambia:
- imports `ui/input` y `ui/label` → `MuniEtiqueta`;
- el `<Input type="file">` → `<input>` nativo con los mismos atributos, `onChange={alElegir}`, `aria-describedby`
  con el nombre delante de la ayuda y la clase `muni-archivo__control`;
- se agregan la etiqueta-botón y el nombre;
- el comentario de cabecera explica el porqué.

Ayuda, «Preparando la foto…», error, vista previa y `Sheet` quedan igual (base l.49-99).

```tsx
import { useState } from 'react';
import type { ChangeEvent } from 'react';
import { MuniEtiqueta } from '../muni/MuniEtiqueta';
import {
    Sheet,
    SheetCloseButton,
    SheetContent,
    SheetDescription,
    SheetHeader,
    SheetTitle,
} from '../ui/sheet';

interface Props {
    foto: string | null;
    error: string;
    procesando: boolean;
    onElegir: (evento: ChangeEvent<HTMLInputElement>) => void;
}

/** Lo que se lee junto al botón cuando no hay foto elegida (o la elegida no sirvió). */
const SIN_ARCHIVO = 'Ningún archivo seleccionado';

/**
 * Entrada de la foto de evidencia.
 *
 * `accept` y `capture` son los mismos de la app anterior: la cámara del
 * teléfono abre directo (`capture="environment"`) y se aceptan los formatos
 * que el servidor sabe decodificar, incluidos HEIC (que el iPhone entrega por
 * defecto y el navegador convierte).
 *
 * El `<input type="file">` nativo pinta su botón y su «ningún archivo» en el
 * idioma del NAVEGADOR («Choose File / No file chosen» en un teléfono en
 * inglés). Por eso el control nativo queda oculto a la vista pero vivo (se
 * enfoca con Tab, el lector lo anuncia y sus dos etiquetas lo nombran) y lo
 * que se ve es una etiqueta con forma de botón muni, «Elegir foto», más el
 * nombre del archivo en español. La reducción de la foto y el resto siguen en
 * `useFotoComprimida` (no se tocan): aquí solo se recuerda el NOMBRE elegido
 * para mostrarlo.
 *
 * La vista previa abre en un PANEL LATERAL (`Sheet`): en la calle, con una
 * sola mano libre y el teléfono a contraluz, ver la foto grande es la
 * diferencia entre registrar la evidencia correcta y repetir la foto.
 */
export default function EntradaFoto({ foto, error, procesando, onElegir }: Props) {
    const [ampliada, setAmpliada] = useState(false);
    const [nombre, setNombre] = useState('');

    const alElegir = (evento: ChangeEvent<HTMLInputElement>): void => {
        setNombre(evento.target.files?.[0]?.name ?? '');
        onElegir(evento);
    };

    return (
        <>
            <MuniEtiqueta htmlFor="visita-foto">Foto de evidencia (opcional)</MuniEtiqueta>
            <div className="muni-archivo">
                <input
                    id="visita-foto"
                    type="file"
                    accept="image/jpeg,image/png,image/webp,image/heic,image/heif"
                    capture="environment"
                    onChange={alElegir}
                    aria-describedby="visita-foto-nombre visita-foto-ayuda"
                    disabled={procesando}
                    className="muni-archivo__control"
                />
                <label htmlFor="visita-foto" className="muni-btn muni-btn--ghost muni-btn--sm">
                    <i className="fa-solid fa-camera" aria-hidden="true" /> Elegir foto
                </label>
                <span id="visita-foto-nombre" className="muni-archivo__nombre">
                    {nombre !== '' && error === '' ? nombre : SIN_ARCHIVO}
                </span>
            </div>
            <p id="visita-foto-ayuda" className="m-0 font-mono text-[11px] text-muted-foreground">
                Se reduce en el teléfono antes de enviarla. Se guarda también la hora y, si el teléfono la
                entrega, la ubicación del registro.
            </p>
            {procesando ? (
                <p className="m-0 font-mono text-[11px] text-muted-foreground" role="status">
                    Preparando la foto…
                </p>
            ) : null}
            {error !== '' ? (
                <p className="m-0 font-mono text-[11px] text-destructive" role="alert">
                    {error}
                </p>
            ) : null}
            {foto !== null ? (
                <>
                    <button
                        type="button"
                        onClick={() => setAmpliada(true)}
                        className="w-fit rounded-md border border-border bg-card p-1"
                    >
                        <img
                            src={foto}
                            alt="Vista previa de la foto de evidencia"
                            width={160}
                            height={120}
                            className="block h-auto max-w-40 rounded-[7px]"
                        />
                        <span className="mt-1 block text-[11px] text-muted-foreground">
                            Ver la foto completa
                        </span>
                    </button>

                    <Sheet open={ampliada} onOpenChange={setAmpliada}>
                        <SheetContent side="bottom" className="max-h-[85vh] overflow-y-auto">
                            <SheetHeader>
                                <SheetTitle>Foto de evidencia</SheetTitle>
                                <SheetDescription>
                                    Revisa la foto antes de registrar la visita.
                                </SheetDescription>
                            </SheetHeader>
                            <SheetCloseButton />
                            <img
                                src={foto}
                                alt="Foto de evidencia en tamaño completo"
                                className="w-full rounded-md border border-border"
                            />
                        </SheetContent>
                    </Sheet>
                </>
            ) : null}
        </>
    );
}
```

**`resources/css/muni-react.css`**: agregar este bloque **dentro** de `@layer components`, inmediatamente después de la
línea `    .muni-solapa:focus-visible { outline: 3px solid var(--muni-focus); outline-offset: -3px; }` (l.301) y antes
de la `}` que cierra la capa (l.302):

```css
    /* ── selector de archivo (no hay Blade en muni-ui: patrón input oculto + etiqueta-botón) ──
       El <input type="file"> queda fuera de la vista pero VIVO: recibe el foco
       con Tab, abre el selector con Espacio y lo nombran sus dos <label>. Lo
       visible es la etiqueta con forma de `.muni-btn` (abre el selector al
       tocarla, por ser <label for>) y el nombre del archivo en español. */
    .muni-archivo { position: relative; display: flex; flex-wrap: wrap; align-items: center; gap: 10px; }
    .muni-archivo__control {
        position: absolute;
        width: 1px;
        height: 1px;
        margin: -1px;
        padding: 0;
        border: 0;
        overflow: hidden;
        clip-path: inset(50%);
        white-space: nowrap;
    }
    .muni-archivo__control:focus-visible + .muni-btn {
        outline: 3px solid var(--muni-focus);
        outline-offset: 2px;
        box-shadow: var(--muni-ring);
    }
    .muni-archivo__control:disabled + .muni-btn { opacity: 0.5; cursor: not-allowed; pointer-events: none; }
    .muni-archivo__nombre {
        min-width: 0;
        font-family: var(--muni-font-mono);
        font-size: 12px;
        color: var(--muni-muted);
        overflow-wrap: anywhere;
    }
```

Solo tokens `--muni-*`; ningún color literal.

**Verde:**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 2 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 2 'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run typecheck && npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui/e2e run typecheck'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 2 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run build'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 2 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Feature/TerrenoUsaShadcnSobreTokensMunicipalesTest.php --colors=never'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 2 'grep -qF "htmlFor=\"visita-foto\"" resources/js/components/terreno/EntradaFoto.tsx && grep -qF "capture=\"environment\"" resources/js/components/terreno/EntradaFoto.tsx && grep -qF "image/jpeg,image/png,image/webp,image/heic,image/heif" resources/js/components/terreno/EntradaFoto.tsx && git -C /home/cesar/ai-worktrees/feria-qr-muniui diff --quiet a6986ff -- resources/js/hooks resources/js/lib resources/js/components/terreno/FormularioVisita.tsx && ! grep -nE "#[0-9a-fA-F]{3,8}\b" resources/css/muni-react.css'
```

Esperado:
- arnés **46 passed** (40 + 6), TSC 0, build 0, PIEL 9 passed;
- el último control sale 0. Comprueba:
  - los tres literales que lee `FiscalizacionFotoTest` (Pest, en CI);
  - que `hooks/`, `lib/` (reducción de la foto, cola, GPS, tipos) y `FormularioVisita.tsx` no cambian;
  - que la hoja no tiene colores literales.

Commit:

```
git -C /home/cesar/ai-worktrees/feria-qr-muniui add -- e2e/harness/tests/scanner-foto-es.spec.ts
git -C /home/cesar/ai-worktrees/feria-qr-muniui -c core.fsmonitor=false commit --only -m "fix(terreno): selector de foto en español («Elegir foto» y nombre del archivo) con el campo nativo oculto pero accesible" -- e2e/harness/tests/scanner-foto-es.spec.ts resources/js/components/terreno/EntradaFoto.tsx resources/css/muni-react.css
```

Controles post-commit (si cualquiera ≠0: `bloqueo.md`):

```
test "$(git -C /home/cesar/ai-worktrees/feria-qr-muniui show --name-only --format= HEAD | sort | tr '\n' ' ')" = "e2e/harness/tests/scanner-foto-es.spec.ts resources/css/muni-react.css resources/js/components/terreno/EntradaFoto.tsx "
test -z "$(git -C /home/cesar/ai-worktrees/feria-qr-muniui status --porcelain -- ':!.superpowers')"
```

---

## Tarea 3: regenerar las 10 capturas

Antes, se guarda la copia de las que aprobó César (copiar, no mover; nada se borra):

```
mkdir -p /home/cesar/Dev/reports/muni/feria-qr-muniui/aprobadas-a6986ff && cp /home/cesar/Dev/reports/muni/feria-qr-muniui/scanner-*.png /home/cesar/Dev/reports/muni/feria-qr-muniui/aprobadas-a6986ff/
```

Comando (el mismo `capturas.spec.ts` del PR, sin cambios):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 3 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; export CAPTURAS_DIR=/home/cesar/Dev/reports/muni/feria-qr-muniui; mkdir -p $CAPTURAS_DIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=capturas && test "$(ls $CAPTURAS_DIR/scanner-*.png | wc -l)" -eq 10 && ls -la $CAPTURAS_DIR'
```

Esperado: `10 passed` y los 10 PNG sobrescritos:
- `scanner-390x844-{oscuro,claro}-{1-normal,2-qr-valido,3-qr-invalido,4-sin-conexion}.png`;
- `scanner-1280x800-{oscuro,claro}-1-normal.png`.

El constructor **abre** las 10 y anota en `reporte.md` una línea por captura. Como mínimo:
- en `3-qr-invalido`, un solo aviso «Puesto no encontrado (ficticio).», sin flotante abajo;
- en `2-qr-valido` y `4-sin-conexion`, «Elegir foto» y «Ningún archivo seleccionado» en español, sin «Choose File».

Sin commit: las PNG no se versionan.

---

## Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 final 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 final 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; lista=$(CAPTURAS_DIR= e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness --list) && ! grep -q captura <<<"$lista" && grep -q "Total: 46 tests in 5 files" <<<"$lista"'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 final 'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run typecheck && npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui/e2e run typecheck'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 final 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run build'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 final '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Feature/TerrenoUsaShadcnSobreTokensMunicipalesTest.php --colors=never'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 final 'diff <(git -C /home/cesar/ai-worktrees/feria-qr-muniui diff --name-only a6986ff | sort) <(printf "%s\n" e2e/harness/tests/scanner-foto-es.spec.ts e2e/harness/tests/scanner-un-anuncio.spec.ts resources/css/muni-react.css resources/js/components/terreno/EntradaFoto.tsx resources/js/pages/Terreno/Scanner.tsx | sort)'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 final 'test -z "$(git -C /home/cesar/ai-worktrees/feria-qr-muniui status --porcelain -- ":!.superpowers")"'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 final 'red-team-fuzzer --help | grep -q -- --base && universal-pattern-detector --help | grep -q -- --base'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 final 'red-team-fuzzer --base a6986ff .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui-r2 final 'HOME=/home/cesar universal-pattern-detector --with-semgrep --base a6986ff .'
```

Esperado:
- arnés **46 passed**;
- `--list` 0: exactamente 46 tests en 5 archivos, ninguno de capturas;
- TSC 0, build 0, PIEL 9 passed;
- alcance exacto: solo esas 5 rutas cambian respecto de a6986ff;
- árbol limpio fuera de `.superpowers/` (`node_modules/`, `vendor/`, `public/build/` y `e2e/test-results/` están
  ignorados y no aparecen);
- los dos escáneres aceptan `--base` (medido: su `usage:` trae `[--base BASE]`) y salen 0.

**Cualquier salida ≠0 → `bloqueo.md`.**

Suites que corren en GitHub sobre el PR (no acá): Pest completo (incluye `FiscalizacionFotoTest`), PHPStan 8 y el job
`e2e` (incluye `manual.spec.ts:48`, que espera el flotante «Visita registrada», intacto).

Rutas fijas:
- Reporte: `/home/cesar/ai-worktrees/feria-qr-muniui/.superpowers/minimax/feria-qr-muniui-r2/reporte.md`. Por tarea:
  comandos, salida y conteos. Además, las 10 líneas de las capturas y estas deudas:
  - la región `aria-live` del Scanner (l.451) envuelve la ficha y el formulario con `aria-atomic="true"` y tiene
    `role="status"` anidados;
  - el botón de vista previa de `EntradaFoto` (con foto) sigue bajo 44×44 y fuera de alcance;
  - Puestos, Registro e Historial heredan la cabecera nueva y no tienen capturas;
  - la documentación de «PRIMITIVES de shadcn» (`terreno.css:1-25`, `TerrenoUsaShadcnSobreTokensMunicipalesTest.php:20-23`)
    quedó desactualizada.
- Bloqueo: `/home/cesar/ai-worktrees/feria-qr-muniui/.superpowers/minimax/feria-qr-muniui-r2/bloqueo.md`.

## Fuera de alcance

- **Lógica de negocio**: cola offline (`useColaOffline`, `lib/colaOffline.ts`), endpoints y sus cuerpos, GPS
  (`useGps`, `Scanner.tsx:311`), reducción de la foto (`useFotoComprimida`), `lib/*`, controladores PHP. Del manejador
  `buscar` cambia solo la condición de la l.188, que decide si se dispara el flotante. Ningún texto cambia.
- Los otros `avisar` del Scanner (búsqueda vacía, red, cámara, cola, registro) y el `<Toaster />`.
- `ui/sonner.tsx` y el resto de `components/ui/*`.
- El botón de vista previa y el `Sheet` de `EntradaFoto` (siguen con `ui/sheet` y fuera de alcance).
- La región `aria-live` de l.451 (deuda anotada).
- CI (`.github/`), dependencias, `.githooks/`, `.env`, Docker.
- **Producción: NADA.** Ni push, ni merge, ni despliegue: hay ferias en curso. La rama la publica el coordinador.

## Crítica del plan

1. **La corrección (a) toca una línea dentro del manejador `buscar`**, que es código de lógica. Se acepta porque esa
   línea solo decide si se muestra un aviso visual; no cambia estado, red, cola ni textos. La guarda de la Tarea 1
   exige que el diff de `Scanner.tsx` sea exactamente ese bloque. Lo no invasivo de verdad (tocar solo el JSX) habría
   dejado un aviso que caduca a los 2,8 s en lugar de uno persistente.
2. **R1 depende del tiempo**: cuenta 800 ms después de buscar, antes de que el flotante caduque a los 2,8 s. Si el
   host está muy cargado, el flotante podría no haber entrado aún y R1 daría verde en la base. El rojo de la Tarea 1
   lo controla: si R1 pasa sobre a6986ff, `bloqueo.md`. Medido: los tests nuevos dieron 24/24 con `--repeat-each=3`.
3. **El nombre del archivo se muestra en pantalla**. Es un dato que la persona eligió, local al teléfono, que no viaja
   al servidor de forma distinta a hoy (la foto ya viaja). Si un nombre trae datos personales, solo se ve en el mismo
   dispositivo.
4. **Dos `<label for>` para el mismo campo**: el nombre accesible queda «Foto de evidencia (opcional) Elegir foto».
   Es válido en HTML y cumple *Label in Name* (2.5.3) para el texto visible del botón.
5. El control oculto mide 1×1 y recibe el foco. El anillo se ve en la etiqueta-botón (comprobado por R2 con Tab). Si
   un navegador no aplica `:focus-visible` a un `type="file"` enfocado por teclado, el anillo no se vería. Chromium sí
   lo aplica (medido).
6. Regenerar las capturas sobrescribe las que aprobó César. Por eso la Tarea 3 las copia antes a
   `aprobadas-a6986ff/`, para compararlas.

PLAN_LISTO
