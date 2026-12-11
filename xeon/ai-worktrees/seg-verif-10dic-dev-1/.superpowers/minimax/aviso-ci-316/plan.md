# Plan: los dos tests que dejaron en rojo el CI del PR #316

Rama `feature/claude-aviso-denunciante-20261124`, worktree `~/ai-worktrees/seg-aviso-denunciante`. `origin/develop`
(#356-#361) ya está fusionado en la rama por merge. Solo cambian dos archivos de test; producción no se toca.

## Diagnóstico

Job «Pint + Pest» del PR #316 (2 fallos de 8.576).

1. `tests/Feature/Publico/AvisoAgrupadoParaElVecinoTest.php:114` — «The expected [App\Mail\AvisoAlVecino] mailable was
   not queued». Reproducido en local, determinista (1 failed, 37 passed).
   - El test crea el aviso con `denunciaDe()` (`tests/Pest.php:170`, sin correo) y le pone el correo DESPUÉS, con
     `forceFill(['reportante_correo' => ...])->save()` (líneas 94 y 109).
   - #316 exige la prueba del consentimiento: `app/Listeners/AvisarAlVecino.php:107` corta con
     `OmitidoSinConsentimiento` si `aviso_correo_consentido_en` es `null` (Ley 21.719, spec 2026-11-24).
   - La fábrica solo la pone sola si el correo viene al crear (`database/factories/IncidenteFactory.php:56-64`,
     `afterMaking`); un `forceFill` posterior no pasa por ahí.
   - En producción las dos columnas se escriben juntas (`app/Services/Publico/RegistroDeDenunciaCiudadana.php:278-282`)
     y la migración `2026_11_25_140000_agregar_consentimiento_correo_a_incidentes.php:31-36` rellena lo ya existente.
     Un aviso con correo y sin consentimiento no existe fuera de este test.
   - Conclusión: no es un bug de #316 en el aviso agrupado; es la preparación del test, que arma un estado que el
     producto ya no produce. Corresponde que la preparación dé el consentimiento.
   - Efecto colateral en la línea 94: el test «agrupar no le manda al vecino un correo…» hoy pasa por el motivo
     equivocado (sin consentimiento no sale nada, agrupe o no). Con el consentimiento puesto vuelve a probar lo que
     dice: que es `estaAgrupado()` (`AvisarAlVecino.php:81`) lo que calla el correo.

2. `tests/Feature/Proximidad/DeteccionDeProximidadTest.php:148`, caso `'59 s' => [59, 1]` — «actual size 0 matches
   expected size 1». En local pasa: es una carrera con el reloj real. La línea 146 guarda
   `now()->subSeconds(59)` (la columna guarda segundos enteros) y la detección compara contra un `now()` posterior con
   `frescura_s = 60` (`app/Support/Despacho/Proximidad/ConfiguracionDeProximidad.php:63-66`): si entre medio cambia el
   segundo, la antigüedad pasa de 60 y no avisa. Con 5 procesos en paralelo en el CI el margen se agota. Mismo arreglo
   que `tests/Feature/SaludDeAvisosTest.php` en develop (commit d2e650ef): congelar el reloj en el test.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos preparaciones de test.

## Tarea 1: el aviso agrupado prepara el correo con su consentimiento

Constructor: fable.

Archivo: `tests/Feature/Publico/AvisoAgrupadoParaElVecinoTest.php` (único).

Rojo primero (ya existe, no se escribe test nuevo): registrar el fallo actual ANTES de editar con
`bash $S/verificar.sh aviso-ci-316 1 --rojo '<comando pest de abajo, solo este archivo>'`.

Cambio:

- Agregar al final del archivo, junto a `telefonoSuscritoA()`, este helper:

```php
/**
 * El correo de un vecino que marcó la casilla: la dirección y la prueba del
 * consentimiento van juntas, como las escribe la denuncia. Sin la fecha
 * `AvisarAlVecino` no encola nada y ninguna de las dos pruebas del correo
 * probaría nada.
 */
function correoConsentidoEn(Incidente $aviso): void
{
    $aviso->forceFill([
        'reportante_correo' => 'vecino@example.test',
        'aviso_correo_consentido_en' => now(),
        'aviso_correo_version' => 'prueba',
    ])->save();
}
```

- Reemplazar las DOS líneas `$mio->forceFill(['reportante_correo' => 'vecino@example.test'])->save();` (94 y 109) por
  `correoConsentidoEn($mio);`.
- En el test «agrupar no le manda al vecino un correo ni un push de «Cerrado»», justo después de
  `telefonoSuscritoA($mio);` y antes de `agrupar(...)`, agregar la guarda que impide que vuelva a pasar por el motivo
  equivocado:

```php
    expect($mio->refresh()->aviso_correo_consentido_en)->not->toBeNull();
```

- Ninguna aserción existente se quita ni se afloja. `Mail::assertQueued(AvisoAlVecino::class)` (línea 114),
  `Mail::assertNothingOutgoing()` y las dos de `Queue` quedan tal cual.

Tests de aceptación: los 11 tests del archivo en verde, en particular «control: un aviso que se cancela sin agrupar sí
avisa al correo y al push» y «agrupar no le manda al vecino un correo ni un push de «Cerrado»».

Verificación (con `bash $S/verificar.sh aviso-ci-316 1 '<comando>'`):

```bash
flock /home/cesar/ai-worktrees/_planes/seg-suite.lock bash -c '. /home/cesar/ai-worktrees/_planes/seg-aviso/env.sh && export REDIS_PORT=16413 && nice -n 10 ./vendor/bin/pest --compact tests/Feature/Publico/AvisoAgrupadoParaElVecinoTest.php'
./vendor/bin/pint --test tests/Feature/Publico/AvisoAgrupadoParaElVecinoTest.php
```

Commit: `git commit --only -m 'test(vecino): el aviso agrupado prepara el correo con su consentimiento' -- tests/Feature/Publico/AvisoAgrupadoParaElVecinoTest.php`,
con cuerpo que explique el porqué (el consentimiento de #316), en español, sin atribución a IA, sin `--no-verify`.

## Tarea 2: la frontera de frescura de la proximidad no depende del reloj real

Constructor: fable.

Archivo: `tests/Feature/Proximidad/DeteccionDeProximidadTest.php` (único).

Cambio: en el test «(4) con la posición en vivo más vieja que frescura_s no avisa» (línea 143), como PRIMERA línea del
cuerpo, antes de `proxTurnoLibre(...)`:

```php
    // Reloj fijo: la posición se guarda en segundos enteros y la detección
    // compara con un `now()` posterior; con el reloj real, a 59 s de una
    // frontera de 60 s bastaba un cambio de segundo para no avisar.
    $this->travelTo(now()->startOfSecond());
```

Nada más cambia: los dos casos (`'61 s' => [61, 0]`, `'59 s' => [59, 1]`) y la aserción de la línea 148 quedan
iguales. No se toca `app/`.

No hay rojo determinista que registrar (el fallo es una carrera con el reloj): se deja dicho en el cuerpo del commit.

Tests de aceptación: el archivo completo en verde, 5 corridas seguidas del test de la frontera.

Verificación (con `bash $S/verificar.sh aviso-ci-316 2 '<comando>'`):

```bash
flock /home/cesar/ai-worktrees/_planes/seg-suite.lock bash -c '. /home/cesar/ai-worktrees/_planes/seg-aviso/env.sh && export REDIS_PORT=16413 && nice -n 10 ./vendor/bin/pest --compact tests/Feature/Proximidad/DeteccionDeProximidadTest.php'
flock /home/cesar/ai-worktrees/_planes/seg-suite.lock bash -c '. /home/cesar/ai-worktrees/_planes/seg-aviso/env.sh && export REDIS_PORT=16413 && for i in 1 2 3 4 5; do nice -n 10 ./vendor/bin/pest --compact --filter="frescura_s" tests/Feature/Proximidad/DeteccionDeProximidadTest.php || exit 1; done'
./vendor/bin/pint --test tests/Feature/Proximidad/DeteccionDeProximidadTest.php
```

Commit: `git commit --only -m 'test(proximidad): congela el reloj en la frontera de frescura' -- tests/Feature/Proximidad/DeteccionDeProximidadTest.php`,
con el porqué en el cuerpo, en español, sin atribución a IA, sin `--no-verify`.

## Tarea 3: verificación del área y escáneres

Sin cambios de código. Sobre el último commit, registrar con `bash $S/verificar.sh aviso-ci-316 3 '<comando>'` y, las
mismas, con `final`:

```bash
flock /home/cesar/ai-worktrees/_planes/seg-suite.lock bash -c '. /home/cesar/ai-worktrees/_planes/seg-aviso/env.sh && export REDIS_PORT=16413 && nice -n 10 ./vendor/bin/pest --compact tests/Feature/Vecino tests/Feature/Publico tests/Feature/Proximidad/DeteccionDeProximidadTest.php tests/Feature/AvisoAlVecinoPorCorreoTest.php tests/Feature/DocumentacionAlDiaTest.php'
flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
./vendor/bin/pint --test app tests
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Todo sale 0. Si algo de `tests/Feature/Vecino` o `tests/Feature/Publico` falla por una causa distinta de las dos de
este plan, NO se arregla acá: se deja el fallo registrado y se reporta.

## Fuera de alcance

Cualquier archivo de `app/`, `database/`, `config/`, `resources/`; `tests/Pest.php` y la fábrica; aflojar o quitar
aserciones; `phpunit.xml` (skip-worktree con base propia); CHANGELOG (no hay cambio de comportamiento del producto);
los contenedores `seg-aviso-db` y `seg-aviso-redis` (los levanta y los baja el arquitecto); cualquier contenedor de
otro carril; `env.sh`; push, PR, `gh`, `pkill -f`, `migrate:fresh` fuera de la base propia, `reset`, `rebase`,
`stash`, cambiar de rama; la skill y sus scripts.

PLAN_LISTO
