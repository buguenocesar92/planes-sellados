Revisé el diff completo desde `884a504` y lo contrasté con el plan, el código en el árbol y `verificacion.txt`. No encontré nada que corregir.

**Tarea 1 (cumplida)**
- **Directiva:** `.github/workflows/ci.yml:169` tiene `# shellcheck disable=SC2016 # $pdo es una variable de PHP dentro de php -r, no de shell`. Es la primera línea del `run: |`, con la misma indentación que `php -r '`. El resto del paso no cambió.
- **Marcadores:** la directiva queda entre `BASE-DE-PORTABILIDAD-INICIO/FIN` (`ci.yml:162-175`), así que `tools/aplicar-motor-db.php` la sigue quitando entera con `--db=postgres`.
- **Test:** `tests/Generador/MotorPostgresTest.php:160` agrega a la cadena de `expect($orden)` la línea exacta del plan. Además lleva dos líneas de comentario, que no cambian el comportamiento.
- **Rojo real:** el test falló antes del cambio por la causa correcta (`Failed asserting that 'php -r '' starts with "# shellcheck disable=SC2016"`, salida 1) y pasó después. La aserción toma la primera línea del `run` leído del YAML, así que de verdad detecta si la directiva falta o se mueve.
- **actionlint:** salida 0 sin hallazgos en la tarea 1, en la 2 y en la final. Coincide con lo que debe hacer la directiva, que pone `SC2016` en todo el script.

**Tarea 2 (cumplida)**
- **CHANGELOG:** la entrada está en «Sin publicar», justo debajo de la de `MigracionesPortablesTest`, con el texto pedido.
- **Comandos:** `actionlint`, `pest` y `pint --test tests` dieron salida 0, en la tarea 2 y en la final.
- **Advertencias de Pest:** salen 9 (`file_get_contents…`). Ya estaban en la corrida en rojo y no vienen del cambio.

**Alcance y seguridad**
- **Alcance:** solo se tocaron `ci.yml`, `CHANGELOG.md` y el test. No se tocó `tools/aplicar-motor-db.php` ni otros pasos o workflows, y no hubo push.
- **Seguridad:** no hay superficie nueva. La credencial que se ve en el paso es la del servicio MariaDB efímero del CI y ya estaba antes del cambio. Los dos escáneres estáticos dieron 0 hallazgos.

La revisión anterior (`revision-3.md`) no trae ítems que comprobar: no llegó a revisar nada porque la herramienta de lectura falló (`bwrap`). Por eso ningún ítem va marcado [REPETIDO].

VEREDICTO: APROBADO
