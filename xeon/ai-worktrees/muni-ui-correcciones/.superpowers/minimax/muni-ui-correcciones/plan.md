# Plan: correcciones del kit al armar el design system (laravel-muni-ui)

## Correcciones 11-dic

- La base pasa de `f4a29ea` al `origin/develop` actual, que ya trae `laravel-muni-ui` #62 (catálogo regenerado con
  alpinejs 3.17.6) y #63 («limpiar datos internos del repo público»), ambos fusionados el 11-dic.
- Tarea 0 nueva: sobre la base nueva se vuelven a medir la línea base de Pest, el catálogo regenerado (diff vacío)
  y la lista roja del detector de correos, antes de tocar nada.
- Tarea 1: el rojo esperado pasa a ser el subconjunto de las 13 entradas que siga vivo tras #63. Si #63 ya quitó
  el correo o el nombre real de una línea, ese reemplazo se omite. Si queda vacía, la tarea solo agrega el test.
- Las cifras y líneas medidas sobre `f4a29ea` (la línea base `1586 passed` y los `archivo:línea`) se ubican por
  contenido y no por número. Si una ancla no existe, el constructor se detiene.
- Regla de repo público: el nombre y el correo de la persona del diagnóstico no van en commits, CHANGELOG, PR ni en
  nada de `.superpowers/` que se versione.
- Cierre: el informe deja explícito que limpiar el historial de git y elegir la paleta (kit frente a
  `informe-graneros`) son decisiones de César que no bloquean este plan.

- Repo: `Graneros-Municipalidad/laravel-muni-ui` (Municipalidad de Graneros; `muni-graneros/laravel-muni-ui` redirige
  ahí). Worktree `~/ai-worktrees/muni-ui-correcciones`, rama `bugfix/muni-ui-correcciones`. La rama no tiene
  commits propios (el plan nunca corrió): antes de sellar, el arquitecto la rehace desde el `origin/develop` actual,
  posterior a #62 y #63. **PENDIENTE DE CONFIRMAR: el SHA de esa base** (`<BASE>` en este plan; reemplaza a
  `f4a29ea`, que queda solo como referencia de las mediciones del diagnóstico). Slug `muni-ui-correcciones`.
  `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Dependencias ya instaladas en el worktree (`composer install`, `npm ci`, también `npm ci --prefix demo/catalogo`).
  Si #62 cambió `package-lock.json` de `demo/catalogo`, el arquitecto vuelve a correr `npm ci --prefix demo/catalogo`
  al rehacer la rama. Línea base: la mide la Tarea 0 sobre `<BASE>`. Sobre `f4a29ea` era
  `vendor/bin/pest` → `28 skipped, 1586 passed`, y ya no vale como cifra exigida.
- Alcance del constructor: código + commit local por tarea. **Nada de push, PR, merge, tag ni release.**
  Docker: no se usa.
- **Repo público.** El nombre y el correo de la persona que cita el diagnóstico solo aparecen en este plan. No se escriben en mensajes de commit, `CHANGELOG.md`, comentarios de código, tests nuevos, el
  informe de cierre ni la descripción del PR. Ahí se dice «correo real de un funcionario» y nada más. Nada de
  `.superpowers/` entra en un commit (`git commit --only` con las rutas de cada tarea, nunca `git add -A`).
- Los `archivo:línea` del diagnóstico se midieron sobre `f4a29ea`. Tras el rebase se ubican por el texto citado,
  no por el número. Si el texto citado no aparece en ninguna línea del archivo, detente y repórtalo.
- Paquete 0.x consumido por nueve sistemas: todo cambio es **aditivo** (DESIGN §10). Ninguna prop ni token se
  renombra ni se borra.

## Diagnóstico

Medido por el arquitecto sobre `f4a29ea`. Después se fusionaron #62 (cambia `demo/catalogo.html`) y #63 (limpia
datos internos del repo público). Puede que #63 ya haya quitado el correo, el nombre o parte de ellos. La Tarea 0
vuelve a medir todo sobre `<BASE>`, y las Tareas 1 a 4 usan esa medición.

### 1. Correo real en la demo

- `demo/catalogo/ejemplos/ajustes-cuenta.blade.php:4` y `:16`: `value="c.bugueno@graneros.cl"`, correo real de
  una persona. El catálogo generado lo repite en `demo/catalogo.html:16929`, `:17490`, `:17775`, `:17787`.
- La misma dirección está en las pruebas: `tests/AjustesDeCuentaTest.php:917` y `tests/GeneraVitrinaTest.php:270`.
- El nombre de la misma persona: `tests/GeneraVitrinaTest.php:72` (`'actor' => 'C. Bugueño'`), `:83`
  (`<x-muni::avatar name="Cesar Bugueño" />`) y `tests/MigasDeRutaTest.php:168` y `:443` (folio
  `…20260412BuguenoMella…`). Ninguna aserción depende de ese texto (comprobado con grep: solo aparecen en esas líneas).
- Otras direcciones que no son de un dominio reservado (RFC 2606 / RFC 6761) y que la prueba nueva va a rechazar:
  - `vecino@graneros.cl` (dominio real del municipio): `demo/settings.html:135,154`, `demo/login-mfa.html:127,174`,
    `demo/templates.html:189`.
  - `tu@correo.cl`, `j.soto@correo.cl`: `demo/wizard.html:144,218`.
  - `ana@correo.cl`: `demo/catalogo/ejemplos/input.blade.php:3` y su copia en `demo/catalogo.html`.
  - `antiguo@ejemplo.cl`: `demo/catalogo/ejemplos/diff-campos.blade.php:1` y su copia en `demo/catalogo.html`.
  - `ana.soto@example.cl`: `demo/catalogo/ejemplos/pii.blade.php:3` y su copia en `demo/catalogo.html`.
  (`.cl`, `correo.cl`, `ejemplo.cl` y `example.cl` son dominios registrables: no son ficticios.)
- Buzones institucionales públicos de oficina, que SÍ pueden quedar (no son datos personales, son la dirección de
  contacto publicada del municipio), por dirección exacta y no por dominio:
  `contacto@`, `transito@`, `inclusion@`, `informatica@`, `rentas@` y el marcador de formato `nombre@`, todos en
  `municipalidadgraneros.cl` (`resources/views/components/gob-footer.blade.php`, `demo/landing-*.html`,
  `demo/intranet-*.html`, `demo/catalogo.html`).
- Las máscaras del tipo `v•••••@ejemplo.cl` (`demo/persona.blade.php:65`, `demo/persona.html:995`) no las detecta la
  expresión (la parte local no es ASCII) y no se tocan.
- `demo/catalogo.html` es generado. El arquitecto comprobó que
  `php demo/catalogo/build.php demo/catalogo/node_modules/@alpinejs/focus/dist/cdn.min.js demo/catalogo/node_modules/alpinejs/dist/cdn.min.js`
  (el mismo comando del job «El catálogo está al día», `.github/workflows/ci.yml:105`; requiere
  `npm ci --prefix demo/catalogo`, ya corrido en el worktree) sobre la base `f4a29ea` produce **diff vacío**
  (comprobado: `git diff --exit-code` sale 0): regenerarlo es seguro y es la forma correcta de propagar los cambios
  de `ejemplos/` y de los componentes. (Con un solo argumento, o con los `node_modules` de la raíz, no es el comando de CI: no usar esas variantes.)
  Esa comprobación es sobre `f4a29ea`. #62 regeneró el catálogo con alpinejs 3.17.6, así que el diff vacío se vuelve
  a exigir sobre `<BASE>` en la Tarea 0 antes de regenerar nada.

### 2. Contraste del botón de peligro en hover

- `resources/views/components/button.blade.php` (bloque `@once`): `.muni-btn--danger:hover { background:
  var(--muni-danger-fg); color: #fff; }`. Texto blanco literal sobre el rojo del tema.
- Medido (fórmula W3C, misma que `ratioContraste()` de `tests/Pest.php:50`):

  | Hoja / rama | `--muni-danger-fg` | blanco | `#0b0f14` |
  |---|---|---|---|
  | `muni-ui.css` claro (`:105`, `:330`, impresión `:435`) | `#b03030` | 6,34 | 3,03 |
  | `muni-ui.css` oscuro (`:203`, `:266`) | `#ef4444` | **3,76** | 5,11 |
  | `muni-ui-filament.css` claro (`:91`) | `#a3132a` | 7,82 | 2,46 |
  | `muni-ui-filament.css` oscuro (`:216`) | `#ff8195` | **2,38** | 8,08 |

  El hallazgo citaba 5,6:1 para `#0b0f14` sobre `#ef4444`; la medida real es **5,11:1** (pasa igual el 4,5:1).
  En el panel Filament oscuro el defecto es peor (2,38:1) y el mismo token lo corrige.
- El color oficial `--muni-danger-fg` NO cambia. Se agrega un token de texto para el hover:
  `--muni-btn-danger-fg-hover`, blanco en claro e impresión, `#0b0f14` en oscuro (convención del repo: prefijo
  `--muni-`; el nombre `--c-btn-*` del hallazgo no existe en este paquete).
- Falta `.muni-btn:disabled`: un botón deshabilitado hoy se ve y reacciona al hover igual que uno activo.

### 3. «Graneros» escrito a mano

- `resources/views/components/gob-bar.blade.php:14`: `<span class="muni-gob-bar__name">Municipalidad de Graneros</span>`.
- `resources/views/components/gob-escudo.blade.php:10`: `asset('vendor/muni-ui/logo-graneros.png')`; `:17`:
  `alt="Escudo de la Municipalidad de Graneros"`.
- `resources/views/components/hoja.blade.php:8`: prop `'organization' => 'Municipalidad de Graneros'`, pintada en `:119`,
  mientras el escudo del membrete (`:115`, `<x-muni::gob-escudo :src="$crestSrc">`) pasará a salir de la config: sin
  tocar `hoja`, un sistema con otro municipio imprimiría el escudo de ese municipio bajo «Municipalidad de Graneros».
- Siguen fijos (fuera de alcance): `gob-footer`, el `home` de `gob-bar`, el `system` por omisión de `auth-shell` (`:4`) y `error-page` (`:7`), el «GRA» de `topbar` (`:33`) y `auth-shell` (prop `logo`, `:6`) y `$municipio` de `plantilla-pantalla` (`:133`).
- El paquete no tiene `config/`; `src/MuniUiServiceProvider.php` solo tiene `boot()`.
- `demo/catalogo/build.php` arma un `Repository` de config propio sin el provider: los componentes deben leer la
  config **con valor por omisión** para que el catálogo siga renderizando igual.
- `DESIGN.md:19-20` (§1) dice que los `--muni-gob-*` «no cambian con el tema ni con el municipio»; hay que
  precisar qué se parametriza por municipio.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son tres arreglos de causa (un literal, un token y dos cadenas
  pasadas a config con valor por omisión); no hay tres variantes ni un acoplamiento probado que lo justifique.

## Tarea 0: re-medición sobre la base nueva (sin cambios de código)

Ningún archivo versionado cambia en esta tarea. Si cualquiera de estos pasos sale distinto de lo esperado, detente
y repórtalo con la salida: no sigas con la Tarea 1.

1. Base: `git -c core.fsmonitor= rev-parse HEAD` igual a `<BASE>`, `git -c core.fsmonitor= merge-base --is-ancestor f4a29ea HEAD`
   sale 0 y `git -c core.fsmonitor= status --porcelain` no muestra nada fuera de `.superpowers/`.
2. Catálogo al día: `bash $S/verificar.sh muni-ui-correcciones 0 'php demo/catalogo/build.php demo/catalogo/node_modules/@alpinejs/focus/dist/cdn.min.js demo/catalogo/node_modules/alpinejs/dist/cdn.min.js && git diff --exit-code --stat demo/catalogo.html'`
   → exit 0 (diff vacío). Si no sale vacío, detente: regenerar mezclaría cambios ajenos a este plan.
3. Línea base: `bash $S/verificar.sh muni-ui-correcciones 0 'vendor/bin/pest'` → sin fallas. El total de
   `passed` y `skipped` que imprima es la **línea base** que usan las Tareas 2, 3 y 4.
4. Correos y nombre vivos en la base: con el detector de la Tarea 1 todavía sin escribir, lista con
   `git grep -nE "@(graneros\.cl|correo\.cl|ejemplo\.cl|example\.cl)" -- demo resources` qué entradas de la tabla
   de 13 del «Rojo esperado» (Tarea 1) siguen presentes, y con
   `git grep -niE "bugue(n|ñ)o" -- tests demo resources` qué líneas del diagnóstico conservan el nombre. Anota
   ambas listas en el informe de cierre (sin copiar el nombre ni el correo: archivo y línea bastan).

## Tarea 1: sin correos reales en `demo/` ni `resources/`

**Si falla una prueba existente distinta de las listadas en «Archivos», no la edites ni ajustes la aserción: detente y repórtalo con la salida.**

Archivos: `tests/DemosSinCorreosRealesTest.php` (nuevo), `demo/catalogo/ejemplos/ajustes-cuenta.blade.php`,
`demo/catalogo/ejemplos/input.blade.php`, `demo/catalogo/ejemplos/diff-campos.blade.php`,
`demo/catalogo/ejemplos/pii.blade.php`, `demo/settings.html`, `demo/login-mfa.html`, `demo/templates.html`,
`demo/wizard.html`, `demo/catalogo.html`, `tests/AjustesDeCuentaTest.php`, `tests/GeneraVitrinaTest.php`,
`tests/MigasDeRutaTest.php`.

Prefijos `dsc`/`bdp`: Pest carga todos los `*Test.php` en un proceso (`tests/DemosConTokensDelPaqueteTest.php:23-24`).
El arquitecto comprobó `git grep -nE "function (dsc|bdp)|const DSC_" tests/` → vacío en la base.

Test, escrito primero (completo):

```php
<?php

declare(strict_types=1);

/*
|--------------------------------------------------------------------------
| SIN CORREOS REALES EN LAS DEMOS NI EN LOS RECURSOS DEL PAQUETE
|--------------------------------------------------------------------------
|
| El catálogo de ajustes de cuenta mostraba el correo real de un funcionario.
| Un correo de ejemplo va en un dominio reservado (RFC 2606 / RFC 6761), que no
| puede llegar a ningún buzón. Las únicas excepciones son buzones de oficina que
| el municipio publica, y van por dirección exacta, nunca por dominio: así una
| dirección personal en municipalidadgraneros.cl también se detecta.
*/

const DSC_TLD_RESERVADOS = ['invalid', 'example', 'test', 'localhost'];

const DSC_DOMINIOS_RESERVADOS = ['example.com', 'example.net', 'example.org'];

const DSC_BUZONES_INSTITUCIONALES = [
    'contacto@municipalidadgraneros.cl',
    'transito@municipalidadgraneros.cl',
    'inclusion@municipalidadgraneros.cl',
    'informatica@municipalidadgraneros.cl',
    'rentas@municipalidadgraneros.cl',
    'nombre@municipalidadgraneros.cl', // marcador de formato del campo de acceso de la intranet
];

function dscCorreoPermitido(string $correo): bool
{
    $correo = strtolower($correo);

    if (in_array($correo, DSC_BUZONES_INSTITUCIONALES, true)) {
        return true;
    }

    $dominio = substr($correo, strrpos($correo, '@') + 1);
    $partes = explode('.', $dominio);

    // `logo@2x.png` no es un correo: es el sufijo de densidad de una imagen.
    if (preg_match('/\.(png|jpe?g|webp|svg|gif|avif)$/', $dominio)) {
        return true;
    }

    return in_array(end($partes), DSC_TLD_RESERVADOS, true)
        || in_array($dominio, DSC_DOMINIOS_RESERVADOS, true);
}

/** @return list<string> "ruta: correo" de cada correo no permitido. */
function dscCorreosNoPermitidos(): array
{
    $raiz = realpath(__DIR__.'/..');
    $hallados = [];

    foreach (['demo', 'resources'] as $carpeta) {
        $archivos = new RecursiveIteratorIterator(new RecursiveCallbackFilterIterator(
            new RecursiveDirectoryIterator($raiz.'/'.$carpeta, FilesystemIterator::SKIP_DOTS),
            fn (SplFileInfo $f) => ! ($f->isDir() && in_array($f->getFilename(), ['node_modules', 'vendor', 'test-results', 'playwright-report'], true))
        ));

        foreach ($archivos as $archivo) {
            $ruta = $archivo->getPathname();

            if (! preg_match('/\.(php|html|md|js|mjs|css|json|txt)$/', $ruta)) {
                continue;
            }

            preg_match_all('/[A-Za-z0-9._%+-]+@[A-Za-z0-9-]+(?:\.[A-Za-z0-9-]+)*\.[A-Za-z]{2,}/', (string) file_get_contents($ruta), $m);

            foreach (array_unique($m[0]) as $correo) {
                if (! dscCorreoPermitido($correo)) {
                    $hallados[] = substr($ruta, strlen($raiz) + 1).': '.$correo;
                }
            }
        }
    }

    sort($hallados);

    return $hallados;
}

it('el detector rechaza correos reales y acepta los ficticios y los buzones publicados', function () {
    expect(dscCorreoPermitido('funcionario@graneros.cl'))->toBeFalse();
    expect(dscCorreoPermitido('vecino@graneros.cl'))->toBeFalse();
    expect(dscCorreoPermitido('ana@correo.cl'))->toBeFalse();
    expect(dscCorreoPermitido('ana@ejemplo.cl'))->toBeFalse();
    expect(dscCorreoPermitido('juan.perez@municipalidadgraneros.cl'))->toBeFalse();
    expect(dscCorreoPermitido('funcionaria@ejemplo.invalid'))->toBeTrue();
    expect(dscCorreoPermitido('ana@example.com'))->toBeTrue();
    expect(dscCorreoPermitido('contacto@municipalidadgraneros.cl'))->toBeTrue();
    expect(dscCorreoPermitido('logo@2x.png'))->toBeTrue();
});

it('demo/ y resources/ no traen correos fuera de dominios reservados', function () {
    expect(dscCorreosNoPermitidos())->toBe([],
        'Hay correos que pueden llegar a un buzón real. Usa un dominio reservado (p. ej. @ejemplo.invalid).'
    );
});
```

Cambios (reemplazo literal, cada aparición):

| Antes | Después |
|---|---|
| `c.bugueno@graneros.cl` | `funcionaria@ejemplo.invalid` |
| `vecino@graneros.cl` | `vecino@ejemplo.invalid` |
| `tu@correo.cl` | `tu@ejemplo.invalid` |
| `j.soto@correo.cl` | `j.soto@ejemplo.invalid` |
| `ana@correo.cl` | `ana@ejemplo.invalid` |
| `antiguo@ejemplo.cl` | `antiguo@ejemplo.invalid` |
| `ana.soto@example.cl` | `ana.soto@ejemplo.invalid` |

- En `demo/*.html` no generados (`settings`, `login-mfa`, `templates`, `wizard`) y en los cuatro `ejemplos/*.blade.php`:
  reemplazo literal.
- En `tests/AjustesDeCuentaTest.php:917` y `tests/GeneraVitrinaTest.php:270`: solo `c.bugueno@graneros.cl` →
  `funcionaria@ejemplo.invalid` (no se tocan los demás correos de `tests/`, fuera del alcance de la prueba).
- Si la Tarea 0 mostró que #63 ya quitó una aparición, ese reemplazo no se hace (no hay nada que reemplazar). Si
  ya no queda ninguna aparición de la tabla, la tarea solo agrega el test y la regeneración del catálogo.
- Nombre real en `tests/` (mismo largo para no cambiar mediciones de desborde; solo en las líneas que la Tarea 0
  mostró con el nombre todavía presente):
  `C. Bugueño` → `M. Sánchez`; `Cesar Bugueño` → `Marta Sánchez`; `20260412Bugueno` → `20260412PerezSo` (`:168`);
  `20260412BuguenoMella` → `20260412PerezSotoVal` (`:443`).
- `demo/catalogo.html`: **NO** a mano. Se regenera en esta tarea (obligatorio) con
  `php demo/catalogo/build.php demo/catalogo/node_modules/@alpinejs/focus/dist/cdn.min.js demo/catalogo/node_modules/alpinejs/dist/cdn.min.js`,
  y otra vez en la Tarea 4 tras las Tareas 2 y 3.

Verificación:
- Rojo: `bash $S/verificar.sh muni-ui-correcciones 1 --rojo 'vendor/bin/pest tests/DemosSinCorreosRealesTest.php'` (sale ≠ 0).
- Verde (y además `bash $S/verificar.sh muni-ui-correcciones 1 'vendor/bin/pest'`, suite completa): `bash $S/verificar.sh muni-ui-correcciones 1 'vendor/bin/pest tests/DemosSinCorreosRealesTest.php tests/AjustesDeCuentaTest.php tests/GeneraVitrinaTest.php tests/MigasDeRutaTest.php tests/CatalogoTest.php tests/DiffCamposTest.php tests/DatoSensibleTest.php'`.

Aceptación: `git grep -niE "bugue(n|ñ)o" -- . ':!.superpowers' ':!docs/superpowers/plans' | grep -viE 'buguenocesar92'` sin resultados (el nombre de la cuenta de GitHub `buguenocesar92`, pública, se deja). Si aparece algún resultado fuera de las líneas listadas en el diagnóstico, detente y repórtalo; no lo edites.

Rojo esperado: el arquitecto corrió el mismo detector sobre `f4a29ea` y listó estas 13 entradas (y ninguna más).
Sobre `<BASE>` el rojo debe listar **exactamente las de estas 13 que la Tarea 0 encontró vivas**, y ninguna otra.
Si la Tarea 0 no encontró ninguna, no hay rojo: el test nuevo se registra solo en verde y el informe lo dice
(«#63 ya había quitado los correos»).

```
demo/catalogo.html: ana.soto@example.cl
demo/catalogo.html: ana@correo.cl
demo/catalogo.html: antiguo@ejemplo.cl
demo/catalogo.html: c.bugueno@graneros.cl
demo/catalogo/ejemplos/ajustes-cuenta.blade.php: c.bugueno@graneros.cl
demo/catalogo/ejemplos/diff-campos.blade.php: antiguo@ejemplo.cl
demo/catalogo/ejemplos/input.blade.php: ana@correo.cl
demo/catalogo/ejemplos/pii.blade.php: ana.soto@example.cl
demo/login-mfa.html: vecino@graneros.cl
demo/settings.html: vecino@graneros.cl
demo/templates.html: vecino@graneros.cl
demo/wizard.html: j.soto@correo.cl
demo/wizard.html: tu@correo.cl
```

**Si el test lista un correo que no está en la tabla de reemplazos, no lo reemplaces ni amplíes las excepciones: detente y repórtalo.**

Commit: `git commit --only -m "Demo sin correos reales: dominios reservados y un test que lo exige" -- <rutas de la tarea>`
(el archivo nuevo, antes con `git add -- tests/DemosSinCorreosRealesTest.php`).

## Tarea 2: botón de peligro legible en hover y estilo deshabilitado

**Si falla una prueba existente distinta de las listadas en «Archivos», no la edites ni ajustes la aserción: detente y repórtalo con la salida.**

Archivos: `resources/css/muni-ui.css`, `resources/css/muni-ui-filament.css`,
`resources/views/components/button.blade.php`, `DESIGN.md` (§2), `tests/BotonDePeligroTest.php` (nuevo).

DESIGN §2 (`DESIGN.md:22-51`): insertar la fila `| Botón | --muni-btn-danger-fg-hover |` inmediatamente después de la fila `| Estado | … |` (`DESIGN.md:44`) y reemplazar `DESIGN.md:24` «Son 52. Nueve de identidad y cuarenta y tres de tema.» por «Nueve de identidad y los de tema de la tabla siguiente.» (el 52 ya era falso: no contaba `--muni-field-border`, `--muni-field-border-error`, `--muni-overlay-border` ni `--muni-scrim`).

Token nuevo `--muni-btn-danger-fg-hover` (hex de 6 dígitos, para que `tokenHex()` lo lea), declarado en la línea
**inmediatamente siguiente** a `--muni-danger-border` en las ocho ramas (el orden importa: `tests/CatalogoTest.php:85-87`
compara las copias de tema con `toBe`):

| Hoja | Rama (ancla que usa el test) | Valor |
|---|---|---|
| `muni-ui.css` | `Valores LIGHT (default)` (`:root`) | `#ffffff` |
| `muni-ui.css` | `Regla 1: preferencia del OS` | `#0b0f14` |
| `muni-ui.css` | `Regla 2: activadores EXPLÍCITOS de dark` (`.dark`) | `#0b0f14` |
| `muni-ui.css` | `Regla 3: override EXPLÍCITO a light` | `#ffffff` |
| `muni-ui.css` | `@media print {` | `#ffffff` |
| `muni-ui-filament.css` | `Tema Filament municipal` (`:root`) | `#ffffff` |
| `muni-ui-filament.css` | `En oscuro mandan los tonos institucionales` (`.dark`) | `#0b0f14` |
| `muni-ui-filament.css` | `@media print{` (`:602`, única aparición, comprobado con grep; fuerza `.dark` a claro; `--muni-danger-fg:#b03030`) | `#ffffff` |

Cambios exactos en `button.blade.php` (el resto igual):

- En `$base` (`:17`) se QUITA `cursor:pointer;`: un estilo en línea le gana a `.muni-btn:disabled` y el
  `not-allowed` nunca se aplicaría. El `cursor: pointer` pasa a la hoja del `@once`.
- En el `@once`:

```css
.muni-btn { cursor: pointer; }
.muni-btn--primary:not(:disabled):not([aria-disabled="true"]):hover { background: var(--muni-accent-strong); box-shadow: var(--muni-shadow); }
.muni-btn--ghost:not(:disabled):not([aria-disabled="true"]):hover { background: var(--muni-surface-2); border-color: var(--muni-border-2); }
.muni-btn--subtle:not(:disabled):not([aria-disabled="true"]):hover { background: var(--muni-surface-3); }
/* El respaldo #fff conserva el comportamiento anterior en un sistema que no republicó muni-ui.css. */
.muni-btn--danger:not(:disabled):not([aria-disabled="true"]):hover { background: var(--muni-danger-fg); color: var(--muni-btn-danger-fg-hover, #fff); }
/* Deshabilitado: exento de contraste (WCAG 1.4.3), pero se tiene que notar y no reaccionar. */
.muni-btn:disabled, .muni-btn[aria-disabled="true"] { opacity: .55; cursor: not-allowed; box-shadow: none; }
.muni-btn:disabled:active, .muni-btn[aria-disabled="true"]:active { transform: none; }
```

Test, escrito primero (completo):

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Blade;

/*
|--------------------------------------------------------------------------
| EL BOTÓN DE PELIGRO SE LEE EN HOVER, EN LAS DOS HOJAS Y EN LOS DOS TEMAS
|--------------------------------------------------------------------------
|
| En hover el fondo pasa a --muni-danger-fg y el texto era #fff literal: 3,76:1
| sobre #ef4444 (muni-ui.css oscuro) y 2,38:1 sobre #ff8195 (panel oscuro). El
| color oficial no cambia; el texto sale de --muni-btn-danger-fg-hover, medido
| aquí contra el fondo de cada rama.
*/

/** @return array<string, array<string, string>> Hoja => [rama => bloque recortado]. */
function bdpRamas(): array
{
    $ui = cssMuniUi();
    $fil = cssMuniUiFilament();

    return [
        'muni-ui.css' => [
            'claro (:root)' => bloqueTrasAncla($ui, 'Valores LIGHT (default)'),
            'oscuro del sistema operativo' => bloqueTrasAncla($ui, 'Regla 1: preferencia del OS'),
            'oscuro explícito' => bloqueTrasAncla($ui, 'Regla 2: activadores EXPLÍCITOS de dark'),
            'claro congelado' => bloqueTrasAncla($ui, 'Regla 3: override EXPLÍCITO a light'),
            'impresión' => bloqueTrasAncla($ui, '@media print {'),
        ],
        'muni-ui-filament.css' => [
            'claro (:root)' => bloqueTrasAncla($fil, 'Tema Filament municipal'),
            'oscuro (.dark)' => bloqueTrasAncla($fil, 'En oscuro mandan los tonos institucionales'),
            'impresión' => bloqueTrasAncla($fil, '@media print{'),
        ],
    ];
}

it('el texto del hover de peligro llega a 4,5:1 sobre --muni-danger-fg en cada rama', function () {
    foreach (bdpRamas() as $hoja => $ramas) {
        foreach ($ramas as $rama => $bloque) {
            expect($bloque)->not->toBe('', "«{$hoja}»: no se encontró la rama {$rama}; la prueba no mide nada.");

            $fondo = tokenHex($bloque, 'danger-fg');
            $texto = tokenHex($bloque, 'btn-danger-fg-hover');

            expect($fondo)->not->toBeNull("«{$hoja}», {$rama}: --muni-danger-fg no es un hex legible.");
            expect($texto)->not->toBeNull("«{$hoja}», {$rama}: falta --muni-btn-danger-fg-hover.");
            expect(ratioContraste($texto, $fondo))->toBeGreaterThanOrEqual(4.5,
                "«{$hoja}», {$rama}: {$texto} sobre {$fondo} no llega a 4,5:1."
            );
        }
    }
});

it('el color oficial de peligro no cambia', function () {
    expect(tokenHex(bloqueTrasAncla(cssMuniUi(), 'Valores LIGHT (default)'), 'danger-fg'))->toBe('#b03030');
    expect(tokenHex(bloqueTrasAncla(cssMuniUi(), 'Regla 2: activadores EXPLÍCITOS de dark'), 'danger-fg'))->toBe('#ef4444');
    expect(tokenHex(bloqueTrasAncla(cssMuniUiFilament(), 'Tema Filament municipal'), 'danger-fg'))->toBe('#a3132a');
    expect(tokenHex(bloqueTrasAncla(cssMuniUiFilament(), 'En oscuro mandan los tonos institucionales'), 'danger-fg'))->toBe('#ff8195');
});

it('el hover de peligro usa el token y no un blanco fijo', function () {
    $html = Blade::render('<x-muni::button variant="danger">Eliminar</x-muni::button>');

    expect($html)->toContain('color: var(--muni-btn-danger-fg-hover, #fff)');
    expect($html)->not->toMatch('/\.muni-btn--danger[^{]*:hover\s*\{[^}]*color:\s*#fff\s*;/');
});

it('un botón deshabilitado se distingue y no reacciona al hover', function () {
    $html = Blade::render('<x-muni::button variant="danger" disabled>Eliminar</x-muni::button>');

    expect($html)->toMatch('/<button[^>]*\sdisabled[\s>=]/');
    expect($html)->not->toMatch('/style="[^"]*cursor:\s*pointer/');
    expect($html)->toMatch('/\.muni-btn\s*\{[^}]*cursor:\s*pointer/');
    expect($html)->toMatch('/\.muni-btn:disabled[^{]*\{[^}]*cursor:\s*not-allowed/');
    expect($html)->toMatch('/\.muni-btn\[aria-disabled="true"\][^{]*\{[^}]*cursor:\s*not-allowed/');
    expect($html)->toMatch('/\.muni-btn:disabled:active[^{]*\{[^}]*transform:\s*none/');
    foreach (['primary', 'ghost', 'subtle', 'danger'] as $variante) {
        expect($html)->toContain(".muni-btn--{$variante}:not(:disabled):not([aria-disabled=\"true\"]):hover");
    }
});
```

Verificación:
- Rojo: `bash $S/verificar.sh muni-ui-correcciones 2 --rojo 'vendor/bin/pest tests/BotonDePeligroTest.php'`.
- Verde: `bash $S/verificar.sh muni-ui-correcciones 2 'vendor/bin/pest tests/BotonDePeligroTest.php tests/ContrasteTokensTest.php tests/PlacaDelEscudoTest.php tests/FocoVisibleTest.php tests/CatalogoTest.php tests/ImpresionGanaAlTemaTest.php tests/TemaFilamentTest.php'`
  y `bash $S/verificar.sh muni-ui-correcciones 2 'vendor/bin/pest'` (suite completa, sin fallas; la línea base de la Tarea 0 más las nuevas).

Antes del verde de la suite completa: regenerar el catálogo (`php demo/catalogo/build.php demo/catalogo/node_modules/@alpinejs/focus/dist/cdn.min.js demo/catalogo/node_modules/alpinejs/dist/cdn.min.js`) e incluir `demo/catalogo.html` en el commit.

Commit: `Botón de peligro: texto del hover desde un token (5,1:1 en oscuro) y estilo deshabilitado`.

## Tarea 3: el municipio sale de config, con Graneros por omisión

**Si falla una prueba existente distinta de las listadas en «Archivos», no la edites ni ajustes la aserción: detente y repórtalo con la salida.**

Archivos: `config/muni-ui.php` (nuevo), `src/MuniUiServiceProvider.php`,
`resources/views/components/gob-bar.blade.php`, `resources/views/components/gob-escudo.blade.php`,
`resources/views/components/hoja.blade.php`, `DESIGN.md`, `demo/catalogo.html` (regenerado),
`tests/MunicipioConfigurableTest.php` (nuevo).

`config/muni-ui.php` (exacto):

```php
<?php

return [

    /*
    | Identidad del municipio que pintan <x-muni::gob-bar> y <x-muni::gob-escudo>.
    | Por omisión, Graneros. Otro municipio publica este archivo
    | (php artisan vendor:publish --tag=muni-ui-config) y cambia los dos valores.
    | `escudo` es una ruta bajo public/ (pasa por asset()) o una URL absoluta.
    */
    'municipio' => [
        'nombre' => 'Graneros',
        'escudo' => 'vendor/muni-ui/logo-graneros.png',
    ],

];
```

`MuniUiServiceProvider`: método nuevo `register(): void` con
`$this->mergeConfigFrom(__DIR__.'/../config/muni-ui.php', 'muni-ui');`, y en `boot()` un `publishes` con tag
`muni-ui-config` hacia `config_path('muni-ui.php')`.

Componentes. Se usa `?:` y no el segundo argumento de `config()`: el catálogo se arma sin el provider, y un host que
publique la config con `''` o `null` debe seguir viendo Graneros (con `config(k, def)` la clave existe y gana el vacío).
- `gob-bar.blade.php:14`: `Municipalidad de {{ config('muni-ui.municipio.nombre') ?: 'Graneros' }}` (escapado con `{{ }}`).
- `gob-escudo.blade.php`: `$municipio = config('muni-ui.municipio.nombre') ?: 'Graneros';`
  `$url = $src ?? asset(config('muni-ui.municipio.escudo') ?: 'vendor/muni-ui/logo-graneros.png');` y
  `alt="Escudo de la Municipalidad de {{ $municipio }}"`. La prop `src` sigue ganando sobre la config.
  Actualizar el comentario del `@php` para que diga que la ruta y el nombre salen de `muni-ui.municipio.*`.
- `hoja.blade.php:8`: `'organization' => null, // institución emisora; null = «Municipalidad de» + muni-ui.municipio.nombre`;
  en su `@php`: `$organization = $organization ?? 'Municipalidad de '.(config('muni-ui.municipio.nombre') ?: 'Graneros');`.
  Quien pasaba `organization` explícita no nota nada; quien no la pasaba sigue viendo «Municipalidad de Graneros».

`DESIGN.md` §1: reemplazar las dos líneas completas `DESIGN.md:19-20`, desde `**La única excepción…` hasta `…ni con el municipio.`, por:

> **La única excepción son los invariantes institucionales**, y están enumerados: los nueve `--muni-gob-*`. Son la
> franja de la bandera y **no cambian con el tema**.
>
> **Qué se parametriza por municipio.** El nombre y el escudo no son tokens: salen de `config('muni-ui.municipio.nombre')`
> y `config('muni-ui.municipio.escudo')` (por omisión, Graneros y `vendor/muni-ui/logo-graneros.png`), y los leen
> `<x-muni::gob-bar>` y `<x-muni::gob-escudo>`. Los nueve `--muni-gob-*` no se parametrizan: los hosts consumen, no
> redefinen. `<x-muni::hoja>` toma el mismo nombre si no recibe `organization`. Siguen fijos: `gob-footer`, el `home` de `gob-bar`, el `system` por omisión de `auth-shell` y `error-page`, el «GRA» de `topbar` y `auth-shell` y `$municipio` de `plantilla-pantalla`.

Test, escrito primero (completo):

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Blade;

/*
|--------------------------------------------------------------------------
| EL MUNICIPIO SE CONFIGURA; SIN CONFIG, LA SALIDA ES LA DE SIEMPRE
|--------------------------------------------------------------------------
*/

it('sin configuración la barra y el escudo dicen Graneros, como antes', function () {
    $html = Blade::render('<x-muni::gob-bar system="Licencias" />');

    expect($html)->toContain('<span class="muni-gob-bar__name">Municipalidad de Graneros</span>');
    expect($html)->toContain('alt="Escudo de la Municipalidad de Graneros"');
    expect($html)->toContain('src="'.asset('vendor/muni-ui/logo-graneros.png').'"');
});

it('el provider publica Graneros como valor por omisión', function () {
    expect(config('muni-ui.municipio.nombre'))->toBe('Graneros');
    expect(config('muni-ui.municipio.escudo'))->toBe('vendor/muni-ui/logo-graneros.png');
});

it('la config se puede publicar con el tag muni-ui-config', function () {
    $rutas = \Illuminate\Support\ServiceProvider::pathsToPublish(\Muni\Ui\MuniUiServiceProvider::class, 'muni-ui-config');

    expect(array_values($rutas))->toContain(config_path('muni-ui.php'));
});

it('sin la clave de config (un host que no carga el provider) sigue diciendo Graneros', function () {
    config()->set('muni-ui', null);

    $html = Blade::render('<x-muni::gob-bar />');

    expect($html)->toContain('Municipalidad de Graneros');
    expect($html)->toContain('src="'.asset('vendor/muni-ui/logo-graneros.png').'"');
});

it('con configuración la barra y el escudo muestran otro municipio', function () {
    config()->set('muni-ui.municipio.nombre', 'Codegua');
    config()->set('muni-ui.municipio.escudo', 'img/escudo-codegua.png');

    $html = Blade::render('<x-muni::gob-bar system="Licencias" />');

    expect($html)->toContain('<span class="muni-gob-bar__name">Municipalidad de Codegua</span>');
    expect($html)->toContain('alt="Escudo de la Municipalidad de Codegua"');
    expect($html)->toContain('src="'.asset('img/escudo-codegua.png').'"');
    expect($html)->not->toContain('Municipalidad de Graneros');
    expect($html)->not->toContain('logo-graneros.png');
});

it('una config publicada con valores vacíos sigue mostrando Graneros', function () {
    config()->set('muni-ui.municipio', ['nombre' => '', 'escudo' => null]);

    $html = Blade::render('<x-muni::gob-bar />');

    expect($html)->toContain('Municipalidad de Graneros');
    expect($html)->toContain('src="'.asset('vendor/muni-ui/logo-graneros.png').'"');
});

it('la hoja imprimible toma el mismo municipio que su escudo', function () {
    expect(Blade::render('<x-muni::hoja type="Acta">x</x-muni::hoja>'))->toContain('Municipalidad de Graneros');

    config()->set('muni-ui.municipio.nombre', 'Codegua');
    config()->set('muni-ui.municipio.escudo', 'img/escudo-codegua.png');

    $html = Blade::render('<x-muni::hoja type="Acta">x</x-muni::hoja>');

    expect($html)->toContain('Municipalidad de Codegua');
    expect($html)->not->toContain('Municipalidad de Graneros');
    expect($html)->toContain('src="'.asset('img/escudo-codegua.png').'"');
    expect(Blade::render('<x-muni::hoja type="Acta" organization="Corporación X">x</x-muni::hoja>'))->toContain('Corporación X');
});

it('la prop src del escudo sigue ganando sobre la configuración', function () {
    config()->set('muni-ui.municipio.escudo', 'img/escudo-codegua.png');

    $html = Blade::render('<x-muni::gob-escudo src="https://cdn.ejemplo.invalid/escudo.png" />');

    expect($html)->toContain('src="https://cdn.ejemplo.invalid/escudo.png"');
});

it('el nombre configurado se escapa', function () {
    config()->set('muni-ui.municipio.nombre', '<b>X</b>');

    $html = Blade::render('<x-muni::gob-bar />');

    expect($html)->toContain('Municipalidad de &lt;b&gt;X&lt;/b&gt;');
    expect($html)->not->toContain('<b>X</b>');
});

it('DESIGN §1 dice qué se parametriza por municipio', function () {
    $design = (string) file_get_contents(__DIR__.'/../DESIGN.md');
    preg_match('/## 1\..*?(?=\n## 2\.)/s', $design, $m);

    expect($m[0] ?? '')->toContain('muni-ui.municipio.nombre');
    expect($m[0] ?? '')->toContain('muni-ui.municipio.escudo');
    expect($m[0] ?? '')->not->toContain('ni con el municipio');
});
```

Verificación:
- Rojo: `bash $S/verificar.sh muni-ui-correcciones 3 --rojo 'vendor/bin/pest tests/MunicipioConfigurableTest.php'`.
- Verde: `bash $S/verificar.sh muni-ui-correcciones 3 'vendor/bin/pest tests/MunicipioConfigurableTest.php tests/PlacaDelEscudoTest.php tests/FranjaInstitucionalTest.php tests/HojaImprimibleTest.php tests/GeneraVitrinaTest.php tests/VitrinaNavegableTest.php'`
  y `bash $S/verificar.sh muni-ui-correcciones 3 'vendor/bin/pest'` (suite completa, sin fallas).

Antes del verde de la suite completa: regenerar el catálogo (`php demo/catalogo/build.php demo/catalogo/node_modules/@alpinejs/focus/dist/cdn.min.js demo/catalogo/node_modules/alpinejs/dist/cdn.min.js`); si cambia, incluir `demo/catalogo.html` en el
commit (con Graneros por omisión no debería cambiar nada de `gob-bar`/`gob-escudo`).

Commit: `Nombre y escudo del municipio desde config, con Graneros por omisión`.

## Tarea 4: comprobación del catálogo acumulado, CHANGELOG y cierre

Archivos: `demo/catalogo.html`, `CHANGELOG.md`.

1. Regenerar el catálogo una última vez (debe salir sin cambios respecto del commit de la Tarea 3) y revisar el diff
   ACUMULADO `git diff <BASE> -- demo/catalogo.html`:
   `php demo/catalogo/build.php demo/catalogo/node_modules/@alpinejs/focus/dist/cdn.min.js demo/catalogo/node_modules/alpinejs/dist/cdn.min.js`.
   Aceptación: el diff de `demo/catalogo.html` solo contiene (a) los reemplazos de correo de la Tarea 1, (b) las
   declaraciones `--muni-btn-danger-fg-hover` de `muni-ui.css` (el catálogo incrusta la hoja completa,
   `demo/catalogo/build.php:75,79`), (c) las reglas del `@once` y el `style` en línea de `button.blade.php` y (d) la
   línea que documenta la prop `organization` de `hoja` (su valor por omisión y comentario);
   **ninguna línea** del diff contiene `muni-gob-bar__name` ni `Escudo de la Municipalidad` (prueba de que la salida
   de Graneros quedó idéntica). Si aparece algo más, para y repórtalo.
2. `CHANGELOG.md`, bajo `## [Sin publicar]` (no crear versión ni fecha; César publica):
   - `### Agregado`: config `muni-ui.municipio.nombre` / `.escudo` (tag `muni-ui-config`, Graneros por omisión, sin
     cambios para quien no la publique); token `--muni-btn-danger-fg-hover`; estilo `.muni-btn:disabled` /
     `[aria-disabled="true"]`.
   - `### Corregido`: contraste del hover del botón de peligro en oscuro (3,76:1 → 5,11:1 en `muni-ui.css`;
     2,38:1 → 8,08:1 en el panel); demos sin correos reales. Si la Tarea 1 no reemplazó nada (#63 ya los había
     quitado), esa frase no va en `### Corregido`; en `### Agregado` va solo «test que rechaza correos fuera de
     dominios reservados en `demo/` y `resources/`».
   - Sin el nombre ni el correo de la persona (repo público): «correo real de un funcionario» como mucho.
   - Qué republicar: `php artisan vendor:publish --tag=muni-ui-css --force` (si el sistema copió el CSS) y
     `--tag=muni-ui-filament --force`. Sin republicar, el hover conserva el blanco anterior (respaldo del `var()`).
3. Commit: `Registro de cambios de las correcciones del kit` (más `demo/catalogo.html` solo si el paso 1 lo cambió).
4. Informe de cierre (`.superpowers/minimax/muni-ui-correcciones/reporte.md`, no se versiona ni se copia al PR tal
   cual). Además de lo hecho y medido (incluida la línea base de la Tarea 0 y qué entradas encontró vivas), dice
   de forma explícita, con estas dos viñetas:
   - «Historial de git: el correo real sigue en commits anteriores a esta rama (y, si `git grep` lo encuentra, en
     `docs/superpowers/plans`). Limpiarlo exige reescribir historia y force-push: **decisión de César**, fuera de
     este plan.»
   - «Paleta del kit frente a `informe-graneros`: **decisión de César**, pendiente; no bloquea este plan.»
   El informe nombra archivos y líneas, nunca el nombre ni el correo.

Verificación final (cada una con `bash $S/verificar.sh muni-ui-correcciones final '<cmd>'`):
- `vendor/bin/pest tests/DemosSinCorreosRealesTest.php tests/BotonDePeligroTest.php tests/MunicipioConfigurableTest.php tests/CatalogoTest.php`
- `vendor/bin/pest` (suite completa; la línea base de la Tarea 0 más las nuevas, ninguna falla)
- `vendor/bin/phpstan analyse --no-progress --memory-limit=1G`
- `vendor/bin/pint --test config src tests/DemosSinCorreosRealesTest.php tests/BotonDePeligroTest.php tests/MunicipioConfigurableTest.php`
- `! (git grep -niE "bugue(n|ñ)o" -- . ':!.superpowers' ':!docs/superpowers/plans' | grep -viE 'buguenocesar92')`
- `php demo/catalogo/build.php demo/catalogo/node_modules/@alpinejs/focus/dist/cdn.min.js demo/catalogo/node_modules/alpinejs/dist/cdn.min.js && git diff --exit-code --stat demo/catalogo.html` (lo mismo que exige CI)

## Fuera de alcance

- **Decisión de César, paleta distinta entre el kit e `informe-graneros`.** No se elige aquí:
  - Kit (`laravel-muni-ui`): `resources/css/muni-ui.css:33-41` (`--muni-gob-petroleo #355a63`,
    `--muni-gob-petroleo-dark #00404c`, `--muni-gob-naranja #c76421`, y el resto de la franja) y su réplica en
    `resources/css/muni-ui-filament.css` (`--mg-*`); documentado en `DESIGN.md` §2.
  - Informes PDF (`~/Dev/muni/informe-graneros/motor/generar_pdfs.py:36-37`):
    `teal #0B5A64`, `teal_osc #073E45`, `naranjo #E06512` (además `cielo #7CCBE1`, `verde #ADCD60`, `sol #EAB02C`,
    `rojo #C93048`, `gris #9D9D9C`, que tampoco calzan exactos con lima `#adcd60`/oro `#eab02c`/carmín `#ca3048`/
    gris `#9c9b9b` del kit).
  - Pregunta: ¿cuál es el teal y el naranjo oficiales (el del kit o el de los informes), y se alinea el otro lado?
  - **No bloquea este plan**: ninguna tarea toca la paleta, y se cierra sin esa respuesta.
- **Historial de git:** el correo real sigue en commits anteriores. Limpiarlo exige reescribir historia (force-push
  sobre ramas compartidas); lo decide César. Queda explícito en el informe de cierre (Tarea 4, paso 4).
- Siguen fijos: `gob-footer`, el `home` de `gob-bar`, el `system` por omisión de `auth-shell` (`:4`) y `error-page` (`:7`), el «GRA» de `topbar` (`:33`) y `auth-shell` (prop `logo`, `:6`) y `$municipio` de `plantilla-pantalla` (`:133`). `gob-footer` trae además dirección y correo de Graneros; el `home` de `gob-bar` ya es prop.
- Correos de ejemplo en `tests/` distintos de `c.bugueno@…` (p. ej. `ana@ejemplo.cl`): la prueba cubre `demo/` y
  `resources/`.
- `demo/persona.html`: incrusta `muni-ui.css` (`demo/persona.php:44,139`) y quedará sin el token nuevo, pero **no se
  regenera**: el arquitecto comprobó que `php demo/persona.php` sobre la base `f4a29ea` ya produce un diff de 37 líneas
  ajenas a este plan (deriva previa: `<style >`, `x-cloak`, transiciones). Regenerarlo mezclaría cambios no revisados.
- Permitir que un host de otro municipio redefina los nueve `--muni-gob-*` (contradice «los hosts consumen; no
  redefinen» del `CLAUDE.md` del repo): decisión de César.
- Release, tag y versión en `composer.json`/`package.json`: los publica César.

PLAN_LISTO
