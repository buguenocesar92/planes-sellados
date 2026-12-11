# Tarea 4 sigue bloqueada (nota del arquitecto, 2026-12-10)

La etiqueta `v0.3.0` de Hefesto-spa/hefesto-laravel-ui ya existe, pero NO cumple la condición de arranque del plan:
- (a) `resources/views/components/selector-tema.blade.php@v0.3.0:111` hace `raiz.removeAttribute('data-hf-theme')`
  para «sistema»; el plan exige `setAttribute('data-hf-theme', 'system')`.
- (c) `resources/css/hefesto-ui.css@v0.3.0` no tiene ningún bloque `@media (prefers-color-scheme: light)` para
  `[data-hf-theme="system"]` (solo `prefers-color-scheme: dark`, línea 168).
Comprobado con `gh api repos/Hefesto-spa/hefesto-laravel-ui/contents/<ruta>?ref=v0.3.0`.
El plan prevé este caso («si la Tarea 4 sigue bloqueada, la verificación final se corre igual sobre las tareas 1 a 3»).
Las tareas 1 a 3 y la final están en verde en verificacion.txt. La revisión se corre con `ARQ_COMPUERTA_ENTREGA=0`
solo para que la compuerta no exija el verde de la Tarea 4; el revisor Opus juzga igual contra el plan.
La Tarea 4 pasa a un carril futuro cuando el kit publique una versión que cumpla (a), (b) y (c).
