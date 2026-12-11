## Datos de cliente: no

Copia literal del plan sellado `textos-sin-fecha-21719-r3` (sellado sin crítica externa el 2-dic); se critica post hoc, sin re-sellar.

# Plan: la Ley 21.719 se mantiene en los textos públicos con su fecha verificada (15-oct-2027) y sin afirmar que ya rige (r2)

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-textos-21719` · rama
`feature/textos-sin-fecha-21719`, creada desde `origin/develop` (7d02937). (El slug conserva «sin-fecha» por la
primera versión del plan; la regla vigente es otra, ver abajo.)

Contexto y decisión de César (1-dic-2026): la Ley 21.719 **no rige todavía**. La Ley 21.855 (Diario Oficial
23-nov-2026, BCN idNorma 1230520, https://www.bcn.cl/leychile/navegar?idNorma=1230520) fijó su entrada en
vigencia el **15 de octubre de 2027**; mientras tanto se aplica la Ley 19.628 y la Agencia de Protección de Datos
Personales aún no opera. La versión anterior de este plan quitaba toda mención neutral y toda fecha; César la
descartó, textual: «no sacarlo, sino que ya estamos preparados para eso, y solo cambiar a la nueva fecha».

Reglas aprobadas:
1. Las menciones públicas de la Ley 21.719 **se quedan** y dicen que «entra en vigencia el 15 de octubre de 2027» y
   que Hefesto ya está preparado.
2. La fecha sale de **una única constante**: `App\Support\Legal\VigenciaLeyDatos::FECHA_21719 = '2027-10-15'`, con su
   fuente en `FUENTE_21719`. Los textos llevan esa fecha escrita (sin cambiar vistas ni llamadas a `trans`) y los tests
   los comparan con la salida de los formateadores de la constante: si la constante cambia, los tests fallan hasta
   que los textos se actualicen.
3. El guardia admite una fecha junto a la 21.719 **solo si** es la de la constante (es/en). Sigue **bloqueando**:
   «rige desde» / «vigente desde» / «applies from», cualquier «1 de diciembre de 2026» / «December 1, 2026» /
   «1-12-2026», «ya rige» / «está vigente» / «is in force» para la 21.719, y la Agencia como obligación actual
   (notificar, avisar, reclamar ante la Agencia): en texto público no se menciona la Agencia.

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA**. Usar
  `git commit --only -- <rutas>`. Nada de push, PR ni merge.
- No leer `.env`. No tocar nada fuera de este worktree: ni la skill del arquitecto, ni sus scripts, ni
  `~/.local/state/`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`** ni ninguna otra
  variable de carga-segura: si la cola no avanza, espera.
- No uses `make test` ni `tools/dev/test-aislado.sh`. Los tests corren con
  `~/.local/state/portal-textos/pest.sh [args de pest]` (si el script no existe, es un bloqueo del entorno: repórtalo,
  no lo crees tú).
- No cambies dependencias.
- No cambies la fecha ni la fuente de la constante: vienen de la Ley 21.855 y están fijadas en este plan.
- Si el guardia nuevo marca un texto que este plan no lista, **corrige el texto**; no debilites el patrón ni lo
  agregues a una lista de excepciones.


## Ronda r3 (por qué existe)

r3 de `textos-sin-fecha-21719-r2`. El código está construido (PR #43); en r3 no se construye nada. La r2 dejó un defecto del
**plan**, no del constructor: el test de aceptación de la Tarea 1, tal como lo escribí, no declaraba `RefreshDatabase`, y sin él
la portada responde 500 porque falta la tabla. Evidencia literal en `.superpowers/minimax/textos-sin-fecha-21719/verificacion.txt:714`:
`SQLSTATE[42S02]: Base table or view not found: 1146 Table 'sistema_def_textos_test.legal_documents' doesn't exist`
(`tests/Pest.php:20` tiene `RefreshDatabase` comentado, así que no lo aplica a `Feature`).
- **Autorizado por el arquitecto:** `tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php:6-8` lleva
  `use Illuminate\Foundation\Testing\RefreshDatabase;` y `uses(RefreshDatabase::class);`. Es parte del test de aceptación;
  quitarlo rompe el test y el CI. Ninguna aserción cambia.
- Ya corregido en `a9afe7f`: los docblocks de `app/Support/Legal/VigenciaLeyDatos.php:11,16` atribuyen la fecha a la Ley 21.719
  (según la Ley 21.855) y dicen que hasta entonces rige la 19.628.
- Integración: **merge normal** a `develop`, sin borrar la rama.
- La evidencia es la misma lista de la sección «Ronda r2», registrada desde cero en
  `.superpowers/minimax/textos-sin-fecha-21719-r3/verificacion.txt`, más los dos escáneres como `final`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Ronda r2 (por qué existe y qué evidencia vale)

r2 de `textos-sin-fecha-21719`: el código ya está construido y commiteado (mismo worktree y rama, PR #43). La r1 quedó con
verificaciones de suite por carpeta en rojo porque el servicio `registry-test` no existe en el Xeon (y por el fallo de CifrasDePrecio que muestra el CI); esas suites no se
pueden repetir en local (régimen del 2-dic: sin docker ni suites). La evidencia de r2 va desde cero, en
`.superpowers/minimax/textos-sin-fecha-21719-r2/verificacion.txt`, y es exactamente esta (sustituye a todas las listas «Verificación» de
abajo; los rojos quedaron registrados en la r1):

**Corrección autorizada por el arquitecto en r2 (única tarea de construcción):** el CI de #43 falló porque `CifrasDePrecio` lee «N° 19.628» como precio en miles; `6187c91` quitó el «N°» de `config/asistente/faq.yml:42`. El test de aceptación `tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php:249-250` todavía exige «Ley N° 19.628» y «Ley N° 21.719» en esa fila: **en esas dos líneas, y solo ahí, «Ley N° » pasa a «Ley »**. Ninguna otra aserción cambia. Commit local con `git commit --only`, sin atribución a IA, sin push.

Evidencia:
- Tarea 1: `~/bin/carga-segura portal-textos-pest -- ~/.local/state/portal-textos/pest.sh tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php` → 0, y `~/bin/carga-segura portal-textos-pest -- ~/.local/state/portal-textos/pest.sh tests/Feature/ApiPublica/FaqTest.php` → 0, y `<CI>` → 0 (cubre Sitio, Legal, Landing y Admin con `registry-test`).
- Tarea 2: `~/bin/carga-segura portal-textos-pest -- ~/.local/state/portal-textos/pest.sh tests/Unit/Legal/CitasDeLeyEnComentariosTest.php` → 0.
- Final: `./vendor/bin/pint --test` → 0, y `<CI>` → 0 (suite completa, PHPStan y Playwright en GitHub; el arquitecto lo registra tras empujar).

`<CI>` es el comando literal del coordinador:
`gh pr checks 43 -R buguenocesar92/hefesto-portal --watch --interval 300 && test "$(gh pr view 43 -R buguenocesar92/hefesto-portal --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 43 -R buguenocesar92/hefesto-portal --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"`
Lo único que se construye en r2 es la corrección de arriba. Si un revisor pide cambios, se corrigen en ronda con la misma evidencia.

## Prohibiciones de entorno (regla de dev-8a, 1-dic, tras un incidente)

- Prohibido usar `docker` (exec, inspect, logs, ps, cp), `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros: `.env`, `printenv` de otros procesos, `docker inspect`, archivos de `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET` ajenas.
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`. Tampoco se borra ni se reescribe ninguna entrada.
- El motor de pruebas está fijado en este plan: es el comando literal de cada `verificar.sh`. No hay alternativas.
- Si algo exige salirse de estas reglas (credenciales, otro contenedor u otro motor), te detienes y escribes `bloqueo.md` con el motivo exacto. No busques un rodeo.
- No prometas cumplimiento legal: ningún texto puede decir que el cliente «cumple» o «queda preparado para cumplir» la ley (choca con «no certifica ni garantiza»).

## Diagnóstico

Barrido (sin distinguir mayúsculas, es y en) de `21.719`/`21,719`, «rige», «vigencia», «vigor», «vigente», fechas del
1-dic-2026, «Agencia» y «72 horas» en `lang/`, `resources/views/`, `resources/legal/`, `resources/catalog/*.json`,
`database/seeders/`, `app/`, `config/` y `routes/`. «72 horas» y «72 hours» no aparecen en ninguna parte; los
seeders y `resources/catalog/estudio.json` no tienen ninguna mención; `database/seeders/FaqSeeder.php` carga
`config/asistente/faq.yml`, por eso esa fuente entra al guardia.

### (a) Afirman que rige, dan la fecha vieja (1-dic-2026), aplican la 21.719 como base de hoy o citan a la Agencia: se cambian

| # | Archivo:línea | Texto actual exacto |
|---|---|---|
| 1 | `lang/es/sitio.php:156` (`arcop.texto`) | `La Ley N° 21.719 rige desde el 1 de diciembre de 2026 y da a las personas derecho a acceder, rectificar, suprimir, oponerse y pedir la portabilidad de sus datos. El Panel ARCOP ordena ese trabajo dentro de tu sistema.` |
| 2 | `lang/en/sitio.php:156` (`arcop.texto`) | `Law No. 21,719 applies from December 1, 2026 and gives people the right to access, rectify, delete, object to and request the portability of their data. The ARCOP Panel organises that work inside your system.` |
| 3 | `lang/es/sitio.php:295` (`experiencia.privacidad_nota`) | `Entrada en vigor general: 1 de diciembre de 2026. Experiencia técnica, sin certificación ni garantía de cumplimiento integral.` |
| 4 | `lang/en/sitio.php:295` (`experiencia.privacidad_nota`) | `General effective date: December 1, 2026. Technical experience, without certification or a guarantee of full compliance.` |
| 5 | `lang/es/sitio.php:443` (`pie.ley`, pie de todas las páginas) | `Los datos personales que entregas se tratan según la Ley 21.719, solo para la finalidad que se indica en cada formulario.` (afirma que hoy se aplica la 21.719; la base de hoy es la 19.628) |
| 6 | `lang/en/sitio.php:443` (`pie.ley`) | `Personal data you provide is processed under Chilean Law 21,719, only for the purpose stated on each form.` |
| 7 | `config/asistente/faq.yml:42` (`datos-personales`, semilla de la FAQ) | `Tratamos tus datos según la política de privacidad del portal y la Ley 21.719. Este asistente no guarda el texto de tus preguntas; por eso te pedimos no escribir datos personales en él.` |
| 8 | `resources/legal/borradores/politica-privacidad.md:12` | `> Marco: Ley 19.628 modificada por la Ley 21.719 (BCN, idNorma 1209272), vigente según el texto desde el 1-12-2026; hay un proyecto de postergación (Boletín 18.623-07) **no aprobado** al 2026-09-30. Las referencias de artículos de abajo se tomaron de los documentos de esta carpeta y **no se pudieron cotejar una a una** con el texto: cada una va marcada "NO VERIFICADO".` (fecha de vigencia y estado del proyecto de postergación, hoy falso) |
| 9 | `resources/legal/borradores/politica-privacidad.md:53` | `... Tienes derecho a reclamar ante la Agencia de Protección de Datos Personales si no respondemos.` (la Agencia no opera) |
| 10 | `resources/legal/borradores/terminos-servicio.md:49` (cláusula 7.2) | `... atender solicitudes ARCOP y avisar a la Agencia y a los titulares ante brechas.` (aviso a la Agencia que no existe aún) |
| 11 | `resources/legal/borradores/politica-privacidad.md:60` | `... Ante una vulneración actuaremos según `procedimiento-brechas.md` y avisaremos a la Agencia y a los titulares cuando corresponda (art. 14 sexies, NO VERIFICADO).` (aviso a la Agencia que no opera) |
| 12 | `resources/views/cuenta/registro.blade.php:4` | `(medidas precontractuales, Ley 21.719).` (cita la 21.719 como base del tratamiento de hoy; la base citada debe ser la 19.628) |

### (b) Referencias neutrales a la ley: están bien, no se tocan

- `lang/es/sitio.php:145` y `lang/en/sitio.php:145` (`arcop` en la lista de productos: «Ley N° 21.719» / «Law No. 21,719»).
- `lang/es/sitio.php:293` y `lang/en/sitio.php:293` (`privacidad_texto`: «medidas técnicas orientadas a la Ley N° 21.719»; no afirma fecha ni vigencia, queda).
- `lang/es/sitio.php:165` y `lang/en/sitio.php:165` (`arcop.nota`: no certifica ni garantiza).
- `resources/legal/borradores/terminos-servicio.md:9`, `:71` («Vigencia desde: `[FECHA]`», cambios a los términos):
  son la vigencia de los propios términos, no de la ley.
- Los demás usos de «vigente» (`DemoPortalSeeder.php:72-74`, `politica-privacidad.md:40`) hablan de versiones o de la
  lista de subencargados.

### (c) Comentarios internos, docblocks y tests: fuera del texto público (se mencionan, no se tocan)

- Comentarios y docblocks de `app/` (Console/Commands, Models, Http, Providers, Support, Listeners, Mail, Actions),
  `config/*.php`, `routes/*.php`, `database/migrations` y `database/seeders/RolesSeeder.php:26`: citan «Ley 21.719»
  como criterio de diseño (minimización, trazabilidad). Ninguno afirma fecha ni vigencia. Ninguna cadena de `app/`
  que se muestre a usuarios, correo o notificación menciona la ley, la Agencia ni fechas.
- `resources/css/sitio/studio.css:1360`, `resources/views/sitio/partials/arcop.blade.php:2` (comentarios).
- Tests: `tests/Feature/Sitio/SitioRedisenoTest.php:92` **asserta el literal viejo** `1 de diciembre de 2026`
  (se ajusta, ver Tarea 1); `tests/Feature/Sitio/PortadaTest.php:191` espera `Ley 21.719` (sin «N°») en el pie, que
  solo existe en el texto viejo: el pie nuevo dice «Ley N° 21.719», así que esa aserción **se ajusta** (Tarea 1); `tests/Unit/Asistente/CifrasDePrecioTest.php:25`, `tests/Asistente/eval/preguntas.yml:33`
  y el resto de `tests/Feature/**` solo nombran la ley.
- `docs/superpowers/specs/2026-11-29-rediseno-sitio-design.md:118` cita la frase vieja («La Ley N° 21.719 rige desde
  el 1 de…»): es la especificación; quien la mantenga debe actualizarla, este plan no toca `docs/`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son textos y un guardia de test; una constante de clase
  (`VigenciaLeyDatos::FECHA_21719`) da el «único valor verificado» y no hace falta una fábrica ni una estrategia.
  Los textos llevan la fecha como literal y los tests la derivan de la constante: el enfoque más simple que mantiene
  una sola fuente de verdad sin tocar vistas.
  Un patrón no agregaría nada.

## Tarea 1: textos con la fecha verificada, constante única y guardia de regresión

### Test de aceptación (archivo nuevo `tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

declare(strict_types=1);

use App\Support\Legal\VigenciaLeyDatos;

/*
 * La Ley 21.719 todavía no rige: la Ley 21.855 (DO 23-nov-2026, BCN idNorma 1230520) fijó su entrada en vigencia el
 * 15 de octubre de 2027. Los textos públicos pueden nombrarla y decir que ya estamos preparados, pero ninguno puede
 * afirmar que rige, usar la fecha vieja (1-dic-2026), dar otra fecha que no sea VigenciaLeyDatos::FECHA_21719 ni
 * citar a la Agencia como obligación actual (todavía no opera).
 */

const MESES_ES_21719 = 'enero|febrero|marzo|abril|mayo|junio|julio|agosto|septiembre|setiembre|octubre|noviembre|diciembre';
const MESES_EN_21719 = 'January|February|March|April|May|June|July|August|September|October|November|December';

/** @return array<string, string> motivo => patrón (ninguno admite excepción de fecha) */
function patronesQueAfirmanQueLa21719Rige(): array
{
    return [
        'afirma que la 21.719 rige o está vigente (entra en vigencia en 2027)' => '/21[.,]?719[^\n]{0,120}\b(rige|rigen|vigente|vigor|vigencia desde|applies from|is in force|already in force|takes effect|came into force)\b/iu',
        'afirma que la 21.719 rige o está vigente (entra en vigencia en 2027), con la ley al final' => '/\b(rige|rigen|vigente|en vigor|is in force|already in force)\b[^\n]{0,60}21[.,]?719/iu',
        'dice «ya rige» o «ya está vigente»' => '/\bya (rige|rigen|est[aá] vigente|est[aá] en vigor)\b/iu',
        'fija el 1 de diciembre de 2026 como fecha de la ley (esa fecha quedó superada por la Ley 21.855)' => '/1 de diciembre de 2026/iu',
        'fija el 1 de diciembre de 2026 como fecha de la ley (esa fecha quedó superada por la Ley 21.855), en inglés' => '/December 1,? 2026/i',
        'fija el 1-12-2026 como fecha de la ley (esa fecha quedó superada por la Ley 21.855)' => '/\b(1-12-2026|2026-12-01)\b/',
        'habla de notificar o avisar a la Agencia de Protección de Datos (todavía no opera)' => '/(notific|avis[ao]|inform|report)[^\n]{0,80}Agencia/iu',
        'habla de la Agencia y de notificar (todavía no opera)' => '/Agencia[^\n]{0,80}(notific|avis[ao]|inform|report)/iu',
        'manda a reclamar ante la Agencia (todavía no opera)' => '/(reclam|denunci|recurr)[^\n]{0,60}Agencia/iu',
        'cita la 21.719 como base legal del tratamiento actual (hoy se aplica la 19.628)' => '/(medidas precontractuales|base (legal|de licitud)|legal basis|pre-contractual)(?:(?!19[.,]628)[^\n]){0,40}21[.,]?719/iu',
        'afirma que los datos hoy se tratan según la 21.719 (hoy se aplica la 19.628)' => '/\b(se tratan|tratamos|processed)\b[^\n]{0,60}(seg[uú]n|conforme a|under)(?:(?!19[.,]628)[^\n]){0,80}21[.,]?719/iu',
    ];
}

/** Una fecha pegada a la 21.719 solo vale si es la de VigenciaLeyDatos::FECHA_21719 (es o en). */
function patronDeFechaJuntoALa21719(): string
{
    $esMes = MESES_ES_21719;
    $enMes = MESES_EN_21719;

    return '/21[.,]?719[^\n]{0,120}(\b\d{1,2}º? de ('.$esMes.') de 20\d{2}|\b('.$enMes.') \d{1,2},? 20\d{2}|\b\d{1,2}[-\/]\d{1,2}[-\/]20\d{2})/iu';
}

/**
 * Las fuentes de texto público: copy es/en, vistas, borradores legales, catálogo, semillas y la semilla de la FAQ.
 *
 * @return list<string> rutas absolutas
 */
/**
 * Los borradores legales los corrige el PR #41 de dev-6a, que espera a César y al abogado. Mientras sigan con el
 * texto viejo, quedan fuera de la guardia requerida, y entran solos apenas se fusione #41.
 */
function borradoresLegalesPendientesDelPr41(): bool
{
    $politica = (string) @file_get_contents(base_path('resources/legal/borradores/politica-privacidad.md'));
    $terminos = (string) @file_get_contents(base_path('resources/legal/borradores/terminos-servicio.md'));

    return str_contains($politica, 'Agencia') || str_contains($politica, '1-12-2026') || str_contains($terminos, 'Agencia');
}

function fuentesDeTextoPublicoDeLa21719(): array
{
    $raices = ['lang', 'resources/views', 'resources/legal', 'resources/catalog', 'database/seeders', 'config/asistente'];
    $extensiones = ['php', 'md', 'json', 'yml', 'yaml', 'txt'];
    $archivos = [];

    foreach ($raices as $raiz) {
        $base = base_path($raiz);
        if (! is_dir($base)) {
            continue;
        }
        $iterador = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($base, FilesystemIterator::SKIP_DOTS));
        foreach ($iterador as $archivo) {
            $ruta = str_replace('\\', '/', $archivo->getPathname());
            if (! $archivo->isFile() || str_contains($ruta, '/lang/vendor/')
                || (str_contains($ruta, '/resources/legal/borradores/') && borradoresLegalesPendientesDelPr41())) {
                continue;
            }
            if (in_array(strtolower($archivo->getExtension()), $extensiones, true)) {
                $archivos[] = $ruta;
            }
        }
    }

    sort($archivos);

    return $archivos;
}

/**
 * @return list<string> «archivo:línea — motivo: «fragmento»»
 */
function hallazgosDeVigenciaDeLa21719(string $contenido, string $archivo): array
{
    $permitidas = [VigenciaLeyDatos::fechaEnEspanol(), VigenciaLeyDatos::fechaEnIngles()];
    $hallazgos = [];
    $motivoDeFecha = 'da una fecha cerca del número de la ley que no es VigenciaLeyDatos::FECHA_21719';

    $revisar = function (string $motivo, string $patron, bool $admiteFechaVerificada) use ($contenido, $archivo, $permitidas, &$hallazgos): void {
        if (preg_match_all($patron, $contenido, $coincidencias, PREG_OFFSET_CAPTURE) === false) {
            return;
        }
        foreach ($coincidencias[0] as [$fragmento, $posicion]) {
            if ($admiteFechaVerificada) {
                foreach ($permitidas as $fecha) {
                    if (str_contains($fragmento, $fecha)) {
                        continue 2;
                    }
                }
            }
            $linea = substr_count(substr($contenido, 0, $posicion), "\n") + 1;
            $hallazgos[] = sprintf('%s:%d — %s: «%s»', $archivo, $linea, $motivo, mb_substr($fragmento, 0, 140));
        }
    };

    foreach (patronesQueAfirmanQueLa21719Rige() as $motivo => $patron) {
        $revisar($motivo, $patron, false);
    }
    $revisar($motivoDeFecha, patronDeFechaJuntoALa21719(), true);

    return $hallazgos;
}

it('ningún texto público afirma que la 21.719 ya rige, usa la fecha vieja, da otra fecha o cita a la Agencia', function () {
    $hallazgos = [];

    foreach (fuentesDeTextoPublicoDeLa21719() as $ruta) {
        $relativa = ltrim(str_replace(str_replace('\\', '/', base_path()), '', $ruta), '/');
        $hallazgos = [...$hallazgos, ...hallazgosDeVigenciaDeLa21719((string) file_get_contents($ruta), $relativa)];
    }

    if ($hallazgos !== []) {
        $this->fail(
            "La Ley 21.719 todavía no rige (entra en vigencia el 15 de octubre de 2027, Ley 21.855; la Agencia aún no opera). Estos textos públicos dicen otra cosa:\n - "
            .implode("\n - ", $hallazgos)
            ."\nEscribe «ya estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027». Una fecha solo se admite si sale de "
            .'App\Support\Legal\VigenciaLeyDatos::FECHA_21719, con su fuente en FUENTE_21719.'
        );
    }

    expect($hallazgos)->toBe([]);
});

it('el guardia detecta las afirmaciones de que ya rige y deja pasar la fecha verificada', function (string $texto, bool $debeMarcar) {
    expect(hallazgosDeVigenciaDeLa21719($texto, 'x') !== [])->toBe($debeMarcar);
})->with([
    'rige desde 1 de diciembre' => ['rige desde el 1 de diciembre de 2026', true],
    'rige desde con la ley' => ['La Ley N° 21.719 rige desde el 1 de diciembre de 2026 y da derechos.', true],
    'applies from' => ['Law No. 21,719 applies from December 1, 2026 and gives rights.', true],
    'entrada en vigor con la fecha vieja' => ['Entrada en vigor general: 1 de diciembre de 2026.', true],
    'general effective date con la fecha vieja' => ['General effective date: December 1, 2026.', true],
    'vigente según el texto' => ['la Ley 21.719 (BCN), vigente según el texto desde el 1-12-2026', true],
    'rige antes del número' => ['hoy rige la Ley 21.719 y obliga a minimizar', true],
    'ya rige' => ['La ley ya rige para todos.', true],
    'la 21.719 ya rige' => ['La Ley 21.719 ya rige en Chile.', true],
    'rige desde la fecha verificada' => ['La Ley 21.719 rige desde el 15 de octubre de 2027.', true],
    'vigente desde la fecha verificada' => ['La Ley N° 21.719, vigente desde el 15 de octubre de 2027, obliga a minimizar.', true],
    'is in force' => ['Law No. 21,719 is in force.', true],
    'otra fecha cerca de la ley' => ['La Ley 21.719 será exigible el 16 de octubre de 2027.', true],
    'otra fecha en inglés cerca de la ley' => ['Law 21,719 will be enforceable on October 16, 2027.', true],
    'notificar a la Agencia' => ['Debes notificar a la Agencia de Protección de Datos en 72 horas.', true],
    'la Agencia notifica' => ['La Agencia de Protección de Datos te notificará.', true],
    'avisar a la Agencia' => ['atender solicitudes ARCOP y avisar a la Agencia y a los titulares ante brechas.', true],
    'reclamar ante la Agencia' => ['Tienes derecho a reclamar ante la Agencia de Protección de Datos Personales.', true],
    'se tratan según la 21.719' => ['Los datos se tratan según la Ley 21.719, solo para la finalidad indicada.', true],
    'processed under la 21,719' => ['Personal data you provide is processed under Chilean Law 21,719, only for the purpose stated.', true],
    'base legal con la 21.719' => ['para gestionar tu cuenta (medidas precontractuales, Ley 21.719).', true],
    'negativo: entra en vigencia el 15 de octubre de 2027' => ['La Ley N° 21.719 entra en vigencia el 15 de octubre de 2027.', false],
    'negativo: entra en vigencia con su fuente' => ['La Ley N° 21.719 entra en vigencia el 15 de octubre de 2027 (Ley N° 21.855).', false],
    'negativo: entra en vigencia en inglés' => ['Law No. 21,719 enters into force on October 15, 2027.', false],
    'negativo: ya estamos preparados' => ['ya estamos preparados para la Ley N° 21.719', false],
    'negativo: preparado para la 21.719' => ['medidas precontractuales, conforme a la Ley N° 19.628; preparados para la Ley N° 21.719', false],
    'negativo: we are already prepared' => ['We are already prepared for Law No. 21,719, which enters into force on October 15, 2027.', false],
    'negativo: orientadas a' => ['medidas técnicas orientadas a la Ley N° 21.719: controles de acceso', false],
    'negativo: 19.628 hoy' => ['Los datos se tratan conforme a la Ley N° 19.628 y solo para la finalidad indicada.', false],
    'negativo: FAQ con 19.628 y 21.719' => ['Tratamos tus datos según la política de privacidad del portal y la Ley N° 19.628. Ya estamos preparados para la Ley N° 21.719, que entra en vigencia el 15 de octubre de 2027.', false],
    'negativo: autoridad competente' => ['Tienes derecho a reclamar ante la autoridad competente en protección de datos.', false],
    'negativo: english' => ['Law No. 21,719 gives people the right to access their data.', false],
]);

it('la fecha de la 21.719 es la de la Ley 21.855 y viene con su fuente', function () {
    expect(VigenciaLeyDatos::FECHA_21719)->toBe('2027-10-15')
        ->and(VigenciaLeyDatos::FUENTE_21719)->toBe('Ley 21.855, Diario Oficial 23-nov-2026, BCN idNorma 1230520: https://www.bcn.cl/leychile/navegar?idNorma=1230520')
        ->and(VigenciaLeyDatos::fechaEnEspanol())->toBe('15 de octubre de 2027')
        ->and(VigenciaLeyDatos::fechaEnIngles())->toBe('October 15, 2027');
});

it('formatea una fecha en español y en inglés y rechaza una fecha inválida', function () {
    expect(VigenciaLeyDatos::fechaEnEspanol('2027-10-15'))->toBe('15 de octubre de 2027')
        ->and(VigenciaLeyDatos::fechaEnIngles('2027-10-15'))->toBe('October 15, 2027')
        ->and(VigenciaLeyDatos::fechaEnEspanol('2027-01-01'))->toBe('1 de enero de 2027')
        ->and(VigenciaLeyDatos::fechaEnIngles('2027-01-01'))->toBe('January 1, 2027');

    expect(fn () => VigenciaLeyDatos::fechaEnEspanol('no-es-fecha'))->toThrow(InvalidArgumentException::class);
});

it('los textos de la 21.719 dicen que entra en vigencia en la fecha de la constante y que ya estamos preparados, en español', function () {
    $fecha = VigenciaLeyDatos::fechaEnEspanol();

    expect(trans('sitio.arcop.texto', [], 'es'))->toBe(
        'La Ley N° 21.719 da a las personas derecho a acceder, rectificar, suprimir, oponerse y pedir la portabilidad de sus datos, '
        ."y entra en vigencia el {$fecha}. En Hefesto ya estamos preparados: el Panel ARCOP ordena ese trabajo dentro de tu sistema."
    )
        ->and(trans('sitio.experiencia.privacidad_nota', [], 'es'))->toBe(
            "Entrada en vigencia de la Ley N° 21.719: {$fecha} (Ley N° 21.855). Ya estamos preparados. "
            .'Experiencia técnica, sin certificación ni garantía de cumplimiento integral.'
        )
        ->and(trans('sitio.pie.ley', [], 'es'))->toBe(
            'Los datos personales que entregas se usan solo para la finalidad que se indica en cada formulario, conforme a la Ley N° 19.628. '
            ."Ya estamos preparados para la Ley N° 21.719, que entra en vigencia el {$fecha}."
        );
});

it('los textos de la 21.719 dicen que entra en vigencia en la fecha de la constante y que ya estamos preparados, en inglés', function () {
    $fecha = VigenciaLeyDatos::fechaEnIngles();

    expect(trans('sitio.arcop.texto', [], 'en'))->toBe(
        'Law No. 21,719 gives people the right to access, rectify, delete, object to and request the portability of their data, '
        ."and enters into force on {$fecha}. At Hefesto we are already prepared: the ARCOP Panel organizes that work inside your system."
    )
        ->and(trans('sitio.experiencia.privacidad_nota', [], 'en'))->toBe(
            "Entry into force of Law No. 21,719: {$fecha} (Law No. 21,855). We are already prepared. "
            .'Technical experience, without certification or a guarantee of full compliance.'
        )
        ->and(trans('sitio.pie.ley', [], 'en'))->toBe(
            'Personal data you provide is used only for the purpose stated on each form, in accordance with Chilean Law No. 19,628. '
            ."We are already prepared for Law No. 21,719, which enters into force on {$fecha}."
        );
});

it('la portada y el pie muestran el texto nuevo con la fecha verificada y nada de la fecha vieja', function () {
    $html = (string) $this->get('/')->assertOk()->getContent();

    expect($html)->toContain(e(trans('sitio.arcop.texto', [], 'es')))
        ->and($html)->toContain(e(trans('sitio.pie.ley', [], 'es')))
        ->and($html)->toContain('Ley N° 21.719')
        ->and($html)->toContain(VigenciaLeyDatos::fechaEnEspanol())
        ->and($html)->not->toContain('1 de diciembre de 2026')
        ->and($html)->not->toMatch('/21\.719 rige/u');
});

it('la semilla de la FAQ cita la 19.628 y dice que la 21.719 entra en vigencia en la fecha de la constante', function () {
    $faq = (string) file_get_contents(base_path('config/asistente/faq.yml'));
    $fecha = VigenciaLeyDatos::fechaEnEspanol();

    expect($faq)->toContain(
        'Tratamos tus datos según la política de privacidad del portal y la Ley N° 19.628. '
        ."Ya estamos preparados para la Ley N° 21.719, que entra en vigencia el {$fecha}. "
        .'Este asistente no guarda el texto de tus preguntas; por eso te pedimos no escribir datos personales en él.'
    );
});

it('el registro de cuenta cita la 19.628 como base y se declara preparado para la 21.719', function () {
    $vista = (string) file_get_contents(resource_path('views/cuenta/registro.blade.php'));

    expect($vista)->toContain('(medidas precontractuales, conforme a la Ley N° 19.628; preparados para la Ley N° 21.719).')
        ->and($vista)->not->toContain('medidas precontractuales, Ley 21.719');
});

it('los borradores legales no dan la vigencia vieja de la 21.719 ni citan a la Agencia', function () {
    // Los borradores son de dev-6a (PR #41). Este test no es requerido: se salta mientras #41 no se fusione.
    $politica = (string) file_get_contents(resource_path('legal/borradores/politica-privacidad.md'));
    $terminos = (string) file_get_contents(resource_path('legal/borradores/terminos-servicio.md'));

    expect($politica)->toContain('15 de octubre de 2027')
        ->and($politica)->not->toContain('Agencia')
        ->and($politica)->not->toContain('1-12-2026')
        ->and($terminos)->not->toContain('Agencia');
})->group('pendiente-pr41')->skip(fn (): bool => borradoresLegalesPendientesDelPr41(), 'Pendiente del PR #41 (borradores legales, espera a César y al abogado).');
```

Rojo:
`bash $S/verificar.sh textos-sin-fecha-21719 1 --rojo '~/bin/carga-segura portal-textos-pest -- ~/.local/state/portal-textos/pest.sh tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php'`

(Rojo esperado: falta `App\Support\Legal\VigenciaLeyDatos` y los textos viejos siguen. Cuando exista la clase, el guardia debe marcar cada una de las 12 filas de la tabla (a) y ningún otro texto.)

### Cambio

1. `app/Support/Legal/VigenciaLeyDatos.php`: `final class` sin estado.
   - `public const FECHA_21719 = '2027-10-15';` (fecha ISO `AAAA-MM-DD` de entrada en vigencia de la Ley 21.719 según
     la Ley 21.855; declarar `const string` solo si `composer.json` exige PHP >= 8.3). Comentario obligatorio: es la
     **única** fecha verificada; no se cambia sin el texto oficial de la norma y su enlace en `FUENTE_21719`; no
     copiar fechas de la prensa.
   - `public const FUENTE_21719 = 'Ley 21.855, Diario Oficial 23-nov-2026, BCN idNorma 1230520: https://www.bcn.cl/leychile/navegar?idNorma=1230520';`
     (exactamente ese texto).
   - `public static function fechaEnEspanol(string $iso = self::FECHA_21719): string`: `«15 de octubre de 2027»`
     (día sin cero a la izquierda, mes en minúscula, tabla de meses propia; no depende del locale de Carbon). Si
     `$iso` no es una fecha `AAAA-MM-DD` válida (`DateTimeImmutable::createFromFormat('!Y-m-d', $iso)` con
     `getLastErrors()` limpio), lanza `InvalidArgumentException`.
   - `public static function fechaEnIngles(string $iso = self::FECHA_21719): string`: `«October 15, 2027»`, misma
     validación.
   - Los textos llevan la fecha como literal (no se tocan vistas ni llamadas a `trans`); los tests derivan la fecha
     esperada de estos formateadores, así que si la constante cambia los tests obligan a actualizar los textos.
2. `lang/es/sitio.php` y `lang/en/sitio.php`, **solo estas cadenas** (tabla (a) filas 1 a 6), con el texto exacto del
   test:
   - `arcop.texto` es: `La Ley N° 21.719 da a las personas derecho a acceder, rectificar, suprimir, oponerse y pedir la portabilidad de sus datos, y entra en vigencia el 15 de octubre de 2027. En Hefesto ya estamos preparados: el Panel ARCOP ordena ese trabajo dentro de tu sistema.`
   - `arcop.texto` en: `Law No. 21,719 gives people the right to access, rectify, delete, object to and request the portability of their data, and enters into force on October 15, 2027. At Hefesto we are already prepared: the ARCOP Panel organizes that work inside your system.`
   - `experiencia.privacidad_nota` es: `Entrada en vigencia de la Ley N° 21.719: 15 de octubre de 2027 (Ley N° 21.855). Ya estamos preparados. Experiencia técnica, sin certificación ni garantía de cumplimiento integral.`
   - `experiencia.privacidad_nota` en: `Entry into force of Law No. 21,719: October 15, 2027 (Law No. 21,855). We are already prepared. Technical experience, without certification or a guarantee of full compliance.`
   - `pie.ley` es: `Los datos personales que entregas se usan solo para la finalidad que se indica en cada formulario, conforme a la Ley N° 19.628. Ya estamos preparados para la Ley N° 21.719, que entra en vigencia el 15 de octubre de 2027.`
   - `pie.ley` en: `Personal data you provide is used only for the purpose stated on each form, in accordance with Chilean Law No. 19,628. We are already prepared for Law No. 21,719, which enters into force on October 15, 2027.`
   - Conservar el escape de comillas de cada archivo y no tocar ninguna otra clave.
3. `config/asistente/faq.yml:42`: la `respuesta` de `datos-personales` pasa a
   `Tratamos tus datos según la política de privacidad del portal y la Ley N° 19.628. Ya estamos preparados para la Ley N° 21.719, que entra en vigencia el 15 de octubre de 2027. Este asistente no guarda el texto de tus preguntas; por eso te pedimos no escribir datos personales en él.`
   Mantenerla en **una sola línea** (la Tarea 2 exige que toda línea con `21.719` lleve también `19.628`). Si la FAQ
   tiene un test que compara esta respuesta literal, ajustar solo esa comparación.
4. **No toques `resources/legal/borradores/`.** Esos dos archivos los corrige el PR #41 de dev-6a (o el PR propio que
   separe esas líneas), que espera a César y al abogado. **Este carril NO depende de #41** (dev-8a, 1-dic): mientras
   los borradores tengan el texto viejo, la guardia los excluye (`borradoresLegalesPendientesDelPr41()`) y su test va
   en el grupo `pendiente-pr41`, que se salta. Cuando #41 se fusione, los dos entran solos, sin tocar código.
5. (sin cambio: lo cubre el punto 4)
6. `tests/Feature/Sitio/SitioRedisenoTest.php:92`: **es la única comparación del literal viejo**; cambiar
   `->and($seccion)->toContain('1 de diciembre de 2026')` por
   `->and($seccion)->toContain(\App\Support\Legal\VigenciaLeyDatos::fechaEnEspanol())` y no tocar nada más de ese
   archivo.
7. `tests/Feature/Sitio/PortadaTest.php:191`: `->and($html)->toContain('Ley 21.719')` pasa a
   `->and($html)->toContain('Ley N° 21.719')` (el pie nuevo dice «Ley N°»); nada más de ese archivo.
8. `resources/views/cuenta/registro.blade.php:4`: `(medidas precontractuales, Ley 21.719).` pasa a
   `(medidas precontractuales, conforme a la Ley N° 19.628; preparados para la Ley N° 21.719).`, sin tocar nada más
   de la vista.
9. No tocar comentarios de `app/`, `docs/` ni el contenido ya cargado en la base (ver Fuera de alcance).

Verificación (cada una por `verificar.sh textos-sin-fecha-21719 1 '<comando>'`):
- `~/bin/carga-segura portal-textos-pest -- ~/.local/state/portal-textos/pest.sh tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php` → 0.
- (Retirado por el régimen del 2-dic: esta suite la corre el CI de GitHub del PR #43; queda cubierta por la verificación final `gh pr checks 43 --watch --interval 300 --fail-fast -R buguenocesar92/hefesto-portal`.)

## Tarea 2: los comentarios del código citan la ley vigente (orden de César, 1-dic: «en todos lados»)

Diagnóstico: unos 55 comentarios de `app/`, `config/`, `routes/` y `database/` dicen «(Ley 21.719, …)» como base
de lo que hace el código hoy. Entre ellos están `app/Models/Prospect.php:55` y `:74` y
`app/Maquetas/PedirCotizacion.php:34`, que encontró el barrido de Nuevo cerebro. Hoy rige la 19.628, así que
pasan a la fórmula aprobada.

### Test de aceptación (archivo nuevo `tests/Unit/Legal/CitasDeLeyEnComentariosTest.php`, tal cual)

```php
<?php

it('ningún archivo de código cita la 21.719 sin la 19.628 al lado', function () {
    $raices = ['app', 'config', 'routes', 'database', 'bootstrap'];
    $permitidos = [base_path('app/Asistente/CifrasDePrecio.php')]; // usa «Ley 21.719» como ejemplo de número
    $hallazgos = [];

    foreach ($raices as $raiz) {
        $it = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(base_path($raiz), FilesystemIterator::SKIP_DOTS));
        foreach ($it as $archivo) {
            $ruta = $archivo->getPathname();
            if (! preg_match('/\.(php|ya?ml)$/', $ruta) || in_array($ruta, $permitidos, true)) {
                continue;
            }
            foreach (file($ruta) ?: [] as $i => $linea) {
                if (preg_match('/21[.,]719/u', $linea) && ! preg_match('/19[.,]628/u', $linea)) {
                    $hallazgos[] = str_replace(base_path().'/', '', $ruta).':'.($i + 1);
                }
            }
        }
    }

    expect($hallazgos)->toBe([], "Citas de la 21.719 sin la 19.628:\n".implode("\n", $hallazgos));
});
```

Rojo:
`bash $S/verificar.sh textos-sin-fecha-21719 2 --rojo '~/bin/carga-segura portal-textos-pest -- ~/.local/state/portal-textos/pest.sh tests/Unit/Legal/CitasDeLeyEnComentariosTest.php'`

### Cambio

- Solo en comentarios (docblocks, `//` y `|` de los config):
  - `Ley 21.719` pasa a `Ley 19.628; preparado para la 21.719`, conservando lo que siga, por ejemplo
    `(Ley 19.628; preparado para la 21.719, minimización)`.
  - Si el comentario dice «la Ley 21.719 obliga/exige/trata», pasa a «la Ley 19.628 (y la 21.719, para la que nos
    preparamos) obliga/exige/trata», con la concordancia que corresponda.
  - Si la cita cruza el salto de línea (`(Ley` / `21.719)`), se junta en la misma línea para que la línea con
    `21.719` también tenga `19.628`.
- `config/asistente/faq.yml:42` ya se cambió en la Tarea 1.
- No cambies código ejecutable, nombres, cadenas visibles ni `CifrasDePrecio.php`.

Verificación (cada una con `verificar.sh textos-sin-fecha-21719 2 '<comando>'`):
- el test de arriba → 0;
- `~/bin/carga-segura portal-textos-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0;
- `./vendor/bin/pint --test` → 0.

## Verificación final

Por `verificar.sh textos-sin-fecha-21719 final '<comando>'`:
- `~/bin/carga-segura portal-textos-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0, completo y sin
  baseline nuevo.
- `./vendor/bin/pint --test` → 0.
- `gh pr checks 43 --watch --interval 300 --fail-fast -R buguenocesar92/hefesto-portal` → 0, con todos los checks en pass o skipping y `headRefOid` igual a `git rev-parse HEAD` (la suite completa, con el servicio `registry-test`, corre en el CI de GitHub; régimen del 2-dic). Antes, empujar la rama: `git push origin HEAD`.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.


## Régimen del 2-dic (enmienda del arquitecto)

Orden de César (2-dic 02:30), retransmitida por el coordinador: en el Xeon no hay carga, solo construcción de código; la
verificación pesada la hace el CI del PR en GitHub. Por eso este plan se enmienda así, sin tocar tareas ni tests:
- En local quedan solo los tests puntuales de cada tarea (archivo único, por `carga-segura`), que ya están en verde.
- Las suites por carpeta se retiran de las tareas y las cubre el CI del PR #43 (draft a `develop`).
- La verificación final de Pest pasa a ser `gh pr checks 43 --watch --interval 300 --fail-fast -R buguenocesar92/hefesto-portal`. Se consulta cada 5 minutos como mínimo; nunca `gh event listen`.
- Lo que el constructor dejó en `bloqueo.md` (fallos ajenos por el servicio `registry-test` o previos en HEAD) lo resuelve el CI:
  si allí falla un test, se corrige en ronda; no se debilita ninguno.

## Fuera de alcance

- **El contenido ya cargado en producción** (`legal_documents` y `site_contents` en la base) no cambia con este
  código: se corrige publicando versiones nuevas desde el panel (los borradores del repo son solo la semilla). Hasta
  entonces la copia vieja seguiría visible si ya se publicó. Es una acción de César en el panel, no de este plan.
- **Astro, PR #31 (`buguenocesar92/hefesto-portal`)**: trae las afirmaciones viejas y es de otro carril; sus
  fixtures deben llevar **las mismas cadenas nuevas** de la Tarea 1 (es y en, carácter por carácter): en
  `frontend-astro/src/fixtures/contenido-es.json` y `contenido-en.json`, `arcop.texto`,
  `experiencia.privacidad_nota` y `pie.ley` (hoy «Entrada en vigor general: 1 de diciembre de 2026. …», «Los datos
  personales que entregas se tratan según la Ley 21.719, …», «General effective date: December 1, 2026. …» y
  «Personal data you provide is processed under Chilean Law 21,719, …»), más la respuesta de la FAQ si la
  duplican. Verificar al integrar si su `arcop.texto` trae la fecha vieja. `frontend-astro/src/components/Legal.astro`
  dice «no está aprobado por un abogado y no rige»: se refiere al texto legal propio, no a la ley, y está bien. Ese
  carril debe reutilizar los textos de este plan y su propio guardia.
- **Los borradores legales** (`politica-privacidad.md`, `terminos-servicio.md`) siguen siendo borradores pendientes
  del abogado: este plan solo quita la vigencia vieja (1-12-2026), el proyecto de postergación y las menciones a la
  Agencia como obligación actual. El texto definitivo lo deciden César y el abogado.
- La fecha de vigencia ya está verificada (Ley 21.855); no se reabre. Si la norma cambia, se actualiza
  `VigenciaLeyDatos` con su fuente y los tests señalan los textos a ajustar.
- Actualizar `docs/superpowers/specs/2026-11-29-rediseno-sitio-design.md:118` y los comentarios de `app/` (estos
  últimos, solo por la Tarea 2).

## Crítica externa del plan

Sellado con `ARQ_CRITICA_PLAN=0`. La skill solo critica planes con DeepSeek, que no tiene saldo (402). Gemini (agy)
todavía no está integrado como crítico de planes, solo como revisor: lo agrega dev-86 (tooling). Decisión de dev-8a,
1-dic. La segunda opinión de otra casa llega en `revisar`, con la cadena `codex,gemini,copilot,claude`.

PLAN_LISTO
