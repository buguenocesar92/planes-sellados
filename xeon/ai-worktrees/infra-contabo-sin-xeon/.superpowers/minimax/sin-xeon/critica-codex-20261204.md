# Crítica de Codex (gpt-5.6-luna, codex exec -s read-only), 2026-12-04, veredicto literal

1. **Referencias de línea desfasadas.** El plan cita `ci.yml:30` como comentario de yq (`.superpowers/minimax/sin-xeon/plan.md:25`), pero `ci.yml:30` es `COMPOSE`; yq está en `ci.yml:31-32`.  
   Corrección: actualizar la referencia a `ci.yml:31-32`.

2. **Las verificaciones rojas aceptan cualquier fallo.** En `.superpowers/minimax/sin-xeon/plan.md:171` y `:247`, el patrón `condiciones && ...; test $? != 0` devuelve éxito si falla cualquiera de las condiciones preliminares. `verificar.sh --rojo` puede dar por válido un rojo incorrecto (`verificar.sh:181-184`).  
   Corrección: guardar `r=$?`, comprobar independientemente código, número y nombres de fallos, e invertir el resultado solo cuando todas las expectativas coincidan.

3. **La verificación remota falla tal como está escrita.** En `.superpowers/minimax/sin-xeon/plan.md:347`, `$S` se usa dentro del comando pasado a `bash -c`; el `S=...` exterior no se exporta. `verificar.sh` ejecuta ese texto en otro shell (`verificar.sh:163-175`), por lo que acaba intentando `bash /ci-github.sh`.  
   Corrección: usar la ruta absoluta dentro del comando o `export S=...` antes de invocar `verificar.sh`.

4. **La prueba remota no exige que exista «CI listo».** `ci-github.sh` considera éxito cualquier conjunto de checks completados y verdes (`ci-github.sh:203-230`), sin comprobar el contexto `CI listo`.  
   Corrección: capturar su salida y exigir explícitamente una línea `success` para `CI listo`, además de verificar que no haya checks pendientes o no verdes.

5. **El test de forks no prueba la propiedad que declara.** `tests/ci-sin-xeon.bats` propuesto en `.superpowers/minimax/sin-xeon/plan.md:127-129` solo busca que desaparezca la expresión antigua. Pasaría si alguien añadiera `if: github.event_name != 'pull_request'` o una condición equivalente.  
   Corrección: parsear todos los jobs y rechazar condiciones que excluyan `pull_request` o forks; conservar una aserción de que el workflow tiene trigger `pull_request`.

6. **«CI listo» acepta resultados vacíos.** El script propuesto (`.superpowers/minimax/sin-xeon/plan.md:221-227`) termina con éxito si `RESULTADOS` está vacío, porque el `for` no itera. El test (`:152-165`) nunca cubre ese caso.  
   Corrección: exigir una lista no vacía y, preferiblemente, validar que el número de resultados coincide con `needs`; añadir casos vacío y valor desconocido.

7. **Hueco de seguridad en la política de runners.** La política propuesta acepta cualquier segunda etiqueta que empiece por `isla-` (`.superpowers/minimax/sin-xeon/plan.md:274-275`), incluida una expresión dinámica como `isla-${{ ... }}`. Eso permite seleccionar dinámicamente un runner propio.  
   Corrección: validar una etiqueta literal con regex de slug permitido y añadir al fixture un caso dinámico que deba rechazarse.

8. **El gitleaks final no reproduce la cobertura del CI.** El comando de `.superpowers/minimax/sin-xeon/plan.md:342` omite `.gitleaks.toml` y solo escanea el rango de commits; el workflow ejecuta escaneo de árbol e historial con configuración explícita (`.github/workflows/ci.yml:217-221`).  
   Corrección: usar `gitleaks dir .` y `gitleaks git .`, ambos con `--config .gitleaks.toml --redact --no-banner`, restringiendo el historial solo si se justifica por separado.

9. **Dependencia no declarada para los comandos locales.** Los tests nuevos invocan `python3 -I` e importan `yaml` (`.superpowers/minimax/sin-xeon/plan.md:104-120`), pero la precondición final (`:337`) no comprueba Python/PyYAML. En un entorno limpio los comandos pueden fallar antes de probar el cambio.  
   Corrección: añadir `command -v python3 && python3 -c 'import yaml'` a la precondición o documentar explícitamente el entorno requerido.

CRITICA: OBJECIONES
