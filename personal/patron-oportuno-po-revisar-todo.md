# patron-oportuno — po-revisar-todo (21-nov)

- `revisar` con ruta opcional, `--base REF` (sin `git diff`: ls-tree/ls-files + hash propio, por los filtros clean) y `--todo`; presupuesto por archivos y segundos; JSON `esquema: 2` sin `firma_causa`; símbolos y rutas saneados (corrige un U+202E que se emitía crudo).
- `seguro.leer_crudo`: lectura por descriptores con O_NOFOLLOW componente a componente (cierra un TOCTOU de symlink); test de carrera validado con un mutante.
- Construyó Codex; aprobó Antigravity (Flash) en ronda 8 (la mayoría, rechazos mecánicos por el sandbox de Codex; límite de rondas subido a 8 para esa revisión). 520 tests.
- Fusionadas ambas en `feature/po-integracion` (4014a54): 598 tests en verde.
