Eres el constructor. Worktree: /home/cesar/ai-worktrees/scaffold-propagar/scaffold-laravel-filament-pwa (rama
feature/scaffold-propagar-20261128, repo muni-graneros/scaffold-laravel-filament-pwa). La rama ya trae fusionado
origin/develop (Laravel 13.44.1 + Filament 5.12), sin conflictos, y dos carriles aprobados por el arquitecto:
`scaffold propagar` y el arreglo del workflow de la consola (commit 5bfe94c). Español; commits en español, SIN
atribución a IA. No leas archivos de entorno. No toques .githooks ni los hooks. NO fusiones el PR.

1. `~/bin/carga-segura propagar-verif -- composer install --no-interaction` (el lock cambió con el merge). Si composer
   pide credenciales para paquetes privados, usa la cuenta muni-graneros de `gh` por variable de entorno
   (COMPOSER_AUTH), sin imprimir el token ni escribirlo en disco. Necesitas Composer >= 2.11 en el PATH: el 2.8.9
   del host rechaza el lock (búscalo; otra sesión ya usó 2.11.1 hoy).
2. Verificación, SIEMPRE por `~/bin/carga-segura propagar-verif -- <cmd>` y una a la vez:
   - `./vendor/bin/pest` completo. Los tests de tests/Feature necesitan MariaDB y Redis: mira
     `tools/dev/test-aislado.sh` y úsalo, o levanta una MariaDB y un Redis efímeros propios (credenciales por variables
     de entorno, puertos que no choquen) y retíralos al terminar. Directorios temporales nunca en /tmp:
     `~/ai-worktrees/_pruebas-propagar/`.
   - `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` y `./vendor/bin/pint --test`.
   Reporta conteos reales. Si algo falla POR EL MERGE de develop, corrígelo con el cambio mínimo y su test, en commit
   aparte (`git commit --only -m "..." -- <rutas>`). Si falla por otra causa (entorno del host), dilo con evidencia y
   no lo tapes.
3. Publica la rama: `GIT_SSH_COMMAND='ssh -o ServerAliveInterval=15' git push -u origin feature/scaffold-propagar-20261128`.
   Si el pre-push falla, diagnostica y corrige la causa; no lo saltes.
4. Abre el PR hacia develop con
   `GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr create -R muni-graneros/scaffold-laravel-filament-pwa --base develop`
   (nunca `gh auth switch`). Título: «scaffold propagar y workflow de la consola con vendor». Cuerpo en español con
   dos secciones: (a) `scaffold propagar`: lleva a los sistemas ya generados los cambios del scaffold, más los tres
   arreglos traídos de inventario-graneros (PWA como entrada de Vite, ingreso del auditor de terreno, escáner con
   elemento_id) — resume leyendo `git log origin/develop..HEAD --oneline`; (b) el workflow «Consola» del preset
   inertia-react instala PHP y `composer install --no-scripts` antes de `npm ci`, porque los sistemas cuyo CSS/JS
   importan de vendor fallaban en «TypeScript + Vitest + build»; con su prueba
   tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php. Añade los conteos de la verificación.
   Sin texto de atribución a IA ni enlaces a sesiones.

Responde en ≤8 líneas: conteos de pest, phpstan y pint, commits extra si los hubo, sha publicado, número de PR, pendientes.
