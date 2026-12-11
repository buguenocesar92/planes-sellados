# Anexo — cambios solicitados por la revisión

La revisión-1 detectó tres defectos. Se corrigieron la detección de ecos crudos Blade,
etiquetas PHP e interpolación sin llaves; la extracción completa de expresiones de
`style =>`, `style` con comillas simples y `@style(...)`; y el contrato de
`CssSeguro::numero()` para `NAN`, `INF` y `-INF`. Se agregaron pruebas regresivas y dos
commits correctivos.

La revisión-2 solo deja pendiente la compuerta mecánica del plan original que exige que
`HEAD` sea exactamente `ac1c21e`. Esa condición no puede mantenerse después de aplicar
los cambios solicitados: el HEAD actual es `3a7564811cabbe5a425c6f4a749ac5b9e88780e6`.
