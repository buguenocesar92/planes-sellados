# Bloqueo: verificacion.txt tiene un bloque abierto de la Tarea 1 (rojo)

Causa: el primer `verificar.sh auditor-sin-muni 1 --rojo '~/bin/carga-segura auditor-t1 -- ./vendor/bin/pest tests/RepositoriosEnLaOrganizacionTest.php'`
quedó en segundo plano con el límite por defecto (10 min). `carga-segura` esperaba cupo (carga del equipo ~24, decenas de
trabajos en cola) y la harness mató el proceso antes de que `verificar.sh` escribiera `### VERIFICAR fin`.
Quedó en `verificacion.txt` solo la línea de inicio.

Al reintentar, `verificar.sh` respondió:
`bloque abierto en verificacion.txt (línea 1 ...): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.`

No puedo editar `verificacion.txt` (solo anexar vía verificar.sh), así que no hay forma de registrar ninguna verificación con este slug.

Estado del árbol: solo existe `tests/RepositoriosEnLaOrganizacionTest.php` (nuevo, sin commit, tal cual el plan). No se tocó
`composer.json`, README, CHANGELOG, fixture ni `ci.yml`. No se hizo ningún commit.

Para continuar: el arquitecto debe resetear la evidencia (slug `auditor-sin-muni-r2` o limpiar el bloque) y relanzar el
constructor. Recomendación: lanzar los `verificar.sh` en segundo plano con `timeout` de 7200000 ms, porque `carga-segura`
puede tardar más de 10 min en la cola.
