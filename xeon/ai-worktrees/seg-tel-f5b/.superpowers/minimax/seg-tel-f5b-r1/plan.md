# seg-tel-f5b-r1 — La transcripción en vivo se ve en la tarjeta de llamada de la Sala

Worktree `/home/cesar/ai-worktrees/seg-tel-f5b`, rama `feature/telefonia-1511-sala-transcripcion`, base = HEAD actual (`release3/telefonia-app`: F1-F3 + F5a de app, con develop). Sin push: lo hace el arquitecto.

**Parada de diseño:** es una pantalla nueva de la consola Inertia + React. César la aprueba con capturas antes de integrarla. Este plan construye y deja todo listo para esas capturas; **no** abre PR.

## Diagnóstico (archivo:línea sobre la base)

- **Evento F5a.** `app/Events/Telefonia/Llamada1511Transcripcion.php`:
  - canal `PrivateChannel('central.telefonia')` (`:39`) y `broadcastAs` = `telefonia.llamada.transcripcion` (`:44`);
  - payload `{llamada_id, secuencia, desde_ms, hasta_ms}` (`:52-57`), **sin el texto**. El docblock (`:17-18`) deja el texto para un GET autenticado de F5b, que **no existe**.
- **Datos.** `App\Models\Transcripcion1511` (tabla `transcripciones_1511`):
  - `texto` está cifrado con `EncryptedSeguro` (`:55`);
  - hay un índice único `(llamada_1511_id, secuencia)`;
  - `llamada()` (`:62`).
- **Patrón del GET.** `app/Http/Controllers/Consola/LlamadaDeSalaController.php`:
  - autoriza con `Gate::authorize('viewAny', Incidente::class)` y `abort_if(AlcanceDeIncidentes::soloEmergencias($usuario), 403)`;
  - registra en bitácora con `activity('telefonia')`.
  - La ruta es `routes/consola/llamadas.php`: `sala.llamada`, que hereda sesión, MFA y `throttle:consola` y está en la lista blanca de Ziggy.
- **Canal.** `routes/channels.php:91-94`: `central.telefonia` exige `view_any_incidente` y no `soloEmergencias`. Es la misma regla que el GET.
- **Frontend.**
  - `resources/js/consola/sala/useSalaEnVivo.ts:433-436` escucha `.telefonia.llamada.recibida`, `contestada` y `finalizada` en `echo.private('central.telefonia')`, y solo con el permiso `view_any_incidente` (`:131`).
  - El estado vive en el store zustand de `sala/store.ts` y se aplica con `sala/llamadasPuras.ts`.
  - La tarjeta es `resources/js/consola/components/sala/TarjetaLlamada1511.tsx`, que se monta en `Tablero.tsx:81` con `key={llamada.id}`. La barra es `BarraLlamadaEntrante.tsx`.
  - La identidad de la llamada es `Llamada1511Data.id` (ULID).
- **Tests de patrón.**
  - Backend: `tests/Feature/Telefonia/LlamadaEnLaSalaTest.php` (permiso, IDOR, bitácora, Ziggy, limitador).
  - Frontend: `components/sala/LlamadaDel1511.test.tsx`, `sala/useSalaEnVivo.test.tsx`, `sala/llamadas1511.test.tsx`.
- **Diseño.** Mandan la skill `inertia-react-design` (tokens, foco, contraste en claro y oscuro, `prefers-reduced-motion`) y WCAG 2.2 AA.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. El evento ya es un **Observer**: Echo avisa y la vista consulta. Agregar un oyente, un GET y un componente sigue ese mismo patrón y no introduce una estructura nueva.

## Tarea 1 — GET autenticado de los fragmentos

1. **Ruta** en `routes/consola/llamadas.php`: `GET /sala/llamadas/{llamada}/transcripcion`, nombre `sala.llamada.transcripcion`. Va en la lista blanca de Ziggy, igual que `sala.llamada`.
2. **Controlador invocable `TranscripcionDeLlamadaEnSalaController`:**
   - misma autorización que `LlamadaDeSalaController`: `viewAny` de Incidente y no `soloEmergencias`;
   - el parámetro `desde` es un entero ≥ 0 y opcional (0 por omisión), validado;
   - responde `{fragmentos: FragmentoDeTranscripcionData[]}`, ordenado por `secuencia` asc, con `secuencia >= desde` y como máximo 200 por respuesta;
   - cabecera `Cache-Control: no-store`;
   - **bitácora:** `activity('telefonia')->log('transcripcion_consultada')` con `llamada_id`, **una vez** por usuario y llamada cada 10 minutos (`Cache::add` con esa clave). No una por fragmento.
3. **`App\Data\Telefonia\FragmentoDeTranscripcionData`** (spatie/laravel-data con typescript-transformer), con `secuencia`, `desde_ms`, `hasta_ms` y `texto`. Regenerar `resources/js/consola/types/generated.d.ts` con el comando del repo; **nunca a mano**.

**Tests** (`tests/Feature/Telefonia/TranscripcionEnLaSalaTest.php`):
- un operador con permiso recibe el texto descifrado, en orden;
- `desde` filtra;
- el tope de 200 se respeta;
- 403 para un usuario sin `view_any_incidente` (patrullero) y para uno `soloEmergencias`;
- 404 para una llamada inexistente;
- los fragmentos de **otra** llamada nunca aparecen (IDOR por id de ruta);
- `no-store` presente;
- la bitácora se escribe una sola vez en dos consultas seguidas y no contiene el texto;
- la ruta está en Ziggy;
- `desde=-1` o `desde=abc` dan 422.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f5b-r1 1 [--rojo] '~/bin/carga-segura seg-f5b-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-f5b tests/Feature/Telefonia'`

Commit: `feat(sala): GET autenticado de la transcripción de una llamada (solo con permiso de la sala)`.

## Tarea 2 — La tarjeta muestra la transcripción en vivo

1. **`useSalaEnVivo.ts`:** sumar `.listen('.telefonia.llamada.transcripcion', …)` dentro de la misma suscripción y con la misma condición de permiso.
   - Al recibirlo, si `secuencia` es mayor que la última conocida de esa llamada, pide el GET con `desde = última + 1`.
   - Un solo pedido en vuelo por llamada. Si llega otro aviso mientras tanto, se pide otra vez al terminar el primero.
   - Un error de red no rompe nada: se reintenta en el próximo aviso.
2. **Store**, en una sección por `llamada.id`:
   - fragmentos deduplicados por `secuencia`;
   - **solo en memoria**: nada en `localStorage`, `sessionStorage`, IndexedDB ni en el historial o la URL;
   - al salir la llamada del store, sus fragmentos se borran.
3. **Componente `components/sala/TranscripcionEnVivo.tsx`**, montado dentro de `TarjetaLlamada1511` y solo si hay al menos un fragmento:
   - región `role="log"`, `aria-live="polite"` y `aria-label="Transcripción en vivo de la llamada"`;
   - cada fragmento en su línea, en orden;
   - altura máxima con scroll propio y seguimiento automático al final, salvo que la persona haya subido el scroll. En ese caso aparece un botón «Ir al final», accesible por teclado;
   - una nota visible: «Transcripción automática: puede tener errores. No reemplaza lo que dice el vecino.»;
   - colores solo con los tokens de la consola, en claro y oscuro con contraste AA;
   - sin animación si `prefers-reduced-motion`;
   - el texto se renderiza como texto, **nunca** con `dangerouslySetInnerHTML`.

**Tests Vitest:**
- el aviso con secuencia 3 y conocidas 1 y 2 pide `desde=3`;
- dos avisos seguidos no hacen dos pedidos en vuelo;
- deduplica por secuencia;
- **ni `localStorage.setItem`, ni `sessionStorage.setItem`, ni `indexedDB.open` se llaman nunca** (con spy);
- quitar la llamada borra sus fragmentos;
- sin permiso no hay suscripción;
- el componente tiene `role="log"` y la nota;
- un `<script>` en el texto aparece como texto y no se ejecuta;
- «Ir al final» aparece solo con scroll arriba y funciona con Enter.

Verificación:
- `verificar.sh seg-tel-f5b-r1 2 [--rojo] '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f5b-r1 2 '~/bin/carga-segura seg-f5b-tsc -- npx tsc --noEmit'`

Commit: `feat(sala): la tarjeta de llamada muestra la transcripción en vivo, solo en memoria`.

## Tarea 3 — Datos de demostración para la parada de diseño (solo local)

1. **Comando `telefonia:demo-transcripcion {--segundos=60}`:**
   - **se niega a correr** si `app()->environment('production')`, con salida distinta de 0 y sin tocar la base;
   - crea una `Llamada1511` contestada con número ficticio `+56900000000`;
   - emite fragmentos de transcripción ficticios, en español, sobre un incidente de prueba, sin datos reales. Uno cada 3 segundos, con `Transcripcion1511` y el evento `Llamada1511Transcripcion`, igual que el endpoint de F5a;
   - al final, finaliza la llamada.

   Sirve para las capturas y para que César vea la tarjeta en un entorno local.
2. **Tests:** en producción se niega y no crea nada. En testing crea la llamada y N fragmentos con eventos (`Event::fake`).

Verificación: la misma de la Tarea 1 con el número 3.

Commit: `feat(telefonia): demostración local de la transcripción en vivo (se niega en producción)`.

## Verificación final

- `verificar.sh seg-tel-f5b-r1 final '~/bin/carga-segura seg-f5b-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-f5b tests/Feature/Telefonia tests/Feature/Consola tests/Unit'`
- `verificar.sh seg-tel-f5b-r1 final '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f5b-r1 final '~/bin/carga-segura seg-f5b-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-tel-f5b-r1 final '~/bin/carga-segura seg-f5b-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-tel-f5b-r1 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-f5b-r1 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- **Nunca** editar `verificacion.txt` a mano.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- No leer `.env`.
- No tocar contenedores.
- No crear archivos bajo `infra/`.

## Fuera de alcance

Las capturas: las toma el arquitecto con el comando de la Tarea 3. También la barra de llamada entrante (solo la tarjeta), el modo laboratorio (3b), `infra/`, push, PR y merge.

## Crítica del plan

Diseño acordado con dev-ec (por César): canal privado de la Sala, autorizado por rol, con test de IDOR y el texto solo en memoria. Se sella con ARQ_CRITICA_PLAN=0; revisa Opus y Codex confirma (zona sensible: datos de voz de vecinos).

PLAN_LISTO
