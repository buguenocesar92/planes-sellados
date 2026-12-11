# Plan: endurecer el guardia de vigencia de la Ley 21.719 (textos-21719-guardia)

## Datos de cliente: no

El plan no contiene datos de clientes ni de personas: solo textos de prueba sintéticos y rutas del repo.

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-textos-guardia` · rama
`feature/textos-21719-guardia`, creada el 3-dic desde `origin/develop` (058e5d2). Integración: PR a `develop`,
**merge normal** (no squash), sin borrar la rama. Este `plan.md` no se versiona en el PR.

Origen: la crítica post hoc de Gemini (3-dic) del plan `textos-sin-fecha-21719-r3` (PR #43, ya fusionado) encontró
huecos reales en el guardia `tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php`. No hay texto público incorrecto
hoy (comprobado el 3-dic: en las fuentes públicas, fuera de los borradores del PR #41, toda fecha junto a la 21.719 es
«15 de octubre de 2027» / «October 15, 2027», y no aparece «Agencia»). El carril solo cierra los huecos para que un
texto incorrecto futuro no pase en verde.

Regla de vigencia: la base legal actual es la Ley 19.628; la Ley 21.719 «entra en vigencia el 15 de octubre de 2027»
(Ley 21.855). No se cambia ningún texto público en este carril.

## Reglas de trabajo para quien construye

- Un commit local por tarea, en español, con el porqué y **sin ninguna atribución a IA**. Siempre
  `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`. Nada de push, PR ni merge. Nunca
  `core.hooksPath`, `--no-verify`, `SKIP_PREPUSH_TESTS` ni `SKIP=`.
- No leer `.env`. No tocar nada fuera de este worktree (ni la skill del arquitecto, ni `~/.local/state/`).
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`**: si la cola no
  avanza, espera.
- No cambies dependencias. No cambies textos públicos (`lang/`, `resources/views/`, `config/asistente/faq.yml`).
- Si el guardia endurecido marca un texto público que ya existe en el repo, **no lo corrijas**: escribe `bloqueo.md`
  con el hallazgo literal (archivo:línea y fragmento) y PARA. Lo decide el arquitecto.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Docker permitido

Solo `docker exec` de `~/.local/state/portal-pest/pest.sh` a `hefesto-portal-app-mariadb`, para crear la base de test
del carril y leer su usuario de test. Nada más: sin `run`, `compose`, `network`, `inspect`, `logs` ni `exec` a otros
contenedores, y nunca `docker` invocado por ti directamente. La credencial que lee el guion nunca se imprime ni se
copia a `verificacion.txt`, logs o `reporte.md`.

## Prohibiciones de entorno

- Prohibido `podman`, `nsenter`, `ps`/`/proc` para mirar procesos ajenos, `printenv` de otros procesos, archivos de
  `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET`.
- Prohibido editar a mano `verificacion.txt`; solo lo escribe `verificar.sh`. No se borra ni reescribe ninguna entrada.
- El motor de pruebas es el comando literal de cada `verificar.sh` de este plan. No hay alternativas.

## Régimen del 2-dic (manda sobre cualquier otro comando)

En local solo: tests de **un archivo** por `carga-segura`, el rojo y el verde de cada tarea, y Pint en modo
correctivo sobre los archivos tocados (ver «Verificación final»). Nada de suites por carpeta, suite completa, `phpstan`, `npm`, Playwright ni E2E: lo cubre el CI del PR, que
registra el arquitecto.

Comando de test del carril (literal; se le llama `<PEST>` abajo):

```
~/bin/carga-segura portal-guardia-pest -- ~/.local/state/portal-pest/pest.sh /home/cesar/ai-worktrees/hefesto-portal-textos-guardia sistema_def_guardia_test tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php --exclude-group pendiente-pr41
```

`--exclude-group pendiente-pr41` deja fuera el único test que se salta a propósito mientras el PR #41 siga abierto;
`pest.sh` corre con `--fail-on-incomplete --fail-on-skipped`, así que cualquier otro salto falla. Ninguna línea verde
puede decir «(0 assertions)».

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Cada registro:
`bash $S/verificar.sh textos-21719-guardia <N|final> [--rojo] '<comando literal>'`.

## Diagnóstico

Todo en `tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php` (develop 058e5d2) salvo lo indicado:

1. `patronDeFechaJuntoALa21719()` (`:39-45`) solo mira fechas **después** de `21.719`, no reconoce ISO
   (`2027-01-01`) y usa `[^\n]`, así que un salto de línea en Markdown o Blade lo evade.
2. `hallazgosDeVigenciaDeLa21719()` (`:107-127`) descarta la coincidencia entera si el fragmento **contiene** la fecha
   permitida: `21.719 … 16 de octubre de 2027 … 15 de octubre de 2027` pasa en verde.
3. `patronesQueAfirmanQueLa21719Rige()` (`:21-36`): todos con `[^\n]`; el inglés no cubre «effective from», «in
   effect», «effective as of»; la fecha vieja numérica solo `1-12-2026|2026-12-01` (`:28`), sin `01-12-2026`,
   `1/12/2026`, `01/12/2026`, `01.12.2026` ni «1° de diciembre de 2026»; la Agencia solo junto a ciertos verbos
   (`:29-31`), no «supervisado por la Agencia de Protección de Datos» ni «Data Protection Agency».
4. `fuentesDeTextoPublicoDeLa21719()` (`:64`; raíces y extensiones en `:66-67`) no incluye `resources/asistente` (prompt del asistente,
   `sistema.md`) ni `resources/js` (53 `.tsx`, 18 `.ts`, 10 `.js` de la app React).
5. El test HTTP (`:234`) solo pide `GET /`; nunca `GET /en` (ruta `routes/sitio.php:54-55`, mismo
   `PortadaController`) ni comprueba `sitio.experiencia.privacidad_nota`, que la portada sí pinta
   (`resources/views/sitio/partials/experience.blade.php:69`, incluido en `resources/views/sitio/portada.blade.php:16`).
6. Nada comprueba que la respuesta FAQ `datos-personales` (`config/asistente/faq.yml:41-42`) no la marque
   `App\Asistente\CifrasDePrecio::hay()` (`app/Asistente/CifrasDePrecio.php:83`) como cifra de precio.
7. `borradoresLegalesPendientesDelPr41()` (`:56-62`) decide la exclusión del PR #41 solo por `Agencia` o `1-12-2026`:
   un borrador con `01/12/2026` y sin esos marcadores dejaría de excluirse por la razón equivocada.
8. `App\Support\Legal\VigenciaLeyDatos::parsear()` (`app/Support/Legal/VigenciaLeyDatos.php`, método privado al
   final) acepta `2027-1-5` porque `createFromFormat('!Y-m-d')` admite mes y día de un dígito.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son funciones auxiliares de un test y una validación de formato
  en un método privado; un patrón no agregaría nada.

## Tarea 1: el guardia evalúa cada fecha, en ambos sentidos, en todos los formatos y entre líneas

Archivo: `tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php`.

Criterios (el cómo es del constructor, dentro de este archivo):
- Cada fecha que aparezca a ≤120 caracteres **antes o después** de `21[.,]?719` se evalúa **por separado**: si alguna
  no es `VigenciaLeyDatos::FECHA_21719`, es hallazgo, aunque la fecha correcta también esté cerca. Formatos:
  «15 de octubre de 2027» (con o sin `º`/`°`), «October 15, 2027», `15-10-2027`, `15/10/2027`, `15.10.2027` y ISO
  `2027-10-15` (también con `/`). Para `d/m/aaaa` vale si la lectura día-mes **o** mes-día es la fecha permitida.
  Una fecha que no se pueda interpretar es hallazgo.
- **Excepción (bloqueo 1, 4-dic):** una fecha precedida, a ≤25 caracteres y en la misma frase, por «Diario Oficial»,
  «D.O.», «publicada el» / «publicado el» o «published» es una **fecha de publicación** de una norma, no de vigencia,
  y no se evalúa. Caso real: `resources/legal/borradores/politica-privacidad.md:12` («Ley 21.855, Diario Oficial
  23-11-2026»), texto correcto que no se cambia. Cualquier otra fecha de la misma frase sigue evaluándose.
- En archivos `.md`, `.txt`, `.blade.php`, `.yml`, `.yaml`, `.js`, `.jsx`, `.ts`, `.tsx` y en textos sin extensión
  (los del dataset usan `'x'`), un salto de línea **simple** cuenta como espacio para **todos** los patrones (los de
  verbo y los de fecha); una línea en blanco (dos saltos seguidos, con o sin espacios entre ellos) separa párrafos y
  corta la cercanía. YAML entra aquí porque sus escalares plegados (`>`) parten un mismo texto en varias líneas; JSX y
  TS porque el texto visible de un componente se parte entre líneas. En `.php` que no sea Blade y en `.json` (donde un
  texto no puede llevar un salto de línea crudo) se mantiene la línea como unidad. El número de línea del hallazgo
  sigue siendo el del archivo original.
- Patrones nuevos: «effective from», «effective as of», «effective since», «in effect», «entra/entró en vigencia
  hoy» y «enters/entered into force today» junto a la ley (en ambos sentidos, como «rige»); fecha vieja numérica
  `0?1[-/.]12[-/.]2026` y `2026[-/.]12[-/.]0?1`; «1º/1° de diciembre de 2026»; «Agencia de/para la Protección de
  (los) Datos» y «Data Protection Agency» **en cualquier contexto**. Todos sin distinguir mayúsculas.
- «enters into force» / «entra en vigencia» **sin** fecha y sin «hoy» no es hallazgo: es la forma correcta de
  anunciar la ley.
- Decisión documentada (crítica de Codex, 4-dic): el patrón existente «ya rige / ya está vigente» no exige la 21.719
  cerca y se mantiene así (falla cerrado). Si al sumar fuentes marca un texto de otra ley, va a `bloqueo.md`.
- `borradoresLegalesPendientesDelPr41()` pasa a recibir los textos como parámetros opcionales
  (`?string $politica = null, ?string $terminos = null`; `null` = leer el archivo como hoy) y devuelve `true` si
  alguno contiene `Agencia` o cualquier forma de la fecha vieja que reconoce el guardia (los patrones de fecha vieja
  de esta tarea, en todos sus formatos). Así un borrador del PR #41 con la fecha vieja en otro formato sigue fuera, y
  el borrador corregido entra solo.
- Los casos del dataset actual (`:147-181`) **no cambian** y siguen dando lo mismo. El texto del mensaje de `fail` y
  el test principal (`:129-145`) no cambian.

Test de aceptación: agregar **tal cual** este test al archivo, después del dataset existente:

```php
it('el guardia endurecido evalúa cada fecha, en ambos sentidos, en todos los formatos y entre líneas', function (string $texto, bool $debeMarcar) {
    expect(hallazgosDeVigenciaDeLa21719($texto, 'x') !== [])->toBe($debeMarcar);
})->with([
    'fecha mala antes de la ley' => ['El 16 de octubre de 2027 entra en vigencia la Ley 21.719.', true],
    'fecha mala en inglés antes de la ley' => ['On October 16, 2027 Law 21,719 enters into force.', true],
    'fecha mala ISO' => ['La Ley 21.719 entra en vigencia el 2027-01-01.', true],
    'fecha mala con barras' => ['La Ley 21.719 entra en vigencia el 01/01/2027.', true],
    'fecha mala y la buena en la misma frase' => ['La Ley 21.719 entra en vigencia el 16 de octubre de 2027 (otros dicen 15 de octubre de 2027).', true],
    'fecha vieja 01-12-2026' => ['Vigencia: 01-12-2026.', true],
    'fecha vieja 1/12/2026' => ['Vigencia: 1/12/2026.', true],
    'fecha vieja 01/12/2026' => ['Vigencia: 01/12/2026.', true],
    'fecha vieja 01.12.2026' => ['Vigencia: 01.12.2026.', true],
    'fecha vieja 1° de diciembre' => ['desde el 1° de diciembre de 2026', true],
    'rige tras un salto de línea' => ["La Ley 21.719\nrige desde hoy.", true],
    'rige antes de un salto de línea' => ["Hoy rige\nla Ley 21.719.", true],
    'base legal partida en dos líneas' => ["para gestionar tu cuenta (medidas precontractuales,\nLey 21.719).", true],
    'fecha mala en la línea siguiente' => ["La Ley 21.719 entra en vigencia el\n16 de octubre de 2027.", true],
    'Agencia sin verbo' => ['El tratamiento lo supervisa la Agencia de Protección de Datos Personales.', true],
    'Agencia para la Protección' => ['Consulta a la Agencia para la Protección de los Datos.', true],
    'Data Protection Agency' => ['Processing is overseen by the Data Protection Agency.', true],
    'effective from' => ['Law 21,719 is effective from today.', true],
    'in effect' => ['Law No. 21,719 is in effect.', true],
    'effective as of con la ley al final' => ['Effective as of today: Law 21,719.', true],
    'effective since' => ['Law 21,719 has been effective since 2025.', true],
    'effective from con la ley al final' => ['Effective from today: Law 21,719.', true],
    'in effect con la ley al final' => ['In effect today: Law No. 21,719.', true],
    'entra en vigencia hoy' => ['La Ley 21.719 entra en vigencia hoy.', true],
    'enters into force today' => ['Law 21,719 enters into force today.', true],
    'mayúsculas' => ['LA LEY 21.719 RIGE DESDE HOY.', true],
    'fecha vieja 1º de diciembre' => ['desde el 1º de diciembre de 2026', true],
    'fecha vieja ISO con barras' => ['Vigencia: 2026/12/01.', true],
    'fecha vieja ISO con puntos' => ['Vigencia: 2026.12.01.', true],
    'fecha imposible junto a la ley' => ['La Ley 21.719 entra en vigencia el 31/02/2027.', true],
    'negativo: enters into force sin fecha' => ['Law 21,719 enters into force soon.', false],
    'negativo: entra en vigencia sin fecha' => ['Nos preparamos para cuando la Ley 21.719 entre en vigencia.', false],
    'negativo: fecha verificada con °' => ['La Ley 21.719 entra en vigencia el 15° de octubre de 2027.', false],
    'negativo: fecha verificada con puntos' => ['La Ley 21.719 entra en vigencia el 15.10.2027.', false],
    'negativo: fecha verificada ISO con barras' => ['La Ley 21.719 entra en vigencia el 2027/10/15.', false],
    'negativo: rige en otro párrafo' => ["La Ley 21.719 protege tus datos.\n\nEl reglamento interno rige desde hoy.", false],
    'negativo: fecha verificada antes de la ley' => ['El 15 de octubre de 2027 entra en vigencia la Ley 21.719.', false],
    'negativo: fecha verificada en inglés antes' => ['On October 15, 2027 Law No. 21,719 enters into force.', false],
    'negativo: fecha verificada ISO' => ['La Ley 21.719 entra en vigencia el 2027-10-15.', false],
    'negativo: fecha verificada con barras' => ['La Ley 21.719 entra en vigencia el 15/10/2027.', false],
    'negativo: fecha verificada en formato estadounidense' => ['Law 21,719 enters into force on 10/15/2027.', false],
    'negativo: fecha verificada con º' => ['La Ley 21.719 entra en vigencia el 15º de octubre de 2027.', false],
    'negativo: otra fecha en otro párrafo' => ["La Ley 21.719 da derechos a las personas.\n\nEsta página se revisó el 2 de diciembre de 2026.", false],
    'negativo: entra en vigencia partido en dos líneas' => ["La Ley N° 21.719 entra en vigencia\nel 15 de octubre de 2027.", false],
    'negativo: fecha de publicación en el Diario Oficial' => ['La Ley 21.719 entra en vigencia el 15 de octubre de 2027 (Ley 21.855, Diario Oficial 23-11-2026, BCN idNorma 1230520).', false],
    'negativo: fecha de publicación en inglés' => ['Law 21,719 enters into force on October 15, 2027 (Law 21,855, published November 23, 2026).', false],
    'fecha mala de vigencia junto a una de publicación' => ['La Ley 21.719 (Diario Oficial 23-11-2026) entra en vigencia el 16 de octubre de 2027.', true],
    'negativo: autoridad competente' => ['Puedes reclamar ante la autoridad competente en protección de datos.', false],
]);

it('en un archivo PHP que no es Blade la cercanía no cruza líneas', function () {
    $contenido = "        'a' => 'La Ley N° 21.719 da derechos.',\n        'b' => 'Revisado el 2 de diciembre de 2025.',\n";

    expect(hallazgosDeVigenciaDeLa21719($contenido, 'lang/es/x.php'))->toBe([])
        ->and(hallazgosDeVigenciaDeLa21719($contenido, 'resources/views/x.blade.php'))->not->toBe([]);
});

it('cada extensión usa su unidad de cercanía', function (string $archivo, bool $cruzaLineas) {
    $contenido = "La Ley 21.719\nrige desde hoy.";

    expect(hallazgosDeVigenciaDeLa21719($contenido, $archivo) !== [])->toBe($cruzaLineas);
})->with([
    'md' => ['x.md', true],
    'txt' => ['x.txt', true],
    'blade' => ['x.blade.php', true],
    'yml' => ['x.yml', true],
    'yaml' => ['x.yaml', true],
    'tsx' => ['x.tsx', true],
    'ts' => ['x.ts', true],
    'jsx' => ['x.jsx', true],
    'js' => ['x.js', true],
    'php' => ['lang/es/x.php', false],
    'json' => ['lang/en.json', false],
]);

it('la exclusión del PR #41 reconoce la fecha vieja en cualquier formato y suelta el borrador corregido', function (string $politica, bool $pendiente) {
    expect(borradoresLegalesPendientesDelPr41($politica, 'Términos sin fecha.'))->toBe($pendiente);
})->with([
    'Agencia' => ['Reclama ante la Agencia.', true],
    '1-12-2026' => ['Vigencia: 1-12-2026.', true],
    '01/12/2026' => ['Vigencia: 01/12/2026.', true],
    '1 de diciembre de 2026' => ['Vigencia: 1 de diciembre de 2026.', true],
    'corregido' => ['La Ley 21.719 entra en vigencia el 15 de octubre de 2027.', false],
]);

it('el hallazgo entre líneas conserva el número de línea del archivo', function () {
    $hallazgos = hallazgosDeVigenciaDeLa21719("Título\n\nLa Ley 21.719\nrige desde hoy.", 'x.md');

    expect($hallazgos)->not->toBe([])
        ->and($hallazgos[0])->toStartWith('x.md:3 — ');
});
```

Verificación:
- Rojo (antes del código, tras agregar el test): `bash $S/verificar.sh textos-21719-guardia 1 --rojo '<PEST>'`.
- Verde: `bash $S/verificar.sh textos-21719-guardia 1 '<PEST>'` → 0, sin «(0 assertions)».
- Commit: `git -c core.fsmonitor=false commit --only -m "…" -- tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php`.

## Tarea 2: más fuentes, portada en inglés, nota de privacidad y la FAQ sin cifras de precio

Archivo: `tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php`.

Criterios:
- `fuentesDeTextoPublicoDeLa21719()` suma las raíces `resources/asistente` y `resources/js`, y las extensiones `js`,
  `jsx`, `ts` y `tsx`. Nada más cambia en esa función (la exclusión de los borradores del PR #41 se mantiene).
- El test `la portada y el pie muestran el texto nuevo…` (`:234`) suma solo esta aserción:
  `->and($html)->toContain(e(trans('sitio.experiencia.privacidad_nota', [], 'es')))`.

Test de aceptación: agregar **tal cual**:

```php
it('las fuentes del guardia incluyen el prompt del asistente y todo resources/js', function () {
    $fuentes = fuentesDeTextoPublicoDeLa21719();
    $raiz = str_replace('\\', '/', base_path());
    $esperadas = [];
    $iterador = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(base_path('resources/js'), FilesystemIterator::SKIP_DOTS));
    foreach ($iterador as $archivo) {
        if ($archivo->isFile() && in_array(strtolower($archivo->getExtension()), ['js', 'jsx', 'ts', 'tsx'], true)) {
            $esperadas[] = str_replace('\\', '/', $archivo->getPathname());
        }
    }

    expect($fuentes)->toContain($raiz.'/resources/asistente/sistema.md')
        ->and(count($esperadas))->toBeGreaterThan(50)
        ->and(array_values(array_diff($esperadas, $fuentes)))->toBe([]);
});

it('la portada en inglés muestra los textos nuevos con la fecha verificada y nada de la fecha vieja', function () {
    $html = (string) $this->get('/en')->assertOk()->getContent();

    expect($html)->toContain(e(trans('sitio.arcop.texto', [], 'en')))
        ->and($html)->toContain(e(trans('sitio.pie.ley', [], 'en')))
        ->and($html)->toContain(e(trans('sitio.experiencia.privacidad_nota', [], 'en')))
        ->and($html)->toContain('October 15, 2027')
        ->and($html)->not->toContain('December 1, 2026');
});

it('el texto visible de la portada, en los dos idiomas, pasa el guardia completo', function (string $ruta, string $fecha) {
    $html = (string) $this->get($ruta)->assertOk()->getContent();
    $texto = html_entity_decode(strip_tags($html), ENT_QUOTES | ENT_HTML5, 'UTF-8');

    expect($texto)->toContain($fecha)
        ->and(hallazgosDeVigenciaDeLa21719($texto, 'x'))->toBe([]);
})->with([
    'es' => ['/', '15 de octubre de 2027'],
    'en' => ['/en', 'October 15, 2027'],
]);

it('la respuesta de la FAQ sobre datos personales pasa la validación real del corpus', function () {
    $preguntas = app(App\Asistente\CorpusDelFaq::class)->preguntas();
    $fila = collect($preguntas)->firstWhere('clave', 'datos-personales');

    expect($fila)->not->toBeNull()
        ->and(App\Asistente\CifrasDePrecio::hay((string) $fila['respuesta']))->toBeFalse();
});
```

Verificación:
- Rojo: `bash $S/verificar.sh textos-21719-guardia 2 --rojo '<PEST>'` (falla al menos el de las fuentes).
- Verde: `bash $S/verificar.sh textos-21719-guardia 2 '<PEST>'` → 0, sin «(0 assertions)». Si el test principal
  marca un archivo de `resources/js` o `resources/asistente`, o el guardia marca el texto visible de una portada, es
  la regla de `bloqueo.md` de arriba. `preguntas()` lanza `CorpusInvalido` si alguna respuesta trae una cifra de
  precio: si lanza, también es `bloqueo.md`. Ni la FAQ ni las portadas se cambian en este carril.
- Commit con `--only -- tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php`.

## Tarea 3: `VigenciaLeyDatos` exige `AAAA-MM-DD` estricto

Archivos: `app/Support/Legal/VigenciaLeyDatos.php` y `tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php`.

Criterios: `parsear()` rechaza con `InvalidArgumentException` todo lo que no cumpla
`preg_match('/^\d{4}-\d{2}-\d{2}$/', $iso) === 1` **antes** de `createFromFormat`, y sigue rechazando las fechas
imposibles. Las constantes y las firmas públicas no cambian.

Test de aceptación: agregar **tal cual**:

```php
it('VigenciaLeyDatos rechaza fechas sueltas, imposibles o sin formato, en los dos idiomas', function (string $iso) {
    expect(fn () => VigenciaLeyDatos::fechaEnEspanol($iso))->toThrow(InvalidArgumentException::class)
        ->and(fn () => VigenciaLeyDatos::fechaEnIngles($iso))->toThrow(InvalidArgumentException::class);
})->with(['no-es-fecha', '2027-02-30', '2027-1-5', '2027-10-15 ', ' 2027-10-15', '2027/10/15']);
```

Verificación:
- Rojo: `bash $S/verificar.sh textos-21719-guardia 3 --rojo '<PEST>'` (falla con `2027-1-5`).
- Verde: `bash $S/verificar.sh textos-21719-guardia 3 '<PEST>'` → 0.
- Commit con `--only -- app/Support/Legal/VigenciaLeyDatos.php tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php`.

## Verificación final (la registras tú, salvo el CI)

- `bash $S/verificar.sh textos-21719-guardia final './vendor/bin/pint --format agent app/Support/Legal/VigenciaLeyDatos.php tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php'`
  → 0, y `git status --porcelain` sin cambios después (Pint en modo correctivo, como pide el `CLAUDE.md` del repo). Si
  Pint cambia algo, commit aparte con `--only --` esos archivos y se repite la línea hasta que no cambie nada.
- Los comandos con `~` funcionan dentro de la cadena literal: `verificar.sh` los corre con `bash -c` (probado en los
  carriles `subencargados-r3` y `astro-origenes-endurecer`, 4-dic).
- `bash $S/verificar.sh textos-21719-guardia final '~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .'` → 0.
- `bash $S/verificar.sh textos-21719-guardia final '~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .'` → 0.
- El arquitecto abre el PR borrador a `develop` y registra el CI de GitHub (`gh pr checks` con la comprobación de
  cada job obligatorio en `pass`: «Pint + Pest», «Playwright E2E», «Secretos (gitleaks)», «Trivy
  (vulnerabilidades)», «TypeScript + Vitest + build»), que cubre PHPStan y la suite completa.

## Fuera de alcance

- Cambiar cualquier texto público. Si el guardia marca uno, va a `bloqueo.md`.
- Los borradores legales del PR #41 (`resources/legal/borradores/`) y su test con `skip`: siguen fuera hasta que se
  fusione #41.
- `tests/Unit/Legal/CitasDeLeyEnComentariosTest.php` y los comentarios de `app/`: la crítica los objetó, pero son
  comentarios internos sin efecto público; no se tocan.
- La fila `datos-personales` ya sembrada en producción: `FaqSeeder` usa `firstOrCreate` y no la reescribe. Si existe
  con el texto viejo, la corrige César en el panel (avisado al coordinador el 3-dic). Lo mismo para
  `legal_documents` y `site_contents`.
- PHPStan, la suite completa, Playwright y el build: los corre el CI del PR.
- Textos de la base de datos editados en el panel (`site_contents`, `legal_documents`, `kb_fragments`): el guardia
  revisa archivos y las portadas renderizadas con los datos de test, no lo que César publique luego desde el panel.
  Validar al guardar en Filament es un carril aparte (objeción 6 de la crítica de Codex, 4-dic, anotada como
  pendiente en el informe).

## Crítica externa del plan

Zona sensible (texto legal).

Construye **Codex** (`codex exec -s workspace-write … < /dev/null`), por orden de César del 3-dic: zona sensible sin
Claude. Sonnet solo si Codex no tiene cuota, y se declara en el informe. Revisa **Gemini** (Copilot comparte
proveedor GPT con Codex y no cuenta como otra casa); Claude solo como confirmación final si ninguna otra casa puede.

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic; Copilot y DeepSeek no disponibles. Crítica de Codex registrada (log sha256
236ab3b2e3934a2cb65134d3cee2ec6ba72f38907cd8b2bb5eeccb59fcc19133, veredicto «CRITICA: OBJECIONES») y sellado con
`ARQ_CRITICA_PLAN=0`, sin flock externo. Objeciones incorporadas ANTES de sellar:
1. Tarea 1: casos nuevos (effective since/from/in effect en los dos sentidos, «hoy», mayúsculas, `15°`, puntos,
   `1º`, ISO viejo con `/` y `.`, fecha imposible, y negativos sin fecha).
2. y 3. Unidad de cercanía por extensión, explícita y probada (`md`, `txt`, Blade, YAML, JS/TS: salto simple =
   espacio; PHP y JSON: línea), y un verbo que no cruza una línea en blanco.
4. El test de fuentes compara contra un recorrido independiente de todo `resources/js`.
5. Inglés: fecha literal y el guardia completo sobre el texto visible de `/` y `/en`, no una regex propia.
6. Textos de la base editados en el panel: fuera de alcance, carril aparte anotado.
7. FAQ: el test pasa por `CorpusDelFaq::preguntas()`, la validación real; la fila sembrada ya estaba fuera de alcance.
8. Exclusión del PR #41 con todos los formatos de fecha vieja, y probada.
9. «ya rige» sin la ley cerca: decisión documentada (falla cerrado).
10. Pint en modo correctivo; `~` dentro del comando literal probado en otros carriles.
Referencias corregidas: fuentes en `:64-67`, test HTTP en `:234`.

**Bloqueo 1 del constructor (4-dic, resuelto):** el guardia endurecido marcó la fecha de publicación de la Ley 21.855
en el borrador de la política (texto correcto). Se agrega la excepción de fecha de publicación con tres casos (dos
negativos y uno que prueba que la excepción no tapa una fecha de vigencia mala). Re-sellado por el arquitecto.

Veredicto literal de Codex (último bloque):

```text
Resultado: el plan tiene objeciones sustantivas; no lo consideraría listo.

Contraste de referencias:

- `patronDeFechaJuntoALa21719()` sí está en [`SinVigenciaDeLaLey21719Test.php:39`](/home/cesar/ai-worktrees/hefesto-portal-textos-guardia/tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php:39), y efectivamente solo busca fechas posteriores, no ISO ni puntos.
- `hallazgosDeVigenciaDeLa21719()` sí contiene el `continue 2` descrito en [`SinVigenciaDeLaLey21719Test.php:107`]( /home/cesar/ai-worktrees/hefesto-portal-textos-guardia/tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php:107).
- La referencia a `fuentesDeTextoPublicoDeLa21719()` es imprecisa: la función comienza en :64 y las raíces/extensiones están en :66–67, no en :72–100.
- La referencia al test HTTP está desfasada: el test actual comienza en [`SinVigenciaDeLaLey21719Test.php:234`]( /home/cesar/ai-worktrees/hefesto-portal-textos-guardia/tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php:234), no en :226. Las referencias a [`routes/sitio.php:54`]( /home/cesar/ai-worktrees/hefesto-portal-textos-guardia/routes/sitio.php:54), [`experience.blade.php:69`]( /home/cesar/ai-worktrees/hefesto-portal-textos-guardia/resources/views/sitio/partials/experience.blade.php:69) y [`portada.blade.php:16`]( /home/cesar/ai-worktrees/hefesto-portal-textos-guardia/resources/views/sitio/portada.blade.php:16) sí coinciden.
- Las referencias a [`faq.yml:41`]( /home/cesar/ai-worktrees/hefesto-portal-textos-guardia/config/asistente/faq.yml:41), [`CifrasDePrecio.php:83`]( /home/cesar/ai-worktrees/hefesto-portal-textos-guardia/app/Asistente/CifrasDePrecio.php:83) y [`VigenciaLeyDatos.php:49`]( /home/cesar/ai-worktrees/hefesto-portal-textos-guardia/app/Support/Legal/VigenciaLeyDatos.php:49) son correctas.

Objeciones:

1. La aceptación de Tarea 1 no cubre toda la especificación. Faltan casos para `effective since`, ambas direcciones de `effective from`/`in effect`, `enters into force` sin fecha, `entra en vigencia hoy`, mayúsculas, `15°`, fechas con puntos válidas, `1º de diciembre`, ISO antiguo con `/` o `.`, y fechas imposibles cercanas a la ley. Una implementación incompleta puede pasar todos los tests propuestos.

2. La regla de párrafos solo se prueba para una fecha en Markdown. No se prueba que un patrón verbal no cruce una línea en blanco, ni los comportamientos requeridos para `.txt`, `.json`, `.yml` y `.yaml`.

3. Tarea 2 incorpora `js`, `jsx`, `ts` y `tsx`, pero Tarea 1 no define qué semántica de saltos de línea tendrán esos formatos. Un texto partido entre líneas JSX/TypeScript puede quedar sin detectar, o una normalización agresiva puede producir falsos positivos.

4. El test de fuentes es débil: solo demuestra que existe un `.tsx`, un `.ts` y `sistema.md`. Una implementación podría incluir esos tres archivos manualmente y omitir el resto de `resources/js`, los `.js`, `.jsx` o futuras subcarpetas. No prueba que el detector realmente encuentre una infracción en una fuente nueva.

5. La prueba inglesa calcula parte de la expectativa desde `trans(...)`, por lo que puede pasar si traducción y renderizado cambian juntos a un texto legal incorrecto. La expresión negativa `/21,719 (applies|is in force)/u` no cubre `enters into force`, `effective`, formatos numéricos, mayúsculas ni `21.719`.

6. La cobertura no alcanza todos los textos que realmente pueden hacerse públicos. [`SiteContent`]( /home/cesar/ai-worktrees/hefesto-portal-textos-guardia/app/Models/SiteContent.php:16) declara que, después del seeder, la fuente es la base de datos; la API lee esas filas en [`ContenidoDelSitio.php:56`]( /home/cesar/ai-worktrees/hefesto-portal-textos-guardia/app/Support/ApiPublica/Recursos/ContenidoDelSitio.php:56). El guardia solo escaneará archivos. Un texto incorrecto editado y publicado en el panel pasaría en verde.

7. El test de FAQ comprueba directamente `CifrasDePrecio::hay()` sobre el YAML, pero no ejecuta `CorpusDelFaq::preguntas()` ni la ruta/API que consume la FAQ. Además, el YAML está explícitamente en estado `borrador` en [`faq.yml:14`]( /home/cesar/ai-worktrees/hefesto-portal-textos-guardia/config/asistente/faq.yml:14), y `FaqSeeder` usa `firstOrCreate`; una fila publicada o editada previamente puede conservar otro texto sin que este test lo detecte.

8. La exclusión del PR #41 depende solo de encontrar `Agencia` o `1-12-2026` en dos archivos. Si el borrador conserva una infracción usando otro formato —por ejemplo `01/12/2026`— pero pierde esos marcadores, dejará de excluirse y bloqueará el carril. Es una dependencia frágil entre el estado del PR y el detector.

9. El patrón existente `\bya rige\b` no exige que aparezca la Ley 21.719; ya el dataset acepta como hallazgo `La ley ya rige para todos.`. Al ampliar las fuentes a React y al prompt, aumentan los falsos positivos sobre otras leyes o reglas. El plan no documenta ni prueba esa decisión.

10. La verificación final prescribe `vendor/bin/pint --test`, pero las reglas del repositorio exigen ejecutar Pint en modo correctivo (`vendor/bin/pint --dirty --format agent`) cuando se modifica PHP. También hay una dependencia operacional no demostrada en pasar comandos con `~` dentro de una cadena literal a `verificar.sh`.

No modifiqué archivos ni ejecuté pruebas.

CRITICA: OBJECIONES
```

PLAN_LISTO
