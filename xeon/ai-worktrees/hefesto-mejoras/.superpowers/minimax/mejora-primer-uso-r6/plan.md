# Plan r6 — PR #208: los 7 rojos del CI tras integrar develop

Slug: `mejora-primer-uso-r6` · Repo: `/home/cesar/ai-worktrees/hefesto-mejoras` (Hefesto-spa/hefesto-scaffold)
Rama: `feature/mejoras-nucleo-specs` · PR #208 (base `develop`). Arquitecto: Opus (10-dic-2026).
Ronda nueva de `mejora-primer-uso-r5` (sellado y APROBADO, no se toca). **Parte de
`97c5ad7891c62d27b219779db7977b95b6c9f5dd`** (= `origin/feature/mejoras-nucleo-specs`, ya con develop `7abafb54`).

## Datos de cliente: no

## Diagnóstico (medido el 10-dic sobre los runs 48658721323 «CI» y 48658721355 «Generador» de `97c5ad78`)

`Pint + Pest` falla con los 7 tests de abajo (1-7). `Proyecto generado (postgres, stan + test)` falla con 7 también, pero
no los mismos: no corre `tests/Generador/` (no viaja), así que no tiene el 7, y en cambio tiene el 8 (lista literal del log:
`EsquemaDiagramaTest`, `CadenasDeAccesoYCorreosTest` ×2 —`DirectoryNotFoundException` y `BadMethodCallException`—,
`CadenasDelEscritorioTest`, `CadenasDelSitioTest`, `ConfiguracionRegionalTest`, `UltimoUsoDelTokenTest`). Ninguno es de r5 (su test nuevo
y `PieDelSitioTest` pasan). Son de la rama (i18n, rendimiento) que choca con lo que trajeron los 210 commits de develop, o
defectos propios de la rama que antes no se veían:

1. `tests/Feature/EsquemaDiagramaTest.php:10-13` (`ESQUEMA['users']`): faltan `locale` y `timezone`, columnas que agrega la
   migración de la rama `database/migrations/2026_12_01_120000_agregar_preferencias_regionales_a_users.php`. CI:
   «+ 'locale' … + 'timezone'».
2. `tests/Feature/I18n/CadenasDeAccesoYCorreosTest.php:48`: usa `app()->withLocale(...)`, que no existe en
   `Illuminate\Foundation\Application` (laravel/framework v13.46.0): `BadMethodCallException: Method
   Illuminate\Foundation\Application::withLocale does not exist`. Defecto del test.
3. `tests/Feature/I18n/CadenasDelEscritorioTest.php:11-20` (escáner de texto en duro sobre `app/Filament/Pages`,
   `resources/views/filament`, …): 39 hallazgos, 35 en `app/Filament/Pages/PerfilDeInstitucion.php` y 4 en
   `resources/views/filament/pages/perfil-de-institucion.blade.php`, página que trajo develop (#267) con textos en duro.
4. `tests/Feature/I18n/CadenasDelSitioTest.php:11-21`: un hallazgo, `pie.blade.php: «Hecho con Hefesto»`
   (`resources/views/components/sitio/pie.blade.php:39`, de develop #267).
5. `tests/Feature/I18n/ConfiguracionRegionalTest.php:148`: `assertSee('<html lang="pt-BR"', false)`, pero el layout de
   Filament que trae el lock actual emite `<html\n    lang="pt-BR"` (el CI muestra «Expected: <!DOCTYPE html>\n<html\n
   lang="pt-BR"»). El idioma sí se aplica; la aserción depende del formato.
6. `tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php:82-93` («con intervalo cero anota cada uso»): espera 3 UPDATE y
   hay 1. `app/Http/Middleware/EnsureVpnOrTunnelAccess.php:107-116` hace `forceFill(['last_used_at' => now()])->saveQuietly()`
   en cada uso con intervalo 0, pero las tres lecturas caen en el mismo segundo y Eloquent no emite UPDATE si el valor
   (casteado a segundos) no cambió. El comportamiento es correcto (no hay nada nuevo que anotar); el test debe separar los
   usos en el tiempo.
7. `tests/Generador/PhpstanSinSilenciosNuevosTest.php:73-91`: `$permitidas` no tiene `presets/modulos/requerimientos/config`,
   que develop agregó a `phpstan.neon:101-104` con su justificación («…Su contrato lo cobra GitHubClienteTest»).
8. **Solo en el proyecto generado:** `tests/Feature/I18n/CadenasDeAccesoYCorreosTest.php:14-24` escanea
   `app_path('Rules/RutValido.php')` (`:22`), que el preset `paquete-compartido` migra al paquete `hefesto/laravel-shared` y
   borra de la copia (`presets/paquete-compartido/preset.json:4`): «The "/tmp/sistema-de-prueba/app/Rules/RutValido.php"
   directory does not exist» (`EscanerDeCadenas.php:40`).
9. Medido por el arquitecto: `grep -rnF -e 'Hecho con Hefesto' -e 'pie.blade.php' generador presets tools --include='*.php'
   --include='*.json'` no da nada; `grep -rn "Hecho con Hefesto" tests e2e` da solo `tests/Feature/Sitio/PieDelSitioTest.php:129`
   (idioma por omisión); `grep -rn "remember_token'\]\|EsquemaDiagramaTest" presets tools generador` no da nada.
10. No es zona sensible: tests, una página de perfil de la institución traducida y el pie del sitio. El punto 6 no cambia el
   middleware.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: siete correcciones puntuales.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Sin `cd`: `git -C <repo>` y `env -C <repo> …`.
- TDD: el rojo se registra **antes** del cambio con `env -C <repo> bash $S/verificar.sh mejora-primer-uso-r6 <N> --rojo '<cmd>'`
  cuando el test corre sin base (Tareas 1 y 4). Los tests con `RefreshDatabase` o que tocan la base (Tareas 2 y 3) no se
  corren en local: su rojo es el del CI (runs del diagnóstico) y su verde lo da `ci-github.sh` en la Tarea final.
- Local solo: `php -l`, PHPStan sobre archivos de `app/` tocados, Pint y tests sin base, por `~/bin/carga-segura`.
  Prohibido: suite completa, PHPStan del repo, E2E, `npm run build`, Docker, `composer update`, subir `CARGA_MAX*`.
- Commits: `git -C <repo> -c core.fsmonitor=false commit --only -m "<mensaje dado>" -- <rutas>` (archivos nuevos: antes
  `git -C <repo> add -- <esas rutas>`). Español, sin atribución a IA, sin `--no-verify`, sin `*_OMITIR`.
- Nunca reset --hard, rebase, force-push, push, PR ni borrar ramas. No tocar `EnsureVpnOrTunnelAccess.php`, `generador/`,
  `phpstan.neon` ni `EscanerDeCadenas` (no se agregan excepciones al escáner).
- Si un test sigue rojo por otra causa, o el escáner reporta (antes o después del cambio) cualquier línea distinta de las
  39 del diagnóstico 3 o la del 4: **para** y escribe
  `.superpowers/minimax/mejora-primer-uso-r6/bloqueo.md` con la salida literal.

## Tarea 1 — Exclusión de PHPStan del módulo de requerimientos (diag. 7)

**Pasos:** registrar el rojo; en `tests/Generador/PhpstanSinSilenciosNuevosTest.php`, dentro de `$permitidas`, agregar
`'presets/modulos/requerimientos/config',` justo después de `'presets/modulos/comun/config',` y ampliar el comentario de esa
sección a «… y los config de los módulos `comun` y `requerimientos`. La justificación de cada una está en `phpstan.neon`.».
Nada más. Verde.

**Verificación:**
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r6 1 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r6-t1 -- ./vendor/bin/pest tests/Generador/PhpstanSinSilenciosNuevosTest.php --colors=never'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r6 1 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r6-t1 -- ./vendor/bin/pest tests/Generador/PhpstanSinSilenciosNuevosTest.php --colors=never && grep -qF -- "- presets/modulos/requerimientos/config" phpstan.neon && test -z "$(git diff --name-only 97c5ad7891c62d27b219779db7977b95b6c9f5dd -- phpstan.neon)"'
```
**Commit:** `test(generador): la exclusión de PHPStan del config del módulo de requerimientos que trajo develop`
(ruta: `tests/Generador/PhpstanSinSilenciosNuevosTest.php`).

## Tarea 2 — Tests que dependen de la base: esquema, withLocale, html lang y último uso (diag. 1, 2, 5, 6)

Rojo: el del CI (diagnóstico). Sin rojo local (necesitan MariaDB/Postgres).

**Pasos:**
1. `tests/Feature/EsquemaDiagramaTest.php:11`: agregar `'locale', 'timezone'` al final de la lista de `users` (antes de `]`).
2. `tests/Feature/I18n/CadenasDeAccesoYCorreosTest.php`:
   - `:22`: la entrada `app_path('Rules/RutValido.php'),` pasa a
     `...(is_file(app_path('Rules/RutValido.php')) ? [app_path('Rules/RutValido.php')] : []),` con un comentario de una línea
     arriba: `// En el proyecto generado RutValido vive en hefesto/laravel-shared (preset paquete-compartido).` (diag. 8).
     Y en el mismo test, justo antes de `expect($hallazgos)->toBe([]);`:
     `expect(is_file(app_path('Rules/RutValido.php')) || ! is_dir(base_path('packages')))->toBeTrue('RutValido desapareció del scaffold');`
     (`packages/` existe en el scaffold y no viaja al proyecto generado: en el scaffold el archivo se sigue exigiendo).
   - `:47-48`: el `Notification::assertSentTo(...)` del caso «los correos encolados…» queda exactamente así (reemplaza las
     dos líneas actuales):
   ```php
   $previoDelTest = app()->getLocale();
   $evaluado = false;
   Notification::assertSentTo($u, MfaCodeNotification::class, function ($n, $canales, $destinatario, $locale) use (&$evaluado): bool {
       if ($locale !== 'pt_BR') {
           return false;
       }
       $previo = app()->getLocale();
       app()->setLocale($locale);
       try {
           $evaluado = true;

           return str_contains((string) $n->toMail($destinatario)->subject, 'Seu código');
       } finally {
           app()->setLocale($previo);
       }
   });

   expect($evaluado)->toBeTrue()->and(app()->getLocale())->toBe($previoDelTest);
   ```
   (`$previoDelTest` se toma después de `notify()` y antes de `assertSentTo`: `notify()` no cambia el idioma del test.)
3. `tests/Feature/I18n/ConfiguracionRegionalTest.php:148` se reemplaza por exactamente estas dos líneas:
   ```php
   $respuesta = $this->actingAs($u->fresh())->get('/admin')->assertOk();
   expect((string) $respuesta->getContent())->toMatch('/<html\s+lang="pt-BR"/');
   ```
4. `tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php`, en los **dos** tests con `foreach` («tres lecturas seguidas
   escriben el último uso una sola vez», que sigue esperando `toBe(1)`, y «con intervalo cero anota cada uso, como antes»,
   que sigue esperando `toBe(3)`): en cada `foreach`, la línea inmediatamente después de
   `rendimientoLeerListado($this->emitido['plainTextToken']);` es `$this->travel(1)->seconds();`. En la línea anterior a
   cada `foreach` va este comentario exacto, sin citar código:
   `// Cada uso en un segundo distinto: Eloquent no escribe si last_used_at no cambia (diag. 6).`
   No se toca el middleware. (En el primero, así solo pasa si el intervalo de 60 s funciona.)

**Verificación (local, sin base):**
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r6 2 'for f in tests/Feature/EsquemaDiagramaTest.php tests/Feature/I18n/CadenasDeAccesoYCorreosTest.php tests/Feature/I18n/ConfiguracionRegionalTest.php tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php; do php -l "$f" >/dev/null || exit 1; done && ! grep -q "withLocale" tests/Feature/I18n/CadenasDeAccesoYCorreosTest.php && grep -qF "is_file(app_path('"'"'Rules/RutValido.php'"'"'))" tests/Feature/I18n/CadenasDeAccesoYCorreosTest.php && grep -qF "expect(\$evaluado)->toBeTrue()" tests/Feature/I18n/CadenasDeAccesoYCorreosTest.php && grep -qF "RutValido desapareció del scaffold" tests/Feature/I18n/CadenasDeAccesoYCorreosTest.php && grep -qF "<html\\s+lang=\"pt-BR\"" tests/Feature/I18n/ConfiguracionRegionalTest.php && grep -qE "'"'"'locale'"'"', '"'"'timezone'"'"'\]" tests/Feature/EsquemaDiagramaTest.php && test "$(grep -Pzo "rendimientoLeerListado\\(\\\$this->emitido\\[.plainTextToken.\\]\\);\\s*\\\$this->travel\\(1\\)->seconds\\(\\);" tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php | tr "\\0" "\\n" | grep -c "travel(1)")" -eq 2 && test "$(grep -c "travel(1)" tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php)" -eq 2 && test "$(awk "/tres lecturas seguidas/,/^}\\);/" tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php | grep -c "travel(1)")" -eq 1 && test "$(grep -cF "// Cada uso en un segundo distinto: Eloquent no escribe si last_used_at no cambia (diag. 6)." tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php)" -eq 2 && grep -qF -e "->toMatch(" tests/Feature/I18n/ConfiguracionRegionalTest.php && test -z "$(git diff --name-only 97c5ad7891c62d27b219779db7977b95b6c9f5dd -- app/Http/Middleware/EnsureVpnOrTunnelAccess.php)"'
```
**Commit:** `test: esquema con las preferencias regionales, sin withLocale inexistente, html lang con salto de línea y usos del token en segundos distintos`
(rutas: los 4 archivos de esta tarea).

## Tarea 3 — El pie del sitio sin texto en duro (diag. 4)

`CadenasDelSitioTest.php:9` aplica `RefreshDatabase` a todo el archivo: sin rojo local; rojo = CI (diagnóstico), verde =
`ci-github.sh`.

**Pasos:** 0. Antes de tocar nada, anotar en `reporte.md` la salida de
`grep -rnF -e 'Hecho con Hefesto' -e 'pie.blade.php' generador presets tools --include='*.php' --include='*.json'` (debe ser
vacía) y de `grep -rn "Hecho con Hefesto" tests e2e` (debe ser solo `PieDelSitioTest.php:129`). Si difiere del diagnóstico 9,
`bloqueo.md` y parar. 1. En `resources/views/components/sitio/pie.blade.php:39` reemplazar `Hecho con Hefesto` por
`{{ __('sitio.hecho_con') }}` (mismo elemento y clases); agregar `'hecho_con'` a `lang/es/sitio.php` (`'Hecho con Hefesto'`),
`lang/en/sitio.php` (`'Made with Hefesto'`) y `lang/pt_BR/sitio.php` (`'Feito com Hefesto'`).
(`PieDelSitioTest.php:129` sigue esperando «Hecho con Hefesto» en el idioma por omisión `es_CL` → `es`.)

**Verificación (local, sin base):**
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r6 3 '! grep -qF "Hecho con Hefesto" resources/views/components/sitio/pie.blade.php && grep -qF "__('"'"'sitio.hecho_con'"'"')" resources/views/components/sitio/pie.blade.php && for l in es en pt_BR; do php -r "exit(isset((require \"lang/$l/sitio.php\")[\"hecho_con\"]) ? 0 : 1);" || exit 1; done && php -r "exit((require \"lang/es/sitio.php\")[\"hecho_con\"] === \"Hecho con Hefesto\" ? 0 : 1);" && XDEBUG_MODE=off ~/bin/carga-segura mejoras-r6-paridad -- ./vendor/bin/pest tests/Feature/I18n/ParidadDeCatalogosTest.php --colors=never'
```
**Commit:** `fix(i18n): «Hecho con Hefesto» del pie sale del catálogo` (rutas: la vista y los 3 `lang/*/sitio.php`).

## Tarea 4 — La página del perfil de la institución sin texto en duro (diag. 3)

**Pasos:**
1. Escribir el caso nuevo (abajo) y registrar el rojo. Copiar a `reporte.md` la lista de hallazgos (se esperan 39: 35 en `PerfilDeInstitucion.php`, 4 en la vista).
2. Crear `lang/es/perfil.php`, `lang/en/perfil.php` y `lang/pt_BR/perfil.php` con **exactamente** estas 39 claves (arreglos
   anidados según los puntos) y estos textos. Las claves del arreglo de `->options([...])` (`'gobierno'`, `'empresa'`,
   `'otra'`, valores que se guardan en la base) y los códigos de país del `match` **no cambian**: solo cambian los valores.

| clave `perfil.…` | origen | es (idéntico al literal) | en | pt_BR |
|---|---|---|---|---|
| `titulo` | :46 | Perfil de la institución | Institution profile | Perfil da instituição |
| `navegacion` | :48 | Perfil de la institución | Institution profile | Perfil da instituição |
| `secciones.identidad.titulo` | :83 | Identidad | Identity | Identidade |
| `secciones.identidad.descripcion` | :84 | Es el nombre con el que la institución aparece en la landing y en los correos. | The name the institution uses on the landing page and in emails. | É o nome com que a instituição aparece na página inicial e nos e-mails. |
| `campos.nombre_oficial` | :88 | Nombre oficial | Official name | Nome oficial |
| `campos.nombre_corto` | :94 | Nombre corto | Short name | Nome curto |
| `ayudas.nombre_corto` | :97 | El nombre breve que aparece arriba a la izquierda en el panel. | The short name shown at the top left of the panel. | O nome curto que aparece no canto superior esquerdo do painel. |
| `campos.tipo_organizacion` | :100 | Tipo de organización | Organization type | Tipo de organização |
| `opciones.gobierno` | :103 | Gobierno | Government | Governo |
| `opciones.empresa` | :104 | Empresa | Company | Empresa |
| `opciones.otra` | :105 | Otra | Other | Outra |
| `campos.pais_alojamiento` | :110 | País de alojamiento | Hosting country | País de hospedagem |
| `secciones.contacto.titulo` | :116 | Contacto | Contact | Contato |
| `secciones.contacto.descripcion` | :117 | A quién se escribe cuando alguien pregunta por esta institución. | Who to write to when someone asks about this institution. | A quem escrever quando alguém pergunta por esta instituição. |
| `campos.correo_contacto` | :121 | Correo de contacto | Contact email | E-mail de contato |
| `campos.telefono_contacto` | :126 | Teléfono de contacto | Contact phone | Telefone de contato |
| `campos.direccion` | :131 | Dirección | Address | Endereço |
| `campos.dominio_publico` | :136 | Dominio público | Public domain | Domínio público |
| `ayudas.dominio_publico` | :138 | Sin esquema ni ruta: ejemplo, valleclaro.example. | No scheme or path: for example, valleclaro.example. | Sem esquema nem caminho: por exemplo, valleclaro.example. |
| `secciones.legal.titulo` | :142 | Datos legales y derechos | Legal information and rights | Dados legais e direitos |
| `secciones.legal.descripcion` | :143 | Dónde se publica el aviso de privacidad y a quién se escriben las solicitudes de derechos. | Where the privacy notice is published and where rights requests are sent. | Onde o aviso de privacidade é publicado e para onde vão as solicitações de direitos. |
| `campos.aviso_privacidad_url` | :147 | Aviso de privacidad (URL) | Privacy notice (URL) | Aviso de privacidade (URL) |
| `campos.canal_derechos` | :152 | Canal de derechos | Rights channel | Canal de direitos |
| `ayudas.canal_derechos` | :154 | Dónde se reciben las solicitudes de acceso y supresión de datos. | Where data access and deletion requests are received. | Onde são recebidas as solicitações de acesso e exclusão de dados. |
| `campos.zona_horaria` | :157 | Zona horaria | Time zone | Fuso horário |
| `secciones.color.titulo` | :163 | Color de la institución | Institution color | Cor da instituição |
| `secciones.color.descripcion` | :164 | El color con el que se distingue a esta institución. Se exige contraste AA con texto blanco. | The color that identifies this institution. AA contrast with white text is required. | A cor que identifica esta instituição. Exige-se contraste AA com texto branco. |
| `campos.color_primario` | :167 | Color primario | Primary color | Cor primária |
| `avisos.guardado` | :216 | Perfil guardado | Profile saved | Perfil salvo |
| `paises.CL` | :260 | Chile | Chile | Chile |
| `paises.US` | :261 | Estados Unidos | United States | Estados Unidos |
| `paises.BR` | :262 | Brasil | Brazil | Brasil |
| `paises.DE` | :263 | Alemania | Germany | Alemanha |
| `paises.FR` | :264 | Francia | France | França |
| `paises.ES` | :265 | España | Spain | Espanha |
| `secciones.variante_oscura` | vista :22 | Variante para el tema oscuro | Dark theme variant | Variante para o tema escuro |
| `acciones.guardar` | vista | Guardar perfil | Save profile | Salvar perfil |
| `avisos.cambios_al_guardar` | vista | Los cambios se aplican al guardar. | Changes apply when you save. | As alterações são aplicadas ao salvar. |
| `avisos.contraste_oscuro` | vista :30 | Con texto blanco encima, este color cumple el contraste AA: | With white text on top, this color meets AA contrast: | Com texto branco por cima, esta cor cumpre o contraste AA: |

3. Reemplazar cada literal reportado por `__('perfil.…')` en `app/Filament/Pages/PerfilDeInstitucion.php` y
   `resources/views/filament/pages/perfil-de-institucion.blade.php`:
   - Eliminar las propiedades `protected static ?string $title` (`:46`) y `$navigationLabel` (`:48`) y agregar, como en
     `SaludDelSistema.php:41-49`: `public function getTitle(): string { return __('perfil.titulo'); }` y
     `public static function getNavigationLabel(): string { return __('perfil.navegacion'); }`. Valores: `perfil.titulo` y
     `perfil.navegacion` = `es` «Perfil de la institución», `en` «Institution profile», `pt_BR` «Perfil da instituição».
   - `opcionesDePaises()` (`:254-270`) conserva el `match` sin `default` (su docblock explica que la exhaustividad la vigila
     PHPStan); solo cambian los valores: `'CL' => __('perfil.paises.CL')`, etc. Su docblock (`:245`) pasa de «…con su nombre
     en español» a «…con su nombre en el idioma activo».
   - Forma aceptada para PHPStan: `return __('…');` como en `SaludDelSistema.php:41-49`, que hoy pasa nivel 8. Si PHPStan
     rechaza el tipo de `__()` en algún sitio, se permite solo anteponer `(string) `; nada de `@phpstan-ignore` ni baseline.
     Si aun así falla, `bloqueo.md` con la salida literal.
   - Vista: `heading="Variante para el tema oscuro"` (`:22`) pasa a `:heading="__('perfil.secciones.variante_oscura')"` (con
     los dos puntos). En `:30-32` se reemplaza solo el texto «Con texto blanco encima, este color cumple el contraste AA:» por
     `{{ __('perfil.avisos.contraste_oscuro') }}`; el `<span>{{ $oscuro }}</span>` queda intacto. Nada de `{!! !!}` ni HTML
     en el catálogo. Los demás literales de la vista, con el mismo criterio.
4. No se cambia comportamiento: reglas de validación, nombres de campos, permisos y lógica de guardado quedan iguales.
5. Verde.

**Tests de aceptación:** `CadenasDelEscritorioTest` › «páginas, widgets, sus vistas y el proveedor del panel no tienen texto
en duro» → `[]`; más este caso nuevo al final de ese archivo (con `use App\Filament\Pages\PerfilDeInstitucion;` agregado
en el mismo cambio, porque el hook de Pint quita imports sin uso):
```php
it('el perfil de la institución traduce su navegación y su título', function (string $locale, string $esperado) {
    app()->setLocale($locale);

    expect(PerfilDeInstitucion::getNavigationLabel())->toBe($esperado)
        ->and((new PerfilDeInstitucion)->getTitle())->toBe($esperado);
})->with([
    ['es_CL', 'Perfil de la institución'],
    ['en', 'Institution profile'],
    ['pt_BR', 'Perfil da instituição'],
]);
```
Y este segundo caso nuevo (sin base), que fija el español idéntico al literal de antes:
```php
it('el catálogo del perfil en español es idéntico a los textos que reemplaza', function (string $clave, string $texto) {
    app()->setLocale('es_CL');

    expect(__("perfil.{$clave}"))->toBe($texto);
})->with([
    'titulo' => ['titulo', 'Perfil de la institución'],
    'navegacion' => ['navegacion', 'Perfil de la institución'],
    'secciones.identidad.titulo' => ['secciones.identidad.titulo', 'Identidad'],
    'secciones.identidad.descripcion' => ['secciones.identidad.descripcion', 'Es el nombre con el que la institución aparece en la landing y en los correos.'],
    'campos.nombre_oficial' => ['campos.nombre_oficial', 'Nombre oficial'],
    'campos.nombre_corto' => ['campos.nombre_corto', 'Nombre corto'],
    'ayudas.nombre_corto' => ['ayudas.nombre_corto', 'El nombre breve que aparece arriba a la izquierda en el panel.'],
    'campos.tipo_organizacion' => ['campos.tipo_organizacion', 'Tipo de organización'],
    'opciones.gobierno' => ['opciones.gobierno', 'Gobierno'],
    'opciones.empresa' => ['opciones.empresa', 'Empresa'],
    'opciones.otra' => ['opciones.otra', 'Otra'],
    'campos.pais_alojamiento' => ['campos.pais_alojamiento', 'País de alojamiento'],
    'secciones.contacto.titulo' => ['secciones.contacto.titulo', 'Contacto'],
    'secciones.contacto.descripcion' => ['secciones.contacto.descripcion', 'A quién se escribe cuando alguien pregunta por esta institución.'],
    'campos.correo_contacto' => ['campos.correo_contacto', 'Correo de contacto'],
    'campos.telefono_contacto' => ['campos.telefono_contacto', 'Teléfono de contacto'],
    'campos.direccion' => ['campos.direccion', 'Dirección'],
    'campos.dominio_publico' => ['campos.dominio_publico', 'Dominio público'],
    'ayudas.dominio_publico' => ['ayudas.dominio_publico', 'Sin esquema ni ruta: ejemplo, valleclaro.example.'],
    'secciones.legal.titulo' => ['secciones.legal.titulo', 'Datos legales y derechos'],
    'secciones.legal.descripcion' => ['secciones.legal.descripcion', 'Dónde se publica el aviso de privacidad y a quién se escriben las solicitudes de derechos.'],
    'campos.aviso_privacidad_url' => ['campos.aviso_privacidad_url', 'Aviso de privacidad (URL)'],
    'campos.canal_derechos' => ['campos.canal_derechos', 'Canal de derechos'],
    'ayudas.canal_derechos' => ['ayudas.canal_derechos', 'Dónde se reciben las solicitudes de acceso y supresión de datos.'],
    'campos.zona_horaria' => ['campos.zona_horaria', 'Zona horaria'],
    'secciones.color.titulo' => ['secciones.color.titulo', 'Color de la institución'],
    'secciones.color.descripcion' => ['secciones.color.descripcion', 'El color con el que se distingue a esta institución. Se exige contraste AA con texto blanco.'],
    'campos.color_primario' => ['campos.color_primario', 'Color primario'],
    'avisos.guardado' => ['avisos.guardado', 'Perfil guardado'],
    'paises.CL' => ['paises.CL', 'Chile'],
    'paises.US' => ['paises.US', 'Estados Unidos'],
    'paises.BR' => ['paises.BR', 'Brasil'],
    'paises.DE' => ['paises.DE', 'Alemania'],
    'paises.FR' => ['paises.FR', 'Francia'],
    'paises.ES' => ['paises.ES', 'España'],
    'secciones.variante_oscura' => ['secciones.variante_oscura', 'Variante para el tema oscuro'],
    'acciones.guardar' => ['acciones.guardar', 'Guardar perfil'],
    'avisos.cambios_al_guardar' => ['avisos.cambios_al_guardar', 'Los cambios se aplican al guardar.'],
    'avisos.contraste_oscuro' => ['avisos.contraste_oscuro', 'Con texto blanco encima, este color cumple el contraste AA:'],
]);
```
El caso «la marca del panel…» del mismo archivo llama a `getBrandName()`, que consulta la base: en local se filtra.

**Verificación:**
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r6 4 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r6-t4 -- ./vendor/bin/pest tests/Feature/I18n/CadenasDelEscritorioTest.php --filter="no tienen texto en duro|perfil de la instituci|logo del perfil en espa" --colors=never'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r6 4 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r6-t4 -- ./vendor/bin/pest tests/Feature/I18n/CadenasDelEscritorioTest.php --filter="no tienen texto en duro|perfil de la instituci|logo del perfil en espa" --colors=never --log-junit "$HOME/.cache/r6-t4.xml" && php -r "\$x=simplexml_load_file(getenv(\"HOME\").\"/.cache/r6-t4.xml\"); \$t=\$x->testsuite; exit(((int)\$t[\"tests\"]===43 && (int)\$t[\"failures\"]===0 && (int)\$t[\"errors\"]===0 && (int)(\$t[\"skipped\"] ?? 0)===0) ? 0 : 1);" && diff <(php -r "\$a=require \"lang/es/perfil.php\"; \$f=function(\$x,\$p=\"\")use(&\$f){foreach(\$x as \$k=>\$v){is_array(\$v)?\$f(\$v,\"\$p\$k.\"):print(\"\$p\$k\n\");}}; \$f(\$a);" | sort) <(php -r "\$a=require \"lang/en/perfil.php\"; \$f=function(\$x,\$p=\"\")use(&\$f){foreach(\$x as \$k=>\$v){is_array(\$v)?\$f(\$v,\"\$p\$k.\"):print(\"\$p\$k\n\");}}; \$f(\$a);" | sort) && diff <(php -r "\$a=require \"lang/es/perfil.php\"; \$f=function(\$x,\$p=\"\")use(&\$f){foreach(\$x as \$k=>\$v){is_array(\$v)?\$f(\$v,\"\$p\$k.\"):print(\"\$p\$k\n\");}}; \$f(\$a);" | sort) <(php -r "\$a=require \"lang/pt_BR/perfil.php\"; \$f=function(\$x,\$p=\"\")use(&\$f){foreach(\$x as \$k=>\$v){is_array(\$v)?\$f(\$v,\"\$p\$k.\"):print(\"\$p\$k\n\");}}; \$f(\$a);" | sort) && XDEBUG_MODE=off ~/bin/carga-segura mejoras-r6-stan -- ./vendor/bin/phpstan analyse --no-progress --memory-limit=1G app/Filament/Pages/PerfilDeInstitucion.php && XDEBUG_MODE=off ~/bin/carga-segura mejoras-r6-paridad -- ./vendor/bin/pest tests/Feature/I18n/ParidadDeCatalogosTest.php --colors=never'
```
(Corrieron exactamente 43 tests —el escáner, los 3 casos de navegación y los 39 del catálogo—, según el JUnit (`tests=43`, `failures=0`, `errors=0`,
`skipped=0`); los tres catálogos tienen las mismas claves; PHPStan nivel 8 sobre la página.)
En el rojo, `reporte.md` debe mostrar que corrieron esos 43 tests y al menos uno falló (no «No tests found»).
**Commit:** `fix(i18n): la página del perfil de la institución sale del catálogo en los tres idiomas`
(rutas: la página, la vista, los 3 `lang/*/perfil.php` y `tests/Feature/I18n/CadenasDelEscritorioTest.php`).

## Tarea final

Constructor (local):
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r6 final 'F=$(git diff --name-only --diff-filter=d 97c5ad7891c62d27b219779db7977b95b6c9f5dd HEAD -- "*.php" | grep -v "\.blade\.php$"); XDEBUG_MODE=off ~/bin/carga-segura mejoras-r6-pint -- ./vendor/bin/pint --test $F'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r6 final 'red-team-fuzzer --base 97c5ad7891c62d27b219779db7977b95b6c9f5dd . && universal-pattern-detector --with-semgrep --base 97c5ad7891c62d27b219779db7977b95b6c9f5dd . 2>&1 | tee -a .superpowers/minimax/mejora-primer-uso-r6/reporte.md; exit ${PIPESTATUS[0]}'
```
Las dos herramientas aceptan `--base` (comprobado con `--help` por el arquitecto: `[--base BASE]`). El detector
excluye `tests/`; en `reporte.md` debe constar que analizó más de 0 archivos (aquí cambian `PerfilDeInstitucion.php` y dos
vistas); si dice 0, anotarlo y no contarlo como evidencia.
Si Pint falla: `./vendor/bin/pint $F` (mismo `$F`, sin vistas Blade), `commit --only -m "style: formato de Pint en r6" -- <archivos>` y repetir.
Arquitecto (tras el push): `env -C <repo> bash $S/verificar.sh mejora-primer-uso-r6 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`.
Criterio: todos con salida 0. El verde de las Tareas 2 y 3 es **exclusivamente** el de `ci-github.sh`: en ese run pasan
`EsquemaDiagramaTest`, `CadenasDeAccesoYCorreosTest`, `CadenasDelEscritorioTest`, `CadenasDelSitioTest`,
`ConfiguracionRegionalTest`, `UltimoUsoDelTokenTest`, `PhpstanSinSilenciosNuevosTest` y `ParidadDeCatalogosTest`.

## Publicación (arquitecto, tras APROBADO)

Push (fast-forward), CI verde. Merge autorizado por César (10-dic) cuando el coordinador dé turno (#272/#273 o 40 min):
integrar develop si se movió, y con `<sha>` = HEAD empujado:
`test "$(gh api repos/Hefesto-spa/hefesto-scaffold/compare/develop...<sha> --jq .behind_by)" = 0 && gh pr ready 208 -R Hefesto-spa/hefesto-scaffold && gh pr merge 208 -R Hefesto-spa/hefesto-scaffold --merge --match-head-commit <sha>`.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (`sellar-mpu-r6-1..5.log`). Las seis objeciones de la 5.ª son de verificación y forma
(`travel` dentro de cada test y comentario comprobados, paridad de catálogos en local, filtro ASCII, guarda de `RutValido`
en el scaffold, numeración) y quedaron aplicadas; ninguna deja un test imposible o trivial. Se sella con
`ARQ_CRITICA_PLAN=0`.

## Fuera de alcance

- Cambiar `EnsureVpnOrTunnelAccess.php`, `phpstan.neon`, `EscanerDeCadenas` o `generador/`.
- Traducir otras páginas que el escáner no reporta.
- Fallos de CI distintos de los 7: `bloqueo.md`, nuevo rN.
- Push, PR, merge (arquitecto), Docker, `composer update`.

PLAN_LISTO
