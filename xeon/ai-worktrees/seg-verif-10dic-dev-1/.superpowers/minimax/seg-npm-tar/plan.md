# seg-npm-tar — Los 13 avisos nuevos de tar quedan con una excepción acotada

Worktree `/home/cesar/ai-worktrees/seg-ci-github`, rama `fix/ci-en-github`, base = HEAD. Sin push.

## Diagnóstico

En el PR #409 (cabeza 921c341c), Pest pasó entero (9240 tests), pero el job «Pint + Pest» falló en «Auditoría de dependencias de Node». `tools/ci/auditar-npm.mjs` rechaza 13 avisos high de `tar` sin excepción:

- GHSA-mhqm-9wj8-w7r4
- GHSA-jmj2-9c5q-vw73
- GHSA-hqgx-p3r3-2cfg
- GHSA-gvrf-jx37-rjv5
- GHSA-4pf9-5fpx-xmr6
- GHSA-3wwj-8j6r-q339
- GHSA-wpwg-r92p-fjjh
- GHSA-rgjp-p5j7-w36x
- GHSA-qv2w-fc3h-pm27
- GHSA-mpg7-vg3p-wc3m
- GHSA-ffhw-4r4q-5cwv
- GHSA-7c32-79xj-j3jp
- GHSA-ph3c-p786-j4rp

El rango vulnerable es `<=8.0.1`, y la versión corregida es 8.0.5 (`latest`).

- `npm ls tar`: la única ruta es `@capacitor/cli@8.5.2 → tar@7.5.22`.
- `@capacitor/cli` es **devDependency** (`package.json`), y la imagen de producción instala con `npm ci --omit=dev --ignore-scripts` (`Dockerfile:168`). `tar` no llega a producción ni al navegador.
- La última versión de `@capacitor/cli` (9.0.0) sigue pidiendo `tar ^7.5.3`. Forzar `tar` 8 con `overrides` es un salto de versión mayor no probado bajo la CLI de Capacitor, que usa `tar` para extraer sus propias plantillas, y podría romper el build del APK.
- El vector de los avisos es extraer un tarball hostil. La CLI de Capacitor solo extrae plantillas que vienen en su propio paquete.

La lista de excepciones (`tools/ci/npm-audit-excepciones.json`, hoy `[]`) existe para este caso. Exige `id`, `paquete`, `motivo` y `vence`, y un plazo de 45 días como máximo (`auditar-npm.mjs:29,119-122`).

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque son datos de configuración.

## Docker permitido

No hace falta.

## Tarea 1 — Excepción de 14 días para los 13 avisos de tar

**Cambios:** en `tools/ci/npm-audit-excepciones.json`, una entrada por GHSA de la lista, con estos campos:
- `"paquete": "tar"`;
- `"vence": "2026-12-16"`;
- `motivo`: un texto único, en español, de una o dos frases. Explica que `tar` llega solo por `@capacitor/cli` (devDependency), que no entra en la imagen de producción (`npm ci --omit=dev`), que la CLI solo extrae plantillas propias y que ninguna versión de Capacitor admite todavía `tar` 8. Si el formato admite un campo de seguimiento, poner como pendiente: forzar `tar >= 8.0.5` con `overrides` cuando se pruebe el build del APK.

Formato idéntico al que espera `auditar-npm.mjs`: leer cómo parsea la lista antes de escribir. No tocar `package.json` ni `package-lock.json`.

**Tests de aceptación:**
- La auditoría real con la lista nueva pasa.
- La herramienta sigue rechazando un aviso sin excepción: el test existente de `auditar-npm` sigue en verde. Si no hay test JS para `auditar-npm.mjs`, no crearlo en este carril.

**Verificación** (el rojo primero, con la lista vacía):
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-npm-tar 1 [--rojo] 'npm audit --json > /tmp/seg-npm-tar-audit.json; node tools/ci/auditar-npm.mjs --informe /tmp/seg-npm-tar-audit.json'`

Commit: `ci(npm): excepción de 14 días para los 13 avisos de tar, que solo llega por @capacitor/cli (dev) y no entra en producción`.

## Verificación final

- `verificar.sh seg-npm-tar final 'npm audit --json > /tmp/seg-npm-tar-audit.json; node tools/ci/auditar-npm.mjs --informe /tmp/seg-npm-tar-audit.json'`
- `verificar.sh seg-npm-tar final 'red-team-fuzzer .'`

Reglas:
- `verificacion.txt` es de solo anexar.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- Sin `--no-verify`.

## Fuera de alcance

- `package.json`, `package-lock.json` y `overrides`.
- Otros paquetes.
- Push, PR y merge.

PLAN_LISTO
