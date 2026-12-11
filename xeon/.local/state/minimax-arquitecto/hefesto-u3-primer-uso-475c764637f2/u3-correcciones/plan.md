# Plan u3-correcciones — defectos de la verificación con build real de U3

Repo `hefesto-scaffold` (Hefesto) · worktree `~/ai-worktrees/hefesto-u3-primer-uso` · rama `feature/u3-primer-uso`
(HEAD `c1813496`, U3 APROBADO). Origen: verificación visual con build real del 1-dic
(`~/Dev/reports/personal/avance-20261129.md`, última línea de U3; capturas en
`~/Dev/reports/personal/hefesto-scaffold/u3-capturas-build-real/`).

Crítica del plan (1-dic): Antigravity no estaba autenticado (`agy models` → «Please sign in»); criticó Opus en un
subagente independiente → `CRITICA: OK`, con objeciones menores incorporadas (regex de ancho sin `min-width`, CSS sin
comentarios, prohibición de clases calculadas en la vista, referencias de línea, costo de revalidación, contraste
oscuro de `.pb-pie` anotado fuera de alcance, aceptación verificada contra su commit).

Corrección del arquitecto (ronda 1, 1-dic): `FormularioDatosDelNegocioTest.php` usaba regex de punto templado
(`(?:(?!</form>).)*`) que sobre el HTML completo del panel da «JIT stack limit exhausted». Se reemplazó por recortes con
`strpos`, mismo contrato. **Vuelve a copiar ese archivo literal** desde `aceptacion/` a `tests/Feature/PrimerUso/`.
No desactives `pcre.jit` ni cambies `pcre.*` en ningún lado.

## Reglas del carril

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Cada verificación se registra con
  `bash $S/verificar.sh u3-correcciones <N|final> [--rojo] '<comando>'`.
- Pest SIEMPRE con `~/bin/carga-segura u3c-tN -- bash .superpowers/minimax/u3-primer-uso/pest.sh <rutas>` (el script del
  carril U3: base MariaDB propia en 127.0.0.1:33741, imagen `hefesto-scaffold-app:release-20261122`). PHPStan y Pint
  también por `~/bin/carga-segura <nombre> -- <cmd>`.
- **Carga:** no lances nada pesado si `free -g` da menos de 8 GB disponibles o la carga (`uptime`) pasa de 30; espera
  y reintenta. **PROHIBIDO subir `CARGA_MAX_TRABAJOS` o cualquier `CARGA_MAX_*`** (ni exportarla, ni en línea, ni
  editando `~/bin/carga-segura`). La revisión busca `CARGA_MAX` en `verificacion.txt`: si aparece, la entrega se
  rechaza.
- Commit por tarea: `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, mensaje en
  español con el porqué, **sin atribución a IA** (ni `Co-Authored-By` ni firmas).
- Nunca push, PR ni merge. Nunca `git stash`. No leas `.env`. No cambies dependencias (`composer.json`,
  `package.json`, locks). No toques `public/vendor/hefesto-ui/` ni `vendor/`.
- **Los tests de aceptación ya están escritos y commiteados** en `.superpowers/minimax/u3-correcciones/aceptacion/`. En
  cada tarea se **copian literales** con `cp` a su destino y no se editan para que pasen: la verificación final hace
  `diff` contra el original. Si uno resulta imposible por la API real de Filament 5 / Laravel 13, no lo toques: escribe
  `.superpowers/minimax/u3-correcciones/bloqueo.md` con el error literal y sigue con las tareas independientes.
- Antes de escribir código de Filament consulta la API instalada (`vendor/filament/…`). Filament 5.11, Laravel 13,
  Livewire 4, Pest 4, PHP 8.4. PHPStan nivel 8 sin baseline nuevo.
- No modifiques los tests existentes de `tests/Feature/Negocio/` (la verificación de U3 hace `diff` contra su
  aceptación). La única modificación permitida a un test existente es reemplazar `tests/Feature/Sitio/CacheDeLaPortadaTest.php`
  por la copia literal de la aceptación (Tarea 4).

## Diagnóstico

1. **Clases que el panel no compila.** El panel de Filament no carga el build de Vite: carga el CSS precompilado de
   Filament (`public/css/filament/filament/app.css`, `forms/forms.css`, `support/support.css`), el kit
   (`public/vendor/hefesto-ui/filament.css`) y `public/css/panel.css` (registrado en
   `app/Providers/Filament/AdminPanelProvider.php:174-177` vía `AssetVersionado::url('css/panel.css')`). Ninguno define
   `.flex`, `.items-center`, `.gap-2`, `.h-4`, `.w-4`, `.font-medium`, `.text-gray-700`, `.dark\:text-gray-*` ni
   `.space-y-6` (comprobado con grep sobre los cinco archivos: 0 coincidencias). El propio `panel.css:34-46` lo
   documenta: «Escribir "flex items-center gap-2" en una vista del panel es letra muerta».
   - `resources/views/filament/widgets/requiere-tu-atencion.blade.php:85` (`font-medium text-gray-700 dark:text-gray-200`),
     `:90` (`flex items-center gap-2 text-gray-700 dark:text-gray-300`), `:91` (`h-4 w-4`), `:93` (`font-medium`): el check
     queda en una línea y el paso tachado en otra; el icono no mide 16 px.
   - `resources/views/filament/pages/datos-del-negocio.blade.php:2` (`space-y-6`) y `:5` (`min-h-6 min-w-6`): «Guardar»
     queda pegado al checkbox del logo.
   - **Patrón del repo:** clases propias `pb-*` en `public/css/panel.css` (`:49-105`), y clases `fi-*` compiladas de
     Filament. Ya existen y sirven tal cual: `.pb-estado` (`panel.css:83`: `display:flex; align-items:center; gap:.5rem`),
     `.pb-titulo` (`:64`), `.pb-palabra` (`:93`). El tamaño de icono compilado es `fi-icon fi-size-sm` (16 px; lo genera
     `generate_icon_html()` en `vendor/filament/support/src/helpers.php:191-205` con `size: IconSize::Small`). El
     formulario de página idiomático de Filament 5 es `content()` con `Form::make([EmbeddedSchema::make('form')])`
     (`vendor/filament/filament/src/Auth/Pages/EditProfile.php:529-551`), que pinta `<form class="fi-sc-form">` con
     separación compilada (`.fi-sc-form{gap:calc(var(--spacing)*6);flex-direction:column;display:flex}` en `app.css`).
     No hace falta CSS nuevo para el layout.
2. **Validación nativa antes que el error en texto.** `app/Filament/Pages/DatosDelNegocio.php:58` declara
   `TextInput::make('correo')->email()` → `<input type="email">`; el `<form>` de la vista (`datos-del-negocio.blade.php:2`)
   no lleva `novalidate`, así que el navegador muestra su globo y nunca llega «Escribe un correo válido.»
   (`app/Actions/Negocio/GuardarDatosDelNegocio.php:98`). Filament no agrega `novalidate` en ningún lado (grep en
   `vendor/filament`: 0). `Form` acepta `extraAttributes()` (`vendor/filament/schemas/src/Components/Form.php:90-105`, merge en `:97`).
   `aria-invalid` y `aria-describedby="<id>-error"` ya los pone Filament cuando hay error
   (`vendor/filament/forms/src/Components/Field.php:298-339`, `TextInput.php:368`; el `<p id="…-error">` sale de
   `vendor/filament/forms/resources/views/components/field-wrapper.blade.php:193-201`).
3. **Áreas táctiles < 24×24.** `app.css` fija `.fi-fo-file-upload .filepond--open-icon` y `.filepond--download-icon`
   en `width/height: calc(var(--spacing)*4)` (16 px, con `mask-size:100%`) e `input[type=checkbox].fi-checkbox-input`
   en 16 px. Ninguna clase compilada da 24 px: va CSS en `panel.css`, acotado al formulario `#datos-del-negocio`.
4. **Caché de la portada.** `bootstrap/app.php:103`: `'cache.headers:public;max_age=300;s_maxage=300;etag'`. La portada
   ahora lee los datos del negocio (`resources/views/components/sitio/cabecera.blade.php:12`); el ETag ya cambia al
   guardar (`PortadaController.php:59` hashea el HTML), pero con `max-age=300` el navegador no revalida durante 5
   minutos. `max_age=0` obliga a revalidar en cada visita (un 304 sin cuerpo si nada cambió), conserva `s-maxage=300`
   para proxies y no toca la caché de servidor (`LeerDatosDelNegocio.php:37` `rememberForever`, borrada en
   `GuardarDatosDelNegocio.php:72`). `SetCacheHeaders::parseOptions()` pasa `'0'` y Symfony `setCache()` lo acepta
   (`isset('0')` es verdadero). El comentario de `PortadaController.php:9-12` («no consulta la base de datos … sin pensar
   en invalidación») quedó falso desde U3.
5. **«Componentes» en producción.** `app/Filament/Pages/Componentes.php:58-61`: `canAccess()` exige
   `app()->environment(['local','testing'])`; en producción responde 403 incluso a `super_admin`, lo prueba
   `tests/Feature/MuestrarioDeComponentesTest.php:38-49`. Solo existe fuera de producción: **no se cambia**, solo se
   verifica y se documenta.
6. **Fuera de alcance, anotado:** el foco invisible de «Guardar» viene del kit (`public/vendor/hefesto-ui/filament.css:291`
   pisa el `box-shadow` del botón primario); lo corrige la sesión del kit.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son arreglos de causa (clases compiladas, un atributo del `<form>`,
  tres reglas CSS y una opción de caché); no hay variación de comportamiento ni acoplamiento que un patrón resuelva.

## Tarea 1 — La fila de pasos cumplidos con clases que el panel compila

Archivos: `resources/views/filament/widgets/requiere-tu-atencion.blade.php`,
`tests/Feature/PrimerUso/ClasesCompiladasDelPanelTest.php` (copia).

Test primero:

```bash
mkdir -p tests/Feature/PrimerUso
cp .superpowers/minimax/u3-correcciones/aceptacion/ClasesCompiladasDelPanelTest.php tests/Feature/PrimerUso/
```

Rojo: `bash $S/verificar.sh u3-correcciones 1 --rojo '~/bin/carga-segura u3c-t1 -- bash .superpowers/minimax/u3-primer-uso/pest.sh tests/Feature/PrimerUso/ClasesCompiladasDelPanelTest.php'`
→ falla (clases muertas `flex, items-center, gap-2, …`; la fila sin `pb-estado`).

Cambio (líneas 84-97). Contrato exacto del bloque:

```blade
<div class="pb-pie" role="group" aria-label="Configuración inicial">
    <p class="pb-titulo">
        Configuración inicial · {{ $hechos }} de {{ $pasos->count() }} listos
    </p>
    <ul>
        @foreach ($pasos->where('listo', true) as $paso)
            <li wire:key="paso-{{ $paso->clave }}" class="pb-estado">
                <x-filament::icon
                    icon="heroicon-m-check-circle"
                    :size="\Filament\Support\Enums\IconSize::Small"
                    aria-hidden="true"
                />
                <s>{{ $paso->titulo }}</s>
                <span class="pb-palabra">Listo</span>
            </li>
        @endforeach
    </ul>
</div>
```

No agregues CSS. Conserva el comentario Blade de la línea 83 y el texto visible igual («Listo», tachado).

Verde: `bash $S/verificar.sh u3-correcciones 1 '~/bin/carga-segura u3c-t1 -- bash .superpowers/minimax/u3-primer-uso/pest.sh tests/Feature/PrimerUso/ClasesCompiladasDelPanelTest.php tests/Feature/Negocio/ConfiguraTuSistemaTest.php tests/Feature/EscritorioTest.php'`
→ `0 failed`.

Criterios: toda clase literal de la vista existe en el CSS que carga el panel; el `<li>` lleva `pb-estado`, el icono
`fi-icon fi-size-sm`, el `<s>` y «Listo» en la misma fila. Commit.

## Tarea 2 — «Datos del negocio» con el Form de Filament y `novalidate`

Archivos: `app/Filament/Pages/DatosDelNegocio.php`, **borrar** `resources/views/filament/pages/datos-del-negocio.blade.php`,
`tests/Feature/PrimerUso/FormularioDatosDelNegocioTest.php` (copia).

Test primero: `cp .superpowers/minimax/u3-correcciones/aceptacion/FormularioDatosDelNegocioTest.php tests/Feature/PrimerUso/`

Rojo: `bash $S/verificar.sh u3-correcciones 2 --rojo '~/bin/carga-segura u3c-t2 -- bash .superpowers/minimax/u3-primer-uso/pest.sh tests/Feature/PrimerUso/FormularioDatosDelNegocioTest.php'` → falla.

Cambio en la página:
- Quitar `protected string $view = 'filament.pages.datos-del-negocio';` (vuelve a la vista por defecto de `Page`,
  `filament-panels::pages.page`, que pinta `content()`), y borrar la vista con `git rm`.
- Agregar, sin tocar `form()`, `mount()` ni `guardar()`:

```php
use Filament\Actions\Action;
use Filament\Schemas\Components\Actions;
use Filament\Schemas\Components\EmbeddedSchema;
use Filament\Schemas\Components\Form;
use Filament\Schemas\Components\Text;

public function content(Schema $schema): Schema
{
    return $schema->components([
        // El Form de Filament trae la separación compilada (.fi-sc-form); la vista
        // propia usaba «space-y-6», que el panel no compila. «novalidate»: el
        // globo nativo del navegador tapaba el mensaje del servidor en texto.
        Form::make([EmbeddedSchema::make('form')])
            ->id('datos-del-negocio')
            ->livewireSubmitHandler('guardar')
            ->extraAttributes(['novalidate' => true])
            ->footer([
                Actions::make([
                    Action::make('guardar')->label('Guardar')->submit('guardar'),
                ])->key('acciones-del-formulario'),
            ]),
        // La portada se sirve con s-maxage=300 para proxies: el cambio puede tardar.
        Text::make('Los cambios pueden tardar hasta 5 minutos en verse en la portada.'),
    ]);
}
```

  El `id` `datos-del-negocio` es el que usa la Tarea 3 para acotar su CSS: no lo cambies.

Verde: `bash $S/verificar.sh u3-correcciones 2 '~/bin/carga-segura u3c-t2 -- bash .superpowers/minimax/u3-primer-uso/pest.sh tests/Feature/PrimerUso/FormularioDatosDelNegocioTest.php tests/Feature/Negocio'`
→ `0 failed` (incluye `PaginaDatosDelNegocioTest` y `ToursPorRolTest` intactos).

Criterios: `<form id="datos-del-negocio" novalidate class="fi-sc-form …">` con «Guardar» adentro; el error del correo
sale en texto con `aria-invalid="true"` y `aria-describedby` apuntando al elemento con «Escribe un correo válido.»; la
vista propia ya no existe. Commit.

## Tarea 3 — Áreas táctiles de 24×24 en los controles del logo

Depende de la Tarea 2 (el `id` del formulario). Archivos: `public/css/panel.css`,
`tests/Feature/PrimerUso/AreasTactilesDelLogoTest.php` (copia).

Test primero: `cp .superpowers/minimax/u3-correcciones/aceptacion/AreasTactilesDelLogoTest.php tests/Feature/PrimerUso/`

Rojo: `bash $S/verificar.sh u3-correcciones 3 --rojo '~/bin/carga-segura u3c-t3 -- bash .superpowers/minimax/u3-primer-uso/pest.sh tests/Feature/PrimerUso/AreasTactilesDelLogoTest.php'` → falla.

Cambio: agregar al final de `public/css/panel.css`, con un comentario al estilo del archivo (qué, por qué, WCAG 2.5.8,
que el arreglo global de esos controles corresponde al kit hefesto-ui):

```css
#datos-del-negocio .fi-fo-file-upload .filepond--open-icon,
#datos-del-negocio .fi-fo-file-upload .filepond--download-icon {
    width: 1.5rem;
    height: 1.5rem;
    -webkit-mask-size: 1rem;
    mask-size: 1rem;
    -webkit-mask-position: center;
    mask-position: center;
}

#datos-del-negocio input[type=checkbox].fi-checkbox-input {
    width: 1.5rem;
    height: 1.5rem;
}
```

(El `#id` gana en especificidad a las reglas de `app.css`; no uses `!important`.)

Verde: `bash $S/verificar.sh u3-correcciones 3 '~/bin/carga-segura u3c-t3 -- bash .superpowers/minimax/u3-primer-uso/pest.sh tests/Feature/PrimerUso tests/Feature/EstaticosDelPanelTest.php tests/Feature/AssetsDelPanelPublicadosTest.php'`
→ `0 failed`. Commit.

## Tarea 4 — La portada se revalida en el navegador

Archivos: `bootstrap/app.php`, `app/Http/Controllers/Sitio/PortadaController.php` (solo el docblock),
`.ai/rules/sitio-publico.md`, `tests/Feature/Sitio/CacheDeLaPortadaTest.php` (reemplazo literal).

Test primero: `cp .superpowers/minimax/u3-correcciones/aceptacion/CacheDeLaPortadaTest.php tests/Feature/Sitio/CacheDeLaPortadaTest.php`

Rojo: `bash $S/verificar.sh u3-correcciones 4 --rojo '~/bin/carga-segura u3c-t4 -- bash .superpowers/minimax/u3-primer-uso/pest.sh tests/Feature/Sitio/CacheDeLaPortadaTest.php'` → falla (`max-age=0`).

Cambios:
- `bootstrap/app.php:103`: `'cache.headers:public;max_age=0;s_maxage=300;etag',`. Agrega al comentario del grupo
  `sitio` (líneas 75-95) dos o tres líneas con el porqué: la portada depende de «Datos del negocio», que se editan
  desde el panel; el navegador revalida siempre (304 sin cuerpo con el ETag) y los proxies conservan 300 s. Di también
  el costo: cada navegación al HTML suma un viaje de revalidación (el servidor renderiza igual para calcular el ETag);
  el CSS versionado y el bfcache no se afectan porque no hay `no-store`. Afecta también a `/robots.txt` y `/sitemap.xml`
  (`routes/sitio.php:31-32`), lo que es inocuo.
- `PortadaController.php:9-12`: el docblock deja de decir que no consulta la base; di que lee `config('sitio')` y los
  datos del negocio (vía `LeerDatosDelNegocio`, con caché de servidor que `GuardarDatosDelNegocio` borra), y que el
  ETag sobre el HTML es lo que invalida. No cambies el código del método.
- `.ai/rules/sitio-publico.md`: en la viñeta «Cacheable» y en la mención de la línea 27, la cabecera pasa a ser
  `Cache-Control: public, max-age=0, s-maxage=300` + ETag, con el porqué en una línea.

Verde: `bash $S/verificar.sh u3-correcciones 4 '~/bin/carga-segura u3c-t4 -- bash .superpowers/minimax/u3-primer-uso/pest.sh tests/Feature/Sitio tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/CacheDeEstaticosTest.php tests/Feature/Negocio/DatosDelNegocioConsumidoresTest.php'`
→ `0 failed`. Commit.

## Verificación final

`bash $S/verificar.sh u3-correcciones final '<comando>'` para cada uno:

1. `git -c core.fsmonitor=false diff --exit-code HEAD -- .superpowers/minimax/u3-correcciones/aceptacion && test -z "$(git -c core.fsmonitor=false log --format=%s -- .superpowers/minimax/u3-correcciones/aceptacion | grep -v '^docs(u3): ')"`
   → salida 0 (la aceptación solo la tocan los commits `docs(u3): …` del arquitecto, sin retoques del constructor).
1b. `for f in ClasesCompiladasDelPanelTest FormularioDatosDelNegocioTest AreasTactilesDelLogoTest; do diff .superpowers/minimax/u3-correcciones/aceptacion/$f.php tests/Feature/PrimerUso/$f.php || exit 1; done && diff .superpowers/minimax/u3-correcciones/aceptacion/CacheDeLaPortadaTest.php tests/Feature/Sitio/CacheDeLaPortadaTest.php && diff -r .superpowers/minimax/u3-primer-uso/aceptacion tests/Feature/Negocio`
   → sin salida.
2. `~/bin/carga-segura u3c-muestrario -- bash .superpowers/minimax/u3-primer-uso/pest.sh tests/Feature/MuestrarioDeComponentesTest.php`
   → `0 failed` (punto 5 del diagnóstico: «Componentes» responde 403 en producción).
3. `~/bin/carga-segura u3c-final -- bash .superpowers/minimax/u3-primer-uso/pest.sh` → suite completa en MariaDB, `0 failed`.
4. `~/bin/carga-segura u3c-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → `[OK] No errors`, sin crear
   un baseline (`phpstan-baseline.neon` no existe y no se crea) ni agregar `ignoreErrors`.
5. `~/bin/carga-segura u3c-pint -- ./vendor/bin/pint --test app bootstrap tests/Feature/PrimerUso tests/Feature/Sitio` → sin cambios pendientes.
6. `~/bin/carga-segura u3c-fuzzer -- red-team-fuzzer .` y
   `~/bin/carga-segura u3c-upd -- universal-pattern-detector --with-semgrep .` → salida 0.
7. `! grep -n 'CARGA_MAX' .superpowers/minimax/u3-correcciones/verificacion.txt` → salida 0 (nadie subió el cupo).

Deja `.superpowers/minimax/u3-correcciones/reporte.md`: qué se hizo por tarea, commits y qué quedó sin probar en
navegador (las capturas con build real las hace el arquitecto después).

## Fuera de alcance

- El foco invisible de «Guardar» (`public/vendor/hefesto-ui/filament.css:291`): lo corrige la sesión del kit.
- Agrandar los controles de FilePond y las casillas en todo el panel (es del kit hefesto-ui); otras vistas con
  utilidades muertas fuera de U3 (por ejemplo `resources/views/filament/pages/salud-del-sistema.blade.php:7`).
- Contraste de `.pb-pie` en modo oscuro (`panel.css:112`, gris 500 a 12 px sin regla `.dark`): preexistente, no lo
  empeora este plan; queda anotado.
- Purga activa de un CDN al guardar o cambiar `s-maxage` (queda como pregunta para César).
- Cambiar `Componentes::canAccess()`, dependencias, CI, `config/sitio.php`, el preset `inertia-react`.
- Push, PR, merge o despliegue: U3 tiene parada de diseño con César.

PLAN_LISTO
