# Plan: actualizar body-parser a 2.4.0 (npm audit, GHSA-27r3-jxmh-p828)

## Diagnóstico
- Antes del cambio, `npm audit` reportaba en cada subproyecto 1 vulnerabilidad de severidad high: `body-parser` 2.0.0 - 2.3.0, advisory GHSA-27r3-jxmh-p828 (DoS por bytes finales tras un cuerpo comprimido). La versión 2.4.0 la corrige.
- `apps/gen-auditor/package-lock.json:907` y `packages/arcop-open/package-lock.json:46` tenían `node_modules/body-parser` en 2.3.0.
- `body-parser` es una dependencia transitiva: la trae `express` 5.3.0, que pide `body-parser ^2.3.0`. No aparece en ningún `package.json`, así que el cambio va solo en los lockfiles.
- La raíz del repo no tiene `package.json`, así que los comandos npm se ejecutan dentro de cada subdirectorio.
- **Estado actual, según revision-2.md:** los dos lockfiles ya están correctos (Tarea 1 cumplida). Falla solo la evidencia: `.superpowers/minimax/body-parser-arcop-open-gen-auditor-sistema-completo/verificacion.txt` tiene líneas escritas a mano que ningún comando genera:
  - línea 1: cabecera `constructor: Codex CLI…`;
  - líneas 2-3: `2.4.0 name=@hefesto/...`, compuestas a mano;
  - líneas 214 y 302: marcadores `[... exit=0]`.
- Este fallo se repitió en revision-1 y revision-2. La causa es que el archivo se armó o retocó a mano en lugar de generarlo de una sola vez con un script. La Tarea 2 lo resuelve con un único script que primero vacía el archivo y luego solo escribe salida de comandos.

## Tarea 1: subir body-parser a 2.4.0 en los dos lockfiles (YA CUMPLIDA: no tocar)
Archivos: `apps/gen-auditor/package-lock.json` y `packages/arcop-open/package-lock.json`. No tocar `package.json`.

**Esta tarea ya está hecha. NO vuelvas a ejecutar `npm install`, `npm update` ni `npm audit fix`, y NO edites los lockfiles.**

Criterios de aceptación (sin cambios):
- En cada subproyecto, `node -p "require('./package-lock.json').packages['node_modules/body-parser'].version"` devuelve `2.4.0`.
- En cada subproyecto, `npm audit` sale con código 0 y dice `found 0 vulnerabilities`.
- El campo `name` de cada `package-lock.json` no cambia: `@hefesto/gen-auditor` y `@hefesto/arcop-open`.
- `git diff --stat` solo lista los dos `package-lock.json`.
- En `apps/gen-auditor`, `npm test` pasa (29 tests) y `npm run build` termina bien.
- En `packages/arcop-open`, `npm test` pasa.

## Tarea 2: regenerar `verificacion.txt` solo con salida de comandos [corrige REPETIDO de revision-2 ítem 1]
Archivo: `.superpowers/minimax/body-parser-arcop-open-gen-auditor-sistema-completo/verificacion.txt`. Este archivo se SOBRESCRIBE por completo. No se edita.

Reglas estrictas:
- NO uses Write, Edit, `echo`, `printf` ni `cat >>` sobre ese archivo. NO le añadas cabeceras, comentarios, `name=`, `exit=`, `[resumen]` ni explicaciones.
- Para explicar algo, hazlo en tu respuesta de chat, nunca dentro del archivo.
- Si algún comando falla, NO anotes nada en el archivo. Corrige la causa y vuelve a ejecutar el script COMPLETO: el primer paso del script vacía el archivo.

Paso 1. Desde la raíz del worktree (`/home/cesar/Dev/personal/wt-body-parser-arcop-open-gen-auditor-sistema-completo`), ejecuta EXACTAMENTE este bloque, una sola vez y entero:
```bash
cd /home/cesar/Dev/personal/wt-body-parser-arcop-open-gen-auditor-sistema-completo && bash <<'EOF'
F=.superpowers/minimax/body-parser-arcop-open-gen-auditor-sistema-completo/verificacion.txt
mkdir -p "$(dirname "$F")"
: > "$F"
for d in apps/gen-auditor packages/arcop-open; do (cd "$d" && node -p "require('./package-lock.json').packages['node_modules/body-parser'].version"); done 2>&1 | tee -a "$F"
for d in apps/gen-auditor packages/arcop-open; do (cd "$d" && npm audit && npm test && { [ "$d" = apps/gen-auditor ] && npm run build || true; }) 2>&1 | tee -a "$F"; done
git diff --stat 2>&1 | tee -a "$F"
EOF
```
- La línea `: > "$F"` vacía el archivo. Todo lo demás entra únicamente por `tee -a`.
- El primer `for` es el chequeo de versión: imprime solo `2.4.0`, sin `name=`.
- El segundo `for` y el `git diff --stat` son literalmente el bloque de verificación del plan original.

Paso 2. Comprueba el archivo con este bloque, sin modificarlo:
```bash
cd /home/cesar/Dev/personal/wt-body-parser-arcop-open-gen-auditor-sistema-completo
F=.superpowers/minimax/body-parser-arcop-open-gen-auditor-sistema-completo/verificacion.txt
head -n 2 "$F"
grep -cE '^constructor:|exit=|name=@hefesto|\[resumen' "$F"
grep -c 'found 0 vulnerabilities' "$F"
grep -c '^# pass 29$' "$F"
grep -c '^# fail 0$' "$F"
grep -c 'built in' "$F"
tail -n 3 "$F"
```
Salida esperada, en este orden:
1. `2.4.0`
2. `2.4.0`
3. `0`: no hay líneas manuales. Este `grep` sale con código 1, y es lo correcto.
4. `2`
5. `1`
6. `2`
7. `1` o más (línea `✓ built in …` de vite).
8. Las 3 últimas líneas son el `git diff --stat`:
   - una línea con `apps/gen-auditor/package-lock.json | …`;
   - una línea con `packages/arcop-open/package-lock.json | …`;
   - ` 2 files changed, …`.

Criterios de aceptación:
- La línea 1 del archivo es exactamente `2.4.0` y la línea 2 también.
- No queda ninguna línea con `constructor:`, `exit=`, `name=@hefesto` ni `[resumen`.
- El archivo contiene 2 veces `found 0 vulnerabilities`, `# pass 29`, 2 veces `# fail 0` y `✓ built`.
- Termina con el `git diff --stat` que lista solo los dos lockfiles.
- `git status --short` sigue mostrando como modificados solo los dos `package-lock.json` (más `?? .superpowers/`).

## Cambios al plan
- No se cambió ningún criterio de aceptación.
- Se separó la evidencia en una Tarea 2 propia, con un script único que empieza vaciando el archivo (`: > "$F"`) y un bloque de comprobación con salida esperada exacta. Así se evita que vuelvan a aparecer líneas escritas a mano.
- El chequeo de versión pedido en revision-1 y revision-2 ahora forma parte del script, sin `name=`.

## Fuera de alcance
- Cambios en `package.json`, en los lockfiles (ya correctos), en otras dependencias o en el código de la aplicación.
- Ejecutar `npm install`, `npm update` o `npm audit fix`.
- Editar `verificacion.txt` a mano o con herramientas de edición.
- Hacer commit con atribución a la IA, push a `main`, merge, `--force`, `--no-verify` o cualquier override del hook strix-guard.
- Cambios en otros repos o en el checkout principal (`plan/arcop-open-gen-auditor-sistema-completo`).

PLAN_LISTO
