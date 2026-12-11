César, 29-nov (vía dev-b4). Entidad: MUNI (cuenta muni-graneros; GH_TOKEN por nombre de cuenta, nunca gh auth switch).
Worktree: ~/ai-worktrees/scaffold-propagar/scaffold-laravel-filament-pwa (rama feature/scaffold-propagar-20261128,
aprobada, 18 commits sin publicar, 7 detrás de develop; hay un cambio sin commitear en
tests/Generador/LaPwaDelPanelEsUnaEntradaDeViteTest.php: míralo antes de nada y decide si es parte del carril).
Flujo vigente: ~/Dev/reports/personal/orden-roles-20261129.md (tú arquitecto Fable; constructor headless; revisión por cadena).
1. Bug reportado por dev-74/dev-08: presets/inertia-react/archivos/.github/workflows/consola.yml corre `npm ci` y
   `npm run build` sin `composer install`; los repos cuyo CSS/JS importan de vendor/muni-graneros/laravel-muni-ui fallan
   en «TypeScript + Vitest + build» (inventario: resources/css/terreno.css:40, resources/js/echo.js:16). Arreglo: antes
   de `npm ci`, Setup PHP + el paso «Instalar dependencias PHP» de .github/workflows/ci.yml (COMPOSER_AUTH con
   secrets.COMPOSER_GH_TOKEN || github.token, composer install --no-scripts), con acciones fijadas por sha como el resto.
   Test rojo primero (tests/Feature/HigieneDeWorkflowsTest.php o uno del generador). Plan sellado, construcción, revisión.
2. Trae origin/develop a la rama, verifica la suite por ~/bin/carga-segura, publica y abre el PR a develop con el
   arreglo y scaffold-propagar. No fusiones a main. Con CI verde estricto, fusiona a develop.
3. Propaga el arreglo de consola.yml a inventario-graneros coordinando con su sesión (dev-08/dev-74), no en paralelo.
No leas .env; no toques .githooks. Commits en español, sin atribución a IA. Avance en ~/Dev/reports/muni/avance-20261129.md
y mensaje a dev-b4 al terminar.
