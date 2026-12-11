# Anexo del coordinador
El coordinador ya creó /home/cesar/Dev/personal/calify-fit-api con `git init -b main` y un commit inicial (README),
para poder sellar el plan en este repo. Por eso, en la Tarea 1:
- Genera el scaffold con destino temporal (`"$SCAF/scaffold" new "Calify Fit API" "$(mktemp -d)" ...`, verificando en el
  dry-run que el slug sea `calify-fit-api`) y copia el árbol generado a este directorio con
  `rsync -a --exclude .git <tmp>/calify-fit-api/ /home/cesar/Dev/personal/calify-fit-api/` (el README generado reemplaza al inicial).
- Omite `git init`; el commit del esqueleto va encima del commit inicial existente.
- No toques `.superpowers/` salvo verificacion.txt, bloqueo.md y reporte.md.
- Si el puerto 8021/8022 o los contenedores chocan con algo que ya corre, usa los puertos libres que el scaffold permita y repórtalo.
- Memoria del host limitada: no levantes más contenedores de los necesarios y apágalos (`make down`) al terminar.

## Ronda 2 (coordinador, 2026-11-12)
- Bloqueo de Composer resuelto: usa `COMPOSER_AUTH_FILE=$HOME/.config/composer/auth-personal.json make up` (credencial de la cuenta personal
  buguenocesar92, 0600, consumida como secreto de BuildKit; NUNCA la abras, imprimas ni copies dentro del repo o de la imagen).
- El coordinador ya hizo el paso 6: repo remoto `buguenocesar92/calify-fit-api` creado, `main` y `develop` publicados, workflows
  Despliegue, Migrar y PR Preview desactivados. No hagas push.
- Ya estás en la rama `feature/backend-api` (creada desde `develop`): las tareas 2–6 van aquí. Retoma la Tarea 1 desde el paso 3.
- Puertos 8001/8002 del generador están bien; ignora 8021/8022.
- `COMPOSER_GH_TOKEN` del CI queda pendiente para César (no uses el token de gh como secreto).
- Al terminar, `make down`.

## Nota del coordinador (revisión 4)
La entrada interrumpida del docker build corresponde al corte del constructor por falta de memoria del host (reaper de Claude Code). El mismo comando se repitió completo dos veces con exit=0 (ver las entradas siguientes). Por eso esta revisión corre con ARQ_COMPUERTA_ENTREGA=0; el resto de la evidencia (tareas 1-6, escáneres) está en verde.
