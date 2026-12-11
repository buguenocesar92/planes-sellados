# hefesto-laravel-ui: css-seguro-guarda (2-dic-2026)

Estado: **fusionado en develop** (PR #24, merge 4967f542, 2-dic-2026). Revisado el conjunto de 9 commits (slug css-seguro-pr24, Opus): 189 tests verdes, escáneres sin hallazgos, CI en verde sobre c5fb553. El PR #17 quedó integrado (GitHub lo marca MERGED).

- `CssSeguro` ancla sus expresiones con `\A…\z` y descarta `NAN`/`INF`. El spinner recorta antes de validar.
- La guarda de estilos detecta `{!! !!}`, comillas simples, `:style`, `x-bind:style`, `@style`, `<style>` y `'style' => <expresión>`. Se comprobó que falla si se mete `style="width:{!! $width !!}"`.
- `sortable-table` y `data-table` normalizan `align` de columnas `Collection`/`ArrayAccess`.
- La r1 se descartó: dos verificaciones quedaron cortadas por el tope de 10 min y faltaban los escáneres. Los commits se reaplicaron en la r2.
- El PR #24 arrastra los commits del barrido previo y los del PR #17 (todavía abierto); al fusionar el #24, el #17 queda incluido.
