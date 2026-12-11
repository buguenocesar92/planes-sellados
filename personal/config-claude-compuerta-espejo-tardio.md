# config-claude: compuerta-espejo-tardio — DESCARTADO (4-dic)

- La rama fix/compuerta-espejo-tardio (93a3ab7..7bd7b55) queda sin fusionar. La construyó Codex, con suite 1..435 en verde y chequeos finales en 0.
- El cambio aceptaba un espejo que fuera la cola exacta de verificacion.txt.
- Brain pidió limitarlo a slugs sellados antes del espejo (corte 7a1099b, 12-02 03:01). La medición mostró 10 carriles tardíos: 2 inv-* anteriores al corte y 8 de infra-contabo posteriores.
- Motivo del descarte (decisión de Brain, opción c): los 2 inv-* ya están fusionados o reemplazados por su r3 y los 8 de infra-contabo ya tienen su rN. Instalarlo solo quitaba la señal de manipulación de la regla 9 para todos los carriles futuros.
- La regla 9 queda entera.
