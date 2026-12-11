# sslmode disable — kit Hefesto Comunidad (Discourse) — SIN CAMBIOS

- Repo: `hefesto-comunidad-discourse`
- Worktree: `/home/cesar/Dev/personal/mvp/hefesto-comunidad-discourse`
- Rama: `feature/minimax-integracion-grupo-a-discourse`
- HEAD sin cambios: `d248db0`

## Resultado de la busqueda: el patron no existe en este kit

Se greppo el repo entero (sin `.git`, sin `__pycache__`) por `sslmode`,
`ssl_mode`, `PGSSLMODE`, `sslrootcert`, `DB_SSL`, `verify-full`, `DB_HOST`,
`PGHOST`, `POSTGRES` y `DATABASE_URL`: **cero coincidencias** en scripts,
compose y codigo. Los unicos hits son prosa de `README.md` y `docs/` (que
hablan de TLS del proxy y del PostgreSQL del launcher).

Por que no hay nada que arreglar:

- Discourse corre con el launcher **standalone**: PostgreSQL, Redis y el
  servidor web viven en el mismo contenedor (`local_discourse/app`).
- La conexion a Postgres es por **socket Unix** dentro del contenedor
  (`psql -h /tmp`, `unix_socket_directories=/tmp`, `listen_addresses=` vacio):
  no hay ningun host de base por variable de entorno y ningun modo TLS que
  alguien pueda desactivar.
- El compose de despliegue (`deploy/compose.yaml`) solo expone el puerto del
  foro a la red externa de Coolify; la base no se publica ni se configura
  desde el `.env`.

Es decir: no hay ningun "sslmode=disable" que pueda convertirse en trafico en
claro porque no existe un modo TLS configurable en la conexion a la base.

## Que se hizo

Nada. No se toco ningun fichero, no se creo commit. Se dejo el repo tal como
esta para que el carril que lo trabaja (el de la integracion del kit) no
tenga que reconciliar cambios ajenos.

Lo que si sirve para otros: el patron de los kits con Postgres **no** es este.
Aqui la base va por socket Unix dentro del contenedor, que es el destino local
mas local que hay.
