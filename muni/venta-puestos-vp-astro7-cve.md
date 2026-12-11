# venta-puestos — vp-astro7-cve (2026-11-14)

**Estado:** aprobado (Codex provisional, confirmado por Claude opus) y mergeado a main en PR #72 (d245af3).
Despliegue por workflow_dispatch: run 43598534953 (ver sección Producción).

## Qué cierra
- astro 5.18.2 → 7.4.11 (crítico RCE AVIF GHSA-26w7-cxv4-gfx2, XSS define:vars y 11 avisos más); salen sharp 0.34,
  zod 3, zod-to-ts y esbuild viejos. @astrojs/react 4.4.1 → 7.1.8.
- @astrojs/tailwind (no admite Astro 7) → `app/postcss.config.mjs` (Tailwind 3.4.18 + autoprefixer).
- Vite 8: `build.target`/`cssTarget` fijados a edge88/firefox78/chrome87/safari14 (si no, @media de rango y
  `::backdrop` fusionado rompen el responsive y el reset en Safari < 16.4).
- node 22.23.4 en las 5 suites y en build del CI.
- @google-cloud/firestore 9.4.1 en funciones y seed (gaxios, gcp-metadata, google-gax, fast-xml-parser, glob,
  minimatch, rimraf) — commit 9795069 previo.
- npm audit en 0 en app, app/functions y seed.

## Dependabot
- Integradas en #72 y cerradas como reemplazadas: #31, #52, #27, #35.
- Abiertas con explicación: #30 (Tailwind 4: migración de motor, no es bump), #32 y #29 (firebase 13 /
  rules-unit-testing 6: major del SDK de venta/Auth/App Check, sin CVE; validación aparte).

## PR #75 (reglas por municipio)
No se mergea: S44 del presupuesto de expresiones en rojo (venta nueva modo tolerante holgura 19 < 20), también tras
integrar main en local; aparecen errores «maximum of 1000 expressions». Comentado en la PR.

## Verificación
aceptacion.sh fallos=0 (build 12 páginas, CSS con selectores equivalentes al servido, 4580 unit tests), seed 237 tests,
red-team-fuzzer y universal-pattern-detector 0 ALTO/MEDIO, CI de la PR #72 verde (run 43591006831).

## Producción (verificado 2026-11-14 ~14:05 UTC)
- Run workflow_dispatch 43598534953 en main d245af3: tests, build y «Desplegar en Firebase (hosting + reglas)» success.
- https://ferias-graneros.web.app sirve `<meta generator> Astro v7.4.11` y `/_astro/global.C_d4HU87.css` (94458 bytes,
  mismo hash que el build local; `@media (min-width:640px)`, 0 `width>=`).
- Back-merge main→develop: PR #85 mergeada (develop 0c6d8dd), CI run 43602868523 verde; main y develop siguen existiendo.
