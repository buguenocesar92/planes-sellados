cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-06T18:05:29-03:00 contexto: git archive HEAD 1b7157c + .superpowers/minimax/bitacora-cadena/plan.md
---
- **[FONDO] Líneas 230–255:** el verificador prohíbe transacciones y, tras leer las filas, puede declarar íntegra la cadena usando esa lectura antigua junto con consultas posteriores. Si se borra la última fila después de cargar el lote pero antes de comprobar que no hay secuencias mayores, la cabeza sigue igual y el plan permite devolver `ok` aunque la cadena ya esté rota. Importa porque el propio plan reconoce que DELETE no está protegido. **Corrección exacta:** exigir una lectura consistente de toda la verificación —transacción de solo lectura con snapshot estable en MariaDB, PostgreSQL y SQLite— y definir el resultado como integridad en ese snapshot. Añadir un test que borre la cola entre la lectura del lote y la comprobación final y que compruebe que no se informa un estado incoherente como íntegro.  

CRITICA: OBJECIONES
--- rc=0
