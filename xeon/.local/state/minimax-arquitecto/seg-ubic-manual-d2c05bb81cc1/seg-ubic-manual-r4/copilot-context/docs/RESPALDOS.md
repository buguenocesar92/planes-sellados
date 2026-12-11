# Respaldos: el simulacro de restauración

El respaldo diario (`backup:run --only-db`, `routes/console.php`) se hace todas las
noches y `backup:monitor` avisa si deja de hacerse. Eso comprueba que el respaldo
**exista**, no que se pueda **restaurar**: un ZIP cifrado que nadie abre durante meses
puede estar corrupto, truncado o incompleto, y el día que haga falta restaurar no
avisa de nada.

Este simulacro lo comprueba una vez al mes, en el mismo servidor de producción, sin
tocar la base viva y sin que ningún dato salga del servidor.

## Qué hace

1. Abre el ZIP del respaldo más nuevo **dentro de la aplicación** (el worker), con la
   contraseña que ya usa `backup:run`. La contraseña no sale de la aplicación.
2. Lo restaura en una **MariaDB efímera y sin red**, con la misma imagen que usa el
   servicio de base de producción.
3. Compara la base restaurada con la base viva: nombres de migración y conteos de las
   tablas clave.
4. Deja una **constancia** con conteos (nunca filas) y destruye la base efímera.
5. La revisión de salud «Simulacro de restauración del respaldo» avisa si el último
   simulacro falló, si nunca se hizo o si quedó viejo.

## Qué NO hace

- **No toca la base de producción.** De ella sólo se lee qué imagen de MariaDB usa
  (`docker inspect -f {{.Image}}`), para restaurar con la misma versión.
- **No saca ningún dato del servidor.** El SQL viaja por una tubería del worker a la
  base efímera; no se baja nada al Xeon ni a ningún otro lado.
- **No restaura archivos.** `backup:run` corre con `--only-db`: el simulacro sólo
  comprueba la base. Las fotos y los audios no entran.
- **No baja respaldos de discos remotos.** Sólo restaura lo que está en un disco
  `local` de este servidor.
- **No es un ensayo de recuperación completa.** No mide el tiempo de recuperación (RTO)
  ni levanta la aplicación sobre la base restaurada.

## La tubería

```
  disco local (storage/app/private)
        │
        │  el worker abre el ZIP con BACKUP_ARCHIVE_PASSWORD
        ▼
  php artisan respaldos:volcar-ultimo        ← oculto, sólo para el simulacro
        │
        │  SQL en claro por una tubería (nunca por un archivo)
        ▼
  docker exec -i <base efímera> mariadb -uroot simulacro
        │
        │  la efímera NACE SIN RED (--network none)
        ▼
  mariadb:11 efímera  ──►  se cuentan migraciones y tablas clave
        │
        │  se destruye con sus volúmenes (docker rm -f -v)
        ▼
  nada en el host
```

La efímera se crea con `--network none`: sin red no hay a quién conectarse, y por eso
no necesita ninguna credencial. El guion comprueba que la red siga siendo `none` **antes
de cargar los datos**; si no lo está, aborta y destruye la base.

## La constancia

Vive en `storage/app/private/simulacros-respaldo/` (disco `local`, el mismo volumen que
comparten app, worker y reverb). Se conservan las **24 últimas**.

Guarda **conteos, nombres de tabla, nombres de migración, fechas y el nombre del
archivo del respaldo**. Nunca una fila, un valor, un RUT, un correo ni una ruta del
servidor (Ley 21.719). La etapa en que falló un simulacro es una **lista cerrada**
(`preparacion`, `memoria`, `disco`, `base-efimera`, `aislamiento`, `volcado`,
`lectura`): un texto libre nunca entra.

Cómo leer la más reciente, en el servidor:

```bash
cd /srv/app-seguridad/repo
COMPOSE="docker compose --env-file .env -f docker-compose.yml -f docker-compose.prod.yml"

# El nombre del archivo más nuevo (el nombre es la fecha: AAAA-MM-DD-HHMMSS.json).
ARCHIVO="$($COMPOSE exec -T --user www-data app sh -c 'ls -t storage/app/private/simulacros-respaldo | head -1')"

# Y su contenido.
$COMPOSE exec -T --user www-data app cat "storage/app/private/simulacros-respaldo/$ARCHIVO"
```

## Requisitos

- **2 GB de memoria libre** en el servidor (`SIMULACRO_MIN_GB`, por omisión 2). La
  efímera lleva `--memory 1g` de tope.
- **Disco**: al menos **10 veces el tamaño del ZIP** y **5 GB** (`SIMULACRO_MIN_DISCO_GB`,
  por omisión 5). El 10× es el margen para el volumen de datos de la efímera, que
  puede ser más grande que el ZIP.
- El worker y el servicio `db` levantados (el guion los necesita: uno abre el respaldo
  y el otro dice qué imagen usar).

## Correr uno a mano

En el servidor, como el usuario de la isla (el dueño del Docker sin root), desde el
checkout de producción:

```bash
cd /srv/app-seguridad/repo
tools/respaldos/simulacro-restauracion.sh
```

Imprime una línea con el resultado (`ok`, `aviso` o `falla`), las migraciones y las
tablas contadas, y los motivos si los hay. Sale con 0 si salió bien, 1 si el simulacro
falló y 2 si no se puede correr (falta el `.env`, o se corrió como root).

Para ver que no quedó ningún contenedor:

Cada corrida y el `ExecStopPost` de systemd barren los restos por la etiqueta antes de dejar una copia de datos en un contenedor huérfano.

```bash
docker ps -a --filter label=cl.graneros.seguridad.simulacro-respaldo
```

## Qué hacer si falla

El guion registra solo la etapa; el motivo está en la salida del comando (por eso hay
que correrlo a mano o mirar el log del temporizador).

| Etapa | Qué pasó | Qué hacer |
|---|---|---|
| `preparacion` | No hay respaldo en un disco local, o el worker no está arriba | Revisar `schedule-monitor:list` (¿corrió `backup:run`?) y `BACKUP_DISKS` (¿incluye `local`?). **No** leer el `.env` para averiguarlo: se le pregunta a la tarea programada |
| `memoria` | El servidor tiene menos de 2 GB libres | Revisar la memoria del VPS; el simulacro no se puede correr con la base viva en memoria |
| `disco` | Poco disco libre | Liberar disco o subir `SIMULACRO_MIN_DISCO_GB` si el servidor tiene de sobra |
| `base-efimera` | La MariaDB efímera no arrancó | Revisar `docker ps -a` y los logs del contenedor efímero; suele ser memoria o imagen |
| `aislamiento` | La efímera quedó con red: **se abortó antes de cargar datos** | Es una falla de seguridad del guion: revisar `docker-compose.prod.yml` y la configuración de red del host. No se cargó nada |
| `volcado` | El ZIP no se pudo leer o la clave no lo abre | La causa más probable es `BACKUP_ARCHIVE_PASSWORD` cambiada sin regenerar el respaldo. **No** imprimir la clave para probarla: `php artisan respaldos:volcar-ultimo --metadatos` desde el worker describe el respaldo sin abrirlo |
| `lectura` | El informe no se pudo leer o registrar | El worker o el disco de constancias están caídos |

Si la falla es del tipo `falla` en el veredicto (no de etapa), el motivo sale en la
misma salida: migraciones que la base viva no conoce, una tabla clave que falta, o una
tabla que debía tener filas y quedó vacía.

## La alerta

La revisión «Simulacro de restauración del respaldo» (en «Salud del sistema» y en
`/salud`) lee la constancia más nueva:

- **Falla** si el último simulacro salió con resultado `falla`.
- **Avisa** si nunca se hizo, si tiene más de `RESPALDO_SIMULACRO_DIAS_MAXIMOS` (35 por
  omisión) o si salió con observaciones.
- **Ok** si el último salió bien y es reciente.

Por esta revisión pasa el avisador de las alertas técnicas (`docs/ALERTAS-TECNICAS.md`):
bitácora, correo y panel. Nace **sin vigilar** (`RESPALDO_SIMULACRO_VIGILAR=false`), para
no abrir una alerta antes de que exista el temporizador.

## Instalación en producción

Los pasos de esta sección son **EN PRODUCCIÓN**: los hace quien opera el servidor, con
autorización. No los corre el despliegue.

1. Desplegar por el flujo normal (merge a `main`). No hay migraciones: nada cambia en
   la operación y la revisión nace «sin vigilar».
2. Comprobar que el servidor tiene memoria y disco, y que el respaldo de esta mañana
   existe:

   ```bash
   cd /srv/app-seguridad/repo
   free -g
   docker compose --env-file .env -f docker-compose.yml -f docker-compose.prod.yml \
     exec -T --user www-data worker php artisan respaldos:volcar-ultimo --metadatos
   ```

   Debe mostrar un ZIP de esta madrugada en el disco `local`. Si dice que no hay
   respaldo en un disco local, **detenerse**: o `BACKUP_DISKS` no incluye `local` o el
   respaldo no está corriendo. No se lee ni imprime el `.env` para averiguarlo.

3. Correr el primer simulacro a mano y revisar que salió `ok` o `aviso`:

   ```bash
   tools/respaldos/simulacro-restauracion.sh
   docker ps -a --filter label=cl.graneros.seguridad.simulacro-respaldo
   ```

4. Instalar el temporizador (unidad de USUARIO del dueño de la isla):

   ```bash
   cp deploy/simulacro-respaldo/simulacro-respaldo.{service,timer} ~/.config/systemd/user/
   systemctl --user daemon-reload
   systemctl --user enable --now simulacro-respaldo.timer
   systemctl --user list-timers simulacro-respaldo.timer
   ```

5. Sólo con un simulacro en verde: `RESPALDO_SIMULACRO_VIGILAR=true` en
   `secretos-graneros` y redesplegar. Confirmar la fila en «Salud del sistema».

## Ley 21.719

- Los datos **no salen del servidor**: nada se baja al Xeon ni a ningún servicio
  externo. El simulacro corre entero en la isla.
- El SQL en claro existe **sólo en la tubería** entre el worker y la efímera, y en el
  volumen de datos de la efímera, que se borra con ella (`docker rm -f -v`).
- El borrado no es seguro a nivel de bloque: es el mismo borrado que el de cualquier
  archivo del disco. Quien tenga acceso al host puede leer los bloques hasta que se
  reutilicen.
- La constancia guarda conteos, no filas. Los conteos de tablas clave no identifican a
  nadie por sí solos.

## Lo que este simulacro reemplaza

El procedimiento manual de `docs/DESPLIEGUE-POST-MAIN.md` («Verificación de verdad»)
restauraba dentro del contenedor `db` de producción, con la contraseña de root en la
línea de comandos, y sólo contaba `incidentes`. Queda **reemplazado** por este
simulacro, que es aislado, programable y comprueba más. El procedimiento anterior no
se borra: queda como referencia de cómo se hacía a mano.

## Lo que NO está resuelto

- El simulacro no restaura los volcados del despliegue (`respaldos/seguridad-graneros-<fecha>.sql`):
  son otro respaldo, en claro en el host. Se puede sumar después como segunda fuente.
- No se mide el tiempo de recuperación (RTO).
- El canal de mensajería de las alertas y el destinatario de correo
  `HEALTH_TO_ADDRESS` son decisiones pendientes del dueño
  (`docs/ALERTAS-TECNICAS.md`).
