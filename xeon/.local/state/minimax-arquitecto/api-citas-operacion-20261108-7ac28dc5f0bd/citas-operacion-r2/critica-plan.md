Revisé el plan contra el código real. Comprobé el trait `LimitadoPorElBuzon` y el limitador `correo-buzon` de develop en el worktree `api-un-rut-endurecer-20261110`, que ya los trae, y confirmé estos puntos:

- `RateLimited` arma la clave como `md5(limiterName.key)` (`vendor/laravel/framework/src/Illuminate/Queue/Middleware/RateLimited.php:78`).
- `verificar.sh` ejecuta cada comando con `bash -c` (`verificar.sh:175`), así que `<( )` y `~` funcionan.
- `tests/Pest.php:19-21` solo extiende `TestCase` en `Feature` y `Generador`, así que `uses(TestCase::class)` en `tests/Unit` no se duplica.
- El trait no declara `$tries`, por lo que el control de `hasProperty('tries')` funciona.

## Objeciones

1. **Lo más probable es que el commit de fusión se detenga en el hook (Tarea 2, paso 8).** El hook lista los archivos con `git diff --cached --name-only --diff-filter=ACMR -- '*.php'` (`.githooks/pre-commit.xeon-original:35`). En el commit de fusión eso es todo `.php` que develop cambió en 498 commits, no solo los 6 resueltos. Después corre Pint sobre todos (`:43`) y PHPStan con `--memory-limit=1G` (`:132`). El propio hook dice que con menos de 1G PHPStan "muere en los repos con Filament" (`:114`). El plan se limita a decir que "si se queda sin memoria, para", y así el worktree queda con un merge a medio hacer.
   **Corrección:** agregar un paso 7b antes del commit que reproduzca exactamente lo que hará el hook y deje evidencia:
   `bash $S/verificar.sh citas-operacion-r2 2 'mapfile -t F < <(git diff --cached --name-only --diff-filter=ACMR -- "*.php" | grep -E "^(app|config|database|routes)/"); echo "${#F[@]} archivos"; ~/bin/carga-segura citas-r2-hookphpstan -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress "${F[@]}"'`
   Antes hay que leer las rutas reales de `paths:` en `phpstan.neon` y usarlas en el `grep`. Si sale distinto de 0, el constructor para antes del commit y el coordinador decide. El plan también debe decir qué hace el coordinador en ese caso, por ejemplo hacer el commit de fusión él mismo o aplicar otra estrategia. Hoy esa salida no existe y la ronda r2 se pierde entera.

2. **Hay criterios de la Tarea 3 que no quedan en `verificacion.txt`.** Son el "`git diff 323bcfc -- app/Ferias/Citas/GestionCitasPago.php` vacío" y el "`git grep … debe quedar vacío`". Se piden como "comprueba", sin `verificar.sh`, así que la compuerta y el revisor no tienen evidencia de ninguno de los dos. Además, el `verificar.sh … 3 'git diff 323bcfc -- …'` previo sale 0 siempre y no prueba nada.
   **Corrección:** registrar los dos criterios como comandos que fallan si no se cumplen:
   - `bash $S/verificar.sh citas-operacion-r2 3 'test -z "$(git diff 323bcfc -- app/Ferias/Citas/GestionCitasPago.php)"'`
   - `bash $S/verificar.sh citas-operacion-r2 3 '! git grep -n -E "CorreoValido|EnvioDescartadoDeCita|ferias-correo-masivo|correo_por_minuto|FERIAS_CORREO_POR_MINUTO" -- <mismas rutas y exclusiones>'`

3. **Puede haber una revisión antes del CI, y la deja abierta el propio plan.** Cuando el constructor se lanza con el bucle de `minimax-construye.sh`, el arnés corre `revisar` al terminar la sesión del constructor. Eso choca con la Tarea final ("Del coordinador… Solo entonces `revisar`"): la revisión llegaría sin la evidencia de `ci-github.sh`, sin push y sin la suite de Feature. Todos los tests de la Tarea 3 que demuestran el comportamiento (reenvío con IP literal, `AvisoMasivoTest` nuevo, "con dos por minuto…") solo corren en CI.
   **Corrección:** indicar de forma explícita cómo se lanza el constructor para que no se encadene `revisar` (una sola invocación, sin el bucle del arnés), o declarar que la primera revisión saldrá CAMBIOS por falta de CI y que eso es esperado.

4. **Ninguna prueba local detecta un validador débil (Tarea 3).** `UnSoloCriterioDeCorreoTest` solo comprueba que las clases no existan y la forma del middleware. Si el constructor reemplaza `CorreoValido::esValido($correo)` por `true`, o deja `ReenviarLoteDeCitas` devolviendo `$correo` sin validar, todo lo local sigue en verde. El "rojo semántico" del Diagnóstico 4 (`usuario@[192.0.2.1]`) solo se ejercita en CI.
   **Corrección:** agregar a `UnSoloCriterioDeCorreoTest` un caso sin base de datos que pruebe la conducta, no solo la estructura. Por ejemplo, `(new ReflectionMethod(ReenviarLoteDeCitas::class, 'correoDe'))` con un doble de `OperacionDeCitas` que devuelva `'usuario@[192.0.2.1]'`, `'josé@ñandú'` y `' a@b.cl '`, y que espere `null`, `null` y `'a@b.cl'`. Si el doble no se puede armar sin base, entonces al menos un caso que afirme `NormalizadorInscripcion::elCorreoSePuedeEnviar('usuario@[192.0.2.1]') === false`, registrado en rojo contra `CorreoValido` antes del cambio. El paso 1 también debe confirmar que el método es `static` en `323bcfc` (`git show 323bcfc:app/Ferias/NormalizadorInscripcion.php`). No lo pude comprobar: el otro worktree trae otra versión del archivo.

5. **`AvisoMasivoNotificacion` valida un correo y envía otro (Tarea 3).** El plan pide `elCorreoSePuedeEnviar(trim($correo))`, pero el envío usa `routeNotificationFor('mail')` sin `trim` (`app/Notifications/AvisoMasivoNotificacion.php:218-221`). Una dirección con espacios pasa la validación y después falla en Symfony como `fallido` y no como `omitido`.
   **Corrección:** validar el mismo valor que se envía, es decir `elCorreoSePuedeEnviar($correo)` sin `trim`, de modo que un correo con espacios quede `omitido`/`direccion_invalida`. Otra opción es documentar que se conserva la conducta actual de la rama (`:118` hoy valida sin `trim`). En cualquier caso, que el plan elija una de las dos, no ambas.

6. **El import de `RitmoDeCorreoTest` es ambiguo (Tarea 3, paso 1).** "`use App\Notifications\Concerns\LimitadoPorElBuzon;` (si el archivo lo usa)" no se cumple, porque el caso prescrito escribe `\App\Notifications\Concerns\LimitadoPorElBuzon::class` con el nombre completo. PHP 8.5 avisa de los `use` sin efecto, y en `--parallel` ese aviso mata al worker.
   **Corrección:** fijar una sola forma: importar la clase y escribir `LimitadoPorElBuzon::class` en el caso, sin barra inicial.

CRITICA: OBJECIONES
