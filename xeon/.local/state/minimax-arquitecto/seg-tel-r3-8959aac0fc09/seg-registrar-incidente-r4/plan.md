# seg-registrar-incidente-r4 — el borrador local caduca a las 2 horas y se borra al guardar y al cerrar sesión

Worktree `/home/cesar/ai-worktrees/seg-registrar-incidente`, rama `feature/registrar-incidente-sala`, base = HEAD actual. Sin push. Decisión de César (30-nov, vía dev-ec) sobre el riesgo R3 (Ley 21.719, minimización).

## Diagnóstico

- `resources/js/consola/sala/borradorDeRegistro.ts:17` fija `CADUCIDAD_DEL_BORRADOR_MS = 12 h`. César decidió **2 horas**.
- El borrador ya excluye nombre y teléfono del informante; se mantiene. Contiene descripción y dirección, que pueden traer datos de terceros.
- Al guardar el incidente el borrador debería borrarse: confirmar si ya pasa y cubrirlo con un test.
- **Al cerrar sesión** debe borrarse. La salida de la consola está en `resources/js/consola/lib/salir.ts` (tests en `salir.test.ts` y `components/sala/BarraDeSala.salida.test.tsx`).
- Cubrir también la salida que no pasa por el botón (sesión vencida o cerrada en otra pestaña): el borrador debe pertenecer a la cuenta que lo escribió. Si al leerlo la cuenta actual es otra, se descarta.
- Nunca sale del equipo: solo `localStorage`, nunca un POST ni el servidor.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es un cambio de constante y dos puntos de borrado.

## Tarea 1 — Caducidad de 2 h, borrado al guardar, al salir y por cambio de cuenta

1. **Tests primero (rojo)**, con Vitest, en el test de `borradorDeRegistro` (búscalo con `grep -rln borradorDeRegistro resources/js`), en `salir.test.ts` y en `ModalDeRegistro.test.tsx`:
   - **(b1)** Un borrador guardado hace 1 h 59 min se recupera. Uno de hace 2 h 01 min se descarta y se borra de `localStorage`, con el reloj controlado por `vi.useFakeTimers`/`setSystemTime`.
   - **(b2)** Al registrar con éxito, la clave del borrador ya no existe en `localStorage`.
   - **(b3)** `salir()`, o la acción de cerrar sesión de la consola, borra la clave del borrador **antes** de navegar o enviar la salida.
   - **(b4)** Un borrador guardado por la cuenta A no se recupera con la cuenta B y se borra. El identificador de cuenta se guarda **sin** datos personales: el id numérico que ya expone la consola o un hash de él. **Nunca** el correo ni el nombre.
   - **(b5)** El borrador nunca incluye `informante_nombre` ni `informante_telefono`. Es una regresión: ya pasa hoy.
   - **(b6)** Ningún `fetch`/`pedir` envía el borrador: el único POST es el de registro, con los campos del formulario.
   - Envolver todo acceso a `localStorage` en `try`/`catch`. Con `localStorage` lanzando excepción, el modal funciona sin borrador.

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente-r4 1 --rojo '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola/sala resources/js/consola/lib/salir.test.ts resources/js/consola/components/sala/ModalDeRegistro.test.tsx resources/js/consola/components/sala/BarraDeSala.salida.test.tsx'`

2. **Implementación:**
   - `CADUCIDAD_DEL_BORRADOR_MS = 2 * 60 * 60 * 1_000`.
   - Guardar con el borrador el id de cuenta, sin PII, y descartarlo al leer si no coincide.
   - Exportar `borrarBorradorDeRegistro()` y llamarla:
     - al registrar con éxito (si ya se borra, solo el test);
     - en `salir.ts`, antes de cerrar sesión.
   - Actualizar el comentario del archivo con la decisión de César: 2 h, se borra al guardar y al salir, y no sale del equipo.

Verificación (verde): el mismo Vitest sin `--rojo`, y además `verificar.sh seg-registrar-incidente-r4 1 '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`.

Commit: `fix(sala): el borrador del registro caduca a las 2 horas y se borra al guardar, al salir y al cambiar de cuenta`.

## Tarea 2 — Docs

Ajustar el spec (§ borrador y § decisiones: R3 resuelto por César, 30-nov) y la línea de CHANGELOG o la guía que mencione las 12 h (`grep -rn "12 h\|12 horas" docs CHANGELOG.md resources/js/consola`).

Verificación: `verificar.sh seg-registrar-incidente-r4 2 '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente tests/Feature/DocumentacionAlDiaTest.php'`.

Commit: `docs(sala): el borrador del registro dura 2 horas (decisión de César)`.

## Verificación final

- `verificar.sh seg-registrar-incidente-r4 final '<el Vitest de la Tarea 1>'`
- `verificar.sh seg-registrar-incidente-r4 final '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-registrar-incidente-r4 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`. **No** recompilar los assets públicos (`npm run build`): otro proceso está sacando capturas de la app con el build actual.

## Fuera de alcance

Backend, la UI visible, el build, push, PR y merge.

## Crítica del plan

Cambio acotado por decisión de César; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
