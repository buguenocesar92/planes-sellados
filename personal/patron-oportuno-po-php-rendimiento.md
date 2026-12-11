# patron-oportuno — po-php-rendimiento (21-nov)

- El extractor PHP dejó de ser cúbico: 800 `if` anidados 98,7 s → 0,38 s; switch de 2000 casos 0,83 s; 2000 `if` hermanos 0,83 s; 1000 niveles if+foreach 2,9 s (el más ajustado, tope 4 s).
- Salida idéntica: salida dorada de 84 casos (corpus, sintéticos, fixtures) regenerada de forma independiente desde afab901 y comparada byte a byte.
- Construyó Codex; aprobó Antigravity (Flash) en la ronda 4 (las 3 primeras cayeron por verificaciones rotas por el sandbox, repetidas fuera de él).
- Fusionada en `feature/po-integracion` (3d92d22): 410 tests en verde.
- Riesgo abierto: sin presupuesto de CPU dentro de `extraer`/CLI `medidas` para archivos de hasta 1 MB.
