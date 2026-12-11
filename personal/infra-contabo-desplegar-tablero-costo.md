# infra-contabo: desplegar-tablero-costo (aprobado 29-nov)

Rama local `feature/desplegar-tablero-costo` (HEAD e9e824e). Plan de Opus; construcción MiniMax
(ronda 1, sonnet al agotarse) y sonnet (rondas 2-3); revisión ronda 3 APROBADO por Fable (demás casas en enfriamiento).
- Timer horario por isla: CPU/memoria/disco, restic, smoke, vencimientos, restauración y costo por tarifa interna.
- HTML + JSON solo por VPN; tablero apagado (islas_tablero_activo: false) y tarifas en cero hasta que César las cargue
  en group_vars/contabo/tablero.yml (falta el tamaño del VPS). Sin registro DNS del tablero.
Sin push: se integra en feature/hefesto-desplegar; espera slot de CI de Hefesto.
