# Cierre Hefesto — portafolio-nicolas-bugueno (6-dic-2026)

```
Repo: portafolio-nicolas-bugueno (Hefesto-spa/portafolio-nicolas-bugueno, privado)
Estado inicial: repo recien creado, `main` y `develop` publicados, sin CI (ningun workflow en
  .github/workflows). Rama local `main` con 1 commit ya publicado (b3d3389 "Publica el sitio del
  portfolio"). Working tree limpio. El sitio es un export estatico: `Main.dc.html` (62 KB),
  `assets/` (20 archivos), `vendor/` (react.js y react-dom.js) y `support.js`. No hay build.
Que hice: agregue CI con dos jobs (validacion del sitio con html5lib + `node --check` de los
  scripts, y gitleaks) y el validador `herramientas/validar_sitio.py`. Publique.
  PR #1 a develop -> CI verde -> merge --merge. Release PR #2 develop -> main -> CI verde ->
  merge con AUTORIZAR_MAIN=1.
PR: #1 https://github.com/Hefesto-spa/portafolio-nicolas-bugueno/pull/1   Merge develop: 31b1a3a40993eab52c34675be7c23f4a8192583b   Release main: 805793a5503aeab05f9a30283ecb6b28097d13d2
CI: verde en los cuatro runs.
  - PR #1, run 47602239052: job "Validacion del sitio estatico" -> success; job "Escaneo de
    secretos (gitleaks)" -> success.
  - Release PR #2 (develop -> main): checks SUCCESS.
  - Push a main, run 47603109749: completed/success (805793a).
  Evidencia local: `python herramientas/validar_sitio.py` -> "OK: the site is internally consistent"
  (27 referencias locales, 12 ids, 20 assets, 0 errores de parseo); `node --check` sobre
  `support.js`, `vendor/react.js` y `vendor/react-dom.js` -> sin errores; `gitleaks dir .` y
  `gitleaks git .` (v8.30.1, sha256 verificado) -> "no leaks found"; workflow validado con
  yamllint y actionlint.
Produccion: no despliega desde GitHub. El repo no tiene workflow de despliegue ni secretos
  (`gh secret list` vacio). Es un sitio estatico: se sirve tal cual (por ejemplo
  `python3 -m http.server`) o se sube a un hosting estatico a mano.
Que quedo a medias:
  - El sitio no se construye ni se despliega desde CI: no hay paso de build.
  - `support.js` y los bundles de `vendor/` se revisan solo con `node --check` (sintaxis), no con
    un linter de JavaScript: el repo no trae eslint y no se agrego uno.
  - No se creo etiqueta: el repo no usa tags (`gh api repos/.../tags` -> 0).
```

## Que se publico

| Archivo | Que hace |
|---|---|
| `.github/workflows/ci.yml` | Job `sitio` (Python 3.12 + html5lib, Node 22 para `node --check`) y job `secretos` (`gitleaks` sobre arbol e historial). |
| `herramientas/validar_sitio.py` | El validador del sitio. |

Commit: `f05f8cf` (Agrega CI que valida el HTML y los assets del sitio) sobre
`feature/ci-validacion-sitio-estatico`, desde `origin/develop`.

## Que valida exactamente

`herramientas/validar_sitio.py` (sin dependencias del proyecto, solo `html5lib`):

1. **HTML5 valido**: `html5lib` implementa las reglas de error de parseo del WHATWG, asi que el
   job dice si el HTML exportado es valido y no solo si el navegador lo tolera. El export actual
   da **0 errores de parseo**.
2. **Toda referencia local existe**: se revisan los atributos `src`, `href`, `poster`, `srcset` y
   `data-src`; se descartan las externas (`https://fonts.googleapis.com/...`), las anclas y las
   plantillas de runtime (`{{current.src}}`, `{{clip.poster}}`).
3. **Toda ancla apunta a un elemento real**: los 7 enlaces internos (`#asistente`, `#contacto`,
   `#formacion`, `#highlights`, `#palmares`, `#perfil`, `#trayectoria`) tienen su `id` en el
   documento.
4. **Ningun asset huerfano y ninguna referencia rota**: se escanea el HTML crudo (incluido el
   `<script>` del componente de diseño, donde esta la lista de clips) con la expresion
   `assets/[A-Za-z0-9._-]+`, y se exige que cada asset referenciado exista y que cada archivo de
   `assets/` sea referenciado por la pagina. Los 20 assets del export quedan cubiertos.

El validador **se probo contra una copia con un asset roto, una ancla rota y HTML mal formado**:
detecta los tres casos y sale con codigo 1. No es un chequeo que siempre pase.

## Patron de la organizacion seguido

`Hefesto-spa/hefesto-bundle`: Node 22, `permissions: contents: read`, acciones clavadas al commit
(no al tag), gitleaks como job aparte con la descarga verificada contra el sha256 publicado,
`concurrency` para cancelar runs viejos de PR.
