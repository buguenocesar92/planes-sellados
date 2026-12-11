# scripts — refactoring-guru-arquitecto (continuación 2026-10-27)

**Slug:** `continuacion-20261027-refactoring-guru-validacion`
**Arquitecto del plan:** `claude-api` (aprobación definitiva)
**Revisor:** `claude-api`, ronda 3 — **VEREDICTO: APROBADO** (exit 0)
**Rama:** `feature/minimax-refactoring-guru-arquitecto` (worktree `scripts-refactoring-guru`)
**Commits:** 9, desde `386e490` hasta `e46045c`. Sin push, sin merge.

## Qué se hizo

### Tarea A — fuente canónica de la skill del arquitecto (repo `~/.config-claude`)

El fix de SIGPIPE de los 3 hooks existía solo en el working tree de una rama de
feature y **no llegaba a los hooks que `settings.json` ejecuta** (copias sin
seguimiento en la raíz del repo).

- Commit del fix en la rama: `f606a78`.
- Preservación del trabajo ajeno de `main` en `wip/main-sin-commitear-20261027`,
  2 commits (`79957f6` snapshot previo al fix, `05deee2` con el fix), hechos con
  índice temporal: no se tocó HEAD, ni el índice real, ni la pila de stash.
- `main` sigue en `843e489` con su working tree intacto (0 rutas perdidas) y el
  stash sin cambios.
- Los 3 hooks vivos quedaron con el fix y son byte-idénticos a los de la skill.
- **121/121 bats OK**; `claude-arquitecto.sh patron strategy` → exit 0.

### Tarea B — suite del detector secundario + paridad de `HIGH_CYCLOMATIC`

`pattern-detector.py` no tenía suite propia, y le faltaba el smell
`HIGH_CYCLOMATIC` (el principal lo tenía). Commit `d6aa763`.

- Nueva suite `tests/test_detector_secundario.py`: 22 tests, con fixture POSITIVO
  por cada regla (Strategy, Factory, Adapter, Builder/DTO, Facade, Decorator) y
  fixture NEGATIVO (2 ramas, 5 dependencias, 1 preocupación transversal).
- El secundario ahora tiene los 9 evaluadores del principal, con el mismo umbral
  (`UMBRAL_CICLOMATICAS = 10`) y el mismo texto de motivo/regla.
- Fijo que `--todo` **no** es del secundario (cada CLI con su contrato).

### Tarea C — pruebas del auditor, catálogos y leyenda de conveniencia

Commit `8175f37`.

- El auditor **no modifica** índice ni working tree de los repos auditados
  (test con `git init`, HEAD y `git status` idénticos antes y después).
- Tolerancia verificada: manifiesto ausente, PyYAML ausente, repo inaccesible y
  timeout (con el `PermissionError` de `Path.exists()`/`Path.is_dir()` corregido).
- Los catálogos versionado y operativo comparten slugs (test nuevo).
- El reporte trae la sección **"Resumen de conveniencia"** con la leyenda que
  separa accionables de sugerencias.

### Tarea D — auditoría del ecosistema y cierre

Commit `028e5ba`.

- Auditoría completa de **133 repos** (25 declarados + los descubiertos), exit 0.
  110 con `sí`, 0 con `no`, 23 con `-` (20 con 0 smells, 3 con error de ruta).
- Reporte: `~/Dev/reports/patrones-ecosistema-2026-10-27.md`.
- Escáneres sobre el diff de la rama: `red-team-fuzzer` **0 ALTO, 0 MEDIO** en los
  5 archivos; detector con semgrep local **0 ALTO, 0 MEDIO**, exit 0.
- Observaciones (sin refactorizar nada) en
  `.superpowers/minimax/refactoring-guru-arquitecto/observaciones-ecosistema.md`:
  110 accionables, cada uno con su plan individual pendiente.

## Verificación

- Suite del repo: **103/103 OK** (81 previos + 22 nuevos).
- Suite bats de la skill: **121/121 OK**.
- `universal-pattern-detector --with-semgrep --base 051c30c .`: exit 0, 0 ALTO.
- 3 rondas de revisión del arquitecto; la 1 y la 2 pidieron cambios y se corrigieron.

## Lo que quedó pendiente (no bloquea el cierre)

1. **8 hallazgos ALTO de `red-team-fuzzer`** sobre el repo completo: están en
   `strix-guard/tests/*.bats` (fixtures deliberados de otra sesión), preexistentes
   en la base `051c30c` y fuera del alcance del plan. El diff de esta rama tiene 0.
2. **3 rutas obsoletas en `~/Dev/mani.yaml`**: `rescate-admin-muni`, `muni-kit-host`
   y `sistema-universal` no existen en ninguna parte de `~/Dev`. El auditor avisa y
   sigue. Decisión pendiente de César (actualizar el manifiesto).
3. **El slug anterior `refactoring-guru-arquitecto`** sigue en la cola de
   provisionales. Su estado local no tiene los artefactos de la revisión, así que
   `confirmar` haría una revisión nueva. Queda documentado en `nota-estado-anterior.md`.
4. **No hubo push ni merge**, ni de esta rama ni de
   `feature/minimax-patron-arquitecto` a `main`.
