# Reporte de construcción

- Se mantiene fuera de alcance el caso de los PR de Dependabot: no reciben secretos de Actions y fallan con `::error::` hasta que César decida cómo tratarlo.
- Un push a `main` o un `workflow_dispatch` sin `COMPOSER_GH_TOKEN` antes mostraba un `::notice::` y continuaba; ahora falla con `::error::`, porque `hefesto/laravel-shared`, `hefesto/laravel-ui` y `hefesto/laravel-candados` son privados.
- Conviene que `COMPOSER_GH_TOKEN` sea un PAT de grano fino con solo `contents: read` sobre esos tres repositorios.
- Conviene revisar qué aplicaciones o bots tienen escritura en `Hefesto-spa/portafolio-backend`.
