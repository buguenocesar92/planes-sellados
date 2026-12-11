Revisé el plan, el diff completo, el log y `verificacion.txt`. **Lo apruebo**: lo implementado cumple las tres tareas del plan y no encontré nada que corregir.

**Tarea 1 (migración 0021)**
- `tests/99_rol_panel.bats` coincide con el plan: son los 14 tests, copiados tal cual.
- `tests/00_carga.bats` cambió solo las líneas 21 y 27 (de 12 a 13 vistas).
- La lógica SQL de `migraciones/0021_portal_panel_reader.sql` es igual a la del plan:
  - el rol se crea `NOLOGIN` y la migración no toca ni el login ni la contraseña;
  - la vista usa `CREATE VIEW` (no `CREATE OR REPLACE`) y se crea con `registry_owner`;
  - no hay `GRANT` a `PUBLIC` ni `WITH GRANT OPTION`.
  
  Los cambios son de comentarios: la cabecera, más una línea en el bucle de `GRANTED BY` y otra sobre los `ALTER DEFAULT PRIVILEGES`. El plan los permite.
- El rojo es válido. `setup_file` falló justo en `ALTER ROLE portal_panel_reader LOGIN` con `role "portal_panel_reader" does not exist`, y el test de carga falló en `-eq 13` con las 23 tablas en verde. Los tests se commitearon a las 06:39 y la migración a las 06:51, así que el orden TDD se respetó.
- El verde corrió la suite completa: 313 de 313 `ok`, con salida 0.

**Tarea 2 (init, compose y ejemplo de entorno)**
- Los cambios de `control-init.sh`, el compose, `produccion.env.example` y `helpers.bash` son literales al plan (2.c a 2.f). Las validaciones de la clave corren antes de llamar a `psql` y los mensajes de error nombran la variable, nunca su valor.
- El rojo se registró antes de implementar: fallaron los 6 tests. Luego `make test-isla` dio 33 de 33 en `10_compose` y `20_arranque` quedó en 21 tests.

**Tarea 3 (README)**
- Tiene todo lo pedido: la fila de la 0021, el conteo «313 tests», la fila de `99_rol_panel.bats`, la variable en la tabla, la nota de la dependencia con `registro-tls`, la sección del panel con su orden de despliegue y ninguna regla de `pg_hba`.

**Verificación final y alcance**
- El diff toca solo las rutas permitidas, no modifica ninguna migración existente y el árbol quedó limpio. Los dos escáneres de seguridad salieron 0.
- Ningún commit tiene atribución a IA.
- Seguridad: no hay secretos en el código (los tests generan sus claves al vuelo), no veo inyección (los nombres de rol van con `format('%I')`) y el contrato de mínimo privilegio queda cubierto por el test que recorre todas las tablas y vistas del catálogo.

**Observaciones que no bloquean**
- `universal-pattern-detector` analizó 0 archivos, probablemente porque no cubre SQL ni bash. Su salida 0 no aporta evidencia sobre este diff.
- El plan (2.f) pedía marcar el comentario `make isla-secretos …` como «(opcional)». El marcador quedó en la línea de comentario siguiente (`pg_portal_panel_reader (opcional)`), no dentro del comando. Así el comando se puede copiar y pegar, y lo doy por cumplido.

**Pendiente para el arquitecto (fuera de esta revisión)**
- `make test-isla-arranque` no corrió: es lo que ejecuta de verdad el test «init + 0021» de `20_arranque.bats`.
- Falta la evidencia remota con `ci-github.sh`.
- Falta la confirmación de otra casa, porque es zona sensible (roles y permisos de la base).

VEREDICTO: APROBADO
