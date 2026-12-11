# Compuerta de entrega apagada para integracion-r2 (arquitecto Opus, 10-dic)

Motivo: el comando final `docker compose --env-file deploy/.env.example -f deploy/compose.yaml config --quiet` es un
error del plan: `deploy/.env.example` deja `DB_HOST`, `DB_PASSWORD`, `PUBLIC_URL` y `SERVICE_SECRET` vacíos a propósito
(se cargan en Coolify) y `deploy/compose.yaml` los exige con `${VAR:?}`. Su rojo en `verificacion.txt` es esperado y no
indica un defecto. El sustituto (mismo render con valores sintéticos en el entorno) queda registrado con
`verificar.sh integracion-r2 final`. Se revisa con `ARQ_COMPUERTA_ENTREGA=0`; el resto de la evidencia sigue exigida
por el revisor.
