# seg-registrar-incidente-r3 — idempotencia sin duplicados ni respuestas equivocadas, y autorización antes de validar

Worktree `/home/cesar/ai-worktrees/seg-registrar-incidente`, rama `feature/registrar-incidente-sala`, base = HEAD actual. Sin push. Zona sensible. Hallazgos de la segunda casa (Opus, `~/ai-worktrees/_logs/opus2-registrar-incidente.md`).

## Diagnóstico

1. **[MEDIO] La clave repetida con otro cuerpo devuelve el incidente viejo.** `app/Services/Despacho/RegistroDeIncidenteEnSala.php:58`, en combinación con `resources/js/consola/components/sala/ModalDeRegistro.tsx:532`: si llega la misma `clave_de_envio` con un contenido distinto, el servidor responde el incidente anterior como si fuera este. El operador cree que registró lo nuevo.
2. **[MEDIO] El timeout del candado crea un duplicado.** `Cache::lock(...)->block(10)` lanza `LockTimeoutException` cuando otra petición con la misma clave sigue creando después de 10 s. Esa excepción cae en el mismo `catch` que «sin caché» y llama a `crear()` (`:46-55`). Es la carrera que la idempotencia debía impedir.
3. **[BAJO] Se valida antes de autorizar.** `app/Http/Requests/Consola/RegistrarIncidenteRequest.php:39-42` tiene `authorize()` que devuelve `true`. Quien no tiene `create_incidente` recibe un 422 con detalle antes del 403.
4. **[BAJO]** Falta el caso positivo de supervisor en `tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: son ajustes a un servicio y a un Form Request que ya existen.

## Tarea 1 — Idempotencia correcta y autorización primero

1. **Tests primero (rojo)**, en `tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php` y, si aplica, en `tests/Unit/Services/`:
   - **(k1)** Dos POST con la misma `clave_de_envio` y **el mismo** cuerpo → un solo incidente, y la segunda respuesta trae el mismo folio (como hoy).
   - **(k2)** La misma clave con **otro** cuerpo (por ejemplo, otra descripción) → **409** con un mensaje legible («Esta clave ya se usó para otro registro; vuelve a intentarlo.») y **ningún** incidente nuevo.
   - **(k3)** `LockTimeoutException`: simular un candado tomado con `Cache::lock(<llave>)->get()` en el test antes del POST → **409** o **503** con «Otro registro con esta clave sigue en curso; reintenta.», y **cero** incidentes creados.
   - **(k4)** Con la caché caída (el camino de hoy), el registro sigue funcionando: se prefiere un duplicado a perder el incidente. Queda igual que antes.
   - **(a1)** Un usuario **sin** `create_incidente` que manda un cuerpo inválido recibe **403**, no 422.
   - **(a2)** Supervisor con un cuerpo válido → 201 o 200 (lo que responda hoy el operador) y el incidente queda creado.

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente-r3 1 --rojo '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php'`

2. **Implementación:**
   - **Huella del cuerpo:** junto con el incidente, guardar en la caché idempotente una huella del cuerpo: `hash('sha256', json_encode` de los campos validados y ordenados, sin la clave). Si la clave existe y la huella no coincide → excepción de dominio → 409. La huella no lleva datos personales en claro.
   - **Excepciones separadas:** atrapar `Illuminate\Contracts\Cache\LockTimeoutException` **por separado** → 409 o 503. Solo el fallo de caché, que es lo de hoy, cae a `crear()`.
   - **Autorización primero:** mover `Gate::allows('create', Incidente::class)` a `RegistrarIncidenteRequest::authorize()`. Si el controlador también autoriza, dejar una sola fuente para no duplicar.
   - **Modal (`ModalDeRegistro.tsx`):** ante un 409, mostrar el mensaje y generar una **clave nueva** para el siguiente intento. Agregar un test Vitest en `ModalDeRegistro.test.tsx` que lo afirme.

Verificación (verde), en un solo comando con el Pest de arriba, y además:
- `verificar.sh seg-registrar-incidente-r3 1 '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola/components/sala/ModalDeRegistro.test.tsx'`

Commit: `fix(sala): la clave de envío repetida con otro contenido responde 409, el candado vencido no duplica y se autoriza antes de validar`.

## Verificación final

- `verificar.sh seg-registrar-incidente-r3 final '<el Pest de la Tarea 1 con tests/Feature/Consola>'`
- `verificar.sh seg-registrar-incidente-r3 final '~/bin/carga-segura seg-regin-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-registrar-incidente-r3 final '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-registrar-incidente-r3 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`.

## Fuera de alcance

El borrador con descripción y dirección (residual R3: lo decide César), la UI fuera del manejo del 409, push, PR y merge.

## Crítica del plan

Ronda acotada por hallazgos de revisión; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
