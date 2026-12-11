Ya contrasté el plan con `verificar.sh`, `comprobar-entrega.sh`, `carga-segura`, `CHANGELOG.md`, `composer.json`, `ci.yml` y el final de `composer.lock`. Encontré dos objeciones bloqueantes y una menor. El resto del plan coincide con el código.

**Lo que está bien (comprobado):**
- `ci.yml:104-105` existe.
- Los scripts están en `composer.json:61-70` y los repositorios VCS en `composer.json:99-111`.
- Las líneas citadas de `CHANGELOG.md` son correctas: `:93`, `:113`, `:115-116`, `:118`, `:138`, `:149`.
- `plugin-api-version` está en `composer.lock:15105`.
- El phar fijado existe y `tests/js/atajos.test.cjs` existe.
- `.superpowers/` está ignorado (`.gitignore:54`), así que la verificación 5 y el `commit --only` funcionan.
- `verificar.sh --rojo` sale 0 cuando el comando falla (`verificar.sh:181-184`), y la compuerta ignora los bloques rojos (`comprobar-entrega.sh:126`).
- Como cambia `composer.lock`, la compuerta exige los dos escáneres (`comprobar-entrega.sh:170-184`), y el plan los incluye.

## Objeciones

1. **La verificación 7 va a fallar siempre por culpa de `webmozart/assert`.**
   - `webmozart/assert` 2.5.1 es la última entrada de `composer.lock` (`:15081-15094`), justo antes de `"aliases"` (`:15096`). Como `packages-dev` va después de `packages` en el lock, ese paquete es **de desarrollo**.
   - El propio diagnóstico (líneas 32-34 del plan) mide que el update lo sube a 2.6.0. Por eso la condición `if($m($a["packages-dev"])!=$m($b["packages-dev"]))` de la verificación 7 sale con 1.
   - El plan manda «no se arregla: `bloqueo.md`», así que la tarea queda bloqueada por diseño. Lo mismo pasa con cualquier `symfony/*` o polyfill que sea solo de desarrollo.
   - **Corrección:** aplicar a `packages-dev` la misma regla que a `packages`, es decir, la misma lista permitida `#^((laravel|guzzlehttp|symfony|psr)/|webmozart/assert$)#`, sin cambios de mayor y sin altas ni bajas. Basta con extraer la comprobación a una closure `$chk($a[$k],$b[$k])` y correrla para `$k` en `["packages","packages-dev"]`.
   - Además, corregir la línea 33 del diagnóstico: `webmozart/assert` es dependencia de desarrollo, no «transitiva» de producción. Y quitar la frase «si `packages-dev` cambió en algo» de la línea 149.

2. **El procedimiento para matar `carga-segura` (línea 64) puede apuntar al proceso equivocado.**
   - Varios procesos casan con `ps -eo pid,args | grep '[c]arga-segura u5r2-stan'`:
     - el `bash` de `verificar.sh` y sus subshells de la tubería `{ bash -c …; } | _con_prefijo | tee` (`verificar.sh:175`), porque sus argumentos contienen literalmente `~/bin/carga-segura u5r2-stan …`;
     - el `bash -c` que lanza el comando;
     - el propio `bash /home/cesar/bin/carga-segura u5r2-stan --` (es un script bash, `carga-segura:1`).
   - La instrucción «comprobar que la línea es esa» no dice cuál elegir. Si el implementador mata `verificar.sh`, el bloque queda abierto y la salida 65 se repite en cada llamada siguiente (`verificar.sh:148-154`), que es justo lo que el plan quiere evitar.
   - Además, el texto pide matar «el proceso hijo de `carga-segura`» pero después da el PID de `carga-segura` mismo.
   - **Corrección:** usar `ps -eo pid=,args= | awk '$2=="/home/cesar/bin/carga-segura" && $3=="u5r2-stan" {print $1}'`. Exigir que salga exactamente un PID; si sale cero o más de uno, escribir `bloqueo.md` y no matar nada. Matar ese PID (el de `carga-segura`, no un hijo) y corregir la palabra «hijo» en el texto.

3. **«No arranca en 15 minutos» no se puede verificar con lo que dice el plan.** El plan no explica cómo saber si `carga-segura` sigue esperando o si PHPStan ya está corriendo. Un PHPStan lento podría matarse por error.
   - **Corrección:** el criterio es que, pasados 15 minutos desde el `### VERIFICAR inicio`, no exista ningún proceso cuyos argumentos contengan `vendor/bin/phpstan analyse` (`ps -eo args= | grep -c '[v]endor/bin/phpstan analyse'` da 0). Si PHPStan ya arrancó, no se mata.

CRITICA: OBJECIONES
