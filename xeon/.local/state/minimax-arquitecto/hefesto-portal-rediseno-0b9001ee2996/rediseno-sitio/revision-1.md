Revisé el diff contra el plan sellado y lo apruebo. Quedan dos desvíos menores que no bloquean.

**Por tarea:**
- **Tarea 1:** el keyframe `hs-aparecer` (`resources/css/sitio/studio.css:1619-1622`) quedó exactamente como pide el plan, sin `opacity`, y ningún otro `@keyframes` cambió. Se actualizaron el comentario del encabezado del CSS, el de `recorrer()` y la frase de `.ai/rules/sitio-publico.md:87-88`. El rojo quedó registrado con 11 fallos y 1 pase, y el verde con 1 pase.
- **Tarea 2:**
  - El mapa `config('sitio.productos')` tiene las 8 claves, en orden y con su comentario de afirmación pública. Los textos en español son los exactos del plan y el inglés tiene las mismas claves.
  - `products.blade.php` marca cada tarjeta con `<li class="product-card reveal" data-producto data-estado>`, en ese orden. Un estado desconocido cae a `desarrollo` y nunca se imprime. Cada estado lleva un signo distinto con `aria-hidden` además del texto.
  - El enlace de la cabecera va después de `estudio`. La grilla tiene 4, 2 y 1 columnas, solo con tokens `--hs-*` y sin hex.
- **Tarea 3:** la nota de `arcop.blade.php` dice «no certifica ni garantiza» y ninguna frase promete cumplimiento. El enlace a privacidad lleva `hreflang="es"`. `x-sitio.consulta` respeta el candado L19: con el candado cerrado sale `data-consulta-cerrada`, como confirma el componente en `consulta.blade.php:29`.
- **Tarea 4:**
  - `path.blade.php` tiene un `<ol>` con 3 `data-etapa` y 7 `data-pieza`, y ninguna cifra.
  - El orden de los `@include` coincide con el plan.
  - La numeración de la portada va de 01 a 12, correlativa. `/estudio` muestra 05 y `/precios` muestra 11, el número de su sección en la portada. Ninguna de las dos reutiliza un parcial con etiqueta, así que no hay duplicados. `/plataforma` conserva 01.
- **Verificación final:** según `verificacion.txt`, toda la carpeta `tests/Feature/Sitio` pasa (90 tests). PHPStan no da errores, Pint pasa, el build compila, `red-team-fuzzer` no da hallazgos y `universal-pattern-detector` sale con 0 y sin hallazgos altos. Sus hallazgos medios están en JS de Filament publicado y no tocado por esta rama. Los resultados cuadran con el diff y los tests que pasan incluyen ETag, CSP y un solo `<h1>`.
- **Seguridad:** no veo inyección, IDOR, SSRF ni secretos. Las vistas usan `{{ }}` escapado, no hay entrada del usuario y las URL salen de `route()` relativas. No se agregó JavaScript ni `<form>`.

**Desvíos menores:**
1. `tests/Feature/Sitio/SitioRedisenoTest.php:844` no quedó exactamente como dice el plan. MiniMax agregó `.'"'` al final de `toContain('href="'.route('app.estudio.nuevo', [], false)`, donde el plan no lo tenía (plan:155). El plan prohibía cambiar el test sin re-plan, pero el cambio lo hace más estricto, no más débil, y pasa. Tómalo como aviso: la próxima vez, cualquier cambio a un test sellado pasa por re-plan.
2. `e2e/tests/asistente.spec.ts:83-85` está fuera de la lista de archivos de la Tarea 1. Es solo un comentario, coherente con el cambio del keyframe y sin efecto en la ejecución. Se acepta.

VEREDICTO: APROBADO
