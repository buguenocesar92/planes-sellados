revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-06T19:26:44-03:00 contexto: git archive HEAD 2781858 + .superpowers/minimax/sentry-sin-cuerpos/plan.md
---
1. **[FONDO]** `.superpowers/minimax/sentry-sin-cuerpos/plan.md:583` y `:512-523` — `str_ireplace` no hace comparación insensible a mayúsculas con caracteres UTF-8 (tildes y `ñ`), y la prueba no lo detecta. En PHP, `str_ireplace()` solo pliega letras ASCII: si `UserDataBag` trae `'name' => 'Ana Pérez'` (o `'ANA PÉREZ'`) y el mensaje dice `'fallo de ana pérez'`, `str_ireplace` no iguala `É`/`é` (ni `Ñ`/`ñ`), y la regla (e) tampoco lo tapa por estar en minúsculas, filtrando el nombre real a Sentry/GlitchTip (Ley 21.719). En `:514-515` la prueba usa `'ana pérez'` en minúsculas en ambos lados, por lo que pasa en verde aunque el plegado de caja UTF-8 falle.
   **Corrección:** en `:583`, reemplazar `str_ireplace` por `preg_replace('/'.preg_quote($literal, '/').'/iu', $marcador, $texto)`; y en `:514`, usar `'name' => 'Ana Pérez'` (o `'ANA PÉREZ'`) manteniendo `'fallo de ana pérez (anita_p)'` en `:515` para verificar la comparación sin mayúsculas con tildes.

2. **[FONDO]** `.superpowers/minimax/sentry-sin-cuerpos/plan.md:583-584` — Contradicción en la firma de `tapar()` para los literales del usuario. En `:583` se especifica que `name` y `username` se tapan con `[nombre]` y `email` con `[correo]`, pero `:584` fija la firma `tapar(string $texto, list<string> $literales = []): string`, que no distingue qué literal recibe `[correo]` y cuál `[nombre]` (y en PHPStan nivel 8, `phpstan.neon:5`, pasar un mapa `literal => marcador` o tuplas a `list<string>` fallará el análisis).
   **Corrección:** cambiar la firma en `:584` a `tapar(string $texto, array $literales = []): string` con `@param list<array{0: string, 1: string}> $literales` (pares `[literal, marcador]`, ordenados por longitud descendente) o `@param array<string, string> $literales`.

3. **[FORMA]** `.superpowers/minimax/sentry-sin-cuerpos/plan.md:237` y `:549` — En `sentry/sentry` 4.x, `Scope::setUser()` espera `UserDataBag` y no `array`, por lo que `:237` (`$s->setUser(['id' => '7', 'email' => 'ana@ejemplo.cl'])`) fallará con `TypeError` si se copia literal; además `:549` menciona `Scope::setUser/removeUser` pero dice ajustar «la clase anónima», cuando esa llamada está fuera de la clase anónima.
   **Corrección:** usar `UserDataBag::createFromArray(['id' => '7', 'email' => 'ana@ejemplo.cl'])` en `:237` (como en `:282`, `:325`, `:335`, `:514`) y referirse en `:549` al armado de la prueba en lugar de solo a la clase anónima.

4. **[FORMA]** `.superpowers/minimax/sentry-sin-cuerpos/plan.md:512-523` — El título de la prueba anuncia «nombre, correo y usuario», pero `ana@ejemplo.cl` (`:514`) no aparece en el mensaje (`:515`) ni en la excepción (`:516`), así que el caso de `email` como literal no se ejercita ahí.
   **Corrección:** incluir el correo en `:515` o `:516` comprobando `[correo]`, o ajustar el título en `:512` a «el nombre y usuario de la persona del evento…».

CRITICA: OBJECIONES
--- rc=0
