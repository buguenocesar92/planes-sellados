# ytm-curator-d — cierre 5-dic-2026

```
Repo: ytm-curator-d
Estado inicial: repo ya existía en Hefesto-spa (PRIVATE, rama por omisión main).
  Checkout local en ~/Dev/personal/ytm-curator-d, rama main, tree con artefactos
  internos sin versionar (.superpowers/: plan.md, logs de construcción y revisiones;
  verificacion.txt modificado). La release a main YA ESTABA HECHA por un carril
  paralelo, cinco horas antes de este cierre.
Qué hice: verificación del estado real. NO hubo publicación en este carril porque no
  había nada que publicar: la release ya estaba mergeada. Se comprobó que develop es
  ancestro de main, que la CI de main está verde y que el alcance del plan (6 tareas)
  está completo en el historial. No se tocó ningún archivo del repo.
PR: #1 feature/endurecer → develop (MERGED 2026-12-06T02:08:52Z, mc d4196ee) y
    #2 develop → main «Release: CI real, logs sin secretos y MiniMax por defecto»
    (MERGED 2026-12-06T02:11:57Z, mc 0284e7b)
    Merge develop: d4196ee6126a9d26b782fd08336ff3cc84f26744
    Release main: 0284e7b36420d29e413a5283ce58720db912ac0a
CI: verde. 4 runs, todos completed/success:
    47596540739 CI feature/endurecer (02:07:07Z)
    47596692835 CI develop          (02:08:55Z)
    47596800128 CI develop          (02:10:07Z)
    47596970799 CI main             (02:11:59Z)
    El flujo (.github/workflows/ci.yml) corre la suite real: ruff, mypy --strict,
    pytest y `docker compose config -q`.
Producción: no despliega. El repo solo tiene el flujo de CI: no hay imagen.yml ni
    trabajo de despliegue, y no hay tags. Hay Dockerfile y docker-compose.yml, y el
    README documenta correrlo a mano (`docker compose up -d`; `docker compose run
    --rm ytm-curator --run-once all --dry-run` para la pasada en simulacro). Para
    ponerlo en producción hay que construir la imagen y levantar el compose a mano en
    el VPS de Hefesto (Contabo); no hay ruta automática desde GitHub.
Qué quedó a medias:
  - La suite local no se pudo correr en esta máquina: el venv del repo está roto
    (`.venv/bin/python` → `/usr/bin/python3.12`, que no está instalado; el sistema
    tiene Python 3.14.4). La evidencia que sostiene el verde es la CI de GitHub, que
    corre la suite real (pytest, ruff y mypy --strict) sobre el mismo commit.
  - Los artefactos internos del plan (.superpowers/) siguen sin versionar y sin
    publicar, como corresponde.
  - El repo no tiene despliegue automático: si se quiere en producción, es trabajo
    manual (imagen + compose) en el VPS de Contabo.
```
