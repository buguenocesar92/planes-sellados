Hice la crítica en modo solo lectura y contrasté el plan con el código real. Lo que el plan afirma sobre el código coincide: las líneas de `dossier.ts`, `Landing.astro:14-16,91`, `check-dossier.mjs:18-21` y `verify-dossier-browser.mjs:12,15,19,27,35,47`. Las cuentas también salen bien: 4 proyectos quedan en security 1, infra 1 y platform 2, y los tests suman 7 + 5. Los tests de `tests/contenido/**` no dependen de los dos borradores; usan `casoDemo`. No pude correr grep sobre `git ls-files`, así que la lista de coincidencias del diagnóstico la acepto como la da el plan.

## Objeciones

1. **La guarda no protege el paso que publica.** La que se crea en la Tarea 2 solo corre en `quality.yml`, al abrir un PR o al hacer push. Pero quien publica es `.github/workflows/deploy.yml:31-40`: construye y sube `dist` a GitHub Pages y Cloudflare sin revisar nada. Además se puede lanzar por `workflow_dispatch` y `repository_dispatch: cms-updated` (`deploy.yml:6-8`), sin pasar por la CI. El plan pone `deploy.yml` en «No tocar», así que el sitio publicado queda sin la guarda.
   **Corrección:** sacar `deploy.yml` de la lista «No tocar» solo para esto. En la Tarea 2, agregar entre `deploy.yml:32` y `:37` el paso `- name: Build without vetoed entities` con `run: node scripts/check-exclusion.mjs dist`, y nada más. Verificarlo con `grep -n 'check-exclusion.mjs dist' .github/workflows/deploy.yml`.

2. **La excepción de `quality.yml` contradice el objetivo y además esconde fugas futuras.** El objetivo (línea 15) dice que «ningún archivo» nombre «KraftDo», pero `PROPIOS` deja fuera `quality.yml` completo (línea 130 del test). Si mañana alguien escribe «Graneros» en ese archivo, el test sigue verde. El nombre de la variable no hace falta para cubrir el caso.
   **Corrección:** en `quality.yml:37`, cambiar `KRAFTDO_SUPERADMIN_EMAIL` por `[A-Z_]*SUPERADMIN_EMAIL`. Ese patrón también atrapa la variable anterior. Después, quitar `'.github/workflows/quality.yml'` de `PROPIOS` y borrar el punto 4 del diagnóstico.

3. **El test de la portada se puede pasar con un conteo fijo incorrecto.** Las aserciones de `Landing` (test, líneas 182-187) solo verifican que no aparezcan los textos viejos. Por ejemplo, `{platform:2,security:1,infra:1}` escrito a mano también pasa. El criterio «4 proyectos con filtros coherentes» (línea 201) solo lo comprueba `verify-dossier-browser.mjs`. Ese script corre en `dossier-preview.yml`, que solo se dispara con un `pull_request` (`dossier-preview.yml:3`), y el plan prohíbe abrir PR. En esta tanda nunca se ejecuta.
   **Corrección:** agregar un paso 8 a la verificación de la Tarea 1, después del build:
   `node -e "const fs=require('fs');for(const f of ['dist/index.html','dist/en/index.html']){const h=fs.readFileSync(f,'utf8');const n=r=>(h.match(r)||[]).length;if(n(/data-project-category=\"/g)!==4||n(/data-project-category=\"security\"/g)!==1||n(/data-project-category=\"infra\"/g)!==1||n(/data-project-category=\"platform\"/g)!==2||!/01 \/ 04/.test(h)||/\/ 05/.test(h)){console.error('portada incoherente: '+f);process.exit(1)}}"`.
   Y decir explicitamente que `verify-dossier-browser.mjs` queda sin ejecutar hasta que exista el PR.

4. **El paso 6 de la verificación de la Tarea 1 da a elegir entre dos comandos.** El texto dice «`test ! -e …` o, si Astro crea el directorio vacío, …». Un implementador sin criterio propio no debería tener que decidir cuál usar.
   **Corrección:** dejar un solo comando: `npm run build && test -z "$(find dist -path '*/cases/*' -name '*.html')"`.

5. **El contrato de `check-exclusion.mjs` es ambiguo en dos puntos.** No dice si `<n>` cuenta los binarios omitidos ni qué hacer con un enlace simbólico. El test «3 archivos revisados» no distingue entre las opciones.
   **Corrección:** escribir en el contrato que «`<n>` cuenta solo los archivos regulares leídos como texto; los binarios y los enlaces simbólicos se omiten y no cuentan; los directorios se recorren». Y agregar al test `'ignora binarios'` la aserción `expect(r.stdout).toContain('1 archivos revisados')` sobre el caso `{index.html, media/a.webp}`. Para eso, guardar el resultado en `r` antes de comprobar `status`.

6. **El texto del empleador público no tiene test.** El objetivo exige «sin nombre ni detalle», pero la línea 156 del test solo comprueba `organization`. Si el implementador deja `text:'Desarrollo de sistemas, recuperación de plataformas…'`, el test pasa.
   **Corrección:** agregar a ese `it`: `expect(dossier.es.experience.rows.find((r) => r.organization === 'Sector público')?.text).toBe('Desarrollo de sistemas y seguridad defensiva.');` y su equivalente en inglés con `'Public sector'` y `'Application development and defensive security.'`.

7. **No se prueba que el `proof` de `privacy` haya dejado de decir «público».** La línea 171 del test solo busca `laravel-anonimizacion`. Si quedara «Repositorio de código público verificable.» sin el nombre, pasaría igual, y sería falso.
   **Corrección:** agregar `expect(dossier.es.projects.find((p) => p.id === 'privacy')?.proof).toMatch(/no es público/);`, `expect(dossier.en.projects.find((p) => p.id === 'privacy')?.proof).toMatch(/not public/);` y `expect(dossier.en.projects.every((p) => p.id !== 'privacy' || p.link === undefined)).toBe(true);`.

8. **«Fuera de alcance» no cuenta toda la exposición que queda.** El sitio sigue publicando el nombre mientras no se despliegue, y el Cloudflare Pages del proyecto `cesarbugueno-dev` y GitHub Pages pueden seguir sirviendo builds anteriores. El historial público también, como ya reconoce el plan.
   **Corrección:** en «Fuera de alcance», dejar escrito que hasta el release a `main` el sitio en producción sigue nombrando a Graneros. Y que después del despliegue hay que comprobar `curl -s https://cesarbugueno.dev/ | grep -ciE 'graneros|kraftdo|institucional'` → `0`, y lo mismo para `/en/`.

CRITICA: OBJECIONES
