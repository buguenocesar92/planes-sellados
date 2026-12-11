# Decisión del arquitecto tras la ronda 1 (30-nov)

La compuerta rechazó la ronda 1 porque `npx tsc --noEmit` quedó en rojo: el repo no tenía TypeScript instalado y el
plan (Tarea final, punto 2) pedía un chequeo de tipos sin decir con qué. Es un defecto del plan, no del constructor.

Decisión: se autoriza **una** excepción a «no añadir dependencias»: `typescript` como devDependency (última 5.x
estable, fijada en el lockfile) y un script `typecheck` = `tsc --noEmit` en `package.json`. Nada más.

Con TypeScript 5 el chequeo da exactamente dos errores, ambos en código de esta rama:
`src/lib/contenido/markdown.ts(45,38)` y `(60,37)` (TS2345, `string | number` donde se espera `string`). Se corrigen
sin cambiar el comportamiento (los tests de `tests/contenido/markdown.test.ts` siguen en verde y no se tocan).

Verificación a registrar como tarea `final`, con este comando literal: `npx tsc --noEmit` → salida 0. Después se
repiten `npx vitest run` y `npm run build`. `astro check` queda fuera (necesitaría `@astrojs/check`, no autorizado).
