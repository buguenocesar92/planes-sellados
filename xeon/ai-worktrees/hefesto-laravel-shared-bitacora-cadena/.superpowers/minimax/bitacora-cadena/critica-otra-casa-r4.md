cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T17:42:38-03:00 contexto: git archive HEAD 1b7157c + .superpowers/minimax/bitacora-cadena/plan.md
---
- **[FONDO] Líneas 121 y 665; criterio T2.2, línea 775:** `json_decode()` convierte números JSON a `float` de PHP antes de canonicalizarlos. Por ejemplo, `0.1` y `0.10000000000000001` pueden decodificarse al mismo `float` y producir el mismo hash; una sustitución del valor almacenado podría pasar la verificación aunque cambie la precisión decimal de la evidencia. El test de datos alterados no cubre esa colisión. **Corrección:** canonicalizar números JSON con un parser lossless que preserve su valor decimal y tipo, sin convertirlos a `float`; añadir una prueba que reemplace `0.1` por `0.10000000000000001` y exija `alterada` en los motores que conservan ambos textos.

CRITICA: OBJECIONES
--- rc=0
