# Reporte: Playwright 1.65.1 en `e2e/` (slug `playwright-2604`)

## Objetivo

El job «Playwright E2E» de `develop` estaba en rojo con
`Error: ERROR: Playwright does not support chromium on ubuntu26.04-x64`: `ubuntu-latest` ya es
Ubuntu 26.04 y `e2e/package-lock.json` fijaba `@playwright/test` 1.60.0, que no conoce esa
plataforma. Se sube Playwright en `e2e/` a la rama `^1.65.1`.

## Diff

```
 e2e/package-lock.json | 48 +++++++++++++++---------------------------------
 e2e/package.json      |  2 +-
 2 files changed, 16 insertions(+), 34 deletions(-)
```

- `e2e/package.json`: `"@playwright/test": "^1.50.0"` → `"^1.65.1"`.
- `e2e/package-lock.json`: `@playwright/test`, `playwright` y `playwright-core` pasan de 1.60.0
  a 1.65.2. Se elimina `fsevents` (dependencia opcional de macOS que 1.65.x ya no declara).
  `engines` del paquete pasa de `node >=18` a `node >=20`; el workflow usa `node-version: '24'`,
  así que el runner de GitHub cumple.
- Nada más cambió: solo esos dos archivos.

## Versión resuelta

```
@playwright/test  → 1.65.2
playwright-core   → 1.65.2
```

El rango declarado es `^1.65.1`; el lock resuelve 1.65.2, que el plan ya registra entre las
versiones publicadas que reconocen `ubuntu26.04`.

## Verificaciones (`verificacion.txt`)

| Tarea | Comando | exit |
|---|---|---|
| 1 | `grep -rqs ubuntu26.04 e2e/node_modules/playwright-core/lib` (rojo, con 1.60.0) | 1 |
| 1 | `grep -rqs ubuntu26.04 e2e/node_modules/playwright-core/lib` (verde, con 1.65.2) | 0 |
| 1 | `grep -m1 -F "\"version\": \"1.65" e2e/node_modules/@playwright/test/package.json` | 0 |
| 1 | `npm audit --prefix e2e --omit=dev --audit-level=high` | 0 |
| final | `red-team-fuzzer --base origin/develop .` | 0 |
| final | `universal-pattern-detector --with-semgrep --base origin/develop .` | 0 |
| final | `playwright install --dry-run chromium` (CLI acepta la plataforma) | 0 |
| final | `npm run typecheck --prefix e2e` (`tsc --noEmit`) | 0 |
| final | `playwright test --list` (config carga, 121 tests en 6 archivos) | 0 |

Salidas de los escáneres: `red-team-fuzzer` → 0 ALTO, 0 MEDIO; `universal-pattern-detector` →
0 ALTO, 0 MEDIO, 0 BAJO. `npm audit` → `found 0 vulnerabilities`.

`playwright install --dry-run chromium` es la comprobación directa del error del CI: con 1.65.2 el
CLI ya no rechaza `ubuntu26.04-x64` y resuelve el build genérico `linux64` (Chrome for Testing
159.0.8154.6, exit 0). Con 1.60.0 el mismo comando fallaba con
`ERROR: Playwright does not support chromium on ubuntu26.04-x64`.

Además se comprobó que `npm ci --prefix e2e` con el lock nuevo instala limpio (lock y
`package.json` sincronizados, que es lo que hace el runner) y que el typecheck y la carga de la
configuración de Playwright siguen en verde con la versión nueva.

## Commit

`ef521cf` — `test(e2e): Playwright 1.65.1, que reconoce Ubuntu 26.04 del runner de GitHub`
(autor `buguenocesar92`, sin atribución a IA, `git commit --only` sobre los dos archivos).

## Fuera de alcance respetado

No se tocaron los workflows, los tests E2E, `@axe-core/playwright` ni el resto de las
dependencias. Sin push ni PR en esta corrida: el criterio final del arquitecto («Playwright E2E»
verde en el runner) se verifica en el CI tras publicar.

## Pendiente para quien publique

1. `npm ci --prefix e2e` en el runner: con 1.65.2 la instalación de navegadores ya no rechaza
   `ubuntu26.04-x64`.
2. Confirmar que el job «Playwright E2E» queda en verde.
