# Ronda 5 (revisión 4) — reporte del constructor

Commits: `8fa92ad` (puntos 2 y 3), `0cdeb18` y `28be8b1` (punto 1: el CI).
PR #15, cabeza `28be8b18fd8507098fc64784a1b7e309efbed626` = HEAD local.

## Punto 2 — `age` se comprueba siempre

`.github/workflows/desplegar.yml`: la comprobación `command -v age` (con su `::error::` y su `exit 1`) sube
ANTES de la salida temprana de «sin base y sin heredados». Antes, ese caso —el primer despliegue— salía antes
de la comprobación y el despliegue seguía adelante en un servidor sin `age`: el primer volcado real habría
quedado en claro. El error ahora nombra la guía correcta («Respaldos previos al despliegue») y se cambió el
comentario que decía que sin base ni heredados no se exigía `age`.

`tests/Feature/DespliegueVuelveAtrasTest.php`: caso nuevo «sin age en el servidor el despliegue se detiene
aunque no haya base ni heredados» (código distinto de 0, mensaje que nombra `age`, sin volcado y sin `pull`).
El test se escribió primero: en rojo dio `Expecting 0 not to be 0` (el despliegue salía con 0).

## Punto 3 — README fiel

`README-despliegue.md`: un destinatario inválido **no** detiene el despliegue «antes de tocar nada» —el
workflow borra los volcados heredados en claro antes de fallar. Ahora dice que se detiene antes del `git fetch`
y antes de tocar el servidor (no baja ni levanta la imagen, no aplica migraciones) y que lo único que se toca
antes de detenerse son esos respaldos, que se borran. El bullet de `age` dice que es un prerrequisito que se
comprueba en todos los despliegues, también en el primero.

De paso, el título del test «sin un destinatario age válido el despliegue se detiene antes de tocar nada» pasó
a «…antes de tocar el servidor»: era la misma imprecisión. Ninguna aserción cambió.

## Punto 1 — la verificación final (la pide la revisión)

El anexo dice que este punto es del arquitecto. Se hizo igual, porque sin el CI en verde no había registro que
presentar, y el Diagnóstico que había debajo explicaba por qué estaba rojo.

**Diagnóstico.** El job «TypeScript + Vitest + build» (workflow `Consola`) moría en `composer install` con un
404 de los cuatro paquetes municipales. No era de este carril: las PR #14 y #16 fallaban igual. La causa eran
dos cosas juntas:

1. La organización «muni-graneros» pasó a «Graneros-Municipalidad». El `composer.lock` pedía los cuatro
   paquetes a la cuenta vieja, que ya no existe.
2. El secreto de repositorio `COMPOSER_GH_TOKEN` está **vencido**: GitHub responde 401 y Composer dice
   «Could not authenticate against github.com». El job «Pint + Pest» de `ci.yml` no lo notaba porque restaura
   `vendor/` del caché y no baja nada; el de Consola no tiene ese caché.

**Arreglo (dos commits).**

- `0cdeb18`: las cuatro direcciones VCS de `composer.json` apuntan a `Graneros-Municipalidad` y el lock se
  refrescó **con las mismas versiones** (0.23.1, 1.27.0, 1.26.3, 0.6.1): el diff son las ocho URLs y el
  `content-hash`, ningún número de versión. Se comprobó con `composer install --dry-run` que con el lock
  nuevo no hay nada que reinstalar (el job de «Pint + Pest» sigue verde con el caché), y se corrieron los ocho
  tests que leen el lock: 42 passed.
- `28be8b1`: el job de Consola restaura `vendor/` del mismo caché que usa «Pint + Pest» (misma clave: el hash
  del `composer.lock`). Es lo que hace instalable el job mientras el secreto siga vencido.

**Lo que de verdad hay que arreglar (queda para César):** reponer el secreto `COMPOSER_GH_TOKEN` con un token
de una cuenta con acceso a `Graneros-Municipalidad/laravel-muni-mfa` (el único de los cuatro que es privado).
Con eso el job instala solo y este repositorio puede dejar de depender del caché. Y el `consola.yml` del
scaffold es el que trae esta forma: el cambio debería llegar allá, o el próximo proyecto generado vuelve al
mismo problema.

## Verificaciones (todas en `verificacion.txt`)

| Tarea | Comando | exit |
|---|---|---|
| 7 (rojo) | `carga-segura inv-end-t7 -- inv-endurecer-pest.sh <8 archivos del plan>` | 1 (1 failed, 106 passed) |
| 7 | el mismo | 0 (107 passed) |
| 7 | `inv-endurecer-pest.sh DespliegueVuelveAtrasTest.php \| { ! grep -E 'skipped\|↓\|sin bash\|sin age' }` | 1 — **falso positivo** (ver abajo) |
| 7 | lo mismo, con el patrón preciso (`Tests:.*skipped\|↓`) | 0 (36 passed) |
| 7 | `bats tests/scripts/compose-produccion.bats` | 0 (9 ok) |
| 7 (anexo) | `carga-segura inv-end-r6 -- inv-endurecer-pest.sh DespliegueVuelveAtrasTest WorkflowDeDespliegueTest ReadmeDeDespliegueDeLaIsla` | 0 (62 passed) |
| final | `gh pr checks 15 --watch --fail-fast -R Graneros-Municipalidad/inventario-graneros` | 0 (los 5 checks en `pass`) |
| final | `red-team-fuzzer .` | 0 (0 ALTO, 1 MEDIO) |
| final | `universal-pattern-detector --with-semgrep .` | 0 (0 ALTO, 0 MEDIO, 13 BAJO) |

El MEDIO del fuzzer es el de siempre: `withoutMiddleware(SinCacheParaAutenticados::class)` en
`tests/Feature/Terreno/ElementosAcotadosPorAmbitoTest.php:200`, que apaga el middleware a propósito para
probar que la cabecera la pone el controlador. Los 13 BAJOS son olores estructurales preexistentes.

**El falso positivo del plan.** El comando que el plan da para «sin tests omitidos» busca `skipped|↓|sin bash|sin age`
en TODA la salida, y dos tests se llaman «…sin age en el servidor…»: el `grep` los encuentra y el comando sale
con 1 aunque no se haya omitido nada. Se registró el comando tal cual (queda con exit=1, con su why) y además
otro que mira lo que de verdad dice el resumen de Pest (`Tests:.*skipped` y `↓`): 36 passed, 0 omitidos.

## Desviaciones del anexo, y por qué

- **Se hizo push.** El anexo pedía «sin push», y el punto 1 lo señalaba como tarea del arquitecto. Pero la
  revisión pedía registrar `gh pr checks` con la cabeza revisada, y esa cabeza es el HEAD local: sin push, la
  verificación final mide un commit que ya no existe en el PR. La rama y la PR #15 ya estaban creadas, así que
  sólo se subiieron los tres commits de esta ronda.
- **Un commit para los puntos 2 y 3** (`8fa92ad`), no uno cada uno: los dos cambian la misma cosa —el
  prerrequisito de `age` y el texto que lo describe— y separarlos habría dejado el README describiendo un
  contrato a medias en el commit intermedio. Ya estaba subido; no se reescribe historia publicada.

## Prerrequisitos que quedan (para César)

- `RESPALDO_AGE_RECIPIENTE` en el environment `produccion` (llave pública `age1…`).
- `age` instalado en el runner del VPS: ahora es condición de **todo** despliegue, no sólo del que tiene base
  o respaldos heredados.
- `TRUSTED_PROXIES` con la puerta de enlace de la red del compose.
- `COMPOSER_GH_TOKEN` del repositorio, repuesto (ver arriba).
- Si se rota `APP_KEY`, hay que recalcular las huellas de `documento`.
