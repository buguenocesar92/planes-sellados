# Pendiente: portafolio — 2026-12-09

**Repo:** `~/Dev/personal/portafolio` · **Rama:** `main` (sin cambios; 29 commits detrás de `origin/main`)

## Qué estaba a medias

Seis ficheros sin commitear, todos de la misma sesión:

1. El tema de shadcn/ui se importaba desde el paquete npm `shadcn` (`@import "shadcn/tailwind.css"`).
   Ese paquete es la **CLI** de shadcn: arrastraba su propio árbol (`@shadcn/registry`, `commander`,
   `diff`, `undici`) y más de 2.900 líneas en el `package-lock.json` para usar **un** archivo de CSS.
   Alguien ya había desinstalado el paquete (`node_modules/shadcn` no existe) y había retocado el
   `package.json`, pero no se había versionado el CSS que lo reemplaza: el sitio no compilaba.
2. `docs/HANDOFF-MAESTRO-ECOSISTEMA.md`: le faltaba la sección 8 (evolución de `hefesto-scaffold`)
   y el ejemplo de variables de entorno traía un token con **forma de secreto**.
3. `docs/prompts/`: dos prompts de trabajo sin versionar.

## Qué completé

- `src/styles/shadcn-tailwind.css`: versióné el archivo del tema **byte a byte** el mismo
  (`dist/tailwind.css` de `shadcn@4.23.0`, verificado descargando el tarball y comparando), y
  apunté el import a él. El tema del sitio no cambia.
- Quité el paquete `shadcn` de `package.json` y su lock.
- Corregí el ejemplo de entorno del handoff: el token se referencia por variable y el hook se
  escribe con `<TU_HOOK_ID>`, sin nada con forma de credencial.
- Versioné los dos prompts (`prompt-calify-fit.md`, `prompt-maestro-portafolio-hefesto.md`).

## Evidencia

- `npm run build` (Astro 7 SSG): **verde**, 4 páginas generadas, sin avisos.
- El CSS vendorizado llega al bundle: el CSS generado conserva `--radius` y las utilidades del tema.
- Diff del CSS contra el paquete oficial: **idéntico** (`diff` sin diferencias).
- Los prompts no contienen secretos (búsqueda de `token|secret|key|password`): sólo nombres de
  variable.

## Commits

- `04ca76` — `chore(deps): versiona el tema de shadcn y deja de depender del paquete`
- `e4163ed` — `docs(handoff): documenta la evolución del scaffold y guarda los prompts`

## Qué quedó fuera

- El handoff maestro **no** es el mismo archivo en `hefesto-studio-docker` con el mismo cambio:
  está reportado aparte.
- Sin push, PR, merge, release ni despliegue. `main` sigue 29 commits detrás de `origin/main`.
