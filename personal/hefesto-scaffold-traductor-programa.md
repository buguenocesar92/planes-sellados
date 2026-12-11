# hefesto-scaffold — traductor E1, carril 3c-1: programas de efectos y su ejecutor (traductor-programa, r5)

Fecha: 2 de diciembre de 2026. Rama `feature/traductor-e1`, PR #182 (borrador, hacia develop).
Veredicto: APROBADO por Claude Opus (revisión final; Codex, Copilot y Gemini sin cuota o en enfriamiento).

## Qué quedó
- `expr-ir-v1` en modo programa; contrato `sistema-ir-v1` con programas recursivos (`anyOf` de ocho sentencias),
  validado igual en PHP y Python; ejecutor y emisor de programas sin `eval`; medidor contra dorados.
- Prueba real sobre el POS: 36 de 36 dorados coinciden. `por_operacion`: cash 6, close 7, open 11, settings 2;
  `por_consulta`: expected 9, tenders 1. Ninguna corrección a `programas.json`.
- Commits del código: 98b570fe, 9cf2abe2, 1bb8cbc2, 85290cc4, 488b9688 y 65f502aa (clon de argumentos).

## Proceso (lecciones)
La evidencia se rehízo cuatro veces: bloques «inicio sin fin» por el corte de 10 minutos del Bash headless mientras
carga-segura esperaba cupo; un constructor MiniMax huérfano que cruzó su evidencia con la de un sonnet y reescribió
`base-carril.txt`; y un r4 sellado en HEAD con diff vacío. El r5 lleva base en el commit del plan original (a8af8753),
26 inicios y 26 fines, y los dos escáneres estáticos registrados aparte en verde.

## Pendiente
- Evidencia final del CI del PR #182: el CI de GitHub de la cuenta personal está detenido por facturación desde las
  05:17. Antes hay que mezclar develop en la rama (conflicto solo en `.github/workflows/ci.yml`; se conserva lo de
  develop y se agrega lo del traductor).
- Siguen los carriles 3c-2 (lector que emite programas) y 4c (acciones por operación, ya criticado por Opus).
