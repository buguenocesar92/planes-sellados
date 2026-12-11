# Revisión 1 — compuertas mecánicas
1. Verificación en rojo (tarea 5, exit 1): DB_HOST=127.0.0.1 DB_PORT=53306 DB_USERNAME=sistema DB_PASSWORD=sistema_pass PORTABILIDAD_MARIADB_HOST=127.0.0.1 PORTABILIDAD_MARIADB_PORT=53306 PORTABILIDAD_MARIADB_PASSWORD=sistema_pass ./scaffold test --json
2. Verificación en rojo (tarea 5, exit 1): APP_KEY="base64:$(openssl rand -base64 32)" DB_HOST=127.0.0.1 DB_PORT=53306 DB_USERNAME=sistema DB_PASSWORD=sistema_pass PORTABILIDAD_MARIADB_HOST=127.0.0.1 PORTABILIDAD_MARIADB_PORT=53306 PORTABILIDAD_MARIADB_PASSWORD=sistema_pass ./scaffold test --json
3. Verificación en rojo (tarea 5, exit 1): ./scaffold security --sbom --sast --sca --json
VEREDICTO: CAMBIOS
