# Anexo — reparación del estado tras la purga (candados-modelos-estrictos)

Fecha: 2026-12-10/11. Worktree: `~/ai-worktrees/hefesto-candados-candados-modelos-estrictos`.

## Qué se encontró

La purga del estado (2026-12-10 18:35) dejó los dos carriles de este worktree con su estado a medias:

| slug | plan en el estado | base.txt | revision-1.md | ronda |
|---|---|---|---|---|
| `candados-modelos-estrictos` (origen) | sí (32.728 B) | `641ef01…` | CAMBIOS (compuertas) | 1 |
| `candados-modelos-estrictos-r2` (evidencia rehecha) | sí (21.054 B) | `641ef01…` | APROBADO | 1 |

Los dos `plan.md` del estado son **byte a byte idénticos** a sus copias en el worktree
(`.superpowers/minimax/<slug>/plan.md`), así que ningún plan se perdió: no hubo que reconstruir ni sellar nada.

## El slug del encargo (`candados-modelos-estrictos`) está-caducado, no pendiente

Su propia compuerta mecánica (revision-1.md) lo rechazó con dos motivos y ordenó rehacerlo:

1. `Verificación en rojo (tarea final, exit 1): composer audit --format=plain`
2. `verificacion.txt no coincide con el registro de verificar.sh …: rehaz con un slug r2 y evidencia desde cero.`

Motivo 2 es una regla dura de `comprobar-entrega.sh` (regla 9: el archivo del repo tiene que ser idéntico
byte a byte al espejo que dejó `verificar.sh`): esa evidencia no se repara, se rehace. De ahí el slug r2.

Comprobado hoy con la compuerta sobre ambos carriles:

- `candados-modelos-estrictos` → **rc=1**, motivo: `Verificación en rojo (tarea final, exit 1): composer audit --format=plain`
  (el `vendor/` local tenía Carbon 3.15.1, Laravel 13.45.0 y Guzzle 8.6.2, todos con avisos de seguridad).
- `candados-modelos-estrictos-r2` → **rc=0** (sin motivos), con base `8579312…` y con base `641ef01…`.

El r2 es el carril vivo: subió los tres paquetes (Tarea 1 de su plan), re-registró la evidencia de las tareas
2-4 contra el vendor nuevo y pasó su compuerta.

## Reparación del estado (una sola línea)

El plan sellado del r2 (`plan.md`, sección «Base de revisión») dice que `sellar` escribe `base.txt` con el HEAD
del momento (`90c0551`) y que **el arquitecto debe reemplazarlo por `857931218b8dd7957501f9419f825ef017c64bf5`**
(la base del slug de origen), y que antes de cada `revisar` comprueba que el valor sea ese; "si sale distinto de 0,
no se lanza nada".

La purga lo sobrescribió con `641ef01543837191c77113d37858986d80551dd4` (la base del slug de origen), que es
justo el valor que el plan prohíbe para este carril: con él, `revisar` vería el diff de los commits del plan
(`c61ea0a`…`8579312`) en vez de exactamente las tres tareas commiteadas (`c8a872a`, `43815e5`, `90c0551`).

Se restauró el valor que el plan sellado fija, y se comprobó su precondición:

```
antes: 641ef01543837191c77113d37858986d80551dd4
ahora: 857931218b8dd7957501f9419f825ef017c64bf5
```

No se tocó ningún otro archivo del estado: `plan.md`, `revision-N.md`, `ronda.txt` y `verificacion.espejo` quedan
como estaban. No se editó `verificacion.txt` a mano ni se anexó nada a la evidencia.

## Estado verificado en local (2026-12-11)

Con el `vendor/` ya subido (Carbon 3.15.2, Laravel 13.46.0, Guzzle 8.7.0):

- `./vendor/bin/pint --test` → `{"tool":"pint","result":"passed"}` (exit 0)
- `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` → `[OK] No errors` (exit 0, nivel 8)
- `./vendor/bin/pest` → `Tests: 175 passed (637 assertions)` (exit 0)
- `composer audit --format=plain` → `No security vulnerability advisories found.` (exit 0)

Los tres commits del carril (`c8a872a`, `43815e5`, `90c0551`) no se tocan: este r2 no produce commits.

## Fuera de alcance (no se hizo aquí)

- Integrar `origin/develop` (la rama va 52 commits detrás, con 3 conflictos conocidos): otro carril, antes del PR.
- Publicar (push/PR/merge/tag/release): prohibido en este encargo.
- Partir `ningunModeloQuedaAbierto` (56 líneas, hallazgo BAJO del detector): fuera de alcance del plan sellado.
