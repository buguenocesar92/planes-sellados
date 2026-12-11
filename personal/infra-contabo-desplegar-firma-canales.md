# infra-contabo: desplegar-firma-canales (aprobado 29-nov)

Rama local `feature/desplegar-firma-canales` (HEAD 98d3688). Plan de Fable (resolvió el salto
de firma por conf y 5 objeciones de Copilot), construcción MiniMax → sonnet al agotarse, revisión ronda 1 APROBADO
por Fable (las demás casas en enfriamiento).
- isla-desplegar verifica firma y atestación por digest antes de levantar; conf solo root; smoke posdespliegue (3b).
- Timer de canales apagado (islas_canales_activo: false); necesita gh en Contabo y token en sops.
- Excepción de firma para portal/control/calify hasta 2026-12-29; luego fallan cerradas.
Sin push: se integra en feature/hefesto-desplegar; espera slot de CI de Hefesto.
