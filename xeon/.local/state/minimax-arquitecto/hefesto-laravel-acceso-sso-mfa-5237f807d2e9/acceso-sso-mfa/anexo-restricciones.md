# Anexo al plan sellado acceso-sso-mfa: Restricciones del constructor (regla dev-8a)

Rige para cualquier ronda posterior a la 1:

- Prohibido docker y la inspección de contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros procesos o contenedores.
- Prohibido editar verificacion.txt a mano (solo `verificar.sh`).
- El motor de pruebas queda fijo: Pest sobre Testbench + SQLite en memoria, con los
  comandos del plan (`~/bin/carga-segura acceso-pest -- ./vendor/bin/pest ...`).
