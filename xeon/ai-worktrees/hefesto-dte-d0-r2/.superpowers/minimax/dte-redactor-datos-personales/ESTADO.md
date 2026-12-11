# ESTADO dte-redactor-datos-personales (2026-12-06)

- **Plan:** `plan.md`, ronda 2. **No sellado.**
- **Crítica de la ronda 1:** `critica-otra-casa-r1.md`, de agy cuenta 1 directo. Tenía 5 objeciones de fondo y 2 de forma, y la ronda 2 las aplica todas.
- **Comprobación del arquitecto:** el test de aceptación pasa sobre una implementación de referencia hecha en una copia aparte (`TODO OK`). Se rompió a propósito cada una de las 7 reglas, y cada vez al menos un test falla.
- **Crítica de la ronda 2:** no se pidió.
  - agy está reservado para lo que bloquea producción o el scaffold (decisión de dev-8e, 6-dic).
  - Copilot 2 no tiene cuota mensual.
  - El redactor no bloquea nada: con `dte-d0-ci`, el spike ya no se puede disparar.
- **Al retomar (10-dic, Codex):**
  1. Conseguir la crítica de otra casa sobre la ronda 2.
  2. Sellar según el mecanismo de `critica-otra-casa.md`.
  3. Resellar sobre el `HEAD` vigente si `dte-d0-ci` ya está construido.
  4. Agregar la fila en `planes-para-minimax.md` (sensible sí, depende de `dte-d0-ci`, orden 3).

## 2026-12-09
- Intento con agy cuenta 2 (`AGY2_MODEL=gemini-4-neon-high`, `flock ~/.cache/agy1.turno`): 429, la cuota se repone en unas 98 h. La respuesta vino vacía y se apartó a `critica-otra-casa-agy2-429.md`. Sin sellar.
- Regla de dev-8e para cada crítica de agy2: la cabecera tiene que decir `modelo=gemini-4-neon-high`; si dice otro modelo, la crítica no vale. No alcanza con que diga `casa=Google/Gemini`.
- Hubo más intentos el 9-dic y los cuatro dieron 429, así que no hay crítica de la ronda 2:
  - 11:34, agy2 con `gemini-4-carbon-high`;
  - 11:34, agy2 con `gemini-4-hydrogen-high`;
  - 12:56, agy2 con `claude-opus-5-5`, por decisión de César, con la condición de que quedara «REQUIERE confirmación de otra casa antes de construir»;
  - 15:30, agy2 con `gemini-4-carbon-high`.
- Las salidas están en `critica-*-429.md`. dev-8e lo pasa a Codex el 10-dic a las 09:37.

## 2026-12-09 tarde: Copilot 2 y Copilot 3 por carril propio
- Ronda 2: Copilot 2 hizo 2 objeciones de fondo (`critica-otra-casa-r2.md`). Las aplicó la ronda 3.
- Rondas 3 a 6: Copilot 3 objetó cada una (`critica-otra-casa-r3.md` a `-r6.md`). Lo que se aplicó:
  - la compuerta `cmp` del workflow antes de construir y antes del push;
  - `/` escapado;
  - las entidades XML;
  - el detector falla cerrado cuando no puede leer un archivo;
  - `cableado.sh` con `php -w`;
  - el caso root se reporta como omitido.
- Riesgos aceptados y declarados en el plan: el umbral de 3 caracteres, los valores que no son `string` y NFD.
- Ronda 7 (`critica-otra-casa.md`): Copilot 3 vuelve a marcar como fondo NFD y el umbral, ya declarados, y agrega los artefactos de corridas anteriores.
  - Verificado el 9-dic con `gh api`: `dte-spike-d0` corrió 3 veces por push (47349218697, 47360567952, 47696747595), las 3 quedaron `cancelled` y no hay ningún artefacto dte/spike.
- **Sin sellar.** Decide dev-8e.

## 2026-12-09 noche: SELLADO, ronda 15
- Base `3f9835da`, sellado con `ARQ_CRITICA_PLAN=0` y la crítica externa `critica-otra-casa.md` (Copilot 3, ronda 14).
- Decisión de dev-8e: el ciclo de codificaciones se corta aquí. Base64URL quedó cubierto; hex, URL-encoding y compresión quedan como riesgo residual.
- Construye Codex el 10-dic. La construcción está **bloqueada** hasta que `dte-d0-ci` esté construido: el paso 0 lo comprueba con `cmp` del workflow, y hay que **resellar** sobre ese `HEAD`.
- La construcción la revisan Gemini o Claude, no Codex.
- Las críticas de cada ronda están en `critica-otra-casa-r1.md` a `-r13.md`; la de la ronda 14 es `critica-otra-casa.md`.
- Fila agregada en `~/Dev/reports/planes-para-minimax.md` (orden 3).
