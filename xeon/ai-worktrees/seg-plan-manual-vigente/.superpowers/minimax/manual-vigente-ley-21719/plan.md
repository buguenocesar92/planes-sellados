## Diagnóstico

- El HEAD está limpio (`b398cc00`, rama `plan/manual-vigente-ley-21719`).
- El literal exacto `se tratan según la Ley 21.719` produce 4 coincidencias, no 38:
  - visible: `resources/views/components/sitio/pie.blade.php:23`;
  - catálogo: `docs/manual/funcional/catalogo-tareas.md:132` y `.json:60`;
  - los otros dos textos públicos usan `de acuerdo con la Ley 21.719`: `resources/views/components/denuncia/marco.blade.php:170` y `resources/js/publico/components/denuncia/Marco.tsx:253`.
- Hay 383 referencias más amplias a `Ley 21.719` en `resources/` y `docs/`; muchas son comentarios, pruebas o documentación histórica. El alcance debe quedar restringido a las superficies indicadas.
- El formulario vigente ya exige únicamente `codigo`:
  - `app/Http/Requests/AgregarDatoDelVecinoRequest.php:52-71`;
  - `app/Http/Controllers/ConsultaDeFolioController.php:70-87,129-132`;
  - `resources/views/consulta/formulario.blade.php:11-27`.
  Folio y RUT se ignoran en `/consultar`; el canje anterior sigue separado en `resources/views/consulta/formulario.blade.php:56-59`.
- `docs/manual/roles/vecino.md:50-56,87-88,248-286` todavía enseña consulta web con folio+RUT. También `:295-299` enseña RUT para agregar un dato, aunque el controlador vigente usa código.
- El catálogo funcional repite el contrato obsoleto:
  - `docs/manual/funcional/catalogo-tareas.md:227-240,244-254`;
  - `docs/manual/funcional/catalogo-tareas.json:265-300`;
  - `docs/manual/funcional/mapa-funcional.md:89,359,442,546-552`;
  - `docs/manual/funcional/mapa-funcional.json:75-76,2942,3299`.
- Los dos documentos legales contienen fechas inválidas:
  - `docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md:204-215`;
  - `docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md:561`.
- El comentario de configuración aún dice `APK 1.3.9 o posterior` en `config/features.php:287`, aunque la guarda vigente exige 1.3.10:
  - `app/Support/Interruptores/InterruptoresAdministrables.php:79-83`;
  - `tests/Feature/Interruptores/AvisoLegalDeLaHuellaTest.php:8-13`.
  La revisión anterior `.superpowers/minimax/r4r5/plan.md:184-205` ya corrigió el aviso público de la guarda; no debe revertirse.
- El catálogo y el mapa funcional declaran como fuente `develop b87002d (2026-09-28)`, pese a que el sistema que debe describirse es el publicado. Esa metadata está en `docs/manual/funcional/catalogo-tareas.json:2-3` y `docs/manual/funcional/mapa-funcional.json:2-8`.

## Patrones de diseño (Refactoring Guru)

**No**. Es una corrección de textos, metadata documental y candados de regresión; no introduce objetos colaborantes, algoritmos intercambiables ni una estructura que justifique un patrón.

## Tarea 1: Vigencia legal en textos públicos y manuales por rol

Archivos a crear/modificar:

- Crear `tests/Feature/Documentacion/Ley21719VigenciaTest.php`.
- Modificar:
  - `resources/views/components/sitio/pie.blade.php`
  - `resources/views/components/denuncia/marco.blade.php`
  - `resources/js/publico/components/denuncia/Marco.tsx`
  - `docs/manual/roles/afectado.md`
  - `docs/manual/roles/administrador.md`
  - `docs/manual/roles/jefatura.md`
  - `docs/manual/roles/operador.md`
  - `docs/manual/roles/patrullero.md`
  - `docs/manual/roles/puesta-en-marcha-telefono.md`
  - `docs/manual/roles/supervisor.md`
  - `docs/manual/roles/telefono-del-patrullero.md`
  - `docs/manual/roles/vecino.md`

Qué cambiar:

- En los tres textos públicos, reemplazar cualquier afirmación de aplicación actual por una fórmula que contenga literalmente:

  `Hoy rige la Ley 19.628. La Ley 21.719 entra en vigencia el 15 de octubre de 2027.`

- En cada manual, añadir esa misma aclaración inmediatamente después del encabezado de privacidad:
  - `afectado.md:107`;
  - `administrador.md:609`;
  - `jefatura.md:569`;
  - `operador.md:789`;
  - `patrullero.md:738`;
  - `puesta-en-marcha-telefono.md:270`;
  - `supervisor.md:397`;
  - `telefono-del-patrullero.md:174`;
  - `vecino.md:628`.
- En el resto de cada manual, no atribuir obligaciones vigentes a la Ley 21.719. Sustituir construcciones como `según la Ley 21.719`, `de acuerdo con la Ley 21.719`, `como exige la Ley 21.719` y `obliga la Ley 21.719` por `según las reglas de privacidad vigentes`, salvo la nota explícita de vigencia.

Test completo, TDD:

```php
<?php

declare(strict_types=1);

it('contextualiza la Ley 21.719 como futura en los textos públicos y manuales por rol', function () {
    $archivos = [
        'resources/views/components/sitio/pie.blade.php',
        'resources/views/components/denuncia/marco.blade.php',
        'resources/js/publico/components/denuncia/Marco.tsx',
        'docs/manual/roles/afectado.md',
        'docs/manual/roles/administrador.md',
        'docs/manual/roles/jefatura.md',
        'docs/manual/roles/operador.md',
        'docs/manual/roles/patrullero.md',
        'docs/manual/roles/puesta-en-marcha-telefono.md',
        'docs/manual/roles/supervisor.md',
        'docs/manual/roles/telefono-del-patrullero.md',
        'docs/manual/roles/vecino.md',
    ];

    $clausula = 'entra en vigencia el 15 de octubre de 2027';
    $aplicacionActual = '/(?:según|de acuerdo con|conforme a|como exige|exige la|obliga|bajo la)\s+la?\s*ley 21\.719/iu';

    foreach ($archivos as $archivo) {
        $ruta = base_path($archivo);

        expect($ruta)->toBeFile();

        $texto = (string) file_get_contents($ruta);
        $normalizado = mb_strtolower($texto);

        if (str_contains($normalizado, 'ley 21.719')) {
            expect(str_contains($normalizado, $clausula))
                ->toBeTrue("{$archivo} menciona Ley 21.719 sin la cláusula de vigencia.");
        }

        expect($texto)
            ->not->toMatch('/se tratan según la Ley 21\.719/iu')
            ->not->toMatch('/de acuerdo con la Ley 21\.719/iu')
            ->not->toMatch($aplicacionActual);
    }
});
```

Verificación exacta:

```bash
set -e
./vendor/bin/pest --compact tests/Feature/Documentacion/Ley21719VigenciaTest.php
! git grep -n -E 'se tratan según la Ley 21\.719|de acuerdo con la Ley 21\.719' -- resources/views/components/sitio/pie.blade.php resources/views/components/denuncia/marco.blade.php resources/js/publico/components/denuncia/Marco.tsx docs/manual/roles
```

Salida esperada: `1 passed`; el segundo comando no imprime nada y termina con código 0.

Criterios de aceptación:

- Ninguno de los tres textos públicos afirma que la Ley 21.719 ya rige.
- Los nueve manuales contienen la fecha exacta `15 de octubre de 2027`.
- Ningún manual atribuye una obligación vigente a la Ley 21.719.
- No se modifican rutas, controladores, validaciones ni comportamiento.

## Tarea 2: Corrección legal de documentos internos y catálogo funcional

Archivos a modificar:

- `docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md`
- `docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md`
- `docs/manual/funcional/catalogo-tareas.md`
- `docs/manual/funcional/catalogo-tareas.json`
- `docs/manual/funcional/mapa-funcional.md`
- `docs/manual/funcional/mapa-funcional.json`

Qué cambiar:

- En `marco-legal-grabacion-audio.md:204-215`, reemplazar el bloque de vigencia por una afirmación equivalente a:

  `La Ley N° 21.719 se publicó el 13 de diciembre de 2024. La Ley N° 21.855, publicada en el Diario Oficial el 23 de noviembre de 2026, dispone que la Ley 21.719 entra en vigencia el 15 de octubre de 2027. Hasta esa fecha rige la Ley 19.628.`

- Eliminar del bloque las referencias a `1 de diciembre de 2026`, `1 de diciembre de 2027` y “prórroga en discusión”.
- En `mdm-isla-rootless-design.md:561`, sustituir el título por uno que incluya `entra en vigencia el 15 de octubre de 2027` y `Ley 21.855`.
- En los cuatro archivos funcionales, toda mención normativa debe distinguir régimen actual y futuro. Para cada texto que hoy diga `(Ley 21.719)`, usar:

  `(hoy rige la Ley 19.628; la Ley 21.719 entra en vigencia el 15 de octubre de 2027 por la Ley 21.855, D.O. 23-nov-2026)`

  No alterar las reglas funcionales descritas.
- Cambiar la metadata de fuente del catálogo y mapa para que diga producción/release `v1.3.12`, con corte `2026-12-05`, en vez de `develop b87002d (2026-09-28)`.

Test completo, TDD:

```php
<?php

declare(strict_types=1);

it('no conserva fechas derogadas y contextualiza la ley futura en la documentación funcional', function () {
    $archivos = [
        'docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md',
        'docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md',
        'docs/manual/funcional/catalogo-tareas.md',
        'docs/manual/funcional/catalogo-tareas.json',
        'docs/manual/funcional/mapa-funcional.md',
        'docs/manual/funcional/mapa-funcional.json',
    ];

    foreach ($archivos as $archivo) {
        $ruta = base_path($archivo);
        expect($ruta)->toBeFile();

        $texto = (string) file_get_contents($ruta);

        expect($texto)
            ->not->toMatch('/1 de diciembre de 2026|1 de diciembre de 2027|1-dic-2026/iu');

        if (str_contains($texto, 'Ley 21.719')) {
            expect($texto)
                ->toContain('entra en vigencia el 15 de octubre de 2027')
                ->toContain('Ley 21.855');
        }
    }
});

it('mantiene válidos los dos catálogos JSON', function () {
    foreach ([
        'docs/manual/funcional/catalogo-tareas.json',
        'docs/manual/funcional/mapa-funcional.json',
    ] as $archivo) {
        json_decode(
            (string) file_get_contents(base_path($archivo)),
            true,
            512,
            JSON_THROW_ON_ERROR
        );

        expect(json_last_error())->toBe(JSON_ERROR_NONE);
    }
});
```

Verificación exacta:

```bash
set -e
./vendor/bin/pest --compact tests/Feature/Documentacion/MarcoLegalYCatalogoVigentesTest.php
php -r 'foreach (["docs/manual/funcional/catalogo-tareas.json","docs/manual/funcional/mapa-funcional.json"] as $f) { json_decode(file_get_contents($f), true, 512, JSON_THROW_ON_ERROR); } echo "JSON_OK\n";'
! git grep -n -E '1 de diciembre de 2026|1 de diciembre de 2027|1-dic-2026' -- docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md
```

Salida esperada: `2 passed`, luego `JSON_OK`, sin coincidencias de fechas antiguas.

Criterios de aceptación:

- Ambos documentos internos citan Ley 21.855 y D.O. 23-nov-2026.
- Ninguno conserva las fechas derogadas.
- Los cuatro archivos funcionales siguen siendo JSON/Markdown válidos.
- La metadata documental deja de presentar `develop b87002d` como fuente vigente.

## Tarea 3: Manualizar la consulta real por código de seguimiento

Archivos a modificar:

- `docs/manual/roles/vecino.md`
- `docs/manual/funcional/catalogo-tareas.md`
- `docs/manual/funcional/catalogo-tareas.json`
- `docs/manual/funcional/mapa-funcional.md`
- `docs/manual/funcional/mapa-funcional.json`
- `docs/manual/capturas.manifiesto.json` no se modifica; solo se actualiza el texto alternativo dentro del Markdown cuando corresponda.

Qué cambiar:

- `docs/manual/roles/vecino.md:50-56`:
  - el sitio web consulta con código de seguimiento;
  - folio+RUT queda descrito únicamente para `Vincular un aviso` en la PWA y para recuperar códigos antiguos.
- `docs/manual/roles/vecino.md:235-286`:
  - renombrar `2.6` a `Consultar en qué va tu aviso (código de seguimiento)`;
  - en `2.5`, explicar que el folio identifica el aviso, pero la llave de consulta es el código;
  - pasos: escribir `Código de seguimiento`, no folio ni RUT;
  - error: `No encontramos un aviso con ese código. Revisa que esté bien escrito.`;
  - conservar el enlace/QR y los códigos antiguos de 10 caracteres;
  - actualizar el texto alternativo de la captura para no enseñar folio+RUT, sin regenerar la imagen.
- `docs/manual/roles/vecino.md:288-301`:
  - `Agregar un dato` debe reutilizar el código de seguimiento, no pedir RUT.
- En `catalogo-tareas.*`, actualizar `PUB-06` y `PUB-07`. No tocar `VEC-02`, porque la PWA sí usa folio+RUT.
- En `mapa-funcional.*`, actualizar únicamente la superficie `pub-consultar` y el recorrido `F10`; conservar folio+RUT en `vec-vincular`.

Test completo, TDD:

```php
<?php

declare(strict_types=1);

it('describe la consulta web y agregar dato con el código vigente', function () {
    $vecino = (string) file_get_contents(base_path('docs/manual/roles/vecino.md'));

    preg_match('/### 2\.6 .*?(?=\n### 2\.7)/s', $vecino, $coincidencia);
    $seccionConsulta = $coincidencia[0] ?? '';

    expect($seccionConsulta)
        ->toContain('código de seguimiento')
        ->not->toContain('folio + RUT')
        ->not->toContain('«Folio» y «Tu RUT»')
        ->not->toContain('folio y el RUT estén bien escritos');

    preg_match('/### 2\.7 .*?(?=\n### 2\.8)/s', $vecino, $coincidencia);
    $seccionDato = $coincidencia[0] ?? '';

    expect($seccionDato)
        ->toContain('código de seguimiento')
        ->not->toContain('Tu RUT, para confirmar que eres tú');

    foreach ([
        'docs/manual/funcional/catalogo-tareas.md',
        'docs/manual/funcional/catalogo-tareas.json',
        'docs/manual/funcional/mapa-funcional.md',
        'docs/manual/funcional/mapa-funcional.json',
    ] as $archivo) {
        $texto = (string) file_get_contents(base_path($archivo));

        expect($texto)
            ->not->toContain('Folio + RUT -> «Consultar»')
            ->not->toContain('Consulta con folio y RUT')
            ->not->toContain('Consultar en qué va el aviso (folio + RUT)');
    }

    expect($vecino)
        ->toContain('### 2.10 Vincular un aviso con folio y RUT');
});

it('mantiene separado el canje de avisos antiguos', function () {
    $formulario = (string) file_get_contents(base_path('resources/views/consulta/formulario.blade.php'));

    expect($formulario)
        ->toContain('Recupéralo con tu RUT y el folio de tu aviso')
        ->toContain('código de seguimiento');
});
```

Verificación exacta:

```bash
set -e
./vendor/bin/pest --compact tests/Feature/Documentacion/ConsultaDocumentadaComoCodigoTest.php tests/Feature/Publico/TextosDeLaConsultaTest.php
php -r 'foreach (["docs/manual/funcional/catalogo-tareas.json","docs/manual/funcional/mapa-funcional.json"] as $f) { json_decode(file_get_contents($f), true, 512, JSON_THROW_ON_ERROR); } echo "JSON_OK\n";'
```

Salida esperada: `3 passed` y `JSON_OK`.

Criterios de aceptación:

- La consulta web documentada coincide con `ConsultaDeFolioController::consultar()`.
- Ninguna sección web `PUB-06`, `F10` o `2.6` pide folio+RUT.
- La PWA `VEC-02` continúa documentando folio+RUT.
- El canje para denuncias antiguas sigue documentado aparte.
- No se cambia ningún contrato HTTP ni código de producción.

## Tarea 4: Versiones de la app, CHANGELOG e informe operativo

Archivos a modificar:

- `config/features.php`
- `docs/manual/roles/puesta-en-marcha-telefono.md`
- `docs/manual/roles/telefono-del-patrullero.md`
- `CHANGELOG.md`
- `/home/cesar/Dev/reports/muni/seguridad-pendientes-20261130.md`

El informe externo no fue leído porque la instrucción limita la investigación al repo. La ruta está identificada en `docs/PENDIENTE.md:25`.

Qué cambiar:

- `config/features.php:287`: cambiar exactamente `APK 1.3.9 o posterior` por `APK 1.3.10 o posterior`.
- En los manuales de instalación/uso:
  - declarar la release vigente como `1.3.12`;
  - declarar que la huella con geocerca requiere `1.3.10 o posterior`;
  - no imprimir ni añadir ninguna huella SHA-256 real.
- En `CHANGELOG.md`, bajo `## [Sin publicar]`, añadir una entrada que documente:
  - consulta web por código;
  - vigencia futura de Ley 21.719;
  - release vigente `1.3.12`;
  - requisito mínimo de huella `1.3.10`.
  No reescribir entradas históricas de 1.3.11 ni 1.3.9.
- En el informe externo, añadir una nota fechada que refleje el estado vigente y cite los archivos corregidos. No borrar el corte histórico de 2026-11-30.

Test completo, TDD:

```php
<?php

declare(strict_types=1);

it('no deja versiones operativas obsoletas en los textos vigentes', function () {
    $features = (string) file_get_contents(base_path('config/features.php'));
    $puestaEnMarcha = (string) file_get_contents(base_path('docs/manual/roles/puesta-en-marcha-telefono.md'));
    $telefono = (string) file_get_contents(base_path('docs/manual/roles/telefono-del-patrullero.md'));
    $changelog = (string) file_get_contents(base_path('CHANGELOG.md'));

    expect($features)
        ->toContain('APK 1.3.10 o posterior')
        ->not->toContain('APK 1.3.9 o posterior');

    expect($puestaEnMarcha)
        ->toContain('1.3.12')
        ->toContain('1.3.10 o posterior')
        ->not->toContain('1.3.11');

    expect($telefono)
        ->toContain('1.3.12')
        ->toContain('1.3.10 o posterior')
        ->not->toContain('1.3.11');

    $sinPublicar = substr($changelog, (int) strpos($changelog, '## [Sin publicar]'), 7000);

    expect($sinPublicar)
        ->toContain('1.3.12')
        ->toContain('1.3.10')
        ->toContain('15 de octubre de 2027');
});
```

Verificación exacta:

```bash
set -e
./vendor/bin/pest --compact tests/Feature/Documentacion/VersionesVigentesTest.php
! git grep -n 'APK 1.3.9 o posterior' -- config/features.php docs/manual/roles
test -f /home/cesar/Dev/reports/muni/seguridad-pendientes-20261130.md
rg -n '15 de octubre de 2027|Ley 21\.855|1\.3\.12|1\.3\.10' /home/cesar/Dev/reports/muni/seguridad-pendientes-20261130.md
```

Salida esperada: `1 passed`; ninguna coincidencia de `APK 1.3.9 o posterior`; el último comando muestra la nota nueva del informe.

Criterios de aceptación:

- Ningún texto operativo vigente pide 1.3.9 para huella/geocerca.
- Los manuales de instalación identifican `1.3.12` como release vigente.
- Las referencias históricas del CHANGELOG no se falsean.
- El informe externo queda actualizado sin incluir secretos ni huellas reales.
- El diff total permanece bajo 20 KB:

```bash
test "$(git diff --no-ext-diff --unified=0 | wc -c)" -lt 20000
```

## Fuera de alcance

- Cambios de comportamiento en `ConsultaDeFolioController`, requests, rutas, formularios o validaciones.
- `config/privacidad.php` y el texto borrador `avisoAlInformante`.
- Tomar las 117 capturas nuevas, modificar imágenes existentes, regenerar PDFs o ejecutar `e2e/build-manual.mjs`.
- Modificar `docs/manual/capturas.manifiesto.json`, `docs/manual/guion-tutorial.md` y guías reemplazadas fuera de los nueve manuales por rol.
- Reescribir entradas históricas del CHANGELOG, commits, tags o metadata de releases anteriores.
- Leer archivos de credenciales, `.env`, llaves, certificados, `auth.json`, archivos SOPS o cualquier valor secreto.
- Cambiar la Ley 21.719 en código, pruebas funcionales o comentarios técnicos que no pertenezcan a los textos explícitamente incluidos en las tareas.

PLAN_LISTO
## Diagnóstico

- El HEAD está limpio (`b398cc00`, rama `plan/manual-vigente-ley-21719`).
- El literal exacto `se tratan según la Ley 21.719` produce 4 coincidencias, no 38:
  - visible: `resources/views/components/sitio/pie.blade.php:23`;
  - catálogo: `docs/manual/funcional/catalogo-tareas.md:132` y `.json:60`;
  - los otros dos textos públicos usan `de acuerdo con la Ley 21.719`: `resources/views/components/denuncia/marco.blade.php:170` y `resources/js/publico/components/denuncia/Marco.tsx:253`.
- Hay 383 referencias más amplias a `Ley 21.719` en `resources/` y `docs/`; muchas son comentarios, pruebas o documentación histórica. El alcance debe quedar restringido a las superficies indicadas.
- El formulario vigente ya exige únicamente `codigo`:
  - `app/Http/Requests/AgregarDatoDelVecinoRequest.php:52-71`;
  - `app/Http/Controllers/ConsultaDeFolioController.php:70-87,129-132`;
  - `resources/views/consulta/formulario.blade.php:11-27`.
  Folio y RUT se ignoran en `/consultar`; el canje anterior sigue separado en `resources/views/consulta/formulario.blade.php:56-59`.
- `docs/manual/roles/vecino.md:50-56,87-88,248-286` todavía enseña consulta web con folio+RUT. También `:295-299` enseña RUT para agregar un dato, aunque el controlador vigente usa código.
- El catálogo funcional repite el contrato obsoleto:
  - `docs/manual/funcional/catalogo-tareas.md:227-240,244-254`;
  - `docs/manual/funcional/catalogo-tareas.json:265-300`;
  - `docs/manual/funcional/mapa-funcional.md:89,359,442,546-552`;
  - `docs/manual/funcional/mapa-funcional.json:75-76,2942,3299`.
- Los dos documentos legales contienen fechas inválidas:
  - `docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md:204-215`;
  - `docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md:561`.
- El comentario de configuración aún dice `APK 1.3.9 o posterior` en `config/features.php:287`, aunque la guarda vigente exige 1.3.10:
  - `app/Support/Interruptores/InterruptoresAdministrables.php:79-83`;
  - `tests/Feature/Interruptores/AvisoLegalDeLaHuellaTest.php:8-13`.
  La revisión anterior `.superpowers/minimax/r4r5/plan.md:184-205` ya corrigió el aviso público de la guarda; no debe revertirse.
- El catálogo y el mapa funcional declaran como fuente `develop b87002d (2026-09-28)`, pese a que el sistema que debe describirse es el publicado. Esa metadata está en `docs/manual/funcional/catalogo-tareas.json:2-3` y `docs/manual/funcional/mapa-funcional.json:2-8`.

## Patrones de diseño (Refactoring Guru)

**No**. Es una corrección de textos, metadata documental y candados de regresión; no introduce objetos colaborantes, algoritmos intercambiables ni una estructura que justifique un patrón.

## Tarea 1: Vigencia legal en textos públicos y manuales por rol

Archivos a crear/modificar:

- Crear `tests/Feature/Documentacion/Ley21719VigenciaTest.php`.
- Modificar:
  - `resources/views/components/sitio/pie.blade.php`
  - `resources/views/components/denuncia/marco.blade.php`
  - `resources/js/publico/components/denuncia/Marco.tsx`
  - `docs/manual/roles/afectado.md`
  - `docs/manual/roles/administrador.md`
  - `docs/manual/roles/jefatura.md`
  - `docs/manual/roles/operador.md`
  - `docs/manual/roles/patrullero.md`
  - `docs/manual/roles/puesta-en-marcha-telefono.md`
  - `docs/manual/roles/supervisor.md`
  - `docs/manual/roles/telefono-del-patrullero.md`
  - `docs/manual/roles/vecino.md`

Qué cambiar:

- En los tres textos públicos, reemplazar cualquier afirmación de aplicación actual por una fórmula que contenga literalmente:

  `Hoy rige la Ley 19.628. La Ley 21.719 entra en vigencia el 15 de octubre de 2027.`

- En cada manual, añadir esa misma aclaración inmediatamente después del encabezado de privacidad:
  - `afectado.md:107`;
  - `administrador.md:609`;
  - `jefatura.md:569`;
  - `operador.md:789`;
  - `patrullero.md:738`;
  - `puesta-en-marcha-telefono.md:270`;
  - `supervisor.md:397`;
  - `telefono-del-patrullero.md:174`;
  - `vecino.md:628`.
- En el resto de cada manual, no atribuir obligaciones vigentes a la Ley 21.719. Sustituir construcciones como `según la Ley 21.719`, `de acuerdo con la Ley 21.719`, `como exige la Ley 21.719` y `obliga la Ley 21.719` por `según las reglas de privacidad vigentes`, salvo la nota explícita de vigencia.

Test completo, TDD:

```php
<?php

declare(strict_types=1);

it('contextualiza la Ley 21.719 como futura en los textos públicos y manuales por rol', function () {
    $archivos = [
        'resources/views/components/sitio/pie.blade.php',
        'resources/views/components/denuncia/marco.blade.php',
        'resources/js/publico/components/denuncia/Marco.tsx',
        'docs/manual/roles/afectado.md',
        'docs/manual/roles/administrador.md',
        'docs/manual/roles/jefatura.md',
        'docs/manual/roles/operador.md',
        'docs/manual/roles/patrullero.md',
        'docs/manual/roles/puesta-en-marcha-telefono.md',
        'docs/manual/roles/supervisor.md',
        'docs/manual/roles/telefono-del-patrullero.md',
        'docs/manual/roles/vecino.md',
    ];

    $clausula = 'entra en vigencia el 15 de octubre de 2027';
    $aplicacionActual = '/(?:según|de acuerdo con|conforme a|como exige|exige la|obliga|bajo la)\s+la?\s*ley 21\.719/iu';

    foreach ($archivos as $archivo) {
        $ruta = base_path($archivo);

        expect($ruta)->toBeFile();

        $texto = (string) file_get_contents($ruta);
        $normalizado = mb_strtolower($texto);

        if (str_contains($normalizado, 'ley 21.719')) {
            expect(str_contains($normalizado, $clausula))
                ->toBeTrue("{$archivo} menciona Ley 21.719 sin la cláusula de vigencia.");
        }

        expect($texto)
            ->not->toMatch('/se tratan según la Ley 21\.719/iu')
            ->not->toMatch('/de acuerdo con la Ley 21\.719/iu')
            ->not->toMatch($aplicacionActual);
    }
});
```

Verificación exacta:

```bash
set -e
./vendor/bin/pest --compact tests/Feature/Documentacion/Ley21719VigenciaTest.php
! git grep -n -E 'se tratan según la Ley 21\.719|de acuerdo con la Ley 21\.719' -- resources/views/components/sitio/pie.blade.php resources/views/components/denuncia/marco.blade.php resources/js/publico/components/denuncia/Marco.tsx docs/manual/roles
```

Salida esperada: `1 passed`; el segundo comando no imprime nada y termina con código 0.

Criterios de aceptación:

- Ninguno de los tres textos públicos afirma que la Ley 21.719 ya rige.
- Los nueve manuales contienen la fecha exacta `15 de octubre de 2027`.
- Ningún manual atribuye una obligación vigente a la Ley 21.719.
- No se modifican rutas, controladores, validaciones ni comportamiento.

## Tarea 2: Corrección legal de documentos internos y catálogo funcional

Archivos a modificar:

- `docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md`
- `docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md`
- `docs/manual/funcional/catalogo-tareas.md`
- `docs/manual/funcional/catalogo-tareas.json`
- `docs/manual/funcional/mapa-funcional.md`
- `docs/manual/funcional/mapa-funcional.json`

Qué cambiar:

- En `marco-legal-grabacion-audio.md:204-215`, reemplazar el bloque de vigencia por una afirmación equivalente a:

  `La Ley N° 21.719 se publicó el 13 de diciembre de 2024. La Ley N° 21.855, publicada en el Diario Oficial el 23 de noviembre de 2026, dispone que la Ley 21.719 entra en vigencia el 15 de octubre de 2027. Hasta esa fecha rige la Ley 19.628.`

- Eliminar del bloque las referencias a `1 de diciembre de 2026`, `1 de diciembre de 2027` y “prórroga en discusión”.
- En `mdm-isla-rootless-design.md:561`, sustituir el título por uno que incluya `entra en vigencia el 15 de octubre de 2027` y `Ley 21.855`.
- En los cuatro archivos funcionales, toda mención normativa debe distinguir régimen actual y futuro. Para cada texto que hoy diga `(Ley 21.719)`, usar:

  `(hoy rige la Ley 19.628; la Ley 21.719 entra en vigencia el 15 de octubre de 2027 por la Ley 21.855, D.O. 23-nov-2026)`

  No alterar las reglas funcionales descritas.
- Cambiar la metadata de fuente del catálogo y mapa para que diga producción/release `v1.3.12`, con corte `2026-12-05`, en vez de `develop b87002d (2026-09-28)`.

Test completo, TDD:

```php
<?php

declare(strict_types=1);

it('no conserva fechas derogadas y contextualiza la ley futura en la documentación funcional', function () {
    $archivos = [
        'docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md',
        'docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md',
        'docs/manual/funcional/catalogo-tareas.md',
        'docs/manual/funcional/catalogo-tareas.json',
        'docs/manual/funcional/mapa-funcional.md',
        'docs/manual/funcional/mapa-funcional.json',
    ];

    foreach ($archivos as $archivo) {
        $ruta = base_path($archivo);
        expect($ruta)->toBeFile();

        $texto = (string) file_get_contents($ruta);

        expect($texto)
            ->not->toMatch('/1 de diciembre de 2026|1 de diciembre de 2027|1-dic-2026/iu');

        if (str_contains($texto, 'Ley 21.719')) {
            expect($texto)
                ->toContain('entra en vigencia el 15 de octubre de 2027')
                ->toContain('Ley 21.855');
        }
    }
});

it('mantiene válidos los dos catálogos JSON', function () {
    foreach ([
        'docs/manual/funcional/catalogo-tareas.json',
        'docs/manual/funcional/mapa-funcional.json',
    ] as $archivo) {
        json_decode(
            (string) file_get_contents(base_path($archivo)),
            true,
            512,
            JSON_THROW_ON_ERROR
        );

        expect(json_last_error())->toBe(JSON_ERROR_NONE);
    }
});
```

Verificación exacta:

```bash
set -e
./vendor/bin/pest --compact tests/Feature/Documentacion/MarcoLegalYCatalogoVigentesTest.php
php -r 'foreach (["docs/manual/funcional/catalogo-tareas.json","docs/manual/funcional/mapa-funcional.json"] as $f) { json_decode(file_get_contents($f), true, 512, JSON_THROW_ON_ERROR); } echo "JSON_OK\n";'
! git grep -n -E '1 de diciembre de 2026|1 de diciembre de 2027|1-dic-2026' -- docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md
```

Salida esperada: `2 passed`, luego `JSON_OK`, sin coincidencias de fechas antiguas.

Criterios de aceptación:

- Ambos documentos internos citan Ley 21.855 y D.O. 23-nov-2026.
- Ninguno conserva las fechas derogadas.
- Los cuatro archivos funcionales siguen siendo JSON/Markdown válidos.
- La metadata documental deja de presentar `develop b87002d` como fuente vigente.

## Tarea 3: Manualizar la consulta real por código de seguimiento

Archivos a modificar:

- `docs/manual/roles/vecino.md`
- `docs/manual/funcional/catalogo-tareas.md`
- `docs/manual/funcional/catalogo-tareas.json`
- `docs/manual/funcional/mapa-funcional.md`
- `docs/manual/funcional/mapa-funcional.json`
- `docs/manual/capturas.manifiesto.json` no se modifica; solo se actualiza el texto alternativo dentro del Markdown cuando corresponda.

Qué cambiar:

- `docs/manual/roles/vecino.md:50-56`:
  - el sitio web consulta con código de seguimiento;
  - folio+RUT queda descrito únicamente para `Vincular un aviso` en la PWA y para recuperar códigos antiguos.
- `docs/manual/roles/vecino.md:235-286`:
  - renombrar `2.6` a `Consultar en qué va tu aviso (código de seguimiento)`;
  - en `2.5`, explicar que el folio identifica el aviso, pero la llave de consulta es el código;
  - pasos: escribir `Código de seguimiento`, no folio ni RUT;
  - error: `No encontramos un aviso con ese código. Revisa que esté bien escrito.`;
  - conservar el enlace/QR y los códigos antiguos de 10 caracteres;
  - actualizar el texto alternativo de la captura para no enseñar folio+RUT, sin regenerar la imagen.
- `docs/manual/roles/vecino.md:288-301`:
  - `Agregar un dato` debe reutilizar el código de seguimiento, no pedir RUT.
- En `catalogo-tareas.*`, actualizar `PUB-06` y `PUB-07`. No tocar `VEC-02`, porque la PWA sí usa folio+RUT.
- En `mapa-funcional.*`, actualizar únicamente la superficie `pub-consultar` y el recorrido `F10`; conservar folio+RUT en `vec-vincular`.

Test completo, TDD:

```php
<?php

declare(strict_types=1);

it('describe la consulta web y agregar dato con el código vigente', function () {
    $vecino = (string) file_get_contents(base_path('docs/manual/roles/vecino.md'));

    preg_match('/### 2\.6 .*?(?=\n### 2\.7)/s', $vecino, $coincidencia);
    $seccionConsulta = $coincidencia[0] ?? '';

    expect($seccionConsulta)
        ->toContain('código de seguimiento')
        ->not->toContain('folio + RUT')
        ->not->toContain('«Folio» y «Tu RUT»')
        ->not->toContain('folio y el RUT estén bien escritos');

    preg_match('/### 2\.7 .*?(?=\n### 2\.8)/s', $vecino, $coincidencia);
    $seccionDato = $coincidencia[0] ?? '';

    expect($seccionDato)
        ->toContain('código de seguimiento')
        ->not->toContain('Tu RUT, para confirmar que eres tú');

    foreach ([
        'docs/manual/funcional/catalogo-tareas.md',
        'docs/manual/funcional/catalogo-tareas.json',
        'docs/manual/funcional/mapa-funcional.md',
        'docs/manual/funcional/mapa-funcional.json',
    ] as $archivo) {
        $texto = (string) file_get_contents(base_path($archivo));

        expect($texto)
            ->not->toContain('Folio + RUT -> «Consultar»')
            ->not->toContain('Consulta con folio y RUT')
            ->not->toContain('Consultar en qué va el aviso (folio + RUT)');
    }

    expect($vecino)
        ->toContain('### 2.10 Vincular un aviso con folio y RUT');
});

it('mantiene separado el canje de avisos antiguos', function () {
    $formulario = (string) file_get_contents(base_path('resources/views/consulta/formulario.blade.php'));

    expect($formulario)
        ->toContain('Recupéralo con tu RUT y el folio de tu aviso')
        ->toContain('código de seguimiento');
});
```

Verificación exacta:

```bash
set -e
./vendor/bin/pest --compact tests/Feature/Documentacion/ConsultaDocumentadaComoCodigoTest.php tests/Feature/Publico/TextosDeLaConsultaTest.php
php -r 'foreach (["docs/manual/funcional/catalogo-tareas.json","docs/manual/funcional/mapa-funcional.json"] as $f) { json_decode(file_get_contents($f), true, 512, JSON_THROW_ON_ERROR); } echo "JSON_OK\n";'
```

Salida esperada: `3 passed` y `JSON_OK`.

Criterios de aceptación:

- La consulta web documentada coincide con `ConsultaDeFolioController::consultar()`.
- Ninguna sección web `PUB-06`, `F10` o `2.6` pide folio+RUT.
- La PWA `VEC-02` continúa documentando folio+RUT.
- El canje para denuncias antiguas sigue documentado aparte.
- No se cambia ningún contrato HTTP ni código de producción.

## Tarea 4: Versiones de la app, CHANGELOG e informe operativo

Archivos a modificar:

- `config/features.php`
- `docs/manual/roles/puesta-en-marcha-telefono.md`
- `docs/manual/roles/telefono-del-patrullero.md`
- `CHANGELOG.md`
- `/home/cesar/Dev/reports/muni/seguridad-pendientes-20261130.md`

El informe externo no fue leído porque la instrucción limita la investigación al repo. La ruta está identificada en `docs/PENDIENTE.md:25`.

Qué cambiar:

- `config/features.php:287`: cambiar exactamente `APK 1.3.9 o posterior` por `APK 1.3.10 o posterior`.
- En los manuales de instalación/uso:
  - declarar la release vigente como `1.3.12`;
  - declarar que la huella con geocerca requiere `1.3.10 o posterior`;
  - no imprimir ni añadir ninguna huella SHA-256 real.
- En `CHANGELOG.md`, bajo `## [Sin publicar]`, añadir una entrada que documente:
  - consulta web por código;
  - vigencia futura de Ley 21.719;
  - release vigente `1.3.12`;
  - requisito mínimo de huella `1.3.10`.
  No reescribir entradas históricas de 1.3.11 ni 1.3.9.
- En el informe externo, añadir una nota fechada que refleje el estado vigente y cite los archivos corregidos. No borrar el corte histórico de 2026-11-30.

Test completo, TDD:

```php
<?php

declare(strict_types=1);

it('no deja versiones operativas obsoletas en los textos vigentes', function () {
    $features = (string) file_get_contents(base_path('config/features.php'));
    $puestaEnMarcha = (string) file_get_contents(base_path('docs/manual/roles/puesta-en-marcha-telefono.md'));
    $telefono = (string) file_get_contents(base_path('docs/manual/roles/telefono-del-patrullero.md'));
    $changelog = (string) file_get_contents(base_path('CHANGELOG.md'));

    expect($features)
        ->toContain('APK 1.3.10 o posterior')
        ->not->toContain('APK 1.3.9 o posterior');

    expect($puestaEnMarcha)
        ->toContain('1.3.12')
        ->toContain('1.3.10 o posterior')
        ->not->toContain('1.3.11');

    expect($telefono)
        ->toContain('1.3.12')
        ->toContain('1.3.10 o posterior')
        ->not->toContain('1.3.11');

    $sinPublicar = substr($changelog, (int) strpos($changelog, '## [Sin publicar]'), 7000);

    expect($sinPublicar)
        ->toContain('1.3.12')
        ->toContain('1.3.10')
        ->toContain('15 de octubre de 2027');
});
```

Verificación exacta:

```bash
set -e
./vendor/bin/pest --compact tests/Feature/Documentacion/VersionesVigentesTest.php
! git grep -n 'APK 1.3.9 o posterior' -- config/features.php docs/manual/roles
test -f /home/cesar/Dev/reports/muni/seguridad-pendientes-20261130.md
rg -n '15 de octubre de 2027|Ley 21\.855|1\.3\.12|1\.3\.10' /home/cesar/Dev/reports/muni/seguridad-pendientes-20261130.md
```

Salida esperada: `1 passed`; ninguna coincidencia de `APK 1.3.9 o posterior`; el último comando muestra la nota nueva del informe.

Criterios de aceptación:

- Ningún texto operativo vigente pide 1.3.9 para huella/geocerca.
- Los manuales de instalación identifican `1.3.12` como release vigente.
- Las referencias históricas del CHANGELOG no se falsean.
- El informe externo queda actualizado sin incluir secretos ni huellas reales.
- El diff total permanece bajo 20 KB:

```bash
test "$(git diff --no-ext-diff --unified=0 | wc -c)" -lt 20000
```

## Fuera de alcance

- Cambios de comportamiento en `ConsultaDeFolioController`, requests, rutas, formularios o validaciones.
- `config/privacidad.php` y el texto borrador `avisoAlInformante`.
- Tomar las 117 capturas nuevas, modificar imágenes existentes, regenerar PDFs o ejecutar `e2e/build-manual.mjs`.
- Modificar `docs/manual/capturas.manifiesto.json`, `docs/manual/guion-tutorial.md` y guías reemplazadas fuera de los nueve manuales por rol.
- Reescribir entradas históricas del CHANGELOG, commits, tags o metadata de releases anteriores.
- Leer archivos de credenciales, `.env`, llaves, certificados, `auth.json`, archivos SOPS o cualquier valor secreto.
- Cambiar la Ley 21.719 en código, pruebas funcionales o comentarios técnicos que no pertenezcan a los textos explícitamente incluidos en las tareas.

PLAN_LISTO
