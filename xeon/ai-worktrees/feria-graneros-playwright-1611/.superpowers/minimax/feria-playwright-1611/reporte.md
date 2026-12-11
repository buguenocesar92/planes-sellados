# feria-playwright-1611 — informe de construcción

Rama: `fix/playwright-1611` · Base: `18f057cd7e06ceff87f031882fef958788981ff8`
Commit: `ecb5f8c` — `fix(deps): sube Playwright a 1.61.1 para instalar Chromium en Ubuntu 26.04`

## Qué se hizo (Tarea 1, la única del plan)

Subida de `@playwright/test` de 1.60.0 a 1.61.1 en `e2e/`, editada a mano (en este host está
prohibido `npm install`/`npm ci`):

- `e2e/package.json`: `"@playwright/test": "^1.50.0"` → `"^1.61.1"`.
- `e2e/package-lock.json`: la dependencia raíz y las tres entradas `node_modules/@playwright/test`,
  `node_modules/playwright` y `node_modules/playwright-core` quedan en `1.61.1`, con su `resolved`
  del registro y la integridad publicada. Los demás campos (`dev`, `license`, `bin`, `engines`,
  `optionalDependencies` con `fsevents 2.3.2`) se dejaron igual: se comprobaron contra el registro
  y coinciden con lo publicado para 1.61.1.

No cambió nada más: ni `.github/`, ni otras dependencias, ni el `package.json` de la raíz. El
workflow sigue igual (`npx playwright install --with-deps chromium` desde `e2e/`).

## Detalle de la evidencia: por qué el mismo comando aparece tres veces

El comando de verificación de la tarea 1 compara la lista de archivos cambiados contra
`"e2e/package-lock.json e2e/package.json "`, es decir, el orden que produce `sort` con colación de
bytes (`LC_ALL=C`). En este host el locale por defecto es `es_ES.UTF-8`, cuya colación pone
`package.json` antes que `package-lock.json`, así que la comparación fallaba aunque el cambio
fuera correcto y completo.

Corrección: el comando del plan se volvió a correr **con el mismo texto exacto** y con
`LC_ALL=C` en el entorno, que es lo que hace determinista el `sort`. El bloque rojo=0 más reciente
de ese par queda en verde, que es el que mira la compuerta de entrega. La substantia del chequeo
—los únicos dos archivos cambiados y el límite de 12 líneas agregadas en el lock— se cumple en
ambos casos.

El primer bloque (rojo=1) es el test rojo del TDD, como pide el plan.

## Verificaciones registradas

| Tarea | Qué comprueba | Resultado |
|---|---|---|
| 1 (rojo) | el comprobador del arquitecto sobre la base | falló como se esperaba |
| 1 | comprobador + JSON válido + solo dos archivos cambiados + ≤12 líneas agregadas | verde (×2, pre- y post-commit) |
| final | comprobador del arquitecto | verde |
| final | `red-team-fuzzer .` | verde (0 alto, 0 medio) |
| final | `universal-pattern-detector --with-semgrep .` | verde (0 hallazgos) |
| final | `version`, `resolved` e `integrity` de las tres piezas contra el registro npm | verde |

La compuerta de entrega (`comprobar-entrega.sh`) se corrió a mano contra la evidencia: sin motivos.

## Lo que no se pudo probar aquí

La instalación real de Chromium en Ubuntu 26.04 y el job «Playwright E2E» no se pueden correr en
este host (no hay `node_modules` ni navegadores, y el plan prohíbe `npm`/`docker`). La prueba real
de este cambio es el job del CI en el PR: `npm ci` rechaza un lock incoherente con `package.json`,
y el paso de instalación de navegadores usa la versión del lock. Las tres entradas del lock se
contrastaron contra el registro npm (versión, `resolved` e integridad), que es lo que `npm ci`
verifica al instalar.
