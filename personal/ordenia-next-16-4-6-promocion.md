# Ordenia: next 16.4.3 → 16.4.6 — avisos, exposición y promoción a producción (dev-30 [5200ef], 1-dic-2026)

## Qué cierra (verificado en fuentes oficiales, no supuesto)

- Las notas oficiales de next **v16.4.5** (https://github.com/vercel/next.js/releases/tag/v16.4.5, 3-nov) dicen
  textualmente: «This release contains security fixes for the following advisories». La lista incluye
  **GHSA-f3mh-rxg3-f5g2** (cookie HttpOnly expuesta por una cabecera interna en rutas Edge) y **GHSA-pc58-hwjq-p385**
  (inyección y divulgación de respuestas entre clientes en apps autohospedadas que reenvían respuestas de `fetch`),
  además de otros cinco avisos moderados: cuatro de `use cache`/`unstable_cache` y uno de SVG en la optimización de
  imágenes.
- En la base de avisos de GitHub (`gh api /advisories/<id>`), los dos GHSA afectan `>= 16.0.0, <= 16.4.4`, con
  `first_patched_version` = **16.4.5** (CVE-2026-119346 y CVE-2026-119348, publicados el 19-nov).
- **16.4.6** (9-nov) es la última 16.4.x: contiene los arreglos de 16.4.5 más tres correcciones. Una de ellas es
  nueva en el comportamiento: «comprimir automáticamente las respuestas de route handlers si no lo están» (#101280).
  La cubren los tests contra `.next/standalone`.

## Exposición real de Ordenia (lectura del código en `origin/main`)

- **Autohospedada:** `next.config.ts:2` usa `output:'standalone'`, con `Dockerfile` y despliegue por Coolify. Le
  aplican los avisos de autohospedaje.
- **Sin rutas Edge:** no hay `runtime = 'edge'` ni `experimental-edge` en el árbol. `proxy.ts` (Next 16) corre en
  Node. Por eso **GHSA-f3mh no aplica** hoy.
- **GHSA-pc58:** aplica solo si una ruta devuelve tal cual una respuesta obtenida con `fetch`. Ninguna ruta de
  `app/api/*` ni `proxy.ts` coincide con `return fetch(...)` o `new Response(res.body)`, así que la exposición es
  baja, aunque **no la descarté por completo**: no leí cada ruta línea por línea.
- **Avisos de caché:** no se usan `'use cache'`, `unstable_cache` ni `cacheComponents`, así que no aplican.
- **SVG en la optimización de imágenes:** no se usa `next/image`, pero el optimizador `/_next/image` existe por
  defecto en standalone. Sin `images.remotePatterns`, solo sirve archivos locales. Riesgo bajo.
- **Conclusión:** exposición real baja. Igual conviene parchar, porque next ≤ 16.4.4 bloquea `next build` en CI
  (`SecurityFatalError`) y cualquier ruta futura con Edge o reenvío de `fetch` quedaría expuesta.

## Promoción main → coolify (después de fusionar el PR del parche a `main`)

Coolify despliega desde `origin/coolify`, que desciende de `main`: antes del parche estaba en main + 1 commit de
merge (PR #3).

1. Comprobar que `coolify` no tiene commits propios además de los merges de `main`:
   `git fetch origin && git log --oneline origin/main..origin/coolify` (solo debe listar merges «from …/main»).
2. Abrir el PR: `gh pr create -R buguenocesar92/ordenia-docker-coolify-supabase -B coolify -H main -t "Despliegue: next 16.4.6 (avisos de seguridad)" -b "Promueve main a producción: incluye el bugfix next 16.4.3 → 16.4.6."`
3. Esperar el verde estricto: `gh pr checks <n> -R buguenocesar92/ordenia-docker-coolify-supabase`, con código 0 y todos los checks en
   pass o skipping (ninguno cancelado). Fusionar con merge commit, sin squash, para que `coolify` siga descendiendo
   de `main`. Nunca usar `--delete-branch`: la rama de origen es `main`.
4. Coolify despliega solo al recibir el push en `coolify`: esperar a que termine el deploy de la aplicación en
   Coolify.

## Chequeo en vivo de la versión (tras el deploy)

`poweredByHeader:false` oculta `X-Powered-By`, así que la versión se lee del runtime cliente, que lleva
`version:"16.4.x"`:

```bash
U=<URL pública de producción de Ordenia>   # falta el dato: el repo solo trae ordenia.tudominio.cl de ejemplo
curl -fsS "$U/api/health"                   # 200
for c in $(curl -fsS "$U/login" | grep -oE '/_next/static/chunks/[^"]+\.js' | sort -u); do
  curl -fsS "$U$c" | grep -oE 'version:"16\.[0-9]+\.[0-9]+"' ; done | sort -u   # debe decir 16.4.6
```

Si el bundle está minificado de otra forma y no aparece la cadena, la alternativa es comprobar el digest de la
imagen desplegada contra el build del commit fusionado, en el panel de Coolify.
