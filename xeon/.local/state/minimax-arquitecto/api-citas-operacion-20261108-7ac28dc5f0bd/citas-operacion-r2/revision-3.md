## Revisión — citas-operacion-r2, ronda 3

**El código de las tareas 1, 2 y 3 cumple el plan.** El veredicto es CAMBIOS porque falta la evidencia que el plan exige del CI. Detalle de lo revisado:

- **Tarea 1.** El rojo es real: falla en `FirestoreRestOperacionDeCitasTest.php:119`, porque el `select` no trae `rutId`. El verde son 14 casos que pasan. Está commiteada en `fc84d0e`.
- **Tarea 2.**
  - `php -l`, el PHPStan acotado y el ensayo del hook (164 archivos) salen en verde.
  - El paso 8b sale 0: el merge solo difiere de develop en archivos de la rama.
  - `RutasEstrictasTest.php:15` quedó con «cincuenta y seis». Las cinco rutas `ferias.citas.*` nuevas están, con sus métodos, en `:101-105`.
- **Tarea 3.**
  - `CitaDePagoAsignada.php` ya no tiene `$tries`, `middleware()` ni `retryUntil()`, así que hereda el trait.
  - `AvisoMasivoNotificacion.php:39` usa `LimitadoPorElBuzon`, y `:87` valida con `elCorreoSePuedeEnviar` sin `trim`.
  - `ReenviarLoteDeCitas.php:170` sigue lo que pidió el plan.
  - `GestionCitasPago.php` quedó idéntico a `323bcfc`, con `test -z` en exit 0.
  - El `git grep` de los nombres prohibidos sale vacío.
  - `UnSoloCriterioDeCorreoTest.php` falla en rojo (5 fallos y 1 pasa: el caso con espacios ya pasaba antes) y pasa en verde. Los casos reescritos de `RitmoDeCorreoTest.php` y el nuevo `AvisoMasivoTest.php:220-236` siguen el plan al pie de la letra. El import de `EstadoEnvio` se quitó correctamente, porque ya no se usaba.
- **Tarea final, parte local.** PHPStan completo, Pint, `red-team-fuzzer` (0 ALTO; el único MEDIO es un `withoutMiddleware` en un test), el detector con semgrep (exit 0), `diff --check` y el criterio de alcance con `comm` salen todos en verde. El `--stat` muestra 42 archivos, todos de la rama.
- **Seguridad.** Esta ronda no introduce nada nuevo de inyección, IDOR, SSRF ni secretos. Tampoco agrega PII a logs ni a la cola.

## CAMBIOS

1. **[REPETIDO]** La evidencia de CI falta: `.superpowers/minimax/citas-operacion-r2/verificacion.txt`, último bloque de la tarea final, `ci-github.sh … --sha d105834` con `exit=1`.
   - **Qué falla:** el job «Pint + Pest» queda en `failure` en el paso de `composer audit`, por 14 advisories de `laravel/framework`, `guzzlehttp/guzzle` y `nesbot/carbon`. Los trae el `composer.lock` de develop `323bcfc`, no esta rama. Ese mismo fallo es el ítem 1 de `revision-2.md`, y sigue en rojo.
   - **Por qué importa:** con ese paso en rojo, Pest no corrió en CI (lo dice `compuerta-apagada-20261210.md`). Por eso no hay ninguna evidencia de los tests de aceptación Feature que el plan delega al CI:
     - los casos reescritos de `tests/Feature/Ferias/Citas/RitmoDeCorreoTest.php`, incluidos los dos «con dos por minuto…»;
     - `AvisoMasivoTest.php:220-236`;
     - `RutasEstrictasTest.php:15-76`, cuya lista tiene 57 nombres frente al título «cincuenta y seis»; solo el CI dirá si la lista coincide con las rutas reales;
     - `ApiExigeSegundoFactorTest.php`;
     - la regresión de develop `CitasPagoApiTest.php:162-178`.
   - **Corrección esperada:**
     - Que develop actualice las dependencias afectadas, que la rama lo fusione y que `ci-github.sh --repo Graneros-Municipalidad/ferias-api-graneros` quede registrado con `verificar.sh … final` en exit 0. Hacen falta en verde los cinco jobs que pide el plan: «Pint + Pest» con Pest completo y migraciones, Reinicio de Redis y worker, Trivy, Playwright E2E y gitleaks.
     - Si César decide no esperar, otra vía es correr la suite Pest completa en CI sin depender de `composer audit`. Esa decisión le corresponde a César, porque el plan no la autoriza.
   - **Además:** como es zona sensible, después hace falta el `confirmar` de otra casa.

VEREDICTO: CAMBIOS
