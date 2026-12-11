**Revisión del plan `portal-a11y-medias-r2`, ronda 1: aprobado.** Las tres tareas (A1, A2 y A3) cumplen el plan y no hay cambios fuera de alcance.

**Tarea 1 (A1, pantalla del segundo factor)**
- El layout queda como pidió el plan: `sitio.css`, `@livewireStyles`/`@livewireScripts`, el `color-scheme`, el título nuevo y el `<main id="contenido">`.
- La vista ya no tiene `<style>`, estilos en línea ni colores fijos. El campo lleva `aria-describedby` y `aria-invalid`, el error sale con `role="alert"` y el prefijo «Error:», y el botón de envío usa `aria-disabled`.
- Se agregaron las dos líneas `@source` y se borró `EstiloDeVerificarMfaTest`.
- Hay dos desvíos y los dos están bien justificados:
  - **El test de aceptación cambia en la preparación, no en las aserciones.** El caso del título agrega `auth()->logout()` antes de `assignRole('super_admin')` y vuelve a autenticar después. Es necesario: `app/Support/GuardaDeRolAdministrador.php:46-58` rechaza el reparto de `super_admin` cuando hay sesión y quien actúa no tiene ese rol. Con el test escrito tal cual estaba en el plan, el fallo habría sido del propio plan.
  - **El simulador conserva la clase `simulator` y sus dos `<strong>`.** La prueba E2E `e2e/tests/auth.setup.ts:28,40` lee el código con `.simulator strong` en la posición 1. Sin eso, el E2E del CI se rompe.

**Tarea 2 (A2, formulario de contacto):** `border-atenuado` quedó en `$clase` y en la casilla de privacidad, como pedía el plan.

**Tarea 3 (A3, app del cliente)**
- `anuncioDeNavegacion.ts` cumple la especificación:
  - la región viva vive fuera de React y lleva un contador de instalaciones;
  - la pantalla se reconoce por ruta y componente, y la carga inicial no mueve el foco;
  - el foco va a `#contenido` sin desplazar, y el anuncio cae al h1 y, si no hay, al título del documento;
  - el texto se pone con `textContent`, así que no hay riesgo de XSS.
- La línea de `app.tsx` coincide literal con la que exige el test.

**Evidencia en `verificacion.txt`**
- Cada tarea tiene su verde de archivo único con `exit=0`. Las tareas 2 y 3 tienen además su rojo, con un fallo que corresponde a lo que el plan anticipaba.
- `pint --test` pasa. Los dos escáneres salen con `exit=0`.
- El CI del PR #50 está todo en verde, incluido Playwright, y el comando comprueba que el CI corrió sobre el mismo commit que `HEAD`.
- El diff respalda la evidencia: lo que pasa en los tests corresponde al código.
- Las suites por carpeta, phpstan y la suite completa de vitest no se corrieron en local, como manda el régimen del 2-dic; los cubre el CI. La única excepción: MiniMax corrió en local la carpeta `tests/Feature/Contacto`, que el régimen deja para el CI. Salió en verde y no afecta el resultado.

**Detalles menores, no bloquean**
- En `resources/js/consola/lib/anuncioDeNavegacion.test.ts:211` dice `{programar: ahora }` en vez de `{ programar: ahora }`. Es solo un espacio y no cambia ninguna aserción.
- El hallazgo MEDIO de semgrep (`innerHTML` en el test, línea 41) es un falso positivo: solo arma pantallas del test con textos fijos.

**Seguridad:** no encontré inyección, IDOR, SSRF ni secretos en el código. Las rutas, los middlewares y la CSP de `/verificar-mfa` no se tocaron.

Queda pendiente el paso en navegador real con `revisor-a11y` que el plan reserva al arquitecto antes de cerrar la rama.

VEREDICTO: APROBADO
