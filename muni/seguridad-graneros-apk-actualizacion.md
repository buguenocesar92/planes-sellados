# seguridad-graneros: apk-actualizacion (hallazgo E), aprobado el 24-nov-2026

- **Bug:** el diálogo bloqueante «hay que actualizar la app» se quedaba para siempre en «Buscando la versión…» cuando la consulta no devolvía `disponible`. Había cuatro caminos a ese estado:
  - `VIGENTE=0` con `MINIMA>0`;
  - la vigente publicada sin huella SHA;
  - una vigente que no es mayor que la versión instalada;
  - el catálogo externo dice «al día» aunque el servidor exige actualizar.
- **Arreglo:** PR #304 → develop, rama `bugfix/claude-apk-actualizacion-20261123`.
  - `terreno:verificar-apk` y `/api/terreno/version` exigen una configuración coherente. Si no la hay, responden `configuracion-incompleta` y lo dejan en el log. El arranque no falla, para no tumbar el pánico de la flota.
  - El diálogo muestra la carga, el motivo y un botón «Reintentar», con foco y `aria-live`.
  - Con la app bloqueada siempre se le pregunta al servidor.
  - Se ajustó un test existente para que use una vigente con huella, como en la configuración real.
- **Verificado:** CI del Xeon en verde en 12 checks (Pint + Pest con 7010 tests, Playwright 1/2 y 2/2, E2E del APK en el emulador), además de PHPStan, Pint, tsc, vitest y los escáneres.
- **Flujo:**
  - Plan sellado por Claude, sin la crítica de DeepSeek, cuyo filtro marcó como secreto un dato de prueba. Construyó Fable 5.2. Aprobó Gemini en la ronda 2.
  - La segunda ronda vino de un bloqueo real: el test existente que rompía la regla nueva. Lo replaneé y volví a sellar.
- **Error mío:** el primer `ci-verde.sh` dio verde con «Pint + Pest» en rojo. Lo reescribí con `gh pr checks` y una comparación de HEAD, y lo dejé en memoria.
- **Pendiente:** el merge a develop espera a #294 (lo pidió dev-b4). Llega a los teléfonos con la APK 1.3.8, que César decidió no publicar hoy.
