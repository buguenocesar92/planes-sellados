# Plan ley-19628 — scaffold-laravel-filament-pwa: el pie del sitio no da la Ley 21.719 por vigente

Orden de César (1-dic-2026): «no sacarlo, sino que ya estamos preparados para eso, y solo cambiar a la
nueva fecha». La Ley 21.855 (Diario Oficial del 23-nov-2026) fija la entrada en vigencia de la Ley 21.719
el 15 de octubre de 2027. Hasta esa fecha rige la Ley 19.628. Solo cambia texto; nada de lógica, controles
ni diseño. Este repo genera los sistemas municipales: lo que diga el pie lo heredan todos los que nazcan.

## Diagnóstico

Barrido sobre `origin/develop` (`d6e1507`) con
`git grep -nE '21[.]?719|19[.]?628|1 de diciembre de 2026|1-dic-2026|2026-12-01|diciembre de 2026|vigen|en vigor|ya rige|cumple (con )?(la )?ley'`
(162 coincidencias, revisadas a mano). Casi todas citan la Ley 21.719 como fuente de una regla
(minimización, trazabilidad, retención) en PHPDoc, comentarios y tests, sin fecha ni vigencia: quedan como
están. Las «2026-12-01» son fechas de PR y «vigente» se usa para códigos MFA, avisos y puertos. Las plantillas
de `presets/` no llevan texto legal con fecha.

Lo único de cara al vecino que da la 21.719 por aplicada hoy:

- `resources/views/components/sitio/pie.blade.php:25` (pie de la portada pública de todo sistema generado):
  `<p>Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el trámite que los pide.</p>`

Test que lo fija: `tests/Feature/Sitio/PortadaTest.php:182-193` asserta `toContain('Ley 21.719')`, que
sigue valiendo con el texto nuevo. El test de aceptación nuevo ya está commiteado por el arquitecto en
`5af3e52` (`tests/Feature/Sitio/PortadaTest.php`, test «el pie no da la Ley 21.719 por vigente…»): **no se
modifica**.

Históricos que NO se tocan (specs y planes fechados): `docs/superpowers/specs/2026-10-03-scaffold-kraftdo-limpio-design.md:194,202`
y `docs/superpowers/plans/2026-10-03-scaffold-kraftdo-limpio.md:1015,1050` (aviso «SIN MÓDULO ARCOP … desde
el 1-dic-2026» que nunca llegó al código: `git grep 'SIN MÓDULO ARCOP'` solo aparece en `docs/superpowers/`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es el cambio de una frase en una vista Blade y una entrada de CHANGELOG.

## Tarea 1 — Pie del sitio: hoy rige la 19.628, preparados para la 21.719

Archivo: `resources/views/components/sitio/pie.blade.php`. Reemplazar EXACTAMENTE la línea 25:

```
            <p>Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el trámite que los pide.</p>
```

por (misma indentación de 12 espacios, una sola línea, texto exacto):

```
            <p>Los datos personales que se entregan en este sistema se tratan según la Ley 19.628, solo para el trámite que los pide. Estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.</p>
```

Prohibido escribir «cumple», «cumplimos» o «ya rige» referidos a la Ley 21.719. Ningún otro cambio en el archivo.

Test de aceptación (ya commiteado en `5af3e52`, no se edita):

```php
it('el pie no da la Ley 21.719 por vigente: hoy rige la 19.628 y la 21.719 entra en vigencia el 15 de octubre de 2027', function () {
    $html = $this->get('/')->getContent();

    expect($html)->toContain('se tratan según la Ley 19.628')
        ->and($html)->toContain('Estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.')
        ->and($html)->not->toContain('se tratan según la Ley 21.719');
});
```

Verificación (regla de César del 2-dic: en el Xeon nada de Docker ni suites; el constructor NO usa Docker. El
test de aceptación de arriba lo corre el CI del PR; localmente se verifica el texto):

```
bash $S/verificar.sh ley-19628 1 --rojo "! git grep -n 'se tratan según la Ley 21.719' -- resources/views/components/sitio/pie.blade.php"   # antes del cambio (ya corrido por el arquitecto)
bash $S/verificar.sh ley-19628 1 "! git grep -nE 'se tratan según la Ley 21[.]719|cumple (con )?la Ley 21[.]719|cumplimos|ya rige' -- resources/views && git grep -n 'se tratan según la Ley 19.628, solo para el trámite que los pide. Estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.</p>' -- resources/views/components/sitio/pie.blade.php"
```

Salida esperada: el primero ya quedó registrado como rojo correcto; el segundo, `exit=0` con la línea 25 encontrada.

Commit: `git commit --only -m "<mensaje en español con el porqué>" -- resources/views/components/sitio/pie.blade.php`
(sin atribución a IA).

## Tarea 2 — CHANGELOG

Archivo: `CHANGELOG.md`. Bajo `## Sin publicar`, inmediatamente ANTES de la línea `### Seguridad y privacidad (2026-12-01)`
(línea 17), insertar exactamente este bloque seguido de una línea en blanco:

```
### Textos legales (2026-12-01)

- **El pie del sitio ya no da la Ley 21.719 por vigente** (`resources/views/components/sitio/pie.blade.php`,
  `tests/Feature/Sitio/PortadaTest.php`). La Ley 21.855 (Diario Oficial del 23-nov-2026) dejó su entrada en
  vigencia para el 15 de octubre de 2027; hasta entonces rige la Ley 19.628. El pie dice ahora que los datos se
  tratan según la Ley 19.628 y que estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre
  de 2027. Los sistemas ya generados tienen la frase vieja en su propio pie.
```

Verificación:

```
bash $S/verificar.sh ley-19628 2 "git grep -n '^### Textos legales (2026-12-01)$' -- CHANGELOG.md && git grep -n 'El pie del sitio ya no da la Ley 21.719 por vigente' -- CHANGELOG.md"
```

Commit: `git commit --only -m "<mensaje en español>" -- CHANGELOG.md`.

## Verificación final

Local, liviano (sin Docker, sin suite, sin PHPStan local: el CI del PR los corre):

```
bash $S/verificar.sh ley-19628 final "git diff --name-only d6e1507..HEAD | sort | tr '\n' ' ' | grep -qx 'CHANGELOG.md resources/views/components/sitio/pie.blade.php tests/Feature/Sitio/PortadaTest.php '"
```

La evidencia de suite, PHPStan y escáneres la deja el arquitecto después de construir: push de la rama, PR a
`develop` en `Graneros-Municipalidad/scaffold-laravel-filament-pwa` y
`bash $S/verificar.sh ley-19628 final 'gh pr checks <N> --watch --fail-fast -R Graneros-Municipalidad/scaffold-laravel-filament-pwa'`
(todo pass/skipping, headRefOid = HEAD). El constructor no hace push ni PR.

Criterios de aceptación:
- Solo cambian `resources/views/components/sitio/pie.blade.php` y `CHANGELOG.md` (más el test ya commiteado).
- CI del PR en verde estricto.

## Fuera de alcance

- `~/.claude`, el arnés de la skill, `verificar.sh`, `CARGA_MAX_*`, `.env`, `vendor/`.
- Docker, `tools/dev/test-aislado.sh`, la suite completa, PHPStan y E2E en el Xeon.
- `verificacion.txt` solo se anexa con `verificar.sh`: nunca se edita ni se escriben marcas a mano.
- Las citas neutras de la Ley 21.719 en código, comentarios, tests y `docs/superpowers/` (históricos incluidos).
- El test de aceptación de `5af3e52`.
- El constructor no hace push, PR ni merge.

PLAN_LISTO
