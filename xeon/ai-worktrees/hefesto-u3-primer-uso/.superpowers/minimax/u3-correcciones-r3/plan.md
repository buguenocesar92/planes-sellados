# Plan u3-correcciones-r3 — evidencia final de u3-correcciones (T1–T4 hechas)

## Por qué existe r3
- `u3-correcciones-r2` quedó construido (sonnet, 2-dic 03:52; T4 en `51e929bb`). Su comando final 4,
  `! grep -n 'CARGA_MAX' .../verificacion.txt`, se encuentra a sí mismo en las líneas de inicio y fin que escribe
  verificar.sh (líneas 110-112): ese par queda rojo para siempre. r3 corrige ese comando a
  `! grep -v '^### VERIFICAR' <W>/verificacion.txt | grep -n CARGA_MAX`. Revisé el resto de comandos y ninguno lee el
  `verificacion.txt` de su propio slug. El `verificacion.txt` de r2 no se edita.
- **Base declarada:** `596452a5`, la misma de u3-correcciones y de r2 (inicio del trabajo por revisar). Se selló con
  `checkout --detach 596452a5` y luego se volvió a la rama.

Repo `hefesto-scaffold` (Hefesto), worktree `~/ai-worktrees/hefesto-u3-primer-uso`, rama `feature/u3-primer-uso`.

## Por qué existió r2
- El `verificacion.txt` de `u3-correcciones` no pasa el «Control manual OBLIGATORIO» del brief de dev-8c (2-dic): la
  línea 1792 lleva la marca no válida `### VERIFICAR-RETIRADO inicio tarea=3 ...`. Según la regla, el slug se rehace con
  uno nuevo y el archivo viejo no se edita.
- **Base declarada:** `596452a5` (`docs(u3): plan de correcciones de la verificación con build real`), la misma base del
  slug viejo, es decir, el inicio del trabajo por revisar. Se selló con `checkout --detach 596452a5` y luego se volvió a
  la rama, como en cobro y obsidian. El diff que se revisa es `596452a5..HEAD`.
- Plan de origen: `.superpowers/minimax/u3-correcciones/plan.md` (sellado). Su diagnóstico, sus patrones y las tareas
  se conservan; cambian solo las verificaciones, por la regla de 2-dic: nada de carga en el Xeon, la base de datos y la
  suite van al CI del PR, y la evidencia remota usa el comando literal.

## Reglas del carril
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Cada verificación se registra con
  `bash $S/verificar.sh u3-correcciones-r3 <N|final> [--rojo] '<comando>'`.
- Lee `anexo-reglas-20261202.md` (en esta carpeta) y `.superpowers/minimax/u3-correcciones/anexo-restricciones-constructor.md`.
  Mandan sobre todo lo demás: no se usan docker, `pest.sh` ni tests con base de datos, ni la suite, ni PHPStan
  completo. El constructor solo corre `php -l`, `diff` y `grep`. Nunca subir `CARGA_MAX_*` ni tocar `pcre.*`.
- Commit por tarea: `git -c core.fsmonitor=false commit --only -- <rutas>`, en español y sin atribución a IA. Sin push,
  PR ni merge (eso lo hace el arquitecto). Nunca `git stash`. No leer `.env`. No cambiar dependencias.
- Los tests de aceptación de `.superpowers/minimax/u3-correcciones/aceptacion/` se copian literales y no se editan.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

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

## Tarea 1 — La fila de pasos cumplidos con clases que el panel compila (HECHA: `3b374dd4`)
Construida en el slug viejo: verde en `u3-correcciones/verificacion.txt`, tarea 1 con pest. No se toca código.
Verificación r2 (liviana): `bash $S/verificar.sh u3-correcciones-r3 1 'diff .superpowers/minimax/u3-correcciones/aceptacion/ClasesCompiladasDelPanelTest.php tests/Feature/PrimerUso/ClasesCompiladasDelPanelTest.php && php -l tests/Feature/PrimerUso/ClasesCompiladasDelPanelTest.php && git merge-base --is-ancestor 3b374dd4 HEAD'` → 0.

## Tarea 2 — «Datos del negocio» con el Form de Filament y `novalidate` (HECHA: `eac1716d`, aceptación `fec4509b`)
Verificación r2: `bash $S/verificar.sh u3-correcciones-r3 2 'diff .superpowers/minimax/u3-correcciones/aceptacion/FormularioDatosDelNegocioTest.php tests/Feature/PrimerUso/FormularioDatosDelNegocioTest.php && php -l app/Filament/Pages/DatosDelNegocio.php && test ! -e resources/views/filament/pages/datos-del-negocio.blade.php && git merge-base --is-ancestor eac1716d HEAD'` → 0.

## Tarea 3 — Áreas táctiles de 24×24 en los controles del logo (HECHA: `7c1ed8e0`)
Verificación r2: `bash $S/verificar.sh u3-correcciones-r3 3 'diff .superpowers/minimax/u3-correcciones/aceptacion/AreasTactilesDelLogoTest.php tests/Feature/PrimerUso/AreasTactilesDelLogoTest.php && php -l tests/Feature/PrimerUso/AreasTactilesDelLogoTest.php && git merge-base --is-ancestor 7c1ed8e0 HEAD'` → 0.

## Tarea 4 — La portada se revalida en el navegador (HECHA: `51e929bb`)

Archivos: `bootstrap/app.php`, `app/Http/Controllers/Sitio/PortadaController.php` (solo el docblock),
`.ai/rules/sitio-publico.md`, `tests/Feature/Sitio/CacheDeLaPortadaTest.php` (reemplazo literal).

Test primero: `cp .superpowers/minimax/u3-correcciones/aceptacion/CacheDeLaPortadaTest.php tests/Feature/Sitio/CacheDeLaPortadaTest.php`

Rojo: ya registrado en el slug viejo (u3-correcciones, verificacion.txt:3241-3273, exit=1 con `max-age=0`
ausente). En r2 no se repite: usa docker.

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

Verde liviano (constructor): `bash $S/verificar.sh u3-correcciones-r3 4 'grep -q "max_age=0;s_maxage=300;etag" bootstrap/app.php && diff .superpowers/minimax/u3-correcciones/aceptacion/CacheDeLaPortadaTest.php tests/Feature/Sitio/CacheDeLaPortadaTest.php && php -l bootstrap/app.php && php -l app/Http/Controllers/Sitio/PortadaController.php && grep -q "s-maxage=300" .ai/rules/sitio-publico.md'` → 0.
Commit (incluye `tests/Feature/Sitio/CacheDeLaPortadaTest.php`, que ya está copiado sin commitear desde la corrida cortada).
[ARQUITECTO] Los tests de `tests/Feature/Sitio` y vecinos (con MariaDB) los verifica el CI del PR.

## Verificación final
`bash $S/verificar.sh u3-correcciones-r3 final '<comando>'`, para cada uno:
1. `git -c core.fsmonitor=false diff --exit-code HEAD -- .superpowers/minimax/u3-correcciones/aceptacion && test -z "$(git -c core.fsmonitor=false log --format=%s -- .superpowers/minimax/u3-correcciones/aceptacion | grep -v '^docs(u3): ')"` → 0.
1b. `for f in ClasesCompiladasDelPanelTest FormularioDatosDelNegocioTest AreasTactilesDelLogoTest; do diff .superpowers/minimax/u3-correcciones/aceptacion/$f.php tests/Feature/PrimerUso/$f.php || exit 1; done && diff .superpowers/minimax/u3-correcciones/aceptacion/CacheDeLaPortadaTest.php tests/Feature/Sitio/CacheDeLaPortadaTest.php && diff -r .superpowers/minimax/u3-primer-uso/aceptacion tests/Feature/Negocio` → sin salida.
2. `~/bin/carga-segura u3r2-fuzzer -- red-team-fuzzer .` → 0.
3. `~/bin/carga-segura u3r2-upd -- universal-pattern-detector --with-semgrep .` → 0.
4. `! grep -v '^### VERIFICAR' .superpowers/minimax/u3-correcciones-r3/verificacion.txt | grep -n CARGA_MAX` → 0.
5. [ARQUITECTO] Después de un push único y el PR P a develop (las pantallas NUNCA van a main sin la parada de César), con
   `GH_TOKEN="$(gh auth token --user buguenocesar92)"` en línea delante de `bash`:
   `bash $S/verificar.sh u3-correcciones-r3 final 'gh pr checks P -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`.
   Cubre lo que el plan viejo corría en local: el muestrario, la suite completa en MariaDB, PHPStan nivel 8 y Pint.
Deja `reporte.md` en esta carpeta.

## Crítica del plan
`ARQ_CRITICA_PLAN=0`: r2 no cambia el diseño ni el alcance del plan sellado de u3-correcciones, que ya pasó su crítica
(Opus independiente, 1-dic). Solo rehace la evidencia y cambia los comandos de verificación por la regla de 2-dic.
r3: `ARQ_CRITICA_PLAN=0` por lo mismo; respecto de r2 solo cambian el comando de CARGA_MAX y el slug.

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
