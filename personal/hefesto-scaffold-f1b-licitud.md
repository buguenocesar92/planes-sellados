# hefesto-scaffold · f1b-licitud (29-nov) — APROBADO (Codex, ronda 1)
Rama feature/fabrica-f1-catalogo: 6bc023e (esquema + tests) y 976461c (README). Sin push.
- mvp.json: `datos_personales.base_licitud` enum Ley 21.719 (consentimiento|contrato|obligacion_legal|interes_vital|interes_publico|interes_legitimo), obligatoria con tiene=true y prohibida con tiene=false.
- `plan: basico` se rechaza si hay datos personales; el ejemplo pasa a contrato + intermedio.
- README: el manifiesto del MVP lo lee la fábrica (F8), ya no `desplegar --destino mvp`.
- Verificación: schemas npm test 137/137; red-team-fuzzer 0; universal-pattern-detector 0.
Pendiente: que graduacion-v1 adopte el mismo enum (dev-2c).
