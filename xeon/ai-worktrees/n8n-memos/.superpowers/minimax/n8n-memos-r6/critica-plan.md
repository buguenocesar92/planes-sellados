Revisé el plan completo contra el repo, `ci-github.sh` y la configuración de git. Casi todo cuadra. Comprobé:

- `compose.yaml:28` usa Memos 0.31.0.
- `docs/INTEGRACIONES.md:2-4` coincide con lo que cita el plan.
- `origin` apunta a `Hefesto-spa/hefesto-notas-memos-supabase`.
- La rama `feature/n8n-workflows` hereda `merge = refs/heads/main` (git config del checkout principal, líneas 20-22). El push explícito de la Tarea final lo resuelve.
- `ci-github.sh:20-24,82` acepta `--repo` y asigna la cuenta correcta para `Hefesto-spa`.

Seguí a mano el test literal contra el JSON, el README y el YAML literales. Los 17 tests cuadran (1 + 11 por archivo + 3 comunes + 2 propios). Las regex de `REGLAS` coinciden carácter a carácter con el `rightValue` del JSON y con el README. El patrón del `leftValue` también calza, y `alcanzables` con `Validar` bloqueado deja fuera a `Crear memo`. Las objeciones que quedan:

1. **`gh pr create` falla sin TTY** (Tarea final, paso 3, línea 1000). Si no se ejecuta en modo interactivo, `gh pr create` exige `--title` y `--body` (o `--fill`) y sale con error. El paso no pasaría.
   **Corrección:** `gh pr create -R Hefesto-spa/hefesto-notas-memos-supabase --base main --head feature/n8n-workflows --title "feat(n8n): bitácora de despliegues en Memos por webhook validado" --body "Workflow n8n del kit (n8n/), contrato node --test y CI .github/workflows/n8n.yml. Sin merge: decide César."`

2. **No está comprobado que la credencial `httpBearerAuth` exista en n8n 1.64.** El plan verifica `HttpBearerAuth.credentials.ts` solo en la rama principal de `n8n-io/n8n` (líneas 42-45). La evidencia de `n8n-nodes-base@1.64.0` cubre solo las `typeVersion` (líneas 47-49). Aun así, el README promete «n8n >= 1.64» (línea 943) y el test exige `genericAuthType: httpBearerAuth` (línea 536). No está demostrado que ese tipo de credencial genérica exista en 1.64. Si es más reciente, el workflow se importa con una credencial que la instancia no reconoce. El test no lo detecta, porque solo exige que el README traiga algún `n8n >= X.Y`.
   **Corrección:** antes de sellar, comprobar que existe `dist/credentials/HttpBearerAuth.credentials.js` en el tarball de `n8n-nodes-base@1.64.0` (`npm pack` en un directorio temporal) y dejar esa evidencia citada en el Diagnóstico.
   - Si no existe, hay dos salidas:
     - (a) subir «n8n >= …» y `n8n-nodes-base@…` del README a la primera versión que traiga el archivo y que conserve las cinco `typeVersion`;
     - (b) usar `genericAuthType: httpHeaderAuth` con una credencial `memos-api` de tipo Header Auth (`Authorization` = `Bearer memos_pat_…`), ajustando las líneas 536-537 del test, el JSON (líneas 730 y 738) y el README (líneas 903-906).

3. **El rojo de la Tarea 1 no demuestra nada del contrato propio.** El test falla al cargar por `ENOENT` en `readdirSync` (líneas 170 y 573-574), no por ninguna aserción. El TDD local no prueba que `bitacora-despliegue.json: webhook POST…` detecte un workflow mal hecho. Solo lo respalda la «prueba en seco» del arquitecto (líneas 51-53), que no queda en `verificacion.txt`.
   **Corrección:** en la Tarea 2, después de crear el JSON y antes de verificar en verde, que el constructor cree en `/tmp` una copia de `n8n/` con `"visibility: 'PRIVATE'"` cambiado a `'PUBLIC'` en el `jsonBody`. Luego registrar el rojo con `verificar.sh n8n-memos-r6 2 --rojo 'bash -c "d=$(mktemp -d) && cp -r n8n \"$d\"/ && sed -i \"s/visibility: .PRIVATE./visibility: \x27PUBLIC\x27/\" \"$d\"/n8n/workflows/bitacora-despliegue.json && node --test \"$d\"/n8n/test/workflows.test.mjs"'`.
   - Así la mutación queda registrada como evidencia, sin tocar el repo.
   - Una mutación basta.

CRITICA: OBJECIONES
