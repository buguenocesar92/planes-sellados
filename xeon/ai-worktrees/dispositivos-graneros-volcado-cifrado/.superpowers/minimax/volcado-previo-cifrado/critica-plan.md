No encontré objeciones que bloqueen el plan. Lo contrasté con el código del worktree y lo que afirma coincide con lo que hay.

**Lo que comprobé contra el código real**
- **Bloque viejo.** `.github/workflows/desplegar.yml:478-494` vuelca la base con `-p"$MARIADB_ROOT_PASSWORD"` (`:487`), lo redirige a `.sql` (`:488`), hace `chmod 600` (`:489`) y poda a 37 días (`:490`). El comentario de `:473-477` y el aviso de `:589` coinciden letra por letra con los textos que el plan reemplaza.
- **Resto del paso.** El paso «Desplegar y verificar» (`:391-396`) abre con `set -euo pipefail` y no define `shell:`. Ninguna mención de `php artisan migrate` ni de `$COMPOSE pull app worker` aparece antes del bloque, así que las comprobaciones de orden por `strpos` del test 1 son válidas. El job se llama `desplegar` (`:189`).
- **`WorkflowDeDespliegueTest.php:155-171`.** Las dos líneas que el plan cambia existen tal cual. Las demás aserciones (`DB_CONTENEDOR`, `docker ps -q --filter`, `docker exec -i`, `umask 077`) las sigue cumpliendo el bloque nuevo. La nueva `toContain('| age -r "$CLAVE_AGE" -o "$PARCIAL"')` coincide con la línea `| age -r … ; then` del bloque.
- **Tests de `tests/Unit`.** No extienden `TestCase` (`tests/Pest.php:19-21` solo cubre `Feature` y `Generador`), así que corren sin base de datos con el PHP del host. `DespliegueVuelveAtrasTest` usa un doble de `docker` sin rama para `ps` (`:54-66`): el respaldo se omite y ese test no cambia.
- **Documentación y `.gitignore`.**
  - `README-despliegue.md:25` tiene exactamente el texto que se reemplaza, con continuaciones sangradas a 3 espacios.
  - `CHANGELOG.md:10` es `## Sin publicar` y la primera `###` está en `:12`.
  - `.gitignore` no ignora `respaldos/` hoy.
- **Tests de aceptación.** Revisé cada caso y fallan por el motivo correcto, no por accidente:
  - `falla`: el doble sale con 2 y `pipefail` lo detecta.
  - `cortado` y `vacio`: el `awk` sale con 3.
  - `minimo`: unos 100 bytes, por debajo del piso de 512.
  - age falla.
  - age ausente: con el PATH restringido, el doble de `docker` arranca por `/usr/bin/env`, que es ruta absoluta.
  - El caso sano comprueba la cabecera de age y que el dato centinela no se lea. Eso detectaría un `gzip` u `age` que se salte.
  - El detector de redirecciones `>` no da falsos positivos con `2>/dev/null`, `>/dev/null 2>&1` ni el `awk`.
  - En total son 16 casos y todos dan rojo antes del cambio.
- **Seguridad.** No hay secretos nuevos: la clave de age que se escribe es la pública. La contraseña pasa por `MYSQL_PWD` y deja de verse con `ps`. El archivo final queda en 640 dentro de una carpeta 700, y esa decisión ya está justificada en el plan.

**Notas que no bloquean (no hace falta cambiar el plan)**
1. El aviso sugiere `ssh graneros sudo -u … cat <ruta> > <copia>`. Sin `-t`, `sudo` falla si pide contraseña. Si a César le pasa, basta usar `ssh -t` o un `sudo` sin contraseña para ese `cat`. Es solo texto de ayuda.
2. `README-despliegue.md:29` todavía dice `up -d --wait`, pero el workflow ya no lo usa. Es un desfase anterior a este cambio y queda fuera de alcance.
3. No pude leer `composer.lock` porque no tenía búsqueda de texto disponible. Por eso no confirmé que la versión instalada de Pest/PHPUnit acepte `--fail-on-skipped`. Si no lo aceptara, la primera corrida de `verificar.sh --rojo` fallaría con un error de opción desconocida, no con 16 fallos, y se notaría de inmediato.

CRITICA: SIN_OBJECIONES
