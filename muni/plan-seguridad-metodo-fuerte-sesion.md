# Plan

Hallazgo M-1 (auditoría de seguridad, severidad media): con el interruptor «Método fuerte para administradores»
encendido, una sesión de administrador verificada con el código por CORREO sigue abierta aunque la cuenta ya tenga TOTP o
passkey. Vector: con la contraseña y el buzón de un admin que tiene TOTP, se entra por correo y la sesión sobrevive. El
texto del interruptor promete lo contrario.

## Diagnóstico (develop 80d87279)

- `app/Support/Acceso/MetodoFuerteParaAdministradores.php:71-82`: `estado()` devuelve `CUMPLE` si la cuenta TIENE un
  método fuerte (`tieneMetodoFuerte()` → `SelectorDeMetodos::tieneMetodoFuerte`, `FUERTES = ['passkey','totp']`), sin
  mirar con qué método se verificó ESTA sesión.
- `app/Http/Middleware/ExigirMetodoFuerte.php:85`: solo corta en `OBLIGADO`; con `CUMPLE` deja pasar.
- laravel-muni-mfa **v1.26.1** (la que fija `composer.lock`) ya guarda el método de la verificación:
  `Muni\Mfa\Support\MarcaDeVerificacion::metodo(): ?string` (clave de sesión `CLAVE_METODO`; ids: `email`, `totp`,
  `passkey`, `recuperacion`, `telegram`, `whatsapp`; `null` si la sesión se marcó sin método o antes de la 1.26). En
  `app/` nadie lo lee.
- `app/Support/Acceso/PoliticaDeMetodos.php`: con el interruptor y método fuerte registrado, `metodoMinimo()` es `totp`,
  salvo que la cuenta esté en rescate (`CodigoPendiente::esDeRescate($usuario)`), que es el camino para un admin que
  perdió su TOTP: entra por correo y registra uno nuevo en `mfa.metodos`.
- **El `vendor/` de este worktree trae laravel-muni-mfa v1.25.2** (sin `metodo()`): antes de nada,
  `composer install` (con `COMPOSER_AUTH` armado desde `gh auth token --user muni-graneros`, sin imprimirlo) para tener
  la 1.26.1 del lock. No cambies `composer.json` ni `composer.lock`.
- Tests del área: `tests/Feature/MetodoFuerte/InscripcionObligadaTest.php` (patrón: admin con `Totp`, `Feature::activate`,
  `MarcaDeVerificacion`, rutas del panel y de la consola), `PoliticaDeMetodosTest.php`, `AvisoDeGraciaEnElPanelTest.php`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Una condición más en un middleware y su regla.

## Tarea 1 — la sesión verificada con un método débil no pasa

- En `MetodoFuerteParaAdministradores`: `public function sesionVerificadaConMetodoFuerte(): bool` — `true` si
  `MarcaDeVerificacion::metodo()` ∈ {`totp`, `passkey`, `recuperacion`} (los códigos de recuperación solo existen tras
  registrar un método fuerte y son el respaldo de ese método); `false` para `email`, `telegram`, `whatsapp`, `null` o
  cualquier otro valor.
- En `ExigirMetodoFuerte::handle()`, DESPUÉS de la comprobación de `OBLIGADO` y de las exenciones: si
  `$this->regla->estado($usuario) === CUMPLE` (alcanza + tiene método fuerte), NO está en rescate
  (`CodigoPendiente::esDeRescate`) y `! sesionVerificadaConMetodoFuerte()` → olvidar la marca (`session()->forget`
  de `MarcaDeVerificacion::CLAVE` y `MarcaDeVerificacion::CLAVE_METODO`) y desviar a `route('mfa.verify')` con la MISMA
  forma por tipo de petición que hoy (302 / `Inertia::location` / 409 JSON con `motivo` `metodo_fuerte_en_esta_sesion`).
  Registrar el desvío en `activity_log` (log `seguridad`, evento `sesion-reverificada-por-metodo-fuerte`, solo el id de
  la cuenta y el método débil: sin IP ni datos personales extra).
- Comentario en el docblock del middleware: qué cierra (M-1) y por qué el rescate y `recuperacion` quedan fuera.
- Una sesión con `null` (marcada antes de la 1.26) se re-verifica una vez: es lo esperado, dilo en `reporte.md`.

Tests nuevos en `tests/Feature/MetodoFuerte/SesionConMetodoFuerteTest.php` (arranque de `InscripcionObligadaTest`):
1. Admin con TOTP + `MarcaDeVerificacion::marcar('email')` + interruptor encendido → GET a una ruta de la consola con
   `mfa.fuerte` (p. ej. `consola.escritorio`) → redirige a `mfa.verify` y la marca ya no está (hoy da 200: este es el rojo).
2. Mismo caso con `marcar('totp')` → 200. Con `marcar('passkey')` y con `marcar('recuperacion')` → 200.
3. `marcar()` sin método (`null`) → redirige a `mfa.verify`.
4. Interruptor APAGADO + `marcar('email')` → 200 (no cambia nada sin el interruptor).
5. Admin SIN método fuerte, en gracia, `marcar('email')` → 200 (la gracia sigue igual).
6. Admin con TOTP en rescate (`CodigoPendiente` de rescate) + `marcar('email')` → no redirige a `mfa.verify`.
7. Petición JSON (no Livewire) → 409 con `motivo` `metodo_fuerte_en_esta_sesion`; petición Inertia → 409 con
   `X-Inertia-Location` a `mfa.verify`.
8. No-administrador con `marcar('email')` → 200.

Verificación (en el entorno aislado de Seguridad que usaron los carriles anteriores: contenedor propio con MariaDB y
`DB_DATABASE=sistema_test`, nunca el contenedor `app` del checkout principal; dilo en `reporte.md`):

```bash
bash "$S/verificar.sh" metodo-fuerte-sesion 1 --rojo '<pest aislado> tests/Feature/MetodoFuerte/SesionConMetodoFuerteTest.php'
bash "$S/verificar.sh" metodo-fuerte-sesion 1 '<pest aislado> tests/Feature/MetodoFuerte'
```

Salida esperada: rojo con exit ≠ 0 y al menos el caso 1 fallando por aserción (200 en vez de redirección); verde exit 0
con TODOS los tests de `tests/Feature/MetodoFuerte`.

Commit: `fix(mfa): con método fuerte obligatorio, una sesión verificada por correo vuelve a verificarse (M-1)`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" metodo-fuerte-sesion final '<comando>'`, todos con exit 0:

```bash
<pest aislado> tests/Feature/MetodoFuerte tests/Feature/CambiadorDeInterruptoresTest.php
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

La suite completa la valida el CI del Xeon en la PR. Una línea al CHANGELOG.

## Fuera de alcance

- **Sellar `sesiones_validas_desde` de los admins al ENCENDER el interruptor** (punto 2 del hallazgo): depende del evento
  de dominio `InterruptorCambiado` que agrega el carril A-1 de dev-23 en `CambiadorDeInterruptores`. No edites
  `CambiadorDeInterruptores` ni sus tests. Va en un carril aparte, con un listener propio, cuando ese evento esté en
  develop. (La Tarea 1 ya cierra el vector: toda sesión por correo se re-verifica en su próxima petición.)
- Cambiar laravel-muni-mfa, `PoliticaDeMetodos` o la lista de métodos fuertes del paquete.

PLAN_LISTO
