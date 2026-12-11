# feria-playwright-1611 — Playwright 1.61.1 para instalar Chromium en ubuntu 26.04

Base: `18f057cd7e06ceff87f031882fef958788981ff8` (origin/develop, rama `fix/playwright-1611`).

## Diagnóstico

`ubuntu-latest` de GitHub pasó a Ubuntu 26.04. El lock de `e2e/` fija Playwright 1.60.0
(`e2e/package-lock.json`: `node_modules/@playwright/test`, `node_modules/playwright`, `node_modules/playwright-core`,
todas 1.60.0), que no trae Chromium para esa plataforma: el paso «Instalar navegadores Playwright»
(`.github/workflows/ci.yml:386-397`, `npx playwright install --with-deps chromium` en `e2e/`) cae con
«ERROR: Playwright does not support chromium on ubuntu26.04-x64» (run 47367539686 del PR #163, 4-dic). Afecta a todo PR.

**Versión elegida: 1.61.1.** Fuente: notas de versión de Playwright (github.com/microsoft/playwright/releases):
v1.61.0 (15-jun-2026) dice «Playwright now supports Ubuntu 26.04.»; v1.61.1 (23-jun-2026) es su parche estable, y es la
misma línea que ya pasa el E2E en ubuntu 26.04 en discapacidad-graneros (#150, fusionado). La última estable es
v1.65.2, pero entre 1.62 y 1.65 hay cambios marcados como incompatibles (v1.65.0: deja de probar Node 20, los imports
`.css/.less/.scss` en tests pasan a cargarse como módulos vacíos; cambios del runner) que no se pueden probar en local
(no hay `node_modules` ni navegadores en el Xeon): se elige el salto mínimo ya probado.

El workflow **no cambia**: ya instala los navegadores con `npx playwright install --with-deps chromium` desde `e2e/`,
que usa la versión del lock (1.61.1 tras este cambio). Node del job: 24 (`ci.yml:360`), soportado.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**: subir una dependencia de desarrollo.

## Tarea 1 — subir @playwright/test a 1.61.1

### Test

Comprobador del arquitecto `/home/cesar/.local/share/sin-xeon/comprobar-playwright-1611.sh` (llama a `comprobar-playwright.py` con las tres integridades de abajo): exige `"@playwright/test":
"^1.61.1"` en `e2e/package.json` y en `packages[""].devDependencies` del lock, y que las tres entradas del lock
tengan version 1.61.1, el `resolved` del registro de npm y la integridad publicada. Sobre la base falla (rojo comprobado).
La prueba real es el job «Playwright E2E» del PR (`npm ci` rechaza un lock incoherente con `package.json`).

Integridades publicadas en npm (`npm view <paquete>@1.61.1 dist.integrity`, solo metadatos):
- `@playwright/test@1.61.1`: `sha512-8nKv6+0RJSL9FE4jYOEGXnPeM/Hg12qZpmqzZjRh3qM0Y7c3z1mrOTfFLids72RDQYVh9WpLEfR5WdpNX4fkig==`
- `playwright@1.61.1`: `sha512-DWnY5o3YbLWK4GovuAVwpqL+1VwGNdUGrRr++8j8PtQQzvAVZUIMjKQ90fY689sEJZJBbZVw1rXaOKSTitkzPQ==`
- `playwright-core@1.61.1`: `sha512-h7Qlt6m4REp25qvIdvbDtVmD4LqVXfpRxhORv9L0jzETM05p4fuPJ3dKyuSXQxDSbXnmS79HAgi9589lGSpLkg==`

### Cambio (a mano: en este host está prohibido `npm install`/`npm ci`, ni siquiera `--package-lock-only`)

1. `e2e/package.json`: `"@playwright/test": "^1.50.0"` → `"@playwright/test": "^1.61.1"`.
2. `e2e/package-lock.json`, `packages[""].devDependencies["@playwright/test"]`: `"^1.50.0"` → `"^1.61.1"`.
3. `e2e/package-lock.json`, en cada una de `node_modules/@playwright/test`, `node_modules/playwright` y
   `node_modules/playwright-core`: `version` → `"1.61.1"`; `resolved` → la misma URL con `1.61.1`
   (`.../test-1.61.1.tgz`, `.../playwright-1.61.1.tgz`, `.../playwright-core-1.61.1.tgz`); `integrity` → la de arriba;
   `dependencies.playwright` (en @playwright/test) y `dependencies["playwright-core"]` (en playwright) → `"1.61.1"`.
   Los demás campos (`dev`, `license`, `bin`, `engines`, `optionalDependencies` con `fsevents 2.3.2`) no cambian:
   coinciden con los de 1.61.1 publicados.
4. Conservar el formato del lock (JSON con 2 espacios y salto de línea final, como está): editar el texto, no
   reserializarlo con otra herramienta que reordene claves.
5. Nada más cambia: ni `.github/`, ni otras dependencias, ni `package.json` de la raíz.

### Cierre de la tarea 1

0. Rojo, una sola vez, antes de tocar nada:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-playwright-1611 1 --rojo 'bash /home/cesar/.local/share/sin-xeon/comprobar-playwright-1611.sh'`
1. Aplicar el cambio.
2. Verificación:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-playwright-1611 1 'set -e; bash /home/cesar/.local/share/sin-xeon/comprobar-playwright-1611.sh; python3 -m json.tool e2e/package-lock.json > /dev/null; python3 -m json.tool e2e/package.json > /dev/null; test "$(git diff --name-only 18f057cd7e06ceff87f031882fef958788981ff8 | sort | tr "\n" " ")" = "e2e/package-lock.json e2e/package.json "; test "$(git diff --numstat 18f057cd7e06ceff87f031882fef958788981ff8 -- e2e/package-lock.json | cut -f1)" -le 12'`
3. Commit: `git -c core.fsmonitor=false commit --only -- e2e/package.json e2e/package-lock.json` (español, con el
   porqué, sin atribución a IA). Si el sandbox lo impide, `listo-tarea-1.txt` y el arquitecto commitea.

## Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-playwright-1611 final 'bash /home/cesar/.local/share/sin-xeon/comprobar-playwright-1611.sh'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-playwright-1611 final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-playwright-1611 final 'universal-pattern-detector --with-semgrep .'
```

Escáneres: salida 1 en un archivo de esta tarea se corrige; si es ajeno, `bloqueo.md`.

## Reintentos

El paso 0 una sola vez. Si ya hay un bloque `--rojo` de la tarea 1 en `verificacion.txt`, es un reintento: se corrige
lo observado y se sigue desde el paso 2 con un commit nuevo (no `--amend`).

## Reglas

- Sin Docker, sin `npm` de ningún tipo (salvo `npm view` si hiciera falta releer metadatos), sin `composer`, sin
  `carga-segura` anidado ni `CARGA_MAX_*`. No tocar `.githooks`, `.github/`, ni `verificacion.txt`. Sin push.

## Fuera de alcance

- Subir a Playwright 1.65.x (cambios incompatibles; otro carril con prueba propia).
- `@axe-core/playwright` y demás dependencias de `e2e/`. PR #163 (sin Xeon): se actualiza con develop tras el merge.
- PR, compuerta y merge: a cargo del arquitecto.

## Por qué se sella con ARQ_CRITICA_PLAN=0

Subida de una dependencia de desarrollo pedida por el coordinador (decisión con dev-9e), mismo cambio ya fusionado en
discapacidad #150, con comprobador cuyo rojo se verificó sobre la base.

PLAN_LISTO
