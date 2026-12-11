# hefesto-scaffold — traductor E1, carril 3c-2: el lector emite programas (traductor-lector-programa, r2)

Fecha: 2 de diciembre de 2026. Rama `feature/traductor-e1`, PR #182 (borrador, hacia develop).
Veredicto: APROBADO por Claude Opus (revisión final; Codex, Copilot y Gemini sin cuota o en enfriamiento).

## Qué quedó
- Expresiones del lector en modo programa y `lector/programas.py` (Chain of Responsibility, como `REGLAS_DE_EFECTO`).
- POS: 19 de 19 operaciones y 7 de 7 consultas con programa; `porcentaje_sin_ia` 84,6 → 86,9.
  Dorados: 190/190 coinciden en PHP (`ProgramasLectorPosTest`).
- Reservas: 0 de 14 operaciones y 4 de 8 consultas con programa (72,6 % sin IA); sin meta en el plan.
- Commits: 9a65637a, ac8fddab, 2df5a30c, 6a2f8672, 65f8e68a, 921616c9, ccd01821 y 76a351ed (r2).

## Proceso
r1 construyó todo, pero un defecto del plan dejó la Tarea 3 sin verde: `test_operaciones_del_ir` fijaba las claves
de `receive_order` sin `programa` y el plan no autorizaba cambiarlo. El r2 lo autorizó y rehízo la evidencia
(36 inicios, 36 fines). Antes se mezcló develop en la rama (0eabd5b3; conflictos en ci.yml, data-py.yml,
CiDelNucleoTest.php y uv.lock, más un pyproject.toml con tablas duplicadas).

## Pendiente
- CI del PR #182 (suite Generador y PHPStan completos): el CI de GitHub de la cuenta personal sigue detenido por
  facturación.
- Menor: `_PRECEDENCIA` en `expresiones.py` no incluye `==` ni `!=` (paréntesis de más, resultado correcto).
- Sigue el carril 4c (acciones por operación, plan ya criticado por Opus).
