# hefesto-cotizador: dependabot fuera del Xeon (PR #19, 2-dic)

- PR #19 https://github.com/buguenocesar92/hefesto-cotizador/pull/19 (bugfix/claude-dependabot-sin-xeon → develop), head 9209c37.
- T1 (3b7a3d9): se quita el atajo de dependabot de los runs-on; `check-workflow-runners.sh` cableado en la política.
- T2 (enmienda 2-dic): merge de develop (con #20, sin rebase) y port del detector endurecido de calify-fit-api #53: lista permitida incondicional (expresión canónica, `ubuntu-24.04` exacto, `[self-hosted, isla-*]`) y fallo cerrado ante YAML multilínea, comillas sin cerrar, ubuntu-22.04 o arm. Rojo (d674db5) y verde (9209c37). Base re-sellada en c28596e4.
- Revisión: Gemini (neon-high) APROBADO provisional y Claude (opus) confirmó APROBADO. Control manual OK, escáneres 0.
- CI 7 pass + 2 skipping, headRefOid = HEAD.
- Pendiente: merge (coordinador).
