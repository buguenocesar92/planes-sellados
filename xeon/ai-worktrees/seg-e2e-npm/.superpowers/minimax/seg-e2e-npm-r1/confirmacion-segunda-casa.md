# Segunda casa — seg-e2e-npm-r1 (1-dic 21:3x)

Codex sin cuota hasta 2-dic 00:27 → segunda casa con Gemini (gemini-4-neon-high), log `_logs/gemini2-gem-e2e-npm.md`: CAMBIOS.

Hallazgo 1 de Gemini («tar@7.5.21 sigue vulnerable a GHSA-25mm-r35j-6hgm») es **falso**, verificado por el arquitecto:
- el aviso cubre `tar >=7.5.22 <8.0.0` (regresión introducida en 7.5.22); 7.5.21 queda fuera del rango;
- `npm audit --json` sobre HEAD: `{"info":0,"low":0,"moderate":0,"high":0,"critical":0,"total":0}`; `tar` y `minimatch` limpios;
- `auditar-npm.mjs` en verde en verificacion.txt (tarea 1 y final).
Hallazgo 2 depende del 1. Decisión del arquitecto: se mantiene 7.5.21 (bajar a la última versión sin la regresión es el arreglo correcto); el mensaje del commit dice «sube» y se aclara en el PR. APROBADO por Opus se mantiene.
