# infra-contabo — alertas-wg-clasificar (cerrado 2026-12-04)

- PR Hefesto-spa/infra-contabo#86, fusionado en main como 0f91deb2 (dev-8e). Devuelve main a verde.
- Qué entra: WG_REVERSION_FALLIDA y WG_REVERTIDO como alertas críticas (WG_REVERTIDO por analogía con FIREWALL_REVERTIDO),
  en vars/main.yml y sus dos espejos (INMEDIATAS_DEFECTO de alerta-enviar y tests/alertas-envio.bats); el test de críticas
  obligatorias los suma.
- Construcción: opción B. Crítica de plan: Claude opus (encontró los dos espejos que faltaban). Corrida en seco 76/76.
- Revisión: Gemini APROBADO (revision-1.md) + Claude APROBADO (revision-2.md). Final remoto: 3 jobs pass.
