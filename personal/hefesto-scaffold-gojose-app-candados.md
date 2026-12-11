# hefesto-scaffold: go-jose parchado en la imagen de la app + candados v0.1.1 (21-nov)

- PR #119 (borrador) `fix/claude-gojose-app-candados` → develop, HEAD b5af93e: cherry-pick de 703c1f0 (d8ce687) + lock de
  `hefesto/laravel-candados` v0.1.0 → v0.1.1 (a0f4c93). Reemplaza a #117 (cerrado con comentario; rama conservada).
- No se necesitó v0.1.2 de candados: v0.1.1 (PR #6 del paquete, 16-nov) ya acepta `-(?:builder-)?php`.
- Verificación: Generador 558 passed; Unit 53; Feature 789 (0 failed); proyecto generado 842 passed / 0 failed;
  PHPStan OK; escáneres 0; imagen de la app con PHP 8.5.13 y go-jose v3 => v3.0.6-0.20261030183946-0e502b87c7aa.
- Revisión: Codex APROBADO (ronda 3). Plan sellado sin DeepSeek (402); crítica de Codex con objeciones corregidas antes de re-sellar.
- Hallazgo aparte: la suite de hefesto-laravel-candados en v0.1.1, con dependencias resueltas hoy, da 11 fallos
  «Target class [filament] does not exist» (Adopcion/TodosTest, NingunResourceSinAuthorizacion, fuentes). No afecta a
  ImagenDeProduccion (21 tests verdes). PHPStan del paquete OK.
- Evidencia: `~/Dev/reports/personal/evidencia-hefesto-scaffold-gojose-app-candados/`.
