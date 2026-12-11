Revisé el plan contra el código real: los commits ya están en el checkout principal (`scripts/restaurar.sh`, `lib-comun.sh`, `respaldo_firma.py`, `reglas_credenciales.py`, `tests/respaldo.test.mjs`), y además `mutar.sh`, `mutar-a.sh` y `verificar.sh`.

**Lo que está bien (comprobado):**
- Las líneas citadas existen y hacen lo que dice el plan:
  - en `restaurar.sh`: 35, 47-57, 80-90, 126, 139-141, 145-147, 207-208, 212 y 242;
  - en `lib-comun.sh`: 26, 202-203, 252-262 y 284.
- La CLI de `respaldo_firma.py` coincide: `generar-clave --privada --publica`, `firmar --manifiesto --privada` y `.firma` en la línea 161.
- `reglas_credenciales.py:101` rechaza `.envrc`, `.env.local` y `config.env` por nombre. Por eso A.4 da `rechazado-secretos` en los tres casos.
- Las mutaciones de `mutar.sh` y `mutar-a.sh` aparecen una sola vez cada una, y los tests de B y A.5 las detectan como dice el plan.
- `respaldar.sh:198` escribe la línea `backup … sha256=… resultado=completed`, así que el párrafo del README describe la auditoría real.

**Objeciones**

1. **Los dos rojos por mutación pueden salir rojos aunque el test esté roto.** `mutar.sh:28-33` y `mutar-a.sh:27-32` salen 1 cuando los dos casos dan `not ok` en la copia mutada. Pero ninguno comprueba que esos casos den `ok` en la copia sin mutar. Un test de B que siempre falla daría por bueno el rojo, por ejemplo con mal la ruta del kit, un `python3` mal citado o una clave sin generar. El plan corre los rojos en el paso (2) y el verde en el (4). Si entre medio el constructor arregla B, como permite «corregir el test», la evidencia de mutación queda hecha sobre un test distinto del que pasa.
   **Corrección:** el arquitecto añade a los dos scripts, antes del bloque `python3`, una línea base:
   - correr el mismo `node --test` sobre `$d/tests/...` sin mutar;
   - exigir `grep -q '^ok .*<nombre>'` para los dos casos;
   - si no, `echo "LINEA BASE ROJA"; exit 0`.

   Además, en el plan: «Si imprime `LINEA BASE ROJA`, el rojo falla». También hay que añadir que, si B o A.5 cambian después de los rojos por mutación, hay que repetirlos antes del verde.

2. **La raíz depende del directorio actual del constructor y el plan no la fija.** `verificar.sh:105` y `mutar*.sh:8` sacan la raíz con `git rev-parse --show-toplevel` desde ese directorio. El plan prohíbe `cd`, pero llama `bash $S/verificar.sh …` sin `env -C`. Si el constructor arranca fuera del worktree, la evidencia y las mutaciones corren sobre otro repo. El checkout principal tiene la misma rama de origen y además cambios ajenos.
   **Corrección:** en Reglas, escribir que toda invocación es `env -C /home/cesar/ai-worktrees/reservas-respaldo-autenticidad bash $S/verificar.sh …`, y aplicarlo en todos los comandos de las tareas 1, 2, 3 y final.

3. **La Tarea 1 no comprueba qué archivos traen los cherry-picks.** Las Reglas prohíben editar `.github/`, `package.json` y `pnpm-*`. La Tarea 3 da por hecho que `README.md:42` sigue igual. Pero ningún criterio comprueba qué tocan `1adf009`, `41c17b9` y `ddb4c0c`. Si traen cambios en esos archivos, entran sin que nadie lo vea y chocan con las Reglas.
   **Corrección:** añadir a la verificación de la Tarea 1:
   `git diff --name-only 440b8ce HEAD | grep -vE '^(scripts/|tests/|certs/respaldo-firma\.pub$)' && exit 1 || true`
   La lista exacta de rutas permitidas la fija el arquitecto con `git show --stat` de los tres commits. Si aparece otra ruta, `bloqueo.md`.

CRITICA: OBJECIONES
