# Bloqueo — verificación final (constructor, 10-dic)

Tareas 1–3 en verde y commiteadas (0e39c70, 26fcade). Dos comprobaciones finales salen distinto de 0:

## 1. shellcheck -S warning -x tests/*.sh → rc 1 (lo provoca el bloque de la Tarea 2)

```
In tests/test_cli.sh line 30:
assert_eq 1 "$([[ -f "$peer/.bashrc" ]]; echo $?)" \
                                              ^-- SC2319 (warning): This $? refers to a condition, not a command.
```

- La línea 30 es previa al plan, pero el aviso aparece solo después de insertar el bloque literal de la Tarea 2
  (que repite el mismo patrón en la línea 50): `shellcheck` sobre `git show HEAD~2:tests/test_cli.sh` → rc 0;
  sobre el archivo actual → rc 1 (shellcheck 0.11.0).
- El plan exige insertar el bloque "exactamente" y que este shellcheck salga 0: es contradictorio. No lo rodeé
  (ni `disable` ni reescritura del patrón). Hay que decidir: p. ej. `[[ -f ... ]] && r=0 || r=1` o una directiva
  `# shellcheck disable=SC2319` con motivo, y volver a sellar.

## 2. red-team-fuzzer . → rc 1, hallazgo fuera de las líneas del plan

```
[ALTO] SECRETO_AWS_KEY — Secreto en código: AWS access key
    .gitleaks.toml:10
    muestra: - AKIA…: la clave de ejemplo publica de la documentacion de
```

Está en `.gitleaks.toml:10` (comentario sobre la clave de ejemplo pública de AWS en la allowlist), no en una línea que
agregue este plan: según «Reglas de trabajo» no se toca y queda para el arquitecto (probable falso positivo).

Resto de la final: `tests/run.sh` → Todo verde (rc 0); gitleaks → no leaks found (rc 0);
universal-pattern-detector → 0 hallazgos (rc 0).
