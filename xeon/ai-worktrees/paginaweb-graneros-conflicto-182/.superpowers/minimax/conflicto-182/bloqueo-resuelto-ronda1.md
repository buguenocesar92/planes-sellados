# Bloqueo — verificación 9 de la Tarea 1 (Pest completo, comando exacto del plan)

El merge está commiteado (d0228df: padres e9b5684 y 676cf8a) y todas las verificaciones de la Tarea 1 y la final
están en verde, salvo que el comando literal del plan (`ci-php.sh php … pest`) sale con exit 2:
2384 pasan, 74 skipped, 2 fallan, ambos en `Tests\Unit\CredencialesDeDesarrolloTest`:

1. «detiene compose local sin credenciales…» — ejecuta `docker compose config` y la imagen del carril
   (`ci-php85-conflictos:8.5.13`) no trae el binario `docker` (`sh: exec: line 0: docker: not found`).
2. «el escáner no encuentra secretos…» — `ProcessTimedOutException`: gitleaks --no-git tarda ~105 s en el carril
   y el test tiene timeout de 60 s.

Ambas son limitaciones del entorno del carril, no del merge (el test es de develop, no tocado por el PR). Reintentar el
mismo comando da el mismo resultado; arreglarlo exige editar `ci-php.sh` o la imagen, prohibido por el plan.

Evidencia equivalente en verde: `p182-pest-ci` (misma imagen y BD/Redis, con el CLI docker montado y --cpus=16,
`/tmp/con182-pest-docker.sh`) → exit 0 con la suite completa. Queda registrada en `verificacion.txt`.

Decisión para el arquitecto: aceptar `p182-pest-ci` como la verificación 9, o ajustar `ci-php.sh`/la imagen
(añadir docker CLI y más CPU) y relanzar. No he editado herramientas ni el plan.
