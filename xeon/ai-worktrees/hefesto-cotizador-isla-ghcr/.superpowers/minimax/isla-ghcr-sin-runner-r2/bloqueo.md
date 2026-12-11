# Bloqueo r2: la Decisión 7 monta un directorio que rompe el init de PostgreSQL en producción

Paré antes del compose, el README y el commit. No hay commit.

## Qué difiere del plan

La Decisión 7 manda montar en `db` el directorio completo `./docker/postgres-init:/docker-entrypoint-initdb.d:ro`.
Ese directorio ya contiene `docker/postgres-init/01-bd-de-pruebas.sql` (`:1-12`), que es de desarrollo:

    CREATE DATABASE sistema_test OWNER sistema;
    CREATE DATABASE sistema_cobertura_test OWNER sistema;
    CREATE DATABASE sistema_mutacion_test OWNER sistema;
    CREATE DATABASE sistema_portabilidad_test OWNER sistema;

En producción, con la Decisión 7 aplicada, `POSTGRES_USER` es `cotizador_admin` y el rol `sistema` no existe.
El entrypoint de la imagen oficial corre los `*.sql` en orden alfabético con `psql -v ON_ERROR_STOP=1`, así que
`01-bd-de-pruebas.sql` va antes que `10-rol-de-aplicacion.sh`. Falla con `role "sistema" does not exist`, el init
aborta, el contenedor `db` no arranca y el rol de aplicación nunca se crea. Aunque `sistema` existiera, crearía
cuatro bases de prueba en producción. Esto sale de mi conocimiento de la imagen oficial: no pude comprobarlo,
porque Docker está prohibido.

`docker-compose.yml:124` monta el mismo directorio en desarrollo, donde sí corresponde.

## Qué hice antes de parar

- Tests en rojo, ya escritos y verificados con `verificar.sh ... 1 --rojo` (37 fallan, como se esperaba):
  `DespliegueEndurecidoTest`, `WorkflowDeDespliegueTest`, `RolDeAplicacionPostgresTest`, `HigieneDeDespliegueTest`,
  `DocumentacionDelDespliegueEndurecidoTest`, `CiSinXeonTest`, `check-workflow-runners.test.sh`.
- Hechos, sin commitear: `imagen.yml` (actionlint rc=0), borrado de `desplegar.yml` y `migrar.yml`,
  `.github/actionlint.yaml`, `check-workflow-runners.sh` (y su `.test.sh`, ambos en verde) y
  `docker/postgres-init/10-rol-de-aplicacion.sh` (de calify, `CALIFY_` → `COTIZADOR_`, ejecutable).
- Pendiente: `docker-compose.endurecido.yml`, `README-despliegue.md`, `README.md`, `.env.example`, los comentarios de
  `docker-compose.prod.yml`, `CHANGELOG.md`, la verificación en verde y el commit.

## Propuesta (necesito que la decidas)

Opción A (mínima, mi recomendación): en `db`, montar solo el script:
`./docker/postgres-init/10-rol-de-aplicacion.sh:/docker-entrypoint-initdb.d/10-rol-de-aplicacion.sh:ro`.
En `DespliegueEndurecidoTest` y `RolDeAplicacionPostgresTest` cambia solo ese literal. Ninguna ruta nueva.

Opción B: mover el SQL de pruebas a otra carpeta. Toca `docker-compose.yml`, `tools/aplicar-motor-db.php` y
`RedDeSeguridadTest`, fuera de las rutas permitidas.

Con tu OK a la A reanudo desde el compose: el resto del plan no cambia.
