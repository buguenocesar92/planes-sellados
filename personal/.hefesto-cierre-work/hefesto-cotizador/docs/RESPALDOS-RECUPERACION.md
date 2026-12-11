# Respaldos, restauración y rollback

Este repositorio separa tres operaciones que no deben confundirse:

1. **Respaldo**: lo ejecuta `infra-contabo` en el host, con `restic` cifrado y
   destino R2 compatible con S3. Incluye los datos de la isla y un dump
   consistente de la base.
2. **Restauración**: se prueba periódicamente en un directorio temporal. Nunca
   se restaura directamente sobre producción como parte de un despliegue.
3. **Rollback**: vuelve a una imagen de aplicación ya construida. No deshace
   migraciones ni restaura datos; si una migración es irreversible, primero hay
   que recuperar el dump aprobado y luego levantar una revisión compatible.

## Contrato con infra-contabo y R2

El rol `respaldos` debe proporcionar a restic:

- `RESTIC_REPOSITORY`, normalmente `s3:https://<account>.r2.cloudflarestorage.com/<bucket>`.
- `RESTIC_PASSWORD_FILE` o `RESTIC_PASSWORD_COMMAND`; nunca una contraseña en
  el repositorio, en argumentos o en logs.
- Para un repositorio `s3:`: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` y,
  si corresponde, `AWS_DEFAULT_REGION=auto`, todos desde sops/entorno del host.
- Para un repositorio `rclone:`: el remoto debe estar disponible para rclone
  mediante `RCLONE_CONFIG`, las variables `RCLONE_CONFIG_<REMOTO>_*` o el
  archivo de configuración del usuario. No se requieren variables AWS.
- Un dump de base por isla. El datadir crudo de una base activa no reemplaza al
  dump lógico y debe quedar excluido cuando el dump ya está incluido.

La política mínima obligatoria es 7 diarios, 4 semanales, 12 mensuales y 3
anuales. Una cifra menor falla la validación, aunque siga siendo positiva. Se
valida con:

```bash
BACKUP_KEEP_DAILY=7 BACKUP_KEEP_WEEKLY=4 \
BACKUP_KEEP_MONTHLY=12 BACKUP_KEEP_YEARLY=3 \
./tools/backup/validate-retention.sh
```

El script sólo valida números y no ejecuta `forget` ni `prune`. La eliminación
real debe ocurrir en una tarea del host con una ventana y registro de auditoría.

## Comprobación de integridad y restauración

En el host de la isla, con las credenciales cargadas desde sops:

```bash
./tools/backup/verify-restore.sh --check
ISLA_SLUG=hefesto RESTORE_HOST=contabo-01 RESTORE_TAG=production \
RESTORE_EXPECTED_PATHS='database-dump.sql storage' \
  ./tools/backup/verify-restore.sh --restore-test
```

`--check` valida índices y datos según restic. `--restore-test` exige los tres
selectores y los pasa a restic: `RESTORE_HOST` como `--host`, `RESTORE_TAG`
como `--tag` y `RESTORE_ISLAND` como `--tag isla=<slug>`. Si existe
`ISLA_SLUG`, el script usa ese valor por defecto y rechaza otro. Así nunca
restaura el `latest` de otro host, etiqueta o isla dentro de un repositorio compartido.
También restaura el snapshot seleccionado a `mktemp`, comprueba las rutas
declaradas y elimina el directorio al terminar incluso si la comprobación falla.
No imprime secretos.

Los selectores admiten letras, números, punto, guion, guion bajo, dos puntos,
barra, arroba, más e igual; esto evita que valores de entorno se conviertan en
opciones o rutas inesperadas. Si el repositorio usa `rclone:`, el script comprueba que
`rclone` esté instalado, pero no exige `AWS_ACCESS_KEY_ID` ni
`AWS_SECRET_ACCESS_KEY`.
La prueba debe ejecutarse al menos mensualmente y después de cambiar bucket,
credenciales, cifrado o política de retención.

## Procedimiento de migración

Antes de `migrar.yml`:

1. Ejecutar `make backup-verify CHECK=1`.
2. Ejecutar en `infra-contabo` `make respaldo-ahora REPO=isla-<slug>`.
3. Confirmar que el snapshot y el dump tienen timestamp posterior al último
   cambio y anterior a la migración.
4. Revisar el SQL que `desplegar.yml` dejó en el resumen.
5. Ejecutar el workflow manual con `confirmar=MIGRAR` y la revisión exacta.
6. Ejecutar una comprobación de salud y registrar la revisión desplegada.

No se debe convertir el backup en un paso silencioso del workflow: si el host
no puede respaldar, la migración debe quedar bloqueada, no continuar con una
falsa sensación de seguridad.

## Rollback seguro

El rollback de despliegue:

- sólo acepta SHA completos de 40 caracteres;
- exige que `.ultima-revision` contenga exactamente la revisión destino;
- comprueba que la imagen exista localmente;
- exige una confirmación explícita (`ROLLBACK_CONFIRM=ROLLBACK`);
- comprueba salud después de levantar la versión anterior;
- no modifica migraciones ni borra datos.

La imagen anterior debe estar entre las tres últimas conservadas por la limpieza
del host. Si ya fue eliminada, no se fuerza un rollback incompleto: se
reconstruye desde el SHA o se restaura el backup según el runbook de
infra-contabo.

## Pruebas locales

```bash
make backup-policy
make backup-test
```

`make backup-test` usa un `docker` falso y no toca R2, Docker, bases de datos ni
contenedores reales. `make backup-restore-test` sí necesita `restic`, `rclone`
cuando el repositorio es `rclone:` y las credenciales del repositorio operativo,
además de `RESTORE_HOST`, `RESTORE_TAG` y `RESTORE_ISLAND`; por eso no se
ejecuta en CI ni como parte automática de un despliegue.
