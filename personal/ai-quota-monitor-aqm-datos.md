# ai-quota-monitor — aqm-datos (21-nov-2026)

**Estado:** APROBADO en la ronda 9 (Claude, final). Fusionado en `main` (7fbbb44) junto con `aqm-infra` y desplegado en
`http://100.88.136.51:8098`.

**Qué entrega:** proxy con streaming SSE (Anthropic/OpenAI) que registra el uso, consumo real de Copilot por la API de
facturación de GitHub, `/api/codex-limits` con los límites reales de la CLI de Codex (ventana de 5 h y semanal),
`POST /api/test-alert`, origen del dato por tarjeta (`detail.source`) y sincronizador con `--codex-limits`.

**Cómo se construyó:** MiniMax hizo las rondas 1 y 2 y se quedó sin saldo en la 3 (429), dejando cambios sin commit.
Codex tomó el relevo como constructor (sin el sandbox bwrap, que falla por los montajes de red caídos) y corrigió los 6
hallazgos de la revisión 2 (UPSERT atómico de `observed_at`, validación de ventanas, respuesta `ok:false` de Telegram,
aserciones exactas).

**Incidencias de la compuerta:**
- Codex corrió dos verificaciones en paralelo y sus marcas quedaron intercaladas; la compuerta las leía como
  interrumpidas. El arquitecto anotó esa línea (`NOTA-ARQUITECTO`, sin borrar nada, commit propio) y se repitieron en verde.
- Revisión 8: los escáneres eran anteriores al último commit; se repitieron sobre el código final (0 ALTO, 0 MEDIO).

**Verificación en vivo:** suite fusionada 128 + 57 en verde; solo escucha en la IP de Tailscale (127.0.0.1 rechazado);
CSP y cabeceras activas; arranque sin la IP sale 1 y Docker lo reintenta; alerta de prueba enviada; Codex muestra
87 % (5 h) y 56 % semanal con origen `codex-cli`.

**Pendiente:** `GITHUB_TOKEN`/`GITHUB_USER` para Copilot real; claves de DeepSeek, MiniMax y Anthropic; sync en el
ThinkPad. Carril `aqm-cls` (CLS 0.17–0.20 y contraste 4.10:1 del botón Actualizar) en construcción.
