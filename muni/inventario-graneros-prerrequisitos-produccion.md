# inventario-graneros: prerrequisitos del primer despliegue a producción (3-dic)

Estado leído en GitHub (`Graneros-Municipalidad/inventario-graneros`, cuenta muni-graneros), sin tocar nada.

## Código: lo que falta fusionar a develop

| PR | Qué | Revisión | Bloqueo |
|---|---|---|---|
| #14 | Bitácora de la consola legible | Codex: sin objeciones al código | Solo el CI (404 de composer) |
| #15 | Endurecimiento: A-1, A-2, M-1, M-2, M-4, M-5, M-6, B-6 | Ronda 5 en curso | CI (404) y la ronda |
| #16 | Pre-acción del tour (M-1 de onboarding) | Codex + Opus: APROBADO | Solo el CI (404) |

**Bloqueo común:** el workflow «Consola» corre `composer install` en ubuntu-latest y recibe un 404 al bajar
`muni-graneros/laravel-muni-{candados,ui,shared,mfa}`. El secreto `COMPOSER_GH_TOKEN` (del 29-nov) no alcanza esos repos
desde que se transfirieron a la organización. «CI» pasa solo porque usa la caché de `vendor`.
→ **César:** cargar un token con lectura de los repos de la organización (como secreto de la organización o del repo).

## GitHub: configuración de despliegue (todo falta en el repo transferido)

`desplegar.yml` corre tras el CI de `main` (`workflow_run`), con `environment: produccion` y
`runs-on: [self-hosted, despliegue]`, y solo si `vars.RUTA_DESPLIEGUE` no está vacía. Hoy esa variable no existe, así
que **ningún despliegue puede arrancar por accidente**.

| Prerrequisito | Estado | Lo hace |
|---|---|---|
| Environment `produccion` con **revisor obligatorio (César)** y ramas `main`/`develop` | **No existe** (la API no lista ningún environment). Si se definiera `RUTA_DESPLIEGUE` sin crearlo antes, GitHub lo crea solo y **sin revisor** (M-3) | César |
| Runner self-hosted con etiqueta `despliegue` registrado en el repo nuevo | **0 runners** registrados en el repo | César / VPS |
| Variables `RUTA_DESPLIEGUE`, `RUTA_SECRETOS`, `URL_SALUD`, `APLICAR_MIGRACIONES` | No existen (solo `RUNNER_CI=github`) | César |
| Variable `RESPALDO_AGE_RECIPIENTE` (llave pública `age1…`; la privada fuera del VPS) | No existe. Sin ella el despliegue falla a propósito (#15) | César |
| `age` instalado en el runner del VPS | Sin verificar (no entré al VPS) | VPS |
| `TRUSTED_PROXIES` = la puerta de enlace de la red del compose, no `127.0.0.1` | Sin verificar. Con #15, producción no arranca con loopback | VPS |
| Secretos sops de la isla (`RUTA_SECRETOS`) | Sin verificar | César |

## Orden propuesto

1. Token de la organización → CI en verde → fusionar #14, #16 y #15 a develop.
2. César crea el environment `produccion` con revisor, registra el runner `despliegue` de la isla y carga las variables.
3. Se provisiona la isla en el VPS (TRUSTED_PROXIES, age, secretos).
4. Release develop → main con `AUTORIZAR_MAIN=1` de César en la sesión que ejecuta; el despliegue espera la aprobación
   del environment.
