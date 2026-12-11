Revisé el plan contra `cd.yml`, los tests que tocan el workflow (`WorkflowDeDespliegueTest`, `CdEsperaAlCiYVuelveAtrasTest`, `WorkflowRunRamaRealTest`, `CiSinTokenEnDiscoTest`, `ImagenDeProduccionTest`), `tests/Support/ExpresionDeActions.php`, `ci.yml` y `phpstan.neon`. No encontré nada que bloquee el plan.

**Lo que el plan dice y el código confirma:**
- **Las líneas citadas existen.** `IMAGEN: ghcr.io/${{ github.repository }}` está en `cd.yml:49` y `cd.yml:314`. El paso «Aislar la sesión de Docker de este job» está en `cd.yml:335`, inmediatamente antes de «Entrar al registro de GitHub» (`cd.yml:340`). En `construir`, el checkout es el primer paso (`cd.yml:143`).
- **El cambio funciona en Actions.** Un valor escrito en `$GITHUB_ENV` queda disponible en `${{ env.IMAGEN }}` (dentro de `with.tags` y de `env:` de cada paso) y en `${IMAGEN}` del script, en todos los pasos siguientes del mismo job. `construir` y `desplegar` son los únicos que usan `IMAGEN`; `vigencia` no la usa.
- **El rojo cuadra.** Sobre la base fallan exactamente 6 casos por aserción (1–5 y el caso reescrito de `WorkflowDeDespliegueTest`). Los casos 2b y 5b pasan: 2b porque `construir` contiene `env.IMAGEN` y `desplegar` contiene `${IMAGEN}`. Contar 6 basta, porque el paso 0a ya exige que 2b y 5b estén en verde.
- **Los tests vecinos siguen en verde:**
  - `CdEsperaAlCiYVuelveAtrasTest.php:119` exige `${{ env.IMAGEN }}:${{ env.SHA }}`, que el cambio conserva.
  - `CdEsperaAlCiYVuelveAtrasTest.php:121` y `:323` leen `SHA` e `IGNORADAS` del `env:` de `desplegar`, que el cambio no toca.
  - El test pasa `IMAGEN` al guion por su propio entorno (`:319`), así que no depende del YAML.
  - `WorkflowRunRamaRealTest` (`todasLasExpresiones`) da `null` para `env.IMAGEN` en ambos escenarios, así que no aparece ninguna diferencia.
- **`ci.yml` no tiene el defecto.** El job `imagen` usa el tag literal `rrhh-graneros:ci-${{ github.sha }}` (`ci.yml:378`), así que el CI no falla por mayúsculas.
- **PHPStan no entra en juego.** Solo analiza `app` (`phpstan.neon:6-7`); los tests nuevos no lo afectan.
- **Seguridad:** el valor viene de `GITHUB_REPOSITORY`, que fija GitHub, así que no hay inyección. Ningún secreto se interpola en un `run:`, y el test del caso 5 fija `GITHUB_ENV` y `GITHUB_REPOSITORY` en su propio entorno, sin leer los del proceso.

**Observaciones menores (no hace falta cambiar el plan):**
1. **El caso 5 puede quedar redundante.** El plan no dice cómo encontrar el paso fijador de `construir` en ese caso. Si el constructor lo busca por el `run` exacto, como en el caso 2, el caso 5 ejecuta la misma cadena que buscó y no agrega nada. Aun así no da un falso verde: si el YAML cambia, `$run` queda en `null` y `toBeString` falla. Buscarlo por nombre (`($paso['name'] ?? null) === 'Nombre de la imagen en minúsculas'`) sería más fiel.
2. **La regla del paso 0c es demasiado absoluta.** Ese paso lee los totales del JUnit de Pest en `testsuite[0]` (pide 0 errores y 6 fallas). El plan dice que, si el chequeo sale 1, «se corrige el test». Si la salida 1 se debiera solo a otra forma del XML (otra estructura o atributos vacíos), lo correcto sería escribir `bloqueo.md` y no tocar el test. Es poco probable que pase.
3. **La vuelta atrás tras el primer despliegue queda a cargo del arquitecto.** `.ultimo-sha-desplegado` apunta al nombre viejo `ghcr.io/muni-graneros/…`. El plan ya lo marca como riesgo y asigna la acción en «Fuera de alcance».

CRITICA: SIN_OBJECIONES
