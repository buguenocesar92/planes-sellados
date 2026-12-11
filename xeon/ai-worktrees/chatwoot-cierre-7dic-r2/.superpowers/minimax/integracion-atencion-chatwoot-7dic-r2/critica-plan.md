La crítica (ronda 5) deja una sola objeción. Revisé el plan contra `tests/ensayo-e2e.sh` y `catalogo.yaml` de la rama vieja, `compose.yaml`, `.gitignore`, `.github/workflows/ci.yml`, `scripts/restore.py`, `verificar.sh`, `comprobar-entrega.sh:110-184` y `ci-github.sh`.

**Lo que se sostiene:**
- **Rojo de la Tarea 4.** En la primera llamada a `preparar_proyecto`, el `mkdir` del initdb y los `cp -R` (`tests/ensayo-e2e.sh:112-114`) corren antes del `umask 077` (`:115`). El `01-kit.sql` (`:140`) queda en 600, y el entrypoint de Postgres lo lee como `postgres`. El plan reconoce bien que el `chmod 755` y el `chmod -R go+rX` son preventivos para el destino.
- **Montajes.** `./ops:/opt/hefesto:ro` y `./certs:/run/supabase:ro` existen en `compose.yaml:40-41`, y `certs/` existe en el repo (`certs/README.md`). `restore.py:28-32` entrega las piezas por stdin, así que el `umask 077` del host no las afecta.
- **Marcas de `verificar.sh`.** El formato `### VERIFICAR fin tarea=4 rojo=1 exit=1` coincide con `verificar.sh:165,179`. La salida del comando no lleva prefijo salvo las líneas `### VERIFICAR` (`:43-51`), así que `[…] ENSAYO OK` queda literal en `verificacion.txt` y la comprobación de la fecha funciona.
- **Compuerta de entrega.** Toma como verde de cada tarea el último registro normal (`comprobar-entrega.sh:130`). En la Tarea 4 ese registro es la comprobación de la fecha. `## Tarea final` no cuenta en la regla 4. Los escáneres exigidos (regla 5) van en la Tarea 3 y en la final.
- **Árbol limpio y comillas.** `.superpowers/` está en `.gitignore:13`, así que `git status --porcelain` vacío en la final es alcanzable. Las comillas de los comandos `grep -qxF`, `awk` y `numstat` son correctas con `bash -c`. El `awk` encuentra un único `^SQL$` (`:152`).

**Objeción:**

1. **Los commits integrados podrían traer atribución a la IA o un autor que no es César, y nada lo verifica.**
   - Los 6 commits salieron de una construcción sin crítica ni revisión (Diagnóstico, líneas 18-21).
   - Se integran tal cual con `cherry-pick -x`, que conserva el mensaje y el autor originales.
   - La PR se integra con merge normal, sin squash (línea 309), así que cualquier `Co-Authored-By` o autor ajeno queda para siempre en el historial de `develop`.
   - La regla global es «NUNCA `Co-Authored-By: Claude` ni ninguna atribución a la IA; César es el único autor».

   **Corrección exacta:** añadir en la Tarea final, antes de los escáneres:
   ```
   env -C <wt> $V final 'bash -c "! git log --format=%B e4db5e43..HEAD | grep -qiE \"co-authored-by|generated with|🤖\" && test -z \"\$(git log --format=%an%x09%ae%x09%cn e4db5e43..HEAD | grep -v \"^buguenocesar92\" )\""'
   ```
   Si el autor configurado no es literalmente `buguenocesar92`, ajusta el patrón al `%an` real del commit `e4db5e43`. Añade también esta regla: si el comando sale ≠ 0, `bloqueo.md` y PARAR, sin reescribir commits (`rebase` y `commit --amend` quedan fuera del alcance del constructor). Si corriges la identidad, lo decide el arquitecto en un `-r3`.

CRITICA: OBJECIONES
