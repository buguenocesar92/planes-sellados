# Plan r5: el poder ARCOP no se guarda cuando actúa el titular (bloqueante de la etiqueta 0.24.1, Seguridad)

Repo: `laravel-muni-ui`, worktree `/home/cesar/ai-worktrees/laravel-muni-ui-foco-primario`, rama
`bugfix/claude-foco-boton-primario-20261130` (PR #57 en `Graneros-Municipalidad/laravel-muni-ui`, base `develop`,
versión 0.24.1 sin publicar). Zona sensible: identidad, archivos y datos personales (Ley 21.719).

**Por qué existe este slug.** La crítica de `codex-idor-throttle-r4` (objeción 7) dejó como **bloqueante de la etiqueta
0.24.1** un hueco no probado. Con `solicitante = titular`, el campo `acreditacion_path` está oculto y
`rutaDeAcreditacion()` entrega lo que traiga `$data['acreditacion_path']` sin mirar quién es el solicitante. Además
dejó un docblock fuera de lugar en la misma página. Este slug cierra ambas cosas. Los slugs `codex-idor-throttle`, `-r2`,
`-r3`, `-r4` y `-r4b` no se tocan.

**Orden y dependencia: este plan corre DESPUÉS de que termine `codex-idor-throttle-r4b`**, que reemplaza a r4 (r4 se
detuvo con un rojo falso). r4b rehace la evidencia del código ya publicado, y su paso final exige que el HEAD local sea
igual a la cabeza del PR #57. Si r5 commitea antes, r4b falla. Antes de empezar (paso 0), correr exactamente:

```bash
V4=.superpowers/minimax/codex-idor-throttle-r4b/verificacion.txt
grep '^### VERIFICAR inicio tarea=final ' "$V4" | tail -1 | grep -q 'ci-github.sh' \
  && grep '^### VERIFICAR ' "$V4" | tail -1 | grep -qE '^### VERIFICAR fin tarea=final rojo=0 exit=0$' \
  && test "$(git -c core.fsmonitor= rev-parse HEAD)" = 78946a36b7a25c09d523aa8961b07f3e62f88791 \
  && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)"
```

Si sale distinto de 0, escribir `bloqueo.md` («r4b sin terminar o HEAD distinto de la base») y parar.

**Base de este plan: `78946a36b7a25c09d523aa8961b07f3e62f88791`** (HEAD al escribirlo; r4b no agrega commits).

**Reglas del entorno (César).** El CI/CD del Xeon está apagado. En el Xeon no se corren suites completas, E2E, builds
ni Docker: en local solo el test puntual de cada tarea, siempre por `~/bin/carga-segura`. La verificación pesada (Pint
+ PHPStan nivel 8 + Pest completo, `.github/workflows/ci.yml`) la hace el CI del PR #57 en GitHub, después de que el
arquitecto empuje.

## Zona sensible: sí

Lo construye **Codex (desde el 10-dic) o sonnet** con el lanzador; **nunca MiniMax**. Revisa otra casa (Opus).

## Cómo se corre cada verificación (obligatorio)

**Se corre una verificación a la vez, desacoplada de tu shell, y se espera hasta su `fin`.** Tu shell corta a los 10
minutos los comandos en primer plano, y `carga-segura` puede tenerlos en cola más tiempo. Por eso **cada** comando
`verificar.sh` de este plan se lanza así, con el comando literal en el lugar indicado, y el siguiente no se lanza hasta
ver el `fin` del anterior:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/codex-idor-throttle-r5
V=$D/verificacion.txt
# Llamada 1 (lanzar; el estado queda en archivos porque las variables no sobreviven entre llamadas):
grep -c '^### VERIFICAR fin ' "$V" 2>/dev/null > $D/.antes || true; [ -s $D/.antes ] || echo 0 > $D/.antes
setsid -w nohup bash $S/verificar.sh codex-idor-throttle-r5 <N|final> [--rojo] '<comando literal>' >> $D/lanzamientos.log 2>&1 < /dev/null & echo $! > $D/.pid
# Llamadas siguientes (cada una de menos de 10 minutos). Redefinir S, D y V en cada llamada. Si el proceso sigue vivo
# al vencer el timeout (salida 124), repetir ESTA línea; no pasar a la comprobación mientras viva:
timeout 540 bash -c "while kill -0 \$(cat $D/.pid) 2>/dev/null; do sleep 20; done"
# Cuando ya no vive (kill -0 falla):
ahora=$(grep -c '^### VERIFICAR fin ' "$V" 2>/dev/null || true); ahora=${ahora:-0}
[ "$ahora" -gt "$(head -1 $D/.antes)" ] || { tail -20 $D/lanzamientos.log >> $D/bloqueo.md; exit 1; }   # sin fin nuevo: bloqueo y parar
fin=$(grep '^### VERIFICAR fin ' "$V" | tail -1); printf '%s\n' "$fin"
# Sin --rojo se exige que termine en " rojo=0 exit=0"; con --rojo, en " rojo=1 exit=1".
# Si no coincide: copiar el último bloque de $V a $D/bloqueo.md y terminar sin lanzar el comando siguiente.
```

- Se espera sin tope total, porque la cola puede tardar. Cada espera parcial dura menos de 10 minutos y se repite.
- Nunca se lanzan dos verificaciones sin que la anterior haya escrito su `fin`. `verificacion.txt` solo se anexa: nunca
  se edita, renombra ni borra.
- Sin Docker. Sin subir ni exportar `CARGA_*`. Nunca `pkill -f`.
- Cualquier verificación con un resultado distinto del esperado: escribir `bloqueo.md` con la salida y terminar, sin
  improvisar arreglos.

## Diagnóstico

- `src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php:141-146`: `rutaDeAcreditacion(array $data)`
  devuelve `trim($data['acreditacion_path'])` sin mirar el solicitante. Su docblock (`:137`) promete «`null` cuando
  actúa el titular», pero eso solo se cumple si el formulario no manda el campo.
- `CreateSolicitud.php:84` ya calcula `$solicitante = Solicitante::from(...)`. `:116` llama a
  `$this->rutaDeAcreditacion($data)`.
- `src/Filament/Privacidad/SolicitudResource.php:250-251`: el `FileUpload` `acreditacion_path` es `visible`/`required`
  solo si `exigeAcreditacion()`, es decir, si el solicitante no es `Solicitante::Titular` (`:384-387`). Que un campo
  oculto no llegue a `$data` es un comportamiento de Filament que no está probado en este repo.
- `vendor/muni-graneros/laravel-muni-shared/src/Privacidad/Solicitudes.php:230-236` (`acreditacionDe()`): cuando el
  solicitante es el titular, **guarda la ruta que reciba** (`return $ruta === '' ? null : $ruta;`). No la descarta.
  Con una ruta guardada aparece la acción «Descargar el poder» (`tests/PanelArcopTest.php:692`). Si una ruta inyectada
  llegara al servicio, el resultado sería el mismo IDOR que r1-r4 cerraron para apoderados y representantes. El cambio
  del servicio queda fuera de alcance porque es otro repo (ver «Fuera de alcance»).
- `CreateSolicitud.php:148-162`: el docblock de `rechazar()` («Traduce una negativa del módulo…», con `@throws Halt`)
  quedó encima del docblock de `llavesDeIntentos()` (`:163-168`). `rechazar()` (`:228`) quedó sin documentar. PHP toma
  como doc comment de `llavesDeIntentos()` el bloque inmediatamente anterior a ella (`:163-168`), así que el bloque
  `:148-162` es código muerto.
- Tests existentes del mismo tema: `tests/PanelArcopTest.php:770-833` (bloque «ruta manipulada», helper
  `altaDeApoderadaCon()` en `:783`, constante `RUTA_DE_OTRO_EXPEDIENTE` en `:780`). El archivo termina en `:833`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es una guarda de una línea en un método privado y mover un
  docblock. No hay tres casos ni hay acoplamiento que resolver.

## Datos de cliente: no

El plan no lleva datos de vecinos: solo código, tests con datos ficticios y comandos.

## Tarea 1: con el titular, la página descarta la ruta del poder aunque le llegue

**1a. Tests (primero).** Anexar al final de `tests/PanelArcopTest.php` (después de la línea 833, con una línea en
blanco antes) exactamente este bloque:

```php

/*
 * Con el titular, el campo del poder está oculto, y que Filament no envíe un
 * campo oculto es un detalle del formulario. El servicio de muni-shared guarda
 * la ruta que reciba también para el titular, y con una ruta guardada aparece
 * «Descargar el poder». Por eso la página la descarta ella misma: la guarda no
 * depende de cómo arme el estado el formulario.
 */

it('con el titular, una ruta inyectada en el campo oculto del poder no se guarda', function () {
    Storage::fake('evidencia');
    Storage::disk('evidencia')->put(RUTA_DE_OTRO_EXPEDIENTE, '%PDF-1.4 poder de otro expediente');
    $vecina = vecino();

    $this->actingAs($this->resolutora);

    livewire(CreateSolicitud::class)
        ->fillForm([
            'titular_id' => $vecina->id,
            'tipo' => TipoDeSolicitud::Acceso->value,
            'detalle' => 'Lo pide el propio titular.',
            'credencial' => (string) $vecina->padron,
            'solicitante' => Solicitante::Titular->value,
        ])
        ->set('data.acreditacion_path', ['manipulada' => RUTA_DE_OTRO_EXPEDIENTE])
        ->call('create')
        ->assertHasNoFormErrors();

    expect(Solicitud::query()->sole()->acreditacion_path)->toBeNull()
        ->and(Solicitud::where('acreditacion_path', RUTA_DE_OTRO_EXPEDIENTE)->exists())->toBeFalse();
});

it('la página descarta la ruta del poder cuando actúa el titular aunque le llegue', function () {
    Storage::fake('evidencia');
    Storage::disk('evidencia')->put(RUTA_DE_OTRO_EXPEDIENTE, '%PDF-1.4 poder de otro expediente');
    $vecina = vecino();

    $this->actingAs($this->resolutora);

    // Se salta el formulario a propósito: es lo que llegaría si un día el campo
    // oculto viajara en el estado, u otra vía de entrada armara `$data`.
    $pagina = livewire(CreateSolicitud::class)->instance();

    (new ReflectionMethod($pagina, 'handleRecordCreation'))->invoke($pagina, [
        'titular_id' => $vecina->id,
        'tipo' => TipoDeSolicitud::Acceso->value,
        'detalle' => 'Lo pide el propio titular.',
        'credencial' => (string) $vecina->padron,
        'solicitante' => Solicitante::Titular->value,
        'acreditacion_path' => RUTA_DE_OTRO_EXPEDIENTE,
    ]);

    expect(Solicitud::query()->sole()->acreditacion_path)->toBeNull();
});
```

No se agregan `use`: `ReflectionMethod` es global, y `Storage`, `Solicitud`, `Solicitante`, `TipoDeSolicitud`,
`CreateSolicitud` y `livewire` ya se importan en `tests/PanelArcopTest.php:3-37`.

**1b. Rojo** (con la plantilla). Solo el segundo test es rojo por construcción, porque hoy la página entrega la ruta al
servicio y el servicio la guarda. El primero puede pasar ya: Filament no deshidrata los campos ocultos. Queda como
candado de ese comportamiento.

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r5 1 --rojo 'out=$(~/bin/carga-segura r5-titular-rojo -- vendor/bin/pest tests/PanelArcopTest.php --colors=never --filter="descarta la ruta del poder" 2>&1 | sed "s/\x1b\[[0-9;]*m//g"); printf "%s\n" "$out"; printf "%s" "$out" | grep -qE "Tests:[[:space:]]+1 failed" && printf "%s" "$out" | grep -qE "poder-de-otro-expediente\.pdf.{1,2} is null" && exit 1; exit 0'
```

Esperado: `exit=1` del bloque `--rojo`: Pest informa exactamente `1 failed` y la única causa de rojo aceptada es `Failed asserting that 'acreditaciones/poder-de-otro-expediente.pdf' is null` (el comando lo busca con el patrón `poder-de-otro-expediente\.pdf.{1,2} is null`, sin comilla simple). Un `Halt`, una `ReflectionException`, un panel sin resolver o el tope del limitador no cuentan como rojo. Si sale 0 (el test pasa sin el arreglo,
o el error es otro), escribir `bloqueo.md` y parar.

**1c. Código.** En `src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php`:

- `:116`: `$this->rutaDeAcreditacion($data),` pasa a `$this->rutaDeAcreditacion($data, $solicitante),`.
- `:136-146`: reemplazar el docblock y el método completos por:

```php
    /**
     * Ruta del documento de representación, o `null` cuando actúa el titular.
     *
     * Con el titular se descarta cualquier ruta que llegue, aunque el
     * formulario oculte el campo: que Filament no envíe un campo oculto es un
     * detalle del formulario, y `Solicitudes::registrar()` guarda la ruta que
     * reciba también para el titular. Con una ruta guardada aparece «Descargar
     * el poder», y esa sería la vía al documento de otro expediente.
     *
     * @param  array<string, mixed>  $data
     */
    private function rutaDeAcreditacion(array $data, Solicitante $solicitante): ?string
    {
        if (! $solicitante->exigeAcreditarRepresentacion()) {
            return null;
        }

        $ruta = trim((string) ($data['acreditacion_path'] ?? ''));

        return $ruta === '' ? null : $ruta;
    }
```

**1d. Verde** (con la plantilla, uno por vez):

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r5 1 'out=$(~/bin/carga-segura r5-titular-verde -- vendor/bin/pest tests/PanelArcopTest.php --colors=never --fail-on-skipped --filter="campo oculto del poder|descarta la ruta del poder" 2>&1 | sed "s/\x1b\[[0-9;]*m//g"); printf "%s\n" "$out"; printf "%s" "$out" | grep -qE "Tests:[[:space:]]+2 passed"'
bash $S/verificar.sh codex-idor-throttle-r5 1 '~/bin/carga-segura r5-arcop-verde -- vendor/bin/pest tests/PanelArcopTest.php --colors=never --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh codex-idor-throttle-r5 1 'php vendor/bin/pint --test src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php tests/PanelArcopTest.php'
```

Si el `pint --test` falla **solo** porque pide `use ReflectionMethod;` en `tests/PanelArcopTest.php`, correr
`php vendor/bin/pint tests/PanelArcopTest.php` (sin `--test`). Después comprobar con
`git -c core.fsmonitor= diff -- tests/PanelArcopTest.php` que, además de los dos tests, lo único agregado sea esa línea
`use`, y volver a correr la verificación de Pint. Si Pint cambia cualquier otra cosa, `bloqueo.md` y parar.

**1e. Commit:**

```bash
git -c core.fsmonitor= add -- src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php tests/PanelArcopTest.php
git -c core.fsmonitor= commit --only -m "fix(arcop): la ruta del poder se descarta cuando actúa el titular" -- src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php tests/PanelArcopTest.php
```

## Tarea 2: el docblock de `rechazar()` vuelve a su método

En `CreateSolicitud.php`: **cortar** el bloque de `:148-162` (desde `    /**` hasta `     */`, el que empieza «Traduce
una negativa del módulo» y termina en `@throws Halt`), sin las líneas en blanco que lo rodean (la de arriba queda separando `rutaDeAcreditacion()` de `llavesDeIntentos()`), y **pegarlo** sin cambiar
una letra inmediatamente encima de `    private function rechazar(string $titulo, string $mensajeDelModulo): never`. Los
números de línea son los de la base. Después de la Tarea 1 se desplazan, así que hay que ubicar los bloques por su
texto. No cambia ningún otro byte.

Verificación (con la plantilla, uno por vez):

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r5 2 'php -r '"'"'require "vendor/autoload.php"; $c = Muni\Ui\Filament\Privacidad\SolicitudResource\Pages\CreateSolicitud::class; $r = (string) (new ReflectionMethod($c, "rechazar"))->getDocComment(); $l = (string) (new ReflectionMethod($c, "llavesDeIntentos"))->getDocComment(); exit(str_contains($r, "Traduce una negativa del módulo") && str_contains($r, "@throws Halt") && str_contains($l, "Las dos llaves del limitador") && ! str_contains($l, "Traduce") ? 0 : 1);'"'"''
bash $S/verificar.sh codex-idor-throttle-r5 2 'test "$(grep -c "Traduce una negativa del módulo" src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php)" -eq 1 && test "$(grep -c "^     \* @throws Halt$" src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php)" -eq 1'
bash $S/verificar.sh codex-idor-throttle-r5 2 'test "$(git -c core.fsmonitor= diff --numstat -- src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php | cut -f1,2)" = "$(printf "15\t15")"'
bash $S/verificar.sh codex-idor-throttle-r5 2 'php vendor/bin/pint --test src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php'
```

El tercer comando se corre **antes** del commit: comprueba que el diff sin commitear solo mueve las 15 líneas del docblock. Si `numstat` da otro número, escribir `bloqueo.md` con
`git -c core.fsmonitor= diff` y parar.

Commit:

```bash
git -c core.fsmonitor= commit --only -m "docs(arcop): el docblock de rechazar() vuelve a su método" -- src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php
```

## Tarea 3: CHANGELOG

En `CHANGELOG.md`, dentro de `## [Sin publicar]` → `### Seguridad`, agregar al final de esa subsección exactamente este ítem (6 líneas). Va pegado al
último ítem de `### Seguridad` (`CHANGELOG.md:67-72`), sin línea en blanco adicional entre los dos:

```markdown
- **El poder ARCOP tampoco se guarda cuando actúa el titular.** Con el titular el campo del poder está oculto, pero
  la página entregaba al módulo cualquier ruta que le llegara, y `Solicitudes::registrar()` la guarda también para
  el titular: con ella aparecía «Descargar el poder». Ahora `rutaDeAcreditacion()` devuelve `null` siempre que el
  solicitante es el titular, sin depender de que Filament no envíe un campo oculto. Candado: en
  `PanelArcopTest`, un test que llama a la página directamente (rojo sin el arreglo) y otro que fija que Filament no
  envía el campo oculto.
```

Verificación y commit:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r5 3 'sec=$(awk "/^## \\[Sin publicar\\]/{p=1;next} /^## \\[/{p=0} p" CHANGELOG.md); seg=$(printf "%s\n" "$sec" | awk "/^### Seguridad/{p=1;next} /^### /{p=0} p"); printf "%s" "$seg" | grep -q "tampoco se guarda cuando actúa el titular" && printf "%s" "$seg" | grep -q "rutaDeAcreditacion()"'
bash $S/verificar.sh codex-idor-throttle-r5 3 'test "$(git -c core.fsmonitor= diff -U0 -- CHANGELOG.md | grep -c "^+[^+]")" -eq 6 && test "$(git -c core.fsmonitor= diff -U0 -- CHANGELOG.md | grep -c "^-[^-]")" -eq 0'
git -c core.fsmonitor= commit --only -m "docs(changelog): el poder ARCOP no se guarda cuando actúa el titular" -- CHANGELOG.md
```

## Verificación final

### Paso 1: alcance y escáneres (lo hace el constructor, uno por uno)

Cualquier salida distinta de 0 (1 = hallazgo alto; otra = error de la herramienta): escribir `bloqueo.md` con la salida
y terminar, sin corregir.

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r5 final 'test "$(git -c core.fsmonitor= diff --name-only 78946a36b7a25c09d523aa8961b07f3e62f88791 HEAD | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php tests/PanelArcopTest.php "'
bash $S/verificar.sh codex-idor-throttle-r5 final 'test "$(git -c core.fsmonitor= rev-list --count 78946a36b7a25c09d523aa8961b07f3e62f88791..HEAD)" -eq 3'
bash $S/verificar.sh codex-idor-throttle-r5 final 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)"'
bash $S/verificar.sh codex-idor-throttle-r5 final 'red-team-fuzzer --base 78946a36b7a25c09d523aa8961b07f3e62f88791 .'
bash $S/verificar.sh codex-idor-throttle-r5 final 'universal-pattern-detector --with-semgrep --base 78946a36b7a25c09d523aa8961b07f3e62f88791 .'
```

Con esto el constructor **termina**: no empuja nada.

### Paso 2: CI del PR #57 en verde (lo hace el arquitecto)

El arquitecto empuja la rama y anexa, con el mismo `verificar.sh … final`, el comando de `ci-github.sh` sobre el HEAD
publicado. Exige `rc=0` y los cuatro jobs en `success`: `Pint + PHPStan + Pest`, `Catálogo`, `Livewire 3` y `Secretos
(gitleaks)`. Es el mismo comando de r4, cambiando el slug. Después corre `claude-arquitecto.sh revisar
codex-idor-throttle-r5`. Recién con eso aprobado se puede fusionar #57 y etiquetar 0.24.1, siempre tras un merge
verificado.

## Fuera de alcance

- **`laravel-muni-shared`**: que `Solicitudes::acreditacionDe()` descarte la ruta cuando actúa el titular es la
  corrección de raíz. Va en otro slug y en otro repo (paquete compartido, lo publica César). Este slug solo pone la
  guarda en la página.
- No tocar `SolicitudResource.php` (el `FileUpload`, su visibilidad ni `preventFilePathTampering()`), `acreditacion()`,
  el limitador (llaves, tope, ventana) ni otros métodos de `CreateSolicitud.php` fuera de los dos cambios de las Tareas
  1 y 2.
- No tocar el párrafo de entrada de `## [Sin publicar]` de `CHANGELOG.md` (`:17-18`): el resumen de 0.24.1 lo ajusta el
  arquitecto al etiquetar.
- No tocar los tests existentes de `tests/PanelArcopTest.php`: solo se anexan los dos nuevos al final.
- No tocar los slugs `codex-idor-throttle`, `-r2`, `-r3`, `-r4` ni `-r4b` (ni sus `verificacion.txt`, `bloqueo.md` ni
  espejos), `~/.claude`, el arnés, `verificar.sh`, `proveedores.sh` ni variables `CARGA_*`.
- No tocar `.env*` ni `.githooks`. No habilitar workflows ni cambiar ajustes del repo u organización en GitHub.
- Sin push, PR, merge ni tag. Sin Docker, suites completas, E2E ni builds locales. Sin `composer update`/`require`.
  Sin `git add -A`/`git add .`. Sin `--no-verify`, `SKIP_*` ni `*_OMITIR`. Si un hook rechaza, `bloqueo.md` y parar.
- Nada de `exec()`, `shell_exec()`, `system()`, `passthru()` ni backticks en PHP.
- Commits sin ninguna atribución a IA (sin `Co-Authored-By`).

PLAN_LISTO
