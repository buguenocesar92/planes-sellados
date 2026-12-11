## Crítica del plan `fa-rollback-limpieza-r2`

No encontré nada que bloquee el plan. Lo comparé con el código real del worktree:

- **Tarea 1.** El reemplazo coincide con `desplegar.yml:368-369`, y el `up` del despliegue normal sigue en `:500`. `tests/Unit/VueltaAtrasPullMissingTest.php` ya está en el disco y es idéntico al bloque del plan (`:166-317`). `--pull missing` va al final de la línea, así que los patrones de `DespliegueVuelveAtrasTest.php:132`, `:147` y `:157` siguen calzando. El de `:157` solo apunta al SHA nuevo. El `docker` falso del test 3 solo responde `usa-copia-local` si la llamada lleva el flag, así que ese test falla de verdad sin el cambio.
- **Tarea 2.** Las rutas `/users/$OWNER` que hay que cambiar están en `limpieza-ghcr.yml:73` y `:124`, y `ACCEPT` en `:69`. Revisé los cuatro casos de ejecución del test:
  - Con la lista vacía, el script termina en el aviso «no hay ninguna versión etiquetada» y sale 0.
  - El caso «falla» sale por el `if ! TIPO=…` con los dos textos que exige el test.
  - El caso `Bot` cae en el `*)` del `case`.
  - El quinto test (`not->toContain('/users/$OWNER/')`) no choca con el `gh api "users/$OWNER"` nuevo, porque esa llamada no lleva la barra inicial ni una barra después de `$OWNER`.
- **Tarea 3.** `ExpresionDeActions` existe y tiene `interpolar`. Su `format` (`tests/Support/ExpresionDeActions.php:290-294`) convierte `false` en `'false'` y un input ausente en `''`. Con eso, los cinco casos del test dan los valores que espera y coinciden con lo que haría Actions: la cadena `'false'` es verdadera, así que `&& 'false' || 'true'` devuelve `'false'` solo cuando alguien desmarca `simular` a mano. Ordenar los `use` no los cambia de lugar: `Symfony\…` va antes que `Tests\…`. El rojo «2 failed, 5 passed» es correcto, porque después de la Tarea 2 el `schedule` y el `SIMULAR` viejo (`:22-24` y `:62-63`) siguen ahí.
- **Controles.** `.superpowers/` y `/vendor` están en `.gitignore:60` y `:11`, así que el «árbol limpio» se puede comprobar. `contar.sh` hace lo que el plan dice. El total de 99 = 88 + 4 + 7 cuadra. Ningún test que recorra todos los workflows exige `schedule` (`HigieneDeWorkflowsTest.php:13-115`).
- **Seguridad.** El valor de `TIPO` llega al `::error::` sin saltos de línea, así que no puede inyectar comandos de workflow. El dueño sale de `GITHUB_REPOSITORY_OWNER` y no de una entrada del usuario. Con la Tarea 3, ningún disparador borra si nadie desmarca `simular` a mano.

Tres observaciones que no bloquean:

1. **Línea en blanco de la Tarea 2, paso 3.** El bloque termina en una línea vacía y en `:70` ya hay otra. Si se inserta justo después de `:69` quedan dos líneas vacías seguidas antes del `for`, y ninguna entre `ACCEPT=…` y el comentario. Solo afecta la presentación: ningún test lo mira. **Corrección:** escribir «insertar entre la línea vacía `:70` y `for PKG in $PAQUETES; do` (`:71`), sin la línea vacía final del bloque».
2. **Permiso para borrar en una organización.** Con `/orgs/…`, la API exige que el token tenga rol de administrador sobre el paquete. Con `GITHUB_TOKEN` hace falta que el repo figure en «Manage Actions access» con el rol Admin. La cabecera de `limpieza-ghcr.yml:18-20` solo habla de «Manage Actions access», sin el rol. Queda fuera de alcance, pero conviene que `reporte.md` lo incluya como prerrequisito, junto con el de Compose y el del cambio de dueño. Si no, la primera ejecución real con `simular=false` termina en avisos «No se pudo borrar la versión…» (`:125`) y el job queda verde.
3. **Lo que no pude comprobar.** No corrí nada, porque la sesión no tiene Bash. El rojo y el verde de cada test, y los totales 88 y 99, los razoné leyendo el código; no los ejecuté. Los pasos `--rojo` y `contar.sh` del plan son los que los comprueban.

CRITICA: SIN_OBJECIONES
