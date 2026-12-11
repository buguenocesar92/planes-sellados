# Traspaso a hefesto-scaffold (dev-2c / dev-9c): las islas nuevas ya no nacen con runner

Origen: carril `islas-runner-off` de infra-contabo (rama `feature/islas-runner-off`, desde `feature/hefesto-desplegar`
a318168). Entidad: solo Hefesto. Este carril **no toca hefesto-scaffold**; lo de abajo es trabajo del lado scaffold.

## Qué cambia en infra-contabo

- `runner` de una isla pasa a ser **`false` por omisión** (antes `true`). Solo tiene runner la isla que escribe
  `runner: true`. Hoy son dos, heredadas y en lista cerrada por test: `portal` y `control`. `calify` sigue en `false`.
- Sin runner, el rol `islas` no descarga el binario, no crea `~/runner`, no instala `actions-runner.service` y no usa
  `islas_runner_tokens`. Si la isla lo tenía, lo retira (unidad, enlace de habilitación y `~/runner` con `.runner` y
  `.credentials`).
- Un test de infra-contabo (`tests/islas-runner-opcional.bats`) rechaza cualquier isla nueva con `runner: true`.
- Regla que lo motiva: spec `docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md` §4.3.1 — despliega la
  sesión de operación del Xeon, nunca un runner; y la auditoría del ciclo MVP→producción (dev-2c): un repo de cliente
  comprometido no debe tener un runner dentro de su isla.

## De qué lado vive cada cosa

| Pieza | Dónde vive | Quién la cambia |
|---|---|---|
| Valor por omisión de `runner`, unidad systemd, registro con token, retiro | infra-contabo, `roles/islas/` | este carril |
| `.github/workflows/desplegar.yml` y `.github/workflows/migrar.yml` (`runs-on: [self-hosted, isla-<slug>]`) | **hefesto-scaffold**, en la raíz del repo base: viajan a cada proyecto generado | scaffold |
| `tests/Feature/WorkflowDeDespliegueTest.php` (exige que ambos workflows corran en el runner de la isla) | hefesto-scaffold | scaffold |
| `generador/Consola/ComandoProvision.php` (`scaffold provision`: imprime la entrada de `islas_lista` y el paso «registrar el runner») | hefesto-scaffold | scaffold |
| `generador/Manifiesto/Slug.php` (comentario: del slug sale la etiqueta `isla-<slug>` del runner) | hefesto-scaffold | scaffold |
| `README-despliegue.md` («Primera vez»: deploy key + runner) | hefesto-scaffold | scaffold |
| Contrato documentado «Contrato con el scaffold (deploy generado)» | infra-contabo, `README.md` | este carril lo marca como heredado |

infra-contabo **no** copia ni genera esos workflows: ninguna plantilla ni tarea del rol `islas` los nombra. Solo
documenta el contrato que deben cumplir.

Las referencias de archivo de hefesto-scaffold se leyeron en el checkout `~/Dev/personal/hefesto-scaffold`, que estaba
en la rama `feature/headless-api-openapi-contract` (55683873), **no en `origin/develop`**. Confirmar rutas y líneas
sobre `origin/develop` antes de planificar.

## Qué hay que hacer en hefesto-scaffold

1. **Los proyectos generados no deben llevar `desplegar.yml` ni `migrar.yml` con `runs-on: [self-hosted, isla-<slug>]`.**
   Con el valor nuevo, en una isla nueva esos workflows quedan en cola para siempre (no existe el runner). Lo que
   reemplaza al despliegue por workflow es `hefesto desplegar <cliente> --aplicar` desde la sesión de operación, que
   termina en `isla-desplegar <etiqueta>` dentro de la isla (spec §4.3). Decidir entre:
   - no copiarlos al proyecto generado (el repo base los conserva solo si el propio scaffold se despliega así), o
   - dejarlos fuera del todo y documentar el camino nuevo.
   Las migraciones de `migrar.yml` necesitan un camino equivalente en `hefesto desplegar` o en `isla-desplegar`: hoy
   la spec de desplegar no lo nombra. Es una pregunta abierta para quien planifique.
2. **`scaffold provision`** (`ComandoProvision.php`, bloque de texto de la entrada de isla, ~líneas 180-227 en la rama
   leída):
   - la entrada generada no trae `entrada:` ni `runner:`. Agregar `runner: false` explícito (y `entrada: tunel`, que es
     la omisión de un cliente nuevo según la spec §4.1);
   - quitar el paso 3 «runner: `make apply TAGS=islas EXTRA='-e {"islas_runner_tokens": …}'`» y la frase «El runner
     lleva la etiqueta isla-<slug>: tiene que coincidir con runs-on…»;
   - quitar la clave `runner_label` de la salida JSON (~línea 156) o marcarla como obsoleta, según quién la consuma;
   - el comentario de `recursos` («compose + build + runner») ya no aplica.
3. **`WorkflowDeDespliegueTest.php`**: hoy exige que los dos workflows existan y corran en el runner de la isla.
   Tiene que acompañar la decisión del punto 1 (borrarlo o reescribirlo); si no, el CI del scaffold obliga a
   conservar los workflows.
4. **Construcción de la imagen:** el contrato viejo decía «las imágenes se construyen en la isla (el runner) o se
   bajan». Sin runner solo queda bajarlas de GHCR, firmadas por digest (carril `scaffold-firma-imagen`, spec §4.5).
   Revisar que el proyecto generado no dependa de un build dentro de la isla (por ejemplo `COMPOSER_GH_TOKEN` como
   secreto de build en la isla, que `scaffold provision` todavía pide).
5. **`README-despliegue.md`** del scaffold: reescribir «Primera vez» sin runner.

## Qué NO cambia

- `portal` (`buguenocesar92/hefesto-portal`) y `control` (`buguenocesar92/hefesto-registro`) conservan su runner y sus
  workflows tal como están. Migrarlos a `hefesto desplegar` es una decisión de César, fuera de este carril.
- El contrato del compose (`ISLA_BIND_IP`, `ISLA_PUERTO`, `ISLA_ENV_FILE`, `env_file`, sin `ports:` extra) no cambia.
- Ningún dato ni credencial se mueve entre repos.

## Orden de integración

Este cambio de infra-contabo puede entrar antes que el del scaffold: una isla nueva sin runner con workflows viejos
solo deja jobs en cola, no despliega nada. Lo contrario (scaffold sin workflows e infra-contabo con runner por
omisión) tampoco rompe. No hay dependencia dura entre los dos.
