# hefesto-scaffold · traductor-ajustes (E1, carril corto) — aprobado 30-nov-2026

Rama `feature/traductor-e1` (local, sin push). Commits `fc9368dd..a02ff8d5`. Revisó Fable 5.2 en la ronda 1, sin ítems.
Plan sellado sin crítica externa (DeepSeek sin saldo); una sola casa revisó.

## Qué quedó
- `sistema-ir-v1`: `nombre_original` y `requiere_step_up_mfa` por operación (esquema, TypeSpec, corpus 48→51 inválidos,
  `SistemaIr::requiereStepUpMfa()`).
- Sandbox: tope duro de salida, stderr descartado, lectura tolerante a bytes no UTF-8 y a U+2028/2029/0085; se monta
  solo el binario de Node, no su prefijo.
- Módulos del perfil validados contra el origen antes de lanzar el sandbox; cobertura de V8 leída sin confianza
  (archivos regulares, sin enlaces, tope 16 MiB).
- Un rechazo descartado por inestable ya no cuenta como precondición ejercitada.

## Evidencia
pytest con POS 1131 pasan (1126 + 5 omitidos sin POS); Pest Generador sin fallos; PHPStan, Pint, ruff, mypy, bandit
limpios; escáneres 0 altos y 0 medios. Registro de verificación sin marcas retiradas ni huérfanas.

## Sin verificar / fuera de alcance
- Omisión de `requiere_step_up_mfa` vale `false` (abierta): decisión pendiente de César; el generador deberá tratar su
  ausencia como error en operaciones sensibles (carril 4).
- Matar el proceso aislado al pasar el tope depende de `carga-segura`; `/etc` y `/opt` siguen montados enteros;
  escritura a disco del proceso aislado sin acotar; unicidad de `nombre_original`.
- Los cambios sin commitear del repo del POS (` M .gitignore`, `?? middleware.js`) son de octubre, previos al programa.
- Un test «risky» de la suite del generador sigue sin identificar.
