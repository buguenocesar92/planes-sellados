# Bloqueo: el CI del PR #421 no puede quedar en verde por `composer audit` (ajeno al plan)

**Fecha:** 2026-12-04
**Rama:** `ci/docs-filtro-y-listo` · **PR:** #421 (base `develop`) · **Commit:** `a3dfb508`
**Estado del trabajo:** el código del plan está completo, verificado y commiteado. Lo que falla es
un paso del CI que no depende de este cambio.

## El síntoma literal

En la corrida `47369875691` (PR #421), el job `Pint + Pest (1/4)` falla en el **paso 11**, no en
Pest:

```
11 Auditoría de dependencias (composer audit) [failure]
12 Migraciones [skipped]
13 Permisos para las bases de Pest en paralelo [skipped]
14 Pest [skipped]
```

El paso es `.github/workflows/ci.yml:465-467`:

```yaml
      - name: Auditoría de dependencias (composer audit)
        if: matrix.shard == 1
        run: composer audit --no-dev --format=plain
```

En local, con el mismo `composer.lock` (el CI instala desde el lock):

```
$ composer audit --locked --no-dev --format=plain
Found 3 security vulnerability advisories affecting 1 package:
Package: web-token/jwt-library
Affected versions: <4.2.10|>=4.3.0,<4.3.1      (reportado 2026-12-04T08:34:21+00:00)
Package: web-token/jwt-library
Affected versions: >=4.2.7,<4.2.10|>=4.3.0,<4.3.1  (reportado 2026-12-04T08:34:21+00:00)
Package: web-token/jwt-library
Affected versions: <4.2.9                    (reportado 2026-11-29T09:53:23+00:00)
exit 1
```

Y el log del propio CI dice lo mismo (corrida `47369875691`, job `145169743921`, 2026-12-04T15:56:03Z):

```
Found 3 security vulnerability advisories affecting 1 package:
Affected versions: <4.2.10|>=4.3.0,<4.3.1
Affected versions: >=4.2.7,<4.2.10|>=4.3.0,<4.3.1
Affected versions: <4.2.9
```

## Por qué NO es de este cambio

1. **El diff no toca dependencias.** El alcance verificado del PR es exactamente de tres archivos:
   `.github/workflows/ci.yml`, `tests/Unit/FiltrosPorRutaDelCiTest.php` y
   `tools/ci/cambios-por-ruta.sh`. Ni `composer.json` ni `composer.lock` aparecen en él.
2. **`develop` está rojo hoy por el mismo paso.** Dos corridas de `develop` de hoy fallaron
   exactamente igual:

   | corrida | cuando | paso que falló |
   |---|---|---|
   | `47362543378` | 2026-12-04T15:11:38Z | Auditoría de dependencias (composer audit) |
   | `47362559053` | 2026-12-04T15:14:12Z | Auditoría de dependencias (composer audit) |

   Es decir: **la base está igual de roja**. Cualquier PR abierto hoy contra `develop` se topa con
   lo mismo.
3. **El aviso se publicó hoy**, `2026-12-04T08:34:21+00:00`, es decir después de que el plan se
   sellara. El plan no podía anticiparlo.

## Qué hay que tocar para arreglarlo (fuera del alcance de este plan)

El paquete vulnerable es `web-token/jwt-library`, **bloqueado en 4.2.8**, y lo trae por
dependencia transitiva:

```
$ composer why web-token/jwt-library
minishlink/web-push v11.0.0 requires web-token/jwt-library (^3.4.9|^4.0.6)
```

La corrección es subir `web-token/jwt-library` a **≥ 4.2.10** (o **≥ 4.3.1**): la restricción de
`minishlink/web-push` (`^4.0.6`) lo admite. Es un cambio de `composer.lock` y nada más.

Eso **no** lo hace este plan, por dos razones que el arquitecto debe pesar:

- El plan cierra el alcance: «Los cambios exactos» son tres archivos, y la verificación final
  comprueba que el diff contra `origin/develop` sea **exactamente** esos tres. Un `composer.lock`
  dentro lo rompe.
- Las actualizaciones de dependencias son otro carril: hay un flujo propio (`cve-auto-fix`, con
  `AI_GITFLOW_RULES.md`) y la regla de Laravel Boost es «no cambiar dependencias sin aprobación».
  Meter un `composer.lock` sin revisar en un PR que va de configuración del CI mezcla dos temas.

### Opciones para el arquitecto

| Opción | Qué implica |
|---|---|
| **A. PR aparte para el `composer.lock`** (recomendada) | PR propio con `composer update web-token/jwt-library --with-all-dependencies` (o `--with-dependencies`), el flujo `cve-auto-fix` lo revisa, y el PR #421 se rebasa/mergea encima. `#421` queda en verde cuando ese PR entre. |
| **B. Autorizar el `composer.lock` dentro del #421** | Habría que rehacer la verificación de alcance del plan y aceptarlo como parte de este PR. |
| **C. Aceptar el rojo del #421** | El rojo es de `develop`, no de este cambio: el gate `ci-github.sh` no pasa y el merge queda esperando de todos modos. |

## Consecuencia que hay que tener presente

El paso `composer audit` corre **antes** que Pest en el fragmento 1. Como falla, **Pest no corrió en
el fragmento 1/4**: los pasos `Migraciones`, `Permisos…` y `Pest` quedaron `skipped`.

`tests/Unit/FiltrosPorRutaDelCiTest.php` cae en el fragmento 1/4 (comprobado con
`pest --shard=1/4 --list-tests`), así que **el test nuevo todavía no se ha ejercitado en el CI del
PR**.

Estado final de la corrida `47369875691` (PR #421), job por job:

| job | resultado |
|---|---|
| ¿Qué cambió en este PR? (`cambios`) | verde |
| ¿Este árbol ya pasó el CI? | verde |
| Secretos (gitleaks) | verde |
| Trivy (vulnerabilidades) | verde |
| Redis sobrevive al reinicio | verde |
| ¿Cambió lo que instala el teléfono? | verde |
| Escenarios de terreno | verde |
| Vision (ruff, pytest) | verde |
| Transcriptor (pytest) | verde |
| Pint + Pest (2/4), (3/4), (4/4) | verde |
| Playwright E2E (1/2), (2/2) | verde |
| E2E del APK en emulador Android | skipped (no cambió el terreno) |
| **Pint + Pest (1/4)** | **rojo, en «Auditoría de dependencias (composer audit)»** |
| **CI listo** | **rojo**, en su paso «Resumir el CI», por el job anterior |

Es decir: **lo único rojo de todo el CI es el paso de auditoría de dependencias**, y por eso el
Pest del fragmento 1/4 quedó `skipped`. Localmente el archivo pasa entero (`52 passed` en la suite
de los 24 archivos que nombran `ci.yml`, y el archivo aislado en verde), pero el architecto no
debería dar por ejercitado en CI lo que el CI no llegó a correr.

## Lo que sí está verificado y no depende de este bloqueo

- Los 9 bloques de `verificacion.txt`, con su código de salida real: el rojo del TDD (4 fallos
  exactos, los que el plan predice) y las 8 verificaciones en verde.
- `actionlint` limpio, `red-team-fuzzer` sin hallazgos, `universal-pattern-detector --with-semgrep`
  sin hallazgos.
- El PR #421 abrió bien y el workflow se disparó sin `paths-ignore`: el job «¿Qué cambió en este
  PR?» (`cambios`) terminó en verde y los jobs de Pest y Playwright **arrancaron**, lo que confirma
  empíricamente que `cambios` dio `pest=true e2e=true`, como exige el plan.

## Lo que falta para el merge (independiente de este bloqueo)

El plan condiciona el merge a que **#417 entre a `develop`** y **#415 esté en `main` y desplegado**,
con aviso de dev-9e. Al momento de escribir esto ambos siguen **abiertos** (`OPEN`, `mergedAt=null`).
