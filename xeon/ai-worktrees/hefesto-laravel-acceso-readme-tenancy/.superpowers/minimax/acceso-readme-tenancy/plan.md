# Plan: advertencia de tenancy en el README (sin prometer versión)

## Diagnóstico
- README.md:214-220 (`## La marca del segundo factor`) explica que `auth.two_factor_verified` guarda clase del modelo + id, pero no avisa que no hay aislamiento entre tenants. El párrafo termina en «cuenta como no verificada.» y sigue `## Sistemas con TOTP`.
- README.md:184-188: la marca de cuenta SSO (`sso_mfa_cuenta`) tiene el mismo atado clase + id.
- Con varios tenants que compartan sesión o dominio, dos cuentas con la misma clase y el mismo id compartirían la verificación.
- Lo que evita el problema es que la cookie de sesión no se comparta entre tenants (no basta con tener una base por tenant: con `SESSION_DOMAIN` común a varios subdominios la cookie se comparte).
- El login de Laravel ya mezcla cuentas con sesión compartida sin este paquete: `Illuminate\Auth\SessionGuard::getName()` (vendor/laravel/framework/src/Illuminate/Auth/SessionGuard.php) arma la clave `login_{guard}_{sha1(SessionGuard::class)}`, que incluye el guard y no el tenant, y guarda solo el id.
- tests/ReadmeTest.php ya verifica frases con `str_contains(readme(), ...)`: se sigue ese patrón.
- CHANGELOG.md: `## [Sin publicar]` → `### Seguridad` existe; la sección siguiente es `## [0.2.0]`.
- Decisión (dev-8c): la documentación NO promete una versión; dice «hasta que el paquete implemente el aislamiento por tenant».
- Estado de partida: la rama `docs/acceso-readme-tenancy` ya trae una primera versión de este cambio (commits 00289bd y 0c1f196) con la frase «hasta 0.3.0». Esta tarea lleva README, CHANGELOG y test al texto final de abajo. Base del sellado: 49e50291 (a propósito, por decisión de dev-8c: el diff revisado incluye 00289bd y 0c1f196). El sellado se hace con HEAD suelto en la base, por eso la crítica ve un worktree sin los commits; se selló con ARQ_CRITICA_PLAN=0 por esa razón (objeciones de estado git), tras corregir las demás. Texto actual del bloque en la rama (commit 0c1f196): párrafo que empieza con `**Alcance: tenancy.**`, termina en «no hay problema.» y va seguido de una línea en blanco y `## Sistemas con TOTP`.

## Patrones de diseño (Refactoring Guru)
No aplica: solo documentación.

## Tarea 1
Paso 0: el worktree ya está sobre la rama `docs/acceso-readme-tenancy` (HEAD 0c1f196). Comprueba `git symbolic-ref -q HEAD` y `grep -qF '**Alcance: tenancy.**' README.md`; si algo falla, escribe `bloqueo.md` y PARA.

Rojo: reemplazar el test de tenancy que ya está al final de tests/ReadmeTest.php (el que empieza con `it('advierte que la marca del segundo factor y la de SSO no aíslan tenants'`) por este, completo. Es un reemplazo, no un segundo test:

```php
it('advierte que la marca del segundo factor y la de SSO no aíslan tenants', function () {
    $r = readme();
    foreach ([
        'sin aislamiento entre tenants',
        'guarda solo el id bajo una clave por guard, sin tenant',
        'hasta que el paquete implemente el aislamiento por tenant',
        'cookie de sesión que no se comparte entre tenants',
    ] as $frase) {
        expect(str_contains($r, $frase))->toBeTrue("el README tiene que decir «{$frase}»");
    }
    $seccion = strpos($r, '## La marca del segundo factor');
    $aviso = strpos($r, '**Alcance: tenancy.**');
    $siguiente = strpos($r, '## Sistemas con TOTP');
    expect($seccion)->not->toBeFalse()
        ->and($aviso)->not->toBeFalse()
        ->and($siguiente)->not->toBeFalse()
        ->and($aviso)->toBeGreaterThan($seccion)
        ->and($aviso)->toBeLessThan($siguiente);
    $tramo = substr($r, $aviso, $siguiente - $aviso);
    expect(str_contains($tramo, '0.3.0'))->toBeFalse('el aviso no debe prometer una versión')
        ->and(substr_count($r, '**Alcance: tenancy.**'))->toBe(1)
        ->and(str_contains($r, 'hasta 0.3.0'))->toBeFalse();

    $c = (string) file_get_contents(dirname(__DIR__).'/CHANGELOG.md');
    $sinPublicar = strpos($c, '## [Sin publicar]');
    $anterior = strpos($c, '## [0.2.0]');
    expect($sinPublicar)->not->toBeFalse()->and($anterior)->not->toBeFalse();
    $item = substr($c, $sinPublicar, $anterior - $sinPublicar);
    expect(str_contains($item, 'sin aislamiento entre tenants'))->toBeTrue()
        ->and(str_contains($item, 'hasta que el paquete implemente el aislamiento por tenant'))->toBeTrue()
        ->and(str_contains($item, '0.3.0'))->toBeFalse('el CHANGELOG no debe prometer una versión')
        ->and(substr_count($item, '- Documentación:'))->toBe(1);
    $seg = strpos($c, '### Seguridad', $sinPublicar);
    $doc = strpos($c, '- Documentación:', $sinPublicar);
    expect($seg)->not->toBeFalse()->and($doc)->not->toBeFalse()
        ->and($doc)->toBeGreaterThan($seg)->and($doc)->toBeLessThan($anterior);
});
```

Registrar el rojo, después de cambiar el test y antes de tocar README y CHANGELOG (debe fallar contra el texto actual con «hasta 0.3.0»):
`bash $S/verificar.sh acceso-readme-tenancy 1 --rojo '~/bin/carga-segura acceso-rt -- ./vendor/bin/pest tests/ReadmeTest.php --fail-on-incomplete --fail-on-skipped'`

Verde: en README.md reemplazar TODO el párrafo que empieza con `**Alcance: tenancy.**` y termina en «no hay problema.» por exactamente este bloque único (cada frase clave queda en una sola línea; sin «0.3.0»):

```
**Alcance: tenancy.** La marca del segundo factor (`auth.two_factor_verified`) y
la de cuenta SSO (`sso_mfa_cuenta`) se atan a la clase del modelo más su id,
sin aislamiento entre tenants. Con varios tenants que compartan sesión o
dominio, dos cuentas con la misma clase y el mismo id compartirían la
verificación. El inicio de sesión de Laravel ya mezcla cuentas sin este paquete:
guarda solo el id bajo una clave por guard, sin tenant.
La marca no lo agrava ni lo corrige. Por eso no uses el paquete con tenancy de
sesión compartida hasta que el paquete implemente el aislamiento por tenant.
Con una base por tenant y una
cookie de sesión que no se comparte entre tenants (dominio propio, sin
`SESSION_DOMAIN` común a varios subdominios) no hay problema.
```

En CHANGELOG.md reemplazar el ítem «Documentación» de `### Seguridad` (bajo `## [Sin publicar]`) por exactamente:

```
- Documentación: el README advierte que la marca del segundo factor y la de SSO
  se atan a clase + id, sin aislamiento entre tenants; no usar con tenancy de
  sesión compartida hasta que el paquete implemente el aislamiento por tenant
  (con una base por tenant y una cookie de sesión que no se comparte entre
  tenants no hay problema).
```

Registrar el verde de la tarea 1 con:
`bash $S/verificar.sh acceso-readme-tenancy 1 '~/bin/carga-segura acceso-rt -- ./vendor/bin/pest tests/ReadmeTest.php --fail-on-incomplete --fail-on-skipped'`

Commit nuevo: `git commit --only -- tests/ReadmeTest.php README.md CHANGELOG.md`, mensaje en español.

## Verificación final
- El arquitecto (no el constructor) hace antes `git push -u origin docs/acceso-readme-tenancy` con el pre-push completo y `gh pr create` contra develop; el PR ya existe (#17) y la rama ya está empujada. Este paso lo corre el arquitecto tras el push. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`; P = número del PR; `GH_TOKEN="$(gh auth token --user buguenocesar92)"` en línea delante de `bash`.
- Evidencia remota del PR:
  `bash $S/verificar.sh acceso-readme-tenancy final 'gh pr checks P -R buguenocesar92/hefesto-laravel-acceso --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-laravel-acceso --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks P -R buguenocesar92/hefesto-laravel-acceso --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
- PHPStan no aplica: `phpstan.neon` analiza solo `src/` y la tarea no toca `src/`.
- `~/bin/carga-segura acceso-rt-pint -- ./vendor/bin/pint --test`
- `~/bin/carga-segura acceso-rt-audit -- composer audit`
- `~/bin/carga-segura acceso-rt-fuzz -- red-team-fuzzer .` y `~/bin/carga-segura acceso-rt-upd -- universal-pattern-detector --with-semgrep .`

## Restricciones del constructor
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Solo tocar README.md, CHANGELOG.md y tests/ReadmeTest.php. Sin docker, sin tocar el arnés, sin editar verificacion.txt a mano, sin CARGA_MAX.
- Trabajar sobre la rama `docs/acceso-readme-tenancy`; sin push ni PR.
- No inspeccionar procesos ajenos (`ps`, `pgrep` sin PID propio).
- Commit en español, sin Co-Authored-By ni atribución a la IA, con `git commit --only -- <rutas>`.

## Fuera de alcance
Cualquier cambio de código del paquete (src/, config/), tags, merge.

PLAN_LISTO
