Contrasté el plan con el código real y no encontré nada que bloquee la ejecución.

**Lo que comprobé:**

- **Líneas que se reemplazan en `humo.sh`:** las cuatro comprobaciones negadas están donde dice el plan (`humo.sh:119`, `:122`, `:137` y `:141`). Las funciones `rx` (`:102`) y `falla` (`:101`) también, y el script corre con `set -euo pipefail` (`:5`). La c3 va justo después de `:169` y antes del bloque `# 4a.` (`:171`), así que no toca lo que t8 y t9 extraen (del comentario `# c2:` hasta `^modulos_cdr_cel=`, `humo-tuberias.bats:129,165`).
- **Líneas que se borran de `humo-tuberias.bats`:** son las de t3 (`:26`, `:27`, `:31` y `:32`).
- **Secuencia de t5:** el `grep -oE '(&&|\|\|) (ok|falla) "[^"]*"'` (`:103`) solo saca las dos líneas nuevas de la c3, y van detrás de la de `cdr show status` (`:86`). Los `falla "no se pudo …"` de las ramas `else` no llevan `&&` ni `||` delante, así que no entran en t5. Los `&&`/`||` de los bloques n1-n4 conservan sus mensajes y su orden.
- **Cuentas del diff:** cuadran con el plan.
  - `logger.conf.tpl`: 2 líneas añadidas, 0 borradas.
  - `humo.sh`: 7 añadidas en la Tarea 1; 31 añadidas y 4 borradas en total (cuatro bloques de 6 líneas).
  - `humo-tuberias.bats`: 3 añadidas y 1 borrada en la Tarea 1; 66 añadidas y 5 borradas en total (el bloque nuevo tiene 63 líneas).
  - `privacidad.bats`: 76 líneas.
- **Arranque de `privacidad.bats`:** sigue el patrón de `dialplan.bats:10-14`. `entrypoint.sh:68-70,80` renderiza todas las plantillas y sale con `ASTERISK_SOLO_RENDERIZAR=1`. La sintaxis de `env -u … NOMBRE=valor cmd` es válida.
- **Rojos de las dos tareas:**
  - Tarea 1: q1-q4 y t5 fallan sin el cambio, porque la plantilla de hoy (`logger.conf.tpl:1-4`) deja `[general]` vacío.
  - Tarea 2: t10-t13 fallan, porque `bloque_n` queda vacío mientras no existan los comentarios `# n1:` a `# n4:`.
- **Casos de t10-t13 con el productor caído:** una asignación `var="$(…)"` dentro de un `if` devuelve el código del productor, así que con `rx` o `docker` caídos se va por el `else` y no da ok.
- **Otros bats que pudieran amarrar las líneas viejas de `humo.sh`:** revisé `infra.bats`, `pjsip.bats` y `dialplan.bats` y no lo hacen. `infra.bats:127-131,278-286` solo mira `activar_transcripcion`, `COMPOSE` y `render_con_url_inalcanzable`. Los demás bats no los abrí; la corrida de la suite completa en el verde lo cobra.
- **Repo y script de CI:** `Graneros-Municipalidad/seguridad-graneros` es el `origin` real. `ci-github.sh` acepta `--repo` y `--sha`.

**Observaciones que no bloquean:**

1. La c3 solo revisa el primer contenedor. Los que levanta el paso 4b (`humo.sh:264`) y el `up` final (`:287`) no se revisan. Como la configuración renderizada es la misma, el `QUEUESTART` aparecería ya en el primero, así que basta.
2. Cuando la CI corra, el arquitecto tiene que lanzar `ci-github.sh` (espera hasta 90 minutos por defecto) con un plazo largo. Según la memoria, una verificación en segundo plano se corta a los 10 minutos. Esto le toca al arquitecto, no al constructor.

CRITICA: SIN_OBJECIONES
