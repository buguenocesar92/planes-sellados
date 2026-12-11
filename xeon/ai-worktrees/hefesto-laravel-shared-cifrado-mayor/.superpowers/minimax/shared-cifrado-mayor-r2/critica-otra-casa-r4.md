cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-06T18:09:06-03:00 contexto: git archive HEAD c81c193 + .superpowers/minimax/shared-cifrado-mayor-r2/plan.md .superpowers/minimax/shared-cifrado-mayor-r2/check-t1.sh .superpowers/minimax/shared-cifrado-mayor-r2/bullet-desde-040.md .superpowers/minimax/shared-cifrado-mayor-r2/readme-linea-10.md README.md docs/privacidad/modulo.md
---
[FONDO] — Línea 47 / criterios 1-4 y script `check-t1.sh`: la aceptación no verifica que el texto reemplazado en `modulo.md:71` diga que `CifradoCast` falla cerrado. Una edición puede pasar borrando esa línea o poniendo una frase neutral/contradictoria mientras el resto siga coincidiendo con los auxiliares; el criterio 1 solo detecta tres frases heredadas concretas. **Corrección exacta:** añadir una comprobación de línea física idéntica, por ejemplo:
```bash
grep -qxF '(`CifradoCast`, el `encrypted` de Laravel que falla cerrado: un valor que no es un payload cifrado lanza `TextoPlanoEnColumnaCifrada`):' docs/privacidad/modulo.md || falla 1 "la línea de CifradoCast no declara el fallo cerrado"
```

CRITICA: OBJECIONES
--- rc=0
