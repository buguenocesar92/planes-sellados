# venta-puestos: el formulario siempre envía a la API y mide la duración (9-nov-2026)

Rama `hotfix/claude-antiabuso-reloj-20261109`, PR muni-graneros/venta-puestos#58, merge `d034e69` (19:26Z = 16:26 Chile).
Worktree `~/Dev/muni/.worktrees/vp-antiabuso-reloj-20261109`. Plan sellado `.superpowers/minimax/antiabuso-reloj/plan.md` (1 tarea).
Veredicto del arquitecto (Codex): **APROBADO** (revisión 1 y 2).

## Qué se pidió
Mismo reporte que en la API: personas que «se inscribieron» y no aparecen. Una no tenía registro ni en Firestore ni en la API.

## Diagnóstico
- `app/src/components/FormularioInscripcion.jsx:737-751`: si `esEnvioSospechoso({honeypot, abiertoEn})` mostraba «Inscripción recibida» **sin llamar a la API**: no quedaba rastro en ningún lado.
- `FormularioInscripcion.jsx:505` y `:851`: `abiertoEn = Date.now()` del teléfono, restado en el servidor de su reloj (ver ferias-api-graneros-antiabuso-reloj.md).
- `FormularioInscripcion.jsx:1318-1330`: el campo trampa se llamaba `sitioWeb` con etiqueta «Sitio web (no completar)»: autocompletar y gestores de contraseñas lo rellenan.
- `app/src/lib/inscripcion.js:28,257-260`: `TIEMPO_MINIMO_MS` y `esEnvioSospechoso` quedan exportados (los usan tests), pero el formulario deja de usarlos.

## Qué se cambió
- El formulario **siempre envía** a la API; el servidor decide y registra el motivo (API #57).
- Mide la duración con `performance.now()` y la envía como `duracionMs`. `abiertoEn` y la clave JSON `sitioWeb` se conservan (contrato con la API).
- El campo trampa pasa a `hp-control` / «No completar este campo», con `data-lpignore`, `data-1p-ignore`, `data-bwignore`, `data-form-type=other`.
- Diff: 3 archivos, +142 -22 (`FormularioInscripcion.jsx`, `formularioInscripcionAntiabuso.test.js` nuevo, `formularioInscripcionConfig.test.js`).

## Verificación
- Test nuevo `formularioInscripcionAntiabuso.test.js`: rojo antes, verde después.
- Suite unitaria completa verde: 353 archivos, 3914 tests. Build OK. Escáneres sin hallazgos altos ni medios.
- CI de PR (run 42679139179) success; CI/CD de `main` tras el merge (run 42683380430) success.
- Sitio público: tras el deploy, el JS servido contiene `hp-control` y `duracionMs`.

## Estado en producción
En este repo el deploy a Firebase **solo corre por `workflow_dispatch` en `main`**, no por el push: el run 42687903275 (CI/CD Ferias Graneros, 19:55Z, 29m51s) terminó `success` y es el que publicó el formulario. Verificado en el sitio público (ver arriba).

## Pendientes
- Recordar que cada merge a `main` de este repo necesita lanzar el workflow a mano para desplegar.
- Otra sesión tenía un hotfix sobre el mismo archivo (`hotfix/claude-rut-al-escribir-20261109`): verificar que no pise estos cambios.
