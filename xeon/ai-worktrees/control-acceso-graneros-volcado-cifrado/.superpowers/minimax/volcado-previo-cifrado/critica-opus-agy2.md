# Crítica Opus vía agy cuenta 2 — volcado-previo-cifrado (ronda 6) — NO es de otra casa
- Fecha: 2026-12-09 12:57 -0300 · plan sha256 501ac2ac8c950e74 · rc=0

revisor=agy cuenta 2 (directo, bwrap solo lectura) casa=Anthropic/Opus (vía agy2) modelo=claude-opus-5-5
fecha: 2026-12-09T12:52:00-03:00 contexto: git archive HEAD d6df328 + .superpowers/minimax/volcado-previo-cifrado/plan.md tests
---
Este test ejecuta el paso completo de despliegue con dobles. Lo reviso.
Revisé el plan contra el código. Casi todas las citas son correctas: `imagen.yml:218, 265-270, 318-319, 376, 494, 517, 522, 524-534, 537, 550, 561`, `docs/WIKI.md:701-702`, `CHANGELOG.md:3`, `ci.yml:127` y `MigracionesNoAutomaticasEnProduccionTest.php:64`. Las dependencias del test también están: `symfony/yaml` y `symfony/process` v8.2.0, Pest v4.7.8 y PHPUnit 12.5.33, con lo que `--fail-on-skipped` y `skip(Closure)` funcionan. El conteo de 21 tests en rojo y 1 en verde cuadra con los 22 tests.

Comprobé además que el test Feature `DespliegueVuelveAtrasTest.php`, que ejecuta el paso entero, no se rompe. Su `docker` falso no responde a `ps -q db` (`tests/Feature/Seguridad/DespliegueVuelveAtrasTest.php:70-76`), así que el script toma la rama «No hay base previa». El reemplazo por `!override` de los volúmenes de producción (`docker-compose.prod.yml:44`, `:105`) deja `respaldos/` fuera de los contenedores.

## Objeciones

1. **[FONDO] Queda documentación que describe el volcado en claro, y la lista cerrada de archivos impide corregirla.** El objetivo (plan l.37) exige que «la documentación del repo deja de describir el volcado en claro». Sin embargo, `docs/migraciones/2026-09-05-cifrar-texto-libre-privacidad.sql.txt:103-110` todavía dice que el despliegue automático respalda con:
   - `mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" --single-transaction --routines "$MARIADB_DATABASE" > respaldos/control-acceso-graneros-<fecha>.sql`, citando `imagen.yml`, «Desplegar y verificar».
   - Además indica que, si se aplica a mano, hay que «respaldar antes con el mismo criterio».

   Después del cambio, ese texto será falso y además recetará justo lo que este plan elimina: contraseña en `-p`, volcado en claro y archivo fuera de `previo-despliegue/`. Dos cosas lo agravan:
   - La Tarea 1 dice «Archivos que se tocan: … Nada más» (l.84), y las reglas dicen «Tocar solo los archivos listados». Un implementador al pie de la letra no puede arreglarlo.
   - El test de documentación (l.630-644) solo mira `docs/WIKI.md` y `CHANGELOG.md`, así que pasa en verde con ese texto intacto.

   Corrección: agregar ese archivo a la lista, con su texto de reemplazo literal (remitir a `respaldos/previo-despliegue/…sql.gz.age` y a `MYSQL_PWD … | gzip | age -r`). Conviene también una aserción que verifique que no queda `-p"$MARIADB_ROOT_PASSWORD"` en `docs/`.

2. **[FORMA] La reversa de la WIKI es destructiva y no advierte sobre producción.** El texto (plan l.849-856) da como ejemplo `DOCKER_HOST=ssh://graneros`, con `CONTENEDOR` por defecto `control-acceso-graneros-app-mariadb`, que es el de producción (`docker-compose.yml:123`). El volcado lleva `--add-drop-database`, así que ejecutarla con la app y el worker sirviendo borra y recarga la base en caliente, sin respaldo de lo actual.

   El pendiente 6 dice «contra una base descartable (no la de producción)», pero eso no está en la WIKI. Falta una línea explícita que diga: preferir `restaurar-graneros.sh`; si se usa la reversa a mano, detener antes `control-acceso-graneros-app-frankenphp` y `-worker` y respaldar lo actual.

3. **[FORMA] Puede salir rojo por variables del entorno de quien corre el test.** Symfony Process hereda el entorno del proceso padre y el array solo sobrescribe. `volcadoCifradoRestaurar` (l.258-266) no fija `CONTENEDOR`. Si quien ejecuta `verificar.sh` lo tiene definido, la aserción exacta de la bitácora (l.674) cae por una razón ajena al código. Solución: pasar `'CONTENEDOR' => false` para que el hijo no lo herede. Lo mismo convendría para `CLAVE_AGE` y `PREVIO` en `volcadoCifradoCorrer`, por higiene.

4. **[FORMA] Falta verificar con shellcheck el bloque de la reversa.** La nota de l.885 dice que el arquitecto pasó la reversa por `shellcheck -S warning -s bash` con rc=0. Pero «Verificación final» (l.926) solo revisa el bloque del workflow. Falta la línea equivalente para la WIKI, del tipo `sed -n "/# --- reversa volcado previo: inicio ---/,/# --- reversa volcado previo: fin ---/p" docs/WIKI.md | shellcheck -S warning -s bash -`. Sin ella, ese criterio no se puede verificar en la ejecución del constructor.

5. **[FORMA] La reversa comprueba la marca de cierre con un criterio más débil que el workflow.** La reversa (l.869-873) acepta la marca si aparece en cualquier punto de los últimos 300 bytes. El bloque del workflow exige que sea la última línea no vacía (awk de l.793). El test de la reversa no distingue entre los dos criterios. No es grave, pero son dos definiciones distintas de «volcado completo» para el mismo archivo. Se resuelve usando el mismo `awk` en la reversa.

CRITICA: OBJECIONES
--- rc=0
