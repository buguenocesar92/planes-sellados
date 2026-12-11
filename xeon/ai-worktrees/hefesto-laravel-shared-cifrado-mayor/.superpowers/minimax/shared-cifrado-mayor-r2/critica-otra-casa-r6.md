cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:20:51-03:00 contexto: git archive HEAD c81c193 + .superpowers/minimax/shared-cifrado-mayor-r2/plan.md .superpowers/minimax/shared-cifrado-mayor-r2/check-t1.sh .superpowers/minimax/shared-cifrado-mayor-r2/bullet-desde-040.md .superpowers/minimax/shared-cifrado-mayor-r2/readme-linea-10.md README.md docs/privacidad/modulo.md
---
- **[FONDO] Plan línea 49; `check-t1.sh`, líneas 27–28:** la comprobación solo exige que la línea del README aparezca en algún lugar, no que reemplace la línea 10. Se podría dejar allí una afirmación engañosa reformulada y añadir la línea aprobada en otra parte; el criterio pasaría. **Corrección:** comprobar que `sed -n '10p' README.md` sea idéntico a `$LINEA_README` (y, si se quiere evitar duplicados, que aparezca una sola vez).

- **[FONDO] Plan líneas 39–41:** el texto requerido atribuye `TextoPlanoEnColumnaCifrada` a cualquier valor que no sea un payload cifrado o a cualquier fila en claro. El código decide por la forma del payload: si un valor en claro tiene esa forma pero falla la validación del MAC, lanza `DecryptException` (`CifradoCast.php:100–104`), no `TextoPlanoEnColumnaCifrada`. **Corrección:** precisar que esta última excepción corresponde a valores sin forma de payload; indicar que los valores con esa forma pero con MAC inválido lanzan `DecryptException`, y condicionar a ello la frase sobre la lectura posterior a un `update()` masivo.

CRITICA: OBJECIONES
--- rc=0
