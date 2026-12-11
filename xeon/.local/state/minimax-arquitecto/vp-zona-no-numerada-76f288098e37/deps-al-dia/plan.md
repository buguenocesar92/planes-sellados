# Plan: dependencias npm al día en venta-puestos (app, app/functions, seed)

Rama `chore/claude-deps-al-dia-20261129` sobre `graneros/develop` @ 8aaa3bd3. Reemplaza a los PR de Dependabot
#143 (seed, menores), #93 (firebase 12.19 → 13.4 en app), #92 (jsdom 30 → 31), #29 (@firebase/rules-unit-testing
5 → 6). El #94 (tailwindcss 3 → 4) queda fuera (ver «Fuera de alcance»).

Todas las versiones se fijan EXACTAS (`--save-exact`), como ya está en `app/package.json` y
`app/functions/package.json`. En `seed/package.json` se respeta el estilo actual (`firebase` exacto,
`firebase-admin` con `^`).

## Diagnóstico

Estado medido con `npm outdated` en el worktree (Node v22.23.4, npm 10.9.9):

- `app/package.json:21` `autoprefixer` 10.7.0 → 10.7.1 (parche).
- `app/package.json:22` `chart.js` 4.6.1 → 4.6.2 (parche).
- `app/package.json:41` `@types/react` 19.3.0 → 19.3.3 (parche).
- `app/package.json:47` `vitest` 5.1.1 → 5.1.2 (parche).
- `app/package.json:25` `firebase` 12.19.0 → 13.4.0 (MAJOR).
- `app/package.json:36` `@firebase/rules-unit-testing` 5.0.2 → 6.0.0 (MAJOR). Su `peerDependencies` es
  `firebase: ^13.0.0` (la 5.0.2 pide `^12.0.0`): **va obligatoriamente junto con firebase 13**.
- `app/package.json:44` `jsdom` 30.1.3 → 31.0.1 (MAJOR, dev).
- `app/package.json:32` `tailwindcss` 3.4.18 → 4.3.5 (MAJOR) — fuera de alcance. No hay 3.4.x más nueva que
  3.4.19; tampoco se toca (sin cambio relevante y arrastra el lock de PostCSS sin necesidad).
- `app/functions/package.json:14` `firebase-admin` 14.5.0 → 14.5.1 (parche); `firebase-functions` 7.4.0 ya es la
  última (`npm view firebase-functions version` = 7.4.0).
- `app/functions/package.json:15` `vitest` 5.0.5 → 5.1.2 (menor).
- `seed/package.json:31` `firebase` 13.3.0 → 13.4.0 (menor); `seed/package.json:32` `firebase-admin` `^14.5.0`
  instalado 14.5.0 → 14.5.1 (solo lockfile); `seed/package.json:35` `vitest` 5.1.0 → 5.1.2.
- Ningún major en `app/functions` ni en `seed`.

Evidencia de los majors (comprobada por el arquitecto instalando el conjunto en el worktree, corriendo la suite y
restaurando después):

1. **firebase 13 (cliente web).** Notas oficiales (firebase.google.com/support/release-notes/js): los únicos
   cambios marcados como *breaking* en 13.0.0 son de AI Logic (`VertexAIBackend` eliminado, `TemplateRequest`,
   `Part` como unión discriminada, `ChatSession` interfaz). La app no importa `firebase/ai`: los módulos usados son
   `firebase/app`, `firebase/auth`, `firebase/firestore`, `firebase/app-check` y `firebase/functions`
   (`git grep "from \"firebase/"` en `app/src`: p. ej. `app/src/lib/firebase.js:1-14`, `app/src/lib/mfa.js:5-12`,
   `app/src/lib/cuentaMfa.js:1-6`, `app/src/hooks/useAuth.js:42-48`, `app/src/lib/funcionesCliente.js:5`,
   `app/src/components/FormularioInscripcion.jsx:15`). Ninguna de las APIs usadas (`initializeAuth`,
   `indexedDBLocalPersistence`, `browserPopupRedirectResolver`, `getMultiFactorResolver`, `TotpMultiFactorGenerator`,
   `PhoneMultiFactorGenerator`, `RecaptchaVerifier`, `initializeAppCheck`, `ReCaptchaEnterpriseProvider`,
   `getToken`, `clearIndexedDbPersistence`, `terminate`, `runTransaction`, `httpsCallable`,
   `connect*Emulator`) aparece como eliminada o cambiada en 13.0.0–13.4.0.
   Cambios de comportamiento no marcados como breaking que sí tocan a la app:
   - 13.2.0: el margen de refresco del ID token pasa de 30 s a 5 min (refresca antes; inocuo).
   - 13.4.0: los scripts externos (reCAPTCHA de Auth/App Check) se cargan con una política Trusted Types llamada
     `firebase-js-sdk-policy`. Solo afecta si la CSP usa la directiva `trusted-types`/`require-trusted-types-for`.
     La CSP de `app/firebase.json:112` y `app/firebase.json:158` **no** la usa (`git grep -i trusted-types` sin
     resultados fuera del lockfile), así que no hay que tocar la CSP.
   - Motores: `@firebase/firestore` 4.20.0, `@firebase/auth` 1.13.11, `@firebase/storage` 0.14.6,
     `@firebase/rules-unit-testing` 6.0.0 (y otros subpaquetes de firebase 13) declaran `engines.node >=24.12.0`;
     el CI usa Node 22.23.4 (`.github/workflows/ci-cd.yml:167,203,306,425,558`). `npm install` solo emite
     `EBADENGINE` (no hay `.npmrc` con `engine-strict`), y el seed ya corre firebase 13.3.0 con Node 22 en develop
     (PR #90). Con firebase 13.4.0 + rules-unit-testing 6.0.0 en Node 22 el arquitecto obtuvo: `npm run build`
     verde (12 páginas), `test:unit` 6209 verdes y solo 2 rojos (el punto 3 y el punto 4), `test:funciones`
     verde (unit 471/471, integración 269/269 con emulador) y `test:reglas` 1269 verdes / 7 omitidos, con un único
     archivo (`tests/reglas/catalogoSectores.rules.test.js`) caído por `HookTimeoutError` de 120 s en su
     `beforeAll` (`crearEntorno`) con el Xeon cargado; los otros 95 archivos usan el mismo `crearEntorno` y
     pasaron; la re-ejecución completa de `test:reglas` dio **96/96 archivos y 1276/1276 tests verdes**. Si el
     timeout se repite, re-ejecutar la suite antes de tocar nada: es carga del equipo, no la dependencia. El bundle del navegador no depende del motor de Node. Se acepta el aviso;
     subir Node del CI a 24 es otro carril.
2. **@firebase/rules-unit-testing 6.0.0.** Su CHANGELOG solo dice «Updated dependencies … firebase@13.0.0»; no
   cambia la API. La app usa solo `initializeTestEnvironment`, `assertFails` y `assertSucceeds`
   (`git grep "@firebase/rules-unit-testing"` en `app/tests`, 89 archivos). Sin ajustes de código.
3. **jsdom 31.0.1.** Requiere Node `^22.22.2 || ^24.15.0 || >=26` (CI 22.23.4 cumple). Rompe UN test:
   `app/tests/unit/movimientoReducido.test.js:38`. jsdom 31 serializa el `selectorText` del CSSOM sin el
   selector universal implícito: `*::before` → `::before`, `*::after` → `::after` (salida real:
   `expected [ '*', '::before', '::after' ] to deeply equal ArrayContaining{…}`). Es la serialización canónica de
   CSSOM (`*::before` y `::before` son el mismo selector); el CSS fuente (`app/src/styles/global.css:104-106`) no
   cambia. El test lleva «no modificar sin el arquitecto»: **el arquitecto autoriza** el ajuste exacto de la
   Tarea 2 (normalizar el `*` implícito antes de comparar), sin debilitar lo que comprueba.
4. **`app/tests/unit/publicacionArbolFinal.test.js:27`** exige árbol limpio (`git status --porcelain
   --untracked-files=all` vacío). Con cambios sin commitear falla por diseño; `.superpowers/` está en
   `.gitignore:52` y no cuenta. Por eso cada tarea **commitea antes** de registrar su verificación, y si la
   verificación falla se corrige con un commit adicional de la misma tarea.

Nota de estado: el arquitecto restauró `package.json` y lockfiles con `git checkout` tras la prueba, pero los
`node_modules` de los tres directorios quedaron con las versiones nuevas; los `npm install` de cada tarea los
reconcilian y la verificación final hace `npm ci`.

`npm audit` (dato de partida): 0 avisos en los tres lockfiles; tras el cambio el arquitecto midió 0 en `app`.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**, porque es una actualización de versiones en manifiestos y lockfiles más un ajuste de una línea en un test, sin código nuevo ni estructura que organizar.

Patrón: ninguno (https://refactoring.guru/design-patterns)

Regla de conveniencia: «Un patrón solo se aplica cuando resuelve un problema de diseño concreto que el código ya tiene; forzarlo en un cambio sin lógica nueva agrega complejidad sin beneficio.»

## Tarea 1: parches y menores en app, app/functions y seed

Archivos: `app/package.json`, `app/package-lock.json`, `app/functions/package.json`,
`app/functions/package-lock.json`, `seed/package.json`, `seed/package-lock.json`,
`seed/tests/dependencias.test.mjs`.

Cambios (solo con npm, nunca editando el lockfile a mano):

```bash
cd app && npm install --save-exact autoprefixer@10.7.1 chart.js@4.6.2 @types/react@19.3.3 vitest@5.1.2 && cd ..
cd app/functions && npm install --save-exact firebase-admin@14.5.1 vitest@5.1.2 && cd ../..
cd seed && npm install --save-exact firebase@13.4.0 vitest@5.1.2 && npm update firebase-admin && cd ..
```

Comprobar con `git diff -- '*package.json'` que en `app/package.json` cambian EXACTAMENTE esas cuatro líneas
(21, 22, 41, 47), en `app/functions/package.json` solo cambian las versiones de `firebase-admin` (14.5.1) y
`vitest` (5.1.2) — npm reescribe ese archivo, que hoy tiene objetos en una línea (líneas 6, 14 y 15), en formato
multilínea; se acepta tal cual lo deja npm, sin otros cambios de contenido —, y en
`seed/package.json` las líneas 31 (`firebase` 13.4.0) y 35 (`vitest` 5.1.2); `seed/package.json:32` sigue siendo
`"firebase-admin": "^14.5.0"` (el lock queda en 14.5.1). `overrides` de `app` y `seed` intactos.

Ajuste de test autorizado por el arquitecto: `seed/tests/dependencias.test.mjs:26` fija
`expect(paquete.dependencies.firebase).toBe("12.19.0")`, pero develop ya tiene `firebase` 13.3.0 en el seed desde
el PR #90, así que **la suite del seed ya está en rojo en develop** (el arquitecto lo reprodujo: `npm test` en
`seed/` → `expected '13.4.0' to be '12.19.0'`; con 13.3.0 falla igual). Cambiar SOLO esa línea a:

```js
    expect(paquete.dependencies.firebase).toBe("13.4.0");
```

La línea 27 (`"^14.5.0"`) y el resto del archivo (override y copias de `@grpc/grpc-js` en 1.14.6) no cambian.

Rojo (después de los `npm install` y ANTES de editar el test):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-al-dia 1 --rojo 'cd seed && npx vitest run tests/dependencias.test.mjs'
```

Commit (antes de verificar, ver Diagnóstico 4):

```bash
git commit --only -m "Sube parches y menores de app, functions y seed (vitest 5.1.2, firebase-admin 14.5.1, firebase 13.4.0 en seed) para cerrar el #143 y dejar los lockfiles al día; el test de dependencias del seed seguía esperando firebase 12.19.0 y estaba en rojo desde el #90" -- app/package.json app/package-lock.json app/functions/package.json app/functions/package-lock.json seed/package.json seed/package-lock.json seed/tests/dependencias.test.mjs
```

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-al-dia 1 'set -o pipefail; cd app && npm run test:unit && npm --prefix functions run test:unit && npm audit --audit-level=low && cd ../seed && npm test && npm audit --audit-level=low'
```

(Si `npm audit` reporta algo, se informa con su salida; no se usa `npm audit fix --force`.)

## Tarea 2: majors de app — firebase 13.4.0, @firebase/rules-unit-testing 6.0.0 y jsdom 31.0.1

Archivos: `app/package.json`, `app/package-lock.json`, `app/tests/unit/movimientoReducido.test.js`.

Cambios:

1. Dependencias (juntas, porque rules-unit-testing 6 exige `firebase ^13`):

   ```bash
   cd app && npm install --save-exact firebase@13.4.0 @firebase/rules-unit-testing@6.0.0 jsdom@31.0.1 && cd ..
   ```

   En `app/package.json` cambian solo las líneas 25 (`firebase`), 36 (`@firebase/rules-unit-testing`) y 44
   (`jsdom`). Los avisos `EBADENGINE` (Node >=24.12.0) son esperados (Diagnóstico 1); no tocar `engines` ni la
   versión de Node del CI.

   Rojo (ANTES de tocar el test; con jsdom 31 instalado el test actual tiene que fallar):

   ```bash
   bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-al-dia 2 --rojo 'cd app && npx vitest run tests/unit/movimientoReducido.test.js'
   ```

2. `app/tests/unit/movimientoReducido.test.js`, test «aplica a todos los elementos y a sus ::before/::after»
   (líneas 35-39). Reemplazar el cuerpo por este, exacto (normaliza el `*` implícito que jsdom 31 omite al
   serializar; acepta las dos formas y sigue exigiendo los tres selectores):

   ```js
   it("aplica a todos los elementos y a sus ::before/::after", () => {
     const regla = Array.from(reglaMedia.cssRules).find((r) => r.selectorText);
     // jsdom >= 31 serializa `*::before` como `::before` (el universal ante un pseudoelemento es implícito).
     const selectores = regla.selectorText.split(",").map((s) => s.trim().replace(/^\*(?=::)/, ""));
     expect(selectores).toEqual(expect.arrayContaining(["*", "::before", "::after"]));
   });
   ```

   Ninguna otra línea del archivo cambia (la cabecera «no modificar sin el arquitecto» se conserva; este plan es
   la autorización).

Commit:

```bash
git commit --only -m "Sube firebase a 13.4.0, @firebase/rules-unit-testing a 6.0.0 y jsdom a 31.0.1 en app; jsdom 31 serializa *::before como ::before y el test de movimiento reducido lo normaliza (cierra #93, #29 y #92)" -- app/package.json app/package-lock.json app/tests/unit/movimientoReducido.test.js
```

Verificación (unitarios, build, reglas con emulador y funciones con emulador; el emulador se serializa con el
candado compartido):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-al-dia 2 'set -o pipefail; cd app && npm run test:unit && npm run build && flock /home/cesar/ai-worktrees/.emu.lock npm run test:reglas && flock /home/cesar/ai-worktrees/.emu.lock npm run test:funciones'
```

## Tarea 3: jsdom y chart.js vuelven atrás (decisión del arquitecto tras el bloqueo de la ronda 1)

Motivo:
- jsdom 31.0.1 rompe también `app/tests/unit/formularioInscripcionCorreccion.test.js:316`: tras «No, mi correo
  está bien escrito» el foco queda en `#correoNuevo-sugerencia`. Con 30.1.3 el archivo pasa 23/23. Es un cambio de
  comportamiento de foco que pide diagnóstico propio, no un ajuste a ciegas del test. #92 queda abierto.
- chart.js 4.6.2 pide `@kurkle/color ^0.6.6`, pero `app/package.json:53` lo fija con un override en 0.3.4. Ese
  override viene del rescate y este plan no lo toca. Un parche que deja una dependencia fuera de su rango no entra.

Cambios (en `app/`):
```bash
cd app && npm install --save-exact jsdom@30.1.3 chart.js@4.6.1 && cd ..
git checkout 33b7813d -- app/tests/unit/movimientoReducido.test.js
```
- `app/package.json` vuelve a `jsdom` 30.1.3 y `chart.js` 4.6.1. firebase 13.4.0, rules-unit-testing 6.0.0 y
  los demás menores de la Tarea 1 se quedan como están.
- `movimientoReducido.test.js` vuelve al contenido anterior a la Tarea 2, porque la normalización solo hacía falta
  con jsdom 31.
- No se tocan `formularioInscripcionCorreccion.test.js`, ningún componente ni los `overrides`.

Verificación (verde, sin `--rojo`):
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-al-dia 3 'set -o pipefail; cd app && npx vitest run tests/unit/movimientoReducido.test.js tests/unit/formularioInscripcionCorreccion.test.js && npm ls @kurkle/color chart.js jsdom'
```
Commit:
```bash
git commit --only -m "Deja jsdom en 30.1.3 y chart.js en 4.6.1: jsdom 31 cambia el foco del formulario de inscripción y chart.js 4.6.2 pide @kurkle/color ^0.6.6, que el override fija en 0.3.4" -- app/package.json app/package-lock.json app/tests/unit/movimientoReducido.test.js
```
Después de este commit, la verificación de la Tarea 2 se repite tal cual (el comando de `verificar.sh deps-al-dia 2`
de arriba, sin `--rojo`) y tiene que salir 0.

## Verificación final

Con todas las tareas commiteadas (árbol limpio):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-al-dia final 'set -o pipefail; cd app && npm ci && npm ci --prefix functions && npm run test:unit && npm run build && flock /home/cesar/ai-worktrees/.emu.lock npm run test:reglas && flock /home/cesar/ai-worktrees/.emu.lock npm run test:funciones && npm audit --audit-level=low && cd functions && npm audit --audit-level=low && cd ../../seed && npm ci && npm test && npm audit --audit-level=low && cd .. && git status --porcelain --untracked-files=all | wc -l | grep -qx 0'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-al-dia final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-al-dia final 'universal-pattern-detector --with-semgrep .'
```

## Fuera de alcance

- **jsdom 30 → 31 (PR #92).** Cambia el foco tras un clic en `formularioInscripcionCorreccion.test.js:316`; carril
  propio con diagnóstico del componente.
- **chart.js 4.6.2.** Pide `@kurkle/color ^0.6.6` y el override del rescate (`app/package.json:53`) lo fija en 0.3.4;
  subir el override es otro carril, con revisión de los gráficos.
- **tailwindcss 3 → 4 (PR #94).** Migración grande, no un bump: (a) `app/tailwind.config.mjs` usa `darkMode`
  con variante de dos selectores, `safelist` de 41 clases, `theme.extend` con colores `rgb(var(--x) /
  <alpha-value>)`, paleta semántica desde `tailwindcss/colors.js`, `keyframes`/`animation`: en v4 todo eso pasa a
  CSS (`@custom-variant`, `@source inline()`, `@theme`) y `<alpha-value>` no existe; (b) `app/postcss.config.mjs`
  cambia a `@tailwindcss/postcss` y `autoprefixer` sobra; (c) `app/src/styles/global.css:11-13` usa `@tailwind`
  y 12 `@apply` dentro de `@layer components`; (d) cambios de valores por defecto que tocan 76 vistas
  (`shadow-sm` 51 usos → renombre de escala, `outline-none` 129 usos → `outline-hidden`, `ring-2` 207 usos con
  ancho/color por defecto distinto, `border` 320 usos con color por defecto `currentColor`); (e) la paleta v4 es
  OKLCH: cambian los valores que verifican los tests de contraste WCAG (`app/tests/helpers/paleta.js:10-11`
  importa `tailwindcss/colors.js` y `tailwind.config.mjs`; `paletaTokens`, `contraste*`, `coloresParidad`, …) y la
  fidelidad del CSS con el original rescatado (`docs/re/css.md`, `scripts/re/compare_classes.py`,
  `scripts/fidelidad.py`). Exige su propio spec, revisión visual en claro/oscuro y nueva verificación de
  contraste; no cabe en un carril de dependencias.
- Subir Node a 24 en CI/engines para silenciar `EBADENGINE` de firebase 13 (otro carril; Cloud Functions usa
  `engines.node: "22"` en `app/functions/package.json:6`).
- `firebase-tools@15.34.0` fijado en los scripts de `app/package.json` y `seed/package.json`.
- Workflows de GitHub Actions, CSP, reglas Firestore y código de `app/src` (no requieren cambios).
- Push, PR y cierre de los PR de Dependabot: los hace quien integre la rama.

PLAN_LISTO
