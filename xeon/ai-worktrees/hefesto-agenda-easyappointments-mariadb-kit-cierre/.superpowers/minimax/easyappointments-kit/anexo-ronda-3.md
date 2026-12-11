# Anexo ronda 3 — correcciones de la revisión 2

Slug: `easyappointments-kit` · Worktree: `/home/cesar/ai-worktrees/hefesto-agenda-easyappointments-mariadb-kit-cierre`

## Qué se corrigió (los cinco ítems de `revision-2.md`)

1. **`scripts/ensayo_restauracion.sh`**: el `rm -rf` sobre una ruta cualquiera desapareció. El
   script ya no acepta un directorio de trabajo (cualquier argumento es un error de uso, código
   64); el directorio es siempre `${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-agenda-ensayos` (paso 1
   de la Tarea 4 del plan). Además, de lo que hay en ese directorio solo se borra lo que creó
   este script: lleva la marca `.hefesto-ensayo`, y si el directorio existe sin la marca y sin
   estar vacío, el script aborta en vez de borrar nada ajeno.
   Pruebas: `tests/ensayo_contrato.bats` (uso y borrado de un directorio ajeno).
2. **`.github/workflows/ci.yml`**: la comprobación del contexto de build fallaba cuando el
   contexto venía vacío (el servicio `app` sin `build` pasaba el paso). Ahora la comprobación
   vive en `scripts/comprobar-contexto-build.sh`, que falla cerrado (contexto vacío, contexto sin
   `Dockerfile` y contexto correcto tienen sus tres pruebas en `tests/deploy_contrato.bats`).
3. **`docs/CONTRATO-RESPALDO.md`**: la regla 6 exige validar las rutas del tar y este kit todavía
   no lo hace. La deuda queda escrita en el propio contrato (no solo en `catalogo.yaml`), con su
   prueba en `tests/backup_restore.bats`.
4. **`scripts/ensayo_restauracion.sh`**: imprime las líneas exactas que el plan espera
   (`destino ocupado: rechazado con codigo 5` y `servicio restaurado: healthy`).
5. **Tarea 5, criterios 1 y 2**: la evidencia de `scripts/estado-coolify.sh` quedó registrada con
   `verificar.sh`: `http://` a un host que no es loopback → `exit=2`; token ausente → `exit=1` y
   ningún secreto en pantalla.

## Docker: qué se usó y por qué

El brief del carril prohíbe `docker`/`podman`; el plan sellado de este carril tiene una sección
`## Docker permitido` que lo autoriza con un alcance exacto (solo los contenedores, volúmenes y
redes del propio ensayo, con nombre propio). El ensayo de la Tarea 4 no se puede verificar de
otra forma: levantar y destruir la MariaDB y la app reales es justamente lo que prueba el ciclo.

Se usó Docker **solo** a través del script del plan (`scripts/ensayo_restauracion.sh`), que crea
dos proyectos de compose propios (`ensayo-a`, `ensayo-b`), dos subredes `/24` propias
(`10.253.240-243.0/24`), un volumen por servicio y borra todo al terminar. No se tocó ningún
contenedor, volumen, red o imagen ajeno al ensayo, ni el entorno de otro repo.

## La suite creció: 22 → 35 pruebas

El criterio 5 de la Tarea 3 dice `bats tests/` → 22/22 en verde. La suite tiene ahora 35
pruebas, todas en verde: las 7 nuevas cubren los cambios de esta ronda (3 del ensayo, 3 del
contexto de build, 1 del contrato). El criterio se cumple en su fondo —la suite entera en verde—
; el número sube porque hay más pruebas, no menos.

## Lo que queda pendiente (no bloquea)

`scripts/restore.py`: `int(proc.stdout.strip() or "0")` da la base por vacía si MariaDB no
devuelve nada, cuando debería abortar. Lo señaló la revisión 2 como punto que no bloquea porque
viene del propio plan (código especificado por el plan sellado), así que no se tocó aquí:
cambiarlo es una re-planificación, no un arreglo de esta ronda.
