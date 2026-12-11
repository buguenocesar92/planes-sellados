Revisé el plan contra el repo y los planes de los que depende (`sitios-astro-scaffold`, `sitios-catalogo-y-paginas`, `sitios-contacto-seguro`, `sitios-cotizador`). `astro-sitios/` todavía no existe en el worktree, así que contrasté las dependencias con lo que esos planes construyen. Encontré 8 objeciones.

## Objeciones

1. **La línea que la Tarea 2 cambia en `seo.test.ts` no es la real.** El plan (líneas 105-107 y 321-323) reemplaza `…"/estudio/", "/precios/"]);`. Pero `sitios-catalogo-y-paginas/plan.md:971-972` la escribe en dos líneas y con dos rutas más: `…"/estudio/", "/precios/",` y luego `"/legal/terminos/", "/legal/privacidad/"]);`. Un constructor que sigue el plan al pie de la letra no encuentra la línea. Y si la reemplaza tal cual, el filtro deja fuera las legales y el test queda en rojo.
   **Corrección:** citar el texto real de las dos líneas (`plan.md:971-972`) y dar este reemplazo exacto:
   `expect(rutasPublicas().filter((r) => !r.startsWith("/plantillas/"))).toEqual(["/", ...servicios().map((s) => \`/${s.slug}/\`), "/estudio/", "/precios/", "/legal/terminos/", "/legal/privacidad/"]);`
   Corregir también el Diagnóstico, líneas 105-107.

2. **El botón principal de la ficha, «Pedir demo con esta plantilla», lleva a un flujo que no tiene dueño.** El plan (líneas 100-102 y 623-625) da por hecho que la demo la cotiza `sitios-cotizador` y le asigna la deuda de leer `?plantilla=`. Pero los dos planes se la pasan el uno al otro:
   - `sitios-cotizador/plan.md:96-97` dice que la demo «ya la resuelve `sitios-contacto-seguro`». Su regla 1 (`:165-166`) responde 422 a `demo`, la isla excluye `demo` (`:988-989`) y `:1158-1159` deja la demo fuera de alcance.
   - `sitios-contacto-seguro/plan.md:101-104` dice que la demo la implementa `sitios-cotizador` y solo admite `tipo` `contacto|estudio`.
   - Además, el CTA de `/demo/` lleva a `/cotizar/?servicio=demo`, que el cotizador rechaza.

   El resultado es que el botón principal de la galería termina en un callejón sin salida.
   **Corrección:** reescribir el Diagnóstico (100-102) y Fuera de alcance (623-625) así: «`[PENDIENTE CÉSAR]` el flujo de demo no tiene dueño: `sitios-contacto-seguro` (Obj. 6) lo delega en `sitios-cotizador`, y `sitios-cotizador` (Divergencias; Fuera de alcance) lo delega de vuelta. Nadie lee `?plantilla=`. **Bloquea el despliegue.** El informe de cierre lo dice.» No hay que inventar una deuda asignada a un plan que la rechaza.

3. **El Diagnóstico está desactualizado: dice que `/cotizar/` es de un plan «todavía no escrito».** Ese plan ya existe (`.superpowers/minimax/sitios-cotizador/plan.md`): crea `/cotizar/` y lee solo `?servicio=` (`:988`), no `?plantilla=`.
   **Corrección:** cambiar las líneas 97-99 y 606-607 a: «`/cotizar/` lo crea `sitios-cotizador` (Tarea 6). Lee solo `?servicio=` y no conoce plantillas. Por eso “Cotizar” sigue yendo a `/#contacto`.»

4. **Los builds no se aíslan de las variables públicas ni de los `.env`.** `sitios-catalogo-y-paginas` (Precisión 3, `:114-118`) obliga a que todo build de verificación corra con `env -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS`, y a comprobar antes que no haya `astro-sitios/.env*` aparte de `.env.example`. Sus `paginas.test.ts` y `seo.test.ts` dan por hecho ese estado (sin precios aprobados y sin botones de WhatsApp o Telegram). Este plan corre `npm run build` a secas en las Tareas 1-3 y en la verificación final. Según el entorno del constructor, esos tests fallan o pasan sin probar lo que dicen.
   **Corrección:** en cada bloque de verificación, antes del build, agregar
   `bash $S/verificar.sh sitios-plantillas N 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example" -print)"'`
   y cambiar el build a
   `'~/bin/carga-segura astro -- env -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS npm --prefix astro-sitios run build'`.

5. **`docs/ESTADO.md` no tiene una sección «Next-IA Sitios».** Hoy no existe: el archivo actual (`docs/ESTADO.md:1-284`) solo tiene las secciones 1-7. Los planes previos solo agregan o reemplazan viñetas (`sitios-catalogo-y-paginas/plan.md:1058-1067`). La Tarea 3 manda «agregar al final de la sección» y no dice qué hacer si no está. Además, el test solo busca la subcadena, así que pasaría con la viñeta puesta en cualquier parte.
   **Corrección:** «Agregar la viñeta justo después de la línea que empieza con «- `astro-sitios/`: inicio, 11 servicios». Si esa línea no existe, escribir `bloqueo.md` y agregarla al final.» En el test, comprobar que va después:
   `const e = …; expect(e.indexOf("galería de 48 plantillas")).toBeGreaterThan(e.indexOf("inicio, 11 servicios"));`

6. **Hay cifras fijas que se presentan como «armadas solo con datos».** El h1 «48 plantillas, ocho rubros» y la descripción «48 plantillas en 8 rubros…» (líneas 279 y 303) son literales. El test (línea 387) también usa el literal, así que si el JSON cambia, ambos fallan juntos en vez de detectar algo.
   **Corrección:** la descripción se arma como `` `${plantillas().length} plantillas en ${rubros().length} rubros, filtrables por plataforma.` `` y el test hace lo mismo. Para el h1, decidir entre `${plantillas().length} plantillas, ${rubros().length} rubros` o declararlo copy fijo `[DA]`.

7. **No se validan en tiempo de ejecución el `id` ni la `miniatura`, que se interpolan en rutas y en `src`.** `normalizar` solo valida `plataformas`. Los `id` van a `getStaticPaths`, a `href` y a la URL del JSON-LD; `miniatura` va a `src="/<miniatura>"`. El Diagnóstico afirma que todos cumplen `^[a-z0-9-]+$`, pero ningún código lo garantiza cuando el JSON se actualice. Un `id` con `/` o `..` generaría rutas fuera de `/plantillas/ficha/`.
   **Corrección:** `normalizar` lanza `Error("id inválido: <x>")` si el `id` no cumple `^[a-z0-9-]+$`, y `Error("miniatura inválida: <x>")` si `miniatura !== \`plantillas/${id}.webp\``. Agregar al test de la Tarea 1:
   `expect(() => normalizar({ plantillas: [{ ...base, plataformas: ["moodle"], id: "../x" }] })).toThrow(/id inválido/)` y
   `expect(() => normalizar({ plantillas: [{ ...base, plataformas: ["moodle"], miniatura: "../../x.webp" }] })).toThrow(/miniatura inválida/)`.

8. **El typecheck corre solo al final.** Las Tareas 1 y 2 crean archivos `.ts` y tests nuevos, y `astro check` no cubre `tests/**` como lo hace `tsconfig.typecheck.json` (`sitios-astro-scaffold/plan.md:151-152`). Un error de tipos en `galeria.test.ts` o `jsonld.test.ts` (por ejemplo, por `noUncheckedIndexedAccess`) se descubriría recién al cierre, con commits ya hechos.
   **Corrección:** agregar en las Tareas 1 y 2
   `bash $S/verificar.sh sitios-plantillas N '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'`.

## Lo que comprobé y está bien

- El formato de `plantillas.json` (objeto con `plantillas`) coincide con lo que dice el plan, y `cafeteria`/«Cafetería» existe.
- La firma de `jsonLd`/`serializarJsonLd` en `Base` coincide con `sitios-catalogo-y-paginas` (`:850-865`).
- `politicaRed` exige `//`, así que el campo `fuente` del JSON no se marca como host externo.
- `identidad.test.ts` solo revisa archivos `.astro`/`.tsx`.
- El test de enlaces internos de `paginas.test.ts` ya excluye `/plantillas/`.

CRITICA: OBJECIONES
