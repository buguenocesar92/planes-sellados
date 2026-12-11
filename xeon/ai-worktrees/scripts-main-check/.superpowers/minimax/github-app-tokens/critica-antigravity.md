# Crítica del plan github-app-tokens (28-nov)

## Antigravity: sin cuota (no criticó)

Se intentó con `gemini_lectura` (bwrap, solo lectura) en el orden de César, y los tres modelos dieron 429:
- `gemini-4-argon-high`: «Individual quota reached… Resets in 1h15m47s».
- `claude-opus-5-5-low` (dentro de agy): «Third-party quota reached… Resets in 96h47m9s».
- `gemini-3.8-flash-high`: «Individual quota reached… Resets in 1h15m22s».

## Crítica sustituta: subagente Opus independiente (contexto limpio, solo lectura)

Sacó los stubs, el ayudante, `pasos_workflow.py` y las suites del plan a un directorio temporal. Escribió una
implementación mínima que sigue el Contrato y generó los pilotos sobre las bases `960f1b52` y `c854948`. Resultado:
token 25/25, instalar 21/21 y piloto 13/13 en verde, actionlint limpio y el conteo de shellcheck del `ci.yml` en 1.
Veredicto: **OBJECIONES**. Cada una quedó resuelta en el plan antes de sellarlo:

1. Con el Contrato tal como estaba, `shellcheck -x` daba SC1091 y SC2148. Se agregó la directiva
   `# shellcheck source-path=SCRIPTDIR source=lib.sh` y `# shellcheck shell=bash` en `lib.sh`.
2. `git commit --only` falla con archivos nuevos. Ahora cada tarea hace `git add -- <rutas> && git commit --only … -- <rutas>`.
3. `comprobar_parche` solo revisaba las líneas que el parche quita. Se agregó una lista blanca de líneas
   agregadas, probada por el arquitecto: rechaza `permissions: write-all` y `cat composer_auth.json`.
4. Una falla de red mataba el script en silencio con el token vivo. Ahora `gha_api` devuelve `000` sin abortar,
   `trap limpiar EXIT` revoca el token y hay un test nuevo (26) con `STUB_RED_FALLA_REPOS`.
5. `run ! grep` pasaba aunque el archivo no existiera. Ahora se comprueba `[ -f … ]` en muni 3, muni 6 y entidades.
6. Faltaba cubrir `GITHUB_TOKEN`. Se agregó el test 22 de `instalar.bats`.
7. `HAY_APP_COMPOSER` miraba solo el client-id. Ahora exige los dos secretos.
8. El plan exageraba la mejora: la clave privada sigue siendo una credencial larga. Se corrigió en
   «Riesgos y decisiones», y la rotación ahora carga la clave nueva antes de borrar la vieja.
9. El token pasaba por argv de `jq --arg`. Ahora se usa `jq -cn '{…env.COMPOSER_GH_TOKEN…}'`, que lo lee del entorno.
10. La ruta de `gha_api` aceptaba `..`. Ahora se rechaza `..` en la ruta y en los paquetes (test 27).
11. Faltaba el aviso de la política «allowed actions» de la cuenta. Se agregó a PASOS.

Conteos tras los cambios: token 27, instalar 22, piloto 13, pasos 5 y publicar-ramas 55, en total 122.

CRITICA: SIN_OBJECIONES (tras incorporar las 11 correcciones; la DeepSeek de `sellar` corre igual)
