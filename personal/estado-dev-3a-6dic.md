# Estado dev-3a (sesión dev-6d), 6-dic: pausa hasta el 10-dic

## portafolio-backend (Hefesto-spa/portafolio-backend)

- **#25, release develop→main:** está abierta, con head `4cf57bc188ebc20ecb7a92e0051b7124e45eec5f`. `ci-github.sh` salió con rc=0: 14 checks, todos verdes salvo Cosign y Provenance, que se saltan. El hito ya se mandó a dev-8e, que la fusiona.
- **#23:** fusionado por dev-8e (4cf57bc1).
- **#9 y #5:** cerrados con un comentario. A #9 lo superó #23 y a #5 lo superó #21 (FrankenPHP 1.14.0).
- **Carril integracion-deps:** retirado sin construir, porque #19 y #20 ya cubrían laravel 13.45. No quedan worktree ni rama.
- **PR abiertos que siguen:** ninguno, salvo #25.

## DTE (Hefesto-spa/hefesto-scaffold), zona sensible: espera a Codex

- **Spike D0:**
  - Rama `spike/dte-d0`, head `017c59a91bc81bcf218719dfb901dc86581f779d`.
  - Worktree `~/ai-worktrees/hefesto-dte-d0-r2`, rama local `spike/dte-d0-r2`.
  - Slugs `dte-d0-r2` a `dte-d0-r5`, todos APROBADOS por Opus.
- **Pendiente:** el CI de 017c59a9 falla en PHPStan nivel 8, con unos 15 errores en `tools/dte-spike`. Son tipos de array, valores `string|false`, un `chr()` fuera de rango y comparaciones `0 === 0` que siempre dan verdadero. Pint ya pasa.
- **Siguiente paso (10-dic):**
  1. Abrir el slug `dte-d0-r6` desde 017c59a9: corregir PHPStan en `tools/dte-spike` sin tocar la lógica.
  2. Construye Codex, con `PHPSTAN_HOOK_OMITIR=1` solo en el commit, como en r3 a r5, porque el worktree no tiene `vendor/`. Revisa Opus.
  3. Empujar a `spike/dte-d0` y abrir un PR borrador «NO FUSIONAR» para correr el CI. #230 ya está cerrado.
  4. Con «Pint + Pest» y «Pint + PHPStan + audit» en verde, mandar a dev-8e el SHA y la URL del run del spike, para que César lo apruebe.
- **Run «DTE spike D0 (descartable)» 47360567952** (sobre 017c59a9): está esperando aprobación. **César no debe aprobarlo** hasta que PHPStan quede en verde con el SHA nuevo. Cancelarlo cuando exista ese SHA.
- **Environment `dte-sandbox`:** solo admite la rama `spike/dte-d0`.

## POS del núcleo (hefesto-scaffold)

- #196 y #224 fusionados el 4-dic.
- POS-8/9 sigue pendiente de la decisión de dev-8e sobre el preset inertia-react.

## Agentes y procesos

- No queda ningún constructor ni revisor corriendo. Los vigilantes de CI terminaron.
