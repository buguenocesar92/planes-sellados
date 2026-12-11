cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T17:47:25-03:00 contexto: git archive HEAD 4a18bce + .superpowers/minimax/sin-xeon-r2/plan.md
---
1. **[FONDO]** El plan exige que los jobs no omitan PRs de forks (`plan.md:149-155`), pero `composer install` necesita un secreto para clonar una dependencia privada (`.github/workflows/ci.yml:29-35`). Los PRs de forks no reciben secretos por defecto; la respuesta anterior solo trata Dependabot (`plan.md:315-317`), no forks genéricos. Así, el job puede fallar y «CI listo» no pasa. **Corrección:** definir explícitamente esa política y resolver el acceso a la dependencia sin exponer credenciales a código no confiable; no declarar los forks cubiertos mientras no haya una prueba real de ese caso.

2. **[FONDO]** Las pruebas no verifican que el workflow conserve el evento `pull_request`: comprueban runners y condiciones de jobs (`plan.md:136-155`), pero no los triggers. Si se elimina ese evento, las pruebas aún pueden pasar y el check requerido no se ejecutará en PRs; hoy está configurado en `.github/workflows/ci.yml:2-6`. **Corrección:** añadir una aserción sobre `on.pull_request.branches` (`main` y `develop`) y, si corresponde, también sobre `push`.

3. **[FONDO]** La prueba solo comprueba los permisos vacíos del agregador (`plan.md:169-176`), no los permisos globales del workflow. Cambiar `permissions: contents: read` por permisos de escritura en `.github/workflows/ci.yml:8-10` seguiría pasando las pruebas y ampliaría el alcance de `GITHUB_TOKEN`. **Corrección:** comprobar en el test que los permisos globales sigan siendo exactamente `contents: read` y que el job `test` no los amplíe.

CRITICA: OBJECIONES
--- rc=0
