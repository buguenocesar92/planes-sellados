# hefesto-scaffold — carril R3 req-datapy (26-nov-2026)

Rama local `feature/req-datapy` (worktree /home/cesar/ai-worktrees/hefesto-req-datapy). Sin push.
Revisión Opus: **VEREDICTO: APROBADO** (revisar salida 0, ronda 1).

## Qué quedó
Paquete `data-py/src/hefesto_requerimientos/` (extra uv `requerimientos`, CI de data-py instala el extra):
anonimizador HTTP con falla cerrada + guardia de PII residual + mock; gatekeeper determinista de 5 ejes;
LLM opcional (Claude API, host fijo, entrada delimitada, fallback determinista, apagado por defecto);
sintetizador .tsp por plantillas validado con TypeSpec real; API FastAPI interna con token de servicio.

## Contrato HTTP (Bearer token de servicio, >=32 car.; cuerpo <= 64 KiB)
- POST /requerimientos/v1/analizar  {descripcion<=8000, sistema_destino slug, departamento, es_emergencia?, contexto_sistema?{entidades,campos_sensibles,roles}}
  -> 200 {descripcion_anonimizada, entidades_pii{TIPO:n}, preguntas[<=5]{eje,pregunta,tipo,opciones,bloqueante}, origen: determinista|llm}
  -> 503 {"error":"anonimizacion_fallida"} | 401 no_autorizado | 422 entrada_invalida | 413 cuerpo_demasiado_grande | 503 servicio_no_configurado
- POST /requerimientos/v1/compilar-tsp  {slug, modelo, campos[], estados[], inicial, finales[], transiciones[], respuestas[]}
  -> 200 {tsp, sha256, verificacion{verificado, ok, motivo}}

## Verificación
217 tests, ruff, mypy estricto, bandit, pip-audit, uv lock --check, red-team-fuzzer y universal-pattern-detector en verde.
Tests TypeSpec reales contra /home/cesar/ai-worktrees/req-tsp-lib (worktree detach de feature/sm-contrato).

## Pendiente
- Observación del revisor (Ley 21.719): con REQUERIMIENTOS_MODO=mock + REQUERIMIENTOS_LLM=claude los nombres
  llegarían sin anonimizar al LLM; app_desde_entorno debe anular el proveedor en modo mock (plan siguiente).
- Sin test del límite de cuerpo por streaming sin content-length (comprobado a mano).
- DeepSeek no criticó el plan (freno de secretos por la URL de prueba con user:pw).

## Corrección req-datapy-mock-llm (26-nov)
APROBADO por Opus (revisar 0). Plan 09d0881 → v2 9edca4d (la v1 traía lint roto en el test: error mío); fix e58a21d:
`app_desde_entorno` deja el proveedor LLM en None con REQUERIMIENTOS_MODO=mock, sea cual sea REQUERIMIENTOS_LLM.
Test rojo previo demostrado (una petición a api.anthropic.com con el nombre). Más 2 tests del límite de cuerpo sin
content-length (chunked): 413 sobre el límite, 200 dentro.
