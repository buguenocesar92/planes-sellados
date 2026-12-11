# Plan: dependencias y CVE 28-nov (hefesto-scaffold)

Base origin/develop 7ce2117. Rama chore/deps-20261128. Solo local. Sin contenedores.

## Diagnóstico
- `composer audit` raíz: limpio. NO tocar `composer.lock` raíz (clave de caché de CI), `data-py/uv.lock`, `data-py/pyproject.toml`,
  `schemas/typespec/package.json`, `packages/hefesto-php/composer.json`, `packages/hefesto-astro-ui/package.json|package-lock.json`.
- npm audit en `presets/astro-react/archivos/frontend-astro/`: astro <=7.4.6 (moderate): GHSA-mh32-jxcr-mh9f (XSS por inyección de atributos
  en nombres de tag dinámicos) y GHSA-r3h5-4585-7x3w (@astrojs/node lee archivos de hermano con distinta capitalización). Lock en 7.4.1;
  `package.json` declara `^6.0.0 || ^7.0.0` (no se toca). Mínimo que cierra: 7.4.7; `npm update astro` resuelve 7.4.13 (misma major 7). Probado: audit 0, `npm run build` OK.
- PR dependabot: #135 setup-go 7.0.0→7.1.0 (SHA d8cbb8045d7f43706b9177cceb36c1f91a6644d5) APLICABLE; #137 setup-uv 10.3.3→10.4.0 (SHA 1db35dd8eee11c5894872e0b383ae6c406cf738d) APLICABLE (SHAs verificados con gh api); #136 marked 18.2.0→18.2.1 en /e2e APLICABLE; #138 @playwright/test 1.65.0→1.65.1 en /e2e APLICABLE (audit e2e limpio).
  #134 (hotfix CVE-2026-126714 devuelto a develop): NO superado; develop trae la imagen 1.13.6/php8.5.13 pero no `docker/php/99-security-cve-2026-126714.ini` ni los COPY. Sigue necesario; toca Dockerfile/tests, fuera de esta rama: lo integra su propio PR.
- Ninguno «rompe».

## Patrones de diseño (Refactoring Guru)
**No**: actualización de dependencias.

## Tarea 1: acciones de workflows (#135, #137)
Sin rojo: no cambia comportamiento. En `.github/workflows/*.yml` reemplazar con sed:
`b7ad1dad31e06c5925ef5d2fc7ad053ef454303e # v7.0.0` → `d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0` (gateway-go.yml, integracion-nucleo.yml)
`68559e99cc807c1eb7e9238fd43a15bba460eec2 # v10.3.3` → `1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0` (data-py.yml, integracion-nucleo.yml, motor-declarativo.yml).
Verificación: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 1 'bash tools/security/check-workflow-policy.sh && bash tools/security/check-toolchain-pins.test.sh && ! grep -rn "v10.3.3\|# v7.0.0" .github'` → salida 0.
Commit: `git commit --only -m "chore(deps): setup-go 7.1.0 y setup-uv 10.4.0 fijados por SHA, al día con dependabot" -- .github/workflows`

## Tarea 2: npm /e2e (#136, #138)
Sin rojo. `cd e2e && npm install marked@18.2.1 --save-prefix='^' && npm install @playwright/test@1.65.1 --save-prefix='^'` (no usar rangos abiertos: resolvería marked 18.3.0).
Verificación: `verificar.sh deps-20261128 2 'cd e2e && npm ci --no-audit --no-fund && npm audit --package-lock-only --audit-level=moderate && npm ls marked @playwright/test'` → 0, marked 18.2.1, playwright 1.65.1. (`npm test` es playwright con servidor y navegador: no se corre.)
Commit: `git commit --only -m "chore(deps): marked 18.2.1 y playwright 1.65.1 en e2e, al día con dependabot" -- e2e/package.json e2e/package-lock.json`

## Tarea 3: astro del preset (CVE GHSA-mh32-jxcr-mh9f, GHSA-r3h5-4585-7x3w)
Sin rojo: no cambia comportamiento. `cd presets/astro-react/archivos/frontend-astro && npm update astro` (solo cambia package-lock.json; package.json y src NO se tocan; resuelve 7.4.13, misma major).
Verificación: `verificar.sh deps-20261128 3 'cd presets/astro-react/archivos/frontend-astro && npm ci --no-audit --no-fund && npm audit --package-lock-only --audit-level=moderate && npm run build && npm run test:contract && npm run test:design-system && cd ../../../.. && ./vendor/bin/pest --colors=never tests/Generador'` → 0; auditoría 0 vulnerabilidades.
Commit: `git commit --only -m "fix(deps): astro 7.4.13 en el preset astro-react, cierra dos avisos moderados que viajan a los proyectos generados" -- presets/astro-react/archivos/frontend-astro/package-lock.json`

## Verificación final
`verificar.sh deps-20261128 final 'composer audit --locked && (cd presets/astro-react/archivos/frontend-astro && npm audit --package-lock-only --audit-level=moderate) && (cd e2e && npm audit --package-lock-only --audit-level=moderate) && bash tools/security/check-workflow-policy.sh && ./vendor/bin/pest --colors=never tests/Generador && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`
Base de la suite en el prototipo: 591 warnings, 1 risky, sin fallos (94 s). `composer install --no-interaction --no-scripts` antes de Pest.

## Fuera de alcance
- #134 (ini y COPY del hotfix): sigue necesario, es otro PR.
- `composer.lock` raíz, `data-py/*`, `schemas/typespec`, `packages/*`, src/styles/componentes del preset, `package.json` del preset.
- Majors (ninguno pendiente). Playwright e2e real (necesita navegador/servidor).

PLAN_LISTO
