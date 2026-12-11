# Plan: el E2E de accesibilidad vuelve a medir el modo oscuro con Filament 5.12 — feria-graneros

Rama `bugfix/claude-deps-20261128` (PR #155 a develop), en el worktree `/home/cesar/ai-worktrees/feria-graneros-deps`.
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto).

En todo el plan, `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Las líneas de `verificar.sh` están
escritas literales, con sus comillas: se copian tal cual, sin re-entrecomillar.

## Diagnóstico

### Lo que vio el CI (run 46235871815, job «Playwright E2E», 2026-11-29)

**No hay ninguna violación de axe.** El CI no llegó a medir contraste: los cuatro tests de modo oscuro caen antes del
escaneo, en la guarda de `e2e/tests/accesibilidad.spec.ts:200`:

```
Error: la página no quedó en modo oscuro
Expected: true
Received: false
> 200 |  expect(esOscuro, `la página no quedó en modo ${modo}`).toBe(modo === 'oscuro');
```

Tests en rojo (los dos intentos de cada uno, mismo error): `accesibilidad.spec.ts:188` «… no tiene violaciones graves
en modo oscuro» para el escritorio (`/feria`), el listado de fiscalizaciones, el listado de usuarios **y el formulario
de rubro** (`/feria/rubros/create`, que el encargo no nombraba). Los cuatro de modo claro, las tres pantallas públicas
y las cuatro de terreno pasan. No hay regla de axe, selector, colores ni ratio que reportar: la lista `graves` nunca se
calculó. El «Imagen de producción (docker build)» en rojo del mismo run es otro asunto y no es de este plan.

### Causa

Filament cambió la clave de `localStorage` con la que decide el tema: de `theme` a `filament:theme:mode`. develop
tiene Filament 5.10.1, que lee `theme`; esta rama tiene 5.12.0, que lee `filament:theme:mode`. (En qué versión
intermedia exacta entró el cambio no está verificado y no hace falta para la corrección.)

- `vendor/filament/filament/resources/views/components/layout/base.blade.php:113-114` (5.12.0):
  `window.theme = localStorage.getItem('filament:theme:mode') ?? <modo por defecto>`. En el vendor 5.10.1 del
  checkout de develop (`/home/cesar/Dev/muni/feria-graneros`) la misma línea lee `localStorage.getItem('theme')`.
  Las ramas de modo forzado (líneas 104 y 108) escriben la misma clave nueva.
- `vendor/filament/filament/resources/js/dark-mode.js:3,20,34` y
  `vendor/filament/filament/resources/views/components/theme-switcher/index.blade.php:12` usan la misma clave; el
  asset publicado `public/js/filament/filament/app.js` también (por eso el diff de `public/` no es la causa, solo la
  acompaña). Filament no migra la clave vieja.
- `e2e/tests/accesibilidad.spec.ts:133` sigue escribiendo la clave vieja: `localStorage.setItem('theme', …)`.
- `app/Providers/Filament/FeriaPanelProvider.php:89` fija `->defaultThemeMode(ThemeMode::Light)`: sin la clave nueva
  en `localStorage`, el panel cae en claro. Por eso el modo claro pasa (coincide con el valor por defecto) y el oscuro
  no se activa nunca.

No es un defecto de contraste ni de tokens del tema: `resources/css/` y `muni-ui` no intervienen. Es el spec, acoplado
a un detalle interno de Filament que cambió de nombre. La corrección va en el spec, no en el CSS ni en los assets
publicados.

### Lo que este plan no puede afirmar todavía

El modo oscuro con el CSS de Filament 5.12 **no se ha medido nunca**: en develop se medía con 5.10.1 y en esta rama el
escaneo no llegó a correr. Que axe salga limpio en oscuro se comprueba recién en `## Final`. Si ahí aparecen
violaciones `serious`/`critical`, son un hallazgo nuevo y distinto de este plan: ver las reglas de parada en `## Final`.

El arquitecto **no reprodujo el E2E en local**: la corrida quedó 22 minutos en la fila de `carga-segura` (6-8 trabajos
contra un cupo de 4) y se canceló sin haber arrancado. La causa está probada por lectura del log del CI y del vendor,
y el candado Unit de la Tarea 1 se probó en una copia fuera del repo (rojo con el spec actual, verde con la
corrección, `pint --test` limpio). El script `e2e-accesibilidad.sh` replica los pasos del job del CI pero **no se ha
ejecutado completo ni una vez**: su primera corrida es la del `## Final`.

Dos diferencias de ese script con el CI, declaradas:
- Corre con el `php` del host, que es 8.4 (`composer.json` pide `^8.4`); el CI usa 8.5. La versión queda en
  `salida/php-version.txt`.
- `APP_KEY`: con `APP_ENV=testing` la aplicación arranca hoy con clave (comprobado por su efecto, `config('app.key')`
  no vacío, sin leer ni imprimir el valor). El script repite esa comprobación y, si faltara, genera una desechable
  solo para el proceso; lo que hizo queda en `salida/app-key.txt`.

## Patrones de diseño (Refactoring Guru)

No. Es una constante de un spec E2E y un test de candado; no hay código de aplicación que diseñar.

## Tarea 1: el spec fija el modo con la clave que lee Filament, y un candado Unit lo vigila

Archivos: `tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php` (nuevo) y `e2e/tests/accesibilidad.spec.ts`. Ninguno más.

El test de aceptación es un candado estático, barato (no levanta nada) y corre en la suite Unit del CI: saca del
vendor instalado la clave que Filament lee y exige que el spec use esa misma y la haga llegar al navegador. Si
Filament vuelve a renombrarla, falla la suite Unit con un mensaje que dice qué cambiar, en vez de un «la página no
quedó en modo oscuro» en el E2E.

1. **Rojo.** Crear `tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php` con exactamente este contenido:

```php
<?php

declare(strict_types=1);

namespace Tests\Unit;

use PHPUnit\Framework\TestCase;

/**
 * El E2E de accesibilidad fija el modo de color con la clave que Filament lee.
 *
 * Filament decide el tema en un `<script>` del `<head>` que lee una clave de
 * `localStorage`. Con Filament 5.10.1 esa clave era `theme`; con 5.12.0 es
 * `filament:theme:mode`, y la anterior no se migra. El spec seguía escribiendo
 * la vieja, el panel caía en el modo por defecto (claro) y los cuatro tests de
 * modo oscuro de `e2e/tests/accesibilidad.spec.ts` fallaban con «la página no
 * quedó en modo oscuro»: no por contraste, sino porque el oscuro no se medía.
 *
 * Este candado lee la clave del vendor instalado y exige que el spec use la
 * misma. Si falla tras subir Filament, hay que actualizar
 * `CLAVE_TEMA_FILAMENT` en el spec, no tocar este test.
 */
class ClaveDeTemaDelPanelEnE2eTest extends TestCase
{
    private const LAYOUT = 'vendor/filament/filament/resources/views/components/layout/base.blade.php';

    private const SPEC = 'e2e/tests/accesibilidad.spec.ts';

    private function leer(string $relativa): string
    {
        $ruta = dirname(__DIR__, 2).'/'.$relativa;
        $this->assertFileExists($ruta, 'Falta '.$relativa.'.');

        $contenido = file_get_contents($ruta);
        $this->assertIsString($contenido, $relativa.' no se puede leer.');

        return $contenido;
    }

    /**
     * La clave sale de la asignación `window.theme = localStorage.getItem(…)`,
     * que es donde el layout decide el modo: no de cualquier `getItem` suelto.
     */
    private function claveQueLeeFilament(): string
    {
        $encontradas = preg_match_all(
            '/window\.theme\s*=\s*localStorage\.getItem\(\s*[\'"]([^\'"]+)[\'"]\s*\)/',
            $this->leer(self::LAYOUT),
            $coincidencias,
        );

        $this->assertSame(
            1,
            $encontradas,
            'El layout de Filament ya no decide el tema con un único `window.theme = localStorage.getItem(…)`: revisar '.self::LAYOUT.' y cómo fija el modo el spec.',
        );

        return $coincidencias[1][0];
    }

    public function test_el_spec_declara_la_clave_de_tema_que_lee_filament(): void
    {
        $this->assertSame(
            1,
            preg_match("/const CLAVE_TEMA_FILAMENT = '([^']+)';/", $this->leer(self::SPEC), $coincidencia),
            self::SPEC.' no declara la constante CLAVE_TEMA_FILAMENT.',
        );

        $this->assertSame(
            $this->claveQueLeeFilament(),
            $coincidencia[1],
            'El spec fija el modo de color con una clave de localStorage que Filament no lee: el modo oscuro no se activa y no se mide.',
        );
    }

    public function test_fijar_modo_pasa_la_constante_al_script_de_inicio(): void
    {
        $this->assertSame(
            1,
            preg_match('/async function fijarModo\b.*?\n}\n/s', $this->leer(self::SPEC), $funcion),
            self::SPEC.' ya no tiene la función fijarModo.',
        );

        $this->assertMatchesRegularExpression(
            '/addInitScript\(.*\[\s*CLAVE_TEMA_FILAMENT\s*,.*\]/s',
            $funcion[0],
            'fijarModo no pasa CLAVE_TEMA_FILAMENT como argumento de addInitScript: declarar la constante no basta, tiene que llegar al navegador.',
        );
    }

    public function test_el_spec_no_escribe_claves_de_tema_sueltas(): void
    {
        $this->assertSame(
            0,
            preg_match('/localStorage\.setItem\(\s*[\'"`]/', $this->leer(self::SPEC)),
            'El spec escribe en localStorage con una clave literal: tiene que pasar por CLAVE_TEMA_FILAMENT.',
        );
    }
}
```

   Registrar el rojo, copiando la línea tal cual:

   ```
   bash $S/verificar.sh a11y-oscuro 1 --rojo "/home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest --colors=never tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php"
   ```

   Deben fallar los tres tests: no existe la constante, `fijarModo` no la pasa y el spec escribe `'theme'` literal.

2. **Mínimo.** En `e2e/tests/accesibilidad.spec.ts`:
   - Debajo de `const NORMAS = …` (línea 31) declarar la constante, con su comentario:

```ts
/**
 * La clave de `localStorage` con la que Filament decide el tema.
 *
 * Es un detalle interno de Filament y ya cambió una vez: con 5.10.1 era
 * `theme`. Con la clave equivocada el panel cae en el modo por defecto y la
 * prueba de modo oscuro falla sin haber medido nada. La vigila
 * `tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php`, que la compara con la que lee
 * el vendor instalado.
 */
const CLAVE_TEMA_FILAMENT = 'filament:theme:mode';
```

   - Reemplazar la función `fijarModo` (líneas 131-135) por:

```ts
async function fijarModo(page: Page, modo: 'claro' | 'oscuro'): Promise<void> {
  await page.addInitScript(
    ([clave, valor]) => {
      localStorage.setItem(clave, valor);
    },
    [CLAVE_TEMA_FILAMENT, modo === 'oscuro' ? 'dark' : 'light'] as const,
  );
}
```

     La clave viaja como argumento porque la función de `addInitScript` se serializa y corre en el navegador: no ve
     las constantes del módulo.
   - En el comentario de `fijarModo` (líneas 120-130) cambiar «que lee `localStorage.theme`» por «que lee la clave
     `CLAVE_TEMA_FILAMENT` de `localStorage`».
   - En el comentario del test de terreno (líneas 212-214) cambiar «así que forzar `localStorage.theme` acá no
     cambiaría nada» por «así que fijar `CLAVE_TEMA_FILAMENT` en `localStorage` acá no cambiaría nada».
   - No tocar nada más del spec: ni `NORMAS`, ni el filtro de impacto, ni la guarda de la línea 200, ni la lista de
     pantallas.

3. **Verde y commit local.** Dos comandos, en este orden (el archivo nuevo no está versionado y `commit --only` no lo
   toma sin el `add`):

   ```
   git -c core.fsmonitor= add -- tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php e2e/tests/accesibilidad.spec.ts
   git -c core.fsmonitor= commit --only -m "test(e2e): el modo oscuro se fija con la clave de tema de Filament 5.12" -m "Filament renombró la clave de localStorage de theme a filament:theme:mode; el spec escribía la vieja, el panel quedaba en claro y los cuatro tests de modo oscuro fallaban sin medir contraste. Un candado Unit compara la clave del spec con la del vendor instalado." -- tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php e2e/tests/accesibilidad.spec.ts
   ```

   Prohibido `git add -A`, `git add .` y cualquier `add` sin esas dos rutas: el índice es compartido con otras
   sesiones. Mensaje en español, sin atribución a ninguna IA. Si un hook de commit falla, se reporta su salida y se
   detiene la tarea: **nunca** `--no-verify`.

Verificación (copiar cada línea tal cual):

```
bash $S/verificar.sh a11y-oscuro 1 "/home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest --colors=never tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php"
bash $S/verificar.sh a11y-oscuro 1 "vendor/bin/pint --test tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php"
bash $S/verificar.sh a11y-oscuro 1 "cd e2e && { [ -d node_modules/typescript ] || npm ci --no-audit --no-fund; } && npm run typecheck"
bash $S/verificar.sh a11y-oscuro 1 "test \"\$(git -c core.fsmonitor= diff --name-only HEAD~1 HEAD | sort | tr '\n' ' ')\" = 'e2e/tests/accesibilidad.spec.ts tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php '"
```

La tercera (typecheck) va **sin** `carga-segura`: es `tsc --noEmit`, liviano, y no debe quedar detrás de la fila. La
cuarta comprueba que el commit toca solo esos dos archivos: ni CSS, ni `public/`, ni el panel provider.

## Final

Registrar con `final`, en este orden (copiar cada línea tal cual):

```
bash $S/verificar.sh a11y-oscuro final "bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh feria-graneros /home/cesar/ai-worktrees/feria-graneros-deps"
bash $S/verificar.sh a11y-oscuro final "$HOME/bin/carga-segura a11y-oscuro -- bash .superpowers/minimax/a11y-oscuro/e2e-accesibilidad.sh --medir"
bash $S/verificar.sh a11y-oscuro final "grep -q '16 passed' .superpowers/minimax/a11y-oscuro/salida/spec.log"
bash $S/verificar.sh a11y-oscuro final "! docker ps -a --format '{{.Names}}' | grep -q '^a11y-oscuro-'"
bash $S/verificar.sh a11y-oscuro final "! pgrep -f '127.0.0.1:1823[1]|--port=1823[1]'"
bash $S/verificar.sh a11y-oscuro final "red-team-fuzzer ."
bash $S/verificar.sh a11y-oscuro final "universal-pattern-detector --with-semgrep ."
```

La segunda es el E2E de accesibilidad completo, en claro y oscuro, con el montaje del job del CI (MariaDB y Redis
desechables con `--rm`, build de Vite, `artisan serve`). «16 passed» son los 15 tests de `tests/accesibilidad.spec.ts`
más el `setup`. La cuarta y la quinta se registran **siempre**, también si el E2E salió en rojo: prueban que no quedó
ningún contenedor ni servidor. El script borra además la sesión guardada `e2e/.auth/user.json`.
El patrón de la quinta lleva `1823[1]` a propósito: con `18231` literal, `pgrep -f` encontraría al propio
`bash -c` de `verificar.sh` (su línea de comando contiene el patrón) y daría rojo falso siempre.

Si algo quedara vivo tras un corte brusco, el remedio manual es:
`docker rm -f a11y-oscuro-db a11y-oscuro-redis; pkill -f '127.0.0.1:18231'`

**Regla de parada por fila.** El E2E no se envuelve en `timeout` (cortarlo a medias es justo lo que deja contenedores).
Si `~/.local/state/carga-segura.log` sigue mostrando líneas `a11y-oscuro espera` pasados 30 minutos desde que se lanzó,
el constructor cancela ese trabajo en fila (todavía no arrancó nada), registra igual la cuarta y la quinta línea y
termina reportando **«BLOQUEADO POR FILA»** con la última línea de espera del log. No sube el cupo ni salta
`carga-segura`.

**Regla de parada por montaje.** Es fallo de montaje, y no del cambio, todo lo que no sea un fallo en
`accesibilidad.spec.ts:200` o `accesibilidad.spec.ts:204`: el script saliendo con 10-19 (docker, npm, migraciones,
navegador, servidor que no responde), `auth.setup.ts` en rojo, tiempos de espera agotados, o cualquier otra línea del
spec. En ese caso se reporta la cola del log que imprime el script y se termina con el paso en rojo, sin editar el
script, el spec ni la configuración de Playwright para hacerlo pasar.

**Regla de parada por contraste.** Si los tests de modo oscuro ya no fallan en la línea 200 pero sí en el
`expect(graves …).toEqual([])` de la línea 204, son violaciones reales de contraste del CSS de Filament 5.12 que nadie
había medido. El constructor **no** corrige CSS, **no** edita `public/css/filament/**`, **no** relaja `NORMAS` ni el
filtro de impacto y **no** excluye nodos de axe: deja el commit de la Tarea 1, copia en `reporte.md` el JSON de
`graves` de `salida/spec.log` y el detalle de `salida/medida.json` (regla, selector, colores, ratio) y termina con el
paso en rojo. El arquitecto re-planifica la corrección en el tema propio del repo con esos datos. Un fallo en la
línea 200 después de la Tarea 1 significa que la corrección no funcionó: se reporta igual, sin tocar la guarda.

## Fuera de alcance

- Push, PR y CI. El job «Imagen de producción (docker build)» en rojo del mismo run.
- Corregir contraste, tokens o CSS del panel (`resources/css/**`, `FeriaPanelProvider`, `muni-ui`) y editar a mano los
  assets publicados en `public/`. Solo se abre si el E2E del `## Final` lo demuestra, y con plan nuevo.
- Migrar la preferencia de tema de los usuarios reales: quien había elegido modo oscuro con Filament 5.10 vuelve una
  vez al modo por defecto (claro) al desplegar 5.12, porque Filament no migra la clave vieja. Es comportamiento de
  Filament, no lo rompe este cambio; el arquitecto se lo informa a César para que decida si quiere un puente.
- Los demás specs E2E, `e2e/playwright.config.ts`, el workflow y los archivos de `.superpowers/` (no se editan,
  salvo `reporte.md` y lo que el script escribe en `salida/`).
- Leer o imprimir `.env*` y cualquier secreto.
- Los fallos de la suite Unit que ya existían en la base (`/home/cesar/ai-worktrees/dev26/base-fallos-*.txt`) y la
  suite Feature: las corre el CI.

> Crítica del plan (29-nov): la hizo un crítico Fable independiente (11 objeciones, todas incorporadas). Copilot no está habilitado en muni-graneros, Antigravity sin cuota (~4-dic) y Codex sin cuota hasta 8:25; DeepSeek sin cuota. Por eso se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
