**Revisión de xrc-release-030, ronda 1: hay que hacer cambios.**

El código de la Tarea 2 está bien. La verificación de la Tarea 4 y la verificación final terminan con salida 1 en `verificacion.txt`, así que no se puede aprobar.

**Lo que cumple el plan**
- **Script `scripts/cd-desplegar.sh`:**
  - La guarda en `:98-108` es el bloque exacto del plan y va antes de `bot-caido`, del aviso, del `reset-failed` y de `"$CD_INSTALAR"`.
  - El `rm -f` de `:118` y la rama `elif` de `:128-130` incluyen `bot-caido-copia`, y la rama `elif` sigue avisando «bot recuperado».
  - Los comentarios de `:10-15` y `:61-69` están ajustados. No hay otros cambios en el script.
- **README y `docs/operacion.md`:** `README.md:226-227` tiene la frase pedida y `docs/operacion.md:22-23` dice «Fusionado en v0.3.0 (PR #3)», sin «sin fusionar».
- **Tests nuevos:** los siete de `tests/test_cd.py:250-335` son idénticos al plan y prueban comportamiento real contra un repo git falso con marcadores. Los existentes no se tocaron.
- **Commits:** son dos (`c474a4c` rojo, `cedc197` verde), en español, con los archivos y mensajes del plan y sin atribución a IA.
- **Rojo y verde de la Tarea 2:** en rojo, 6 fallos por aserción (el script reinstala y sale con 0), lo esperado. En verde pasan 26 y `bash -n` y shellcheck salen con 0.
- **Tareas 1, 3 y 5:** salida 0 (18, 6 sin saltados y 43 tests).
- **Seguridad:** sin inyección ni secretos. Las rutas van entre comillas y los avisos no llevan rutas.

**CAMBIOS**

1. **`CHANGELOG.md:5`: falta la entrada 0.3.0 (Tarea 4, salida 1).** No hay ningún encabezado `## … 0.3.0`, así que `grep -qE '^## .*0\.3\.0' CHANGELOG.md` falla. Todo lo del release sigue bajo «## Sin liberar (en `develop`)», y faltan entradas para el Python fijado (PR #3), la vigilancia del bot y el tope de reinicios (PR #4), el traspaso probado contra tmux real con versión 0.3.0 (PR #5) y la guarda nueva de reinstalación.
   - **Corrección:** cambiar ese encabezado por `## 0.3.0 (AAAA-MM-DD)` y añadir una línea por cada uno de esos cambios. Los ítems que ya están, incluida la línea 7 con `TRASPASO_ROOTS`, se quedan.
   - Después, volver a correr con `verificar.sh … 4` el comando de la Tarea 4 del plan, tal cual, hasta que salga con 0.
   - El commit de la Tarea 2 no tiene permitido tocar `CHANGELOG.md`, así que esto necesita un commit aparte autorizado en el plan.

2. **Verificación final con salida 1 (`verificacion.txt:2168-2169`).** `uv run ruff format --check .` informa «43 files would be reformatted». Incluye archivos versionados del código, por ejemplo `tests/test_trust_bot.py` y `tests/test_traspaso_real.py` (`verificacion.txt:2120-2165`), además de los `.superpowers/**/plan.md`. El plan pide la verificación final en verde y no hay corrida posterior que lo esté.
   - **Corrección (la decide el arquitecto, porque reformatear 43 archivos queda fuera de alcance):** una de dos.
     - **(a)** Un commit aparte `uv run ruff format .` limitado a `src/` y `tests/`, con la suite y `ruff check` en verde.
     - **(b)** Replanificar la verificación final: quitar `ruff format --check .` o limitarlo a los archivos tocados por el release. El CI (`ci.yml`) no lo ejecuta.
   - Después, volver a correr la verificación final completa con `verificar.sh … final` hasta que salga con 0.

3. **Falta la evidencia de publicación de la Tarea 2.** La entrega exige `git push -u origin fix/xrc-cd-guarda-reinstalar` y `gh pr create … --base develop`. Ni `verificacion.txt` ni el log muestran que se hayan hecho.
   - **Corrección:** registrar con `verificar.sh` la salida de `git ls-remote origin refs/heads/fix/xrc-cd-guarda-reinstalar` (el SHA debe ser `cedc197…`) y de `gh pr list -R buguenocesar92/xeon-rc-orchestrator --head fix/xrc-cd-guarda-reinstalar --json number,baseRefName`. La base debe ser `develop`.

**Notas para el informe (no bloquean)**
- `tests/test_cd_units.py` y `tests/test_python_fijado.py:17-21` solo revisan el texto. No prueban que la unidad limite los reinicios ni que `install.sh` exija `--managed-python`.
- Mientras la copia no sea desplegable y el bot siga caído, la unidad del CD queda en `failed` en cada corrida sin otro aviso. Si falta `refs/remotes/origin/main`, la copia no se reinstala sola (fallo cerrado).
- `config.py:48` (`allowed_roots` incluye `~/Dev/muni`) es anterior a este release y queda pendiente para César.

VEREDICTO: CAMBIOS
