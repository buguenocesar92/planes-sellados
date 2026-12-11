# seg-e2e-npm-r1 — Cerrar los avisos high de minimatch y tar que bloquean el CI de develop→main

Worktree `/home/cesar/ai-worktrees/seg-e2e-npm`, rama `fix/e2e-develop-npm`, base `4ad63780`. Sin push.

## Diagnóstico

- El job «Pint + Pest» de #407 (develop→main, sha 5b9a819a) falla en el paso «Auditoría de dependencias de Node (npm audit)» (`.github/workflows/ci.yml:449-452`): `npm audit --json` + `node tools/ci/auditar-npm.mjs --informe`.
- Reproducido en local: `auditar-npm.mjs` sale 1 con dos avisos high sin excepción (la lista `tools/ci/npm-audit-excepciones.json` está vacía):
  - **GHSA-cf2h-pxjq-68xw** en `minimatch` (rango 7.4.0–11.0.7). El lock tiene `node_modules/minimatch` 11.0.4.
  - **GHSA-25mm-r35j-6hgm** en `tar` (rango >=7.5.22 <8.0.0). El lock tiene `node_modules/tar` 7.5.22.
- `npm audit` informa `fixAvailable: true` para ambos dentro de la misma versión mayor.

**Decisión del arquitecto:** se arregla subiendo esos dos paquetes en el lock, no con excepciones. No se toca ninguna otra dependencia.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque es una actualización del lockfile de dos dependencias transitivas, sin código que estructurar.

## Tarea 1 — Subir minimatch y tar en el lock

1. Usar el npm de `/home/cesar/.nvm/versions/node/v24.22.0/bin` (exportarlo en PATH). Ejecutar `npm audit fix --no-fund` **sin** `--force`.
2. Revisar `git diff --stat`:
   - solo deben cambiar `package-lock.json` y, como mucho, `package.json`;
   - en el lock, solo deben cambiar las entradas de `minimatch` y `tar` y, si npm lo exige, sus dependencias directas.
   - Si `npm audit fix` toca otros paquetes, deshacer con `git checkout -- package.json package-lock.json` y usar `npm update minimatch tar` o un `overrides` mínimo en `package.json` (`"minimatch": "^11.0.8"`, `"tar": "<versión parcheada que indique npm audit>"`), elegido según lo que deje el diff más chico.
3. `lockfileVersion` no puede cambiar.

**Tests de aceptación (todos con salida 0):**
- `node tools/ci/auditar-npm.mjs --informe <informe>` sobre un `npm audit --json` nuevo: sin errores.
- Vitest de la consola y de la app pública en verde.
- `tsc --noEmit` en verde.
- `npm run build` en verde.

Verificación (comandos exactos, en este orden):
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-npm-r1 1 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:\$PATH; npm audit --json > /tmp/seg-e2e-npm-audit.json; node tools/ci/auditar-npm.mjs --informe /tmp/seg-e2e-npm-audit.json"'`
- `verificar.sh seg-e2e-npm-r1 1 '~/bin/carga-segura seg-npm-vitest -- npx vitest run'`
- `verificar.sh seg-e2e-npm-r1 1 '~/bin/carga-segura seg-npm-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-e2e-npm-r1 1 '~/bin/carga-segura seg-npm-build -- npm run build'`

Commit: `fix(deps): sube minimatch y tar para cerrar GHSA-cf2h-pxjq-68xw y GHSA-25mm-r35j-6hgm, que frenaban la auditoría de npm del CI` (solo `package-lock.json` y, si cambió, `package.json`, con `git commit --only -- <rutas>`).

## Verificación final

- `verificar.sh seg-e2e-npm-r1 final 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:\$PATH; npm audit --json > /tmp/seg-e2e-npm-audit.json; node tools/ci/auditar-npm.mjs --informe /tmp/seg-e2e-npm-audit.json"'`
- `verificar.sh seg-e2e-npm-r1 final '~/bin/carga-segura seg-npm-vitest -- npx vitest run'`
- `verificar.sh seg-e2e-npm-r1 final 'red-team-fuzzer .'`
- `verificar.sh seg-e2e-npm-r1 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido idéntico.
- **Nunca** editar `verificacion.txt`.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- **No** agregar excepciones a `npm-audit-excepciones.json`.
- No tocar código de la app ni workflows.
- Sin `--no-verify`.

## Fuera de alcance

Otras dependencias, `composer`, workflows, push, PR y merge.

PLAN_LISTO
