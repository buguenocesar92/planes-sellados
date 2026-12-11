# Revisión de `nextcloud-kit-r4`, ronda 1

Revisé el plan sellado, `diff.patch`, `log.txt`, `status.txt` y el `verificacion.txt` completo, y contrasté la evidencia con el diff.

## Las cuatro objeciones de la revisión anterior (r3)

1. **Cambio en `docs/CONTRATO-RESPALDO.md` (commit `bfc423d`):** el plan lo declara trabajo ajeno aceptado y lo toma como base. El diff no toca ese archivo y la precondición `BASE_OK` quedó registrada (`verificacion.txt:1-3`). Resuelta.
2. **Tarea 1 sin evidencia de rojo:** ahora hay dos rojos válidos.
   - **Código viejo (`e43ecda`):** `1..14`, los casos 1 a 9 en `ok` y `not ok 13` y `not ok 14` literales, con `exit=1` (`:4-24`).
   - **Mutación de `restore.py`:** `ok 13` y `not ok 14`; el caso falla en `[ -f "$STUB_PG_RESTORE_FILE" ]` (`:25-44`). Esto confirma que el caso 14 detecta un dump que no llega a `pg_restore`.
   - **Verde actual:** catorce `ok`, con el caso 10 en skip, como pide el plan (`:45-61`).
3. **Tarea 3 de r3 con un comando distinto del plan:** ahora `bash tests/prueba-restauracion-real.sh` corrió de verdad (`:191-382`).
   - El orden de ejecución fue el del plan: 1 → 3 → 4 → 2 → final. La hora del respaldo (20:07Z, o sea 17:07 en Chile) es posterior al commit de la Tarea 4 (17:06), así que la prueba real corrió sobre el `restore.py` que se entrega.
   - Aparecen todas las líneas exigidas en orden, sin ningún `FALLO:`, y el bloque cierra con `PRUEBA REAL OK` y `exit=0`.
   - Las precondiciones `LIBRE` y `SUBREDES_LIBRES` y la limpieza posterior `LIMPIO` quedaron registradas.
4. **`catalogo.yaml` decía «13 casos, docker simulado»:**
   - El rojo falla con `AssertionError` en la primera aserción.
   - El verde da `prueba OK` y la regresión da `catalogo OK`.
   - El diff es exactamente el texto que pide el plan, en una sola línea (+1/−1).

## Tarea 4: `restore.py` limpio en ruff

- El rojo da `Found 3 errors` y el verde `All checks passed!`.
- El diff coincide literalmente con el plan:
  - el import queda entre paréntesis con los mismos seis nombres;
  - `set(...)` pasa a comprensión de conjunto `{...}`;
  - `check=False` va al final de la llamada.
- Medidas: 10 líneas añadidas y 4 quitadas, con `IMPORTS OK` y `DIFF_ACOTADO`.
- Con `check=False` el comportamiento no cambia, porque el código ya revisa `proc.returncode` a mano.

## Tarea final

- **`bats tests/`:** 23 casos y los tres de TLS (20, 21 y 22) en `ok`, sin skip.
- **Escáneres y lint:** `coolify-check` está OK, `gitleaks` no encuentra fugas, `red-team-fuzzer` reporta 0 ALTO y 0 MEDIO, y `universal-pattern-detector` reporta 0 ALTO.
- **Commits:** el `git log` desde `bfc423d` muestra solo los dos commits del plan, con sus mensajes literales y un archivo cada uno. Ninguno tiene atribución a IA.
- **`git status --short`:** solo `?? .superpowers/`.

## Seguridad y alcance

- No hay cambios fuera de alcance.
- No aparecen secretos.
- El cambio no agrega entradas externas nuevas, así que no abre vectores de inyección, IDOR ni SSRF.
- La lista de argumentos de `subprocess.run` no cambió.

Quedan observaciones que no bloquean y que la revisión anterior ya había aceptado; van al informe de cierre:
- `chown` en `Dockerfile` y en el hook;
- `verify-full` obligatorio cuando el destino no es local;
- la allowlist de gitleaks por valor;
- `docker build` en `ci.yml`.

No hay ítems de cambios.

VEREDICTO: APROBADO
