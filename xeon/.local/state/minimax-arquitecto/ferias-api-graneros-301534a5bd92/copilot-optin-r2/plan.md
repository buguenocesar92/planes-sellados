# Plan: correcciones de copilot-review, serie doble opt-in, ronda 2 (la ronda 3 es la ÚLTIMA)

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones`. Reglas: TDD, commit por
tarea `git commit --only -- <rutas>`, español Conventional Commits, sin Co-Authored-By, sin push. No tocar `.claude/`
(hay archivos sin seguimiento ajenos ahí: ni leerlos ni commitearlos). Verificación con
`2>&1 | tee -a .superpowers/minimax/copilot-optin-r2/verificacion.txt`: `make test`, PHPStan dentro del contenedor
(`docker compose -f docker-compose.yml -f docker-compose.override.yml exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G`),
Pint, `PATH=/usr/local/bin:/usr/bin:/bin bats tests/bats`, `composer audit`.

## Tarea 1 — El script de la página de confirmación, probado de verdad
Hallazgos: `InscripcionController.php:251-254` (el revisor cree que nadie lee el fragmento) y
`confirmar.blade.php:32-89` (los tests solo buscan `location.hash` en el HTML; no ejecutan el flujo).
- Sacar el script inline de `resources/views/ferias/confirmar.blade.php` a `public/js/confirmar-inscripcion.js`
  (servido por la vista con `<script src>` y `defer`; ajustar la CSP de esa respuesta si hace falta, sin `unsafe-inline`).
  El script exporta su lógica como función pura cuando hay `module` (`if (typeof module !== 'undefined') module.exports = { leerFragmento, iniciar }`)
  y en el navegador llama a `iniciar(document, window.location, window.history)`.
  - `leerFragmento(hash)`: `#f=..&i=..&t=..` → `{f,i,t}` solo si los tres existen y calzan
    `^[A-Za-z0-9_-]{1,64}$` (f, i) y `^[A-Za-z0-9]{40}$` (t); si no, `null`.
  - `iniciar(doc, loc, hist)`: con fragmento válido rellena los `input[type=hidden]` `f`, `i`, `t` del formulario, borra
    el fragmento con `hist.replaceState(null, '', loc.pathname)` y habilita el botón; con fragmento inválido o ausente
    muestra el mensaje de enlace inválido (el que ya existe en la vista) y deja el botón deshabilitado. No envía solo:
    el envío sigue siendo el botón (POST).
- Test sin dependencias nuevas con el runner de Node: `tests/js/confirmar-inscripcion.test.mjs` (`node --test`), con un
  DOM falso mínimo hecho a mano en el test (objetos con `value`, `disabled`, `hidden`/`textContent`, `getElementById`/
  `querySelector`). Casos: fragmento válido → campos con los valores exactos, `replaceState` llamado con el pathname,
  botón habilitado; token de 39 caracteres → nada rellenado, mensaje visible, botón deshabilitado; sin fragmento → igual;
  `f` con `<script>` → rechazado. Agregar `"test:js": "node --test tests/js/"` a `package.json` y un paso en el CI que
  lo corra (con la versión de Node que ya use el CI).
- Ajustar `PaginaDeConfirmacionTest` solo para lo nuevo: la respuesta GET incluye `<script src=".../js/confirmar-inscripcion.js"`
  y el formulario con los tres hidden y método POST.
- Comentario breve en `InscripcionController` (~251) explicando que el GET de esa URL es una página que lee el fragmento
  con `public/js/confirmar-inscripcion.js` y confirma por POST.

## Tarea 2 — El CI no esconde fallos del emulador
`.github/workflows/ci.yml:164-166`: quitar `continue-on-error: true`. El paso sigue condicionado a
`vars.FIRESTORE_EMULATOR_CI == 'si'` (si no está, se omite explícitamente); si está encendido, cualquier fallo
(instalación, arranque o prueba) falla el job. Actualizar el comentario de arriba para que diga eso.

## Tarea 3 — Aviso de privacidad v2 sin borrar la v1
`AvisoPrivacidad.php:25-46` reescribió la v1. Hacer:
- `resources/aviso-privacidad-v1.txt` vuelve al texto que tenía en `6a38b1c` (`git show 6a38b1c:resources/aviso-privacidad-v1.txt`)
  y `HASH_V1` vuelve a su valor de ese commit.
- Nuevo `resources/aviso-privacidad-v2.txt` con el texto de abajo EXACTO, `HASH_V2` y `VERSION_VIGENTE = 'v2'`; el
  controlador guarda `consentimientoVersion = 'v2'` y `avisoHash = HASH_V2` en inscripciones nuevas.
  `AvisoPrivacidad` expone el texto y el hash por versión (`texto('v1')`, `hash('v2')`).
- `docs/aviso-privacidad-v2.txt` copia idéntica (el panel la copiará); `docs/aviso-privacidad-v1.txt` vuelve al texto v1.
- Tests: `AvisoPrivacidadTest` compara cada archivo con su constante (v1 y v2); `HuellaDelAvisoTest` pasa a esperar
  `v2`/`HASH_V2` en una inscripción nueva (cambio permitido solo en eso) y un caso nuevo prueba que el texto v1 y su
  hash siguen disponibles e iguales a los de `6a38b1c`.
Texto v2 (exacto, líneas separadas por una línea en blanco como en v1):
```
Responsable: Municipalidad de Graneros.

Finalidad: gestionar tu inscripción, asignarte un puesto y comunicarte el resultado.

Base de licitud: tu consentimiento, que entregas al marcar la casilla de este formulario. Puedes retirarlo cuando quieras, sin efecto retroactivo.

Datos tratados: nombre, RUT, celular, correo electrónico, edad, género, giro o rubro y dirección o comuna de origen.

Destinatarios: tus datos no se ceden a terceros. Se almacenan en servicios de Google (Firebase) y los correos se envían mediante Microsoft 365; ambos actúan como encargados del tratamiento por cuenta de la municipalidad.

Conservación: hasta 12 meses después de terminada la feria.

Derechos: puedes solicitar acceso, rectificación, supresión, oposición y portabilidad de tus datos personales, enviando una solicitud con tu RUT y el detalle de lo que pides a fomentoproductivo@municipalidadgraneros.cl, a nombre de Fomento Productivo de la Municipalidad de Graneros.

Reclamos: si no recibes respuesta o no estás de acuerdo con ella, puedes reclamar ante la Agencia de Protección de Datos Personales.

Contacto: en el sitio web de la municipalidad, www.municipalidadgraneros.cl.
```

## Fuera de alcance
Panel/clon (el texto v2 lo sincroniza el arquitecto), despliegue, voucher.

PLAN_LISTO
