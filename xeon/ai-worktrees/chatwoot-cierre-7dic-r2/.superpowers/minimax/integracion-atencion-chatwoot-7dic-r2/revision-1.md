Revisé el trabajo contra el plan sellado. No encontré nada que corregir: las cuatro tareas y la final cumplen lo que pedía cada una.

**Lo que comprobé, tarea por tarea**

- **Tarea 1:**
  - El rojo dio `1..9` con exactamente 3 `not ok`, y son los casos 7, 8 y 9, como mide el plan.
  - Después del cherry-pick pasan los 9 tests. `backup_restore.bats` sigue en verde.
  - El diff saca `DB_HOST` y `DB_PASSWORD` de `.env.example`, `kit.json` y `ayudante.bash`, y agrega `compara_contrato_de_receta` en `scripts/check-env.py`.
- **Tarea 2:**
  - El rojo dio `1..19` con 7 `not ok`, del 13 al 19, como pide el plan. El verde pasa los 19.
  - Los tests prueban el comportamiento de verdad: un tar con `../escapado.txt` y otro con `/absoluto.txt`, un digest alterado, una pieza que falta, una pieza intrusa y el TOC con `COMMENT - SCHEMA public`.
  - `kit_piezas.valida_miembro` rechaza rutas absolutas, rutas con `..` y cualquier miembro que no sea archivo ni directorio (enlaces incluidos), sin depender del filtro de `tarfile`. Ni `restore.py` ni `restore_db.py` usan ya `extractall`.
- **Tarea 3:**
  - El rojo es solo `not ok 1` (falta el `401`) y el verde pasa los 3 tests.
  - `ruff`, `shellcheck` y `py_compile` salen limpios.
  - Los dos escáneres salen con 0 hallazgos altos y 0 medios, antes de usar Docker.
- **Tarea 4:**
  - **Rojo:** el ensayo se corrió con el script tal como estaba y salió `FALLO: el PostgreSQL del origen no quedo healthy`, con `exit=1`. Es la causa que exige el plan.
  - **Edición:** el diff tiene exactamente las tres inserciones pedidas (`tests/ensayo-e2e.sh:955-956`, `:979-981` y `:995` del patch), con dos espacios de sangría. Quedaron registradas las dos comprobaciones: la de 6 líneas añadidas contra `f153448` y la del orden con `awk`.
  - **Verde:** el ensayo terminó con `ENSAYO OK` a las `2026-12-10T16:54:16-03:00` y `exit=0`.
  - **Catálogo:** la fecha de `ultimo_ensayo` en `catalogo.yaml` pasó a `2026-12-10`, que coincide con esa marca. Se registró el digest de `pgvector/pgvector:pg17`.
  - **Commit:** lleva el mensaje literal del plan y toca solo esas dos rutas (2 +1 −1 y 6 +0).
- **Tarea final:**
  - Corrió los 8 comandos y todos salieron 0: `bats` (31 tests), `shellcheck`, `ruff`, `compose config` de la raíz y de `deploy`, `diff --check`, árbol limpio sin `.superpowers`, autoría sin atribución a IA y los dos escáneres.
  - El `status.txt` confirma que el árbol está limpio.

**Alcance:** los archivos del diff son exactamente los de los 6 cherry-picks más los 2 del commit de la Tarea 4. No hay cambios en `ops/`, `sql/`, `compose*.yaml` ni `docs/CONTRATO-RESPALDO.md`.

**Seguridad:** no hay secretos reales. Las claves de `tests/ensayo-e2e.sh` son sintéticas y el plan las acepta. No veo inyección ni SSRF. El tar se valida antes de extraer.

**Lo que no pude comprobar y deuda que queda (fuera de alcance):**
- El plan pedía antes del verde unos `docker pull` y un `ss` que no se registran. No tengo evidencia de que se corrieran. No bloquea, porque el verde salió en 0.
- `pgvector/pgvector:pg17` sigue sin fijar por digest.
- `catalogo.bats` no ancla la fecha a `ultimo_ensayo`.
- La CI no corre el ensayo e2e.

**Esta aprobación es provisional.** El diff toca zona sensible (`.env.example` y `deploy/README.md`), así que antes del push hace falta `confirmar` de otra casa (Copilot o Codex). La descripción de la PR debe llevar la nota literal sobre `f153448` y el `401` de Coolify que pide el plan.

VEREDICTO: APROBADO
