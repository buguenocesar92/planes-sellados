# venta-puestos — mfa-totp (app autenticadora como segundo factor, 8-nov-2026)

Rama `feature/claude-mfa-totp-20261108`, base `origin/main` @ 7b32432. Worktree `~/Dev/muni/.worktrees/vp-mfa-totp-20261108`.
Plan sellado: `.superpowers/minimax/mfa-totp/plan.md` (5 tareas). Veredicto del arquitecto: **APROBADO** (ronda 2).

## Lo que resuelve

El panel del municipio ofrece la **app autenticadora (TOTP)** como segundo factor, con el SMS como alternativa y
como posible respaldo. Antes solo había SMS, y el login tomaba el primer hint sin dejar elegir.

- **Inscripción**: paso «elegir» (app autenticadora recomendada / SMS), luego el trámite del método elegido, y un
  paso «listo» que ofrece agregar el otro factor como respaldo. `onInscrito` se avisa al terminar, no al inscribir.
- **Desafío del login**: con dos factores, un `fieldset` elige cuál; la app autenticadora va primero. Cada factor
  tiene su propio `<form>`: se eliminó el formulario del MFA anidado dentro del del login.
- **El secreto TOTP vive solo en memoria**: nunca va al almacenamiento, a la URL, a la consola ni al marcado.

## Qué cambió

| Tarea | Archivos | Qué hizo |
|---|---|---|
| 1 | `app/src/lib/mfa.js`, `app/src/lib/portapapeles.js` (+2 tests) | Adaptadores TOTP (`generateSecret`, `assertionForEnrollment`, `assertionForSignIn`), URL `otpauth://` con los argumentos codificados, pistas, etiquetas y mensajes; portapapeles con error explícito. |
| 2 | `app/package.json`, `app/src/components/CodigoQr.jsx` (+1 test) | QR con `uqr@0.1.3` (MIT, sin dependencias) dibujado con un `<path>` por módulo: sin `innerHTML` y sin cambios en la CSP. |
| 3 | `EnrolamientoMfa.jsx`, `EnrolamientoSms.jsx`, `EnrolamientoTotp.jsx` (+2 tests) | Orquestador de pasos; el cuerpo de SMS se mudó sin cambiar sus textos; el secreto de la app vive solo en `EnrolamientoTotp`. |
| 4 | `DesafioMfa.jsx`, `AuthGuard.jsx` (+2 tests) | Desafío con elección de factor; `Login` quedó sin estados ni handlers de SMS. |
| 5 | textos, `docs/MFA.md`, `.env.example` | Ningún texto de la UI dice que el segundo factor es solo SMS; la documentación describe la API real de TOTP y el PATCH de Identity Platform que la habilita conservando SMS. |

Fuera de alcance, sin tocar: habilitar TOTP en Identity Platform (lo hace el coordinador por REST), la API Laravel,
la pantalla de «seguridad de la cuenta» y las pruebas e2e con TOTP.

## Verificación

Cada tarea quedó registrada en `.superpowers/minimax/mfa-totp/verificacion.txt` con su código de salida real
(rojo antes del código, verde después):

- **Tarea 1**: 4 archivos de test, 49 tests en verde. Los tests de SMS siguen intactos: prueba que
  `TotpMultiFactorGenerator` no se lee fuera de las funciones TOTP.
- **Tarea 2**: test en verde, `uqr@0.1.3`, `0.1.3 MIT`, sin dependencias transitivas, 575 paquetes con firma verificada.
- **Tarea 3**: 3 archivos, 28 tests en verde (la última corrida incluye la aserción que pidió la revisión 1).
- **Tarea 4**: 2 archivos, 16 tests en verde, incluido el que comprueba que no hay `form form`.
- **Tarea 5**: 297 archivos de test en verde (3508 tests, 1 omitido), `astro build` correcto y los `git grep`
  negados sin coincidencias.
- **Escáneres**: `red-team-fuzzer` sin hallazgos (0 ALTO, 0 MEDIO); `universal-pattern-detector --with-semgrep`
  0 ALTO, 0 MEDIO y 14 BAJO, todos en código heredado (el `switch` y el helper de `useAuth.js`, los `new
  PhoneAuthProvider` del SMS y el tamaño de `AuthGuard.jsx`, que este cambio redujo).

## Lo que pidió la revisión y se corrigió

1. **Documentación**: `adjacentIntervals: 5` no acepta «la ventana anterior y la siguiente» sino códigos de hasta
   5 intervalos de 30 s antes y después (±2,5 min). Como es la línea que lee el coordinador para habilitar TOTP,
   la ventana define cuánta superficie de fuerza bruta queda abierta.
2. **Aviso final del paso «listo»**: una cuenta con solo app autenticadora decía que también podía entrar por SMS.
   El texto ahora se arma con los métodos realmente inscritos.

## Desviaciones y decisiones

- **Guarda de paleta**: `app/tests/unit/paletaGuarda.test.js` declara la superficie `slate-800` de los tres
  componentes nuevos (viven dentro de la tarjeta del login o de la inscripción). Sin esa entrada la guarda medía
  el texto claro contra blanco y fallaba; es el mismo mecanismo ya usado para `EnrolamientoMfa` y `AuthGuard`.
- **Generación del secreto**: `EnrolamientoTotp` la controla con un efecto sobre un contador de pedidos y una
  bandera de vigencia, en vez de la ref que pedía el contrato. Sin StrictMode hace una sola llamada por montaje,
  que es lo que exigen los tests.
- **Dependencia**: `uqr@0.1.3` es nueva en el panel. Sin ella el QR queda como clave en texto más el enlace
  `otpauth://` (ambos obligatorios igual).

## Estado

Rama local con 7 commits, árbol limpio. Sin push ni merge: el objetivo no los incluía. TOTP sigue deshabilitado en
Identity Platform hasta que el coordinador lo habilite por REST, conservando SMS, como dice `docs/MFA.md`.
