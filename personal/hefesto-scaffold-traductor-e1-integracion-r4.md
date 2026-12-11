# hefesto-scaffold — traductor-e1-integracion r3/r4 (PR #182) — 2026-12-10

Estado: APROBADO (Opus, revision-1 del r4) · CI 19/19 verde sobre 4848b319 · fusionada en develop (7e0a11eb, --merge --match-head-commit, behind_by 0).

## Rojos tras integrar develop b912da6f
1. `tests/Generador/GeneradoEnPullRequestTest.php:294` (#271) exigía `diff -r --exclude=importer` mientras
   `generador.yml:256` y dos candados de la rama (`ImportadorNoViajaAProyectosTest.php:51`,
   `TraductorNoViajaAProyectosTest.php:52`) exigen `--exclude=importer --exclude=traductor`. Se alineó el literal
   (9092f139); el workflow sigue igual (ubuntu-24.04, --exclude=importer).
2. `test_un_dorado_hostil_no_rompe_ni_se_ejecuta`: la regla `credencial_sin_clasificar` de la #268
   (`importer/ir_validation.py:312-319`) rechazaba `c_______etc_passwd` clasificado internal. Fix (c17787ed):
   `clasificar_credenciales` en `traductor/lector/datos.py` (forma CREDENTIAL, nullable, sin length/default/unique),
   aplicada en `_entidad_del_modulo` y en `_Observador.ejecutar()` antes de calcular la huella, con rastro en
   informe["cambios"] y expose_headless apagado.
3. r4 (f8a5e7e0): los tests nuevos no mencionan `hefesto_data.importer` (candado de tests/importer).

## Integraciones de develop
40032f99 (previa) → c4ba6719 (#274) → 65464b87 (#272) → 4848b319 (#273), sin conflictos. Orden de merge según coordinador.

## Incidencias
- El .venv de data-py se dañó al apartarlo en /tmp (tmpfs) durante `sellar`; reconstruido con `uv sync --locked`.
  Desde entonces se aparta con rename en el mismo disco (~/ai-worktrees/.venv-aparte).
- La PR estaba en draft; se marcó ready antes del merge.
