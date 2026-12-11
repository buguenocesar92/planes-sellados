# Plan

Corregir los hallazgos de accesibilidad (WCAG 2.2 AA) medidos el 20-nov en producción en `/denuncia` y `/denuncia/emergencia` (versión sin JavaScript), y su equivalente en la versión React cuando aplique.

## Diagnóstico

Revisión en navegador (Chromium headless, sin enviar formularios), escritorio 1440 px y móvil 390 px, claro y oscuro. Confirma selectores, rutas y líneas en el código antes de tocar (vistas Blade de la denuncia en `resources/views/` —busca `formulario-sin-javascript`, `publico.blade.php` y la vista de emergencia— y CSS de `resources/css/`).

1. **Alta, 2.4.11 Foco no oculto.** El `header` pegajoso mide 103 px en 390 px de ancho (65 px en 1440) y el `scroll-margin-top` de los campos es 80 px: con Shift+Tab el campo de fecha `#ocurrido_el` queda totalmente oculto bajo el header, y `#fotos`, `#direccion`, los enlaces 149/133 y el botón de envío quedan parcialmente tapados. En 390×500 pasa en casi todo el formulario.
2. **Media, 1.4.3 Contraste.** El `::placeholder` de `#direccion`, `#rut`, `#telefono`, `#correo` y `#descripcion` es `currentColor` al 50 %: 3,31:1 en claro (#8A8E90 sobre #FFFFFF) y 4,49:1 en oscuro (#80898B sobre #182326). Debe llegar a 4,5:1 en ambos.
3. **Media, 2.4.2 Título.** El `<title>` de `/denuncia` es «Avisar a Seguridad, sin conexión a internet estable — Municipalidad de Graneros» (texto de la página sin conexión).
4. **Baja, 2.4.1 Evitar bloques.** No hay enlace «Saltar al formulario»; hay 5–6 paradas de Tab antes del formulario.
5. **Baja, 1.3.5 Propósito de la entrada.** `#telefono` sin `autocomplete="tel"` y `#direccion` sin `autocomplete="street-address"` en `/denuncia` (en `/emergencia` sí están).
6. **Baja, 2.4.4 Propósito de los enlaces.** «Ir al sitio municipal ↗» y «Municipalidad de Graneros» apuntan a la raíz de `seguridad.municipalidadgraneros.cl`, no al sitio municipal. El destino correcto es el sitio de la Municipalidad (busca la URL ya usada en otras vistas o en `config/`, por ejemplo `municipalidadgraneros.cl`; no la inventes).
7. **Baja, 2.4.6 Encabezados.** En `/denuncia/emergencia` el `h1` es «Denuncia ciudadana» y la tarea real («Aviso de emergencia») es un `h2`; además el aviso lateral dice «Este formulario no es para urgencias» dentro de la página de emergencia.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son estilos, atributos y textos.

## Tarea 1

Foco no oculto por el header (hallazgo 1).

- El desplazamiento de foco deja cada control enfocado completamente visible bajo el header en todos los anchos: `scroll-padding-top` en `html` (o `scroll-margin-top` en los controles) igual o mayor que la altura real del header más un margen, tomado de una variable CSS que el header define (la altura cambia entre móvil y escritorio). Revisa también la versión React de `/denuncia` si comparte el header.
- Test: un spec de Playwright en `e2e/tests/` (patrón de `publico-accesibilidad.spec.ts`) que, en 390×844 y 390×500, recorre el formulario con Tab y Shift+Tab y afirma para cada control enfocado que su `getBoundingClientRect().top` es mayor o igual que el `bottom` del header. Escríbelo aunque no lo puedas correr aquí (lo corre el CI); además un test Pest de las vistas que fije la presencia de la regla de desplazamiento si es comprobable en el HTML/CSS compilado.

Verificación:

```bash
bash "$S/verificar.sh" denuncia-a11y-produccion 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="enuncia" tests/Feature/Publico'
bash "$S/verificar.sh" denuncia-a11y-produccion 1 'npx tsc --noEmit -p e2e'
```

Si `e2e` no tiene `tsconfig` propio, usa el comando de tipado que el repo use para los specs y dilo en `reporte.md`.

Commit: `fix(denuncia): el foco nunca queda tapado por la cabecera fija`.

## Tarea 2

Contraste de placeholders, título, salto al formulario, autocompletado, enlaces y encabezados (hallazgos 2 a 7).

- Placeholders con un token de color que dé al menos 4,5:1 en claro y en oscuro (sin depender de opacidad sobre `currentColor`).
- `<title>` correcto en `/denuncia` («Denuncia ciudadana — Seguridad Pública — Municipalidad de Graneros» o el patrón que usen las demás páginas); revisa que la página sin conexión conserve su propio título.
- Enlace «Saltar al formulario» como primer elemento enfocable, visible al recibir el foco.
- `autocomplete="tel"` y `autocomplete="street-address"` en `/denuncia`.
- Los dos enlaces del encabezado apuntan al sitio municipal (URL tomada del código existente) o, si alguno debe ir a la portada de Seguridad, su texto lo dice.
- En `/denuncia/emergencia`: `h1` «Aviso de emergencia» y el aviso lateral adecuado a esa página (sin decir que no es para urgencias).

Tests (Pest sobre el HTML de las dos páginas, en `tests/Feature/Publico/`): título, presencia y destino del enlace de salto, atributos `autocomplete`, `href` de los enlaces del encabezado, `h1` de emergencia y texto del aviso. Y un test de contraste en `tests/js/` (patrón de `contraste-de-la-denuncia.test.js` si existe) que calcule el contraste de los tokens del placeholder en claro y oscuro ≥ 4,5.

Verificación:

```bash
bash "$S/verificar.sh" denuncia-a11y-produccion 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="enuncia|mergencia" tests/Feature/Publico'
bash "$S/verificar.sh" denuncia-a11y-produccion 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="enuncia|mergencia" tests/Feature/Publico'
bash "$S/verificar.sh" denuncia-a11y-produccion 2 'node --test tests/js/*.test.js'
```

Commit: `fix(denuncia): contraste de ayudas, título, salto al formulario, autocompletado, enlaces y encabezado de emergencia`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" denuncia-a11y-produccion final '<comando>'`:

```bash
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
npm run test:js
node --test tests/js/*.test.js
npx tsc --noEmit
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Nunca pases a Pest un archivo y la carpeta que lo contiene juntos; nunca corras dos `seg-test.sh` a la vez. Una línea al CHANGELOG por tarea.

## Fuera de alcance

- Estados hover/activo idénticos (no lo exige WCAG).
- Errores devueltos por el servidor tras un envío (no medidos; plan aparte si hace falta).
- La versión React salvo donde comparta el header o la regla de desplazamiento.

PLAN_LISTO
