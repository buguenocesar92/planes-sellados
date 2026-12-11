revisor=agy cuenta 2 (directo, bwrap solo lectura) casa=Google/Gemini modelo=gemini-4-neon-high
fecha: 2026-12-10T18:57:38-03:00 contexto: git archive HEAD eb8f723 + plan.md pr.diff
---
### 1. Corrección y alcance

- El diff en [pr.diff](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff) cumple exactamente con lo sellado en [plan.md](file:///home/cesar/.cache/agy2.CB1mpK/plan.md), sin cambios fuera de alcance:
  - Modifica únicamente `.github/workflows/desplegar.yml` ([pr.diff:1-13](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L1-L13)), agregando el comentario y `environment: produccion` en el job `desplegar` con sangría consistente de 4 espacios.
  - Agrega únicamente `tests/Unit/DespliegueExigeEnvironmentProduccionTest.php` ([pr.diff:14-108](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L14-L108)) con el contenido exacto especificado en el plan.
- No toca `runs-on`, otros workflows, permisos, pasos de despliegue ni otros archivos.

---

### 2. Seguridad

- **Referencias de imagen (registro, organización, mayúsculas, suplantación):** Este diff no modifica referencias de imagen, nombres de registro (`ghcr.io`) ni lógica de limpieza. No se introduce ninguna regresión aquí, pero **no puede comprobarse** el estado real de dichas referencias en el repositorio (ver sección *No comprobable*).
- **Environment de producción y aprobación del despliegue:** Declarar `environment: produccion` en el job que corre sobre `[self-hosted, municipal]` ([pr.diff:8-10](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L8-L10)) es correcto y necesario para que GitHub Actions aplique reglas de protección al despliegue.
  - Riesgo operativo externo (documentado en el plan, no resoluble desde el diff): mientras el environment `produccion` en GitHub no tenga `required_reviewers`, no habrá aprobación humana real; además, que la política de ramas del environment incluya `develop` junto a `main` ([plan.md:32-35](file:///home/cesar/.cache/agy2.CB1mpK/plan.md#L32-L35)) permitiría desplegar desde `develop` vía `workflow_dispatch` si el workflow no lo restringe.
- **Runners propios:** El job mantiene `runs-on: [self-hosted, municipal]` ([pr.diff:8](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L8)). No se agregan nuevos jobs sobre runners propios ni se modifican permisos o pasos.
- **Exposición de secretos:** El diff no añade, lee ni expone secretos ni comandos shell. El vínculo con `environment: produccion` solo tendría impacto si en GitHub se crean variables o secretos en ese environment que sombreen `vars.*` (p. ej. `RUTA_DESPLIEGUE`), algo que el plan exige revisar antes del merge.
- **Regresiones potenciales:** Si la política de ramas del environment `produccion` en GitHub no permitiera la rama desde la que se ejecuta el workflow (`default_branch` / rama de `workflow_dispatch`), el despliegue fallaría; cuando se activen `required_reviewers`, `concurrency` con `cancel-in-progress: false` retendrá despliegues en espera. Nada de esto es verificable desde el diff.

---

### 3. Tests

- **¿Detectan la regresión prevista?** Sí para los casos principales:
  - Si se elimina o cambia `environment: produccion` del job `desplegar`, falla el test en [pr.diff:88-97](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L88-L97).
  - Si se agrega un nuevo job en un `.yml` con `runs-on` `self-hosted`/`municipal`, expresión con `municipal` o referencia a `RUTA_DESPLIEGUE`, fallan los tests en [pr.diff:76-81](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L76-L81) y [pr.diff:88-97](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L88-L97).
  - Si un job de CI/construcción/limpieza declara `environment`, falla el test en [pr.diff:99-108](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L99-L108).
- **Falsos verdes y brechas de cobertura:**
  - **Glob vacío:** Al correr el archivo completo, un glob vacío **no** produce falso verde porque el primer test exige `['desplegar.yml:desplegar']` ([pr.diff:80](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L80)). Sin embargo, los tests 3 y 4 ([pr.diff:88-108](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L88-L108)) no validan que existan workflows/jobs leídos (ni jobs que no despliegan), por lo que ejecutados aisladamente (p. ej. con `--filter`) pasarían en verde con cero archivos.
  - **Workflows `.yaml` ignorados:** GitHub Actions ejecuta tanto `*.yml` como `*.yaml`, pero [pr.diff:37](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L37) solo busca `*.yml`. Un workflow futuro `.yaml` que instale en el VPS pasaría desapercibido.
  - **Bypasses en `jobInstalaEnElServidor()` ([pr.diff:50-63](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L50-L63)):**
    - Comparación sensible a mayúsculas (`in_array(..., true)` y `str_contains(..., 'municipal')`), cuando GitHub Actions evalúa etiquetas de `runs-on` sin distinguir mayúsculas (`Self-Hosted`, `Municipal`).
    - Si `runs-on` es objeto con `group` y `labels` (p. ej. `{ group: municipal, labels: [linux] }`), `$runsOn['labels']` descarta `group` ([pr.diff:53](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L53)).
    - Una expresión `runs-on` con `'self-hosted'` sin la palabra `'municipal'` (p. ej. `fromJSON('["self-hosted"]')`, que GitHub podría enrutar al runner municipal) o una expresión dentro de un array (`runs-on: ["${{ ... municipal ... }}"]`) devuelve `false` ([pr.diff:54-60](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L54-L60)).
    - No cubre reusable workflows (`uses:`) ni un job en `ubuntu-latest` que despliegue al VPS sin mencionar `RUTA_DESPLIEGUE`.

---

### 4. Hallazgos

#### Bloqueantes
Ninguno. El cambio productivo en `.github/workflows/desplegar.yml` ([pr.diff:9-10](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L9-L10)) es mínimo, seguro, sintácticamente válido y mejora la postura de seguridad; el test nuevo protege eficazmente contra la regresión principal y el conjunto del archivo no da falso verde ante glob vacío.

#### No bloqueantes
1. **`tests/Unit/DespliegueExigeEnvironmentProduccionTest.php:18` ([pr.diff:37](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L37)) — Glob limitado a `*.yml`:** Ignora archivos `.github/workflows/*.yaml`, que GitHub Actions también ejecuta. Conviene incluir ambas extensiones (p. ej. combinando `glob(... . '/*.yml')` y `glob(... . '/*.yaml')`).
2. **`tests/Unit/DespliegueExigeEnvironmentProduccionTest.php:34-41` ([pr.diff:53-60](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L53-L60)) — Heurística de `runs-on` sensible a mayúsculas y formas válidas de YAML:** Normalizar etiquetas/expresiones a minúsculas (`strtolower`), inspeccionar también `$runsOn['group']` y revisar strings dentro de `$etiquetas` evitaría evasiones accidentales; además, una expresión `fromJSON('["self-hosted"]')` sin `municipal` no queda cubierta.
3. **`tests/Unit/DespliegueExigeEnvironmentProduccionTest.php:69-89` ([pr.diff:88-108](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L88-L108)) — Sin guardia de no-vacío en tests 3 y 4:** Aunque el test 1 evita un falso verde al ejecutar el archivo completo, conviene afirmar que `$jobs` no está vacío (y que existen jobs que no instalan en el test 4) para que sigan siendo confiables al correr filtrados individualmente.
4. **`.github/workflows/desplegar.yml:248-249` ([pr.diff:9-10](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff#L9-L10)) — Protección incompleta fuera del repo (operativo):** Confirmar antes del merge las verificaciones del plan: política de ramas de `produccion` (evaluar si `develop` realmente debe poder desplegar a `produccion`), ausencia de `vars`/secretos que sombreen configuración del job, y alta posterior de `required_reviewers` para que exista aprobación efectiva.

---

### 5. Lo que no se puede comprobar (sin el repositorio completo ni acceso a GitHub)

- El resto de `.github/workflows/desplegar.yml`: triggers (`on: workflow_run` / `workflow_dispatch`), `permissions:`, `concurrency`, construcción/descarga de imágenes (`ghcr.io`, organización, minúsculas, digests), pasos ejecutados en el VPS y manejo de `github.sha` / `RUTA_DESPLIEGUE`.
- Existencia de otros workflows (`.yml` o `.yaml`) o jobs que desplieguen en el VPS, usen `self-hosted` (Xeon/municipal) o corran PRs de Dependabot.
- Estado real de los tests existentes mencionados en [plan.md](file:///home/cesar/.cache/agy2.CB1mpK/plan.md) (`ImagenEnMinusculasTest`, `LimpiezaGhcrTest`, etc.), ausencia de colisión de nombres globales en `tests/` y ejecución real de Pest, Pint y linters de workflows.
- Configuración viva en GitHub del repositorio y del environment `produccion` (`default_branch`, `deployment-branch-policies`, `required_reviewers`, variables y secretos propios del environment).
- Que el árbol base del PR coincida efectivamente con `develop` y que no haya cambios adicionales en la rama fuera de [pr.diff](file:///home/cesar/.cache/agy2.CB1mpK/pr.diff).

VEREDICTO: APROBADO
--- rc=0
