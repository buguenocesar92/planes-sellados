# Reporte de construcción — `wcag-ci`

Rama `feature/wcag-ci` (worktree `hefesto-wcag-ci`). Plan: `plan.md`. Sin push, PR ni CI.

## Qué quedó hecho

| Tarea | Commit | Qué |
|---|---|---|
| 1 | `a84ab4d` | Núcleo puro del informe (`e2e/wcag/informe.ts`) y versiones fijadas de axe/Playwright. |
| 2 | `def10b6` | Ayudante `auditarWcag`, config `wcag.config.ts`, excepciones, `storage/a11y/.gitignore`, los tres specs con el filtro común y las dos reglas de `Exclusiones.php`. |
| 3 | `aa8c57a` | Workflow `accesibilidad.yml` con el job `a11y` y el candado de Pest. |

Tres commits, uno por tarea. La extracción de `validarEntrada` (la revisión del
arquitecto la pidió para que el método no quedara de 64 líneas) va dentro del
commit de la tarea 1: es una refactorización interna de ese núcleo, no una
tarea aparte.

## Ronda de corrección (revisión 1: CAMBIOS)

Los dos hallazgos se resolvieron:

**1. `validarExcepciones()` no devolvía las entradas «tal cual».** `validarEntrada()`
terminaba en `return { id, url, motivo, vence }`: una reconstrucción que borraba
en silencio cualquier clave propia que trajera la excepción. Ahora devuelve el
objeto original (`return cruda as Excepcion`), que es lo que pide el plan
(«Devuelve las entradas tal cual (mismas claves)»).

Evidencia: el rojo es la implementación anterior (`973983a`), que falla la
comprobación de que la entrada conserve sus claves; el verde es la actual. La
comprobación va en `verificacion.txt` (tarea 1), con el código de salida real.

*Por qué no hay un test en el repo para ese caso:* `e2e/wcag/informe.test.ts` es
una copia literal (el plan la compara con `cmp` contra el adjunto) y el CI solo
corre ese archivo (`npm run test:wcag:unit` es `node --test wcag/informe.test.ts`,
y el candado de Pest exige esa cadena exacta). Un segundo archivo de pruebas
quedaría sin correr en el CI. Por eso la comprobación se registra como comando
de verificación y no como archivo nuevo.

**2. Eran cuatro commits.** El historial se reescribió: `973983ac` (la extracción
de `validarEntrada`) se integró en el commit de la tarea 1. El árbol final es
idéntico al anterior salvo por el arreglo de `validarExcepciones()`
(`git diff 973983a HEAD` → un solo archivo, ocho líneas más).

## Verificaciones

Toda la evidencia, con el código de salida real, está en `verificacion.txt`.
Los dos tests rojos del TDD se registraron antes del código:

- Tarea 1: `node --test e2e/wcag/informe.test.ts` → rojo con `ERR_MODULE_NOT_FOUND`, verde con `# fail 0` y 20 tests.
- Tarea 3: `./vendor/bin/pest tests/Generador/AccesibilidadWcagEnCiTest.php` → rojo con 4 tests caídos, verde con 0.

En esta ronda se repitió toda la batería con el código ya arreglado: los 20
tests del núcleo, `tsc --noEmit`, el listado de Playwright, los `cmp` de los
cuatro adjuntos, Pest (tarea 3 y `tests/Generador` completo), PHPStan, `pint --test`,
`actionlint`, la política de workflows, `red-team-fuzzer` (0 ALTO / 0 MEDIO) y
`universal-pattern-detector --with-semgrep` (0 ALTO / 0 MEDIO, 2 BAJO).

El detector de patrones además se pasó archivo por archivo sobre los once
archivos de código que cambió la rama: `e2e/wcag/informe.ts` da 0 hallazgos. Los
2 BAJO que quedan en el barrido del repo son de código preexistente o de un
falso positivo: `delArbolBase()` ya era un método de 151 líneas antes de esta
rama, `consola-accesibilidad.spec.ts` bajó de 430 a 416 líneas (y el detector
cuenta los argumentos de `execFileSync` como si fueran parámetros).

La compuerta de entrega (`comprobar-entrega.sh`) sale con 0 y no queda nada sin commitear.

## Comprobación en vivo del arranque y del cierre

La medición real con navegador queda fuera de alcance (la corre el CI), pero se comprobó que
`globalSetup` y `globalTeardown` cargan y corren: con la app local en `:8001`, Playwright levantó
`preparar.ts`, terminó con `consolidar.ts` y dejó `storage/a11y/wcag-report.json` con la forma del
contrato (`version`, `estandar`, `commit` de 40 hex, `ok`, `bloqueantes`, `rutas`, `excepciones`),
`ok=false` con cero rutas medidas —que es el fallo cerrado previsto— y `wcag:comprobar` saliendo con 1.

## Lo que quedó pendiente (no es de esta tarea)

- La medición real de las rutas (`npm run test:wcag`) la corre el CI del job `a11y`.
- El paso de accesibilidad del job `e2e` de `ci.yml` sigue ahí: quitarlo estaba en la spec como
  pregunta para César y el plan lo dejó fuera de alcance.
- El informe de cierre en `~/Dev/reports/personal/` y el aviso por Telegram son del paso de cierre,
  después de la revisión.
