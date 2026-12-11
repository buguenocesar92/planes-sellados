1. `README-despliegue.md:318`: el comando del primer administrador usa `docker compose exec -T`, que desactiva el TTY; la contraseña solicitada por `secret()` puede quedar visible y no cumple “terminal interactiva”. Corrección exacta: quitar `-T` solo en ese comando (`exec app ...`); mantenerlo en los comandos no interactivos.

VEREDICTO: CAMBIOS
1. `README-despliegue.md:318`: el comando del primer administrador usa `docker compose exec -T`, que desactiva el TTY; la contraseña solicitada por `secret()` puede quedar visible y no cumple “terminal interactiva”. Corrección exacta: quitar `-T` solo en ese comando (`exec app ...`); mantenerlo en los comandos no interactivos.

VEREDICTO: CAMBIOS
