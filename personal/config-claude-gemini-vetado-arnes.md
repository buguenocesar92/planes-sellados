# config-claude — gemini-vetado-arnes (aprobado 2026-12-06)

**Qué:** el arnés (`claude-arquitecto.sh criticar|sellar`) rechaza `ARQ_CRITICOS` con gemini cuando el `~/.gemini` en uso es el real (o una copia idéntica de la credencial). Motivo: la copia efímera del crítico rota el refresh token y deja inválida la sesión de agy de César (pasó dos veces el 6-dic). Para una crítica de Gemini se usa agy directo. Se levanta con `agy-token-vuelta`.

**Rango:** b8d216e..5a0a904 (rama fix/gemini-vetado-arnes). 6d8a857 tests en rojo; 5a0a904 implementación.

**Proceso:** plan v9; 8 rondas de crítica de Opus antes de sellar (las objeciones reales: gv5 con `! grep` que set -e ignora, y gv5 que se encontraba a sí mismo). Construyó sonnet en dos fases.

**Evidencia:** 5/5 gv verdes; criticos + critico-gemini-copia + calidad verdes; shellcheck limpio; suite completa 479 ok (carga-segura); red-team-fuzzer 0; universal-pattern-detector 0 (no analiza .sh). Revisión Opus: APROBADO definitivo.

**Pendiente:** instalación por Brain (rango enviado). Hasta entonces la guarda no protege ninguna sesión.
