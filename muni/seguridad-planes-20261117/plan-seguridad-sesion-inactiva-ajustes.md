# Plan

Cerrar los hallazgos bajos de la auditoría del plan `sesion-inactiva` (cierre por inactividad, interruptor `cierre-por-inactividad` apagado) antes de integrarlo.

## Diagnóstico

Auditoría del 19-nov sobre `63c21b78..24195154`. Sin hallazgos altos. El medio (M-1: la exención de sala va por rol y no por puesto, y por omisión deja sin tope a las cuentas `operador` desde cualquier equipo) queda fuera de este plan porque necesita una decisión del municipio (red de la sala, plazo o techo absoluto). Aquí se corrigen los bajos. Confirma rutas y líneas leyendo el código antes de tocar.

1. **B-1.** `app/Support/Sesion/PlazoDeInactividad.php` (~62-68): la exención depende del nombre del rol; si alguien agrega permisos al rol `operador` desde Shield, esos permisos quedan también sin cierre y nadie se entera.
2. **B-2.** Ningún test fija que `POST /sesion/actividad` (grupo `/sesion/actividad` en `routes/web.php`) exige el token CSRF; el entorno de pruebas desactiva la verificación.
3. **B-3.** `app/Support/Sesion/ActividadHumana.php` (~70-78): la llave de caché se crea en el primer latido; un sondeo que empezó antes y guarda después borra la llave y la marca, y ese latido se pierde (falla hacia el cierre).
4. **B-4.** Ningún test recorre `/livewire/update` (el `poll` del panel) con el middleware real con la sesión vencida.
5. **Defensa en profundidad.** El reloj del navegador (`resources/js/sesion/relojDeInactividad.ts` ~45) no revisa `event.isTrusted`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son candados de prueba, un cambio de momento en que se crea una llave y una guarda en un manejador de eventos.

## Tarea 1

B-1 y B-2: candados.

- Test que fije que el rol de sala (`operador`, o la lista configurada de roles exentos) no tiene permisos fuera de una lista explícita `PERMISOS_DE_SALA` definida en el propio test a partir de lo que `RolesSeeder` le da hoy. Si alguien agrega uno, el test falla y obliga a revisar la exención.
- Test que fije que la ruta del latido lleva el middleware de verificación CSRF (resolviendo grupos con `app('router')->gatherRouteMiddleware($ruta)`, no con `gatherMiddleware()`, que no expande grupos) y que su URI no está en las excepciones del middleware CSRF.

Verificación:

```bash
bash "$S/verificar.sh" sesion-inactiva-ajustes 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Sesion'
```

Commit: `test(sesion): candados de los permisos del rol exento y del CSRF del latido`.

## Tarea 2

B-3, B-4 y defensa en profundidad.

- La llave de caché de la actividad humana se crea al iniciar sesión (escuchando el evento `Login` o donde el sistema ya anota el ingreso), no en el primer latido; el primer latido la encuentra hecha.
- El reloj del navegador ignora eventos con `isTrusted === false`.
- Test Pest: con la sesión vencida, un `POST` real a la ruta de actualización de Livewire (obtén su URI con `app(\Livewire\Mechanisms\HandleRequests\HandleRequests::class)->getUpdateUri()`, como hacen otros tests del repo) deja al usuario como invitado y responde 401 o 419 (lo que corresponda; fija el que dé hoy con el middleware real).
- Test Pest de la carrera: tras el primer latido, `session()->forget([...])` de las claves de la marca (simulando el sondeo lento) y un segundo latido; la sesión sigue viva y no se cierra antes del plazo.
- Vitest: un evento sintético (`new KeyboardEvent('keydown')` despachado por código, `isTrusted` falso) no dispara el latido; uno de `@testing-library/user-event` sí (si user-event también produce `isTrusted` falso en jsdom, simula con un objeto evento con `isTrusted: true` y dilo en `reporte.md`).

Verificación:

```bash
bash "$S/verificar.sh" sesion-inactiva-ajustes 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Sesion'
bash "$S/verificar.sh" sesion-inactiva-ajustes 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Sesion'
bash "$S/verificar.sh" sesion-inactiva-ajustes 2 'npx vitest run resources/js/sesion'
```

Commit: `fix(sesion): la llave de actividad nace con el ingreso, el reloj ignora eventos sintéticos y el poll del panel queda probado`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" sesion-inactiva-ajustes final '<comando>'`:

```bash
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
npm run test:js
npx tsc --noEmit
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Si en la raíz hay un archivo de entorno creado por el arnés de E2E, bórralo antes de Pest. Una línea al CHANGELOG.

## Fuera de alcance

- M-1: atar la exención de sala al puesto, darle un plazo propio o un techo absoluto (decisión del municipio).
- Cualquier cambio del plan `corte-en-vivo`.

PLAN_LISTO
