# Reporte — registro-panel-reader-r2

## Tarea 1 (ya commiteada en 4e51b41; acreditada con el procedimiento r2)
- Rojo: archivos de implementación de `4e51b41~1` y tests de HEAD. Fallan 1, 3, 4, 5, 6, 9 y 10; los candados 2, 7 y 8
  pasan (verificacion.txt, tarea=1 rojo=1, exit=1).
- Verde: HEAD limpio, 10/10 (tarea=1 rojo=0, exit=0). No se commiteó el estado de la base.

## Tarea 2 — commit 8ba4124
- `roles/islas/tasks/validar.yml`: tarea nueva «Validar el login y la clave del panel del portal sobre el registro»
  (reglas 1 a 4; la regla 2 también rechaza que se repita cualquier otro compartido, hallazgo H7 de la crítica).
- `tests/registro-panel-reader.bats`: los 5 tests del plan, con el test 15 reescrito según la r2 (stub de
  `islas_firma_saltar` y de `islas_sitios_*` con los valores por omisión del rol, comprobados en
  `roles/islas/defaults/main.yml`), más el test 16 (`pg_n8n_writer`, H7) que dejó el constructor anterior.
  El stub no tuvo que ampliarse: no apareció ninguna otra validación global.
- Rojo con el `validar.yml` de HEAD: 4/4 tests del filtro fallan (exit=1). Verde: 16/16 (exit=0).

## Final local
- `bats tests/registro-panel-reader.bats`: 16/16.
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO.
- `universal-pattern-detector --with-semgrep .`: 0 ALTO, 0 MEDIO, 1 BAJO (complejidad ciclomática de un `main` que no
  toca este carril). Solo analizó 3 archivos (no mira `.yml` ni `tests/`): su «0 hallazgos» no prueba nada aquí.

## Desvíos del texto del plan
- El plan r2 manda `git stash push`/`pop`; las instrucciones del encargo lo prohíben. En su lugar copié
  `validar.yml` y el bats a un directorio temporal (`mktemp -d`), restauré con `git checkout HEAD -- …` y después volví
  a copiar. El efecto es el mismo y no se tocó la pila de stash.

## Pendiente (no lo hace el constructor)
- Final remoto: `gh pr checks` (Actions de la cuenta personal bloqueado por facturación). Lo corre el arquitecto.
- Regresión de `tests/islas.bats`, `tests/isla-calify.bats`, `tests/hefesto-islas.bats` y
  `tests/hefesto-desplegar.bats`: no se corrió en local (regla de no cargar el Xeon); queda para el CI del PR.
- Push, PR, revisar/confirmar: arquitecto.
