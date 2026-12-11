# Instrucción del arquitecto (Opus, 10-dic) tras bloqueo-1-resuelto.md

Diagnóstico aceptado: los comandos «motivo» de las Tareas 1 y 5 (y quizá 2) son un error de forma del plan: la salida de
Pest trae colores ANSI y recorta el nombre del caso en la línea FAILED. La causa del rojo SÍ es la prevista.

Regla para seguir (sin tocar plan.md ni verificacion.txt):
1. Cada «motivo» se corre PRIMERO literal, como dice el plan. Si sale 0, listo.
2. Si sale ≠ 0, se registra además la variante corregida, con el MISMO propósito, en la misma tarea:
   - Pest con `--colors=never`, `COLUMNS=300` y la salida pasada por `sed -E "s/\x1b\[[0-9;]*m//g"`;
   - el caso se busca con `grep -qF "<nombre del caso tal como lo escribe el plan, sin FAILED.*>"`;
   - el resumen con `grep -qE "Tests:[[:space:]]+1 failed"` (y en la Tarea 2, `grep -qE "Call to undefined method .*CmsWebhookSignature::signV2"`).
   - el nombre de carga-segura con sufijo `-2` (p. ej. `cfd2-firma-develop-motivo-2`).
   Ejemplo Tarea 1 (ya corrido el literal, salió 1):
   bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 1 'bash -c "out=\$(COLUMNS=300 ~/bin/carga-segura cfd2-firma-develop-motivo-2 -- php -d memory_limit=1G vendor/bin/pest --colors=never tests/Generador/Contrato/FirmaVectoresTest.php 2>&1 | sed -E \"s/\x1b\[[0-9;]*m//g\"); echo \"\$out\" | grep -qF \"los archivos de firma que lee la app solo traen las funciones\" && echo \"\$out\" | grep -qE \"Tests:[[:space:]]+1 failed\""'
3. Si la variante corregida también sale ≠ 0: bloqueo.md y PARAR (entonces la causa no es la prevista).
4. Todo lo demás del plan sigue igual. El arquitecto apagará la compuerta mecánica en `revisar` solo por esos pares «motivo» literales.
