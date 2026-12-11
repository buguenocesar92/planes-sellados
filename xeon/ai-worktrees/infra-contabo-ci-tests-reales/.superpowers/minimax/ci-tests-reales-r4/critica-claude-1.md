# Crítica Codex 1 de ci-tests-reales-r4 (2026-12-04 05:55, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

El plan tiene un defecto real: el test nuevo no cumple lo que promete. Lo demás revisa bien.

**Lo que está bien:**
- **Reemplazo de la aserción:** el texto que busca el bloque python aparece una sola vez (`tests/borde.bats:257-258`) y el encabezado del test real también es único.
- **Dominio del portal:** `portal.hefesto-studio.cl {` lo genera `isla.caddy.j2` a partir de `islas_lista` de Contabo, y `tests/apex-pages-guarda.bats:213` ya lo comprueba.
- **Comandos:** `make hooks` existe (`Makefile:60`). Los comandos de `verificar.sh` del guion son idénticos a los del cuerpo del plan. `tail … exit=0` coincide con la marca que escribe `verificar.sh:179`.
- **Verificación final:** acepta exactamente un commit que solo toca `tests/borde.bats`.
- **Final remoto:** los nombres de jobs y del paso citados existen en `.github/workflows/ci.yml:45,139,160,193` y solo los corre el arquitecto.
- **Sin riesgos:** no se usa docker, no hay secretos ni contacto con servidores reales.

**El defecto:** el plan afirma que el test nuevo falla «si el apex o www vuelven al Caddy» (plan:18, repetido en plan:31). El patrón negativo `^(www\.)?hefesto-studio\.cl \{$` solo detecta un bloque cuyo nombre es la línea entera. No detecta:
- La línea de reservados. `islas-sitios.caddy.j2:85` la arma como `{{ islas_sitios_reservados | join(', ') }} {`, así que quedaría `x.hefesto-studio.cl, hefesto-studio.cl {`. Esa lista entra por `conf_contabo` (`tests/borde.bats:16-17`).
- Nombres con esquema, como `http://hefesto-studio.cl {`, que el repo ya usa (`tests/islas.bats:1343`).

En esos casos la guarda pasaría en verde con el apex de vuelta en el borde.

1. plan:85 (bloque python de la tarea 1) y plan:31: reemplazar la línea del `run !` por:
   `"  run ! grep -qE '^([^#[:space:]][^{]*[ ,/])?(www\\.)?hefesto-studio\\.cl(:[0-9]+)?(,[^{]*)? \\{$' \"$d/Caddyfile\"\n"`
   Así detecta el apex o www como único nombre, dentro de una lista separada por comas o con prefijo `http://`, y no confunde `portal.hefesto-studio.cl {` ni `*.hefesto-studio.cl {`. En plan:31 hay que describir ese mismo patrón.

VEREDICTO: OBJECIONES
