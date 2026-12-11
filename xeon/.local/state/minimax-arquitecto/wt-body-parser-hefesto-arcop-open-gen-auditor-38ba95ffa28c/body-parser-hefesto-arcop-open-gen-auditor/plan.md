# Plan: body-parser 2.3.0 -> 2.4.x (GHSA-27r3-jxmh-p828)

## Diagnóstico

`npm audit` en dos subproyectos, antes del cambio (salida real, `npm audit --json`):

- `apps/gen-auditor` (lock `apps/gen-auditor/package-lock.json`): 1 vulnerabilidad, high. `body-parser` 2.0.0 - 2.3.0,
  GHSA-27r3-jxmh-p828 (DoS por bytes finales tras un cuerpo comprimido), fix en `>=2.4.0`. Es transitiva: la trae
  `express` 5.3.0 (`apps/gen-auditor/package.json` no declara `body-parser` directamente). La entrada está en
  `apps/gen-auditor/package-lock.json`, clave `node_modules/body-parser`, version `2.3.0`.
- `packages/arcop-open` (lock `packages/arcop-open/package-lock.json`): misma vulnerabilidad, misma versión, misma
  entrada `node_modules/body-parser`. También transitiva (vía `express` 5.3.0).

No hay cambio de código de aplicación: solo sube la versión resuelta en cada lockfile. Los `package.json` no cambian.

## Tarea 1: actualizar body-parser en apps/gen-auditor

Archivos a modificar: `apps/gen-auditor/package-lock.json` (solo las entradas de `body-parser` y, si npm lo exige, sus
dependencias directas de esa versión). NO editar el lock a mano. NO tocar `apps/gen-auditor/package.json`.

Pasos:
1. `cd apps/gen-auditor && npm update body-parser`.
2. Verificar que `name` del lock no cambió y que `node_modules/body-parser` quedó en `>=2.4.0`.
3. Verificar que `npm audit` sale con código 0.
4. `npm ci` (instala desde el lock sin modificarlo) y luego `npm test` y `npm run build`.

Test de aceptación (la verificación del paso 2 y 3; el test de la app es `npm test` existente):
```
cd apps/gen-auditor && node -e 'const l=require("./package-lock.json");const v=l.packages["node_modules/body-parser"].version;const [a,b]=v.split(".").map(Number);if(l.name!=="@hefesto/gen-auditor"||a!==2||b<4){console.error("FALLA",v,l.name);process.exit(1)}console.log("OK body-parser",v,l.name)'
```
Salida esperada: `OK body-parser 2.4.x @hefesto/gen-auditor` (x >= 0).

Comando de verificación:
```
cd apps/gen-auditor && npm audit 2>&1 | tee -a ../../.superpowers/minimax/body-parser-hefesto-arcop-open-gen-auditor/verificacion.txt; echo "exit=${PIPESTATUS[0]}" | tee -a ../../.superpowers/minimax/body-parser-hefesto-arcop-open-gen-auditor/verificacion.txt
```
Salida esperada: `found 0 vulnerabilities`, `exit=0`.

Criterios de aceptación:
- `apps/gen-auditor/package-lock.json` cambia solo en el bloque de `body-parser` (y dependencias directas que npm haya
  movido por la actualización); el diff no toca `package.json`.
- `npm audit` exit 0 con 0 vulnerabilidades.
- `npm test` en verde; `npm run build` termina sin error.

## Tarea 2: actualizar body-parser en packages/arcop-open

Archivos a modificar: `packages/arcop-open/package-lock.json` (solo entradas de `body-parser` y dependencias movidas).
NO editar a mano. NO tocar `packages/arcop-open/package.json`.

Pasos:
1. `cd packages/arcop-open && npm update body-parser`.
2. Verificar `name` del lock y versión de `node_modules/body-parser` >= 2.4.0.
3. `npm audit` exit 0.
4. `npm ci` y `npm test`.

Test de aceptación:
```
cd packages/arcop-open && node -e 'const l=require("./package-lock.json");const v=l.packages["node_modules/body-parser"].version;const [a,b]=v.split(".").map(Number);if(l.name!=="@hefesto/arcop-open"||a!==2||b<4){console.error("FALLA",v,l.name);process.exit(1)}console.log("OK body-parser",v,l.name)'
```
Salida esperada: `OK body-parser 2.4.x @hefesto/arcop-open`.

Comando de verificación:
```
cd packages/arcop-open && npm audit 2>&1 | tee -a ../../.superpowers/minimax/body-parser-hefesto-arcop-open-gen-auditor/verificacion.txt; echo "exit=${PIPESTATUS[0]}" | tee -a ../../.superpowers/minimax/body-parser-hefesto-arcop-open-gen-auditor/verificacion.txt
```
Salida esperada: `found 0 vulnerabilities`, `exit=0`.

Criterios de aceptación:
- `packages/arcop-open/package-lock.json` cambia solo en `body-parser` y dependencias movidas; `package.json` intacto.
- `npm audit` exit 0.
- `npm test` en verde (`node --test tests/*.test.js`).

## Commit

Un commit local por subproyecto o uno solo con `git commit --only -- apps/gen-auditor/package-lock.json packages/arcop-open/package-lock.json`.
Mensaje en español con el porqué: CVE/advisory GHSA-27r3-jxmh-p828 de body-parser 2.3.0, actualizado a 2.4.x.
Sin líneas Co-Authored-By ni atribución a la IA. No hacer push desde la tarea de construcción.

## Fuera de alcance

- Cualquier cambio en `package.json`, código fuente, `composer.lock`, `.githooks/`, `.git/config` o hooks.
- Actualizar otras dependencias (express, etc.) aunque npm lo sugiera.
- Commitear `.superpowers/` (artefactos locales; no deben entrar en el commit).
- Cambios en la rama `plan/hefesto-arcop-open-gen-auditor` o en el checkout principal.

PLAN_LISTO
