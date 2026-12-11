<!-- crítica: claude (claude-fable-5-2), 2026-11-30T16:00:39-03:00 -->
Sigo: ya contrasté el plan con el repo, los ayudantes y `verificar.sh`; esta es la crítica. Esta sesión no tenía shell ni grep (el subagente tampoco), así que lo que dependía de `git`, `docker`, `python` o grep va marcado NO VERIFICADO.

## Qué sí calza con el código

- **Líneas a editar:** `composer.json:18` es `"filament/filament": "^5.10",` con ocho espacios, y `:42`, `:72-75` son lo que dice el plan. `CLAUDE.md:467` y `CHANGELOG.md:3-4` (`## Sin publicar` más línea en blanco, una sola vez) también.
- **CI y tests:** `ci.yml:116-117`, `:158-170`, `:194-202` coinciden. `AssetsDeFilamentAlineadosTest.php:15,46,58` son los tres tests citados.
- **Tests del barrido:** `ShieldGuardarRolTest.php:37-47`, `EscaladaAlCrearCuentaTest.php:56,76,94`, `UserResource.php:118-130` y `SolicitudResource.php:398` son lo descrito.
- **Entorno:** HEAD es BASE, `core.hooksPath=.githooks`, y `.superpowers/` y `*.log` están ignorados (`.gitignore:20,35`).
- **Ayudantes:** existen todos y hacen lo que el plan dice. `carga-segura` propaga el código de salida y no registra ni el comando ni `COMPOSER_AUTH`.
- **Escáneres y compuerta:** los dos aceptan `--base` (`red-team-fuzzer:569`, `universal-pattern-detector:1770,1773`). `comprobar-entrega.sh` acepta esos literales y el comando de suite sin la palabra `pest`.
- **`filament:upgrade`:** solo llama a `filament:assets`, `config:clear`, `route:clear` y `view:clear` (`UpgradeCommand::handle():16-32`, leído en el vendor del checkout principal), así que corre sin red ni base.

## Objeciones

1. **Los tres comandos de la «receta» no están escritos completos.** Paso 0.2, Tarea 1.3 y Tarea 1.4 dan nombre y subcomando por separado, y el implementador tiene que ensamblarlos; un error de comillas en `'filament/*'` o `'ext-*'` cambia lo que composer recibe. Corrección: escribir los tres literales, por ejemplo para 1.3:
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh li5122-update update 'filament/*' --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.22.2 --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'`
   Añadir además «código de salida ≠ 0 → `bloqueo.md`», porque estos tres no pasan por `verificar.sh`.

2. **La deriva previa de assets no tiene decisión y hace fallar tarde.** Si `assets-base.txt` (Paso 0.5) trae rutas fuera de `public/(js|css|fonts)/filament/`, la Tarea 2.3 se detiene recién después del update y del commit 1. Si trae rutas dentro, el rojo de la Tarea 2.1 deja de ser atribuible a 5.12.2 y el commit mezcla deriva vieja. Corrección: tras Paso 0.5 registrar
   `bash …/verificar.sh filament-5122 1 'test ! -s /home/cesar/ai-worktrees/licencias-graneros-filament5122/.superpowers/minimax/filament-5122/assets-base.txt'`
   y, si sale ≠ 0, `bloqueo.md` antes de la Tarea 1. Con CI verde en BASE (`ci.yml:165`) debería salir vacío.

3. **El rojo 2b de la Tarea 2 se apoya en otros repos.** El plan dice que los `cmp` se comprobaron «con el `public/` de dispositivos y rrhh», no con este. Los tres archivos de `public/` existen acá; su contenido frente a 5.12.2 está NO VERIFICADO. Además `cmp` sale 2 si falta un archivo, y eso también cuenta como rojo. Corrección: anteponer en el mismo literal
   `test -f vendor/filament/forms/dist/components/select.js && test -f public/js/filament/forms/components/select.js && …` (los seis archivos)
   registrado en verde aparte, y dejar el `cmp` en rojo solo por diferencia de contenido.

4. **Los escáneres del Final tienen resultado no previsto y probable bloqueo.** El diff incluye los dos `select.js` minificados de `public/js/filament/` (no terminan en `.min.js`, así que no se excluyen), y `comprobar-entrega.sh:150-163` exige que el último registro de cada escáner salga 0. Si marcan ALTO, el carril termina en `bloqueo.md` tras todo el trabajo. Corrección: que el arquitecto corra antes de sellar los dos escáneres sobre el mismo delta en un repo ya subido (el plan cita `laravel-muni-ui-foco-primario` con 5.12.2) y anote el resultado esperado. Si da 1, decidir ahora la salida en vez de dejarla al bloqueo.

5. **La verificación 3 de la Tarea 2 contradice la regla «Humos dirigidos».** La regla manda comparar todo humo con base de datos contra `suite-base.log` con `comparar.sh`, y esta verificación exige verde absoluto sin log. Si `AccesibilidadPaginasPanelTest` ya falla en BASE (NO VERIFICADO; la suite completa de BASE no se ha medido), bloquea por algo ajeno. Corrección: dejar verde absoluto solo para `AssetsDeFilamentAlineadosTest.php` (es el verde del rojo 2.1). Correr los otros tres con `> …/li5122-assets.log 2>&1; bash …/comparar.sh …/suite-base.log …/li5122-assets.log`.

6. **El humo de la Tarea 1 (verificación 8) pasa aunque el test clave esté roto en BASE.** `comparar.sh:12-13` solo mira fallos nuevos por nombre. Si `ShieldGuardarRolTest` o `EscaladaAlCrearCuentaTest` ya fallan en BASE, el humo sale 0 sin haber probado el delta de `fillForm`. Corrección: tras el Paso 0.3 registrar un verde que exija que ninguno de los dos aparezca como fallo en `suite-base.log` (con `normalizar-fallos.sh pest`), o exigir en la verificación 8 la línea `Tests:` sin `failed`.

7. **«Registrar otra vez tras el commit» no nombra cuáles.** El texto dice «las que comparan `--numstat` o `sha256` contra BASE y la de alcance». La 10 usa `sha256` pero no contra BASE. Corrección: «tras el commit, volver a registrar con el mismo literal las verificaciones 4, 5, 6 y la del paso 8 (CHANGELOG)».

8. **El piso no queda protegido por ningún test permanente.** El objetivo es «fijar el piso», y la única comprobación de `^5.12.2` es un `python3 -c` de un solo uso. Un `composer require` futuro que lo baje no rompe nada. El repo ya tiene el patrón (`tests/Unit/SymfonyMimeCveTest.php:8,28`). Corrección: agregar en la Tarea 1 un `tests/Unit/FilamentPisoSeguroTest.php` con dos aserciones, y sumarlo al alcance y a la verificación 7:
   - el `require` de `filament/filament` en `composer.json` no admite menos de 5.12.2;
   - todos los `filament/*` del lock son ≥ 5.12.2.
   
   Rojo antes del cambio, verde después. Si César prefiere no tocar tests en este carril, que quede dicho en «Fuera de alcance» como decisión.

9. **El commit 1 deja la rama en rojo.** Tras la Tarea 1, `AssetsDeFilamentAlineadosTest` y `ci.yml:165` fallan hasta el commit 2; el plan lo admite. Corrección mínima: añadir a «Fuera de alcance» que los dos commits se publican juntos y nunca se hace cherry-pick del primero solo.

10. **`post-update-cmd` no se reproduce.** Con `--no-scripts` no corren `vendor:publish --tag=laravel-assets` ni `--tag=muni-ui-filament` (`composer.json:77-81`). Con solo `filament/*` moviéndose es inocuo, y `solo-filament.py` y `TemaMuniUiAlDiaTest` lo cubren. Corrección: una línea en el Diagnóstico que lo diga, para que el implementador no lo «arregle».

11. **Afirmaciones del plan que no pude comprobar:**
    - Existencia local de `seguridad-graneros-app:php2shell-8.5.12`, `mariadb:11` y `redis:7-alpine`.
    - Versiones del lock de BASE y que ningún test lea `CLAUDE.md`, `CHANGELOG` o `^5.10` (sin grep).
    - Que `pint --dirty` salga 0 sin `.php` sucios.
    - Composer 2.11.x en `dev26`.
    
    Corrección: añadir al Paso 0 verificación 4
    `docker image inspect seguridad-graneros-app:php2shell-8.5.12 mariadb:11 redis:7-alpine > /dev/null`.
    Así una imagen faltante bloquea antes de gastar el install.

12. **Seguridad, sin cambio exigido.** `composer-privado.sh:8-11` entrega a composer el token OAuth de `gh` de `muni-graneros`, más amplio que el PAT de solo lectura del CI (`ci.yml:142-147`), y los plugins permitidos (`composer.json:98-101`) corren con él en el entorno. No se imprime ni queda en `verificacion.txt`. Riesgo residual bajo y aceptable, pero conviene que el informe final lo mencione.

CRITICA: OBJECIONES
