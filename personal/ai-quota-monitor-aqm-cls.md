# ai-quota-monitor — aqm-cls (21-nov-2026)

**Estado:** APROBADO (Claude, ronda 1), fusionado en `main` (08bce2f) y desplegado.
**Qué:** se reserva el espacio de la insignia de origen, de la línea semanal y de la cabecera para que la página no salte, y el botón Actualizar pasa a sky-700 (contraste 5.93:1).
**Medido en vivo:** CLS 0.054 (390 px) y 0.026 (1440 px); antes era 0.172 y 0.202. Suite 133 + 57 en verde.
**Constructor:** Claude Sonnet headless (MiniMax sin saldo, Codex sin cuota hasta las 21:51). Antigravity tampoco tenía cuota. Hizo una segunda revisión un subagente independiente: nada crítico; 3 detalles bajos (ancho de `#updated-at` justo para la fecha ISO, reintento sin pausa en `check_cls.py`, el medidor no cubre el refresco de 30 s).
