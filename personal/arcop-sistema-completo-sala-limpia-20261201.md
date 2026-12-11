# arcop-open-gen-auditor-sistema-completo: identidad municipal → sala limpia (1-dic-2026)

Repo: `buguenocesar92/arcop-open-gen-auditor-sistema-completo` · base evaluada: `origin/develop` = `origin/main` =
`96734e2` (5-nov) · checkout `~/Dev/personal/arcop-open-gen-auditor-sistema-completo`, que está en la rama local
`plan/arcop-open-gen-auditor-sistema-completo` con `.githooks/pre-push` modificado (no se tocó).

**Recomendación: rehacer en sala limpia, NO limpiar por PR.** Aplicado a este repo, «rehacer» significa **retirar
la copia PHP de la raíz** y, si el monorepo necesita el panel Blade, consumir `hefesto/laravel-arcop-panel` 1.0.0,
que ya se reescribió en sala limpia el 23-nov (PR #7 de ese repo, abierta). No hay que escribir un tercer panel.

## 1. Por qué no basta con renombrar

- **43 de los 45 archivos** de `src/ tests/ resources/ routes/ config/ database/` son **byte a byte idénticos**
  (mismo hash de blob y misma ruta) a `muni-graneros/laravel-arcop-panel` **v0.4.1**. Los dos que difieren
  (`src/Http/Controllers/AccionesController.php`, `tests/CicloArcopTest.php`) solo traen el arreglo de la PR #3
  (`adc9b14`, rechazar rutas sin acción). Medido con `git ls-tree` en ambos repos, sin copiar contenido.
- El commit de importación (`162c79c`, 17-oct) es «Importa el código desde ARCOP-Open-Gen-Auditor-sistema-completo.zip»:
  no hay autoría Hefesto independiente de la copia PHP.
- Cambiar `Muni\Arcop` por `Hefesto\Arcop` y el vendor deja una obra derivada del código municipal, con nombres
  nuevos. El informe de sala limpia (`hefesto-reescritura-limpia.md`, línea 104) ya clasificó estos repos auditor
  como «copias del panel». Es el mismo caso que shared y arcop-panel, donde César eligió reescribir (opción A).
- El propio repo lo reconoce: `apps/gen-auditor/docs/ARQUITECTURA.md:9` («Paquete Composer histórico | Panel Blade
  del ciclo municipal») y `packages/arcop-open/README.md:47` («el paquete Composer histórico de la raíz y la
  dependencia municipal proprietary conservan sus condiciones»). `composer.json` declara `license: proprietary`.
- Ya existe el reemplazo limpio: `hefesto/laravel-arcop-panel` 1.0.0, con similitud final de 1 bloque / 11 líneas
  (la cabecera de una migración) contra el municipal.

Las PR **#4** (`bugfix/claude-sin-muni`, pasa a `Hefesto\Arcop` + `hefesto/laravel-shared`) y **#5**
(`feature/adopcion-shared-1`, adopta shared 1.0 y quita el vocabulario municipal), abiertas desde el 23-nov, hacen
justamente el renombre. Si se fusionan, el árbol vigente queda sin rastros visibles, pero sigue siendo el código
municipal. **Recomiendo cerrarlas sin fusionar** cuando entre la retirada (decisión de César).

## 2. Inventario en `origin/develop` (excluye `.git`, `vendor`, `node_modules`)

El árbol tiene 117 archivos versionados: 44 php, 24 js, 12 md, 8 sql, 7 mjs, 7 json, 3 css y otros.

| Patrón | Líneas | Archivos | Por tipo |
| --- | ---: | ---: | --- |
| `Muni\` (namespace) | 167 | 36 | 32 php (src, tests, vistas Blade), 3 md, 1 json |
| `muni-graneros` | 22 | 6 | 4 md, 1 php, 1 json |
| `muni-ui` | 9 | 6 | 4 md, 1 php, 1 css |
| `municipalidadgraneros` | 0 | 0 | sin coincidencias |
| `graneros` (sin distinguir mayúsculas) | 22 | 6 | las mismas que `muni-graneros` (URLs del vendor) |
| `municipal` | 14 | 10 | 6 md, 1 jsx, 1 json, 1 js, 1 css |
| `escudo` | 0 | 0 | sin coincidencias |
| `muni` (cualquier forma) | 281 | 45 | 33 php, 7 md, 1 jsx, 1 json, 1 js, 1 css, `.githooks/pre-commit` |

Dónde se concentran:
- **Copia PHP de la raíz** (`src/` 12, `tests/` 18, `resources/` 12, `routes/`, `config/`, `database/`: 45 archivos,
  3.318 líneas). Aquí está casi todo: namespace `Muni\Arcop`, uso de `Muni\Shared\Privacidad\*` en vistas y
  controladores, y tokens `--muni-*` en `resources/css/arcop-panel.css:4-68`, con la paleta municipal como valores
  por defecto.
- `composer.json` / `composer.lock`: `name: muni-graneros/laravel-arcop-panel`, `require muni-graneros/laravel-muni-shared ^1.16`,
  repositorio VCS `github.com/muni-graneros/laravel-muni-shared`, autoload y provider `Muni\Arcop\…`, keyword `municipal`.
- Documentación de la copia PHP: `README.md` (instalación desde `muni-graneros`, `Muni\Shared\…`, «identidad
  municipal»), `CHANGELOG.md:142-150` (enlaces a releases de `muni-graneros`), `docs/superpowers/plans/2026-08-24-ciclo1-panel-arcop-blade.md`
  (plan municipal original, con la ruta `/home/cesar/Dev/laravel-arcop-panel`), `.github/workflows/ci.yml`
  (solo Pint/PHPStan/Pest/composer audit de la copia PHP).
- Productos JS (`apps/gen-auditor`, `packages/arcop-open`, 66 archivos): **sin namespace ni vendor municipal**. Solo
  quedan menciones de texto: `apps/gen-auditor/tests/bridge.test.js:33,45,116` (`product:'Municipal'` en datos de
  prueba), `apps/gen-auditor/web/main.jsx` (1 línea con «municipal»), `ARQUITECTURA.md:9,11` y `packages/arcop-open/README.md:47`
  (referencias a la copia PHP «histórica»).
- `.githooks/pre-commit:62` menciona `muni-kit-host`, que pertenece al **tercer frente (muni-kit)**, no a Graneros.
  Es un comentario del hook. No se toca sin César (`.githooks` está fuera del alcance de los constructores).

## 3. Consumidores

**Ninguno.** Busqué en `~/Dev/personal`: ningún `composer.json` requiere `muni-graneros/laravel-arcop-panel`,
`hefesto/arcop-open-gen-auditor-sistema-completo` ni este repo por ruta o VCS. Los únicos `composer.json` que
aparecen son el propio repo, sus worktrees (`wt-body-parser-…`, `wt-ci-node-…`, `.worktrees/cve-20261029`) y dos
repos hermanos que se nombran a sí mismos (`hefesto-arcop-open-gen-auditor`, otra copia con el mismo problema, y
`hefesto-laravel-arcop-panel`, la versión limpia). Tampoco hay referencias en `hefesto-scaffold`, `infra-contabo`
(Coolify/compose) ni en el CI del Xeon. Solo aparece en los manifiestos de la herramienta `zips-a-github` de
`~/Dev/scripts`, que publicó el zip. Retirar la copia PHP no rompe a nadie. Los productos JS no dependen de ella
(`ARQUITECTURA.md:9`: «Dependencia del otro: se conserva»; ARCOP Open: «Ninguna»).

## 4. Dependencias `muni-graneros/*` y su equivalente Hefesto

| Municipal | Equivalente Hefesto | Estado |
| --- | --- | --- |
| `muni-graneros/laravel-muni-shared ^1.16` (composer, VCS) | `hefesto/laravel-shared ^1.0` (`buguenocesar92/hefesto-laravel-shared`) | reescrito en sala limpia, PR #7 de ese repo **abierta** (23-nov, sin fusionar al 1-dic) |
| `muni-graneros/laravel-arcop-panel` (el propio paquete) | `hefesto/laravel-arcop-panel ^1.0` | reescrito en sala limpia, PR #7 abierta en `hefesto-laravel-arcop-panel` |
| `laravel-muni-ui` (tokens `--muni-*`, opcional, solo CSS y docs) | `hefesto/laravel-ui` | sin dependencia composer; solo nombres de tokens |

`package.json` (apps y packages): sin dependencias `muni-graneros/*`.

## 5. Alcance de la reescritura (carril aparte, después de que se fusione la PR #7 de hefesto-laravel-arcop-panel)

Sin código municipal nuevo. La «reescritura» de este repo se reduce a quitar y reemplazar:

1. **Retirar la copia PHP** en una PR normal a `develop`, sin reescribir historia: `src/`, `tests/` (PHP), `resources/`,
   `routes/`, `config/arcop-panel.php`, `database/migrations/`, `composer.json`, `composer.lock`, `phpstan.neon`,
   `phpunit.xml`, `pint.json`, `docs/superpowers/plans/2026-08-24-ciclo1-panel-arcop-blade.md` y el job PHP de
   `.github/workflows/ci.yml`. A cambio, el CI corre `npm run check` (apps/gen-auditor) y `npm test`
   (packages/arcop-open), que es lo que ya documenta `VALIDACION.md`.
2. **Si el monorepo debe seguir ofreciendo el panel Blade** (decisión de César): no se vendoriza. Se documenta
   `composer require hefesto/laravel-arcop-panel:^1.0` como integración del anfitrión Laravel. Si se quiere una
   demo en el repo, va en una carpeta nueva que consuma el paquete limpio y sin copiar sus fuentes.
3. **Textos**: reescribir `README.md` (de la copia PHP pasa a la portada del monorepo JS), dejar en `CHANGELOG.md`
   la historia hasta v0.4.1 marcada como histórica, con una entrada nueva «se retira el paquete Laravel heredado;
   usar hefesto/laravel-arcop-panel», y quitar las menciones en `ARQUITECTURA.md:9,11`,
   `packages/arcop-open/README.md:47`, `bridge.test.js` (`'Municipal'` → nombre neutro) y la línea de `main.jsx`.
4. **Guardia**: un test (`node:test`, que ya usa `apps/gen-auditor/tests/`) que falle si reaparece `Muni\`,
   `muni-graneros`, `muni-ui`, `municipalidadgraneros` o `Graneros` en el árbol vigente, excluyendo `.git`,
   `CHANGELOG.md`, `vendor` y `node_modules`.
5. **Nota de versión**: v1.0.0 del monorepo (sale el paquete composer `muni-graneros/laravel-arcop-panel`). No hay
   consumidores, así que el cambio incompatible es solo nominal.

Estimación: 1 plan de 3–4 tareas, sin sala limpia de código (el código limpio ya existe). Zona no sensible: no toca
la auth ni los datos de los productos JS.

**Conflicto con el carril `fix/auditoria-modales-contraste`** (`~/ai-worktrees/…-auditoria-modales-contraste`):
su plan toca `apps/gen-auditor/web/main.jsx`, `web/style.css`, `tests/` y `docs/SEGURIDAD.md`. La retirada PHP no se
cruza con eso. El punto 3 sí toca `main.jsx` y `bridge.test.js`: **orden propuesto: primero se fusiona
modales-contraste y después este carril**, rebasado sobre él.

## 6. Decisiones de César

1. Confirmar **sala limpia = retirar la copia PHP y apoyarse en `hefesto/laravel-arcop-panel` 1.0.0**, en lugar de
   fusionar el renombre de las PR #4/#5.
2. **Cerrar sin fusionar las PR #4 y #5** de este repo. La dependabot #6 (actions/checkout) no se ve afectada.
3. **Fusionar primero la PR #7 de `hefesto-laravel-arcop-panel`** (y la de `hefesto-laravel-shared`): es el
   prerrequisito para documentar el reemplazo.
4. Si el monorepo debe seguir ofreciendo un panel Blade o queda solo con los productos JS (ARCOP Open +
   Gen-Auditor).
5. **Procedencia del zip de los productos JS.** `apps/gen-auditor` y `packages/arcop-open` llegaron en el zip
   importado el 17-oct. Ese mismo código entró al repo municipal el 18-oct (`5d956af`, rama
   `feat/gen-auditor-y-arcop-open`, PR 7 de muni). No contienen identidad municipal, pero falta definir a qué
   entidad pertenece su autoría antes de licenciarlos como MIT en Hefesto.
6. `hefesto-arcop-open-gen-auditor` es otra copia con `composer.json` todavía `muni-graneros/laravel-arcop-panel`
   y `Muni\Arcop`: corresponde aplicarle la misma decisión.
7. El comentario de `.githooks/pre-commit:62` (`muni-kit-host`) pertenece a otro frente: confirmar si se reescribe
   al tocar los hooks.
