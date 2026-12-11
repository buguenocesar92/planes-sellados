<!-- crítica: claude (claude-fable-5-2), 2026-11-30T15:38:27-03:00 -->
Contrasté el plan con el código y los ayudantes: el núcleo es correcto, pero hay cuatro objeciones que corregir antes de sellar y tres menores.

## Objeciones

1. **El barrido de `fillForm` del diagnóstico es falso en su «solo» (plan:145).** `tests/Feature/UserCorreoMinusculasTest.php:60-65`, `:81-86` y `:99-103` también pasan `'roles' => [id]` a `fillForm`, sobre `CreateUser` y `EditUser`. Es el mismo `Select::make('roles')->relationship()->multiple()` de `app/Filament/Resources/UserResource.php:115-117`, así que la conclusión no cambia. El resto de `tests/` queda NO VERIFICADO (no tengo grep en esta sesión).
   - Corrección: reemplazar «solo `EscaladaDeRolesTest.php:…`» por «`EscaladaDeRolesTest.php:71,86,117,136,149,184` y `UserCorreoMinusculasTest.php:60,81,99`».
   - Corrección: agregar al Paso 0 una verificación de evidencia: `verificar.sh filament-5122 1 'grep -rn "fillForm(" tests | cut -d: -f1 | sort | uniq -c'`.
   - Corrección: en Final 1, nombrar ambos archivos como primeros sospechosos del `bloqueo.md`.

2. **El rojo de la Tarea 2 paso 1 (plan:277) pasa aunque falle la infraestructura.** `suite.sh` sale 3 si MariaDB no arranca (`suite.sh:34`) y 2 si la ruta no es Laravel (`suite.sh:16`); con `--rojo` cualquiera cuenta como rojo válido. La Tarea 1 ya lo resuelve con `piso-rojo.log`; aquí falta lo mismo.
   - Corrección: redirigir a `…/assets-rojo.log 2>&1; rc=$?; tail -n 40 …/assets-rojo.log; exit $rc`.
   - Corrección: registrar justo después, antes de `filament:upgrade`: `grep -qF "commitear public/js/filament" …/assets-rojo.log && grep -qE "Tests: +1 failed" …/assets-rojo.log`. El texto sale del mensaje de `AssetsDeFilamentAlineadosTest.php:44`; el segundo test (`:47-57`) debe seguir pasando.
   - Si falla, `bloqueo.md`.

3. **«Tarea 3» significa tres cosas distintas.** El plan:155 dice «No hay Tarea 3», el plan:340 dice «el arquitecto agrega la Tarea 3 con su test en rojo», y el plan:308 define una Tarea 3 (README y CHANGELOG).
   - Corrección en :155: «No hay tarea de código de aplicación».
   - Corrección en :340: «el arquitecto agrega una Tarea 4 con su test en rojo».

4. **Final 5 promete «árbol limpio» y no lo comprueba.** `alcance.sh:10` usa `--untracked-files=no`, así que un asset nuevo de 5.12.2 sin commitear o un archivo suelto pasan. La Tarea 2 solo mira `public/`, y antes de la Tarea 3.
   - Corrección: agregar en Final `verificar.sh filament-5122 final 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all)"'`. No hace falta filtro: `.superpowers/` está ignorado en `.gitignore:60`.

5. **(Menor) Paso 0.5 usa `git checkout -- public/` (plan:213) y la regla del plan:51-52 dice que nada hace checkout.** Un implementador literal o un guard puede detenerse ahí.
   - Corrección: `git -c core.fsmonitor= restore --worktree -- public/`, y en :51 «no cambia de rama ni hace reset».

6. **(Menor) La tabla de literales de BASE (plan:57-67) no la comprueba ninguna verificación antes del update.** No pude leer `composer.lock`: NO VERIFICADO.
   - Corrección: agregar al Paso 0 `python3 -I …/lock.py composer.lock filament/filament=v5.12.1 filament/upgrade=v5.12.1 livewire/livewire=v4.4.10 laravel/framework=v13.44.1 bezhansalleh/filament-shield=4.2.0 spatie/laravel-permission=7.4.2 muni-graneros/laravel-muni-ui=v0.19.0 muni-graneros/laravel-muni-shared=v1.24.0`.
   - Si sale 1, `bloqueo.md`.

7. **(Menor) El `python3 -I -c` del CHANGELOG (plan:327) lee y escribe sin codificación explícita.**
   - Corrección: `p.read_text(encoding=\"utf-8\")` y `p.write_text(…, encoding=\"utf-8\")`.

## Riesgo de seguridad (no bloquea)

`composer-privado.sh:8-10` entrega el token OAuth de la cuenta `muni-graneros` a composer con plugins activos (`composer.json:93-96`), y `README.md:37` dice que los paquetes del ecosistema son públicos. Si lo son, `install`/`update` no necesitan credencial; conviene que el arquitecto lo evalúe (NO VERIFICADO que sean públicos, y no leí `carga-segura`).

## Verificado y correcto

- **Ediciones exactas:** `composer.json:19` y `:37`, `README.md:34` y el ancla de `CHANGELOG.md:12` calzan con los `sed` y el script. Los numstat esperados salen por conteo manual: 16/7 para el test (base contra `PisoDeFilamentTest.esperado.php`), 1/1 para README y 7/0 para CHANGELOG.
- **Rojo de la Tarea 1:** los textos `admite 5.10.0` y `está bajo 5.12.2` salen de las líneas 41 y 58 del archivo esperado, con 2 fallos y 1 pase.
- **Citas de CI y repo:** `ci.yml:44-164`, `:133-144`, `:148`, `:152`, `:161`, `:164`, `:224` y `.gitignore:60` son correctas; `Recordatorios.php:89` y `EstadisticasDeFeria.php:119` existen como dice el plan.
- **Hook:** `.githooks/pre-commit` llama a `pre-commit.xeon-original`, que corre gitleaks, Pint y PHPStan solo sobre `app` y `tools` (`phpstan.neon:19-21`); el test no dispara PHPStan.
- **Ayudantes:** `verificar.sh`, `solo-filament.py`, `series.py`, `lock.py`, `filament-todos.py`, `audit-cero.sh` y `comparar*.sh` hacen lo que el plan dice, y `HEAD` coincide con BASE (`59f2ef1`).

## NO VERIFICADO

- El sha256 `be14dbac…` del archivo esperado.
- Los 47 assets versionados.
- Las rutas `vendor/filament/*/dist/…` (no hay `vendor/` en el worktree).
- Que `filament:upgrade` corra sin red ni base de datos.
- La imagen `seguridad-graneros-app:php2shell-8.5.12`.
- El flag `--base` de los dos escáneres.
- Composer 2.11.x en el host.
- `comprobar-entrega.sh:103`.

CRITICA: OBJECIONES
