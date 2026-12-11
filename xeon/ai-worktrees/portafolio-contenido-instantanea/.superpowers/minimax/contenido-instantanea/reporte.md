# Reporte de construcción — contenido-instantanea

Plan: `.superpowers/minimax/contenido-instantanea/plan.md` (rama `feature/contenido-instantanea`).
Estado: **plan cumplido entero, sin bloqueo**. Todo commiteado en local; sin push, PR ni despliegue
(el plan los deja fuera de alcance).

## Qué quedó hecho

| Tarea | Archivos | Estado |
| :---- | :------- | :----- |
| 1 — Dependencias y esquema | `package.json`, `package-lock.json`, `vitest.config.ts`, `src/lib/contenido/esquema.ts`, `tests/contenido/esquema.test.ts` | 12 tests en verde |
| 2 — Firma y hashes | `src/lib/contenido/verificar.ts`, `tests/contenido/ayuda.ts`, `tests/contenido/verificar.test.ts` | 14 tests en verde |
| 3 — Markdown seguro | `src/lib/contenido/markdown.ts`, `tests/contenido/markdown.test.ts` | 11 tests en verde |
| 4 — Instantánea y casos | `src/lib/contenido/instantanea.ts`, `src/lib/contenido/casos.ts`, sus dos tests | 8 tests en verde |
| 5 — Integración | `src/lib/contenido/index.ts`, `src/components/CasePage.astro`, `src/pages/cases/[slug].astro`, `src/pages/en/cases/[slug].astro`, `src/components/CaseCard.astro`, `src/components/Landing.astro`, `src/env.d.ts`, `scripts/instantanea-demo.mjs`, `.env.example`, `.github/workflows/quality.yml`, `README.md`; **se elimina `src/lib/cms.ts`** | 9 verificaciones en el estado indicado |

Total: 47 tests (`npm test`) en verde: los 45 del plan más los 2 de
`tests/contenido/esquema-medios.test.ts` (texto alternativo de los medios, regla del contrato que la
revisión 1 pidió endurecer). `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`
sin hallazgos (0 alto, 0 medio, 0 bajo) en la corrida final.

## Correcciones de la revisión 1

Las tres que pidió la revisión, resueltas y verificadas:

1. **`alt` de los medios exige al menos un idioma.** `src/lib/contenido/esquema.ts` usaba
   `EsquemaBilingue` (admite los dos nulos) para el texto alternativo; ahora usa
   `BilingueConIdioma`, la misma regla que `titulo` y `cuerpo`. El comentario de cabecera nombra
   `resumen` como la única excepción. Test propio en `tests/contenido/esquema-medios.test.ts`
   (rojo antes del arreglo, verde después). Los tests del plan no se tocaron.
2. **Modelo de seguridad de las variables.** `src/lib/contenido/index.ts` y `src/env.d.ts`
   decían que la clave pública «no debe llegar al cliente», lo que es falso. Ahora dicen lo que es
   cierto: las variables son rutas del entorno de build, se leen de `process.env` y por eso no
   llevan prefijo `PUBLIC_`; lo que protege la firma es la clave privada, que nunca está en este repo.
3. **README restaurado.** Se volvió al README de `d4e0a7e` (el plan solo pedía documentar las tres
   variables y quitar `FILAMENT_API_*`) y se le agregaron únicamente la fila `npm test` y la sección
   «Contenido del sitio»: variables, respaldo local, ejemplo con `scripts/instantanea-demo.mjs` y la
   regla de rutas.

## Verificaciones de la tarea 5 (las nueve del plan)

1. `npm test` → 0 · 2. `npm run build` (respaldo local) → 0 · 3. rutas actuales → 0 ·
4. `--rojo` `CONTENIDO_EXIGIR=1 npm run build` → falla (1) · 5. build con instantánea de demostración
→ 0 (`/cases/caso-demo/`, `/en/cases/caso-demo/`, `/cases/demo-english-only/` y el título en español) ·
6. `--rojo` instantánea alterada → falla (1), sin caer al respaldo · 7. `! grep -rn "FILAMENT_API\|lib/cms" …` → 0 ·
8. `node scripts/check-dossier.mjs` → 0 · 9. escáneres finales → 0.

**El HTML de los casos existentes no cambia** (criterio de aceptación de la tarea 5): ahora está
respaldado en `verificacion.txt`. La verificación compila el commit previo a la tarea 5 (`4930168`)
en un directorio temporal y compara el `diff` del HTML generado con el de la versión actual,
normalizando el **nombre** del bundle CSS (`cms.83LoAY5m.css` → `contenido.83LoAY5m.css`, mismo
contenido y mismo hash), que Astro deriva del módulo del que cuelgan los estilos globales de la
página. El `diff` sale idéntico para los dos casos existentes.

## Decisiones y desvíos que el arquitecto debe conocer

1. **`resumen` puede estar nulo en los dos idiomas.** El contrato dice que todo campo bilingüe exige
   "al menos uno no nulo", pero el test del plan (`tests/contenido/casos.test.ts`) parsea un contenido
   válido con `resumen: { es: null, en: null }`. Se resolvió a favor del test: la regla de "al menos un
   idioma" se aplica a `titulo`, `cuerpo` y `alt`, y `resumen` admite ambos nulos (se traduce a cadena
   vacía). Si el contrato debe ser estricto también para `resumen`, hay que cambiar el test del plan.
2. **`src/env.d.ts` no estaba en la lista de archivos de la tarea 5**, pero la verificación 7 exige que
   no queden referencias a `FILAMENT_API`. Se reemplazó el bloque `ImportMetaEnv` por un comentario que
   deja constancia de que las variables del contenido se leen de `process.env` y no de `import.meta.env`.
   `import.meta.env.PUBLIC_BUILD_SHA` (usado en `StatusBar.astro`) sigue funcionando.
3. **URLs protocol-relativas rechazadas.** El contrato admite "rutas que empiecen por `/`"; `//otro-host/x`
   empieza por `/` pero apunta a otro host sin esquema explícito, así que se elimina del atributo.
   `http:`, `https:`, `mailto:`, rutas relativas, `/…` y `#…` sí pasan.
4. **Caracteres de control en la URL.** Antes de mirar el esquema se quitan los caracteres de control y
   de formato: el navegador también los quita, así que `\x01javascript:alert(1)` se trata como
   `javascript:` y se rechaza.
5. **`TMPDIR` no está definido en este entorno.** Las verificaciones 5 y 6 del plan usan
   `"$TMPDIR/inst-demo"`; con `TMPDIR` vacío apuntan a `/inst-demo` y fallan por permisos (queda
   registrado en `verificacion.txt` con `exit=1`). Se corrieron de nuevo exportando `TMPDIR=/tmp` en el
   shell que invoca `verificar.sh`; el comando registrado es exactamente el del plan.
6. **`.gitignore`**: se agregó una regla para `*.superpowers/minimax/*/construccion-*.log` (artefacto del
   arranque de sesión) para dejar `git status` limpio.
7. **Sin patrón de diseño.** El plan dice que la solución no lo amerita y así quedó: dos orígenes fijos
   (instantánea o respaldo local) y funciones puras de validación. El único refactor extra (separar los
   pasos de `verificarInstantanea`) es extracción de métodos, no un patrón.
8. **markdown-it** es la librería de Markdown: no ejecuta nada del contenido, escapa el HTML crudo por
   defecto (`html: false`) y permite filtrar los atributos de enlace e imagen desde el renderizador. El
   filtrado de esquemas es de esta capa, no de la librería (markdown-it solo bloquea `javascript:`,
   `vbscript:`, `file:` y `data:` salvo imágenes).
9. **Base de los escáneres.** `red-team-fuzzer` y `universal-pattern-detector` calculan el alcance con
   `git merge-base HEAD origin/main`, que en esta rama es `d5b123c`: el punto de partida de
   `feature/contenido-instantanea` sobre `main`. El alcance cubre, por tanto, **todos** los cambios de la
   rama (31 archivos), no solo la última corrección. Se repitieron además con `--base d4e0a7e` (el commit
   del plan) para acotar el alcance a los siete commits de implementación: 30 archivos, 0 hallazgos.
10. **Hueco del contrato, no bloqueante.** `casosDesdeContenido` no rechaza dos casos con el mismo
    `slug` dentro de `casos`: ambos caerían en la misma ruta. El contrato v1 no lo exige y el plan no lo
    pide; queda para un plan posterior (lo mismo que el resto de vacíos del contrato).

## Fuera de alcance, sin tocar

`deploy.yml` conserva sus referencias a `FILAMENT_API_*` (el plan las retira en otro plan), igual que
`quality.yml` conserva `FILAMENT_API_TOKEN` en su grep de secretos. No se creó
`config/contenido-clave-publica.pem`: con `CONTENIDO_DIR` y sin `CONTENIDO_CLAVE_PUBLICA` el build falla
cerrado con `firma_invalida`.

## Commits

```
ecb834d feat(contenido): esquema Zod del contrato de contenido v1
01b76c0 feat(contenido): verificación de firma y hashes de la instantánea
0b51fac feat(contenido): render de Markdown a HTML seguro
4930168 feat(contenido): carga de la instantánea y casos por idioma
4f15560 feat(contenido): publica los casos desde la instantánea firmada
e6e9951 refactor(contenido): separa los pasos de verificación de la instantánea
f7ed13e fix(contenido): exige un idioma presente en el texto alternativo de los medios
abb3fb1 docs(contenido): corrige el modelo de seguridad de las variables del build
d49aff7 docs(contenido): restaura el README y documenta el origen del contenido
```
