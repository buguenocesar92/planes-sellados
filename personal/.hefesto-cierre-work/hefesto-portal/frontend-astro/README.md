# El sitio público de Hefesto (Astro)

El sitio público, en Astro: estático, sin servidor, sin sesión y sin cookies.
Va **al lado** del sitio Blade que ya sirve la aplicación (`routes/sitio.php`):
este proyecto no lo reemplaza todavía, es su versión nueva, con los mismos
textos, las mismas direcciones y las mismas reglas.

- Las páginas se arman en `src/pages/`, los componentes en `src/components/`.
- Los textos salen de la API pública (`/api/v1/publico`) o de los fixtures.
- La única pieza de React es el formulario de contacto
  (`src/components/FormularioContacto.tsx`); todo lo demás es Astro.
- El diseño conserva las clases CSS del sitio Blade: los estilos viven en
  `src/styles/sitio.css` y se importan desde `resources/css/`.

## Variables de entorno

Todas son públicas (van dentro del HTML que se sirve). Ningún secreto va acá.

| Variable | Uso | Omisión |
|---|---|---|
| `PUBLIC_API_MODE` | `mock` (fixtures) o `live` (API real) | `mock` |
| `PUBLIC_API_BASE_URL` | origen de la API: `https` (o `http` local), sin ruta, consulta, fragmento ni credenciales | — (obligatoria en `live`) |
| `PUBLIC_SITE_URL` | origen del sitio: canonical, hreflang y sitemap | `http://localhost:4321` |
| `PUBLIC_APP_URL` | origen del portal («Ingresar» y registro) | igual a `PUBLIC_SITE_URL` |
| `PUBLIC_TURNSTILE_SITE_KEY` | llave pública del widget | — (obligatoria en `live`) |

## Comandos

```bash
npm ci                 # instalar
npm run dev            # servidor de desarrollo en 127.0.0.1:4321
npm run build          # build estático + cabeceras, robots y sitemap en dist/
npm run preview        # sirve dist/ en 127.0.0.1:4619
npm run check          # astro check + tsc --noEmit
npm run test           # vitest (cliente, contenido, formulario y el HTML de dist/)
npm run test:e2e       # Playwright + axe sobre el build
npm run capturas       # capturas de cada pantalla (claro/oscuro, escritorio/móvil)
```

## El modo simulado y sus tres salvaguardas

Por omisión el build lee `src/fixtures/*.json` y **no toca la red**: el sitio se
puede construir y revisar sin que la API exista. Para que esos datos de ejemplo
no se publiquen nunca por error, las tres salvaguardas son:

1. toda página lleva `<meta name="robots" content="noindex">`;
2. `robots.txt` dice `Disallow: /`;
3. el pie de cada página muestra «Datos de demostración».

El formulario de contacto tampoco sale a la red en modo simulado: simula el
202 y avisa que la verificación se omitió.

En modo `live` la CSP habilita el origen de la API (`connect-src`) y el
formulario carga Turnstile; si la API no responde, el build se rompe y se
conserva el despliegue anterior.

## Los fixtures

No se escriben a mano: se generan desde las fuentes del repo.

```bash
npm run fixtures       # php scripts/generar-fixtures.php
```

El script lee `lang/{es,en}/sitio.php` y `resources/catalog/estudio.json` y
escribe los siete JSON de `src/fixtures/` con la forma exacta de la API. Los
planes de ejemplo son ficticios y lo dicen: no son precios reales.

## Qué bloquea el corte

Trabajo de backend, no de este carril:

1. **Turnstile rechaza otro host.** `HttpTurnstileVerifier` exige que el
   `hostname` del token sea el de `APP_URL`. Con el sitio en otro dominio el
   contacto falla hasta admitir el host del sitio.
2. **Los textos del formulario y de «enviado» no están en la API**
   (`SiteContentSeeder` no copia `formulario_contacto`): van en
   `src/i18n/formulario.ts` y no se editan desde el panel.
3. **Las FAQ del sitio**: Blade las lee de `lang/`, la API de la tabla `faqs`.
   El sitio nuevo usa la API.
4. `CLAUDE.md` y `.ai/rules/sitio-publico.md` dicen que toda URL indexable es
   Blade: se enmiendan en el corte, no ahora (mientras Blade siga sirviendo el
   sitio, la regla sigue siendo cierta).
5. `API_PUBLICA_ORIGENES` debe incluir el origen del sitio (CORS del `POST`).
