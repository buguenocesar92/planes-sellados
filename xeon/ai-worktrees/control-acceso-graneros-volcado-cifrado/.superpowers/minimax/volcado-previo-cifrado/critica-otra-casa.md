# Crítica de otra casa — volcado-previo-cifrado (ronda 4)

- Cuenta: agy cuenta 1 (~/.gemini de César), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity / Gemini (agy por defecto (agy1.sh)), ARQ_GEMINI_MUNI=1 — no Claude
- Fecha: 2026-12-07 06:55 -0300
- Plan criticado: sha256 363f63824b2ccc6a

revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T06:53:03-03:00 contexto: git archive HEAD d6df328 + .superpowers/minimax/volcado-previo-cifrado/plan.md tests
---
1. **[FONDO] La verificación con `shellcheck` sobre el bloque extraído fallará por `SC2154` (`COMPOSE`).**
   - **Dónde:** [plan.md](file:///home/cesar/.cache/agy1.qPXaao/.superpowers/minimax/volcado-previo-cifrado/plan.md#L638) y el bloque exigido en [plan.md](file:///home/cesar/.cache/agy1.qPXaao/.superpowers/minimax/volcado-previo-cifrado/plan.md#L534) y [plan.md](file:///home/cesar/.cache/agy1.qPXaao/.superpowers/minimax/volcado-previo-cifrado/plan.md#L554), contrastado con [imagen.yml](file:///home/cesar/.cache/agy1.qPXaao/.github/workflows/imagen.yml#L376).
   - **Problema:** `COMPOSE` se define en [imagen.yml](file:///home/cesar/.cache/agy1.qPXaao/.github/workflows/imagen.yml#L376), fuera del rango delimitado por `# --- respaldo previo: inicio ---` / `# --- respaldo previo: fin ---`. Al pasar solo el bloque extraído con `sed -n` a `shellcheck -S warning -s bash -`, ShellCheck emitirá `SC2154 (warning): COMPOSE is referenced but not assigned` (que tiene severidad `warning`, no `info`) y saldrá con código `1`, bloqueando al implementador en «Verificación final».
   - **Corrección exacta:** En el bloque exigido ([plan.md](file:///home/cesar/.cache/agy1.qPXaao/.superpowers/minimax/volcado-previo-cifrado/plan.md#L534) y [plan.md](file:///home/cesar/.cache/agy1.qPXaao/.superpowers/minimax/volcado-previo-cifrado/plan.md#L554)), anteponer `# shellcheck disable=SC2154` inmediatamente antes de las dos líneas que referencian `$COMPOSE` (preferible a `-e SC2154` global en la línea de comandos para no silenciar typos en `PREVIO`, `PARCIAL`, `DESTINO`, `CLAVE_AGE` o `TAMANO`):
     ```bash
               # shellcheck disable=SC2154
               if [ -n "$($COMPOSE ps -q db 2>/dev/null || true)" ]; then
     ```
     y
     ```bash
                       # shellcheck disable=SC2154
                       if ! $COMPOSE exec -T db sh -c \
     ```

2. **[FONDO] El test `(a)` de redirecciones deja pasar una redirección a archivo si la misma línea lleva `2>/dev/null`.**
   - **Dónde:** [plan.md](file:///home/cesar/.cache/agy1.qPXaao/.superpowers/minimax/volcado-previo-cifrado/plan.md#L367-L372).
   - **Problema:** El filtro descarta toda línea que contenga `/>\s*\/dev\/null/`:
     ```php
     fn (string $l): bool => preg_match('/(^|[^0-9&<>-])>\s*[^&\s]/', $l) === 1
         && preg_match('/>\s*\/dev\/null/', $l) !== 1,
     ```
     Si el bloque contuviera una línea como `... > "$PARCIAL" 2>/dev/null` o `... > /tmp/fuga 2>/dev/null`, la segunda condición evalúa a `false` y el test pasa aunque exista una redirección de salida a archivo prohibida por el requisito.
   - **Corrección exacta:** Eliminar las redirecciones a `/dev/null` de la línea antes de comprobar `>` en [plan.md](file:///home/cesar/.cache/agy1.qPXaao/.superpowers/minimax/volcado-previo-cifrado/plan.md#L367-L372):
     ```php
     $redirecciones = array_filter(
         explode("\n", volcadoCifradoBloqueSinComentarios()),
         function (string $l): bool {
             $sinDevNull = (string) preg_replace('/(?:[0-9]|&)?>>?\s*\/dev\/null/', '', $l);

             return preg_match('/(^|[^0-9&<>-])>\s*[^&\s]/', $sinDevNull) === 1;
         },
     );
     ```

CRITICA: OBJECIONES
--- rc=0
