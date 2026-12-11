# Crítica del plan `sitios-astro-scaffold` (ronda 5)

Lo que comprobé y está bien:
- Los rangos de dependencias coinciden con `astro-front/package.json:19-50`.
- Los valores de los tokens coinciden con `global.css:33-50`, incluida `--hf-on-accent` en `#0e1629`, y los pares de contraste pasan.
- `vitest.config.ts`, `tsconfig.json` y `tsconfig.typecheck.json` traen lo que el plan dice, y el typecheck cubre `tests/**/*.ts`.
- `dialog.tsx` importa `@/components/ui/button`, así que el alias ya resuelve.
- Los SVG solo nombran el host `www.w3.org`. Revisé la expresión de teléfonos contra los trazados de los SVG y no da falsos positivos.
- `verificar.sh:175` corre los comandos con `bash -c`, así que `<(…)` y `cmp` funcionan.
- `config/sitios.php` lee 22 variables `SITIOS_*`.
- Los conteos de tests (12, 19, 5 y 4) cuadran.

No encontré los binarios `red-team-fuzzer` ni `universal-pattern-detector` en `~/bin` ni en `~/.local/bin`, así que no pude confirmar la opción `--base`. Lo dejo como no verificado, no como objeción.

## Objeciones

1. **Los scripts de política quedan sin dueño.** La spec §15 (`design.md:690`) asigna a **este** slug «scripts de política y vitest». El plan los manda a «el plan que adapte esos scripts» (`plan.md:844-845`), pero ese plan no existe en §15. Además, §9 (`design.md:505-506`) usa `politica-secretos.mjs` y `politica-red.test.ts` como defensa.
   **Corrección:** en «Fuera de alcance», nombrar el slug que se hará cargo. Si no hay ninguno, agregar a la viñeta de `docs/ESTADO.md` (Tarea 4): «Pendiente sin slug: `scripts/contrast.mjs`, `politica-red.mjs` y `politica-secretos.mjs` (spec §15, fase 0); la Tarea 2 cubre solo la lista de hosts y el grep de secretos».

2. **El dominio queda fijo en el código, contra la spec.** La spec §11 (`design.md:541`) pide la canónica absoluta «desde `PUBLIC_SITE_URL`». `astro-front/astro.config.mjs:6-9` lo hace así a propósito. El plan fija `site: 'https://sitios.next-ia.cl'` y `astro-sitios` queda sin `.env.example`, aunque §6.7 ya anticipa `PUBLIC_WHATSAPP_NUMERO` y `PUBLIC_TELEGRAM_USUARIO`.
   **Corrección:**
   - Usar `site: process.env.PUBLIC_SITE_URL || 'https://sitios.next-ia.cl'`.
   - Cambiar el test a `/site:\s*process\.env\.PUBLIC_SITE_URL\s*\|\|\s*['"]https:\/\/sitios\.next-ia\.cl['"]/`.
   - Crear `astro-sitios/.env.example` con `PUBLIC_SITE_URL=` y un comentario.
   - Construir con `env -u PUBLIC_SITE_URL ~/bin/carga-segura astro -- npm --prefix astro-sitios run build`, para que la prueba de la canónica en `dist/` no dependa del shell.

3. **Dos compuertas para publicar precios, sin regla entre ellas.** La spec §6.2 regla 1 (`design.md:233`) y §8 (`design.md:430-432`) hacen depender los precios de `aprobado_por_cesar` del catálogo. El plan agrega `SITIOS_PRECIOS_APROBADOS` sin decir cómo se combinan.
   **Corrección:** añadir al `.env.example` y a `config/sitios.php` el comentario «Compuerta adicional: los precios se publican solo si esta variable es `true` **y** el catálogo marca `aprobado_por_cesar`». Agregar también una línea en el Diagnóstico para que `sitios-cotizador` aplique el «y».

4. **El índice de variables de la raíz queda desactualizado.** `/.env.example:3-14` se declara índice de **todas** las variables de los dos proyectos. La verificación final de alcance (`plan.md:761`) prohíbe tocarlo, así que las 22 `SITIOS_*` no aparecerán ahí.
   **Corrección:** en la Tarea 3, agregar el mismo bloque al final de `/.env.example` bajo `# ── Next-IA Sitios (panel) ──`. Sumar `|\.env\.example$` a la expresión de alcance y la misma comprobación `cmp` de prefijo para ese archivo. Si se prefiere no tocarlo, decirlo en «Fuera de alcance» y en `ESTADO.md`.

5. **El test no comprueba que la insignia esté dentro del enlace del logo.** `>\s*Sitios\s*<` (`plan.md:295`) pasa aunque la insignia esté fuera del enlace, que es justo lo que exige `plan.md:180`.
   **Corrección:** reemplazar esa aserción por:
   ```ts
   const enlaceLogo = cab.match(/<a\b[^>]*href="\/"[^>]*>[\s\S]*?<\/a>/)?.[0] ?? "";
   expect(enlaceLogo).toContain("<img");
   expect(enlaceLogo).toMatch(/>\s*Sitios\s*</);
   ```

6. **El título y la descripción de `index.astro` no están fijados.** El constructor tendría que inventarlos. Si copia la descripción de `package.json`, que dice «Powered by Hefesto», el test de Hefesto falla en `src/pages/index.astro`.
   **Corrección:** fijar exactamente `<Base title="Next-IA Sitios" description="Next-IA Sitios: desarrollo web, landings y MVPs.">` en `plan.md:189`.

7. **La verificación en vivo no se puede ejecutar tal como está escrita.** `carga-segura … run preview` corre en primer plano. El PID que obtendría el constructor es el del envoltorio, no el de `astro`, así que «detener por su PID» no apaga nada (`plan.md:744-749`).
   **Corrección:** dar el comando literal:
   ```
   setsid npx --prefix astro-sitios astro preview --host 127.0.0.1 --port 4329 >/tmp/sitios-preview.log 2>&1 & echo $! >/tmp/sitios-preview.pid
   ```
   Al terminar, `kill -- -"$(cat /tmp/sitios-preview.pid)"`. Ligarlo a `127.0.0.1` evita exponerlo en la red local.

8. **La medición inicial puede leerse como un verde fallido.** El paso 0 bis (`plan.md:441`) se registra como un bloque `tarea=3` sin `--rojo`. Si ya había fallos, `revisar` ve una verificación de la Tarea 3 con salida distinta de 0.
   **Corrección:** agregar «este bloque es la medición inicial, no el verde de la Tarea 3; si sale distinto de 0, `bloqueo.md` lo dice en la primera línea, citando el número de línea del bloque en `verificacion.txt`».

9. **El pie no marca la razón social pendiente.** La spec §5.1 (`design.md:182`) y §10 (Ley 19.496, identidad del proveedor) piden razón social en el pie. La regla del propio plan (`plan.md:61-62`) exige marcar lo faltante.
   **Corrección:** agregar al `<footer>` el texto `[PENDIENTE CÉSAR: razón social, RUT y domicilio]` y un `toContain` en el test del pie.

10. **Detalles menores del Diagnóstico y del alcance.**
    - `.skip-link` está en `global.css:335-351`, no en `336-355`.
    - Conviene dejar escrito en «Fuera de alcance» que `HOSTS_PERMITIDOS` tendrá que admitir `react.dev` en cuanto un plan hidrate una isla React. React 19 en producción incluye `https://react.dev/errors/` en el bundle y `test:dist` fallaría. Así el siguiente plan no lo descubre a ciegas.

CRITICA: OBJECIONES
