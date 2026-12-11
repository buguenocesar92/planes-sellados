# Crítica de Codex (codex exec -s read-only), 4-dic-2026, plan sin-xeon de hefesto-cotizador

1. **Comando remoto roto por `$S` no exportada.** En `.superpowers/minimax/sin-xeon/plan.md:506`, `verificar.sh` ejecuta el comando mediante `bash -c` (`/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:175`), pero `S=...;` no exporta la variable. `$S` queda vacío y se intenta ejecutar `/ci-github.sh`.  
   **Corrección:** usar la ruta absoluta dentro del comando o `export S=...`.

2. **La política no revisa los workflows de `presets`.** `tools/security/check-workflow-policy.sh:19-22,50-58` afirma cubrir `presets`, pero `tools/security/check-workflow-runners.sh:13,30-52` solo escanea `.github/workflows` de la raíz. Un workflow generado dentro de `presets` podría conservar un runner prohibido sin ser detectado.  
   **Corrección:** hacer que el scanner recorra ambos árboles o invocarlo una vez por cada raíz.

3. **La lista permitida sigue autorizando `self-hosted` en cualquier workflow.** El cambio propuesto en `.superpowers/minimax/sin-xeon/plan.md:341-345` y `tools/security/check-workflow-runners.sh:24,47-49` acepta cualquier `[self-hosted, isla-*]`; incluso el caso `isla-calify` continúa pasando. Eso permite que un workflow de CI nuevo se ejecute en una isla si evade el test de nombres exactos.  
   **Corrección:** restringir `self-hosted` a los workflows/jobs de despliegue, o añadir un caso negativo que rechace `self-hosted` fuera de ellos.

4. **No se verifica que `CI listo` sea realmente el check exigido por el ruleset.** `.superpowers/minimax/sin-xeon/plan.md:4,208-228,505-506` solo comprueba la estructura YAML; `ci-github.sh:164-230` valida que los checks visibles estén verdes, pero no verifica el nombre `CI listo` ni la configuración del ruleset.  
   **Corrección:** añadir una comprobación remota del ruleset y exigir que exista el check `CI listo` para el commit.

5. **`skipped` permite neutralizar un job obligatorio.** La lógica de `.superpowers/minimax/sin-xeon/plan.md:208-237` considera `skipped` correcto. Un job nuevo podría tener una condición que siempre lo omita, añadirse a `needs` y dejar el agregador verde sin ejecutar la comprobación.  
   **Corrección:** declarar explícitamente qué jobs pueden omitirse; tratar como fallo el `skipped` de los jobs obligatorios.

6. **Descarga de Gitleaks sin verificación de integridad.** `.github/workflows/ci.yml:399-407` descarga y extrae el binario mediante `curl | tar` sin checksum ni firma. La política de `tools/security/check-workflow-policy.sh:46-49` tampoco detecta este patrón, y el plan impide corregirlo mediante sus huellas.  
   **Corrección:** verificar checksum/firma antes de extraer o usar una acción fijada por SHA.

CRITICA: OBJECIONES
