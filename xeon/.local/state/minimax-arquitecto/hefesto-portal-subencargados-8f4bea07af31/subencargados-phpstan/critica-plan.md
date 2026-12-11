Revisé el plan contra el código. El diagnóstico es correcto, pero hay tres huecos que un implementador que lo siga al pie de la letra no sabría resolver.

**Lo que confirmé:**
- `app/Support/Legal/ServiciosQueRecibenDatos.php:117` tiene exactamente `$estado = $columnas[array_key_last($columnas)] ?? '';`.
- `$columnas` ya pasa por `array_values` (líneas 113-116).
- `phpstan.neon` está en nivel 8, con Larastan y sin baseline.
- `~/.local/state/portal-pest/pest.sh` existe y acepta `<worktree> <base> <archivo>`. El nombre de base cumple su regex `^sistema_def_[a-z0-9_]+_test$`.
- El test `tests/Feature/Legal/ListaDeSubencargadosTest.php` existe.

**Objeciones:**

1. **Pint corre después del commit, así que la verificación final puede fallar.** En el plan, el commit de la Tarea 1 va antes que Pint (línea 74), y la verificación final exige después `git status --porcelain` limpio (línea 78). Si Pint reformatea la línea nueva, el árbol queda sucio y el plan no dice qué hacer: ¿un commit nuevo, enmendar el anterior o un bloqueo?
   **Corrección:** en la Tarea 1, antes del commit, añadir el paso `./vendor/bin/pint --format agent app/Support/Legal/ServiciosQueRecibenDatos.php` y luego hacer el commit. En la verificación final, cambiar el comando de Pint por `./vendor/bin/pint --test app/Support/Legal/ServiciosQueRecibenDatos.php` (→ 0) más `git status --porcelain` vacío. Así la verificación final ya no modifica archivos. Añadir también: «si Pint deja cambios después del commit, es un `bloqueo.md`».

2. **El rojo puede no repetirse en local, y el plan no dice qué hacer en ese caso.** El error se vio en el CI de #49. Por la memoria del proyecto, el `vendor/` de un worktree puede tener versiones distintas de PHPStan o Larastan que las del lock que usa el CI. Si `<PHPSTAN>` sale 0 hoy, el rojo no prueba nada y el verde pasaría aunque el arreglo no hiciera falta.
   **Corrección:** añadir «si el rojo de `<PHPSTAN>` sale 0 (no repite `offsetAccess.invalidOffset` en la línea 117), escribir `bloqueo.md` con la salida y la versión de `vendor/phpstan/phpstan` y Larastan instaladas, y PARAR; no aplicar el arreglo a ciegas». Exigir además que la salida roja contenga literalmente `offsetAccess.invalidOffset`. Cualquier otro error no cuenta como rojo válido.

3. **El criterio deja pasar arreglos que solo callan el error.** Solo se prohíben `@phpstan-ignore` y los cambios en `phpstan.neon`. Un cast `$columnas[(int) array_key_last($columnas)] ?? ''` o una anotación `/** @var int $ultima */` también ponen PHPStan en verde, y el plan no los veta. Además, «por ejemplo» deja abierta la forma del arreglo.
   **Corrección:** fijar la línea exacta, `$estado = $columnas === [] ? '' : $columnas[array_key_last($columnas)];`. Con el arreglo vacío descartado, PHPStan ya sabe que `array_key_last` devuelve `int`, y es el cambio mínimo. Prohibir explícitamente los casts sobre la clave, `@var` y `@phpstan-*` en el archivo.

Hay una cuarta objeción, menor. El plan dice «verde antes y después» del test Pest, pero solo da el comando del después (línea 73).
**Corrección:** añadir un primer registro, `bash $S/verificar.sh subencargados-phpstan 1 '<PEST tests/Feature/Legal/ListaDeSubencargadosTest.php>'` → 0, antes de tocar el archivo.

CRITICA: OBJECIONES
